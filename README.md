# Heart Disease Prediction with Web and Android Prototypes

Capstone project (team of 3), B.Tech CSE (AI & ML), VIT Bhopal University, 2022.

## Overview
Machine learning models that predict heart disease from clinical parameters, with a web portal (MediPlus) and an Android app prototype (GoFree) for patient monitoring.

## Dataset
UCI Heart Disease dataset (Cleveland, Hungary, Switzerland, Long Beach V). 303 patients, 14 attributes.

## Approach
- Data analysis: class balance, skewness, outliers
- Preprocessing: Isolation Forest for outliers, RobustScaler, one-hot encoding
- Models compared: Decision Tree, Random Forest, Gradient Boosting, Logistic Regression, SVM
- Tuning: GridSearchCV on SVM (C=3, gamma=0.1)

## Results (80/20 split, 61 test patients)
| Model | Test accuracy |
|---|---|
| Decision Tree | 78.7% |
| Random Forest | 78.7% |
| Gradient Boosting | 86.9% |
| Linear SVM | 86.9% |
| Logistic Regression | 90.2% |
| Tuned SVM | 90.2% |

Note: the test set is small, and this is a research prototype, not a clinical tool.

## Prototypes
- MediPlus website: Firebase login, doctor listing, contact form
- GoFree Android app: Java, MySQL, doctor search
- Arduino pulse-sensor design for heart-rate monitoring

## My contribution
[Preprocessing and model training, Data collection and literature review, Hardware and sensors, Website or Android app]

## Files
- Final project report (PDF)
