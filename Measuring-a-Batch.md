# Measuring a Batch

After each batch, compare two things: cost per change, and what the critic caught against what got past it.

## Cost per change

`workflow-cost.py` reads the per-agent transcripts a Claude Code workflow leaves behind, sums tokens by model family, prices them, and prints cost per change against a baseline.

```bash
python3 workflow-cost.py <run-id> --prs 4 --baseline-per-pr 66
```

Point it at a run directory (`.../subagents/workflows/wf_<id>`) or a bare run id, which it looks up under every project in `~/.claude/projects`. Several runs can be given at once.

Prices are notional list prices per million tokens in the `PRICES` table at the top of the script, by family: `opus`, `fable`, `sonnet`, `haiku`. Fable is priced as Opus. A model name it does not recognise is priced as Opus. Edit the table to what you pay.

Measure cost, not tokens. On one comparable task the token count was the same on both models and the whole saving was in the rate.

With `LEAN_MODELS=one` the per-model split does not apply.

## The review log

`log-review.sh` appends one line per review to `review-log.tsv`, or to the path in `REVIEW_LOG`.

```bash
log-review.sh <repo> <pr> <confirmed> <refuted> <blockers> "<categories>" "<caught elsewhere first>" [pre_push] [ci] [review] [escaped]
```

| Column | Meaning |
| --- | --- |
| `date` | UTC date of the log line |
| `repo`, `pr` | The change |
| `confirmed` | Findings that survived refutation |
| `refuted` | Findings the refuter dropped |
| `blockers` | Confirmed findings of blocker severity |
| `categories` | Free text, the kinds of finding |
| `caught_elsewhere_first` | What CI or a review bot had already caught |
| `pre_push` | Findings caught before the push |
| `ci` | Findings caught by CI |
| `review` | Findings caught in review |
| `escaped` | Defects traced back to this change after it merged |

The last four default to 0. `escaped` is filled in later: when a defect is traced back to a merged change, amend that row and do not add a new one. An older eight column log is widened in place on the next write.

## Reading it

Fewer review findings is not a goal. A change with no findings is either a clean change or a weak review, and the count cannot tell you which.

| Claim | What it looks like in the log |
| --- | --- |
| Findings move earlier | `pre_push` rises as a share, and the total does not fall |
| The code is getting better | `escaped` falls |
| The review still works | `review` stays non-zero while `escaped` stays at zero |
| The review has gone soft | `review` falls and `escaped` rises |

The last two rows are identical if you only count findings.

## Batch signals

`retro-signals.sh` prints one TSV row per merged pull request.

```bash
REVIEW_LOG=review-log.tsv retro-signals.sh --since 2026-09-24 owner/repo [owner/repo ...]
```

Per pull request: commits pushed after it opened (fix rounds), failed check runs, days from open to merge, and later pull requests or issues that point back at it as the cause of a fix. With `REVIEW_LOG` set, it counts merged pull requests that have no log entry. It needs `gh` and `jq`, and writes only to stdout.

## What to do with the numbers

- When the critic misses something, add a scripted check. Do not buy a more expensive critic.
- When a critic finds nothing on a tier for three batches, drop it from that tier.
- Feed the rest to the [Retro](Retro).
