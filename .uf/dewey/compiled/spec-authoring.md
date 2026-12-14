---
topic: spec-authoring
tier: draft
compiled_at: 2026-12-14T11:12:38Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - spec-authoring-20261026T184815-jay-flowers
  - spec-authoring-20261026T204000-jay-flowers
  - spec-authoring-20261026T204002-jay-flowers
---

# spec-authoring

## Inventory documentation by workflow

When drafting an OpenSpec or Speckit change proposal in replicator, search `AGENTS.md` and `specs/` for the workflows the change modifies instead of relying on a standard list of documentation surfaces. [spec-authoring-20261026T184815-jay-flowers] Include any `AGENTS.md` section that names the changed command in the proposal’s Impact list. [spec-authoring-20261026T184815-jay-flowers] If `design.md` says a prior spec scenario is superseded, add a task to annotate the superseded requirement or explicitly record the decision to preserve historical specs as point-in-time records. [spec-authoring-20261026T184815-jay-flowers]

The `opsx/init-smart-sync` proposal listed `CHANGELOG.md`, `README.md`, the embedded `replicator-cli` skill, and the website-gate issue, but missed the “Drift Detection (Mirrored Files)” section of `AGENTS.md`, where the smart-sync default superseded the guidance that manual verification during review was the only safeguard. [spec-authoring-20261026T184815-jay-flowers] It also reversed the live `FR-011` requirement in `specs/003-rename-terminology/spec.md`—that `replicator init` MUST NOT overwrite existing agent kit files unless `--force` is passed—without adding an annotation task. [spec-authoring-20261026T184815-jay-flowers]

## Audit scenarios and existing tests

Before finalizing `tasks.md`, enumerate every `#### Scenario:` block in the change’s `spec.md` and map each one to at least one named test task. [spec-authoring-20261026T204000-jay-flowers] Check flag combinations explicitly: the `--force --skip-existing` precedence scenario in `opsx/init-smart-sync` fell between the individual flag test tasks. [spec-authoring-20261026T204000-jay-flowers]

Separately, inventory every existing test whose asserted behavior the change reverses or removes, and specify whether to rewrite, remove, or replace it at every layer where it exists, including unit and CLI tests. [spec-authoring-20261026T204000-jay-flowers] In `opsx/init-smart-sync`, task 2.1 explicitly called for rewriting the CLI tests `TestRunInit_AgentKitSkipsExisting` and `TestRunInit_ForceOverwrites`, but left their unit counterparts, `TestScaffold_SkipsExisting` and `TestScaffold_ForceOverwrites`, without a disposition. [spec-authoring-20261026T204000-jay-flowers]

## Check for duplicate issues at filing time

When `tasks.md` delegates GitHub issue filing to implementation, put the duplicate check in the task itself: run `gh issue list --repo <target> --state open --search "<keyword>"` before filing, and name adjacent open issues to cross-link. [spec-authoring-20261026T204002-jay-flowers] A review-time check cannot guarantee what will be open when the implementer files the issue. [spec-authoring-20261026T204002-jay-flowers]

In `opsx/init-smart-sync`, task 3.3 omitted the search for the Website Documentation Gate issue in `unbound-force/website`. [spec-authoring-20261026T204002-jay-flowers] The 2026-10-26 review found no duplicate, but identified website issue #231, about replicator scaffold docs, as an adjacent issue the new filing should reference. [spec-authoring-20261026T204002-jay-flowers]
