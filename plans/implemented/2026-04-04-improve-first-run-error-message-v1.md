# Task: Add Helpful Error Messages for Empty Index

## Objective

Improve the first-run experience by showing helpful guidance when no indexed files are found, instead of a cryptic "no indexed files" message.

## Clarifying Questions

1. **When should the hint about `cx cache clean` appear?**
   - Only when the cache file doesn't exist at all?
   - Also when it exists but is empty?
   - ANSWER: both

2. **Should we detect and suggest missing language grammars?**
   - The `full_crawl` function already detects missing grammars
   - Should this hint be combined with the "no indexed files" error?
   - ANSWER: yes, provide helpful hints

3. **What should the error output format look like?**
   - Should it be a single line suggestion like "try `cx cache clean` to rebuild"?
   - Or a more detailed multi-line message?
   - ANSWER: single line suggestion like "try `cx cache clean` to rebuild + hint how to get more detailed instructions

## Implementation Plan

- [ ] Locate the "no indexed files" error in `src/query.rs` (`dir_overview` function around line 432-435)
- [ ] Modify the error message to include a helpful hint about `cx cache clean`
- [ ] Verify the error message doesn't duplicate suggestions for missing grammars (already handled in `index.rs:341-360`)
- [ ] Add test case for the improved error message
- [ ] Update any related documentation or help text if needed

## Verification Criteria

- [ ] Running `cx overview .` on a new project shows: "no indexed files... try cx cache clean"
- [ ] The suggestion appears only once, not duplicated with other hints
- [ ] Test suite passes with the new error message

## Context

From `src/query.rs:432-434`:
```rust
if all_entries.is_empty() {
    eprintln!("cx: no indexed files under {}", display_path(&rel_dir));
    return 1;
}
```
