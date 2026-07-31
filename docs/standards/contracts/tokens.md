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

One stored refresh token is legitimately presented more than once: tabs, isolates, or
workers share a session, and a retry whose response was lost presents the same token
again. Rotation MUST therefore be atomic, and this case MUST NOT be treated as theft.

A server MUST perform consume-and-mint as one atomic transition on the token family,
so at most one caller moves a given refresh token from `active` to `rotated`, and at
most one successor refresh token ever exists for it. Two successors for one
predecessor is a family split and MUST NOT occur.

Concurrent presentations of the same `active` token MUST be served by exactly one of
these behaviors, and a deployment MUST document which it implements:

| Behavior              | Required server behavior                                                                                                                     |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Serialization         | Presentations are serialized on the token identity. The first caller rotates; every waiting caller receives that same rotation result.       |
| Idempotent coalescing | The rotation result is recorded against the presented token and replayed verbatim to any further presentation of it inside the reuse window. |

Either way, every caller MUST receive the identical access/refresh pair. Minting a
second pair, or failing the later caller, is non-conformant.

The coalescing reuse window is measured from the completed rotation, MUST be bounded,
and MUST NOT exceed 60 seconds. A serializing server has no window; its waiters are
released when the winning rotation completes.

Family invalidation is unchanged by either behavior:

- Once the window has closed, or once a serializing server has released its waiters,
  a further presentation of the rotated token is reuse and MUST invalidate the family.
- A token already superseded by a later rotation is always reuse, whatever the window.
- An aborted or failed rotation MUST leave the predecessor `active` and MUST NOT
  invalidate the family, so a transient mint failure never strands a client without a
  usable token.

Every application silently refreshes on foreground/open so a session begins with a
fresh access token. That behavior, rather than an even shorter access lifetime, is
the primary practical staleness bound.

Clients MUST handle refresh failure as an authentication transition and MUST NOT
continue using an expired access token. Goal- or service-specific documentation
MUST NOT declare conflicting lifetimes.
