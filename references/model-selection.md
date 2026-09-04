# Model selection and prompt shaping

Source: Anthropic's prompting docs, read 4 Sep 2026 (best-practices page, and the Fable 5.1, Opus 5, Sonnet 5 pages). Behaviour notes below are what those pages say, not what the model remembers. Re-read the docs if this file is more than ~3 months old or a model appears in the Cowork picker that is not listed here.

Recommend from this table with the reason, then ask the user whether that model is available to them and whether they want to use it. They decide — availability and credits per model are theirs to judge. Shape the prompt for the model they name.

## Selection table

| Task class | Recommend | Effort | Why (from the docs) |
|---|---|---|---|
| Research + drafting a long guide, multi-source, fact ledger | Fable 5.1 | high (default) | Strongest generally available model; largest gains at higher effort; long-horizon without much methodology guidance. Low effort under-triggers search, so never below medium for research. |
| Long agentic build: skill build, multi-file code, console changes | Fable 5.1 | high; xhigh only if quality gap is measured | Executes long tasks; needs the autonomy block or it stops to ask permission for work already requested. |
| Code review / bug hunt on an app or a script | Opus 5 | medium for a fast pass, high for thorough | Docs single it out for review precision and recall; accuracy holds at lower effort. Tell it to report everything, filter later. |
| Document production: spreadsheets with formulas, slide decks, structured office files | Opus 5 | high | Docs name multi-sheet spreadsheets and decks as a strength; prompt with the template/style it must follow. Cap written length explicitly. |
| Batch file processing with a script, data extraction, well-specified pipeline | Sonnet 5 | high (xhigh for the hardest) | Literal instruction following at lower effort — good for pipelines with a tight spec. State scope explicitly on every instruction; it will not generalise on its own. |
| Short, scoped, latency-sensitive jobs | Sonnet 5 | medium | Cost-efficient; at low/medium it does exactly what was asked and no more. |
| Audit of a chat export / long transcript corpus | Fable 5.1 or Opus 5 | high | Both handle long context; Opus 5 has 1M default window and stays consistent through it. Fable 5.1 is more likely to quote sources verbatim without marking — include the quoting example if summaries will be published. |
| Vision-heavy: scanned PDFs, handwriting, charts | Fable 5.1 or Opus 5 | high | Both do best with crop/zoom tools in a container; ask the session to rasterise and crop rather than read whole pages. |

Default when unsure: Fable 5.1 at high. Step down to medium where quality holds — the docs say Fable 5.1 at medium roughly matches Fable 5 at lower cost.

## Prompt-shaping rules per model

### Fable 5.1 (and Mythos 5.1)
- Add the autonomy block, adapted: "You are operating autonomously between gates. For reversible actions that follow from the brief, proceed without asking. Stop only at the gates listed, for destructive actions, or for genuine scope changes. Before ending a turn, check your last paragraph: if it is a plan or a promise, do that work now."
- Add the scope block: the brief sets the scope; don't narrow, widen, or swap it; if blocked on one part, finish every other part and say what was left out.
- Ask for progress text explicitly (it goes quiet during long tool chains): one line before each stage, brief updates on findings, a closing recap that stands alone. Remove any "keep updates brief" language.
- Remove anti-formatting rules; it already formats less. If structure is needed in a deliverable, say when lists/headers are appropriate.
- Add "remove all mannered prose" for any written deliverable — its prose can run dense.
- If summaries of retrieved sources will be published, include one worked example of correct paraphrase-with-one-marked-quote (see the Fable 5.1 doc's "Quoting retrieved sources").
- Research at low effort answers from memory; never set below medium for research tasks.
- Keep changes to what the task asks: pre-existing bugs and nearby cleanups are reported as follow-ups, not fixed.
- For very long single deliverables at xhigh/max, tell it not to draft the whole thing in reasoning and again in output; run at high instead unless a gain was measured.

### Opus 5
- Verbosity: effort does not shorten visible responses. Add an explicit conciseness line and a written-deliverable length cap ("cover the substance, no filler sections, no redundant summaries").
- Remove every "verify your work", "double-check", "use a subagent to verify" instruction — it verifies on its own and these cause over-verification.
- Narration: it announces before acting and narrates its own corrections. Specify cadence (one sentence before first action; updates only on findings; lead the final message with the outcome) and "only correct earlier statements when the error changes conclusions or decisions."
- Scope: it expands tasks. Add "deliver what was asked at the scope intended; say so in a sentence if a better approach exists, then continue as asked."
- Subagents: it delegates readily. Add "delegate only for large, genuinely independent tracks; do not use subagents to check your own work; keep spawn counts low."
- Code review: say "report every issue including low-severity and uncertain ones; filtering happens later" — otherwise it self-filters.
- Keep thinking on; lower effort rather than disabling it.

### Sonnet 5
- Literal: it does not generalise an instruction across items. Write "apply this to every section, not just the first" and state scope on each rule.
- At low/medium it does exactly what was asked. For anything multi-step at those levels add "this task involves multistep reasoning; think carefully before responding." Prefer raising effort to prompting around it.
- More agentic than Sonnet 4.6; reaches for tools and self-verification readily. Remove scaffolding that forces interim status messages.
- Verbosity self-calibrates; give a positive example of the length you want rather than a "don't".
- Design/frontend briefs: it settles into a house style. Either specify concrete direction (palette hex, type, radius, layout) or ask it to propose 4 directions and wait for a pick.
- Tokenizer produces ~30% more tokens than 4.6 — irrelevant in Cowork, relevant if the session builds an API pipeline.

### Opus 4.8 / Fable 5 (if the picker still shows them)
- Both are covered by the general rules above with the older-generation caveats: dial back "MUST use this tool" language (they overtrigger), add the over-engineering guard for code, and state thinking/effort explicitly. Read the model's own doc page before shaping — do not extrapolate from the 5.1 rules.

## Rules that apply on every model
- Put long documents/inputs at the top of the prompt, instructions and the question at the end (the docs measure up to ~30% quality gain on complex multi-document inputs).
- Wrap distinct content types in XML tags (`<context>`, `<inputs>`, `<rules>`, `<deliverables>`) when the prompt mixes instructions with pasted material.
- Give a role in one sentence.
- Tell it what to do, not what not to do; add the reason behind a constraint (it generalises from the why).
- For grounding on long inputs: extract relevant quotes first, then work only from them; permit "I don't have enough information" explicitly; ask it to retract any claim it cannot back with a quote or source.
- Explicit tool direction: "change X" not "can you suggest changes to X".
- Reversibility guard for anything touching shared systems: local reversible actions proceed; destructive or externally visible actions stop for confirmation.
- Examples beat instructions for format and voice: 3–5, wrapped in `<example>` tags, diverse.
