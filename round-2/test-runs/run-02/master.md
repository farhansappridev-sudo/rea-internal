# Customer creation - business rules
Run: run-02 | Date: 2026-11-25 | Model: Claude Opus 5.5 (claude-opus-5-5)

**Summary**

- Only two fields are required to create a customer: Customer Name and Customer Type. Customer Type has three options (Company, Individual, Partnership), starts as Company and cannot be emptied (F-DL-01, F-DL-02, F-DL-67, F-DT-01).
- The record name is the customer name, because Selling Settings name customers by Customer Name. A new customer with a name already in use is saved as `<name> - 1` with a note (S-01, D-01, F-DL-35, M-09). Names with `<` or `>` are rejected on creation (M-08).
- The dialog creates a contact when any one of First Name, Last Name, Email or Mobile is filled. It creates an address only when Address Line 1, City and Country are all filled. Filling any one of those three makes the other two required (D-02, D-03, F-DL-51).
- Moving from the dialog to Edit Full Form keeps only Customer Name and Customer Type. Contact values are dropped without a warning, and a full address makes the save fail with M-12 (FL-02.4, FL-02.6).
- An active filter on the Customer list (here on_hold = 1) is put into a new customer from the dialog without being shown (F-DL-14).
- Tax Category is optional. When it is set, a tax rule for that category picks the tax template on sales documents (F-TX-09, D-08).
- On Quotation, Sales Order, Delivery Note and Sales Invoice the customer's group, territory, price list, payment terms, tax category and sales partner are copied in. When the customer has no price list or payment terms, the customer group's are used (X-01 to X-14, D-07).
- The credit limit is checked when a Sales Order or Sales Invoice is submitted. The customer's own limit is used if it has one, otherwise the group's. "Bypass credit limit check at sales order" skips only the Sales Order check (D-05, M-33).
- A customer on hold or frozen cannot be used to save a Sales Invoice (M-34, M-35). A disabled customer, or one restricted to other companies, is not offered on documents (D-06).
- Sales Team contributions must add up to 100 %, but a single row can be negative or over 100 (M-23, F-SA-14). Most text fields are cut to 140 characters without a message (F-DL-68, F-DT-23, F-MI-12).

**Counts**

| Section | Count |
| --- | --- |
| Field rules | 211 |
| Flow steps | 18 (plus 12 lifecycle steps L-01 to L-12) |
| Decision points | 8 |
| Cross-module impacts | 24 |
| Settings | 19 |
| Permissions | 11 |
| Messages | 37 |
| Unknowns | 33 |

## 1. Context map (L0)

The Customer takes most of its optional defaults from other records. Each one is picked from a list that offers only valid records, for example leaf customer groups and territories, enabled currencies, and selling price lists. None of these links is required to create a customer. Some become required only in their own context: Represents Company for an internal customer, Allowed Companies when Restrict to Companies is on, and the company, sales person and user inside table rows. After creation the customer is used by contacts and addresses, the selling documents (Quotation, Sales Order, Delivery Note, Sales Invoice, POS), Payment Entry and CRM records. Those documents copy its defaults and check its status and credit limit.

```mermaid
flowchart LR
  Lead["Lead"] -->|"converted into"| Cust["Customer"]
  CustGroup["Customer Group"] -->|"optional"| Cust
  Terr["Territory"] -->|"optional"| Cust
  CurPl["Billing Currency and Price List"] -->|"optional"| Cust
  PayTerms["Payment Terms Template"] -->|"optional"| Cust
  BankAcct["Company Bank Account"] -->|"optional"| Cust
  Loyalty["Loyalty Program"] -->|"optional or auto"| Cust
  TaxCat["Tax Category"] -->|"optional"| Cust
  TaxWh["Tax Withholding Group and Category"] -->|"optional"| Cust
  Acct["Receivable and Advance Account"] -->|"optional rows"| Cust
  Comp["Company"] -->|"conditional"| Cust
  Sales["Sales Partner and Sales Person"] -->|"optional"| Cust
  Usr["User"] -->|"optional"| Cust
  Lists["Gender, Language, Market Segment, Industry"] -->|"optional"| Cust
  Country["Country"] -->|"conditional, address"| Cust
  Cust --> Contact["Contact"]
  Cust --> Address["Address"]
  Cust --> Quot["Quotation"]
  Cust --> SO["Sales Order"]
  Cust --> DN["Delivery Note"]
  Cust --> SI["Sales Invoice"]
  Cust --> POS["Point of Sale"]
  Cust --> PE["Payment Entry"]
  Cust --> Opp["Opportunity"]
  Cust --> Role["Portal user gets Customer role"]
```

Key: Lead = X-21; CustGroup = F-DT-03, F-DT-35, D-04, X-14; Terr = F-DT-04; CurPl = F-DT-05, F-DT-06; PayTerms = F-DT-15; BankAcct = F-DT-16; Loyalty = F-DT-32, D-04; TaxCat = F-TX-06, D-08; TaxWh = F-TX-07, F-TX-08; Acct = F-AC-09, F-AC-22; Comp = F-AC-11, F-AC-24, F-ST-05; Sales = F-SA-07, F-SA-09; Usr = F-SA-06, F-PU-03; Lists = F-DT-29, F-MI-07, F-MI-16; Country = F-DL-29, D-03; Contact = D-02; Address = D-03; Quot = X-01; SO = X-08; DN = X-12; SI = X-13; POS = X-24; PE = X-22; Opp = X-23; Role = F-PU-04

| Related item | Direction (In / Out) | What links them | Required? | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| Lead | In | Lead > Create > Customer fills customer_name, type, contact and email from the lead; customer.lead_name = the lead | No | X-21, X-23 | Observed | evidence/X-lead-convert.json |
| Customer Group | In | customer_group (only groups with is_group 0 listed); its price list and payment terms are used on documents when the customer has none; auto opt-in loyalty programs match it | No | F-DT-03, F-DT-27, F-DT-35, D-04, X-14 | Observed | evidence/F-DT-valid.json; evidence/X-dn-si-group.json |
| Territory | In | territory (only is_group 0 listed) | No | F-DT-04, F-DT-30 | Observed | evidence/F-DT-valid.json |
| Currency | In | default_currency (Billing Currency; enabled currencies only) | No | F-DT-05, F-DT-31, X-20 | Observed | evidence/F-DT-valid.json; evidence/X-debit-currency.json |
| Price List | In | default_price_list (selling and enabled lists only) | No | F-DT-06, F-DT-17, X-04 | Observed | evidence/F-DT-terms-bank.json |
| Payment Terms Template | In | payment_terms | No | F-DT-15, F-DT-18, X-06 | Observed | evidence/F-DT-terms-bank.json |
| Bank Account | In | default_bank_account (enabled company accounts only) | No | F-DT-07, F-DT-16 | Observed | evidence/F-DT-terms-bank.json |
| Loyalty Program | In | loyalty_program, picked by hand or filled on save by one matching auto opt-in program | No | F-DT-32, F-DT-34, D-04 | Observed | evidence/F-DT-loyalty.json; evidence/D-04-loyalty-auto.json |
| Tax Category | In | tax_category (enabled categories only); selects the tax template on documents | No | F-TX-06, F-TX-09, D-08 | Observed | evidence/F-TX-links.json; evidence/D-08-cat-b-restrict.json |
| Tax Withholding Group / Category | In | tax_withholding_group, tax_withholding_category | No | F-TX-07, F-TX-08, F-TX-09 | Observed | evidence/F-TX-links.json |
| Account | In | accounts rows (receivable account and advance account per company) | No (row company required) | F-AC-09, F-AC-17, F-AC-22, F-AC-24 | Observed | evidence/F-AC-accounts-rows.json; evidence/F-AC-accounts-rows-2.json |
| Company | In | represents_company (internal customer), companies rows, credit_limits rows, allowed_companies | Conditional: represents_company while internal (on a new internal setting); allowed_companies while Restrict to Companies is on; company in accounts and companies rows | F-AC-11, F-AC-13, F-AC-24, F-AC-34, F-ST-05, F-ST-08 | Observed | evidence/F-AC-internal-empty.json; evidence/F-ST-cycle.json |
| Sales Partner / Sales Person | In | default_sales_partner (fills commission rate), sales_team rows | No (sales person required in a row) | F-SA-07, F-SA-09, F-SA-20 | Observed | evidence/F-SA-valid-2.json; evidence/F-SA-person-values.json |
| User | In | account_manager, portal_users rows | No (user required in a row) | F-SA-06, F-PU-03, F-PU-07 | Observed | evidence/F-SA-valid.json; evidence/F-PU-valid.json |
| Gender, Language, Market Segment, Industry | In | gender, language (enabled only, default en), market_segment, industry | No | F-DT-29, F-MI-03, F-MI-07, F-MI-13, F-MI-16 | Observed | evidence/F-DT-gender.json; evidence/F-MI-values-3.json |
| Country | In | country_address in the dialog (address only) | Conditional: when Address Line 1 or City is filled | F-DL-29, F-DL-51, F-DL-66 | Observed | evidence/F-DL-address-three.json; evidence/F-DL-address-pairs-4.json |
| Contact | Out | Created and linked as primary contact by the dialog | No | D-02, F-DL-17, F-DL-21 | Observed | evidence/F-DL-contact-singles.json |
| Address | Out | Created as `<customer>-Billing` and linked as primary address by the dialog | No | D-03, F-DL-28, F-DL-53 | Observed | evidence/F-DL-address-three.json |
| Quotation | Out | party_name; defaults copied | - | X-01 to X-07, X-10 | Observed | evidence/X-quotation-so.json |
| Sales Order | Out | customer; defaults copied; credit limit checked on submit | - | X-01 to X-10, X-14, X-18, D-05 | Observed | evidence/X-quotation-so.json; evidence/D-05-credit-over-2.json |
| Delivery Note | Out | customer; defaults copied | - | X-12 | Observed | evidence/X-dn-si-group.json |
| Sales Invoice | Out | customer; defaults, receivable account and currency copied; hold, frozen, credit limit checked | - | X-13, X-15 to X-20, D-06 | Observed | evidence/X-dn-si-group.json; evidence/D-06-hold-flags.json |
| Point of Sale | Out | POS page loads the customer list (no filters) | - | X-24 | Observed | evidence/X-pos.json |
| Payment Entry | Out | party = customer, from a Sales Invoice | - | X-22 | Observed | evidence/X-payment.json |
| Opportunity | Out | Opportunity of the converted lead moves to the customer | - | X-23 | Observed | evidence/L-list-actions-2.json |
| User role | Out | A portal user saved on the customer gets the Customer role | - | F-PU-04, F-PU-06, M-25 | Observed | evidence/F-PU-dup.json |
| Reports and ledgers | Out | View menu (Accounts Receivable, Accounting Ledger); GL Entries and Payment Ledger Entries are listed as linked documents on delete | - | L-01, L-08 | Observed | screenshots/L-form-menus-03-vieww.png; evidence/L-delete-2.json |

## 2. Process flows (L1)

### 2.1 Create by dialog

The user opens the Customer list, clicks "+ Add Customer" and fills the New Customer dialog. The browser blocks the save when a required field is empty, including the address fields that become required together. The server then checks the email, phone and name, names the record, and creates a contact and an address when their conditions are met. A successful save closes the dialog and leaves the user on the list.

```mermaid
flowchart TD
  A1["Open Customer list"] --> A2["Click Add Customer"]
  A2 --> A3["Dialog New Customer, list filter values added unseen"]
  A3 --> A4["User fills the dialog"]
  A4 --> A5{"Any of Line 1, City, Country filled?"}
  A5 -->|"Yes"| A6["The other two become required"]
  A5 -->|"No"| A7["Click Save"]
  A6 --> A7
  A7 --> A8{"Required field empty or only spaces?"}
  A8 -->|"Yes"| A9["Browser blocks, Missing Values Required, no request"]
  A8 -->|"No"| A10["Save request sent"]
  A10 --> A11{"Email, phone and names valid?"}
  A11 -->|"No"| A12["Server rejects with a message, nothing saved"]
  A11 -->|"Yes"| A13{"Customer name already used?"}
  A13 -->|"Yes"| A14["Record name gets suffix - 1, note shown"]
  A13 -->|"No"| A15["Record name is the customer name"]
  A14 --> A16["Contact and address created when conditions met"]
  A15 --> A16
  A16 --> A17["Dialog closes, saved notice, list stays open"]
```

Key: A1 = FL-01.1; A2 = FL-01.1; A3 = FL-01.2, F-DL-14; A4 = FL-01.3; A5 = FL-01.4, F-DL-51; A6 = F-DL-24, F-DL-25, F-DL-30; A7 = FL-01.5; A8 = FL-01.6, F-DL-40, F-DL-60; A9 = M-01, M-02, M-04, M-05; A10 = FL-01.7; A11 = F-DL-32, F-DL-33, F-DL-34, F-DL-38; A12 = M-06, M-07, M-08, M-10, M-11; A13 = D-01; A14 = F-DL-35, M-09; A15 = F-DL-15; A16 = FL-01.9, D-02, D-03; A17 = FL-01.10, M-03

### 2.2 Create by Edit Full Form

From the dialog the user clicks "Edit Full Form". The full form opens unsaved, with only Customer Name and Customer Type carried over. Contact and address values typed in the dialog are not shown. They are still sent under the dialog's own field names: contact values are dropped and a full address makes the server reject the save (M-12). The user fills the tabs and saves, the browser checks the required fields, and the server checks the table rows and values. After saving, the record shows extra tabs and actions.

```mermaid
flowchart TD
  B1["Open dialog from Customer list"] --> B2["Click Edit Full Form"]
  B2 --> B3["Full form New Customer, name and type carried over"]
  B3 --> B4["User fills tabs Details to More Info"]
  B4 --> B5["Click Save"]
  B5 --> B6{"Customer Name empty or only spaces?"}
  B6 -->|"Yes"| B7["Browser blocks, Missing Fields, no request"]
  B6 -->|"No"| B8{"Full address typed in the dialog before the switch?"}
  B8 -->|"Yes"| B9["Server rejects, Country mandatory to create address"]
  B8 -->|"No"| B10{"Other browser or server check fails?"}
  B10 -->|"Yes"| B11["Message shown, nothing saved"]
  B10 -->|"No"| B12["Saved, status Enabled, no contact created"]
  B12 --> B13["New tabs Address and Contact, Connections, menus"]
  B3 --> B14["Leave page without saving"]
  B14 --> B15["No customer created"]
```

Key: B1 = FL-02.1; B2 = FL-02.1; B3 = FL-02.2; B4 = FL-02.3; B5 = FL-02.3; B6 = F-DT-01, F-DT-22; B7 = FL-02.5, M-13; B8 = FL-02.4; B9 = M-12; B10 = F-AC-11, F-ST-05, F-SA-08, F-AC-17; B11 = M-16, M-17, M-19 to M-24, M-28 to M-32; B12 = FL-02.6, M-14; B13 = FL-02.7; B14 = FL-02.8; B15 = FL-02.8

### 2.3 Lifecycle after creation

Once saved, the customer is picked on sales documents, which copy its defaults. The server checks hold, frozen and credit limit status on those documents. Invoices are paid with a Payment Entry. On the customer itself the user can rename, delete, change the currency, or fetch the group's details. Delete and rename have server checks: a customer with submitted documents cannot be deleted, and a rename to a used name needs Merge.

```mermaid
flowchart TD
  C0["Lead"] -->|"Create Customer"| C1["Saved customer"]
  C1 --> C2["Picked on Quotation, Sales Order, Delivery Note, Sales Invoice"]
  C2 --> C3["Customer defaults copied"]
  C3 --> C4{"Customer on hold, frozen or over credit limit?"}
  C4 -->|"Yes"| C5["Save or submit rejected"]
  C4 -->|"No"| C6["Document saved and submitted"]
  C6 --> C7["Sales Order made into Sales Invoice"]
  C7 --> C8["Payment Entry, invoice Paid"]
  C1 --> C9["Rename"]
  C9 --> C10{"New name used by another customer?"}
  C10 -->|"Yes, no merge"| C11["Rejected, nothing changes"]
  C10 -->|"No"| C12["Renamed, contact link follows"]
  C1 --> C13["Delete"]
  C13 --> C14{"Submitted documents linked?"}
  C14 -->|"Yes"| C15["Rejected, customer kept"]
  C14 -->|"No"| C16["Customer deleted"]
  C1 --> C17["Get Customer Group Details"]
  C17 --> C18{"Group credit limit below outstanding?"}
  C18 -->|"Yes"| C19["Whole action rejected"]
  C1 --> C20["Billing currency changed after an invoice"]
  C20 --> C21["Saved without a check"]
```

Key: C0 = X-21; C1 = L-01, L-05; C2 = L-02; C3 = X-01 to X-15; C4 = L-03, D-05, D-06; C5 = M-33, M-34, M-35; C6 = D-05; C7 = L-04; C8 = X-22; C9 = L-10; C10 = L-11; C11 = M-37; C12 = L-10; C13 = L-08; C14 = L-08, L-09; C15 = M-36; C16 = L-09; C17 = L-06; C18 = L-06, F-AC-38; C19 = M-18; C20 = L-07; C21 = L-07

| Step | Actor | What happens | Rules | Evidence | Proof |
| --- | --- | --- | --- | --- | --- |
| L-01 | User | Saved customer form (RUN-02 X Copy): buttons View (Accounts Receivable, Accounting Ledger), Create (Quotation, Sales Order, Opportunity, Payment Entry, Pricing Rule, Bank Account), Actions (Get Customer Group Details), previous / next, "...", Save | - | Observed | screenshots/L-form-menus-03-vieww.png; screenshots/L-form-menus-06-createw.png; screenshots/L-form-menus-09-actionsw.png |
| L-02 | User | Uses the customer on Quotation, Sales Order, Delivery Note, Sales Invoice (customer defaults copied) | X-01 to X-15 | Observed | evidence/X-quotation-so.json; evidence/X-dn-si-group.json |
| L-03 | Server | Checks on documents: credit limit on submit; on hold and frozen on save; disabled customers not offered | D-05, D-06 | Observed | evidence/D-05-credit-over-2.json; evidence/D-06-hold-flags.json; evidence/D-06-disabled-frozen.json |
| L-04 | User | Sales Order made into a Sales Invoice with Create > Sales Invoice (customer and values carried by the mapping) | D-05 | Observed | evidence/D-05-bypass-si-2.json |
| L-05 | User | "..." menu of a saved customer: Toggle Sidebar, Email, Rename, Reload, Delete, Duplicate, New Customer, Jump to field, Show Links, Copy to Clipboard, Remind Me, Undo, Redo, Settings, Customize, Documentation | - | Observed | screenshots/L-group-currency-menu-21-dotsw.png |
| L-06 | User / Server | Actions > Get Customer Group Details on RUN-02 X Group (group RUN-02 Group with price list, terms and credit limit 5000): the server rejected the whole action with the M-18 text "Credit limit has to be atleast 11700.0" (two open Sales Orders, 1063.64 + 10636.36); nothing changed on the customer | F-AC-38, M-18 | Observed | evidence/L-group-currency-menu.json (steps gcg, rb_gcg) |
| L-07 | User / Server | default_currency of RUN-02 X Copy changed from MYR to USD after a submitted MYR Sales Invoice (ACC-SINV-2026-00009): saved, only "Saved"; no check on existing transactions at this step | X-05, X-20 | Observed | evidence/L-group-currency-menu.json (steps sv, rb_cur) |
| L-08 | User / Server | Delete on RUN-02 X Copy, which has a submitted Sales Invoice: the browser first lists the linked documents (GL Entries, Sales Invoice ACC-SINV-2026-00009, Payment Ledger Entry, ...) and the confirm asks to delete them together; the server rejected with M-36; the customer still exists | M-36 | Observed | evidence/L-delete-2.json (steps del, yes, rb) |
| L-09 | User / Server | Delete on RUN-02 A Country (no linked documents): deleted, the customer no longer exists | - | Observed | evidence/L-delete-2.json (steps del2, yes2, rb2) |
| L-10 | User / Server | "..." > Rename: dialog with New Name (required, filled with the current name) and "Merge with existing (This cannot be undone)". RUN-02 C Last renamed to "RUN-02 C Last Renamed": message "Document renamed from RUN-02 C Last to RUN-02 C Last Renamed"; record name and customer_name both changed; the contact keeps its name and links to the new customer name | D-01 | Observed | screenshots/L-rename-dialog-05-renw.png; evidence/L-rename-2.json (steps go, rb1, con) |
| L-11 | User / Server | Rename to an existing customer name (RUN-02 C First) without Merge: rejected with M-37, both customers unchanged | D-01, M-37 | Observed | evidence/L-rename-2.json (steps go2, rb2) |
| L-12 | User | Customer list: columns Customer Name, Status, Customer Type, Customer Group, Territory, Billing Currency, ID; with rows selected, Actions offers Copy to Clipboard, Edit, Export, Assign To, Clear Assignment, Apply Assignment Rule, Add Tags, Print, Delete | - | Observed | screenshots/L-list-actions-2-07-lead.png; screenshots/X-opp-list-07-sel.png |

## 3. Decision points (L2)

### D-01 How is the customer record named?

The record name is taken from the customer name (setting S-01); the server rejects or changes it in the cases below.

```mermaid
flowchart TD
  N0["Customer saved, Customer Naming By is Customer Name"] --> N1{"Name contains angle brackets?"}
  N1 -->|"Yes"| N2["Rejected, nothing saved"]
  N1 -->|"No"| N3{"Name longer than 140 characters?"}
  N3 -->|"Yes"| N4["Stored as the first 140 characters"]
  N3 -->|"No"| N5{"Name already used by another customer?"}
  N4 --> N5
  N5 -->|"Yes"| N6["Record name is name plus suffix - 1, note shown"]
  N5 -->|"No"| N7["Record name equals customer name"]
  N7 --> N8{"Customer Name changed later on the saved record?"}
  N8 -->|"Yes"| N9["Record name kept, no check for duplicates"]
  N7 --> N10{"Renamed with Rename?"}
  N10 -->|"New name free"| N11["Record name and customer name changed"]
  N10 -->|"New name used, no merge"| N12["Rejected"]
```

Key: N0 = S-01; N1 = F-DL-34; N2 = M-08; N3 = F-DL-36; N4 = F-DL-36; N5 = F-DL-35; N6 = M-09; N7 = F-DL-15; N8 = F-DT-23, F-DT-25; N9 = F-DT-25; N10 = L-10; N11 = L-10; N12 = L-11, M-37

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Name not used yet | Record name = customer name (naming_series CUST-.YYYY.- is sent but not used for the name) | F-DL-13, F-DL-15, S-01 | Observed | evidence/F-DL-filtered-list.json |
| Name already used | Record name = customer name + " - 1"; customer_name unchanged; note M-09 | F-DL-35, M-09 | Observed | evidence/F-DL-name-values.json |
| Name contains < or > | Rejected, M-08 | F-DL-34, M-08 | Observed | evidence/F-DL-name-values.json |
| Name over 140 characters | Stored as 140 characters | F-DL-36 | Observed | evidence/F-DL-name-values.json |
| Customer Name changed on a saved record (also to a used name) | Record name unchanged, no note | F-DT-23, F-DT-25 | Observed | evidence/F-DT-name-values.json |
| Rename to a free name | Record name and customer_name changed; contact link follows | L-10 | Observed | evidence/L-rename-2.json |
| Rename to a used name without Merge | Rejected, M-37 | L-11, M-37 | Observed | evidence/L-rename-2.json |

### D-02 Is a contact created?

The dialog creates a contact when at least one of the four contact fields is filled and the values pass the server checks; the full form never creates one.

```mermaid
flowchart TD
  K1{"Saved from the dialog?"}
  K1 -->|"No, full form after switch"| K2["No contact created, values dropped"]
  K1 -->|"Yes"| K3{"Any of First Name, Last Name, Email, Mobile filled?"}
  K3 -->|"No"| K4["No contact linked"]
  K3 -->|"Yes"| K5{"Email and Mobile valid?"}
  K5 -->|"No"| K6["Save rejected, no customer"]
  K5 -->|"Yes"| K7["Contact created and linked as primary"]
```

Key: K1 = FL-02.6; K2 = FL-02.6, F-DL-18; K3 = F-DL-15, F-DL-17; K4 = F-DL-15; K5 = F-DL-32, F-DL-33, F-DL-44; K6 = M-06, M-07, M-10, F-DL-37; K7 = F-DL-17, F-DL-19, F-DL-20, F-DL-21

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| None of First Name, Last Name, Email, Mobile filled | No contact linked | F-DL-15 | Observed | evidence/F-DL-filtered-list.json |
| Any one of them filled | Contact created and linked as primary | F-DL-17, F-DL-19, F-DL-20, F-DL-21 | Observed | evidence/F-DL-contact-singles.json |
| First and Last Name only spaces | Contact created | F-DL-39 | Observed | evidence/F-DL-special-spaces.json |
| Email or Mobile invalid | Save rejected, M-06 / M-07 / M-10 | F-DL-32, F-DL-33, F-DL-44 | Observed | evidence/F-DL-email-wrong.json; evidence/F-DL-mobile-wrong.json |
| Contact values typed, then Edit Full Form and Save | Customer saved, no contact, no warning | FL-02.6 | Observed | evidence/FL-02-switch-contact-save.json |

### D-03 Is an address created?

The dialog creates an address only when Address Line 1, City and Country are all filled; the browser blocks a partial set, and other address fields alone are dropped.

```mermaid
flowchart TD
  R1{"Saved from the dialog?"}
  R1 -->|"No, full form after switch with full address"| R2["Save rejected, Country mandatory"]
  R1 -->|"Yes"| R3{"Any of Line 1, City, Country filled?"}
  R3 -->|"No"| R4["Customer saved, no address, Line 2, State, ZIP not kept"]
  R3 -->|"Yes"| R5{"All three filled?"}
  R5 -->|"No"| R6["Browser blocks Save, missing fields listed"]
  R5 -->|"Yes"| R7["Address customer-Billing created and linked as primary"]
```

Key: R1 = FL-02.4; R2 = FL-02.4, M-12; R3 = F-DL-51; R4 = F-DL-26, F-DL-27, F-DL-49; R5 = F-DL-51; R6 = F-DL-24, F-DL-25, F-DL-30, F-DL-47, F-DL-48, F-DL-50; R7 = F-DL-28, F-DL-31, F-DL-53

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Line 1, City and Country all filled | Address `<customer>-Billing` created and linked as primary | F-DL-28, F-DL-31, F-DL-53 | Observed | evidence/F-DL-address-three.json |
| Some but not all of Line 1, City, Country filled | Save blocked by the browser | F-DL-24, F-DL-25, F-DL-30, F-DL-47, F-DL-48, F-DL-50, F-DL-51 | Observed | evidence/F-DL-address-pairs-1.json |
| Only Line 2, State and / or ZIP filled | Customer saved, no address linked, the values are not kept on the customer | F-DL-26, F-DL-27, F-DL-49 | Observed | evidence/F-DL-address-pairs-3.json |
| Country picked and then cleared | Customer saved without address | F-DL-52 | Observed | evidence/session-bundle.json (ev_511724e6b1827d932e8b34bf71391674a021d19f7e68a9e43489c9d0b874ded3) |
| Full address typed, then Edit Full Form and Save | Rejected with M-12 although Country was filled | FL-02.4, M-12 | Observed | evidence/FL-02-switch-save.json |

### D-04 Is a loyalty program assigned?

On save, the server fills loyalty_program only when exactly one auto opt-in program matches the customer's group.

```mermaid
flowchart TD
  Y1{"Loyalty program picked by hand?"}
  Y1 -->|"Yes"| Y2["Saved as picked, any program offered"]
  Y1 -->|"No"| Y3{"How many auto opt-in programs match the customer group?"}
  Y3 -->|"None"| Y4["loyalty_program stays empty"]
  Y3 -->|"One"| Y5["loyalty_program filled on save, tier empty"]
  Y3 -->|"Two"| Y6["Stays empty, message Multiple Loyalty Programs, customer saved"]
```

Key: Y1 = F-DT-32; Y2 = F-DT-32; Y3 = D-04; Y4 = F-DL-13; Y5 = D-04, F-DT-34; Y6 = M-27, F-DT-26

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Saved without a loyalty program; no auto opt-in program on the site | loyalty_program stays empty | F-DL-13, F-DT-02 | Observed | evidence/F-DT-valid.json |
| One auto opt-in program matches the customer's group (RUN-02 Group Loyalty One) | loyalty_program filled on save ("RUN-02 Loyalty Auto"); loyalty_program_tier empty | F-DT-34 | Observed | evidence/D-04-loyalty-auto.json (step rb_one) |
| Two auto opt-in programs match the group (RUN-02 Group Loyalty Two) | loyalty_program stays empty, message M-27, customer saved; shown again on every save | M-27, F-DT-26 | Observed | evidence/D-04-loyalty-auto.json (step rb_two) |
| Program picked by hand (not for the customer's group) | Saved as entered; the list offers all programs | F-DT-32 | Observed | evidence/F-DT-loyalty.json |

### D-05 Does the credit limit stop the document?

When a Sales Order or Sales Invoice is submitted, the server compares it with the customer's own credit limit, or the group's if the customer has none. The Sales Order bypass skips only the Sales Order check.

```mermaid
flowchart TD
  L1["Sales Order or Sales Invoice saved as draft"] --> L2["Submit"]
  L2 --> L3{"Customer has its own credit limit row?"}
  L3 -->|"Yes"| L4["Customer limit used"]
  L3 -->|"No"| L5["Customer group limit used"]
  L4 --> L6{"Sales Order with bypass at sales order checked?"}
  L5 --> L6
  L6 -->|"Yes"| L7["Submitted without the check"]
  L6 -->|"No, or a Sales Invoice"| L8{"Credit limit crossed?"}
  L8 -->|"Yes"| L9["Submit rejected, Credit Limit Crossed"]
  L8 -->|"No"| L10["Submitted"]
```

Key: L1 = D-05; L2 = D-05; L3 = D-05; L4 = D-05; L5 = D-05, X-18; L6 = F-AC-38, D-05; L7 = D-05; L8 = D-05; L9 = M-33; L10 = D-05

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer without own credit limit, group RUN-02 Group limit 5000; Sales Order total 10636.36 | Save allowed (draft SAL-ORD-2026-00003); Submit rejected with M-33 (the group limit is applied) | X-14, X-18, M-33 | Observed | evidence/D-05-credit-over-2.json (steps sv, yes, rb) |
| Same order changed to total 1063.64 (within 5000) | Saved and submitted; status To Deliver and Bill | X-18 | Observed | evidence/D-05-credit-within.json (steps sv, yes, rb) |
| Customer's own limit 2000 with "Bypass credit limit check at sales order"; new Sales Order 10636.36 | Submitted (SAL-ORD-2026-00004) | F-AC-38 | Observed | evidence/D-05-bypass-so.json (steps sv, yes, rb) |
| Same customer; Sales Invoice made from that order, 10636.36 | Saved as draft; Submit rejected with M-33 "(10636.0/2000.0)": the bypass does not apply to invoices, and the customer's own limit (2000) is used instead of the group's (5000) | F-AC-38, M-33 | Observed | evidence/D-05-bypass-si-2.json (steps sv, yes, rb) |
| Credit limit set below the open (submitted, unbilled) Sales Orders | Customer save rejected with M-18 | F-AC-38, M-18 | Observed | evidence/D-05-limit-outstanding.json |

### D-06 Does a transaction proceed?

Each customer status was tested on its own on a Sales Invoice: the server rejects hold and frozen customers on save, and disabled or company-restricted customers were not offered (the order in which these checks run was not tested).

```mermaid
flowchart TD
  T1["Sales Invoice, customer typed or picked"] --> T2{"Customer disabled?"}
  T2 -->|"Yes"| T3["Not offered, field stays empty"]
  T2 -->|"No"| T4{"Restricted to other companies than the document company?"}
  T4 -->|"Yes"| T5["Not offered, field stays empty"]
  T4 -->|"No"| T6{"Customer on hold?"}
  T6 -->|"Yes"| T7["Save rejected, customer is blocked"]
  T6 -->|"No"| T8{"Customer frozen?"}
  T8 -->|"Yes"| T9["Save rejected, customer is frozen"]
  T8 -->|"No"| T10["Saved and submitted, also without Sales Order or Delivery Note"]
```

Key: T1 = D-06; T2 = F-ST-04; T3 = D-06, X-17; T4 = F-ST-09; T5 = D-06, X-16; T6 = F-ST-03, F-ST-06; T7 = M-34; T8 = F-ST-04; T9 = M-35; T10 = F-ST-01, S-02, S-03

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer on hold (release date 31-12-2026); new Sales Invoice | Customer can be picked; Save rejected with M-34; no invoice stored | F-ST-03, F-ST-06, M-34 | Observed | evidence/D-06-hold-flags.json (steps sv, rb) |
| Customer disabled (RUN-02 A State) | Not offered (filter disabled 0); typed name: server check returned no record, the customer field stayed empty; Save sent no request. Server check for a disabled customer on a document not reached | F-ST-04 | Observed | evidence/D-06-disabled-frozen.json (steps cf, cb, sv) |
| Customer frozen (RUN-02 A Zip), user Administrator | Customer offered and details filled; Save rejected with M-35 | F-ST-04, M-35 | Observed | evidence/D-06-disabled-frozen.json (step sv2) |
| so_required ("Allow sales invoice creation without sales order") checked; Sales Invoice without Sales Order | Saved and submitted (ACC-SINV-2026-00008) | F-ST-01 | Observed | evidence/D-06-so-required.json |
| so_required and dn_required unchecked; Sales Invoice for a stock item without Sales Order or Delivery Note | Saved and submitted (ACC-SINV-2026-00009): with the current settings the invoice proceeds whether the boxes are checked or not | F-DT-21, S-02, S-03 | Observed | evidence/D-06-no-so-restrict.json (steps sv, yes, rb) |
| restrict_to_companies, allowed RUN-02 COMPANY only; Sales Invoice of RUN-02 COMPANY | Customer found, party details filled | F-ST-09 | Observed | evidence/D-08-cat-b-restrict.json (steps 25-31) |
| restrict_to_companies, allowed RUN-02 COMPANY only; Sales Invoice of OUR TEST COMPANY | Customer not offered; typed name: server check returned no record; customer field stays empty | F-ST-09, X-16 | Observed | evidence/D-06-no-so-restrict.json (steps c2f, c2b) |

### D-07 Which defaults are copied to a document?

When the customer is picked, its own values are copied. For price list and payment terms the group's values are used when the customer has none, and the company's receivable account is used when the customer has no accounts row.

```mermaid
flowchart TD
  P1["Customer picked on a document"] --> P2{"Customer has its own value?"}
  P2 -->|"Yes"| P3["Customer value copied"]
  P2 -->|"No"| P4{"Customer group has a price list or payment terms?"}
  P4 -->|"Yes"| P5["Group value used"]
  P4 -->|"No"| P6["Document default kept"]
  P1 --> P7{"Customer has an accounts row for the company?"}
  P7 -->|"Yes"| P8["Its receivable account used as debit to"]
  P7 -->|"No"| P9["Company default receivable account used"]
```

Key: P1 = D-07; P2 = D-07; P3 = X-01 to X-13; P4 = X-14; P5 = X-14, F-DT-35; P6 = D-08; P7 = X-19; P8 = X-19; P9 = X-13, S-15

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer has its own values | Customer values copied (group, territory, price list, payment terms, tax category, partner and commission on the Sales Order) | X-01 to X-13 | Observed | evidence/X-quotation-so.json; evidence/X-dn-si-group.json |
| Customer has no price list / payment terms, its group has them | Group values used (price list RUN-02 Selling, terms RUN-02 Terms 50-50) | X-14, F-DT-35 | Observed | evidence/X-dn-si-group.json |
| Customer has no accounts row (Sales Invoice) | Company default receivable account (Debtors - OTC) | X-13, S-15 | Observed | evidence/X-dn-si-group.json |
| Customer has an accounts row and billing currency USD | debit_to = the customer's account, invoice in USD | X-19 | Observed | evidence/X-debit-currency.json |

### D-08 Which tax template is applied?

The company default template is used until a customer is picked. A customer with a tax category that has a tax rule replaces it with that rule's template, and a customer without a tax category keeps the default.

```mermaid
flowchart TD
  Q1["New Quotation, Sales Order, Delivery Note or Sales Invoice"] --> Q2["Company default template"]
  Q2 --> Q3{"Customer picked has a tax category with a tax rule?"}
  Q3 -->|"Yes"| Q4["Template of that tax rule applied with its tax rows"]
  Q3 -->|"No tax category"| Q5["Company default template stays"]
```

Key: Q1 = D-08; Q2 = D-08; Q3 = X-07, F-TX-06; Q4 = X-07, X-12, X-13; Q5 = X-14

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| No customer picked yet (new Quotation / Sales Order) | Company default template "Test Inclusive 10 + 20 - OTC" | - | Observed | evidence/X-quotation-so.json (get_default_taxes_and_charges) |
| Customer with tax category RUN-02 Tax Category (tax rule to RUN-02 Tax A 8 - OTC) | Template replaced by "RUN-02 Tax A 8 - OTC" and its rows loaded (Quotation, Sales Order, Delivery Note, Sales Invoice) | X-07, X-12, X-13 | Observed | evidence/X-quotation-so-bodies/request-135-method_erpnext_accounts_party_get_party_details.json; evidence/X-dn-si-group.json |
| Customer with tax category RUN-02 Tax Category B (rule to RUN-02 Tax B 3 - OTC) | Sales Order template "RUN-02 Tax B 3 - OTC" with its 3 % row | X-07 | Observed | evidence/D-08-cat-b-restrict.json (steps 18-19) |
| Customer without tax category | Template stays the company default | X-14 | Observed | evidence/X-dn-si-group.json (steps 16-23) |

## 4. Field rules

### 4.1 Dialog (DL)

The New Customer dialog has Customer Name and Customer Type, which are always required, plus an optional Primary Contact section (First Name, Email Id, Last Name, Mobile Number) and an optional Primary Address section (Address Line 1, City, Address Line 2, State/Province, ZIP Code, Country). Every input is cut to 140 characters. Email and phone formats and `<` `>` in names are checked by the server, not the browser. Filling any one of Address Line 1, City and Country makes the other two required. The dialog also sends hidden defaults, including values from an active list filter. Internal names: customer_name, customer_type, map_to_first_name, map_to_last_name, email_address, mobile_number, address_line1, address_line2, pincode, city, state, country_address (`evidence/dialog-save-empty-05-w3-dom.json`).

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-DL-01 | customer_name | Customer Name | Text, maxlength 140 | Always | - | Empty: Save blocked, M-01, no request sent | Not reached for empty | Always shown (red star) | Customer name and record name (D-01) | Observed | evidence/dialog-save-empty.json; screenshots/dialog-save-empty-05-w3.png |
| F-DL-02 | customer_type | Customer Type | List: Company, Individual, Partnership | Always | Company | - | - | Always shown (red star) | Individual ("RUN-02 Indiv Jane Doe") and Partnership ("RUN-02 Partners") each saved with email only; contact `<name>-<name>` created for both | Observed | evidence/F-DL-contact-pairs-2-types.json |
| F-DL-13 | naming_series, customer_type, language, is_internal_customer, disabled, is_frozen, on_hold (sent, not shown) | - | - | - | naming_series "CUST-.YYYY.-"; customer_type Company; language en; is_internal_customer 0; disabled 0; is_frozen 0; on_hold 0 or 1 (see F-DL-14) | - | Server left customer_group, territory, default_currency, default_price_list, payment_terms, loyalty_program empty | Not shown in the dialog | Sent with every dialog save | Observed | evidence/F-DL-filtered-list.json |
| F-DL-14 | on_hold (sent, not shown) | - | - | No | 1 when the Customer list has an active filter on_hold = 1 | - | - | Not shown in the dialog | Customer "RUN-02 Filtered List" saved with on_hold 1 (blocked). Other filters not tested | Observed | evidence/F-DL-filtered-list.json |
| F-DL-15 | customer_name (only field filled, Company type) | Customer Name | - | Always | - | - | Accepted | - | Record name = entered name; no contact or address field sent | Observed | evidence/F-DL-filtered-list.json |
| F-DL-16 | map_to_first_name, map_to_last_name, email_address, mobile_number (all four) | First Name, Last Name, Email Id, Mobile Number | - | No | - | - | Accepted | Section Primary Contact Details | Contact "RUN-02 First RUN-02 Last-RUN-02 Contact All" returned as customer_primary_contact; first_name, last_name, email_id, mobile_no as entered; no address. Opened from an unfiltered list: on_hold 0 | Observed | evidence/F-DL-contact-all.json |
| F-DL-17 | Each contact field alone | First Name / Last Name / Email Id / Mobile Number | - | No | - | - | Accepted | Section Primary Contact Details | Each alone created a contact: "RUN-02 OnlyFirst-RUN-02 C First", "RUN-02 OnlyLast-RUN-02 C Last", "RUN-02 C Email-RUN-02 C Email", "RUN-02 C Mobile-RUN-02 C Mobile" (customer name used when no person name is given) | Observed | evidence/F-DL-contact-singles.json |
| F-DL-18 | map_to_first_name, map_to_last_name, email_address, mobile_number | - | - | - | - | Copied in the request to first_name, last_name, email_id, mobile_no (both names sent) | - | - | Values go to the customer and its contact | Observed | evidence/F-DL-contact-all.json |
| F-DL-19 | Contact pairs (Company type) | - | - | No | - | - | Accepted | - | First+Last -> "RUN-02 A B-RUN-02 C FL"; First+Email -> "RUN-02 A-RUN-02 C FE"; First+Mobile -> "RUN-02 A-RUN-02 C FM"; Last+Email -> "RUN-02 B-RUN-02 C LE". Contact name = person name(s) + "-" + customer name. Mobile "0122222222" without country code accepted | Observed | evidence/F-DL-contact-pairs-1.json |
| F-DL-20 | Contact pairs, continued | - | - | No | - | - | Accepted | - | Last+Mobile -> "RUN-02 B-RUN-02 C LM"; Email+Mobile -> "RUN-02 C EM-RUN-02 C EM" | Observed | evidence/F-DL-contact-pairs-2-types.json |
| F-DL-21 | Contact created by the dialog (13 records read) | - | - | - | is_primary_contact 1; is_billing_contact 0; status Passive | - | - | - | email and mobile as entered; user and phone empty; company_name = customer name for Company and Partnership; for Individual company_name is empty and the customer name is split into first_name "RUN-02" and last_name "Doe"; Company type without person name: first_name and last_name empty | Observed | evidence/session-bundle.json (ev_f8f39b5e12b2f20b14a51a92f938eab949d3b2aa56b7ff029a854e9c57f78af2) |
| F-DL-22 | address_line1, city, country_address | Address Line 1, City, Country | - | Conditional: see F-DL-51 | - | After Line 1 and City were entered and left (Tab, about 1 s): Line 1, City and Country show a red star | - | Section Primary Address Details | - | Observed | evidence/F-DL-address-tabbed.json; screenshots/F-DL-address-tabbed-12-c1w.png |
| F-DL-23 | address_line1, city (timing) | Address Line 1, City | - | - | - | Fields filled back to back without Tab or wait: Line 1 and City were empty at Save (M-02) while Line 2, ZIP, State, Country kept their values; only Line 1 or only City and Save 0.4 s later: customer saved without the value. With Tab and a wait the values stayed | - | - | Cause not separated (see Unknowns 7) | Observed | evidence/F-DL-address-all.json; screenshots/F-DL-address-all-16-a15.png; evidence/F-DL-address-line1-city.json |
| F-DL-24 | address_line1 alone | Address Line 1 | - | Conditional | - | City and Country become required; Save blocked, M-04, no request | - | - | - | Observed | evidence/F-DL-address-singles-1.json; screenshots/F-DL-address-singles-1-11-shotLine1.png |
| F-DL-25 | city alone | City | - | Conditional | - | Address Line 1 and Country become required; Save blocked, M-05, no request | - | - | - | Observed | evidence/F-DL-address-singles-1.json; screenshots/F-DL-address-singles-1-23-shotCity.png |
| F-DL-26 | address_line2 alone | Address Line 2 | - | No | - | No field becomes required | Accepted | - | Request carries address_line2; customer saved, no address linked, value not stored on the customer | Observed | evidence/F-DL-address-singles-1.json |
| F-DL-27 | state alone; pincode alone | State/Province; ZIP Code | - | No | - | No block | Accepted | - | "RUN-02 A State" and "RUN-02 A Zip" saved; no address linked | Observed | evidence/F-DL-address-singles-3.json |
| F-DL-28 | address_line1 + city + country_address | Address Line 1, City, Country | - | Conditional | - | - | Accepted | - | Address "RUN-02 A Three-Billing" linked as customer_primary_address; primary_address holds the three values; no contact. Dialog sends country_address also as country | Observed | evidence/F-DL-address-three.json |
| F-DL-29 | country_address | Country | Link (Country) | Conditional | - | Picking "Malaysia" triggers a server check (validate_link_and_fetch) that returned the record | Record found | - | - | Observed | evidence/F-DL-address-three.json |
| F-DL-30 | country_address alone | Country | - | Conditional | - | Address Line 1 and City become required; Save blocked (M-02 text), no request | - | - | - | Observed | evidence/F-DL-address-full-contact.json; screenshots/F-DL-address-full-contact-46-d6.png |
| F-DL-31 | All six address fields + First Name + Email | - | - | - | - | - | Accepted | - | Address "RUN-02 A Full-Billing" and contact "RUN-02 Full-RUN-02 A Full" linked; primary_address shows line1, line2, city, state, ZIP, country in that order | Observed | evidence/F-DL-address-full-contact.json |
| F-DL-32 | email_address | Email Id | - | No | - | None: request sent | "not-an-email" rejected, M-06 (HTTP 417) | - | - | Observed | evidence/F-DL-email-wrong.json |
| F-DL-33 | mobile_number | Mobile Number | - | No | - | None: request sent | "abc-phone" rejected, M-07 (HTTP 417) | - | - | Observed | evidence/F-DL-mobile-wrong.json |
| F-DL-34 | customer_name | Customer Name | - | Always | - | - | With < and > (and & " ' % / \ # ; non-Latin letters): rejected, M-08 (HTTP 409); characters without < > not separated in this save | - | - | Observed | evidence/F-DL-name-values.json |
| F-DL-35 | customer_name | Customer Name | - | Always | - | - | Name already used ("RUN-02 C First"): saved as record "RUN-02 C First - 1", customer_name unchanged, note M-09 | - | D-01 | Observed | evidence/F-DL-name-values.json |
| F-DL-36 | customer_name | Customer Name | 140 | Always | - | - | - | - | 169 characters entered: stored name and customer_name end after 140 characters, no message; browser or server cut not seen | Observed | evidence/F-DL-name-values.json |
| F-DL-37 | email_address, mobile_number | Email Id, Mobile Number | - | No | - | - | After the rejected saves (M-06, M-07) no customer "RUN-02 Bad..." exists | - | Nothing saved on rejection | Observed | evidence/F-DL-name-values.json (step chk) |
| F-DL-38 | map_to_first_name | First Name | - | No | - | - | With < and > (customer name without): rejected with the M-08 text (HTTP 409) | - | - | Observed | evidence/F-DL-special-spaces.json |
| F-DL-39 | map_to_first_name, map_to_last_name | First Name, Last Name | - | No | - | - | Three spaces each: accepted | - | Spaces stored on the customer (first_name, last_name); contact "RUN-02 Sp Contact-RUN-02 Sp Contact" linked | Observed | evidence/F-DL-special-spaces.json |
| F-DL-40 | customer_name | Customer Name | - | Always | - | Five spaces treated as empty (M-01 text), no request | Not reached from the dialog | - | - | Observed | evidence/F-DL-special-spaces.json; screenshots/F-DL-special-spaces-35-c6.png |
| F-DL-41 | customer_name, map_to_first_name, map_to_last_name | Customer Name, First Name, Last Name | - | - | - | - | With & " ' and non-Latin letters (name also % / \ # ;), no < >: accepted unchanged | - | Record name equals the entered name; contact linked | Observed | evidence/F-DL-contact-values-2.json |
| F-DL-42 | email_address, mobile_number | Email Id, Mobile Number | - | No | - | - | Values already on another contact: accepted, no message | - | Own contact "RUN-02 Dup Contact-RUN-02 Dup Contact" linked | Observed | evidence/F-DL-contact-values-2.json |
| F-DL-43 | email_address | Email Id | - | No | - | - | Two emails separated by a comma: accepted | - | Customer email_id holds both as one text (contact: F-DL-55) | Observed | evidence/F-DL-contact-values-2.json |
| F-DL-44 | mobile_number | Mobile Number | - | No | - | None: request sent | Two numbers separated by a comma: rejected, M-10 (HTTP 417) | - | - | Observed | evidence/F-DL-type-change-long.json |
| F-DL-45 | map_to_first_name | First Name | maxlength 140 | No | - | 154 characters cut to 140 before sending | HTTP 500, M-11 (Data too long for column 'name'); cause likely the contact name length, not separated | - | Nothing saved | Observed | evidence/F-DL-type-change-long.json |
| F-DL-46 | customer_type changed after First Name and Mobile filled | Customer Type | - | Always | - | Request kept both values and carried Individual | That save was rejected for the phone value (M-10) | - | Saved result not reached here; see F-DL-61 | Observed | evidence/F-DL-type-change-long.json |
| F-DL-47 | Address pairs | - | - | Conditional | - | Line 1 + City: missing Country only; Line 1 + Line 2: City, Country; City + Country: Address Line 1 only; no request | - | - | - | Observed | evidence/F-DL-address-pairs-1.json; screenshots/F-DL-address-pairs-1-48-assert_CityCountry_missing_Line1_only.png |
| F-DL-48 | Address pairs | - | - | Conditional | - | Line 1 + Country: City only; Line 1 + State: City, Country; Line 1 + ZIP: City, Country; Line 2 + City: Address Line 1, Country; no request | - | - | - | Observed | evidence/F-DL-address-pairs-2.json; screenshots/F-DL-address-pairs-2-65-assert_L2City_missing_Country.png |
| F-DL-49 | Address pairs without Line 1, City, Country | - | - | No | - | No block | Accepted | - | Line 2 + State, Line 2 + ZIP, State + ZIP each saved; customer_primary_address and customer_primary_contact empty | Observed | evidence/F-DL-address-pairs-3.json (step chk) |
| F-DL-50 | Address pairs | - | - | Conditional | - | City + State and City + ZIP: missing Address Line 1, Country; no request | - | - | - | Observed | evidence/F-DL-address-pairs-3.json; screenshots/F-DL-address-pairs-3-71-assert_CityZip_missing_Country.png |
| F-DL-51 | address_line1, city, country_address | Address Line 1, City, Country | - | Conditional: required when any of the three is filled | - | Line 2 + Country, State + Country, ZIP + Country: missing Address Line 1, City. In every combination tested, any of Line 1, City, Country made the other two required; Line 2, State, ZIP never did | - | - | - | Observed | evidence/F-DL-address-pairs-4.json |
| F-DL-52 | country_address | Country | Link | Conditional | - | Picked and then cleared | Accepted | - | "RUN-02 Country Cleared" saved; no address | Observed | evidence/session-bundle.json (ev_511724e6b1827d932e8b34bf71391674a021d19f7e68a9e43489c9d0b874ded3) |
| F-DL-53 | Address created by the dialog (2 read) | - | - | - | address_type Billing; is_primary_address 1; is_shipping_address 1; disabled 0; is_your_company_address 0 | - | - | - | address_title = customer name; line1, line2, city, state, pincode, country as entered; county, email_id, phone, fax, tax_category empty (the email entered is not on the address) | Observed | evidence/session-bundle.json (ev_511724e6b1827d932e8b34bf71391674a021d19f7e68a9e43489c9d0b874ded3) |
| F-DL-54 | Address fields with tags and & " ' and non-Latin letters | - | - | - | - | Sent as typed | Accepted | - | On the address, & is stored as &amp;amp; (shown "&amp;") in Line 1, Line 2, City, State, and open tags are closed; ZIP stored unchanged; customer primary_address contains the tags | Observed | evidence/F-DL-address-special.json (steps sv, adr) |
| F-DL-55 | Contact of "RUN-02 Two Emails" | - | - | - | - | - | - | - | email_id and the single Contact Email row (is_primary 1) both hold the two emails as one value; links row Customer; status Passive; phone_nos empty | Observed | evidence/F-DL-address-special.json (step ct2) |
| F-DL-56 | address_line1, city | Address Line 1, City | maxlength 140 | Conditional | - | Over 140 characters cut to 140 before sending, no message | Not reached for longer values | - | Address stored with 140 characters | Observed | evidence/F-DL-address-long-badcountry.json (steps sv, adr) |
| F-DL-57 | All six address fields | - | - | - | - | - | Values identical to another customer's address: accepted, no message | - | Own address "RUN-02 Addr Used-Billing" | Observed | evidence/F-DL-address-used-spaces.json (steps sv, adr) |
| F-DL-58 | address_line2, state, pincode | Address Line 2, State/Province, ZIP Code | - | No | - | - | Three spaces each (complete address): accepted | - | Spaces stored on the address | Observed | evidence/F-DL-address-used-spaces.json (steps bsv, adr) |
| F-DL-59 | address_line2, state, pincode | Address Line 2, State/Province, ZIP Code | maxlength 140 | No | - | Over 140 cut to 140 before sending, no message | Not reached for longer values | - | Stored with 140 characters | Observed | evidence/F-DL-address-long2-spaces2.json (steps sv, adr) |
| F-DL-60 | address_line1, city | Address Line 1, City | - | Conditional | - | Three spaces each with Country: treated as empty, Save blocked (M-02 text), fields shown empty | Not reached from the dialog | - | - | Observed | evidence/F-DL-address-long2-spaces2.json; screenshots/F-DL-address-long2-spaces2-49-n9.png |
| F-DL-61 | customer_type changed to Individual after First Name filled | Customer Type | - | Always | - | - | Accepted | - | "RUN-02 Type Change" saved as Individual, first_name kept; contact "RUN-02 Tc Type Change-RUN-02 Type Change": the entered First Name kept and the remaining words of the customer name added | Observed | evidence/F-DL-type-last-values.json (steps sv, rb) |
| F-DL-62 | map_to_last_name | Last Name | - | No | - | - | With < >: rejected with the M-08 text (HTTP 409); no customer created | - | - | Observed | evidence/F-DL-type-last-values.json (steps c5, rb) |
| F-DL-63 | map_to_last_name | Last Name | maxlength 140 | No | - | Value cut before sending | HTTP 500, M-11; no customer created | - | - | Observed | evidence/F-DL-type-last-values.json (steps d5, rb) |
| F-DL-64 | country_address (Country record type) | Country | - | - | - | - | - | - | Country has only country_name, code, date_format, time_format, time_zones: no disabled field | Observed | evidence/F-DL-type-last-values.json (step ctf) |
| F-DL-65 | Dialog close (x) | - | - | - | - | Closed after a name was entered and opened again: dialog empty (Customer Type Company); no message in the final state | - | - | - | Observed | evidence/F-DL-close-reopen.json; screenshots/F-DL-close-reopen-10-shotReopen.png |
| F-DL-66 | country_address | Country | Link | Conditional | - | "Nowhereland": list offers only "Create a new Country" and "Advanced Search"; server check on leaving returned no record | Request had no country | - | "RUN-02 Bad Country" saved without address | Observed | evidence/F-DL-country-unknown.json; screenshots/F-DL-address-long-badcountry-34-n7w.png |
| F-DL-67 | customer_type | Customer Type | List, 3 options, no empty option | Always | Company | Cannot be emptied | Not reached for empty | - | - | Observed | evidence/dialog-save-empty-05-w3-dom.json; evidence/F-DL-type-empty.json |
| F-DL-68 | All 12 dialog inputs | - | maxlength 140 | - | - | Over-long values cut to 140 before sending (F-DL-45, F-DL-56, F-DL-59); for Customer Name the request was not compared | Not reached for longer values | - | - | Observed | evidence/dialog-save-empty-05-w3-dom.json |

### 4.2 Details (DT)

The Details tab holds the name, type, alias, gender, group, territory and the default currency, bank account, price list, payment terms and loyalty program. Only Customer Name is required. Each link field offers only valid records, for example leaf groups, enabled currencies and selling price lists. A typed value that does not exist is emptied by the browser after the server finds no record, so the customer saves with the field empty. Alias must be unique. Customer Name and Alias are cut to 140 characters without a message. Layout of a new record (`screenshots/FL-02-switch-14-fullw.png`): Customer Name, Customer Type, Alias; Customer Group, Territory; section Defaults: Billing Currency, Company Bank Account, Price List, Payment Terms Template; collapsed section Loyalty Points. naming_series is hidden and not required on this site, and the Customer has no custom fields (`evidence/link-targets.json`).

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-DT-01 | customer_name | Customer Name | Text | Always | - | Empty: Save blocked, M-13, no request | Not reached | Always | - | Observed | evidence/FL-02-empty-save.json; screenshots/FL-02-empty-save-07-svw.png |
| F-DT-02 | customer_name, alias, customer_group, territory, default_currency, default_price_list | Customer Name, Alias, Customer Group, Territory, Billing Currency, Price List | - | - | - | - | Accepted | - | "RUN-02 Details OK" (Commercial, Malaysia, MYR, Standard Selling, alias "RUN-02 ALIAS"): all six stored as entered; no contact or address | Observed | evidence/F-DT-valid.json |
| F-DT-03 | customer_group | Customer Group | Link | No | - | List: only groups with is_group 0 (Commercial, Government, Individual, Non Profit) | - | - | - | Observed | evidence/F-DT-valid.json |
| F-DT-04 | territory | Territory | Link | No | - | List: only territories with is_group 0 (Malaysia, Rest Of The World) | - | - | - | Observed | evidence/F-DT-valid.json |
| F-DT-05 | default_currency | Billing Currency | Link | No | - | List: the ten enabled currencies (AED, AUD, CHF, CNY, EUR, GBP, INR, JPY, MYR, USD) | - | - | - | Observed | evidence/F-DT-valid.json; evidence/link-targets.json |
| F-DT-06 | default_price_list | Price List | Link | No | - | List: only price lists with selling 1 | - | - | - | Observed | evidence/F-DT-valid.json |
| F-DT-07 | default_bank_account | Company Bank Account | Link | No | - | List: only company bank accounts (is_company_account 1); none on the site at that time | - | - | - | Observed | evidence/F-DT-valid.json; evidence/link-targets.json |
| F-DT-08 | payment_terms | Payment Terms Template | Link | No | - | List empty: the site had no Payment Terms Template at that time | - | - | - | Observed | evidence/F-DT-valid.json; evidence/link-targets.json |
| F-DT-09 | customer_group, territory, default_currency, default_price_list, default_bank_account, payment_terms | - | Link | No | - | Values not in the list ("All Customer Groups", "Nowhere Territory", "ZWL", "Standard Buying", "No Such Bank", "No Such Terms"): server check returned no record, the browser emptied each field, notice M-15 | Not reached | - | - | Observed | evidence/F-DT-bad-links.json; screenshots/F-DT-bad-links-25-m2w.png |
| F-DT-10 | alias | Alias | Text | No | - | - | Value already used on another customer: rejected, M-16 (HTTP 417) | - | Alias read back empty | Observed | evidence/F-tabs-invalid-1.json (steps e1s, rb_alias) |
| F-DT-11 | alias | Alias | Text | No | - | - | - | - | Three spaces: saved, read back empty (null); browser or server not separated | Observed | evidence/F-DT-alias-type.json (step rb_alias_spaces) |
| F-DT-12 | alias | Alias | Text | No | - | - | Bold tag, & " ' and non-Latin letters: accepted | - | & stored as &amp;amp; (shown "&amp;"), open tag closed | Observed | evidence/F-DT-alias-type.json (step rb_alias_special) |
| F-DT-13 | alias | Alias | Text, 140 | No | - | - | Over 140 characters: saved with the first 140, no message (request not captured) | - | - | Observed | evidence/F-DT-alias-type.json (step rb_alias_long) |
| F-DT-14 | gender | Gender | Link | No | - | - | - | Hidden for Company; shown for Individual | "Other" saved; after changing the type to Partnership, gender stays stored as "Other" | Observed | evidence/F-DT-alias-type.json (steps assert_gender_hidden, assert_gender_shown, rb_gender, rb_type_back) |
| F-DT-15 | payment_terms | Payment Terms Template | Link | No | - | - | Accepted | - | "RUN-02 Terms Net 30" saved as entered | Observed | evidence/F-DT-terms-bank.json (step rb_bank_disabled) |
| F-DT-16 | default_bank_account | Company Bank Account | Link | No | - | List shows only the enabled company account; "RUN-02 Not Company Acct" and "RUN-02 Company Acct Disabled": server check returned no record, field emptied | - | - | "RUN-02 Company Acct - RUN-02 Bank" saved as entered | Observed | evidence/F-DT-terms-bank.json (steps rb_bank_disabled, rb_bank_valid) |
| F-DT-17 | default_price_list | Price List | Link | No | - | "RUN-02 Selling Disabled": not in the list, server check returned no record, emptied | - | - | Saved empty | Observed | evidence/F-DT-terms-bank.json (step rb_bank_valid) |
| F-DT-18 | default_bank_account, payment_terms | Company Bank Account, Payment Terms Template | Link | No | - | - | - | - | Picked and then cleared: saved empty | Observed | evidence/F-tabs-cleared.json (step rb_clear) |
| F-DT-19 | customer_group, default_price_list | Customer Group, Price List | Link | No | - | "No Such Group" / "No Such List": list empty, server check returned no record, emptied | - | - | Saved empty | Observed | evidence/F-tabs-nonexistent.json (step rb_bad) |
| F-DT-20 | territory | Territory | Link | No | - | "All Territories" (group record) typed and left with Tab: the list offered Malaysia and Rest Of The World and the field took the first one | - | - | "Malaysia" saved although it was not typed | Observed | evidence/F-tabs-nonexistent.json (steps t1, t1t, rb_bad) |
| F-DT-21 | Whole record (read back) | - | - | - | Dialog customer: is_internal_customer, restrict_to_companies, so_required, dn_required, disabled, is_frozen, on_hold 0; default_commission_rate 0; language en; tables without rows | - | - | - | "RUN-02 C Mobile": tax_id, customer_group, territory, default_currency, default_price_list, customer_details, website empty; accounts, credit_limits, companies, allowed_companies, sales_team, portal_users, supplier_numbers without rows. "RUN-02 Details OK" (full form): accounts, companies, allowed_companies, sales_team, supplier_numbers without rows; restrict_to_companies, so_required, dn_required 0 | Observed | evidence/session-bundle.json (ev_647ac2e636dcf269f18b70281c8f1b0c382e1c84bc2c8ef0fce44f85594f4c10) |
| F-DT-22 | customer_name | Customer Name | Text | Always | - | Five spaces on a saved record: Save blocked (M-13 text), no request | Not reached | - | Stored value unchanged | Observed | evidence/F-DT-name-spaces.json; screenshots/F-DT-name-spaces-07-rb_spaces.png |
| F-DT-23 | customer_name | Customer Name | Text, 140 | Always | - | - | Over 140 on a saved record: saved with the first 140, no message (request not captured) | - | Record name stays "RUN-02 C FM" | Observed | evidence/F-DT-name-values.json (steps n1s, rb_long) |
| F-DT-24 | customer_name | Customer Name | Text | Always | - | - | Bold tag, & " ' and non-Latin letters on a saved record: accepted (& stored as `&amp;`, closing tag added). On creation < > was rejected (F-DL-34); reason not tested | - | Record name unchanged | Observed | evidence/F-DT-name-values.json (steps n2s, rb_special) |
| F-DT-25 | customer_name | Customer Name | Text | Always | - | - | Changed to a name used by two other records: accepted, no note | - | Record name unchanged ("RUN-02 C FM"); compare F-DL-35 | Observed | evidence/F-DT-name-values.json (steps n3s, rb_dup) |
| F-DT-26 | loyalty_program (two matching auto programs) | - | - | - | - | - | M-27 shown again on each of three saves | - | - | Observed | evidence/F-DT-name-values.json |
| F-DT-27 | customer_group, default_currency, default_price_list | Customer Group, Billing Currency, Price List | Link | No | - | - | - | - | Cleared on a saved record: saved empty | Observed | evidence/F-DT-cleared.json (step rb_clr) |
| F-DT-28 | territory | Territory | Link | No | - | "All Territories" typed and left by clicking another field: server check (filter is_group 0) returned no record, the field was emptied | - | - | Old value Malaysia replaced by empty and saved empty; compare F-DT-20 | Observed | evidence/F-DT-cleared.json (steps c2b, rb_clr) |
| F-DT-29 | gender | Gender | Link | No | - | "No Such Gender": list empty, server check returned no record | - | Shown for Individual | "Female" saved; cleared: saved empty (not required for Individual) | Observed | evidence/F-DT-gender.json (steps g1b, rb_set, rb_clr) |
| F-DT-30 | territory | Territory | Link | No | - | - | - | - | "Malaysia" cleared: saved empty | Observed | evidence/F-DT-loyalty.json (step rb_loy) |
| F-DT-31 | default_currency | Billing Currency | Link | No | - | "AFN" (disabled currency): not in the list, server check returned no record, emptied. ZWL (F-DT-09) is also a disabled currency | - | - | Saved empty (null) | Observed | evidence/F-DT-loyalty.json (steps c3b, rb_loy, afn) |
| F-DT-32 | loyalty_program | - (section Loyalty Points) | Link | No | - | "No Such Loyalty": list empty, server check returned no record; the list offers all programs, also those for other groups | - | Section Loyalty Points | "RUN-02 Loyalty" saved, tier empty; cleared: saved empty | Observed | evidence/F-DT-loyalty.json (steps l1b, rb_loy, rb_loyclr) |
| F-DT-33 | customer_type | Customer Type | List: Company, Individual, Partnership; no empty option | Always | - | Cannot be emptied | Not reached for empty | - | - | Observed | evidence/F-DT-gender-27-rb_clr-dom.json |
| F-DT-34 | loyalty_program_tier | - | Read-only | No | - | No input | - | Never editable | Tier empty on a customer with RUN-02 Loyalty Auto; loyalty_program itself is editable | Observed | evidence/session-bundle-2.json (ev_1b8d1f4b09adb6600f476c9bdadb22a66e4e55276fa076d787b31be8bd7d74e6, steps lp_editable, ro_tier) |
| F-DT-35 | customer_group | Customer Group | Link | No | - | - | Accepted | - | "RUN-02 Group" (with price list, payment terms, credit limit) picked: the group values are not copied into the customer (its price list, payment terms, currency, territory stay empty); used on documents instead (X-14) | Observed | evidence/X-customers.json (steps sv3, rb) |

### 4.3 Accounting (AC)

The Accounting tab has three tables and the internal customer settings. Default Accounts holds one row per company with a receivable and an advance account. Credit Limit holds one row per company. Allowed To Transact With lists companies. Rows check the company, the account currency and duplicates on the server. Represents Company becomes required when Is Internal Customer is checked, and a company can be represented by only one internal customer. A credit limit cannot be set below the customer's outstanding amount, which includes submitted Sales Orders not yet billed. Overdue Limit is hidden on this site.

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-AC-01 | accounts, credit_limits, companies | Default Accounts, Credit Limit, Allowed To Transact With | Table | No | - | - | - | - | Child fields as defined: accounts.company (required), accounts.account, accounts.advance_account; credit_limits.company, credit_limits.credit_limit, credit_limits.overdue_billing_threshold "Overdue Limit", credit_limits.bypass_credit_limit_check "Bypass credit limit check at sales order" (default 0); companies.company (required) | Observed | evidence/link-targets.json (step child) |
| F-AC-02 | credit_limits | Credit Limit | Table | No | credit_limits.company = OUR TEST COMPANY on a new row (only company then) | - | - | Grid columns Company, Credit Limit, Bypass credit limit check at sales order | Overdue Limit is not a grid column | Observed | screenshots/F-AC-tab-05-addw.png |
| F-AC-03 | credit_limits.credit_limit | Credit Limit | Amount | No | - | - | 1000.55: accepted | - | Read back 1000.55; overdue_billing_threshold 0; bypass 0 | Observed | evidence/F-AC-credit-limit.json (step rb_decimal) |
| F-AC-04 | credit_limits.credit_limit | Credit Limit | Amount | No | - | - | -100 (customer without transactions): rejected, M-18 (HTTP 417) | - | Stored value unchanged | Observed | evidence/F-AC-credit-limit.json (step rb_negative) |
| F-AC-05 | credit_limits.credit_limit | Credit Limit | Amount | No | - | - | - | - | "abc": saved as 0, no error; browser or server conversion not separated | Observed | evidence/F-AC-credit-limit-2.json (step rb_text) |
| F-AC-06 | credit_limits.company | Company | Link | No | - | - | Two rows with the same company: rejected, M-19 (HTTP 417) | - | - | Observed | evidence/F-AC-credit-limit-2.json |
| F-AC-07 | represents_company | Represents Company | Link | Conditional: see F-AC-11 | - | - | - | Shown only when is_internal_customer is checked | - | Observed | evidence/F-AC-internal-accounts.json (steps assert_represents_hidden, assert_represents_shown) |
| F-AC-08 | is_internal_customer | Is Internal Customer | Check | No | 0 | Checked without represents_company: Save sent no request (message see F-AC-11) | - | - | Record unchanged | Observed | evidence/F-AC-internal-accounts.json (steps i1s, rb_internal) |
| F-AC-09 | accounts.account | Receivable Account (name in M-28) | Link | No | accounts.company filled with OUR TEST COMPANY on a new row | List: Receivable, root type Asset, same company, not a group; "Creditors - OTC" (Payable) not found | Accepted | - | Row with "Debtors - OTC" saved | Observed | evidence/F-AC-internal-accounts.json (steps a2, a5, rb_accounts) |
| F-AC-10 | accounts.advance_account | Advance Account | Link | No | - | List: Receivable with root type Liability, same company, not a group; none on the site then | - | - | - | Observed | evidence/F-AC-internal-accounts.json |
| F-AC-11 | represents_company | Represents Company | Link | Conditional: when is_internal_customer is checked (on a record not yet internal) | - | Empty: Save blocked, M-20, no request | - | Shown when internal | Definition has no mandatory flag | Observed | evidence/F-AC-internal-empty.json; screenshots/F-AC-internal-empty-07-i1sw.png |
| F-AC-12 | represents_company | Represents Company | Link | Conditional | - | - | Company already represented by "RUN-01 Internal": rejected, M-21 (HTTP 417) | - | One internal customer per company | Observed | evidence/F-AC-internal-used.json |
| F-AC-13 | is_internal_customer, represents_company, companies | Is Internal Customer, Represents Company, Allowed To Transact With | - | - | - | - | "RUN-02 COMPANY" (free) without companies rows: accepted | companies hidden until represents_company is filled | Saved as internal | Observed | evidence/F-AC-internal-new.json (steps assert_companies_hidden, assert_companies_shown, rb_int, rb_comp) |
| F-AC-14 | is_internal_customer | Is Internal Customer | Check | No | - | - | Unchecked after saving: accepted | - | represents_company emptied | Observed | evidence/F-AC-internal-new.json (step rb_off) |
| F-AC-15 | credit_limits | Credit Limit | Table | No | - | - | Rows for two companies (999999999999; 0 with bypass): accepted | - | Stored as entered, bypass 1 | Observed | evidence/F-AC-credit-two.json (step rb_cl) |
| F-AC-16 | accounts.account | Receivable Account (name in M-28) | Link | No | - | List for OUR TEST COMPANY: Debtors - OTC, RUN-02 Debtors - OTC, RUN-02 Debtors USD - OTC; disabled account not listed | - | - | - | Observed | evidence/F-AC-accounts-rows.json |
| F-AC-17 | accounts.account | Receivable Account (name in M-28) | Link | No | - | - | USD account on a customer without billing currency: rejected, M-28 (HTTP 417) | - | No row stored | Observed | evidence/F-AC-accounts-rows.json (steps sv, rb_usd) |
| F-AC-18 | accounts.account | Receivable Account (name in M-28) | Link | No | - | Disabled account: server check returned no record, cell emptied | Row with company only accepted | - | Row saved without account | Observed | evidence/F-AC-accounts-rows.json (steps a2b, sv2, rb_dis) |
| F-AC-19 | accounts | Default Accounts | Table | No | - | - | Second row for RUN-02 COMPANY, company only: accepted | - | Two rows for two companies, both without account | Observed | evidence/session-bundle-2.json (ev_6a5b0d3b1dfc5aa41302a8470cd9935f709a860ed7a66f5c69474a1e1f1418c1, steps rb_co, mod) |
| F-AC-20 | accounts.company | Company | Link | Always (in a row) | - | - | Same company on a second row: rejected, M-29 (HTTP 417, DuplicatePartyAccountError) | - | One row per company | Observed | evidence/F-AC-accounts-rows-2.json (steps sv, rb_dup) |
| F-AC-21 | accounts.account | Receivable Account (name in M-28) | Link | No | - | "No Such Account": list empty, server check returned no record, cell emptied | - | - | Saved empty | Observed | evidence/F-AC-accounts-rows-2.json (steps r1ab, rb_adv) |
| F-AC-22 | accounts.advance_account | Advance Account | Link | No | - | List: Receivable, Liability, row company, not group (only RUN-02 Customer Advances - OTC) | Accepted without an account in the same row | - | Saved | Observed | evidence/F-AC-accounts-rows-2.json (steps r1df, rb_adv) |
| F-AC-23 | accounts.advance_account | Advance Account | Link | No | - | "No Such Advance": list empty, server check returned no record | - | - | Saved empty | Observed | evidence/F-AC-accounts-rows-2.json (steps r2db, rb_adv) |
| F-AC-24 | accounts.company | Company | Link | Always (in a row) | - | Cleared: Save blocked (Missing Fields), no request; "No Such Company": server check returned no record, emptied, Save blocked, M-30 | Not reached | - | Rows unchanged | Observed | evidence/F-AC-accounts-company.json; screenshots/F-AC-accounts-company-26-rb_badco.png |
| F-AC-25 | credit_limits.overdue_billing_threshold | Overdue Limit | Currency | No | 0 (read back) | No input: hidden on this site (hidden 1, not a grid column, not in the row editor) | - | Never shown | Section help: new invoices are blocked when overdue exceeds the Overdue Limit if "Restrict Customer Over Billing" is enabled | Observed | evidence/F-AC-credit-editor-08-probe-dom.json; screenshots/F-AC-credit-editor-08-probe.png |
| F-AC-26 | credit_limits (row editor) | Editing Row #n | - | - | credit_limits.company = OUR TEST COMPANY | - | - | Opened with the pencil | Buttons Delete, Insert Below, Insert Above, Duplicate, Move; shortcuts Ctrl+Up, Ctrl+Down, ESC | Observed | screenshots/F-AC-credit-editor-08-probe.png |
| F-AC-27 | credit_limits.credit_limit | Credit Limit | Amount | No | 0 | - | Empty: accepted | - | Read back credit_limit 0, overdue 0, bypass 0, company OUR TEST COMPANY | Observed | evidence/F-AC-credit-rows.json (steps sv, rb_empty) |
| F-AC-28 | credit_limits.company | Company | Link | No | - | "No Such Company": server check returned no record, emptied; Save not blocked | Row without company accepted | - | Saved with company null (unlike accounts, F-AC-24) | Observed | evidence/F-AC-credit-rows.json (steps c3b, sv3, rb_bad) |
| F-AC-29 | represents_company | Represents Company | Link | Conditional | - | "No Such Company": list empty, server check returned no record, emptied; Save blocked with the M-20 text, no request | - | - | - | Observed | evidence/F-AC-internal-rows.json (steps r1b, sv, m20) |
| F-AC-30 | companies | Allowed To Transact With | Table | No | - | - | One row OUR TEST COMPANY with represents_company RUN-02 COMPANY: accepted | Shown when represents_company is filled | Stored | Observed | evidence/F-AC-internal-rows.json (steps rb_one, rb_onec) |
| F-AC-31 | companies.company | Company | Link | Always (in a row) | - | - | Same company twice: accepted | - | Both rows stored | Observed | evidence/F-AC-companies-rows.json (steps sv, rb_same) |
| F-AC-32 | companies.company | Company | Link | Always (in a row) | OUR TEST COMPANY on a new row | - | Represented company also in companies: accepted | - | An untouched new row is stored with OUR TEST COMPANY | Observed | evidence/F-AC-companies-rows.json (steps sv2, rb_two) |
| F-AC-33 | represents_company | Represents Company | Link | Conditional | - | Cleared on a saved internal customer: not blocked | Accepted (repeated once) | - | Saved with is_internal_customer 1 and represents_company empty; companies rows kept; why the F-AC-11 check does not apply was not found | Observed | evidence/F-AC-internal-clear.json (step sv); evidence/F-AC-represents-repeat.json (rb_set, rb_clr) |
| F-AC-34 | companies.company | Company | Link | Always (in a row) | - | Row 4 company cleared: Save blocked, "Company is required in row 4" (as M-30), no request | Not reached | - | - | Observed | evidence/F-AC-internal-off.json (steps sv, assert_row) |
| F-AC-35 | is_internal_customer | Is Internal Customer | Check | No | - | - | Unchecked with four companies rows: accepted | companies hidden while not internal | represents_company emptied; companies rows kept | Observed | evidence/F-AC-internal-off.json (steps sv3, rb_off, rb_offc) |
| F-AC-36 | accounts.account, accounts.advance_account | Receivable Account, Advance Account (names in M-32) | Link | No | - | - | USD receivable with MYR advance account, billing currency USD in the same save: rejected, M-32 (HTTP 417) | - | Nothing changed | Observed | evidence/F-unsaved-usd.json (steps sv, rb_usd, rb_cur); screenshots/F-unsaved-usd-33-rb_cur.png |
| F-AC-37 | accounts.account | Receivable Account (name in M-28) | Link | No | - | - | USD receivable, advance cleared, billing currency USD: accepted | - | An account in another currency is accepted when it matches the customer billing currency or the company currency (with F-AC-17, M-28) | Observed | evidence/F-AC-usd-billing.json (steps sv, rb_usd, rb_cur) |
| F-AC-38 | credit_limits.credit_limit, credit_limits.bypass_credit_limit_check | Credit Limit, Bypass credit limit check at sales order | Amount, Check | No | - | - | 500 with an open submitted Sales Order of 1063.64: rejected with the M-18 text "atleast 1063.64"; 2000 with bypass: accepted | - | Open Sales Orders count as outstanding; bypass used in D-05 | Observed | evidence/D-05-limit-outstanding.json (steps sv, rb1, sv2, rb2) |

### 4.4 Tax (TX)

The Tax tab holds Tax ID, Tax Category and the tax withholding group and category, and all are optional. Tax ID is not unique and keeps spaces. It is cut to 140 characters in plain text, but rejected when special characters push it over 140. Tax Category offers only enabled categories. The withholding category list is not filtered by the chosen group.

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-TX-01 | tax_id | Tax ID | Text | No | - | - | Accepted | - | "RUN02-TAX-1" saved as entered; fetched to the Sales Order (X-09) | Observed | evidence/F-tabs-valid-1.json |
| F-TX-02 | tax_category, tax_withholding_group, tax_withholding_category | - | Link | No | - | Lists empty at first: no Tax Category, Tax Withholding Group or Category on the site then | - | - | - | Observed | evidence/F-tabs-valid-1.json; evidence/link-targets.json (steps tc, tw, tg) |
| F-TX-03 | tax_id | Tax ID | Text | No | - | - | Three spaces: accepted | - | Spaces stored | Observed | evidence/F-TX-MI-values.json (step rb_spaces) |
| F-TX-04 | tax_id | Tax ID | Text | No | - | - | Value already used on another customer: accepted, only "Saved" | - | Both customers hold it | Observed | evidence/F-TX-MI-values.json (step rb_dup) |
| F-TX-05 | tax_id | Tax ID | Text, 140 | No | - | - | Over 140 with a bold tag, & " ' and non-Latin letters: rejected, M-22 (HTTP 417); the escaped value was longer than 140; special characters and length not separated | - | Stored value unchanged | Observed | evidence/F-TX-MI-values.json (steps c1s, rb_longspecial) |
| F-TX-06 | tax_category | - | Link | No | - | List: enabled categories only; "RUN-02 Tax Category Disabled": server check returned no record, emptied | - | - | "RUN-02 Tax Category" saved; selects the tax template on documents (D-08) | Observed | evidence/F-TX-links.json (steps rb_mismatch, rb_match) |
| F-TX-07 | tax_withholding_group | - | Link | No | - | - | Accepted | - | "RUN-02 TW Group" saved | Observed | evidence/F-TX-links.json (steps rb_mismatch, rb_match) |
| F-TX-08 | tax_withholding_category | - | Link | No | - | With a group chosen, the list still shows both categories; no group filter sent although the group's help text says it filters the categories | A category whose rate is for another group: accepted | - | Saved with group RUN-02 TW Group | Observed | evidence/F-TX-links.json; evidence/customer-docfields.json (help text) |
| F-TX-09 | tax_category, tax_withholding_group, tax_withholding_category | - | Link | No | - | - | - | - | Picked and then cleared: saved empty (Tax Category is optional) | Observed | evidence/F-tabs-cleared.json (step rb_clear) |
| F-TX-10 | tax_id | Tax ID | Text | No | - | - | Short value with a bold tag, & " ' and an accented letter: accepted | - | & stored as `&amp;`, closing tag added | Observed | evidence/F-tabs-cleared.json (step rb_clear) |
| F-TX-11 | tax_id | Tax ID | Text, 140 | No | - | - | Plain text over 140: saved with 140, no message (request not captured) | - | Contrast F-TX-05 | Observed | evidence/F-tabs-nonexistent.json (step rb_bad) |
| F-TX-12 | tax_category, tax_withholding_group, tax_withholding_category | - | Link | No | - | Values that do not exist: server check returned no record, emptied | - | - | Saved empty | Observed | evidence/F-tabs-nonexistent.json (step rb_bad) |

### 4.5 Settings (ST)

The Settings tab controls whether the customer may be used. "On hold" with a release date stops invoices (D-06), and Release Date is shown only while on hold. Disabled and Frozen are simple checkboxes. Restrict to Companies limits the customer to the chosen Allowed Companies, which then become required. The two "allow without Sales Order / Delivery Note" boxes have no visible effect with this site's selling settings (S-02, S-03).

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-ST-01 | so_required, dn_required | Allow sales invoice creation without sales order (so_required); dn_required | Check | No | 0 (F-DT-21) | - | Accepted | - | Saved as 1 and 1; no effect seen on invoices (D-06) | Observed | evidence/F-tabs-valid-1.json |
| F-ST-02 | release_date | Release Date | Date | No | - | - | - | Shown only when on_hold is checked | - | Observed | evidence/F-ST-cycle.json (steps assert_release_hidden, assert_release_shown) |
| F-ST-03 | on_hold, release_date | -, Release Date | Check, Date | No | 0 | - | On hold without release date, and with 01-01-2020 (past): accepted | - | on_hold unchecked: release_date emptied | Observed | evidence/F-ST-cycle.json (steps rb_hold, rb_past, rb_unhold) |
| F-ST-04 | disabled, is_frozen | - | Check | No | 0 | - | Checked together and unchecked: accepted, only "Saved" | - | Disabled customers not offered on documents; frozen customers rejected (D-06) | Observed | evidence/F-ST-cycle.json (steps rb_disabled, rb_enabled) |
| F-ST-05 | restrict_to_companies, allowed_companies | Restrict to Companies, Allowed Companies | Check, Table | Conditional: allowed_companies when restrict_to_companies is checked | - | No company: Save blocked, M-17, no request | - | Allowed Companies shown when checked | - | Observed | evidence/F-ST-cycle.json; screenshots/F-ST-cycle-37-rsw.png |
| F-ST-06 | release_date | Release Date | Date | No | - | - | Today (25-11-2026) and future (31-12-2026): accepted | Shown when on hold | Saved as entered | Observed | evidence/F-ST-release-date.json (steps rb_today, rb_future) |
| F-ST-07 | release_date | Release Date | Date, format dd-mm-yyyy | No | - | "not a date": M-26 on leaving the field, field emptied | Not reached | - | - | Observed | screenshots/F-ST-release-date-21-shotText.png; evidence/F-ST-release-date.json |
| F-ST-08 | allowed_companies | Allowed Companies | Multi-select of companies, child rows "Company Restriction" | Conditional | - | Typed and picked with Enter, no Add row button; list query company_restriction.company_query offered OUR TEST COMPANY and RUN-02 COMPANY | - | Shown only when restrict_to_companies is checked | - | Observed | evidence/F-ST-allowed.json (assert_hidden, assert_shown); evidence/F-ST-allowed-2.json |
| F-ST-09 | restrict_to_companies, allowed_companies | Restrict to Companies, Allowed Companies | - | - | - | - | Accepted | - | restrict_to_companies 1, one allowed company; customer offered only on documents of allowed companies (D-06) | Observed | evidence/F-ST-allowed-2-bodies/request-49-resource_Customer_RUN-02_A_Line1.json |
| F-ST-10 | allowed_companies | Allowed Companies | - | Conditional | - | Same company typed again and picked: not stored twice; list hiding or browser dropping not separated | - | - | Two rows saved | Observed | evidence/F-ST-allowed-3.json; evidence/F-ST-allowed-3-bodies/request-51-method_frappe_desk_form_save_savedocs.json |
| F-ST-11 | allowed_companies | Allowed Companies | - | Conditional | - | "No Such Company": list empty, server check returned no record, not added | - | - | Still two rows | Observed | evidence/F-ST-allowed-3.json (steps m4f, m4e) |
| F-ST-12 | restrict_to_companies | Restrict to Companies | Check | No | - | - | Unchecked after two allowed companies: accepted | - | allowed_companies rows removed | Observed | evidence/F-ST-allowed-3.json (steps sv2, rb_off); evidence/session-bundle-2.json (ev_2b1e286377c8c29760af7c83d7d1827ddd424d0607a660fe6ad511baade3b234) |

### 4.6 Sales Team (SA)

The Sales Team tab holds the account manager, the default sales partner and commission rate, and the sales_team table. The server checks only that the rows' contributions add up to 100 %. Single rows may be negative, over 100 or repeated. Choosing a sales partner fills the commission rate, and clearing the partner sets it back to 0. Sales persons and users must exist and be enabled. The account manager list also offers website users.

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-SA-01 | default_commission_rate | Commission Rate (activity log) | Number | No | 0 (F-DT-21) | - | 7.5: accepted | - | Saved as 7.5 | Observed | evidence/F-tabs-valid-1.json |
| F-SA-02 | sales_team | Sales Team | Table | No | - | - | - | - | Child fields as defined: sales_team.sales_person (required), sales_team.contact_no, sales_team.allocated_percentage "Contribution (%)", sales_team.allocated_amount (read only), sales_team.commission_rate (read only, from the sales person), sales_team.incentives | Observed | evidence/link-targets.json (step child) |
| F-SA-03 | default_commission_rate | Commission Rate | Number | No | - | - | -5 and 150: accepted | - | No minimum or maximum at these values | Observed | evidence/F-tabs-invalid-1.json (steps rb_neg5, rb_150) |
| F-SA-04 | default_commission_rate | Commission Rate | Number | No | - | - | "abc": no error | - | Saved as 0; activity log "Commission Rate from 150 to null" | Observed | evidence/F-tabs-invalid-1.json (step rb_abc); screenshots/F-AC-internal-empty-07-i1sw.png |
| F-SA-05 | account_manager, sales_team | - | - | - | - | Tab in account_manager with no rows: a sales_team row opened by itself | - | - | Row not saved in that capture | Observed | evidence/F-SA-valid.json |
| F-SA-06 | account_manager | - | Link (User) | No | - | List not limited to system users: Administrator, Guest, website user run02.portal1 | Website user accepted | - | Saved (F-SA-10) | Observed | evidence/F-SA-valid.json |
| F-SA-07 | sales_team.sales_person | Sales Person | Link | Always (in a row) | - | List: RUN-02 Person A, RUN-02 Person B and group record Sales Team; disabled person not listed | - | - | - | Observed | evidence/F-SA-valid-2.json |
| F-SA-08 | sales_team.allocated_percentage | Contribution (%) | Number | - | 0.000 | - | One row at 0: rejected, M-23 (HTTP 417) | - | sales_team.commission_rate filled with 5 from the sales person | Observed | evidence/F-SA-valid-2.json; screenshots/F-SA-valid-2-23-rb_t.png |
| F-SA-09 | default_sales_partner | - | Link | No | - | List shows both partners; choosing one filled default_commission_rate with 5.000 | - | - | - | Observed | evidence/F-SA-valid-2.json; screenshots/F-SA-valid-2-23-rb_t.png |
| F-SA-10 | sales_team, account_manager, default_sales_partner | - | - | - | - | - | One row 100 %, website user as manager, partner RUN-02 Partner A: accepted | - | default_commission_rate 5 (from the partner), row commission_rate 5 | Observed | evidence/F-SA-percent.json (steps rb_c, rb_100) |
| F-SA-11 | sales_team.allocated_percentage | Contribution (%) | Number | - | - | - | 150 in the only row: rejected, M-23 | - | Stored 100 unchanged | Observed | evidence/F-SA-percent.json (step rb_150) |
| F-SA-12 | sales_team | Sales Team | Table | No | - | - | Two rows 60.5 % and 39.5 %: accepted | - | Decimals accepted | Observed | evidence/F-SA-two-rows.json (step rb_two) |
| F-SA-13 | sales_team.sales_person | Sales Person | Link | Always (in a row) | - | - | Same person in two rows (total 100): accepted | - | - | Observed | evidence/F-SA-two-rows.json (step rb_same) |
| F-SA-14 | sales_team.allocated_percentage | Contribution (%) | Number | - | - | - | Rows -20 % and 120 % (total 100): accepted; only the total was checked in the cases tested | - | Saved as entered | Observed | evidence/F-SA-two-rows.json (step rb_neg) |
| F-SA-15 | default_sales_partner, account_manager | - | Link | No | - | - | - | - | Picked then cleared: saved empty; default_commission_rate reads back 0 after the partner was cleared | Observed | evidence/F-tabs-cleared.json (step rb_clear) |
| F-SA-16 | default_sales_partner, account_manager | - | Link | No | - | "No Such Partner" and a disabled user: server check returned no record, emptied | - | - | Saved empty | Observed | evidence/F-tabs-nonexistent.json; evidence/session-bundle.json (ev_f7fa66c14d42602f23a1287d654aa4614e9c2d4fca96f65de5b310f2c7330398, step lm) |
| F-SA-17 | default_commission_rate | Commission Rate | Number | No | - | - | - | - | 999999999999 with the unknown partner emptied in the same save: reads back 0 (the partner being emptied resets it, F-SA-24) | Observed | evidence/F-tabs-nonexistent.json (step rb_bad) |
| F-SA-18 | account_manager | - | Link (User) | No | - | User that does not exist: list empty, server check returned no record | - | - | Saved empty | Observed | evidence/F-SA-person-values.json (steps amb, rb_am) |
| F-SA-19 | sales_team.sales_person | Sales Person | Link | Always (in a row) | - | Group record "Sales Team" listed (no is_group filter) | Accepted with 100 % | - | Row commission_rate empty | Observed | evidence/F-SA-person-values.json (steps sv, rb_grp) |
| F-SA-20 | sales_team.sales_person | Sales Person | Link | Always (in a row) | - | Disabled person: not listed, server check returned no record, cell emptied; Save blocked, M-31, no request | Not reached | - | Stored row unchanged | Observed | evidence/F-SA-person-values.json (steps s2b, sv2, rb_dis); screenshots/F-SA-person-values-40-rb_dis.png |
| F-SA-21 | sales_team.sales_person | Sales Person | Link | Always (in a row) | - | "No Such Person": server check returned no record, emptied, Save blocked, M-31 | Not reached | - | - | Observed | evidence/F-SA-row-values.json (steps s1b, sv, assert_m31) |
| F-SA-22 | sales_team.contact_no, sales_team.incentives, sales_team.allocated_amount, sales_team.commission_rate | - | Data, Currency, Currency, Data | No | - | No input: hidden in the row editor (only Sales Person and Contribution (%) shown); grid column Incentives has no input | - | Never editable on this site | - | Observed | evidence/F-SA-editor-probe-05-edw-dom.json; screenshots/F-SA-editor-probe-05-edw.png; evidence/F-SA-grid-values.json |
| F-SA-23 | sales_team.allocated_percentage | Contribution (%) | Number | - | - | Request sent | "abc" and empty in the only row: rejected, M-23 (HTTP 417); treated as 0 before the total check | - | Stored 100 unchanged | Observed | evidence/F-SA-percent-rate.json (steps sv, sv2, rb1, rb2) |
| F-SA-24 | default_commission_rate | Commission Rate | Number | No | - | - | Without a sales partner: 999999999999 accepted; 0 accepted; empty saved as 0 | - | - | Observed | evidence/F-SA-rate-values.json (rb_big, rb_zero, rb_empty) |

### 4.7 Portal Users (PU)

The Portal Users tab is one table with a required User per row. Saving a user there gives that user the Customer role and links the user's contact to the customer. The list also offers system users, and the same user may be added twice. A row left empty, or emptied because the user does not exist or is disabled, blocks the save.

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-PU-01 | portal_users, portal_users.user | Customer Portal Users, User | Table, Link (User) | portal_users.user Always (in a row) | - | - | - | - | Child table as defined | Observed | evidence/link-targets.json (step child) |
| F-PU-02 | portal_users.user | User | Link | Always (in a row) | - | Tab in the only column opened a second empty row; Save blocked, M-24, no request | - | - | - | Observed | evidence/F-PU-valid.json; screenshots/F-PU-valid-14-rb_contacts.png |
| F-PU-03 | portal_users.user | User | Link | Always (in a row) | - | List not limited to website users (Administrator, Guest; search with ignore_user_type) | - | - | - | Observed | evidence/F-PU-valid.json |
| F-PU-04 | portal_users.user | User | Link | Always (in a row) | - | - | Website user without roles: accepted, M-25 | - | User gets the role Customer; the user's contact "RUN-02 Portal1" is linked to the customer | Observed | evidence/F-PU-dup.json (steps rb_pu, rb_roles, rb_contact) |
| F-PU-05 | portal_users.user | User | Link | Always (in a row) | - | - | Same user in two rows: accepted, only "Saved" | - | Both rows stored | Observed | evidence/F-PU-dup.json (step rb_dup) |
| F-PU-06 | portal_users | Customer Portal Users | Table | No | - | - | Two different website users: accepted; M-25 only for the user without the role | - | Both users have the role Customer | Observed | evidence/F-PU-rows.json (steps sv, rb_two, roles) |
| F-PU-07 | portal_users.user | User | Link | Always (in a row) | - | Disabled user: not listed, server check returned no record, cell emptied; Save sent no request | Not reached | - | Rows unchanged | Observed | evidence/F-PU-rows.json (steps u3b, sv3, rb_dis) |
| F-PU-08 | portal_users.user | User | Link | Always (in a row) | - | User that does not exist: server check returned no record, emptied, Save blocked with the M-24 text for row 3 | Not reached | - | - | Observed | evidence/F-PU-nonexistent.json (step assert_m24); screenshots/F-PU-nonexistent-14-assert_m24.png |

### 4.8 More Info (MI)

The More Info tab holds the website, language, market segment, industry, customer details and the supplier_numbers table, plus read-only source fields (lead, opportunity, prospect, POS id). Nothing here is required and no format is checked. The website accepts any text and is cut to 140 characters, while customer details keeps long text in full. A language or industry that is disabled or does not exist is emptied, which also drops the earlier value. New supplier_numbers rows get the default company.

| ID | Field | Label | Type / Length | Required | Default | Browser validation | Server validation | Shown / Editable when | Effect / Where it goes | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-MI-01 | website | - | Text | No | - | - | `https://run02.example.com`: accepted | - | Saved as entered | Observed | evidence/F-tabs-valid-1.json |
| F-MI-02 | customer_details | - | Long text | No | - | - | Bold tag and & " ': accepted | - | & stored as &amp;amp; (shown "&amp;"), tag kept | Observed | evidence/F-tabs-valid-1.json |
| F-MI-03 | language | - | Link | No | en | - | - | - | New customers get en | Observed | evidence/F-DL-filtered-list.json; evidence/F-DT-valid.json |
| F-MI-04 | supplier_numbers | - | Table | No | - | After Tab in customer_details, the save carried one supplier_numbers row (OUR TEST COMPANY, number empty) not entered by the user | Accepted | - | Row saved; Tab or opening the tab as cause not separated | Observed | evidence/F-tabs-valid-1.json |
| F-MI-05 | supplier_numbers, supplier_numbers.company, supplier_numbers.supplier_number | - | Table | None required | - | - | - | - | Child table as defined | Observed | evidence/link-targets.json (step child) |
| F-MI-06 | website | - | Text | No | - | No format check | "not a url": accepted | - | Saved as entered | Observed | evidence/F-tabs-invalid-1.json (step rb_website) |
| F-MI-07 | market_segment, industry | - | Link | No | - | "No Such Industry": list empty, server check returned no record | - | - | "Upper Income" and "Accounting" saved; market_segment cleared: saved empty; unknown industry saved empty | Observed | evidence/F-MI-values-2.json (steps rb_mi1, rb_mi2) |
| F-MI-08 | language | - | Link | No | en | - | - | - | Cleared: saved empty | Observed | evidence/F-MI-values-2.json (step rb_mi1) |
| F-MI-09 | website | - | Text | No | - | - | Three spaces; two addresses separated by a comma: accepted | - | Stored as one text | Observed | evidence/F-MI-values-2.json (steps rb_mi1, rb_mi2) |
| F-MI-10 | customer_details | - | Long text | No | - | - | Four spaces: accepted | - | Spaces stored | Observed | evidence/F-MI-values-2.json (step rb_mi2) |
| F-MI-11 | market_segment, language | - | Link | No | - | "No Such Segment", "zz-none": server check returned no record, emptied | - | - | Saved empty | Observed | evidence/F-tabs-nonexistent.json (step rb_bad) |
| F-MI-12 | website | - | Text, 140 | No | - | Not cut before sending | 176 characters: saved with the first 140, no message | - | - | Observed | evidence/F-MI-values-3.json (steps sv, rb_one) |
| F-MI-13 | language | - | Link | No | en | "ms" (Melayu, disabled): list empty, server check returned no record, field emptied | - | - | Saved with language empty; the previous "en" was lost | Observed | evidence/F-MI-values-3.json (steps lgf, lgb, rb_one, lang) |
| F-MI-14 | supplier_numbers.company, supplier_numbers.supplier_number | - | Link, Text | No | supplier_numbers.company = OUR TEST COMPANY on a new row | - | Number with a bold tag, & " ' and an accented letter: accepted | - | & stored as `&amp;`, closing tag added | Observed | evidence/F-MI-values-3.json (steps sv, rb_one) |
| F-MI-15 | industry | - | Link | No | - | - | "Accounting": accepted | - | Repeat of F-MI-07 | Observed | evidence/F-MI-values-3.json (step rb_one) |
| F-MI-16 | language | - | Link | No | en | List shows enabled languages only | "zh": accepted | - | Saved as entered | Observed | evidence/F-MI-values-4.json; evidence/session-bundle-2.json (ev_1171438ade5930e0b318592d00437aa586883a0f8526eb9e85b3a4fde989b6d8, step fe2) |
| F-MI-17 | industry | - | Link | No | - | - | - | - | Cleared: saved empty | Observed | evidence/F-MI-values-4.json; evidence/session-bundle-2.json (ev_1171438ade5930e0b318592d00437aa586883a0f8526eb9e85b3a4fde989b6d8) |
| F-MI-18 | customer_details | - | Long text | No | - | - | About 1,100 characters: accepted, no message | - | Stored in full | Observed | evidence/session-bundle-2.json (ev_1171438ade5930e0b318592d00437aa586883a0f8526eb9e85b3a4fde989b6d8) |
| F-MI-19 | supplier_numbers | - | Table | No | - | - | Second row, other company, same number: accepted, only "Saved" | - | Both rows stored | Observed | evidence/F-MI-values-4.json; evidence/session-bundle-2.json (ev_1171438ade5930e0b318592d00437aa586883a0f8526eb9e85b3a4fde989b6d8, step sn) |
| F-MI-20 | supplier_numbers.company, supplier_numbers.supplier_number | - | Link, Text | No | OUR TEST COMPANY | - | Same company on two rows, number of three spaces: accepted | - | Spaces stored | Observed | evidence/F-MI-supplier-rows.json (steps sv, rb_same) |
| F-MI-21 | supplier_numbers | - | Table | No | - | - | Row with all cells empty: accepted, no message | - | Stored as an empty row | Observed | evidence/F-MI-supplier-rows.json (steps sv2, rb_empty) |
| F-MI-22 | supplier_numbers.company | - | Link | No | OUR TEST COMPANY | "No Such Company": list empty, server check returned no record | - | - | Row reads back with OUR TEST COMPANY (repeated once); browser or server not separated | Observed | evidence/F-MI-supplier-rows.json; evidence/F-MI-supplier-repeat.json (rb_rep) |
| F-MI-23 | supplier_numbers.supplier_number | - | Text, 140 | No | - | - | 168 characters: saved with the first 140, no message | - | - | Observed | evidence/F-MI-supplier-rows.json (step rb_bad); evidence/F-MI-supplier-repeat.json (steps len140, lenfull) |
| F-MI-24 | lead_name, opportunity_name, prospect_name, customer_pos_id | - | Read-only | No | - | No input | - | Never editable (market_segment on the same tab is editable) | lead_name is set when the customer is made from a lead (X-21) | Observed | evidence/session-bundle-2.json (ev_1b8d1f4b09adb6600f476c9bdadb22a66e4e55276fa076d787b31be8bd7d74e6, steps ms_editable, ro_lead, ro_opp, ro_pos, ro_pros) |

## 5. Flow rules

### FL-01 Create Customer by Dialog

The dialog flow has ten steps. The browser handles required fields and the address group rule, while the server handles email, phone, names, naming and the creation of the contact and address.

| Step | Actor (User / Browser / Server) | What happens | Field rules | Messages | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| FL-01.1 | User | Opens desk/selling/customer and clicks + Add Customer | - | - | Observed | evidence/dialog-open.json |
| FL-01.2 | Browser | Shows the New Customer dialog; a value from an active list filter (on_hold = 1) is put into the new record without being shown | F-DL-13, F-DL-14 | - | Observed | screenshots/dialog-open-03-w2.png; evidence/F-DL-filtered-list.json |
| FL-01.3 | User | Fills the dialog | F-DL-01, F-DL-02, F-DL-17 to F-DL-31 | - | Observed | evidence/F-DL-address-full-contact.json |
| FL-01.4 | Browser | Makes Address Line 1, City, Country required together when any of them is filled | F-DL-24, F-DL-25, F-DL-30, F-DL-51 | - | Observed | evidence/F-DL-address-singles-1.json; evidence/F-DL-address-pairs-4.json |
| FL-01.5 | User | Clicks Save | - | - | Observed | evidence/dialog-save-empty.json |
| FL-01.6 | Browser | Blocks Save when a required field is empty (or only spaces); no request is sent | F-DL-01, F-DL-40, F-DL-60 | M-01, M-02, M-04, M-05 | Observed | evidence/dialog-save-empty.json |
| FL-01.7 | Server | Checks email, phone, and < > in names; rejects the save; after a rejected save no customer exists | F-DL-32, F-DL-33, F-DL-34, F-DL-37, F-DL-38, F-DL-44, F-DL-45 | M-06, M-07, M-08, M-10, M-11 | Observed | evidence/F-DL-name-values.json |
| FL-01.8 | Server | Saves the customer; renames it when the name already exists | F-DL-15, F-DL-35 | M-09 | Observed | evidence/F-DL-name-values.json |
| FL-01.9 | Server | Creates and links a contact and / or an address when the conditions are met | F-DL-17, F-DL-28, F-DL-31 | - | Observed | evidence/F-DL-address-full-contact.json |
| FL-01.10 | Browser | Closes the dialog, stays on the Customer list, shows "... saved" | - | M-03 | Observed | screenshots/F-DL-address-line1-city-17-b7.png |

### FL-02 Create Customer by Edit Full Form

The full form flow starts in the dialog. Contact and address values typed before the switch are not usable in it, and the record gains its extra tabs only after the first save.

| Step | Actor (User / Browser / Server) | What happens | Field rules | Messages | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| FL-02.1 | User | Opens the dialog (as FL-01.1) and clicks Edit Full Form | - | - | Observed | evidence/FL-02-switch.json |
| FL-02.2 | Browser | Opens "Customer / New Customer", status Not Saved; Customer Name and Customer Type are carried over; tabs Details, Accounting, Tax, Settings, Sales Team, Portal Users, More Info; contact and address values are not shown (Address and Contact tab hidden until saved) | - | - | Observed | screenshots/FL-02-switch-14-fullw.png |
| FL-02.3 | User | Fills the tabs and clicks Save | F-DT-01 to F-DT-35, F-AC-01 to F-AC-38, F-TX-01 to F-TX-12, F-ST-01 to F-ST-12, F-SA-01 to F-SA-24, F-PU-01 to F-PU-08, F-MI-01 to F-MI-24 | - | Observed | evidence/FL-02-switch-save.json |
| FL-02.4 | Server | Receives the dialog values under the dialog's own names (map_to_first_name, email_address, country_address), not first_name, email_id, country; with a full address entered before the switch the save is rejected for a missing Country although Country was filled | F-DL-18, F-DL-28 | M-12 | Observed | evidence/FL-02-switch-save.json |
| FL-02.5 | Browser | Save with Customer Name empty (switch from an empty dialog): blocked, no save request | F-DT-01 | M-13 | Observed | evidence/FL-02-empty-save.json; screenshots/FL-02-empty-save-07-svw.png |
| FL-02.6 | Server | With name, First Name and Email entered in the dialog before the switch: customer saved, no contact created, the contact values are not on the customer, no warning | F-DL-17, F-DL-18 | M-14 | Observed | evidence/FL-02-switch-contact-save.json |
| FL-02.7 | Browser | After saving: record opens with status Enabled, notice "Saved"; new tabs Address and Contact, Connections; buttons View, Create, previous, next, ... menu, Save; sidebar Assign, Attachments, Tags, Share; Comments, Activity | - | M-14 | Observed | screenshots/FL-02-switch-contact-save-16-svw.png |
| FL-02.8 | User | Switches with a name ("RUN-02 Unsaved Form"), fills Alias and leaves the page by address without saving: no customer with that name exists afterwards; an in-app navigation prompt was not checked | - | - | Observed | evidence/F-unsaved-usd.json (step chk) |

## 6. Cross-module impact

When the customer is picked on a selling document, the server returns its details and the form fills them in. Group, territory, price list, payment terms, tax category (and with it the tax template), sales partner and commission, tax ID, receivable account and billing currency were all seen copied. On the documents the server checks the customer's hold, frozen and credit limit status. Disabled and company-restricted customers are filtered out when a customer is picked. Copied values were proven with a test customer whose values differ from the site defaults (RUN-02 X Copy: group RUN-02 Group Pricing, territory Rest Of The World, price list RUN-02 Selling, payment terms RUN-02 Terms Net 30, tax category RUN-02 Tax Category, partner RUN-02 Partner B 10 %). Before a customer was picked, the documents had the company default tax template and empty payment terms.

| ID | Customer field | Document | Impact (Copied / Checked) | What happens | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| X-01 | customer_name | Quotation, Sales Order | Copied | customer_name RUN-02 X Copy in the party details | Observed | evidence/X-quotation-so-bodies/request-59-method_erpnext_accounts_party_get_party_details.json; evidence/X-quotation-so-bodies/request-135-method_erpnext_accounts_party_get_party_details.json |
| X-02 | customer_group | Quotation, Sales Order | Copied | RUN-02 Group Pricing set on the document | Observed | evidence/X-quotation-so.json (steps 7 and 15) |
| X-03 | territory | Quotation, Sales Order | Copied | Rest Of The World | Observed | evidence/X-quotation-so.json (steps 7 and 15) |
| X-04 | default_price_list | Quotation, Sales Order | Copied | selling_price_list RUN-02 Selling, replacing the form's default | Observed | evidence/X-quotation-so.json (steps 7 and 15) |
| X-05 | default_currency | Quotation, Sales Order | - | currency MYR in the answer; MYR is also the company currency, so the source is not proven on these documents (proven on the Sales Invoice, X-20) | Inferred | evidence/X-quotation-so.json |
| X-06 | payment_terms | Quotation, Sales Order | Copied | payment_terms_template RUN-02 Terms Net 30; payment schedule RUN-02 Net 30 loaded | Observed | evidence/X-quotation-so.json (steps 7 and 15) |
| X-07 | tax_category | Quotation, Sales Order | Copied | RUN-02 Tax Category; it selects the tax template (D-08) | Observed | evidence/X-quotation-so.json (steps 7 and 15) |
| X-08 | default_sales_partner, default_commission_rate | Sales Order | Copied | sales_partner RUN-02 Partner B, commission_rate 10. Quotation: no partner field set | Observed | evidence/X-quotation-so.json (step 15) |
| X-09 | tax_id | Sales Order | Copied | Fetched with the customer link: tax_id RUN02-X-TAXID | Observed | evidence/X-quotation-so.json (step 14) |
| X-10 | language | Quotation, Sales Order | - | en in the answer; en is also the site default, source not proven | Inferred | evidence/X-quotation-so.json |
| X-11 | tax_withholding_category / group, contact, address | Quotation, Sales Order | - | Empty in the answer (the customer has none); nothing proven | Observed | evidence/X-quotation-so.json |
| X-12 | customer_group, territory, default_price_list, tax_category (template), default_sales_partner and commission | Delivery Note | Copied | Same values as on the Sales Order (template RUN-02 Tax A 8 - OTC, partner B 10); no payment terms call | Observed | evidence/X-dn-si-group.json (steps 6-7) |
| X-13 | customer_group, territory, default_price_list, tax_category (template), default_sales_partner, payment_terms, tax_id | Sales Invoice | Copied | Same values; payment schedule RUN-02 Net 30 loaded; tax id fetched. debit_to Debtors - OTC and party currency MYR come from the company default (no accounts row). A loyalty program lookup was made (empty) | Observed | evidence/X-dn-si-group.json (steps 14-15) |
| X-14 | customer_group (customer price list and payment terms empty) | Sales Order | Copied | The group's selling_price_list RUN-02 Selling and payment_terms_template RUN-02 Terms 50-50 were used; tax template stayed the company default | Observed | evidence/X-dn-si-group.json (steps 22-23) |
| X-15 | customer_group | Sales Invoice (pricing) | Copied | Pricing rule PRLE-0001 (10 % off RUN-02 ITEM for RUN-02 Group Pricing) applied: grand total 87.48 (81 + 8 % tax) | Observed | evidence/D-06-no-so-restrict.json (step rb) |
| X-16 | restrict_to_companies, allowed_companies | Sales Invoice (customer field) | Checked (when the customer is picked) | The customer search and link check of a document in another company return nothing, and the customer field stays empty. A check on save was not reached | Observed | evidence/D-06-no-so-restrict.json (steps c2f, c2b) |
| X-17 | on_hold, is_frozen, disabled | Sales Invoice | Checked | On hold and frozen: save rejected by the server (M-34, M-35); disabled: not offered when picking | Observed | evidence/D-06-hold-flags.json; evidence/D-06-disabled-frozen.json |
| X-18 | credit_limits (customer, else customer group) | Sales Order, Sales Invoice | Checked | Checked on submit (M-33); bypass at sales order skips the Sales Order check only | Observed | evidence/D-05-credit-over-2.json; evidence/D-05-bypass-so.json; evidence/D-05-bypass-si-2.json |
| X-19 | accounts row (RUN-02 Debtors USD - OTC), default_currency USD | Sales Invoice | Copied | debit_to RUN-02 Debtors USD - OTC instead of Debtors - OTC; party account currency USD; invoice currency USD, exchange rate 4.5 | Observed | evidence/X-debit-currency.json (steps 6-7) |
| X-20 | default_currency USD (no accounts row) | Sales Invoice | Copied | Invoice currency USD (rate 4.5) while debit_to stays Debtors - OTC (MYR); draft ACC-SINV-2026-00010 saved without a message; the currency comes from the customer | Observed | evidence/X-debit-currency.json (steps 14-15, sv) |
| X-21 | Lead (source of the customer) | Customer (Lead > Create > Customer) | Copied (into the customer) | customer_name RUN-02 Lead Org, type Company, contact RUN-02 Lead, email and first name from the lead; saved with lead_name CRM-LEAD-2026-00001; group and territory empty; lead modified too | Observed | evidence/X-lead-convert.json (steps cust, sv, rb, lead) |
| X-22 | customer (party) | Payment Entry (from Sales Invoice ACC-SINV-2026-00008) | Copied | payment_type Receive, party_type Customer, party and party_name, paid_from Debtors - OTC; submitted ACC-PAY-2026-00001; invoice Paid, outstanding 0 | Observed | evidence/X-payment.json (steps pay, sv, yes, rb, si) |
| X-23 | Customer created from a lead | Lead, Opportunity | - | Lead status Converted; opportunity CRM-OPP-2026-00001 changed to Opportunity From Customer, party RUN-02 Lead Org; customer opportunity_name and prospect_name stayed empty on this path | Observed | evidence/L-list-actions-2.json (steps opp, lead); screenshots/X-opp-list-03-crw.png; evidence/X-lead-convert.json (rb) |
| X-24 | customer (any) | Point of Sale page | - | POS found the open entry POS-OPE-2026-00001, started a Sales Invoice (S-19) with price list Standard Selling and loaded the customer list without filters; picking a customer not reached | Observed | evidence/X-pos.json (step 1) |

## 7. Settings that change rules

Settings were only read (whole records on 2026-11-26). The ones that shape customer rules are Selling Settings, which set naming by Customer Name and do not require a Sales Order or Delivery Note, and Accounts Settings, which set the credit controller, overdue billing, loyalty, the address tax category and multi-currency. Global Defaults and the company record give the default company, currency MYR and the receivable account. Rows marked Inferred name a setting whose effect was not tested apart from other causes. Proof files are in `evidence/S-settings-read-bodies/` (from `evidence/S-settings-read.json`).

| ID | Settings page | Setting | Current value | What it changes | Rules affected | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S-01 | Selling Settings | Customer Naming By (cust_master_name) | Customer Name | The record name is the customer name (duplicates get " - 1"); the naming series sent by the dialog is not used | D-01, F-DL-13, F-DL-15, F-DL-35 | Observed | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json |
| S-02 | Selling Settings | Sales Order required (so_required) | No | Invoices went ahead without a Sales Order for the customers tested, with the customer box checked or not | D-06, F-ST-01 | Observed | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json; evidence/D-06-no-so-restrict.json |
| S-03 | Selling Settings | Delivery Note required (dn_required) | No | Same for delivery notes; the customer box dn_required had no visible effect | D-06 | Observed | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json |
| S-04 | Selling Settings | Default Customer Group (customer_group), Default Territory (territory) | empty, empty | A new customer from the dialog keeps group and territory empty | F-DL-13 | Observed | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json |
| S-05 | Selling Settings | Default Price List (selling_price_list) | Standard Selling | Price list of a new document before a customer with its own (or group) price list is picked | X-04, X-14 | Inferred | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json |
| S-06 | Selling Settings | Other fields (maintain_same_sales_rate 0, validate_selling_price 0, allow_multiple_items 1, enable_tracking_sales_commissions 0, hide_tax_id 0, ...) | see file | No customer rule seen depends on them | - | Observed | evidence/S-settings-read-bodies/request-2-method_frappe_client_get_doctype_Selling_Settings.json |
| S-07 | Accounts Settings | Enable Overdue Billing Threshold (enable_overdue_billing_threshold) | 0 | The credit limit help text says invoices are blocked when overdue exceeds the Overdue Limit only if this is on; the Overdue Limit field is hidden on this site | F-AC-25 | Inferred | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json |
| S-08 | Accounts Settings | Credit Controller (credit_controller) | empty | Role allowed to submit over the credit limit. With it empty, Administrator was also stopped (M-33); a link between the two was not tested | D-05, M-33 | Observed | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json; evidence/D-05-credit-over-2.json |
| S-09 | Accounts Settings | Enable Loyalty Point Program (enable_loyalty_point_program) | 0 | Loyalty point use on invoices; the customer loyalty_program was still assigned on save (D-04) | D-04 | Inferred | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json |
| S-10 | Accounts Settings | Determine Address Tax Category From | Billing Address | Tax category may come from the customer's billing address; test customers had no address, so the customer tax category was used | D-08 | Inferred | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json |
| S-11 | Accounts Settings | Automatically Fetch Payment Terms | 0 | Payment terms on invoices made from orders are not refetched automatically | X-06 | Inferred | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json |
| S-12 | Accounts Settings | Allow multi-currency invoices against single party account | 0 | Party account currency must match (M-28) | F-AC-17, F-AC-37 | Inferred | evidence/S-settings-read-bodies/request-3-method_frappe_client_get_doctype_Accounts_Settings.json |
| S-13 | CRM Settings | Auto Creation of Contact (auto_creation_of_contact) | 1 | Contacts created when a lead is converted | X-21 | Inferred | evidence/S-settings-read-bodies/request-5-method_frappe_client_get_doctype_CRM_Settings.json |
| S-14 | Global Defaults | Default Company, Default Currency, Country | OUR TEST COMPANY, MYR, Malaysia | New table rows (accounts, credit limits, supplier numbers, companies) are filled with OUR TEST COMPANY; MYR is the company currency in M-28 | F-AC-02, F-AC-27, F-MI-14, F-AC-32, F-AC-17 | Observed | evidence/S-settings-read-bodies/request-6-method_frappe_client_get_doctype_Global_Defaults.json |
| S-15 | Company OUR TEST COMPANY | Default Receivable Account (default_receivable_account) | Debtors - OTC | Used as debit_to on invoices when the customer has no accounts row | X-13, D-07 | Observed | evidence/S-settings-read-bodies/request-9-resource_Company_OUR_TEST_COMPANY.json; evidence/X-dn-si-group.json |
| S-16 | Company OUR TEST COMPANY | credit_limit, default_currency, enable_perpetual_inventory | 0, MYR, 1 | Company credit limit 0 (no company-level limit seen); MYR company currency | D-05, F-AC-17 | Observed | evidence/S-settings-read-bodies/request-9-resource_Company_OUR_TEST_COMPANY.json |
| S-17 | System Settings | Date format, number format, float precision, time zone, language | dd-mm-yyyy, #,###.##, 3, Asia/Kuala_Lumpur, en | Date entry format (M-26); language default en on new customers | F-ST-07, F-MI-03 | Observed | evidence/S-settings-read-bodies/request-7-method_frappe_client_get_doctype_System_Settings.json |
| S-18 | Stock Settings | allow_negative_stock, over_delivery_receipt_allowance | 0, 0 | Delivery of stock items limited by stock (not tested with customers) | - | Observed | evidence/S-settings-read-bodies/request-4-method_frappe_client_get_doctype_Stock_Settings.json |
| S-19 | POS Settings | Invoice type (invoice_type) | Sales Invoice | POS uses Sales Invoice | X-24 | Observed | evidence/S-settings-read-bodies/request-8-method_frappe_client_get_doctype_POS_Settings.json |

## 8. Permissions

These are the role permissions on Customer as set on this site. There are no custom permissions, so the standard rows apply. Only Sales Master Manager can delete customers and change company restrictions (field level 1). Sales User can create and edit customers. Sales Manager, the accounts roles and the stock roles can only read and report. Many other roles can only select a customer in link fields. Customer is not submittable. All tests ran as Administrator, so the table was read, not tested with other users. Proof for every row: `evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json` (standard rows), `request-3-...Custom_DocPerm...json` (empty), `evidence/P-customer-perms.json` (step permlevels).

| ID | Role | Read | Write | Create | Delete | Submit | Report | Export | Other | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P-01 | Sales Master Manager (level 0) | y | y | y | y | n | y | y | Import, Share, Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-02 | Sales Master Manager (level 1) | y | y | n | n | n | n | n | Level 1 fields: restrict_to_companies, allowed_companies and their section | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-03 | Sales User (level 0) | y | y | y | n | n | y | n | Share, Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-04 | Sales Manager (level 0) | y | n | n | n | n | y | n | Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-05 | Accounts Manager (level 0) | y | n | n | n | n | y | n | Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-06 | Accounts User (level 0) | y | n | n | n | n | y | n | Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-07 | Stock Manager (level 0) | y | n | n | n | n | y | n | Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-08 | Stock User (level 0) | y | n | n | n | n | y | n | Print, Email | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-09 | Fulfillment User, Delivery User, Delivery Manager, HR Manager, HR User, Quality Manager, Website Manager, Projects Manager, Projects User, Employee, Maintenance User, Maintenance Manager, Purchase Master Manager, Support Team (level 0) | n | n | n | n | n | n | n | Select only (can pick a customer in link fields) | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |
| P-10 | Field permission levels | - | - | - | - | - | - | - | Only restrict_to_companies, allowed_companies and company_restrictions_section have level 1: only Sales Master Manager can change company restrictions; Sales User can create customers but cannot set them | Observed | evidence/P-customer-perms.json (step permlevels) |
| P-11 | Customer (role given to portal users, M-25) | n | n | n | n | n | n | n | No permission row on Customer | Observed | evidence/P-customer-perms-bodies/request-2-method_frappe_client_get_list_doctype_DocPerm_parent_DocType_fields_role_permlev.json |

## 9. Messages

Thirty-seven messages were seen. Browser messages ("Missing Values Required" in the dialog, "Missing Fields" in the full form) stop the save before any request is sent. Server messages come back after the request: they either reject the save (HTTP 409, 417 or 500) or appear as a note on a successful save (M-09, M-25, M-27).

| ID | Exact text | Trigger | Source (Browser / Server) | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| M-01 | Title "Missing Values Required"; "Following fields have missing values: Customer Name" | Dialog Save with Customer Name empty | Browser (no save request) | F-DL-01, F-DL-40 | Observed | evidence/dialog-save-empty.json; screenshots/dialog-save-empty-05-w3.png |
| M-02 | Title "Missing Values Required"; "Following fields have missing values: Address Line 1; City" | Dialog Save with Country (and Line 2, State, ZIP) set and Address Line 1 and City empty | Browser (no save request) | F-DL-23, F-DL-30, F-DL-60 | Observed | evidence/F-DL-address-all.json; screenshots/F-DL-address-all-16-a15.png |
| M-03 | `<customer name> saved` (bottom-right notice, e.g. "RUN-02 A City saved") | Successful dialog Save | Browser | FL-01.10 | Observed | screenshots/F-DL-address-line1-city-17-b7.png |
| M-04 | Title "Missing Values Required"; "Following fields have missing values: City; Country" | Dialog Save with only Address Line 1 filled | Browser (no save request) | F-DL-24 | Observed | screenshots/F-DL-address-singles-1-11-shotLine1.png |
| M-05 | Title "Missing Values Required"; "Following fields have missing values: Address Line 1; Country" | Dialog Save with only City filled | Browser (no save request) | F-DL-25 | Observed | screenshots/F-DL-address-singles-1-23-shotCity.png |
| M-06 | "not-an-email is not a valid Email Address" (title "Message", red) | Dialog Save with Email Id "not-an-email" | Server (HTTP 417, InvalidEmailAddressError) | F-DL-32 | Observed | evidence/F-DL-email-wrong.json; screenshots/F-DL-email-wrong-11-svw.png |
| M-07 | "abc-phone is not a valid Phone Number" (title "Message", red) | Dialog Save with Mobile Number "abc-phone" | Server (HTTP 417, InvalidPhoneNumberError) | F-DL-33 | Observed | evidence/F-DL-mobile-wrong.json; screenshots/F-DL-mobile-wrong-11-svw.png |
| M-08 | "Name cannot contain special characters like '<', '>'" (title "Message", red; sent as &lt; and &gt;) | Dialog Save with < and > in Customer Name, First Name or Last Name | Server (HTTP 409, NameError) | F-DL-34, F-DL-38, F-DL-62 | Observed | evidence/F-DL-name-values.json |
| M-09 | "Changed customer name to 'RUN-02 C First - 1' as 'RUN-02 C First' already exists." (title "Note", yellow) | Dialog Save with a Customer Name that already exists | Server (HTTP 200, customer saved) | F-DL-35, D-01 | Observed | evidence/F-DL-name-values.json |
| M-10 | "0121111111, 0122222222 is not a valid Phone Number" (title "Message", red) | Dialog Save with two phone numbers separated by a comma | Server (HTTP 417, InvalidPhoneNumberError) | F-DL-44 | Observed | evidence/F-DL-type-change-long.json |
| M-11 | Title "Server Error"; "MySQLdb.DataError: (1406, "Data too long for column 'name' at row 1")"; "Possible source of error: erpnext (app)"; button "Copy error to clipboard" | Dialog Save with a 140-character First Name or Last Name | Server (HTTP 500, DataError) | F-DL-45, F-DL-63 | Observed | evidence/F-DL-type-change-long.json; screenshots/F-DL-type-change-long-28-c6.png |
| M-12 | Title "Missing Values Required" (red); "Following fields are mandatory to create address: Country" | Full form Save after Edit Full Form, with Address Line 1, City and Country filled in the dialog before the switch | Server (HTTP 417, ValidationError) | FL-02.4, D-03 | Observed | evidence/FL-02-switch-save.json; screenshots/FL-02-switch-save-28-svw.png |
| M-13 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: Customer Name is required." | Full form Save with Customer Name empty or spaces only | Browser (no save request) | F-DT-01, F-DT-22, FL-02.5 | Observed | screenshots/FL-02-empty-save-07-svw.png |
| M-14 | "Saved" (green notice) | Successful full form Save | Server (message in the response) | FL-02.6, FL-02.7 | Observed | evidence/FL-02-switch-contact-save.json |
| M-15 | "Company Bank Account: No Such Bank did not match any results." (notice, bottom right) | Leaving a link field with a value not in its list | Browser (after the server check returned no record) | F-DT-09 | Observed | screenshots/F-DT-bad-links-25-m2w.png |
| M-16 | "Alias must be unique" (title "Message") | Full form Save with an alias already used on another customer | Server (HTTP 417, UniqueValidationError) | F-DT-10 | Observed | evidence/F-tabs-invalid-1.json |
| M-17 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: Allowed Companies is required." | Full form Save with Restrict to Companies checked and no company | Browser (no save request) | F-ST-05 | Observed | screenshots/F-ST-cycle-37-rsw.png |
| M-18 | "New credit limit is less than current outstanding amount for the customer. Credit limit has to be atleast 0.0" (title "Message", red) | Credit limit below the outstanding amount (-100 without transactions; 500 with open orders, "atleast 1063.64"; Get Customer Group Details, "atleast 11700.0") | Server (HTTP 417, ValidationError) | F-AC-04, F-AC-38, L-06 | Observed | evidence/F-AC-credit-limit.json |
| M-19 | "Credit limit is already defined for the Company OUR TEST COMPANY" (title "Message", red) | Two credit limit rows for the same company | Server (HTTP 417, ValidationError) | F-AC-06 | Observed | evidence/F-AC-credit-limit-2.json; screenshots/F-AC-credit-limit-2-19-d1sw.png |
| M-20 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: Represents Company is required." | Full form Save with Is Internal Customer checked and no company | Browser (no save request) | F-AC-11, F-AC-29 | Observed | screenshots/F-AC-internal-empty-07-i1sw.png |
| M-21 | Title "Internal Customer Already Exists" (red); "Internal Customer RUN-01 Internal already exists for OUR TEST COMPANY. Disable it to make this Customer internal." | Is Internal Customer with a company already represented by another customer | Server (HTTP 417, ValidationError) | F-AC-12 | Observed | evidence/F-AC-internal-used.json; screenshots/F-AC-internal-used-13-i1sw.png |
| M-22 | Title "Value too big" (red); "Customer RUN-02 Details OK: 'Tax ID' (`<entered value>`) will get truncated, as max characters allowed is 140" | Tax ID over 140 characters with special characters | Server (HTTP 417, CharacterLengthExceededError) | F-TX-05 | Observed | evidence/F-TX-MI-values.json |
| M-23 | "Total contribution percentage should be equal to 100" (title "Message", red) | Sales team rows whose contributions do not total 100 (0, 150, text, empty) | Server (HTTP 417, ValidationError) | F-SA-08, F-SA-11, F-SA-23 | Observed | evidence/F-SA-valid-2.json; screenshots/F-SA-valid-2-23-rb_t.png |
| M-24 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: In Customer Portal Users, User is required in row 2." | Portal user row with an empty user | Browser (no save request) | F-PU-02, F-PU-07, F-PU-08 | Observed | screenshots/F-PU-valid-14-rb_contacts.png |
| M-25 | "Added Customer Role to User `run02.portal1@example.com`." (alert) | Portal user that did not have the Customer role | Server (HTTP 200, saved) | F-PU-04, F-PU-06 | Observed | evidence/F-PU-dup.json |
| M-26 | "Date Invalid date must be in format: dd-mm-yyyy" (title "Message", blue) | Leaving Release Date with the text "not a date" | Browser (on leaving the field) | F-ST-07 | Observed | screenshots/F-ST-release-date-21-shotText.png |
| M-27 | "Multiple Loyalty Programs found for Customer RUN-02 C FM. Please select manually." (title "Message") | Save when two auto opt-in loyalty programs match the customer | Server (HTTP 200, saved) | D-04, F-DT-26 | Observed | evidence/D-04-loyalty-auto.json; screenshots/D-04-loyalty-auto-23-rb_two.png |
| M-28 | "Receivable Account: RUN-02 Debtors USD - OTC (USD) must be in either customer billing currency: None or Company default currency: MYR" (title "Message", red) | Accounts row whose account currency differs from the customer billing currency and the company currency | Server (HTTP 417, ValidationError) | F-AC-17 | Observed | evidence/F-AC-accounts-rows.json |
| M-29 | "There can only be 1 Account per Company in Customer RUN-02 A City" (title "Message", red) | Two accounts rows for the same company | Server (HTTP 417, DuplicatePartyAccountError) | F-AC-20 | Observed | evidence/F-AC-accounts-rows-2.json |
| M-30 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: In Default Accounts, Company is required in row 2." | Accounts (or companies) row whose company is empty | Browser (no save request) | F-AC-24, F-AC-34 | Observed | screenshots/F-AC-accounts-company-26-rb_badco.png |
| M-31 | Title "Missing Fields" (red); "Please fill the following mandatory fields before saving: In Sales Team, Sales Person is required in every row." | Sales team row whose sales person is empty | Browser (no save request) | F-SA-20, F-SA-21 | Observed | screenshots/F-SA-person-values-40-rb_dis.png |
| M-32 | "Both Receivable Account: RUN-02 Debtors USD - OTC and Advance Account: RUN-02 Customer Advances - OTC must be of same currency for company: OUR TEST COMPANY" (title "Message", red) | Accounts row whose receivable and advance accounts have different currencies | Server (HTTP 417) | F-AC-36 | Observed | screenshots/F-unsaved-usd-33-rb_cur.png |
| M-33 | Title "Credit Limit Crossed" (red); "Credit limit has been crossed for customer RUN-02 X Group (10636.36/5000.0). Please contact any of the following users to extend the credit limits for RUN-02 X Group:" followed by one site user (not repeated here); button "Send Email" | Submit of a Sales Order or Sales Invoice over the credit limit | Server (HTTP 417, ValidationError) | D-05, X-18, S-08 | Observed | evidence/D-05-credit-over-2.json; screenshots/D-05-credit-over-2-28-rb.png |
| M-34 | "RUN-02 Details OK is blocked so this transaction cannot proceed" (title "Message", red) | Save of a Sales Invoice for a customer on hold (release date in the future) | Server (HTTP 417, ValidationError) | D-06, X-17 | Observed | evidence/D-06-hold-flags.json |
| M-35 | "Customer RUN-02 A Zip is frozen" (title "Message", red) | Save of a Sales Invoice for a frozen customer (user Administrator) | Server (HTTP 417, PartyFrozen) | D-06, X-17 | Observed | evidence/D-06-disabled-frozen.json |
| M-36 | "Sales Invoice ACC-SINV-2026-00009: Submitted Record cannot be deleted. You must Cancel it first." (title "Message", red; "Cancel" is a link to the documentation) | Delete of a customer that has a submitted Sales Invoice | Server (HTTP 417, ValidationError, delete_all_linked_docs) | L-08 | Observed | evidence/L-delete-2.json |
| M-37 | "Another Customer with name RUN-02 C First exists, select another name" (title "Message", red) | Rename to the name of another customer without "Merge with existing" | Server (HTTP 417, frappe.rename_doc) | L-11 | Observed | evidence/L-rename-2.json |

## 10. Unknowns

These are the points the run could not confirm. Each row says why. Most cases fall into three groups. Some server checks are never reached because the browser blocks or empties the value first. Some tests needed a settings change, a new user or an action that cannot be undone, all of which the Data rules forbid. In other cases two possible causes could not be told apart. Rows 1 to 19 come from `findings/unknowns.md` (old numbers in brackets). Rows 20 to 33 collect the "not separated" or "not checked" points stated inside other findings, plus statements corrected during the analysis check.

| # | What is unknown | Why it could not be confirmed | Related IDs |
| --- | --- | --- | --- |
| 1 | Intended run name (old 1) | The prompt had the unfilled placeholder `<run name>`; run-02 / prefix RUN-02 was chosen because RUN-01 records from an earlier run exist on the site | - |
| 2 | Dialog Country: behaviour with a disabled / not allowed record (old 2) | Skipped: Country records have no disabled field | F-DL-64 |
| 3 | Server check for text over 140 characters (old 3) | The dialog cuts values to 140 before sending; on the full form values over 140 were stored as 140 without a message, but the request bodies were not captured, so browser or server cutting was not separated | F-DL-36, F-DL-45, F-DL-56, F-DL-59, F-DL-68, F-DT-13, F-DT-23, F-TX-11 |
| 4 | Server check for spaces-only Customer Name, Address Line 1, City (old 4) | The browser clears the spaces and blocks Save in the dialog and the full form; the Address form was not tried | F-DL-40, F-DL-60, F-DT-22 |
| 5 | Server check for an empty Customer Type (old 5) | Neither the dialog nor the full form list has an empty option | F-DL-67, F-DT-33 |
| 6 | Whether the dialog asks for confirmation when closed with values entered (old 6) | Only the state after reopening was captured | F-DL-65 |
| 7 | Cause of address values lost when fields are filled without a pause (old 7) | Tool input and dialog refresh could not be told apart; human typing speed not tested | F-DL-23 |
| 8 | Server check for a release date that is not a date (old 13) | The browser empties the field (M-26); no other screen holding this field was found | F-ST-07 |
| 9 | Why a supplier_numbers row typed with a company that does not exist is saved with OUR TEST COMPANY (old 14) | Browser restoring the row's default and server filling the default were not separated; request body not decoded | F-MI-22 |
| 10 | Server check for an accounts or companies row without company (old 15) | The browser blocks Save (M-30, F-AC-34); no other screen edits these tables | F-AC-24, F-AC-34 |
| 11 | credit_limits.overdue_billing_threshold (Overdue Limit): empty, 0, negative, decimal, very large and text values, and its effect on invoices (old 16) | Skipped: the field is hidden on this site, so it cannot be entered in the form; making it visible would change site setup | F-AC-25, S-07 |
| 12 | Why an internal customer saved earlier can be saved with represents_company cleared, while a new internal setting without it is blocked (old 17) | Repeated once with the same result; the form code was not analysed | F-AC-11, F-AC-33 |
| 13 | sales_team.contact_no and sales_team.incentives: behaviour with any value (old 18) | Skipped: both are hidden in the row editor and have no grid input on this site | F-SA-22 |
| 14 | portal_users.user with a system user: saved or rejected, and whether the Customer role is added (old 19) | Skipped: saving would add the Customer role to a system user not created by this run | F-PU-03, F-PU-04 |
| 15 | Server check for a disabled customer on a sales document (old 20) | The document form never sends the disabled customer (not listed, emptied after the check); no other allowed screen sends it | D-06, F-ST-04, X-17 |
| 16 | D-01 naming when "Customer Naming By" is Naming Series; D-06 when Selling Settings require a Sales Order / Delivery Note (old 21) | Skipped: both need a change of Selling Settings, which the Data rules forbid | D-01, D-06, S-01, S-02, S-03 |
| 17 | How the permissions behave for a non-Administrator user (old 22) | Skipped: all tests ran as Administrator; a user with only those roles would have to be created, which the Data rules do not allow | P-01 to P-11 |
| 18 | Rename with "Merge with existing" (old 23) | Skipped: cannot be undone and would remove a customer kept as evidence | L-10, L-11 |
| 19 | Which customer values POS copies, and whether POS blocks disabled / on-hold customers (old 24) | Skipped: the POS customer field selector failed; the POS customer list is unfiltered | X-24 |
| 20 | Cause of the HTTP 500 for a long First Name or Last Name | Likely the contact record name (person name + "-" + customer name) exceeding the name column; not separated | F-DL-45, F-DL-63, M-11 |
| 21 | Whether list filters other than on_hold are carried into a new customer | Only the on_hold = 1 filter was tested | F-DL-14 |
| 22 | Whether the browser or the server empties an alias of spaces only | Not separated | F-DT-11 |
| 23 | Whether the browser or the server turns text in a number field into 0 | Request bodies not captured | F-AC-05, F-SA-04 |
| 24 | Whether Tax ID is rejected for its special characters or for its length after escaping | Special characters alone and length alone were not separated | F-TX-05, F-TX-11, M-22 |
| 25 | Why `<` `>` in Customer Name are rejected on creation but accepted on a saved record | The reason for the difference was not tested | F-DL-34, F-DT-24 |
| 26 | Whether the list hides an already chosen allowed company or the browser drops it | Not separated (the search still returned it) | F-ST-10 |
| 27 | Whether pressing Tab or opening the More Info tab added the unrequested supplier_numbers row | Not separated | F-MI-04 |
| 28 | Whether an in-app navigation away from an unsaved full form asks for confirmation | Only navigation by address was tried | FL-02.8 |
| 29 | Whether currency and language on Quotation / Sales Order come from the customer | The customer's values equal the company / site defaults (MYR, en); the currency source was proven only on the Sales Invoice (X-20) | X-05, X-10, X-20 |
| 30 | Whether restrict_to_companies is also checked on save of a document of another company | The customer could not be put on such a document (search and link check return nothing), so a save with it was not reached. Moved here from X-16 during the analysis check | X-16, F-ST-09 |
| 31 | Effect of the settings labelled Inferred | Each setting was read but its effect was not tested apart from other causes (Data rules: settings read-only) | S-05, S-07, S-09, S-10, S-11, S-12, S-13 |
| 32 | Whether the empty Credit Controller is why Administrator was stopped by the credit limit | Only one value of the setting could be seen; moved here from S-08 during the analysis check | S-08, M-33 |
| 33 | Server check for link values that do not exist or are disabled | In every case the browser emptied the field after the server check returned no record, so the save never carried the bad value | F-DT-09, F-DT-19, F-TX-12, F-MI-11, F-SA-16, F-AC-21 |

## 11. Records created

All test records use the prefix RUN-02. The setup records (first block) were created between test sessions through the ERPNext API with the user's permission, as test data rather than findings. They are kept, with no rule IDs of their own unless a finding used them. Records created during the tests are listed with the rules they prove. RUN-02 A Country was deleted on purpose in L-09.

| Type | Name | Kept as evidence? | Used for (IDs) |
| --- | --- | --- | --- |
| Company | RUN-02 COMPANY (R02, MYR, Malaysia; its accounts, warehouses and cost centers created with it) | Yes | F-AC-13, F-AC-19, F-ST-08 to F-ST-11, D-06 |
| Account | RUN-02 Bank - OTC; RUN-02 Bank 2 - OTC; RUN-02 Debtors - OTC; RUN-02 Debtors USD - OTC; RUN-02 Debtors Disabled - OTC; RUN-02 Customer Advances - OTC | Yes | F-AC-16 to F-AC-18, F-AC-22, F-AC-36, F-AC-37, X-19 |
| Bank / Bank Account | RUN-02 Bank; RUN-02 Company Acct - RUN-02 Bank; RUN-02 Company Acct Disabled - RUN-02 Bank; RUN-02 Not Company Acct - RUN-02 Bank | Yes | F-DT-16 |
| Price List | RUN-02 Selling (MYR); RUN-02 Selling USD; RUN-02 Selling Disabled | Yes | F-DT-17, X-04, X-14 |
| Currency Exchange | 2026-11-25 USD to MYR 4.5 (site-wide from that date) | Yes | X-19, X-20 |
| Payment Term / Payment Terms Template | RUN-02 Net 30; RUN-02 Terms Net 30; RUN-02 Terms 50-50 | Yes | F-DT-15, X-06, X-14 |
| Sales Partner | RUN-02 Partner A (5%); RUN-02 Partner B (10%) | Yes | F-SA-09, F-SA-10, X-08 |
| Sales Person | RUN-02 Person A (5); RUN-02 Person B (10); RUN-02 Person Disabled | Yes | F-SA-07, F-SA-08, F-SA-12, F-SA-20 |
| User and its Contact | run02.portal1, run02.portal2, run02.disabled (disabled) at example.com, website users; contacts RUN-02 Portal1, RUN-02 Portal2, RUN-02 Disabled | Yes | F-PU-04, F-PU-06, F-PU-07, F-SA-06, F-SA-16 |
| Customer Group | RUN-02 Group (price list, terms, credit limit 5000); RUN-02 Group Pricing; RUN-02 Group Loyalty One; RUN-02 Group Loyalty Two | Yes | F-DT-35, D-04, D-05, X-14, X-15 |
| Loyalty Program | RUN-02 Loyalty Auto; RUN-02 Loyalty Multi A; RUN-02 Loyalty Multi B (auto opt-in); RUN-02 Loyalty (not auto) | Yes | D-04, F-DT-32 |
| Tax Category | RUN-02 Tax Category; RUN-02 Tax Category B; RUN-02 Tax Category Disabled | Yes | F-TX-06, D-08 |
| Sales Taxes and Charges Template / Tax Rule | RUN-02 Tax A 8 - OTC; RUN-02 Tax B 3 - OTC; ACC-TAX-RULE-2026-00001; ACC-TAX-RULE-2026-00002 | Yes | D-08, X-07 |
| Tax Withholding Group / Category | RUN-02 TW Group; RUN-02 TW Group B; RUN-02 TW Category (2%); RUN-02 TW Category B (5%) | Yes | F-TX-07, F-TX-08 |
| Item / Item Price / Stock Entry | RUN-02 ITEM (stock); RUN-02 SERVICE; prices; MAT-STE-2026-00001 (submitted) | Yes | D-05, D-06, X-15 |
| Pricing Rule | PRLE-0001 RUN-02 Pricing 10 | Yes | X-15 |
| Lead / Opportunity / Prospect | CRM-LEAD-2026-00001 (RUN-02 Lead Org); CRM-OPP-2026-00001; RUN-02 Prospect | Yes | X-21, X-23 |
| POS Profile / POS Opening Entry | RUN-02 POS; POS-OPE-2026-00001 (submitted) | Yes | X-24 |
| Customer | RUN-02 Filtered List | Yes | F-DL-13, F-DL-14, F-DL-15 |
| Customer + Contact | RUN-02 Contact All; RUN-02 First RUN-02 Last-RUN-02 Contact All | Yes | F-DL-16, F-DL-18 |
| Customer + Contact | RUN-02 C First; RUN-02 OnlyFirst-RUN-02 C First | Yes | F-DL-17 |
| Customer + Contact | RUN-02 C Last (renamed to RUN-02 C Last Renamed); RUN-02 OnlyLast-RUN-02 C Last | Yes | F-DL-17, L-10, L-11 |
| Customer + Contact | RUN-02 C Email; RUN-02 C Email-RUN-02 C Email | Yes | F-DL-17 |
| Customer + Contact | RUN-02 C Mobile; RUN-02 C Mobile-RUN-02 C Mobile | Yes | F-DL-17, F-DT-21 |
| Customer + Contact | RUN-02 C FL; RUN-02 A B-RUN-02 C FL (later changed by an interrupted, unrecorded capture) | Yes | F-DL-19 |
| Customer + Contact | RUN-02 C FE; RUN-02 A-RUN-02 C FE | Yes | F-DL-19, F-MI-12 to F-MI-23 |
| Customer + Contact | RUN-02 C FM; RUN-02 A-RUN-02 C FM | Yes | F-DL-19, F-DT-23 to F-DT-26 |
| Customer + Contact | RUN-02 C LE; RUN-02 B-RUN-02 C LE | Yes | F-DL-19, F-AC-29 to F-AC-35 |
| Customer + Contact | RUN-02 C LM; RUN-02 B-RUN-02 C LM | Yes | F-DL-20, F-AC-15, F-DT-30 to F-DT-32, F-PU-06 to F-PU-08 |
| Customer + Contact | RUN-02 C EM; RUN-02 C EM-RUN-02 C EM | Yes | F-DL-20, F-DT-34, F-SA-18 to F-SA-24 |
| Customer + Contact | RUN-02 Indiv Jane Doe; RUN-02 Indiv Jane Doe-RUN-02 Indiv Jane Doe | Yes | F-DL-02, F-DL-21, F-DT-29 |
| Customer + Contact | RUN-02 Partners; RUN-02 Partners-RUN-02 Partners | Yes | F-DL-02 |
| Customer | RUN-02 A Line1 (address value not sent; later restrict_to_companies on and off) | Yes | F-DL-23, F-ST-08 to F-ST-12 |
| Customer | RUN-02 A City (address value not sent; later USD billing, accounts rows, a credit limit row without company) | Yes | F-DL-23, F-AC-16 to F-AC-28, F-AC-36, F-AC-37, X-19 |
| Customer | RUN-02 A Line2 | Yes | F-DL-26 |
| Customer | RUN-02 A State (later disabled); RUN-02 A Zip (later frozen) | Yes | F-DL-27, D-06 |
| Customer | RUN-02 A Country (saved with name only) | No (deleted in L-09) | L-09 |
| Customer + Address | RUN-02 A Three; RUN-02 A Three-Billing | Yes | F-DL-28, F-DL-29, F-DL-53 |
| Customer + Contact + Address | RUN-02 A Full; RUN-02 Full-RUN-02 A Full; RUN-02 A Full-Billing | Yes | F-DL-31, F-DL-53 |
| Customer | RUN-02 C First - 1 | Yes | F-DL-35 |
| Customer | RUN-02 Long 1234567890... (140 characters) | Yes | F-DL-36 |
| Customer + Contact | RUN-02 Sp Contact; RUN-02 Sp Contact-RUN-02 Sp Contact | Yes | F-DL-39 |
| Customer + Contact | RUN-02 Sp2 & " ' % / \ # ; (e-acute, Chinese character) and its contact | Yes | F-DL-41 |
| Customer + Contact | RUN-02 Dup Contact; RUN-02 Dup Contact-RUN-02 Dup Contact | Yes | F-DL-42 |
| Customer + Contact | RUN-02 Two Emails; RUN-02 Two Emails-RUN-02 Two Emails | Yes | F-DL-43, F-DL-55 |
| Customer | RUN-02 P L2State (later so_required 1); RUN-02 P L2Zip (later dn_required 1); RUN-02 P StateZip (later restricted to RUN-02 COMPANY) | Yes | F-DL-49, D-06, X-22 |
| Customer | RUN-02 Country Cleared | Yes | F-DL-52 |
| Customer + Address | RUN-02 Addr Special; RUN-02 Addr Special-Billing | Yes | F-DL-54 |
| Customer + Address | RUN-02 Addr Long; RUN-02 Addr Long-Billing | Yes | F-DL-56 |
| Customer + Address | RUN-02 Addr Used; RUN-02 Addr Used-Billing | Yes | F-DL-57 |
| Customer + Address | RUN-02 Addr Spaces; RUN-02 Addr Spaces-Billing | Yes | F-DL-58 |
| Customer + Address | RUN-02 Addr Long2; RUN-02 Addr Long2-Billing | Yes | F-DL-59 |
| Customer + Contact | RUN-02 Type Change; RUN-02 Tc Type Change-RUN-02 Type Change | Yes | F-DL-61 |
| Customer | RUN-02 Bad Country | Yes | F-DL-66 |
| Customer | RUN-02 Switch Contact (full form, no contact created) | Yes | FL-02.6, FL-02.7 |
| Customer | RUN-02 Details OK | Yes | F-DT-02 to F-DT-08, F-PU-04, D-06 |
| Customer | RUN-02 X Copy (later billing currency MYR to USD) | Yes | X-01 to X-13, X-15, X-20, D-07, D-08, L-01, L-07, L-08 |
| Customer | RUN-02 X Group (group RUN-02 Group; later credit limit 2000 with bypass, tax category RUN-02 Tax Category B) | Yes | F-DT-35, F-AC-38, D-05, D-08, X-14, L-06 |
| Customer Credit Limit | RUN-02 X Group: OUR TEST COMPANY 2000, bypass at sales order | Yes | F-AC-38, D-05 |
| Sales Order | SAL-ORD-2026-00003 (submit rejected at 10636.36, then 1063.64 submitted) | Yes | D-05 |
| Sales Order | SAL-ORD-2026-00004 (10636.36, submitted with bypass) | Yes | D-05 |
| Sales Invoice (draft) | ACC-SINV-2026-00007 (from SAL-ORD-2026-00004; submit rejected for credit limit) | Yes | D-05, L-04 |
| Sales Invoice (submitted) | ACC-SINV-2026-00008 (RUN-02 P L2State); ACC-SINV-2026-00009 (RUN-02 X Copy) | Yes | D-06, X-15, L-08 |
| Sales Invoice (draft) | ACC-SINV-2026-00010 (RUN-02 X Copy in USD) | Yes | X-20 |
| Customer | RUN-02 Lead Org (from Lead CRM-LEAD-2026-00001, contact RUN-02 Lead linked) | Yes | X-21, X-23 |
| Payment Entry (submitted) | ACC-PAY-2026-00001 (pays ACC-SINV-2026-00008) | Yes | X-22 |

## 12. Evidence index

Evidence files are REA captures decoded into `evidence/` (JSON per capture, with `-bodies/` folders of full responses and `-summary.txt` printouts) and `screenshots/`. Small inline REA results are in `evidence/session-bundle.json` (before the REA restart on 2026-11-26) and `evidence/session-bundle-2.json` (after it), cited with their evidence ID.

| File (evidence/ or screenshots/) | What it shows | Related IDs |
| --- | --- | --- |
| evidence/customer-docfields.json | Customer field definitions read from the site (help texts) | F-TX-08 |
| evidence/link-targets.json | Child table definitions, link target lists, Property Setter of naming_series, no custom fields | F-AC-01, F-SA-02, F-PU-01, F-MI-05, F-DT-05, F-DT-07, F-DT-08, F-TX-02 |
| evidence/session-bundle.json | Inline read-backs (contacts, addresses, full records, account manager) | F-DL-21, F-DL-52, F-DL-53, F-DT-21, F-SA-16 |
| evidence/session-bundle-2.json | Inline read-backs after the REA restart | F-DT-34, F-AC-19, F-AC-32, F-AC-33, F-ST-12, F-MI-16 to F-MI-19, F-MI-24 |
| evidence/dialog-open.json; screenshots/dialog-open-03-w2.png | Dialog opened from the list, its layout | FL-01.1, FL-01.2 |
| evidence/dialog-save-empty.json; evidence/dialog-save-empty-05-w3-dom.json; screenshots/dialog-save-empty-05-w3.png | Empty dialog save blocked; dialog input names, maxlength, type options | F-DL-01, F-DL-67, F-DL-68, M-01 |
| evidence/F-DL-filtered-list.json | Dialog save with only a name from a filtered list; request and response | F-DL-13, F-DL-14, F-DL-15, F-MI-03, D-01 |
| evidence/F-DL-contact-all.json; F-DL-contact-singles.json; F-DL-contact-pairs-1.json; F-DL-contact-pairs-2-types.json | Contact field combinations and customer types | F-DL-02, F-DL-16 to F-DL-20, D-02 |
| evidence/F-DL-address-all.json; screenshots/F-DL-address-all-16-a15.png; evidence/F-DL-address-line1-city.json; evidence/F-DL-address-tabbed.json; screenshots/F-DL-address-tabbed-12-c1w.png | Address timing effect and red stars | F-DL-22, F-DL-23, M-02 |
| evidence/F-DL-address-singles-1.json; F-DL-address-singles-3.json; screenshots/F-DL-address-singles-1-11-shotLine1.png; screenshots/F-DL-address-singles-1-23-shotCity.png | Single address fields | F-DL-24 to F-DL-27, M-04, M-05 |
| evidence/F-DL-address-three.json; F-DL-address-full-contact.json; screenshots/F-DL-address-full-contact-46-d6.png | Complete addresses, Country check | F-DL-28 to F-DL-31, D-03, FL-01.3, FL-01.9 |
| evidence/F-DL-address-pairs-1.json to F-DL-address-pairs-4.json and their assert screenshots | Address pairs | F-DL-47 to F-DL-51, FL-01.4 |
| evidence/F-DL-email-wrong.json; F-DL-mobile-wrong.json and screenshots -11-svw | Invalid email and phone | F-DL-32, F-DL-33, M-06, M-07 |
| evidence/F-DL-name-values.json | Name with < >, duplicate name, long name, no customer after rejection | F-DL-34 to F-DL-37, M-08, M-09, D-01, FL-01.7, FL-01.8 |
| evidence/F-DL-special-spaces.json; screenshots/F-DL-special-spaces-35-c6.png | < > in First Name, spaces | F-DL-38 to F-DL-40, D-02 |
| evidence/F-DL-contact-values-2.json | Special characters, duplicate contact values, two emails | F-DL-41 to F-DL-43 |
| evidence/F-DL-type-change-long.json; screenshots/F-DL-type-change-long-28-c6.png | Two phone numbers, long First Name, type change | F-DL-44 to F-DL-46, M-10, M-11 |
| evidence/F-DL-address-special.json; F-DL-address-long-badcountry.json; F-DL-address-used-spaces.json; F-DL-address-long2-spaces2.json; screenshots/F-DL-address-long2-spaces2-49-n9.png | Address values: special, long, used, spaces | F-DL-54 to F-DL-60 |
| evidence/F-DL-type-last-values.json | Type change with First Name, Last Name values, Country fields | F-DL-61 to F-DL-64 |
| evidence/F-DL-close-reopen.json; screenshots/F-DL-close-reopen-10-shotReopen.png | Dialog closed and reopened | F-DL-65 |
| evidence/F-DL-country-unknown.json; screenshots/F-DL-address-long-badcountry-34-n7w.png | Country that does not exist | F-DL-66 |
| evidence/F-DL-type-empty.json | No empty Customer Type option | F-DL-67 |
| evidence/FL-02-switch.json; screenshots/FL-02-switch-14-fullw.png | Switch to the full form, its layout | FL-02.1, FL-02.2 |
| evidence/FL-02-switch-save.json; screenshots/FL-02-switch-save-28-svw.png | Full form save after a full address in the dialog | FL-02.4, M-12 |
| evidence/FL-02-switch-contact-save.json; screenshots/FL-02-switch-contact-save-16-svw.png | Full form save after contact values in the dialog | FL-02.6, FL-02.7, M-14 |
| evidence/FL-02-empty-save.json; screenshots/FL-02-empty-save-07-svw.png | Full form save with empty name | F-DT-01, FL-02.5, M-13 |
| evidence/F-DT-valid.json; F-DT-bad-links.json; screenshots/F-DT-bad-links-25-m2w.png | Details tab lists, valid save, values not in lists | F-DT-02 to F-DT-09, M-15, D-04 |
| evidence/F-DT-alias-type.json; F-DT-terms-bank.json; F-DT-name-spaces.json; F-DT-name-values.json; F-DT-cleared.json; F-DT-gender.json; F-DT-gender-27-rb_clr-dom.json; F-DT-loyalty.json | Details tab value tests on saved records | F-DT-11 to F-DT-33 |
| evidence/F-tabs-valid-1.json; F-tabs-invalid-1.json; F-tabs-cleared.json; F-tabs-nonexistent.json | Value tests across several tabs | F-DT-10, F-DT-18 to F-DT-20, F-TX-01, F-TX-09 to F-TX-12, F-ST-01, F-SA-01, F-SA-03, F-SA-04, F-SA-15 to F-SA-17, F-MI-01, F-MI-02, F-MI-04, F-MI-06, F-MI-11 |
| screenshots/F-AC-tab-05-addw.png; evidence/F-AC-credit-limit.json; F-AC-credit-limit-2.json; F-AC-credit-two.json; F-AC-credit-rows.json; F-AC-credit-editor-08-probe-dom.json; screenshots/F-AC-credit-editor-08-probe.png | Credit limit table | F-AC-02 to F-AC-06, F-AC-15, F-AC-25 to F-AC-28, M-18, M-19 |
| evidence/F-AC-internal-accounts.json; F-AC-internal-empty.json; F-AC-internal-used.json; F-AC-internal-new.json; F-AC-internal-rows.json; F-AC-companies-rows.json; F-AC-internal-clear.json; F-AC-represents-repeat.json; F-AC-internal-off.json | Internal customer and companies table | F-AC-07 to F-AC-14, F-AC-29 to F-AC-35, M-20, M-21 |
| evidence/F-AC-accounts-rows.json; F-AC-accounts-rows-2.json; F-AC-accounts-company.json; screenshots/F-AC-accounts-company-26-rb_badco.png; evidence/F-unsaved-usd.json; screenshots/F-unsaved-usd-33-rb_cur.png; evidence/F-AC-usd-billing.json | Accounts table and currencies; unsaved full form | F-AC-16 to F-AC-24, F-AC-36, F-AC-37, M-28 to M-30, M-32, FL-02.8 |
| evidence/F-TX-MI-values.json; F-TX-links.json | Tax ID values, tax links | F-TX-03 to F-TX-08, M-22 |
| evidence/F-ST-cycle.json; screenshots/F-ST-cycle-37-rsw.png; evidence/F-ST-release-date.json; screenshots/F-ST-release-date-21-shotText.png | Settings tab flags and dates | F-ST-02 to F-ST-07, M-17, M-26 |
| evidence/F-ST-allowed.json; F-ST-allowed-2.json and -bodies; F-ST-allowed-3.json and -bodies | Allowed companies | F-ST-08 to F-ST-12 |
| evidence/F-SA-valid.json; F-SA-valid-2.json; screenshots/F-SA-valid-2-23-rb_t.png; evidence/F-SA-percent.json; F-SA-two-rows.json; F-SA-person-values.json; screenshots/F-SA-person-values-40-rb_dis.png; evidence/F-SA-row-values.json; F-SA-editor-probe-05-edw-dom.json; screenshots/F-SA-editor-probe-05-edw.png; evidence/F-SA-grid-values.json; F-SA-percent-rate.json; F-SA-rate-values.json | Sales team tab | F-SA-05 to F-SA-24, M-23, M-31 |
| evidence/F-PU-valid.json; screenshots/F-PU-valid-14-rb_contacts.png; evidence/F-PU-dup.json; F-PU-rows.json; F-PU-nonexistent.json; screenshots/F-PU-nonexistent-14-assert_m24.png | Portal users | F-PU-02 to F-PU-08, M-24, M-25 |
| evidence/F-MI-values-2.json; F-MI-values-3.json; F-MI-values-4.json; F-MI-supplier-rows.json; F-MI-supplier-repeat.json | More Info values and supplier numbers | F-MI-07 to F-MI-23 |
| evidence/D-04-loyalty-auto.json; screenshots/D-04-loyalty-auto-23-rb_two.png | Auto opt-in loyalty programs | D-04, M-27 |
| evidence/D-05-credit-over-2.json; screenshots/D-05-credit-over-2-28-rb.png; evidence/D-05-credit-within.json; D-05-bypass-so.json; D-05-bypass-si-2.json; D-05-limit-outstanding.json | Credit limit on Sales Order and Sales Invoice | D-05, F-AC-38, M-33, X-18, L-04 |
| evidence/D-06-hold-flags.json; D-06-disabled-frozen.json; D-06-so-required.json; D-06-no-so-restrict.json | Hold, disabled, frozen, so/dn required, company restriction on Sales Invoice | D-06, M-34, M-35, X-15 to X-17 |
| evidence/D-08-cat-b-restrict.json | Second tax category; restricted customer in the allowed company | D-08, D-06 |
| evidence/X-customers.json | Customer group picked on a saved customer | F-DT-35 |
| evidence/X-quotation-so.json and -bodies (request-59, request-135 get_party_details) | Customer picked on Quotation and Sales Order | X-01 to X-11, D-07, D-08 |
| evidence/X-dn-si-group.json | Customer picked on Delivery Note, Sales Invoice; group values on Sales Order | X-12 to X-14, D-07, D-08, S-15 |
| evidence/X-debit-currency.json | Accounts row and USD billing on Sales Invoice | X-19, X-20 |
| evidence/X-lead-convert.json | Customer created from a lead | X-21, X-23 |
| evidence/X-payment.json | Payment Entry from a Sales Invoice | X-22 |
| evidence/L-list-actions-2.json; screenshots/L-list-actions-2-07-lead.png; screenshots/X-opp-list-03-crw.png; screenshots/X-opp-list-07-sel.png | Lead and opportunity after conversion; list actions | X-23, L-12 |
| evidence/X-pos.json | Point of Sale page | X-24 |
| screenshots/L-form-menus-03-vieww.png; -06-createw.png; -09-actionsw.png | Saved customer menus | L-01 |
| evidence/L-group-currency-menu.json; screenshots/L-group-currency-menu-21-dotsw.png | Get Customer Group Details; currency change; "..." menu | L-05, L-06, L-07 |
| evidence/L-delete-2.json | Delete with and without linked documents | L-08, L-09, M-36 |
| screenshots/L-rename-dialog-05-renw.png; evidence/L-rename-2.json | Rename | L-10, L-11, M-37 |
| evidence/S-settings-read.json and -bodies | All settings pages read | S-01 to S-19 |
| evidence/P-customer-perms.json and -bodies | Customer DocPerm, Custom DocPerm, field levels | P-01 to P-11 |
| screenshots/F-AC-internal-empty-07-i1sw.png | M-20 box; activity log line for commission rate | F-AC-11, F-SA-04, M-20 |
| screenshots/F-AC-internal-used-13-i1sw.png; screenshots/F-AC-credit-limit-2-19-d1sw.png; screenshots/F-DL-address-line1-city-17-b7.png; screenshots/F-DT-name-spaces-07-rb_spaces.png | Message boxes and saved notice | M-21, M-19, M-03, F-DT-22 |
