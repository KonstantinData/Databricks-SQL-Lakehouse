
# ADR 0001: Choice of Lakehouse Architecture for Data Warehousing

## Status

**Accepted**

## Context

This project requires a modern cloud data warehousing solution that goes beyond running basic SQL queries. The target platform must also support data visualization and AI-assisted analytics. The chosen architecture must serve both data engineering workloads and business intelligence (BI) teams, enabling complex querying and dashboard development within a governed environment.

## Decision

We have chosen a **Lakehouse architecture** based on **Databricks SQL**. This architecture combines core capabilities of a traditional data warehouse (performance, ACID transactions, governance) with the flexibility and cost profile of a data lake—within a single platform.

The implementation includes the following core components:

- **Databricks SQL Workspace:** A dedicated environment tailored for analysts and BI teams.
- **Serverless Compute:** Fully managed infrastructure for elastic scaling and strong price-performance.
- **Unity Catalog:** A centralized governance layer for secure and consistent data management.
- **Three-Level Namespace:** Standardized organization of data objects using
  `Catalog` → `Schema/Database` → `Table/View/Volume`.

## Rationale

The Lakehouse model was selected for the following reasons:

1. **Unified Platform:** Enables data engineering, analytics, BI, machine learning, and generative AI workflows in a single governed system.
2. **AI Enablement:** Provides AI-driven productivity and usability features, such as an AI-assisted SQL editor and AI-enabled BI capabilities.
3. **Governance and Integration:** Unity Catalog enforces strong governance while supporting integration with external BI tools (e.g., Power BI).
4. **Lakehouse Federation:** Allows querying and accessing data from external databases or warehouses directly from the Lakehouse environment.

## Consequences

- **Medallion Architecture Alignment:** The team will follow a Medallion structure (Bronze, Silver, Gold). Analytics workloads will primarily consume **Gold-layer views** to derive insights.
- **Performance Efficiency:** Features such as **query result caching** significantly improve performance for repeated queries.
- **Collaboration:** Queries and artifacts can be shared within the workspace for team collaboration and co-development.
- **Automation:** SQL queries can be scheduled and executed as jobs using built-in scheduling capabilities.
- **Transparency and Diagnostics:** Query History provides detailed operational visibility for performance monitoring and troubleshooting across executed statements.
