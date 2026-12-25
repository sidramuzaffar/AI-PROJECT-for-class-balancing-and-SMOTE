# Credit Card Fraud Detection Experiments

This repository contains our Machine Learning experiments to address severe class imbalance in credit card fraud detection using Decision Tree Classifiers.

## 📊 Dataset & Problem

- **Dataset:** Credit Card Fraud Detection Dataset
- **Total Transactions:** 284,807
- **Class Imbalance:** Only 0.173% of transactions are fraudulent, while 99.827% are normal.
- **Goal:** Improve fraud detection by maximizing Recall while maintaining an acceptable Precision.

## ⚙️ Methodology & Data Splitting

The dataset was divided into three subsets:

| Dataset | Percentage | Samples |
|---|---:|---:|
| Training Set | 70% | 199,364 |
| Test Set | 20% | 56,962 |
| Validation Set | 10% | 28,481 |
| **Total** | **100%** | **284,807** |

All three experiments used Decision Tree Classifiers with a maximum depth of 5 to help prevent overfitting.

The models were evaluated using the untouched test set.

---

## 🧪 Experiments Summary

### 1. Baseline Decision Tree

- **Approach:** Trained the Decision Tree directly on the original imbalanced training data without applying any imbalance-handling technique.
- **Key Finding:** Achieved 99.95% accuracy and 91.46% precision, but missed some actual fraud cases, with a recall of 75.76%.

### 2. Class Weighted Decision Tree

- **Approach:** Used `class_weight='balanced'` to give more importance to fraudulent transactions during model training.
- **Key Finding:** Recall improved to 82.83%, but precision dropped to 5.32%, indicating a significant increase in false alarms.

### 3. Decision Tree with SMOTE

- **Approach:** Applied Synthetic Minority Over-sampling Technique (SMOTE) to generate synthetic fraudulent transactions in the training data before training the model.
- **Key Finding:** Achieved the highest recall of 84.85% and the highest ROC-AUC score of 0.9377 among the three experiments.

---

## 📈 Results Comparison

| Evaluation Metric | Baseline | Class Weight | SMOTE |
|---|---:|---:|---:|
| Accuracy | **99.95%** | 97.41% | 97.69% |
| Precision | **91.46%** | 5.32% | 6.08% |
| Recall | 75.76% | 82.83% | **84.85%** |
| F1-Score | **0.8287** | 0.1001 | 0.1134 |
| ROC-AUC | 0.8736 | 0.8876 | **0.9377** |

## 💡 Key Takeaway

Among the three experiments, **SMOTE achieved the best fraud detection performance**, identifying approximately 84 out of 99 actual fraudulent transactions.

Although its precision was still low, SMOTE improved the model's ability to detect fraud compared with the baseline and Class Weight approaches.

This demonstrates the importance of handling class imbalance when building machine learning models for fraud detection.

---

## 🛠️ Tools & Technologies

- Python
- Google Colab
- Pandas
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- GitHub
