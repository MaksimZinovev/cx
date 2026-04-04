# Task: Improve Stale Cache Detection Transparency

## Objective

Add a `--stats` or `--info` flag to the `cx cache` subcommand that shows cache status, last update time, and file counts so users can understand when reindexing is needed.

## Clarifying Questions

1. **Should this be a flag on `cx cache` or a standalone command?**
   - Option A: `cx cache --info` 
   - Option B: `cx cache status` (separate subcommand)
   - Option C: `cx info` (top-level command)
   - ANSWER: 

2. **What information should be displayed?**
   - Last indexed timestamp?
   - Number of indexed files?
   - Number of indexed symbols?
   - Detected languages?
   - Index version?

3. **Should this info appear in the "no indexed files" error message?**
   - Could help users understand the cache state before running `cache clean`

## Implementation Plan

- [ ] Add `Status` variant to `CacheAction` enum in `src/main.rs`
- [ ] Implement `cx cache status` handler that reads the index database
- [ ] Display: file count, symbol count, index version, and detected languages
- [ ] Show "cache is empty" or "cache is fresh" message
- [ ] Add test for the status command
- [ ] Consider adding this info to the "no indexed files" error message

## Verification Criteria

- [ ] `cx cache status` displays cache statistics
- [ ] Output shows file count, symbol count, and languages
- [ ] Returns appropriate exit code (0 if cache exists, 1 if empty)
- [ ] Test suite passes

## Context

Current `CacheAction` from `src/main.rs:113-119`:
```rust
#[derive(Subcommand)]
enum CacheAction {
    /// Print the index cache path for the current project
    Path,
    /// Delete the cached index for the current project
    Clean,
}
```
