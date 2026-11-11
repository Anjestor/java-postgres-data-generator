# CSV Volume Configuration

## Goal

Use CSV as the source of truth for table generation volumes.

## Inspect before changing

Determine:
- File location and discovery mechanism.
- Encoding and delimiter.
- Header names.
- How tables are identified.
- How numeric values are parsed.
- How missing entries are handled.
- Whether duplicate entries are possible.
- How configuration is exposed to generators and scenarios.

Do not invent a new CSV format or parser when the project already has one.

## Requirements

- Never hardcode generation volumes in generated Java methods or scenarios.
- Use the existing configuration layer.
- Validate missing table entries.
- Validate malformed and negative volumes.
- Identify duplicate or conflicting table entries.
- Preserve backward compatibility unless a format change is requested.

## Scenario integration

Scenarios should obtain volumes through the existing configuration abstraction. Do not put CSV parsing into each table generator unless that is the established project design.

When reporting configured volumes, use values read from the actual CSV file; never fabricate example values as if they were real configuration.
