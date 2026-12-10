---
name: audit-tests
description: Judge whether tests detect real regressions. Use for focused test review, new test design, or a scoped audit of weak, brittle, or duplicate tests. Preserve independent contracts and report evidence before cleanup.
---

# Audit Tests

Review the requested test area. Identify tests to keep, delete, merge, or
improve. A code review uses the quality checks below for changed tests and
the coverage they claim; it does not start a repository-wide audit.

This skill is language-agnostic. Adapt test discovery, module boundaries, and verification commands to the repository's existing conventions.

## Core Principle

Prefer tests that protect real behavior. Remove or change tests that mainly protect implementation shape, generated text, incidental structure, or current coding choices.

A low-quality test is unlikely to catch a real bug but likely to break during valid changes.

## Test value checks

Before writing or judging a test, establish:

- The observable result or independent contract it protects.
- A plausible defect that makes the assertion fail.
- The extra risk it covers beyond existing tests. A second layer can add
  value when it exercises transport, serialization, or lifecycle behavior
  that the first layer cannot reach.
- Whether production code supplies the result. A mock, fixture, or copy of
  the implementation must not supply the behavior the test claims to prove.

A vacuous test passes even when the claimed behavior is broken. New or
changed vacuous tests are review findings and must be fixed or removed.
Adding them causes avoidable review cycles.

Check the complete test and the production path it enters. Follow setup,
calls, and assertions to the result. For a failure case, check that it reaches
the intended guard and fails for the intended reason. For a bug regression,
run it against the broken behavior, then the fix. For other new tests, use a
small, plausible temporary defect when needed to establish detection. Follow
stricter repository rules. Restore edits before running the final proof.
If a check cannot run, say what remains unverified.

One-off verification is a valid alternative when a permanent test would only
check incidental text or a one-time migration. Use a temporary script,
command, or manual check. Record the command or steps, input, commit, expected
result, and observed result so another person can repeat it. Do not check in
the helper only to fill a proof row. Retain regression tests for recurring
behavior when they add useful protection, and follow repository requirements.

## Preserve independent contracts

Source inspection, snapshots, ordering checks, and static checks are not
automatically weak. Keep them when they independently protect a public API,
wire format, generated binding, security rule, release artifact, or another
required contract. An intentional contract change may correctly break a test.
Speed and deletion count do not decide test value.

Do not add a public export, flag, or wrapper only to make a test possible when
the real entry point can test the same risk. Before removing an existing test
or support seam, inspect its callers, history, and the proof that will remain.
A failing retained test can expose a product bug; investigate before deleting.

## Workflow

1. Inspect repository structure.
   - Identify language ecosystems, package boundaries, test frameworks, and test commands.
   - In monorepos, define modules by package/workspace/app/library ownership.
   - In single projects, define modules by major source or test directories.
   - Use repository-native metadata where possible: workspaces, package manifests, build files, project files, test config, or CI config.

2. Review a bounded test area in the current session. For larger audits, split independent
   modules among read-only workers when useful. If workers are unavailable, continue locally.

3. Record which files were covered and any gaps. Inventory individual tests when requested.
4. Report actionable findings with the affected test, plausible regression, and supporting evidence.
   When workers grade tests, use one refuter per module to check proposed changes.

5. Review across modules.
   - Deduplicate tests that cover the same behavior and inputs.
   - Prefer one clear behavior-level test over several narrow implementation-detail tests.
   - Preserve coverage for important states, edge cases, regressions, contracts, security boundaries, and business requirements.

6. Propose a precise cleanup plan.
   - List tests recommended for deletion with rationale.
   - List tests to merge and identify the surviving test.
   - List tests to upgrade and the behavior/assertion change needed.
   - List repeated setup that should become shared helpers.
   - Include verification commands to run after cleanup.

7. Edit only after user approval unless the user explicitly asked for implementation.
   - Delete tests that add little or no incremental value.
   - Merge duplicate tests into the clearest surviving behavior-level case.
   - Refactor repeated setup only when it reduces real maintenance burden.
   - Avoid broad unrelated test rewrites.

## Low-Quality Test Patterns

Treat these as deletion or upgrade candidates unless there is a strong repo-specific reason:

- Tests that inspect source text, function bodies, private names, or implementation branches.
- Tests that assert generated schema shape without checking consumer-visible behavior or documented contract requirements.
- Tests that enforce dependency, version, style, or repository policy better handled by package manager config, lint, CI policy, or lockfiles.
- Snapshot tests covering broad incidental output with unclear behavioral intent.
- Tests that only assert mocks were called without validating meaningful outcomes.
- Tests that duplicate another test with the same setup, input, and assertion.
- Tests whose main value is preserving current file structure, names, ordering, or formatting.
- Tests with excessive setup for a trivial assertion.
- Tests that require frequent updates during valid product or implementation changes.
- Tests that pass because they reimplement the same logic as production code.
- Tests with broad "does not throw" assertions and no meaningful state or output validation.
- Expected values computed with the function being tested, or self-comparisons.
- Fixtures that pre-fill the state, receipt, or event the production path
  should create; assertions against a store that path never writes.
- Negative tests that fail at a different guard before reaching the claimed
  rejection, or inputs that omit a state named by the test.
- A local implementation used as proof for a separate generated or foreign
  language path that the test never calls.

These are prompts to inspect, not automatic deletion rules. Apply the
independent contract checks above before deciding.

## High-Value Test Patterns

Prefer keeping or strengthening tests that:

- Validate business rules, API contracts, user-visible behavior, persistence behavior, security boundaries, or important regressions.
- Cover failure modes, edge cases, permissions, invalid input, concurrency, recovery, or state transitions.
- Mock irrelevant dependencies while exercising the behavior under test.
- Use helpers/factories to make complex setup readable.
- Would catch a realistic bug without breaking on harmless refactors.
- Encode an explicit repo policy that is not reliably enforced elsewhere.

## Cleanup Plan Format

For each proposed deletion or merge, give the exact test, the defect it can
detect, the remaining proof (or why none is needed), relevant history, and
non-test callers of any support code to remove. Name the risk and focused
validation command. Missing evidence means `investigate`, not `delete`.
Remove unused test-only support code in the same scoped cleanup when its
callers and purpose have been checked.

## Verification

After approved edits:

- Run the narrowest relevant test command first.
- Run broader package or repo checks when deletion or merge affects shared behavior.
- Report any commands that could not be run.
- Summarize removed tests, preserved coverage, and remaining risks.

## Source

The test value and retention guidance draws on
[OpenClaw's test-audit skill](https://github.com/openclaw/openclaw/blob/main/.agents/skills/test-audit/SKILL.md).
Use this skill's repository-neutral commands and scope.
