# Drop 4 Life (BloodLink)

**An AI-assisted blood bank management and predictive supply chain platform.**
One system that follows blood from the donor to the patient, predicts demand, and proposes where each unit should go, with a person approving every decision.

> **Status:** research proposal and prototype. The system design, the six modules, the integrated synthetic dataset and the UI designs are done. The working software is not built yet. Drop 4 Life is **not** a medical device and is **not** meant for real clinical use.

---

## Overview

Most blood bank software records what happened: donations, stock, orders. It rarely predicts what will happen next. Drop 4 Life adds that layer.

- It **forecasts demand** per hospital, blood group and component, with an uncertainty range instead of a single number.
- It **proposes allocations** with an optimiser, using compatibility, expiry, distance and urgency. A coordinator approves or rejects each proposal.
- It **keeps donors coming back** by ranking who to contact, only with consent, and only in the blood groups expected to run short.
- It **watches the cold chain** during transport and flags abnormal temperature patterns.
- It **records every recommendation and every human decision** in an audit log.

## The six modules

| Module | What it does | Main method |
|---|---|---|
| **Donor Management** | Eligibility rules and a ranked contact list per centre | Rules engine plus a return model (predicts a repeat donation within 90 days of becoming eligible) |
| **Inventory** | Unit lifecycle, FEFO issuing, expiry alerts | Event log and stock rules |
| **Demand Forecasting** | P10, P50 and P90 forecasts per hospital, group and component | Seasonal naive, Croston and gradient boosting baselines for sparse demand |
| **Allocation** | Proposes which unit goes to which request | Optimisation (MILP) against FIFO, FEFO, nearest-centre and manual baselines |
| **Tracking and Cold Chain** | Follows each unit and shipment, detects temperature faults | Threshold baseline, then EWMA and Isolation Forest |
| **Analytics** | KPIs, role dashboards, decision log | Read-only views over all other modules |

Demand Forecasting feeds Donor Management, Inventory and Allocation. Analytics reads everything and never writes operational data.

## How it runs

```mermaid
flowchart LR
    A[Donation logged] --> B[Unit tested and stored]
    B --> C[Forecast updated]
    C --> D[Allocation proposed]
    D --> E{Coordinator approves?}
    E -- Yes --> F[Shipment dispatched]
    E -- No --> D
    F --> G[Cold chain monitored]
    G --> H[KPIs and audit recorded]
    H -. outcomes and expiries become training data .-> C
```

## Architecture

Five layers, with country settings kept to the side:

1. **Interfaces:** staff web, donor app, hospital web
2. **API gateway:** authentication, role checks, audit
3. **Six modules** (above), talking through events rather than calling each other directly, so a module can be added or changed without breaking the rest
4. **Platform services:** ML platform, notifications, event bus
5. **Data:** one shared relational model; three shared entities across all modules: Donor, BloodUnit and Request

**International by design.** Compatibility rules, shelf lives, temperature limits, calendars and languages live in a configurable *country pack*, not in code. The values shipped here are examples and need review by a transfusion specialist before any real use.

## Data

**The only real data source is the Hugging Face blood supply dataset**: three files (national blood centres, district hospital blood banks, rural hospital blood banks), 10,000 monthly rows each, 2021 to 2024, 149 facilities per file. It records, per facility, month, product and blood group: units collected, requested, crossmatched and transfused, TTI screening, units discarded and expired, stock on the survey day, shortages and their causes, crossmatch turnaround, transfusion reactions, and a cold-chain flag.

It is a good picture of supply and shortage at facility level, but it has limits for the six modules:

| Module | What the Hugging Face data gives | What is missing |
|---|---|---|
| Donor Management | Units collected per facility and month | No individual donors, no donation dates, no return behaviour |
| Inventory | Units discarded, expired and available on the survey day | No unit-level lifecycle, no expiry dates per unit |
| Demand Forecasting | Units requested per month | Demand is almost flat across months, years and blood groups (about 250 units a month in every group), so there is no seasonality to learn, and it is monthly only |
| Allocation | Shortage days and causes per facility | No individual requests, no unit-level stock, no transport times |
| Tracking and Cold Chain | A `cold_chain_maintained` flag | No shipments, no temperature readings, no labelled faults |
| Analytics | Facility-level KPIs | Nothing links donor, unit, order and shipment |

Because of this, the unit, order, shipment and temperature layers are **simulated** in this repository, with the structure and shares kept close to the real shape. The generator and its validation are in `generator/`.

The simulated dataset has 16 linked tables:

| Table group | Size |
|---|---|
| Donors | 6,500 |
| Donations | 20,141 |
| Blood units | 24,659 |
| Unit events | 131,515 |
| Hospital orders | 5,814 |
| Shipments | 5,377 |
| Temperature readings | 55,008 |
| Period | 851 days, 1 Jan 2023 to 30 Apr 2025, covering Ramadan three times |

Tables: `compatibility`, `centres`, `hospitals`, `transport_times`, `donors`, `donations`, `donor_return_labels`, `blood_units`, `allocations_baseline`, `daily_stock`, `blood_orders`, `demand_daily`, `demand_spike_events`, `unit_events`, `shipments` and `temperature_readings`.

### Why parts of it are simulated

| Simulated on purpose | Module it protects |
|---|---|
| Components and expiry dates per unit | Inventory, Allocation |
| Daily demand over 28 months, with Ramadan and weekday patterns | Demand Forecasting, Donor Management |
| A 90-day return label (`returned_within_90d_of_eligibility`) | Donor Management |
| Stock unbalanced across centres | Allocation, Inventory |
| Labelled shipment faults | Tracking and Cold Chain |

### Validation and baselines (simulated dataset)

- 13 of 13 integrity checks pass: foreign keys resolve, allocations are blood-compatible, no unit is issued after expiry, events are in a valid order, stock never goes negative.
- Baseline (single-centre FEFO) fill rate is about **84%**: red cells 88%, plasma 97%, platelets 43%. Rare groups get 53% to 65% by design, which gives Allocation room to improve.
- A simple threshold detector for temperature faults is the reference for Tracking and Cold Chain to beat.

### Limits

- **The unit, order, shipment and temperature layers are simulated.** Results show that a module beats its baseline inside this simulated world, not that the same gain will occur in a real blood bank. Do not report accuracy from this data as clinical performance.
- Shortages and faults were built in on purpose, so improvements are measured against baselines.
- About 97% of demand series-days are zero. Use intermittent-demand methods or aggregate by group and week.
- Platelet wastage (about 57%) is high by construction. Calibrate on real data before drawing conclusions.
- Compatibility, shelf life and temperature limits are approximate and need specialist review.
- The calendar is set for Egypt (Ramadan, Friday closure). Other countries need their own pack.

## Evaluation

Every KPI has a measurement and a baseline: prediction quality (PR-AUC and calibration for the return model, rolling-origin validation for forecasts), operations (fill rate, wastage, time to allocate) and optimisation (against FIFO, FEFO, nearest and manual allocation), tested in simulated stress scenarios such as seasonal drops and emergency surges.

## Safety and ethics

- **A person decides.** The system recommends; a coordinator approves. Nothing is issued without a human in the loop.
- Medical decisions (eligibility, compatibility, testing) stay with qualified staff.
- Donor contact only with consent. A QR code carries a random ID, never personal or medical data.
- A self-entered blood group is never used for matching until verified.
- The prototype uses simulated data only, with pseudonymised donor codes.

## Getting started

Generate the dataset (Python 3 with `numpy` and `pandas`):

```bash
pip install numpy pandas
OUT=./data python make_bloodlink_data.py     # seed 42, writes the 16 tables as CSV
```

Optional settings: `SEED`, `NDONORS` (default 6500), `ORDERS_PER_DAY` (default 7.0).

To check the output, run `python validate.py`. It reads from the path set in the variable `O` at the top of the file, so point that at your output folder first. It writes `validation_report.md`.

## Planned repository structure

```
drop-4-life/
  generator/    make_bloodlink_data.py, validate.py
  data/         generated CSV tables and the validation report
  docs/         proposal, architecture, slides
  design/       UI screens (web dashboard and mobile app)
  notebooks/    baselines and model experiments
```

## Roadmap

1. Forecasting baselines on `demand_daily` (seasonal naive, Croston, LightGBM)
2. Load the tables into PostgreSQL with keys and indexes
3. Allocation: MILP against FIFO, FEFO, nearest and manual baselines
4. Cold-chain anomaly detection against the threshold baseline
5. Donor return model: logistic regression, then gradient boosting
6. Dashboard with KPIs and the decision log
7. Pilot with a real blood bank, with ethics approval, to confirm results on real data

## Team

**Prepared by:** Mariam Radwan · Yasmen Ahmed · Habiba Mohamed · Ola Ahmed · Salma Khaled · Mohamed Sherif
**Supervised by:** Dr. Mai Mohamed · Eng. Ismail Ahmed
Computer Science, Graduation Project 1, Nile University
