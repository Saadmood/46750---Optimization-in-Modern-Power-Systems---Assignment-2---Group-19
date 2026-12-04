# 46750 — Optimization in Modern Power Systems, Assignment 2

Group 19 — report repository.

## Report

`main.tex` is the entry point; compile from the repository root with a TeX Live installation containing the packages listed in its preamble:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

The LaTeX source for each question is under `sources/`; `figures/` contains the report figures. Supplementary Q1 tables are in `sources/Q1_Appendix.tex`, included through `sources/Appendix.tex`. Do not edit the other questions when revising Q1.

## Numerical code and reproduction

This repository currently contains the report and figures, **not the final Python source or assignment input data**. The report can be compiled independently, but the numerical results cannot be regenerated from this checkout alone. Include the final code archive in the submission and keep its README alongside the executable scripts. The instructions below document the Q1 workflow and must be checked against the actual submitted code archive before submission; they are not a claim that the scripts are available in this repository.

### Environment for Q1

Python 3, NumPy, Gurobi (`gurobipy` with a valid license), Plotly and pandas for plots; Kaleido if using Plotly's static image export. Use the original course-provided `data/` inputs and `src/data_loader.py`; load `load_community("base", day="d1")`. Change contract terms in memory, not in the supplied JSON files. Install dependencies from the final package's requirements file if available.

### Q1 implementation map (verify names in final code package)

| Component | Q1 script/function used during development |
|---|---|
| Input data | `data_loader.py`, `load_community` |
| Appliance constraints | `q1_model.py`, `add_appliances` |
| Reference and individual dispatch | `q1_model.py`, `solve_individual` (without/with contract) |
| Centralized dispatch, meter cost, balance duals | `q1_model.py`, `solve_community` |
| Discount, capacity and penalty sweeps; break-even refinement | `q1_model_sensitivity_analysis.py` |
| Member settlement, IR, budget balance, validation and load redistribution | `q1_settlement.py` |
| Figures | `q1_figures.py` / final plotting script |

From the final code package's root, the intended script commands (if the files are under `src/` and have runnable entry points) are:

```sh
python src/q1_model.py
python src/q1_model_sensitivity_analysis.py
python src/q1_settlement.py
python src/q1_figures.py
```

Verify these paths and entry points against the actual final package; replace with the tested commands if different. Q2 and Q3 must likewise have their own tested reproduction commands in the final code README. No final numerical execution was performed from this report-only repository.

### Q1 checks and expected base-case results

- R: 398.24 DKK/day; I: 480.13 DKK/day; C: 372.16 DKK/day.
- Peak imports: R 27.60 kW, I 11.08 kW, C 9.39 kW; aggregate exceedance: R 66.30 kWh, I 4.29 kWh, C zero (reported precision).
- Base contract: discount 0.75, penalty 10 DKK/kWh, cap 9.39 kW.
- Dual settlement: 342.77 DKK/day net receipts, 179.00 DKK/day external meter cost, 163.77 DKK/day surplus; IR against R: 3/16, against I: 8/16.
- Constraint residuals, objective reconstruction, exceedance definitions, settlement identity and centralized limit case are checked in Q1 validation.
- LP optima can be nonunique. Compare objective values and feasibility within appropriate tolerances; check the selected dispatch and dual-price results against the actual reported figures.

### Before submitting

Include the actual source code, input data, environment/requirements and verified one-command-per-experiment instructions for all three questions. Run the final scripts and compare their outputs with the report; compile the PDF and inspect figures, table widths and references. Do not include solver license keys, credentials or private environment files. Ensure the participation table and AI disclosure reflect the group's actual contributions.
