Fixes #3011

@mattjes reported this and handed it over on the issue. This covers both directions from the issue: the prompt-start baseline (direction 1), and the overlapping-turns case (direction 2), which @mattjes said is the one they run into.

I reviewed this on my fork first (Beehtrix/cli#19).

## What was wrong

At turn end, `handleLifecycleTurnEnd` merged every file `git status` lists into the turn's files: `changes.Modified`, plus `New` and `Deleted`. git status shows every dirty file in the worktree, not which session changed it, so in a shared checkout a session took:

- tracked files that were already dirty when its prompt started (untracked files had a baseline, tracked files didn't), and
- files another session changed while their turns overlapped.

Those files then counted as the session's own work, so a commit of them linked it, and `entire checkpoint explain` could show its prompt and transcript as the commit's intent. A foreground task's completion (`completeSubagentTaskRecord`) reads git status the same way and had the same problem.

## The fix

Both narrowings live in `statusClaim` (`shared_worktree_claims.go`) and apply only to what git status contributes. Files the transcript names are always kept.

1. **Already dirty at prompt start.** The prompt-start status walk already ran for untracked files. It now also lists the tracked files with staged or unstaged changes, and records their stat with the same fields and bounds as the untracked stats from #2720 (`PrePromptState.DirtyTrackedFileStats`; a deleted file gets the zero stat, a directory such as a submodule gets none). At turn end such a file is left out while its stat still matches. There's no extra status walk and no hashing. The pre-task state gets the same baseline for foreground tasks. State written before this change has no baseline, and turn end then keeps every dirty file as before.
2. **Overlapping turns.** If another session homed in the same worktree had a turn running at some point since the prompt started, only files the transcript names are kept; a name spelled in another case than git's counts when both spellings open the same file in the worktree (an agent on macOS or Windows that writes `readme.md` changes `README.md`) and git status doesn't also list that exact spelling. On a case-sensitive filesystem they are two files and don't match. A deleted file has nothing left to open, so for a deletion the directory decides: the transcript's spelling must open no file either, and each directory where the two spellings differ must find its other entries under another case (`worktreedir.CaseProbe`, in `worktreedir` because the fix for transcript spellings, a separate bug (#3054), needs the same check). That asks the filesystem rather than git's `core.ignorecase`, one setting for the whole repository, which a linked worktree on another filesystem, a moved repository or a Windows directory with its own case sensitivity can disagree with. A directory that can't tell (it is gone, has no entry with a letter in its name, or has over 4096 entries) doesn't match, and it doesn't borrow its parent's answer, since Windows lets a directory respect case inside one that ignores it; a directory that lists both spellings of an entry (a hard-linked pair) respects case. `strategy.OtherSessionActiveSince` counts a session that interacted after the prompt started (`LastInteractionTime`: a turn started or ended, or it stopped) or is mid-turn now, unless its agent process has exited or, when that can't be checked, it's stuck past `StuckActiveThreshold` (the rule `attach.go` uses). The prompt-start time is taken before the status walk, so a session whose turn ends during the walk still counts. Sessions linked as parent and subagent session (Factory AI Droid Workers, through the parent's task record, the Worker's transcript while its first turn runs, or the link a Worker's own turn end resolves) don't count, except that a foreground task's completion counts its session's own Workers, which run its other tasks.

The overlap check only runs when git status lists a file the transcript doesn't name, so a turn whose edits are all in its transcript doesn't list sessions.

A second Entire install firing for the prompt the running turn started from (the repeat `InitializeSessionForPrompt` turns away) no longer replaces that turn's prompt-start snapshot first, and a prompt sent while the last turn never ended (the user interrupted it and the agent sent no Stop) no longer reads that turn's edits as dirty before the prompt. A repeat that arrived after the agent edited a tracked file would otherwise record the edit as dirty before the prompt, and turn end would leave it out; an interrupted turn's shell edit would never be recorded at all. `strategy.ReadTurnStartHint` reads both from the session state without the lock (and without deleting a stale record) before `CapturePrePromptState`. For a repeat the capture waits. For a turn still running, the new snapshot keeps that turn's baseline for the files still dirty, its start time for the overlap check, and its transcript position for the files the transcript names (`PrePromptState.NamedFilesOffset`). Its edits then count as changed at the next turn end, another session's turn during it still counts as an overlap, and a file it wrote with its tool during that overlap is still one the transcript names. Token usage and the step's transcript range still start at the new prompt. `InitializeSessionForPrompt` still decides under the lock and reports whether the last turn was still running (`StartedTurn.PreviousTurnRunning`). Where that differs from the hint (the running turn ended in between), the snapshot is taken again then, before the agent acts on the prompt. Installs that fire at once still each take a snapshot before the agent has done anything, and the check under the lock still starts one turn.

On Windows a path rooted without a drive letter, `/repo/a.txt` or `\repo\a.txt`, takes the drive of the agent's directory before it's made relative (`paths.WithWindowsDrive`); a UNC path stays as it is. Before, a backslash-rooted path was joined to the agent's directory and dropped out of an overlapping turn's transcript names.

`PrePromptState.Timestamp` and `PreTaskState.Timestamp` are now written with nanoseconds, so the comparison with `LastInteractionTime` doesn't round to the second. `time.Parse(time.RFC3339, ...)` reads both forms, and nothing else reads the field.

## Trade-offs

- A shell edit made during an overlap is claimed by neither session, so a commit of only that file gets no trailer. The background-task path makes the same choice (`unrecordedNewFilesSinceLaunch` claims nothing when tasks overlap): taking the file would link a session to someone else's commit, which is worse and harder to notice. `KNOWN_LIMITATIONS.md` gets an entry for it. An external agent that names no files in its transcript records nothing during an overlap, and a deletion the transcript names in another case is claimed by neither session when its directory can't tell how it finds its entries.
- A background subagent's shell edit to a tracked file, made while its parent is idle, is no longer picked up by the parent's next turn end, because the file is dirty when that prompt starts. That pickup was a side effect of claiming every dirty file. An edit made during one of the parent's turns is still picked up. I updated the line in `sessions-and-checkpoints.md` that described it.
- Another session stopping during a turn counts as an overlap, because a stop updates the same `LastInteractionTime`. Telling a stop while idle apart from a turn that just ended would need a new session-state field for the turn-end time; the `KNOWN_LIMITATIONS.md` entry says so.
- A staged-only change (`git add`, `git apply --cached`) to a file that was already dirty isn't seen as a change, since the baseline compares the file's stat, not its index entry.
- A user's edit to an already-dirty file during a turn is still claimed, like any user edit during a turn. So is one made between an interrupted turn and the next prompt: that window has no turn end of its own.
- An untracked file that an interrupted turn created through a shell command is in the next prompt's untracked snapshot, as on main, so it is claimed only if a later turn changes it.
- Mid-turn commits are unchanged. The "Concurrent ACTIVE Sessions" limitation (an ACTIVE session is condensed into any commit in its worktree) still applies, as the issue's second table row shows.
- Windows has no process liveness or commit provenance yet: `proclive` has no Windows implementation, which #1488 left out. So there a session mid-turn for over an hour isn't counted as overlapping, as before. And a commit made outside any agent, of a shell edit no session recorded, links a session that is mid-turn, as such a commit already does there for any file no session recorded; on main, the other session's claim on every dirty file happened to keep the mid-turn session off it. @mattjes found both on Windows 11. Both go with Windows support in `proclive`, filed separately as #3053, and `KNOWN_LIMITATIONS.md` describes them.

Not checked for overlap: sessions homed in other worktrees that edit this one, and other sessions' background tasks, whose own stop already handles overlap with other tasks.

## Tests

`integration_test/shared_checkout_attribution_test.go` covers the rows of the issue's table with simulated hooks:

| Case | main | this branch |
|---|---|---|
| Overlapping turns: A edits `a.txt`, B edits `b.txt` | both sessions get both files; both commits link A and B | A gets `a.txt`, B gets `b.txt`; each commit links one session |
| Overlap where B's transcript names `readme.md` and git lists `README.md`, on a filesystem that ignores case | the commit links A and B | B gets `README.md`; the commit links B |
| The same for a deletion, on a filesystem that ignores case | the commit links A and B | B gets the deletion of `README.md`; the commit links B |
| Read-only session, tracked file dirty before its prompt | claimed; the commit gets a trailer | not claimed; no trailer |
| Sequential turns | B also takes A's `a.txt` | B gets only `b.txt` |
| Overlap with a shell edit and a shell-created file | both sessions claim them | neither does (the trade-off above) |
| Foreground task with a file dirty before launch, then with another session's turn running | the task takes `a.txt`, then `a.txt` and `b.txt` | the task takes only its `task.txt`, then nothing |
| Interrupted turn (no Stop) while B edits `b.txt` and ends, then A's next prompt | A also takes `b.txt` | A takes nothing |
| A writes `a.txt` with its tool during B's turn, is interrupted, and its next prompt writes `b.txt` | B also takes both files | A gets both, B nothing |
| Shell edit to an already-dirty file, no other session | claimed | still claimed |
| Factory AI Droid parent's shell edit while its own Worker's first turn runs | claimed | still claimed |
| Shell edit in an interrupted turn, then a new prompt | claimed | still claimed |

All but the last three fail on main (3a760b96a; the interrupted-turn rows checked on 8d321113e). The two case rows run only where the filesystem ignores case (macOS, Windows), so they skip on Linux, where I ran the suite; the other rows pass here. I also ran the `TestSharedCheckout_` tests and the case unit tests on a case-insensitive filesystem in the same container (ciopfs, a FUSE filesystem, mounted with `use_ino` so both spellings report one inode; git sets `core.ignorecase` there): all pass, and both case rows fail on main there. Unit tests cover the status walk, the stat baseline, the no-baseline fallback, case matching of transcript names (on a case-sensitive filesystem, with a hard link standing in for one file under two names, and for deletions, with `core.ignorecase` set against what the filesystem does), the directory probe (`worktreedir.TestCaseProbe_*`, with a lookup that folds case standing in for a directory that ignores case, and a hard-linked pair of entries, which must read as a directory that respects case), and `OtherSessionActiveSince` (stuck, owner alive or gone, ended, other worktree, related, parent and subagent sessions, a Worker's transcript link, and a session's own Workers for its tasks). `TestStatusClaim_DirtyTrackedBaselineWindows` is named so that CI's Windows job runs it: there the stat is only size and modification time, and it checks nested paths from git status, unchanged files, and a same-size edit. `TestCaseProbeWindows`, `TestNamedFiles_OtherCaseIsTheSameFileWindows` and `TestNamedFiles_DeletedInOtherCaseWindows` run there too, where they check the case match itself.

On Linux with git 2.43, `go test ./...` and `go test -tags=integration ./cmd/entire/cli/integration_test/...` pass apart from 13 tests that fail the same way on a clean checkout of main in that environment (no `--ref-format`, SSH, DNS or user XDG cache, and running as root). golangci-lint v2.15.0 reports 0 issues, and the complexity gate passes. The changed packages and the integration package also compile and vet for Windows (`headCheckpointID` moved from a `linux || darwin` file into `shared_checkout_attribution_test.go`). @mattjes ran the branch on Windows 11 and Ubuntu 24.04: the original bug is fixed on both. The build problem they found is fixed here, and the case fix passes on that FUSE filesystem; their rerun would confirm it on NTFS.

@MuskanPaliwal, this is the change I asked you to look at on the issue.

