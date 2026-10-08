# Settings

Every setting is an environment variable. Set it in the `env` block of your Claude Code settings. An off switch can also go inline in front of one Bash command: `LEAN_ALLOW_SLOP=1 git commit ...`.

## Working mode

`hooks/mode.py` reads these at session start and adds a note for the agent. The defaults print nothing.

| Setting | Values | Default | What it does |
| --- | --- | --- | --- |
| `LEAN_AGENTS` | `many`, `one` | `many` | `one` runs everything in the one session: no subagents or workflows, one ticket at a time, and the critic's hunt and refute as two passes in the same context. The review report then says the finder and the judge shared a context. |
| `LEAN_MODELS` | `mixed`, `one` | `mixed` | `one` keeps every step on the session's model: no cheap drafter and no escalation. A finding not fixed in one round gets one more round, then goes to you. |
| `LEAN_MODEL_CHEAP` | `sonnet`, `opus`, `haiku`, `fable` | `sonnet` | The model that drafts, runs the spec review, and runs the critic's hunt and refute. |
| `LEAN_MODEL_STRONG` | `sonnet`, `opus`, `haiku`, `fable` | `opus` | The model that takes a finding not fixed in one round, or an unsure tier 2 answer. |
| `LEAN_MODEL_FAST` | `sonnet`, `opus`, `haiku`, `fable` | `haiku` | The model for agents that read and report: code search, running the gates, the retro's fact collection. It never judges code. |

Rules that follow from the code:

- Values are trimmed and lowercased, so ` One ` is `one`.
- An unknown value prints a warning and falls back to the default.
- The model settings take Claude Code model aliases, not full model ids. `claude-opus-5-5` is rejected with a warning.
- The model settings are ignored with `LEAN_MODELS=one`.
- Setting `LEAN_MODEL_CHEAP` and `LEAN_MODEL_STRONG` to the same model leaves no escalation step. The note says so.
- Setting `LEAN_MODEL_FAST` to the strong model, while the cheap one differs, prints a warning that the read-and-report agents now cost the most.
- `LEAN_AGENTS=one` with `LEAN_MODELS=mixed`: a session cannot change its own model, so the cheap draft and the escalation happen only when you switch with `/model`. The agent says when a step wants the other model and carries on if you do not switch.

[Models and the Cascade](Models-and-the-Cascade) lists which step uses which model.

## Hook off switches

| Setting | Turns off |
| --- | --- |
| `LEAN_ALLOW_ATTRIBUTION=1` | The attribution block in `public-text.py` |
| `LEAN_ALLOW_SLOP=1` | The slop block in `public-text.py` |
| `LEAN_ALLOW_COMMIT_AUTHOR=1` | `commit-author.py` |
| `LEAN_ALLOW_SCRATCHPAD_ROOT=1` | `scratchpad-root.py` |
| `LEAN_SKIP_STYLE_NOTE=1` | `style-note.py` |
| `LEAN_SKIP_TEST_BEFORE_PUSH=1` | `record-test-run.py` and `test-before-push.py` |
| `LEAN_SKIP_VERIFY_CLAIM=1` | `verify-claim.py` |
| `LEAN_SKIP_DOCS_CONTAINERS=1` | `docs-containers.py` |
| `LEAN_SKIP_LESSON_LOG=1` | `lesson-log.py` |
| `LEAN_SKIP_PR_MERGE_BLOCKED=1` | `pr-merge-blocked.py` |

[Hooks](Hooks) says what each one checks.

## Script settings

| Setting | Script | Default | What it does |
| --- | --- | --- | --- |
| `LEAN_BASE` | `needs-review.sh`, `check-top-level-md.sh`, `check-workflow-keys.py` | `origin/HEAD`, then `origin/main`, then `origin/master` | The base branch to diff against. |
| `LEAN_ALLOW_WIDE_CHARS=1` | `style-scan` | off | Skips the check for characters at or above U+2000, for text in other scripts. |
| `LEAN_NO_PYYAML=1` | `check-workflow-keys.py` | off | Uses the built-in indentation detector even when PyYAML is installed. |
| `LEAN_SYNC_DRY_RESTORE=1` | `sync-default.sh` | off | Prints the restore commands and does not run them. |
| `HEAVY_WAIT` | `heavy.sh` | `300` | Seconds to wait for a lane before exit 75. |
| `HEAVY_LOCK_DIR` | `heavy.sh` | `/tmp/heavy-locks` | Where the lane lock files live. Every agent has to agree on it. |
| `HOLDOUT_BUILD_CMD` | `holdout.sh` | `dotnet build --configuration Release --no-restore` | The build command. |
| `HOLDOUT_TEST_CMD` | `holdout.sh` | `dotnet test --no-build --configuration Release --filter FullyQualifiedName~` | Runs one test class. The test id from the spec is appended. |
| `HOLDOUT_BASE` | `holdout.sh` | `origin/master` | The base branch for the merge base. |
| `REVIEW_LOG` | `log-review.sh`, `retro-signals.sh` | `review-log.tsv` | Path of the review log. |
| `LEAN_DB` | `lean-stats`, every hook, `log-review.sh` | `~/.lean/lean.db` | Path of the `lean-stats` database. |
| `LEAN_STATS=off` | `lean-stats`, every hook, `log-review.sh` | on | Stops every write to the database. |
| `ATTEMPTS`, `SLEEP` | `check-deployed-sha.sh` | `20`, `6` | Retry count and seconds between tries. |
