# Table Generator Template

Use this as a checklist, not as a literal Java implementation.

```java
private Table generateTable() {
    // Read the configured volume through the existing configuration API.
    // Create the Table using the actual project abstraction.
    // Generate entity instances.
    // MUST populate every applicable NOT NULL field with a type-compatible value.
    // Respect other known constraints (PK, UNIQUE, FK, CHECK, length/precision).
    // Use ddl_dump.sql and generated JPA mappings as schema references.
    // Do not rely on PostgreSQL MCP, live database metadata, or sampled table rows.
    // Never blindly copy rows or reuse conflicting identifiers.
    // Populate scalar FK values using the established identifier-distribution strategy.
    // Add entities using the actual Table API.
    // Return the result expected by the generic COPY function.
}
```

Before producing Java code, inspect an existing table generator and match its exact signatures, imports, helper methods, and collection behavior.
