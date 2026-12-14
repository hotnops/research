# Microsoft S2S token families: PFT, PFAT, AT_POP, PFT-OBO, and app_asserted_user_v1

<!-- ai-notice -->
> **Written by an AI agent, not by the researcher.** This write-up was generated from the researcher's notes (recovered code, public documentation, and controlled test results) collected in this package, at the researcher's direction, and reviewed by them. It exists for fun and primarily for agents to ingest; the structured versions are `kg.json` and `research.json`. Check the evidence level on each claim before relying on it.

This package is a reference, not a finding. It documents what is currently
known about the proprietary token shapes Microsoft first-party services pass to
each other through the `Microsoft.IdentityModel.S2S` stack, and how to tell
them apart from a capture. No vulnerability is claimed or disclosed. Where
behavior was measured, it was measured against tenants and applications the
researcher owns, exercising authority those applications already held.

The blog post version is `POST.md`. The knowledge graph is `kg.json`. Public
sources are listed in `reference/sources.md`, and a non-secret capture record
template is in `reference/capture-record-template.md`.

## Evidence model

Every claim below carries one of five levels.

| Level | Meaning |
| --- | --- |
| Confirmed product usage | Public Microsoft documentation names PFT, PFAT, or `AadPfatToken` in a real product flow |
| Recovered implementation | Current decompiled Microsoft assemblies show the exact behavior |
| Recovered contract only | A product exposes an interface or dependency, but the concrete producer or consumer was not recovered |
| Live observation | A controlled test measured the transport or identity transition in an owned tenant |
| Inference | The implementation strongly suggests a behavior; the exact product call path is unproven |

The core implementation facts come from current recovered copies of
`Microsoft.IdentityModel.S2S.Tokens`, `Microsoft.IdentityModel.S2S`,
`Microsoft.Identity.Web`, and Dataverse XRM internal contracts. The S2S
libraries are shared infrastructure. Their presence in a product proves the
capability exists in the stack, not that any given request path uses it.

## Terminology

| Term | Meaning in the recovered code | Level |
| --- | --- | --- |
| PFT | Protected Forwarded Token: a JWT whose header contains `nonce` and whose signature uses the nonce transform | recovered implementation |
| PFAT | `MSAuth1.0` composite header carrying an actor token and a PFT access token | recovered implementation |
| `AadPfatToken` | Power Automate token-type label, described publicly as "PFT + POP" | confirmed product usage |
| `BearerPFAT` | A PFT accepted over ordinary `Bearer` transport | recovered implementation |
| Actor token | App-only bearer token representing the forwarding service or deputy | recovered implementation |
| Access or subject token | The forwarded token being protected and carried through the chain | recovered implementation |
| `assertion`, `sub_assertion` | The PFT and the actor token as posted to the token endpoint for exchange | recovered implementation, public SDK |
| `xms_pftexp` | Optional PFT extended-expiry payload claim | recovered implementation |
| `AT_POP` | `MSAuth1.0` proof-of-possession transport wrapping actor token and PFT in a locally signed JWS | recovered implementation, patent |
| CDT | Composite delegated token family carrying `xms_ds_*` claims; distinct from PFT | recovered implementation |

The recovered code does not expand the acronym PFAT. This package uses it as
the code and docs do.

## What the family is for

Service-to-service forwarding needs two facts at the receiver: who the subject
is, and which service is forwarding on their behalf. A raw bearer token carries
only the first, and forwarding it makes every hop as capable as the first. The
protected-forwarding design carries both principals at once and asks the
receiver for a paired decision:

```text
accept the forwarded subject token
AND accept the forwarding actor token
AND accept the relationship between them
```

```text
upstream caller ──► service owning PFT creation ──┬─► PFT (header nonce transform)
                                                  └─► actor app token
                                                          │
                    ┌─────────────────────────────────────┼──────────────────────────┐
                    ▼                                     ▼                          ▼
          MSAuth1.0 PFAT receiver              Bearer receiver w/ transform    Entra token endpoint
          (direct composite header)            (bearer PFT)                    (assertion + sub_assertion)
                    │                                     │                          │
                    └──────────────► downstream protected action ◄──── fresh downstream bearer
```

Three boundaries follow: who may create a PFT, who may pair it with an actor
and have a receiver accept both, and who may redeem the pair for a new bearer.

## Token object model (recovered implementation)

`TokenType` values in the current S2S assembly:

| Token type | Meaning |
| --- | --- |
| `AccessToken` | Ordinary access token |
| `AccessTokenPFT` | PFT treated as a delegated access token |
| `AppToken` | Ordinary app-only token |
| `AppTokenPFT` | PFT classified as an app token when `DistinguishAppTokenPFT` is enabled |
| `ActorToken` | Actor token carried with an asserted or forwarded token |
| `PftOboExchange` | Outbound policy target for converting a PFT into a fresh bearer |
| `AppAssertedOrPft` | Compatibility type used by older policy plumbing |
| `CdtToken` | Composite delegated token family |

`S2SAuthenticationMode` values:

| Mode | Meaning |
| --- | --- |
| `AccessToken` | Ordinary bearer path |
| `AppToken` | Ordinary app-only path |
| `BearerPFAT` | PFT over `Bearer` |
| `MSAuth_1_0_PFAT` | Direct composite header |
| `PftOboExchange` | Exchange PFT plus actor for a new bearer |
| `MSAuth_1_0_AT_POP` | Proof-of-possession transport |

The classifier is minimal and header-based:

```csharp
public static bool IsProtectedForwardableToken(JsonWebToken token)
{
    string value;
    return token?.TryGetHeaderValue<string>("nonce", out value) ?? false;
}
```

There is no PFT-specific `ver`. A plain `Bearer` token is handled as a PFT if
its header carries `nonce`.

Live observation (`test-runs/z5067-pfat-fresh-agentid-pair-entra-receiver/`):
the Graph access token Entra issued to an owned application carried a header
`nonce` and a payload `xms_pftexp` as issued, and the same token was spendable
directly on Graph over `Bearer`. The scheme alone hid its class.

## The nonce transform (recovered implementation, live observation)

The visible header is not the signed header.

Creation:

1. Generate a random raw nonce.
2. Hash it with a hash chosen from the signing algorithm (SHA-256, SHA-384, SHA-512 mappings exist).
3. Sign a JWT whose header contains `nonce=<hashed nonce>`.
4. Transmit with `nonce=<raw nonce>`; payload and signature unchanged.

Validation: parse the raw nonce, rehash, rebuild the signed header, verify the
original signature over the rebuilt header and original payload.

```text
signed:  { alg, kid, nonce: H(n) } . payload . sig
wire:    { alg, kid, nonce: n    } . payload . sig
```

Confirmed against Microsoft Graph with two tokens Entra issued to one owned
application (`test-runs/z5067-pfat-fresh-agentid-pair-entra-receiver/`): supplying the raw access leg inside a PFAT header returned a
signature error, hashing only its visible nonce made the same header return
`200` on an application-protected read, and an invalid actor returned `401`.

The nonce is not a receiver-issued challenge. It travels with the JWT and
reconstructs identically on every presentation, so a PFT is as replayable
within its lifetime as any bearer unless a product layers proof of possession
on top. `xms_pftexp` can extend that window: the validator checks `exp` first
and consults `xms_pftexp` only after `exp` has elapsed, and only inside PFT- or
CDT-aware `MSAuth1.0` flows.

## PFAT direct transport (recovered implementation, live observation)

```http
Authorization: MSAuth1.0 actortoken="Bearer <app-token>",accesstoken="Bearer <pft>",type="PFAT"
```

Parser requirements: first segment begins `actortoken=`, second begins
`accesstoken=`, type is `PFAT`.

| Component | Role |
| --- | --- |
| `accesstoken` | Forwarded subject token; must classify as a PFT |
| `actortoken` | App-only token for the forwarding service |

Receiver checks visible in the current handler: both tokens validate; the
access token satisfies `IsProtectedForwardableToken`; `app_asserted_*` token
versions are rejected in this path; the actor validates as app-only; actor and
access tenants are correlated; `cnf` is rejected in PFAT header tokens; `xms_ds_*`
claims are rejected outside CDT contexts. A separate `ActorPolicy` may apply to
the actor leg; otherwise actor validation follows the access-token policy.
Receivers additionally apply their own application allow policy.

Wire roles are directional: the access leg is forwarded in its reconstructed
signed-header form; the actor leg is an ordinary app token.

Generic PFAT is not per-request proof of possession. It carries two bearer
tokens and binds neither to method or URL. Request binding is a separate
transport.

## AT_POP (recovered implementation, patent)

US11121873B2 describes the key lifecycle; the current `AT_POP` implementation
matches it closely. It is a three-artifact composition.

```text
forwarder                          Entra                          receiver
generate local RSA PoP key
client assertion carrying pop_jwk ─►
                                ◄── actor app token, cnf = PoP public key
                                ◄── PFT for the subject
sign JWS { at, pft|aat, ts, m, p#S256, q#S256 } with PoP private key
MSAuth1.0 popToken=<jws>,type="AT_POP" ───────────────────────────────►
                                               validate actor under issuer and actor policy,
                                               extract cnf key, verify wrapper signature,
                                               apply configured time/method/path/query guards,
                                               then validate the PFT separately
```

Three signatures, three questions: the PFT issuer signature authenticates the
subject; the actor issuer signature names the registered app that owns the
embedded key; the local signature proves the wrapper's creator held the private
key. The forwarder never signs or mints the subject PFT. The actor token can be
cached and reused within its lifetime.

Inference: Power Automate's `AadPfatToken (PFT + POP)` is strongly consistent
with this composition. No Power Automate wire capture has been preserved, so
the exact header is unobserved.

## Bearer PFT (recovered implementation, live observation)

The current `BearerProtocolHandler` installs the nonce pre-validation transform
and retains ordinary audience validation. That explains Graph's acceptance of
the raw nonce-bearing token above. The assembly also carries an older
`BearerPFAT` authentication mode for forwarding scenarios. Which path a given
receiver exposes is a property of that receiver's profile, not of the library.

## PFT-to-OBO exchange (recovered implementation, public SDK, live observation)

```http
grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
requested_token_use=on_behalf_of
assertion=<pft>
sub_assertion=<actor-token>
client_id=<downstream-client-id>
client_assertion=<service-client-assertion>
```

v2 endpoints take the target as `scope`, v1 as `resource`.
`Microsoft.Identity.Web` 2.10.0 (May 2023) exposes the sender side as
"composite OBO tokens", moving `assertion` and `sub_assertion` into the request
body; the code names PFT as the motivating example.

Live observation (`test-runs/z5068-pfat-agentid-userfic-correlated-pair/`):
driving this branch with an owned receiver application reached Entra's `sub_assertion` handling and returned `AADSTS500304`. PFT OBO
requires the first-party application registration's internal lists of accepted
PFT audiences and accepted preceding apps. An ordinary customer application
cannot reproduce a product's PFT-OBO deployment by configuration alone.

## The older family: app_asserted_user_v1

| Property | `app_asserted_user_v1` | PFT/PFAT |
| --- | --- | --- |
| Outer object | Intentionally unsigned JWT asserting user, tenant, scopes | Issuer-signed PFT carrying the subject |
| App proof | Signed app-only token embedded as `actortoken` inside the outer JWT | Separate actor token beside the PFT |
| Exchanged at Entra | No | Yes, via `assertion` + `sub_assertion` |
| Refresh token | None | Not applicable; PFT-OBO yields a fresh bearer |
| In current S2S code | Separate token types and modes; rejected by the PFAT handler | Native |

Members recognized by the current `Microsoft.IdentityModel.S2S` parser
(`TokenVersions` constants and the `ver`-claim switch in `S2SUtils`):

| `ver` value | Asserted principal | Asserting party | Mode selection | Evidence level |
| --- | --- | --- | --- | --- |
| `app_asserted_user_v1` | user | application | direct | advertised in Exchange Online `WWW-Authenticate` `token_types`; implemented in Dynamics on-prem, Exchange Server, SharePoint Server |
| `service_asserted_app_v1` | application | service | direct | advertised alongside the above; named as a live SharePoint validation path in Microsoft's 2025 Zero Day Quest rules |
| `app_asserted_user_msservice_v1` | user | Microsoft-internal service | `isconsumer` claim splits into `MsServiceV1Business` / `MsServiceV1Consumer`; missing or non-boolean value fails with `S2S12061` | recovered code; Exchange Server SE OAuth config enables it for three first-party actors homed in the Microsoft Services tenant |
| `service_asserted_app_msservice_v1` | application | Microsoft-internal service | same `isconsumer` split | recovered code only |
| `sti_app_asserted_user_v1` | user | STI variant | direct | recovered code only; never observed on the wire |
| `sti_service_asserted_app_v1` | application | STI variant | direct | recovered code only; never observed on the wire |

`IsAssertedTokenType` covers the first four; the two `sti_*` values are parsed
to distinct `TokenType` members but are not in that predicate, so they follow
a different policy branch. The `msservice` profiles are not public OAuth
grants: nothing is exchanged at the Entra token endpoint, there is no refresh
token, and trust rests entirely on the embedded actor token and the
receiver's actor allowlist.

Relying-party observations (unauthenticated challenge capture, 2026-08-18):
Exchange Online EWS, ActiveSync, MAPI/HTTP and Outlook REST v2 advertise
`token_types="app_asserted_user_v1 service_asserted_app_v1"` with the legacy
ACS issuer and a wildcard realm. Microsoft Graph `/v1.0/me` returns
`AppAssertedTokensAreNotSupportedByPolicy`; Dataverse global discovery returns
`GDS: AppAssertedTokensAreNotSupportedByPolicy`; a Dataverse organization Web
API returns only a generic Bearer challenge. An advertised issuer family is a
capability statement, not proof that an arbitrary actor from that issuer
would pass the receiver's actor and scope policy.

Lineage (public, historical binaries): Dynamics 365 9.0 on-premises
`Microsoft.Crm.Authentication.S2S.dll` from the April 2019 security update
implements `app_asserted_user_v1` with certificate-backed inner token
acquisition and an unsigned outer ActAs token carrying `tid`, `appid`, and
`actortoken`. Exchange Server Subscription Edition's OAuth configuration
enables the `app_asserted_user_msservice_v1` variant for a short list of
first-party actor applications homed in the Microsoft Services tenant.
SharePoint Server recognizes the profile. The researcher's public-source review
recovered no live inner token, and the current corpus does not support Graph,
ARM, Dataverse, or any arbitrary public API as a relying party for it.

## Possession semantics by token type

What a holder of each object can do, stated as the protocol permits and
with the evidence level of each claim.

| Object held | Holder can | Holder cannot | Level |
| --- | --- | --- | --- |
| Plain bearer access token | Act as the subject to the audience until `exp` | Prove who is presenting it | public protocol |
| PFT alone | Read claims | Pass standard JWT signature validation; be accepted by a receiver that requires an actor leg; exchange at Entra without an actor credential | recovered code + z5067 |
| Actor token alone | Act as the application to the receiver's audience | Act as any user; complete PFT-to-OBO without the app's own client credential | recovered code + public OBO docs |
| PFAT pair (bare `MSAuth1.0`) | Present the subject's delegated identity via the actor at receivers that trust the actor and accept bare PFAT; replay within lifetime | Bind the presentation to a method, URL, or body | recovered code + z5068 |
| PFT under AT_POP | Replay the one captured request within its freshness window | Mint new requests without the forwarder's private key | recovered code + patent US11121873B2; no wire capture |
| PFT-to-OBO output bearer | Act as the subject to the downstream audience, with actor identity recorded in `appid`/`azp` | Inherit any upstream binding | public OBO docs |
| `app_asserted_user_v1` outer JWT | Nothing on its own; the object is unsigned | Convey authority without the embedded `actortoken` | historical binaries |
| Inner `actortoken` for an asserted-token receiver | Author fresh outer tokens asserting any user, tenant, and scope the receiver tolerates for that actor | Exceed the receiver's actor allowlist and scope ceiling | historical binaries + Exchange challenge corpus |
| `*_msservice_v1` inner actor token | As above, but across customer tenants, for receivers that enable the profile | Be accepted by Graph or Dataverse global discovery, which refuse asserted tokens by policy | recovered code + challenge corpus; no live token recovered |

## Confirmed product surfaces

| Surface | Public statement | Level |
| --- | --- | --- |
| Power Automate actionable messages | Power Automate scenarios set token type `AadPfatToken (PFT + POP)`; authenticated actionable-message triggers allow only `AadPfatToken` | confirmed product usage |
| Actionable Messages provider portal | Client bundle maps `AAD-PFAT` to `AadPfatToken`, forces it for Power Automate registrations, exposes it to selected general providers behind a flag | live observation of public client code |
| Agent 365 direct OpenTelemetry | Delegated route accepts `Bearer` and `MSAuth1.0 PFAT`; upstream tokens may be either before OBO exchange | confirmed product usage |
| Microsoft 365 cross-cloud collaboration | Availability Address Space uses PFT with `OrgWideFBToken`, `TargetTenantId`, and a Microsoft-hosted `TargetServiceEpr`; Organization Relationship uses DAuth | confirmed product usage |

Library level:

| Component | Evidence |
| --- | --- |
| `Microsoft.IdentityModel.S2S.Tokens` | PFT creation, transform, validation, token exchange |
| `Microsoft.IdentityModel.S2S` | PFAT parsing and validation, bearer handling, outbound policy |
| `Microsoft.Identity.Web` | Public composite OBO sender support since 2.10.0 |
| Dataverse XRM contracts | `ICdsProtectedForwardedTokenProvider.GetPFTokenAsync(context, tenantId, resourceAndScope)`, `TransformProtectedForwardedToken(accessToken)`, `ExchangePftTokenForOboToken(...)` (recovered contract only) |

Public SDK and receiver split: Microsoft.Identity.Web lets an admitted
application participate as a sender. No generic public receiver stack exists.
Entra Agent ID docs import `Microsoft.IdentityModel.S2S.Extensions.AspNetCore`
without publishing the package; the public auth sidecar nupkg is an HTTP
adapter without MISE or S2S receiver binaries; the public App Service
middleware maps only `Bearer`; public Exchange management packages contain no
PFT receiver code, which Exchange Online supplies server-side.

## Feature switches (recovered implementation)

| Switch | Default | Effect |
| --- | --- | --- |
| `Switch.Microsoft.IdentityModel.S2S.DistinguishAppTokenPFT` | false | Separates `AppTokenPFT` from `AccessTokenPFT` |
| `Switch.Microsoft.IdentityModel.S2S.RejectCnfClaimInPFATHeader` | false | Rejects `cnf` in PFAT header tokens |
| `Switch.Microsoft.IdentityModel.S2S.SupportCdtTokens` | false | Enables CDT handling |
| `Switch.Microsoft.IdentityModel.S2S.CollectMachineInfo` | true | Telemetry only |

The type system exposes more behavior than any one deployment enables.

## Chronology

| Date | Evidence | Level |
| --- | --- | --- |
| 2019-04-23 | Dynamics 365 9.0 on-prem S2S DLL 9.0.37.970 (KB4498363) ships `app_asserted_user_v1` and `actortoken` | historical binary |
| 2020-08-13 | US20200259652A1 published, later US11121873B2; priority 2019-02-08 | patent |
| 2021-08-12 | US20210250361A1 published, later US11658983B2: `PFTAccessProtocols` receiver policy | patent |
| 2023-05-02 | Microsoft.Identity.Web commit `6ef91da`, "Process composite OBO tokens", names PFT | public SDK |
| 2023-05 | Microsoft.Identity.Web 2.10.0 release notes | public SDK |
| 2026-03-12 | Power Automate actionable-message docs name `AadPfatToken (PFT + POP)` | confirmed product usage |
| 2026-04-13 | Microsoft 365 cross-cloud docs name PFT for Availability Address Space | confirmed product usage |
| 2026-07-07 | Agent 365 observability docs: delegated routes accept `MSAuth1.0 PFAT` | confirmed product usage |
| 2026-07-30 | Actionable Messages portal bundle shows forced Power Automate PFAT and gated general-provider branch | live observation |

The protocol predates every row. The safe claim is public SDK support by May
2023 and public product documentation by 2026.

## Classifying a capture

PFT is a header-and-transport property. Payload claims cannot distinguish an
ordinary bearer from a bearer-transported PFT.

```text
Authorization value
├── MSAuth1.0 type=PFAT   → parse actor + access pair
│       access header has nonce?   no  → malformed PFAT
│                                  yes → PFAT candidate → nonce reconstruction + signature → receiver policy
├── MSAuth1.0 type=AT_POP → PoP-signed JWS → extract at + pft → verify cnf key and request claims → policy
└── Bearer
    ├── header has nonce            → bearer PFT candidate → reconstruction + signature → policy
    ├── payload ver=*asserted*_v1  → legacy asserted family (see table above)
    └── otherwise                   → ordinary or other bearer
```

Record, without retaining the bearer: outer scheme and `MSAuth1.0` type;
wire-header `alg`, `kid`/`x5t`, `typ`, `nonce`; payload `ver`, `iss`, `tid`,
`aud`, `appid`/`azp`, `idtyp`, `scp`/`roles`, `cnf`, `xms_ds_*`, `xms_pftexp`;
which signature path validated; and actor and subject identities after
receiver policy. A template is in `reference/capture-record-template.md`.

The gap this closes is real: a set of Power Platform managed identity runs in
the researcher's notes proved app-token authority but preserved only payload
claims, so their token family remains unclassified.

## Layered trust model

| Layer | Question | Enforcement points | Failure mode |
| --- | --- | --- | --- |
| 1 Creation | Who can make a token a PFT? | Signing credentials, `TokenCreator.CreateProtectedForwardedToken`, product providers, runtime provenance | A PFT exists for a subject that should not have been forwardable |
| 2 Actor binding | Who can pair a PFT with an actor? | App-only validation, application allowlists, tenant correlation | A valid PFT is accepted under the wrong actor or tenant |
| 3 Receiver policy | Which services accept the pair? | Inbound mode, audience, application id, scope and role checks, extended expiry | A pair is treated as a stronger token than intended |
| 4 Exchange | Can the pair become a new bearer? | Entra `sub_assertion` acceptance, exchange client credentials, target scope, per-app accepted lists | The pair converts into a bearer for an unintended resource |
| 5 Authorization | What may the validated principals do here? | Route and object authorization, subject re-resolution, telemetry attribution | Cryptographic and transport validation is mistaken for authorization |

Layer 5 is not theoretical: a receiver can admit a token's audience and still
deny the specific route to the presenting application. A valid carrier reaching
a strong deputy is not a protected effect.

## Dataverse: what is and is not confirmed

Confirmed (recovered contract only): Dataverse exposes first-class internal
abstractions for obtaining a PFT, transforming a token into PFT form, and
exchanging PFT plus actor for a downstream bearer.

Live observations that narrow the picture without producing a PFT capture:

- A customer plug-in sandbox can load the internal contracts assembly, but the
  PFT provider, its factory, and `IOrganizationContext` are not resolvable from
  the sandbox service provider
  (`test-runs/z4782-dataverse-internal-pft-provider-service-foreign-userread/`).
  This closes the direct customer lookup, not the existence of service-scoped
  callers.
- Modern Power Platform managed identity exchanges produced app-token authority
  whose payload was retained but whose JWT header was not, leaving the family
  unclassified.
- The ActionCard deputy's behavior, read against current source and Outlook
  challenge responses, fits the retained `app_asserted_user_v1` path rather
  than PFAT.

Not confirmed: the cloud implementation behind
`ICdsProtectedForwardedTokenProvider`; which Dataverse endpoints invoke it;
which request fields influence its subject, audience, or tenant; whether modern
PPMI paths use PFT at all; whether the live ActionCard path has migrated.

The correct current statement is:

```text
Dataverse exposes PFT/PFAT contracts and ships the shared implementation,
but the specific live Dataverse producer and its inputs remain unresolved.
```

## Defensive notes

For anyone operating a receiver in this family, the recovered policy surface
suggests the obvious checklist: validate actor tenant and actor application
together; keep actor allowlists non-empty; keep audience validation on; derive
asserted identity and scopes from a validated source token rather than an
asserted outer object; bind subject to tenant; make a separate route and
object authorization decision after token validation; and keep authorization
material out of errors, diagnostics, HAR files, and exports.

## Package contents

| Path | What it is |
| --- | --- |
| `research.json` | The contract: title, summary, products, status |
| `kg.json` | Knowledge graph, same vocabulary as the blog |
| `POST.md` | The blog post version |
| `README.md` | This document |
| `reference/sources.md` | Public primary sources |
| `reference/capture-record-template.md` | Non-secret token classification record |
| `test-runs/z5067-pfat-fresh-agentid-pair-entra-receiver/` | PFAT pair accepted by Graph; wire nonce and `xms_pftexp` observed; invalid-actor control. Verdict `pfat-pair-obtained` |
| `test-runs/z5068-pfat-agentid-userfic-correlated-pair/` | PFT-to-OBO branch reached; Entra `AADSTS500304`. Verdict `observed-unexplored`; cleanup not verified at run end |
| `test-runs/z4782-dataverse-internal-pft-provider-service-foreign-userread/` | Sandbox plug-in loads the PFT contracts; provider and factory unresolvable. Verdict `tested-negative`, cleanup verified |
| `RELEASE.md` | Scope decisions for this package (not exported publicly) |
| `manifest.json` | sha256 per file |
