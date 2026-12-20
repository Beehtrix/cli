Fixes #322. @leine4550, thanks for the report. #330 fixed this for distill, and the issue's last line predicted seed would need the same: it still passed its prompt on the command line.

## Problem

`seedAgentCommandArgs` passes the seed prompt as an argument: `--system-prompt <prompt>` for claude, and the positional prompt for codex. The prompt is short (1,442 bytes for the quick phase), so cmd.exe's 8,191-character limit from the report isn't what goes wrong here. The newlines are. On Windows, npm installs `claude` and `codex` as `.cmd` shims, Go runs a `.cmd` file through cmd.exe, and cmd.exe ends the command line at the first newline.

I checked this on a GitHub-hosted `windows-latest` runner (Windows Server 2025, 10.0.26100). Fake `claude` and `codex` packages were installed with `npm install -g`, so the shims were npm's own, and they recorded what arrived from `runSeedAgentPhase` on main:

| case | prompt the agent received |
| --- | --- |
| seed, claude-code (`--system-prompt`) | 125 of 1,442 bytes, the first line only |
| seed, codex (positional) | 125 of 1,442 bytes, the first line only |
| control: the same text with newlines replaced by spaces | all 1,442 bytes |
| control: `first line\nsecond line` | `first line` |

Nothing reports an error. The agent runs and the phase can still succeed, but the agent never sees the required artifact names, the history-gap rules, or the section list.

## Change

Seed now uses distill's off-argv channel. `seedAgentCommandArgs` parks the prompt behind `DistillAgentPromptMarker`, and `runSeedAgentPhase` passes the argv through `prepareAgentExec` after the model and effort injectors. Claude reads the prompt from `--system-prompt-file` (a 0600 file in a 0700 temp directory, removed when the phase returns). Codex reads `exec ... -` from stdin, with the seed packet in a `<stdin>` block after the prompt, which is the shape codex builds itself from a positional prompt plus piped stdin. A `--agent command` argv is left alone, as in distill.

With this change, the same runner received all 1,442 bytes for both agents, through `--system-prompt-file` and stdin.

## Tests

- `TestSeedAgentPromptSurvivesCmdShim` (Windows only) puts `claude.cmd` and `codex.cmd` shims that forward `%*` in front of the fake seed agent, then runs a phase for each agent through real cmd.exe. The agent must receive the whole prompt, and no argument may contain a newline. It passed on that runner and fails on main.
- The fake seed agent now reads the prompt from the channel the real agent would use, and `assertFakeSeedAgentLog` checks that the received prompt equals `seedAgentPrompt(phase)` and that no argument carries a newline.
- The argv builder tests check that the prompt sits behind the marker and that claude's argv has no `--system-prompt`.

`gofmt -l -s .`, `go vet ./...`, `go vet -tags brain_harness ./...` and `GOOS=windows go vet ./internal/cli/...` are clean. In the cloud container, `go test ./... -count=1` fails only tests that also fail on main 22e5bdfa there (three root-only `internal/cli` tests and the two `TestRootCommandPatterns*` tests).

Pre-reviewed on the fork in Beehtrix/entire-brain#41.
