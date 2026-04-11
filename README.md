# 🏟️ Sports Fan Data Lakehouse Project

## 🎯 Project Overview
This project simulates a modern data engineering workflow for a sports organization. It migrates legacy ticketing and merchandise data into a **Modern Lakehouse (Medallion Architecture)** using DuckDB and SQL.

## 🏗️ Technical Architecture (Medallion)
- **Bronze Layer:** Raw CSV ingestion from Legacy SQL and External APIs.
- **Silver Layer:** Unified and cleaned fan activity table (Filtered 'shipped' orders, normalized dates).
- **Gold Layer:** High-level Fan 360 KPIs including LTV (Lifetime Value) and behavioral segmentation.

## 🛠️ Tech Stack
- **Engine:** DuckDB (OLAP Database)
- **Language:** Python (Pandas, Matplotlib)
- **Modeling:** SQL (CTEs, Unions, Window Functions)
- **Version Control:** Git & GitHub

## ✅ Data Quality & Validation
- Implemented checks for duplicate fan IDs.
- Validated revenue figures against negative values.
- Automated segment distribution reporting.
