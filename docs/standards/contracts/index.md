---
id: contracts
title: Cross-language contracts
---

# Cross-language contracts

C0 is the normative wire and configuration standard for AtomiCloud software
written in TypeScript, C#, Go, and Dart. Implementations may use idiomatic
language APIs, but observable wire values and configuration meaning MUST match
these pages.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are
normative. A version change that deliberately breaks a wire contract MUST mint a
new contract identity; silently changing the meaning of an existing identity is
forbidden.

## Contract pages

| Area                                  | Authority                                                    |
| ------------------------------------- | ------------------------------------------------------------ |
| [Serialization](serialization.md)     | Dates, times, numbers, decimals, and wire primitives         |
| [Problems](problems.md)               | RFC 9457 envelope, type URIs, and schema exports             |
| [Configuration](config.md)            | Layering, environment overrides, schemas, and secret classes |
| [OpenTelemetry](otel.md)              | Canonical telemetry block and resource attributes            |
| [Results](results.md)                 | Cross-language success and failure semantics                 |
| [Deep links](deeplinks.md)            | Generated route-map identity and parameters                  |
| [App handoff](app-handoff.md)         | One-time web-to-mobile login handoff                         |
| [Onboarding](onboarding.md)           | Multi-backend token and onboarding state machine             |
| [Hostnames](hostnames.md)             | Public, preview, virtual, and administrative names           |
| [Discovery](discovery.md)             | Fleet, landscape, and platform discovery documents           |
| [Webhooks](webhooks.md)               | Intake, delivery, ownership, retry, and deduplication        |
| [Tokens](tokens.md)                   | Fleet-wide access and refresh-token lifetimes                |
| [Home claim](home-claim.md)           | Home-landscape selection and claim delivery                  |
| [Problem catalog](problem-catalog.md) | Published problem metadata and update loop                   |
| [Infisical paths](infisical-paths.md) | Secret addressing and storage boundaries                     |
| [SIT conventions](sit-conventions.md) | Message-journey system-test layout                           |

## Language boundary

| Language       | Contract role                                                                             |
| -------------- | ----------------------------------------------------------------------------------------- |
| TypeScript/Bun | Implements browser, server, and library adapters; uses native async `Result` semantics    |
| C#/.NET        | Implements server and library adapters; binds configuration through Options-style objects |
| Go             | Implements server and library adapters; uses `(T, error)` rather than a result monad      |
| Dart           | Implements frontend and mobile adapters; has no runtime OpenTelemetry exporter block      |

Code owns codecs, validators, and generated types. This directory owns their
shared observable behavior. C0 is a standard, not an agent skill, and consumers
MUST NOT copy a private variant of these contracts into an application.

## Compatibility rule

A producer MUST emit only the current shape for its declared contract version.
A consumer MUST reject malformed values and MUST NOT reinterpret a legacy shape
as current input. Migration adapters MAY accept an explicitly identified legacy
version at a boundary, but they MUST normalize it before domain code sees it and
MUST never emit it again.
