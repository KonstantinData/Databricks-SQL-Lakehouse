
# Mastering the Lakehouse: A Practitioner’s Guide to Databricks SQL

This repository contains the practitioner-oriented notes and workflow guidance derived from the report **“Mastering the Lakehouse: A Practitioner’s Guide to Databricks SQL”**. It is intended for analytics and BI practitioners who are transitioning from traditional data warehouses to **Databricks SQL** and the **Lakehouse** architecture.

> Scope: Databricks SQL usage patterns (warehouse setup, Unity Catalog navigation, SQL editor productivity, visualizations/dashboards, collaboration/scheduling, and performance profiling).

---

## Contents

- [What is Databricks SQL and the Lakehouse?](#what-is-databricks-sql-and-the-lakehouse)
- [Environment Setup: SQL Warehouse](#environment-setup-sql-warehouse)
- [Unity Catalog Navigation: Three-Level Namespace](#unity-catalog-navigation-three-level-namespace)
- [SQL Editor Productivity and AI Assistance](#sql-editor-productivity-and-ai-assistance)
- [Visualizations and Dashboards](#visualizations-and-dashboards)
- [Collaboration, Sharing, and Scheduling](#collaboration-sharing-and-scheduling)
- [Performance Tracking: Query History and Profiling](#performance-tracking-query-history-and-profiling)

---

## What is Databricks SQL and the Lakehouse?

Databricks SQL supports a **Lakehouse** architecture: a unified data platform combining:

- **Data lake storage** (cost-effective, flexible)
- **Data warehouse capabilities** (high-performance SQL, ACID transactions)
- **Governance** via **Unity Catalog**
- **Federation** (querying across disparate systems from a single interface)

The goal is to avoid siloed “lake vs. warehouse” workflows by enabling data engineering, analytics, and AI workloads in one governed environment.

---

## Environment Setup: SQL Warehouse

All SQL execution in Databricks runs on a **SQL Warehouse** (the query engine). For most users, **Serverless Compute** is the default recommendation in the report due to managed scaling and fast startup times.

### Quick Start Checklist

- [ ] Sign up for Databricks Free Edition (personal email; no credit card required per report)
- [ ] Switch to **SQL** using the sidebar switcher
- [ ] Open **SQL Warehouses** and start the pre-configured warehouse (play button)
- [ ] Confirm status is **Running** (green)

### Free vs. Enterprise (Summary)

| Feature        | Free Edition               | Enterprise Edition                      |
| -------------- | -------------------------- | --------------------------------------- |
| Warehouse size | Fixed (2x Small)           | Configurable “T-Shirt” sizes (XS–XL) |
| Compute types  | Serverless only            | Serverless, Pro, Classic                |
| Provisioning   | Pre-configured (read-only) | Unlimited custom warehouses             |
| Management     | Fully managed              | Configurable infra & scaling            |

---

## Unity Catalog Navigation: Three-Level Namespace

Databricks uses a **Three-Level Namespace** (Unity Catalog’s organizational structure):

1. **Catalog** (top level container, e.g., `samples`)
2. **Schema / Database** (logical grouping within a catalog, e.g., `bakehouse`)
3. **Objects**
   - **Tables**: physical data (Delta)
   - **Views**: saved queries exposed as virtual tables
   - **Volumes**: governed storage for non-tabular data (images, PDFs, etc.)

The report uses the system-provided `samples.bakehouse` dataset as the learning map in Free Edition.

---

## SQL Editor Productivity and AI Assistance

Databricks SQL Editor is positioned as an AI-augmented workspace to accelerate analysis.

### Key Capabilities Highlighted

- **Natural language → SQL generation** via “Generate”
  - Example intent: “Give me the count of payment methods”
- **Column exploration** via “Explore”
  - Select fields visually instead of manually typing long column lists
- **Natural language filtering** in results
  - Typing terms like “Visa” produces a generated filter behavior (conceptually a `WHERE` clause)

### Tip: Avoid Redundant Naming

Attach your warehouse with **Connect**, then set **Catalog** and **Schema** context so you can query with short names, e.g.:

- Prefer: `SELECT * FROM sales_transactions`
- Instead of repeating: `SELECT * FROM samples.bakehouse.sales_transactions`

---

## Visualizations and Dashboards

Databricks SQL supports building BI-style visualizations without exporting to external tools.

### Workflow

1. Run a query (manual SQL or AI-generated aggregation)
2. Click **+** above the results table → **Visualization**
3. Choose chart type (Bar, Line, Pie, etc.)
4. Configure axes, labels, and display options

### Export Options

- **Data exports**: CSV / Excel
- **Chart exports**: PNG

---

## Collaboration, Sharing, and Scheduling

The report emphasizes team workflows with role-based controls for sharing queries and dashboards.

### Sharing Roles (as described)

| Role   | Permissions                                 |
| ------ | ------------------------------------------- |
| Manage | Full control (edit/run/share settings)      |
| Edit   | Modify SQL and visualization settings       |
| Run    | Execute to refresh data; cannot change code |
| View   | View saved results and underlying SQL       |

### Scheduling

Queries can be scheduled to refresh (daily/weekly/custom cron), creating a job to keep dashboards current.

#### Caution (Free Edition Credit Consumption)

The report warns against high-frequency refresh schedules (e.g., “Every 1 minute” indefinitely) because warehouses can spin up for each refresh and consume credits quickly. Pause or delete schedules after testing.

---

## Performance Tracking: Query History and Profiling

Operational awareness is treated as part of the practitioner workflow.

### Caching Behavior (as described)

- **Cold run (scanned)**: initial execution may take ~12+ seconds due to data file scanning
- **Warm run (cached)**: repeat runs often ~2–3 seconds due to retrieving results from memory

### Query History

Tracks operational metadata such as user, duration, statement ID, and command types (`SELECT`, `DROP`, `ALTER`, etc.).

### Query Profile Stages (example)

When scanned, profiling may show phases like:

1. Scanning (read Delta files)
2. Aggregation (grouping / reducing row counts)
3. Column-to-row conversion (for result rendering)

Cached runs may show that scanning/conversion steps are skipped.

---

## License / Attribution

This README is derived from the provided report text and is intended as a condensed operational reference. If you plan to publish externally, ensure you have rights to redistribute the original report content.
