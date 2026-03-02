# 🧬 Linear B-cell Epitope Prediction

## 📌 Overview
This project develops a machine learning pipeline to predict Linear B-cell Epitopes (LBEs) from high-dimensional protein feature data. The workflow integrates preprocessing, feature selection, class imbalance handling, and model evaluation for binary classification (Epitope vs Non-Epitope).

## 📊 Dataset
- ~45,000 samples and 1290 features  
- Binary classification: Epitope (majority) vs Non-Epitope (minority)  
- Highly imbalanced dataset  

## 🔍 Methodology
- Missing value imputation using KNN  
- Outlier detection with Isolation Forest  
- Min-Max feature scaling  
- Feature selection using Mutual Information  
- Group-based train/validation/test split (to prevent data leakage)  
- Class imbalance handling (oversampling, undersampling, cost-sensitive learning)  

## 🤖 Models
- Random Forest  
- XGBoost  
- Feedforward Neural Network (FFN)  

📈 Evaluation Metrics:
- Balanced Accuracy  
- Accuracy  
- Precision  
- Recall  
- F1-score  

## 🏆 Results
- Best model: Random Forest (cost-sensitive)  
- High overall accuracy (~97–98%)  
- Low balanced accuracy due to severe class imbalance  
- Strong performance on majority class  
- Weaker detection of minority class  

## 🛠️ Tech Stack
- Python  
- Scikit-learn  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Jupyter Notebook
