# 🛍 Customer Segmentation using K-Means (Online Retail Dataset)
## 📌 Project Overview

The goal of this project is to segment customers of an online retail store based on their purchase behavior. We use K-Means Clustering to identify different groups of customers, which helps the business design targeted marketing strategies.
We use the Online Retail dataset, which contains transactional data of a UK-based retail store.

## ⚙️ Tech Stack
- Python 🐍
- Pandas, NumPy (Data Manipulation)
- Matplotlib, Seaborn (Visualization)
- Scikit-learn (ML Model, Preprocessing)

## 📂 Dataset
The dataset (`Online_Retail.xlsx`) contains:
- **InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country**

- ## 🔑 Steps

1. **Data Cleaning**
   - Removed missing `CustomerID`s  
   - Removed negative quantities and unit prices  
   - Created `TotalAmount = Quantity × UnitPrice`

2. **RFM Analysis**
   - Recency = Days since last transaction  
   - Frequency = Number of transactions  
   - Monetary = Total money spent  

3. **Outlier Treatment**
   - Used **IQR method** to remove extreme values  

4. **Feature Scaling**
   - Applied **StandardScaler** for normalization  

5. **K-Means Clustering**
   - Determined optimal `k` using the **Elbow Method**  
   - Applied K-Means to segment customers  

6. **Cluster Analysis**
   - Profiled each cluster based on RFM values
  
   ## 📊 Results (Cluster Profiles & Business Actions)

| Cluster | Recency (days) | Frequency | Monetary | Customers | Interpretation | Business Action |
|---------|----------------|-----------|----------|-----------|----------------|-----------------|
| 0       | 44 | 60 | 952 | 2726 | Active / Medium-value customers | Upsell & cross-sell campaigns to increase spending and move them toward VIP cluster |
| 1       | 22 | 287 | 4899 | 499 | Best customers / Loyal high spenders 💎 | Reward with loyalty programs, exclusive offers, and early access to maintain engagement |
| 2       | 248 | 25 | 389 | 1068 | Churned / At-risk customers ❌ | Re-engage with win-back offers, personalized discounts, and reminders to prevent attrition |
