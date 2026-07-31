---
id: contracts-serialization
title: Serialization contract
---

# Serialization contract

All service-boundary JSON MUST use the representations below. Display formatting
is outside this contract and MUST occur only after a wire value has been parsed.

## Temporal values

| Meaning         | Wire representation                           | Example                |
| --------------- | --------------------------------------------- | ---------------------- |
| Calendar date   | ISO 8601 `YYYY-MM-DD`                         | `2026-07-31`           |
| Wall-clock time | ISO 8601 `HH:mm:ss`                           | `09:15:30`             |
| Instant         | Canonical UTC RFC 3339 instant, defined below | `2026-07-31T09:15:30Z` |
| Duration        | Fixed-duration grammar, defined below         | `PT10S`                |
| Time zone       | IANA time-zone identifier                     | `Asia/Singapore`       |

Date and time components MUST be zero-padded. A datetime without an offset is not
an instant and MUST be rejected where an instant is required. Offsets and
abbreviations MUST NOT be used as time-zone identities.

### Canonical instants

The canonical instant form is exactly:

```text
YYYY-MM-DDTHH:MM:SS[.fff]Z
```

- The year is exactly four digits. An expanded, signed, or negative year MUST be
  rejected.
- The date/time separator is the uppercase `T`; the zone designator is the
  uppercase `Z`.
- Producers MUST emit UTC. `+00:00`, any other numeric offset, and a lowercase `t`
  or `z` MUST NOT be emitted; consumers MUST accept them, because RFC 3339 permits
  each, and MUST convert to UTC before use. The space date/time separator MUST be
  rejected: it exists in RFC 3339 only by mutual agreement, which this contract
  does not grant.
- Canonical fractional precision is **milliseconds**. A producer MUST emit either
  no fractional part or a `.` followed by exactly three digits, and MUST omit the
  fractional part when it would be `000`.
- Consumers MUST accept 1 through 9 fractional digits. A `.` with no following
  digit, or more than 9 digits, MUST be rejected.
- A `60` seconds field MUST be rejected. No target type below represents a leap
  second.

Narrowing an instant's precision — a producer emitting from a sub-millisecond clock,
or a consumer loading into a narrower type — MUST truncate toward negative infinity,
that is toward the past. Round-to-nearest and round-half-up MUST NOT be used: they
are not monotone at a boundary, so two peers would disagree about ordering. Excess
precision is never itself grounds for rejection; only a grammar violation is.
Equality and ordering MUST be evaluated on the truncated value.

### Fixed durations

A wire duration is a fixed quantity of elapsed time. This is the complete accepted
grammar; nothing outside it is a valid wire duration:

```text
duration = [ "-" ] "P" [ D "D" ] [ "T" [ H "H" ] [ M "M" ] [ S [ "." f ] "S" ] ]
D H M S  = 1*DIGIT   ; base 10, no leading "+", no insignificant leading zero
f        = 1*3DIGIT  ; milliseconds
```

- At least one component MUST be present. A bare `P`, and a `T` with no following
  component, MUST be rejected.
- Each designator MAY appear at most once, and only in the order shown.
- A fraction MAY appear only on the seconds component, uses `.` as its decimal
  separator, and carries 1 through 3 digits. `,` MUST NOT be used.
- One leading `-` negates the whole value. A per-component sign MUST be rejected.
- Designators are uppercase; lowercase input MUST be rejected.
- Consumers MUST accept unnormalized components such as `PT90M`. Producers MUST
  emit the normalized canonical form: hours below 24, minutes below 60, seconds
  below 60, only nonzero components, and the shortest fraction with no trailing
  zeroes. Canonical zero is `PT0S`; negative zero MUST NOT be emitted.
- Total magnitude MUST NOT exceed `9223372036854` milliseconds, roughly 106 751
  days or 292 years — the largest span `time.Duration` holds losslessly. A longer
  value MUST be rejected, never saturated.

**Calendar units are excluded.** The `Y` year designator, the `M` month designator
in the date position, and the `W` week designator MUST be rejected. A month and a
year are not fixed quantities of elapsed time, so neither maps losslessly onto any
target type below; `W` is excluded so that one fixed span has exactly one wire
spelling, which producers write in days. A contract that needs calendar arithmetic
MUST introduce a separately named calendar-period type carried in its own field,
and MUST NOT widen this grammar. This version defines no such type, so no wire
field currently carries one.

Milliseconds is the deliberate closed choice of precision: it is the finest
precision that all four language mappings below represent exactly, including a
TypeScript millisecond `number`.

## Numeric values

JSON numbers MAY carry integers only within the inclusive IEEE-754 safe-integer
range `[-9007199254740991, 9007199254740991]`. Integers outside that range MUST
be decimal strings with an optional leading minus and no exponent, leading plus,
or insignificant leading zeroes.

Money and arbitrary-precision decimal values MUST be decimal strings. They MUST
NOT be encoded as JSON floating-point numbers. The owning domain schema defines
scale and rounding; a codec MUST preserve the exact string value until it reaches
the language's decimal type.

| Wire concept  | TypeScript                                                | C#                                              | Go                                            | Dart                                           |
| ------------- | --------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| Date          | validated ISO string or a date-only library type          | `DateOnly`                                      | validated string or date-only value           | validated string or date-only value            |
| Time          | validated ISO string or a time-only library type          | `TimeOnly`                                      | validated string or time-only value           | validated string or time-only value            |
| Instant       | `Temporal.Instant`-class value; serialize to UTC RFC 3339 | `DateTimeOffset`; serialize as UTC              | `time.Time`; serialize with RFC 3339          | UTC `DateTime`; serialize with an explicit `Z` |
| Duration      | millisecond `number`, or a duration library value         | `TimeSpan` (100 ns ticks)                       | `time.Duration` (1 ns)                        | `Duration` (1 µs)                              |
| Large integer | `bigint` internally, decimal string on the wire           | `long`/`BigInteger`, decimal string when unsafe | `int64`/`big.Int`, decimal string when unsafe | `int`/`BigInt`, decimal string when unsafe     |
| Money/decimal | string plus an arbitrary-precision decimal library        | `decimal`                                       | arbitrary-precision decimal package           | `Decimal`                                      |
| Time zone     | IANA identifier string                                    | IANA identifier string                          | `time.Location` loaded by IANA name           | IANA identifier string                         |

Language codecs MUST validate before conversion and MUST return a typed problem
for invalid input. They MUST NOT fall back to locale parsing.

Every duration codec MUST implement the grammar above directly. In particular:

- A generic `xs:duration` parser MUST NOT be used. `xs:duration` admits calendar
  months and years and approximates them, which silently reverses the exclusion
  above.
- Go's `time.ParseDuration` MUST NOT be used for wire values: it parses the Go
  spelling such as `1h30m`, not ISO 8601.
- Dart's `Duration` carries no built-in ISO 8601 codec; the owning library MUST
  supply one.

### Temporal vectors

Every family codec MUST agree on these vectors. `canonical` is what a producer
emits; `accepted` MUST parse but MUST NOT be emitted; `rejected` MUST yield a typed
problem.

| Duration vector     | Verdict   | Reason                                     |
| ------------------- | --------- | ------------------------------------------ |
| `PT0S`              | canonical | the canonical zero                         |
| `PT10S`             | canonical | —                                          |
| `PT0.001S`          | canonical | one millisecond, the finest wire precision |
| `P1DT2H3M4.5S`      | canonical | every designator, shortest fraction        |
| `PT23H59M59.999S`   | canonical | three fractional digits, the maximum       |
| `-PT30M`            | canonical | one leading sign negates the whole value   |
| `PT4.500S`          | accepted  | trailing fraction zeroes; emit `PT4.5S`    |
| `PT90M`             | accepted  | unnormalized; emit `PT1H30M`               |
| `P1Y`               | rejected  | calendar year                              |
| `P1M`               | rejected  | calendar month                             |
| `P1Y2M3D`           | rejected  | calendar year and month                    |
| `P2W`               | rejected  | week designator; write `P14D`              |
| `PT1,5S`            | rejected  | comma decimal separator                    |
| `PT0.0001S`         | rejected  | four fractional digits                     |
| `P1D2H`             | rejected  | time components without `T`                |
| `PT`                | rejected  | `T` with no component                      |
| `P`                 | rejected  | no component                               |
| `P-1D`              | rejected  | per-component sign                         |
| `PT05S`             | rejected  | insignificant leading zero                 |
| `pt10s`             | rejected  | lowercase designators                      |
| `PT9223372036.855S` | rejected  | one millisecond past the magnitude bound   |

| Instant vector                    | Verdict   | Reason                                       |
| --------------------------------- | --------- | -------------------------------------------- |
| `2026-07-31T09:15:30Z`            | canonical | whole second, no fractional part             |
| `2026-07-31T09:15:30.123Z`        | canonical | exactly three fractional digits              |
| `2026-07-31T09:15:30.000Z`        | accepted  | emit `2026-07-31T09:15:30Z`                  |
| `2026-07-31T09:15:30+00:00`       | accepted  | convert to UTC and emit `Z`                  |
| `2026-07-31t09:15:30z`            | accepted  | lowercase designators                        |
| `2026-07-31T09:15:30.1239Z`       | accepted  | truncates to `.123`, never `.124`            |
| `2026-07-31T09:15:30.123456789Z`  | accepted  | nine digits, the maximum; truncate to `.123` |
| `2026-07-31T09:15:30`             | rejected  | no offset, so not an instant                 |
| `2026-07-31 09:15:30Z`            | rejected  | space date/time separator                    |
| `2026-07-31T09:15:30.Z`           | rejected  | `.` with no digit                            |
| `2026-07-31T09:15:30.1234567891Z` | rejected  | ten fractional digits                        |
| `2026-07-31T09:15:60Z`            | rejected  | leap second                                  |
| `2026-13-01T00:00:00Z`            | rejected  | month out of range                           |
| `+2026-07-31T09:15:30Z`           | rejected  | expanded year                                |

## JSON object rules

- JSON member names are case-sensitive on the wire.
- Contract identifiers use lowercase `snake_case` unless a page defines a fixed
  field name.
- A producer MUST NOT emit `NaN`, positive or negative infinity, or an
  implementation-specific date object.
- A consumer MUST distinguish an omitted member from an explicit `null` whenever
  the schema distinguishes them.
- UTF-8 is the required JSON encoding.

## Migration kill list

The following representations are legacy display formats and MUST be removed from
service-boundary codecs:

| Seed surface                                    | Legacy form                                                                        | Required migration                                                        |
| ----------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `nitroso/helium/src/util/zinc_date.ts`          | `ZincDate` with `DD-MM-YYYY`                                                       | Parse or emit `YYYY-MM-DD`; keep presentation formatting in UI-only code  |
| `nitroso/argon/src/lib/utility.ts` date helpers | `formatDate`, `formatDateTime`, or `formatRelativeDate` used on the wire           | Keep helpers display-only and serialize the underlying ISO/RFC 3339 value |
| Any locale formatter                            | Locale-dependent date, time, number, or decimal string crossing a service boundary | Replace with the fixed representations in this page                       |

A migration is complete only when the producer emits the canonical value and a
consumer-side negative fixture refuses the retired form for the current contract
version.
