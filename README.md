# Spam Message Detector

A text classification project that detects SMS spam using `scikit-learn` (`TfidfVectorizer`, `MultinomialNB`, and `LogisticRegression`).

## Dataset
Uses `sms_messages.csv` (85.7% ham, 14.3% spam), split 80/20 with stratification (`random_state=42`). The vectorizer is fit strictly on the training set to avoid data leakage.

## Results (Spam Class)
- **Multinomial Naive Bayes:** Precision 0.99, Recall 0.92, F1-score 0.95
- **Logistic Regression:** Precision 0.99, Recall 0.92, F1-score 0.95

## Error Analysis & Limitations
Misclassifications include noisy/mislabelled texts that read like everyday messages and ham messages with spam-like phrasing (e.g., reward points and links). In custom `predict()` tests, a voucher message was also predicted as `ham`, showing vocabulary/feature-cap limitations.

## How to Run
1. Open `spam_starter.ipynb` in [Google Colab](https://colab.research.google.com).
2. Upload `sms_messages.csv` and run all cells.
