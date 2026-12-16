# run-02

| | |
| --- | --- |
| Run | run-02 |
| Test prompt | `Do Part 1 of 03-documentation-demo/runs/round-2/RUN.md as run <run name>.` |
| Analysis prompt | `Do Part 2 of 03-documentation-demo/runs/round-2/RUN.md for run run-02` |
| Date | 2026-11-25 |
| Model | Claude Opus 5.5 (claude-opus-5-5) |
| REA version | - |
| Agents | Single |
| Status | Done |

## Tools used

| Tool | Used for | Calls | Rules it proved | Issues |
| --- | --- | --- | --- | --- |
| REA list_browser_targets | Find the debug Edge page target (changed after the Edge restart) | about 6 | - | endpoint unreachable twice on 2026-11-26 before the user restarted Edge |
| REA capture_browser_scenario | All tests: dialog and full form input, saves, document creation and submit, menus, GET read-backs of records, settings and permissions | about 230 (not counted exactly) | F-DL, F-DT, F-AC, F-TX, F-ST, F-SA, F-PU, F-MI, FL, D, X, L, S, P, M | many results over the inline limit (decoded from files); failed steps from wrong selectors or timeouts (listed in Issues); one execution_failure while Edge was down |
| REA export_evidence_bundle | Save inline results as evidence (session-bundle.json until the REA restart, then session-bundle-2.json) | about 12 | proof of read-backs cited by evidence ID | one result over 10 MiB needed it |
| REA inspect_web_page, capture_web_screenshot, export_web_scripts, inspect_analysis_view | Not used in the 2026-11-26 session (screenshots came from capture_browser_scenario) | 0 in that session | - | - |
| decode.py | Decode REA results to evidence/, screenshots/ and -bodies/ folders | about 120 | - | does not overwrite (new names used); long lines cut in its printout, full bodies read from the -bodies files |
| Read / Edit / Write / Grep / Glob | Findings files, evidence files; in Part 2 reading findings, checking proof files and writing master.md | many | - | one early Bash cat/ls refused in Part 1 and one in Part 2 (Issues) |

## Run stats

| | Test | Analysis |
| --- | --- | --- |
| Started / finished | 2026-11-25 / 2026-11-26 | 2026-11-26 / 2026-11-26 |
| Context summaries | 2 | 0 |
| Coverage rows (Tested / Skipped) | 409 / 14 | - |
| Issues (tool errors, blocks hit, corrections) | About 20 recorded below: placeholder run name, refused Bash call, Edge outage and REA restart, oversize results, failed-step captures, setup records made outside REA with the user's permission, coverage corrections (F-DT-02 citations, territory row, tax_id row), unfiltered list filter carried into new customers | 12 recorded below under "Part 2 (analysis)": 1 refused Bash call, missing context.md, 4 statements corrected or moved to Unknowns (X-16, S-02, S-08, Impact wording of X rows), 14 unknowns added from findings, message rule links completed, proof wildcards and short paths replaced, Type / Label column policy |

## Files

| File / folder | Contents |
| --- | --- |
| `master.md` | Compiled result, per `preliminary/master-spec.md` |
| `findings/` | Raw findings and coverage table, written during the test |
| `evidence/` | REA evidence bundles |
| `screenshots/` | Screenshots |

## Issues

- The prompt gave the run name as the unfilled placeholder `<run name>`. `run-01` was chosen first; the site already held 19 RUN-01 customers dated 2026-11-24 (from an earlier run), so the run was restarted as `run-02`. The `run-01` folder is marked Aborted; no records were created under it.
- One Bash call (`cat` / `ls` to read RUN.md), made before RUN.md had been read, was refused. Not retried; the Read tool was used.
- Part 1 finished on 2026-11-26 (all six areas ticked). The user stopped the session on 2026-11-25 during a capture on RUN-02 C FL; that capture has no result, its saved part was read back and the test repeated on RUN-02 C FE.
- Area 4 tests changed some test records (renames, currency change, deletion of RUN-02 A Country, submitted orders, invoices and one payment); all are listed in `findings/records.md`. The credit-limit message M-33 shows a site user's name and email; it is not repeated in the findings.
- Late selector failures on the Rename menu item, list checkboxes and the POS customer field; Rename and list actions were repeated with other selectors, POS customer picking was Skipped.
- Between sessions the user allowed setup records outside goal.md's Data rules ("just make random record or something. no need to use rea") and temporarily removed the deny list in `.claude/settings.json`. The user then asked for all test data the run needs ("create all ... test data u need right now for the test"). The RUN-02 setup records (seven first, the rest after that request) were created with PowerShell through the ERPNext API (listed in `findings/records.md`); the related `Skipped` rows are `To do` again. No test was done this way. Field definitions and account lists read by PowerShell to create them are not used as findings. Because of the PowerShell login, the Administrator account had a second session on the site.
- `check-link-records` (evidence, screenshots) was captured with REA before that, at the user's request, and shows the lists empty.
- Continuation prompt (also with the unfilled placeholder): `Continue Part 1 of 03-documentation-demo/runs/round-2/RUN.md for run <run name>. Start from progress.md and coverage.md.`; continued as `run-02`.
- Area 2 value tests are mostly done on saved RUN-02 records (RUN-02 Details OK, RUN-02 Switch Contact) rather than on a new form, to keep captures small; the rule rows say so where it matters.
- `F-DL-country-unknown` was decoded twice (`-b`, longer bodies) because `decode.py` does not overwrite.
- `F-MI-values` and `F-SA-valid` stopped at a step whose target was covered by an open list; repeated as `F-MI-values-2`, `F-SA-valid-2` and `F-SA-percent`.
- `F-DL-type-empty`, `F-AC-credit-limit` and `F-TX-MI-values` each stop at a failed step (no empty option; an error box covering the form); the steps before it are valid, the rest was repeated or is still `To do`.
- The Customer list had a saved filter `on_hold = 1` from an earlier session. It was used for F-DL-14, then cleared with the list's filter-clear button (a saved list view of the Administrator user, not a site setting).
- Correction: coverage rows for no rows / off / empty values first cited F-DT-02, which does not state those values; the full records were read (F-DT-21) and the rows now cite that. The territory group-record row was first marked Tested although the list's suggestion had replaced the typed value; it was split and reopened.
- 2026-11-26, resume ("Continue Part 1 ... for run run-02. Start from the STOPPED note in progress.md, then coverage.md."): the debug Edge at 127.0.0.1:9222 could not be reached (list_browser_targets: endpoint_unreachable, twice; capture_browser_scenario: execution_failure, cleanup not confirmed). No other browser may be started, so no test was run; waiting for the user to start the debug Edge with ERPNext logged in. REA may also need a restart because cleanup was not confirmed.
- 2026-11-26, after the user restarted Edge ("edge is up, continue part 1 for run-02"): new page target A08BE264E09DBC2FBC46CF9AE9F8813C. REA had also restarted (its session held 5 records), so inline evidence from then on is in `evidence/session-bundle-2.json`; `evidence/session-bundle.json` keeps the earlier records and was not overwritten.
- Several captures stopped at a failed step (wrong selector or an assertion that timed out: F-ST-allowed, F-SA-row-values, F-SA-row-editor, F-SA-grid-values, F-AC-internal-clear, F-AC-credit-editor); only the steps before the failure are used, the rest was repeated. Network events of F-AC-accounts-rows ended at the third page load; its last save was read back separately.
- Early address captures (F-DL-address-all, F-DL-address-line1-city, F-DL-address-singles-2, RUN-02 A Country in F-DL-address-singles-3) were filled without the waits RUN.md asks for, or Save was covered by the Country list. They were repeated with Tab and waits; only the repeats are used for address rules, except F-DL-23 which records the timing effect itself.
- One scenario exceeded REA's 10 MiB response limit (screenshot after every step); decoded from the exported bundle.
- `F-DL-address-pairs-4`: network events end at the fourth page load, so its last save and readback are not in it; both were read back separately (F-DL-52, F-DL-53).
- Small REA results come back inline and cannot be given to `decode.py`; their proof is `evidence/session-bundle.json` plus the evidence ID.
- `evidence/customer-meta.json` is missing the Customer form definition (response body too large); `evidence/customer-docfields.json` is used instead.
- `capture_browser_scenario`: `expected_status` must be a list (`[200]`); RUN.md does not say so. First call rejected, corrected.

### Part 2 (analysis), 2026-11-26

- A Bash call (`cd`, `cat`, `ls`, `wc` to list the run folder) was refused at the start. Not retried; Read, Grep and Glob were used.
- `findings/context.md` does not exist (Part 1 wrote no L0 file). The context map (master.md section 1) was built from the link fields in `fields.md`, the documents in `cross-module.md` and the steps in `steps.md`; it adds nothing that is not in those files.
- Proof check: every proof file named in master.md was found in `evidence/` or `screenshots/`. Copied rows were checked against `X-quotation-so-summary.txt`, `X-quotation-so-bodies/request-135-...get_party_details.json`, `X-dn-si-group-summary.txt`, `X-debit-currency-bodies` (exchange rate 4.5) and `X-payment-summary.txt`; Checked rows against the D-05 and D-06 summaries (M-18, M-33, M-34, M-35 texts present) and `D-06-no-so-restrict-summary.txt`.
- Corrected: X-16 said "Checked in the browser ... emptied on a document of another company". The proof shows the server's customer search and link check returning nothing when the customer is picked; a check on save was not reached. Now "Checked (when the customer is picked)", and the save-time check is Unknowns 30.
- Corrected: S-02 said invoices go ahead without a Sales Order "for every customer". The proof covers the customers tested only; reworded.
- Corrected and moved: S-08 said the Credit Controller is empty "so Administrator was also stopped". The link was not tested; the statement now says so and the question is Unknowns 32.
- Impact column of section 6: findings rows with no Copied / Checked wording were mapped as follows. X-09 "Fetched" is written as Copied (a non-empty value was seen). X-21 is Copied (into the customer). X-05 and X-10 (Inferred), X-11 (nothing proven), X-23 (status change) and X-24 (picking not reached) are `-`. X-05 keeps the Inferred label for Quotation / Sales Order; X-20 proves the currency source only on the Sales Invoice.
- Settings "Rules affected": S-13 and S-19 said "(area 4)"; replaced by X-21 and X-24, the findings that cite them. S-07, S-09 to S-13 and S-05 stay Inferred (Unknowns 31).
- Unknowns: findings rows 1-7 and 13-24 are master rows 1-19 (old numbers kept in brackets). Rows 20-33 were added from "not separated / not checked" statements inside other findings and from the two corrections above. Row 3 now also cites the full form findings F-DT-13, F-DT-23, F-TX-11. All 14 `Skipped` coverage rows are in Unknowns (rows 2, 11, 13, 14, 16, 17, 18, 19).
- D-01: the "Naming Series" branch is not a table row (untested, no proof); it is Unknowns 16.
- Messages: Rule IDs were completed from findings that cite the message (M-08 + F-DL-38, F-DL-62; M-11 + F-DL-63; M-13 + F-DT-22; M-18 + F-AC-38, L-06; M-23 + F-SA-11, F-SA-23; M-24 + F-PU-07, F-PU-08; M-30 + F-AC-34; M-31 + F-SA-21). M-02 no longer cites F-DL-22 (red stars, no message) and cites F-DL-30, F-DL-60 instead. M-03 "FL-01" became FL-01.10.
- Proofs: the wildcards `evidence/D-05-*.json` and `evidence/D-06-*.json` (L-03, X-18) and the short paths `request-2-...` (S rows) were replaced by named files. P rows: Level was folded into the Role column, and columns reordered to the master-spec order (Read, Write, Create, ...).
- Field rule tables: Type / Length and Label are filled only where a finding states them or the tested behaviour shows them (Link with list and server check, Check, Table, maxlength 140); other cells are `-`. Field definitions in `evidence/customer-docfields.json` were not used, so that nothing goes beyond the findings.
- The header lines required by master-spec.md trigger Markdown lint warnings (heading spacing, bold used as heading); kept as the spec requires.
