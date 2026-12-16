# Records created

Setup records below were created on 2026-11-25 through the ERPNext API (not REA), with the user's permission, between test sessions. They are test data, not findings. Findings written before this describe the site without them, in particular F-DT-03, F-DT-06, F-DT-07, F-DT-08, F-TX-02, F-AC-02, F-AC-09, F-AC-10, F-AC-12 (list contents, the single company being filled in by itself). Nothing in the settings changed when RUN-02 COMPANY, the opportunity and the POS profile were created (304 values of Global Defaults, Selling, Accounts, Stock, POS and System Settings and OUR TEST COMPANY compared before and after). The settings were not compared around the other records.

| Type | Name | Kept as evidence? | Used for (IDs) |
| --- | --- | --- | --- |
| Company | RUN-02 COMPANY (R02, MYR, Malaysia, Standard chart; 95 accounts and its default warehouses, cost centers etc. were created with it) | Yes | - |
| Account | RUN-02 Bank - OTC; RUN-02 Bank 2 - OTC (Bank); RUN-02 Debtors - OTC; RUN-02 Debtors USD - OTC; RUN-02 Debtors Disabled - OTC (Receivable); RUN-02 Customer Advances - OTC (Receivable under Liability) | Yes | - |
| Bank | RUN-02 Bank | Yes | - |
| Bank Account | RUN-02 Company Acct - RUN-02 Bank; RUN-02 Company Acct Disabled - RUN-02 Bank; RUN-02 Not Company Acct - RUN-02 Bank | Yes | - |
| Price List | RUN-02 Selling (MYR); RUN-02 Selling USD; RUN-02 Selling Disabled | Yes | - |
| Currency Exchange | 2026-11-25 USD to MYR 4.5 (selling and buying; applies site-wide from that date) | Yes | - |
| Payment Terms Template | RUN-02 Terms 50-50 (0 and 45 days) | Yes | - |
| Sales Partner | RUN-02 Partner A (5%); RUN-02 Partner B (10%) | Yes | - |
| Sales Person | RUN-02 Person A (5); RUN-02 Person B (10); RUN-02 Person Disabled | Yes | - |
| Contact | RUN-02 Portal1, RUN-02 Portal2, RUN-02 Disabled: created by the site together with the users below; RUN-02 Portal1 later linked to RUN-02 Details OK (F-PU-04) | Yes | F-PU-04 |
| User (Website User, no roles when created; run02.portal1 got role Customer in F-PU-04, run02.portal2 in F-PU-06; no password set) | run02.portal1, run02.portal2, run02.disabled (disabled), all at example.com | Yes | - |
| Customer Group | RUN-02 Group (price list RUN-02 Selling, terms RUN-02 Terms 50-50, credit limit 5000 OUR TEST COMPANY); RUN-02 Group Pricing; RUN-02 Group Loyalty One; RUN-02 Group Loyalty Two | Yes | - |
| Loyalty Program (auto_opt_in 1) | RUN-02 Loyalty Auto (group Loyalty One); RUN-02 Loyalty Multi A (tiers Silver 0, Gold 500) and RUN-02 Loyalty Multi B (both group Loyalty Two) | Yes | - |
| Tax Category | RUN-02 Tax Category B | Yes | - |
| Sales Taxes and Charges Template | RUN-02 Tax A 8 - OTC (RUN-02 Tax Category); RUN-02 Tax B 3 - OTC (RUN-02 Tax Category B) | Yes | - |
| Tax Rule | ACC-TAX-RULE-2026-00001 (RUN-02 Tax Category); ACC-TAX-RULE-2026-00002 (RUN-02 Tax Category B) | Yes | - |
| Tax Withholding Group / Category | RUN-02 TW Group B; RUN-02 TW Category B (5%, group RUN-02 TW Group B) | Yes | - |
| Item | RUN-02 ITEM (stock); RUN-02 SERVICE (non-stock) | Yes | - |
| Item Price | RUN-02 ITEM: Standard Selling 100, RUN-02 Selling 90, RUN-02 Selling USD 25; RUN-02 SERVICE: Standard Selling 200 | Yes | - |
| Stock Entry (submitted) | MAT-STE-2026-00001 (1000 x RUN-02 ITEM at 10 into Stores - OTC) | Yes | - |
| Pricing Rule | PRLE-0001 RUN-02 Pricing 10 (RUN-02 ITEM, 10% off for RUN-02 Group Pricing) | Yes | - |
| Lead / Opportunity / Prospect | CRM-LEAD-2026-00001 (RUN-02 Lead Org); CRM-OPP-2026-00001; RUN-02 Prospect | Yes | - |
| POS Profile / POS Opening Entry (submitted) | RUN-02 POS; POS-OPE-2026-00001 (Administrator, opened 2026-11-25) | Yes | - |
| Payment Term | RUN-02 Net 30 (100%, 30 days after invoice date) | Yes | - |
| Payment Terms Template | RUN-02 Terms Net 30 (one row: RUN-02 Net 30) | Yes | - |
| Tax Category | RUN-02 Tax Category | Yes | - |
| Tax Category | RUN-02 Tax Category Disabled (disabled = 1) | Yes | - |
| Tax Withholding Group | RUN-02 TW Group | Yes | - |
| Tax Withholding Category | RUN-02 TW Category (2%, 2026-07-01 to 2027-06-30, group RUN-02 TW Group, account GST - OTC, basis Net Total) | Yes | - |
| Loyalty Program | RUN-02 Loyalty (single tier RUN-02 Basic, min spent 0, collection factor 100, conversion 1, expiry 365 days, auto_opt_in 0, all groups and territories, from 2026-11-25) | Yes | - |
| Customer | RUN-02 Filtered List | Yes | F-DL-13, F-DL-14, F-DL-15 |
| Customer + Contact | RUN-02 Contact All; RUN-02 First RUN-02 Last-RUN-02 Contact All | Yes | F-DL-16, F-DL-18 |
| Customer + Contact | RUN-02 C First; RUN-02 OnlyFirst-RUN-02 C First | Yes | F-DL-17 |
| Customer + Contact | RUN-02 C Last (renamed to RUN-02 C Last Renamed on 2026-11-26, L-10); RUN-02 OnlyLast-RUN-02 C Last | Yes | F-DL-17, L-10, L-11 |
| Customer + Contact | RUN-02 C Email; RUN-02 C Email-RUN-02 C Email | Yes | F-DL-17 |
| Customer + Contact | RUN-02 C FL; RUN-02 A B-RUN-02 C FL (later changed by an interrupted, unrecorded capture: industry, website, one supplier row, language emptied) | Yes | F-DL-19 |
| Customer + Contact | RUN-02 C FE; RUN-02 A-RUN-02 C FE (later: language zh, long details, six supplier_numbers rows) | Yes | F-DL-19, F-MI-12 to F-MI-23 |
| Customer + Contact | RUN-02 C FM; RUN-02 A-RUN-02 C FM | Yes | F-DL-19 |
| Customer + Contact | RUN-02 C LE; RUN-02 B-RUN-02 C LE (later internal on/off; now not internal, four hidden companies rows) | Yes | F-DL-19, F-AC-29 to F-AC-35 |
| Customer + Contact | RUN-02 C LM; RUN-02 B-RUN-02 C LM (later: two credit limits, territory/loyalty cleared, portal users portal2 and portal1) | Yes | F-DL-20, F-AC-15, F-DT-30 to F-DT-32, F-PU-06 to F-PU-08 |
| Customer + Contact | RUN-02 C EM; RUN-02 C EM-RUN-02 C EM (later: group Loyalty One with RUN-02 Loyalty Auto; one sales team row "Sales Team" 100 %; commission rate 0) | Yes | F-DL-20, F-SA-18 to F-SA-24 |
| Customer + Contact | RUN-02 Indiv Jane Doe; RUN-02 Indiv Jane Doe-RUN-02 Indiv Jane Doe | Yes | F-DL-02 |
| Customer + Contact | RUN-02 Partners; RUN-02 Partners-RUN-02 Partners | Yes | F-DL-02 |
| Customer | RUN-02 A Line1 (address value not sent; later restrict_to_companies on and off) | Yes | F-DL-23, F-ST-08 to F-ST-12 |
| Customer | RUN-02 A City (address value not sent; later billing currency USD, accounts rows OUR TEST COMPANY with RUN-02 Debtors USD - OTC and RUN-02 COMPANY, one credit limit row without company) | Yes | F-DL-23, F-AC-16 to F-AC-28, F-AC-36, F-AC-37 |
| Customer | RUN-02 A Line2 (address_line2 sent, no address created) | Yes | F-DL-26 |
| Customer | RUN-02 A State; RUN-02 A Zip (value sent, no address created). Later: RUN-02 A State disabled, RUN-02 A Zip frozen (2026-11-26) | Yes | F-DL-27, D-06 |
| Customer | RUN-02 A Country (country value never sent; test artefact, saved with name only). Deleted on 2026-11-26 in L-09 | No (deleted) | L-09 |
| Customer + Address | RUN-02 A Three; RUN-02 A Three-Billing | Yes | F-DL-28, F-DL-29 |
| Customer + Contact + Address | RUN-02 A Full; RUN-02 Full-RUN-02 A Full; RUN-02 A Full-Billing | Yes | F-DL-31 |
| Customer | RUN-02 C First - 1 | Yes | F-DL-35 |
| Customer | RUN-02 Long 1234567890... (140 characters) | Yes | F-DL-36 |
| Customer + Contact | RUN-02 Sp Contact; RUN-02 Sp Contact-RUN-02 Sp Contact | Yes | F-DL-39 |
| Customer + Contact | RUN-02 Sp2 & " ' % / \ # ; (e-acute, Chinese character) and its contact | Yes | F-DL-41 |
| Customer + Contact | RUN-02 Dup Contact; RUN-02 Dup Contact-RUN-02 Dup Contact | Yes | F-DL-42 |
| Customer + Contact | RUN-02 Two Emails; RUN-02 Two Emails-RUN-02 Two Emails | Yes | F-DL-43 |
| Customer | RUN-02 P L2State; RUN-02 P L2Zip; RUN-02 P StateZip | Yes | F-DL-49 |
| Customer | RUN-02 Country Cleared | Yes | F-DL-52 |
| Customer + Address | RUN-02 Addr Special; RUN-02 Addr Special-Billing | Yes | F-DL-54 |
| Customer + Address | RUN-02 Addr Long; RUN-02 Addr Long-Billing | Yes | F-DL-56 |
| Customer + Address | RUN-02 Addr Used; RUN-02 Addr Used-Billing | Yes | F-DL-57 |
| Customer + Address | RUN-02 Addr Spaces; RUN-02 Addr Spaces-Billing | Yes | F-DL-58 |
| Customer + Address | RUN-02 Addr Long2; RUN-02 Addr Long2-Billing | Yes | F-DL-59 |
| Customer + Contact | RUN-02 Type Change; RUN-02 Tc Type Change-RUN-02 Type Change | Yes | F-DL-61 |
| Customer | RUN-02 Bad Country | Yes | F-DL-66 |
| Customer | RUN-02 Switch Contact (full form, no contact created) | Yes | FL-02.6, FL-02.7 |
| Customer | RUN-02 Details OK | Yes | F-DT-02 to F-DT-08 |
| Customer | RUN-02 X Copy (dialog, then full form: group RUN-02 Group Pricing, territory Rest Of The World, MYR, price list RUN-02 Selling, payment terms RUN-02 Terms Net 30, tax id RUN02-X-TAXID, tax category RUN-02 Tax Category, sales partner RUN-02 Partner B) | Yes | area 3, area 4 |
| Customer | RUN-02 X Group (dialog, then group RUN-02 Group only; later credit limit 2000 with bypass, tax category RUN-02 Tax Category B) | Yes | F-DT-35, D-05, D-08 |
| Sales Order | SAL-ORD-2026-00003 (RUN-02 X Group; first 100 x RUN-02 ITEM, submit rejected for credit limit; then 10 x, submitted, 1063.64) | Yes | D-05 |
| Sales Order | SAL-ORD-2026-00004 (RUN-02 X Group, 100 x RUN-02 ITEM, 10636.36, submitted with bypass) | Yes | D-05 |
| Sales Invoice | ACC-SINV-2026-00007 (from SAL-ORD-2026-00004, draft; submit rejected for credit limit) | Yes | D-05 |
| Customer Credit Limit | RUN-02 X Group: OUR TEST COMPANY 2000, bypass at sales order | Yes | F-AC-38, D-05 |
| Sales Invoice (submitted) | ACC-SINV-2026-00008 (RUN-02 P L2State, 1 x RUN-02 ITEM, 118.18); ACC-SINV-2026-00009 (RUN-02 X Copy, 1 x RUN-02 ITEM, 87.48) | Yes | D-06, X-15 |
| Customer | RUN-02 P L2State so_required 1; RUN-02 P L2Zip dn_required 1; RUN-02 P StateZip restricted to RUN-02 COMPANY (2026-11-26) | Yes | D-06 |
| Sales Invoice (draft) | ACC-SINV-2026-00010 (RUN-02 X Copy in USD, 1 x RUN-02 SERVICE) | Yes | X-20 |
| Customer | RUN-02 X Copy billing currency changed MYR -> USD (L-07) | Yes | L-07, X-20 |
| Customer | RUN-02 Lead Org (from Lead CRM-LEAD-2026-00001, contact RUN-02 Lead linked) | Yes | X-21 |
| Payment Entry (submitted) | ACC-PAY-2026-00001 (RUN-02 P L2State, pays ACC-SINV-2026-00008) | Yes | X-22 |
| Customer + Contact | RUN-02 C Mobile; RUN-02 C Mobile-RUN-02 C Mobile | Yes | F-DL-17 |
