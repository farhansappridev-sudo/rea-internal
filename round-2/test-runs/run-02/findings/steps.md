# Process steps (L1) and flow rules (FL)

## L1 Customer lifecycle after creation

| Step | Actor | What happens | Rules | Evidence | Proof |
| --- | --- | --- | --- | --- | --- |
| L-01 | User | Saved customer form (RUN-02 X Copy): buttons View (Accounts Receivable, Accounting Ledger), Create (Quotation, Sales Order, Opportunity, Payment Entry, Pricing Rule, Bank Account), Actions (Get Customer Group Details), previous / next, "...", Save | - | Observed | screenshots/L-form-menus-03-vieww.png, -06-createw.png, -09-actionsw.png |
| L-02 | User | Uses the customer on Quotation, Sales Order, Delivery Note, Sales Invoice (customer defaults copied, X rows) | X-01 to X-15 | Observed | evidence/X-quotation-so.json; evidence/X-dn-si-group.json |
| L-03 | Server | Checks on documents: credit limit on submit; on hold and frozen on save; disabled customers not offered | D-05, D-06 | Observed | evidence/D-05-*.json; evidence/D-06-*.json |
| L-05 | User | "..." menu of a saved customer: Toggle Sidebar, Email, Rename, Reload, Delete, Duplicate, New Customer, Jump to field, Show Links, Copy to Clipboard, Remind Me, Undo, Redo, Settings, Customize, Documentation | - | Observed | screenshots/L-group-currency-menu-21-dotsw.png |
| L-06 | User / Server | Actions > Get Customer Group Details on RUN-02 X Group (group RUN-02 Group with price list, terms and credit limit 5000): the server tried to copy the group values and rejected the whole action with the M-18 text "Credit limit has to be atleast 11700.0" (two open Sales Orders, 1063.64 + 10636.36); nothing changed on the customer | F-AC-38, M-18 | Observed | evidence/L-group-currency-menu.json (steps gcg, rb_gcg) |
| L-07 | User / Server | default_currency of RUN-02 X Copy changed from MYR to USD after a submitted MYR Sales Invoice (ACC-SINV-2026-00009): saved, only "Saved"; no check on existing transactions at this step | X-05 | Observed | evidence/L-group-currency-menu.json (steps sv, rb_cur) |
| L-08 | User / Server | Delete (Shift+Ctrl+D, confirm) on RUN-02 X Copy, which has a submitted Sales Invoice: the browser first lists the linked documents (GL Entries, Sales Invoice ACC-SINV-2026-00009, Payment Ledger Entry, ...) and the confirm asks to delete them together; the server rejected with M-36; the customer still exists | M-36 | Observed | evidence/L-delete-2.json (steps del, yes, rb) |
| L-09 | User / Server | Delete on RUN-02 A Country (no linked documents: list empty): deleted, the customer no longer exists | - | Observed | evidence/L-delete-2.json (steps del2, yes2, rb2) |
| L-10 | User / Server | "..." > Rename: dialog `Rename <name>` with New Name (required, filled with the current name) and "Merge with existing (This cannot be undone)". RUN-02 C Last renamed to "RUN-02 C Last Renamed": message "Document renamed from RUN-02 C Last to RUN-02 C Last Renamed"; record name and customer_name both changed; the contact "RUN-02 OnlyLast-RUN-02 C Last" keeps its name and now links to the new customer name | D-01 | Observed | screenshots/L-rename-dialog-05-renw.png; evidence/L-rename-2.json (steps go, rb1, con) |
| L-11 | User / Server | Rename to an existing customer name (RUN-02 C First) without Merge: rejected with M-37, both customers unchanged | D-01 | Observed | evidence/L-rename-2.json (steps go2, rb2) |
| L-12 | User | Customer list: columns Customer Name, Status (Enabled, On Hold, ...), Customer Type, Customer Group, Territory, Billing Currency, ID; with rows selected, Actions offers Copy to Clipboard, Edit, Export, Assign To, Clear Assignment, Apply Assignment Rule, Add Tags, Print, Delete | - | Observed | screenshots/L-list-actions-2-07-lead.png; screenshots/X-opp-list-07-sel.png |
| L-04 | User | Sales Order made into a Sales Invoice with Create > Sales Invoice (customer and values carried by the mapping) | D-05 | Observed | evidence/D-05-bypass-si-2.json (make_mapped_doc) |

## FL-02 Create Customer by Edit Full Form (being filled)

| Step | Actor | What happens | Field rules | Messages | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| FL-02.1 | User | Opens the dialog (as FL-01.1 to FL-01.3) and clicks Edit Full Form | - | - | Observed | evidence/FL-02-switch.json |
| FL-02.2 | Browser | Opens "Customer / New Customer", status Not Saved; Customer Name and Customer Type are carried over; tabs Details, Accounting, Tax, Settings, Sales Team, Portal Users, More Info; contact and address values are not shown (Address and Contact tab is hidden until saved) | - | - | Observed | screenshots/FL-02-switch-14-fullw.png |
| FL-02.3 | User | Fills the tabs and clicks Save | - | - | Observed | evidence/FL-02-switch-save.json |
| FL-02.4 | Server | Receives the dialog values under the dialog's own names (map_to_first_name, email_address, country_address), not first_name, email_id, country; with a full address entered before the switch the save is rejected for a missing Country although Country was filled | F-DL-18, F-DL-28 | M-12 | Observed | evidence/FL-02-switch-save.json |
| FL-02.5 | Browser | Save with Customer Name empty (switch from an empty dialog): blocked, no save request | F-DT-01 | M-13 | Observed | evidence/FL-02-empty-save.json; screenshots/FL-02-empty-save-07-svw.png |
| FL-02.6 | Server | With name, First Name and Email entered in the dialog before the switch: customer saved, no contact created, the contact values are not on the customer, no warning in the response | F-DL-17, F-DL-18 | M-14 | Observed | evidence/FL-02-switch-contact-save.json |
| FL-02.7 | Browser | After saving: the saved record opens with status Enabled, notice "Saved"; new tabs Address and Contact, Connections; buttons View, Create, previous, next, ... menu, Save; sidebar Assign, Attachments, Tags, Share; Comments, Activity (New Email, New Event) | - | M-14 | Observed | screenshots/FL-02-switch-contact-save-16-svw.png |
| FL-02.8 | User | Switches to the full form with a name ("RUN-02 Unsaved Form"), fills Alias and leaves the page without saving (navigation by address, not by an in-app link): no customer with that name exists afterwards. Whether an in-app navigation asks for confirmation was not checked | - | - | Observed | evidence/F-unsaved-usd.json (step chk) |

## FL-01 Create Customer by Dialog

| Step | Actor | What happens | Field rules | Messages | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| FL-01.1 | User | Opens desk/selling/customer and clicks + Add Customer | - | - | Observed | evidence/dialog-open.json |
| FL-01.2 | Browser | Shows the New Customer dialog; a value from an active list filter (on_hold = 1) is put into the new record without being shown | F-DL-13, F-DL-14 | - | Observed | screenshots/dialog-open-03-w2.png; evidence/F-DL-filtered-list.json |
| FL-01.3 | User | Fills the dialog | F-DL-01, F-DL-02, F-DL-17 to F-DL-31 | - | Observed | evidence/F-DL-address-full-contact.json |
| FL-01.4 | Browser | Makes Address Line 1, City, Country required together when any of them is filled | F-DL-24, F-DL-25, F-DL-30, F-DL-51 | - | Observed | evidence/F-DL-address-singles-1.json; evidence/F-DL-address-pairs-4.json |
| FL-01.5 | User | Clicks Save | - | - | Observed | evidence/dialog-save-empty.json |
| FL-01.6 | Browser | Blocks Save when a required field is empty; no request is sent | F-DL-01, F-DL-40 | M-01, M-02, M-04, M-05 | Observed | evidence/dialog-save-empty.json |
| FL-01.7 | Server | Checks email, phone, and < > in names; rejects the save. After the rejected email and phone saves no customer existed | F-DL-32, F-DL-33, F-DL-34, F-DL-37, F-DL-38 | M-06, M-07, M-08, M-10, M-11 | Observed | evidence/F-DL-name-values.json |
| FL-01.8 | Server | Saves the customer; renames it when the name already exists | F-DL-15, F-DL-35 | M-09 | Observed | evidence/F-DL-name-values.json |
| FL-01.9 | Server | Creates and links a contact and / or an address when the conditions are met | F-DL-17, F-DL-28, F-DL-31 | - | Observed | evidence/F-DL-address-full-contact.json |
| FL-01.10 | Browser | Closes the dialog, stays on the Customer list, shows "... saved" | - | M-03 | Observed | screenshots/F-DL-address-line1-city-17-b7.png |
