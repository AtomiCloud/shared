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

Generated browser and mobile fixtures MUST prove that the same route and parameter
set round-trips to the same canonical URI. A generator MUST refuse ambiguous path
templates rather than selecting one by declaration order.
