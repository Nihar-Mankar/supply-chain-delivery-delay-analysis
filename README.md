# 📦 Supply Chain Delivery Delay Analysis & Prediction

> Identifying why orders arrive late, what it costs the business, and predicting late deliveries before they happen.

## Overview
A global e-commerce company selling sporting goods and other products struggles with inconsistent delivery performance. Actual shipping times often miss scheduled timelines, leading to late deliveries and unpredictable profitability.

This project analyzes delivery operations, pinpoints bottlenecks, quantifies the profit impact of delays, and builds a machine learning model to predict late-delivery risk.

## Desired Outcome
Analyze delivery operations, identify bottlenecks, and build a predictive system to reduce delays, optimize shipping decisions, and improve overall profitability and efficiency.

## What's Inside
- Data cleaning and feature engineering
- Business KPIs (late delivery %, on-time %, 90th percentile delay, profit vs. loss)
- Profitability analysis by delay days
- Bottleneck detection and root cause analysis by region, shipping mode, segment and department
- Time-based delay patterns (month, day of week, hour)
- Late-delivery prediction using Random Forest with SMOTE class balancing
- Strategic recommendations

## Report Structure
1. Executive Summary
2. Business Context & Objectives
3. Key Performance Indicators (KPIs)
4. Profitability Analysis
   - 4.1 Profitability Distribution
   - 4.2 Delay Distribution & Profit vs. Delay Days
5. Bottleneck Detection
6. Root Cause Analysis
7. Time-Based Delay Patterns
8. Machine Learning Model Results
9. Strategic Recommendations
10. Conclusion

## Key Findings
- Late delivery rate: **54.71%** (94,523 of 172,765 orders), with **$2.1M** of profit at risk on delayed orders
- Highest-delay region / shipping mode: **Central Africa (58.7%) / First Class (100% late)**
- Peak delay months / hours: **August & September (55.4%) and December (55.2%) / 8 PM (57.1%), noon (56.7%) and 2 PM (56.0%)**
- Model recall for late deliveries: **75%** (Random Forest, 74% overall accuracy, 78% precision on late orders)

## Visuals
![Profitability Distribution](images/pie_chart.png)
![Delay Analysis](images/delay_analysis.png)

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn

## Dataset
DataCo Smart Supply Chain dataset. Download it from Kaggle and place the CSV (`DataCoSupplyChainDataset.csv`) in the project folder. It is not included here because of its size.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run the cells from top to bottom.

## Report
See [Report.pdf](Supply_Chain_Performance_Report.pdf) for the full analysis.

## Author
Nihar Mankar | [LinkedIn](https://www.linkedin.com/in/niharmankar/)
