# BA AI Harness

A human-led, context-aware Business Analysis playbook. It captures established practices and packages them into reusable instructions, skills, and proposed role profiles. It is not an autonomous multi-agent system.

## Start here: Workflow A

**Understand → Elicit → Draft → Refine → Render HTML (only on request).**

```mermaid
flowchart TD
    I[Incoming work] --> T{Input type}
    T -->|Enhancement| E[Review As-Is and requested delta]
    T -->|New feature| F[Define goals, actors and proposed behavior]
    T -->|Domain discovery| D[Read evidence and map existing logic]
    D --> K[Context summary and open questions]
    K -->|A change is requested| Q[ Elicit and analyze impact ]
    E --> Q
    F --> Q
    Q --> G{Enough decisions confirmed?}
    G -->|No| Q
    G -->|Yes| S[Draft User Story and AC in Markdown]
    S --> R[Review and refine with BA]
    R -->|Changes| S
    R -->|Approved| A{Explicit render request?}
    A -->|No| M[Retain approved Markdown]
    A -->|Yes| H[Render Azure DevOps-ready HTML]
```

[Read Workflow A](workflows/workflow-a.md) · [Input routing](workflows/input-routing.md) · [Skill catalog](docs/skill-catalog.md)

| Input | Initial objective | Result |
|---|---|---|
| Enhancement | Identify existing behavior, requested delta, affected flows | Focused specification; reference unchanged behavior |
| Domain discovery | Understand an unfamiliar domain from evidence | As-Is rules, process map, glossary, gaps; no premature specification |
| New feature | Define a coherent To-Be behavior | Elicited requirements and reviewed User Story/AC |

## How the harness is organized

| Component | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Shared working rules and task routing |
| [.github/agents/](.github/agents/) | Proposed role profiles: Business Analyst, Domain Analyst, Technical Analyst |
| [.github/skills/](.github/skills/) | Flat, reusable Agent Skills packages |
| [workflows/](workflows/) | Human-led sequences and decision gates |
| [contexts/project-template/](contexts/project-template/) | Separate knowledge base for each approved project/scope |
| [examples/](examples/) | Synthetic, sanitized illustrations of working patterns |
| [docs/](docs/) | Skill inventory, adoption evidence and demo guide |

## What is established vs. newly packaged?

- **Established:** Workflow A (documented 15 October 2026), iterative elicitation/drafting/refinement, explicit HTML rendering, acceptance-criteria skill, project-specific context.
- **Newly formalized:** standalone skill definitions extracted from recurring analysis and communication practices; proposed role profiles; input routing; project context template. These are not claims of prior deployment or autonomous execution.
- **Not counted:** unused prototypes, unused agent/skill packages, or unverified productivity gains.

See [adoption record](docs/adoption-record.md) for evidence boundaries and [demo guide](docs/kpi-demo.md) for a short walkthrough.

## Try a sanitized example

1. Read [enhancement input](examples/01-enhancement/input.md).
2. Follow [elicitation](examples/01-enhancement/elicitation.md), then [approved draft](examples/01-enhancement/draft.md).
3. Compare the [HTML result](examples/01-enhancement/rendered.html). This demonstrates formatting, not a deployed business feature.
4. Try [domain discovery](examples/02-domain-discovery/input.md) or [new feature](examples/03-new-feature/input.md).

## Usage and safety

Use only organization-approved environments and authorized source material. The repository contains generic procedures and synthetic examples, not real client data. Copy the context template only into an approved workspace. Do not place confidential information, credentials, internal links, or code in an unapproved repository. Do not execute API calls, change source files, or publish work items without explicit authorization. Business decisions and final validation stay with humans.

The skill packages use the [Agent Skills specification](https://agentskills.io/specification). The optional GitHub layout follows [GitHub customization conventions](https://docs.github.com/en/copilot/reference/customization-cheat-sheet). Runtime discovery and permissions vary; no runtime integration has been validated in this release.
