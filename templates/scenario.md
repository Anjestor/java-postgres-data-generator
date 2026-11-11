# Scenario Template

Use this as a checklist, not as a literal Java implementation.

```java
// Resolve configured volumes.
// Generate root tables.
// Invoke the existing generic COPY function.
// Make parent identifiers available.
// Generate dependent tables in dependency order.
// Run independent branches concurrently only when safe.
// Propagate failures and release resources.
```

Before producing Java code, inspect an existing scenario and match its exact class contract, orchestration API, transaction semantics, and executor lifecycle.
