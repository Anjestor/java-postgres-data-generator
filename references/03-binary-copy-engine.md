# PostgreSQL Binary COPY Engine

## Existing architecture

The project has one generic COPY function that:

1. Accepts a collection of generic JPA entities.
2. Uses reflection to construct PostgreSQL Binary COPY statements.
3. Caches each statement once using `Map.computeIfAbsent(...)`.
4. Executes Binary COPY into PostgreSQL.

Each entity has its own data-generation method, typically `private Table generateTable()`. The method returns data suitable for the generic COPY function.

## Required behavior

- Reuse the existing generic COPY function.
- Never generate a separate COPY implementation for each entity.
- Never duplicate reflection-based statement construction or caching.
- Do not replace Binary COPY with JPA `persist()` or per-row INSERT statements.
- Follow the existing `Table` abstraction and generic method signature.

## Inspect before changing

Understand:
- How entity metadata and table names are resolved.
- How insertable columns and column ordering are determined.
- How reflection accesses fields or getters.
- How Java values are encoded into PostgreSQL binary types.
- How nulls, UUIDs, arrays, timestamps, and numeric values are handled.
- How statement caching keys are formed.
- How COPY completion and transaction commit are managed.

## Correctness and performance

Do not assume reflection field order matches PostgreSQL column order. Do not introduce a new encoder without checking existing support.

Distinguish COPY initialization, data transfer, COPY completion, commit, and rollback. COPY completion does not necessarily commit the surrounding transaction. When diagnosing performance, measure transfer and commit separately where possible.

Avoid repeated metadata discovery, unnecessary temporary collections, and per-record SQL operations.
