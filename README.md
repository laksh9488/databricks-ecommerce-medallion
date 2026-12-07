# Databricks E-Commerce Medallion Pipeline & BI Dashboard

An end-to-end E-Commerce analytics pipeline and BI dashboard built in **Databricks** under Unity Catalog (`workspace.ecommerce_e2e`) using a **Bronze → Silver → Gold** medallion architecture, orchestrated via a multi-task Databricks Job on Serverless compute, and backed by materialized datasets and a SQL Warehouse.

## Architecture Overview

- **Bronze Layer (Raw Ingestion):** `bronze_customers`, `bronze_orders`, `bronze_products`
- **Silver Layer (Cleansing, Enrichment & Rejection):** `silver_orders`, `silver_orders_enriched`, `silver_orders_rejected`
- **Gold Layer & Auditability:**
  - `gold_daily_sales` (`order_date`, `category`, `total_orders`, `delivered_revenue`, `returned_amount`, `delivered_orders`, `returned_orders`)
  - `gold_customer_ltv` (`customer_id`, `name`, `city`, `purchase_frequency`, `total_spend`, `spend_rank`)
  - `pipeline_audit_log` (pipeline execution & run history tracking)
- **Orchestration & BI:** Multi-task workflow (`Bronze_Task` → `Silver_Task` → `Gold_Task`) on Serverless compute + published Databricks dashboard using `Serverless Starter Warehouse` and materialized Gold datasets.

## Key Artifacts
- **Notebooks:** Bronze ingestion and workflow notebooks
- **Documentation:** Interview preparation & requirement audit guide PDF
