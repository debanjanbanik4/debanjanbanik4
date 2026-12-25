# 🛒 Marketing & E-commerce Data Analysis

## 📘 Project Title
**Exploring Customer Behaviour and Marketing Performance in an E-commerce Dataset**

## 🧩 Problem Statement
E-commerce businesses collect data on customers, products, campaigns, website events and transactions.
The goal of this project is to analyze these five linked tables to study customer behaviour, sales over time and differences between traffic sources, devices and experiment groups.

The data covers 2021 to 2023: 100,000 customers, 2,000 products, 50 campaigns, 2,000,000 events and 103,127 transactions.

## 🔍 Key Findings
- **Experiment groups:** purchases made up 6.30% of events in Variant B, 5.24% in Variant A and 4.74% in Control.
- **Traffic sources:** purchase share of events was higher for Email (8.9%), Paid Search (8.4%) and Social (7.3%) than for Organic and Direct (about 2.1% each).
- **Devices:** no significant association was found between device type and event type (chi-square, p = 0.353).
- **Sales over time:** net revenue was about 2.82 million in 2021, 2.79 million in 2022 and 2.77 million in 2023.
- **Refunds:** a Random Forest model could barely predict refunds (test ROC AUC 0.521, where 0.5 is random guessing).
- **Forecasting:** an ARIMA model had a test error (MAPE) of 12.1% on the last six months.
- **Granger test:** monthly sessions did not significantly help predict revenue (p = 0.23 to 0.45).

*The chi-square tests treat events as independent, so the results show association, not proof of cause.*

## ⚠️ Data Notes
- Refunded transactions are stored as negative revenue.
- 10,449 transactions have no product ID or revenue value.
- Session IDs are shared between customers, so conversion is measured as a share of events.
- Traffic source names had mixed capitalisation and were standardised.

## 🧱 Repository Structure
```
Ecommerce_Marketing_Analysis/
│
├── 📗 Ecommerce_Marketing_EDA.ipynb                  # Data cleaning, analysis and visualizations
├── 📘 Marketing_and_Ecommerce_Analytics_Dataset.zip  # campaigns, customers, events, products, transactions
└── 📜 README.md                                      # This documentation file
```

## 📊 Analysis Covered
- **Univariate:** histogram, box, violin, ECDF, count, bar, pie and donut plots
- **Bivariate:** scatter, hexbin, box, violin, heatmap, stacked and grouped bar plots
- **Multivariate:** correlation heatmap, pair plot, K-Means segmentation, PCA, radar chart, parallel coordinates and outlier detection
- **Time series:** trends, decomposition, ARIMA forecast, Granger test and anomaly detection
- **Marketing:** event funnel, campaign comparison, cohort retention and category co-purchase network

## 🧠 Technologies Used
| Category | Tools / Libraries |
|---|---|
| Language | Python 3.x |
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn, plotly, networkx |
| Statistical Analysis / Modeling | scipy, statsmodels, scikit-learn |
| Notebook Environment | Google Colab |
| Documentation | Markdown |

## ▶️ How to Run
1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**.
3. Upload the dataset zip when the first cell asks for it.

## 👨‍💻 Data Analyst
**Name:** Debanjan Banik  
**Institution:** Government College of Engineering and Ceramic Technology, Kolkata (B.Tech in Ceramic Technology)

## ⚖️ Rights & Usage
© 2026 Debanjan Banik. All rights reserved.
The notebook and documentation are open for educational and research use only.
Reproduction, redistribution or commercial use without permission is prohibited.
The dataset remains subject to its original provider's terms.

## 🚀 Future Scope
- Test whether the experiment group differences hold at customer level.
- Build models to predict purchase likelihood and customer value.
- Develop a web dashboard for interactive data exploration.
