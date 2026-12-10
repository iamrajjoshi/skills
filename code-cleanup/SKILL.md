---
name: code-cleanup
description: Clean up a specific PR or a full codebase using eight subagents, one per code-quality check. Select the scope from the user's request and preserve the eight-point checklist.
---

## Choose the scope

Select the opening sentence from the user's request, then execute the shared
request below with all eight points unchanged:

- **PR URL/number or an identified current PR:** "I want to clean up the code changed in this PR and improve code quality."
- **Full cleanup or whole codebase:** "I want to clean up my codebase and improve code quality."

For a PR, use its actual base/head diff and give every subagent that same scope;
inspect surrounding definitions and callers as needed without expanding into a
repository-wide cleanup. For a full cleanup, give every subagent the selected
repository as its scope. If neither scope can be established, ask which to use.

## Use subagents

Create eight distinct subagents, one for each numbered point. Give each the
selected scope and its point verbatim. Run them in batches when the host's
concurrency limit is lower than eight; do not merge or skip roles to fit the
limit. If subagents are unavailable, explain that the required execution mode
is unavailable instead of silently substituting a single-agent cleanup.

Coordinate file ownership or integrate proposed edits centrally so agents do
not overwrite each other's changes. Validate the combined changes with the
repository's relevant tests, type checks, and lint checks.

## Shared request

This is a complex task, so we'll need 8 subagents. Make a sub agent for each of the following:

1. Deduplicate and consolidate all code, and implement DRY where it reduces complexity
2. Find all type definitions and consolidate any that should be shared
3. Use tools like knip to find all unused code and remove, ensuring that it's actually not referenced anywhere
4. Untangle any circular dependencies, using tools like madge
5. Remove any weak types, for example 'unknown' and 'any' (and the equivalent in other languages), research what the types should be, research in the codebase and related packages to make sure that the replacements are strong types and there are no type issues
6. Remove all try catch and equivalent defensive programming if it doesn't serve a specific role of handling unknown or unsanitized input or otherwise has a reason to be there, with clear error handling and no error hiding or fallback patterns
7. Find any deprecated, legacy or fallback code, remove, and make sure all code paths are clean, concise and as singular as possible
8. Find any AI slop, stubs, larp, unnecessary comments and remove. Any comments that describe in-motion work, replacements of previous work with new work, or otherwise are not helpful should be either removed or replaced with helpful comments for a new user trying to understand the codebase-- but if you do edit, be concise
