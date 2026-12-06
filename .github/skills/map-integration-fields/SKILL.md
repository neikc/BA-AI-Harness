---
name: map-integration-fields
description: Map fields between an internal model and an external contract or data source.
---
# Map Integration Fields

Status: newly formalized guidance. Prior use of a standalone skill is not claimed. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
Source schema, target schema, business mapping rules.

## Procedure
1. Identify mapping direction and authoritative field names.
2. Map direct, derived, conditional and value-transformed fields.
3. Document source, transformation, null handling and validation only where supported.
4. Flag unmapped fields and unconfirmed rules; verify with BA.

## Output
Table: No | Target field | API/source field name | Source | Remarks (adapt as needed).

## Boundaries
Do not assume defaults, rounding, conversions or fallback logic. Follow shared instructions in `AGENTS.md`.
