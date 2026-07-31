---
id: contracts-serialization
title: Serialization contract
---

# Serialization contract

All service-boundary JSON MUST use the representations below. Display formatting
is outside this contract and MUST occur only after a wire value has been parsed.

## Temporal values

| Meaning         | Wire representation                                           | Example                |
| --------------- | ------------------------------------------------------------- | ---------------------- |
| Calendar date   | ISO 8601 `YYYY-MM-DD`                                         | `2026-07-31`           |
| Wall-clock time | ISO 8601 `HH:mm:ss`                                           | `09:15:30`             |
| Instant         | RFC 3339 with an explicit offset; producers MUST emit UTC `Z` | `2026-07-31T09:15:30Z` |
| Duration        | ISO 8601 duration                                             | `PT10S`                |
| Time zone       | IANA time-zone identifier                                     | `Asia/Singapore`       |

Date and time components MUST be zero-padded. A datetime without an offset is not
an instant and MUST be rejected where an instant is required. Offsets and
abbreviations MUST NOT be used as time-zone identities.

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
| Duration      | ISO string mapped by the owning duration library          | `TimeSpan` with an ISO 8601 codec               | `time.Duration` with an ISO 8601 codec        | `Duration` with an ISO 8601 codec              |
| Large integer | `bigint` internally, decimal string on the wire           | `long`/`BigInteger`, decimal string when unsafe | `int64`/`big.Int`, decimal string when unsafe | `int`/`BigInt`, decimal string when unsafe     |
| Money/decimal | string plus an arbitrary-precision decimal library        | `decimal`                                       | arbitrary-precision decimal package           | `Decimal`                                      |
| Time zone     | IANA identifier string                                    | IANA identifier string                          | `time.Location` loaded by IANA name           | IANA identifier string                         |

Language codecs MUST validate before conversion and MUST return a typed problem
for invalid input. They MUST NOT fall back to locale parsing.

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
