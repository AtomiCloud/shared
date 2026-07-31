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

Every application silently refreshes on foreground/open so a session begins with a
fresh access token. That behavior, rather than an even shorter access lifetime, is
the primary practical staleness bound.

Clients MUST handle refresh failure as an authentication transition and MUST NOT
continue using an expired access token. Goal- or service-specific documentation
MUST NOT declare conflicting lifetimes.
