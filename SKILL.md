---
name: "cowork-handoff"
description: Write a self-contained handoff prompt that the user pastes into a fresh Claude Cowork (or Claude Code) session to run a task there — research and drafting of a guide, a document pack, a batch file job, a skill build, a console change, an audit of a chat export, a demo-data build, anything routed out of chat to Cowork. Use this whenever the user says "write a Cowork prompt", "hand this off to Cowork", "prepare a handoff", "give me a prompt for a new session", "let's do this in Cowork", or when a task in chat turns out to be file-heavy, long-running, or local-folder work that belongs in Cowork. Trigger even if they only say "handoff" or "prompt for Cowork". Part of the job is assessing which Claude model and effort level best fit that task, recommending it, confirming with the user that the model is available to them and that they want to use it (they may choose another), and only then writing the prompt shaped to the model they chose.
---

# Cowork handoff prompt

A handoff prompt is a complete brief for a Claude session that has none of this chat's context. It carries every fact, constraint, file location, gate and deliverable the session needs, and nothing it doesn't. The shape below is what survived repeated real use and the user's edits.

Three outputs, in this order:
1. A model + effort recommendation, with the user's confirmation (or their own choice) before the prompt is written.
2. The handoff prompt as a `.txt` file in outputs (paste-ready), with an ASCII filename — letters, digits and hyphens only. Non-Latin characters (Hebrew, Arabic, CJK) can arrive garbled when a file moves between systems, and this is the one file that gets pasted into a fresh session; if you only work in English this rule costs you nothing.
3. A three-line note: what the session will need from the user at the start, and what it will produce.

## Workflow

### Step 1 — Extract the brief from this chat
Pull from the conversation, not from assumptions: the goal, every fact already established, decisions already made, constraints the user stated, files and folders involved (exact paths, Drive links, board IDs), what was ruled out and why, and what the finished deliverable looks like. Anything the user corrected earlier in the chat goes in as a hard rule. If a load-bearing fact is missing, ask one question. Do not ask about things the session can discover itself.

### Step 2 — Assess the task, recommend a model, get the user's choice
Read `references/model-selection.md`. Classify the task (research-and-draft, document production, batch file processing, code build or edit, review, audit/analysis, vision) and decide which model and effort level would do it best, from the table there. Then, before writing anything, put the recommendation to the user in one short message:

"Best fit for this is [model] at [effort] — [one clause why]. Is that model available to you in Cowork right now, and do you want to use it? If you'd rather run it on something else (credits, preference), name the model and I'll write for that."

Wait for the answer. The user chooses; availability and remaining credits for a given model are theirs to judge, not the skill's. The prompt is then shaped for the model they name, not the one recommended. If they name a model the reference file doesn't cover, say so in one line and apply the general rules plus the closest documented model's shaping.

### Step 3 — Write the prompt
Read `references/handoff-template.md` and fill it in that order. Then read the section of `references/model-selection.md` for the confirmed model and apply its prompt-shaping rules — these change wording, not structure (for example, Opus 5.6 gets the Opus 5.5 rules — finish-line block between gates, no "think step by step" or "show your reasoning" lines, pasted text wrapped in `<pasted_content>` tags — plus the plan-before-tools line, the calculation line where figures matter, the full-detail block only where omissions cause harm, and either the explore-broadly line or the keep-research-focused block, never both; Fable 5.2 gets the finishing block at low/medium, named no-approval steps instead of blanket caution, a progress line, a subagent-cost line and the communicating-clearly block for the recap; Sonnet 5.6 gets the Sonnet 5 rules plus the finish-the-stage and smallest-change pair and the final-report line; Haiku 5.5 gets the date line, the search nudge, and the carry-through block from the Sonnet 5.5 section).

Always include the standing rules in `references/session-rules.md` that apply to the task. Skip the ones that don't; do not paste all of them every time.

### Step 4 — Self-check
Golden rule from the docs: a colleague with no context should be able to run this. Read the prompt once as that colleague. Every "the file", "the board", "the guide" must resolve to a named thing. Every gate must say what the session stops for and what it needs back. Every deliverable must have a format, a filename convention and a destination.

Then check length: a handoff is usually 60–150 lines. If it is longer, reference material has crept in that should be a file the session reads instead.

### Step 5 — Deliver
Write the prompt to `/mnt/user-data/outputs/cowork-handoff-<slug>.txt`, present it, and add the three-line note. No summary of the prompt in chat — the user will read the file.

## Rules
- Never claim a file, key, config or connector exists in Cowork unless the user confirmed it in this chat. Write "verify X exists before starting" instead.
- Treat every fact carried over from memory or an older thread as stale until the session re-fetches it; say so in the prompt.
- One question at a time in this chat, and the prompt itself asks the session to work the same way with the user.
- No client names, IDs or phone numbers inside a handoff. Reference records by a system ID or an alias.
- Prompt body in the working language; other-language content only inside quoted material the session must produce. If the prompt mixes a right-to-left script with English, never start a line with the RTL script.
- Do not narrate the model-selection reasoning in the prompt. The prompt is for the session, not about it.
