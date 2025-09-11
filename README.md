# 🏦 Lending Club Loan Default Prediction

This project analyzes **Lending Club loan data (2007–2018)** to build a machine learning model that predicts whether a loan will be **fully paid** or **defaulted (charged off)**.  

## 🔑 What’s Inside
- **Data preprocessing**
  - Dropped high-missing and low-variance columns  
  - Removed identifier columns (e.g., `id`, `member_id`)  
  - Excluded **leakage features** that wouldn’t be available at loan origination (e.g., `total_pymnt`, `recoveries`)  

- **Target definition**
  - Converted `loan_status` into a binary variable:  
    - `0` → Fully Paid  
    - `1` → Charged Off / Default  
  - Dropped “Current” and “Late” loans (outcomes unknown)  

- **Exploratory Data Analysis (EDA)**
  - Distribution of defaults vs non-defaults  
  - Correlation and feature importance checks  
  - Insights into borrower behavior and credit risk factors  

- **Modeling**
  - Built classification models using scikit-learn  
  - Addressed class imbalance with stratified sampling and appropriate techniques  
  - Evaluated with ROC-AUC, Precision-Recall, and other metrics  

- **Insights**
  - Key drivers of default were identified  
  - Threshold tuning discussed for business applications  

---

For the **step-by-step workflow, code, and visualizations**, please open **[`notebook.ipynb`](notebook.ipynb)** in this repo.  
