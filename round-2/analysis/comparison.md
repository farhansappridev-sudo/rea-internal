# Comparison

Reference: hosted artifact "Customer Creation Rules" (<https://claude.ai/artifact/GNLy6CGh92VxNV7DHBaJTV>, last checked 23 Nov 2026; the same version used in round 1). It was produced by a run with container access, so it could read the application source and test against the server directly. It is the expected result for this test.

| Run | Compared from | Notes |
| --- | --- | --- |
| run-02 | `test-runs/run-02/master.md` (Part 2, 2026-11-26) | Browser-only run (debug Edge + REA, no source access). Compared 2026-11-26. master.md was not changed for or after the comparison. The scorer is the session that compiled run-02's master.md, so this is not an independent scoring. Unlike round 1, the user allowed setup records for this run (tax rules, loyalty programs, payment terms, a second company, etc.), so some branches the reference could only read from code were testable here. |

## Scores

Item-level labels and the method are in `scoring.md`. Coverage = (Match + ½ Partial) ÷ reference items; Accuracy = Match ÷ everything the run stated; Discrepancy = (Conflict + Unproven) ÷ everything the run stated.

| Section | Ref items | Match | Partial | Missed | Conflict | Unproven | Extra (valid) | Coverage | Accuracy | Discrepancy |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Field rules | 65 | 28 | 31 | 1 | 5 | 0 | 14 | 66.9% | 43.8% | 7.8% |
| Flow steps | 35 | 12 | 12 | 10 | 1 | 0 | 4 | 51.4% | 48.0% | 4.0% |
| Decision branches | 40 | 20 | 14 | 5 | 1 | 0 | 2 | 67.5% | 57.1% | 2.9% |
| Cross-module | 22 | 0 | 14 | 7 | 1 | 0 | 2 | 31.8% | 0.0% | 6.7% |
| Settings | 18 | 13 | 0 | 5 | 0 | 0 | 7 | 72.2% | 100.0% | 0.0% |
| Permissions | 8 | 6 | 0 | 2 | 0 | 0 | 1 | 75.0% | 100.0% | 0.0% |
| Messages | 45 | 19 | 5 | 21 | 0 | 0 | 7 | 47.8% | 79.2% | 0.0% |
| **Total (run-02)** | **233** | **98** | **76** | **51** | **8** | **0** | **37** | **58.4%** | **53.8%** | **4.4%** |

### Against round 1

| Section | Coverage round 1 (01-full-goal) | Coverage run-02 | Accuracy round 1 | Accuracy run-02 | Main reason for the change |
| --- | --- | --- | --- | --- | --- |
| Field rules | 70.0% | 66.9% | 43.1% | 43.8% | Four new Conflicts from direct tests (contact names, negative credit limit, Sales Team columns); Image not listed |
| Flow steps | 50.0% | 51.4% | 44.0% | 48.0% | Lead conversion, rename link update and portal-user save now tested |
| Decision branches | 46.2% | 67.5% | 35.7% | 57.1% | Setup data let loyalty, credit-limit, tax-rule and restriction branches be tried |
| Cross-module | 43.2% | 31.8% | 9.5% | 0.0% | No Unproven rows any more, but also no full Match: values taken only from what was seen on screen and in server replies; POS, Ledger, addresses and contacts on documents not tested |
| Settings | 69.4% | 72.2% | 92.3% | 100.0% | Credit Controller found |
| Permissions | 75.0% | 75.0% | 100.0% | 100.0% | Same |
| Messages | 36.7% | 47.8% | 83.3% | 79.2% | Truncation, loyalty, account-currency and portal-role messages reached |
| **Total** | **54.1%** | **58.4%** | **47.7%** | **53.8%** | Discrepancy 4.5% → 4.4% |

How to read this: IDs differ between the two documents (e.g. Customer Name is F-DL-01 in both, but the reference's M-37 credit message is run-02's M-33), so rules are matched by field and behaviour, not by ID.

## Per section

| Section | Reference | run-02 | Notes |
| --- | --- | --- | --- |
| L0 context map | 1 diagram: created-from (Lead, Opportunity, Prospect, dialog, form, Data Import), 11 setup masters, linked records, 7 document types incl. Ledger | 1 diagram + table of 27 related items | Same shape. run-02 has Lead (tested), Opportunity as an affected record, and reports and ledgers on the right. It misses Prospect and Data Import as sources, the group fallback edges and the Ledger effects. |
| L1 process flows | 2 diagrams (both creation paths; lifecycle as a state diagram) | 3 diagrams (dialog, full form, lifecycle) + 12 lifecycle steps | Comparable. run-02's lifecycle adds Lead conversion, Payment Entry, rename with the used-name check, delete with and without documents, group details and currency change. The reference has Frozen, Blocked and Disabled as states with their way back. |
| L2 decisions | 8 | 8 (the same questions) | 20 of 40 branches match, up from 10 in round 1. All loyalty branches, Tax Rule selection, Lead contact, both restriction branches and the customer-over-group credit limit were tried. Gaps: group-name clash, credit limit zero, Credit Controller role, frozen-with-role, server-side disabled. Tax template with no category still conflicts. |
| Field rules | 65 fields incl. a separate Address and Contact tab (3) | 211 rows (each test is a row) | Every reference field except Image is present. The gap is server-only validation: run-02 reached a server check only when the browser let the value through, so M-02, M-12, M-14, M-17, M-18, M-22 to M-24 and M-29 are missing. |
| Flow rules | 11 flows, 35 steps | 2 creation flows (18 steps) + lifecycle (L-01 to L-12) | run-02 ran rename, delete (both ways), Lead conversion, group details, currency change, list actions. It has no edit-time group cascade, primary-contact change, merge, Duplicate details or Data Import. |
| Cross-module impact | 22 rows, per document (Quotation, SO, DN, SI, POS, Payment Entry, Ledger) | 24 rows, one per finding | Values for Quotation, SO, DN, SI are backed by server replies and each one differs from the site default (round 1's Unproven rows are gone). Missing: POS with a customer (selector failed), Ledger, addresses, contacts, sales team, loyalty, internal customer, withholding, bank account, portal visibility. |
| Settings | 18 | 19 | 13 match. run-02 lacks overdue bypass role, common party accounting, frozen-entries role, company default payment terms, CRM carry forward. It adds loyalty program, automatic payment terms, multi-currency, CRM auto contact, Global Defaults, System Settings, POS invoice type. |
| Permissions | 8 | 11 | Role rights agree. Missing: only a System Manager auto-adds the Customer role (P-06); company user permissions (P-08). Not tested with another user (Data rules). |
| Messages | 45 | 37 | 19 match and 5 match in part. run-02 misses 21, mostly server messages behind browser checks, Lead/Prospect conversion errors and settings that are off. It adds 7 (Server Error on long contact names, full-form Missing Fields, Saved, did not match any results, invalid date, submitted record cannot be deleted, rename name taken). |
| Acceptance tests | 33 (T-01 to T-33) | not a master-spec section | run-02's tested rules cover 25 of the 33 tests, 12 of them partly: T-01, T-02, T-05 partly, T-06, T-07, T-08, T-09 partly, T-10, T-11, T-14, T-16 partly, T-17 partly (M-21 only), T-18, T-19, T-20 partly (Sales Invoice only), T-21 partly (no M-04), T-22 partly, T-23 partly (form path), T-24 partly (no second conversion), T-25 partly, T-26 partly, T-28, T-29 partly (browser message), T-30, T-32 (run, unlike the reference). |

Overall: run-02 matches the reference on structure, on both creation flows, on every browser rule and on the server rules it could reach through the form. It scores higher than round 1 mainly because the setup data made the decision branches testable. It still lacks most server-only checks, the documents beyond Quotation / SO / DN / SI, and the code-only rules (Data Import, Duplicate, inter-company, portal visibility) that the reference took from the source.

## Missed

Rules in the reference that run-02's master.md does not have (reference IDs in brackets).

Naming and dialog

- Blank name on the server gives M-02; a name equal to a Customer Group is rejected on create and rename (M-04) (F-DL-01, D-L2-01, FL-05.1).
- Over-length text is a server error for all text fields (M-08). run-02 saw it only for Tax ID with escaped characters; other fields were cut to 140 silently, by the browser or the server (not separated).
- Customer Type outside the list rejected via API (M-06); Customize Form cannot add options (M-07); Individual / Partnership hide First and Last Name in the dialog (FL-01.2).
- Email that matches an existing User links the contact to that User; `a@b` fails (F-DL-05).
- Mobile allows digits, space and `+ - _ , . * # ( )`, 1-20 characters (F-DL-06).
- Address: the server decides creation from Line 1 and ignores City/Country without it; with Line 1 it requires City and Country (M-11); Country must exist (M-12); address lines are 240 characters (F-DL-07, F-DL-12).
- Error keeps the dialog open with its values; second click while saving is ignored (FL-01.4, FL-01.6).

Details and Address and Contact tab

- Image field (F-DT-06).
- Server checks behind the browser filters: group Customer Group (M-14), non-company bank account (M-17), buying price list (M-18); the server accepts a group Territory.
- Changing Customer Group updates linked documents (FL-04.3); loyalty tier kept on edit (FL-04.4).
- Payment terms set the invoice due date.
- Primary contact or address must be linked to the customer (M-20); one primary contact; New Address / New Contact forms (F-AD-01 to F-AD-03, FL-04.5, FL-08).

Accounting

- Default Account server checks: not Receivable (M-22), group (M-23), other company (M-24); posted-currency rule (M-16).
- Bypass at sales order also changes what Delivery Note and Sales Invoice count; Delivery Note credit check.

Settings, Sales Team, Portal, More Info

- Disabled customer server message (M-29) and ledger block; frozen-entries role (S-13); Quotations, returns and consolidated POS not blocked by Block Customer; past release date lets a document through.
- Allowed Companies empty: server message M-36; company-restricted users cannot add other companies (P-08).
- Sales Team: server message for a missing Sales Person (M-32).
- Sales Partner commission must be 0-100 on documents (M-34).
- Portal user: role added only when the saver is a System Manager, otherwise a reminder (M-35, P-06).
- Lead / Prospect convert only once (M-39, M-40); disabled lead (M-42).

Flows

- Rename with merge (FL-05.3, skipped); delete cascade to contacts and addresses and Lead back to Interested (FL-07.2); delete refusal M-41 (FL-07.1); Duplicate field list (FL-12.1); Data Import without the "- N" suffix (FL-12.2); Link with Supplier and its setting (FL-10.2, S-10).

Cross-module

- POS Invoice (all rows), Ledger and Journal Entry effects (X-06, X-17, X-18).
- Addresses (Preferred Billing / Shipping), contacts (primary else first), sales team and loyalty on documents (X-09, X-10, X-13, X-15).
- Group step of the receivable-account chain and company step of the payment-terms chain (D-L2-07, S-14).
- Withholding, internal customer, bank account on Payment Entry, portal visibility (X-08, X-20, X-21, X-22).
- Overdue bypass role (S-09), CRM carry forward (S-16), credit limit zero allowed, Credit Controller override (D-L2-05).

## Wrong or unproven

Items where run-02's master.md disagrees with the reference. run-02 has no Unproven items: every stated rule cites a proof that was checked in Part 2.

| # | run-02 says | Reference says | Assessment |
| --- | --- | --- | --- |
| 1 | First Name or Last Name with `<` `>` is rejected by the server with "Name cannot contain special characters like '<', '>'" (HTTP 409), and no customer is created (F-DL-38, F-DL-62; Observed, `evidence/F-DL-special-spaces.json`, `evidence/F-DL-type-last-values.json`). | First / Last Name: no character rule (F-DL-03, F-DL-04). | Conflict. In run-02's tests the only `<` `>` in the request was in the person name, so the contact's name check is the likely source. The reference should be checked. |
| 2 | A First Name or Last Name over 140 is cut to 140 by the browser, then the server fails with HTTP 500 "Data too long for column 'name'" (F-DL-45, F-DL-63, M-11). | Over 140 gives M-08 "will get truncated". | Conflict, counted with #1 (same rows). The cut value is accepted as a field, but the contact name (person name + "-" + customer name) is too long for its column. Both can be true at different lengths; the reference does not mention the 500. |
| 3 | A new Credit Limit row starts with the default company (F-AC-02, F-AC-27; Observed, `screenshots/F-AC-tab-05-addw.png`). | No default for that column; only Default Accounts is pre-filled. | Conflict, same as round 1 (#3 there). Seen again in run-02; the reference should be checked. |
| 4 | Credit limit -100 on a customer without transactions is rejected with M-18 "Credit limit has to be atleast 0.0" (F-AC-04; Observed, `evidence/F-AC-credit-limit.json`). | Negative values accepted (F-AC-05). | Conflict. run-02 has the save response. Possibly the reference tested a negative value on a customer whose outstanding was also negative, or on a new record; not separated. The reference should be checked. |
| 5 | Sales Team Contribution to Net Total and Incentives are hidden in the row editor and have no grid input on this site (F-SA-22; Observed, DOM and screenshot). | Shown in the grid; Incentives is free entry (F-SA-05, Code). | Conflict. The reference row is from source code; run-02 saw the site form. A site customisation or grid settings could explain it. |
| 6 | Deleting a customer with a submitted invoice: the form lists the linked documents and tries to delete them together; refused with "Submitted Record cannot be deleted" (L-08, M-36). | Refused if any document links, with M-41 (FL-07.1). | Conflict, same as round 1 (#2 there). The form path differs from the plain server delete. |
| 7 | With no tax category the document keeps the company default template "Test Inclusive 10 + 20 - OTC" (D-08, X-14; Observed). | No Tax Rule matched, so no template is set automatically (D-L2-08, X-07). | Conflict, counted twice as in round 1. run-02 shows the default template before any customer is picked and after picking one without a category; with a category and a Tax Rule the rule's template replaces it, agreeing with the reference's mechanism. |

Statements in run-02 that agree with the reference but are weaker or narrower (scored Partial, not Conflict):

- Restrict to Companies: run-02 saw the customer filtered out when picked by Administrator, who has no company limit; the reference says the check is "for users limited by company". Both can be true. A save-time refusal was not reached (Unknowns 30).
- Disabled customer: run-02 has only the browser layer (not offered, emptied); the reference has server message M-29.
- Plain Tax ID over 140 saved as 140 with no message (F-TX-11), against the reference's M-08 for any over-length text. run-02 did not capture the request, so a browser cut is possible.

Rules in run-02 that the reference does not have (possible additions to the reference, Observed unless noted):

- An active Customer list filter (on_hold = 1) is saved into a new dialog customer without being shown (F-DL-14).
- All dialog inputs carry maxlength 140; over-long values are cut without a message (F-DL-68).
- Tab in a link field takes the first suggestion, so "All Territories" was saved as "Malaysia" (F-DT-20); leaving by click empties it (F-DT-28).
- `<` `>` in Customer Name are accepted when editing a saved record (F-DT-24); a used name on a saved record is accepted without a note and keeps the ID (F-DT-25).
- `&` is stored escaped and open tags are closed in text fields (F-DL-54, F-DT-12, F-TX-10).
- A disabled language is emptied on save and the earlier value is lost (F-MI-13).
- An unrequested supplier_numbers row was added and saved (F-MI-04); credit-limit and supplier rows are accepted with company empty (F-AC-28, F-MI-21).
- A group Sales Person is offered and accepted (F-SA-19); a website user is accepted as Account Manager (F-SA-06).
- A draft over the credit limit saves; only submit is refused (D-05). The customer's own limit is used even when lower than the group's (D-05).
- Billing currency changed after a submitted invoice without a check (L-07); a USD invoice with a MYR receivable account saves without a message (X-20).
- The POS customer list is not filtered by disabled or company (X-24).
- Seven settings the reference does not list (loyalty point program, automatic payment terms, multi-currency, CRM auto contact, Global Defaults, System Settings date format, POS invoice type; S-09, S-11 to S-14, S-17, S-19, some Inferred).
- Messages: Server Error for long contact names, full-form Missing Fields, Saved, did not match any results, invalid date, submitted record cannot be deleted, rename to a used name (M-11, M-13, M-14, M-15, M-26, M-36, M-37).
