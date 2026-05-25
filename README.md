# Production Planning: MPS & MRP Automation

Python-based implementation of **Master Production Schedule (MPS)** and **Material Requirements Planning (MRP)** for a multi-level Bill of Materials (BOM) structure, with real-time order feasibility check and schedule update.

---

## Overview

This project automates the production planning process for 3 final products (A, B, C) and 7 sub-components (D, E, F, G, H, I, J) organized in a two-level BOM hierarchy. It supports both **Batch** and **Chasing** production strategies for MPS, and a **Chasing** strategy for MRP.

### BOM Structure

```
A (LT=1)                      B (LT=2)
├── D [2] (LT=1)              ├── E [2] (LT=1)
│   └── E [1] (LT=1)          ├── H [1] (LT=1)
│       └── F [3] (LT=1)      │   ├── F [2] (LT=1)
├── E [1] (LT=1)              │   └── I [2] (LT=1)
│   └── G [1] (LT=1)          └── F [1] (LT=1)
└── F [3] (LT=1)
                              C (LT=2)
                              ├── G [3] (LT=1)
                              ├── H [2] (LT=1)
                              │   ├── F [2] (LT=1)
                              │   └── I [2] (LT=1)
                              ├── F [1] (LT=1)
                              └── J [3] (LT=1)
```

---

## Features

- **MPS Batch**: lot size = max(Forecast, Orders); triggers replenishment when PIB < safety stock
- **MPS Chasing**: produces exactly what is needed each period, minimizing inventory
- **ATP Calculation**: computes Available-To-Promise quantities after MPS is finalized
- **Order Update**: evaluates feasibility of new orders against cumulative ATP and reschedules to the earliest feasible week if needed
- **Full MRP Explosion**: cascades planned order releases down the BOM using lead times and use quantities
- Supports components with **one parent** (`mrp_P1`) or **two parents** (`mrp_P2`)

---

## Project Structure

```
├── Final_Code.ipynb     # Main notebook: all functions + execution
├── data_input.xlsx      # Component info (safety stock, batch size, lead time, initial inventory)
├── a_input.xlsx         # MPS input for product A (Forecast, Orders, initial PIB)
├── b_input.xlsx         # MPS input for product B
├── c_input.xlsx         # MPS input for product C
└── mrp_input.xlsx       # Template form for MRP tables
```

---

## Requirements

```bash
pip install pandas openpyxl tabulate
```

Python 3.8+

---

## Planning Rules

| Rule | Detail |
|------|--------|
| MPS Strategy | Batch (A, B, C); Chasing also supported |
| MRP Strategy | Chasing (all components) |
| Safety Stock | 30 for all final products (A, B, C) |
| Batch size (MPS) | max(max(Forecast), max(Orders)) if not specified |
| Negative PIB / ATP | Floored to 0 |
| MPS trigger | PIB < safety\_stock |

---

## Key Functions

| Function | Description |
|----------|-------------|
| `MPS_Batch(data, safety_stock, lot_size)` | Computes MPS using Batch strategy |
| `MPS_Chasing(data)` | Computes MPS using Chasing strategy |
| `OrderUpdate(data, Order, Week)` | Updates schedule with new order; checks ATP feasibility |
| `mrp_P0(mrp_form, MPS, lead_time)` | MRP for final products (no parent) |
| `mrp_P1(mrp_form, MRP_parent, use_qty, inv, lt, ...)` | MRP for components with one parent |
| `mrp_P2(mrp_form, MRP_p1, MRP_p2, qty1, qty2, inv, lt, ...)` | MRP for components with two parents |

---

## Course

**Production Planning(IMEN333)** — Industrial & Management Engineering, Korea University
| 이름 | 학번 | 역할 |
|------|------|------|
| 류근호 | 2021170814 | 알고리즘 고안 및 코드 구현 |
| 이효준 | 2021170853 | PPT 작성 및 발표 |
