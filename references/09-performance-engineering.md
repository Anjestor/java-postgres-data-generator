# Performance Engineering

## Goal

Optimize throughput without sacrificing correctness or exhausting memory/database resources.

## Memory

Inspect entity count, chunk/batch size, identifier collection size, queue capacity, temporary allocations, retained references, and GC behavior.

Avoid:
- Unbounded queues.
- Duplicating large identifier collections.
- Loading complete entities when only keys are needed.
- Retaining completed batches.
- Unnecessary object copies.

## Concurrency

Inspect worker count, connection-pool capacity, executor lifecycle, shared mutable state, producer-consumer balance, interruption, and failure propagation.

Avoid uncontrolled thread creation, excessive synchronization, deadlocks, starvation, and unbounded task submission.

## PostgreSQL

Consider WAL generation, index and unique-constraint maintenance, deferred constraints, disk throughput, replication, connection limits, and transaction duration.

## COPY measurements

Where possible, measure separately:
- COPY initialization.
- Binary data transfer.
- COPY completion.
- Transaction commit.

Do not assume increasing chunk size or worker count improves performance.

## Benchmarking

Capture relevant metrics:
- Records per second.
- Total duration.
- COPY duration.
- Commit duration.
- Peak heap.
- Worker count.
- Chunk size.
- Database wait events and resource utilization.

## Optimization procedure

1. Identify the suspected bottleneck.
2. Establish a comparable baseline.
3. Change one meaningful variable at a time.
4. Run the same workload.
5. Compare throughput and resource use.
6. Verify data correctness.
7. Report measured results and limitations.

Never claim an optimization is proven without measurements.
