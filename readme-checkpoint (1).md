# uidai_hackthon_2026
AADHAR ENROLLMENT,BIOMETRIC,DEMOGRAPHIC Analysis for Indian States

# Indian States AADHAR ENROLLMENT,BIOMETRIC,DEMOGRAPHIC Analysis

## Project Overview

This project analyzes Aadhaar enrollment data for 2025 to uncover demographic, geographic, and biometric trends across India. The goal is to move beyond basic counts and provide decision‑grade insights that can help identify enrollment gaps, age‑group coverage issues, and regional disparities.

## Datasets Used
The analysis is based on three aggregated datasets that we create at first, each focusing on a different dimension of Aadhaar enrollment:

1. **totalenrollments.xls**

Purpose: Overall enrollment volume analysis
Key Columns:
Date,State,District,Pincode,Age Total Enrollments
**What this dataset answers:**
**How enrollment volume changes over time**
 **Which states and districts drive the majority of enrollments**

**2. total_demographics.xls**

Purpose: Age‑wise demographic coverage analysis
Key Columns:
Date,State,District,Age Group (0–5, 5–17, 18+)Enrollment Counts by Age

**What this dataset answers:**
**Whether Aadhaar coverage is skewed toward adults**
**Gaps in child (0–5) and adolescent (5–17) enrollment**

**3. total_biometric.xls**

Purpose: Biometric capture analysis
Key Columns:Date,State,District,Biometric Type,Count

**What this dataset answers:**
**Trends in biometric capture volume**
**Regions with unusually low or high biometric records**

## Key Findings

**Adult (18+) enrollments dominate total Aadhaar coverage, indicating delayed child enrollment in many states.**
**A small number of states contribute a disproportionately high share of enrollments.**
**Several districts show biometric capture inconsistencies, suggesting operational or reporting issues.**
**Enrollment density varies widely across pincodes within the same district, pointing to accessibility gaps.**


## Tools & Technologies
**Python (Pandas, NumPy)**
**Data Visualization (Matplotlib / Seaborn / Power BI – depending on notebook)**
**Jupyter Notebook for analysis**


## Repository Structure
├── data/
| ├──enrollment_data 0 to 5lac.csv
| ├──enrollment_data 5 to 10lac.csv
| ├──enrollment_data 10 to 10.06.csv
│    ├── totalenrollments.xls
|
|
| ├──demographics_data 0 to 5 lac.csv
| ├──demographics_data 5 to 10lac.csv
| ├──demographics_data 10 to 15lac.csv 
│     ├── total_demographics.xls
|
|
| ├──biometric_data 0 to 5 lac.csv
| ├──biometric_data 5 to 10lac.csv
| ├──biometric_data 10 to 15 lac.csv
| ├──biometric_data 15 to 20lac.csv
│     ├──total_biometric.xls
│
├── notebooks/
│ ├── 01_data_cleaning.ipynb
│ ├── 02_enrollment_analysis.ipynb
│ ├── 03_demographic_analysis.ipynb
│ └── 04_biometric_analysis.ipynb
│
├── visuals/
│ └── charts & dashboards
│
└── README.md


## Conclusions

the findings suggest that Aadhaar enrollment challenges in 2025 are not driven by demand alone, but by accessibility, regional execution, and age-targeted outreach gaps. Addressing these issues would require focused enrollment drives for children, district-level monitoring, and better alignment between demographic and biometric processes.

## Future Enhancements

1. Population‑adjusted enrollment ratios
2. Geo‑spatial mapping at pincode level
3. Month‑over‑month anomaly detection
4. Policy‑driven KPI dashboards


## Further Information

For more detailed information, please refer to the full report (Report.docx).
