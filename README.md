# Montgomery County Crime Data: Exploratory Data Analysis (2016–2026)

An end-to-end exploratory data analysis (EDA) and data-quality audit of **508,106 crime incident records** from Montgomery County (2016–2026), built using **Python, Pandas, NumPy, and Plotly**.

## What This Project Is About
Before making any big conclusions from data, we have to check if the data itself can be trusted. In this project, I explored a large multi-year crime dataset using a **non-destructive auditing approach**—meaning I inspected anomalies, missing values, and recording quirks carefully without blindly deleting important context.

## Key Findings
* **Data Quality & Timestamp Quirks:** Around **4.85%** of records had invalid `(0.0, 0.0)` coordinates, and an apparent "midnight spike" at hour `0` turned out to be heavily influenced by `00:00:00` default timestamps and date mismatches.
* **Macro Trends Over Time:** Recorded incidents dropped sharply around **April 2020 (~27%)**, rebounded in **2022 (+8.68%)**, and dipped again in **2025 (-5.57%)**.
* **Shifting Offence Patterns:** A small group of offence categories accounts for over **80%** of all records. Between **2017 and 2025**, **Shoplifting** climbed from **#7 to #2**, while **Drug/Narcotic Violations** moved from **#2 to #14**.
* **Geographic Concentration:** Among recognised police districts, **Silver Spring (3D)** accounted for **21.00%** of records.

## Visual Highlights

![workflow_diagram](assets/workflow_diagram.jpg)
![Monthly_Distribution_of_Reported_Crime_Incidents_Heatmap](assets/Monthly_Distribution_of_Reported_Crime_Incidents_Heatmap.png)
![Hourly_Distribution_of_Crime_Incidents](assets/Hourly_Distribution_of_Crime_Incidents.png)
![Flow_of_Reported_Crime_Incidents_Across_Place_Types](assets/Flow_of_Reported_Crime_Incidents_Across_Place_Types.png)

## What's Inside This Repository
* `notebooks/` — Jupyter Notebook containing data inspection, cleaning checks, and exploratory visualisations.
* `reports/` — Full written EDA report (PDF) detailing methodology, findings, and limitations.
* `assets/` — Exported chart images for quick viewing.
* `requirements.txt` — Python libraries needed to run the notebook.

## Data Source & How to Run
1. Download the dataset from the **Montgomery County Open Data Portal** and place it locally (large raw `.csv` files are excluded via `.gitignore`).
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
