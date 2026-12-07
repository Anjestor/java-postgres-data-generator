# Validation Approval and Smoke Tests

## Goal

Add a deliberate final validation stage after code generation and non-database checks. The agent must ask the user before executing a smoke test or dry run that may interact with or write to a database.

## Global database-command restriction

No database-changing or session-changing command may be executed without explicit approval for that exact operation. This includes DDL, DML, `COPY FROM`, migrations, bulk imports, `SET`, `RESET`, `DISCARD`, role changes, and `SET search_path` / `SET search_path TO ...`. A dry run is not exempt if it executes any such command.

Approval for a smoke test or dry run authorizes only the exact operations described in the approval request. It does not authorize schema changes, migrations, session configuration changes, or extra setup/cleanup commands that were not disclosed. If the test requires any additional database command, stop and obtain separate explicit approval before running it. Do not use `SET search_path` to resolve schema names; use schema-qualified names or existing connection configuration.

## Stage 1: Finish safe checks first

Before asking for permission:

- Review the generated diff.
- Check that generated methods and scenarios use real project APIs.
- Verify CSV volume lookup and dependency ordering.
- Run static checks and Maven compilation/tests that do not execute the generated data-generation scenario or write to the target database, when available.
- Identify any test command that may initialize, truncate, insert, COPY, update, or otherwise mutate database state. Treat it as database-writing unless proven otherwise.

Do not label a database-writing test as a harmless dry run.

## Stage 2: Present the test plan and request permission

Ask the user for explicit approval before starting either test. Explain, in plain language:

- Target environment/database and connection profile (never reveal credentials).
- Whether the proposed test is a dry run, smoke test, or both.
- Exact smoke volumes from the CSV/configuration and the expected tables/record counts.
- Whether the test actually performs Binary COPY, commits transactions, or only validates/prepares data.
- Expected side effects and approximate runtime/resource impact when known.
- How the test data will be identified and rolled back or deleted afterward.
- Any reason rollback/cleanup may be impossible or incomplete.

Ask a clear question that requires an affirmative response. Silence, earlier general task authorization, or permission to edit code is not approval to write to the database.

Approval applies only to the described plan. If the target database, volumes, write behavior, or cleanup plan changes materially, pause and ask again.

## Stage 3: Execute the approved dry run

After approval:

1. Run only the approved dry-run command/configuration.
2. Capture complete relevant logs and error messages.
3. If errors occur, diagnose the root cause from the code, configuration, logs, and schema artifacts.
4. Fix errors in the generated code/configuration where appropriate; do not mask errors, weaken constraints, or silently change the schema.
5. Re-run the dry run and repeat diagnosis/fixes until all resolvable errors are gone.
6. If an error is caused by unavailable infrastructure, missing permissions, unavailable dependencies, or another external blocker, explain why it cannot be fixed in code and stop rather than looping indefinitely.
7. Report the final command, outcome, and any remaining warnings.

A dry run may still write data. If it performs COPY or commits, it requires the same explicit approval and cleanup precautions as a smoke test.

## Stage 4: Execute the approved smoke test and verify COPY

After approval, execute the exact configured smoke volume. Do not substitute full production-scale CSV volumes.

Verify, for every expected table:

- The intended smoke volume from CSV/configuration.
- The number of rows actually copied/inserted, using reliable COPY/application results and, where permitted by the approved plan, database-side counts.
- Whether each dependency stage completed.
- Whether any table was skipped, partially copied, or copied more than once.
- Whether the test ended successfully or failed partway through.

Compare actual copied row counts with the expected smoke volumes. Do not report success merely because the process exited with code zero. If counts cannot be verified, state that explicitly.

If the smoke test fails after partially copying data, determine which tables and how many rows were affected before cleanup.

## Stage 5: Roll back or clean up smoke data

Prefer transaction rollback when the existing implementation keeps the smoke operation within a transaction and the COPY/commit lifecycle supports rollback.

If the smoke process commits data or uses multiple transactions:

1. Determine whether test rows can be unambiguously identified using generated IDs, a dedicated test marker, an isolated schema/database, or another verified project mechanism.
2. If safe and authorized by the user's approval, use the project's established cleanup mechanism or a narrowly scoped deletion strategy.
3. Respect FK dependency order when deleting data (children before parents).
4. Verify cleanup by checking the affected test identifiers/row counts where possible.
5. Never truncate tables or delete rows based on broad guesses.
6. Never delete pre-existing or ambiguous records.
7. If safe rollback/cleanup cannot be established, do not attempt destructive cleanup. Stop and report the exact residual data risk and request user direction.

The user's approval to run a smoke test includes cleanup only when the cleanup method and scope were described in the approval request. If the required cleanup differs materially from that plan, ask again before deleting data.

## Final report

Report these separately:

- Code generation and compilation status.
- Dry-run status, including number of debug/fix/retry cycles and unresolved blockers.
- Smoke-test expected versus actual copied rows per table.
- Whether the test committed data.
- Rollback/cleanup method and verification result.
- Any remaining test data or uncertainty.

Never claim that data was copied, rolled back, or deleted unless the evidence confirms it.
