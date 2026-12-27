# Plan: forecast context use and shape tasks to fit

**Status:** proposal, not started. Written 2026-12-24. Needs the run records
from [plan-run-reliability.md](plan-run-reliability.md) section 6.

**Objective.** Know before the build whether a job is likely to outgrow its
limits, and split it or plan its checkpoints while that is still cheap.

**Out of scope.** Exact token predictions; automatic splitting or queueing.

## 1. Can it be forecast?

**As a range, yes. As a number, no** (high confidence).

[Bai et al. 2026](https://arxiv.org/abs/2604.22750) measured coding agents on
SWE-bench Verified:

- On the same task, the most expensive run typically uses about twice the
  tokens of the cheapest. That spread is a floor under any forecast error.
- Human difficulty labels fit actual use only weakly. So "looks small" at
  intake is a poor predictor.
- Exploring the repository first improves the forecast. An agent's own estimate
  is too low until it is calibrated, and costs about 13% of the task.
- Flagging expensive runs up front avoided about 31% of the cost.

Two limits on the transfer: SWE-bench tasks are bug fixes in large
repositories, and the paper predicts *total* tokens. DARDS needs *peak* context,
which does not multiply with every model call. It may be easier to predict (low
confidence; measured in phase 2).

## 2. What to forecast

| Target | Limit | Why |
|---|---|---|
| Context need of the builder | the handoff push at 257K ([plan-run-reliability.md](plan-run-reliability.md) section 5) | Early handoff |
| Job usage (tokens, API-equivalent cost) | none on the subscription; reported only | Comparison (R4), share of the plan's limits |

**Context need, not `context_peak`.** The trigger ends sessions between 257K
and 312K, so the observed peak would hide how big a job really was. For a job with handoffs:
`need = peak of session 1 + Σ (peak − start) of the later sessions`.

## 3. Method: reference class forecasting

Reference class forecasting: compare a new case with the real outcomes of
similar past cases instead of estimating it from the inside.

**Step A, a deterministic base.** After the spec is written:

```
base = C0 + F
C0 = context of the builder's first model call (measured, per agent version)
F  = tokens of the files spec.md names under Context (bytes ÷ measured bytes per token)
```

**Step B, the growth ratio.** For each finished job: `ratio = need ÷ base`.
It covers exploration, test output, edits and thinking.

**Step C, an upper bound from past ratios** (split conformal prediction). Sort
the *n* ratios; the bound for coverage *c* is the ⌈(n+1)·c⌉-th smallest.

| Coverage | Jobs needed |
|---|---|
| 80% | 4 |
| 90% | 9 |
| 95% | 19 |

**Worked example (invented numbers).** `base` = 20K + 15K = 35K. Nine past
ratios: 1.8, 2.1, 2.4, 2.6, 3.0, 3.3, 3.9, 4.4, 6.2. For 80%: ⌈10 · 0.8⌉ = 8th
value = 4.4. Upper bound 35K · 4.4 = **154K**, size M: no handoff expected.

**Assumption:** new jobs resemble past ones. A new model, builder prompt or
repository starts a new reference class (`agent_config_hash` marks it). One
class for all task types until each has at least 9 jobs.

An LLM estimate is not used. It costs tokens and needs calibration anyway.
Reconsider it only if step C fails section 6.

## 4. Where it runs and what it does

`factory/bin/forecast <job-id>`, deterministic, called by `job advance <id>
build` after the spec is sealed. It writes `forecast.json`.

| Size | 80% bound | Action |
|---|---|---|
| S | ≤ 128K (half the push threshold) | build |
| M | ≤ 257K (the push threshold) | build |
| L | ≤ 480K (about two sessions) | build; one handoff expected, the prompt names a good point for it |
| XL | > 480K | park as `needs-human: size` |

The limits follow `auto_handoff_push_percent` and `auto_handoff_base_tokens`. With
`auto_handoff: false`, L means one expected compaction.

For XL a person chooses: split, raise the limit for this job, or run anyway.
The factory never splits by itself. Child issues are changes to what gets
built, and agents don't prioritize (design §3.1). `./fx split <job>` later opens
the interview with the spec as input and drafts issues linked by `blocked_by`
(needs todo I1).

## 5. Shaping tasks

Rules for intake, the interview and the spec-writer. They work without any
forecast and come first:

1. One observable behaviour per issue. A vertical slice, not a layer.
2. At most 5 acceptance criteria. More: propose a split.
3. The spec names the files to read. Naming more than 8 is a warning.
4. Refactoring and behaviour change are separate issues.
5. Order the criteria so each can be committed alone. These are the checkpoints.

The counts are heuristics (low confidence); check them against the measured need.

**Shrink the input too.** Often cheaper than splitting:

- Test output goes to a file, the agent sees the last 40 lines.
- Read line ranges in long files.
- Broad searches go to a read-only subagent that returns a summary. The builder
  has no `Agent` tool today, so this is a separate decision.

## 6. When may the forecast park a job?

Decide the rule before looking at data. The forecast gates only if, over at
least 30 jobs:

1. 70% to 90% of the 80% bounds held, and
2. its quantile (pinball) loss beats the plain 80th percentile of past needs.

Otherwise it stays a note in `fx show`. At 24 of 30 the 95% interval still runs
from about 63% to 90%, so this rejects a bad forecast; it doesn't prove a good
one.

Watch the escape route: smaller jobs also raise the number of merged jobs. Use
the weighted count (Q25) and total cost per original request.

## 7. Phases

| Phase | Content | Done when |
|---|---|---|
| 0 | Shaping rules 1 to 5 in the intake and spec-writer prompts; test output capped | The seven demo issues get the same intake decisions as before |
| 1 | `context_peak`, start context, `C0`, `F` recorded per builder run | 9 builder runs with complete records |
| 2 | `forecast` runs and logs, never parks; `fx eval forecast` shows coverage and loss | 30 jobs with forecast and outcome |
| 3 | Sizes L and XL act, if section 6 holds | An oversized fixture issue parks with `size`, a small one does not |
| 4 | `./fx split` | A split produces linked issues that wait for a person |

**Tests (pytest, no tokens):** bound for known ratios incl. *n* too small;
missing file in the spec; new `agent_config_hash` starts an empty class; no
history means no parking.
