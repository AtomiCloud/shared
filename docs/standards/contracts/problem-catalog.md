---
id: contracts-problem-catalog
title: Problem catalog
---

# Problem catalog

Every service module publishes one `Problem` catalog custom resource for each
`(platform, service, module, landscape, version)` row. It repeats those five
identity fields and contains `problems` entries with this shape:

```yaml
- id: entity_not_found
  type: https://errors.atomi.cloud/docs/raichu/nitroso/zinc/api/v1/entity_not_found
  title: Entity not found
  status: 404
  recoverable: true
  schema:
    type: object
    additionalProperties: false
  endpoints:
    - method: GET
      path: /bookings/{id}
```

`type` follows the [problem URI contract](problems.md), and `schema` describes its
`data` extension. Endpoint methods are uppercase and paths are route templates,
not concrete URLs.

Erbium merges catalogs per platform/service and renders the Cloudflare Worker
error portal. The traffic controller also publishes a derived static catalog per
platform/tier through the same dual-CDN and cache channel as
[discovery documents](discovery.md). Frontends classify failures from the edge
copy and MUST NOT call Primordial, including during an error storm.

## Uncatalogued loop

An uncatalogued problem is a temporary fail-loud exception to the catalog
requirement. It MUST surface as a 5xx rather than masquerading as an existing
recoverable type. Clients MUST treat it as an unknown, non-recoverable failure:
they use generic fatal handling and MUST NOT apply a catalogued recovery action or
silently suppress it. Every occurrence enters this loop:

1. account for the uncatalogued failure;
2. add the deliberate Problem definition and endpoint association in the service;
3. release the service so the custom resource is materialized; and
4. let Erbium and the traffic controller republish.

Frontend recoverable/fatal classification depends on catalog completeness. A
catch-all mapping that silently suppresses the loop is forbidden.

Publishers MUST sort entries deterministically and refuse duplicate `(version,
id)` definitions whose metadata or schema differ.
