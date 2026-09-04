# Standing rules for Cowork sessions (pick the ones that apply)

Collect your own operating rules here — the corrections you find yourself making across sessions. Paste the applicable ones verbatim into WORKING RULES. Do not paste all of them every time. The examples below are a starting set; replace them with yours.

## Always
- Never hallucinate. Never assume. If a fact is not in the inputs or verifiable in this session, say "not verified" or ask.
- - One question at a time.
  - - Confirm before any live action: CRM writes, automation runs, email sends, mailing-list writes, publishing, payments. Never auto-send.
    - - Treat anything from memory or a previous session as stale until re-fetched live.
      - - Own mistakes and fix them; no long apologies.
        - - When the user pushes back, evaluate the pushback before caving.
          - - If the task drifts into a new build outside the current priority, name it as a probable distraction before helping. (State your current priority here so the session can check against it.)
           
            - ## Files and formats
            - - Deliverables for other people: .docx / .pdf / .html / .xlsx. Never .md.
              - - Right-to-left languages: Word files must open RTL — run an RTL hardening step on every Hebrew/Arabic .docx before delivery and check a rendered preview.
                - - Keep native-script filenames for native-script deliverables; they must open readable on the recipient's machine.
                  - - One final file per deliverable. No v1/v2 copies left in outputs.
                    - - Bulk file processing: never pipe many files through cloud-storage MCP one at a time. Download the folder as a ZIP, extract, connect the local folder, run one script.
                     
                      - ## Research and accuracy
                      - - Search in the language of the source material, using the native terminology of the institution.
                        - - Define a source hierarchy for the domain (e.g. primary regulator documents → the governing text itself → the institution's own page → reputable summaries → everything else is a lead) and put it in the prompt.
                          - - Anything that will be published passes a second, independent verification step before it goes out. Have the session confirm at Stage 0 that the verification tool/config is active.
                            - - Keep a fact ledger for long-form deliverables: claim → source → verified/not.
                             
                              - ## Privacy and safety
                              - - No client names, ID numbers or phone numbers in shared corpora, prompts, or demo data. Use record IDs or aliases.
                                - - Sensitive recordings and raw personal data stay on the local machine.
                                  - - Demo/synthetic data: invalid ID check digits, invented institution names, visible demo marking on every page.
                                    - - Any record creation in a live system can fire outbound automations. Route to a test target or confirm first.
                                     
                                      - ## Code
                                      - - Work on a git branch. Commit before changing anything.
                                        - - Scope stated as CSS-only / config-only / logic-allowed. Nothing outside the stated scope.
                                          - - Installed skill folders may be read-only; copy to a writable location, edit, repackage with the skill-creator packager.
                                           
                                            - ## Communication in-session
                                            - - Lead with the plain answer, then the detail.
                                              - - Progress updates: one line before starting a stage, brief updates only on findings or direction changes, and a closing recap that stands on its own.
                                                - - Mixed-direction text (Hebrew/Arabic with English): never begin a line with the RTL script.
                                                  - 
