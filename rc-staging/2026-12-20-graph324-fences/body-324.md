Part of #324. @JesseVent, this is the fence fix from your fork. The first commit is your f382a430, rebased onto main with your authorship and date kept; the commits after it are follow-ups from a pre-review. The `MENTIONS`/`LINKS_TO` relations and `graph docs` command from the issue are not in this PR.

## Problem

`markdownEntities` (internal/sem/parser.go) matched headings and fences line by line, with no fence state:

- a `# comment` inside a shell fence became a `section` symbol,
- every closing fence became a second `code_fence_N_text` symbol, and
- `~~~` fences and fences indented one to three spaces, as in list items, were not recognized.

The phantom sections also reach search: `proseSectionHeadingLines` builds prose section units from `section` symbols, so a match inside a fenced block was attributed to a heading that does not exist.

Measured with a build of main c19dfc47 and a build of this branch (`symbols --format ndjson --profile fast`, Markdown files only) on five entireio repositories:

| repository | sections, main → this branch | code fences, main → this branch |
| --- | --- | --- |
| entire-graph | 627 → 576 | 368 → 196 |
| entire-brain | 881 → 834 | 508 → 254 |
| cli | 1440 → 1313 | 564 → 282 |
| external-agents | 373 → 335 | 206 → 103 |
| skills | 200 → 183 | 254 → 127 |

All 280 removed sections are lines inside fences, for example `# Straight from our origin, no version lookup` in cli's docs/architecture/release-origins.md. No section was added and no real heading was lost. Fence counts halve because closers no longer count; entire-graph also gains 12 indented fences that main did not see.

## Change

- **`fix(sem): track code fences in Markdown extraction`** (JesseVent). `markdownEntities` keeps fence state: a line inside a fence is code, and the closing fence ends it. Rebasing it needed identity revision 15 instead of his 4, main's stop-budget poll kept first in the loop, the CHANGELOG entry under Unreleased, and `TestTF142R11FallbackEntitiesUnbudgetedAreUnchanged` expecting 2 entities (it had counted the closing fence as a third). His session trailers were dropped; the `cherry picked from` line links his original.
- **`test(sem): a longer Markdown fence holds a shorter one`**: a four-backtick fence around a three-backtick example, and a file with CRLF line endings.
- **`fix(sem): allow CommonMark's three-space fence indent on both ends`**. An opener or closer may be indented up to three spaces; four spaces or a tab is indented code. Without this, an indented opener went unseen and its closer at column 0 opened a fence that hid every later heading.
- **`fix(sem): close a fence opened on a list item's first line at its column`**. ``- ```sh`` opens a fence after the list marker, and its closer's indent counts from the item's content column.
- **`fix(sem): a Markdown fence never hides the headings after it`** and **`fix(sem): a line that leaves a list item never closes its fence`**. A fence on a list item's first line ends at its closer or when a nonblank line leaves the item, whichever comes first. Any other fence counts only once a later delimiter closes it; otherwise its opener is an ordinary line. CommonMark runs an unclosed fence to the end of its container, but this scan does not model every container, so a delimiter it misjudged would otherwise hide the rest of the file. Whether a later closer exists is precomputed in one pass that polls the stop budget, so the scan stays linear.
- **`refactor(sem): move Markdown fence state into its own type`** keeps `markdownEntities` readable, with no change in output, and **`docs(changelog)`** describes the fence forms now recognized.
- **`fix(sem): end a fence under a list item with the item`**. The scan keeps the content columns of the list items it is in: a nonblank line indented less than an item leaves it, and a list marker starts one. A fence inside an item, on its first line or on a line under it, has its closer measured from the item's column and ends with the item. Five or more spaces after a marker start indented code, as in CommonMark, so they open no fence. On the five repositories above this changes nothing; it fixes layouts the review found, such as a closer indented four spaces under a two-column item.

## Identity revision

Dropping the phantoms renumbers later `code_fence_N` symbols, so `IdentityRevision` moves 14 → 15, and the 29 goldens change only in their `identity_revision` header. Another parser fix of mine (decorators and template heads in `[complete]` results, #325) also moves it to 15. Whichever merges second, I'll rebase it to 16.

## Known limits

- Fences inside block quotes (`` > ``` ``) and HTML blocks are not modeled, as on main.
- A paragraph's lazy continuation line, which CommonMark keeps in a list item without indentation, ends the item here, so a fence indented under the item after it is read as a top-level fence.
- Headings still have to start at column 0, as on main.

## Tests

- `TestMarkdownLongerFenceHoldsAShorterOne` and `TestMarkdownFenceStateNeverHidesLaterHeadings` (indented, four-space and tab openers; fences on a list item's first line and under it, numbered steps, nested ordered items, unclosed list fences, an outdented delimiter after one, five spaces after a marker, a fence after a list; a fence that never closes), next to JesseVent's `TestMarkdownFenceCorrectionIsRevisioned`. Ten of the second test's fourteen cases fail on JesseVent's commit alone; the other four guard rules the later commits add.
- `go test ./internal/sem`: everything passes except `TestWorktreeSnapshotCacheProbeDoesNotRunGitFilters` (`filter.evil.clean`, `filter.evil.process`), which fails the same way on clean main in my environment. `go test ./internal/cli` passes. `go vet` is clean, and `gofmt -l` flags only internal/sem/groovy_test.go, as it does on main.

Pre-reviewed on the fork in Beehtrix/entire-graph#10 (Codex, Kilo, SonarCloud): every real finding fixed and covered by a case above.
