# Scoring

Item-level scoring of `run-02` (`test-runs/run-02/master.md`) against the reference artifact "Customer Creation Rules" (<https://claude.ai/artifact/GNLy6CGh92VxNV7DHBaJTV>, version of 23 Nov 2026, the same version used in round 1). Summary: `comparison.md`.

## Method

- **Unit:** one reference item: a field rule (F-), flow step (FL-), decision branch (one outcome of a D-L2 diagram), cross-module row (X-), setting (S-), permission (P-) or message (M-). The reference total is 233 items, the same item list as round 1 (`../../round-1/analysis/scoring.md`). The reference's acceptance tests (T-01 to T-33) are not scored, as in round 1.
- **Labels (one per item):**
  - **Match**: run-02 states the same rule, backed by its own evidence.
  - **Partial**: run-02 has the rule but misses a branch, a message, a document or a layer (e.g. has the browser check, misses the server check).
  - **Missed**: not in run-02.
  - **Conflict**: run-02 states something different.
  - **Unproven**: run-02 states it, but its own evidence does not support it.
- **Extra:** a rule in run-02 that the reference lacks. Valid extras are counted per section but do not change the scores.
- **Scores:**
  - Coverage = (Match + ½ Partial) ÷ reference items
  - Accuracy = Match ÷ (Match + Partial + Conflict + Unproven)
  - Discrepancy = (Conflict + Unproven) ÷ (Match + Partial + Conflict + Unproven). It says how much disagrees, not which side is wrong.
- **Conventions:**
  - Matching is by field and behaviour, not by ID.
  - The generic over-length server message (ref M-08) is scored once under Messages.
  - For cross-module rows, fewer documents than the reference lists counts as Partial.
  - Evidence label differences (e.g. run-02 says Inferred, reference says Tested) do not change the label when the rule agrees.
  - Same conventions as round 1 where a case repeats: the tax-template disagreement is counted twice (Decision branches and Cross-module), and the credit-limit row default and the delete path stay Conflict.
  - Site state differs: before and during run-02 the user allowed setup records (tax rules, loyalty programs, payment terms, a second company, etc.; `test-runs/run-02/findings/records.md`). Where the reference says "none set up on this site" (S-17, X-07 note), run-02 is scored on the rule, not on the site state.
  - Scorer: the same session that compiled run-02's master.md (Part 2), not the session that tested. Doubtful items take the lower label. master.md was not changed for or after the scoring.

## Summary matrix

Run `run-02`, scored 2026-11-26.

| Section | Ref items | Match | Partial | Missed | Conflict | Unproven | Extra (valid) | Coverage | Accuracy | Discrepancy |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Field rules | 65 | 28 | 31 | 1 | 5 | 0 | 14 | 66.9% | 43.8% | 7.8% |
| Flow steps | 35 | 12 | 12 | 10 | 1 | 0 | 4 | 51.4% | 48.0% | 4.0% |
| Decision branches | 40 | 20 | 14 | 5 | 1 | 0 | 2 | 67.5% | 57.1% | 2.9% |
| Cross-module | 22 | 0 | 14 | 7 | 1 | 0 | 2 | 31.8% | 0.0% | 6.7% |
| Settings | 18 | 13 | 0 | 5 | 0 | 0 | 7 | 72.2% | 100.0% | 0.0% |
| Permissions | 8 | 6 | 0 | 2 | 0 | 0 | 1 | 75.0% | 100.0% | 0.0% |
| Messages | 45 | 19 | 5 | 21 | 0 | 0 | 7 | 47.8% | 79.2% | 0.0% |
| **Total** | **233** | **98** | **76** | **51** | **8** | **0** | **37** | **58.4%** | **53.8%** | **4.4%** |

Reading it: run-02 found a bit under 60% of the reference. Of the 182 items it stated, 8 disagree with the reference (4.4%) and none lack evidence. Decision branches improved most over round 1, because run-02 created the setup data (loyalty programs, tax rules, a customer group with limits) that let every branch be tried. Cross-module is the weakest section: every row is Partial or worse, because run-02 tested Quotation, Sales Order, Delivery Note and Sales Invoice but never POS, Ledger, or customers with addresses, contacts, a sales team or withholding. Five of the eight disagreements are in field rules. Four of those are new in run-02 and come from direct tests (`<` `>` in contact names, negative credit limit, hidden Sales Team columns), so the reference should be checked there.

Against round 1 (01-full-goal: 54.1% / 47.7% / 4.5%): coverage +4.3 points, accuracy +6.1 points, discrepancy about the same.

## Field rules (65)

| Ref ID | Field | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| F-DL-01 | Customer Name | F-DL-01, F-DL-34 to F-DL-36, F-DL-40, F-DT-22 to F-DT-25 | Partial | Has M-01 (empty, spaces only), `<` `>` refused (M-08), "- 1" suffix (M-09), 140 cut. Misses server M-02, group-name clash M-04, over-length M-08. |
| F-DL-02 | Customer Type | F-DL-02, F-DL-46, F-DL-61, F-DL-67 | Partial | Three options, default Company, no empty option. Misses API check M-06, Customize Form block M-07, and that Individual / Partnership hide First and Last Name. |
| F-DL-03 | First Name | F-DL-17 to F-DL-19, F-DL-38, F-DL-45 | Conflict | Contact created from it, agrees. run-02: `<` `>` rejected with the M-08 text (HTTP 409); 154 characters cut to 140 then HTTP 500 (M-11). Reference: no character rule; over 140 gives M-08. |
| F-DL-04 | Last Name | F-DL-17, F-DL-62, F-DL-63 | Conflict | Last Name alone creates a contact, agrees. `<` `>` rejected and HTTP 500 on long values, as F-DL-03. |
| F-DL-05 | Email Id | F-DL-32, F-DL-42, F-DL-43 | Partial | Request sent, server M-06; not unique. Misses link to an existing User, the `a@b` domain rule, red field. |
| F-DL-06 | Mobile Number | F-DL-33, F-DL-19, F-DL-44 | Partial | Server rejection; no country code needed; comma list rejected. Misses allowed characters and 1-20 length. |
| F-DL-07 | Address Line 1 | F-DL-24, F-DL-51, F-DL-56 | Partial | Browser condition. Misses server decision from Line 1, City/Country ignored without it, server length 240 (run-02 gives browser 140). |
| F-DL-08 | Address Line 2 | F-DL-26, F-DL-59 | Partial | Dropped without an address. Length 140 (browser); server allows 240. |
| F-DL-09 | ZIP Code | F-DL-27, F-DL-54 | Match | No format check (`5<0>&"'-A` stored unchanged). |
| F-DL-10 | City | F-DL-25, F-DL-51 | Partial | Browser only; misses server M-11 for City. |
| F-DL-11 | State/Province | F-DL-27, F-DL-58 | Match | |
| F-DL-12 | Country | F-DL-29, F-DL-30, F-DL-66, FL-02.4 | Partial | Browser required; server M-11 (Country) through Edit Full Form. Unknown country emptied by the browser; misses M-12. |
| F-DT-01 | Series | F-DL-13, Section 4.2 intro | Match | Hidden, not required, sent but not used. |
| F-DT-02 | Alias | F-DT-10 to F-DT-13 | Match | Unique (M-16). |
| F-DT-03 | Gender | F-DT-14, F-DT-29 | Match | Kept when the type changes. |
| F-DT-04 | Customer Group | F-DT-03, F-DT-09, F-DT-35, X-14, D-04, D-05 | Partial | Leaf filter, group record emptied by the browser, fallback for price list, terms, credit limit, loyalty. Misses server M-14, linked-document update. |
| F-DT-05 | Territory | F-DT-04, F-DT-20, F-DT-28 | Partial | Leaf filter; group record replaced or emptied in the browser. Misses that the server accepts a group node. |
| F-DT-06 | Image | - | Missed | |
| F-DT-07 | Billing Currency | F-AC-17, F-AC-37, X-20 | Partial | Account must match billing or company currency (M-28); any currency without account rows; used on Sales Invoice. Misses M-16. |
| F-DT-08 | Company Bank Account | F-DT-07, F-DT-16 | Partial | Browser filter; non-company and disabled accounts emptied. Misses server M-17. |
| F-DT-09 | Price List | F-DT-06, F-DT-09, F-DT-17, X-14 | Partial | Selling only; buying and disabled lists emptied; group fallback. Misses server M-18. |
| F-DT-10 | Payment Terms Template | F-DT-15, X-06, X-13 | Partial | Copied with its schedule to Quotation, Sales Order, Sales Invoice. Misses POS and the due-date effect (not stated in master.md). |
| F-DT-11 | Loyalty Program | D-04, F-DT-32 | Partial | 0 / 1 / 2 matches and hand-picked program all tested. Misses territory and date matching, tier cleared on pick. |
| F-DT-12 | Loyalty Program Tier | F-DT-34 | Match | |
| F-AD-01 | Addresses list | FL-02.7 | Partial | Tab appears after saving; New Address form not opened. |
| F-AD-02 | Contacts list | FL-02.7 | Partial | Same; one-primary rule missing. |
| F-AD-03 | Customer Primary Contact / Address | F-DL-16, F-DL-28 | Partial | Set by the dialog save. Misses hidden state and M-20. |
| F-AC-01 | Default Accounts: Company | F-AC-09, F-AC-20, F-AC-24 | Match | One row per company (M-29), default company filled, required per row. |
| F-AC-02 | Default Account | F-AC-09, F-AC-16 to F-AC-18, F-AC-21 | Partial | Browser filter; disabled and unknown emptied; currency (M-28). Misses M-22, M-23, M-24, M-16. |
| F-AC-03 | Advance Account | F-AC-10, F-AC-22, F-AC-36 | Match | Liability filter; same currency (M-32). |
| F-AC-04 | Credit Limit: Company | F-AC-02, F-AC-06, F-AC-27, F-AC-28 | Conflict | One row per company (M-19) and a row without company accepted, both agree. run-02 says a new row starts with the default company; reference gives no default (as round 1). |
| F-AC-05 | Credit Limit | F-AC-03 to F-AC-05, F-AC-38, D-05 | Conflict | Lowered below outstanding (M-18) and checks on Sales Order and Sales Invoice agree. run-02: -100 on a customer without transactions rejected with M-18 "at least 0.0". Reference: negative values accepted. |
| F-AC-06 | Bypass credit limit check | F-AC-15, F-AC-38, D-05 | Partial | Orders pass, invoices checked. Misses Delivery Note and what is counted. |
| F-AC-07 | Overdue Limit | F-AC-25, S-07 | Match | Hidden; used only with the overdue setting. |
| F-AC-08 | Is Internal Customer | F-AC-07, F-AC-08, F-AC-14 | Match | |
| F-AC-09 | Represents Company | F-AC-11, F-AC-12, F-AC-14, F-AC-33 | Match | Browser required (M-20), one per company (M-21), cleared on untick, saved blank on an internal customer. |
| F-AC-10 | Allowed to transact with | F-AC-13, F-AC-30 to F-AC-35 | Match | |
| F-TX-01 | Tax ID | F-TX-01, F-TX-03 to F-TX-05, F-TX-11 | Match | Not unique; over 140 with escaping gives M-22 (the reference's M-08). |
| F-TX-02 | Tax Category | F-TX-06, F-TX-09, D-08, S-10 | Partial | Copied; picks the template through a Tax Rule. Billing-address precedence only as an Inferred setting. |
| F-TX-03 | Tax Withholding Group | F-TX-07, F-TX-08 | Match | Help text says it filters, the form does not. |
| F-TX-04 | Tax Withholding Category | F-TX-08, X-11 | Partial | Any category saved; withholding effect on Sales Invoice / Payment Entry not stated. |
| F-ST-01 | Restrict to Companies | F-ST-12, P-02, P-10 | Match | |
| F-ST-02 | Allowed Companies | F-ST-05, F-ST-08 to F-ST-11 | Partial | Browser M-17 only; misses server M-36 and the company-user restriction. |
| F-ST-03 | Allow invoice without SO | F-ST-01, D-06, S-02 | Match | No effect while the setting is No. |
| F-ST-04 | Allow invoice without DN | F-ST-01, D-06, S-03 | Match | |
| F-ST-05 | Disabled | F-ST-04, D-06 | Partial | Hidden from pickers. Misses server M-29 and ledger block. |
| F-ST-06 | Is Frozen | F-ST-04, D-06, M-35 | Partial | Sales Invoice refused, Administrator included. Misses the frozen-entries role and other documents. |
| F-ST-07 | Block Customer | F-ST-03, D-06, M-34 | Partial | Sales Invoice refused. Misses Sales Order / DN / POS and the Quotation exemption. |
| F-ST-08 | Release Date | F-ST-02, F-ST-03, F-ST-06, F-ST-07 | Partial | Shown when on hold, cleared when unblocked. Effect of a past date on a document not tested. |
| F-SA-01 | Account Manager | F-SA-06, F-SA-16, F-SA-18 | Match | Any user incl. website users. |
| F-SA-02 | Sales Person | F-SA-07, F-SA-20, F-SA-21 | Partial | Browser M-31 only; misses server M-32. |
| F-SA-03 | Contribution (%) | F-SA-08, F-SA-11 to F-SA-14, F-SA-23 | Match | Total 100 (M-23); single rows negative or over 100. |
| F-SA-04 | Commission Rate (row) | F-SA-02, F-SA-08 | Match | |
| F-SA-05 | Contribution to Net Total, Incentives | F-SA-22 | Conflict | run-02: both hidden in the row editor, no grid input. Reference: shown in the grid, Incentives free entry. |
| F-SA-06 | Sales Partner | F-SA-09, F-SA-15 | Match | Fills commission rate. |
| F-SA-07 | Commission Rate (partner) | F-SA-03, F-SA-04, F-SA-24 | Partial | No range on the customer (-5, 150). Misses M-34 on documents. |
| F-PU-01 | Portal User | F-PU-01 to F-PU-08 | Partial | Any user; role added (M-25); contact linked. Misses the "Please add Customer role" variant for non-System Managers. |
| F-MI-01 | Lead / Opportunity / Prospect | F-MI-24, X-21 | Partial | Read-only, lead_name set on conversion. Misses must-exist and convert-once (M-39, M-40). |
| F-MI-02 | Market Segment | F-MI-07, F-MI-11 | Match | |
| F-MI-03 | Industry | F-MI-07, F-MI-15, F-MI-17 | Match | |
| F-MI-04 | Website | F-MI-01, F-MI-06, F-MI-09, F-MI-12 | Match | No URL check. |
| F-MI-05 | Print Language | F-MI-03, F-MI-13, F-MI-16 | Match | Default en. |
| F-MI-06 | Customer POS ID | F-MI-24 | Match | |
| F-MI-07 | Customer Details | F-MI-02, F-MI-10, F-MI-18 | Match | |
| F-MI-08 | Supplier Numbers | F-MI-14, F-MI-19 to F-MI-23 | Match | No rules on either column. |

Valid extras (14): F-DL-14 a list filter (on_hold = 1) is saved into a new dialog customer unseen; F-DL-68 all dialog inputs maxlength 140 with silent cut; F-DT-13 / F-DT-23 / F-MI-12 / F-MI-23 silent 140 cut on alias, name, website, supplier number; F-DT-09 / M-15 link values not in the list are emptied on leaving the field; F-DT-20 Tab in a link field takes the first suggestion (Malaysia saved for "All Territories"); F-DT-24 `<` `>` accepted when editing a saved name; F-DT-25 renaming customer_name on a saved record keeps the ID with no duplicate check; F-DL-54 / F-DT-12 / F-TX-10 `&` stored escaped and open tags closed; F-DL-19 / F-DL-21 contact naming pattern and field values; F-DL-43 two emails stored as one text; F-MI-13 disabled language emptied and the old value lost; F-MI-04 an unrequested supplier_numbers row added; F-AC-28 credit-limit row saved with company null; F-SA-19 group Sales Person accepted.

## Flow steps (35)

| Ref ID | Step | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| FL-01.1 | Dialog opens | FL-01.1, FL-01.2 | Match | |
| FL-01.2 | Type change hides names | - | Missed | |
| FL-01.3 | Address fields become required | FL-01.4 | Match | |
| FL-01.4 | Save, browser check | FL-01.5, FL-01.6, F-DL-32 | Partial | Invalid email does not stop the request, agrees. Misses double-click ignored. |
| FL-01.5 | Server transaction | FL-01.7 to FL-01.9, F-DL-37, F-DL-63 | Partial | Nothing saved after a rejection or HTTP 500. Misses company restriction and loyalty in the order. |
| FL-01.6 | Result shown | FL-01.10, M-03 | Partial | Closes, notice, stays on list. Misses that an error keeps the dialog open with its values. |
| FL-02.1 | Edit Full Form opens | FL-02.1, FL-02.2 | Match | |
| FL-02.2 | Values carried | FL-02.2, FL-02.4 | Match | Name and type carried; contact/address under the dialog's names. |
| FL-02.3 | Fill tabs, Add row | FL-02.3, F-AC-09 | Match | |
| FL-02.4 | Save, tabs appear | FL-02.7 | Match | |
| FL-02.5 | Carried contact/address handled | FL-02.4, FL-02.6, M-12 | Match | |
| FL-04.1 | Edit, rules re-apply | F-DT-22 to F-DT-35 | Partial | Many edits on saved records; no edit-flow step. |
| FL-04.2 | Credit limit lowered | F-AC-38, M-18 | Match | |
| FL-04.3 | Group change updates documents | - | Missed | |
| FL-04.4 | Loyalty tier kept | - | Missed | |
| FL-04.5 | Primary contact/address change | - | Missed | |
| FL-04.6 | Portal user added | F-PU-04, F-PU-06 | Match | Role added, contact linked. |
| FL-05.1 | Rename, group clash | L-10 | Partial | Dialog seen; M-04 missing. |
| FL-05.2 | Rename updates links | L-10 | Match | ID and name changed, contact link follows, "Document renamed" text. |
| FL-05.3 | Rename with merge | - | Missed | Skipped (Unknowns 18). |
| FL-06.1 | Disable, freeze, block | F-ST-03, F-ST-04 | Match | |
| FL-06.2 | Checks on documents | D-06 | Partial | Hold and frozen on Sales Invoice; M-29 and Quotation exemption missing. |
| FL-07.1 | Delete refused if used | L-08, M-36 | Conflict | run-02: form lists linked documents and tries to delete them together; refused because one is submitted (M-36). Reference: refused with M-41 if any document links (as round 1). |
| FL-07.2 | Delete cascades | L-09 | Partial | Unused customer deleted; contact/address cascade and Lead reset missing. |
| FL-08.1 | New Address / Contact from tab | - | Missed | |
| FL-08.2 | One primary contact | - | Missed | |
| FL-09.1 | Convert Lead | X-21 | Partial | Type Company from the organisation, contact linked. Misses disabled lead M-42 and the Individual branch. |
| FL-09.2 | Conversion on save | X-21, X-23 | Partial | Lead Converted, opportunity moved. Quotations and comments (S-16) not covered. |
| FL-09.3 | Convert again refused | - | Missed | |
| FL-10.1 | Get Customer Group Details | L-06 | Partial | Group credit limit applied and rejected (M-18). Overwrite of accounts, terms and price list not shown. |
| FL-10.2 | Link with Supplier | L-01 | Partial | Actions menu shows only Get Customer Group Details; setting not stated. |
| FL-11.1 | Create menu | L-01, X-22 | Partial | Listed; Payment Entry used from an invoice. Address/contact taken by Quotation/Opportunity not tested. |
| FL-11.2 | View menu | L-01 | Match | |
| FL-12.1 | Duplicate | L-05 | Missed | Menu item listed only. |
| FL-12.2 | Data Import | - | Missed | |

Valid extras (4): FL-01.2 list filter carried into the new record; FL-02.8 leaving an unsaved full form creates nothing; L-07 billing currency changed after a submitted invoice without a check; L-12 list columns and bulk actions.

## Decision branches (40)

| Ref | Branch | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| D-L2-01 | Blank name gives M-02 | F-DL-40, F-DT-22 | Partial | Spaces only blocked in the browser (both flows); server M-02 not reached. |
| D-L2-01 | Naming Series gives CUST ID | F-DL-13, S-01 | Partial | Series known and sent; resulting ID not stated (Unknowns 16). |
| D-L2-01 | New name gives ID = name | D-01 | Match | |
| D-L2-01 | Used name gives "name - N", M-05 | D-01, M-09 | Match | |
| D-L2-01 | Name equals Customer Group gives M-04 | - | Missed | |
| D-L2-02 | From a Lead: lead contact linked | X-21 | Match | Lead's contact became the primary contact. |
| D-L2-02 | No contact fields: no contact | D-02 | Match | |
| D-L2-02 | Individual: names split | F-DL-21 | Partial | First and last split seen; middle name not stated. |
| D-L2-02 | Company/Partnership: Company Name, first/last from dialog | F-DL-21 | Match | |
| D-L2-02 | Email and mobile validated | D-02, M-06, M-07 | Match | |
| D-L2-02 | Contact primary and linked | F-DL-21 | Match | |
| D-L2-03 | No Line 1: no address, City/Country ignored | D-03 | Partial | Line 2 / State / ZIP dropped; City or Country without Line 1 blocked by the browser, server path not reached. |
| D-L2-03 | Line 1 without City/Country: M-11 | F-DL-24, M-12 | Partial | Browser M-04; server Country variant only. |
| D-L2-03 | Country missing in system: M-12 | F-DL-66 | Missed | Browser empties it; saved without address. |
| D-L2-03 | Address name-Billing, billing and shipping | F-DL-53 | Match | |
| D-L2-04 | Program set: kept | F-DT-32 | Match | |
| D-L2-04 | No match: blank | D-04 | Match | |
| D-L2-04 | One match: assigned | D-04 | Match | |
| D-L2-04 | Several: M-19 | D-04, M-27 | Match | |
| D-L2-05 | Limit from customer, group, company | D-05, S-16 | Partial | Customer over group tested; company step only read (0). |
| D-L2-05 | Limit zero: allowed | - | Missed | |
| D-L2-05 | Sales Order with Bypass: allowed | D-05 | Match | |
| D-L2-05 | Outstanding calculation | F-AC-38, L-06 | Partial | Open Sales Orders counted; ledger and delivery parts not shown. |
| D-L2-05 | Under limit: allowed | D-05 | Match | |
| D-L2-05 | Credit Controller role: allowed | S-08 | Missed | Setting read, branch not tested (Unknowns 32). |
| D-L2-05 | Over limit: M-37 and Send Email | M-33 | Match | |
| D-L2-06 | Disabled: M-29 | D-06 | Partial | Browser layer only. |
| D-L2-06 | Frozen without role: M-30 | D-06, M-35 | Partial | Sales Invoice only; role not covered. |
| D-L2-06 | Frozen with role: continue | - | Missed | |
| D-L2-06 | Blocked, not a Quotation: M-31 | D-06, M-34 | Partial | Sales Invoice only; Quotation exemption missing. |
| D-L2-06 | Restricted company: not available | D-06 | Match | Both the other company and the allowed company tested. |
| D-L2-06 | Otherwise continue | D-06 | Match | |
| D-L2-07 | Price list chain | D-07, X-14, S-05 | Partial | Customer then group; disabled-list skip missing. |
| D-L2-07 | Payment terms chain | D-07, X-14 | Partial | Customer then group; company step missing. |
| D-L2-07 | Receivable account chain | X-19, X-13, S-15 | Partial | Customer row then company default; group step missing. |
| D-L2-07 | Currency chain | X-20, X-13 | Match | |
| D-L2-08 | Billing address Tax Category wins | S-10 | Partial | Inferred setting only. |
| D-L2-08 | Else customer Tax Category | D-08 | Match | |
| D-L2-08 | Tax Rule found: template set | D-08 | Match | Two categories, two templates tested. |
| D-L2-08 | No Tax Rule: no template | D-08, X-14 | Conflict | run-02 observed the company default template kept when the customer has no tax category. Reference: no template set (as round 1). |

Valid extras (2): a draft over the credit limit saves, only submit is refused (D-05); the customer's own limit is used instead of the group's even when lower (D-05).

## Cross-module (22)

| Ref ID | Customer field | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| X-01 | Customer Name | X-01, X-22, L-10 | Partial | Quotation, Sales Order, Payment Entry; DN, SI, POS not stated. |
| X-02 | Customer Group, Territory | X-02, X-03, X-12, X-13, X-15 | Partial | 4 of 5 documents (no POS); pricing rule use seen. |
| X-03 | Billing Currency | X-05, X-20 | Partial | Proven on Sales Invoice only; Quotation / SO Inferred. |
| X-04 | Price List | X-04, X-12 to X-14, X-24 | Partial | 4 documents, group fallback. Misses disabled skip and POS with a customer. |
| X-05 | Payment Terms Template | X-06, X-12, X-13, X-14 | Partial | Q, SO, SI copied, none on DN (agrees). Misses POS, due date, company step. |
| X-06 | Default Account | X-13, X-19, X-22 | Partial | SI debit_to from the customer row or company; PE paid_from. Group row and Ledger missing. |
| X-07 | Tax Category | X-07, D-08 | Conflict | Copy and Tax Rule selection agree. No-category result differs (counted again, see D-L2-08). |
| X-08 | Tax Withholding | X-11 | Missed | Only empty values seen. |
| X-09 | Addresses | - | Missed | Test customers on documents had no address. |
| X-10 | Contacts | - | Missed | Same. |
| X-11 | Tax ID | X-09, X-13 | Partial | SO and SI. |
| X-12 | Print Language | X-10 | Partial | Default en only (Inferred). |
| X-13 | Sales Team | - | Missed | |
| X-14 | Sales Partner, Commission Rate | X-08, X-12, X-13 | Partial | SO, DN, SI. Misses POS and M-34. |
| X-15 | Loyalty Program | X-13 | Missed | Lookup seen, nothing copied. |
| X-16 | Allow without SO / DN | D-06 | Partial | No effect while settings are No. |
| X-17 | Credit Limit | X-18, D-05 | Partial | SO and SI; DN, Journal Entry, opening/return missing. |
| X-18 | Disabled, Frozen, Block | X-17, D-06 | Partial | SI only; disabled at browser level. |
| X-19 | Restrict to Companies | X-16, D-06 | Partial | SI customer search and link check; refusal on save not reached. |
| X-20 | Internal customer | - | Missed | |
| X-21 | Company Bank Account | - | Missed | Payment Entry tested, bank account not recorded. |
| X-22 | Portal Users | - | Missed | |

Valid extras (2): X-20 a USD invoice with a MYR receivable account is saved without a message; X-24 the POS customer list is not filtered by disabled or company.

## Settings (18)

| Ref ID | Setting | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| S-01 | Customer Naming By | S-01 | Match | |
| S-02 | Default Customer Group | S-04 | Match | |
| S-03 | Default Territory | S-04 | Match | |
| S-04 | Default Price List | S-05 | Match | |
| S-05 | Sales Order required | S-02 | Match | |
| S-06 | Delivery Note required | S-03 | Match | |
| S-07 | Credit Controller | S-08 | Match | |
| S-08 | Overdue billing | S-07 | Match | |
| S-09 | Overdue bypass role | - | Missed | |
| S-10 | Common Party Accounting | - | Missed | |
| S-11 | Address tax category | S-10 | Match | |
| S-12 | Company Credit Limit | S-16 | Match | |
| S-13 | Frozen entries role | - | Missed | |
| S-14 | Company default payment terms | - | Missed | |
| S-15 | Company default receivable | S-15 | Match | |
| S-16 | CRM carry forward | - | Missed | run-02's CRM row is Auto Creation of Contact (S-13). |
| S-17 | Setup data absent | F-DT-08, F-TX-02, records.md | Match | Absence recorded before setup records were added. |
| S-18 | Series field override | Section 4.2 intro | Match | |

Valid extras (7): S-09 loyalty point program; S-11 automatic payment terms; S-12 multi-currency against one party account; S-13 CRM auto contact creation; S-14 Global Defaults company and currency; S-17 System Settings date format; S-19 POS invoice type.

## Permissions (8)

| Ref ID | Role | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| P-01 | Sales Master Manager | P-01, P-02 | Match | |
| P-02 | Sales User | P-03 | Match | |
| P-03 | Sales Manager | P-04 | Match | |
| P-04 | Accounts / Stock roles | P-05 to P-08 | Match | |
| P-05 | Select-only roles | P-09 | Match | |
| P-06 | System Manager adds portal role | - | Missed | |
| P-07 | Field level Company Restrictions | P-10 | Match | |
| P-08 | Company user permissions | - | Missed | |

Valid extras (1): P-11 the Customer role has no permission on Customer.

## Messages (45)

| Ref ID | Message | Run ID | Label | Note |
| --- | --- | --- | --- | --- |
| M-01 | Missing Values Required (dialog) | M-01, M-02, M-04, M-05 | Match | |
| M-02 | Customer Name is mandatory | - | Missed | |
| M-03 | Special characters `<` `>` | M-08 | Match | |
| M-04 | Customer Group with same name | - | Missed | |
| M-05 | Changed customer name to ... - N | M-09 | Match | |
| M-06 | Customer Type cannot be ... | - | Missed | |
| M-07 | Cannot set Options for Customer Type | - | Missed | |
| M-08 | Will get truncated | M-22 | Match | New in run-02 (Tax ID). |
| M-09 | Not a valid Email Address | M-06 | Match | |
| M-10 | Not a valid Phone Number | M-07, M-10 | Match | |
| M-11 | Mandatory to create address | M-12 | Partial | Country variant only. |
| M-12 | Could not find | - | Missed | |
| M-13 | Alias must be unique | M-16 | Match | |
| M-14 | Group type Customer Group | - | Missed | |
| M-15 | Billing currency must equal | M-28 | Partial | Account-side wording of the same rule. |
| M-16 | Accounting entries in currency | - | Missed | |
| M-17 | Not a company bank account | - | Missed | |
| M-18 | Price List not applicable for Selling | - | Missed | |
| M-19 | Multiple Loyalty Programs | M-27 | Match | |
| M-20 | Contact/Address not linked | - | Missed | |
| M-21 | Only 1 Account per Company | M-29 | Match | |
| M-22 | Must be a Receivable account | - | Missed | |
| M-23 | Account group selected | - | Missed | |
| M-24 | Account not of company | - | Missed | |
| M-25 | Receivable and Advance same currency | M-32 | Match | |
| M-26 | Credit limit already defined | M-19 | Match | |
| M-27 | New credit limit less than outstanding | M-18 | Match | |
| M-28 | Internal Customer already exists | M-21 | Match | |
| M-29 | Customer is disabled | - | Missed | |
| M-30 | Customer is frozen | M-35 | Match | |
| M-31 | Is blocked so this transaction cannot proceed | M-34 | Match | |
| M-32 | Sales Team row: Sales Person missing | M-31 | Partial | Browser variant. |
| M-33 | Total contribution should be 100 | M-23 | Match | |
| M-34 | Commission Rate 0 to 100 | - | Missed | |
| M-35 | Added Customer Role / Please add role | M-25 | Partial | First variant only. |
| M-36 | Allowed Companies required | M-17 | Partial | Browser variant. |
| M-37 | Credit limit crossed | M-33 | Match | With Send Email. |
| M-38 | Overdue Limit crossed | - | Missed | |
| M-39 | Lead already converted | - | Missed | |
| M-40 | Prospect already converted | - | Missed | |
| M-41 | Cannot delete, linked | - | Missed | run-02 has the form path (M-36) instead. |
| M-42 | Lead disabled | - | Missed | |
| M-43 | Sales Order / Delivery Note mandatory | - | Missed | |
| M-45 | Document renamed | L-10 | Match | Text recorded in the lifecycle step, not in the message table. |
| M-46 | Customer saved | M-03 | Match | |

Valid extras (7): M-11 Server Error "Data too long for column 'name'"; full-form Missing Fields messages (M-13, M-17, M-20, M-24, M-30, M-31); M-14 Saved; M-15 did not match any results; M-26 invalid date format; M-36 Submitted Record cannot be deleted; M-37 another Customer with name exists (rename).
