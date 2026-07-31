---
id: contracts-onboarding
title: Multi-backend onboarding contract
---

# Multi-backend onboarding contract

Onboarding is claims-first and tracked independently for every registered backend.
There is no application-wide `onboarded` boolean.

## Resource identity

```text
ResourceKey = (platform, landscape, service, resourceName)
map key     = platform/landscape/service/resourceName
audience    = https://<resourceName>.<service>.<platform>.<landscape>.cluster.atomi.cloud
```

Every ResourceKey component is an explicit lowercase DNS label. None is inferred.
`resourceName` occupies the module position of the public service-tree hostname.
The audience is an identity string and need not be dereferenceable.

Every shared service is a resource server at its full landscape coordinate.
Machine callers obtain its audience-bound token from that same landscape's Logto
M2M door, and the service validates only that issuer's JWKS. A zero-state machine
authentication engine and cross-issuer validation are forbidden.

In a copied landscape, copied Logto machine credentials MUST be rotated with
delete/recreate semantics before any shared resource server or caller starts. The
copy workflow MUST refuse startup until that rotation is proven.

## Backend declaration and state

A registered backend declares:

- one stable `backendId`;
- every full ResourceKey it requires; and
- the one key protecting its `/User` onboarding surface.

Client state is `(backendId → phase)` plus `(ResourceKey → token result)`. Valid
phases are `bootstrapping`, `needsOnboarding`, `ready`, and `error`. UI routes wait
only for the backends they need; another backend may continue independently.

## All-token batch

At bootstrap, the client snapshots the backend registry, deduplicates the union of
full ResourceKeys, and starts acquisition for every key before awaiting an
individual result. A valid cached token satisfies acquisition. Bounded concurrency
is allowed; lazy first-use acquisition is forbidden.

The batch returns one terminal entry for every requested key:

```text
ResourceKey → {token, expiresAt} | typed problem
```

No requested key may be omitted. A backend enters `error` if any entry it needs
failed; a disjoint backend may continue.

## Registration claim

Readiness is inspected in every resource access token, never an ID token or API
probe. The key is `<platform>_<service>` after lowercasing both labels and replacing
each `-` with `_`. Its value MUST be the JSON string `"true"`. Missing, null,
boolean `true`, or any other value counts as absent. The token audience carries the
resource and landscape scope; `home_landscape` is a separate claim.

## Claims-first state machine

For each backend:

1. Enter `bootstrapping` and resolve its complete token batch.
2. If every required access token contains the exact registration claim, enter
   `needsOnboarding` only when a separately declared application-specific claim is
   absent; otherwise enter `ready`.
3. If any registration claim is absent, use the designated onboarding-resource
   token for exactly one GET `/User/Me`.
4. A GET `200` means an active row exists. A GET `404` causes `POST /User` with the
   normal bearer header and body
   `{ "idToken": <raw ID token>, "accessToken": <raw onboarding-resource token> }`.
   Any POST `2xx` or `409` is create-or-ok. Other statuses and transport failures
   enter `error`.
5. After GET `200` or an accepted POST, force-refresh every resource token for that
   backend and re-check the exact claim. Presence on every token applies step 2;
   absence enters `error` as `OnboardingClaimMissing`.
6. If a claim was present and a later normal owned-resource call returns `401` or
   `404`, enter `error`. Do not run `/User/Me` or create again; a stale claim is an
   ordinary authorization/data error.

OnboardSync MUST NOT claim a distributed transaction with Logto. Its local database
transaction creates or reuses a provisional, non-visible user row and persists one
durable registration-claim outbox/saga record for the exact `(user, claim key,
"true")` intent. That local transaction commits before any Logto Management API
call; only a confirmed claim write may activate the provisional row.

After commit, a dispatcher attempts the Management API write. On confirmed success,
one local transaction marks the outbox record complete and activates the row. A
transient failure, timeout, or unknown remote outcome MUST retain the provisional,
non-visible row and retryable durable record, with attempt state sufficient for
reconciliation; it MUST NOT claim that the remote write was atomic. A confirmed
terminal claim-write failure MUST compensate by deleting the provisional row
locally. Retriers and a reconciler re-read or reapply the same desired claim until
it is confirmed or terminally compensated. Repeated `POST /User`, dispatcher
delivery, and reconciliation MUST converge on that one pending intent: they use the
same idempotency key and set the exact string value `"true"`, never toggle a claim
or create a second logical registration. Until confirmation and token refresh show
the claim, the client remains unregistered and follows this state machine's
retry/error behavior.

## Registered-fleet Logto resources

There is exactly one `LogtoApp` custom resource for each `(app, concrete
landscape)`. It is the single home of that landscape's application scalars.
Per-row application fragments are forbidden.

`LogtoApp.spec.identityRef: {platform, landscape}` selects the concrete Logto
issuer. A virtual landscape is never an identity target. The application
platform/service/module comes from its chart's mandatory service-tree coordinate,
not hostname parsing.

A row with the same concrete landscape and `serve: true` authorizes derived URI
entries. For `L = identityRef.landscape`:

```text
origin(L) = https://<module>.<service>.<platform>.<L>.cluster.atomi.cloud
```

Declared redirect and post-logout paths MUST:

- begin with exactly one `/`;
- contain no scheme, authority, query, fragment, empty segment, dot segment, or
  percent-encoded slash; and
- preserve a trailing slash as significant.

The derived redirect/post-logout URI is `origin(L) + path`; the derived CORS origin
is `origin(L)`.

Non-HTTPS, local, or vendor exceptions appear only in `extraRedirectUris`,
`extraPostLogoutRedirectUris`, or `extraCorsOrigins`. Redirect extras are absolute
and fragment-free. CORS extras are origins only: scheme, host, and optional
non-default port, with no userinfo, non-root path, query, or fragment.

Normalize scheme and host to lowercase, remove default ports, preserve permitted
path/query bytes, deduplicate, then sort by UTF-8 byte order. Let `D` be the union
of the normalized derived set and normalized extras.

## Derived-set reconciliation

Let `O` be the observed upstream set and `A` the last managed set stored at
`customData["cloud.atomi/last-applied"]`. Reconciliation writes exactly:

```text
(O − A) ∪ D
```

It then persists `D` as the new `A`. This removes stale managed entries while
preserving manual console additions. Because Logto PATCH replaces metadata
objects, the operator MUST GET the object, merge all metadata in memory, and PATCH
the complete object. A repeated reconcile with unchanged inputs is a no-op.

`serve: false`, row removal, path change, or extra removal retracts the matching
managed entries. A sibling landscape cannot change the set.

## Resource references and issuer isolation

Every API audience has exactly one `LogtoResource` custom resource per full
ResourceKey. `LogtoApp.spec.resourceRefs` lists those resource names explicitly.
A missing reference is `ResourceRefMissing`; inference is forbidden.

Resource identifiers and issuers are landscape-specific. A raichu token is not
valid for ampharos even when both serve the same virtual landscape. A Castform
preview uses its own forked, sanitized Logto and validates only that issuer; it
never trusts the source or a sibling issuer.

## Language mapping

| Family         | Client/server responsibility                                                              |
| -------------- | ----------------------------------------------------------------------------------------- |
| TypeScript/Bun | Token batch and per-backend state for web clients; typed server adapters where applicable |
| C#/.NET        | Resource server, OnboardSync, Management API integration, and typed clients               |
| Go             | Resource server/operator integration and typed clients                                    |
| Dart           | Mobile token batch, per-backend state, and UI gating                                      |

All families MUST use the same ResourceKey, exact claim test, and refresh/re-check
sequence.
