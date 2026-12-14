# Token capture record (non-secret)

Record this for any token-bearing experiment. None of it is reusable as a
credential, and all of it is needed to classify the token family later. The
bearer value itself should be discarded.

```yaml
transport:
  scheme: Bearer | MSAuth1.0
  msauth_type: PFAT | AT_POP | null
wire_header:            # from the JWT as transmitted, not the signed form
  alg:
  kid_or_x5t:
  typ:
  nonce:                # present => PFT candidate
payload:
  ver:                  # app_asserted_* => legacy family
  iss:
  tid:
  aud:
  appid_or_azp:
  idtyp:
  scp_or_roles:
  cnf:                  # present => PoP-bound actor
  xms_ds_*:             # present => CDT family
  xms_pftexp:
validation:
  path: ordinary | pft-nonce-reconstruction
  result: accepted | rejected
  receiver_error:       # sanitized
identities_after_policy:
  actor:                # placeholder, never a real app id
  subject:              # placeholder
```

Classification lives in `transport` and `wire_header`. A record with only
`payload` cannot distinguish an ordinary bearer from a bearer-transported PFT.
