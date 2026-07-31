---
id: contracts-problems
title: Problem contract
---

# Problem contract

HTTP and portable domain failures MUST use RFC 9457 Problem Details with a typed
`data` extension.

## Envelope

```json
{
  "type": "https://errors.atomi.cloud/docs/raichu/nitroso/zinc/api/v1/entity_not_found",
  "title": "Entity not found",
  "status": 404,
  "detail": "The requested entity was not found.",
  "instance": "/bookings/01J0ABCDEF",
  "data": {
    "entity": "booking"
  }
}
```

`type`, `title`, `status`, `detail`, `instance`, and `data` are the canonical
members. `data` MUST be present; use `{}` when a problem has no typed payload.
The `status` member MUST equal the HTTP response status. A service MUST NOT place
implementation exceptions, stack traces, or secret values in the envelope.

## Type identity

The type URI template is:

```text
{scheme}://{host}/docs/{landscape}/{platform}/{service}/{module}/{version}/{id}
```

All seven variables are required. `version` is part of the identity: a breaking
problem change MUST mint a new version and therefore a new URI. `id` is a
lowercase `snake_case` wire identifier; a PascalCase definition or factory name
does not change it.

Each language family MUST expose exactly one problem-type URI builder. Factories,
HTTP adapters, authentication transforms, and catalog exporters MUST call that
builder rather than assembling a URI themselves. The builder takes its scheme and
host plus the service-tree fields from the composed `errorPortal` configuration
block.

## Portable catalog

Every language family MUST provide equivalent definitions for this baseline set:

- `entity_not_found`
- `entity_conflict`
- `validation_error`
- `unauthorized`
- `unauthenticated`
- `invalid_json`

Applications MAY add domain problems. Every emitted problem MUST appear in the
[problem catalog](problem-catalog.md). The only temporary exception is an emitted
problem awaiting its deliberate catalog entry: it SHOULD surface as an
uncatalogued 5xx, never masquerade as a catalogued recoverable type, and MUST enter the
fail-loud catalog-update loop. Clients MUST treat that response as an unknown,
non-recoverable failure: use their generic fatal handling and MUST NOT apply a
catalogued recovery action or silently suppress it.

## Schema export

Each definition exports this language-neutral record:

```json
{
  "id": "entity_not_found",
  "title": "Entity not found",
  "version": "v1",
  "schema": {
    "type": "object",
    "additionalProperties": false
  }
}
```

`schema` describes only the `data` extension. The complete export is consumed by
the Problem custom-resource informer and catalog publisher; a runtime
`error-info` endpoint is not part of C0.

| Language   | Definition shape                                     | Schema mechanism                     | Required boundary                                                    |
| ---------- | ---------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| TypeScript | Typed problem factory with a zod-owned `data` schema | zod-to-JSON-Schema-class exporter    | Factory and HTTP adapter use the single URI builder                  |
| C#         | Typed Problem Details factory with a payload type    | NJsonSchema-class exporter           | Factory and auth/result transforms use the single URI builder        |
| Go         | Error type implementing the problem contract         | Struct-to-JSON-Schema-class exporter | Error-to-response adapter uses the single URI builder                |
| Dart       | Sealed/typed problem value with a payload model      | Dart JSON-schema generator           | Client decoding and generated catalog types preserve the same fields |

The generator choice is implementation-owned; its output shape and meaning are
not. Generators MUST produce deterministic schemas and MUST refuse two definitions
with the same `(version, id)` but different payload schemas.

## Error conversion

Expected domain failures SHOULD convert to a catalogued problem at the closest
boundary that knows their public meaning. Unexpected failures MUST remain
uncatalogued 5xx responses until the catalog-update loop adds a deliberate
definition; silently mapping every exception to a recoverable generic problem
defeats the catalog's classification guarantee.

## Migration notes

- Duplicate URI assembly in
  `nitroso/zinc/App/StartUp/Services/ProblemDetailsService.cs` and
  `nitroso/zinc/App/StartUp/Services/Auth/AuthResultTransformer.cs` MUST be
  replaced by one injected builder.
- V1-style catalogs MAY retain language-specific definition names, but their wire
  IDs and exported records MUST follow this page.
- Runtime error-info endpoints are retired as catalog authorities; producers
  publish schema exports for the Problem custom resource instead.
