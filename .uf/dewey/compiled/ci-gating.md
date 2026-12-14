---
topic: ci-gating
tier: draft
compiled_at: 2026-12-14T11:12:05Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - ci-gating-20261124T173559-jay-flowers
  - ci-gating-20261124T222455-jay-flowers
  - ci-gating-20261125T011402-jay-flowers
  - ci-gating-20261125T023954-jay-flowers
---

# ci-gating

## Pin the job graph and the gate logic

A CI gate’s wiring determines which jobs run, but its detection script determines whether the gate fails open or closed; a regression test that checks only dependencies, conditions, and aggregate names can miss a broken gate. [ci-gating-20261124T173559-jay-flowers, ci-gating-20261124T222455-jay-flowers]

Use section-scoped regex assertions to pin safety-critical script literals: flags such as `git diff --no-renames`, fail-closed guards such as `if ! cmd` rather than `|| true`, event short-circuits, exact path filters, and exit codes. [ci-gating-20261124T173559-jay-flowers, ci-gating-20261124T222455-jay-flowers] When a design document cites a regression test as mitigation for a named risk, verify that the test asserts the mechanism itself—for example, the path filter, not just the jobs that consume its result. [ci-gating-20261124T222455-jay-flowers] The Replicator precedent is `bump-org-infra-reviewer-pins`: its workflow regression test must match the pinned `orgInfraSHA`, and the regex must not be loosened just to make the test pass. [ci-gating-20261124T173559-jay-flowers]

## Verify that decisions reach the jobs that use them

Pin the step ID together with the job’s output mapping, the decision variable’s initialization and set-true branch, and the final write to `GITHUB_OUTPUT`. [ci-gating-20261125T011402-jay-flowers] Assert the combined failure-propagation condition as one unit, including the Boolean operator joining the `contains()` checks; separate assertions for each check won’t catch a change to that operator. [ci-gating-20261125T011402-jay-flowers]

A missing or disconnected output write can hide its own regression: the workflow edit is classified as code, but the empty output skips the build-and-test job that would run the regression test, while the `always()` aggregate can still report success. [ci-gating-20261124T222455-jay-flowers, ci-gating-20261125T011402-jay-flowers]

When an inline script has substantial decision logic, extract it and test its decision paths offline with fixtures while retaining workflow structure assertions. [ci-gating-20261124T222455-jay-flowers, ci-gating-20261125T011402-jay-flowers] Replicator’s `ci_dependencies_test.go` demonstrates this combination, with `TestCIDependenciesWorkflow_ApprovalScriptEvaluatesPolicyFixtures` as an example of decision-path coverage. [ci-gating-20261124T222455-jay-flowers, ci-gating-20261125T011402-jay-flowers]

## Keep the required aggregate complete

When an aggregate job is the single required branch-protection check, it covers only the jobs listed in its `needs`; a newly added job can fail while the required aggregate stays green. [ci-gating-20261125T023954-jay-flowers] Add a structure test that verifies `ci-ok.needs` covers every other job in the workflow, and document that every new gated job must be added to that list. [ci-gating-20261125T023954-jay-flowers]
