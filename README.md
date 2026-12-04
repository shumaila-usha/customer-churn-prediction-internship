# Customer Churn Prediction

A machine learning project completed during my AI/ML internship at Solutionave.

## Project Goal
Predict whether a customer will leave a telecom company.

## Dataset
Telco Customer Churn dataset from Kaggle.

## Models Compared
- Logistic Regression
- Random Forest
- XGBoost

## Tools
- Python
- pandas
- scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook
## Model Evaluation
Used an 80% training and 20% testing split.
Compared models using five-fold cross-validation on training data.
Selected XGBoost because it had the highest mean cross-validation ROC-AUC (0.8476).

## Final Test Results — XGBoost
| Metric | Score |
| --- | --- |
| Accuracy | 80.70% |
| Churn Precision | 67.23% |
| Churn Recall | 53.21% |
| Churn F1 | 0.5940 |
| ROC-AUC | 0.8447 |

The model correctly identified 199 of 374 customers who churned.
It missed 175 churned customers, so detecting churn still needs improvement.

The model comparison graph is included in the notebook.


## Project Notebook
Open the uploaded notebook to view the code, model results, and graphs.

## Author
Shumaila Anwaar
