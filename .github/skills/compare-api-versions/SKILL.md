---
name: compare-api-versions
description: Compare supplied API versions or contract revisions and identify relevant BA impacts.
---
# Compare Api Versions

Status: candidate guidance; prior use must be verified before any adoption claim. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
Two versioned contracts, scope and known integrations.

## Procedure
1. Identify versions and changed endpoints or fields.
2. Compare types, requiredness, semantics, errors and compatibility.
3. Map each meaningful difference to affected behavior and potential tests.
4. Record unknowns and whether migration decisions are pending.

## Output
Delta table with evidence, impact and questions.

## Boundaries
Do not claim versions are current without verification; no automatic migration. Follow shared instructions in `AGENTS.md`.
