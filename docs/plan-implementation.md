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

### Step 1: the cost cap sees every model

*Files:* `factory/config.json`, `factory/bin/job`, `factory/bin/bench`.
Smallest step, and the cap is blind until it lands.

1. Add prices for `claude-opus-5-6` and `claude-sonnet-5-6` (same as 5.5,
   checked 2026-12-24).
2. Charge an unknown model at the highest price in the table; keep the warning.

*Done when:* a test with an unknown model and enough tokens is refused by
`job advance`.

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
2. Session id before start, wall and idle limits, budget flag, exit reasons,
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
6. **The gate runs in a container as well.** It executes tests and code the
   builder wrote. The decision names agent runs only, so without this the
   builder's code still runs on the host (question Q41).

The driver runs in WSL2 or Linux and starts the containers.

*Done when:* from inside a reviewer container, `spec.md`, the home folder and a
foreign host are unreachable, and a demo job reaches `needs-human` approval.

### Step 7: checkpoints and handoffs

*Files:* `builder.md`, `guard`, `gate`, `drive`, `job`. Spec: section 4 there.

1. Builder checkpoint per criterion, `job check-handoff`, machine handoff,
   continuation without a new round.
2. `## Decisions` in `build.md`, copied to `docs/decisions/` at merge.

*Done when:* a builder killed after its second criterion is continued by a new
session that does not redo the first two.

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

### Step 11: handoff trigger, conditional

Section 5 of [plan-run-reliability.md](plan-run-reliability.md). Build it only if
more than 10% of at least 30 builder runs exceed the soft limit or compact. Run
SP2 first, then the experiment in 5.3.

Then continue with the `next` list in [FACTORY_TODO.md](FACTORY_TODO.md).

## 4. Why this order

- 1 to 3 are small and close known holes.
- 4 before 5: otherwise nobody can say whether recovery helped.
- 5 before 6: containers need a `Runner` that can stop and resume.
- 6 before 8 and 9: real issues bring untrusted text.
- 11 last: probably the least needed part.

Steps 8 and 10 can move forward without harm. Steps 5 and 6 can't be swapped
cheaply.

## 5. Open questions

| Q | Question | Recommendation |
|---|---|---|
| Q38 | Does a developer's acceptance add a package to the allowlist directly? | open since 2026-12-19; blocks step 9 |
| Q39 | Only the builder writes handoffs, the other agents' result file counts as theirs? | yes (high) |
| Q40 | `docs/decisions/<job-id>.md` per merged job? | yes, only when a real decision was made (medium) |
| Q41 | Gate in a container too? | yes (high) |
| Q42 | Drop native Windows support (Windows CI jobs, branches in `portable.py`) once step 6 works? | yes (medium). Requirement 5 on the branch `docs/external-factory-plan` ("works on Windows without WSL") contradicts the owner's statement that WSL2 and Linux containers are fine; correct it there |

## 6. Risks

| Risk | Response |
|---|---|
| Spec-blind reviewers miss what they caught before | Compare `spec-gap` and escaped defects before and after step 3; the approver covers it meanwhile |
| Claude Code changes hooks, flags or JSON | `claude_version` in every record; live spikes repeated after upgrades |
| `setup-token` fails in containers (reports of 401 errors) | Test it first in step 6; fall back to a mounted sign-in folder, recorded as a deviation |
| Limits too tight, good runs are killed | Start loose, set from p95 after 20 runs |
