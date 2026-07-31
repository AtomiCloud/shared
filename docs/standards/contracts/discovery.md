---
id: contracts-discovery
title: Discovery documents
---

# Discovery documents

The traffic controller derives and publishes three documents. Nobody hand-authors
them. Each document has its own monotonically increasing `version`, also used as
the HTTP ETag.

## Document A: fleet

```json
{
  "catalogHosts": [
    "https://catalog.example.cluster.atomi.cloud",
    "https://rescue.example.com",
    "https://example.cloudfront.net"
  ],
  "version": 42,
  "ttl": 60
}
```

The fleet document contains only `catalogHosts`, `version`, and `ttl`. Its hosts
span failure domains: R2 through a Cloudflare custom domain, CloudFront through a
Route 53 rescue domain, and CloudFront's own name. Clients refresh it continuously
with stale-while-revalidate behavior. Catalogs advertise catalogs so hosts can be
added without an application release.

## Document B: landscape selector

```json
{
  "platform": "nitroso",
  "tier": "production",
  "landscapes": [
    {
      "name": "raichu",
      "region": "ap-southeast-1",
      "metadata": {}
    }
  ],
  "version": 42
}
```

Document B is a pure derived view per platform and tier. It contains landscape
names and metadata, never service addresses or an issuer. An entry appears only
after that row is healthy; provisioning and draining rows are excluded.

When `home_landscape` is absent, a client fetches B at sign-in/sign-up, pings each
listed healthy region, and lets policy or the user choose. Once the claim exists,
the client never fetches B for that user. B is not a per-request router.

## Document C: platform catalog

```json
{
  "platform": "nitroso",
  "tier": "production",
  "version": 42,
  "catalog": {
    "raichu": {
      "zinc": {
        "api": ["https://api.zinc.nitroso.raichu.cluster.atomi.cloud"]
      }
    }
  }
}
```

Document C contains full addresses in an ordered candidate list for every
landscape/service/module. Primary comes first and rescue alternates follow. It is
dormant: a client fetches it only after the rescue router trips on a hard connect
failure, then retains the last-known-good copy on disk.

The router performs a jittered, budgeted scan and pins the first working candidate
until it fails. Soft errors never trip it. Next.js server runtimes are exempt;
their rescue is redeployment. Rescue changes an address, not a user's home
landscape.

## Trust and cache rules

- Every URL supplied by A, B, or C MUST parse as an absolute URL with a scheme of
  exactly `https` and MUST NOT carry userinfo. A URL that fails to parse, or that
  carries any other scheme, is invalid.
- The client then validates the PARSED hostname — never the raw URL text —
  against its baked cluster root and any explicitly baked rescue roots. Lowercase
  both sides, drop a single trailing `.`, split each into DNS labels, and accept
  only when the candidate equals a baked root or ends with that root's complete
  label sequence compared label by label. Raw string suffix, `endsWith`,
  `contains`, and substring checks are forbidden: they accept
  `evil-cluster.atomi.cloud` and `cluster.atomi.cloud.evil.example`.
- Rejection is whole-document. One invalid URL makes the entire document
  untrusted, and the client keeps its last-known-good copy rather than adopting
  the valid remainder.
- The OIDC issuer is always baked into the application artifact and MUST NOT come
  from a discovery document.
- Publishers set `Cache-Control: max-age=60` and the version ETag. A client MUST
  reject a document version older than one it has already accepted.
- Dark-verify cluster wildcards MUST NOT be published.

## Publication

The traffic controller writes identical document bytes to exactly two CDNs: a
public R2 bucket behind a Cloudflare custom domain and S3 behind CloudFront. Both
use the same S3-compatible PUT operation, followed by the matching purge or
invalidation. Problem catalogs use the same channel and cache contract. Documents
are not signed; the baked endpoint allowlist is the trust boundary.

## Client mapping

| Host           | A                            | B                               | C                                |
| -------------- | ---------------------------- | ------------------------------- | -------------------------------- |
| Browser client | Continuous refresh           | Only while home claim is absent | Only on hard-connect rescue trip |
| Flutter/mobile | Continuous refresh           | Only while home claim is absent | Only on hard-connect rescue trip |
| Next.js server | As needed to locate catalogs | Not a user picker               | Exempt from rescue router        |

Decoders in every language MUST validate the entire document before replacing a
last-known-good value.
