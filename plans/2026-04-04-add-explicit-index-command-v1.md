# Task: Add Explicit `cx index` / `cx reindex` Command

## Objective

Add an explicit `cx index` subcommand (with `reindex` alias) that allows users to proactively trigger indexing, making the indexing process discoverable and user-friendly.

## Clarifying Questions

1. **Should `cx index` require a path argument?**
   - Option A: Always index the project root (current behavior with `cx cache clean`)
   - Option B: Accept optional path to index a subdirectory

2. **What should the success message look like?**
   - "Indexed X files in Y seconds"?
   - Or keep it minimal like current "cx: indexing X files..."?

3. **Should `cx cache clean` still work as before?**
   - Option A: Keep both commands (clean deletes cache, index rebuilds it)
   - Option B: Deprecate `cache clean` in favor of explicit `index` command

## Implementation Plan

- [ ] Add `Index` variant to the `Commands` enum in `src/main.rs`
- [ ] Implement the `Index` subcommand handler in the match block
- [ ] Create a reusable function to trigger indexing (reuse existing `Index::load_or_build`)
- [ ] Add `reindex` as an alias for `index`
- [ ] Update help text with description like "Build or rebuild the code index"
- [ ] Add integration test for the new command
- [ ] Update README if documentation is affected

## Verification Criteria

- [ ] `cx index` triggers indexing of the current project
- [ ] `cx reindex` works as an alias
- [ ] `cx index --help` shows appropriate documentation
- [ ] Command returns exit code 0 on success

## Context

From `src/main.rs:90-94`:
```rust
/// Manage the index cache
Cache {
    #[command(subcommand)]
    action: CacheAction,
},
```

The new command should follow similar structure to `Commands::Cache`.
