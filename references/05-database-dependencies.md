# Database Dependency Analysis

## Goal

Build a logical dependency graph to determine safe generation order.

## Sources

Use available evidence in this order:
1. PostgreSQL metadata, if authorized and available.
2. DDL files.
3. Generated entity annotations.
4. Existing project documentation.
5. Existing scenarios.

Do not infer relationships from field names alone.

## Graph model

Represent each table as a node. A directed edge `A -> B` means B requires identifiers or data from A.

Example:

```text
A
├── B
│   └── D
└── C
```

Here B and C depend on A; D depends on B.

## Identify

- Primary and foreign keys.
- Parent and child tables.
- Multiple-parent dependencies.
- Independent tables.
- Self-references.
- Cycles.
- Logical relationships without physical DDL constraints.

## Ordering

Use topological ordering when possible. A parent must be generated and its required identifiers made available before dependent child generation.

Independent branches may run concurrently only if their data dependencies, shared state, connection use, and transaction behavior allow it.

## Cycles

For cycles:
1. Identify the strongly connected tables.
2. Inspect nullability and constraint deferrability.
3. Determine whether staged generation or deferred constraints are supported.
4. Check whether the project supports a later update/fix-up phase.
5. Do not invent an order that violates constraints.

Ask for missing information if no safe strategy can be established.

## Important distinction

A logical relationship is not necessarily a physical FK constraint. Keep both facts in the dependency model because they may affect identifier distribution and database enforcement differently.
