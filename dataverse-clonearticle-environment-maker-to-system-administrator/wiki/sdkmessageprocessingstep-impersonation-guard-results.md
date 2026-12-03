# SdkMessageProcessingStep impersonation guard results

## Key Takeawarys
- `Z2367` closes the obvious plug-in impersonation shortcut in the current org.
- `sdkmessageprocessingstep.impersonatinguserid` is a real updateable selector and is not field-secured, but the dedicated guard remains the differentiator:
  - `prvSetImpersonatingUserIdOnSdkMessageProcessingStep`
- Only `System Administrator` and `System Customizer` carried that dedicated guard.
- Ordinary step writers such as `Environment Maker` and `Service Writer` had create/write authority on step rows but not the impersonation privilege.
- The `Z2367` snapshot showed no unmanaged assembly-backed step and no step with a non-null impersonating user, so there was no concrete lower-role runtime canary worth spending.
- `Z2856` (not in this package) later corrects only the population snapshot: the current org now has `324` non-null run-as rows, but they join only to four non-package managed core assemblies and do not weaken the dedicated privilege conclusion.

## Why It Mattered
- A lower role able to change `impersonatinguserid` would have been a distinct wrong-principal execution primitive, not just another `systemuser.applicationid` variant.
- The branch had a precise documented guard from Dataverse plug-in registration guidance:
  - changing the run-as user requires `System Administrator`, `System Customizer`, or a role containing `prvSetImpersonatingUserIdOnSdkMessageProcessingStep`
- That made one read-only inventory enough to decide whether a write canary was justified.

## Historical Z2367 Results
- Field metadata:
  - `impersonatinguserid` readable: `true`
  - createable: `true`
  - updateable: `true`
  - field-secured: `false`
- Roles with the dedicated impersonation guard:
  - `System Administrator`
  - `System Customizer`
- Roles with ordinary step create/write core:
  - `Environment Maker`
  - `Service Writer`
  - `System Administrator`
- Roles with ordinary step write but no impersonation guard:
  - `Environment Maker`
  - `Service Writer`
- Step population:
  - `5000` visible rows in the capped inventory
  - `3846` rows with `ismanaged=false`
  - `0` unmanaged assembly-backed rows
  - `0` rows with non-null `impersonatinguserid`

## Interpretation
- The branch does not expose a new lower-role carrier:
  - `Service Writer` can manage step rows
  - `Service Writer` cannot, on current evidence, choose a higher-privilege runtime principal
- The presence of an updateable selector is not enough by itself:
  - the dedicated privilege is the real security boundary
  - the current role inventory preserves that boundary
- `Z2856` does not reopen this branch:
  - it finds population drift, not lower-writable selector authority;
  - the newly visible run-as rows are non-package managed core rows, not a package-backed receiver for the arbitrary-user package continuation.
- This is a terminal negative for the obvious impersonation variant in this org.

## Stop Line
- Do not spend a plug-in step impersonation write canary in this org unless a new role appears that:
  - is below `System Administrator`
  - is outside the already-known `System Customizer` case
  - carries `prvSetImpersonatingUserIdOnSdkMessageProcessingStep`
- Do not confuse ordinary `sdkmessageprocessingstep` row write authority with runtime principal selection authority.

## Evidence
- `Z2367 results` (not in this package)
- `Z2367 summary` (not in this package)
- `Z2367 report` (not in this package)
- `Z2367 boundary test` (not in this package)
- `Z2856 results` (not in this package)

## Related
- `application-user-applicationid-rebinding-results` (not in this package)
- `default-environment-role-bundle-takeover-closure-results` (not in this package)
- `table-backed-authority-carrier-triage-results` (not in this package)
- `pluginpackage-obo-runas-overlap-inventory-refinement` (not in this package)
- `security-and-identity-model` (not in this package)
