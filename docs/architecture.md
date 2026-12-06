# Architecture and conventions

The harness is human-led: project context supplies authorized facts; shared instructions define boundaries; role profiles describe perspectives; skills contain reusable task procedures; Workflow A sequences human checkpoints. Roles share skills. No orchestration, automated execution or permission enforcement is implemented.

Each skill is a flat directory with `SKILL.md`, required YAML `name` and `description`, optional `references/` and `assets/`. Names match folder names. Read metadata first, then procedure, then resources as required. Category and historical status live in the catalog.

GitHub-compatible `.github/skills/` and `.github/agents/` paths are used for future portability. `AGENTS.md` holds shared rules. Custom agent activation and tool permissions depend on the chosen runtime; no runtime deployment is implied. Do not duplicate skills across roles.

References: [Agent Skills](https://agentskills.io/specification), [GitHub customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet), [GitHub skill guidance](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).
