# 📉 E-Commerce Customer Churn & Lifetime Value (LTV) Analytics

An end-to-end customer analytics pipeline applying **RFM (Recency, Frequency, Monetary) segmentation** and predictive risk scoring to identify at-risk customers and quantify prospective Customer Lifetime Value (LTV).

## 📌 Business Problem & Key Insights
Retaining existing e-commerce customers costs significantly less than acquiring new ones. This pipeline analyzes transaction histories across 500 customers to segment churn probability and guide targeted retention campaigns.

* **High-Risk Segment:** Flagged customers with churn scores > 0.65 represent **unrealized LTV opportunities** requiring immediate re-engagement offers.
* **Monetary Retention:** High-value purchasers showing elevated recency days are isolated to prevent high-tier revenue loss.

## 📊 Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Tools:** Ubuntu Linux, JupyterLab, Git, GitHub

## 📁 Repository Structure
```
.
├── 03_Ecommerce_Churn_LTV_Analysis.ipynb  # Main Analysis & RFM Pipeline
├── customer_churn_ltv_data.csv            # Raw Customer Transaction Dataset
├── churn_risk_summary.csv                 # Segmented Risk Metrics Summary
├── churn_risk_scatter.png                 # Spend vs Churn Risk Visualization
└── README.md                              # Documentation
```

## 🚀 How to Run Locally
1. Clone the repository: `git clone git@github.com:sudo-khan/ecommerce-churn-ltv-analytics.git`
2. Navigate into directory: `cd ecommerce-churn-ltv-analytics`
3. Launch JupyterLab: `jupyter lab`
