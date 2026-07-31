---
id: contracts-results
title: Result semantics
---

# Result semantics

Languages keep their idiomatic control-flow APIs. C0 aligns observable success,
failure, and problem conversion; it does not force identical method names.

## Common laws

- A success carries exactly one value, including an explicit unit value where a
  language needs one.
- A failure carries exactly one typed error. Expected domain failures MUST NOT be
  represented by a thrown exception at an asynchronous boundary.
- `map` changes only the success value. `mapError` changes only the error.
- `andThen`/bind invokes the next computation only for a success.
- `match`/fold handles both cases and returns one common result type.
- Error-to-problem conversion follows the [problem contract](problems.md) and is
  the shared semantic anchor.

## Language mapping

| Meaning        | TypeScript/Bun                              | C#/.NET                                      | Go                                          | Dart                                   |
| -------------- | ------------------------------------------- | -------------------------------------------- | ------------------------------------------- | -------------------------------------- |
| Container      | Async-native `Result<T, E>` and `Option<T>` | CSharp-Result-style `Result<T, E>`           | No monad; `(T, error)`                      | Sealed `Result<T>`                     |
| Map success    | `map`                                       | Idiomatic result `Map`                       | Transform after `err == nil`                | `map`                                  |
| Map failure    | `mapErr`                                    | Idiomatic result error map                   | Wrap/translate the returned error           | `mapError`                             |
| Chain          | `andThen`                                   | Idiomatic bind/then                          | Early-return on non-nil error               | `andThen`                              |
| Fold           | `match`                                     | Idiomatic `Match`                            | Type switch / `errors.Is` or `errors.As`    | `match`                                |
| Optional value | `Option<T>`                                 | Nullable/option type chosen by the API       | `(T, bool)` where absence is not an error   | Nullable/option type chosen by the API |
| Public failure | Convert `E` to a typed Problem              | Convert `E` to a typed Problem Details value | Problem-typed error implements the contract | Convert failure to a typed Problem     |

C# naming remains .NET-idiomatic; source-level TypeScript parity is explicitly not
a goal. Go MUST NOT add a monad merely to resemble the other families.

## Wire boundary

`Result` is an in-process control-flow type, not an HTTP envelope. HTTP success
uses the endpoint's declared response schema; HTTP failure uses RFC 9457. A
`ResultSerial` transport is permitted only where a non-HTTP protocol explicitly
declares a versioned `ResultSerial` schema. Its JSON value is exactly one of:

```json
{ "success": <T> }
```

```json
{ "error": <E> }
```

For `Result<Unit, E>`, the only success representation is `{ "success": null }`:
`null` is the explicit Unit payload. A decoder MUST require a JSON object with
exactly one member named `success` or `error`, then validate that member's value
against the declared `T` or `E` schema. It MUST reject objects containing both
members, neither member (including `{}`), an unknown member, or a Unit success
payload other than `null`. Stack traces and implementation exception names MUST
NOT cross the wire.

## Migration

Family libraries MUST map their existing combinators to these laws and add negative
tests for branch confusion. Renaming an idiomatic C# or Go surface solely to match
TypeScript is not a migration requirement.
