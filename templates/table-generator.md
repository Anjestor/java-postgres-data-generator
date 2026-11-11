# Table Generator Template

Use this as a checklist, not as a literal Java implementation.

```java
private Table generateTable() {
    // Read the configured volume through the existing configuration API.
    // Create the Table using the actual project abstraction.
    // Generate entity instances.
    // MUST populate every applicable NOT NULL field with a type-compatible value.
    // Respect other known constraints (PK, UNIQUE, FK, CHECK, length/precision).
    // Optionally use a small authorized PostgreSQL sample as reference if the table is populated.
    // Never blindly copy rows or reuse conflicting identifiers.
    // Populate required parent identifiers.
    // Add entities using the actual Table API.
    // Return the result expected by the generic COPY function.
}
```

Before producing Java code, inspect an existing table generator and match its exact signatures, imports, helper methods, and collection behavior.
