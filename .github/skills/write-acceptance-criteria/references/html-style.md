# Azure DevOps HTML conventions

Reconstructed from prior rendered examples and documented conventions. Verify paste behavior in the actual editor before operational use.

- Root wrapper: `font-family:Calibri,sans-serif; font-size:11pt` (equivalent to approximately 14.667px).
- AC headings: bold `rgb(12, 136, 42)`; new AC heading in explicitly requested redline revision: `#C65911`.
- Subsection headings: bold `rgb(12, 100, 192)` when useful.
- Given / When / Then: individual `<div><b>Given</b></div>` etc., followed by appropriate `<ul><li>...</li></ul>`; nested lists use valid HTML with nested list inside parent `li`.
- Tables: `border-collapse:collapse`, explicit cell borders/padding, `No` column for new/restructured tables; use a `colgroup` totaling 557pt where that fixed-width mapping layout is appropriate. Exact column widths/padding below are illustrative defaults, not recovered originals.
- Use semantic HTML fragments and inline styles; no JS or external resources. Escape data values. Avoid empty headings; omit redundant sections, and preserve approved wording.
- Default deliverable is a paste-ready AC fragment, not a whole User Story or an automatically posted ticket. For demo preview, an HTML document may wrap the fragment.
