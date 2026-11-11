# Example: Scenario Shape

This is pseudocode for reasoning about dependencies. It is not compilable Java and must not be copied into a project without adapting it to actual APIs.

```java
// Generate and COPY root table A.
// Make A identifiers available to B and C.
// Generate and COPY B and C, potentially in parallel.
// Make B identifiers available to D.
// Generate and COPY D.
```

The agent must inspect existing scenario classes and use their real base classes, method signatures, executor utilities, and COPY invocation.
