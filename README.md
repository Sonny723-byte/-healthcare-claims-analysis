# Healthcare Claims, Appeals & Payment Integrity Analytics
**Author:** Taquesha S. Boyd | B.S. Data Analytics Candidate (Expected 2027) | A.S. Cybersecurity

### Portfolio Overview
A collection of end-to-end healthcare data analytics projects built with **SQL (SQLite)** and **Python (Pandas, Matplotlib)**. Drawing on 11+ years of internal healthcare claims, appeals, and compliance auditing experience, these notebooks analyze operational SLA bottlenecks, financial exposure from claim denials, and statistical fraud/upcoding anomalies across health plans.

---

### Projects in This Repository

#### 1. `1_Healthcare_Claims_Denial_Analysis.ipynb` — Claims & Appeals Root-Cause Analysis
* **Business Problem:** Identify top root causes driving claim denials, 30-day regulatory SLA breaches, and member/provider appeals across **DSNP, Medicare Advantage, and Commercial** plans.
* **SQL & Python Methods:** Built conditional `CASE WHEN` aggregations and multi-column `GROUP BY` queries in SQLite alongside Pandas data validation and Matplotlib visualizations to quantify billed dollars at risk.

#### 2. `2_Healthcare_Fraud_Anomaly_Detection.ipynb` — Payment Integrity & Provider Anomaly Detection
* **Business Problem:** Flag potential healthcare Fraud, Waste, and Abuse (FWA)—such as extreme upcoding and abnormal weekend billing spikes—for Special Investigations Unit (SIU) audit.
* **SQL & Python Methods:** Joined relational `providers` and `claims` tables using `LEFT JOIN`, `GROUP BY`, and `HAVING` clauses to establish peer billing benchmarks, and applied **Z-score statistical outlier detection** (>3 standard deviations) in Python to isolate high-risk claims.

