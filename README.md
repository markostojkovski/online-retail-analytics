# Online Retail Analytics — Segmentation, Market Basket Analysis & Recommendations

A big data analytics pipeline on the UCI Online Retail II dataset (1.07M transactions, 2009–2011), covering customer segmentation, association mining, and a collaborative filtering recommendation system. Built as part of an MSc Big Data module.

## What this covers
- **Data preprocessing** — merged two years of transaction data, removed 34,335 duplicate rows, handled nulls (retaining guest checkouts for EDA/market-basket while excluding them from customer-level analysis), and derived time-based fields
- **Exploratory analysis** — total revenue of £18.86M across the period, with strong pre-Christmas seasonality (November peak), Thursday as the busiest trading day, and the UK accounting for the large majority of revenue across 43 countries
- **Customer segmentation** — RFM (Recency, Frequency, Monetary) features clustered via KMeans (k=4, selected via elbow method), splitting 5,878 customers into Champions, Loyal Customers, At Risk, and Lost segments — revealing that a handful of top accounts generate a disproportionate share of revenue
- **Market basket analysis** — FP-Growth mining of 259 frequent itemsets and 44 association rules, surfacing strong product-variant affinities (lift up to 26x) with direct cross-sell/bundling implications
- **Recommendation system** — Alternating Least Squares (ALS) collaborative filtering on implicit purchase signals, generating top-10 recommendations for all 5,878 customers, evaluated via RMSE/MAE on held-out data

## Key findings
- Revenue is heavily seasonal and UK-concentrated, with a small number of high-value accounts driving outsized spend
- The largest customer segment ("At Risk") represents a clear win-back opportunity, while the "Lost" segment isn't worth heavy reinvestment
- Product-variant associations (color/size pairs) are strong and actionable for on-page cross-selling
- The recommendation model provides a working foundation for personalization, with known cold-start limitations for new customers/products

## Dataset
Uses the [Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository. Not included in this repo — download the file from the link above to run the notebook.

## Tech stack
Python · pandas · scikit-learn · mlxtend (FP-Growth) · implicit (ALS) · matplotlib · seaborn

## How to run
1. Download the dataset from the UCI link above
2. `pip install pandas numpy scikit-learn mlxtend implicit matplotlib seaborn openpyxl`
3. Open the notebook and run cells in order

## Notes
A full written report accompanies this analysis, covering methodology, business interpretation, and future work in more depth (RFM segmentation strategy, association rule interpretation, and recommendation system limitations).
