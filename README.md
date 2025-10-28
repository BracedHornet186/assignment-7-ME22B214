# DA5401 A7 — Multi-Class Model Selection using ROC and Precision-Recall Curves
**Author:** Yash Purswani\
**Roll Number:** ME22B214

## Overview
This project performs **model selection** for the **[Landsat Satellite](https://archive.ics.uci.edu/dataset/146/statlog+landsat+satellite)** dataset using multiple classification algorithms.  
The analysis evaluates each model’s performance using **ROC (Receiver Operating Characteristic)** and **Precision–Recall (PR)** curves in a **multi-class** setting.  
The goal is to compare and interpret classifier performance across different evaluation metrics and identify the most suitable model for the task.

## Objective
To compare six machine learning classifiers on the Landsat dataset and evaluate them using **macro-averaged ROC-AUC** and **Average Precision (AP)** metrics.

**Models Implemented:**
1. **K-Nearest Neighbors (KNN)**
2. **Decision Tree Classifier**
3. **Dummy Classifier (Prior-based baseline)**
4. **Logistic Regression (One-vs-Rest)**
5. **Gaussian Naïve Bayes (GNB)**
6. **Support Vector Classifier (SVC)**

Additionally:
- **Random Forest** and **XGBoost** are explored as advanced ensemble methods.
- A custom **Always-Class-1** classifier demonstrates the concept of **AUC < 0.5**.

## Dataset Description
- **Dataset:** Statlog (Landsat Satellite)  
- **Source:** UCI Machine Learning Repository  
- **Files:** `sat.trn` (training set) and `sat.tst` (testing set)  
- Each record corresponds to a **3×3 pixel neighborhood**, with 36 features (4 spectral bands × 9 pixels) and one class label (1–7).  
- The task is to classify the **central pixel** based on its neighborhood values.

## Methodology
1. **Data Loading:**  
   Load `sat.trn` and `sat.tst`, combine or use separately for training/testing.

2. **Preprocessing:**  
   - Standardize features using `StandardScaler`.  
   - Encode labels as contiguous integers for model compatibility.

3. **Model Training:**  
   Train each classifier using scikit-learn implementations.

4. **Evaluation Metrics:**  
   - **Accuracy**, **Weighted F1-score**  
   - **ROC-AUC** (One-vs-Rest macro-average)  
   - **Average Precision (AP)** (macro-average)

5. **Visualization:**  
   - Plot **macro-averaged ROC** and **Precision–Recall** curves for all models.  
   - Analyze and compare performance across models.

## Key Insights
- **KNN** achieved the **highest Macro-Averaged AUC** and **Average Precision**, effectively capturing non-linear decision boundaries.  
- **Dummy Prior** showed **AUC ≈ 0.5** and **AP ≈ 0.167**, representing random prediction.  
- **SVC** and **KNN** provided the best trade-off between **precision** and **recall**.  
- **Random Forest** and **XGBoost** performed strongly due to their ability to learn complex, non-linear relationships.  
- The **Always-Class-1** classifier produced a **straight diagonal ROC** (AUC = 0.5), confirming no discriminative ability.

## File Structure

- `ME22B214_A7.ipynb` → Main notebook with code, plots, and explanations.
- `sat.trn` → Training Dataset.
- `sat.tst` → Test Dataset.
- `README.md` → Project overview and insights.

## Tools and Libraries
- Python 3.x
- Libraries: `numpy`, `pandas`, `scikit-learn`, `xgboost`, `matplotlib`

## How to Run  
1. Install required libraries:  
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib
2. Place `sat.trn` and `sat.tst` in the working directory
3. Open the notebook:
    ```bash
    jupyter notebook ME22B214_A7.ipynb
4. Run all cells to reproduce results.