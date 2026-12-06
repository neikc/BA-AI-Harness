# Route incoming work

| Input type | First actions | Typical skills | Exit condition |
|---|---|---|---|
| Enhancement | Locate baseline; compare As-Is/To-Be; identify direct and indirect effects; clarify what stays unchanged | analyze-business-logic, analyze-requirement-impact, elicit-requirements | Confirmed delta; enter Workflow A draft |
| New domain discovery | Identify scope and authoritative material; trace existing behavior; distinguish facts/inference; identify gaps | analyze-business-logic, analyze-entity-lifecycle, analyze-api-contract (if relevant), maintain-project-knowledge | Context summary, glossary, rules, sources, unknowns; no spec unless requested |
| New feature | Clarify business objective, actors, happy path, data/state, interaction, meaningful exceptions, dependencies | elicit-requirements, analyze-entity-lifecycle, analyze-requirement-impact, explore-ux-options | Confirmed To-Be behavior; enter Workflow A draft |
| Approved specification / revision | Check supplied decisions and baseline; select mode; preserve unaffected scope | write-acceptance-criteria, review-requirements | Reviewed draft or explicitly requested render |
| Technical investigation | Identify question, authoritative contract/code evidence, limitations | analyze-api-contract, map-integration-fields, compare-api-versions, prepare-api-test-request | Evidence-backed finding or test preparation; no execution by default |

Mixed input: identify the immediate objective, perform prerequisite discovery when necessary, then move into the appropriate path. Do not create artificial work items simply to follow the workflow.
