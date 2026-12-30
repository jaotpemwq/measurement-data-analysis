# Measurement Data Analysis (Petrochemical Process Sensors)

Exploratory data analysis, data quality audit, and outlier detection on a petrochemical sensor dataset using **Python**, **Pandas**, **NumPy**, and **Matplotlib**.

## Project Overview

This project combines basic Python data analysis with chemical and process engineering concepts. Instead of blindly removing outliers, unusual measurements are **flagged** so they can be investigated for potential equipment or sensor issues.

## Dataset

* **Source:** *Petrochemical Process Optimization & Maintenance* (Kaggle)
* **Size:** 10,000 rows × 16 columns (~2.79 MB raw)
* **Time range:** `2020-01-01 00:00:00` to `2024-07-24 12:00:00` (regular 4-hour intervals)
* **Format note:** The downloaded file used an `.xls` extension, but its content is UTF-8 CSV with BOM. It was renamed to `.csv` and loaded with `encoding="utf-8-sig"`.
* **Synthetic nature:** Group averages across units (`80.00–80.38 t` yield) and catalyst types (`80.11–80.27 t` yield) are nearly identical, and monthly mean ambient temperature stays within `19.61–21.66 °C` with no seasonal trend.

## Data Quality Audit

| Check | Result |
| --- | --- |
| Missing values (`NaN` / `NaT`) | 0 across all 16 columns |
| Full duplicate rows | 0 |
| Duplicate timestamps | 0 |
| Sampling continuity | 9,999 uniform intervals of `4 hours` |

## Key Findings

1. **Vibration threshold at `6.5 mm/s`:** Above this level (`2,468` readings, `24.68%`), `Sensor_Health_Index` drops sharply from range `[0.70, 1.00]` (mean `0.851`) to `[0.56, 0.80]` (mean `0.682`, `-19.9%`).
   * Average `Product_Yield_Tons` drops from `84.36 t` to `67.58 t` (`-19.9%`).
   * Average `Energy_Intensity` rises from `2.72` to `3.38 GJ/t` (`+24.4%`); median rises from `2.67` to `3.32 GJ/t`.
2. **Exact process formulas detected:**
   * `Product_Yield_Tons = 0.18 × Feedstock_Flow_m3h × Sensor_Health_Index` (max residual `2.84e-14`)
   * `Energy_Intensity = (3.6 × Electricity_MWh + 0.035 × Natural_Gas_m3h) / Product_Yield_Tons` (max residual `1.78e-15`; unit inferred as `GJ/t`)
3. **Catalyst aging drift:** Mean natural gas consumption increases across catalyst age quartiles from `4,031.76 m³/h` (`1–89 days`) to `4,158.92 m³/h` (`274–364 days`).

## Outlier Detection (NumPy)

Outliers were detected using two methods (**IQR `1.5×` rule** and **Z-score `|z| > 3` with `ddof=1`**) and saved as boolean flags in `data/processed/petrochemical_flagged.csv` (`10,000 × 30`). The remaining 8 numeric columns had `0` outliers under both methods.

| Column | IQR Bounds | IQR Outliers | Z-Score Outliers |
| --- | --- | ---: | ---: |
| `Energy_Intensity` | `[1.20, 4.49]` | 151 (1.51%) | 75 (0.75%) |
| `Reactor_Temp_C` | `[712.73, 926.45]` | 87 (0.87%) | 27 (0.27%) |
| `Reactor_Pressure_Bar` | `[23.87, 40.09]` | 63 (0.63%) | 23 (0.23%) |
| `Feedstock_Flow_m3h` | `[388.27, 713.52]` | 57 (0.57%) | 26 (0.26%) |
| `Product_Yield_Tons` | `[40.72, 119.22]` | 40 (0.40%) | 20 (0.20%) |

Overall, **368 unique rows (3.68%)** have at least one IQR outlier and **162 rows (1.62%)** have at least one Z-score outlier. Among the 151 `Energy_Intensity` IQR outliers (all above `4.49 GJ/t`), **85.4%** occur when vibration exceeds `6.5 mm/s` (compared to `23.7%` in normal rows).

## Visualizations

### 1. Vibration Level vs. Sensor Health Index
![Vibration Level vs. Sensor Health Index](images/01_vibration_vs_sensor_health.png)

### 2. Energy Intensity Distribution & IQR Threshold
![Distribution of Energy Intensity](images/02_energy_intensity_histogram.png)

### 3. Energy Intensity: Normal vs. High Vibration
![Energy Intensity Boxplot](images/03_energy_by_vibration_boxplot.png)

## Project Structure

```text
measurement-data-analysis/
├── data/
│   ├── raw/
│   │   └── petrochemical_advanced_data.csv
│   └── processed/
│       └── petrochemical_flagged.csv
├── notebooks/
│   └── analysis.ipynb
├── images/
│   ├── 01_vibration_vs_sensor_health.png
│   ├── 02_energy_intensity_histogram.png
│   └── 03_energy_by_vibration_boxplot.png
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open `notebooks/analysis.ipynb` in VS Code or Jupyter, select the `.venv` Python kernel, and run all cells from top to bottom.
