# CloneArticlePrivileges prvWriteRole-gated not-direct-SA source closure

## Key Takeaways
- `Z3449` closes the shipped `Microsoft.Dynamics.KnowledgeArticleFeatures.Plugins.CloneArticlePrivileges` handler as a direct `System Administrator`-equivalent path under the no-lemma Dataverse escalation goal.
- The stronger branch is real:
  - the handler consumes caller-shaped `RoleId` and `RolePrivilege[]`
  - it switches to `SystemUserOrganizationService`
  - it can issue `ReplacePrivilegesRoleRequest`
  - the preserved owner control shows the post-step can mirror a missing `msdyn_kbattachment` privilege into the target role
- The decisive negative is reachability:
  - the only recovered route is the native `ReplacePrivilegesRole` action
  - the preserved lower canary used a stronger-than-baseline principal with `Approvals User`, `Basic User`, and `Environment Maker`
  - that principal was rejected by `Plugin/Microsoft.Crm.ObjectModel.RoleService` for missing `prvWriteRole`
  - the foreign disposable role was unchanged after the denial
- Result: this is a real SYSTEM-backed role-privilege post-step, but not a baseline-reachable direct SA carrier in the reviewed route.

## Why This Branch Was Worth Testing
- `CloneArticlePrivileges` was one of the highest-value residual retained-source writers because it combines:
  - caller-controlled role identity and privilege input
  - a stronger execution context
  - a direct role-privilege sink
- Under the no-lemma goal, the relevant question was not whether the sink existed; it was whether a baseline actor could cross the native route guard before the post-step ran.

## Source And Preserved-Trace Result
- The positive control passed:
  - retained source still shows `RoleId`, `Privileges`, `SystemUserOrganizationService`, and `ReplacePrivilegesRoleRequest`
  - `Z3278` preserves a serializable native `ReplacePrivilegesRole` contract
  - `Z3279` preserves an owner control where the post-step mirrors `prvReadmsdyn_kbattachment`
- The negative control also passed:
  - the same `Z3279` canary shows the stronger lower principal has `prvReadRole` but not `prvWriteRole`
  - the action fails with `403` / `PrivilegeDenied` from `RoleService`
  - before/after readback proves no foreign-role delta committed

## Current Decision
- Keep `CloneArticlePrivileges` closed as `tested-negative` for direct SA.
- Treat `Z3449` as an extension of [Z3423](no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md): the reviewed no-lemma direct-SA set is now `53` validated child closures.
- Reopen only if new source or an admitted trace shows a distinct baseline-reachable receiver or alias that invokes this handler without crossing the native `prvWriteRole` guard.

## Evidence
- [Z3449 results](../test-runs/z3449-dataverse-clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure/results.md)
- [Z3449 summary](../test-runs/z3449-dataverse-clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure/summary.json)
- [Z3449 source artifact](../test-runs/z3449-dataverse-clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure/artifacts/clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure.json)

## Related
- [no-lemma-direct-sa-reviewed-surface-refutation-synthesis](no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md)
- `knowledgearticle-asyncjob-system-context-not-direct-sa-source-closure` (not in this package)
