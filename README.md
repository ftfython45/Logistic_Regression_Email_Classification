# Logistic Regression Email Classification

This machine learning project classifies emails as **Spam** or **Ham (Not Spam)** using the **Logistic Regression** algorithm.

## Project Overview

The model learns patterns from email word frequency features and predicts whether an email is spam or not.

## Dataset

The dataset contains:

* Email word frequency features
* Label column (Spam / Ham)

### Data Type

* Structured numerical data
* Converted from text into feature vectors

## Project Workflow

1. Data Loading using Pandas
2. Data Preprocessing
3. Train-Test Split
4. Model Training using Logistic Regression
5. Prediction
6. Model Evaluation
7. Confusion Matrix Visualization

## Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Model Used

* Logistic Regression

## Evaluation Metrics

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score
* Confusion Matrix

## Results

* **Accuracy:** 97.19%
* **Precision:** 94.35%
* **Recall:** 95.94%
* **F1 Score:** 95.14%

## Confusion Matrix

[[722, 17],
[12, 284]]

## Visualization

Confusion Matrix Heatmap for better understanding of predictions.

## Conclusion

This project demonstrates how Logistic Regression can effectively classify spam emails using structured feature data. The model achieved strong performance with balanced precision and recall, making it reliable for spam detection tasks.

## Author

Farhan Tanwar
