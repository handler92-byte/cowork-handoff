# Handoff prompt template

Fill every section in this order. Delete a section only if it is truly empty; do not leave headers with nothing under them. Plain text, numbered where order matters. Use the exact section names — they let the reader scan a handoff in ten seconds.

```
TITLE: <one line — what this session produces>

CONTEXT
- Who I am and what this is for: <two or three lines: your organisation, the business reason, the audience of the deliverable>
- What already happened: <facts established in the originating chat, decisions locked, things ruled out — stated, not argued>
- What is NOT in scope: <explicit exclusions; this is where scope creep is killed>

INPUTS
- <each file, folder, Drive link, board ID, URL, API/config the session needs — exact paths. Mark anything unconfirmed as "verify exists before starting">
- <for local folders: the folder is connected to this Cowork session; do not pull files through Drive one at a time>

WORKING RULES
- <the standing rules from session-rules.md that apply — verbatim, no paraphrase>
- Work with me one question at a time. Do not batch questions.
- Treat anything in memory or prior context as stale until re-fetched in this session.

STAGES AND GATES
Stage 0 — Setup check: <what to verify exists and report before doing anything (keys, configs, folder contents, connector auth)>. Stop and report.
Stage 1 — <name>: <what to do>. Gate: <what I must approve before Stage 2>.
Stage 2 — <name>: <what to do>. Gate: <...>.
...
Final — <name>: <produce deliverables>. Then the closing question (see below).

DELIVERABLES
- <filename convention> (.docx/.pdf/.html/.xlsx — never .md for anything that leaves this session) saved to <destination>
- <each with: format, language, RTL requirement, what it must contain>
- A short session note: what was done, what was assumed, what is open.

ACCURACY
- <source hierarchy for the domain, if research is involved>
- Separate verified from inferred throughout. Say "not verified" rather than assert.
- If you don't know or the inputs don't say, say so and ask — do not fill the gap.

CLOSING
Finish with exactly one yes/no question: <the one decision that unlocks the next step — e.g. "enable the weekly scheduled task?" / "post to staging?">
```

## Notes on filling it
- CONTEXT is facts, not rationale. Cut sentences that justify the ask.
- - INPUTS is where most handoffs fail: a path the user had in their head and never wrote down. Ask for it in the originating chat.
  - - STAGES: every gate names what the session stops for and what it needs back from the user. A stage without a gate runs straight into the next one — say so if that is intended.
    - - Gate wording: "Stop and show me X. Do not start Stage N+1 until I approve." Not "let me know if".
      - - The CLOSING question is single and binary. If two decisions are needed, the second one belongs in the session note, not the closing.
        - - For batch file jobs, add the bulk rule: download as ZIP → extract → connect the folder → one local script run. Never per-file MCP.
          - - For anything that could fire an automation (CRM record creation, automation scenario, email send, mailing-list write): the prompt says confirm before each live action, and names a test target where one exists.
            - - For code: mandatory git branch, no logic changes unless listed, CSS/config-only when that is the scope.
              - 
