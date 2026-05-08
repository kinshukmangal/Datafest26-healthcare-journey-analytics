# DataFest 2026 — Healthcare Journey Analytics & Predictive Modeling

## Overview
This project was developed for DataFest 2026 and focuses on analyzing large-scale healthcare encounter data to understand what defines a “good” versus “bad” patient journey. The project combines healthcare analytics, statistical modeling, machine learning, geospatial analysis, and data visualization to study how fragmentation, escalation patterns, and Social Determinants of Health (SDOH) influence patient experiences over time.

The analysis transformed over **7.6 million healthcare encounters** into **2.71 million longitudinal patient journeys** to analyze continuity of care, healthcare utilization, and adverse care pathways.

---

# Research Question

### What defines a “bad” patient journey, and what factors influence adverse healthcare experiences?

This project explored:
- Care fragmentation
- Delays in care continuity
- ED / inpatient escalation
- Social Determinants of Health (SDOH)
- Geographic healthcare risk patterns
- Predictive modeling of adverse journeys

---

# Dataset Summary

The project integrated multiple healthcare datasets including:
- Patient encounters
- Diagnosis information
- Provider metadata
- Department-level information
- Geographic and census-level features
- Social Determinants of Health (SDOH)

### Scale
- 7.6M+ healthcare encounters
- 2.71M patient journeys
- 348K+ unique patients
- 20K+ diagnoses

---

# Methodology

## 1. Journey Construction
Encounter-level healthcare data was transformed into longitudinal patient journeys to study continuity of care and healthcare pathways over time.

## 2. Defining “Bad Journeys”
A data-driven framework was developed using non-parametric statistical thresholds based on:
- Long care gaps
- Provider fragmentation
- ED/inpatient escalation

## 3. Statistical Analysis
Performed:
- Exploratory Data Analysis (EDA)
- Hypothesis Testing
- Chi-Square Tests
- Distribution Analysis
- Geospatial Risk Analysis

## 4. Machine Learning
Built predictive models to identify key drivers of adverse patient journeys:
- Logistic Regression
- XGBoost

## 5. Visualization & Storytelling
Developed visualizations including:
- Patient journey timelines
- Geospatial healthcare risk maps
- Feature importance analyses
- Care pathway visualizations

---

# Key Findings

- Care fragmentation emerged as the strongest predictor of adverse patient journeys.
- ED utilization showed strong association with bad healthcare experiences.
- SDOH factors amplified risk within vulnerable patient groups.
- XGBoost achieved strong predictive performance with an AUC of 0.93.
- Geographic clusters of elevated healthcare risk were identified.

---

# Technologies Used

## Programming & Analysis
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Statsmodels

## Visualization
- Matplotlib
- Seaborn
- Folium
- Tableau
- Power BI

## Statistical & ML Techniques
- Logistic Regression
- Feature Engineering
- Hypothesis Testing
- Classification Modeling
- Predictive Modeling
- Geospatial Analysis

---

# Repository Contents

- `DataFest26.ipynb` → Full analysis notebook
- `DataFest26_Presentation.pptx` → Competition presentation
- `DataFest26_Presentation.pdf` → Exported presentation version

---

# Future Improvements

Potential future directions include:
- Survival Analysis
- Causal Inference
- Policy Simulation
- Healthcare Outcome Validation
- Time-to-event modeling
- Advanced patient risk stratification

---

# Notes

This project was created for educational and analytical purposes as part of DataFest 2026.

The original healthcare datasets are not included in this repository due to privacy and data governance considerations.

AI tools were used in a limited advisory capacity for readability, presentation refinement, and cover image generation.
