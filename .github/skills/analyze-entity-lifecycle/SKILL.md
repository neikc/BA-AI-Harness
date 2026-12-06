---
name: analyze-entity-lifecycle
description: Analyze state transitions and action eligibility when behavior depends on status, ownership or permissions.
---
# Analyze Entity Lifecycle

Status: newly formalized guidance. Prior use of a standalone skill is not claimed. See the [skill catalog](../../../docs/skill-catalog.md).

## Inputs
Entity, states, actors, events, evidence, proposed rules.

## Procedure
1. List known states and meanings; distinguish state from owner/location or other attributes.
2. Map state + actor + trigger + preconditions to resulting state and side effects.
3. Check invalid transitions, reversals and concurrent actions when relevant.
4. Flag missing decisions rather than completing an assumed lifecycle.

## Output
State/action matrix with evidence, confirmed rules and TBC.

## Boundaries
Do not assume every state is sequential or invent permitted actions. Follow shared instructions in `AGENTS.md`.
