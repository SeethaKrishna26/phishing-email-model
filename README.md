# Phishing Email Detection Using Machine Learning

## 📌 Project Overview

Phishing Email Detection is a Machine Learning-based project designed to identify suspicious and potentially harmful emails by analyzing their textual content and characteristics.

The system uses Natural Language Processing (NLP), TF-IDF vectorization, additional email-based features, and Logistic Regression to classify emails into two categories: **Spam/Phishing** and **Safe**.

The model analyzes email content, suspicious keywords, URLs, IP-based URLs, exclamation marks, and email length to identify potentially malicious messages.

## 🎯 Objectives

- Develop a Machine Learning model to classify suspicious and legitimate emails.
- Apply TF-IDF vectorization to extract meaningful features from email text.
- Identify suspicious patterns using additional feature extraction techniques.
- Train and evaluate a Logistic Regression classification model.
- Predict whether a newly submitted email is Spam or Safe.

## 📂 Dataset Description

The project uses a labelled email classification dataset stored in CSV format (`combined_data.csv`).

**Dataset Details:**
- Total Records: 83,448
- Total Features: 2
- Input Feature: `text`
- Target Feature: `label`

**Class Distribution:**

| Label | Category | Records |
|---|---|---:|
| 0 | Safe (Ham) | 39,538 |
| 1 | Spam | 43,910 |

The dataset is divided into:
- Training Data: 80% (66,758 records)
- Testing Data: 20% (16,690 records)

## 🛠️ Technologies Used

- **Python:** Main programming language.
- **Pandas:** Used for dataset loading and manipulation.
- **NumPy:** Used for numerical operations.
- **Scikit-learn:** Used for TF-IDF vectorization, Logistic Regression, and model evaluation.
- **TF-IDF Vectorizer:** Converts email text into weighted numerical features.
- **Logistic Regression:** Used as the classification algorithm.
- **SciPy:** Used to combine text and numerical features.
- **Regular Expressions (re):** Used to identify URLs and suspicious email patterns.

## ⚙️ System Design and Implementation

### 1. Data Loading and Preprocessing

The dataset is loaded using Pandas. Missing text values are handled, and labels are converted into numerical form:

- 0 – Safe Email
- 1 – Spam Email

### 2. Feature Extraction

TF-IDF vectorization converts email text into numerical feature vectors.

Additional features are extracted:
- Number of URLs.
- Presence of IP-address-based URLs.
- Count of suspicious keywords such as urgent, verify, password, bank, and login.
- Number of exclamation marks.
- Email length.

### 3. Feature Combination

The TF-IDF features are combined with the additional numerical features using SciPy's sparse matrix operations to create a combined feature matrix.

### 4. Model Training

A Logistic Regression classifier is trained using the combined feature matrix.

The dataset is split into 80% training data and 20% testing data to evaluate the model on unseen samples.

### 5. Model Evaluation

The trained model is evaluated using the following metrics:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

These metrics help assess the model's classification performance and its ability to distinguish between spam and safe emails.

### 6. Email Prediction

The trained model accepts new email text, applies the same feature extraction process, and predicts whether the submitted email is:

- **SPAM EMAIL**
- **SAFE EMAIL**

## 📦 Installation and Setup

### Prerequisites

- Python 3.9 or above
- Jupyter Notebook or Python IDE
- pip package manager

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### Step 2: Navigate to the Project Directory

```bash
cd YOUR_REPOSITORY
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scipy scikit-learn
```

### Step 4: Add the Dataset

Place the dataset file `combined_data.csv` in the project directory.

Ensure that the CSV file contains the following columns:

```text
label,text
```

### Step 5: Run the Project

Open the Jupyter Notebook containing the implementation and execute the cells sequentially.

## 📊 Model Evaluation

The model performance is evaluated using accuracy, precision, recall, F1-score, and a confusion matrix.

The evaluation results are generated after training and testing the Logistic Regression classifier.

**Actual accuracy and evaluation results can be added here after execution.**

## 🔮 Future Enhancements

- Integrate a user-friendly web interface using Streamlit.
- Explore advanced classification algorithms.
- Implement real-time email analysis.
- Improve phishing URL detection techniques.
- Integrate explainable AI techniques to understand classification decisions.
- Deploy the application as a web-based phishing detection system.

## ⚠️ Limitations

- The model relies on the patterns learned from its training dataset.
- It may not detect all sophisticated phishing attempts.
- The dataset is labelled for spam classification, so spam detection should not be treated as complete phishing verification.
- Predictions should be considered an additional security indicator, not a replacement for dedicated email security systems.

## 👨‍💻 Project Information

**Project Title:** Phishing Email Detection Using Machine Learning

**Domain:** Artificial Intelligence and Machine Learning

**Classification Algorithm:** Logistic Regression

**Feature Extraction:** TF-IDF + Additional Email Features

**Programming Language:** Python

---

⭐ If you find this project useful, consider giving the repository a star!

**Disclaimer:** This project is developed for educational and research purposes.
