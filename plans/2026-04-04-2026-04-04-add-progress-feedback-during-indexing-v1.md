# Task: Add Progress Feedback During Indexing

## Objective

Make indexing visible and informative by showing progress (files indexed, symbols found, elapsed time) during `cx index` or auto-index operations, so users understand what's happening.

## Context

**Current behavior:** Indexing is silent or shows minimal output ("cx: indexing X files...").

**Desired behavior:** Users see real-time progress, making the tool feel responsive and trustworthy.

**Note:** This is a small, focused task — only progress display, not the indexing logic itself.

## Decisions

1. **Detail level:** Moderate — "Indexed 42/100 files (128 symbols) in 2.3s"
2. **Update style:** In-place using carriage return `\r`
3. **Scope:** Show for both `cx index` and auto-index

## Implementation Plan

- [x] Add progress tracking to `full_crawl()` in `src/index.rs`
- [x] Add progress tracking to `incremental_update()` in `src/index.rs`
- [x] Add `--quiet` flag to suppress progress output
- [x] Update test calls to pass `quiet` parameter
- [x] Test suite passes (141 tests)

## Verification Criteria

- [x] Progress shows file count, symbol count, and elapsed time
- [x] Progress updates in-place (not new lines)
- [x] `--quiet` flag suppresses progress output
- [x] Test suite passes

## Verification Instructions

```shell
# Step 1: Test progress display (delete existing index first)
rm -f $(cx cache path)
cargo run -- overview .  # should show: "Indexed N/M files (X symbols) in Y.Ys"

# Step 2: Test --quiet flag
rm -f $(cx cache path)
cargo run -- --quiet overview .  # should NOT show progress output

# Step 3: Run test suite
cargo test

# Optional: Install to replace system cx
# cargo install --path .
```

## Verification: ANSI Escape Code Fix (PR Review)

The hardcoded 80-space clearing was replaced with ANSI escape code `\x1b[K` (clear to end of line).

### Why This Matters

On terminals wider than 80 characters, the old approach left leftover characters from previous progress lines.

### Verification Steps

```shell
# Step 1: Build and check terminal width
cargo build
echo "Terminal width: $(tput cols)"

# Step 2: Test full crawl (clears index first)
./target/debug/cx cache clean
./target/debug/cx overview . 2>&1 | tee /tmp/cx_output.txt

# Step 3: Verify ANSI escape code is present in output
hexdump -C /tmp/cx_output.txt | grep -A2 -B2 "1b 5b 4b"
# Expected: should show "0d 1b 5b 4b 0d" (CR ESC [ K CR)
# This confirms \x1b[K is being emitted

# Step 4: Test incremental update
touch src/main.rs  # trigger update
./target/debug/cx overview . 2>&1 | tee /tmp/cx_update.txt
hexdump -C /tmp/cx_update.txt | grep -A2 -B2 "1b 5b 4b"
# Expected: same ANSI escape code present

# Step 5: Run tests
cargo test
```

### Expected Results

- Hex dump shows `1b 5b 4b` (ANSI ESC[K sequence)
- Works correctly on any terminal width (not just 80 chars)
- All tests pass

## Status: COMPLETED

Branch: feat/progress-feedback-indexing
Issue: https://github.com/MaksimZinovev/cx/issues/3
Commit: 7754bf3
