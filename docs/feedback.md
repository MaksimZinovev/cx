Honest cx Feedback

  What's Good ✓

  1. Fast & lightweight — Once indexed, queries are instant. The output is minimal tokens, perfect for LLM context
  budget.
  2. Clean signal — overview --full gives signatures without file bloat. Exactly what you need to understand
  structure.
  3. Smart hierarchy — The escalation path (dir overview → file overview → symbols → definition) matches how
  engineers actually explore code.
  4. Good ergonomics — Short aliases (cx o, cx s, cx d, cx r), intuitive commands, JSON option for programmatic use.

  What Could Be Better △

  1. Silent failure on first use — cx overview . returned "no indexed files" with no guidance. I had to:
    - Check cx lang list (languages were fine)
    - Discover cache clean via --help exploration
    - Only then it auto-indexed

  Fix: First run should auto-index, or error should suggest cx cache clean or a reindex command.
  2. No explicit index command — There's cache clean but no cx index or cx reindex. I tried cx index and got
  "unrecognized subcommand". The indexing happens magically after cache clean, but that's discoverable only by
  accident.
  3. Stale cache detection — If I add new files, does cx know to reindex? Unclear. A --reindex flag or
  auto-detection would help.
  4. Partial file visibility — The output showed (2 files, 1 symbols) for commands/ but didn't expand. I had to run
  a separate command to see inside. A --recursive flag could show nested structure in one pass.

  Intuitiveness Score: 7/10

  - Conceptually intuitive — The mental model (overview → symbols → definition → references) is excellent and
  matches LSP patterns.
  - Operationally rough — The first-run experience is confusing. I almost concluded "cx is broken" before debugging.

  Bottom Line

  Helpful? Absolutely. Once working, it's exactly what I want for code navigation — better than grep for
  exploration, cheaper than reading files.

  Would I use it? Yes, but I'd remember to run cx cache clean first in new projects. That friction shouldn't exist.

  ---
  ★ Insight ─────────────────────────────────────
  - The tool solves the right problem (context-efficient code navigation), but first-run UX is a common blind spot
  in developer tools — the creator knows the implicit steps, users don't
  - A single hint in the error message like "try cx cache clean to reindex" would eliminate the friction entirely
  ─────────────────────────────────────────────────
