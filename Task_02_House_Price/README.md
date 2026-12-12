# House Price Prediction

Alfido Tech task project for candidate **BS/REG/128849**.

## Files
- `notebook/house_price_prediction.ipynb` — executed notebook with visible outputs.
- `data/house_prices.csv` — official dataset file linked by Alfido Tech.
- `models/house_price_model.joblib` — saved and reloaded Joblib model.
- `screenshots/` — generated from the real dataset and notebook evaluation.
- `reports/House_Price_Report.docx` and `.pdf` — individual submission reports.

## Source
https://www.kaggle.com/datasets/bhanupratapbiswas/house-price-prediction

## Run
```bash
python -m pip install -r ../../requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace notebook/house_price_prediction.ipynb
```

## Measured result
Best model: **Linear Regression**. See `results.json` and the report for the complete model comparison.

## Links
Repository and notebook links are intentionally left as placeholders in the report until the candidate uploads the files.
