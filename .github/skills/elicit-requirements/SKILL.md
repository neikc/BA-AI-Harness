---
name: elicit-requirements
description: >-
  Clarify ambiguous requirements before drafting. Use during Workflow A to discuss
  a new feature or enhancement, review a proposed flow, or resolve business
  decisions about scope, states, actions, and exceptions.
---
# Elicit Requirements

Follow [Workflow A](../../../workflows/workflow-a.md) and the shared instructions in [AGENTS.md](../../../AGENTS.md). See the [skill catalog](../../../docs/skill-catalog.md).

## 1. Review and map

- Identify what the BA wants in this round. Use [input routing](../../../workflows/input-routing.md) for mixed requests. Start drafting directly when the BA requests a draft and the evidence already defines the behavior.
- Read the relevant mockups, existing tickets, shared rules, and latest decisions. Establish the baseline and proposed change. Flag conflicts or missing evidence that affects the answer. Treat a mockup as evidence of what is shown and verify any behavior it leaves implicit.
- Trace the actor, entry point, target or selection, action, visible result, saved data, state, and follow-on behavior. For enhancements, honor existing ticket splits and reference applicable shared behavior. Raise overlaps or gaps only if they affect scope or testing.

## 2. Ask about decisions that matter

- Check what changes the workflow, persisted data, access, or the expected test result. Where relevant, trace what happens on confirmation, repeat or invalid input, refresh or return, and changes made elsewhere while work is open. Keep routine validation and UI behavior with their shared rules. Specify exact error copy only when it is part of the decision.
- Ask a short numbered set of questions, grouped by decision, so the BA can answer `1/ …, 2/ …`. Start with the happy path and scope when they are unclear. Explain each unresolved case in one sentence and use concrete options when they help. Offer a recommendation with its consequence when there is enough context.
- Use the BA’s discussion language. For Vietnamese discussion, use natural Vietnamese with `tui/bạn` and keep the exact English product terms and UI labels. Default formal ticket content to English unless the BA requests another language.
- For PO input, use [draft-stakeholder-questions](../draft-stakeholder-questions/SKILL.md). State the current behavior, the decision needed, and each option’s impact. Keep it TBC until the response is available.

## 3. Carry decisions across rounds

Track **Confirmed** (explicitly agreed or established by applicable evidence), **Proposed** (a candidate), and **TBC** (an open decision or missing evidence). Keep the source or decision owner when it affects confidence. Show the register when it helps compare cases or hand over work.

Apply numbered replies to their corresponding questions. Keep earlier decisions in scope, apply the latest explicit corrections to every affected case, and record explicit exclusions. Treat tentative wording and explanatory context as such. Recheck the flow after each round and ask only about gaps that still matter.

## 4. Close the round

Lead with a brief understanding of the change or the decisions that moved, followed by the remaining questions if any. Use a case table for complex behavior or a handover. When the BA asks for a coverage check, report any material gaps and say when the scope is ready.

Hand off the confirmed scope to [write-acceptance-criteria](../write-acceptance-criteria/SKILL.md) when drafting is requested. Keep elicitation and design discussion in plain Markdown. An explicitly requested provisional draft can cover settled portions while unresolved decisions stay visible outside the final criteria. Render only on explicit request for agreed content.

## Examples of material decisions

- **Repeated input:** A valid scan is followed by an invalid scan before Save. Ask which scan governs the pending selection and whether Save is still available.
- **Cross-screen change:** An assigned item is removed in one interface while another user has it selected elsewhere. Ask whether the source action is allowed, what happens to the downstream task, and what the other user experiences while on the page or on submit.
- **Time-based rule:** A session times out after a configurable duration. Ask whether the timer starts at login or resets with activity if that distinction is still open.
