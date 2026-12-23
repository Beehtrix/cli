Part of #683. @Dhruv2mars, thanks for the report. #689 takes the idle `git cat-file` children. This takes the first cause, the export that runs before the watch tick's no-change gate, as far as it can go without touching the filter-driver probe (see below). It shares no code with #689. Both add a CHANGELOG entry under Unreleased.

## Problem

Every watch tick runs the short-term delta, and its session export, before the fingerprint gate, and the delta's transcript store then loads the local checkpoint snapshot a second time. Two parts of that load grow with history even when nothing changed:

1. **One `git ls-tree -r` per git-refs checkpoint, per load.** `loadPerCheckpointSources` lists every `refs/entire/checkpoints/<shard>/<id>` ref on every load, and the hardened runner probes filter drivers before each git command. So an idle tick spawns four processes per git-refs checkpoint.
2. **A quadratic match of the v1 listing.** `loadAggregateCheckpointSources` found each checkpoint's files by scanning the whole `entire/checkpoints/v1` listing once per checkpoint, for the path set and again for the object-id map. That's pure CPU. Measured on the two helpers alone, per map and per load: 0.3 s at 2,000 checkpoints, 8.1 s at 10,000, and 32 s at 20,000. With two maps and two loads, an idle tick on a 10,000-checkpoint repository spent about 30 s of CPU there.

Reproduced with a fixture of 2,000 v1 and 500 git-refs checkpoints, counting every git launch through a PATH wrapper, on the second (idle) `watch --once`:

| | main 22e5bdfa | this branch |
| --- | --- | --- |
| git launches | 2,052 (1,026 filter probes, 1,002 `ls-tree`) | 52 (26 probes, 2 `ls-tree`) |
| wall / user / sys | 9.0 s / 5.7 s / 2.4 s | 2.9 s / 1.0 s / 0.4 s |
| sessions exported | 2,500 | the same 2,500 (identical ids, checkpoints, paths) |

52 is what a repository with no git-refs checkpoints costs, so the idle count no longer depends on history.

## Change

- **`perf(export): group a v1 listing by checkpoint root in one pass`.** `groupByCheckpointRoot` buckets each path under its first two segments in one pass, so a root's group holds exactly the paths that start with that root and a slash, the same rule the per-checkpoint prefix scan used. It takes 17 ms at 10,000 checkpoints.
- **`perf(export): list an unmoved git-refs checkpoint from the metadata cache`** and **`fix(export): key a checkpoint ref's listing by the object it names`.** The namespace listing asks for `%(refname) %(objectname)` in the same for-each-ref call. Each ref's `ls-tree -r` output is then kept in the existing checkpoint metadata cache, keyed by the commit id the ref held. A git object never changes, so the listing is as content-addressed as the blobs the cache already holds.
  - `%(objectname)` comes from the ref itself, so the enumeration reads no object, exactly like main's refname-only listing. The first version asked for `%(tree)`, which parses every commit: one checkpoint whose commit object was missing failed the whole listing and hid its healthy siblings, which the fork pre-review caught. The third commit switches the key.
  - A miss lists the commit id, not the ref. Listing the ref would read whatever it holds now, so a ref that moved after the enumeration would file one commit's listing under another commit's id. That's the same race the cache's version 2 closed for blobs.
  - Listings use the blobs' save path, their age-out of entries not seen this run, and their `active` guard. An older binary ignores the new `ref_listings` field, so the cache version stays at 2.
  - A ref with no usable object id, and callers without a cache (`verify`), keep the per-ref listing.
  - **`fix(export): list every checkpoint ref live while git applies a replacement`**, **`fix(export): read GIT_REPLACE_REF_BASE exactly as git does`**, **`fix(export): count only base+object-id refs as replacements`** and **`fix(export): accept a replace ref whose object id is upper case`.** A replace ref changes what `ls-tree` reads for an object id without changing the id, so a cached listing would hide it. The same for-each-ref call also lists the replace refs as a `<base>*` pattern. The base is `GIT_REPLACE_REF_BASE` exactly as git reads it, with no slash implied, or `refs/replace/` when it isn't set. Only a ref named base plus a full object id counts, in either case, as in git. If any replace ref exists, or the base lies outside `refs/` where for-each-ref can't list it, every checkpoint takes main's live per-ref listing for that load, and nothing is served from or written to the listing cache.
  - `listLocalPerCheckpointRefIDs` uses the same format, so the namespace is listed one way everywhere. It still reads no object.

## Tests

- `TestIdleSnapshotListsNoUnmovedCheckpointRef` (real git) builds three git-refs checkpoints and checks three things. The first load never lists a ref by name. A second load over unmoved refs runs no `ls-tree` and selects the same sessions. After one ref moves, the next load lists exactly one object, the new commit, and reads the new session. It fails on main's listing.
- `TestMissingCheckpointObjectLeavesSiblingsReadable` (real git) deletes one checkpoint's commit object. Both enumerations still list all three ids, the two healthy checkpoints load, and only the broken one is reported unreadable. It fails with `%(tree)`.
- `TestReplaceRefBypassesTheCachedListing` (real git) caches the listings, replaces one checkpoint's commit with `git replace`, and checks that the next load lists all three refs live and reads the replacement's session. It fails without the bypass. `TestUpperCaseReplaceRefBypassesTheCachedListing` repeats it with an upper-case `refs/replace/` id, `TestCustomReplaceRefBaseBypassesTheCachedListing` under `GIT_REPLACE_REF_BASE=refs/custom`, `TestRefSharingTheReplacePrefixKeepsTheCache` checks that `refs/custom-branch` under that base leaves the cache on, and `TestReplaceRefBaseFollowsGit` covers an unset, slashless, slashed, empty and outside-`refs/` base.
- `TestListCheckpointTreeAtWithoutAnObjectListsTheRef`: with an empty, malformed or short object id, the ref is listed as before and nothing is cached.
- `TestCheckpointMetadataCacheRoundTripsRefListings`: ref listings survive save and load next to the blobs, a served listing is carried into the next save, and a file written without `ref_listings` still loads its blobs.
- `TestGroupByCheckpointRootMatchesThePrefixRule`: groups match the old prefix rule, including a longer sibling id, the root itself as a file, and the same id characters split differently.
- Fixtures that scripted `for-each-ref --format=%(refname) refs/entire/checkpoints/` now script the new format. Their stdout is unchanged, because a line without an object id still parses.

`gofmt -l -s .`, `go vet ./...`, `go vet -tags brain_harness ./...` and `go mod tidy -diff` are clean. `go test -tags brain_harness ./... -count=1` and the `-race` run match main: the same five `internal/cli` tests fail on both because the container runs as root, and the race detector reports nothing.

## Not in this PR

@evisdren, a design question before anything touches `git_harden_filters.go`. With this PR in, the filter-driver probe is still half of an idle watch pass: 26 of its 52 git launches per repository on the fixture above. Its comment says re-reading the config on every call is deliberate, so I'd rather ask than send code. I can see two shapes:

1. **Skip the probe for subcommands that never convert worktree content.** That's `rev-parse`, `for-each-ref`, `ls-tree`, `show-ref`, `symbolic-ref`, `config`, `remote get-url`, `log`, `rev-list`, `merge-base`, and `cat-file` without `--filters` or `--textconv`. Clean, smudge and process filters only run when git converts between the worktree and the index, so the override can't change what these commands do. Anything that can run a filter (`diff` against the worktree, `status`, `add`, `hash-object`, checkout paths) would still get a fresh probe. Every command in an idle pass is on that list, so idle probes would drop to zero. The risk is a wrong entry on the list, so the test would arm a driver and run each listed command against it.
2. **Memoize the probe per repository for one tick.** It's simpler, but it widens the gap between probe and use from one spawn to a whole tick. That's the staleness the current comment rules out, for example an include that a pull rewrites mid-tick, or a conditional include on a branch switch.

I'd lean to 1. Would you take either one, or should the probe stay as it is?

Pre-reviewed on the fork in Beehtrix/entire-brain#39 (Codex, Kilo, SonarCloud).
