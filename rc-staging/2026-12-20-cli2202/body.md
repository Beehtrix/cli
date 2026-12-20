Fixes #2202. @Soph, this is the rest of your issue: the enforcement, done as a source guard instead of a forbidigo rule, and the packages it found. TridipDam's last comment there (Sep 18) asked whether it was still open, and #2214 was closed when its fork was deleted.

### Problem

Twelve test packages run `git` through `os/exec` without isolating git config in `TestMain`: `agentimport`, `checkpoint`, `checkpoint/remote`, `dispatch`, `gitdir`, `gitops`, `integration_test`, `osroot`, `paths`, `review`, `settings/usersettings` and `internal/remotehelper/githelper`. Some of their calls set `cmd.Env` from `testutil.GitIsolatedEnv()`, and 35 set no environment at all. Either way, per-call isolation never reaches a git that the code under test starts, so the developer's git config does, unless that one test calls `IsolateProcess` itself.

That changes results today. With this common setting in `~/.gitconfig`

```
[url "git@github.com:"]
	insteadOf = https://github.com/
```

10 tests in `checkpoint/remote` fail on main, for example `TestFetchURL` (`FetchURL() = "git@github.com:acme/app.git", want "https://github.com/acme/app.git"`), because git applies `insteadOf` when it reports a remote's URL. The same happens when the parent environment passes such a rewrite through `GIT_CONFIG_COUNT` / `GIT_CONFIG_KEY_n`.

The issue proposed a forbidigo rule. forbidigo matches the function being called, not its arguments, so it can't tell `exec.Command("git", ...)` from `exec.Command("sh", ...)`, and `.golangci.yaml` excludes forbidigo from `_test.go` files. #2214 got around that by limiting the rule to seven files. `strategy`, `gitrepo` (since 87324cd5) and the `cli` package already isolate in `TestMain` with `gitenv.IsolateMain()`, which also covers spawned binaries and git hooks and keeps `t.Parallel` available, so this PR requires that instead.

### Change

- `TestGitSpawningTestPackagesIsolateInTestMain` (in `testutil/gitenv`) parses the `_test.go` files that `testutil.GuardGoFiles` lists. For each directory whose test files call `exec.Command` or `exec.CommandContext` with the literal program `"git"`, it requires a `TestMain` that calls `gitenv.IsolateMain()` before `m.Run()`, in a file with no `//go:build` line or the caller's own. A failure names the directory and its call sites and shows the three-line `TestMain` to add. Like the other guards, it fails when it finds no call or no isolating `TestMain` at all.
- Four `TestGitIsolationGuard_*` tests pin what the guard recognises: an aliased `os/exec` import, `CommandContext`, a wrapped argument list, `IsolateMain` after `m.Run`, build constraints and ignored directories.
- The twelve packages call `gitenv.IsolateMain()`. Four already had a `TestMain`, and eight get one in `global_test.go`. In `githelper` the call is on the test-run branch only, not in the remote-helper modes. In `integration_test` it comes after the environment loop, because the isolation config file is written once and includes the hermetic proxy only if `ENTIRE_TEST_GIT_HERMETIC` is already set.
- `docs/development/testing.md` states the rule and lists the guard.

Not covered, as the guard's comment says: git started through a variable program name, git run only from a package's non-test helper files, and `IsolateMain` called from a helper rather than from `TestMain` itself. A test that needs a real `~/.gitconfig` still uses `gitenv.UnsetGlobalConfig`.

### Tests

- With the `insteadOf` config above as `~/.gitconfig`, the 10 `checkpoint/remote` tests fail on main and pass here. The other packages pass on both, also with `commit.gpgSign`, `tag.gpgSign`, `init.defaultBranch`, `transfer.fsckObjects` and `pull.rebase` set.
- The guard fails on main, naming the twelve packages, and passes here.
- `go test -tags=integration ./cmd/entire/cli/integration_test/` and `go test ./...` pass apart from environment-dependent failures in my environment, which fail the same way on main: git 2.43 (no `--ref-format` or `git refs migrate`), running as root, no DNS, and `TestAuthToken_LockDirectoryIsolation/xdg-unset`.
- `golangci-lint run ./...` (v2.15.0), the complexity gate and the docs test pass.

Pre-reviewed on the fork in Beehtrix/cli#77 (Codex code and security, Kilo, Sonar): no findings, apart from Sonar complexity notes on the guard, fixed in the second commit.
