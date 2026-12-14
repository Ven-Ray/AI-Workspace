# OpenCode Setup — Herdr Conductor

This folder holds versioned copies of my OpenCode agent/skill setup for orchestrating local coding agents through [Herdr](https://github.com/herdr) panes.

## Contents

| File | Role | Live original |
|------|------|---------------|
| `agents/opencode/herdr-conductor.md` | Agent definition — the master orchestrator | `~/.config/opencode/agents/herdr-conductor.md` |
| `skills/opencode/herdr-local-conductor/SKILL.md` | Skill — pane lifecycle rules the agent must follow | `~/.config/opencode/skills/herdr-local-conductor/SKILL.md` |

## How they work together

- **herdr-conductor** (agent): the manager. It decomposes incoming work into small, independently verifiable tasks and delegates each one to a coding agent running in its own Herdr pane. It never does substantive task work itself — only orchestration decisions, precise task prompts, verification verdicts, and short status reports.
- **herdr-local-conductor** (skill): the rulebook the conductor loads when `HERDR_ENV=1`. It enforces strictly serial execution: one agent at a time, each with its own disposable pane lifecycle — split → start → prompt `--wait` → confirm success with evidence → close → next task.

Key constraints baked into both files:
- Requires `HERDR_ENV=1`; outside Herdr the conductor stops pane orchestration and answers architecture questions inline instead.
- One agent at a time; no overlapping panes unless explicitly requested.
- Loop protection: the conductor is denied from spawning copies of itself; at most one retry per task, then close and report failure.
- Cleanup is mandatory even on failure — only panes it created are ever closed.

## Maintenance notes

- These are **copies** for versioning/backup. The live files in `~/.config/opencode/` are what OpenCode actually loads; after editing a copy here, sync it back to the original (and vice versa) so they don't drift.
- Keep the skill's folder shape (`herdr-local-conductor/SKILL.md`) — OpenCode skills are directories containing `SKILL.md`, so the copy can be dropped straight back into `~/.config/opencode/skills/`.