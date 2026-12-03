# Knowledge graph excerpt

Nodes exported from the research DAG, with their immediate edges.

## `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`

- Kind: `exploit`
- Status: `reported`
- Label: Environment Maker CloneArticle plus Process Mining System Administrator escalation
- Boundary:
  - actor: Same-environment delegated Dataverse user with only Environment Maker but no System Administrator, prvWriteRole, prvWriteUser, or prvAssignRole.
  - starting_authority: The caller has the stock Environment Maker role and can create caller-context SDK message processing steps and owned inert Process Mining draft tasks, but lacks role-write and role-assignment authority.
  - operation: Register CloneArticlePrivileges at synchronous stage 10 on ReplacePrivileges, write an administrator-equivalent privilege superset into the zero-holder Process Mining User role, trigger the shipped Process Mining Share handler, and associate System Administrator to self.
  - guard: Native ReplacePrivilegesRole and systemuserroles_association authorization must prevent a lower caller from mutating role privileges or assigning administrator authority.
  - asset: Dataverse security-role privilege state and the real System Administrator role assignment on the lower user.
  - unauthorized_end_state: The lower caller holds the real System Administrator role after the transient carrier is restored and removed.

Reported 2026-07-20 after an Environment Maker-only Dataverse user used the confirmed CloneArticlePrivileges stage-10 pre-validation role-write primitive to make the zero-holder Process Mining User role cover System Administrator privileges, invoked the shipped Process Mining Share handler to attach that isolated carrier, and then self-assigned the real System Administrator role. Z3804 replayed the full chain from exactly Environment Maker and showed that removing Environment Maker left only Approvals User plus Basic User, which failed before the chain on missing prvCreatemsdyn_pminferredtask and prvReadSolution. Direct role-write and direct role-assignment controls denied without mutation or membership; cleanup restored the managed carrier baseline and zero-holder state.

Edges:

- `dataverse.authorization` --parent--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `dataverse.authorization` --parent--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --related--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`

## `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`

- Kind: `exploit`
- Status: `reported`
- Label: Environment Maker CloneArticle pre-validation SYSTEM role write

A delegated Environment Maker without prvWriteRole registered CloneArticlePrivileges at stage 10 on ReplacePrivileges. The direct control returned 403 with no delta; the candidate also returned 403 but independent readback proved the submitted Knowledge Article privilege and handler-added attachment privilege committed. Z3804 later replayed the full Process Mining System Administrator chain from exactly Environment Maker and showed the no-Environment-Maker control stopped before the chain on missing prvCreatemsdyn_pminferredtask and prvReadSolution.

Edges:

- `dataverse.authorization` --parent--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `dataverse.authorization` --parent--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --related--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`

## `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`

- Kind: `report`
- Status: `reported`
- Label: MSRC report: Dataverse CloneArticlePrivileges System Administrator escalation
- Boundary:
  - actor: Same-environment delegated Dataverse user with only Environment Maker but no System Administrator, prvWriteRole, prvWriteUser, or prvAssignRole.
  - starting_authority: The caller has the stock Environment Maker role and can create caller-context SDK message processing steps and owned inert Process Mining draft tasks, but lacks role-write and role-assignment authority.
  - operation: Register CloneArticlePrivileges at synchronous stage 10 on ReplacePrivileges, write an administrator-equivalent privilege superset into the zero-holder Process Mining User role, trigger the shipped Process Mining Share handler, and associate System Administrator to self.
  - guard: Native ReplacePrivilegesRole and systemuserroles_association authorization must prevent a lower caller from mutating role privileges or assigning administrator authority.
  - asset: Dataverse security-role privilege state and the real System Administrator role assignment on the lower user.
  - unauthorized_end_state: The lower caller holds the real System Administrator role after the transient carrier is restored and removed.

MSRC-ready package generated 2026-07-20 for a Dataverse authorization bypass where a lower Environment Maker used CloneArticlePrivileges pre-validation SYSTEM role writes plus the shipped Process Mining fixed-role assignment path to obtain the real System Administrator role. Z3804 tightened the tested stock-role prerequisite to Environment Maker only and showed the no-Environment-Maker control stopped before the chain on missing prvCreatemsdyn_pminferredtask and prvReadSolution.

Edges:

- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --parent--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation` --related--> `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --related--> `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write`
- `report.msrc-z3802-dataverse-clonearticle-processmining-system-administrator-escalation` --derived_from--> `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation`

## `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure`

- Kind: `boundary`
- Status: `tested-negative`
- Label: CloneArticlePrivileges prvWriteRole-gated not-direct-SA source closure
- Boundary:
  - actor: A baseline Dataverse actor with default environment membership and no imported Service Writer lemma.
  - starting_authority: Baseline Dataverse user; no privileged Dataverse role, no Entra role, and no imported Service Writer lemma.
  - operation: Join the recovered CloneArticlePrivileges source, the native ReplacePrivilegesRole contract, and the preserved lower-route canary.
  - guard: The native ReplacePrivilegesRole route must pass prvWriteRole authorization before the SYSTEM post-step can mutate any role.
  - asset: The shipped KnowledgeArticleFeatures CloneArticlePrivileges SYSTEM role-privilege post-step.
  - unauthorized_end_state: A baseline actor causes the SYSTEM post-step to write a chosen role privilege set or otherwise obtains System Administrator-equivalent authority.

Z3449 closes the retained CloneArticlePrivileges direct-SA interpretation without importing the Service Writer lemma: caller-shaped RoleId/Privileges really do reach a SYSTEM ReplacePrivilegesRoleRequest post-step, but the only recovered native ReplacePrivilegesRole route is denied to the stronger lower actor at the RoleService prvWriteRole guard before any foreign-role delta commits.

Edges:

- `dataverse.authorization` --parent--> `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure`
- `dataverse.authorization` --parent--> `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis`
- `dataverse.authorization` --parent--> `dataverse.authorization.post-z3449-direct-role-systemuser-writer-census-source-closure`
- `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure` --related--> `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis`
- `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis` --related--> `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure`
- `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis` --related--> `dataverse.authorization.post-z3449-direct-role-systemuser-writer-census-source-closure`
- `dataverse.authorization.post-z3449-direct-role-systemuser-writer-census-source-closure` --related--> `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure`
- `dataverse.authorization.post-z3449-direct-role-systemuser-writer-census-source-closure` --related--> `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis`

## `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis`

- Kind: `boundary`
- Status: `tested-negative`
- Label: Dataverse no-lemma direct-SA reviewed-surface refutation synthesis
- Boundary:
  - actor: A default delegated human below any imported Service Writer lemma.
  - starting_authority: Baseline Dataverse user with no privileged Dataverse role and no imported Service Writer lemma.
  - operation: Refresh the historical 27-child synthesis with the 25 independently validated post-Z3370 direct-SA child closures.
  - guard: A no-lemma direct-SA claim must not survive unless at least one reviewed execution surface remains baseline-reachable, preserves attacker control after stronger-context rebinding, and reaches a direct authority-bearing sink.
  - asset: The currently reviewed retained-source set of Microsoft-shipped Dataverse execution surfaces that could have yielded direct System Administrator-equivalent authority.
  - unauthorized_end_state: Any reviewed Microsoft-shipped execution surface directly grants the attacker System Administrator or another deterministic SA-equivalent role or capability.

Z3423 remains the synthesis artifact for the retained no-lemma direct-SA search. The reviewed child set still contains 58 independently validated negative closures; Z3477 adds a supplemental exact-sink residual stop line showing the remaining wikiMentioned=false tail has only three stronger-write rows, two already-closed families plus one ModernFlow RetrieveUnpublishedRequest scanner false positive, so no new direct-SA carrier survives in that residual slice.

Edges:

- `dataverse.authorization` --parent--> `dataverse.authorization.connector-generateentitycatalog-caller-bound-sdkstep-not-direct-sa-source-closure`

## `artifact.z3327-dataverse-processmining-fixed-role-direct-sa-closure`

- Kind: `artifact`
- Status: `tested-negative`
- Label: Z3327 Dataverse Process Mining fixed-role direct-SA closure

Z3327 closes the fixed Process Mining role as a direct SA-equivalent carrier under the no-lemma constraint: shipped source proves the SYSTEM-context assignment exists, while preserved same-tenant inventory resolves the assigned Process Mining User role to only prvReadCustomAPI and prvReadPluginAssembly and excludes it from prvAssignRole. Postmortem hypothesis: the branch terminates because the fixed shipped role is a read-only Process Mining user role rather than a direct authority carrier.

Edges:

- `artifact.z3327-dataverse-processmining-fixed-role-direct-sa-closure` --tests--> `dataverse.authorization`
- `dataverse.authorization` --parent--> `artifact.z3327-dataverse-processmining-fixed-role-direct-sa-closure`
- `dataverse.authorization` --parent--> `dataverse.authorization.pm-getdatalakefolder-readshare-not-direct-sa-source-closure`
- `dataverse.authorization.pm-getdatalakefolder-readshare-not-direct-sa-source-closure` --related--> `artifact.z3327-dataverse-processmining-fixed-role-direct-sa-closure`

## `test.z2367-dataverse-sdkmessageprocessingstep-impersonation-surface-inventory`

- Kind: `artifact`
- Status: `tested-negative`
- Label: Z2367 Dataverse sdkmessageprocessingstep impersonation surface inventory

Read-only Z2367 inventory. No plug-in step, type, assembly, or impersonating user field changed.

Edges:

- `dataverse.authorization.executable-metadata.sdkmessageprocessingstep-impersonatinguserid-current-org` --parent--> `test.z2367-dataverse-sdkmessageprocessingstep-impersonation-surface-inventory`
- `test.z2367-dataverse-sdkmessageprocessingstep-impersonation-surface-inventory` --tests--> `dataverse.authorization.executable-metadata.sdkmessageprocessingstep-impersonatinguserid-current-org`
