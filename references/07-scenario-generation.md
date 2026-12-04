# Scenario Generation

## Goal

Generate complete Java scenario classes from the logical database model. Scenarios are currently handwritten, so inspect existing scenarios and generate code consistent with their conventions.

## Inputs

- Dependency graph.
- Existing table-generation methods.
- CSV volumes.
- Identifier distribution strategy.
- Scenario base class/interfaces.
- Existing executor, transaction, and COPY APIs.

## Procedure

1. Inspect at least one representative existing scenario.
2. Determine the scenario class contract and registration mechanism.
3. Build the dependency graph.
4. Determine generation order and required parent identifiers.
5. Select identifier distribution mechanisms.
6. Identify independent branches.
7. Generate the scenario using actual project APIs.
8. Validate every table and dependency.
9. Complete non-database validation and prepare a concrete smoke/dry-run plan.
10. Obtain explicit user approval before executing any smoke or dry-run test that can write to a database. Follow `11-validation-approval-and-smoke-tests.md`.

## Conceptual example

For A -> B, A -> C, and B -> D:

1. Generate A.
2. COPY A.
3. Make A identifiers available.
4. Generate B and C.
5. COPY B and C.
6. Make B identifiers available.
7. Generate D.
8. COPY D.

B and C may execute concurrently only if the existing execution model and identifier-sharing semantics make this safe.

## Requirements

- Use existing table generator methods; do not duplicate them.
- Obtain all volumes from CSV.
- Ensure parent identifiers are available before child generation.
- Avoid unnecessary serial execution of independent branches.
- Respect database connection limits and transaction boundaries.
- Propagate task failures.
- Handle interruption and executor shutdown.
- Prevent deadlocks and unbounded queues.
- Do not accidentally generate a table twice.
- Ensure configured volumes are fulfilled.

## Cycles

Do not emit arbitrary ordering for cyclic dependencies. Follow the cycle analysis in `05-database-dependencies.md` and request clarification if a safe strategy is not supported by the project.

## Validation

Check table coverage, dependency order, configured volumes, identifier availability, concurrency safety, failure propagation, and resource cleanup.

Before execution, present the proposed test plan and obtain explicit permission. A dry run that reaches the database or performs COPY is potentially data-writing and must not be treated as harmless. Do not execute it merely because code compilation succeeded.

Use `templates/scenario.md` as a conceptual example only. Actual Java code must compile against project APIs.
