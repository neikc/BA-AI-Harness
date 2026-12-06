# Workflow A — requirement to approved specification

Status: established practice, originally documented 15 October 2026. This version is a sanitized reconstruction and extension for the harness.

## 0. Review and map

Classify input using [input routing](input-routing.md). Identify the actual request (discussion, enhancement, new feature, revision, or domain discovery), existing scope, relevant artifacts and terminology. Read supplied requirements/mockups; map relevant current behavior and gaps. Domain discovery can stop at its knowledge output.

## 1. Elicit

Work interactively with the BA: clarify goal, actors, data scope, flow, state, actions, dependencies, permissions only when relevant, and meaningful edge cases. Identify decision points and offer concise alternatives with trade-offs. Keep a **Confirmed / Proposed / TBC** register. Prepare questions for the PO when necessary. Do not treat suggestions as approved decisions. Do not draft final AC while elicitation is ongoing unless the BA explicitly requests a provisional draft.

**Gate:** BA confirms decisions sufficient for the requested scope. Unresolved decisions remain visible, not silently filled in.

## 2. Draft

Use [write-acceptance-criteria](../.github/skills/write-acceptance-criteria/SKILL.md). Draft a User Story and AC in Markdown when requested; scope to confirmed behavior. Propose a story split only if it improves ownership or testability. For enhancements, describe changes and reference existing rules. Prefer mapping/decision tables for complex rules. Include only relevant permission and common behavior; navigation belongs in the destination story where appropriate. Keep component behavior in its shared story when appropriate.

## 3. Refine

Review with BA; apply feedback and re-check completeness, contradictions, numbering, terminology, and unnecessary detail. Preserve decisions from earlier rounds. Do not use redline/update mode for initial-draft iterations. If new open issues arise, return to elicitation. Approval confirms content, not an instruction to render.

**Gate:** BA accepts the final content and explicitly asks for render. A bare “OK” is not a render request.

## 4. Render HTML

Use the existing AC skill and its [HTML conventions](../.github/skills/write-acceptance-criteria/references/html-style.md). Transform approved content into paste-ready HTML; keep semantics, order and numbering unchanged. No extra title or story text unless requested. Render does not publish to Azure DevOps. BA reviews and pastes into the approved work system.

## 5. Handover if needed

When context needs to move, consolidate confirmed decisions, sources, TBC, progress, rejected options and next step. Update project knowledge only on request and in the approved environment. Do not turn open issues into business rules.

## Alternate entry points

- **Already approved requirement:** skip elicitation when sufficient evidence is provided; draft then refine/render as requested.
- **Existing AC revision:** use Revise mode, retain unchanged ACs and IDs; ask if clean vs redline is unclear.
- **Fragment request:** return only the requested fragment; do not regenerate a full ticket.
- **Domain discovery:** stop after evidence-based As-Is analysis and handover unless a change is requested.
