# c0-contracts generation 7 proof results

## Scope and handoff

Generation 7 inherited engine position `1.2`. Pull request 5 was green only at
the older remote head `7342d59fd143f0410c9b40a7a40bdf2b06f78691`, while six
registered generation-5 worker commits containing responses to 14 CodeRabbit
threads remained local. The drained generation-5 worktree was read-only; those
commits were integrated into a fresh generation-7 worktree.

The reviewed subject is
`60f10f55608894c6372b99eb2920de41a07b8504`. Its base is current
`origin/main` at `de22b5f8993c7f9d1dd631e90a1fc63160de537f`.

## S30 classification

`c0-contracts` is a reference/contract/spec-only node under S30 in
`rules/PROBES.md`. It carries normative Markdown, not a materialized product or
template. It therefore has no CyanPrint probe matrix, product test pyramid,
registry publication, or invented dummy executable proof. Applicable evidence is
semantic contract validation, meaningful refusal, repository hooks, concrete
cross-language binding spikes, independently computed vectors, and review.

## Whole-contract gate

The inherited semantic gate was run from the reviewed worktree:

```sh
direnv exec . bun /home/kirin/.kteam/ms8q6o2u-c2aae6d9/artifacts/contract-gate.ts docs/standards/contracts
```

Its first generation-7 healthy attempt correctly refused one authority mismatch:
the review fix had strengthened C0's explicit `SHOULD surface as a 5xx` rule to
`MUST`. Both coupled problem pages were restored to the governing `SHOULD` in
commit `60f10f55608894c6372b99eb2920de41a07b8504`. The gate then exited `0`:

```text
subjects=17 root=.../docs/standards/contracts
verdict=accepted files=17 local-links=resolved required-facts=present
```

For the refusal arm, `otel.md` remained present and parseable while
`OTEL_SDK_DISABLED=true` was temporarily changed to the wrong value `false`. The
same independently invoked gate exited `1` for the intended reason:

```text
FAIL otel.md: required fact missing: /OTEL_SDK_DISABLED=true/
verdict=refused failures=1
```

The sabotage was reversed. `otel.md` was byte-identical before and after:

```text
4c0fe10063fec145a65c649a851428fa6b16bd00370b717ac8f4fbc017a57ecf  docs/standards/contracts/otel.md
```

The healthy arm passed again.

## Reviewer-finding gate

`/home/kirin/.kteam/ms8svylp-4d391aa4/artifacts/review-gate.ts` checks the
mechanical closure facts for all 14 review threads, the old proof heading, the
published HMAC vector, and the duration bound. Its healthy result was:

```text
subjects=13 findings=14 root=.../docs/standards/contracts
verdict=accepted reviewer-findings=closed hmac=verified duration-bound=verified
```

The gate's refusal arm temporarily changed the token rule from `Eligibility
closes at the atomic rotation commit` to the unsafe opposite while leaving the
page present and parseable. It exited `1` and named exactly the missing closure
rule. Restoration returned the gate to green, and `tokens.md` was byte-identical
before and after:

```text
c7ffb6542224f74cc2317593336299ba9511da972f5fafcd3219c66ba68820e4  docs/standards/contracts/tokens.md
```

## Repository checks

The complete repository hook suite ran on the reviewed content:

```sh
direnv exec . pre-commit run --all-files
```

```text
Biome Lint...............................................................Passed
Enforce Shell Script executable..........................................Passed
Secrets Scanning.........................................................Passed
Secrets Scanning (Staged files)..........................................Passed
Shell Check..............................................................Passed
treefmt..................................................................Passed
```

`git diff --check origin/main..HEAD` also exited `0` with no output.

## Executable contract evidence

The goal-defined OpenTelemetry input was decoded through all three server-family
binding stacks:

```text
dotnet-options=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
helium-loader-stack=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
tin-loader-stack=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
```

The .NET run used alcohol/zinc's environment. The Bun spike used helium's actual
`js-yaml`, `class-transformer`, and `class-validator` dependencies. The Go spike
was run cleanly through `nix develop /home/kirin/Workspace/atomi/nitroso/tin#ci`
and its Viper/mapstructure dependencies. An earlier Go attempt whose environment
bootstrap printed an interactive secret-setup error was discarded and is not
represented as evidence.

The webhook signature was independently recomputed by Bun's `node:crypto` and by
OpenSSL. Both produced:

```text
bfbbbc378005815731f8d823f881ef8a14800613ea6217c1f0f90c13a83f4df4
```

A Bun byte-level encoder reproduced all eight shared deep-link vectors. BigInt
arithmetic established that `9223372036854` whole milliseconds fit in Go's
maximum signed nanosecond duration with `775807` ns headroom, while one more
millisecond does not.

## Result

The inherited review fixes, the authority correction, the refusal controls, the
full hooks, and the executable claims are green on the reviewed content. No local
verification finding remains open. Remote PR checks and review-thread resolution
remain mirror-stage work after this evidence bundle is committed and pushed.
