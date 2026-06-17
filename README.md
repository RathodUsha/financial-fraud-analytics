# financial-fraud-analytics
Advanced SQL financial transaction auditing and fraud detection dashboard utilizing Python for ETL, window functions (LAG), and row-bounded moving averages.
#  Financial Transaction Auditing & Fraud Detection Analytics

An advanced financial data engineering and risk modeling project isolating fraudulent high-velocity spend patterns and moving averages using Python, Advanced SQL (SQLite), and time-series Power BI dashboard visuals.

##  Project Overview
This project simulates an internal corporate bank audit pipeline evaluating 1,500 continuous client ledger transactions. By building multi-layered advanced SQL sequence paths, this analysis successfully flags systemic card-cloning anomalies and tracks rolling consumer behavior spend changes to protect financial networks.

##  Tech Stack & Skills Used
- **Data Architecture & Generation:** Python (Pandas, NumPy)
- **Advanced Relational Database Querying:** SQL (SQLite)
- **Advanced SQL Concepts:** `LAG()` Window Functions, Partition Filtering, Running/Moving Averages (`ROWS BETWEEN`)
- **Risk Reporting & Visualisation:** Power BI Desktop (Time-Series Analytics)

##  Core Analytical Pipeline

### 1. Advanced Fraud Detection Query (`high_velocity_fraud.sql`)
- Applied the **`LAG()` window function** partitioned by discrete account IDs to measure elapsed temporal distances and transaction volume velocity across consecutive purchases.
- Successfully flagged high-velocity fraud vectors where single cards processed back-to-back tier-one retail purchases ($900+) within minimal hourly margins.

### 2. Operational Risk Moving Averages (`rolling_averages.sql`)
- Engineered **Frame-Bounded Window Functions (`ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`)** to model active transaction moving averages for real-time customer baselining.

##  Key Risk & Audit Findings
- **High-Velocity Indicators:** Isolating rapid succession spending spikes via vertical row lookbacks successfully catches card compromises without slowing down active production pipelines.
- **Anomalous Spikes:** Double-line temporal charts map exactly when a consumer's live purchase volume moves completely outside their historical 3-transaction moving boundary line.

##  Dashboard Preview
![Dashboard Screenshot](dashboard_screenshot.png)
