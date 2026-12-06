---
name: analyze-api-contract
description: Read an API contract to identify business-facing behavior, validation and integration gaps.
---
# Analyze Api Contract

Status: newly formalized guidance. Prior use of a standalone skill is not claimed. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
Authorized API documentation or schema, relevant business scenario.

## Procedure
1. Locate endpoint, version, request/response, authentication requirements and known limits.
2. Identify field types, required/conditional fields, rules, errors and relevant behavior.
3. Trace documentation references; separate documented facts from inference.
4. Summarize implications and clarification questions; reference full schemas rather than duplicating them.

## Output
API analysis with contract references, business rules, gaps.

## Boundaries
No credentials, unapproved endpoint calls, or invented API behavior. Follow shared instructions in `AGENTS.md`.
