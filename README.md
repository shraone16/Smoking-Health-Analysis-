# Smoking and Health Analysis Dashboard (Power BI)

An interactive Microsoft Power BI healthcare analytics project developed for **Sapphire IQ** to explore patient smoking habits, blood pressure risk tiers, cholesterol levels, organ-level records, and estimated smoking exposure across demographics[cite: 1, 2, 3].

> **Disclaimer:** This report is intended for educational and exploratory analysis only. It does not establish medical diagnoses or prove that smoking causes specific health conditions[cite: 1].

---

## Dataset Overview

- **Source File:** `Smoking_Health_Analysis.xlsx` (sheet: `Smoking_Health_Analysis`)[cite: 1, 2, 3]
- **Records:** 10,000 patients (`Patient_ID` from `PT00001` to `PT00015`+, 15 columns)[cite: 1, 2, 3]
- **Key Fields:** `Age`, `Gender`, `Region`, `Diagnosis_Date`, `Smoking_Status`, `Cigarettes_Per_Day`, `Years_Smoking`, `Diagnosed_Organ`, `Health_Condition`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, `Resting_Heart_Rate_bpm`[cite: 1, 2, 3]

---

## Project Objectives & Key Results

### Objective 1: Overall Patient Health KPIs
- **Total Patients:** 10,000
- **Current Smokers:** 3,015
- **Patients with Organ Record:** 7,227 (excluding `"No Recorded Organ Condition"`)
- **Patients with Health Condition:** 5,772 (excluding `"No Diagnosed Condition"`)[cite: 2]

### Objective 2: DAX Calculated Columns
- **Age Group:** Grouped into `18-29`, `30-44`, `45-59`, and `60+` (with numeric sort support)[cite: 2]
- **BP Risk Category:** Classified from `Systolic_BP_mmHg` and `Diastolic_BP_mmHg` into `Lower Range` (2,500), `Elevated` (5,053), and `High` (2,447)[cite: 2]

### Objective 3: Smoking Patterns & Health Indicators
- Average cigarettes per day by smoking status (`Current Smoker` ~17.11; `Former Smoker` and `Never Smoked` at 0)[cite: 3]
- Organ-wise health condition distribution across `Lungs`, `Heart`, `Liver`, `Kidneys`, and unrecorded categories[cite: 3]
- Smoking status share (`Never Smoked` 42.6%, `Current Smoker` 30.1%, `Former Smoker` 27.2%)[cite: 3]
- Average total cholesterol compared across `Lower Range` (~195.35 mg/dL), `Elevated` (~197.18 mg/dL), and `High` (~197.87 mg/dL) BP risk tiers[cite: 2, 3]

### Objective 4: Demographics & Estimated Smoking Exposure
- Current smokers by age group: `18-29` (508), `30-44` (668), `45-59` (715), and `60+` (1,124)[cite: 2, 3]
- Recorded health conditions mapped across derived smoking exposure levels (`None`, `Low`, `Moderate`, `High` based on pack-years)[cite: 3]

---

## DAX Reference

### Measures
```dax
Total Patients = DISTINCTCOUNT(Smoking_Health_Analysis[Patient_ID])

Current Smokers =
CALCULATE(
    DISTINCTCOUNT(Smoking_Health_Analysis[Patient_ID]),
    Smoking_Health_Analysis[Smoking_Status] = "Current Smoker"
)

Patients with Organ Record =
CALCULATE(
    DISTINCTCOUNT(Smoking_Health_Analysis[Patient_ID]),
    Smoking_Health_Analysis[Diagnosed_Organ] <> "No Recorded Organ Condition"
)

Patients with Health Condition =
CALCULATE(
    DISTINCTCOUNT(Smoking_Health_Analysis[Patient_ID]),
    Smoking_Health_Analysis[Health_Condition] <> "No Diagnosed Condition"
)

Avg Cigarettes Per Day = AVERAGE(Smoking_Health_Analysis[Cigarettes_Per_Day])

Avg Cholesterol = AVERAGE(Smoking_Health_Analysis[Total_Cholesterol_mg_dL])
