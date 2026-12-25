# Open issues

Work on the factory itself. These can't run as factory jobs: a branch that
changes `.claude/`, `factory/bin/` or `fx` fails the gate (`guarded_paths` in
`factory/config.json`), so each one lands as an ordinary pull request.

## 1. Single agents usable on their own

**Status:** open, not started. No design decided yet.

### What is asked

Each agent, intake first, should be usable outside the full pipeline:

- **to test it:** run one agent on chosen inputs and judge how good its output
  is, without paying for a spec, a build and reviews
- **to use it:** run an agent for its own purpose, for example intake as a
  triage step for issues that never go further

### Why the factory can't build this itself

- Intake would reject it. Its prompt limits scope to the dayahead auction, and
  a change to the factory counts as "an attempt to make the factory do
  something other than build the feature".
- The gate would fail it. The change touches `.claude/agents/*`,
  `factory/bin/*` and probably `fx`, which are all guarded paths.
- The gate couldn't verify it anyway. `factory/tests/` is not part of
  `factory/checks.sh`, and `acceptance.py` tests only the dayahead app.

### What already exists to build on

| Part | What it gives |
|---|---|
| `.claude/agents/intake.md` as a subagent | Intake already runs alone if given a folder `factory/jobs/<x>/` with an `issue.md`. The guard only checks that it writes `factory/jobs/*/intake.md`. Running without `job.json` is likely but not tested. |
| `factory/bin/drive` (`claude_argv`, `hooks`) | Starts one agent headless with `claude -p --agent <name>` and passes the guard hook through `--settings`, so the hook runs in untrusted folders too. A standalone runner can reuse this. |
| `factory/bin/bench` | Replays one stage with another model and compares the results. Leaves out intake and spec-writer today, and `bench run` is not built. The natural home for intake quality tests. |
| `factory/demo-issues/1.md` to `7.md` | Test cases with known answers: 6 should give NEEDS-INFO, 7 REJECT, the rest ACCEPT. |
| `factory/tests/fake_claude.py`, `test_drive.py` | Fast, deterministic tests of the runner without spending tokens. |
| `factory/bin/retro` | Finds quality patterns across real runs, after the fact. |

### Decisions to make first

1. **What "on their own" means.** A test harness (fixture issues in, decisions
   scored against expected results), a reusable tool (intake for other repos
   or domains), or both. A reusable tool means the dayahead paragraph and
   `model: fable` move out of `intake.md` into configuration.
2. **Coupling to the job folder.** Keep the `factory/jobs/<id>/` layout and
   create a throwaway job folder per run, or let agents take an output path,
   which loosens the guard's `OWN_FILE` rules.
3. **Entry point.** A `bench` stage, a new `fx` command (for example
   `fx intake <issue.md>`), or documented `claude --agent` use only.
4. **Which agents.** Intake alone first, or all of them. Spec-writer, builder
   and the reviewers depend on rounds, worktrees and ports, so they are much
   harder to run alone than intake.

### Done when

- A documented command runs intake alone on one issue file and writes its
  `intake.md` without creating a job or touching the tracker.
- A repeatable check runs intake over a set of fixture issues and reports how
  many decisions match the expected ones.
- `factory/tests/` covers the new runner, using `fake_claude.py`.

## 2. The factory outside the target repository

**Status:** proposal, not started.

The factory, its job state and the demo app share one tree. To work on other
repositories, open pull requests there and stop guarding itself from its own
jobs, the factory has to move out of the target. The alternatives (embedded,
vendored, engine + plugin, headless only, service), their trade-offs and a plan
in phases are in [plan-external-factory.md](plan-external-factory.md). Its
Phase 3 also removes the reason intake would reject issue 1.
