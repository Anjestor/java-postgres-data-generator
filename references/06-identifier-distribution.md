# Identifier Distribution

## Goal

Select a correct and memory-conscious way to provide parent identifiers to child generators.

The project currently uses database retrieval through Hibernate `StatelessSession` and in-memory collections, including `List` and `ArrayBlockingQueue`.

## StatelessSession retrieval

Use when identifiers are already stored in PostgreSQL and need to be selected.

Requirements:
- Select only required identifier columns.
- Avoid loading complete entities.
- Inspect fetch-size and streaming support in the actual Hibernate/API version.
- Avoid retaining an unnecessarily large result set.
- Consider query cost and database load.

## List

The existing project uses a List in cases without relevant DDL FK constraints.

Before using it, establish whether the list is:
- Reusable by multiple children.
- Randomly accessed or sequentially traversed.
- Read concurrently.
- Mutated after publication.
- Small enough to fit in memory.

## ArrayBlockingQueue

The existing project uses `ArrayBlockingQueue` when DDL FK constraints require coordinated producer-consumer behavior.

Before using it, establish:
- Queue capacity.
- Number of producers and consumers.
- Whether identifiers are consumed exactly once.
- How producers signal completion.
- How failures and interruption are propagated.
- Whether consumers can block forever.
- Whether multiple child tables need the same identifiers.

## Selection checklist

1. Are parent rows already persisted?
2. Are parent identifiers produced in this run?
3. Are identifiers reusable or consumable?
4. How many child tables depend on the parent?
5. Is generation concurrent?
6. Are physical DDL FKs present?
7. What is the identifier count and memory budget?
8. Does the existing scenario require a particular ordering?

A queue consumes elements; a List normally permits reuse. Do not use a single queue for multiple child generators if that unintentionally partitions identifiers and leaves some children without required values.

Do not change existing strategy semantics without explaining the behavior change and obtaining authorization where needed.
