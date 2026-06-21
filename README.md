# WHO Life Expectancy Analysis — Machine Learning

**Platform:** Unified Mentor | Data Analyst & Data Scientist
**Author:** Reema Mohamed Sulthan | PharmD | Clinical Data Scientist | AI Expert (IABAC)
**Tools:** Python · Pandas · Scikit-learn · XGBoost · Statsmodels · Plotly

## Project Overview
ML regression analysis on **WHO Life Expectancy data** covering 136 countries (2000–2015).

## Research Questions Answered
1. Which factors most significantly affect life expectancy?
2. Should developing countries increase healthcare expenditure?
3. How do infant and adult mortality rates impact life expectancy?
4. What is the relationship between schooling and lifespan?
5. Does immunization coverage (HepB, Polio, DTP) improve life expectancy?

## Methods
- IQR-based outlier capping (clip to bounds — correct approach)
- Median imputation for Population and GDP (highly skewed columns)
- OLS regression (statsmodels) + 4 ensemble regressors
- 10-fold cross-validation on best model (Extra Trees Regressor)
- Feature importance visualization

## Dataset
WHO Life Expectancy dataset — available on [Kaggle](https://www.kaggle.com) — search "life expectancy WHO"

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost statsmodels plotly
```
Place `Life Expectancy Data.csv` in the notebook directory, then run all cells.
