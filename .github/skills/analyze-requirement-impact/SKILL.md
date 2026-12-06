---
name: analyze-requirement-impact
description: Assess dependencies, regressions and related cases for an enhancement or new feature.
---
# Analyze Requirement Impact

Status: newly formalized guidance. Prior use of a standalone skill is not claimed. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
Confirmed baseline, proposed change, relevant existing feature and entity rules.

## Procedure
1. Identify affected entities, actions, screens and integrations.
2. Compare direct changes, unchanged behavior and indirect effects.
3. Consider lifecycle, permissions, concurrency, stale data and validation only where relevant.
4. Separate confirmed impacts from risks and potential changes; prepare questions for decisions.

## Output
Impact matrix: scenario / baseline / proposed change / risk / decision status.

## Boundaries
Do not expand scope by treating every potential impact as a required change. Follow shared instructions in `AGENTS.md`.
