# 🔍 Software Code Smell Detection using Ensemble Machine Learning & Explainable AI

An intelligent machine learning system for detecting software code smells using ensemble learning techniques and Explainable AI (SHAP).

## 📌 Overview

Software code smells are indicators of poor software design that can reduce maintainability, readability, and overall software quality. This project automatically detects three common code smells using machine learning models trained on software metric datasets.

The detected code smells are:

- 🧱 God Class
- 🧩 Feature Envy
- 📜 Long Method

To improve prediction accuracy, multiple classifiers are combined using a **Stacking Ensemble**, while **SHAP (SHapley Additive Explanations)** provides model interpretability by explaining feature contributions.

---

## ✨ Features

- Automatic detection of software code smells
- Detection of multiple smell types
- Ensemble learning using Stacking Classifier
- Explainable AI with SHAP
- Handles missing values using median imputation
- Cross-validation based evaluation
- Predicts code smell probability for new software metrics
- Feature importance visualization

---

## 🏗️ Code Smells Detected

### 🧱 God Class
Identifies classes that have excessive responsibilities, making them difficult to maintain.

### 🧩 Feature Envy
Detects methods that rely heavily on data from other classes rather than their own.

### 📜 Long Method
Identifies overly lengthy methods that should be refactored for improved readability and maintainability.

---

## 📂 Dataset

The project uses software metric datasets collected from multiple software versions.

Separate datasets are used for:

- God Class Detection
- Feature Envy Detection
- Long Method Detection

Each dataset contains software metrics extracted from source code along with labels indicating whether a code smell is present.

---

## ⚙️ Workflow

1. Load software metrics dataset
2. Data preprocessing
3. Handle missing values
4. Select numerical features
5. Train ensemble learning models
6. Perform cross-validation
7. Evaluate classification performance
8. Generate predictions
9. Explain predictions using SHAP

---

## 🤖 Machine Learning Models

The ensemble consists of:

- Random Forest Classifier
- Support Vector Machine (SVM)
- Bagging Classifier
- Gradient Boosting Classifier
- Logistic Regression (Meta Learner)

These models are combined using a **Stacking Classifier** for improved prediction performance.

---

## 📊 Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

---

## 🧠 Explainable AI

To improve transparency, the project integrates **SHAP (SHapley Additive Explanations)**.

SHAP helps:

- Explain individual predictions
- Visualize feature importance
- Understand why a code smell was detected
- Increase trust in model decisions

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib
- Jupyter Notebook

---

## 📁 Project Structure

```
Software-Code-Smell-Detection/
│
├── Software_engineering.ipynb
├── README.md
└── datasets/
    ├── god-class.csv
    ├── feature-envy.csv
    └── long-method.csv
```

---

## 🚀 Future Improvements

- Detect additional code smells
- Build a VS Code or IntelliJ plugin
- Real-time source code analysis
- Deep learning-based code smell detection
- Web application deployment using Flask or FastAPI
- Integration into CI/CD pipelines

---

## 🎯 Applications

- Software Quality Assurance
- Code Review Automation
- Software Maintenance
- Technical Debt Reduction
- Refactoring Recommendations
- Static Code Analysis

---

## ⭐ If you found this project helpful, consider giving it a star!
