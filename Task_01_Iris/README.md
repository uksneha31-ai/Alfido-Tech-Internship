# Iris Classification

Alfido Tech task project for candidate **BS/REG/128849**.

## Files
- `notebook/iris_classification.ipynb` — executed notebook with visible outputs.
- `data/iris.csv` — official dataset file linked by Alfido Tech.
- `models/iris_best_model.joblib` — saved and reloaded Joblib model.
- `screenshots/` — generated from the real dataset and notebook evaluation.
- `reports/Iris_Report.docx` and `.pdf` — individual submission reports.

## Source
https://www.kaggle.com/datasets/bhanupratapbiswas/iris-classification-dataset

## Run
```bash
python -m pip install -r ../../requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace notebook/iris_classification.ipynb
```

## Measured result
Best model: **SVM (RBF)**. See `results.json` and the report for the complete model comparison.

## Links
Repository and notebook links are intentionally left as placeholders in the report until the candidate uploads the files.
