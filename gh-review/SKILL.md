---
name: gh-review
description: Review a GitHub PR or local diff for correctness, security, design, and testing issues. Includes a personal pre-PR pass for scope creep, premature abstraction, missed reuse, risky shortcuts, and weak validation. Use for code review, self-review, or PR-readiness checks.
---

# Code Review

Find defects and material design risks a reviewer can act on. Review the implementation in its actual repository context, without importing another employer's frameworks, tools, or preferences.

## Resolve scope and context

- A PR URL or number selects PR mode. Use its repository, current head revision, and actual base branch. Read the title, description, diff, relevant checks, and existing review discussion so findings account for intent and previous decisions.
- Otherwise review the user-selected files, staged changes, working tree, or branch. For branch comparisons, prefer the user's base or associated PR base; otherwise discover the repository's default branch and compare from the merge base. Do not assume `main` or `master`. If the base cannot be established, state the limited scope or ask for the missing ref.
- For a current-change review, include staged and unstaged changes and relevant untracked source files. Do not stage, reset, stash, or switch branches to obtain context. Review remote PRs without disturbing a dirty checkout; use remote reads or an isolated checkout if needed.
- Read applicable repository instructions, surrounding code, callers, data models, and tests. Follow linked issue/spec context through available tools when it is relevant. If a source is inaccessible, disclose the gap rather than infer its requirements.
- Use available GitHub connectors or an authenticated CLI. No particular ticket system, browser, MCP server, package manager, or test runner is required.

State the reviewed scope and any uncertainty that changes the review's reliability. For a large diff, identify the risk-bearing areas and disclose any unreviewed portion.

## Trace the behavior

Follow changed behavior from inputs through state and side effects to outputs. Investigate the relevant dimensions rather than forcing every change through an exhaustive checklist:

- **Correctness:** boundary values, null/omitted values, state transitions, async ordering, error propagation, cancellation, retries, and behavior promised by the change.
- **Security and data integrity:** authorization at the right boundary, tenant isolation, input/output validation, sensitive data exposure, atomic updates, idempotency, and migration compatibility.
- **Design and integration:** existing abstractions and ownership, public API compatibility, configuration drift, generated artifacts, dependency direction, and whether the new complexity is justified by current requirements. When shared behavior changes, compare validation, defaults, and outputs across supported entry points. Match generated contracts or help text to what the implementation accepts and returns.
- **Runtime behavior:** query count, payload sizes, bounded memory/concurrency, pagination, cache invalidation, and races. Explain a plausible workload and impact before treating performance as a defect.
- **UI behavior when applicable:** loading/error/empty states, stale or duplicated state, field-clearing semantics, keyboard/accessibility behavior, and consistency with the project's components and interaction patterns.
- **Test quality:** meaningful coverage of the changed behavior and likely regressions, realistic boundaries and fixtures, and assertions that can catch the suspected failure.
- **Operations when applicable:** rollout and rollback, feature flags, background work, useful failure diagnostics, and ownership conventions actually required by this project. For components that deploy independently, walk the supported rollout and rollback sequences. Check intermediate combinations of code, persisted data, and flag state.

Confirm suspicious code in its callers and contracts. Do not flag a generic pattern, a different style choice, or hypothetical scale as a bug. Preserve justified checks, abstractions, batching/sequencing, and compatibility paths.

## Verification

Use existing tests and targeted reproductions when they can confirm a finding. Prefer non-mutating checks; do not run autofix commands as part of a review. When a check necessarily generates files, inspect and report the resulting changes without discarding user work. Broaden validation only when the change or evidence calls for it. State what passed, failed, was not run, or was blocked. Check that automated findings and test results apply to the revision under review. Reproduce stale findings if they could change the conclusion, or state the gap.

## Personal pre-PR pass

For Raj's own changes or a pre-PR readiness check, apply the relevant lenses below as part of the same review. Follow suspicious patterns to their callers and behavior before reporting them.

1. **Scope and root cause.** Does every change support the request? Look for adjacent refactors, speculative features, accidental generated/config changes, and workarounds that hide the original bug. A bounded workaround can be justified; explain its constraint rather than rejecting it on wording alone.
2. **Abstraction and reuse.** Search for existing helpers, components, fixtures, and domain operations before accepting a new parallel implementation. Question wrappers, registries, optional parameters, and extension points without a current use. Keep abstractions that express a real boundary; duplication alone does not prove that two concerns should be coupled.
3. **Sources of truth and state.** Check copied configuration, derived UI state, duplicated business rules, and unclear ownership. Verify null/omission semantics, state transitions, relationship cardinality, and lifecycle cleanup against actual requirements. Do not prescribe enums, cardinality, or state libraries without that evidence.
4. **Shortcuts around invariants.** Investigate authorization bypasses, tenant scope, type suppressions, broad exception handlers, and fallback success paths. Check validation at external boundaries, including model-generated output. A type assertion, local import, or defensive check is a cue to investigate, not automatically a defect.
5. **Names and placement.** Can a caller tell what a helper owns and which side effects it has? Keep domain-specific behavior in its owning module and follow the project's naming and UI conventions. Avoid cosmetic renaming unrelated to comprehension or correctness.
6. **Scale and concurrency.** For collection processing, check bounded memory, pagination, query count, idempotency, and races. Prefer existing batch operations when appropriate; avoid turning sequential work into unbounded concurrency by default.
7. **Proof of behavior.** Do tests exercise the changed logic and likely failure case rather than mocks or implementation structure? For bug fixes, look for a useful regression case. Reuse fixtures and test helpers when they improve coverage. Do not require a new test merely because a file was touched. Use the normal entry point to verify the resulting output or side effect. For changed batching or retry behavior, use distinguishable items and a representative partial failure when applicable.

Reuse the scope, context, and verification already gathered. Deduplicate overlapping findings and produce one report; do not repeat the general review or rerun still-applicable checks.

## Findings

Lead with supported, actionable findings in priority order. Each should contain:

- A short title and a precise current file/line location.
- The concrete input, state, or execution path that triggers the problem.
- The impact and the evidence or reasoning that establishes it.
- A proportionate suggested fix; identify assumptions when they remain unresolved.

Distinguish blocking defects from optional design suggestions. Keep one concern per finding and omit unsupported nits. If there are no supported findings, say so, then identify residual risks and validation gaps. For a readiness check, also verify that the PR description matches the final diff and contains evidence needed to assess it. Follow the project's actual ticket, media, and template requirements. A readiness assessment is advisory; it is not a submitted GitHub approval.

## Side effects

Review-only requests do not authorize source edits, commits, pushes, ticket creation, or posting/submitting GitHub reviews. Draft feedback in chat unless posting was explicitly authorized. If the user asks for fixes or posting, carry out that scoped action within existing authorization and validate the result. Do not require a second approval merely because this skill is in use.
