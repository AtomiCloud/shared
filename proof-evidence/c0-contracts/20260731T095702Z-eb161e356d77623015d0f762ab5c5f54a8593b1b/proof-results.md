# c0-contracts proof results

## S30 classification

`c0-contracts` is a reference/contract/spec-only node under S30, the
materialized-product boundary in `rules/PROBES.md`. It ships normative Markdown,
not a template/sample, materialized library, CLI, operator, GitOps product, or
concrete chart instance. Therefore it has no CyanPrint probe matrix, product test
pyramid, registry publication, or dummy executable proof. No additive-payload or
multi-parent modifier applies.

Applicable proof is the goal-defined OpenTelemetry binding spike plus static
document validation, formatter/hooks, source-premise checks, and the adherence
review.

## Contract gate — healthy arm

Working directory:
`/home/kirin/.kteam/ms8q6o2u-c2aae6d9/worktrees/shared-c0-contracts-g5`

```sh
direnv exec . bun /home/kirin/.kteam/ms8q6o2u-c2aae6d9/artifacts/contract-gate.ts docs/standards/contracts
```

Exit status: `0`

```text
subjects=17 root=/home/kirin/.kteam/ms8q6o2u-c2aae6d9/worktrees/shared-c0-contracts-g5/docs/standards/contracts
verdict=accepted files=17 local-links=resolved required-facts=present
```

The gate asserts the exact 17-file inventory, frontmatter, one H1 per page,
normative language, no open markers, required contract facts, all local Markdown
links, and complete index navigation.

## Contract gate — refusal arm

`docs/standards/contracts/otel.md` was temporarily changed from the required
`OTEL_SDK_DISABLED=true` precedence rule to the wrong value
`OTEL_SDK_DISABLED=false`. The file remained present and parseable. The same gate
then produced:

Exit status: `1`

```text
subjects=17 root=/home/kirin/.kteam/ms8q6o2u-c2aae6d9/worktrees/shared-c0-contracts-g5/docs/standards/contracts
FAIL otel.md: required fact missing: /OTEL_SDK_DISABLED=true/
verdict=refused failures=1
```

The sabotage was reversed. The file's SHA-256 was identical before and after:

```text
b2463fb976e79622a1971b87a3ab1c32cd4df4a13241587ca8e3d53c20b4fe6f  docs/standards/contracts/otel.md
```

The healthy arm then passed again with the accepted result above. This proves the
gate distinguishes the intended semantic fact rather than merely file presence
or parseability.

Treefmt supplied a second refusal observation: against the malformed initial
OpenTelemetry migration table it changed `otel.md` and exited `1` under
`--fail-on-change`; after canonicalization the immediate repeat exited `0`.

## Goal-defined OpenTelemetry binding spike

All source and the shared canonical input are preserved at
`/home/kirin/.kteam/ms8q6o2u-c2aae6d9/artifacts/otel-spike/`.

### .NET Options

Executed through the zinc `ci` Nix shell:

```sh
dotnet run --project OtelSpike.csproj -- ../otel.yaml
```

Exit status: `0`

```text
WARNING: git-hooks.nix: .git not found; skipping installation.
dotnet-options=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
```

The spike uses `Host.CreateApplicationBuilder`, `AddYamlFile`, `AddOptions`,
`Bind`, and `IOptions<T>` with nested zinc-style Options classes. It asserts the
signal and exporter booleans, headers, interval, sampler, protocol, endpoint, and
timeout.

### Bun / helium loader stack

```sh
bun run index.ts ../otel.yaml
```

Exit status: `0`

```text
helium-loader-stack=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
```

The spike uses helium's actual loader technologies: `js-yaml`,
`class-transformer`, and `class-validator` with nested transformation and
validation.

### Go / tin loader stack

Executed through the tin `ci` Nix shell:

```sh
go run . ../otel.yaml
```

Exit status: `0`

```text
evaluation warning: The option `settings.treefmt.package' defined in `<unknown-file>' has been renamed to `hooks.treefmt.package'.
WARNING: git-hooks.nix: .git not found; skipping installation.
tin-loader-stack=accepted signals=logs,metrics,traces protocol=http/protobuf endpoint=http://collector:4318 timeout=PT10S
```

The spike uses tin's actual Viper/mapstructure decoder with typed nested structs.

## Repository static validation

Bound to reviewed revision `eb161e356d77623015d0f762ab5c5f54a8593b1b`:

```sh
direnv exec . pre-commit run --all-files
```

Exit status: `0`

```text
Biome Lint...............................................................Passed
Enforce Shell Script executable..........................................Passed
Secrets Scanning.........................................................Passed
Secrets Scanning (Staged files)..........................................Passed
Shell Check..............................................................Passed
treefmt..................................................................Passed
```

```sh
direnv exec . git diff origin/main...HEAD --check
```

Exit status: `0`; complete result: no output.

## Ownership and premise validation

The mandatory unanchored ownership-marker method was positive-controlled by
temporarily inserting one marker into the tracked `index.md`:

```sh
direnv exec . git grep '#### source:'
```

Exit status: `0`

```text
docs/standards/contracts/index.md:#### source: positive-control-only
```

After byte-identical restoration, the same command exited `1` with no output,
meaning no live ownership marker remained. `index.md` had the same SHA-256 before
and after:

```text
5d17543f6dee51e9f2f4d199794bc2fe0624c814ec6daf84bb04b805ae745a23  docs/standards/contracts/index.md
```

`git log --diff-filter=A` binds all 17 contract pages to
`74ed94b71792cbca71b99064d52f652bb936732b` and the Rule 5 record to
`eb161e356d77623015d0f762ab5c5f54a8593b1b`. `UPSTREAM-CHANGES.md` classifies
every product documentation file and records `No upstream-owned defects found.`

The source premises were read at these revisions:

| Seed repository  | Revision                                   | Checked source                                                                                                                                           |
| ---------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `alcohol/argon`  | `6ee7f22f85109fde2af095a99d92aa187aca134f` | `.github/workflows/⚡reusable-upload.yaml` and `next.config.ts`: the Faro build key is injected at the build/upload boundary and used as plugin `apiKey` |
| `nitroso/helium` | `62a17b1d86d42ee9a17faf52138f327f1598018b` | `src/system/loader.ts` and `src/config/otel/**`: YAML/class-transformer/class-validator loading with legacy `logging`/`trace` names and `use` selectors  |
| `nitroso/tin`    | `cf2ea6c14b7418131a1396712032080cfd4dc11f` | `system/config/loader.go`, `system/config/model.go`, and telemetry setup: Viper/mapstructure loading with legacy singular signals and `ExporterType`     |
| `alcohol/zinc`   | `7f95fa3df4aa63751bb940beed9809bb2d51e010` | `App/StartUp/Options/{Logging,Metrics,Traces}/` and `App/Utility/Utils.cs`: nested Options exporter shape, `Otlp.Enabled`, and `BindConfiguration`       |

## Out-of-repository scope observation

A read-only Diene audit found three of 42 `goals/lib/*.md` files without a C0
reference (`bun-e2e.md`, `bun-problems.md`, and `go-interfaces.md`) and no file
named `REFERENCE-REPOSITORIES.md` in that workspace. The generation owns the
`AtomiCloud/shared` product and proof records, not those Diene goal files; the
observation was reported to the coordinator rather than silently edited across
repository scope. It is not represented as a green result.
