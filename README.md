# Email Spam Classifier using Machine Learning

## Project Overview

This project is a Machine Learning-based Email Spam Classifier that detects whether a message is **Spam** or **Ham (Not Spam)**. The model is trained using the **Multinomial Naive Bayes** algorithm with **TF-IDF Vectorization** for text feature extraction.

---

## Features

- Load and preprocess SMS/Email dataset
- Convert text into numerical features using TF-IDF
- Train a Multinomial Naive Bayes classifier
- Predict Spam or Ham messages
- Evaluate model performance
- Display accuracy, confusion matrix, and classification report
- Test custom email messages

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## Machine Learning Algorithm

**Multinomial Naive Bayes**

---

## Dataset

**SMS Spam Collection Dataset**

The dataset contains SMS messages labeled as:

- Ham (Not Spam)
- Spam

---

## Model Performance

- **Accuracy:** 97.85%
- **Precision:** 98%
- **Recall:** 98%
- **F1-Score:** 98%

---

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Data Preprocessing
4. Label Encoding
5. Train-Test Split
6. TF-IDF Vectorization
7. Train Multinomial Naive Bayes Model
8. Evaluate Model
9. Predict Custom Messages

---

## Project Structure

```
Email-Spam-Classifier/
│
├── email_spam_classifier.ipynb
├── README.md
├── spam_classifier.pkl (Optional)
├── tfidf_vectorizer.pkl (Optional)
└── Email_Spam_Classifier_Report.pdf
```

---

## Sample Prediction

**Input:**

```
Congratulations! You have won a free iPhone. Click here to claim your prize.
```

**Prediction:**

```
Spam Email
```

---

## Author

**Prakhar Pal**

**Intern ID:** CITS7791

**Organization:** CODTECH IT SOLUTIONS
