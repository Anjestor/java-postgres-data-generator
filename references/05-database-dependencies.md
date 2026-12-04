# Database Dependency Analysis

## Goal

Build a logical dependency graph to determine safe generation order.

## Sources

Use available evidence in this order:
1. `ddl_dump.sql` (primary authority for physical schema constraints and FK edges).
2. Generated JPA entity mappings (Java field/type corroboration).
3. Existing project documentation.
4. Existing scenarios.

Do not depend on PostgreSQL MCP or live database metadata. If `ddl_dump.sql` or generated entities are missing, bootstrap them using `10-ddl-and-entity-generation.md`.

Do not infer relationships from field names alone.

## Scalar foreign-key representation

JPA entities represent foreign keys as simple scalar fields whose Java type matches the referenced key type (for example, `UUID fk`). Do not infer JPA associations or introduce entity-valued relationship fields. Build the dependency graph from DDL FK constraints and documented logical relationships; scenario code handles identifier distribution.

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
