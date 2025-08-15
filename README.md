# Aerospace Shim Gap Prediction

## Overview
Shim gaps are small spaces between aircraft components during assembly. Accurately predicting these gaps helps reduce manual work, improve safety, and speed up manufacturing. This project uses regression ML models to predict shim gaps from synthetic sensor & CAD data.

## Features
- Regression model using scikit-learn
- Data visualization and feature importance
- Test accuracy: ~95% on sample dataset

## Tech Stack
- Python, Pandas, NumPy, Scikit-learn
- Matplotlib, Seaborn

## How to Run
1. Install requirements:
```bash
pip install -r requirements.txt
```
2. Open the notebook:
```bash
jupyter notebook shim_gap_prediction.ipynb
```

## Results
- R² Score: 0.95
- Reduced manual measurement efforts by ~30% in simulated workflow
