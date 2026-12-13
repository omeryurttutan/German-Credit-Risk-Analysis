# German Credit Customer Analytics: Segmentation and Savings Level Prediction

A data science project on the German Credit dataset (1,000 bank customers). The project explores the customers, groups them into segments with K-Means, and predicts each customer's **savings account level** (little, moderate, quite rich, rich) with three classification models.

**Tech stack:** Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn, Jupyter

## Why this problem?

A bank rarely knows the full financial situation of every customer. Predicting the savings level from basic information (age, job, housing, credit amount, loan duration and so on) can help a bank offer the right products to the right customers and understand them better.

## Dataset

German Credit dataset (a 9-feature version of the UCI Statlog German Credit data, available on Kaggle as *German Credit Risk*): 1,000 customers with age, sex, job, housing, saving account, checking account, credit amount, duration and purpose.

- **Missing values:** 183 in *Saving accounts* and 394 in *Checking account*. They were kept as a separate "Unknown" category instead of deleting 57.7% of the data.
- **Target classes are highly imbalanced:** little 603 (73.8%), moderate 103 (12.6%), quite rich 63 (7.7%), rich 48 (5.9%).

## Project structure

```
01_EDA_Data_Exploration_Complete.ipynb       # Exploratory data analysis and preprocessing
02_Clustering_Customer_Segmentation.ipynb    # K-Means customer segmentation
03_Classification_Complete.ipynb             # Savings level prediction (RF, SVM, KNN)
german_credit_data_processed.csv             # Cleaned and encoded data (output of notebook 01)
german_credit_data_clustered.csv             # Data with cluster labels (output of notebook 02)
```

## 1. Exploratory data analysis and preprocessing

- Descriptive statistics, seven visualizations and a correlation matrix (credit amount and duration are the most correlated features, r = 0.62).
- A t-test showing that the average credit amount differs significantly between male and female customers (p = 0.002).
- Outlier detection with two methods (Z-score and IQR). Instead of deleting outliers, a log transformation was applied to the credit amount, which reduced its skewness from 1.95 to about 0.13.
- Scaling with StandardScaler, ordinal encoding for savings and checking accounts, and one-hot encoding for sex, housing and purpose.

## 2. Customer segmentation with K-Means

Customers were clustered on seven features (age, credit amount, duration, job, savings, checking account and housing) after scaling. The number of clusters was chosen with the elbow method and silhouette analysis. **K = 4** was selected because it gives segments that are meaningful for a bank:

- **Young, budget customers:** youngest group (about 29 years), small and short-term loans
- **High-volume customers:** highest credit amounts and the longest loans (about 39 months)
- **Mature, conservative customers:** oldest group (about 49 years), small and short-term loans
- **Middle-aged, balanced customers:** around 35 years, low to medium credit amounts

The notebook also includes PCA visualizations of the clusters and business recommendations for each segment.

## 3. Savings level prediction

Three models were compared: **Random Forest, SVM and KNN**.

- Stratified train/test split, so all four classes appear in both sets
- The scaler was fitted only on the training data to avoid data leakage
- `class_weight='balanced'` for Random Forest and SVM because of the class imbalance
- Hyperparameter tuning with **GridSearchCV** and stratified cross-validation, with a paired t-test to check whether tuning really improved the results
- Feature selection with Random Forest feature importance and SelectKBest, and dimensionality reduction with PCA

**Results:** Random Forest and KNN performed best (F1 score about 0.63 in cross-validation). Tuning helped SVM the most, and this improvement was statistically significant. Credit amount, age and duration were the most important features, and 8 of the 15 features were enough to keep the same performance.

**Limitation:** Because almost three out of four customers are in the "little" class, the minority classes (especially "rich") are hard to predict, and accuracy alone gives a misleading picture. This is why the project focuses on F1 score and per-class results instead of accuracy.

## How to run

1. Install the packages:
   ```bash
   pip install pandas numpy scipy scikit-learn matplotlib seaborn jupyter
   ```
2. Download the German Credit Risk dataset (`german_credit_data.csv`) and put it in the same folder as the notebooks.
3. Run the notebooks in order (01 → 02 → 03).

> Note: Explanations and comments in the notebooks are in Turkish.

## Author

Ömer Talha Yurttutan · [LinkedIn](https://www.linkedin.com/in/%C3%B6mer-talha-yurttutan-15351723b/)
