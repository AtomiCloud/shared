---
id: contracts-tokens
title: Token lifetimes
---

# Token lifetimes

These values are fleet-wide:

| Token         | Lifetime   | Rotation                                |
| ------------- | ---------- | --------------------------------------- |
| Access token  | 10 minutes | Re-mint through the normal refresh flow |
| Refresh token | 14 days    | Rotate on every use                     |

Reuse of an already-rotated refresh token is treated as theft and MUST invalidate
the token family.

## Concurrent refresh

One stored refresh token is legitimately presented more than once at the same moment,
because tabs, isolates, or workers share a session. Rotation MUST therefore be atomic,
and concurrent presentations that are already in flight while the token is still
`active` MUST NOT be treated as theft.

A server MUST perform consume-and-mint as one atomic transition on the token family,
so at most one caller moves a given refresh token from `active` to `rotated`, and at
most one successor refresh token ever exists for it. Two successors for one
predecessor is a family split and MUST NOT occur.

Only presentations the server admitted while the predecessor was still `active` — that
is, in flight before the atomic rotation commit — are eligible for this handling. They
MUST be served by exactly one of these behaviors, and a deployment MUST document which
it implements:

| Behavior              | Required server behavior                                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Serialization         | Eligible presentations are serialized on the token identity. The first caller rotates; every waiting caller receives that same result.        |
| Idempotent coalescing | Eligible presentations are coalesced onto the winner's single rotation and receive its result verbatim, rather than each attempting rotation. |

Either way, every eligible caller MUST receive the identical access/refresh pair.
Minting a second pair, or failing an eligible caller, is non-conformant.

Eligibility closes at the atomic rotation commit. Delivery to an already-admitted
caller MAY finish after it — a serialized waiter necessarily receives its result at or
after the commit — but there is no reuse window and no grace period: a caller whose
presentation begins after the commit MUST NOT join that rotation and MUST NOT receive
its cached result.

Family invalidation is therefore unchanged from the fleet-wide rule above:

- Any presentation of the rotated token that begins after the atomic rotation commit
  is reuse and MUST invalidate the family, whatever the server did for the callers in
  flight before it.
- A token already superseded by a later rotation is always reuse.
- An aborted or failed rotation MUST leave the predecessor `active` and MUST NOT
  invalidate the family, so a transient mint failure never strands a client without a
  usable token.

Every application silently refreshes on foreground/open so a session begins with a
fresh access token. That behavior, rather than an even shorter access lifetime, is
the primary practical staleness bound.

Clients MUST handle refresh failure as an authentication transition and MUST NOT
continue using an expired access token. Goal- or service-specific documentation
MUST NOT declare conflicting lifetimes.
