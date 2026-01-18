# Implementing the Three-Level Namespace with Unity Catalog

## Context

Efficient data analysis and governance require a clear, hierarchical organization of data objects across the Lakehouse.

## Decision

We will implement a **Three-Level Namespace** for identifying and referencing data objects using the following structure:

`Catalog` → `Schema/Database` → `Table/View/Volume`

## Rationale

This structure supports clean separation of concerns (for example, isolating environments using a dedicated **Dev catalog**). It is deeply integrated with Unity Catalog governance, enabling centralized access control management. Within the SQL Editor, catalog and schema can be set as defaults, allowing analysts to avoid specifying the full three-part name in every query.

## Consequences

- Data organization remains consistent across the entire Lakehouse environment.
- BI tools such as Power BI can integrate seamlessly with this structured and governed namespace.
