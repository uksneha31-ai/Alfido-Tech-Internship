# Titanic Survival Prediction

Alfido Tech task project for candidate **BS/REG/128849**.

## Files
- `notebook/titanic_survival_prediction.ipynb` — executed notebook with visible outputs.
- `data/titanic.csv` — official dataset file linked by Alfido Tech.
- `models/titanic_survival_model.joblib` — saved and reloaded Joblib model.
- `screenshots/` — generated from the real dataset and notebook evaluation.
- `reports/Titanic_Report.docx` and `.pdf` — individual submission reports.

## Source
https://www.kaggle.com/datasets/bhanupratapbiswas/titanic-survival-datasets

## Run
```bash
python -m pip install -r ../../requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace notebook/titanic_survival_prediction.ipynb
```

## Measured result
Best model: **Logistic Regression**. See `results.json` and the report for the complete model comparison.

## Links
Repository and notebook links are intentionally left as placeholders in the report until the candidate uploads the files.
