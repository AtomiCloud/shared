---
id: contracts-webhooks
title: Webhook wire protocol
---

# Webhook wire protocol

C0 defines webhook intake and internal delivery bytes. Deploy-plane routing is
owned by one `WebhookRoute` custom resource per logical receiver.

## Logical obligations and ownership

Every subscribing backend module exposes
`POST /internal/webhooks/{provider}`. After durable provider-event acceptance,
Mercury snapshots the complete matched logical-registration set and creates one
independent at-least-once obligation per registration. Later route additions do
not receive the old event; removals do not erase an accepted obligation. Replay
uses the same snapshotted registration identities.

At each delivery attempt, Mercury resolves and probes every current candidate for
one logical obligation. Completion requires exactly one final `200` and `421` from
every other candidate. Zero claims, multiple claims, or an incomplete set is a
loud failure. A retry re-resolves and probes the full set; it never remembers one
winner.

Candidate membership and address are evaluated at delivery time. A colocated
candidate MAY use its cluster-local service address only when its contract declares
`privatePath: supported`; otherwise it uses its canonical virtual-landscape name.
An external tenant uses its registered HTTPS URL. Address locality does not change
obligation cardinality.

## Delivery envelope v1

Content type is exactly `application/vnd.atomi.webhook.v1+json`. The UTF-8 JSON
body contains:

```json
{
  "version": 1,
  "eventId": "<opaque landing-landscape event id>",
  "dedupId": "native:<base64url> | sha256:<64 lowercase hex>",
  "tenantId": "<stable opaque tenant id>",
  "routeId": "<stable opaque route id>",
  "provider": "<lowercase provider id>",
  "landingLandscape": "<landscape>",
  "receivedAt": "<RFC3339 UTC instant>",
  "providerEventId": null,
  "providerTimestamp": null,
  "providerSequence": null,
  "providerHeaders": {
    "content-type": ["application/json"]
  },
  "payload": {
    "contentType": "application/json",
    "bodyBase64": "<RFC4648 standard base64 with padding>"
  },
  "delivery": {
    "endpointId": "<stable snapshotted registration id>",
    "attempt": 1,
    "replay": false
  }
}
```

Every shown field is required; nullable provider fields use explicit `null`.
Consumers MUST ignore unknown fields while `version == 1`.

`eventId`, `dedupId`, tenant/route/provider fields, receive metadata, and provider
payload remain stable across attempts to an obligation. `attempt` starts at 1 and
increases monotonically for `(eventId, endpointId)`, including manual replays.
`replay` is true for a console replay.

`providerHeaders` is the adapter-owned business allowlist, with lowercase names
and ordered values. Provider authentication and signature headers MUST NOT be
forwarded. When the provider supplies no content type, use
`application/octet-stream`.

## Internal delivery signature

Network position is never authentication. Every delivery carries exactly one `t`
and one `v1` parameter:

```text
X-Atomi-Webhook-Signature: t=<unix-seconds>, v1=<64 lowercase hex>
```

HTTP optional whitespace around comma-separated parameters is allowed. Duplicate,
missing, malformed, or unknown parameters fail verification.

`t` is an unsigned base-10 Unix timestamp in whole seconds.

```text
v1 = hex-lower(HMAC-SHA256(ASCII(t) || 0x2e || exact-body-bytes, key))
```

`key` is the UTF-8 value of the per-platform internal webhook secret delivered by
the normal Infisical/ExternalSecret path. A handler MUST verify the raw body before
JSON parsing, compare in constant time against every currently live rotation key,
and require `abs(nowSeconds - t) <= 300`. Failure returns `401`, never `421`.

The signature is deliberately not an identity/M2M token. Every first attempt,
retry, and replay receives a fresh timestamp and signature. Mercury verifies the
provider's original signature once at intake and never forwards it.

## Reply and retry semantics

| Result                                | Meaning                            |
| ------------------------------------- | ---------------------------------- |
| Exactly one `200`, all others `421`   | Obligation completed               |
| `421 Misdirected Request`             | This candidate disclaims ownership |
| Zero or multiple `200`                | Ambiguous ownership; fail loudly   |
| Missing response or any other status  | Real obligation failure            |
| DNS, TLS, connect, or timeout failure | Real obligation failure            |

Other `2xx`, all `3xx`, and other `4xx`/`5xx` statuses are failures. Mercury MUST
NOT follow redirects. `421` never selects a future handler or triggers a
single-address recompile.

On failure, Mercury re-resolves and probes the complete candidate set with
exponential backoff from seconds through minutes to hours. The default retry
window is 72 hours and MAY be configured downward per tenant. Exhaustion appends
the obligation to a retention-bounded dead-letter list. The console may replay one
event or one logical registration. Roughly 24 hours of continuous failure opens
the obligation circuit for new events until a successful complete-set probe or a
manual re-enable.

## Delivery semantics

Delivery is at-least-once and unordered. There is no cross-landscape sequencer.
Same-landscape FIFO is incidental and MUST NOT be relied on. Consumers use a
domain idempotency key, normally `(tenantId, routeId, dedupId)`, rather than
attempt or arrival order.

Every internal webhook handler MUST be idempotent. Provider retries and Mercury
delivery retries can both duplicate work, including when a provider retry lands in
another landscape.

## Intake deduplication

After provider verification, an adapter returns either the exact native event-ID
UTF-8 string or a stable `verifiedSignatureIdentity` byte string.

For a native ID:

```text
dedupId = "native:" + base64url-no-padding(native-id UTF-8)
```

Without one:

```text
dedupId = "sha256:" + hex-lower(SHA-256(
  uint64-be(length(rawBody)) || rawBody ||
  uint32-be(length(verifiedSignatureIdentity)) || verifiedSignatureIdentity
))
```

The adapter freezes the identity rule for its provider scheme: decoded signature
bytes where available, otherwise exact verified token/JWS bytes. This intake
identity is distinct from the internal delivery signature.

Scope is stable management-plane `tenantId` plus stable compiled `routeId`, never
a display slug or path. The physical key is:

```text
dedup:<b64url(tenantId UTF8)>:<b64url(routeId UTF8)>:<dedupId>
```

## Atomic acceptance

Mercury performs one failure-atomic server-side operation in the landing
landscape's Upstash database. After validating all arguments, the operation either:

1. observes the dedup key and returns `duplicate` without event or queue writes;
   or
2. sets the dedup key with NX and a 72-hour TTL, appends the full event plus
   snapshotted obligation set, and enqueues every obligation as one indivisible
   commit.

Duplicate hits MUST NOT refresh the TTL. An accepted commit returns provider `200`
and delivery continues asynchronously. A duplicate also returns `200` and is
dropped. Any failure before the indivisible commit completes returns a retryable
provider `5xx`, leaves no live dedup guard, and MUST NOT acknowledge.

Deduplication is landscape-local and only an optimization. A retry landing in a
different landscape may be accepted again; consumer idempotency remains
authoritative. `dedupe: off` is not part of v1.

## 404 semantics

`404` is reserved for an unregistered provider-facing path or a genuinely missing
handler route. It is never an ownership, retry-routing, or failover signal.

## Language boundary

Every family adapter MUST preserve exact raw bytes for signature verification and
base64 encoding. Re-serializing parsed JSON before HMAC verification is forbidden.
Cross-language fixtures MUST cover one valid envelope, timestamp expiry, signature
rotation, all ownership cardinalities, native and hashed dedup IDs, duplicate
acceptance, and rollback on an injected atomic-operation failure.
