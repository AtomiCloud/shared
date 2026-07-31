---
id: contracts-sit-conventions
title: Message-journey SIT conventions
---

# Message-journey SIT conventions

Consumer system-integration tests use the environment name `sit`. Bun and Go
consumers share one fixture meaning; language helpers MUST NOT redefine it.

## Fixture shape

```json
{
  "version": 1,
  "journeyId": "message_consumed",
  "stream": "sit:messages",
  "group": "sit-consumer",
  "input": {
    "id": "fixture-001",
    "payload": {}
  },
  "expect": {
    "sideEffect": {
      "kind": "record",
      "key": "fixture-001"
    },
    "acknowledged": true
  }
}
```

`version`, `journeyId`, `stream`, `group`, `input`, and `expect` are required.
Journey IDs are lowercase `snake_case`. Fixture IDs are unique per invocation so
parallel or retried external runs cannot share state.

## Journey

1. Start the compiled consumer artifact in `sit` configuration against its minted
   Castform allocation.
2. Add the fixture input to the declared stream through the real producer path.
3. Observe the declared domain side effect.
4. Observe the consumer-group acknowledgement for the same input.
5. Fail if acknowledgement occurs without the side effect, the side effect occurs
   without acknowledgement, or either observation belongs to another fixture ID.

The test MUST assert artifacts, not only process exit codes. It MUST retain enough
input, output, and stream identity to diagnose a failure without logging secrets.
Teardown runs in `finally`/defer and reports its own errors.

The Bun `diene.e2e` package ships composition helpers only. Consumers own their
domain fixture and assertions. Go consumers use equivalent native helpers; neither
family may fork the fixture semantics.

## Required negative arm

The message-journey gate has a healthy baseline and one meaningful fault that
breaks the consumer handler while leaving setup and the producer path intact. The
gate must fail because the expected side effect/acknowledgement relation is broken,
not because the fixture cannot parse or the environment cannot start.
