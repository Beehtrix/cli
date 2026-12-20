Fixes #608.

Pre-review on my fork: https://github.com/Beehtrix/entire-brain/pull/24, and https://github.com/Beehtrix/entire-brain/pull/40 for the cut below.

## Problem

A reseed only ever added to `seed/docs/`. `writeSeedDocs` writes the documents in the new scan, but nothing removed the ones that were no longer in it. The doc index (`loadDocRecordsFromSeed`) reads every `.md` under `seed/`, so a removed document stayed searchable although `file-index.json` and the manifest no longer listed it. There were two ways to get there:

- A doc is deleted and the deletion is committed. The next reseed still had `seed/docs/docs/old.md`, and `query "zebra pipeline"` still returned it.
- `refresh --worktree` copies an untracked doc. The doc is then deleted and a clean reseed runs. The copy stayed.

## Change

Once a reseed of the brain store has written its new manifest (so after the final `--worktree` recheck too), the new `pruneSeedDocs` removes the files under `seed/docs/` that this run's `writeSeedDocs` did not write, then the directories that leaves empty. Nothing but a seed writes there, so every such file goes. An `--output` that names the brain store, through a symlinked parent too, is the brain store: it takes the store's write lock and prunes the same way.

- A refresh that is refused, or whose manifest write fails, leaves `seed/docs/` as the previous manifest describes.
- A `seed/prune-pending` marker is written before any document is copied, so a seed that cannot write it copies none, and it is removed once the prune and its report are done. While it is there, `refresh` reseeds even though the manifest counts as current, so a refresh that stops after saving the manifest (interrupted, or a failed README write) still gets its cleanup next time. A marker that cannot be checked (an unreadable `seed/`) counts as there.
- A prune that could not finish keeps the marker: when reading the directory, checking the `seed/docs` path or removing a file fails with a filesystem error, such as a permission, the next `refresh` reseeds and tries again. A symlink or a path that escapes is refused every time, so it is left and reported without keeping the marker, which would make every refresh reseed for good.
- A file is kept when it is the written copy under another name: a hard link, or a name differing only in case where the filesystem folds it (the identity is checked by `os.SameFile`, not by lowercasing).
- The brain store's prune refuses to run when `seed/docs` and the repository overlap (either one inside the other), compared by directory identity rather than spelling.
- Its warnings reach the manifest and `seed/risks.md` like the scan's.

A seed into any other `--output` removes nothing there, as before: files in it may not be a seed's, and proving which are took per-output ownership records that kept growing new cases in review. It names the documents it kept instead, in one seed warning (the first ten, then a count) that reaches the manifest, `seed/risks.md` and the command's output. As on main, such a seed doesn't take a write lock, and an output inside the repository is walked only to name what it keeps.

`writeSeedDocs` also drops a document whose read fails (warned `not read:`, removed from the file index), so its earlier copy is pruned rather than kept as if written.

## Tests

`internal/cli/seed_prune_test.go` and `seed_prune_unix_test.go`, all on the brain store unless named otherwise:

- `TestReseedRemovesDocumentsDeletedFromTheRepository` covers the committed deletion: the copy is gone, other docs remain, and the doc index no longer returns the text. `TestCleanReseedRemovesADocumentOnlyTheWorktreeHad` covers the `--worktree` copy, and the emptied directories are removed too.
- `TestAnotherOutputKeepsAndNamesItsOldDocuments`: an `--update --output` into another directory keeps the stale copy and names it in the manifest's warnings and `seed/risks.md`, without writing a marker. `TestAnOutputInsideTheRepositoryNamesItsOldDocuments` does the same for `repo/out`. `TestKeptDocumentsWarningIsBounded` checks the warning names ten and counts the rest. `TestUpdateIntoTheRepositoryKeepsItsOwnSeedDocs` checks a repository's own `seed/docs` and a tracked file named like the marker are untouched.
- `TestRefusedWorktreeRefreshKeepsTheDocumentsItWouldPrune` and `TestFailedManifestWriteKeepsTheDocumentsItWouldPrune`: a refused or failed refresh keeps the old copy.
- `TestReadmeFailureAfterTheManifestLeavesThePrunePending` (on the default store and on an `--output` naming it through a symlinked parent) and `TestRefreshReseedsWhileAPruneIsPending`: the marker makes the next refresh finish the prune. `TestAnExplicitOutputNamingTheBrainStoreWaitsForItsWriteLock` holds the store's write lock and checks the seed doesn't prune until it's released.
- `TestAPruneThatCouldNotRemoveADocumentStaysPending`, `TestPruneRetriesWhenItCannotCheckSeedDocs`, `TestAnIdentityThatCannotBeCheckedAsksForARetry`, `TestAPruneWithNoSeedDocsIsDone`, `TestAMarkerThatCannotBeCheckedCountsAsPending` and `TestBrainStoreSeedThatCannotMarkItsPruneCopiesNothing` cover the retry rules. `TestALiveButUnsyncedCopyIsPrunedLater` (Unix) fails the directory sync after a copy goes live, and the next seed removes it.
- `TestPruneWarningsReachTheManifestAndRisks`, `TestPruneSeedDocsLeavesWhatItCannotSafelyRemove` (a symlink, a hard-linked second name, `Σ/` against `ς/`, a symlinked seed directory), `TestSeedDocsOverlapRepositoryComparesDirectoriesNotSpellings` and `TestSeedDocThatCannotBeReadIsDroppedNotSilentlySkipped`.
- `TestPruneSeedDocsKeepsADocumentRenamedOnlyInCase` skips on a case-sensitive filesystem.

Root ignores permissions, so the chmod tests skip as root; I ran them as an unprivileged user, where they pass. I ran the prune tests on a case-insensitive FUSE mount (ciopfs) too, where the case test runs and passes. `go test ./...` passes apart from five `internal/cli` tests that fail the same way on main 22e5bdf in that container. `gofmt -s`, `go vet` and `GOOS=windows go vet` are clean, and golangci-lint v2.15.0 reports the same 138 issues as main, none in the changed files.
