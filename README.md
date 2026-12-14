# AI Workspace

A place to store my AI agents and skills files.

## Structure

- `agents/` — agent definitions and configurations
- `skills/` — skill files

## Available agents & skills

| Type | Name | Harness | Path | Description |
|------|------|---------|------|-------------|
| Agent | `herdr-conductor` | OpenCode | `agents/opencode/herdr-conductor.md` | Master orchestrator managing coding agents through Herdr panes; strictly one at a time, delegates all real work. |
| Skill | `herdr-local-conductor` | OpenCode | `skills/opencode/herdr-local-conductor/SKILL.md` | Serial pane-lifecycle rulebook for herdr-conductor: split → start → prompt --wait → confirm → close. |
