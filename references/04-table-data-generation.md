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
- Populate optional columns according to project conventions and available reference data.
- Set parent identifiers where required.
- Respect database constraints and PostgreSQL types.
- Add entities using the actual `Table` API.
- Return the result in the format expected by the generic COPY function.

## Optional PostgreSQL reference data

If a PostgreSQL MCP tool is available, configured, and authorized for read-only inspection, use it as an optional source of reference data:

1. Check whether the target table already contains records.
2. If it does, inspect only a small, relevant sample and only the columns needed to understand valid value shapes, formats, ranges, and relationships.
3. Use those records as examples for generating plausible values consistent with the existing table.
4. Do not copy existing rows wholesale.
5. Do not reuse existing primary keys or unique values where doing so could cause conflicts.
6. Do not assume sampled values represent every valid value or the complete business domain.
7. Minimize retrieved data; do not retrieve sensitive or unnecessary columns.

If MCP is unavailable, access is denied, or the table is empty, continue using schema metadata, entity mappings, existing project generators, and conservative synthetic values. Do not make MCP access a prerequisite for generating the method.

## Validity priority

Use this priority order:

1. Never violate `NOT NULL` constraints.
2. Respect all other known database constraints and type requirements.
3. Use available, authorized table samples as optional reference for realistic value shapes.
4. Use conservative synthetic values when reference data is unavailable.

If a required value cannot be generated safely because its domain or relationship is unknown, state the uncertainty and ask for the missing information rather than inventing a potentially invalid value.

## Data generation

Reuse existing generators and utilities. Generate UUIDs, strings, numeric values, dates/timestamps, booleans, arrays, and FK values according to actual schema constraints.

Use deterministic values when the project requires reproducibility. Do not introduce a new random-data library without justification.

## Memory

Inspect whether `Table` retains all entities or supports chunking/streaming. Do not create duplicate large collections or retain completed batches unnecessarily. If the existing API forces large in-memory materialization, report the limitation rather than silently changing the architecture.

## Output

Generate complete methods with imports/helpers where necessary. Do not generate COPY infrastructure in this file.
