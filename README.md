Global Transaction & Risk Management Dashboard

A high-performance Power BI dashboard designed to monitor global financial operations, analyze consumer spending behaviors, and track systemic risk indicators.

This repository contains the layout architecture, data definitions, and documentation for transforming raw transactional data into actionable business and security intelligence.

📊 Business Context & Objective
The primary goal of this dashboard is to provide immediate, scannable oversight of transaction velocity alongside critical risk metrics. It bridges the gap between business growth teams (tracking merchant revenue and demographics) and risk compliance teams (monitoring system vulnerabilities).

Based on the January 2025 dataset, the dashboard surfaces a high-volume financial environment (₹9.91bn total volume) currently experiencing a critical System Fraud Rate of 5.04%, signaling an urgent need for targeted security interventions.

🎨 Dashboard Architecture
The layout is built on a single-screen, non-scrollable application grid using an optimized card-container design framework to ensure visual scannability.

⚙️ Technical implementation (DAX Measures)
To construct this dashboard in Power BI, a dedicated measures table [_All Measures] was established using the following DAX calculations:

1. Total Revenue
Code snippet
Total Revenue = SUM('TransactionData'[Transaction_Amount])
Formatting: Currency (₹), display units scaled to Billions (bn).

2. Total Transactions
Code snippet
Total Transactions = COUNT('TransactionData'[Transaction_ID])
Formatting: Whole number with thousand separators (,).

3. Average Transaction Value
Code snippet
Avg Txn Value = AVERAGE('TransactionData'[Transaction_Amount])
Formatting: Currency (₹), display units scaled to Thousands (K).

4. System Fraud Rate
Code snippet
System Fraud Rate = AVERAGE('TransactionData'[Is_Fraud])
Formatting: Percentage (%) with two decimal places.

📈 Key Data Insights & Recommendations
🚨 1. Immediate Security Audit for Desktop and POS Channels
Insight: Fraud distribution is heavily saturated across all touchpoints, but Desktop and POS terminals represent the largest vulnerability areas.

Action: Deploy immediate multi-factor authentication (MFA) step-up challenges for web browser sessions, and introduce merchant endpoint validation protocols for high-volume POS systems.

⚠️ 2. Risk Mitigation for the 5.04% Fraud Rate
Insight: The industry safety benchmark for financial transaction networks is under 1%. At 5.04%, the platform is in a critical danger zone, risking severe network chargeback penalties and merchant account restrictions from payment processors (Visa/Mastercard).

Action: Tighten real-time risk-scoring rules within the processing gateway to automatically flag and hold transactions exhibiting high-risk velocity signals.

📉 3. End-of-Month Data Logging Investigation
Insight: Transaction volume remains robust and flat throughout the month but suffers a sudden, unnatural cliff drop-off between Day 29 and Day 30.

Action: Investigate the ETL pipeline to verify if data ingestion for the final days of January was truncated or delayed during the collection phase.
