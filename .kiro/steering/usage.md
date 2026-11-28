---
inclusion: always
---

# Usage record (opt-in)

Applies to any spec that builds or changes an ODC app through the OutSystems MCP. Not yet run on a build.

## Ask once, when creating requirements.md

Ask this after the graph diff question, and after the log check question if it was asked, before writing requirements.md:

"Do you want me to record usage per step? After each step I read the Kiro credits for that turn from the Kiro session file and add a row to Reports/usage.md. It adds no tool calls to the build, but each step runs as its own turn."

Options: Yes / No.

For a change spec, ask again and suggest the parent spec's answer.

Record the answer in requirements.md under "Verification", as one line:

Usage: yes | no

Do not ask again for the same spec unless the user changes it.

## If yes

- Create `Reports/usage.md` from `SDD Base/templates/project/usage.md` if it does not exist.

- tasks.md: run each step as its own turn, and end the turn when the step is done. A step is one of: summary check; baseline, publish and saving the new graph; graph diff with its notes; log check before use; log check after use; a fix prompt; a fix publish with saving its new graph. Keep the publish and saving the new graph in the same turn, so a sign-in lapse cannot delay the graph. Do not start the next step in the same turn.

- Credits are written to the session file when a turn ends, so the current turn has no record yet. At the start of each turn, before anything else, record the turns that ended since the last row:

  - Read only these fields from `~/.kiro/sessions/<workspace-hash>/sess_*/messages.jsonl`: `timestamp`, `payload.turnId`, `payload.promptTurnSummaries[].usage`, `payload.promptTurnSummaries[].unit`, `payload.elapsedTime`, `payload.promptTurnSummaries[].usedTools`.

  - If a record has no `payload.turnId`, use the first 8 characters of `payload.executionId` instead, and mark the row "(execution id)". Older Kiro sessions do not write turnId.

  - If `usedTools` is absent, write "none" in the Tools used column.

  - If `promptTurnSummaries` is empty, the turn has no usage record. Add the row with "no record" in the Kiro credits column, and leave it out of the totals.

  - Never print or copy message content, tool arguments, emails, account names or stamp values. Write any script you need to the project's `Reports/build/` folder, not to `/tmp`, and say so. Scripts use `$HOME`, never an absolute path with a user name, because project folders may be exported publicly.

  - Add one row per turn: end time (UTC), the first 8 characters of the turn id, the step, credits, and the tool names used. Mark a fix turn with the intervention id, for example I-1.

  - If a turn held more than one step, write every step in the row and do not split its credits.

- Mentor credits are not visible to Kiro. If the user gives a figure, add it in the Mentor column and say where it came from. Otherwise write "not visible".

- Browser checks run outside Kiro (for example in Claude in Chrome), so they have no Kiro credits. Write "outside Kiro".

- At the end of the build, add the totals: credits per step type, credits for each intervention, and the build total. Totals that include mixed turns say so.

## If no

- No usage rows and no `Reports/usage.md`.

- Steps can share a turn, but the publish and saving the new graph stay together.
