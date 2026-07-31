# c0-contracts generation 7 adherence loop

## Review subject

- Full tree revision: `60f10f55608894c6372b99eb2920de41a07b8504`
- Previous full-corpus proof:
  `20260731T095702Z-eb161e356d77623015d0f762ab5c5f54a8593b1b`
- Current review surface: the 12 contract pages changed in response to 14
  CodeRabbit threads, the proof-heading correction, and their coupled C0 goal
  clauses
- Reviewer: OpenAI GPT-5.6-sol, session `ms8svylp-4d391aa4`

## Finding dispositions

| Surface                | Disposition                                                                                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration          | Build-operation secrets remain at the Layer-C boundary but outside the persisted tree; normalized environment-name collisions refuse independently of value or host enumeration order.                |
| Deep links             | NFC, UTF-8, the exact unreserved-byte set, uppercase percent hex, literal-percent behavior, one-pass decoding, and eight shared vectors are fixed.                                                    |
| Discovery              | URLs require absolute HTTPS with no userinfo; parsed hostnames are compared by complete DNS-label suffix and one invalid URL rejects the whole document.                                              |
| Hostnames              | The ruled fixed three-base32hex-character collision suffix is retained; a second collision refuses before any external artifact is created.                                                           |
| Onboarding             | A provisional invisible row plus durable idempotent outbox/saga preserves rollback semantics without claiming a distributed transaction with Logto.                                                   |
| OpenTelemetry          | Enabled signals with every exporter off are a valid no-export state, identical across Bun, .NET, and Go, with no SDK fallback.                                                                        |
| Problems and catalog   | Both pages share the temporary uncatalogued-5xx loop and fatal client behavior. Integration review restored the goal's exact `SHOULD`, rather than silently strengthening it to `MUST`.               |
| Results                | `Result<Unit, E>` serializes success only as `{ "success": null }`; decoders require exactly one validated branch.                                                                                    |
| Temporal serialization | The fixed-duration grammar excludes calendar units, instants have millisecond canonical precision with toward-the-past truncation, and shared accept/reject vectors close the cross-language grammar. |
| Refresh tokens         | Consume-and-mint is atomic, in-flight eligibility closes at the commit, all eligible callers receive one pair, and any post-commit presentation remains theft.                                        |
| Webhooks               | Nullable provider metadata now has closed non-null schemas; HMAC operands are named and the fixed byte vector is independently reproducible.                                                          |
| Proof Markdown         | The prior `final-clean.md` now begins with one H1.                                                                                                                                                    |

## Iterations

| Iteration | Finding                                                                                                      | Resolution                                                                                                               | Verification                                                                                     |
| --------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| 1         | Six drained-generation commits were not on the remote PR head.                                               | Integrated them in a fresh generation-7 worktree without changing their commit identities.                               | Complete diff and all 14 original review threads were read.                                      |
| 2         | The healthy semantic gate refused because the problem-loop fix changed the authoritative `SHOULD` to `MUST`. | Restored `SHOULD` in both coupled pages in commit `60f10f5`.                                                             | Whole-contract gate, reviewer gate, and full hooks passed.                                       |
| 3         | The first reviewer-gate patterns were line-wrap-sensitive.                                                   | Normalized the artifact's mechanical matchers across whitespace; no product prose was changed to satisfy the instrument. | Healthy and deliberate token-rule refusal arms both produced the intended distinct verdicts.     |
| 4         | No remaining content finding.                                                                                | Clean pass.                                                                                                              | Cross-language spikes, HMAC, encoding vectors, duration bound, diff check, and all hooks passed. |

## Boundary audit

- Work stayed in `AtomiCloud/shared` C0 contract and proof paths.
- No template probe matrix or product pyramid was invented for this S30
  contract/spec-only node.
- No green was claimed from the Go run whose environment setup printed an error;
  only the later clean `#ci`-shell result is retained.
- The old revision-bound proof was preserved. This bundle supersedes it only for
  the newer reviewed content and does not rewrite historical evidence.
- Pull-request CI and thread resolution are not represented as locally complete;
  they are checked after push before mirror advancement.
