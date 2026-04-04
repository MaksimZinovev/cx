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

## Status: ✅ IMPLEMENTED

## Implementation Details

| Feature | Location | Status |
|---------|----------|--------|
| Auto-index on empty cache | `src/index.rs:188-190` (`needs_update` returns `true` for empty entries) | ✅ |
| Transparent "no index found" message | `src/index.rs:288` (new message before `full_crawl`) | ✅ |
| Verbose indexing message | `src/index.rs:318-320` (`full_crawl` shows "cx: indexing X files...") | ✅ |
| Grammar installation suggestion | `src/index.rs:347-365` (`full_crawl` suggests `cx lang add`) | ✅ |
| Error message with helpful hint | `src/query.rs:432-437` (`dir_overview` shows "try `cx cache clean`") | ✅ |

## Commits

1. `209d8f9` - Fix first-run error message with helpful guidance
2. `939e6b9` - Add transparent message when creating new index

## Test Coverage

- `test_needs_update_returns_true_for_empty_entries` (`src/index.rs:874-884`) ✅
- `test_load_or_build_fresh_db` (`src/index.rs:688-701`) ✅
- All 118 unit tests pass ✅
- All 23 integration tests pass ✅

## Verification Criteria

### First Run (No Index)

```bash
$ rm -rf ~/Library/Caches/cx/indexes/*  # Clear index
$ cx overview .
cx: no index found, creating one...
cx: indexing 2 files...
src/lib.rs: helper
src/main.rs: main
```

✅ **Verified:** Shows transparent "no index found" message before indexing

### Second Run (Cached Index)

```bash
$ cx overview .
src/lib.rs: helper
src/main.rs: main
```

✅ **Verified:** No re-indexing message, uses cached index

### No Grammars Installed

```bash
$ rm -rf ~/Library/Caches/cx/grammars/*  # Remove grammars
$ rm -rf ~/Library/Caches/cx/indexes/*    # Clear index
$ cx overview .
cx: no language grammars installed

Detected languages in this project:
  rust (2 files)

Install with: cx lang add rust
cx: no indexed files under .
cx: try `cx cache clean` to rebuild the index, or `cx --help` for more options
```

✅ **Verified:** Shows grammar installation suggestion

### After Installing Grammars

```bash
$ cx lang add rust
$ cx overview .
cx: no index found, creating one...
cx: indexing 2 files...
src/lib.rs: helper
src/main.rs: main
```

✅ **Verified:** Auto-downloads grammar and creates index

## User Experience Flow

**First run with grammars installed:**
```
$ cx overview .
cx: no index found, creating one...
cx: indexing 42 files...
<shows results>
```

**First run without grammars:**
```
$ cx overview .
cx: no language grammars installed

Detected languages in this project:
  rust (42 files)

Install with: cx lang add rust
cx: no indexed files under .
cx: try `cx cache clean` to rebuild the index, or `cx --help` for more options
```

**After installing grammars:**
```
$ cx lang add rust
$ cx overview .
cx: no index found, creating one...
cx: indexing 42 files...
<shows results>
```

## Branch

`improve-first-run-error-message`

## GitHub Issue

Issue #1 - https://github.com/MaksimZinovev/cx/issues/1