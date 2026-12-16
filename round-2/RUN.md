# RUN - Customer creation business rules

A run has two parts, each done in its own session:

- **Part 1 - Test:** collect findings, evidence and screenshots.
- **Part 2 - Analysis:** build and check `master.md`.

The prompt gives the part and the run name. Do only that part, start to finish. Below, `NN` is the run number and `RUN_DIR` is `03-documentation-demo/runs/round-2/test-runs/<run name>/`.

Read these first:

- `03-documentation-demo/preliminary/goal.md`: what to find, minimum testing, what to record, tools, data rules, evidence labels, ID scheme. Its rules apply throughout.
- `03-documentation-demo/preliminary/master-spec.md`: the exact format of the final `master.md`. In Part 1, use it to know which data each table needs.

Do not stop to ask questions. If something is unclear, make a reasonable choice, note it in `findings/unknowns.md` (in Part 2, README Issues), and continue.

## Tools

Only the tools listed here are available. Other calls are refused; do not retry a refusal or look for a way around it. Record it in README Issues and continue.

- **REA (Part 1 only):** `list_browser_targets`, `inspect_web_page`, `capture_browser_scenario`, `capture_web_screenshot`, `export_web_scripts`, `export_evidence_bundle`, `inspect_analysis_view`.
- **Read and write files:** write only inside `RUN_DIR`. Writing a file creates its folder, so start an empty folder with a `.gitkeep` file.
- **decode.py (Part 1 only):** the only shell command. It saves the screenshots, API responses and a summary from one REA result. It decodes REA output and is not a source of findings. Run it from `rea-tests`, alone (no `cd`, pipes or `&&`), with forward slashes:

```text
python 03-documentation-demo/tools/decode.py <input file> <run name> <output name> [--id ev_...] [--max 1500]
```

Which input to use:

| REA result | Input |
| --- | --- |
| Saved to a file because it is too large to show | That file under `.claude/projects/.../tool-results/` |
| Over REA's 10 MiB response limit | Call `export_evidence_bundle` with an absolute path inside `RUN_DIR/evidence/`, then pass that bundle and the evidence ID as `--id` |

`decode.py` writes the single record to `RUN_DIR/evidence/<output name>.json`. Use that file for `export_web_scripts`, which does not accept a whole bundle.

`capture_browser_scenario` format (its advertised schema is shortened):

- `browser`: `{"mode": "connect", "cdp_endpoint": "http://127.0.0.1:9222", "target_id": "<id>"}`. It first navigates to `start_url` (`{"url": "..."}`), which clears unsaved values.
- Every action needs `step_id` and `action`. Give every action a `timeout_ms`, except `wait_for_timeout`. A failed step cancels the ones after it.
- Actions: `click`, `check`, `uncheck` (`locator`); `fill`, `select_option` (`locator`, `value`: `{"source": "literal", "value": "..."}`); `press` (`locator`, `key`); `wait_for` (`locator`, `state`); `wait_for_timeout` (`duration_ms`); `goto` (`destination`: `{"url": "..."}`, `wait_until`); `request` (`method`, `path`, `query`, `expected_status`). Use `request` for GET only.
- Locators: `{"kind": "css", "selector": "..."}` or `{"kind": "role", "role": "button", "name": "..."}`. Each must match exactly one element.
- `capture`: `after_each_step` and `at_end` (lists of `screenshot`, `dom`, `accessibility`, `url`), `events` (list of `console`, `page-errors`, `network`), `network` (`request_body`, `response_body`, `header_values`: true or false).
- Keep scenarios short, and leave each field with a short wait before the next. Raise `capture.limits` only when a body is missing; it makes results much larger.

## Part 1 - Test

### T1. Set up

1. Create `RUN_DIR` with subfolders `findings/`, `evidence/`, `screenshots/`.
2. Create `RUN_DIR/README.md` using the layout at the end of this file. Fill in Run, Test prompt (the exact prompt you were given), Date, Model; set Status to `Running`.
3. Create `RUN_DIR/findings/progress.md` with one checkbox per area in T2, and `RUN_DIR/findings/coverage.md` with the table header in T3.
4. Check that REA is connected and the debug Edge has ERPNext open and logged in (details in goal.md). If the browser is unreachable, record it in README Issues, set Status to `Aborted` and stop.

### T2. Work area by area

Areas, in this order:

1. Dialog (Flow 1): fields, then the flow and its save
2. Edit Full Form (Flow 2): the switch from the dialog, then each tab, then save
3. Decision points
4. Downstream: cross-module impact; lifecycle after creation
5. Settings
6. Permissions

For each area:

1. Reread the goal.md sections for the area, plus 2.10 (Minimum testing) and 3 (Scope and rules).
2. List everything to test in `coverage.md` (T3).
3. Test each row and write the findings (T4, T5).
4. When the area has no `To do` rows left, tick it in `progress.md`.

### T3. Coverage table

`coverage.md` lists every test the goal asks for, one row each:

| Area | Item | Test | Status | Finding ID / reason |
| --- | --- | --- | --- | --- |

- Fill in the area's rows from what the site shows, before testing the area. Include every field, list option, table, action, decision branch, document and setting in it, with each test goal.md asks for.
- Give each test its own row. A valid value and an invalid value are two rows.
- Add a row for anything new found while testing.
- **Status:** `To do`, `Tested` (with the finding ID) or `Skipped` (with the reason). Update it right after the test.
- A reason says what stopped the test, e.g. the Data rule, the missing record or the error. "Not tested" and "no time" are not reasons.
- Every `Skipped` row also goes in `unknowns.md`.

### T4. How to work

- **Write to disk as you go.** After every finding, append it to the matching file in `RUN_DIR/findings/` (T5). Never hold findings only in memory. Your context may be summarised; the files are the record.
- **If your context was summarised:** read goal.md, `progress.md`, `coverage.md` and the findings files, then carry on from the first `To do` row.
- **Context and decision points:** write them as soon as you see them, in any area, not at the end.
- **After each save:** record every message, popup and button shown. Then open the saved record and every record created with it, and compare all their fields with what was entered. Record anything added, changed, cleared or cut.
- **If the browser blocks or clears a value:** record the browser rule, then try to reach the server check through other screens the Data rules allow (e.g. the other flow, the saved record, a linked form). If none can send the value, write `Server-side not reached` as the server validation, and add it to `unknowns.md` with what you tried.
- **If a result is unexpected:** repeat it once. If two causes could explain it, change one and test again, or write that they could not be told apart.
- **Settings:** open every settings page that belongs to a module the customer touches, including the company record, and read every field on it, not only the ones already known to matter.
- **Evidence files:** REA evidence bundles go to `RUN_DIR/evidence/`, screenshots to `RUN_DIR/screenshots/`. Name them after the finding ID where possible (e.g. `F-DL-03-required.png`).
- **Records and unknowns:** add each test record to `records.md` when you create it, and each unconfirmed or skipped item to `unknowns.md` when you give up on it.

### T5. Findings files

| File | Content (goal.md section) |
| --- | --- |
| `context.md` | 2.1 Context (L0) |
| `steps.md` | 2.2 Process steps (L1) and 2.5 Flow rules (FL) |
| `decisions.md` | 2.3 Decision points (D) |
| `fields.md` | 2.4 Field rules (F), one heading per area |
| `cross-module.md` | 2.6 Cross-module impact (X) |
| `settings.md` | 2.7 Settings (S) |
| `permissions.md` | 2.8 Permissions (P) |
| `messages.md` | 2.9 Messages (M) |
| `records.md` | Records created (3, Data) |
| `unknowns.md` | What could not be confirmed or was skipped, and why (3, Unknowns) |
| `coverage.md` | Coverage table (T3) |
| `progress.md` | Area checklist |

### T6. Finish

1. Check that every area is ticked and `coverage.md` has no `To do` rows. If not, go back and finish them.
2. Fill in the README's Tools used and the Test column of Run stats.
3. Set Status to `Tested` and stop. Do not build `master.md`.

## Part 2 - Analysis

Use only the files in `RUN_DIR`, plus goal.md and master-spec.md. Do not use REA or the browser, and do not add anything that is not in those files.

### A1. Start

1. Check that the README Status is `Tested`, or `Analysing` if an earlier analysis session was interrupted. If it is anything else, record it in README Issues and stop.
2. Fill in Analysis prompt in the README and set Status to `Analysing`.
3. Read every findings file. If `master.md` already exists, carry on from the first section that is not complete.

### A2. Compile

Build `RUN_DIR/master.md` exactly as `preliminary/master-spec.md` describes.

- Draw diagrams from `context.md`, `steps.md` and `decisions.md`.
- Summaries, diagrams and "only when" statements may not go further than the findings.
- Build `master.md` section by section, saving after each section.

### A3. Check

Go through `master.md` and fix anything that fails:

- Every rule row has an ID, an evidence label and a proof.
- Every ID referenced anywhere exists in `master.md`.
- Every proof file named exists.
- For every "Copied", "Checked" and "only when" statement, open the proof and confirm it shows that. If it does not, correct the statement to what the proof shows, or move it to Unknowns.
- Every Mermaid block follows the rules in master-spec.md.
- Unknowns and records sections are complete. Every `Skipped` row in `coverage.md` is in Unknowns.
- Nothing in `master.md` is missing from `findings/`, and no finding was dropped.

Do not change the findings files. List every statement you corrected or moved in README Issues.

### A4. Finish

Fill in the Analysis column of Run stats and set Status to `Done`.

## README layout

```markdown
# <run name>

| | |
| --- | --- |
| Run | <run name> |
| Test prompt | <exact prompt> |
| Analysis prompt | <exact prompt> |
| Date | YYYY-MM-DD |
| Model | |
| REA version | |
| Agents | Single |
| Status | Running / Tested / Analysing / Done / Aborted |

## Tools used

| Tool | Used for | Calls | Rules it proved | Issues |
| --- | --- | --- | --- | --- |

## Run stats

| | Test | Analysis |
| --- | --- | --- |
| Started / finished | | |
| Context summaries | | |
| Coverage rows (Tested / Skipped) | | - |
| Issues (tool errors, blocks hit, corrections) | | |

## Files

| File / folder | Contents |
| --- | --- |
| `master.md` | Compiled result, per `preliminary/master-spec.md` |
| `findings/` | Raw findings and coverage table, written during the test |
| `evidence/` | REA evidence bundles |
| `screenshots/` | Screenshots |
```
