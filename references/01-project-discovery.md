# Project Discovery

## Goal

Build an accurate understanding of the existing Maven project before changing it.

## Inspect

- Maven modules, `pom.xml` files, profiles, and dependency versions.
- Configured JDK and compiler target.
- Source and generated-source directories.
- `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}`, its configured Maven goal/profile/properties, and its outputs (`ddl_dump.sql` plus generated JPA entities).
- `ddl_dump.sql` location and whether it is present/current.
- Whether generated entity classes are present and where they are written.
- Generic Binary COPY implementation.
- `Table` abstraction and its collection semantics.
- Existing `generateTable()` methods.
- Existing handwritten scenarios and their base classes/interfaces.
- `StatelessSession` usage and query utilities.
- CSV parsing and volume configuration.
- Executors, queues, transaction boundaries, and connection-pool configuration.
- Existing tests and build commands.

## Database command safety during discovery

Repository inspection and local code generation do not authorize database changes. Do not execute DDL, DML, bulk writes, migration commands, or session-changing SQL during discovery. In particular, never issue `SET search_path` (including `SET search_path TO ...`) to make schema discovery or plugin execution work. Use schema-qualified names and existing read-only configuration instead.

Before running `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}`, inspect its configuration and documented behavior for database side effects. Run it only if its database interaction is limited to read-only schema metadata retrieval and it does not execute state-changing SQL or session-changing commands. If this cannot be established from repository configuration/documentation, stop and ask the user; do not assume the plugin is safe because its purpose is code generation.

## Schema artifact bootstrap

`{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` generates both `ddl_dump.sql` and JPA entity classes. Before analyzing tables:

1. Locate `ddl_dump.sql` and the generated entity source directory.
2. If **either** `ddl_dump.sql` or the generated entity classes are missing, inspect `pom.xml`, plugin configuration, Maven profiles, project documentation, and existing scripts to determine the exact `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` goal and required properties.
3. Run `{{SCHEMA_GENERATION_MAVEN_PLUGIN}}` using the discovered invocation. Do not guess a plugin coordinate, goal, profile, or property.
4. Verify that both `ddl_dump.sql` and the entity classes now exist and are non-empty.
5. If the plugin cannot be run (missing Maven, credentials, required configuration, or execution failure), report the exact blocker. Do not proceed as if schema metadata were complete; ask for the missing artifacts or access.

Do not run unrelated build goals or modify plugin configuration merely to force generation without authorization.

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
