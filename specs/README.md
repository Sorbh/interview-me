# specs/

These are worked examples — real specs this skill produced for its own development, kept in the repo rather than discarded.

| Spec | Status | What it shows |
|---|---|---|
| [`spec-open-source-publish.md`](spec-open-source-publish.md) | Shipped | A short spec. Also the subject of the first live `--verify` run, so its Decisions Log carries two `Drift Accepted` rows (D11, D12) showing what reconciliation looks like after the fact |
| [`spec-verify-mode.md`](spec-verify-mode.md) | Shipped | A long one, from GitHub issue #4. 19 decisions, a risk table, and a three-milestone dependency graph |

The `.<spec-name>.interview.json` files beside them are the tracked half of each spec's state: the claim baseline, `capturedAtCommit`, the coverage map, the full Q&A log, and the accepted-drift ledger. They are committed on purpose — without them `--verify` has no baseline to diff against, and every teammate re-litigates drift that was already accepted. The regenerable `.verify-cache.json` half stays gitignored.

Reading `spec-verify-mode.md` next to `skills/interview-me/VERIFY.md` is the most direct way to see how a spec from this tool maps onto what actually got built — including the three places the implementation corrected the spec.

Your own specs do not need to live here. By default they are written next to the input file, or in the project root.
