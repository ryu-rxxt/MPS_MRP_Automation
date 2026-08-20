# Production Planning MPS/MRP Calculation Project

**English** | [한국어](README.ko.md)

This educational project was developed for the Production Planning course (`IMEN333`) in the School of Industrial and Management Engineering at Korea University. It calculates the Master Production Schedule (MPS) and Available-to-Promise (ATP) for finished products A–C, then generates the Material Requirements Plan (MRP) for items A–J by exploding the Bill of Materials (BOM) defined in the code.

The root-level `Final_Code.ipynb` is the current runnable version. Its calculation logic and stored outputs are preserved, while the original personal Windows paths are replaced with the repository-relative `data/` path.

> This repository does not yet include any AI capability. A future AX toy project will use this code only as a legacy behavior baseline. Only a corrected engine that passes inventory-balance and ATP-invariant tests will be considered for calculation, while AI will be limited to structuring natural-language exception orders.

## Scope

- `MPS_Batch`: calculates MPS, Projected Inventory Balance (PIB), and ATP using the greater of Forecast and Orders as demand
- `MPS_Chasing`: provides period-by-period chase-production calculations
- `OrderUpdate`: evaluates an additional order using cumulative ATP and assigns it to the requested week or the earliest feasible later week
- `mrp_P0`, `mrp_P1`, and `mrp_P2`: expand MRP according to the number of parent items and usage quantities
- Default execution prints MPS for A–C and MRP for A–J
- Two additional-order examples are executed for product A

All A–C inputs currently use the Batch method (`Chasing = N`). When Batch is 0, the code uses the maximum value across Forecast and Orders for that item as the lot size.

## Planning Relationships Defined in the Code

```text
D = 2 × A
J = 3 × C
H = 1 × B + 2 × C
E = 2 × B + 1 × D
F = 3 × D + 2 × H
G = 1 × C + 3 × D
I = 2 × H
```

- Lead time: 1 week for A and D–J; 2 weeks for B and C
- Safety stock in the default inputs: 30 units each for A, B, and C
- Planning horizon: weeks 0–12

## How to Run

The repository was verified with Python 3.12.8 and the pinned package versions in `requirements.txt`.

```bash
git clone https://github.com/ryu-rxxt/IMEN333_Project.git
cd IMEN333_Project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Final_Code.ipynb
```

Run the notebook with the repository root as the working directory. All input workbooks must remain under `data/`.

## Repository Structure

```text
.
├── Final_Code.ipynb
├── data/
│   ├── data_input.xlsx
│   ├── a_input.xlsx
│   ├── b_input.xlsx
│   ├── c_input.xlsx
│   └── mrp_input.xlsx
├── archive/
│   ├── README.md
│   ├── README.ko.md
│   ├── pre_relative_path/
│   │   └── Final_Code_original_public.ipynb
│   └── submission_2023/
│       └── Final_Project_2023_public.zip
├── requirements.txt
├── README.md
└── README.ko.md
```

## Version Guide

| Version | Purpose | Key difference |
|---|---|---|
| Modified root version | Default runnable version | Uses the relative `Path("data")` path and the file set stored outside the 2023 submission archive |
| Public pre-relative-path archive | Snapshot for comparison with the path-adjusted version | Retains the calculation code and outputs while masking the personal absolute path |
| Public 2023 submission archive | Preserves the earlier submitted version | Uses A/B/C Batch values of 180/30/170 and an additional-order example of 150 units |

The modified root version and the 2023 submission version use different planning conditions. Do not mix their `data_input.xlsx` files and notebooks. Detailed provenance and original-file hashes are documented in [`archive/README.md`](archive/README.md).

The Excel cell values in the public copies match the original files. Unnecessary document metadata was removed for public release, and personal absolute paths in archived notebooks were masked. The unmodified source files used for this release are retained locally in `talkdrive.zip` and are not included in this repository.

## Reproducibility Check

On August 19, 2026, all 12 code cells in the modified root notebook were executed sequentially from the repository root. The resulting 25,769 characters of standard output matched the output stored in the notebook exactly.

This check confirms that the relative-path change and public metadata cleanup did not alter the legacy execution result. It does not independently prove that the stored planning result is correct.

## Known Limitations

- The project uses educational inputs and assumes infinite capacity. It does not model actual semiconductor-fab capacity, work in process (WIP), yield, process routes, turnaround time (TAT), or cost.
- The additional-order examples recalculate only product A's MPS and do not automatically recalculate downstream material requirements for D–J after the order change.
- The final item-name cell in `data_input.xlsx` is blank, and the notebook maps that row to J by its position.
- The notebook's stored output is a baseline for legacy behavior; function-level correctness and boundary conditions require separate verification.

### Confirmed Legacy Calculation Defects

- `mrp_P1` and `mrp_P2` can record Scheduled Receipts and Planned Receipts simultaneously when a shortage occurs at the beginning of the planning horizon, which breaks the inventory balance. This issue appears in week 1 for item F in the current stored output.
- `MPS_Chasing` calculates MPS from Forecast alone even when Orders exceed Forecast, so it may fail to produce the excess order demand.
- `OrderUpdate` does not stop after partially deducting ATP, so the same additional-order quantity may be deducted again from later ATP values.
- The first ATP summation range in `MPS_Batch` excludes the final period, and the branch used when week-1 Orders are zero may ignore later Orders.

These defects existed before the relative-path change. This public version preserves the original behavior and stored outputs instead of modifying the calculation logic.

## Contributions

Team roles and student IDs are listed below.

| Name | Student ID | Contribution |
|---|---:|---|
| 류근호 | 2021170814 | Algorithm design and code implementation |
| 이효준 | 2021170853 | Presentation preparation and delivery |
