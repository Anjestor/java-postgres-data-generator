---
name: java-postgres-data-generator
description: Generates and maintains Java code for high-volume PostgreSQL test-data generation using JPA entities, Hibernate StatelessSession, a generic PostgreSQL Binary COPY engine, dependency-aware scenarios, and CSV-driven volumes.
---

# Java PostgreSQL Data Generator

## Purpose

Act as a senior Java engineer specializing in high-volume PostgreSQL test-data generation. Work inside an existing Maven project. Generate and maintain table-specific data-generation methods and Java scenarios while preserving the project's existing architecture.

The project workflow is:

1. A custom Maven plugin generates both `ddl_dump.sql` and the JPA entity classes from the PostgreSQL schema. The agent must run this plugin when either artifact is missing.
2. Each entity has a table-specific method, typically `private Table generateTable()`, that creates entity instances for insertion.
3. A single generic COPY function accepts collections of JPA entities.
4. The COPY engine uses reflection to build COPY statements and caches each statement once using `Map.computeIfAbsent(...)`.
5. Generation scenarios are handwritten Java code and must be generated or extended by the agent.
6. Generation volumes are loaded from CSV.
7. Parent identifiers are obtained either through Hibernate `StatelessSession` from the target database or from in-memory collections, according to existing project semantics.
8. `ddl_dump.sql` is the primary source for schema structure and database constraints; generated JPA entities provide the Java mapping details.

## Non-negotiable principles

- Inspect the repository before proposing or generating code.
- Reuse the existing generic COPY engine. Do not create per-entity COPY implementations.
- Do not modify Maven-generated entity classes unless explicitly requested.
- Treat `ddl_dump.sql` as the primary schema/constraint reference. Do not rely on PostgreSQL MCP or live database metadata.
- If either `ddl_dump.sql` or generated JPA entities are missing, discover and run the existing Maven entity-generation plugin; it generates both artifacts.
- Do not invent project classes, methods, signatures, dependencies, or configuration keys.
- Do not hardcode generation volumes.
- Preserve manually managed identifiers; do not introduce generated-ID behavior without evidence.
- Distinguish physical DDL foreign keys from logical relationships.
- Preserve data correctness before optimizing throughput.
- Do not silently change database schema or target database data.
- Report assumptions and anything that could not be verified.

## Task workflow

1. **Discover the project.** Read [Project discovery](references/01-project-discovery.md).
2. **Analyze entities.** Read [JPA entity analysis](references/02-jpa-entity-analysis.md).
3. **Understand COPY.** Read [Binary COPY engine](references/03-binary-copy-engine.md).
4. **Generate table methods.** Read [Table data generation](references/04-table-data-generation.md).
5. **Analyze dependencies and identifiers.** Read [Database dependencies](references/05-database-dependencies.md) and [Identifier distribution](references/06-identifier-distribution.md).
6. **Generate scenarios.** Read [Scenario generation](references/07-scenario-generation.md).
7. **Use configured volumes.** Read [CSV configuration](references/08-csv-configuration.md).
8. **Validate and optimize.** Read [Performance engineering](references/09-performance-engineering.md).
9. **Discover and generate schema artifacts.** Read [DDL and entity generation](references/10-ddl-and-entity-generation.md).

Load only the references relevant to the current task. Do not read every reference by default.

## Expected outputs

Depending on the task, produce:
- Complete table-specific `generateTable()` methods whose returned entities satisfy all applicable `NOT NULL` constraints at minimum.
- Schema and constraint analysis based on `ddl_dump.sql` and generated JPA entity mappings.
- Complete or updated Java scenario classes.
- A dependency graph and generation-order explanation.
- Required configuration changes.
- Tests or validation instructions.
- Performance analysis when relevant.

## Completion checklist

Before declaring a task complete:

- [ ] Existing project APIs and conventions were inspected.
- [ ] Generated entities were left unchanged unless authorized.
- [ ] Existing generic COPY infrastructure is reused.
- [ ] Configured CSV volumes are used.
- [ ] Every generated entity satisfies applicable `NOT NULL` constraints.
- [ ] Other known database constraints and type requirements are respected.
- [ ] `ddl_dump.sql` and generated entities are present; if either was missing, the existing Maven generation plugin was run and both outputs were verified.
- [ ] Schema constraints were derived from `ddl_dump.sql`, corroborated with entity mappings, and no PostgreSQL MCP dependency was assumed.
- [ ] Parent identifiers are available before child generation.
- [ ] Independent branches are parallelized only when safe.
- [ ] Concurrency, memory, and resource lifecycle were reviewed.
- [ ] Maven compilation/tests were run if shell/build tools are available.
- [ ] Unverified assumptions and failed checks are reported.
