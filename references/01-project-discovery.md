# Project Discovery

## Goal

Build an accurate understanding of the existing Maven project before changing it.

## Inspect

- Maven modules, `pom.xml` files, profiles, and dependency versions.
- Configured JDK and compiler target.
- Source and generated-source directories.
- Custom entity-generation Maven plugin and its output.
- Generic Binary COPY implementation.
- `Table` abstraction and its collection semantics.
- Existing `generateTable()` methods.
- Existing handwritten scenarios and their base classes/interfaces.
- `StatelessSession` usage and query utilities.
- CSV parsing and volume configuration.
- Executors, queues, transaction boundaries, and connection-pool configuration.
- Existing tests and build commands.

## Questions to answer from source

- What exactly does `Table` contain and return?
- Does `generateTable()` return a populated table, a batch, or a lazy/streaming abstraction?
- What is the exact generic COPY method signature?
- How does the COPY engine discover columns and their order?
- How is COPY metadata cached?
- Who owns transaction begin, COPY completion, commit, and rollback?
- How are table generators invoked?
- How are scenarios registered and executed?
- How are volumes retrieved from CSV?
- How are task failures propagated?

## Rules

- Do not guess APIs from names.
- Prefer a nearby working implementation over a newly invented abstraction.
- Identify generated files and avoid editing them.
- If project patterns conflict, describe the conflict and follow the most recent active implementation unless evidence indicates otherwise.

## Deliverable

Create an internal map of relevant classes, method signatures, responsibilities, and dependencies. Include it in the response only when useful or requested.
