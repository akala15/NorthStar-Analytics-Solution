# 📍 NorthStar Urban Mobility: Integrated Analytics Solution

## 📋 Project Overview
This project provides a comprehensive analytics and data engineering solution for NorthStar Urban Mobility, a service facing operational challenges due to fragmented data environments. 

## 🏗️ Technical Architecture
The solution integrates structured and unstructured operational data:

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **NoSQL Database** | MongoDB Atlas | Unstructured complaints & app events. |
| **Data Processing** | Python (Pandas) | Cleaning, correlation, and ingestion. |
| **Relational Analytics** | SQL (sqldf) in R | Normalizing operational zones. |

## 🔍 Key Findings
* **Central Zone Bottleneck:** Identified as the primary failure point after normalizing fragmented zone names.
* **Airport Cost Outlier:** Analysis revealed ~40% higher energy costs for airport routes.
* **Override Correlation:** Proven negative link between manual route overrides and customer ratings.

## ⚡ Optimization
Implemented a **B-Tree index** on `customer_id` in MongoDB, reducing query complexity from a full collection scan (`COLLSCAN`) to an efficient index scan (`IXSCAN`).
