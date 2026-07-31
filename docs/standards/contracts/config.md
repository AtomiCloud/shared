---
id: contracts-config
title: Configuration contract
---

# Configuration contract

Configuration is one typed tree assembled through four ordered layers. A service
MUST validate only the final merged tree and MUST fail startup before serving
traffic when that tree is invalid.

## Layer order

| Layer        | Purpose                                      | Shape                           |
| ------------ | -------------------------------------------- | ------------------------------- |
| A: base      | Complete non-secret defaults                 | Full YAML document              |
| B: landscape | Deployment-specific differences              | Sparse YAML overlay             |
| C: build     | Values intentionally frozen into an artifact | Sparse, allowlisted build input |
| D: runtime   | Deployment bindings and runtime secrets      | Environment override            |

Merge order is `base → landscape → build → runtime`; the last defined value wins.
The merged tree is the persisted configuration, so a persisted value entering at
Layer C is frozen into the artifact by construction. Layer C is available to every
application type, although backend use SHOULD be rare. A value that is not
explicitly build-freezable MUST NOT enter Layer C as a persisted value. Layer C
also carries build-operation-only inputs that never join the merged tree; see
[Secrets and build inputs](#secrets-and-build-inputs).

`config/dev.yaml` is the one local-development control file. Tasks and scripts
MUST read it through a YAML-aware tool and MUST NOT maintain a second local state
file.

## Environment overrides

The environment prefix is a required application option, not a family-wide
constant. Examples use `ATOMI_`, but an application MAY configure another prefix.

- `__` separates path segments.
- Segment matching is case-insensitive and separator-insensitive across kebab,
  snake, camel, and Pascal forms. Canonical comparison lowercases the segment and
  removes `-` and `_`.
- Two schema keys that normalize to the same segment are invalid and MUST be
  refused at schema composition time.
- Lists use indexed segments: `FOO__0`, `FOO__1`, and so on. JSON-in-environment
  and comma-delimited lists are forbidden.
- An indexed list MUST start at `0` and be contiguous. A missing index is invalid;
  it MUST NOT silently compact later values.

For example, with prefix `ATOMI_`, all of these target the same schema member:

```text
ATOMI_ERRORPORTAL__HOST
ATOMI_ERROR_PORTAL__HOST
ATOMI_ERROR-PORTAL__HOST
```

The environment name remains case-sensitive at the operating-system boundary;
normalization begins only after a matching configured prefix has been removed.

Targeting the same member is not the same as setting it twice. When two or more
prefixed environment names present in one process environment normalize to the
same canonical path, the loader MUST reject the collision while parsing and
composing the environment layer, and MUST fail startup with an error naming every
colliding source name in sorted order. Resolution by enumeration order, insertion
order, or last-writer-wins is forbidden, so the outcome MUST NOT depend on how the
host enumerates the environment. Names that collide are rejected whether their
values differ or are identical, which keeps the result reproducible without
comparing secret values.

## Schema ownership

The config library is the sole merger and final validator. Each engine library
owns and exports the schema for the block it reads. A service composes one root
schema by importing those blocks, its infra presets, and its own keys.

| Surface                                                | Ownership                                                                   |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| `auth`, `otel`, `api`, and other engine blocks         | The engine library that consumes the block                                  |
| `postgres`, `cache`, `kv`, and `storage` presets       | `standard-config`, with key-for-key parity across supported server families |
| Merge, environment normalization, and final validation | The language-family config library                                          |
| Service-owned domain keys                              | The service's composed root schema                                          |

Dart has no `standard-config` library; Dart consumers still compose engine-owned
blocks through the Dart config library. A standard-config package MUST NOT absorb
an engine block merely to make composition convenient.

Every configuration YAML MUST put its generated `$schema` pointer on the first
line. Schema generation and the checked-in schema MUST be deterministic; drift is
a CI failure.

| Language       | Schema and binding expectation                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| TypeScript/Bun | Compose zod-class schemas; parse YAML, merge, normalize environment keys, then validate once                             |
| C#/.NET        | Compose Options-style classes; bind the merged tree case-insensitively, then run DataAnnotations/custom validators once  |
| Go             | Compose typed structs with mapstructure/YAML tags; merge maps, normalize environment keys, then decode and validate once |
| Dart           | Compose typed schema descriptors; merge maps, normalize environment keys, then decode and validate once                  |

## Mandatory application identity

Every root contains an `app` block with `landscape`, `platform`, `service`,
`module`, and `version`. These values are the source for service-tree-derived
telemetry and naming; code MUST NOT recover them from a hostname or namespace.
Connection-pool names are uppercase identifiers.

## Secrets and build inputs

Runtime secrets are ordinary typed configuration keys left blank in base YAML and
injected through Layer D by the normal Infisical-to-environment path. They MUST NOT
use a second secret-only loader.

Build-time secrets are a distinct class. CI injects one at the Layer C boundary
for a build operation, so Layer C carries two kinds of input that MUST NOT be
conflated:

| Layer C input               | Merged tree                          | Consumed by                 |
| --------------------------- | ------------------------------------ | --------------------------- |
| Persisted build value       | Yes, frozen into the artifact        | The running application     |
| Build-operation-only secret | No, excluded from the persisted tree | The build step, out-of-band |

A build-operation-only secret is ephemeral. It arrives at Layer C, but the config
library MUST NOT merge, validate, or serialize it, and it MUST NOT reach the
persisted tree. The build step consumes it out-of-band at its use boundary and
MUST NOT write it into the artifact, generated configuration, source map, cache
key, or browser bundle. Because it is never a member of the merged tree, the
final-tree startup validation above still covers the whole of persisted
configuration without exempting anything inside that tree. Runtime-secret
unification covers Layer D runtime secrets only and never applies to this class.

The Faro source-map uploader is the reference shape:
`alcohol/argon/.github/workflows/⚡reusable-upload.yaml` injects
`ATOMI_CLIENT__FARO__BUILD__KEY` only in the upload job, and
`alcohol/argon/next.config.ts` passes the value to the build-time Faro plugin as
`apiKey`. Its prefixed, `__`-nested name is a naming convention only: the value is
a build-operation-only Layer C input, so the config library MUST NOT bind it into
the merged tree and no schema block declares it. Implementations MUST preserve
that use-boundary behavior; a client-visible `faro.build.key` after the build is a
leak.

## Frontend modes and landscape identity

`landscape` is identity, never a secret. Client code receives it through the host
shape below and MUST NOT detect it from a hostname.

| Application shape           | Landscape source                                         | Promotion model                            |
| --------------------------- | -------------------------------------------------------- | ------------------------------------------ |
| Next.js on OpenNext/Workers | Runtime Worker binding, then SSR-injected to the browser | One build promoted with different bindings |
| Fully static web            | Layer C baked value in `no-runtime-env` mode             | Rebuild the same Git ref per landscape     |
| Flutter/mobile              | `--dart-define` for the store track                      | One build per track/landscape              |

The shared frontend accessor exposes one `landscape()` result and hides its source.
A debug-only landscape switcher MAY exist in internal mobile builds.

In `no-runtime-env` mode a static frontend has zero runtime environment variables.
Because secrets materialize only at runtime, such an artifact has no runtime
secrets by construction.

## Migration requirements

- Replace JSON-in-environment and comma-list parsing with indexed keys.
- Remove any family-wide hard-coded prefix; the application declares its prefix.
- Move engine schemas out of standard-config and next to their consuming engine.
- Make `postgres`, `cache`, `kv`, and `storage` preset keys identical across the
  supported server families before exposing them as stable public types.
- Keep the alcohol/argon Faro upload key build-only and add an artifact scan that
  fails if the key value reaches output bytes.
