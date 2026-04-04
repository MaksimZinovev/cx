# Task: Integrate Cache Status with Index Command

## Objective

Make `cx cache status` show when the index was last built and suggest `cx index` when the cache is stale or empty, creating a cohesive user experience between these related commands.

## Context

**Current state:** Plans exist separately for `cache status` and `index` commands, but they don't reference each other.

**Desired state:** `cx cache status` shows last index time and recommends actions (e.g., "cache is 2 days old — run `cx index` to refresh").

**Note:** This is a small, focused task — only the integration between status and index, not implementing either from scratch.

## Clarifying Questions

1. **What staleness threshold should trigger a suggestion?**
   - Option A: Any non-empty cache age (always show when last indexed)
   - Option B: Only if older than N hours/days (configurable)
   - Option C: Compare with file modification times (detect actual changes)

2. **What should `cx cache status` output format look like?**
   - Option A: Single line: "Index: 42 files, 128 symbols (last updated: 2 hours ago)"
   - Option B: Multi-line with details (files, symbols, languages, age)
   - Option C: JSON format for `--json` flag, human-readable otherwise

3. **Should status command suggest `cx index` or `cx cache clean`?**
   - Option A: Suggest `cx index` (new explicit command)
   - Option B: Suggest `cx cache clean` (existing behavior)
   - Option C: Suggest both with explanation of difference

## Implementation Plan

- [ ] Add timestamp field to index metadata (when last indexed)
- [ ] Modify `cx cache status` to display last index time
- [ ] Add staleness detection logic (compare with file mtimes or age threshold)
- [ ] Include suggestion to run `cx index` when cache is stale
- [ ] Add test for status command with various cache states

## Verification Criteria

- [ ] `cx cache status` shows last index timestamp
- [ ] Stale or empty cache triggers suggestion to run `cx index`
- [ ] Fresh cache shows "cache is up to date" message
- [ ] Test suite passes