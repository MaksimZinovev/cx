# Task: Auto-Index on First Run

## Objective

Eliminate the "no indexed files" error entirely by automatically triggering indexing when a user runs any query command on a fresh project (empty or non-existent cache).

## Context

**Current behavior:** First-time users see "cx: no indexed files" with a hint to run `cx cache clean`.

**Desired behavior:** First command on a fresh project auto-indexes silently, then executes the query.

**Note:** This is a small, focused task — only handle the auto-index trigger, not progress display or other features.

## Clarifying Questions

1. **Which commands should trigger auto-index?**
   - Option A: Only `overview`, `symbols`, `definition`, `references` (query commands)
   - Option B: All commands that need the index (includes `cache path`)
   - Option C: Only `overview` (the most common entry point)
   - ANSWER: B

2. **Should auto-index show a message?**
   - Option A: Silent (just works)
   - Option B: One-line "cx: indexing..." message
   - Option C: Verbose with file count
   - ANSWER: C

3. **What if auto-index fails (e.g., no grammars installed)?**
   - Option A: Show existing grammar detection error
   - Option B: Show error + suggest `cx lang add <language>`
   - Option C: Fall back to current "no indexed files" message
   - ANSWER: B

## Implementation Plan

- [ ] Modify `Index::load_or_build` in `src/index.rs` to detect empty cache
- [ ] Add auto-index logic before query execution in `src/main.rs`
- [ ] Ensure auto-index only triggers once per session/project
- [ ] Add test for first-run auto-index behavior
- [ ] Update error handling for auto-index failures

## Verification Criteria

- [ ] `cx overview .` on fresh project auto-indexes and shows results
- [ ] No "no indexed files" error on first run
- [ ] Test suite passes
- [ ] Existing `cx cache clean` workflow still works
