# No-lemma direct-SA reviewed-surface refutation synthesis

## Key Takeaways
- `Z3423` remains the synthesis artifact for the retained-source direct-SA search under the user constraint that the existing Service Writer lemma cannot be used; `Z3474` is the latest additive child closure, and `Z3370` remains the historical 27-child synthesis artifact.
- The current reviewed set contains `58` independently validated child closures.
- Every child closure is `tested-negative` and records:
  - no direct System Administrator-equivalent protected effect
  - a concrete kill condition
  - no residual ambiguity within its own predicate scope
- `Z3357` high-confidence route-local survivors are already fully consumed by the KnowledgeHarvest child closures, and `Z3362` contributes no new high-confidence row-derived survivor.
- `Z3443` is a supplemental residual scan, not a new child family: the remaining stronger-context sink-token delta contains only three already-closed direct writers plus three read-only `applicationid` lookup families.
- `Z3446` is another supplemental closure, not a new child family: the remaining Power Pages PredicateAuthorization generated-role helper creates roles and writes privileges, but its visible privilege algebra stays CRUD/Append table metadata under caller-bound plug-ins.
- `Z3449` adds one new child closure: `CloneArticlePrivileges` is a real SYSTEM-backed `ReplacePrivilegesRoleRequest` post-step, but the only recovered route is still killed by native `prvWriteRole` authorization before the stronger lower actor can commit any role delta.
- `Z3451` is a supplemental exact-writer census, not a new child family: every retained direct role-privilege, `systemuserroles_association`, or `systemuser` creation hit now maps to existing local closure evidence.
- `Z3454` is a second supplemental exact-writer census, also not a new child family: every retained `customapi`, `sdkmessageprocessingstep`, or `pluginassembly` new-Entity writer hit now maps to existing closure evidence or direct caller-bound source, and no exact `pluginassembly` writer remains in this retained slice.
- `Z3458` is a third supplemental residual closure, also not a new child family: the already-proven CustomAPI alias primitive still spans `53` stronger-context handlers, but the recovered aliasable handler/helper set contains `0` exact direct authority-sink hits and therefore does not become a direct baseline-to-SA carrier on current retained source.
- `Z3477` is a fourth supplemental residual closure, also not a new child family: the remaining `wikiMentioned=false` exact-sink tail now collapses to three stronger-write rows, two already-closed child families plus one ModernFlow `RetrieveUnpublishedRequest` scanner false positive, so the current tail contains no new direct-SA carrier.
- `Z3479` is a fifth supplemental residual closure, also not a new child family: the retained `CreateOrganizationService(...)` constructor census now reduces to seven nontrivial residual rows, all of which collapse to caller-context wrappers, an existing Power Pages overload closure, or read-only first-party app-user routes rather than a caller-controlled alternate-principal direct-SA carrier.
- `Z3460` adds one new child closure: `Microsoft.AdminUserSync.UserRoleAssignmentChangeListenerPlugin` is a real authority-shaped receiver family, but the current default-environment branch is killed before any protected write because `mserp_usermanagementdvuserinfoentity` and `mserp_usermanagementdvuserroleentity` are required and absent in the preserved `Z3212` metadata readback.
- `Z3464` adds one new child closure: `Microsoft.Dynamics.KnowledgeManagement.Plugins.SolutionProvisionHandler` is a real import-solution surface, but the retained branch is killed because the active route is `Update` on `organization`, the imported bytes come only from fixed secure configuration, and the visible organization service remains caller-bound.
- `Z3468` adds one new child closure: `Microsoft.Dynamics.SLAManagement.Plugins.ServiceLevelAgreementKPIService` really does contain a SYSTEM workflow-create helper, but the retained branch is killed because `CreateMasterFlow()` / `CreateFlow()` remain private and uncalled from the registered SLA KPI entrypoints, while the stronger preserved baseline still lacks the relevant SLA and `msdyn_slakpi` route privileges.
- `Z3471` adds one new child closure: `Microsoft.Dynamics.SLAManagement.Plugins.ServiceLevelAgreementService.CheckAndActivateCustomTimeCalculationWorkflows()` is caller-reachable from the registered SLA `Update` route and really does read `sdkmessageprocessingstep` state through SYSTEM, but the stronger leg is read-only, every actual step/workflow state change stays caller-bound, and the stronger preserved baseline still lacks the relevant SLA route privileges.
- `Z3474` adds one new child closure: `Microsoft.Dynamics.PowerVA.Plugins.BotComponentConnectionReference.PostOperationBotComponentToConnectionReferenceDelete` is a real SYSTEM-backed `connectionreference` delete path, but the retained branch is killed because the target stays bound to the current preimage pair, the stronger write is lifecycle cleanup gated by botcomponent shared variables plus sibling-reference checks, and the reviewed slice exposes no direct role, `systemuser`, `pluginassembly`, `customapi`, `sdkmessageprocessingstep`, application-identity, or impersonation sink.
- Result: the currently reviewed retained-source surface set does not prove a direct baseline-user-to-SA path.

## Refutation Statement
- Under the current reviewed retained-source surface set, a baseline Dataverse actor does not obtain direct System Administrator-equivalent authority from any of the reviewed Microsoft-shipped execution surfaces without importing the Service Writer lemma.
- This is a reviewed-corpus refutation, not a universal theorem about unrecovered future or live-only surfaces.

## Scope
- Included:
  - the historical 27-child `Z3370` synthesis artifact
  - the 25 post-`Z3370` additive child closures through `Z3439`
  - the `Z3357` and `Z3362` route-local survivor scans
- Excluded:
  - unrecovered receiver code
  - unobserved live-only product behavior
  - new future Microsoft-shipped surfaces not yet represented in the retained corpus

## Why The Synthesis Is Defensible
- The direct-SA search is no longer resting on scattered negative notes.
- The current child set spans:
  - dynamic dispatchers
  - generated Custom API and low-code plug-in admission paths
  - ApplicationUser and fixed-role bridges
  - PowerVA, Copilot, Portal, Enterprise Connectors, Knowledge Management, KnowledgeHarvest, Desktop Flow, Data Lake, DelegatedAuthorization, and SLA families
- Every child has its own validated closure contract rather than an inferred global conclusion.
- The synthesis only claims what those child closures jointly prove: no direct SA witness exists inside the reviewed set.

## Current Decision
- Do not rerun unchanged families from the reviewed set.
- Do not reuse the Service Writer lemma to claim success in this branch.
- `Z3423` refreshes the synthesis over the historical `Z3370` artifact plus the twenty-five additive child closures `Z3372`, `Z3373`, `Z3376`, `Z3378`, `Z3381`, `Z3384`, `Z3385`, `Z3387`, `Z3392`, `Z3394`, `Z3395`, `Z3396`, `Z3397`, `Z3402`, `Z3404`, `Z3406`, `Z3410`, `Z3411`, `Z3412`, `Z3413`, `Z3415`, `Z3416`, `Z3417`, `Z3437`, and `Z3439` (`NotifyOnWorkflowUpdatePlugin`, `pm_GetDatalakeFolderEntity`, SmartDataImport fixed `Async ingestion` widening, `ConnectorGenerateEntityCatalogPlugin` fixed SDK-step creation, `PreOperationDesktopFlowClaimsEvaluationPlugin` same-row SYSTEM read plus local claims writeback, `PreOperationDesktopFlowSaveAccessPlugin` SYSTEM type reread plus `RetrievePrincipalAccess` readback with local `trustedaccess` writeback, `RefreshProcessOnWorkflowUpdatePlugin` SYSTEM business-process/dependency readback plus caller-bound DFAI `triggerMapCompute` dispatch, `PreValidateStateCodeStatusCodeCheckPlugin` same-row SYSTEM `workflow.category` reread plus validation-only exception paths, `GetHostedRpaCapacity` caller-bound backend capacity retrieval plus output shaping, `pm_RefreshProcessMiningLicensingCapacity` fixed `flowcapacityassignment.capacityoverage` maintenance plus telemetry, `msdyn_RetrieveEnvironmentVariableValueForCS` fixed allowlisted environment-variable retrieval plus scalar output, the AiFlows update family with same-row `workflow.category` reread plus root-caller-bound policy dispatch and local `planverified` writeback, the Desktop Flow post-operation DLP queue family with same-workflow caller-bound DFR dispatch plus header-only SYSTEM AAD-id lookup, `msdyn_DownloadMobileAppBuild` with public Custom API admission, current-org build validation, caller-service artifact writes, and ADO build-tag updates, `msdyn_ValidateConnectorForAIPlugins` with private connector-validation GETs plus parent-user SYSTEM header materialization, `msdyn_bulkHarvestCaseIdentification` with private run-selector admission, stronger-context harvest support reads, caller-bound harvest bookkeeping, and fixed jobs dispatch, `msdyn_bulkHarvestBatchCompletion` with private batch-selector admission plus caller-bound historical harvest aggregation, `msdyn_ReportToMonitoringHub` with private raw-app telemetry writes plus current-tenant and initiating-user attribution, `msdyn_GetLicenseAndCapacityDetails` with private raw-user license reads plus output-only Neptune response shaping, `msdyn_CheckFeatureStatus` with private raw-feature OBO-or-S2S feature-status checks plus boolean output shaping, `msdyn_GetTenantCapacityDetail` with private managed-identity-backed tenant-capacity reads plus aggregate output shaping, `msdyn_CheckCopilotAccess` with private GroupIds-driven OBO Graph membership reads plus explicit `InitiatingUserAADObjectId` rebinding, `CreateFlowMachineNetwork` with public credential-shaped `extendedproperties`, `CurrentUserService` credential reread, caller-bound row creation, and caller-context backend provisioning, the modern-flow indexing family with caller-shaped `workflow.clientdata`, optional `SystemUserService` indexing, and `processstage` / `processstageparameter` index-only writes, and the remaining KnowledgeHarvest helper family with public no-privilege CT/EAC and recurring-plan admission plus null-user schedule timestamps and caller-bound job bookkeeping); `Z3449` then adds the `CloneArticlePrivileges` native-role-guard child closure, `Z3460` adds the AdminUserSync F&O-fixture dependency closure, `Z3464` adds the fixed-config caller-bound SolutionProvision importer closure, `Z3468` adds the dead-private SLA KPI SYSTEM workflow-create helper closure, `Z3471` adds the caller-bound SLA custom-time workflow activation closure, and `Z3474` adds the preimage-bound PowerVA `connectionreference` SYSTEM-delete cleanup closure, bringing the current reviewed total to `58`, while `Z3370` remains the historical 27-child synthesis artifact.
- Reopen only with:
  - a genuinely new Microsoft-shipped execution surface
  - recovered receiver source
  - or an admitted live trace that reaches direct role, `systemuser`, executable-admission, or equivalent SA-bearing state
- Use `Z3443` (not in this package) only as the supplemental residual stop line; it does not itself increase the reviewed child count.
- Use `Z3446` (not in this package) only as the supplemental Power Pages role-creation lookalike stop line; it does not itself increase the reviewed child count.
- Use [Z3451](post-z3449-direct-role-systemuser-writer-census-source-closure.md) only as the supplemental exact direct-writer stop line; it does not itself increase the reviewed child count.
- Use `Z3454` (not in this package) only as the supplemental exact executable-writer stop line; it does not itself increase the reviewed child count.
- Use `Z3458` (not in this package) only as the supplemental CustomAPI-alias direct-authority stop line; it does not itself increase the reviewed child count.
- Use `Z3477` (not in this package) only as the supplemental exact-sink residual stop line; it does not itself increase the reviewed child count.
- Use `Z3479` (not in this package) only as the supplemental alternate-principal constructor stop line; it does not itself increase the reviewed child count.
- Use `Z3460` (not in this package) as the AdminUserSync child closure for the default-environment scope.
- Use `Z3464` (not in this package) as the new Knowledge Management importer child closure; it increases the current reviewed child count to `55`.
- Use `Z3468` (not in this package) as the new SLA KPI SYSTEM workflow-create child closure; it increases the current reviewed child count to `56`.
- Use `Z3471` (not in this package) as the new SLA custom-time workflow activation child closure; it increases the current reviewed child count to `57`.
- Use `Z3474` (not in this package) as the new PowerVA lifecycle-delete child closure; it increases the current reviewed child count to `58`.

## Evidence
- `Z3370 results` (not in this package)
- `Z3370 summary` (not in this package)
- `Z3370 synthesis artifact` (not in this package)
- `Z3423 results` (not in this package)
- `Z3423 summary` (not in this package)
- `Z3423 synthesis refresh artifact` (not in this package)
- `Z3357 route-local nonstandard authority scan` (not in this package)
- `Z3362 route-local row-derived selector scan` (not in this package)
- `Z3443 residual direct-sink delta scan` (not in this package)
- `Z3446 Power Pages generated-role helper closure` (not in this package)
- [Z3449 CloneArticlePrivileges native-role-guard closure](../test-runs/z3449-dataverse-clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure/results.md)
- `Z3451 exact direct-writer census closure` (not in this package)
- `Z3454 exact executable-writer census closure` (not in this package)
- `Z3458 CustomAPI alias direct-authority sink census closure` (not in this package)
- `Z3477 exact-sink residual tail census closure` (not in this package)
- `Z3479 alternate-principal constructor census closure` (not in this package)
- `Z3460 AdminUserSync F&O virtual-entity default-scope closure` (not in this package)
- `Z3464 Knowledge SolutionProvision fixed-config caller-bound import closure` (not in this package)
- `Z3468 SLA KPI dead private SYSTEM workflow-create closure` (not in this package)
- `Z3471 SLA custom-time workflow SYSTEM-read caller-bound activation closure` (not in this package)
- `Z3474 PowerVA botcomponent_connectionreference SYSTEM-delete not-direct-SA closure` (not in this package)

## Related
- `dynamic-privileged-dispatcher-source-closure` (not in this package)
- `processmining-generated-customapi-executable-admission-source-closure` (not in this package)
- `powerfx-lowcode-plugin-direct-sa-source-closure` (not in this package)
- `applicationuserrole-caller-bound-bridge-direct-sa-source-closure` (not in this package)
- `knowledgeharvest-agenttrigger-system-read-not-direct-sa-source-closure` (not in this package)
- `desktopflow-dlp-system-read-statecode-not-direct-sa-source-closure` (not in this package)
- `notifyonworkflowupdate-email-system-read-not-direct-sa-source-closure` (not in this package)
- `pm-getdatalakefolder-readshare-not-direct-sa-source-closure` (not in this package)
- `smartdataimport-fixed-async-ingestion-role-not-direct-sa-source-closure` (not in this package)
- `connector-generateentitycatalog-caller-bound-sdkstep-not-direct-sa-source-closure` (not in this package)
- `desktopflow-claims-system-read-not-direct-sa-source-closure` (not in this package)
- `desktopflow-saveaccess-system-read-not-direct-sa-source-closure` (not in this package)
- `refreshprocess-triggermapcompute-caller-bound-not-direct-sa-source-closure` (not in this package)
- `prevalidate-statecode-statuscode-system-category-read-not-direct-sa-source-closure` (not in this package)
- `gethostedrpacapacity-caller-bound-capacity-read-not-direct-sa-source-closure` (not in this package)
- `processmining-capacityoverage-fixed-maintenance-not-direct-sa-source-closure` (not in this package)
- `retrieveenvironmentvariablevalueforcs-allowlisted-output-not-direct-sa-source-closure` (not in this package)
- `aiflows-update-system-category-read-caller-bound-policy-not-direct-sa-source-closure` (not in this package)
- `desktopflow-postop-dlp-queue-caller-bound-not-direct-sa-source-closure` (not in this package)
- `downloadmobileappbuild-public-current-user-artifact-write-not-direct-sa-source-closure` (not in this package)
- `validateconnectorforaiplugins-private-caller-bound-validation-not-direct-sa-source-closure` (not in this package)
- `bulkharvestcaseidentification-private-caller-bound-harvest-state-not-direct-sa-source-closure` (not in this package)
- `bulkharvestbatchcompletion-private-caller-bound-harvest-aggregate-not-direct-sa-source-closure` (not in this package)
- `reporttomonitoringhub-private-telemetry-write-not-direct-sa-source-closure` (not in this package)
- `getlicenseandcapacitydetails-private-license-read-not-direct-sa-source-closure` (not in this package)
- `checkfeaturestatus-private-feature-read-not-direct-sa-source-closure` (not in this package)
- `gettenantcapacitydetail-private-capacity-read-not-direct-sa-source-closure` (not in this package)
- `checkcopilotaccess-initiating-user-bound-not-direct-sa-source-closure` (not in this package)
- `createflowmachinenetwork-credential-reread-not-direct-sa-source-closure` (not in this package)
- `modernflow-systemuser-processstage-index-not-direct-sa-source-closure` (not in this package)
- `knowledgeharvest-recurring-disabled-jobs-not-direct-sa-source-closure` (not in this package)
- `post-z3439-direct-authority-sink-delta-scan-source-closure` (not in this package)
- `powerpages-predicateauth-generated-role-privilege-not-direct-sa-source-closure` (not in this package)
- [clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure](clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure.md)
- [post-z3449-direct-role-systemuser-writer-census-source-closure](post-z3449-direct-role-systemuser-writer-census-source-closure.md)
- `post-z3451-executable-metadata-writer-census-source-closure` (not in this package)
- `customapi-alias-direct-authority-sink-census-source-closure` (not in this package)
- `post-z3474-exact-sink-tail-census-source-closure` (not in this package)
- `post-z3477-createorganizationservice-alternate-principal-census-source-closure` (not in this package)
- `adminusersync-fno-virtual-entity-default-scope-source-closure` (not in this package)
- `knowledge-solutionprovision-fixed-config-caller-bound-import-not-direct-sa-source-closure` (not in this package)
- `sla-kpi-dead-private-system-workflow-create-not-direct-sa-source-closure` (not in this package)
- `sla-customtimeworkflow-system-step-read-caller-bound-activation-not-direct-sa-source-closure` (not in this package)
- `powerva-botcomponent-connectionreference-system-delete-not-direct-sa-source-closure` (not in this package)
