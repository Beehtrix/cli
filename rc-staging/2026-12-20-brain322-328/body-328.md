Part of #328: its last fix bullet. @peyton-alt, thanks for the report. The rest of the issue, a LAN Ollama opt-in and auto preferring Ollama, weakens the on-box guarantee, so it's a product call and this PR doesn't touch it.

## Problem

`ENTIRE_BRAIN_OLLAMA_URL` is read only by `--agent ollama`, and auto never selects Ollama: `defaultRefreshAgent` tries the detected harness, codex, then claude. Auto now prints `agent: auto-selected codex ...` before it spends, but nothing says the URL went unused. That's the issue's repro: a LAN URL set, `auto`, and `codex exec` running.

## Change

- `distill` and `refresh --agent auto`, through `resolveRefreshAgentAnnounced`, print a note under the auto-selected line:
  `agent: note: ENTIRE_BRAIN_OLLAMA_URL is set but not used: auto-selection picked codex and never picks Ollama (distill uses it with --agent ollama --model <name>)`
- `setup` adds the same text as a report warning, in text and `--json`, when it resolves auto. The watch plan pins that agent, so setup is where an ignored URL lasts longest.
- A URL that `--agent ollama` would refuse, such as the issue's LAN address, gets `..., and --agent ollama would refuse this URL because it only accepts Ollama on this machine (localhost or 127.0.0.1)` instead, so the hint never points at a flag that fails.
- The URL itself is never printed, since it may carry credentials. An explicit `--agent codex` gets no note, and `distill --json` stays silent, like the auto-selected line.
- The hint names distill because seed synthesis and setup's `--agent` don't take `ollama`.
- `docs/reference.md` gets an `ENTIRE_BRAIN_OLLAMA_URL` row in the environment table. A second commit corrects the comment on distill's no-agent error, which said ollama is auto-selected ahead of the cloud agents.

## Tests

- `TestResolveRefreshAgentNotesIgnoredOllamaURL`: a loopback URL with codex picked gets the note after the auto-selected line, with the distill hint. A LAN URL with credentials gets the refusal wording, no hint, and neither the host nor the password appears. No agent found, or a blank variable, gets no note.
- `TestIgnoredOllamaURLNoticeOnlyForCloudAgents`: no notice for `none`, `ollama` or an empty agent, and an unparseable URL gets the refusal wording.
- `TestSetupWarnsWhenAutoIgnoresOllamaURL`: setup's `--json` report carries the warning when auto picks codex, and not when `--agent codex` was typed. It fails without the setup change.

`gofmt -l -s .`, `go vet ./...` and `go vet -tags brain_harness ./...` are clean. In the cloud container, `go test ./... -count=1` fails only tests that also fail on main 22e5bdfa there (three root-only `internal/cli` tests and the two `TestRootCommandPatterns*` tests).

Pre-reviewed on the fork in Beehtrix/entire-brain#41.
