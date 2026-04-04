# Task: Add `--recursive` Flag to Directory Overview

## Objective

Add a `--recursive` flag to `cx overview` command that shows nested directory structure in a single pass, allowing users to see deeper into the codebase hierarchy without multiple commands.

## Clarifying Questions

1. **How deep should recursion go?**
   - Option A: Unlimited depth (may produce very long output)
   - Option B: Limited depth (e.g., max 3-5 levels)
   - Option C: Configurable via `--max-depth N`

2. **What output format works best for nested structure?**
   - Option A: Indented tree view (with `│` and `├──` characters)
   - Option B: Flat list with full relative paths (current behavior with full)
   - Option C: Hierarchical JSON format for `--json` flag

3. **Should `--recursive` imply `--full` or be independent?**
   - Option A: `--recursive` implies showing full details
   - Option B: Combine flags: `--recursive --full` for detailed recursive view

## Implementation Plan

- [ ] Add `recursive: bool` field to the `Overview` struct in `src/main.rs`
- [ ] Pass `recursive` flag through to `query::dir_overview` in `src/query.rs`
- [ ] Modify `dir_overview` logic to collect all nested entries when recursive is true
- [ ] Implement indentation or hierarchical formatting for recursive output
- [ ] Add `--recursive` to command help text with example usage
- [ ] Add test case for recursive directory listing
- [ ] Update README with new flag documentation

## Verification Criteria

- [ ] `cx overview src/ --recursive` shows nested directory contents
- [ ] Output is well-formatted and readable
- [ ] Test with deep directory structures works correctly
- [ ] `--help` includes documentation for `--recursive` flag

## Context

Current `dir_overview` signature from `src/query.rs:415-420`:
```rust
pub fn dir_overview(
    index: &Index,
    dir: &Path,
    full: bool,
    json: bool,
) -> i32
```
