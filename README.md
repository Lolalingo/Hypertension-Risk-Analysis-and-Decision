# Hypertension Risk Analysis and Clinical Decision Support

### MSc Data Science & Analytics Project

This project investigates demographic, anthropometric, lifestyle, and cardiometabolic factors associated with hypertension using an anonymised primary care dataset containing 5,000 patient records.

The study combines exploratory data analysis (EDA), clinical feature engineering, statistical testing, correlation analysis, and a Streamlit-based clinical decision-support application to provide data-driven insights into hypertension risk within a primary care setting.

---

## Project Overview

Hypertension remains one of the leading risk factors for cardiovascular disease worldwide and is strongly associated with stroke, heart failure, chronic kidney disease, and premature mortality. Early identification of modifiable and non-modifiable risk factors is therefore essential for effective prevention and management.

This project explores the relationships between patient demographics, body composition, lifestyle behaviours, haemodynamic measurements, and clinical biomarkers to identify patterns associated with hypertension prevalence. In addition to exploratory analytics, an interactive Streamlit application was developed to support clinical decision-making and population health exploration.

---

## Research Objectives

The project addresses four key research themes:

### 1. Vascular Ageing and Haemodynamic Risk
- Investigate the relationship between age and hypertension prevalence.
- Examine the value of derived haemodynamic measures such as Pulse Pressure (PP) and Mean Arterial Pressure (MAP).

### 2. Demographic and Anthropometric Influences
- Evaluate the relationship between BMI, waist circumference, and hypertension.
- Assess whether central obesity provides additional risk information beyond BMI alone.

### 3. Modifiable Lifestyle Exposures
- Explore the influence of dietary salt intake, physical activity, sleep duration, smoking status, and alcohol consumption on hypertension prevalence.

### 4. Cardiometabolic and End-Organ Biomarkers
- Investigate the association between fasting glucose, cholesterol, creatinine, and hypertension status.

---

## Dataset Description

The dataset contains 5,000 anonymised primary care patient records and includes:

### Demographic Variables
- Age
- Gender

### Anthropometric Variables
- Body Mass Index (BMI)
- Waist Circumference

### Lifestyle Variables
- Physical Activity Level
- Dietary Salt Intake
- Sleep Duration
- Alcohol Consumption
- Smoking Status

### Clinical and Laboratory Variables
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Fasting Glucose
- Cholesterol
- Creatinine

### Outcome Variable
- Hypertension Status

---

## Data Preparation and Preprocessing

Preprocessing focused on maximising data quality while preserving clinical interpretability.

Key preprocessing activities included:

- Missing-value assessment and reporting
- Duplicate record assessment
- Numerical range validation
- Ordinal encoding of ranked categorical variables
- Missing-category engineering for alcohol consumption
- Clinical feature engineering

To preserve exploratory integrity, physiological measurements remained in their original units and no scaling or normalisation was applied.

---

## Clinical Feature Engineering

Several clinically meaningful variables were derived from raw blood pressure measurements.

### Pulse Pressure (PP)

```text
PP = Systolic BP − Diastolic BP
```

### Mean Arterial Pressure (MAP)

```text
MAP = Diastolic BP + (PP / 3)
```

### Blood Pressure Classification

Patients were categorised into guideline-based blood pressure stages informed by contemporary cardiovascular recommendations.

---

## Exploratory Data Analysis

The analysis examined:

- Hypertension prevalence across demographic groups
- Age-related vascular and haemodynamic changes
- Obesity and central adiposity risk
- Lifestyle risk-factor patterns
- Cardiometabolic biomarker distributions
- Multivariate interactions between risk factors
- Population-level prevalence trends

A range of visualisations was used, including:

- Distribution plots
- Box plots
- Bar charts
- Clinical risk matrices
- Heatmaps
- Correlation matrices

---

## Correlation Analysis

A Spearman correlation matrix was developed to investigate monotonic relationships among key clinical variables, including:

- Age
- BMI
- Waist Circumference
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Pulse Pressure
- Mean Arterial Pressure
- Fasting Glucose
- Cholesterol
- Creatinine

This analysis provided insight into the interconnected nature of haemodynamic, anthropometric, metabolic, and renal health indicators.

---

## Statistical Analysis

### Chi-Square Test of Independence

Used to evaluate relationships between hypertension status and categorical variables, including:

- BMI Category
- Waist Circumference Category
- Physical Activity Level
- Dietary Salt Intake

### Mann-Whitney U Test

Used to compare biomarker distributions between hypertensive and non-hypertensive patient groups.

### Effect Size Analysis

Practical significance was assessed using:

- Cramér's V
- Rank-Biserial Correlation

---

## Streamlit Clinical Decision-Support Application

To complement the analytical findings, an interactive Streamlit application was developed for the exploration of hypertension-related risk factors.

### Key Features

- Interactive population-health dashboards
- Risk-factor exploration and filtering
- Haemodynamic visualisations
- Lifestyle intervention scenario exploration
- Clinical reporting functionality
- Governance and disclaimer controls

### Intended Users

- General Practitioners (GPs)
- Practice Nurses
- Clinical Leads
- Healthcare Analytics Teams

### Disclaimer

This application is intended for educational and decision-support purposes only and does not provide clinical diagnoses or predictive medical recommendations.

---

## Key Findings

The analysis identified several important trends:

- Hypertension prevalence increases substantially with age.
- Pulse Pressure and Mean Arterial Pressure provide valuable insight into vascular ageing and cardiovascular burden.
- Increasing BMI and waist circumference are strongly associated with hypertension prevalence.
- High dietary salt intake and low physical activity are major modifiable risk factors.
- Hypertension is associated with less favourable metabolic and renal biomarker profiles.
- Hypertension risk is influenced by multiple interconnected physiological, behavioural, and cardiometabolic factors rather than any single determinant.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- Seaborn
- Matplotlib
- SciPy
- Streamlit
- ReportLab

---

## Repository Structure

```text
├── app.py
├── Hypertension_Risk_Analysis.ipynb
├── requirements.txt
├── data/
├── reports/
└── README.md
```

---

## Author

**Oluwadamilola Babalola**

MSc Data Science & Analytics  
Cardiff Metropolitan University


