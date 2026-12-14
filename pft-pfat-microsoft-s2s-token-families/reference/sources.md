# Sources

Public, primary sources behind the claims in this package. Recovered-code
claims come from current copies of `Microsoft.IdentityModel.S2S.Tokens` and
`Microsoft.IdentityModel.S2S` as shipped inside Microsoft products; those
binaries are not redistributed here.

## Patents

| Patent | Subject |
| --- | --- |
| US20200259652A1 / US11121873B2 | Protected forwarded access tokens; actor-token-carried proof-of-possession key. Priority 2019-02-08 |
| US20210250361A1 / US11658983B2 | `PFTAccessProtocols` receiver policy combining actor app, original front door, allowed audience or site, account type, and permission |

- https://patents.google.com/patent/US11121873B2
- https://patents.google.com/patent/US11658983B2

## Public SDK

- Microsoft.Identity.Web, commit `6ef91da` (2023-05-02): "Process composite OBO tokens", comment names PFT as the motivating case. https://github.com/AzureAD/microsoft-identity-web
- Microsoft.Identity.Web 2.10.0 release notes: OBO support for `assertion` + `sub_assertion` composite tokens.

## Product documentation

- Power Automate, actionable messages: token type `AadPfatToken (PFT + POP)`; authenticated triggers allow only `AadPfatToken` (docs first observed 2026-03).
- Microsoft 365 cross-cloud collaboration: Availability Address Space uses Protected Forwarded Token; Organization Relationship uses DAuth (2026-04).
- Microsoft Agent 365, direct OpenTelemetry integration: delegated route accepts `Bearer` and `MSAuth1.0 PFAT` (2026-07).
- Outlook Actionable Messages provider portal, client bundle (observed 2026-07-30): `AAD-PFAT` maps to `AadPfatToken`; forced for Power Automate; gated for general providers.

## Historical binaries

- Dynamics 365 9.0 on-premises `Microsoft.Crm.Authentication.S2S.dll` 9.0.37.970, KB4498363 (2019-04-23): `app_asserted_user_v1`, `actortoken`, certificate-backed inner token acquisition.
- Exchange Server Subscription Edition OAuth configuration: `app_asserted_user_msservice_v1` enabled for a short list of first-party actor applications.
