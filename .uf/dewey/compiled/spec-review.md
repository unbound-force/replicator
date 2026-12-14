---
topic: spec-review
tier: draft
compiled_at: 2026-12-14T11:12:58Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - spec-review-20261026T204004-jay-flowers
  - spec-review-20261026T204005-jay-flowers
  - spec-review-20261026T230312-jay-flowers
---

# spec-review

## Map every spec scenario to a verifying task

Before approving an OpenSpec change, map every scenario in the spec delta to a named verifying task [spec-review-20261026T204004-jay-flowers]. Test flag combinations explicitly when the spec defines precedence: separate tests for `--force` and `--skip-existing` can both pass even if `if force { Sync } else if skip { Skip }` incorrectly lets `--force` win [spec-review-20261026T204004-jay-flowers]. In iteration 2 of `openspec/changes/init-smart-sync`, `tasks.md` section 2.1 named four tests, but none exercised the “Combined flags — skip-existing wins” scenario [spec-review-20261026T204004-jay-flowers].

## Cover every restatement of superseded behavior

When writing or reviewing a Speckit supersession task, search the old spec for every restatement of the behavior, including functional requirements, user-story acceptance scenarios, and edge-case notes [spec-review-20261026T204005-jay-flowers]. In replicator’s `specs/003-rename-terminology/spec.md`, the old init skip-without-force behavior appeared at lines 38, 39, 78, and 100; annotating only `FR-011` at line 100 would leave three statements that contradict the new default [spec-review-20261026T204005-jay-flowers].

## Verify recorded findings against the final artifacts

During final verification, re-read every learning filed against the change, reopen each artifact it names, and confirm directly that the defect was fixed [spec-review-20261026T230312-jay-flowers]. In replicator’s `openspec/changes/init-smart-sync`, a review learning flagged the “Machine-parseable result” scenario in `spec.md` because “the CLI renders it with a distinct style” contradicted design D3’s reuse of the warning style, but the final `spec.md` still contained the original wording [spec-review-20261026T230312-jay-flowers].
