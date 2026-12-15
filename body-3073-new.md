Fixes #3050.

@Soph, this is the per-turn side of your `refreshMovedEntireHooks` and `reclaimFromWrappers`. Codex found it while reviewing #3046, and it is on main, so it gets its own PR off main.

## The bug

`hookStateIn` reads only the file at the hook's name. Copies of Entire's hook that another hook manager moved aside (`<hook>.<suffix>`, such as `pre-push.old`) are rewritten only during an install, and `EnsureSetup` skips the install while the hooks read Current. So a stale moved copy stays until someone runs `entire enable`.

The copy that matters is one from before the chain guard (`ENTIRE_CHAINING_<HOOK>`). An earlier release could leave this layout:

```
pre-push               Entire's hook, current, chains to pre-push.pre-entire
pre-push.pre-entire    the manager's wrapper, runs pre-push.old
pre-push.old           Entire's hook from before the guard, chains to pre-push.pre-entire
```

`pre-push` reads Current, so no agent turn touches it, and every push goes Entire, wrapper, old copy, wrapper, old copy, and never finishes. `ReinstallGitHooks`' comment says skipping the refresh is safe because a wrapper in the hook's place reads Absent, but here the wrapper sits in the backup, behind a current hook.

## The fix

- `hookStateIn` checks the file at the hook's name as before (now `ownHookStateIn`). If that reads Current, it reads Outdated when a moved copy is stale (`hasStaleMovedEntireHook`). A moved copy is a name `refreshMovedEntireHooks` looks at (`isMovedHookName`, now shared by both) that carries Entire's marker. It is stale when a line that runs (comments don't count) chains to `<hook>.pre-entire` without the guard or runs Entire from the working tree. The hook itself reads Outdated in that last shape too, and as a pre-push hook from before the ref list. A moved copy in that pre-push shape is not stale: it reads nothing from stdin, and Entire's current hook does, so rewriting it would take git's ref list from whatever the manager's wrapper runs after it (`git lfs pre-push`). Entire's own hook in front already gets the list. What an install writes there has no chain and is current, so one reinstall clears it. `.legacy` counts too, as it does in `refreshMovedEntireHooks`.
- The per-turn reinstall must not rewrite a current Entire hook: it may hold lines the user added, and it gets no backup (the `ReinstallGitHooks` comment). So when a hook reads Outdated only because of a moved copy, `installGitHooks` marks its spec `keepHook`. The install still runs the reclaims and the refresh for that hook and leaves the hook's own text as it is. `entire enable` still rewrites everything, as before.
- The per-turn reinstall also rewrites only the stale moved copies (`staleCopiesOnly`). A current copy may hold lines the user added and gets no backup, like the hook itself, so it stays as it is. That holds when the hook itself is outdated too, where main rewrote every copy. For a hook marked `keepHook`, `reclaimFromWrappers` and `reclaimFromPreCommit` also take back only stale copies (`.legacy` for pre-commit), so a current copy the backup's wrapper runs by name keeps its lines too. It rechecks the hook first, since a manager may have put its wrapper in the hook's place since `keepHook` was decided. `entire enable` still refreshes all of them. A stale copy is rewritten without a backup, the same way the per-turn path already rewrites a stale hook at the hook's own name: Entire can't tell a manager's active copy from a user's own file by its name, and the copy has to change to stop the loop.
- Entire will not install through a symlinked hooks directory, so a stale copy behind the link alone must not send every agent turn to a reinstall that fails on that refusal. `EnsureSetup` asks `gitHooksNeedReinstall`, which skips that case, while `CheckGitHookState` still reads Outdated there, so doctor reports the copy next to its existing SYMLINK fix.
- The write step moves out of `installHooks` into `writeSpecHook`, which keeps `installHooks` under the complexity gate. `chainGuard` names the guard for both `chainCall` and the check.
- `entire doctor` gives the moved copy as a third reason a hook can be out of date.

The check costs one listing of the hooks directory per managed hook, and a read of each `<hook>.*` file there (usually git's `.sample` files), on each agent turn, and only when the hook itself reads Current.

## Tests

`cmd/entire/cli/strategy/hook_moved_state_test.go`:

- `TestCheckGitHookState_StaleMovedCopy`: a pre-guard chain (in a manager's copy and in `.legacy`), a working-tree launcher and a pre-push copy from before the ref list and the guard read Outdated. A guarded chain, what an install writes there, a copy that names the backup or a working-tree launcher only in a comment, a pre-push copy from before the ref list with no chain, a copy that is not Entire's, and an older copy of the backup read Current.
- `TestReinstallGitHooks_RepairsStaleMovedCopyAndKeepsHook`: the layout above, with a line the user added to Entire's hook. It reads Outdated, and `ReinstallGitHooks` repairs the copy, keeps the hook and the user's line, and leaves the set Current. The hook then runs to the end. That holds whether the wrapper names the copy (`reclaimFromWrappers` puts the placeholder there) or computes its name (`refreshMovedEntireHooks` rewrites it).
- `TestReinstallGitHooks_KeepsCurrentMovedCopy`: a stale `commit-msg.tool-old` beside a current `commit-msg.saved` holding a user line, with the hook current, with it outdated, and with the backup's wrapper running `.saved` by name. The reinstall repairs the stale copy and keeps `.saved` as it was.
- `TestHooksNeedReinstall_StaleMovedCopyBehindSymlinkedHooksDir`: a stale copy behind a symlinked hooks directory reads Outdated but needs no reinstall through the link, and needs one in the directory itself.
- `TestInstallHooks_KeepHookRechecksTheHookUnderTheLock`: a manager installs between the `keepHook` decision and the install, and the copy it moved still gets the user's hook back.
- `TestInstallHooks_StaleOnlyKeepsCurrentLegacy`: behind pre-commit's wrapper, a stale-only install keeps a current `.legacy` holding a user line and repairs a stale one.
- `TestReinstallGitHooks_KeepsPrePushCopyBeforeRefList`: a wrapper runs a pre-push copy from before the ref list by a computed name, then reads the ref list. The copy stays, and that step still gets the refs.

Each fails without its part of the fix, and the second also fails if the hook is rewritten (the user's line is lost).

Run in a Linux container: `go test ./cmd/entire/cli/strategy/` and the doctor git-hook tests pass, `golangci-lint` v2.15.0 reports 0 issues, and the complexity gate reports no new or worsened function.

## Overlap

This merges cleanly with main, #3049's fix, #3028 and #3051. It conflicts with #2959 (and so #3003 and #3046), which change `hookStateIn` and `refreshMovedEntireHooks` for entire-brain's wrapper. The conflicts are small, and I'll resolve them in whichever lands second. With #2959, Brain's moved copy (`pre-push.pre-entire-brain`) is one of the names this checks.

