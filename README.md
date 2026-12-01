# German Credit Risk Analysis & Customer Segmentation

## About the Project
This project is a comprehensive data science study using the "German Credit Data" dataset. Its main goal is to analyze the characteristics of credit customers, group customers with similar characteristics, and predict credit risk (good/bad credit applications).

The project consists of three main stages:
1. **Exploratory Data Analysis (EDA):** Understanding the dataset, handling missing values, examining outliers and visualizing feature distributions to prepare the data for modeling.
2. **Contingency Analysis and Customer Segmentation (Clustering):** Clustering customers by their characteristics (age, credit amount, duration, etc.) and dividing them into specific risk groups or segments.
3. **Classification:** Classifying credit applications by risk profile using machine learning models and building predictive models for credit approval/rejection.

## Project Structure
- `01_EDA_Data_Exploration_Complete.ipynb`: Data preprocessing and exploratory data analysis steps.
- `02_Clustering_Customer_Segmentation.ipynb`: Notebook applying clustering algorithms for customer segmentation.
- `03_Classification_Complete.ipynb`: Classification analysis, including training and evaluating the credit risk prediction model.
- `german_credit_data_processed.csv`: Processed and cleaned structured dataset.
- `german_credit_data_clustered.csv`: Dataset with cluster numbers (segments) added after the clustering analysis.

## Technologies and Libraries
- Python
- Pandas, NumPy
- Scikit-Learn
- Matplotlib, Seaborn
- Jupyter Notebook

## How to Run
1. Clone the repository to your computer:
   ```bash
   git clone <repo-url>
   ```
2. Make sure the required libraries are installed (e.g. `pip install pandas numpy scikit-learn matplotlib seaborn`).
3. Start Jupyter Notebook or Jupyter Lab and run the `.ipynb` files in order.
