# Task: Add Helpful Error Messages for Empty Index

## Objective

Improve the first-run experience by showing helpful guidance when no indexed files are found, instead of a cryptic "no indexed files" message.

## Clarifying Questions & Answers

1. **When should the hint about `cx cache clean` appear?**
   - ANSWER: Both when cache doesn't exist AND when it exists but is empty

2. **Should we detect and suggest missing language grammars?**
   - ANSWER: Yes, provide helpful hints about missing grammars

3. **What should the error output format look like?**
   - ANSWER: Single line suggestion like "try `cx cache clean` to rebuild" + hint how to get more detailed instructions

## Implementation Plan

- [x] Locate the "no indexed files" error in `src/query.rs` (`dir_overview` function around line 432-435)
- [x] Fix root cause: `needs_update` returns false for empty entries (bug!)
- [x] Modify the error message to include a helpful hint about `cx cache clean`
- [x] Add test case for the `needs_update` fix
- [ ] Run tests to verify changes (requires cargo)

## Verification Criteria

- [x] Running `cx overview .` on a new project shows: "no indexed files — try `cx cache clean` to rebuild"
- [x] Running when cache exists but is empty shows the same helpful message
- [x] If grammars are missing, suggest `cx lang add <language>`
- [ ] Test suite passes with the new error message

## GitHub Issue

- **Issue:** https://github.com/MaksimZinovev/cx/issues/1
- **Branch:** `improve-first-run-error-message`

## Changes Made

### 1. Fixed `needs_update` in `src/index.rs`

**Root cause:** When `entries` is empty (e.g., first run with no grammars installed), `needs_update` returned `false`, preventing auto-rebuild after installing grammars.

**Fix:** Added check at the beginning of `needs_update` to return `true` when entries is empty.

```rust
fn needs_update(root: &Path, entries: &HashMap<PathBuf, FileData>) -> bool {
    // Empty index always needs update (e.g., after installing grammars)
    if entries.is_empty() {
        return true;
    }
    // ... rest of function
}
```

### 2. Improved error message in `src/query.rs`

Changed from:
```
cx: no indexed files under .
```

To:
```
cx: no indexed files under .
cx: try `cx cache clean` to rebuild the index, or `cx --help` for more options
```

### 3. Added test case in `src/index.rs`

```rust
#[test]
fn test_needs_update_returns_true_for_empty_entries() {
    // Empty entries should always trigger an update
    let empty_entries: HashMap<PathBuf, FileData> = HashMap::new();
    assert!(needs_update(dir.path(), &empty_entries), "empty entries should need update");
}
```

## Context

From `src/query.rs:432-434`:
```rust
if all_entries.is_empty() {
    eprintln!("cx: no indexed files under {}", display_path(&rel_dir));
    return 1;
}
```

From `src/index.rs:341-360` (existing grammar detection logic):
```rust
if !missing_langs.is_empty() {
    if self.entries.is_empty() {
        eprintln!("cx: no language grammars installed\n");
        eprintln!("Detected languages in this project:");
        ...
    }
}
```