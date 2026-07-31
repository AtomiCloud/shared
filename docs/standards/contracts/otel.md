---
id: contracts-otel
title: OpenTelemetry configuration contract
---

# OpenTelemetry configuration contract

This block applies to TypeScript/Bun, C#/.NET, and Go server runtimes. Dart is
frontend-only in this architecture and has no runtime OpenTelemetry exporter
block; Flutter telemetry uses the Faro frontend path. Dart interfaces MAY expose
logging and metrics seams with in-memory test implementations, but MUST NOT invent
a Dart exporter configuration.

## Canonical block

```yaml
otel:
  logs:
    enabled: true
    exporter:
      console:
        enabled: false
      otlp:
        enabled: false
        endpoint: ''
        protocol: http/protobuf
        headers: {}
        timeout: PT10S
  metrics:
    enabled: true
    exporter:
      console:
        enabled: false
      otlp:
        enabled: false
        endpoint: ''
        protocol: http/protobuf
        headers: {}
        timeout: PT10S
    interval: PT60S
  traces:
    enabled: true
    sampler:
      type: parentbased_traceidratio
      ratio: 1.0
    exporter:
      console:
        enabled: false
      otlp:
        enabled: false
        endpoint: ''
        protocol: http/protobuf
        headers: {}
        timeout: PT10S
```

The signal keys are exactly `logs`, `metrics`, and `traces`. Exporter selection is
expressed only by per-exporter `enabled` booleans; enum selectors such as `use` or
`exporterType` are forbidden. More than one exporter MAY be enabled deliberately.

When a signal is `enabled: true` but every one of its exporters is disabled, that
is a valid intentional **no-export** configuration. TypeScript/Bun, C#/.NET, and
Go MUST register no exporter, processor, or metrics reader for that signal and
MUST NOT fall back to an SDK default, console, or OTLP exporter. They MUST accept
the configuration rather than reject startup; instrumentation for the signal has
no configured export destination. This rule makes the canonical default block
identical across the three SDKs rather than inheriting divergent SDK defaults.

OTLP uses HTTP/protobuf on port `4318` fleet-wide. An endpoint without an explicit
port is invalid. Console exporters are disabled by default; a local landscape
overlay MAY enable them.

Durations use the [serialization contract](serialization.md). A language binder
whose native duration parser does not accept ISO 8601 MUST bind the string and run
the family config library's ISO duration converter before Options/struct validation
completes.

## Language mapping

| Contract field | TypeScript/Bun                             | C#/.NET                                                  | Go                                         |
| -------------- | ------------------------------------------ | -------------------------------------------------------- | ------------------------------------------ |
| Signal object  | Typed engine-owned schema                  | Options-style `Logs`, `Metrics`, `Traces` objects        | Typed `Logs`, `Metrics`, `Traces` structs  |
| Enable flag    | `boolean`                                  | `bool`                                                   | `bool`                                     |
| Headers        | `Record<string, string>`                   | dictionary/map-compatible option                         | `map[string]string`                        |
| Duration       | ISO string parsed to milliseconds/duration | ISO string converted to `TimeSpan`                       | ISO string converted to `time.Duration`    |
| Protocol       | Fixed literal `http/protobuf`              | Fixed validated string mapped to `HttpProtobuf` SDK enum | Fixed validated string selecting OTLP HTTP |

The nested shape is intentionally compatible with .NET's case-insensitive Options
binding and with the nested class/struct decoders already used by helium and tin.
The contract replaces their selector semantics; it does not preserve the old field
names.

## Resource attributes

Resource attributes derive from the mandatory configuration `app` block.

| App field   | Semantic convention attribute |
| ----------- | ----------------------------- |
| `landscape` | `deployment.environment.name` |
| `platform`  | `service.namespace`           |
| `service`   | `service.name`                |
| `version`   | `service.version`             |

Every signal also carries `atomi.landscape`, `atomi.platform`, `atomi.service`,
`atomi.module`, and `atomi.version`. Implementations MUST NOT accept a second
hand-authored copy of these values inside `otel`.

## SDK environment precedence

Standard `OTEL_*` environment variables are the operations escape hatch and MUST
win over this block. The wrapper MUST pass programmatic values only when the
corresponding SDK environment value is unset. In particular,
`OTEL_SDK_DISABLED=true` disables the SDK even when a signal has `enabled: true`.

## Schema ownership

Each language's OpenTelemetry engine library owns and exports this block's schema.
The config library composes it into the service root; standard-config MUST NOT own
or fork it.

## Seed migration

| Seed   | Retired shape                                                                                 | Migration                                                                                                       |
| ------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| helium | `otel.logging`, singular `trace`, and exporter `use` with values `console`, `otlp`, or `none` | Rename signals to `logs`/`metrics`/`traces`; replace selector with enabled booleans                             |
| tin    | singular `metric`/`trace`/`log` and `exporterType`                                            | Decode the canonical nested block and select each enabled exporter independently                                |
| zinc   | `Logs`/`Metrics`/`Trace` with enabled booleans but gRPC defaults and millisecond integers     | Retain the proven bool nesting, rename to canonical signals, fix HTTP/protobuf `:4318`, and parse ISO durations |

The migration is complete only when the old selector fields are rejected and a
healthy canonical block enables the expected SDK pipelines.

The source-read evidence paths are
`nitroso/helium/src/config/otel.config.ts` plus its nested `otel/` configs,
`nitroso/tin/system/config/model.go` plus `system/config/loader.go`, and
`alcohol/zinc/App/StartUp/Options/{Logging,Metrics,Traces}/` plus
`App/Utility/Utils.cs`.
