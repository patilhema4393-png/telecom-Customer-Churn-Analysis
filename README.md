# telecom-Customer-Churn-Analysis
Exploratory data analysis and churn driver modeling on 7,043 telecom customers using Python (Pandas, Matplotlib) to identify key attrition factors and retention strategies.
Telecom Customer Churn Analysis


Project Overview

Analyzed 7,043 customer records from a synthetic telecom dataset (telecom_customers.csv) to calculate overall customer attrition, uncover the primary drivers of churn, and recommend actionable retention strategies.
• Overall Churn Rate: 26.34% (1,855 churned out of 7,043 customers)
• Tools Used: Python (pandas, matplotlib), Google Colab

Key Findings


1. Churn by Contract Type


Contract Type	Customers	Churned	Churn Rate
Month-to-month
	3,955	1,658	41.92%
One year
	1,440	135	9.38%
Two year
	1,648	62	3.76%

1. Churn by Contract TypeExport to Sheets

2. Churn by Tenure Group


Tenure (Months)	Customers	Churned	Churn Rate
0–12 months
	3,195	1,367	42.79%
13–24 months
	488	144	29.51%
25–48 months
	937	150	16.01%
49–72 months
	2,423	194	8.05%

2. Churn by Tenure GroupExport to Sheets

3. Churn by Payment Method


Payment Method	Customers	Churned	Churn Rate
Net banking (manual)
	2,326	720	30.95%
Cash at store
	987	293	29.69%
Card (auto)
	1,610	368	22.86%
UPI AutoPay
	2,120	474	22.36%

3. Churn by Payment MethodExport to Sheets

4. Churn by Monthly Charges Band


Charge Band	Customers	Churned	Churn Rate
Low (₹199 – ₹618)
	2,348	310	13.20%
Medium (₹619 – ₹913)
	2,347	642	27.35%
High (₹913 – ₹1,390)
	2,348	903	38.46%

4. Churn by Monthly Charges BandExport to Sheets

Top 3 Churn Drivers

1. Early Tenure (0–12 months): 42.79% churn vs. 12.68% for customers past year one (+30.11 pp).
2. Month-to-Month Contracts: 41.92% churn vs. 6.38% for annual contracts (+35.54 pp).
3. High Monthly Charges (₹913+): 38.46% churn vs. 20.28% for lower/medium tiers (+18.18 pp).

Actionable Retention Recommendations

1. 90-Day New User Onboarding Program: Proactively engage new subscribers during their first 12 months to lower early churn from 42.8% to under 32%.
2. Annual Plan Migration Incentives: Offer a 10–15% discount or free add-on to convert high-risk month-to-month users onto 1-year plans.
3. Bill-Shock Alerts & UPI AutoPay Cashback: Introduce tailored mid-tier bundles for ₹913+ users and incentivize manual payers to switch to UPI AutoPay.
