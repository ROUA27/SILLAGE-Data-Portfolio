# SILLAGE — Data Science Portfolio

Individual academic experiments developed after the HETIC × Givaudan Hackathon, December 2026.

This portfolio extends the collective SILLAGE project with focused, reproducible notebooks on data quality, time-series exploration and algorithm validation. The notebooks are written in French for the Data course.

## Notebooks

| Experiment | View results | Run online |
|---|---|---|
| 01 — Exploratory data analysis and quality control | [GitHub](01_Exploration_Donnees.ipynb) | [Google Colab](https://colab.research.google.com/github/ROUA27/SILLAGE-Data-Portfolio/blob/main/01_Exploration_Donnees.ipynb) |
| 02 — Statistical detector testing and improvement | [GitHub](02_Tests_et_Amelioration_M1.ipynb) | [Google Colab](https://colab.research.google.com/github/ROUA27/SILLAGE-Data-Portfolio/blob/main/02_Tests_et_Amelioration_M1.ipynb) |

### 01 — Understand the data before forecasting

- Quality audit of 724 concept–market series.
- Exploration of 1,316 historical observations across 14 series.
- Moving averages, temporal visualizations, and simplified quality rules.
- Comparison with the original project audit.

### 02 — Test and improve the M1 emergence detector

- Nine controlled algorithmic tests, including boundary cases and temporal leakage checks.
- Sensitivity analysis across nine statistical threshold combinations.
- Defensive input validation and a non-regression check.

## Reproduce the experiments

The notebooks include their input extracts and saved outputs. Install Python, Jupyter, NumPy, pandas and Matplotlib, then restart the kernel and run all cells in order. Alternatively, open the notebooks in Colab.

```bash
pip install -r requirements.txt
jupyter lab
```

## Scientific scope

The real observations originate from the collective GT150 dataset. Google Trends indices are relative and retrospectively normalized, not sales or market shares. Synthetic scenarios in the second notebook are controlled tests, not training data. The threshold sensitivity experiment does not establish an optimal threshold without independent reference labels. The proposed defensive validation is a notebook experiment, not a change to the collective production code.

## Original project and attribution

[SILLAGE — HETIC × Givaudan, Group 22](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia)

The collective project is the source of the GT150 extracts and original M1 detector. This repository documents complementary individual coursework; it does not claim individual ownership of the collective project. No additional license is granted over third-party or collective materials.
