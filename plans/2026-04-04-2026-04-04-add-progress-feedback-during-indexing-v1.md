# Task: Add Progress Feedback During Indexing

## Objective

Make indexing visible and informative by showing progress (files indexed, symbols found, elapsed time) during `cx index` or auto-index operations, so users understand what's happening.

## Context

**Current behavior:** Indexing is silent or shows minimal output ("cx: indexing X files...").

**Desired behavior:** Users see real-time progress, making the tool feel responsive and trustworthy.

**Note:** This is a small, focused task — only progress display, not the indexing logic itself.

## Clarifying Questions

1. **What level of progress detail should be shown?**
   - Option A: Minimal — "Indexing... (42 files)"
   - Option B: Moderate — "Indexed 42/100 files (128 symbols)..."
   - Option C: Detailed — file-by-file with timing (verbose mode only)

2. **Should progress update in-place or print new lines?**
   - Option A: In-place (using carriage return `\r`) — cleaner output
   - Option B: New lines for each update — better for logs
   - Option C: Single summary line at end only

3. **Should progress be shown for auto-index on first run?**
   - Option A: Yes, same as explicit `cx index`
   - Option B: No, silent for auto-index (less intrusive)
   - Option C: Configurable via flag or config file

## Implementation Plan

- [ ] Add progress tracking to `Index::build` in `src/index.rs`
- [ ] Create progress display module or function (files count, symbols, time)
- [ ] Hook progress display into indexing loop
- [ ] Add `--quiet` flag to suppress progress output
- [ ] Test progress display with various project sizes

## Verification Criteria

- [ ] `cx index` shows progress with file and symbol counts
- [ ] Progress updates during indexing (not just at end)
- [ ] `--quiet` flag suppresses progress output
- [ ] Test suite passes