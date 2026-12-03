# Research narrative: dataverse-clonearticle-environment-maker-to-system-administrator

<!-- ai-notice -->
> **Written by an AI agent, not by the researcher.** This write-up was generated from the evidence in this package (the test runs, notes, and knowledge graph) at the researcher's direction, and reviewed by them. It exists for fun and primarily for agents to ingest; the structured versions are `kg.json` and `research.json`. Treat the vendor's position as stated, and check the evidence before relying on any claim.

How this finding was reached: the question that started the hunt, what was tried, what failed and why, what each repair changed, and what closed afterward. Every claim below points at a file in this package. Run identifiers (`Z3189`, `Z3796`, and so on) are the workspace's sequential test numbers; the exported run directories are named by them. Dates are UTC and come from each run's `summary.json`.

## The question we were asking

The hunt was a Dataverse privilege-escalation campaign with one deliberate constraint.

Earlier work in the same environment had already proven a path from the stock **Service Writer** role to System Administrator: a Service Writer can re-point an existing application user row at a different Entra application and inherit the roles attached to that row (referred to in the exported articles as the "Service Writer -> SA lemma" or "theorem"). Service Writer is not a default role for ordinary users, so that result did not answer the question that mattered most: **can a baseline Dataverse user, holding only stock default-environment roles, reach System Administrator through Microsoft-shipped code, without first acquiring Service Writer?**

That constraint is what the phrase "no-lemma direct-SA" means wherever it appears in the exported closure articles and graph nodes. "Baseline" in those files means the test user's starting role set: `Basic User`, `Approvals User`, and `Environment Maker` (the roles an ordinary default-environment user receives). "Carrier" means any object that can hold authority on the attacker's behalf, in this case a security role. "Canary" means a disposable, unassigned object used to observe an effect without granting anyone authority.

The method was a source-first sweep. Microsoft-managed plug-in assemblies were decompiled and scanned for handlers that (a) accept caller-controlled input, (b) switch to a stronger execution context (the platform's `SystemUserOrganizationService`), and (c) write to an authority-bearing sink (role privileges, role assignments, `systemuser` rows, plug-in or Custom API registrations). Each candidate got a short source-only review or a bounded live canary and was then closed as a `tested-negative` child under a running synthesis (`wiki/no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md`). By July 16 that synthesis held 58 such closures and read, in its own words, "the currently reviewed retained-source surface set does not prove a direct baseline-user-to-SA path."

`CloneArticlePrivileges` was one of those 58.

## Timeline

| When (UTC) | Run | What it asked | Result | What it changed |
| --- | --- | --- | --- | --- |
| 2026-06 (historical) | `Z2367` | Can a lower role set `impersonatinguserid` on a plug-in step to run plug-ins as someone else? | Negative. Only System Administrator and System Customizer hold `prvSetImpersonatingUserIdOnSdkMessageProcessingStep`; Environment Maker can create steps but not choose a run-as user. | Established that ordinary step creation is maker-level while impersonation is admin-level. The eventual exploit needs no impersonation, which is why this guard did not stop it. |
| 2026-07-14 | `Z3189` | Does the decompiled `CloneArticlePrivileges` handler have a live route and a serializable payload? | Blocked: handler found (one managed step on `ReplacePrivileges`), but the preflight did not resolve an active route plus a usable `RoleId`/`Privileges` contract together. | Parked as "not an immediate live candidate." |
| 2026-07-15 | `Z3212`, `Z3213` | Can a pre-validation (stage-10) SYSTEM step turn other managed handlers into a privilege escalation? | Neither run reached a result (environment did not have the needed fixtures; one run did not complete). Not included in this package. | No effect either way, but the stage-10-plus-SYSTEM-handler pattern was now in the toolkit. |
| 2026-07-15 | `Z3278` | Is `ReplacePrivilegesRole` exposed in the Web API with a serializable `Collection(mscrm.RolePrivilege)`? | Positive: contract recovered. | Unblocked `Z3189`; "CloneArticlePrivileges now merits one disposable custom-role authorization canary." |
| 2026-07-15 | `Z3279` | Can the baseline user call `ReplacePrivilegesRole` on a disposable role and have the managed post-step mirror the attachment privilege? | Negative. Owner control: `204`, attachment privilege mirrored. Baseline user: `403` missing `prvWriteRole`, role unchanged. | The handler is real and SYSTEM-backed, but the baseline user never reaches it because the native guard runs first. |
| 2026-07-16 | `Z3327` | Does the fixed `Process Mining User` role that Process Mining's share handler assigns already contain anything administrator-like? | Negative. 139 privileges, no role-write or role-assign privileges, zero holders. | Closed the "product assigns a dangerous role" shortcut. Recorded, without yet exploiting it, that the role has zero holders and is assigned by a SYSTEM handler. |
| 2026-07-16 | `Z3449` | Source-only: is there any route into `CloneArticlePrivileges` that avoids `prvWriteRole`? | Negative. "The only recovered route is the native `ReplacePrivilegesRole` action... rejected by `RoleService` for missing `prvWriteRole` before any foreign-role delta commits." | CloneArticle added to the synthesis as child closure #53. Reopen condition recorded: "a distinct baseline-reachable route that bypasses the native `prvWriteRole` guard." |
| 2026-07-16 | `Z3451` | Census of every remaining direct role/`systemuser` writer in the decompiled corpus. | Negative: ten files, all map to already-closed families including CloneArticle. | Nothing new to look at. The sweep was, by its own criteria, exhausted. |
| 2026-07-20 10:34 | `Z3794` | Read-only preflight: does the baseline user hold any role whose holder set is isolated from other principals? | Zero isolated carriers among the user's own roles. | A canary would have to use a disposable role, and any real chain would need a role nobody else holds. |
| 2026-07-20 10:39 | `Z3795` | Register `CloneArticlePrivileges` at **stage 10** on `ReplacePrivileges`; does its SYSTEM write commit before the caller's `403`? | Blocked by the harness before the step was created (see Repairs). | Rewritten as `Z3796`. |
| 2026-07-20 10:56 | `Z3796` | Same question, repaired harness. | **Positive.** Control `403`, role unchanged. Candidate `403`, but admin readback shows the submitted `prvReadKnowledgeArticle` plus the handler-added `prvReadmsdyn_kbattachment` committed. | Root primitive confirmed: SYSTEM role-privilege write from Environment Maker. Promoted to positive finding and root exploit. |
| 2026-07-20 11:41 | `Z3799` | Full chain with a minimal payload: add `prvAssignRole`, `prvWriteUser`, `prvReadKnowledgeArticle` to Process Mining User, share a task to self, self-assign System Administrator. | Partial. SYSTEM write committed, Process Mining share assigned the role, but the final self-assign returned `403`: "requires the calling user to have all the privilege(s) of a role being assigned... doesn't have 3433 privilege(s)." | Identified the last guard: role assignment requires the caller to hold a superset of the target role. |
| 2026-07-20 12:03 | `Z3802` | Same chain with the complete System Administrator privilege set cloned into Process Mining User. | **Positive.** Final roles: Environment Maker, Process Mining User, System Administrator. Cleanup restored the role to 139 privileges and zero holders. | End-to-end exploit confirmed. |
| 2026-07-20 14:13 | `Z3803` | Replay with Environment Maker as the only starting role; comparison account without Environment Maker. | Blocked: carrier role unexpectedly had one holder, and the `$top=5000` read truncated the 6,020-row administrator set. | Rewritten as `Z3804`. |
| 2026-07-20 14:17 | `Z3804` | Same, with paged reads and holder check. | **Positive.** Environment Maker-only chain reached System Administrator. The account without Environment Maker failed to create the task (`prvCreatemsdyn_pminferredtask`) and the step (`prvReadSolution`). | Tested stock-role minimum is Environment Maker. |
| 2026-07-20 15:37 | `Z3805` | Does the standalone reproducer script reproduce the chain and emit a still-valid token? | Positive (prior pass); this run performed cleanup repair only. | Reproducer validated. |
| 2026-07-21 | `Z3938`, `Z3939` | Which environments in the tenant have the ingredients (Process Mining User role, CloneArticle handler, Process Mining solution, `ReplacePrivileges` message)? | `Z3938` blocked (catalog `403` under app-only); `Z3939` with a delegated token: one of two environments is a full static candidate. | Susceptibility is per-environment and depends on which managed solutions are installed. |

## Dead ends and why they were dead

**Plug-in impersonation (`Z2367`).** The obvious way to make a plug-in run as someone else is the step's `impersonatinguserid` field. It is writable and not field-secured, but it is guarded by a dedicated privilege that only administrators hold. This was a real negative. It also mattered later in a way that was not obvious at the time: the winning chain never needed impersonation, because the handler itself chooses SYSTEM. The guard protects the wrong thing.

**`CloneArticlePrivileges` as a post-step (`Z3279`, `Z3449`).** The handler ships registered at stage 40 (post-operation) on `ReplacePrivileges`. In that position it runs only after Dataverse has authorized the caller, and the caller is denied for missing `prvWriteRole`. `Z3279` proved this live with a before/after readback; `Z3449` reviewed the decompiled source for any other caller into the handler and found none. The conclusion "not baseline-reachable" was correct for the route that existed. The unexamined assumption was that the attacker had to use the route that existed. An Environment Maker can create a new `sdkmessageprocessingstep` row and pick the stage, so the handler's position in the pipeline was attacker-controlled all along.

**Process Mining User as a dangerous role (`Z3327`).** The role the Process Mining share handler assigns under SYSTEM authority is benign: 139 Process Mining privileges and nothing administrative. As a shortcut ("the product hands out admin") it was dead. As a *delivery mechanism* for a role whose contents the attacker could first change, it was exactly what the chain needed. The closure said so in its last line: "it does not refute a separate later authority transition from another execution surface."

**Other pre-validation SYSTEM targets (`Z3212`, `Z3213`, `Z3218`).** These tried the same stage-10 idea against other managed handlers a day before `Z3279`. None reached a result in that environment and none produced a protected effect; they are not included in this package. They are the earliest record of the "register a shipped SYSTEM handler at pre-validation" pattern in this lineage.

## The reopen

The workspace does not preserve a note saying who proposed the stage-10 registration on July 20 or what prompted it. What it does preserve is that the idea satisfies `Z3449`'s own reopen condition verbatim: "a distinct baseline-reachable route that bypasses the native `prvWriteRole` guard." The `Z3795` test card states the hypothesis exactly:

> Basic B can register CloneArticlePrivileges at stage 10 on the native ReplacePrivileges message; its nested SYSTEM ReplacePrivilegesRole call may commit on a disposable role before the outer caller is denied for missing prvWriteRole.

and its security invariant names the gap being probed:

> A caller without prvWriteRole must not obtain an earlier plug-in execution path that turns the same caller-supplied role and privilege collection into a SYSTEM role-privilege write.

The ingredients were all already in the graph on July 16: `Z2367` (Environment Maker can create steps), `Z3278` (the payload is serializable), `Z3279` (the handler commits as SYSTEM when it runs), `Z3327` (a zero-holder role exists that a SYSTEM handler will assign on request). What was missing was the observation that Dataverse's documented pipeline order (stage 10 runs before the platform's security checks) applies to a step the attacker registers, not only to steps Microsoft registered.

## Repairs between first attempt and success

**`Z3795` -> `Z3796` (harness).** `Z3795` created the disposable role and then stopped; its API log shows no step creation and no `ReplacePrivilegesRole` call, and its summary records `postmortem_hypothesis: "implementation required before execution"`. The cause is visible in the diff between the two run scripts (not included in this release; the summaries record the request shapes): `Z3795` read the role's privileges through `$expand=roleprivileges_association`, which returns names and ids but not depth, so it could not build the `RolePrivilege` rows (`BusinessUnitId`, `Depth`, `PrivilegeId`, `PrivilegeName`) that `ReplacePrivilegesRole` requires. `Z3796` added a second read of `roleprivilegescollection` to recover `privilegedepthmask`, mapped masks to `Basic`/`Local`/`Deep`/`Global`, and resolved created-row ids by name. With a valid payload, the candidate request returned `403` and the admin readback showed eleven committed privileges against a nine-privilege baseline ([run Z3796 results](test-runs/z3796-dataverse-basic-clonearticle-replaceprivileges-prevalidation-system-canary-repair/results.md)).

**`Z3799` -> `Z3802` (product guard).** `Z3799` wrote only three privileges into Process Mining User (139 -> 142 submitted, 143 committed with the handler's attachment pairing). The share handler assigned the role, so the attacker now held `prvAssignRole`. The self-assignment of System Administrator still failed:

> Assigning or Removing a role of User/Team requires the calling user to have all the privilege(s) of a role being assigned/removed... attempted action='PreAssignUserRoleChecks' doesn't have 3433 privilege(s).

Dataverse enforces that a caller may only assign roles whose privileges are a subset of the caller's own. `Z3799`'s summary draws the inference that led to the fix: "A carrier containing the complete System Administrator privilege set should satisfy the final native role-assignment check." `Z3802` therefore read the full System Administrator privilege set from the same business unit (6,020 rows), omitted one Knowledge Article attachment privilege so the handler's own addition stays visible as a marker, and wrote that as the payload. The self-assignment returned `204`.

**`Z3803` -> `Z3804` (safety limits and pagination).** `Z3803` was the starting-role minimization. Its artifact shows `productCarrier.holders.zeroHolders: false` with one direct holder, which the run treats as a stop condition (the chain must never modify a role held by anyone but the test user), and its role reads used `$top=5000`, which silently truncates the 6,020-row administrator set. `Z3804` added paged reads that follow `@odata.nextLink` within the admitted origin, normalized the Knowledge Article/attachment privilege pairs so the handler's rewrite would not drop rows, and re-ran both legs: Environment Maker-only succeeded, and the account without Environment Maker was stopped before the chain at task creation (`prvCreatemsdyn_pminferredtask`) and step creation (`prvReadSolution`).

## Controls that made the result believable

- **Direct denial without mutation.** In `Z3796`, `Z3799`, `Z3802`, and `Z3804`, the attacker's `ReplacePrivilegesRole` call was made *before* the stage-10 step existed, returned `403`, and an independent administrator session read the role back unchanged. This rules out the possibility that the baseline user could already write roles.
- **Direct assignment denied without membership.** The attacker's attempt to associate Process Mining User to itself returned `403` for `prvAssignRole` and the role stayed at zero holders. This rules out a pre-existing assignment path.
- **Independent verifier.** Every state claim (role privileges, holders, the attacker's role list) was read by a separate administrator principal, never inferred from the attacker's own responses.
- **Handler fingerprint.** The committed role contains `prvReadmsdyn_kbattachment`, which the attacker never submitted and which the decompiled handler is known to add. This ties the write to `CloneArticlePrivileges` specifically.
- **Comparison account (`Z3804`).** Removing Environment Maker stopped the chain at its first two steps, with the specific missing privileges named in the errors.
- **Zero-holder precondition.** Process Mining User was verified to have no user or team holders before mutation in every run, so no other principal ever received the modified role.
- **Cleanup readback.** After each run the step and task were deleted, the membership removed, and the role restored to its managed baseline (139 privileges), verified by the administrator session. The `Z3802` cleanup needed a second pass (`carrier-cleanup-recovery.json`, then `carrier-active-layer-cleanup.json`) because the first restore left an unmanaged customization layer with 2,051 effective privileges; removing the active layer brought the role back to 139.

## Follow-ups after the result

- `Z3805` validated the standalone reproducer (not included in this release) end to end and confirmed the original bearer token remains valid after escalation, because Dataverse evaluates roles server-side per request.
- `Z3938` and `Z3939` inventoried the tenant's environments for the four ingredients. Only the default environment, which has the Knowledge Article Features plug-in and the Process Mining solution installed, was a full static candidate; a Teams environment lacked the role and the handler. Neither run registered a step or changed state.
- The MSRC submission was generated the same day as `Z3802`; Microsoft assessed it as Moderate severity and closed the case without a fix.

## Map to exported files

Knowledge graph (`knowledge-graph/`):

- `exploit.dataverse-basic-clonearticle-prevalidation-system-role-write.json`: root primitive node, status `reported`, with the boundary object naming actor, guard, and unauthorized end state.
- `exploit.dataverse-basic-clonearticle-processmining-system-administrator-escalation.json`: end-to-end node, `derived_from` the root primitive.
- `report.msrc-z3802-...json`: the report node.
- `dataverse.authorization.clonearticleprivileges.prvwriterole-gated-not-direct-sa-source-closure.json`: the July 16 closure that marked this handler dead, with its reopen condition in `notes`.
- `dataverse.authorization.no-lemma-direct-sa-reviewed-surface-refutation-synthesis.json`: the 58-closure synthesis the hunt was operating under.
- `artifact.z3327-dataverse-processmining-fixed-role-direct-sa-closure.json`: the Process Mining User closure.
- `test.z2367-dataverse-sdkmessageprocessingstep-impersonation-surface-inventory.json`: the impersonation-guard negative.
- `graph.md`: all of the above with edges.

Wiki articles (`wiki/`):

- `clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure.md`: the premature closure, including "Why This Branch Was Worth Testing" and the reopen condition.
- `no-lemma-direct-sa-reviewed-surface-refutation-synthesis.md`: the framing conjecture and the full list of closed siblings (long; skim the Key Takeaways and Refutation Statement).
- `post-z3449-direct-role-systemuser-writer-census-source-closure.md`: the census that declared the sweep exhausted.
- `sdkmessageprocessingstep-impersonation-guard-results.md`: why step creation is maker-level but impersonation is not.

Test runs (`test-runs/`), each with `results.md`, `summary.json`, `test-card.json` where one exists, and `artifacts/`. The run scripts are not included in this release:

- [`Z3189`](test-runs/z3189-dataverse-clonearticleprivileges-system-role-replace-route-preflight/): handler and route preflight (`results.md` route metadata).
- `Z3212`, `Z3213`: earlier stage-10 attempts against other managed handlers; no result, not included.
- [`Z3278`](test-runs/z3278-dataverse-replaceprivileges-webapi-contract-gate/): Web API contract recovery.
- [`Z3279`](test-runs/z3279-dataverse-clonearticleprivileges-lower-route-canary/): the post-step canary; owner `204` versus baseline `403`.
- [`Z3327`](test-runs/z3327-dataverse-processmining-fixed-role-direct-sa-closure/): Process Mining User baseline and zero-holder census.
- [`Z3449`](test-runs/z3449-dataverse-clonearticleprivileges-prvwriterole-gated-not-direct-sa-source-closure/): source-only closure artifact.
- [`Z3794`](test-runs/z3794-dataverse-basic-clonearticle-system-role-privilege-preflight/): isolated-carrier preflight.
- [`Z3795`](test-runs/z3795-dataverse-basic-clonearticle-replaceprivileges-prevalidation-system-canary/): blocked harness attempt, repaired in Z3796.
- [`Z3796`](test-runs/z3796-dataverse-basic-clonearticle-replaceprivileges-prevalidation-system-canary-repair/): root primitive; see `artifacts/clonearticle-prevalidation-system-canary.json`.
- [`Z3799`](test-runs/z3799-dataverse-basic-processmining-fixed-role-isolated-sa-chain/): minimal-payload chain; see `partialState.systemAdministrator.assignmentError` in `artifacts/processmining-fixed-role-isolated-sa-chain.json`.
- [`Z3802`](test-runs/z3802-dataverse-basic-processmining-uncapped-admin-superset-carrier-sa-chain/): end-to-end; see `artifacts/processmining-uncapped-admin-superset-chain.json` and the two cleanup artifacts.
- [`Z3803`](test-runs/z3803-dataverse-clonearticle-processmining-environmentmaker-only-minimization/): blocked minimization (holder and pagination).
- [`Z3804`](test-runs/z3804-dataverse-clonearticle-processmining-environmentmaker-only-uncapped-minimization/): minimization and comparison account; see `artifacts/environmentmaker-only-uncapped-minimization.json`.
- [`Z3805`](test-runs/z3805-dataverse-clonearticle-processmining-sa-tool-validation/): reproducer validation.
- [`Z3938`](test-runs/z3938-dataverse-cross-environment-clonearticle-bootstrap-susceptibility-inventory/): cross-environment susceptibility inventory.
- [`Z3939`](test-runs/z3939-dataverse-cross-environment-clonearticle-bootstrap-delegated-inventory/): cross-environment susceptibility inventory (delegated).
