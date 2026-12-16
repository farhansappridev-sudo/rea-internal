# Unknowns

| # | What is unknown | Why it could not be confirmed | Related IDs |
| --- | --- | --- | --- |
| 3 | Server check for text over 140 characters in the dialog's fields | The browser cuts values to 140 before sending (F-DL-68); other screens still to be tried (full form, saved record) | F-DL-36, F-DL-45, F-DL-56, F-DL-59, F-DL-68 |
| 4 | Server check for spaces-only Customer Name, Address Line 1, City | The browser clears the spaces and blocks Save in the dialog; for Customer Name the full form blocks too (F-DT-22). For the address fields the Address form is still to be tried | F-DL-40, F-DL-60, F-DT-22 |
| 5 | Server check for an empty Customer Type | Neither the dialog list nor the full form list has an empty option | F-DL-67, F-DT-33 |
| 6 | Whether the dialog asks for confirmation when closed with values entered | Only the state after reopening was captured | F-DL-65 |
| 7 | Cause of address values lost when fields are filled without a pause | Tool input and dialog refresh could not be told apart | F-DL-23 |
| 13 | Server check for a release date that is not a date | The browser empties the field (M-26); no other screen that holds this field was found yet | F-ST-07 |
| 14 | Why a supplier_numbers row typed with a company that does not exist is saved with OUR TEST COMPANY | Two causes (browser restoring the row's earlier default, server filling the default) were not separated; request body not decoded | F-MI-22 |
| 15 | Server check for an accounts or companies row without company | The browser blocks Save (M-30, F-AC-34); no other screen edits these tables | F-AC-24, F-AC-34 |
| 16 | credit_limits.overdue_billing_threshold (Overdue Limit): behaviour with empty, 0, negative, decimal, very large and text values, and its effect on invoices | Skipped: the field is hidden on this site (hidden 1), so it cannot be entered in the form; making it visible would change site setup (settings are read-only). Where "Restrict Customer Over Billing" lives is checked in area 5 | F-AC-25 |
| 17 | Why an internal customer saved earlier can be saved with represents_company cleared, while a new internal setting without it is blocked | Repeated once with the same result; the form code was not analysed (export_web_scripts not used for this) | F-AC-11, F-AC-33 |
| 18 | sales_team.contact_no and sales_team.incentives: behaviour with any value | Skipped: both are hidden in the row editor and have no input in the grid on this site (F-SA-22), so no value can be entered in the form | F-SA-22 |
| 19 | portal_users.user with a system user: saved or rejected, and whether the Customer role is added | Skipped: saving would add the Customer role to a system user not created by this run (M-25); only the list contents were seen (F-PU-03) | F-PU-03, F-PU-04 |
| 20 | Server check for a disabled customer on a sales document | The document form never sends the disabled customer (not listed, emptied after the check, F-ST-04/D-06); no other allowed screen sends it | D-06 |
| 21 | D-01 naming when "Customer Naming By" is Naming Series; D-06 when Selling Settings require a Sales Order / Delivery Note | Skipped: both need a change of Selling Settings (S-01, S-02, S-03), which the Data rules forbid | D-01, D-06, S-01 to S-03 |
| 22 | How the permissions behave for a non-Administrator user (e.g. Sales User creating a customer, level 1 fields) | Skipped: all tests ran as Administrator; a user with only those roles would have to be created, which the Data rules do not allow. Only the permission table was read (P-01 to P-11) | P-01 to P-11 |
| 23 | Rename with "Merge with existing" | Skipped: cannot be undone and would remove a customer kept as evidence | L-10, L-11 |
| 24 | Which customer values POS copies, and whether POS blocks disabled / on-hold customers | Skipped: the POS customer field selector failed (X-24); the POS customer list is unfiltered | X-24 |
| 2 | Dialog Country: behaviour with a disabled / not allowed record | Skipped: Country records have no disabled field | F-DL-64 |
| 1 | Intended run name | The prompt had the unfilled placeholder `<run name>`; `run-02` / prefix RUN-02 was chosen because RUN-01 records from an earlier run exist on the site | - |
