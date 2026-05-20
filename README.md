Climate Prognostics: UK Agriculture Yield Prediction
Overview

A comprehensive machine learning research project analyzing 70 years of UK climate data (1950-2020) to predict crop yields and understand climate change impacts on agriculture. Built advanced predictive models combining climate, agricultural, and fertilizer datasets from government sources.

---
Project Objectives

✅ Analyze long-term climate trends across the UK over 70 years  
✅ Identify climate change patterns affecting agriculture  
✅ Build ML models to predict crop yields (wheat, barley, oats)  
✅ Quantify relationships between climate variables and agricultural productivity  
✅ Provide insights for agricultural adaptation strategies

---

Key Achievements
Climate Analysis

70 years of data from 36 UK weather stations (1950-2020)
Temperature trend: 1.1°C warming from 1961-2020 baseline
Peak temperature: 40°C recorded in 2022 (unprecedented)
Rainfall patterns: Generally increasing with high variability
Sunshine hours: Increasing trend particularly in England & Wales

Predictive Modeling

Crop	Best Model	R² Score	MAE	Accuracy
Wheat	Random Forest (Tuned)	0.953	54.77	95.3%
Barley	Linear Regression	0.989	42.68	98.9%
Oats	SVM (Tuned)	0.956	16.43	95.6%

Data Integration

3 government datasets seamlessly integrated:
Met Office: UK Climate Projections (27,546 records)
DEFRA: Agricultural data (1866-2022)
DEFRA: Fertilizer usage (1966-2020)
Final dataset: 220 annual datapoints across 3 UK regions
Visualizations
20+ Tableau dashboards showing climate trends
Geographic maps of temperature variation
Time-series analysis of rainfall patterns
Crop yield correlations with climatic variables
Extreme weather event tracking by decade

---
Technologies & Tools
```
Data Processing:    Python 3.10, Pandas, NumPy, SciPy
Machine Learning:   Scikit-learn, Statistical Modeling
Visualization:      Tableau 2023.1, Matplotlib, Seaborn
Environment:        Google Colab (Jupyter Notebooks)
Data Sources:       Government APIs, CSV datasets
Version Control:    Git, GitHub
```
---
Dataset Details

Data Sources
Dataset	Source	Coverage	Records
Climate Data	Met Office	1950-2020	27,546
Agricultural Yields	DEFRA	1866-2022	Multiple
Fertilizer Usage	DEFRA	1966-2020	Multiple

Key Variables
Climate: Temperature (max/min), Rainfall, Sunshine hours, Air frost days
Agriculture: Wheat area, Barley area, Oats area (in thousand hectares)
Fertilizers: Nitrogen, Phosphate, Potash (in kilotonnes)
Geography: England & Wales, Scotland, Northern Ireland

---
Methodology

CRISP-DM Framework
The project follows the Cross-Industry Standard Process for Data Mining:
Business Understanding → Define climate-agriculture relationship
Data Understanding → Explore 70 years of climate patterns
Data Preparation → Clean, integrate, and transform datasets
Modeling → Train 3 ML algorithms with hyperparameter tuning
Evaluation → Validate using R², MAE, cross-validation
Deployment → Publish research findings and insights
Machine Learning Algorithms
Linear Regression (LR)
Simple, interpretable baseline model
Best for: Barley (R² = 0.989, MAE = 42.68)
Advantages: Fast, transparent coefficients
Random Forest (RF)
Ensemble method, reduces overfitting
Best for: Wheat (R² = 0.953, MAE = 54.77)
Advantages: Feature importance rankings
Support Vector Regression (SVR)
Non-linear kernel trick for complex relationships
Best for: Oats (R² = 0.956, MAE = 16.43)
Advantages: Robust to outliers, handles high dimensions

---
Key Findings
Climate Trends
Temperature Rise: Consistent warming with acceleration post-1990s  
Rainfall Variability: Increased annual variability, 2000 peak (1374 mm)  
Sunshine: Increasing hours particularly in England  
Extreme Events: Escalating frequency in 1980s-1990s, decline in 2000s

Agricultural Impacts
🌾 Wheat: Resilient until 2014 decline; gradual shift in growing patterns  
🌾 Barley: Sharp decline post-1980s; sensitive to sunshine hours  
🌾 Oats: Dramatic decrease since 1950; vulnerable to climate shifts
Regional Variations
England & Wales: Highest variability, most extreme events
Scotland: Moderate climate stability, consistent rainfall
Northern Ireland: Lowest sunshine, highest air frost days

---
Research Highlights
✨ Novel Integration: Combined 3 disparate government datasets (1950-2020)  
✨ Robust Modeling: Compared 3 algorithms, achieved up to 98.9% accuracy  
✨ Statistical Rigor: PCA, hyperparameter tuning, cross-validation  
✨ Comprehensive Analysis: 80-page thesis with 20+ visualizations  
✨ Actionable Insights: Climate adaptation strategies for UK agriculture

---
Project Structure
```
climate-prognostics-uk-agriculture/
├── README.md                          # This file
├── THESIS.pdf                         # Complete research thesis (80 pages)
├── requirements.txt                   # Python dependencies
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_eda_climate_analysis.ipynb
│   ├── 03_ml_models_training.ipynb
│   ├── 04_results_evaluation.ipynb
│   └── 05_visualizations.ipynb
│
├── data/
│   ├── raw/
│   │   ├── met_office_climate_data.csv
│   │   ├── defra_agricultural_data.csv
│   │   └── defra_fertilizer_usage.csv
│   ├── processed/
│   │   ├── integrated_dataset.csv
│   │   └── scaled_features.csv
│   └── README.md                      # Data documentation
│
├── models/
│   ├── linear_regression_wheat.pkl
│   ├── random_forest_wheat.pkl
│   └── svr_oats.pkl
│
├── visualizations/
│   ├── climate_trends_maps/
│   ├── crop_yield_analysis/
│   ├── correlation_heatmaps/
│   └── model_performance_plots/
│
└── reports/
    ├── RAJALEKSHMY_RAMANATHAN_12878930_2022-23.pdf
    ├── climate_analysis_report.md
    └── model_evaluation_results.md
```
---
Thesis Information
Title:  
Climate Prognostics: Enhancing Predictions of Agriculture Yield in Changing Climate in the UK through Machine Learning
Author: Rajalekshmy Ramanathan  
Student ID: 12878930  
University: Coventry University  
Faculty: Engineering, Environment and Computing  
Degree: MSc. Data Science (7150CEM)  
Supervisors: Dr. Soroush Abolfathi, Dr. Alireza Daneshkhah  
Submission Date: 08/08/2023  
Ethics Approval: P158650

---
---
📈 Project Status
✅ Completed: August 2023  
✅ Thesis Approved: Coventry University  
✅ Ethics Certified: Reference P158650  
✅ Ready for: Portfolio & Academic Reference

---
Last Updated: 2024  
Repository: github.com/rj-1211/climate-prognostics-uk-agriculture

---
This project represents 15 weeks of intensive research, data analysis, and machine learning implementation to understand the complex relationship between climate change and agricultural productivity in the United Kingdom.
🌍 Making data-driven insights for sustainable agriculture.
