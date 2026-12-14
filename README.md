# 🩺 Student Health Risk Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![CatBoost](https://img.shields.io/badge/CatBoost-final%20model-yellow) ![Balanced Accuracy](https://img.shields.io/badge/balanced%20accuracy-94.9%25-brightgreen)

End-to-end multiclass classification project featuring EDA, feature engineering, class-weight optimization, CatBoost/XGBoost modeling, and performance optimization for Balanced Accuracy on a large-scale healthcare dataset.
The dataset is publicly available from the Kaggle Playground Series Season 6 Episode 7 competition and is not included in this repository due to GitHub file size limitations.

## 🚀 Project Highlights

- End-to-end machine learning pipeline for multiclass student health risk prediction.
- Performed comprehensive Exploratory Data Analysis (EDA) and missing value analysis.
- Engineered domain-inspired features to improve predictive performance.
- Addressed severe class imbalance using balanced class weights.
- Built and compared CatBoost and XGBoost models.
- Evaluated models using Stratified K-Fold Cross Validation.
- Achieved **94.92% Validation Balanced Accuracy** using CatBoost.
- Achieved **94.90% Kaggle Public Leaderboard Balanced Accuracy**.

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Dataset] --> B[Data Loading]
    B --> C[Exploratory Data Analysis]
    C --> D[Data Cleaning]
    D --> E[Feature Engineering]
    E --> F[Handling Missing Values]
    F --> G[Class Weight Computation]
    G --> H[CatBoost Model]
    G --> I[XGBoost Model]
    H --> J[Model Evaluation]
    I --> J
    J --> K[Feature Importance Analysis]
    K --> L[Final Submission]
```

## 📊 Results

The final CatBoost model was developed through an iterative machine learning pipeline involving:

- Feature Engineering
- Balanced Class Weights
- Stratified K-Fold Cross Validation
- Hyperparameter Tuning

### Model Performance

| Model | Validation Balanced Accuracy | Kaggle Public Leaderboard |
|-------|------------------------------:|--------------------------:|
| CatBoost (Baseline) | 87.19% | — |
| XGBoost + Class Weights + Hyperparameter adjustment| 89.91% | — |
| CatBoost + Class Weights | 94.91% | — |
| **CatBoost + Class Weights + Feature Engineering (Final)** | **94.92%** | **94.90%** |

## 📝 Repository Notes

To keep the repository lightweight and reproducible:

- Intermediate datasets are not included.
- Trained model files are omitted.
- Generated outputs such as temporary CSVs and cached files are excluded.
- All preprocessing, feature engineering, model training, and evaluation code required to reproduce the results is included.
- The original dataset can be downloaded from the Kaggle competition page.

## 👥 Contributors

This project was completed collaboratively by:

- Subhechha Bharatiya https://github.com/socio000
- Vishwajeet Gupta https://github.com/vishwajeetguptaiitbhu
- Priti Gupta https://github.com/Avanjhni

Each contributor participated in different stages of the project, including data analysis, feature engineering, model development, experimentation, and evaluation.
