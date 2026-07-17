# 🍷 Wine Quality Prediction using Machine Learning

An end-to-end Machine Learning project that predicts whether a wine is of **Good** or **Bad** quality based on its physicochemical properties.

This project demonstrates the complete ML workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, hyperparameter tuning, and feature importance analysis.

---

## 📌 Project Overview

Wine quality is influenced by several chemical properties such as acidity, alcohol content, pH, sulphates, and more.

The objective of this project is to build a Machine Learning model capable of classifying wines into:

- ✅ Good Quality (Quality ≥ 7)
- ❌ Bad Quality (Quality < 7)

---

## 📂 Dataset

The dataset contains **1,599 wine samples** with **11 physicochemical features**.

### Features

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

Target Variable:

- Quality Label
  - 1 → Good Quality
  - 0 → Bad Quality

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 📊 Project Workflow

### 1. Data Loading

- Imported dataset
- Explored dataset using:
  - head()
  - info()
  - describe()

---

### 2. Exploratory Data Analysis (EDA)

- Checked missing values
- Analyzed feature distributions
- Generated correlation heatmap
- Identified relationships between features and wine quality

---

### 3. Feature Engineering

Converted the original quality score into a binary target:

- Quality ≥ 7 → Good (1)
- Quality < 7 → Bad (0)

---

### 4. Data Preprocessing

- Train-Test Split
- StandardScaler
- Feature Selection

---

### 5. Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier

---

### 6. Hyperparameter Tuning

Optimized the best-performing model using **GridSearchCV**.

---

### 7. Feature Importance Analysis

Analyzed the most influential features affecting wine quality.

Top contributing features included:

- Alcohol
- Sulphates
- Volatile Acidity

---

## 📈 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 86.56% |
| Decision Tree | 87.19% |
| K-Nearest Neighbors | **88.13%** ✅ |

KNN achieved the highest accuracy and was selected as the final model.

---

## 📁 Project Structure

```
Wine-Quality-Prediction/
│
├── Wine_Quality_Prediction.ipynb
├── winequality.csv
├── README.md
└── images/
```

---

## 🚀 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data Cleaning
- Exploratory Data Analysis
- Correlation Analysis
- Feature Engineering
- Classification Algorithms
- Model Evaluation
- Hyperparameter Tuning
- Feature Importance Analysis
- End-to-End Machine Learning Workflow

---

## 🔮 Future Improvements

- Experiment with Random Forest and XGBoost
- Handle class imbalance using SMOTE
- Deploy the model using Streamlit or Flask
- Create an interactive web application for predictions

---

## 👨‍💻 Author

**Yash Budhiraja**

Aspiring AI/ML Developer passionate about building practical Machine Learning and AI applications.

GitHub: https://github.com/YashBudhiraja

---

⭐ If you found this project helpful, feel free to star the repository!