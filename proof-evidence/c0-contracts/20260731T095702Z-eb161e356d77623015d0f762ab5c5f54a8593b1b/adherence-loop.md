# c0-contracts adherence loop

## Review subject and law

- Full tree revision: `eb161e356d77623015d0f762ab5c5f54a8593b1b`
- Reviewer: OpenAI GPT-5.6-sol
- Reviewed law: all numbered rules and applicable safety clauses in
  `rules/AUTHORING-RULES.md` and `rules/IMPLEMENTATION-RULES.md`, with S30 from
  `rules/PROBES.md` and evidence discipline from
  `rules/VERIFICATION-RULES.md`
- Product scope: `UPSTREAM-CHANGES.md` and the 17 pages under
  `docs/standards/contracts/`

## Writer hardening before the formal pass

These findings were found and resolved during writer audit before the formal
GPT-5.6-sol adherence iteration began. They therefore did not trigger the
formal-loop Opus 5 fixer step.

| Finding                                                                                                     | Disposition                                                                                       | Changed paths                                             | Verification                                              |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| Checker could not observe a wrapped placeholder sentence or the canonical onboarding method/path wording    | Made both normative facts explicit                                                                | `deeplinks.md`, `onboarding.md`                           | Contract gate accepted all 17 pages                       |
| OpenTelemetry migration table contained an unescaped selector pipe and rendered with the wrong column count | Rewrote the retired selector as prose values                                                      | `otel.md`                                                 | treefmt canonicalized the table and then passed           |
| Android carrier wording omitted percent-encoding                                                            | Required the canonical carrier as the percent-encoded `app_handoff` value                         | `app-handoff.md`                                          | Manual goal comparison and contract gate passed           |
| Webhook timestamp and consumer idempotency were underspecified                                              | Added unsigned base-10 whole-second timestamp semantics and a MUST-level handler idempotency rule | `webhooks.md`                                             | Manual goal comparison and contract gate passed           |
| Seed evidence pointers were too broad                                                                       | Replaced them with repository-qualified paths verified against source                             | `config.md`, `otel.md`, `problems.md`, `serialization.md` | All named sources resolved and were read at recorded SHAs |
| Rule 5 ownership record was absent                                                                          | Added the separate required audit and classified every product documentation file                 | `UPSTREAM-CHANGES.md`                                     | Birth commits verified; no upstream-owned defects found   |

## Formal iteration record

| Iteration | Finding | Disposition | Changed paths | Verification                                                                                                                                           |
| --------- | ------- | ----------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1         | None    | Clean pass  | None          | Full hooks, contract gate, ownership control, goal/rules comparison, and source-premise audit were green on `eb161e356d77623015d0f762ab5c5f54a8593b1b` |

Because the formal reviewer raised no finding, the designated Opus 5 fixer was
not invoked. The loop closed after iteration 1.

## Applied rule audit

| Rule or clause                  | Applied result                                                                                                                                            |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rule 1 — ownership tags         | Positive-controlled the exact mandated `git grep '#### source:'` method; the restored product had zero hits                                               |
| Rule 2 — point at truth         | Normative lists/tables describe frozen contract behavior rather than mutable inventories; seed claims use repository-qualified, source-read paths         |
| Rule 3 — plural artifacts       | Inapplicable: the node specifies no Dockerfile or Helm chart operation                                                                                    |
| Rule 4 — bundle check           | Inapplicable: the node declares no binary or bundle                                                                                                       |
| Rule 5 — upstream test          | All product files are new and C0-owned; `UPSTREAM-CHANGES.md` classifies every one and records no upstream-owned defect                                   |
| Hook/bypass discipline          | No hook was added or skipped; both scoped hooks and the exact-revision all-files hook suite passed                                                        |
| Operational credentials         | No credential was extracted or printed; repository secret scans passed                                                                                    |
| Coupled surfaces                | Contract index/navigation, page inventory, local links, source-premise paths, and the three language binding spikes were checked together                 |
| Documentation vs implementation | Compatibility language is backed by runnable .NET/Bun/Go spikes, not the prose claim alone                                                                |
| S30 proof boundary              | Classified lawfully as contract/spec-only with static/goal validation and no invented probe matrix or product pyramid                                     |
| Verification controls           | Healthy and meaningful semantic-refusal arms both observed; sabotage restorations were hash-identical; no silent-output command was read as a green       |
| Scope and scoped commits        | Product edits stayed in the target shared worktree; commits named only owned paths; out-of-repository Diene observations were reported rather than edited |

## Final disposition

`final-clean.md` contains the verbatim clean GPT-5.6-sol pass for the same full
tree revision. No finding remains open.
