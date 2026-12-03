# Post-Z3449 direct role/systemuser writer census source closure

## Key Takeaways
- `Z3451` is a supplemental residual closure for the no-lemma Dataverse direct-SA search after `CloneArticlePrivileges`.
- The exact retained-corpus census found `10` files containing at least one of:
  - `AddPrivilegesRoleRequest`, `ReplacePrivilegesRoleRequest`, or `RemovePrivilegeRoleRequest`
  - `systemuserroles_association`
  - `new Entity("systemuser")`
- Those `10` files collapse to already-reviewed families:
  - ApplicationUser
  - SmartDataImport
  - Flow Approvals
  - Process Mining
  - Power Pages
  - CloneArticlePrivileges
- Result: no new unclosed direct role or `systemuser` writer remains in this exact retained slice.

## Why This Branch Was Worth Testing
- After `Z3449`, the nearest remaining ambiguity was not another broad execution-surface theory; it was whether some direct authority writer had simply been missed by the earlier stronger-context scans.
- A narrow exact-writer census is higher value than another broad pass because it asks the closest possible question to direct SA:
  - is there still any unclosed role-privilege request
  - any unclosed `systemuserroles_association`
  - or any unclosed `systemuser` creation path

## Source Result
- The positive control passed:
  - the scan still rediscovers the known direct-writer families and their exact source files
  - the corpus still contains all three writer classes: role-privilege request, role association, and `systemuser` creation
- The negative control also passed:
  - every exact writer file maps to local closure evidence already in the reviewed model
  - no unexpected direct-writer file remains outside that closure map

## Current Decision
- Keep the exact direct role/`systemuser` writer residue closed for the current no-lemma synthesis.
- Treat `Z3451` as a supplemental residual stop line beneath [Z3423](no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md); it does not change the reviewed child count of `53`.
- Reopen only with genuinely new Microsoft-shipped source, recovered receiver code, or an admitted live trace outside this exact writer census.

## Evidence
- `Z3451 results` (not in this package)
- `Z3451 summary` (not in this package)
- `Z3451 source artifact` (not in this package)

## Related
- [no-lemma-direct-sa-reviewed-surface-refutation-synthesis](no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md)
- [clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure](clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure.md)
- `post-z3439-direct-authority-sink-delta-scan-source-closure` (not in this package)
