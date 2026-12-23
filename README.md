# 📉 E-Commerce Customer Churn & Lifetime Value (LTV) Analytics

An end-to-end customer analytics pipeline applying **RFM (Recency, Frequency, Monetary) segmentation** and predictive risk scoring to identify at-risk customers and quantify prospective Customer Lifetime Value (LTV).

## Visualizations
![Churn Risk vs Spend](churn_risk_scatter.png)

## Business Problem & Key Insights
Retaining existing e-commerce customers costs significantly less than acquiring new ones. This pipeline analyzes transaction histories across 500 customers to segment churn probability and guide targeted retention campaigns.

* **High-Risk Segment:** Flagged customers with churn scores > **0.65** represent unrealized LTV opportunities requiring immediate re-engagement offers.
* **Monetary Retention:** High-value purchasers showing elevated recency days are isolated to prevent high-tier revenue loss.

## Tech Stack
* **Language:** Python 3.10+ (Pandas, NumPy, Matplotlib, Seaborn)
* **Tools:** JupyterLab, Git, GitHub

## Repository Structure
```text
.
├── 03_Ecommerce_Churn_LTV_Analysis.ipynb  # Main Analysis & RFM Pipeline
├── customer_churn_ltv_data.csv            # Customer Transaction Dataset
├── churn_risk_summary.csv                 # Segmented Risk Metrics Summary
├── churn_risk_scatter.png                 # Spend vs. Churn Risk Visualization
├── requirements.txt
└── README.md
```

## How to Run Locally
```bash
git clone https://github.com/sudo-khan/ecommerce-churn-ltv-analytics.git
cd ecommerce-churn-ltv-analytics
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
