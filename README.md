# Breast Cancer Classification using Machine Learning

## Project Overview
This project focuses on classifying breast cancer tumors as **Malignant** or **Benign** using machine learning techniques. The Wisconsin Diagnostic Breast Cancer dataset is used to train and evaluate classification models.

## Dataset
- Dataset: Wisconsin Diagnostic Breast Cancer (WDBC)
- Features: Tumor characteristics extracted from digitized images of fine needle aspirates.
- Target: Benign or Malignant.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data loading and exploration
2. Data preprocessing
3. Missing value and duplicate checking
4. Exploratory Data Analysis (EDA)
5. Feature scaling using StandardScaler
6. Train-test splitting
7. Model training and evaluation

## Machine Learning Models
- Support Vector Machine (SVM) with RBF kernel
- Logistic Regression

## Model Performance

| Model | Accuracy |
|---|---:|
| Support Vector Machine (SVM) | 97.37% |
| Logistic Regression | 98.25% |

## Project Structure
```text
breast-cancer-classification-ml/
├── notebooks/
│   └── breast_cancer_classification.ipynb
├── README.md
├── requirements.txt
└── dataset/
    └── README.md
```

## Conclusion
Both models achieved good classification accuracy on the test dataset. Logistic Regression performed slightly better than the SVM model in this experiment.

## Disclaimer
This project is for educational purposes only and is not intended for medical diagnosis.
