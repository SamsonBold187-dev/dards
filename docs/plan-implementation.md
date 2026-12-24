# Plan: from decisions to code

**Status:** proposal, not started. Written 2026-12-24 against `main` @ 848dbc1.
Merges milestone 1 of [FACTORY_TODO.md](FACTORY_TODO.md) with
[plan-run-reliability.md](plan-run-reliability.md) and
[plan-context-forecast.md](plan-context-forecast.md) into one order.

**Objective.** The code does what [FACTORY_DESIGN.md](FACTORY_DESIGN.md) decides.

**Out of scope.** Task-type profiles, moving the factory out of the target
repository (branch `docs/external-factory-plan`), any `on demand` todo.

## 1. Decided, but not in the code

The decisions of 2026-12-18 and 2026-12-19 lived on the unmerged branch
`docs/factory-design`. No code was changed for them. Checked on `main`:

| Decision | Code today | Todo | Step |
|---|---|---|---|
| Human approves by default | `"auto_merge": true` | C1 | 2 |
| Design docs protected | not in `protected_paths` | A5 | 2 |
| No web tools for agents, checked | no agent has them; nothing checks it | S5 | 2 |
| Code and security reviewers are spec-blind | both prompts say to read `spec.md` and `build.md`; the code reviewer also `acceptance.py` | C2 | 3 |
| Transcripts only for the orchestrator | the guard matches writes and Bash, never Read, Grep or Glob | C3 | 3 |
| Configuration hash per run | missing | O3 | 4 |
| Decision time logged | timestamps exist, no metric | P1 | 4 |
| Containers for every agent run | a manual recipe only | S1, C4 | 6 |
| Interview creates issues | missing | I1 to I3 | 8 |
| Package allowlist | missing | S4 | 9 |
| Subscription only, no extra cost (2026-12-19) | a $5 cap on a figure that is no bill; no check for an API key | L1 | 1 |
| Handoff: push at 70%, force at 85%, `auto_handoff` (2026-12-24) | missing | L6 | 7 |
| Gate in a container (2026-12-24) | runs on the host | L8 | 6 |
| No native Windows support (2026-12-24) | `fx.cmd`, Windows branches, Windows CI jobs | L9 | 6b |

Already done, though the register said `in review`: A1, A2, A3.

## 2. Rules for the work

- One step = one branch = one pull request. The factory can't build these
  itself, because the paths are guarded.
- Each step ends with `python3 -m pytest factory/tests -q` (258 passed on the
  baseline) and `bash factory/checks.sh` green.
- New behaviour gets a test in `factory/tests/` with `fake_claude.py`.
- A step that changes a decision updates `FACTORY_DESIGN.md` §11 and
  `FACTORY_TODO.md` in the same pull request.
- Claude Code decides small reversible things alone and lists them in the pull
  request under "Decisions taken".

**Ask the owner first:** anything that spends plan usage or money (live spikes,
real runs), changing a `[DECIDED]` item, a new dependency, deleting files, every
merge into `main`.

**Start a step with:** `Implement step <n> of docs/plan-implementation.md. Read
the documents it names first. Stop before anything section 2 reserves for me.`

## 3. Steps

### Step 1: stay on the subscription

*Files:* `factory/config.json`, `factory/bin/job`, `drive`, `bench`, `fx`,
`docs/container.md`. Spec: billing part of section 2 in
[plan-run-reliability.md](plan-run-reliability.md).

1. `max_cost_usd: null`. The code already treats that as no cap.
2. `drive` and `fx doctor` refuse to start when an API key or another paid
   credential would be used, unless `max_cost_usd` holds a number.
3. `docs/container.md` recommends the subscription sign-in or
   `CLAUDE_CODE_OAUTH_TOKEN` instead of `-e ANTHROPIC_API_KEY`.
4. Prices for `claude-opus-5-6` and `claude-sonnet-5-6` (same as 5.5, checked
   2026-12-24); an unknown model at the highest price. Only for the comparison
   figure.

*Done when:* with `ANTHROPIC_API_KEY` set, `drive` stops before any agent starts;
without it, a demo job above $5 API-equivalent keeps running.

### Step 2: decided configuration

*Files:* `factory/config.json`, `factory/bin/job`, `factory/bin/gate`.

1. `auto_merge: false`. The code then parks an approved job and tells the
   person to merge the branch by hand. Change that text to `./fx approve`,
   which already does it safely. Tests that expect an automatic merge set the
   value themselves.
2. `docs/FACTORY_*.md` and `docs/plan-*.md` in `protected_paths`.
3. The gate fails if an agent definition lists `WebSearch` or `WebFetch`.

*Done when:* a demo job stops at `needs-human` after approval and
`./fx approve` merges it.

### Step 3: reviewers read only what they may

*Files:* `reviewer-code.md`, `reviewer-security.md`, `approver.md`,
`factory/bin/guard`, `job`, `drive`, all frontmatter
matchers.

1. `job` writes `round-<N>/diff-summary.md`: commit, files, stats. No builder
   prose.
2. The two prompts read base `AGENTS.md`, the diff, `diff-summary.md`,
   `checks.md` and their own last review. Nothing else from the job folder.
3. Split the guard role `reviewer` into `reviewer-blind` (code, security) and
   `reviewer-spec` (UX, UI).
4. The guard also handles Read, Grep and Glob, in `drive` and in every
   frontmatter:
   - `transcripts/` denied for all agents
   - `reviewer-blind`: allowlist inside `factory/jobs/`
   - a search whose root *contains* a denied folder is denied too, also when no
     path is given
5. Bash (`cat spec.md`) is matched on a best-effort basis. **The real barrier is
   step 6**, where denied files are not mounted.
6. **Moved duty.** Today the code reviewer checks that acceptance tests aren't
   dodged and that the spec is met. Spec-blind, it can't. The approver takes
   both over until hidden random inputs exist (T1). Remove `[spec-gap]` from
   the blind reviewers' labels.

*Remaining leaks, accepted and documented:* the job id and branch name hold up
to four words of the issue title; `checks.md` shows acceptance test names; code
comments can carry spec text. All reach a role that can only block.

*Done when:* tests prove each denied read, and `fx trace` of a demo job lists no
`spec.md` or `build.md` read by a blind reviewer.

### Step 4: run records

*Files:* `job`, `drive`, `fx`, `dashboard.html`. Spec:
[plan-run-reliability.md](plan-run-reliability.md) section 6.

1. `runs.jsonl` with all fields the driver knows today, `agent_config_hash`
   included (O3).
2. Cost per station (P6) and decision time (P1).
3. `./fx metrics`: counts, rates and intervals.

*Done when:* a demo job yields one complete record per agent run.

### Step 5: limits, session ids, recovery

*Files:* `drive`, `portable.py`, `job`, `config.json`, `fake_claude.py`. Spec:
sections 2 and 3 there. **Run spikes SP1, SP3, SP4 and SP5 first** (needs the
owner's sign-in and some plan usage).

1. A small `Runner` class: `start`, `poll`, `stop`, `result`, `context_tokens`.
   Today's behaviour is its first implementation (todo M1, pulled forward).
   Without it, step 6 rewrites the time limits: killing the `docker run` client
   does not reliably stop the container.
2. Session id before start, wall and idle limits, exit reasons,
   recovery ladder, attempts counted from `runs.jsonl`.

*Done when:* the first four tests of section 9 there pass, and one real builder,
killed by hand, finishes its round.

### Step 6: containers

*Files:* `Runner`, `config.json`, `fx doctor`, `docs/container.md`, an image
definition. Spec: `FACTORY_DESIGN.md` §6.3.

1. `ContainerRunner`: one named container per agent run, stopped by name.
2. Mounts per role. Worktree: read-write for the builder, read-only for the
   others. Job folder: only the files the role may read. `config.json` and
   `.claude/` read-only.
3. A persistent session folder per job outside the agent's view, otherwise
   `--resume` finds nothing after the container is gone.
4. Egress only to the hosts §6.3 names. Credential from `claude setup-token`,
   tested early.
5. `containers: true` by default; no runtime stops the run; `false` warns at
   every start.
6. **The gate runs in a container as well** (decided 2026-12-24, Q41). It executes
   tests and code the builder wrote. No model credential and no network.

The driver runs in WSL2 or Linux and starts the containers.

*Done when:* from inside a reviewer container, `spec.md`, the home folder and a
foreign host are unreachable, a test that writes to the home folder during the
gate leaves the host untouched, and a demo job reaches `needs-human` approval.

### Step 6b: drop native Windows support

Decided 2026-12-24 (Q42), only after step 6 works. A Windows machine uses WSL2 or
containers.

1. Remove the Windows jobs from `.github/workflows/factory-tests.yml`, `fx.cmd`,
   and the Windows branches in `portable.py`, `drive`, `job`, `fx` and their tests.
2. `fx doctor` on native Windows stops and points to WSL2.
3. `README.md`, `docs/local-mode.md` and `docs/run-an-issue.md` describe WSL2
   instead of Git Bash and PowerShell.

*Done when:* the suite passes on Linux and no code asks for native Windows apart
from that check in `fx doctor`. The pull request lists every deleted file.

### Step 7: checkpoints, handoffs and the trigger

*Files:* `builder.md`, `guard`, `gate`, `drive`, `job`, `config.json`, `fx`, new
`handoff-signal`. Spec: sections 4 and 5 of
[plan-run-reliability.md](plan-run-reliability.md). **Run spike SP2 first.**

1. Builder checkpoint per criterion, `job check-handoff`, machine handoff,
   continuation without a new round.
2. The handoff trigger: push at 70%, force at 85% of 367K tokens, switch
   `auto_handoff`. All four values can be set with `./fx config`.
3. `## Decisions` in `build.md`, copied to `docs/decisions/` at merge (Q40).

Two pull requests: 1 and 3, then 2.

*Done when:* a builder killed after its second criterion is continued by a new
session that does not redo the first two; and with the base set low for the test,
a real builder hands off by itself after the push, is made to at the force stage,
and its successor finishes the round, while `auto_handoff: false` leaves the same
job alone.

### Step 8: interview

I2, I3, then I1. Spec: `FACTORY_DESIGN.md` §4.5, §5.2, §5.7. Include the shaping
rules from [plan-context-forecast.md](plan-context-forecast.md) section 5.

*Done when:* a rough idea becomes a queued issue only after an explicit yes, and
the interviewer role can't queue it itself.

### Step 9: package allowlist

S4 with the wheelhouse. **Blocked by Q38.** Spec: `FACTORY_DESIGN.md` §6.3.

**Milestone 1 is reached here.**

### Step 10: forecast

Phases 0 to 2 of [plan-context-forecast.md](plan-context-forecast.md). Phase 0
can go in any time after step 3, phase 1 comes with step 4. Phase 3 only if its
rule holds.

### Step 11: handoff against compaction

The experiment in section 5.4 of [plan-run-reliability.md](plan-run-reliability.md),
with `auto_handoff` as the switch. Needs jobs large enough to reach the trigger;
the seven demo issues probably don't.

Then continue with the `next` list in [FACTORY_TODO.md](FACTORY_TODO.md).

## 4. Why this order

- 1 to 3 are small and close known holes.
- 4 before 5: otherwise nobody can say whether recovery helped.
- 5 before 6: containers need a `Runner` that can stop and resume.
- 6 before 8 and 9: real issues bring untrusted text.
- 7 after 5 and 6: the trigger uses the runner's token count and its way to stop
  an agent, and has to work inside containers.
- 6b after 6: until containers work, native Windows is still a fallback.
- 11 last: it needs step 7 and enough data.

Steps 8 and 10 can move forward without harm. Steps 5 and 6 can't be swapped
cheaply.

## 5. Open questions

| Q | Question | Recommendation |
|---|---|---|
| Q38 | Does a developer's acceptance add a package to the allowlist directly? | open since 2026-12-19; blocks step 9 |
| Q40 | `docs/decisions/<job-id>.md` per merged job? | yes, only when a real decision was made (medium) |

Answered on 2026-12-24: Q39 yes, Q41 yes, Q42 yes; handoff push at 70%, force at
85%. Q43 (raise the cost cap) is dropped: on the subscription there is no dollar
cap (`FACTORY_DESIGN.md` §11).

## 6. Risks

| Risk | Response |
|---|---|
| Spec-blind reviewers miss what they caught before | Compare `spec-gap` and escaped defects before and after step 3; the approver covers it meanwhile |
| Claude Code changes hooks, flags or JSON | `claude_version` in every record; live spikes repeated after upgrades |
| `setup-token` fails in containers (reports of 401 errors) | Test it first in step 6; fall back to a mounted sign-in folder, recorded as a deviation |
| Anthropic changes how `claude -p` counts on a plan (announced for June 2026, then paused) | Check the help center before long bench runs |
| Limits too tight, good runs are killed | Start loose, set from p95 after 20 runs |
