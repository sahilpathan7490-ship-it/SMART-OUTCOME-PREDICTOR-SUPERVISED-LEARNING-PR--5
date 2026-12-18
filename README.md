# SMART-OUTCOME-PREDICTOR-SUPERVISED-LEARNING-PR--5

# Smart Outcome Predictor

**Supervised Learning — Ensemble Methods**  
**Practical 5 | Student: Pathan Sahil | GR ID: 12075**

## Project Overview

This project uses student and course activity data to train ensemble machine learning models for two EdTech prediction tasks:

1. **Course completion classification:** predict `completion_status` (`0` = not completed, `1` = completed).
2. **Final score regression:** predict `final_score` on a 0–100 scale.

The notebook compares single decision tree baselines with bagging, boosting, voting, and stacking methods. It evaluates models on held-out test data and displays graphs to support model comparison.

## Project Files

```text
project-folder/
├── SMART_OUTCOME_PREDICTOR_PR_5.ipynb
├── Smart_Outcome_Predictor_Dataset_5200.xlsx
├── README.md
├── classification_results.csv      # created when the evaluation cell runs
└── regression_results.csv           # created when the evaluation cell runs
```

Keep the Excel workbook beside the notebook, or update the path in the notebook's data-loading cell. In the supplied notebook, the path is `/content/Smart_Outcome_Predictor_Dataset_5200.xlsx` for Google Colab.

## Dataset and Targets

The workbook contains 5,200 student records. The notebook uses available student demographic, course, engagement, and assessment information as input features. It removes `student_id` from the predictors and excludes both outcome columns from the feature set to avoid target leakage.

| Task | Target column | Type | Meaning |
|---|---|---|---|
| Completion prediction | `completion_status` | Binary classification | 0 = not completed, 1 = completed |
| Score prediction | `final_score` | Regression | Student's final score from 0 to 100 |

The notebook uses a stratified 80/20 train/test split for classification and an 80/20 split for regression. Numeric inputs are median-imputed and scaled; categorical inputs are imputed with the most frequent value and one-hot encoded.

## Assignment Questions Covered

| Assignment questions | Solution in the notebook |
|---|---|
| 1–5, Part A | Ensemble learning; bagging, boosting, and voting; bias–variance; voting vs. stacking; AdaBoost vs. XGBoost |
| 6–8, Part B | Identify features and targets; split classification and regression data; preprocess numeric and categorical features |
| 9–11, Part C | Bagging classifier; bagging regressor; compare bagging with a single decision tree |
| 12–17, Part D | AdaBoost classifier and regressor; explain sequential weak learners; XGBoost classifier and regressor; compare boosting methods |
| 18–21, Part E | Voting classifier; hard vs. soft voting; stacking classifier with a meta-learner; stacking regressor |
| 22–30, Part F | Classification metrics (accuracy, precision, recall, F1, ROC-AUC); regression metrics (MAE, RMSE, R²); compare models and select candidates |
| Part G | Discuss bagging vs. boosting, compare boosting algorithms, explain voting and stacking, and give a deployment recommendation and business interpretation |

## Models Implemented

### Classification

- Single Decision Tree baseline
- Bagging Classifier
- AdaBoost Classifier
- XGBoost Classifier (optional dependency)
- Hard Voting Classifier
- Soft Voting Classifier
- Stacking Classifier

### Regression

- Single Decision Tree baseline
- Bagging Regressor
- AdaBoost Regressor
- XGBoost Regressor (optional dependency)
- Stacking Regressor

## Results from the Saved Notebook Run

The attached notebook contains saved outputs from a run using an 80/20 train/test split and `random_state=42`. The test set contains 1,040 records. The tables below reproduce the saved result CSVs; small differences can occur if package versions or data differ.

### Classification results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Soft Voting | 0.7308 | 0.6348 | 0.6641 | **0.6491** | 0.7850 |
| Stacking | **0.7413** | **0.6724** | 0.6051 | 0.6370 | **0.7946** |
| Hard Voting | 0.7260 | 0.6350 | 0.6333 | 0.6341 | — |
| AdaBoost | 0.7298 | 0.6730 | 0.5436 | 0.6014 | 0.7842 |
| XGBoost | 0.7269 | 0.6656 | 0.5462 | 0.6000 | 0.7803 |
| Single Tree | 0.7135 | 0.6411 | 0.5359 | 0.5838 | 0.7543 |
| Bagging | 0.7087 | 0.6291 | 0.5436 | 0.5832 | 0.7575 |

### Regression results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Stacking | **7.7891** | **9.7072** | **0.4957** |
| Bagging | 8.0363 | 10.0359 | 0.4609 |
| AdaBoost | 8.5452 | 10.4770 | 0.4125 |
| Single Tree | 8.6835 | 10.7413 | 0.3825 |

### Result summary

- **Completion prediction:** Soft Voting is the notebook's selected candidate by F1-score (0.6491). Stacking has the highest accuracy (0.7413) and ROC-AUC (0.7946), so the preferred classifier depends on which metric and error cost matter most.
- **Final-score prediction:** Stacking is the selected candidate, with MAE 7.7891, RMSE 9.7072, and R² 0.4957.
- The classification ROC-AUC for Hard Voting is blank because that model does not provide probabilities in the saved evaluation.

These figures are the observed test-set results, not a guarantee of future performance. Re-run the notebook to regenerate the result CSVs and plots.
## Evaluation and Graphs

Classification models are evaluated with **accuracy, precision, recall, F1-score, and ROC-AUC**. Regression models are evaluated with **MAE, RMSE, and R²**. The notebook prints comparison tables and writes `classification_results.csv` and `regression_results.csv` when the related cells run.

The notebook also displays:

- Completion-status counts and final-score distribution
- Correlation heatmap for numeric predictors
- Classification model comparison chart
- Confusion matrix for the selected classification model
- Actual-versus-predicted final-score plot
- Regression residual distribution

The best classification candidate is selected by F1-score; the best regression candidate is selected by lowest RMSE. Review the full metric tables and business costs before recommending either model for deployment.

## Requirements

Recommended: Python 3.10 or newer and scikit-learn 1.2 or newer. Install the notebook dependencies with:

```bash
pip install pandas numpy "scikit-learn>=1.2" matplotlib openpyxl jupyter xgboost
```

`xgboost` is optional for running the other models. If it is not installed, the XGBoost cells will report that it is missing and the remaining notebook sections can still be used.

## Run the Notebook

### Google Colab

1. Upload `SMART_OUTCOME_PREDICTOR_PR_5.ipynb` and `Smart_Outcome_Predictor_Dataset_5200.xlsx` to Colab.
2. Make sure the Excel file is available at `/content/Smart_Outcome_Predictor_Dataset_5200.xlsx`, as used in the notebook's data-loading cell.
3. If required, install dependencies in a cell:

   ```python
   %pip install pandas numpy "scikit-learn>=1.2" matplotlib openpyxl xgboost
   ```

4. Choose **Runtime → Restart session and run all**. Confirm that every cell completes and the evaluation tables and plots appear.

### Run Locally

1. Put the notebook and Excel workbook in the same folder.
2. Install the dependencies above.
3. Change the data-loading cell to:

   ```python
   df = pd.read_excel("Smart_Outcome_Predictor_Dataset_5200.xlsx")
   ```

4. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook
   ```

5. Run all cells from top to bottom.

## Interpreting the Results

- Higher **F1** and **ROC-AUC** can indicate stronger classification performance; check precision and recall as well, especially when missed completions or unnecessary interventions have different costs.
- Lower **MAE** and **RMSE** indicate smaller score-prediction errors. **R²** describes how much score variation the model explains on the test split.
- Do not assume boosting, bagging, voting, or stacking always wins. Use the measured test-set results in the generated tables.
- Treat predictions as decision support for identifying learners who may need help, not as guaranteed outcomes.

## Remaining Assignment Deliverables

The assignment also asks for a Streamlit application, screenshots, a recorded explanation, and a GitHub repository with a descriptive README. This README documents the notebook and its modeling workflow. Add the Streamlit application files and its live URL to the repository when they are ready; do not claim deployment until the app is actually published.
☑️

AUTHOR 
PATHAN SAHIL
