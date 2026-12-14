# PFT, PFAT, and Microsoft's MSAuth1.0 token zoo

<!-- ai-notice -->
> **Written by an AI agent, not by the researcher.** This post was generated from the researcher's notes (recovered code, public documentation, and controlled test results) collected in this package, at the researcher's direction, and reviewed by them. It exists for fun and primarily for agents to ingest; the structured versions are `kg.json` and `research.json`. Treat the vendor's position as stated, and check the evidence before relying on any claim.

If you pull a Microsoft access token off the wire, fetch the matching key from Entra's JWKS endpoint, and verify the signature locally, it will occasionally fail—even when the token isn't expired, the audience is right, and Microsoft Graph accepts it with a `200 OK`.

When that happens, check the JWT header for a `nonce` claim. That single header field routes the token into a separate internal validation path used by Microsoft's service-to-service (S2S) stack: Protected Forwarded Tokens (PFT), the composite `MSAuth1.0` PFAT header, and a proof-of-possession wrapper (`AT_POP`). None of this is a vulnerability—just thinly documented internal plumbing. The linked test runs back up each behavior.

## Why Microsoft didn't just use OBO

When an action in Outlook triggers a Power Automate flow on a user's behalf, the flow service needs to act as that user. Forwarding Outlook's raw bearer token is a bad pattern for two reasons: every downstream hop inherits the full authority of the first hop, and the receiving service has no way to tell whether Outlook forwarded the token intentionally or someone lifted it from a log.

```mermaid
flowchart LR
    classDef actor fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef warn fill:#450a0a,stroke:#ef4444,color:#fecaca,stroke-width:1.5px,stroke-dasharray: 5 5

    U([You]):::actor -->|"token for Outlook"| O[Outlook]:::actor
    O -->|"same token, forwarded"| F[Flow service]:::actor
    F -->|"same token, forwarded again"| X[Downstream service]:::warn
    X -.->|"No chain of custody"| X
```

Standard OAuth handles this with [on-behalf-of (OBO)](https://blog.hotnops.com/posts/id-tap-that-pass/): the middle service calls Entra to trade the incoming token for a new one scoped to the next hop. That works, but it adds an Entra round-trip at every hop and hides the forwarding service's identity from the final receiver. Microsoft's workaround was to design a format where the receiver evaluates two identities at once: the subject being forwarded and the service doing the forwarding.

## How PFT validation works

A **Protected Forwarded Token (PFT)** is a standard Entra JWT with one modification: the header contains a random `nonce`, and Entra computes the signature over a header where that `nonce` has been hashed.

```mermaid
sequenceDiagram
    autonumber
    participant E as Entra (Issuer)
    participant S as Forwarding Service
    participant R as Receiver

    rect rgba(59, 130, 246, 0.08)
        Note over E: Issuance (signed header ≠ wire header)
        E->>E: Pick random nonce n
        E->>E: Sign { alg, kid, nonce: H(n) } . payload
        E->>S: Ship { alg, kid, nonce: n } . payload . sig
    end

    S->>R: Forward token

    rect rgba(16, 185, 129, 0.08)
        Note over R: Deterministic reconstruction
        R->>R: Read n, compute H(n), rebuild header
        R->>R: Verify signature over rebuilt header
        R-->>S: 200 OK
    end
```

Any standard JWT library that doesn't know about this transform sees an invalid signature. A PFT-aware validator reads `nonce` from the header, hashes it, reconstructs the signed header, and verifies the signature deterministically.

Despite the name, `nonce` here is a static format marker rather than a replay-prevention challenge. Nobody issues it per request; it rides inside the token and hashes to the same value every time it's presented, so a bare PFT is just as replayable as an ordinary bearer token until it expires.

In `Microsoft.IdentityModel.S2S`, the classifier is a single line:

```csharp
public static bool IsProtectedForwardableToken(JsonWebToken token)
{
    string value;
    return token?.TryGetHeaderValue<string>("nonce", out value) ?? false;
}
```

Because there is no special `ver` or `typ` claim, a token can arrive over plain `Authorization: Bearer` and still trigger the PFT validation path. In our testing, Entra issued a Graph token to an app we own with a `nonce` in the header and `xms_pftexp` in the payload, and Graph accepted that raw token over `Bearer`. Inspecting payload claims alone won't tell you a token is a PFT.

## PFAT: pairing the subject and the actor

To carry the second identity, Microsoft uses the `MSAuth1.0` `PFAT` authorization header, which bundles a PFT with an app-only token for the forwarding service (the actor token):

```http
Authorization: MSAuth1.0 actortoken="Bearer <app-token>",accesstoken="Bearer <pft>",type="PFAT"
```

```mermaid
flowchart TD
    classDef header fill:#1e293b,stroke:#3b82f6,color:#f8fafc,stroke-width:2px
    classDef token fill:#0f172a,stroke:#64748b,color:#e2e8f0,stroke-width:1.5px
    classDef decision fill:#172554,stroke:#60a5fa,color:#dbeafe,stroke-width:1.5px
    classDef result fill:#064e3b,stroke:#10b981,color:#d1fae5,stroke-width:1.5px

    A[MSAuth1.0 PFAT Header]:::header --> B["actortoken<br/>app-only token (forwarder)"]:::token
    A --> C["accesstoken<br/>PFT (subject)"]:::token
    B --> D{Receiver Validation}:::decision
    C --> D
    D -->|"1. Verify actor is app-only"| E[Correlate Actor + Subject]:::decision
    D -->|"2. Verify PFT via nonce hash"| E
    E --> F[Apply standard policy:<br/>audience, app allowlist, roles, route]:::result
```

The receiver validates both tokens, enforces that `accesstoken` is a PFT, correlates the actor and subject, and then runs its normal authorization checks.

We verified this handshake against Graph using two tokens Entra issued to an app we own: hash the access leg's nonce and assemble the header (`200`), swap in an invalid actor (`401`), or send the unhashed access leg (`signature invalid`). Both tokens only carried authority the app already had—this just confirms the wire protocol. Run: [`test-runs/z5067-pfat-fresh-agentid-pair-entra-receiver/`](test-runs/z5067-pfat-fresh-agentid-pair-entra-receiver/results.md).

## Three ways a PFT gets spent

A single PFT can be used across three different paths depending on what the downstream service exposes:

```mermaid
flowchart LR
    classDef start fill:#1e293b,stroke:#3b82f6,color:#f8fafc,stroke-width:2px
    classDef path fill:#0f172a,stroke:#64748b,color:#e2e8f0,stroke-width:1.5px
    classDef endnode fill:#064e3b,stroke:#10b981,color:#d1fae5,stroke-width:1.5px

    P([PFT + Actor Token]):::start --> A["Direct PFAT<br/>MSAuth1.0 composite header"]:::path
    P --> B["Bearer PFT<br/>Plain Bearer + nonce transform"]:::path
    P --> C["PFT to OBO<br/>Entra token endpoint<br/>(assertion + sub_assertion)"]:::path
    C --> D["Fresh ordinary Bearer<br/>for next hop"]:::path
    A --> R([Receiver]):::endnode
    B --> R
    D --> R
```

- **Direct PFAT:** The `MSAuth1.0` composite header shown above. Both tokens are evaluated together.
- **Bearer PFT:** Just the PFT sent over plain `Authorization: Bearer`. The receiver's bearer handler runs the nonce transform as a pre-validation step and keeps its standard audience check—which is why Graph accepted the raw token. The S2S library also retains an older `BearerPFAT` authentication mode for forwarding scenarios. Which mode is active depends on how the individual receiver configures its handlers.
- **PFT to OBO:** Post the PFT as `assertion` and the actor token as `sub_assertion` to Entra's token endpoint to mint a standard bearer token for the next audience. This is the only path with public SDK support: `Microsoft.Identity.Web` 2.10.0 added "composite OBO tokens" in May 2023, with code comments explicitly citing PFT.

```http
grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
requested_token_use=on_behalf_of
assertion=<pft>
sub_assertion=<actor-token>
client_id=<downstream-client-id>
client_assertion=<service-client-assertion>
```

Customer app registrations can't actually use this branch: Entra rejects the exchange with `AADSTS500304` unless the app registration carries internal lists of accepted PFT audiences and accepted preceding apps. Run: [`test-runs/z5068-pfat-agentid-userfic-correlated-pair/`](test-runs/z5068-pfat-agentid-userfic-correlated-pair/results.md).

## AT_POP ("PFT + POP"): adding per-request binding

Power Automate's actionable-message documentation mentions `AadPfatToken (PFT + POP)`. The POP side maps to a separate `MSAuth1.0` transport called `AT_POP`, which adds per-request cryptographic binding.

```mermaid
sequenceDiagram
    autonumber
    participant F as Forwarder
    participant E as Entra
    participant R as Receiver

    rect rgba(59, 130, 246, 0.08)
        Note over F,E: Key binding & token issuance
        F->>F: Generate local RSA key pair
        F->>E: client_assertion + pop_jwk (public key)
        E-->>F: Actor token (cnf = public key)
        E-->>F: PFT (subject)
    end

    rect rgba(245, 158, 11, 0.08)
        Note over F,R: Per-request PoP wrapper
        F->>F: Sign JWS { at, pft, ts, method, path#, query# } with private key
        F->>R: MSAuth1.0 popToken=<jws>, type="AT_POP"
    end

    rect rgba(16, 185, 129, 0.08)
        Note over R: Three-signature verification
        R->>R: 1. Validate actor token & extract cnf key
        R->>R: 2. Verify JWS wrapper with cnf key
        R->>R: 3. Validate PFT via nonce transform
    end
```

That gives the receiver three signatures to check: Entra's signature on the PFT (the subject), Entra's signature on the actor token (which registered app owns the public key in `cnf`), and the forwarder's local signature on the JWS wrapper (proving possession of the private key and binding it to the HTTP method, path, query, and timestamp). Microsoft patent `US11121873B2` describes this exact flow, and the recovered S2S code matches it. We don't have a live Power Automate wire capture yet, so equating `PFT + POP` with `AT_POP` is a strong inference rather than a confirmed capture.

## The legacy predecessor: app_asserted_user_v1

Before PFT, Microsoft's S2S pattern was `app_asserted_user_v1`, which inverted the structure: an **unsigned** outer JWT asserting the user, tenant, and scopes, with a signed app-only token embedded inside it as `actortoken`.

```mermaid
flowchart LR
    classDef legacy fill:#422006,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef modern fill:#0f172a,stroke:#3b82f6,color:#e2e8f0,stroke-width:1.5px

    subgraph old["app_asserted_user_v1 (2019)"]
        direction TB
        O1["Unsigned outer JWT<br/>(user, tenant, scopes)"]:::legacy --> O2["Embedded actortoken<br/>(signed app-only token)"]:::legacy
    end

    subgraph new["PFT / PFAT"]
        direction TB
        N1["Signed PFT<br/>(subject)"]:::modern --- N2["Signed actor token<br/>(alongside in header)"]:::modern
    end

    old -.->|"Explicitly rejected by PFAT handler"| new
```

It is a family rather than a single type. The outer JWT's `ver` claim selects the member:

| `ver` | Asserted principal | Asserting party | Notes |
| --- | --- | --- | --- |
| `app_asserted_user_v1` | user | application | Exchange Online still advertises it in `WWW-Authenticate` `token_types` |
| `service_asserted_app_v1` | application | service | Advertised alongside it; named as a live SharePoint validation path in Microsoft's 2025 Zero Day Quest rules |
| `app_asserted_user_msservice_v1` | user | Microsoft-internal service | An `isconsumer` claim splits it into business and consumer modes |
| `service_asserted_app_msservice_v1` | application | Microsoft-internal service | Same `isconsumer` split |
| `sti_app_asserted_user_v1` | user | STI variant | Recognized by the parser; never observed on the wire |
| `sti_service_asserted_app_v1` | application | STI variant | Same |

The `msservice` pair is the profile a Microsoft backend uses to tell another Microsoft backend that it is acting for a given user in a given customer tenant. It never touches the Entra token endpoint and has no refresh token; the only thing holding it together is the embedded actor token plus the receiver's allowlist of actor applications it will believe. Exchange Server Subscription Edition ships that allowlist in its OAuth configuration: three first-party actors, all homed in the Microsoft Services tenant. Microsoft Graph and Dataverse global discovery both answer with `AppAssertedTokensAreNotSupportedByPolicy`.

This format is still present in shipping code: a Dynamics 365 9.0 on-premises S2S DLL from the April 2019 security update implements `app_asserted_user_v1`, Exchange Online's EWS, ActiveSync, MAPI/HTTP, and Outlook REST challenges still advertise both `_v1` types, and SharePoint Server recognizes the profile. The current S2S library ships both families side by side, with the PFAT handler explicitly rejecting asserted tokens.

## Where these formats show up publicly

| Surface | Public documentation |
| --- | --- |
| Power Automate actionable messages | Names `AadPfatToken (PFT + POP)`; authenticated triggers accept only that type |
| Actionable Messages provider portal | Maps `AAD-PFAT` to `AadPfatToken`, enforces it for Power Automate, gates it for other providers |
| Agent 365 direct OpenTelemetry | Delegated route accepts both `Bearer` and `MSAuth1.0 PFAT` |
| Microsoft 365 cross-cloud free/busy | Availability Address Space uses PFT; the older Organization Relationship uses DAuth |

Dataverse also exposes internal contracts named `ICdsProtectedForwardedTokenProvider`, `TransformProtectedForwardedToken`, and `ExchangePftTokenForOboToken`. A plug-in running in the customer sandbox can load the contracts assembly, though it cannot resolve the provider or its factory from the service provider. Run: [`test-runs/z4782-dataverse-internal-pft-provider-service-foreign-userread/`](test-runs/z4782-dataverse-internal-pft-provider-service-foreign-userread/results.md).

```mermaid
timeline
    title PFT / PFAT Timeline
    2019 : Dynamics 365 on-prem DLL ships app_asserted_user_v1
         : Patent priority date for protected forwarded tokens
    2020 : Patent published (US11121873B2)
    2021 : Receiver-policy patent published (US11658983B2)
    2023 : Microsoft.Identity.Web 2.10.0 adds composite OBO and names PFT
    2026 : Power Automate, M365 cross-cloud, and Agent 365 docs reference PFT or PFAT
```

The protocol was in production for roughly seven years before the acronyms began appearing in public documentation.

## What possession of each token means

Each format answers a different version of the same question: what can the holder of this string do? That is the question that matters when one lands in a log, a HAR file, or a crash dump.

**Plain bearer access token.** The baseline. The holder is the subject, for that audience, until `exp`. There is no proof of who is presenting it and no record of which services it passed through. Everything else in this post exists because Microsoft did not want its front doors handing these to back-end services.

**PFT alone.** A bare PFT does not verify. The signature covers a header with a hashed nonce, and the header on the wire carries the raw nonce, so a standard JWT library stops at "invalid signature." The only parties who can accept it are an S2S receiver that performs the nonce transform and already trusts the presenter as an actor, or the Entra token endpoint if the presenter also holds a valid actor credential for the PFT-to-OBO exchange. Without an actor, a PFT cannot be spent at standard or PFAT-only receivers—unless the receiver exposes Bearer PFT mode, which is why the three spending paths above matter.

**Actor token alone.** This is an ordinary app-only bearer for the receiver's audience, so plain-bearer rules apply: the holder is that application to that audience, and no user at all. It contributes the "who is carrying this" half of PFAT and on its own buys exactly the application permissions the receiver grants that app. In the PFT-to-OBO exchange it must be paired with the same app's client credential, so a stolen actor token does not by itself unlock the exchange.

**PFAT pair.** Holding both legs is holding the subject's complete delegated identity, as seen by the actor, at every receiver that trusts that actor and accepts bare PFAT. Nothing in the generic `MSAuth1.0` header binds the pair to a method, URL, or body, so within lifetime it replays like a bearer. Run [`test-runs/z5068-pfat-agentid-userfic-correlated-pair/`](test-runs/z5068-pfat-agentid-userfic-correlated-pair/results.md) builds and presents a correlated pair end to end; acceptance depends on the receiver's actor policy, not on the pair's internal consistency. A pair is strictly more than a delegated bearer, because it also records which service was trusted to carry it.

**PFT under AT_POP.** Here the asset worth stealing changes. The PFT inside the POP wrapper is bound to a public key, and the wrapper is signed per request by the matching private key over method, host, path, and timestamp. Holding the captured wrapper yields one already-spent request. Holding the PFT alone returns to the "does not verify" case. The thing that matters is the forwarder's private key, which never leaves the forwarder. This is the only member of the family where capturing the wire bytes is close to worthless.

**PFT-to-OBO output bearer.** After the exchange, Entra issues the actor a new access token for the downstream audience. That token is a plain bearer again, with the subject's identity and the actor's app identity both in its claims. Holding it is the plain-bearer case with better forensics: `appid` or `azp` names the actor that performed the exchange. None of the upstream protections travel with it.

**`app_asserted_user_v1` outer token.** The outer JWT is unsigned, so on its own it is a document anyone could have written. All of its authority comes from the signed app-only `actortoken` embedded inside. Possession of the outer token is therefore possession of the inner actor token, and the reverse: whoever holds a valid inner actor token can author a fresh outer token asserting any user, tenant, and scope set the receiver tolerates for that actor. The receiver's actor allowlist and scope ceiling are the only limits. This inversion is what PFT was designed to remove.

**`msservice` variants.** Same structure, higher stakes. The asserting party is a Microsoft-internal service, the actor is homed in the Microsoft Services tenant, and the asserted tenant is a customer's. A valid inner actor token for one of the allowlisted first-party actors would let its holder assert users across customer tenants at any receiver that enables the profile. Our review recovered no such token and found no route that returns one, and the receivers probed outside Exchange and SharePoint refuse the profile outright. That makes a first-party `msservice` actor token a cross-tenant credential rather than a single-user session.

```mermaid
flowchart LR
    classDef obj fill:#0f172a,stroke:#64748b,color:#e2e8f0,stroke-width:1.5px
    classDef out fill:#064e3b,stroke:#10b981,color:#d1fae5,stroke-width:1.5px
    classDef weak fill:#1e293b,stroke:#64748b,color:#cbd5e1,stroke-width:1.5px,stroke-dasharray: 5 5
    classDef hot fill:#450a0a,stroke:#ef4444,color:#fecaca,stroke-width:1.5px

    B[Plain bearer]:::obj -->|"is the subject, to that audience"| B1[Act as subject]:::out
    OBO[OBO output bearer]:::obj -->|"plain bearer again"| B1
    P[PFT alone]:::obj -->|"fails standard verification"| P1[Read claims only<br/>unless Bearer PFT is enabled]:::weak
    A[Actor token alone]:::obj -->|"is the app"| A1[App permissions only]:::out
    PA[PFAT pair]:::obj -->|"replays within lifetime<br/>at receivers trusting the actor"| PA1[Act as subject via actor]:::out
    POP[AT_POP wrapper]:::obj -->|"bound to key + request"| POP1[One spent request]:::weak
    AU[app_asserted outer JWT]:::obj -->|"unsigned; authority is<br/>the inner actortoken"| AU1[Assert any tolerated user]:::hot
    MS[msservice inner actor token]:::obj -->|"first-party actor,<br/>customer tenant asserted"| MS1[Assert users across tenants]:::hot
```

## Open questions and design friction

Mapping out the machinery highlights a few places where implementation details matter:

- **Header-only classification:** Because `nonce` in the JWT header is the sole indicator of a PFT, any proxy, logger, or analysis tool that strips headers or only records decoded payloads loses the signal that determines which validation path ran. We have a batch of Power Platform managed identity runs whose token family is still unknown for this reason.
- **Replayability of bare PFAT:** Generic `MSAuth1.0` PFAT does not bind the token pair to an HTTP method, URL, or timestamp. Per-request binding requires opting into `AT_POP`, so any receiver accepting bare PFAT accepts replay within the token's lifetime.
- **Receiver-side correlation policy:** How strictly a receiver ties the actor token to the subject—and whether it checks the original service that minted the PFT—is up to receiver policy rather than the wire format. Microsoft's receiver-policy patent (`US11658983B2`) lists actor app, original front door, audience, and permission as dimensions, but which ones a given service actually enforces has to be tested per service.
- **Shared binary, different behavior:** The same S2S assembly ships across services with the strict path, forwarding path, legacy app-asserted path, and default-off feature switches all compiled in. Two services running identical binaries can behave differently depending on which handlers they register, so confirming that a service accepts PFAT requires a live trace rather than static analysis alone.
- **Separated enforcement layers:** Minting a PFT, pairing it with an actor, accepting the pair, exchanging it, and authorizing the target route are five separate checks owned by different code paths. In testing, a token can clear the first four layers and still be rejected at route authorization.

```mermaid
flowchart LR
    classDef layer fill:#0f172a,stroke:#64748b,color:#e2e8f0,stroke-width:1.5px
    classDef gate fill:#172554,stroke:#3b82f6,color:#dbeafe,stroke-width:1.5px

    A["1. Creation<br/>Who can mint a PFT?"]:::layer --> B["2. Actor Binding<br/>Who can pair it?"]:::layer
    B --> C["3. Receiver Policy<br/>Who accepts the pair?"]:::gate
    C --> D["4. Exchange<br/>Can it swap to Bearer?"]:::layer
    D --> E["5. Authorization<br/>What can it do here?"]:::gate
    C -.->|"Passing 3 does not imply 5"| E
```

## Quick reference

When a Microsoft token behaves unexpectedly, inspect the authorization scheme and JWT header before looking at the payload claims. Checking four fields—scheme (`Bearer` vs `MSAuth1.0`), `type`, header `nonce`, and `cnf`—identifies which validation path is in use:

```text
Authorization header
├── MSAuth1.0 type="PFAT"    → actor + access pair; access header must contain nonce
├── MSAuth1.0 type="AT_POP"  → PoP-signed JWS wrapping actor (with cnf) + PFT
└── Bearer
    ├── header has nonce            → Bearer PFT
    ├── payload ver=*asserted*_v1  → Legacy asserted family (app/service × plain/msservice/sti)
    └── otherwise                   → Standard Entra bearer token
```

Full claim-by-claim evidence levels are documented in `README.md`, with the supporting test runs linked above.