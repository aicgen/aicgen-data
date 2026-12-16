# SDLC Workflows

aicgen injects a structured 6-command SDLC workflow into every generated assistant configuration. These commands guide the AI assistant through a repeatable, artifact-driven development lifecycle.

## The Flow

```
/acg-spec → /acg-research → /acg-plan → /acg-build → /acg-check → /acg-ship
```

Every assistant uses the same namespaced names, so the commands never clash with built-in
ones such as `/plan` or `/ship`. For Codex, aicgen also generates a project-local
`aicgen-sdlc` plugin that exposes the same commands.

The `## /spec` headings in `sdlc.md` are the source names; aicgen adds the `acg-` prefix when it
generates the skills.

| Step | Command | Output artifact |
|------|---------|----------------|
| 1 | [`/acg-spec [name]`](sdlc/spec.md) | `docs/specs/{name}.md` |
| 2 | [`/acg-research`](sdlc/research.md) | Appends `## Research Findings` to spec |
| 3 | [`/acg-plan`](sdlc/plan.md) | `docs/plans/{name}.md` |
| 4 | [`/acg-build [phase?]`](sdlc/build.md) | Code changes |
| 5 | [`/acg-check`](sdlc/check.md) | Inline verification report |
| 6 | [`/acg-ship`](sdlc/ship.md) | PR description draft |

## Commands

- [/acg-spec](sdlc/spec.md) — Capture feature requirements before writing any code
- [/acg-research](sdlc/research.md) — Codebase scan + web research + infrastructure preference
- [/acg-plan](sdlc/plan.md) — Phased, checkpoint-driven implementation plan
- [/acg-build](sdlc/build.md) — Execute plan phase by phase with review checkpoints
- [/acg-check](sdlc/check.md) — Verify implementation against spec and run tests
- [/acg-ship](sdlc/ship.md) — Pre-flight checks and PR description draft

## Codex plugin commands

When Codex is selected in `aicgen configure` or `aicgen init`, aicgen generates
a project-local `aicgen-sdlc` plugin plus `.agents/plugins/marketplace.json`.
Restart Codex from the generated project root, or add the marketplace manually,
so Codex can load the plugin. The plugin's skills use the same commands as every other
assistant: `/acg-spec`, `/acg-research`, `/acg-plan`, `/acg-build`, `/acg-check` and `/acg-ship`.

## Output directory

All spec and plan artifacts are saved to the `docs/` directory in the user's project. This directory is created automatically if it does not exist.

```
docs/
├── specs/
│   └── {feature-name}.md
└── plans/
    └── {feature-name}.md
```

## Guard rails

| Command | Pre-condition |
|---------|--------------|
| `/acg-research` | Active spec in `docs/specs/` — prompts `/acg-spec` if missing |
| `/acg-plan` | Active spec with `## Research Findings` — warns if research was skipped |
| `/acg-build` | Active plan in `docs/plans/` — prompts `/acg-plan` if missing |

## Source

Command definitions are maintained in [`aicgen-data/workflows/sdlc.md`](https://github.com/aicgen/aicgen-data/blob/main/workflows/sdlc.md) and injected into every generated config at `aicgen init` time.
