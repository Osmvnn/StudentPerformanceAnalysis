# Student Performance Analysis

## Overview
This project analyzes student performance data to understand which factors are associated with exam scores and whether students pass or fail.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Project Steps
- Data loading and cleaning
- Exploratory data analysis
- Statistical analysis
- Data visualization
- Linear Regression
- One-hot encoding
- Logistic Regression classification
- Model evaluation

## Key Findings
- Attendance and hours studied were strongly related to exam scores.
- Adding categorical features improved the regression model.
- Low parental involvement and low access to resources were associated with lower performance.
- The classification model showed very high accuracy, but the data was imbalanced.
- A balanced Logistic Regression model detected all failed students but created more false positives.

## Machine Learning Results
### Regression
The encoded Linear Regression model achieved:
- MAE: 0.45
- MSE: 3.25
- R2 Score: 0.77

### Classification
The balanced Logistic Regression model achieved:
- Accuracy: 99.3%
- Failed class recall: 1.00
- Failed class precision: 0.55

## Conclusion
The project shows that student performance is associated with academic habits, family support, access to resources, and school-related factors.

## How To Run
Install the required libraries and open the notebook:

```bash
pip install -r requirements.txt`