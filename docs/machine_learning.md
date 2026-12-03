# Machine Learning Pipeline and Evaluation Report

## 1. Overview

This project includes a supervised machine-learning classification task to analyze historical e-commerce order outcomes.

The objective is to classify orders into two categories:

- **Complete:** The order has a `complete` status.
- **Canceled:** The order has a `canceled` status.

The work was performed using Python and Scikit-learn.

## 2. Dataset Preparation

The cleaned e-commerce dataset was used as the starting point.

For this classification task:

- Orders with a `complete` status were labeled as Complete.
- Orders with a `canceled` status were labeled as Canceled.
- Other order statuses were excluded from this binary classification task.
- The resulting modeling dataset contained 434,934 records.

This means the model addresses a specific binary classification problem, not every possible order status.

## 3. Train-Test Split

The data was divided into training and testing sets.

| Dataset | Records |
|---|---:|
| Training set | 347,439 |
| Testing set | 87,495 |
| Total | 434,934 |

A grouped split using `increment_id` was applied to reduce the risk of records from the same order appearing in both training and testing sets.

## 4. Algorithms Evaluated

The machine-learning workflow evaluated the following classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

The workflow included model training, prediction and performance evaluation.

The saved model pipeline is:

`models/decision_tree_pipeline.joblib`

## 5. Model Evaluation

The recorded evaluation results for the selected pipeline were:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 0.8029 (80.29%) |
| ROC-AUC | 0.8965 |

### Interpretation

- **Accuracy:** Approximately 80.29% of test predictions were correct.
- **ROC-AUC:** The score of 0.8965 indicates strong ranking discrimination between the two classes on the evaluated test set.

These metrics describe performance on the historical test data. They do not guarantee the same performance on future orders.

## 6. Feature Importance

The feature-importance analysis identified `payment_method_cod` as an important feature.

Its recorded importance was approximately:

`0.578675`

This indicates that the feature contributed substantially to the selected decision tree's splits.

Feature importance does not establish causation. It also does not prove that cash on delivery causes an order to be canceled.

## 7. Prediction Pipeline

The trained pipeline was saved using Joblib:

`models/decision_tree_pipeline.joblib`

A prediction script was also developed:

`predict.py`

The script uses the saved pipeline to generate predictions from prepared input data.

## 8. Limitations and Considerations

- The dataset covers July 2016 to August 2018 and is historical.
- Only complete and canceled orders were included in this binary classification task.
- The model does not predict every possible order status.
- Historical patterns may not represent current customer or business behavior.
- Accuracy and ROC-AUC alone do not provide a complete evaluation; precision, recall, F1-score and a confusion matrix should also be considered.
- Feature importance indicates model behavior, not causal relationships.
- Performance on future data may differ from the recorded test results.

## 9. Conclusion

The machine-learning workflow demonstrates how historical e-commerce data can be prepared and used for binary order-status classification.

The project includes data preparation, grouped train-test splitting, model evaluation, feature-importance analysis and a saved prediction pipeline.

**Status:** Binary classification pipeline completed.