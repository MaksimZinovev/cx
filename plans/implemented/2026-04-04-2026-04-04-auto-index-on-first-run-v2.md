# Task: Auto-Index on First Run

## Objective

Eliminate the "no indexed files" error entirely by automatically triggering indexing when a user runs any query command on a fresh project (empty or non-existent cache).

## Context

**Current behavior:** First-time users see "cx: no indexed files" with a hint to run `cx cache clean`.

**Desired behavior:** First command on a fresh project auto-indexes with verbose output, then executes the query.

**Note:** This is a small, focused task — only handle the auto-index trigger, not progress display or other features.

## Decisions

1. **Which commands should trigger auto-index?** → All commands that need the index (includes `cache path`)
2. **Should auto-index show a message?** → Verbose with file count
3. **What if auto-index fails (e.g., no grammars installed)?** → Show error + suggest `cx lang add <language>`

## Implementation Plan

- [ ] Modify `Index::load_or_build` in `src/index.rs` to detect empty cache
- [ ] Add auto-index logic before query execution in `src/main.rs`
- [ ] Show verbose message: "cx: indexing X files..." during auto-index
- [ ] Ensure auto-index only triggers once per session/project
- [ ] Add test for first-run auto-index behavior
- [ ] Update error handling to suggest `cx lang add <language>` on failure

## Verification Criteria

- [ ] `cx overview .` on fresh project auto-indexes and shows results
- [ ] Auto-index displays verbose message with file count
- [ ] No "no indexed files" error on first run
- [ ] Failed auto-index shows error + `cx lang add` suggestion
- [ ] Test suite passes
- [ ] Existing `cx cache clean` workflow still works

## Branch

`auto-index-on-first-run`

## GitHub Issue

To be created manually (see commands below)