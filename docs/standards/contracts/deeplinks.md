---
id: contracts-deeplinks
title: Deep-link route maps
---

# Deep-link route maps

Applications that share browser and mobile navigation MUST generate their route
types from one versioned route map. Hand-authored copies of deep-link strings in
individual applications are forbidden.

## Source shape

```yaml
version: 1
routes:
  - id: booking_details
    path: /bookings/{booking_id}
    params:
      booking_id:
        type: string
        required: true
```

Route IDs are lowercase `snake_case` and stable within a version.

Placeholder names MUST have exactly one matching parameter entry. Unknown,
duplicate, missing, or unconsumed parameters MUST be rejected by generation.

Each parameter schema declares its primitive type, requiredness, and any portable
constraints. Default values MUST be representable identically in every target
language. A breaking path or parameter change requires a new route-map version or
a new route ID; reusing an ID with incompatible meaning is forbidden.

## Generated surfaces

| Language/host      | Required output                                                           |
| ------------------ | ------------------------------------------------------------------------- |
| TypeScript/Next.js | Typed route ID union, parameter types, encoder, and decoder               |
| Dart/Flutter       | Sealed/enum route identity, parameter models, encoder, and decoder        |
| C#/.NET            | Typed route values when a server produces or validates application links  |
| Go                 | Typed route values when a service produces or validates application links |

Encoders MUST percent-encode each parameter as an individual path component.
Decoders MUST validate the canonical schema before navigation. Query strings,
fragments, and hostnames are not implicit route parameters; the source map must
declare them if a version supports them.

A generator MUST refuse ambiguous path templates rather than selecting one by
declaration order.

## Canonical component encoding

One parameter value has exactly one canonical encoding in every language. Apply
these steps in order, independently per path component:

1. Normalize the value's text to Unicode NFC.
2. Encode the normalized text as UTF-8 and apply the byte rules below to the
   resulting bytes.
3. Emit a byte unchanged when it is one of the 66 unreserved ASCII bytes `A`–`Z`,
   `a`–`z`, `0`–`9`, `-`, `.`, `_`, and `~` (RFC 3986 section 2.3).
4. Emit every other byte as `%` followed by exactly two UPPERCASE hexadecimal
   digits: `%2F`, never `%2f`.

The encoder's input is always the decoded value. An input that already contains
`%` MUST NOT be treated as pre-encoded and MUST NOT be re-encoded conditionally:
a literal `%` is an ordinary reserved byte and becomes `%25`. `/` inside a value
is data rather than a separator, so it becomes `%2F` and one parameter always
occupies exactly one path component.

Decoders reverse the transformation exactly once. A component MUST be rejected
when it contains a malformed escape, when its decoded bytes are not valid UTF-8,
or when the decoded text is not already NFC; a decoder MUST NOT silently
re-normalize a value into a different one. Both hexadecimal cases MUST decode, so
a link minted by a non-conforming producer is readable, but only the uppercase
form is ever emitted.

### Shared encoding vectors

These vectors are the cross-language fixture set for this contract. Generated
browser and mobile fixtures MUST consume them rather than restating their own, and
MUST prove that the same route and parameter set round-trips to the same canonical
URI in every target language.

| Case                  | Decoded parameter value | Canonical component         |
| --------------------- | ----------------------- | --------------------------- |
| Unreserved bytes only | `abc-123_x.y~z`         | `abc-123_x.y~z`             |
| Reserved delimiters   | `a b/c?d#e&f=g`         | `a%20b%2Fc%3Fd%23e%26f%3Dg` |
| Literal percent       | `100%`                  | `100%25`                    |
| Plus sign and space   | `a+b c`                 | `a%2Bb%20c`                 |
| Non-ASCII, Latin      | `café`                  | `caf%C3%A9`                 |
| Non-ASCII, CJK        | `東京`                  | `%E6%9D%B1%E4%BA%AC`        |
| Decomposed input, NFC | `cafe` + U+0301         | `caf%C3%A9`                 |
| Slash-only value      | `/a/b/`                 | `%2Fa%2Fb%2F`               |

The decomposed row is the normalization control: `caf` followed by `e` and
combining acute U+0301 MUST produce the same bytes as the precomposed `café` row.
