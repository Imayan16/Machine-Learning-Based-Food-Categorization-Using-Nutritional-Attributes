# 🥗 ML-based NutriClassifier

**ML-based NutriClassifier** is a machine learning project that classifies food items into multiple categories based on their nutritional attributes. This project demonstrates end-to-end ML development — including data preprocessing, feature selection, model training, evaluation, and visualization — using a synthetic food dataset.

---

## 📌 Problem Statement

In an age of increasing dietary awareness and health tracking, the ability to automatically classify foods based on their nutritional content can support better decision-making in diet planning, meal recommendation, and food labeling. This project builds traditional ML models to classify food items from tabular nutritional data into predefined food categories.

---

## 🔍 Objectives

- Classify food items based on nutritional features like protein, fat, sugar, sodium, etc.
- Compare multiple machine learning models and identify the best-performing one.
- Visualize classification metrics including accuracy, precision, recall, F1-score, and confusion matrix.

---

## 🗃️ Dataset

- **Name**: `synthetic_food_dataset_imbalanced.csv`
- **Type**: Tabular data
- **Features**:
  - Nutrients: `Protein`, `Fat`, `Carbs`, `Sugar`, `Sodium`, `Water_Content`
  - Others: `Serving_Size`, `Is_Vegan`, `Food_Name_*` (encoded)
  - **Target**: Food Category (multi-class)

---

## 🧪 Models Compared

- Logistic Regression  
- Decision Tree  
- Random Forest  
- K-Nearest Neighbors  
- Support Vector Machine  
- Gradient Boosting  
- XGBoost

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Results are saved in:
- `model_metrics_summary.csv`
- Confusion matrix plots (`.png`)

---

## 📈 Visualization

The project includes:
- Bar plots comparing model accuracy
- Heatmaps of confusion matrices
- Feature importance visualization

---

## 🛠️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ML-based-NutriClassifier.git
   cd ML-based-NutriClassifier
