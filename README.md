

# 🫀 Byte2Beat

## Interpretable Machine Learning for Cardiovascular Risk Prediction

---

## 📌 Overview

Cardiovascular disease (CVD) remains the leading global cause of mortality (~17.9M deaths annually, WHO). Early risk detection is critical, particularly in resource-constrained healthcare settings.

**Byte2Beat** applies supervised machine learning to predict heart disease using routine clinical features and evaluates model interpretability for potential clinical decision support applications.

> Core Finding: A regularized Logistic Regression model achieved **F1 = 0.886** and **ROC-AUC = 0.932**, outperforming more complex ensemble models on this dataset.

---

## 🧠 Problem Framing

Traditional risk scores (Framingham, ASCVD, SCORE):

* Assume linear relationships
* Use limited feature sets
* Struggle with interaction modeling

This project investigates whether modern ML methods provide measurable improvements while maintaining interpretability.

---

## 📊 Dataset

* 918 patient records
* 11 clinical features
* Binary outcome (Heart Disease: Yes/No)
* Stratified 80/20 train-test split
* One-hot encoded categorical features
* Standardized numerical variables

Key predictors include:

* Exercise-induced angina
* ST-segment slope
* ST depression (Oldpeak)
* Age
* Max heart rate

---

## ⚙️ Methodology

Implemented and compared:

* Logistic Regression (L2-regularized)
* Random Forest
* Gradient Boosting
* SVM (RBF Kernel)

Hyperparameters tuned using 5-fold cross-validation.

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC

---

## 📈 Results

| Model               | F1        | ROC-AUC   |
| ------------------- | --------- | --------- |
| Logistic Regression | **0.886** | **0.932** |
| Random Forest       | 0.874     | 0.918     |
| Gradient Boosting   | 0.870     | 0.915     |
| SVM                 | 0.862     | 0.908     |

### Key Insight

Despite testing complex models, **regularized Logistic Regression performed best**, indicating:

* Strong linear separability
* Dominance of clinically engineered features
* Favorable bias-variance trade-off

---

## 🔎 Interpretability

Logistic regression coefficients enabled odds ratio interpretation:

* Flat ST slope → 3.49× higher risk
* Exercise-induced angina → 2.66× higher risk
* Each 1mm ST depression → 52% increase in odds

This makes the model suitable for explainable clinical use.

---

## 💡 Technical Highlights

* Robust preprocessing (zero-value imputation strategy)
* Stratified sampling to preserve class balance
* Regularization to prevent overfitting
* Comparative evaluation across model families
* Clinical interpretation of coefficients

---

## 🚀 Future Work

* Survival analysis (time-to-event modeling)
* External validation on independent cohorts
* Integration into web-based risk calculator
* Calibration assessment


