# Permissions (P)

Role permissions on Customer as set on this site, read on 2026-11-26 (GET of the Customer DocPerm rows; Custom DocPerm for Customer: none, so the standard rows apply). Level 0 unless stated. Columns: Read, Create, Write, Delete, Submit, Report, Export; Other lists Select, Import, Share, Print, Email, Cancel, Amend and "if owner". Customer is not submittable, so Submit, Cancel and Amend are 0 for all. The tests in this run were all made as Administrator; no permission was tested with another user (no user with only these roles was created, Data rules).

Proof: evidence/P-customer-perms-bodies/request-2-...DocPerm...json (standard rows), request-3-...Custom_DocPerm...json (empty), evidence/P-customer-perms.json (step permlevels).

| ID | Role | Level | Read | Create | Write | Delete | Submit | Report | Export | Other | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P-01 | Sales Master Manager | 0 | y | y | y | y | n | y | y | Import, Share, Print, Email | Observed |
| P-02 | Sales Master Manager | 1 | y | n | y | n | n | n | n | - (level 1 fields: restrict_to_companies, allowed_companies and their section) | Observed |
| P-03 | Sales User | 0 | y | y | y | n | n | y | n | Share, Print, Email | Observed |
| P-04 | Sales Manager | 0 | y | n | n | n | n | y | n | Print, Email | Observed |
| P-05 | Accounts Manager | 0 | y | n | n | n | n | y | n | Print, Email | Observed |
| P-06 | Accounts User | 0 | y | n | n | n | n | y | n | Print, Email | Observed |
| P-07 | Stock Manager | 0 | y | n | n | n | n | y | n | Print, Email | Observed |
| P-08 | Stock User | 0 | y | n | n | n | n | y | n | Print, Email | Observed |
| P-09 | Fulfillment User, Delivery User, Delivery Manager, HR Manager, HR User, Quality Manager, Website Manager, Projects Manager, Projects User, Employee, Maintenance User, Maintenance Manager, Purchase Master Manager, Support Team | 0 | n | n | n | n | n | n | n | Select only (can pick a customer in link fields) | Observed |
| P-10 | Field permission levels | - | - | - | - | - | - | - | - | Only restrict_to_companies, allowed_companies and company_restrictions_section have permlevel 1: only Sales Master Manager (level 1 write) can change company restrictions; Sales User can create customers but cannot set them | Observed |
| P-11 | Customer role (given to portal users, M-25) | - | n | n | n | n | n | n | n | No DocPerm row on Customer | Observed |
