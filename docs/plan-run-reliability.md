# Plan: run reliability, handoffs and metrics

**Status:** proposal, not started. Written 2026-12-24 against `main` @ 848dbc1
and Claude Code 2.1.357. Order of work and approvals:
[plan-implementation.md](plan-implementation.md). Task sizing:
[plan-context-forecast.md](plan-context-forecast.md).

**Objective.** No agent run can block a slot forever, a crash loses at most the
work since the last checkpoint, and every break is counted.

**Out of scope.** A workflow engine (section 7), handoffs in `/factory run`
(no driver watches it), automatic tuning of any limit.

Labels: **[code]** read in the repo, **[docs]** Claude Code documentation,
**[seen]** observed on 2.1.357, **[spike]** assumed, must be tested first
(section 8).

## 1. What exists and what is missing

Exists **[code]**: one result file per agent, one resume when it is missing,
then park; stage state on disk; a restarted driver stops leftover agents and
resumes each job from its stage (`test_a_killed_driver_resumes_where_it_stopped`).

| # | Gap | Evidence | Effect |
|---|---|---|---|
| G1 | No time limit on agents | `Driver.wait()` polls until the process ends | One hung agent holds the only slot (`concurrency: 1`) |
| G2 | Session id known only from the final JSON | `Driver.session()` reads the output file | After a crash: no resume, no kept transcript |
| G3 | No mid-round state | `build.md` is written at the end of a round; `build_purpose(resumed)` points the new builder to it | The successor finds commits and unexplained edits |
| G4 | Exit reason is ignored | `finished()` only checks whether the file exists | An expired sign-in looks like a missing file: every queued job is resumed once, then parked |
| G5 | Nothing keeps runs on the subscription, and the API-equivalent cost figure is wrong: unpriced models count as $0 | `advance()`, `cost_usd()`; the price table has no `claude-opus-5-6` or `claude-sonnet-5-6`, which `opus` and `sonnet` resolve to since 2.1.354 | An API key in the environment would be billed unnoticed; the comparison figure is too low (it only warns) |

## 2. Limits and billing (G1, G5)

`factory/config.json`:

```jsonc
"run_limits": {
  "default": { "wall_minutes": 30,  "idle_minutes": 25 },
  "builder": { "wall_minutes": 120, "idle_minutes": 25 }
},
"max_attempts": 3,        // per job, round and agent; survives a driver restart
"max_continuations": 2    // planned handoffs per round
```

The numbers are starting values (low confidence). Replace them with p95 of the
measured wall time per agent after 20 runs.

- **Wall limit:** time since spawn.
- **Idle limit:** time since the transcript last grew. It must exceed the
  longest silent step. A Bash call may run 10 minutes and a hook 10 minutes by
  default, and the builder's Stop hook runs the checks. 25 minutes covers both
  in a row.
- **Stopping:** SIGTERM, 20 seconds grace, then kill the group. On SIGTERM
  Claude Code ends running Bash commands, runs `SessionEnd` hooks and exits 143
  **[docs]**.

**Billing: the subscription, no extra cost** (design §1, decided 2026-12-19). On
the owner's sign-in `claude -p` draws from the plan's usage limits
([help center](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan);
a change announced for June 2026 is paused, so check again after plan changes).

- **No dollar cap.** `max_cost_usd: null`. The dollar figure is API-equivalent, not
  a bill, so it must not stop a job. It stays as a comparable number (R4).
- **What stops a runaway instead:** wall and idle limit, `max_attempts`,
  `max_continuations`, `max_rounds`. They also protect the plan's limits.
- **An API key would bill for real.** With `-p`, `ANTHROPIC_API_KEY` is always used
  when present, ahead of the subscription **[docs]**. `drive` and `fx doctor`
  therefore refuse to start when `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`,
  `ANTHROPIC_PROFILE`, the federation variables or a cloud provider switch
  (`CLAUDE_CODE_USE_*`) is set, or a settings file has an `apiKeyHelper`.
  Exception: `max_cost_usd` holds a number. Then API billing is a deliberate
  choice, and the cap applies, also as `--max-budget-usd` per run.
- **Usage credits would bill for real.** If they are switched on in the claude.ai
  settings, work continues past the plan's limits at API rates
  ([help center](https://support.claude.com/en/articles/12466728-troubleshoot-claude-error-messages)).
  The owner keeps them off (Settings > Usage); `fx doctor` prints a reminder.
- **At a plan limit** the driver waits for the reset (`usage_limit`, section 3).
- **Unpriced model:** use the highest price in the table and mark the job, so the
  comparison isn't silently too low.

## 3. Session ids and recovery (G2, G4)

1. `Agent` gets a `uuid4` before the process starts. It goes into `drive.json`
   and the `spawn` event first, then into `--session-id`. The CLI returns the
   same id **[seen]**.
2. A second process for the same session uses `--resume <id>`.
3. `claim()` reads the ids of leftover agents, stops them, runs `job ran` for
   each (their transcript and cost are lost today), then applies the ladder.

**Exit reason**, from the JSON result, the exit code and the driver's own action:

| `exit_reason` | Signal | Next |
|---|---|---|
| `ok` | valid result file | advance |
| `missing_file` | clean exit, no file | resume the session once, then park (as today) |
| `handoff` | valid handoff after a request | new session, not counted as an attempt |
| `crash` | no JSON result | resume once; then new session from the handoff |
| `timeout_idle` | driver stopped it | as `crash` |
| `timeout_wall` | driver stopped it | park: the job is too big or looping |
| `budget` | `error_max_budget_usd` **[docs]**; only with `max_cost_usd` set | park: another run only adds cost |
| `context_limit` | "Prompt is too long" **[spike]** | new session from the handoff |
| `api_error` | `is_error: true`, `terminal_reason: api_error` **[seen]** | wait 1, 5, 15 minutes; then stop the driver |
| `auth` | as above, sign-in text **[seen]** | **stop the driver, park nothing** |
| `usage_limit` | plan limit reached **[spike]** | start nothing until the reset, then resume; not an attempt |

`is_error` matters: an API failure still reports `subtype: "success"`
**[docs, seen]**.

`max_attempts` is counted from `runs.jsonl`, not from memory. Otherwise a job
that crashes the driver gets fresh attempts at every restart.

## 4. Handoffs (G3)

### 4.1 Who writes one

A handoff exists so that a successor in the *same role* can continue. Most
agents already leave exactly that: their result file.

| Agent | Handoff | Reason |
|---|---|---|
| Builder | **yes** (decided 2026-12-24, Q39) | Long, stateful, expensive to repeat |
| Intake, spec-writer, approver | their result file | Short; a restart is cheaper than a handoff |
| Reviewers | their review | Round N+1 already reads the own review of round N |

A handoff never replaces a result file: only `build.md` with `STATUS: READY`
moves a job on.

### 4.2 Two layers

A crashed agent can't write anything. So:

- **Checkpoint (agent):** after each acceptance criterion passes, the builder
  commits, pushes and overwrites its handoff. A crash costs one criterion.
- **Machine handoff (driver):** on every abnormal end the driver writes the
  facts: commits of this round, `git status`, diff stat, exit reason, tokens,
  duration. No transcript text, because transcripts stay with the orchestrator
  (design §10).

The successor gets both. Where they disagree, git wins.

### 4.3 Location

```
factory/jobs/<job-id>/handoffs/r<N>-builder.md           the current checkpoint
factory/jobs/<job-id>/handoffs/r<N>-builder-<k>.md       kept when session k ends
factory/jobs/<job-id>/handoffs/r<N>-builder-<k>-machine.md
```

No `fx_` prefix. `factory/jobs/` is gitignored and already separates factory
output from any other handoff in a repository.

### 4.4 Format

```markdown
HANDOFF: CONTINUE
AGENT: builder   ROUND: 1   COMMIT: <sha>
REASON: checkpoint | auto-handoff

## Done          criterion number → evidence (command and result)
## In progress   file, what is half done
## Next step     one concrete action
## Decisions     decision — why — rejected alternative
## Dead ends     what was tried and why it failed
```

At most 120 lines. `job check-handoff` accepts it only if the header parses,
`COMMIT` is the pushed tip, the worktree is clean and all sections exist.

**The successor treats it as a claim.** It re-runs the checks for "Done". The
sealed spec and tests outrank the handoff.

### 4.5 Changes to existing parts

- **Stop hook.** `gate --hook` sends a builder with failing checks back to
  work. It must let a *requested* handoff through. The request is a marker the
  driver writes, so a builder can't escape failing checks by writing a handoff
  unasked.
- **`finished()`** looks for a valid handoff before it reports a missing file.
- **A continuation is not a new round.** `max_rounds` counts rework,
  `max_continuations` counts size.
- **Guard.** The builder may write its handoff. Reviewers may not read
  `handoffs/`; the approver may.

### 4.6 What goes into the repository

Only the reasons that outlive the job:

- `build.md` gets a `## Decisions` section in the format above.
- At merge a script copies it to `docs/decisions/<job-id>.md`, next to
  where `add_acceptance_to_suite` commits the tests, and the gate runs again.
- No decisions, no file. At most 40 lines. HTML comments and invisible
  characters are stripped, because later agents may read the text.
- The path is guarded; only the script writes there.
- Architecture decisions still belong in `docs/adr/` (design §4.1).
- **Reviewer handoffs stay out.** What a review changed is in the code, what it
  rejected is in `build.md`, and the review itself stays in the job folder.

## 5. The handoff trigger

**Decided by the owner on 2026-12-24:** push the builder towards a handoff at 70%
of 367K tokens, force it at 85%. Switchable with `auto_handoff`.

### 5.1 Configuration

`factory/config.json`:

```jsonc
"auto_handoff": true,                  // false: no trigger, Claude Code compacts
"auto_handoff_base_tokens": 367000,
"auto_handoff_push_percent": 70,       // 256,900 tokens: ask
"auto_handoff_force_percent": 85       // 311,950 tokens: enforce
```

- **Changing them.** In `config.json` or with `./fx config`, like `auto_merge` today:

  ```bash
  ./fx config auto_handoff off
  ./fx config auto_handoff_push_percent 65
  ./fx config auto_handoff_force_percent 80
  ./fx config auto_handoff_base_tokens 300000
  ```

  A change applies from the next `drive` start. Each run record holds the values
  it ran with, so runs with different thresholds stay comparable.
- **Why 367K and not the model's window.** The models run with a 1M window, but
  Claude Code's default window is 400K and it compacts at about 367K **[docs]**.
  The handoff has to come before that. After 85% about 55K tokens of room remain.
- **Why two stages.** A hard stop at 70% can cut the builder off in the middle of
  an edit, or just before it is done. Between 70% and 85% it has about 55K tokens
  to reach a clean point by itself.
- **Fixed base.** Anthropic can change the default per model or version. `drive`
  therefore starts every agent with `--autocompact 400k`, so the base stays true.
- **Validation.** `./fx config` rejects the value and `drive` refuses to
  start unless 10 ≤ push < force ≤ 90 and the base is at most 367K.
- **Off** means: no request, no forced stop. Checkpoints (4.2) and crash recovery
  still work, and compactions are counted.
- The trigger covers the builder only (Q39). Another agent that gets this long
  is compacted, and the run record shows it.
- It works in `drive`. The interactive `/factory run` has no driver watching it.

### 5.2 Mechanism

The driver measures, a hook delivers, the guard enforces. The driver polls
anyway, and the logic stays independent of Claude Code (design §17.4).

**Measuring.** After each poll the driver reads the last assistant record in the
transcript: `input + cache_read + cache_creation` tokens. The hook input can't
replace this: its `context_window` holds the window size, not the tokens used
**[docs]**. The file may lag by a message **[docs]**; the room after 85% covers
that. The driver writes the stage (`push` or `force`) to the marker
`factory/jobs/.drive/<session>.handoff`.

**Push, from `auto_handoff_push_percent`** (70%)

1. A `PostToolUse` hook (`factory/bin/handoff-signal`) sees the marker and tells
   the agent: finish the criterion you are on, then commit, push, write the
   handoff and stop. If the whole job is nearly done, finish it instead
   **[spike]**.
2. All tools stay available. The hook repeats the request every 5 percentage
   points until the force stage (75% and 80% by default), not after every call.
3. The Stop hook lets the agent stop with a valid handoff, even if checks fail.

**Force, from `auto_handoff_force_percent`** (85%)

4. The guard allows only reading, `git status/diff/add/commit/push` and writing
   the handoff file. Every other call is denied with the reason "hand off now:
   commit the work as it is".
5. No valid handoff after 10 more tool calls or 10 minutes: the driver stops the
   agent and continues from the last checkpoint and the machine handoff. This
   counts as a **missing handoff**.

**Afterwards** the driver starts a new builder session from the handoff, in the
same round. After `max_continuations` (2) the job parks as `needs-human: size`.

A `PreCompact` hook only records compactions. Blocking there would come too
late: at the hard limit the request fails **[docs]**.

### 5.3 Is 70/85 right?

Starting values (medium confidence). The run records decide: if more than about a
third of the triggered handoffs are forced, the push comes too late or the
request isn't followed. If successors often redo work, handoffs come at bad
points, and a later push may help.

### 5.4 Handoff or compaction: an experiment

The evidence conflicts. Anthropic needed fresh sessions with a handoff for
Sonnet 4.5, and dropped them for Opus 4.5 in favour of automatic compaction,
because resets add complexity, tokens and latency
([source](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
Evidence strength: medium, one team, older models.

The switch makes this testable on the same jobs. Both arms must act at the same
size, otherwise the test compares sizes instead of methods. So run the handoff arm
first:

| Arm | Setting | Acts at |
|---|---|---|
| Handoff | `auto_handoff: true` | 257K to 312K; note the median |
| Compaction | `auto_handoff: false`, `--autocompact` = that median + 33K | the same median (compaction runs about 33K below the window; derived from the two values in the docs) |

Measure first-round gate pass, rounds and tokens.

## 6. Metrics

One line per agent run in `factory/jobs/<job-id>/runs.jsonl`, written by `job`:

```
run_id, session_id, attempt, continues_run, job, stage, round, agent, mode
model_requested, model_actual, effort, agent_config_hash, claude_version
started, ended, wall_s, turns
tokens_in, tokens_out, cache_read, cache_write, cost_usd, priced
context_peak, compactions, context_at_handoff
auto_handoff, handoff_push_percent, handoff_force_percent, handoff_base_tokens
exit_reason, terminal_reason, exit_code
handoff_expected, handoff_written, handoff_valid, handoff_stage (push | force | none)
result_file, first_line
```

`agent_config_hash` covers agent file, model, tools and hooks (todo O3). Job
folders stay the source of truth. The interactive `/factory run` fills what it
knows and leaves the rest empty.

| Metric | Definition | Read it with |
|---|---|---|
| Break rate | runs ending in `crash`, `timeout_*`, `context_limit`, `api_error`, `missing_file` ÷ all runs | by `exit_reason` and agent |
| Missing handoffs | expected − valid | ÷ **expected**, never ÷ all runs |
| Forced share | handoffs at stage `force` ÷ all triggered handoffs | recovery success |
| Recovery success | broken or continued runs whose stage later finished without a person ÷ all such runs | break rate |
| Continuation overhead | tokens of the successor before its first edit | recovery success |
| Context peak | p50, p80, p95 per agent | first-round gate pass |
| Compaction rate | runs with ≥ 1 compaction ÷ runs | context peak |
| Unpriced runs | runs with `priced: false` | must be 0 |
| Decision time | `needs-human` → human action (todo P1) | already in `events.jsonl` |

`handoff_expected` is true for every builder run that ended by request or
abnormally after its first commit.

- Report counts and a 95% Wilson interval, not a bare rate. 0 breaks in 20 runs
  still allows a true rate of up to 16%.
- Pair rates (Goodhart): a perfect handoff rate with poor recovery success
  means well-formed, useless handoffs.

These answer R1 (setups), R2 (guardrails) and R4 (cost).

## 7. Why no workflow engine yet

An engine offers retries, timeouts, resume and a run history. Method: first
principles, comparing each function with what is missing.

| Function | Engine | DARDS after this plan |
|---|---|---|
| State survives a crash | yes | yes, `job.json` and `events.jsonl` |
| Timeouts, retries, attempt count | configured | about 150 lines in `drive` (estimate) |
| Resume **inside** an agent run | only from progress your code records | the same checkpoint is needed |
| Wait days for a person | yes | yes, `needs-human` |
| Several workers or machines | yes | no |
| Run history UI | yes | `fx trace`, dashboard |

The hard part is the checkpoint, and no engine writes it. An engine would also
create a second owner of state beside `factory/bin/job`.

**The operating system is no argument.** WSL2, Linux containers and Docker are
available, so Airflow, Prefect and Temporal can all run here.

**Revisit when** agents run on more than one machine, concurrency exceeds about
5, or recovery success stays below 90% after step 7. As a learning experiment
Temporal is the best fit (medium confidence): one activity per agent run,
calling the same `job` commands, compared with `drive` on the same jobs.

## 8. Spikes (live; SP2 before step 7, the others before step 5)

The Claude Code CLI was not signed in where this plan was written. Put the
checks in `factory/tests/live/`, run by hand, not in CI.

| # | Question | If it fails |
|---|---|---|
| SP1 | Does the transcript grow during `claude -p`, with usage per message? | Use `--output-format stream-json` |
| SP2 | Does the builder follow `additionalContext` and stop with a handoff? | Without the push, the force stage still works: the driver stops the agent and resumes the session once with the handoff request as prompt |
| SP3 | Does `--resume` work after SIGTERM and after a hard kill? | New session from the handoff only |
| SP4 | Can the driver see that a run continues on usage credits? | Rely on the owner's setting and the reminder |
| SP5 | What does the JSON look like at a plan limit and at the context limit? | Match the message text |

## 9. Tests

`fake_claude.py` learns to exit without a result, return the seen auth error,
write a growing transcript, write a handoff and honour `--session-id`. pytest,
no tokens:

- hung builder: stopped by idle and by wall limit, slot freed
- driver killed mid-build: same session resumed, transcript kept
- expired sign-in with three queued jobs: none parked
- third crash across two driver restarts: parked
- requested handoff with failing checks: accepted; unrequested: refused
- push at 70%: request delivered, no tool denied, voluntary handoff accepted
- builder finishes between push and force: `build.md` counts, no handoff needed
- force at 85%: other tools denied, successor starts
- `auto_handoff` off: same transcript, no marker, nothing denied
- force ignored for 10 tool calls: agent stopped, counted as missing handoff
- push ≥ force, or base out of range: `./fx config` rejects it, `drive` does not start
- changed percentages: push and force fire at the new token counts
- `ANTHROPIC_API_KEY` set and `max_cost_usd: null`: `drive` does not start
- continuation keeps the round number
- unpriced model: highest price used, job marked
- reviewer reads `handoffs/`: denied

## Sources

- Claude Code: [hooks](https://code.claude.com/docs/en/hooks.md),
  [CLI](https://code.claude.com/docs/en/cli-reference.md),
  [headless](https://code.claude.com/docs/en/headless.md),
  [auto-compaction and aliases](https://code.claude.com/docs/en/model-config.md),
  [result types](https://code.claude.com/docs/en/agent-sdk/agent-loop.md)
- Temporal: [long-running activities](https://docs.temporal.io/design-patterns/long-running-activity)
