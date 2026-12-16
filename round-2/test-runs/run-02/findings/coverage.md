# Coverage

Areas: DL = Dialog (area 1). Rows for areas 2-6 are added when the area starts.

| Area | Item | Test | Status | Finding ID / reason |
| --- | --- | --- | --- | --- |
| DL | Dialog | Opens from + Add Customer; fields and buttons shown | Tested | F-DL-01, F-DL-13 |
| DL | Dialog | Opened from a list filtered on_hold = 1 | Tested | F-DL-14 |
| DL | Dialog | Opened from a list without filter | Tested | F-DL-16 |
| DL | Dialog | Close (x) with values entered, reopen | Tested | F-DL-65 |
| DL | Dialog | Save with everything empty | Tested | F-DL-01 |
| DL | customer_name | Empty | Tested | F-DL-01 |
| DL | customer_name | Spaces only | Tested | F-DL-40 (server side: see DT, saved record rename) |
| DL | customer_name | Valid value | Tested | F-DL-15 |
| DL | customer_name | Longer than 140 | Tested | F-DL-36 |
| DL | customer_name | Longer than 140: who cuts it (browser or server) | Tested | F-DL-68 (input has maxlength 140; Server-side not reached) |
| DL | customer_name | Special characters with < > | Tested | F-DL-34 |
| DL | customer_name | Special characters without < > | Tested | F-DL-41 |
| DL | customer_name | Value already used (duplicate name) | Tested | F-DL-35 |
| DL | customer_type | Company | Tested | F-DL-15 |
| DL | customer_type | Individual | Tested | F-DL-02 |
| DL | customer_type | Partnership | Tested | F-DL-02 |
| DL | customer_type | Empty | Tested | F-DL-67 (no empty option; Server-side not reached) |
| DL | first_name | Empty with other contact fields | Tested | F-DL-17, F-DL-20 |
| DL | first_name | Spaces only | Tested | F-DL-39 |
| DL | first_name | Valid | Tested | F-DL-17 |
| DL | first_name | Longer than 140 | Tested | F-DL-45 |
| DL | first_name | Special characters with < > | Tested | F-DL-38 |
| DL | first_name | Special characters without < > | Tested | F-DL-41 |
| DL | first_name | Value already used on another contact | Tested | F-DL-19 ("RUN-02 A" used on three contacts, saved) |
| DL | last_name | Empty with other contact fields | Tested | F-DL-17, F-DL-19 |
| DL | last_name | Spaces only | Tested | F-DL-39 |
| DL | last_name | Valid | Tested | F-DL-17 |
| DL | last_name | Longer than 140 | Tested | F-DL-63 |
| DL | last_name | Special characters without < > | Tested | F-DL-41 |
| DL | last_name | Special characters with < > | Tested | F-DL-62 |
| DL | last_name | Value already used on another contact | Tested | F-DL-19, F-DL-20 ("RUN-02 B" used on two contacts, saved) |
| DL | email | Valid | Tested | F-DL-16, F-DL-17 |
| DL | email | Wrong format | Tested | F-DL-32 |
| DL | email | More than one value (comma) | Tested | F-DL-43 |
| DL | email | More than one value: how the contact stores them | Tested | F-DL-55 |
| DL | email | Empty | Tested | F-DL-17 |
| DL | email | Already used on another contact | Tested | F-DL-42 |
| DL | mobile | Valid | Tested | F-DL-16, F-DL-17 |
| DL | mobile | Wrong format | Tested | F-DL-33 |
| DL | email, mobile | After a rejected save: was the customer still created? | Tested | F-DL-37 |
| DL | mobile | More than one value | Tested | F-DL-44 |
| DL | mobile | Empty | Tested | F-DL-17 |
| DL | mobile | Already used on another contact | Tested | F-DL-42 |
| DL | contact combo | First alone | Tested | F-DL-17 |
| DL | contact combo | Last alone | Tested | F-DL-17 |
| DL | contact combo | Email alone | Tested | F-DL-17 |
| DL | contact combo | Mobile alone | Tested | F-DL-17 |
| DL | contact combo | First + Last | Tested | F-DL-19 |
| DL | contact combo | First + Email | Tested | F-DL-19 |
| DL | contact combo | First + Mobile | Tested | F-DL-19 |
| DL | contact combo | Last + Email | Tested | F-DL-19 |
| DL | contact combo | Last + Mobile | Tested | F-DL-20 |
| DL | contact combo | Email + Mobile | Tested | F-DL-20 |
| DL | contact combo | All four | Tested | F-DL-16 |
| DL | contact readback | Open the created contacts, compare with entered | Tested | F-DL-21 |
| DL | customer_type + contact | Individual with contact (email) | Tested | F-DL-02, F-DL-21 |
| DL | customer_type + contact | Partnership with contact (email) | Tested | F-DL-02, F-DL-21 |
| DL | customer_type | Changed after the contact fields are filled in: request values | Tested | F-DL-46 |
| DL | customer_type | Changed after the contact fields are filled in: saved result | Tested | F-DL-61 |
| DL | address_line1 | Empty with city + country | Tested | F-DL-47 |
| DL | address_line1 | Spaces only | Tested | F-DL-60 |
| DL | address_line1 | Valid | Tested | F-DL-28, F-DL-53 |
| DL | address_line1 | Over the limit | Tested | F-DL-56 |
| DL | address_line1 | Special characters | Tested | F-DL-54 |
| DL | address_line1 | Value already used on another address | Tested | F-DL-31 ("1 RUN-02 Street" used on two addresses, saved) |
| DL | address_line2 | Empty in a complete address | Tested | F-DL-28, F-DL-53 |
| DL | address_line2 | Spaces only | Tested | F-DL-58 |
| DL | address_line2 | Valid in a complete address | Tested | F-DL-31, F-DL-53 |
| DL | address_line2 | Over the limit | Tested | F-DL-59 |
| DL | address_line2 | Special characters | Tested | F-DL-54 |
| DL | address_line2 | Value already used on another address | Tested | F-DL-57 |
| DL | city | Empty with line1 + country | Tested | F-DL-48 |
| DL | city | Spaces only | Tested | F-DL-60 |
| DL | city | Valid | Tested | F-DL-28, F-DL-53 |
| DL | city | Over the limit | Tested | F-DL-56 |
| DL | city | Special characters | Tested | F-DL-54 |
| DL | city | Value already used on another address | Tested | F-DL-31 ("Kuala Lumpur" used on two addresses, saved) |
| DL | state | Empty in a complete address | Tested | F-DL-28, F-DL-53 |
| DL | state | Spaces only | Tested | F-DL-58 |
| DL | state | Valid in a complete address | Tested | F-DL-31, F-DL-53 |
| DL | state | Over the limit | Tested | F-DL-59 |
| DL | state | Special characters | Tested | F-DL-54 |
| DL | state | Value already used on another address | Tested | F-DL-57 |
| DL | pincode | Empty in a complete address | Tested | F-DL-28, F-DL-53 |
| DL | pincode | Spaces only | Tested | F-DL-58 |
| DL | pincode | Valid in a complete address | Tested | F-DL-31, F-DL-53 |
| DL | pincode | Over the limit | Tested | F-DL-59 |
| DL | pincode | Special characters | Tested | F-DL-54 |
| DL | pincode | Value already used on another address | Tested | F-DL-57 |
| DL | country | Valid | Tested | F-DL-29 |
| DL | country | Typed value that does not exist | Tested | F-DL-66 |
| DL | country | Picked then cleared | Tested | F-DL-52 |
| DL | country | Disabled / not allowed record | Skipped | Country records have no disabled field (F-DL-64), so no such record can exist |
| DL | address combo | Line 1 alone | Tested | F-DL-24 |
| DL | address combo | Line 2 alone | Tested | F-DL-26 |
| DL | address combo | City alone | Tested | F-DL-25 |
| DL | address combo | State alone | Tested | F-DL-27 |
| DL | address combo | ZIP alone | Tested | F-DL-27 |
| DL | address combo | Country alone | Tested | F-DL-30 |
| DL | address combo | Line 1 + Line 2 | Tested | F-DL-47 |
| DL | address combo | Line 1 + City | Tested | F-DL-47 |
| DL | address combo | Line 1 + State | Tested | F-DL-48 |
| DL | address combo | Line 1 + ZIP | Tested | F-DL-48 |
| DL | address combo | Line 1 + Country | Tested | F-DL-48 |
| DL | address combo | Line 2 + City | Tested | F-DL-48 |
| DL | address combo | Line 2 + State | Tested | F-DL-49 |
| DL | address combo | Line 2 + ZIP | Tested | F-DL-49 |
| DL | address combo | Line 2 + Country | Tested | F-DL-51 |
| DL | address combo | City + State | Tested | F-DL-50 |
| DL | address combo | City + ZIP | Tested | F-DL-50 |
| DL | address combo | City + Country | Tested | F-DL-47 |
| DL | address combo | State + ZIP | Tested | F-DL-49 |
| DL | address combo | State + Country | Tested | F-DL-51 |
| DL | address combo | ZIP + Country | Tested | F-DL-51 |
| DL | address combo | Line 1 + City + Country (required three) | Tested | F-DL-28 |
| DL | address combo | All six | Tested | F-DL-31 |
| DL | address + contact | Both groups filled in one save | Tested | F-DL-31 |
| DL | address fields | Fast entry (no wait between fields) | Tested | F-DL-23 |
| DL | address readback | Open the created address, compare with entered | Tested | F-DL-53 |
| DL | Save | Save result, notice, page shown after save | Tested | M-03 (list stays open, dialog closes; screenshots/F-DL-address-line1-city-17-b7.png) |
| FL-02 | Switch | Dialog values carried to the full form (name, contact) | Tested | FL-02.2, FL-02.4 |
| FL-02 | Switch | Address values carried to the full form | Tested | FL-02.4 |
| FL-02 | Switch | Switch with an empty dialog | Tested | FL-02.5 |
| FL-02 | Switch | Save after the switch: contact created? | Tested | FL-02.6 (no contact) |
| FL-02 | Switch | Save after the switch: address created? | Tested | FL-02.4 (save rejected, M-12) |
| FL-02 | Save | Save with Customer Name empty | Tested | FL-02.5, M-13 |
| FL-02 | Save | Save result, messages, buttons shown, comparison with entered | Tested | FL-02.7 |
| FL-02 | Save | Leave the form unsaved | Tested | FL-02.8 |
| DT | customer_name | Empty | Tested | F-DT-01 |
| DT | customer_name | Spaces only | Tested | F-DT-22 (Server-side not reached) |
| DT | customer_name | Valid | Tested | F-DT-02 |
| DT | customer_name | Longer than 140 | Tested | F-DT-23 |
| DT | customer_name | Special characters | Tested | F-DT-24 |
| DT | customer_name | Duplicate name | Tested | F-DT-25 |
| DT | customer_type | Company | Tested | F-DT-02 |
| DT | customer_type | Individual | Tested | F-DT-14 |
| DT | customer_type | Partnership | Tested | F-DT-14 |
| DT | customer_type | Empty | Tested | F-DT-33 (no empty option; Server-side not reached) |
| DT | gender | Shown only for Individual | Tested | F-DT-14 |
| DT | gender | Valid | Tested | F-DT-14 |
| DT | gender | Typed value that does not exist | Tested | F-DT-29 |
| DT | gender | Picked then cleared | Tested | F-DT-29 |
| DT | gender | Set, then type changed to a type that hides it | Tested | F-DT-14 |
| DT | alias | Empty | Tested | FL-02.6 (RUN-02 Switch Contact saved without alias) |
| DT | alias | Spaces only | Tested | F-DT-11 |
| DT | alias | Valid | Tested | F-DT-02 |
| DT | alias | Longer than 140 | Tested | F-DT-13 |
| DT | alias | Special characters | Tested | F-DT-12 |
| DT | alias | Value already used on another customer | Tested | F-DT-10, M-16 |
| DT | customer_group | Valid | Tested | F-DT-02 |
| DT | customer_group | Typed value that does not exist | Tested | F-DT-19 |
| DT | customer_group | Group record (is_group = 1) | Tested | F-DT-09 |
| DT | customer_group | Picked then cleared | Tested | F-DT-27 |
| DT | territory | Valid | Tested | F-DT-02 |
| DT | territory | Typed value that does not exist | Tested | F-DT-09 |
| DT | territory | Group record typed, left with Tab | Tested | F-DT-20 (the list's first suggestion was taken) |
| DT | territory | Group record (is_group = 1) kept in the field (left without Tab) | Tested | F-DT-28 |
| DT | territory | Picked then cleared | Tested | F-DT-30 |
| DT | default_currency | Valid | Tested | F-DT-02 |
| DT | default_currency | Typed value that does not exist | Tested | F-DT-09 |
| DT | default_currency | Disabled currency | Tested | F-DT-31 |
| DT | default_currency | Picked then cleared | Tested | F-DT-27 |
| X | default_currency | Changed after a submitted invoice (moved to area 4) | Tested | L-07 |
| X | default_currency | New invoice after the change (USD customer, MYR company) | Tested | X-20 |
| DT | default_bank_account | Valid | Tested | F-DT-16 |
| DT | default_bank_account | Disabled account | Tested | F-DT-16 |
| DT | default_bank_account | Not a company account | Tested | F-DT-16 |
| DT | default_bank_account | Picked then cleared | Tested | F-DT-18 |
| DT | default_price_list | Disabled price list | Tested | F-DT-17 |
| DT | default_bank_account | Typed value that does not exist | Tested | F-DT-09, M-15 |
| DT | default_price_list | Valid (Standard Selling) | Tested | F-DT-02 |
| DT | default_price_list | Buying price list (not allowed) | Tested | F-DT-09 |
| DT | default_price_list | Typed value that does not exist | Tested | F-DT-19 |
| DT | default_price_list | Picked then cleared | Tested | F-DT-27 |
| DT | payment_terms | Valid | Tested | F-DT-15 |
| DT | payment_terms | Typed value that does not exist | Tested | F-DT-09 |
| DT | loyalty_program | Valid | Tested | F-DT-32 |
| DT | loyalty_program | Typed value that does not exist | Tested | F-DT-32 |
| DT | loyalty_program_tier | Read-only | Tested | F-DT-34 |
| AC | accounts | No rows | Tested | F-DT-21 |
| AC | accounts | One row: company + receivable account | Tested | F-AC-09 |
| AC | accounts | Row with company only | Tested | F-AC-18, F-AC-19 |
| AC | accounts | Row without company | Tested | F-AC-24, M-30 (Server-side not reached) |
| AC | accounts | Same company twice | Tested | F-AC-20, M-29 |
| AC | accounts | Two different rows (two companies) | Tested | F-AC-19 |
| AC | accounts.company | Typed value that does not exist | Tested | F-AC-24 |
| AC | accounts.account | Payable account (not allowed) | Tested | F-AC-09 |
| AC | accounts.account | Typed value that does not exist | Tested | F-AC-21 |
| AC | accounts.advance_account | Valid | Tested | F-AC-22 |
| AC | accounts.account | Disabled account | Tested | F-AC-16, F-AC-18 |
| AC | accounts.account | Account in another currency | Tested | F-AC-17, M-28 |
| AC | accounts.account | Account in another currency, customer billing currency the same (USD) | Tested | F-AC-37 |
| AC | accounts | Receivable and advance account in different currencies | Tested | F-AC-36, M-32 |
| AC | accounts.advance_account | Typed value that does not exist | Tested | F-AC-23 |
| AC | credit_limits | No rows | Tested | F-DT-21 |
| AC | credit_limits | One row: company + limit | Tested | F-AC-03 |
| AC | credit_limits | Row without company | Tested | F-AC-28 |
| AC | credit_limits | Same company twice | Tested | F-AC-06, M-19 |
| AC | credit_limits | Two different rows (two companies) | Tested | F-AC-15 |
| AC | credit_limits.company | Typed value that does not exist | Tested | F-AC-28 |
| AC | credit_limits.credit_limit | Empty | Tested | F-AC-27 |
| AC | credit_limits.credit_limit | 0 | Tested | F-AC-15 |
| AC | credit_limits.credit_limit | Negative | Tested | F-AC-04, M-18 |
| AC | credit_limits.credit_limit | Decimal | Tested | F-AC-03 |
| AC | credit_limits.credit_limit | Very large | Tested | F-AC-15 |
| AC | credit_limits.credit_limit | Text | Tested | F-AC-05 |
| X | credit_limits.credit_limit | Below current outstanding (moved to area 4: needs a submitted document) | Tested | F-AC-38, M-18 |
| AC | credit_limits.overdue_billing_threshold | Shown / editable | Tested | F-AC-25 (hidden on this site) |
| AC | credit_limits.overdue_billing_threshold | Empty | Skipped | Field is hidden on this site (hidden 1, F-AC-25); no screen allowed by the Data rules can enter a value, and changing the field setup would change site settings |
| AC | credit_limits.overdue_billing_threshold | 0 | Skipped | Same as Empty: field hidden (F-AC-25); stored 0 seen in F-AC-03 |
| AC | credit_limits.overdue_billing_threshold | Negative | Skipped | Same as Empty: field hidden (F-AC-25) |
| AC | credit_limits.overdue_billing_threshold | Decimal | Skipped | Same as Empty: field hidden (F-AC-25) |
| AC | credit_limits.overdue_billing_threshold | Very large | Skipped | Same as Empty: field hidden (F-AC-25) |
| AC | credit_limits.overdue_billing_threshold | Text | Skipped | Same as Empty: field hidden (F-AC-25) |
| AC | credit_limits.bypass_credit_limit_check | On | Tested | F-AC-15 |
| AC | credit_limits.bypass_credit_limit_check | Off | Tested | F-AC-03 |
| AC | is_internal_customer | On | Tested | F-AC-13 |
| AC | is_internal_customer | Off | Tested | F-DT-21 |
| AC | is_internal_customer | Off again after represents_company is filled | Tested | F-AC-14 |
| AC | represents_company | Shown only when internal | Tested | F-AC-07 |
| AC | represents_company | Empty while internal | Tested | F-AC-08, F-AC-11 |
| AC | represents_company | Valid (free company) | Tested | F-AC-13 |
| SA | sales_team.sales_person | Disabled sales person | Tested | F-SA-07, F-SA-20, M-31 |
| PU | portal_users.user | Disabled user | Tested | F-PU-07 |
| AC | represents_company | Typed value that does not exist | Tested | F-AC-29 |
| AC | represents_company | Company already used by another customer | Tested | F-AC-12, M-21 |
| AC | represents_company | Picked then cleared | Tested | F-AC-33 |
| AC | companies | Shown only when internal and represents_company set | Tested | F-AC-13 |
| AC | companies | No rows | Tested | F-AC-13 |
| AC | companies | One row | Tested | F-AC-30 |
| AC | companies | Same company twice | Tested | F-AC-31 |
| AC | companies | Two different rows | Tested | F-AC-32 |
| AC | companies | Row left untouched (filled with default company) | Tested | F-AC-32 |
| AC | companies | Row with company cleared | Tested | F-AC-34 (Server-side not reached) |
| AC | internal combo | is_internal alone | Tested | F-AC-08, F-AC-11 (blocked) |
| AC | internal combo | is_internal + represents_company | Tested | F-AC-13 |
| AC | internal combo | is_internal + represents_company + companies | Tested | F-AC-30 |
| AC | internal combo | represents_company or companies without is_internal | Tested | F-AC-07, F-AC-13 (both hidden while is_internal is off) |
| AC | internal combo | is_internal unchecked after represents_company and companies are filled | Tested | F-AC-35 |
| TX | tax_id | Empty | Tested | F-DT-21 |
| TX | tax_id | Spaces only | Tested | F-TX-03 |
| TX | tax_id | Valid | Tested | F-TX-01 |
| TX | tax_id | Longer than 140 with special characters | Tested | F-TX-05, M-22 |
| TX | tax_id | Longer than 140, plain text | Tested | F-TX-11 |
| TX | tax_id | Special characters, short | Tested | F-TX-10 |
| TX | tax_id | Value already used on another customer | Tested | F-TX-04 |
| TX | tax_category | Valid | Tested | F-TX-06 |
| TX | tax_category | Disabled record | Tested | F-TX-06 |
| TX | tax_category | Picked then cleared | Tested | F-TX-09 |
| TX | tax_category | Typed value that does not exist | Tested | F-TX-12 |
| TX | tax_withholding_group | Valid | Tested | F-TX-07 |
| TX | tax_withholding_group | Picked then cleared | Tested | F-TX-09 |
| TX | tax_withholding_group | Typed value that does not exist | Tested | F-TX-12 |
| TX | tax_withholding_category | Valid | Tested | F-TX-08 |
| TX | tax_withholding_category | Picked then cleared | Tested | F-TX-09 |
| DT | payment_terms | Picked then cleared | Tested | F-DT-18 |
| DT | loyalty_program | Picked then cleared | Tested | F-DT-32 |
| TX | tax_withholding_category | Typed value that does not exist | Tested | F-TX-12 |
| TX | tax withholding | Group then category (filter on the category list) | Tested | F-TX-08 |
| ST | restrict_to_companies | On without companies | Tested | F-ST-05, M-17 |
| ST | restrict_to_companies | On with a company | Tested | F-ST-09 |
| ST | restrict_to_companies | Off | Tested | F-DT-21 (saved with 0) |
| ST | restrict_to_companies | Off again after companies are filled | Tested | F-ST-12 |
| ST | allowed_companies | Shown / required only when restricted | Tested | F-ST-08, F-ST-05 |
| ST | allowed_companies | Typed value that does not exist | Tested | F-ST-11 |
| ST | allowed_companies | Same company twice | Tested | F-ST-10 |
| ST | allowed_companies | Two different companies | Tested | F-ST-10 |
| ST | so_required | On | Tested | F-ST-01 |
| ST | so_required | Off | Tested | F-DT-21 |
| ST | dn_required | On | Tested | F-ST-01 |
| ST | dn_required | Off | Tested | F-DT-21 |
| ST | disabled | On | Tested | F-ST-04 |
| ST | disabled | Off | Tested | F-ST-04 |
| ST | is_frozen | On | Tested | F-ST-04 |
| ST | is_frozen | Off | Tested | F-ST-04 |
| ST | on_hold | On | Tested | F-ST-03 |
| ST | on_hold | Off | Tested | F-ST-03 |
| ST | on_hold | Off again after release_date is filled | Tested | F-ST-03 |
| ST | release_date | Shown only when on_hold | Tested | F-ST-02 |
| ST | release_date | Empty | Tested | F-ST-03 |
| ST | release_date | Past | Tested | F-ST-03 |
| ST | release_date | Today | Tested | F-ST-06 |
| ST | release_date | Future | Tested | F-ST-06 |
| ST | release_date | Text that is not a date | Tested | F-ST-07, M-26 (Server-side not reached) |
| SA | account_manager | Valid | Tested | F-SA-10 |
| SA | account_manager | Typed value that does not exist | Tested | F-SA-18 |
| SA | account_manager | Disabled user | Tested | F-SA-16 |
| SA | account_manager | Picked then cleared | Tested | F-SA-15 |
| SA | sales_team | No rows | Tested | F-DT-21 |
| SA | sales_team | One row | Tested | F-SA-10 |
| SA | sales_team | Two different rows | Tested | F-SA-12 |
| SA | sales_team | Same person twice | Tested | F-SA-13 |
| SA | sales_team | Row left empty | Tested | F-SA-20, F-SA-21, M-31 (row with empty sales person blocked by the browser; Server-side not reached) |
| SA | sales_team.sales_person | Valid (non-group) | Tested | F-SA-10 |
| SA | sales_team.sales_person | Group record | Tested | F-SA-19 |
| SA | sales_team.sales_person | Typed value that does not exist | Tested | F-SA-21 |
| SA | sales_team.contact_no | Shown / editable | Tested | F-SA-22 (hidden, no input) |
| SA | sales_team.contact_no | Text tests | Skipped | No input for contact_no in the row editor or the grid (F-SA-22); no other screen allowed by the Data rules edits this row |
| SA | sales_team.allocated_percentage | Empty | Tested | F-SA-23 |
| SA | sales_team.allocated_percentage | 0 | Tested | F-SA-08, M-23 |
| SA | sales_team.allocated_percentage | Negative | Tested | F-SA-14 |
| SA | sales_team.allocated_percentage | Decimal | Tested | F-SA-12 |
| SA | sales_team.allocated_percentage | Over 100 | Tested | F-SA-11, M-23 |
| SA | sales_team.allocated_percentage | Text | Tested | F-SA-23 |
| SA | sales_team.incentives | Shown / editable | Tested | F-SA-22 (hidden in editor, grid cell without input) |
| SA | sales_team.incentives | Number tests | Skipped | No input for incentives in the row editor or the grid (F-SA-22); no other screen allowed by the Data rules edits this row |
| SA | sales_team.allocated_amount | Read-only | Tested | F-SA-02 (read only by definition), F-SA-22 (hidden, no input in the row editor) |
| SA | sales_team.commission_rate | Read-only, fetched | Tested | F-SA-08 (fetched; read-only by definition F-SA-02) |
| SA | default_sales_partner | Valid | Tested | F-SA-09, F-SA-10 |
| SA | default_sales_partner | Typed value that does not exist | Tested | F-SA-16 |
| SA | default_sales_partner | Picked then cleared | Tested | F-SA-15 |
| SA | default_commission_rate | Empty | Tested | F-SA-24 |
| SA | default_commission_rate | 0 | Tested | F-SA-24 |
| SA | default_commission_rate | Negative | Tested | F-SA-03 |
| SA | default_commission_rate | Decimal | Tested | F-SA-01 |
| SA | default_commission_rate | Over 100 | Tested | F-SA-03 |
| SA | default_commission_rate | Very large | Tested | F-SA-24, F-SA-17 |
| SA | default_commission_rate | Text | Tested | F-SA-04 |
| PU | portal_users | No rows | Tested | F-DT-21 |
| PU | portal_users | One row | Tested | F-PU-04, M-25 |
| PU | portal_users | Two different rows | Tested | F-PU-06 |
| PU | portal_users | Same user twice | Tested | F-PU-05 |
| PU | portal_users | Row left empty | Tested | F-PU-02, M-24 |
| PU | portal_users.user | Typed value that does not exist | Tested | F-PU-08 |
| PU | portal_users.user | System user | Skipped | Saving a portal row gives the user the Customer role (M-25, F-PU-04); the only system users on the site were not created by this run (Administrator and site users), and changing their roles is outside the Data rules. The list offers system users (F-PU-03) |
| MI | lead_name | Read-only | Tested | F-MI-24 |
| MI | opportunity_name | Read-only | Tested | F-MI-24 |
| MI | prospect_name | Read-only | Tested | F-MI-24 |
| MI | market_segment | Valid | Tested | F-MI-07 |
| MI | market_segment | Typed value that does not exist | Tested | F-MI-11 |
| MI | market_segment | Picked then cleared | Tested | F-MI-07 |
| MI | industry | Valid | Tested | F-MI-07 |
| MI | industry | Typed value that does not exist | Tested | F-MI-07 |
| MI | industry | Picked then cleared | Tested | F-MI-17 |
| MI | website | Valid | Tested | F-MI-01 |
| MI | website | Wrong format | Tested | F-MI-06 |
| MI | website | More than one value | Tested | F-MI-09 |
| MI | website | Spaces only | Tested | F-MI-09 |
| MI | website | Longer than 140 | Tested | F-MI-12 |
| MI | language | Default | Tested | F-MI-03 |
| MI | language | Valid, other language | Tested | F-MI-16 |
| MI | language | Disabled record | Tested | F-MI-13 |
| MI | language | Typed value that does not exist | Tested | F-MI-11 |
| MI | language | Cleared | Tested | F-MI-08 |
| MI | customer_pos_id | Read-only | Tested | F-MI-24 |
| MI | customer_details | Empty | Tested | F-DT-21 |
| MI | customer_details | Valid | Tested | F-MI-02 |
| MI | customer_details | Spaces only | Tested | F-MI-10 |
| MI | customer_details | Very long | Tested | F-MI-18 |
| MI | customer_details | Special characters | Tested | F-MI-02 |
| MI | supplier_numbers | No rows | Tested | F-DT-21 |
| MI | supplier_numbers | One row | Tested | F-MI-14 |
| MI | supplier_numbers | Two different rows | Tested | F-MI-19 |
| MI | supplier_numbers | Same company twice | Tested | F-MI-20 |
| MI | supplier_numbers | Row left empty | Tested | F-MI-21 |
| MI | supplier_numbers.company | Typed value that does not exist | Tested | F-MI-22 |
| MI | supplier_numbers.company | Valid (picked) | Tested | F-MI-19 |
| MI | supplier_numbers.company | Cleared | Tested | F-MI-21 |
| MI | supplier_numbers.supplier_number | Special characters | Tested | F-MI-14 |
| MI | supplier_numbers.supplier_number | Empty | Tested | F-MI-21 |
| MI | supplier_numbers.supplier_number | Spaces only | Tested | F-MI-20 |
| MI | supplier_numbers.supplier_number | Longer than 140 | Tested | F-MI-23 |
| MI | supplier_numbers.supplier_number | Value already used on another row | Tested | F-MI-19 |
| D | D-01 naming | Branches: new name, name used, < >, over 140 | Tested | D-01 (F-DL-15, F-DL-35, F-DL-34, F-DL-36) |
| D | D-01 naming | Name changed on a saved record (record name kept) | Tested | F-DT-23, F-DT-25 |
| D | D-01 naming | Naming by naming series (setting "Customer Naming By") | Skipped | The setting is "Customer Name" (S-01); switching it to Naming Series would change a site setting, which the Data rules forbid. Only the current branch was observed |
| X | Quotation | Customer values copied | Tested | X-01 to X-07 |
| X | Sales Order | Customer values copied | Tested | X-01 to X-10, X-14 |
| X | Delivery Note | Customer values copied | Tested | X-12 |
| X | Sales Invoice | Customer values copied | Tested | X-13, X-15 |
| X | Sales Invoice | Customer accounts row used as debit_to | Tested | X-19 |
| X | POS (Point of Sale) | Page opens, customer list | Tested | X-24 |
| X | POS (Point of Sale) | Customer picked in POS: values copied | Skipped | The POS customer field was not found with the selector used (`.customer-section input[data-fieldname="customer"]`, step failed after 8 s); the session's work budget did not allow finding the POS page structure. Copying to a Sales Invoice is covered by X-13 |
| X | Payment Entry | Party and account taken from the customer / invoice | Tested | X-22 |
| X | Lead | Convert to customer: values carried, lead_name set | Tested | X-21 |
| X | Opportunity / Prospect | Link to customer (opportunity_name / prospect_name) | Tested | X-23 (lead path: opportunity moved to the customer; opportunity_name and prospect_name stay empty) |
| X | Sales Order, Sales Invoice | Checked on submit: credit limit | Tested | X-18, D-05 |
| X | Sales Invoice | Checked on save: on hold, frozen; disabled not offered | Tested | X-17, D-06 |
| L | Customer form after save | Buttons and menus View, Create, Actions | Tested | L-01 |
| L | Customer form after save | "..." menu | Tested | L-05 |
| L | Customer form after save | Actions > Get Customer Group Details | Tested | L-06 |
| L | Customer list | List actions (Actions menu with selected rows) | Tested | L-12 |
| L | Rename | Rename a customer | Tested | L-10 |
| L | Rename | Rename to an existing name without merge | Tested | L-11, M-37 |
| L | Rename | Rename to an existing name with merge | Skipped | Merging cannot be undone (dialog text) and would remove a RUN-02 customer kept as evidence |
| L | Disable | Disabled customer on documents | Tested | D-06 |
| L | Delete | Customer without transactions | Tested | L-09 |
| L | Delete | Customer with submitted transactions | Tested | L-08, M-36 |
| P | Customer DocPerm | Every role row read (standard and custom) | Tested | P-01 to P-11 |
| P | Field permission levels | Fields above level 0 | Tested | P-10 |
| P | Behaviour with a non-Administrator user | Create / write as Sales User | Skipped | Needs a user with only that role; creating or changing users and roles is outside the Data rules (only customers and sales/payment documents may be created) |
| S | Selling Settings | All fields read | Tested | S-01 to S-06 |
| S | Accounts Settings | All fields read | Tested | S-07 to S-12 |
| S | Stock Settings | All fields read | Tested | S-18 |
| S | CRM Settings | All fields read | Tested | S-13 |
| S | Global Defaults | All fields read | Tested | S-14 |
| S | System Settings | All fields read | Tested | S-17 |
| S | POS Settings | All fields read | Tested | S-19 |
| S | Company OUR TEST COMPANY | All fields read | Tested | S-15, S-16 |
| D | D-02 contact | Branches in the dialog: none / any one field / invalid email or phone | Tested | D-02 |
| D | D-02 contact | Full form after the switch: no contact | Tested | FL-02.6 |
| D | D-03 address | Branches in the dialog: none / some of the three / all three / only line 2, state, ZIP | Tested | D-03 |
| D | D-03 address | Full form after the switch with a full address: rejected | Tested | FL-02.4, M-12 |
| D | D-04 loyalty | No auto program / one match / two matches | Tested | D-04 |
| D | D-04 loyalty | Program picked by hand (not for the customer's group) | Tested | F-DT-32 |
| D | D-05 credit limit | Sales Order within the limit | Tested | D-05 |
| D | D-05 credit limit | Sales Order over the limit (no bypass) | Tested | D-05, M-33 |
| D | D-05 credit limit | Sales Order over the limit with bypass at sales order; invoice over the limit | Tested | D-05 |
| D | D-05 credit limit | Customer limit and group limit both set: which applies | Tested | D-05 (customer's own limit) |
| D | D-05 credit limit | Customer without limit, group with limit | Tested | D-05 |
| D | D-06 transaction proceeds | Customer on hold | Tested | D-06, M-34 |
| D | D-06 transaction proceeds | Customer disabled | Tested | D-06 (browser; Server-side not reached) |
| D | D-06 transaction proceeds | Customer frozen | Tested | D-06, M-35 |
| D | D-06 transaction proceeds | so_required (allow without sales order) checked: invoice without sales order | Tested | D-06 |
| D | D-06 transaction proceeds | so_required and dn_required unchecked: invoice without sales order and delivery note | Tested | D-06 |
| D | D-06 transaction proceeds | dn_required (allow without delivery note) checked: invoice without delivery note | Tested | D-06 (same outcome as unchecked: the invoice of RUN-02 X Copy with flags off already proceeded) |
| D | D-06 transaction proceeds | restrict_to_companies: document in another company | Tested | D-06 |
| D | D-06 transaction proceeds | restrict_to_companies: document in the allowed company | Tested | D-06 |
| D | D-07 defaults copied | Customer values copied to a document (see X rows) | Tested | D-07, X-01 to X-10 |
| D | D-07 defaults copied | Customer empty, customer group values copied | Tested | X-14 |
| D | D-08 tax template | Tax category with a tax rule: template applied | Tested | D-08 |
| D | D-08 tax template | Two categories, two templates | Tested | D-08 |
| D | D-08 tax template | No tax category | Tested | D-08 |
