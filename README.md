# Alfido Tech Machine Learning Internship

Candidate ID: **BS/REG/128849**  
College: **Panimalar Engineering College**  
Graduation year: **2029**

This final package contains three completed Alfido Tech tasks using the exact public dataset links listed on the official task page. The notebooks were executed end to end in this environment on 2026-12-12, and each saved model was reloaded for verification.

| Task | Project | Notebook | Report |
|---|---|---|---|
| 1 | Iris Classification | `Task_01_Iris/notebook/iris_classification.ipynb` | `Task_01_Iris/reports/Iris_Report.pdf` and `.docx` |
| 2 | House Price Prediction | `Task_02_House_Price/notebook/house_price_prediction.ipynb` | `Task_02_House_Price/reports/House_Price_Report.pdf` and `.docx` |
| 3 | Titanic Survival Prediction | `Task_03_Titanic/notebook/titanic_survival_prediction.ipynb` | `Task_03_Titanic/reports/Titanic_Report.pdf` and `.docx` |

## Reproduce
```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace Task_01_Iris/notebook/iris_classification.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace Task_02_House_Price/notebook/house_price_prediction.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace Task_03_Titanic/notebook/titanic_survival_prediction.ipynb
```

## Important measured finding
The official house-price dataset differs from the California Housing copy in V2. It is now replaced with the Alfido-linked Kaggle `data.csv` file. Its holdout R² is negative for the cross-validation-selected Linear Regression model and is reported exactly in the audit and report.

See `FINAL_AUDIT_REPORT.md`, `SUBMISSION_CHECKLIST.md`, and `Final_Submission/` before uploading.
