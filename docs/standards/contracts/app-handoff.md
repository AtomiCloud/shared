---
id: contracts-app-handoff
title: App-handoff contract
---

# App-handoff contract

App handoff transfers a signed-in web identity into a newly installed mobile app
through a one-time opaque nonce. C0 defines only the wire and lifecycle. The
server implementation is an enable-able auth-engine module.

The configured base path is `{mount}`, defaulting to `/app-handoff`. Mint is
`POST {mount}` and redeem is `POST {mount}/redeem`; callers MUST NOT append a
second `app-handoff` segment.

All requests and responses use `Content-Type: application/json`. Every response
MUST include `Cache-Control: no-store`.

## Mint

Mint requires the normal authenticated web bearer session and request body `{}`.
The server reads the validated OIDC `sub` and primary email; neither value is
client-supplied.

Success is `200`:

```json
{
  "nonce": "<43-character base64url value>",
  "expiresAt": "2026-07-31T09:30:00Z"
}
```

The nonce is 32 cryptographically random bytes encoded with RFC 4648 base64url
without padding. Its record is `{sub, email, expiresAt, state}` with a fixed
15-minute TTL and lifecycle `active → claimed → consumed|revoked`.

## Redeem

Redeem is unauthenticated:

```json
{
  "nonce": "<43-character base64url value>",
  "device": {
    "platform": "android",
    "appVersion": "1.2.3",
    "osVersion": "15",
    "model": "example"
  }
}
```

`device.platform` is `android` or `ios`. The other device members are optional
strings. Device data is telemetry only and MUST NOT influence identity or
authorization. Unknown top-level or device members are invalid v1 input.

Redeem performs this order exactly:

1. Atomically change one unexpired nonce from `active` to `claimed`. `claimed`
   is exclusive and never returns to `active`, including after a crash.
2. Perform exactly one `GET /api/users/{percent-encoded sub}` against Logto's
   Management API.
3. Require `200`, `isSuspended == false`, non-null `primaryEmail`, and an ASCII
   case-insensitive match between current and mint-time email.
4. Mint exactly one Logto one-time token with
   `{ "email": current.primaryEmail, "expiresIn": 120, "context": { "interactionEvent": "SignIn" } }`.
5. Persist `consumed` before returning success.

Success is `200`:

```json
{
  "token": "<Logto one-time token>",
  "email": "person@example.com",
  "expiresIn": 120
}
```

A `404`, suspension, missing or changed email, Management API failure, or Logto
mint failure moves the claimed nonce to `revoked`. A crash after claim is
fail-closed; a retry cannot mint a second token.

## No-oracle failure

Every malformed, missing, expired, replayed, concurrent, deleted, suspended,
rebound, or upstream-failed redemption returns the same RFC 9457 problem:

| Field              | Value                                     |
| ------------------ | ----------------------------------------- |
| Definition/factory | `AppHandoffExpired`                       |
| Wire ID            | `app_handoff_expired`                     |
| Status             | `410`                                     |
| Title              | `App handoff expired`                     |
| Detail             | `This app handoff is expired or invalid.` |
| Data               | `{}`                                      |

The type URI comes from the [single problem builder](problems.md). Internal logs
MAY retain a reason, but the response MUST NOT distinguish failure states.

## Carrier v1

The canonical carrier text is:

```text
atomi-app-handoff:v1:<nonce>
```

Android Play Install Referrer carries it in one
`application/x-www-form-urlencoded` field named `app_handoff`, whose value is the
percent-encoded canonical carrier. Other campaign fields MAY coexist. Zero or
duplicate `app_handoff` fields mean absent.

iOS clipboard content is the canonical carrier. ASCII leading and trailing
whitespace MAY be trimmed. The app reads it on launch without a consent tap; the
system paste banner is accepted. App Clip is not part of v1.

After capturing a syntactically valid carrier, the client marks the Install
Referrer value processed, or clears the clipboard only when it still equals the
captured text, before redemption. It MUST NOT log or persist the nonce. Invalid or
absent carrier and `AppHandoffExpired` both fall back to normal interactive login;
there is no carrier-specific retry loop.

## Language responsibilities

| Family         | Responsibility                                                             |
| -------------- | -------------------------------------------------------------------------- |
| TypeScript/Bun | Typed web mint client and, where deployed, server module adapter           |
| C#/.NET        | Auth-engine server module and typed clients                                |
| Go             | Typed server/client adapters where a Go service owns the boundary          |
| Dart           | Android/iOS carrier capture, redeem client, and interactive-login fallback |

The seconds-wide `sub`/email rebinding race after Logto mint and before hosted
consumption is accepted. There is no post-consume subject verification.

Handoff completes login only. Afterward, the standard
[multi-backend onboarding](onboarding.md) state machine runs; no handoff-specific
onboarding path exists.
