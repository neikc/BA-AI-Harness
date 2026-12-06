# AC structure patterns

- Title: `AC#1: <observable behavior>`; numbering sequential for a new story.
- Given identifies preconditions; When identifies trigger; Then states observable outcomes. Do not force a redundant When. Prefer short bullets for multiple conditions and behaviors.
- Use numbered `1/`, `2/` subsections for related rules within one scenario. Use `AC#1.1` only for an independent scenario closely linked to AC#1, not routine rule grouping.
- For new or restructured tables, include `No` and number rows from 1. Editable control mapping: `No | UI Field | Control Type | Required? | Remarks`; display-only fields may simply describe placement and value source. Integration mapping: `No | Target field | API/source field name | Source | Remarks`; adapt columns if needed.
- State As-Is/To-Be for a clear enhancement when useful. Reference unchanged behavior, reusable components and common rules rather than restating them.
- When a message or formatted value is an agreed requirement, record its expected template, with `{...}` for dynamic values. Do not invent a message or specify exact wording when the BA has requested generic error behavior only.
- Split stories only when independently valuable/testable and approved; use exact terminology and UI labels.
