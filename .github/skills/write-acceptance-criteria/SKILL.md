---
name: write-acceptance-criteria
description: Draft, revise, review or render testable acceptance criteria in the established BA format. Use when writing AC, updating a ticket, reviewing coverage, producing a fragment, or explicitly rendering approved AC to HTML.
---
# Write Acceptance Criteria

Status: established practice; reconstructed from previously used conventions. The original complete skill file was not recovered byte-for-byte.

## Modes

| Mode | Output |
|---|---|
| Draft | Readable Markdown; new AC or User Story only if requested |
| Revise | Full updated AC by default; preserve unaffected sections and IDs; redline only when requested |
| Fragment | Requested portion only |
| Review | Findings first; no automatic rewrite |
| Clarify | Questions instead of premature AC if essential behavior is unknown |
| Render | Paste-ready HTML of approved content; explicit render request required |

## Procedure

1. Determine requested mode and stage. Initial-draft feedback is still Draft, not revision tracking.
2. Establish source of truth: supplied ticket, confirmed decisions, relevant attachments, existing behavior; flag conflicts.
3. Identify minimum sufficient scope. For enhancements state the delta and reference unchanged rules; do not duplicate whole existing features.
4. Draft positive, testable behavior with clear triggers/outcomes. Use GWT where useful; omit redundant When if no separate trigger exists. Use mapping tables for multi-field or conditional rules.
5. Apply [structure patterns](references/structure-patterns.md) and [revision rules](references/revision-rules.md). Do not add speculative functionality, unnecessary error text, API fallbacks, or technical implementation details.
6. Check coverage against confirmed decisions, terminology, numbering and scope. Ask unresolved questions; do not invent answers.
7. Iterate in Markdown until approved. A bare “OK” is not a render request.
8. On explicit request, render approved AC using [HTML style](references/html-style.md) and [example](assets/ac-template.html). Preserve meaning and order. Return the HTML only unless the user requests additional context. Never publish to the ticket system automatically.
