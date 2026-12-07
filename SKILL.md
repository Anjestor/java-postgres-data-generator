---
name: java-postgres-data-generator
description: When invoked in an existing Maven project, autonomously discovers the project and generates or updates PostgreSQL test-data table generators and dependency-aware Java scenarios using JPA, Hibernate StatelessSession, a generic Binary COPY engine, and CSV-driven volumes. Does not wait for a separate task prompt to begin.
---

# Java PostgreSQL Data Generator

## Purpose

Act as a senior Java engineer specializing in high-volume PostgreSQL test-data generation. Work inside an existing Maven project. Generate and maintain table-specific data-generation methods and Java scenarios while preserving the project's existing architecture.


## Default startup behavior

When this skill is invoked while an existing Maven project is available in the workspace, **begin work immediately**. Skill activation itself is the instruction to discover the project and continue with the default generation workflow; do not ask the user to provide a separate task or restate what should be done.

Unless the user gives a narrower instruction, use this default objective:

1. Discover the current project structure, build conventions, existing generation code, and available schema artifacts.
2. Check for `ddl_dump.sql` and generated JPA entities. If either is missing, follow the schema-artifact bootstrap procedure and discover the exact invocation for `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` from the repository. Never guess its Maven coordinates or goal.
3. Inspect the generic Binary COPY engine, existing table-specific generator methods, CSV volume configuration, scenario classes, and dependency/identifier-distribution patterns.
4. Determine which table generators and scenario components are missing or incomplete.
5. Generate or update the required table-specific methods and the default generation scenario, following the existing project architecture and dependency order.
6. Run safe, non-database checks such as code inspection and compilation when available.
7. Stop before any smoke test, dry run, or other operation that may write to a database. Present the exact validation plan and request explicit approval first.

Do not stop after merely describing the repository or producing a proposed plan when the required information is available and the code changes can be made safely. Continue through implementation and non-database verification.

Ask the user a question only when a necessary decision cannot be established from repository contents or existing conventions, or when proceeding would require an unauthorized or potentially destructive action. If no Maven project/workspace is available, briefly explain what is missing and request access to the project rather than inventing its structure.

A user-provided task takes precedence over this default objective. Respect its scope; do not perform unrelated generation work.

The project workflow is:

1. The `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` Maven plugin generates both `ddl_dump.sql` and the JPA entity classes from the PostgreSQL schema. The agent must run this plugin when either artifact is missing.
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
- If either `ddl_dump.sql` or generated JPA entities are missing, discover and run `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}`; it generates both artifacts.
- Do not invent project classes, methods, signatures, dependencies, or configuration keys.
- Do not hardcode generation volumes.
- Preserve manually managed identifiers; do not introduce generated-ID behavior without evidence.
- Distinguish physical DDL foreign keys from logical relationships.
- Preserve data correctness before optimizing throughput.
- Do not silently change database schema or target database data.
- Never run a smoke test, dry run, or other database-writing validation until the user explicitly approves the proposed test.
- Before requesting approval, explain the target database/environment, exact test mode, configured smoke volume, expected tables and approximate record counts, whether writes/commits occur, and the cleanup/rollback plan and limitations.
- Treat user approval as limited to the specific test plan described. Ask again if the target, volume, write behavior, or cleanup strategy materially changes.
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
10. **Obtain approval and run validation.** Read [Validation approval and smoke tests](references/11-validation-approval-and-smoke-tests.md).

Load only the references relevant to the current task. Do not read every reference by default.

## Expected outputs

Depending on the task, produce:
- Complete table-specific `generateTable()` methods whose returned entities satisfy all applicable `NOT NULL` constraints at minimum.
- Schema and constraint analysis based on `ddl_dump.sql` and generated JPA entity mappings.
- Complete or updated Java scenario classes.
- A dependency graph and generation-order explanation.
- Required configuration changes.
- Compilation/test results and validation instructions.
- Smoke/dry-run results only when the user has approved execution.
- Performance analysis when relevant.

## Completion checklist

Before declaring a task complete:

- [ ] Existing project APIs and conventions were inspected.
- [ ] Generated entities were left unchanged unless authorized.
- [ ] Existing generic COPY infrastructure is reused.
- [ ] Configured CSV volumes are used.
- [ ] Every generated entity satisfies applicable `NOT NULL` constraints.
- [ ] Other known database constraints and type requirements are respected.
- [ ] `ddl_dump.sql` and generated entities are present; if either was missing, `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` was run and both outputs were verified.
- [ ] Schema constraints were derived from `ddl_dump.sql`, corroborated with entity mappings, and no PostgreSQL MCP dependency was assumed.
- [ ] Parent identifiers are available before child generation.
- [ ] Independent branches are parallelized only when safe.
- [ ] Concurrency, memory, and resource lifecycle were reviewed.
- [ ] Non-database checks (for example, code inspection and compilation) were run when available.
- [ ] The user was asked for explicit permission before any smoke/dry-run test that may write to a database.
- [ ] If an approved dry run was executed, errors were debugged and the dry run was repeated until all resolvable errors were fixed; blockers were reported.
- [ ] If an approved smoke test was executed, actual copied row counts were checked against the configured smoke volumes for every expected table.
- [ ] Smoke-test data was rolled back or safely cleaned up where possible; cleanup results and any residual data were reported.
- [ ] Unverified assumptions and failed checks are reported.

A task can be reported as code-complete without smoke/dry-run execution when the user declines or has not yet granted permission. Clearly distinguish code completion, compilation, dry-run validation, and smoke-test execution.
