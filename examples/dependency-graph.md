# Example: Dependency Graph

This is an illustrative example, not a description of the user's actual schema.

```text
A
├── B
│   └── D
└── C
    └── E
```

Edges:
- A -> B
- A -> C
- B -> D
- C -> E

Possible generation levels:
1. A
2. B and C
3. D and E

Parallel execution is only valid if the actual project semantics permit it, including identifier distribution, transaction boundaries, and resource limits.
