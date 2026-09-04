# cowork-handoff

A Claude skill that writes a self-contained handoff prompt for a fresh Claude Cowork (or Claude Code) session — so the new session starts with the facts, file paths, decisions, gates and deliverables it needs instead of starting blind.

Before writing, it assesses the task, recommends a Claude model and effort level with the reason drawn from Anthropic's prompting docs, asks whether you can and want to run it there (you choose), and then shapes the prompt to that model's documented behaviour.

## Install
- **Claude.ai / Cowork:** download `cowork-handoff.skill` from Releases (or repackage from this folder with skill-creator's `package_skill.py`) and open it in Claude — the file card shows a **Save skill** button.
- **Claude Code:** copy the `cowork-handoff/` folder into your skills directory.

## Files
- `SKILL.md` — the workflow (Direction)
- `references/handoff-template.md` — the prompt structure, section by section
- `references/model-selection.md` — task-class → model/effort table and per-model prompt-shaping rules, with the date the docs were read
- `references/session-rules.md` — a starter set of standing rules to paste into a handoff; replace with your own

## Trigger phrases
"write a Cowork prompt", "hand this off to Cowork", "prepare a handoff", "give me a prompt for a new session", "handoff".

Built with Claude's skill-creator using the Direction / Blueprints / Solutions structure.
