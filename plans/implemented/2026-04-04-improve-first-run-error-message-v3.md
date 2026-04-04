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

- [ ] Locate the "no indexed files" error in `src/query.rs` (`dir_overview` function around line 432-435)
- [ ] Modify the error message to include a helpful hint about `cx cache clean`
- [ ] Add check for missing language grammars in the error path
- [ ] Display suggestion in format: "no indexed files — try `cx cache clean` to rebuild, or `cx --help` for more options"
- [ ] Ensure the logic covers both: cache doesn't exist and cache is empty
- [ ] Add test case for the improved error message
- [ ] Verify no duplicate hints appear

## Verification Criteria

- [ ] Running `cx overview .` on a new project shows: "no indexed files — try `cx cache clean` to rebuild"
- [ ] Running when cache exists but is empty shows the same helpful message
- [ ] If grammars are missing, suggest `cx lang add <language>`
- [ ] Test suite passes with the new error message

## GitHub Issue

- **Issue Number:** Will be created via `gh issue create`
- **Branch:** `improve-first-run-error-message`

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
