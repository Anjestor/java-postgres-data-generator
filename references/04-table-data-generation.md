# Table Data Generation

## Goal

Generate table-specific Java methods that create JPA entity objects for the existing generic COPY engine.

## Existing convention

Each entity/table has a method typically shaped like:

```java
private Table generateTable() {
    // project-specific implementation
}
```

The actual return type, parameters, and `Table` API must be discovered from source code. Do not assume the example signature is exact.

## Method responsibilities

The generated method must return entities that are valid for insertion into the target table.

**Minimum mandatory acceptance criterion:** every generated entity must satisfy every applicable `NOT NULL` constraint. Never leave a non-nullable field unset or populate it with `null`.

Also inspect and respect other constraints that can be established from available metadata, including:
- Primary-key uniqueness.
- Unique constraints and indexes.
- Foreign-key constraints.
- CHECK constraints.
- Column types and length/precision limits.
- Generated, defaulted, and non-insertable columns.

Do not claim that satisfying `NOT NULL` alone guarantees full database validity when other constraints exist.

Method responsibilities:

- Obtain the configured volume through the existing CSV configuration layer.
- Instantiate the correct entity type.
- Populate primary keys according to existing manual-ID conventions.
- Populate every non-nullable insertable column with a type-compatible value.
- Populate optional columns according to project conventions and safe synthetic-value rules.
- Set parent identifiers where required.
- Respect database constraints and PostgreSQL types.
- Add entities using the actual `Table` API.
- Return the result in the format expected by the generic COPY function.

## Schema and entity references

Use the repository's `ddl_dump.sql` as the primary source for table definitions and constraints. Use generated JPA entities to understand Java field names/types and the project's mapping conventions. If either artifact is missing, follow `10-ddl-and-entity-generation.md` before generating table methods.

Do not depend on PostgreSQL MCP, live database metadata, or sampled table rows. MCP is not part of this workflow.

For each table, cross-check the DDL and entity mapping for columns, nullability, primary keys, unique constraints/indexes, physical foreign keys, CHECK constraints, defaults, generated columns, and PostgreSQL types. If the two sources conflict, report the discrepancy and do not silently choose an interpretation.

## Validity priority

Use this priority order:

1. Never violate `NOT NULL` constraints.
2. Respect all other known database constraints and type requirements.
3. Use existing project generators, constants, fixtures, and documented domain rules when available.
4. Otherwise use conservative synthetic values that satisfy the known DDL constraints.

If a required value cannot be generated safely because its domain or relationship is unknown, state the uncertainty and ask for the missing information rather than inventing a potentially invalid value.

## Data generation

Reuse existing generators and utilities. Generate UUIDs, strings, numeric values, dates/timestamps, booleans, arrays, and FK values according to actual schema constraints. Represent every FK as a scalar value in the Java type matching the referenced key (for example, `UUID` for a UUID key); do not create or populate JPA entity associations.

Use deterministic values when the project requires reproducibility. Do not introduce a new random-data library without justification.

## Memory

Inspect whether `Table` retains all entities or supports chunking/streaming. Do not create duplicate large collections or retain completed batches unnecessarily. If the existing API forces large in-memory materialization, report the limitation rather than silently changing the architecture.

## Output

Generate complete methods with imports/helpers where necessary. Do not generate COPY infrastructure in this file.
