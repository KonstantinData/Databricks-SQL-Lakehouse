# Standardizing on Medallion Architecture

## Context

Data must be transformed from its raw state into a form optimized for business intelligence (BI) consumption.

## Decision

The project will standardize on the **Medallion architecture** with the following layers:

**Bronze** → **Silver** → **Gold**

## Rationale

This architecture creates a clear separation of responsibilities. Data engineers build pipelines to transform data from Bronze to Silver and ultimately to Gold. The analytics team primarily consumes the Gold layer, where data is represented as aggregated, insight-optimized views intended for reporting and dashboarding.

## Consequences

- The BI team works exclusively with curated, high-quality data.
- The complexity of preprocessing is reduced for end users working in the SQL Editor.
