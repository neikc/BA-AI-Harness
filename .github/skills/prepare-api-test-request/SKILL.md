---
name: prepare-api-test-request
description: Prepare sanitized sample requests and candidate tests for an authorized API investigation.
---
# Prepare Api Test Request

Status: candidate guidance; prior use must be verified before any adoption claim. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
API contract, test objective, authorized sandbox details if supplied.

## Procedure
1. Identify endpoint and required fields from the contract.
2. Prepare minimal valid example payload with synthetic values and placeholders for secrets.
3. Derive relevant positive/negative cases and expected outcomes from documented rules.
4. Clearly label unexecuted requests and obtain permission before any execution.

## Output
Request example, test cases and expected outcomes; execution status.

## Boundaries
Never embed credentials or call an endpoint by default; do not fabricate results. Follow shared instructions in `AGENTS.md`.
