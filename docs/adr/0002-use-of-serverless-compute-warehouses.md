# Use of Serverless Compute Warehouses

## Context

The team requires a compute resource for SQL queries that is available quickly and does not require significant infrastructure administration overhead.

## Decision

We will use **Serverless SQL Warehouses** as the primary compute resource. In enterprise environments, these warehouses will be scaled using **T-shirt sizes** (e.g., X-Small, Medium, Large).

## Rationale

Serverless compute provides strong price-performance through elastic scaling and fully Databricks-managed infrastructure. A key advantage is speed: the compute system typically starts within **~2 to 5 seconds**. In addition, query results are cached, which can substantially improve performance for repeated executions of the same or similar queries.

## Consequences

- Analysts can start working immediately without waiting for server provisioning.
- Query History enables monitoring and diagnosing the performance of each executed query.
- To control costs, automated schedules must be managed carefully to avoid keeping compute active unnecessarily.
