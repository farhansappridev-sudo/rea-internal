# Decision points (D)

Written as seen in the Dialog area; area 3 (Decision points) is not finished. Branches not listed are not tested yet.

## D-01 Customer naming

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Name not used yet | Record name = customer name (naming_series CUST-.YYYY.- is sent but was not used for the name) | F-DL-13, F-DL-15 | Observed | evidence/F-DL-filtered-list.json |
| Name already used | Record name = customer name + " - 1"; customer_name unchanged; note M-09 | F-DL-35 | Observed | evidence/F-DL-name-values.json |
| Name contains < or > | Rejected, M-08 | F-DL-34 | Observed | evidence/F-DL-name-values.json |
| Name over 140 characters | Stored as 140 characters | F-DL-36 | Observed | evidence/F-DL-name-values.json |

## D-02 Is a contact created? (dialog)

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| None of First Name, Last Name, Email, Mobile filled | No contact linked | F-DL-15 | Observed | evidence/F-DL-filtered-list.json |
| Any one of them filled | Contact created and linked as primary | F-DL-17, F-DL-19, F-DL-20, F-DL-21 | Observed | evidence/F-DL-contact-singles.json |
| First and Last Name only spaces | Contact created | F-DL-39 | Observed | evidence/F-DL-special-spaces.json |
| Email or Mobile invalid | Save rejected, M-06 / M-07 / M-10 | F-DL-32, F-DL-33, F-DL-44 | Observed | evidence/F-DL-email-wrong.json; evidence/F-DL-mobile-wrong.json |

## D-04 Loyalty program assignment

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Saved without a loyalty program; no auto opt-in program on the site (all customers before 2026-11-25 16:10) | loyalty_program stays empty | F-DL-13, F-DT-02 | Observed | evidence/F-DT-valid.json |
| One auto opt-in program matches the customer's group (RUN-02 Group Loyalty One) | loyalty_program filled on save ("RUN-02 Loyalty Auto"); loyalty_program_tier empty | - | Observed | evidence/D-04-loyalty-auto.json (step rb_one) |
| Two auto opt-in programs match the group (RUN-02 Group Loyalty Two) | loyalty_program stays empty, message M-27, customer saved | - | Observed | evidence/D-04-loyalty-auto.json (step rb_two) |

## D-05 Credit limit check

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer without own credit limit, group RUN-02 Group limit 5000; Sales Order 100 x RUN-02 ITEM, total 10636.36 | Save allowed (draft SAL-ORD-2026-00003); Submit rejected with M-33 (the group limit is applied) | X-14 | Observed | evidence/D-05-credit-over-2.json (steps sv, yes, rb) |
| Same order changed to 10 x RUN-02 ITEM, total 1063.64 (within 5000) | Saved and submitted ("Submitted"); status To Deliver and Bill | - | Observed | evidence/D-05-credit-within.json (steps sv, yes, rb) |
| Customer's own limit 2000 with "Bypass credit limit check at sales order" (F-AC-38); new Sales Order 10636.36 | Submitted (SAL-ORD-2026-00004); the bypass skips the check on the Sales Order | F-AC-38 | Observed | evidence/D-05-bypass-so.json (steps sv, yes, rb) |
| Same customer; Sales Invoice made from that order (Create > Sales Invoice), 10636.36 | Saved as draft ACC-SINV-2026-00007; Submit rejected with M-33 "(10636.0/2000.0)": the bypass does not apply to invoices, and the customer's own limit (2000) is used instead of the group's (5000) | F-AC-38 | Observed | evidence/D-05-bypass-si-2.json (steps sv, yes, rb) |

## D-06 Does a transaction proceed?

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer on hold (on_hold 1, release date 31-12-2026, RUN-02 Details OK); new Sales Invoice with RUN-02 SERVICE | Customer can be picked; Save rejected with M-34; no invoice stored | F-ST-03, F-ST-06 | Observed | evidence/D-06-hold-flags.json (steps sv, rb) |
| Customer disabled (RUN-02 A State) | Not offered in the customer list of the Sales Invoice (filter disabled 0); typed name: server check returned no record and party details came back empty, the customer field stayed empty; Save sent no request. Server check for a disabled customer on a document not reached | F-ST-04 | Observed | evidence/D-06-disabled-frozen.json (steps cf, cb, sv) |
| Customer frozen (RUN-02 A Zip), user Administrator | Customer offered and details filled; Save rejected with M-35 | F-ST-04 | Observed | evidence/D-06-disabled-frozen.json (step sv2) |
| so_required ("Allow sales invoice creation without sales order") checked (RUN-02 P L2State); Sales Invoice with RUN-02 ITEM, no Sales Order | Saved and submitted (ACC-SINV-2026-00008) | F-ST-01 | Observed | evidence/D-06-so-required.json; label: evidence/customer-docfields-summary.txt |
| so_required and dn_required unchecked (RUN-02 X Copy); Sales Invoice with the stock item RUN-02 ITEM, no Sales Order, no Delivery Note | Saved and submitted (ACC-SINV-2026-00009). So with the site's current settings an invoice proceeds without order or delivery note whether the boxes are checked or not; the boxes only matter if a selling setting requires those documents (read in area 5) | F-DT-21 | Observed | evidence/D-06-no-so-restrict.json (steps sv, yes, rb) |
| restrict_to_companies with allowed company RUN-02 COMPANY only (RUN-02 P StateZip); Sales Invoice whose company was changed to RUN-02 COMPANY | Customer found, server check returned it, party details filled (debit_to Debtors - R02; company default template "Malaysia GST 6% - R02") | F-ST-09 | Observed | evidence/D-08-cat-b-restrict.json (steps 25-31) |
| restrict_to_companies with allowed company RUN-02 COMPANY only (RUN-02 P StateZip); Sales Invoice of OUR TEST COMPANY | Customer not offered (customer search filtered by company returned nothing), typed name: server check returned no record and party details came back empty; customer field stays empty | F-ST-09 | Observed | evidence/D-06-no-so-restrict.json (steps c2f, c2b) |

## D-08 Which tax template is applied?

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| No customer picked yet (new Quotation / Sales Order) | Company default template "Test Inclusive 10 + 20 - OTC" | - | Observed | evidence/X-quotation-so.json (get_default_taxes_and_charges) |
| Customer with tax category RUN-02 Tax Category (a tax rule for it points to RUN-02 Tax A 8 - OTC) | Template replaced by "RUN-02 Tax A 8 - OTC" and its tax rows loaded (Quotation, Sales Order, Delivery Note, Sales Invoice) | X-07, X-12, X-13 | Observed | evidence/X-quotation-so-bodies/request-135-...get_party_details.json; evidence/X-dn-si-group.json |
| Customer with tax category RUN-02 Tax Category B (rule ACC-TAX-RULE-2026-00002 -> RUN-02 Tax B 3 - OTC), RUN-02 X Group after the change | Sales Order template "RUN-02 Tax B 3 - OTC" with its 3 % row: the category picks the template | X-07 | Observed | evidence/D-08-cat-b-restrict.json (steps 18-19) |
| Customer without tax category (RUN-02 X Group, before the change) | Template stays the company default "Test Inclusive 10 + 20 - OTC" (no template change after picking the customer) | X-14 | Observed | evidence/X-dn-si-group.json (steps 16-23) |

## D-07 Which defaults are copied to a document?

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Customer has its own values | Customer values copied (group, territory, price list, payment terms, tax category, partner and commission on the Sales Order) | X-01 to X-13 | Observed | evidence/X-quotation-so.json; evidence/X-dn-si-group.json |
| Customer has no price list / payment terms, its group has them | Group values used (price list RUN-02 Selling, terms RUN-02 Terms 50-50) | X-14, F-DT-35 | Observed | evidence/X-dn-si-group.json |
| Customer has no accounts row (Sales Invoice) | Company default receivable account (Debtors - OTC) | X-13 | Observed | evidence/X-dn-si-group.json |

## D-03 Is an address created? (dialog)

| Condition | Outcome | Rule IDs | Evidence | Proof |
| --- | --- | --- | --- | --- |
| Line 1, City and Country all filled | Address `<customer>-Billing` created and linked as primary | F-DL-28, F-DL-31, F-DL-53 | Observed | evidence/F-DL-address-three.json |
| Some but not all of Line 1, City, Country filled | Save blocked by the browser | F-DL-24, F-DL-25, F-DL-30, F-DL-47, F-DL-48, F-DL-50, F-DL-51 | Observed | evidence/F-DL-address-pairs-1.json |
| Only Line 2, State and / or ZIP filled | Customer saved, no address linked, the values are not kept on the customer | F-DL-26, F-DL-27, F-DL-49 | Observed | evidence/F-DL-address-pairs-3.json |
