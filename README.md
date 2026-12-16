# Diabetes Prediction: Machine Learning & Explainable AI

## Overview

This project explores the application of Machine Learning techniques to diabetes prediction using demographic and medical data.

The objective is to analyze patient characteristics, develop classification models, compare their predictive performance, and investigate model interpretability using Explainable AI techniques.

## Dataset

The project uses the [Diabetes Prediction Dataset](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset) from Kaggle.

The dataset contains demographic and medical information, including:
- Age
- Gender
- Body Mass Index (BMI)
- Hypertension
- Heart Disease
- Smoking History
- HbA1c Level
- Blood Glucose Level

**Target variable:** Diabetes (binary classification).

## Project Workflow

### 1. Data Exploration and Cleaning
- Dataset inspection
- Missing value and duplicate detection
- Descriptive statistics
- Feature analysis

### 2. Exploratory Data Analysis
- Numerical feature distributions
- Categorical feature analysis
- Correlation analysis
- Target class distribution

### 3. Data Preprocessing
- Categorical variable encoding
- Feature scaling
- Class imbalance analysis
- SMOTE oversampling

### 4. Dimensionality Reduction
- Principal Component Analysis (PCA)
- t-SNE visualization

### 5. Machine Learning Models

**Supervised Learning**
- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Gaussian Naive Bayes
- Random Forest
- Multi-Layer Perceptron

**Semi-Supervised Learning**
- Self-Training
- Label Propagation

### 6. Model Evaluation
- Stratified Cross-Validation
- Accuracy
- Precision
- Recall
- F1-Score
- Matthews Correlation Coefficient (MCC)
- ROC curves and AUC

### 7. Explainable AI
- Permutation Feature Importance
- Partial Dependence Plots
- Surrogate Decision Trees
- SHAP values
- Counterfactual explanations using DiCE

### 8. Statistical Analysis
- Shapiro-Wilk normality test
- Statistical comparison of selected classifiers

## Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn
- Plotly
- SHAP
- DiCE

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/diabetes-prediction-ml.git
cd diabetes-prediction-ml
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook located in the `notebooks/` directory.

Follow the dataset instructions in the notebook to obtain the Kaggle dataset.

## Key Findings

The project compares several classification algorithms using both original and resampled datasets.

Random Forest and Neural Networks are among the models investigated in the final comparison.

Explainable AI techniques are used to investigate the influence of individual features on model predictions.

## Limitations

- The dataset is used for educational and research purposes.
- Predictive performance does not establish clinical validity.
- The influence of diagnostic biomarkers, particularly HbA1c and blood glucose, should be considered when interpreting model results.
- Independent external validation would be necessary before considering any real-world medical application.

## Author

Garikoitz Artola Obando

## License

See the repository's LICENSE file.
