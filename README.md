# ❤️ Heart Disease Prediction — Machine Learning Project

> **Predicting whether a patient has heart disease using machine learning classification models.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.7-orange?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-green?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Models & Results](#-models--results)
- [Key Findings](#-key-findings)
- [Installation & Usage](#-installation--usage)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

Heart disease is one of the leading causes of death worldwide. Early prediction and diagnosis can save lives. This project builds a **binary classification model** to predict whether a patient has heart disease (`target = 1`) or not (`target = 0`) based on clinical attributes.

The project explores three different classification algorithms, performs hyperparameter tuning, and evaluates model performance using industry-standard metrics.

---

## 📊 Dataset

The dataset used is the **Cleveland Heart Disease** dataset, commonly sourced from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/heart+Disease).

| Property | Value |
|----------|-------|
| **Samples** | 303 |
| **Features** | 13 (+ 1 target) |
| **Missing Values** | None |
| **Target Distribution** | 165 positive (heart disease) / 138 negative |

### Feature Descriptions

| Feature | Description |
|---------|-------------|
| `age` | Age of the patient (years) |
| `sex` | Sex (1 = male, 0 = female) |
| `cp` | Chest pain type (0–3) |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl (1 = true, 0 = false) |
| `restecg` | Resting ECG results (0–2) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina (1 = yes, 0 = no) |
| `oldpeak` | ST depression induced by exercise relative to rest |
| `slope` | Slope of the peak exercise ST segment (0–2) |
| `ca` | Number of major vessels colored by fluoroscopy (0–3) |
| `thal` | Thalassemia (1 = normal, 2 = fixed defect, 3 = reversible defect) |
| `target` | **Heart disease** (1 = yes, 0 = no) |

---

## 🔄 Project Workflow

```
1. Data Loading & Exploration
        │
        ▼
2. Exploratory Data Analysis (EDA)
   • Target distribution visualization
   • Correlation matrix & heatmap
   • Feature-target relationship analysis
   • Missing value check
        │
        ▼
3. Data Preprocessing
   • Train/Test split (80/20)
        │
        ▼
4. Model Training & Comparison
   • Logistic Regression
   • K-Nearest Neighbors (KNN)
   • Random Forest Classifier
        │
        ▼
5. Hyperparameter Tuning
   • RandomizedSearchCV (Random Forest)
   • GridSearchCV (Logistic Regression)
        │
        ▼
6. Model Evaluation
   • ROC Curve & AUC
   • Confusion Matrix
   • Classification Report (Precision, Recall, F1-Score)
   • Feature Importance Analysis
```

---

## 🏆 Models & Results

### Baseline Model Comparison

| Model | Test Accuracy |
|-------|--------------|
| **Logistic Regression** | **88.52%** ✅ |
| Random Forest | 83.61% |
| K-Nearest Neighbors (KNN) | 68.85% |

### Best Model: Logistic Regression (Tuned)

After hyperparameter tuning with **GridSearchCV** (5-fold CV), the tuned Logistic Regression model achieved:

| Metric | Value |
|--------|-------|
| **Accuracy** | **88.52%** |
| **Solver** | liblinear |
| **Regularization (C)** | 0.2043 |

### Confusion Matrix (Best Model)

```
              Predicted: 0    Predicted: 1
Actual: 0         25               4
Actual: 1          3              29
```

### Top Feature Importances (Logistic Regression Coefficients)

| Feature | Coefficient | Impact |
|---------|-------------|--------|
| `sex` | -0.860 | 🔴 Strong negative |
| `thal` | -0.677 | 🔴 Negative |
| `cp` | +0.661 | 🟢 Strong positive |
| `ca` | -0.636 | 🔴 Negative |
| `exang` | -0.604 | 🔴 Negative |
| `oldpeak` | -0.569 | 🔴 Negative |
| `slope` | +0.451 | 🟢 Positive |

> **Key insight**: Chest pain type (`cp`), sex, thalassemia (`thal`), and number of major vessels (`ca`) are the most influential features for heart disease prediction.

---

## 💡 Key Findings

1. **Logistic Regression outperformed** both KNN and Random Forest on this dataset.
2. **Chest pain type (`cp`)** is the strongest positive predictor of heart disease.
3. **Sex** has the strongest negative coefficient — being male significantly reduces the prediction probability in this model.
4. The dataset is relatively **balanced** (165 vs 138), which helps model training.
5. **No missing values** were found in the dataset, simplifying preprocessing.
6. **Cross-validation** with 5 folds was used for all hyperparameter tuning to prevent overfitting.

---

## 🚀 Installation & Usage

### Prerequisites

- Python 3.x
- Jupyter Notebook / JupyterLab

### Setup

```bash
# Clone the repository
git clone https://github.com/Henil846/ML-Heart-Disease-Project.git
cd ML-Heart-Disease-Project

# Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter notebook

# Launch Jupyter Notebook
jupyter notebook Project1.ipynb
```

### Quick Start

1. Open `Project1.ipynb` in Jupyter Notebook
2. Update the dataset path in the data loading cell to match your local setup
3. Run all cells sequentially

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python 3** | Programming language |
| **NumPy** | Numerical computing |
| **Pandas** | Data manipulation & analysis |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical data visualization |
| **Scikit-learn** | Machine learning models & evaluation |
| **Jupyter Notebook** | Interactive development environment |

---

## 📁 Project Structure

```
heart-disease-project/
│
├── Project1.ipynb          # Main Jupyter Notebook with full analysis
├── README.md               # Project documentation (this file)
└── .gitignore              # Git ignore rules
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Henil** — [@Henil846](https://github.com/Henil846)

---

> ⭐ If you found this project helpful, consider giving it a star!
