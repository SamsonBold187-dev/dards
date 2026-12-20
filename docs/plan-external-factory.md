# Plan: the factory outside the target repository

**Status:** proposal, not started. Written 2026-12-20.

DARDS inherits a factory that is *installed into* the repository it works on:
the agents, the scripts, the job state and the demo app `dayahead` share one
tree. That suits a course, because nothing outside the laptop is needed. It
does not fit the use DARDS is heading for: one factory, studied as a system,
working on several repositories that it is told about, and eventually opening
pull requests there or merging them itself.

This document lists where the factory is tied to its own tree, compares the
ways to separate the two, and proposes a plan in phases.

## 1. Where the factory and the target are tied together today

| Coupling | Where | What it costs |
|---|---|---|
| Scripts find the repo through their own path | `Path(__file__).resolve().parents[2]` in `job`, `gate`, `guard`, `drive`, `bench`; `parents[1]` in `route`, `retro` | The factory can only work on the tree it sits in |
| Job state lives in the target | `factory/jobs/`, `factory/issues/`, `.worktrees/`, `factory/sweeps/`, `factory/runs/` | The guard has to fence agents off from factory files inside the same tree |
| The factory protects itself from its own jobs | about 30 entries in `guarded_paths`, `protected_paths` in `factory/config.json` | Work on the factory can't run through the factory (open issue 1) |
| Domain knowledge sits in the agent prompts | `intake.md` (scope paragraph), `reviewer-ux.md` ("Who uses dayahead"), `reviewer-ui.md` (CSS variables), `reviewer-security.md` (`web.py` escaping), `spec-writer.md` (example tests) | Every new target means editing the agents |
| Target settings sit in factory config | `surface_paths`, `budgets`, `base_branch`, `ports` in `factory/config.json` | Factory settings and target settings change for different reasons but live in one file |
| Checks and budget are target code under `factory/` | `factory/checks.sh`, `factory/budget.py` | They assume Python, pytest and ruff |
| Only a local host | `LocalHost` in `factory/bin/job`: a bare repo on disk, a local push as the merge | No pull requests, no remote |
| Factory tests share the tree with target tests | `factory/tests/` is not run by `checks.sh` | The two suites can't be told apart cleanly |

The seams that already exist and should be kept: the tracker adapters
(`files`, `kata`) and the host adapter (`landed`, `close`, `merge`, `where`) in
`factory/bin/job`, and the hooks `drive` passes through `--settings`.

## 2. Requirements for the separation

1. One factory installation serves any number of targets. A target is named
   by configuration, not by where the factory is checked out.
2. **The checks still come from the target's `main`.** A branch must not be
   able to change how it is judged. Today this holds because `checks.sh` and
   `config.json` are guarded; after the split, the gate reads the target's
   settings from `origin/<base>`, never from the branch.
3. The guard keeps every rule it has today: each agent writes only its own
   file, nobody but `job` writes state, no push to the base, no force push.
4. Both ways of running stay: interactive `/factory run` in Claude Code and
   headless `fx drive`.
5. Works on Windows without WSL (the operator uses Windows only).
6. Upgrading the factory is one step, not one per target.
7. `dayahead` stays as the first target: its domain can be judged by the
   operator, which makes it a good oracle for agent quality.

## 3. Alternatives

### A. Embedded (today)

The factory is copied into each target repository and lives there.

- **For:** works now. Factory and target are versioned together, so a target
  pins the factory version it was tested with. No packaging.
- **Against:** fails requirements 1 and 6. Keeps the self-protection list.
  Improvements have to be copied into every target. The factory can't work on
  itself.

### B. Vendored by an installer (`uvx dards install`, or a template tool such as copier)

The factory is published once; an installer writes `.claude/`, the scripts and
a config into each target, and can update them later.

- **For:** keeps today's runtime as it is, so the frontmatter hooks keep
  working (see C for why that matters). One source of truth for the files.
  Upgrades are a command.
- **Against:** every target still carries the full factory, with the same
  guarded paths and the same self-modification problem. Targets drift when an
  upgrade is skipped or a vendored file is edited by hand. Diff noise in the
  target on every upgrade.
- **Variant, git submodule:** the target pins DARDS as a submodule. Same
  drift and guard problems; submodules are awkward on Windows and for agents
  working in worktrees.

### C. External engine + Claude Code plugin + thin target manifest (proposed)

- The **engine** (`job`, `gate`, `route`, `drive`, `guard`, `fx`, `bench`,
  `retro`, `acceptance_tests`) becomes a Python package with console entry
  points, installed once with `uv tool install dards`, outside any target's
  environment.
- The **agents, the factory skill and the hooks** become one Claude Code
  plugin. The DARDS repository serves as its marketplace.
- The **target** keeps only what belongs to it (section 4).
- **Job state** moves to a factory workspace outside the target (section 4).

- **For:** meets all seven requirements. Most of `guarded_paths` goes away,
  because no factory file is left in the target for an agent to touch. The
  factory becomes a normal repository that can run its own tests in CI. Entry
  points replace `fx.cmd` and the Git Bash detour on Windows.
- **Against:** the largest change. Plugin-provided agents may not declare
  `hooks`, `mcpServers` or `permissionMode` in their frontmatter, and every
  DARDS agent relies on a frontmatter `PreToolUse` guard (the builder also on a
  `Stop` gate). The guard has to become one plugin-level hook that decides by
  the calling agent's `agent_type`. Agent names gain a namespace
  (`dards:builder`). The plugin manifest has no `permissions` field, so the
  deny rules in `.claude/settings.json` need another home.

### D. External engine, headless only, no plugin

As C, but the engine passes the agents to `claude -p` on the command line
(agent definitions and hooks through `--settings` and agent flags) and there
is no plugin.

- **For:** no plugin restrictions: hooks can stay per agent, since `drive`
  already passes them through `--settings`. Smallest change to the guard.
- **Against:** drops interactive `/factory run`, which is where a person
  watches and learns from a run (requirement 4). Ties the factory to CLI
  flags. Depends on agent definitions being accepted from the command line,
  which has not been checked.

### E. Factory as a service

The engine runs on a server or in CI, takes issues from GitHub (or Jira),
works in containers and answers with pull requests.

- **For:** the end state for company use: no laptop, isolated runs, scoped
  tokens, a queue.
- **Against:** a different project in size (hosting, secrets, queue,
  authentication). Too early while DARDS is a learning platform. C is a
  necessary step towards it anyway, so it is not lost.

### Comparison

| Criterion | A Embedded | B Vendored | C Engine + plugin | D Headless | E Service |
|---|---|---|---|---|---|
| One factory, many targets | no | partly | yes | yes | yes |
| Upgrade in one step | no | yes, per target | yes | yes | yes |
| Self-modification guard needed | yes | yes | mostly not | mostly not | no |
| Checks from target `main` | yes | yes | yes, if the gate reads `origin/<base>` | same as C | same as C |
| Interactive `/factory run` | yes | yes | yes | **no** | no |
| Per-agent hooks keep working | yes | yes | **no**, one dispatching hook | yes | depends |
| Windows | Git Bash | Git Bash | native entry points | native | n/a |
| Effort | none | medium | high | medium | very high |
| Learning value for DARDS | low | low | high | medium | high, later |

**Recommendation:** C, built so that D falls out of it for free (the headless
path through `drive` stays). B only as a bridge if C stalls on the plugin
restrictions. E later, on top of C.

## 4. Target layout under C

### In the target repository

| Path | Content | Why it lives here |
|---|---|---|
| `AGENTS.md` | The repo's context for any agent: layout, conventions, how to run it | Already the standard place |
| `.dards/target.toml` | Base branch, checks command, budget command and margins, `surface_paths`, scope paragraph for intake, users for the UX reviewer, style notes for the UI reviewer | Target settings, changed by the target's owners. The gate reads it from `origin/<base>` |
| `.dards/checks.sh` (or any command the manifest names) | What `factory/checks.sh` does today, for this target's toolchain | A Go or C# target brings its own checks |
| `acceptance/` | Acceptance tests committed by earlier jobs | Target tests; they grow with the target |
| `.claude/settings.json` | Enables the DARDS plugin for anyone who opens the repo; the deny rules | So a person who opens the target gets the factory without setup |

The rule from today carries over: a branch that changes `.dards/` or
`acceptance/` fails the gate. That is the whole guarded list for a target.

### In the factory workspace (default `~/.dards/`, never in a target)

```
~/.dards/
  config.toml                 factory settings: routing, models, prices, concurrency, cost cap
  targets/<slug>/
    target.json               where the target is: clone URL, local path, tracker, host
    issues/                   the files tracker
    jobs/<job-id>/            job.json, events.jsonl, the agents' files, transcripts/
    worktrees/<job-id>/       one worktree per job
    runs/  sweeps/  retro/
```

The guard's path rules become rules about the workspace and the job's
worktree, not about `factory/` inside the repo.

## 5. Plan in phases

Every phase ends with the factory working on `dayahead` end to end, so a
failed phase can be stopped without leaving a broken factory.

### Phase 0: spike the plugin restrictions (1 to 2 days)

The riskiest assumptions, checked before anything is moved:

1. A plugin-level `PreToolUse` hook receives `agent_type` for a plugin agent,
   **both** under interactive `/factory run` and under `claude -p --agent
   dards:intake`.
2. A `SubagentStop` hook, filtered on `agent_type`, can run `gate --hook` for
   the builder with the same effect as today's frontmatter `Stop` hook.
3. A project `.claude/settings.json` can enable a plugin from a marketplace
   for everyone who opens the repo, and that hooks from a plugin run in a
   folder that is not yet trusted (today's guard only runs in trusted folders).
4. `claude -p --agent <plugin>:<name>` starts a plugin agent headless.

**Done when:** a throwaway plugin with an `intake` agent and a guard that only
logs `agent_type` passes 1 to 4 on Windows and Linux. If 1 or 2 fails, stop
and choose B or D.

### Phase 1: find the target instead of assuming it

- One module, `Target`, resolves the repository from `--target`, then
  `DARDS_TARGET`, then the current directory's `git rev-parse --show-toplevel`.
- Replace every `Path(__file__).parents[...]` with it.
- Split `factory/config.json` into factory settings and target settings, still
  both in the repo for now.

**Done when:** `factory/tests/` passes, and `fx drive` runs a demo issue with
the scripts called from outside the checkout.

### Phase 2: move job state out of the target

- Jobs, issues, worktrees, sweeps and runs move to the workspace.
- The guard's rules are rewritten against workspace and worktree paths.
- `fx setup`, `fx reset` and the dashboard read the workspace.

**Done when:** a run leaves `git status` in the target clean apart from the
merged change, and `guarded_paths` no longer lists `factory/jobs`.

### Phase 3: take the domain out of the agents

- The scope paragraph, the UX users, the UI style notes, the security notes and
  the spec writer's example move into `.dards/target.toml` (or `AGENTS.md`).
- Agents read them at run time; their prompts keep only the role.
- Intake judges a request against the manifest's scope, so a factory change is
  no longer rejected as "the factory doing something else" (open issue 1).

**Done when:** `grep -ri dayahead .claude/` finds nothing, and the seven demo
issues give the same intake decisions as before (6 NEEDS-INFO, 7 REJECT, the
rest ACCEPT).

### Phase 4: dayahead becomes its own repository

- `git filter-repo` keeps the history of `dayahead/`, `tests/`, `acceptance/`
  and `pyproject.toml`; the result is a new repository.
- It gains `.dards/target.toml`, `.dards/checks.sh`, the budget script and its
  `AGENTS.md`.
- DARDS keeps the demo issues as fixtures for the target, and a test that
  clones the target into a temporary folder.

**Done when:** DARDS has no `dayahead/` folder and the demo runs against the
separate repository.

### Phase 5: package the engine

- `pyproject.toml` for DARDS with console entry points (`dards`, or `fx` kept
  as an alias).
- `uv tool install dards` from the repository, later from a release.
- The factory's own tests run in CI on Windows and Linux.

**Done when:** a machine with only `uv`, git and Claude Code runs a demo issue
against the dayahead repository.

### Phase 6: the plugin

- `.claude/agents/` and `.claude/skills/factory/` move into a plugin folder
  with `.claude-plugin/plugin.json`; the DARDS repository lists it as a
  marketplace.
- The guard becomes one `PreToolUse` hook that looks up the role from
  `agent_type`. The builder's gate becomes a `SubagentStop` hook.
- The deny rules move into the guard (most are there already) and into the
  `--settings` that `drive` passes.

**Done when:** a target with nothing but section 4's files, and the plugin
enabled, completes a job interactively and headless.

### Phase 7: a remote host

- `GitHubHost` next to `LocalHost`: `merge` opens a pull request, and merges it
  only when `auto_merge` and `human_merge` allow. `landed` reads the PR state.
- Optional: a GitHub tracker next to `files` and `kata`.
- Tokens scoped to one repository; runs in a container as `docs/container.md`
  describes.

**Done when:** an issue in a test repository on GitHub ends as a merged pull
request with the gate's result in its description.

### Phase 8: a second, different target

A small repository in another language or with no web page. Its point is to
find what in the factory still assumes Python or a web page.

**Done when:** a job merges there without any change to the factory.

## 6. Open decisions

1. **Where the target manifest lives.** In the target (proposed): the target's
   owners decide what the factory is told, and the gate reads it from `main`.
   In a DARDS-side registry: a target can't change its own checks at all, but
   every change to a target's checks becomes a factory change. A middle way is
   both: the registry may only tighten what the target declares.
2. **Workspace location.** `~/.dards/` per user, or a folder per target set
   (for containers and CI).
3. **The name of the command.** Keep `fx`, or move to `dards`.
4. **Licence.** DARDS is GPLv3. Internal use is not distribution, but a wheel
   or plugin handed to another company is. Check before Phase 7 if company use
   comes back on the table.

## 7. Risks

| Risk | Effect | Response |
|---|---|---|
| `agent_type` missing for plugin agents in one of the two modes | The guard can't tell roles apart; C fails | Phase 0 checks it first; fall back to B or D |
| Plugin hooks don't run in an untrusted folder, or run differently | Guard silently off | Phase 0; `fx doctor` checks the hook fires before a run starts |
| The gate reads target settings from the branch by mistake | A branch can loosen its own checks | A test in `factory/tests/` that changes `.dards/` on a branch and expects the gate to fail |
| Claude Code changes plugin or hook behaviour | Factory breaks on upgrade | Pin the Claude Code version in `fx doctor`, as today |
| Phases 1 to 3 touch every script at once | Long-lived branch, hard reviews | One phase per pull request; each phase ends with a working demo |
