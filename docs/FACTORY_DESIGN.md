# FACTORY_DESIGN.md — Agentic Code Factory ("Produktionsstraße")

> Living design document. Version 0.13 · last updated 2026-12-24 · see Changelog at the end.
> Companion files: `docs/FACTORY_KNOWLEDGE.md` (theory with sources, configuration options, open-source alternatives and trade-offs) · `docs/FACTORY_TODO.md` (todo register with statuses).
> Location in DARDS: `docs/FACTORY_DESIGN.md` (proposed for `protected_paths`, so factory jobs can't edit their own design).
> Implementation: **DARDS** (Development Automation, Review & Deployment System), https://github.com/SamsonBold187-dev/dards. A fork of factory-sandbox, itself built on ZazenCodes' Software Factory v2; GPLv3.

## How to use this file (for Claude Code)

- **[DECIDED]**: binding constraint. Do not deviate without a new decision recorded here.
- **[PROPOSED]**: default design. Use it, but flag any step that depends on it in your plan.
- **[OPEN]**: do not assume an answer. Ask the human before implementing anything that depends on it.
- Confidence tags (high / medium / low) describe the evidence. "(synthesis)" marks a design rule that comes from the discussion, not from an external source.
- §12 maps the owner's original notes to this design. §13 lists the open questions. §14 compares this design with DARDS. §15 records background Q&A behind decisions. §16 explains orchestration (DARDS today, theory, other frameworks, the monitor design). §17 lists the open todos for model interchangeability. Statuses and milestones of all todos live in `docs/FACTORY_TODO.md`.
- When implementing, extend DARDS's existing mechanism (named in §14) instead of building a parallel one. Treat every row marked **conflict** as needing a human decision first.

---

## 1. Goal

Automate individual steps of software development, partly or fully, in a production line. Agents do the work; humans steer intent, priority and acceptance.

- **[DECIDED 2026-12-19] Primary goal for the coming months: a learning and research platform.** The main value is understanding how an agentic factory behaves; delivered output comes second. Consequences:
  - every run records the data needed to compare and explain it (provenance, decision time, account vs. action);
  - items that produce comparable evidence (bench, stage replay, trace view) rank above throughput items;
  - company-specific items (Jira, InfluxDB/Grafana, several users) stay on demand.
- **[DECIDED 2026-12-19] Research questions (Q36):**
  - R1 Which agent setup works best?
  - R2 Do guardrails actually hold?
  - R3 Where are humans really needed?
  - R4 What does it cost?
  - R5 How to build agentic software from interchangeable, configurable parts (models, agents, stations, harnesses), tested in the full factory context?
  Evidence per question and the items behind them: `docs/FACTORY_TODO.md`.
- **[DECIDED 2026-12-19] Milestone 1** and the status of every todo: see `docs/FACTORY_TODO.md`.

- **[DECIDED]** No custom agent harness. Use existing runtimes inside the factory (the Claude Code CLI today; see authentication below).
- **[DECIDED 2026-12-19] Authentication: the owner's Claude subscription through the unmodified Claude Code CLI** (`claude -p`, as `fx drive` does today). No pay-per-token API key for now. This wasn't recorded before; added on the owner's correction. Consequences under Anthropic's terms (high confidence; Sources: Claude Code legal and compliance):
  - Subscription sign-in is meant for Claude Code and Anthropic's own apps. The Agent SDK and other harnesses (OpenCode etc.) need an API key or another provider, so DARDS stays on the CLI while it runs on the subscription.
  - R5 experiments with other harnesses therefore need an API key, another provider or a local model (§17).
  - In containers, use a token from `claude setup-token` (one year, scoped to inference only) instead of mounting the full sign-in folder [PROPOSED]. Some 2026 reports describe 401 errors with such tokens in containers, so test it early (medium confidence).
  - Plan usage limits assume ordinary, individual use. Long unattended bench runs may hit them. R4 records usage; DARDS's API-equivalent cost stays as a comparable figure.
  - Later company use: each user signs in with their own credentials; one person's subscription can't be shared.
- **[DECIDED 2026-12-19] Stay open to any model and harness.** The factory must remain usable for different use cases with any model (cloud or local, open-weight included) or harness. This is a design constraint, not a blocker: adapters are built when a use case needs them (§17), and new code adds no avoidable coupling to one model or harness.
- **[DECIDED]** Design task intake first, before sizing the other parts.
- **[DECIDED]** Implementation basis is DARDS (Python, Claude-Code-native, local-first). Mastra Factory was considered; see §15.2.
- **[DECIDED, refined 2026-12-19]** Intended use: the owner's learning and research first; internal use in one company stays possible later. No distribution planned (GPLv3 is fine for both; not legal advice).

## 2. Core principles

1. **Human attention is the bottleneck.** Size everything to it. Theory of Constraints / drum-buffer-rope: the human review queue is the drum, and intake is the rope (it releases work at the drum's pace). (high)
2. **Deterministic backbone, inferential sensors.** Every control is either a *guide* (shapes the work before the agent acts) or a *sensor* (checks it after). Each runs either *computationally* (deterministic: linters, tests, hashes) or *inferentially* (an LLM judges). Prefer computational controls wherever they work (Böckeler's harness model). (high)
3. **[PROPOSED] Orchestrator is deterministic.** It routes: it decides *which* agent works on *which* ticket and *when*. It does not author inputs; inputs come only from frozen artifacts. An LLM monitor may interrupt a run when an agent leaves its instructions. It never resumes or approves one. (synthesis, matches owner notes)
4. **LLM checks can block, never clear a block.** An inferential check may block or escalate. It may never lift a block set by a deterministic check. When unsure, block. This also limits prompt injection: an injected LLM check can at worst fail to block or block wrongly, never approve. (synthesis, medium)
5. **[DECIDED] Prevent before you detect; containers always.**
   - Each role gets only the write access it needs.
   - Enforcement happens at container level: agents see only their worktree, an inference-only credential (§1, §6.3) and an allowlisted network.
   - Hooks and Claude Code's Bash sandbox are not security boundaries.
   - Frozen artifacts (ticket, spec, sealed tests) are read-only for build and review; their hashes are checked at every handoff (§9).
6. **Independence where it matters.** The evaluator is separate from the coder. The reviewer judges and writes no tests. Hidden random inputs (§7) check the builder's code against data it never saw. (high)
7. **[DECIDED] Hand over artifacts, not transcripts; reviewers split by lens.**
   - Roles exchange artifacts (diff, CI results, decision records), never session transcripts. Only the orchestrator may read transcripts.
   - The **code and security reviewers are spec-blind**: they never read ticket or spec, so an injection that slipped through intake can't reach them.
   - The **UX and UI reviewers see the spec**, because they need the intended flow. They can only block.
   - Conformance to the spec comes from deterministic acceptance tests (§7).
8. **A role needs its own agent only if** it has its own decision rights, needs different context, or must be independent. Otherwise it's a prompt. Avoid persona inflation. (medium)
9. **Where to split work:**
   - read-only analysis → subagents inside the run
   - changes your gates should check → child tickets at factory level
   - repetitive fan-out → versioned workflow scripts (synthesis)
10. **Every mistake is a harness bug.** A recurring failure leads to a new guide or sensor, not a stronger prompt. (medium)
11. **Every artifact carries its provenance.** Each stage records what went in, what came out, which agent version produced it, and which gates it passed. Stage *n* runs only on inputs whose provenance chain is valid (§9). (synthesis; pattern from in-toto)
12. **[DECIDED] Stay open, build on demand.** No component may make the factory unusable with another model or harness. Model/harness adapters are built when a use case needs them (§17). New code avoids coupling where a neutral option costs about the same (§17.4).

## 3. Roles

### 3.1 Pipeline roles (mapped to DARDS stations)

| Role | Type | Reads | Writes | Notes |
|---|---|---|---|---|
| Intake / Interviewer | agent + human | raw request, repo docs | `intake.md` (ACCEPT / NEEDS-INFO / REJECT, risk, surfaces) | Reads untrusted text: no secrets, no outbound channels. Interview via `fx interview` (§5.2) |
| Intake sanitizer | **deterministic** | issue | sanitized issue | **[PROPOSED]** Strips invisible Unicode, zero-width characters, HTML comments and hidden markup (§5.3) |
| Prioritizer | **human** | sanitized issue | queue label | Agents never prioritize (DARDS: `fx queue`) |
| Route | **deterministic** | `intake.md`, later the diff | reviewer list | DARDS `factory/bin/route` + `routing` / `surface_reviewers` / `surface_paths` |
| Spec writer | agent | accepted issue, ADRs | `spec.md`, `acceptance.py` (example tests + property tests) | Sealed before build (§7) |
| Build | agent | sealed spec, visible acceptance tests, code, ADRs | commits, unit tests, `build.md` | Can read visible tests (test-driven); cannot edit them; never sees the hidden seed |
| Gate | **deterministic** | branch tip | `checks.md` | `checks.sh` from main; sealed acceptance tests; hidden random inputs; mutation testing (§7) |
| Review: code, security | agent, **spec-blind** | diff, CI results, script-generated diff summary, ADRs/rules from protected main | review file + behavior description | **[DECIDED]** No ticket, spec, transcripts or `build.md`. Can only block |
| Review: UX, UI | agent | diff, CI results, **spec** | review file | **[DECIDED]** Sees the spec. Can only block |
| Comparison (trial) | agent, **no tools** | spec + code reviewer's behavior description | mismatch flags | **[DECIDED]** Trial in `fx bench` first; never approves |
| Evaluator | agent | running software, holdout scenarios | satisfaction score | **[PROPOSED]**; not in DARDS yet |
| Approve | **human** (for now) | everything above | merge decision | **[DECIDED, corrected 2026-12-19]** `auto_merge: false` by default. The human may switch it on at any time; KPIs inform that choice but don't gate it (§8.1, Q20) |
| Merge | **deterministic** | approval | merge into `main` | DARDS `job merge`: syncs, re-runs the gate, merges |

**[DECIDED 2026-12-19] `build.md` and the spec-blind reviewers.** No deterministic step needs the spec-blind reviewers to read `build.md`. Who reads it today:

| Consumer | What it reads |
|---|---|
| `job advance` | first line (`STATUS: READY` / `BLOCKED`) and file age |
| `job escalate` | the `## Blocked` section |
| `job show` (for the human) | `## Summary` and `## Risk and impact` |
| Approver | the evidence and the Risk section against the diff |

`build.md`'s `## Acceptance criteria` section quotes the spec, so reading it would break spec-blindness. The code and security reviewers get a **script-generated diff summary** instead (files, stats, commit; no builder prose). The UX/UI reviewers and the approver keep `build.md`.

**Known residual risk:** the diff itself is untrusted (the builder read the spec). An injection can travel as code comments or strings. So reviewers can only block; approval stays deterministic gates plus a human. (medium)

**Line configuration:** DARDS already varies which reviewers run:
- risk-based `routing`: low → code reviewer only; high → code and security;
- surface reviewers added by intake's surfaces or by the files the diff touches.

A backend-only bugfix therefore gets no UX/UI reviewer. The core stations (intake, spec, build, gate, approve, merge) are fixed. Job profiles per job type are **[OPEN → Q24]**.

### 3.2 Support roles

- **Initializer / Bootstrap [PROPOSED]:** sets up the environment; on existing repos runs the bootstrap interview (§5.5). First target: a real project of the owner's.
- **Researcher [DECIDED]:** fetches outside information, fully isolated. Sources tiered; result channel starts with a Git repo (§6.4).
- **Watchdog chain [PROPOSED]:** liveness only (stuck or zombie agents). Lowest tier is deterministic (DARDS: `fx park`, gate timeout).
- **Garbage collector:** DARDS `fx sweep` (perf/security/cleanup/docs). It files unlabelled proposals that run only if the owner queues them **[OPEN → Q27]**.
- **Street optimizer, human-applied:** DARDS `fx retro --report` proposes prompt diffs from failure labels; a human applies them as a PR. Later, every diff passes stage replay (§9.3) first.
- **Non-agentic:** monitoring, dashboards, budgets, QM via statistical process control.

### 3.3 Isolation matrix

| Role | Ticket/spec | Visible tests | Hidden seed | Diff | CI results | Transcripts | Web |
|---|---|---|---|---|---|---|---|
| Intake | ✓ (issue) | – | – | – | – | – | – |
| Spec writer | ✓ | writes | – | – | – | – | – |
| Build | ✓ (spec) | read | – | writes | ✓ | – | **– (Q7b: injection risk)** |
| Review code/security | **–** | – | – | ✓ | ✓ | – | – |
| Review UX/UI | ✓ (spec) | – | – | ✓ | ✓ | – | – |
| Orchestrator | ✓ | – | – | – | ✓ | **✓** | – |
| Researcher | – | – | – | – | – | – | ✓ (tiered) |

### 3.4 Human roles [DECIDED 2026-12-19]

| Role | Decides | Today |
|---|---|---|
| Owner | Goals, design, priorities | the owner |
| Developer (job approver) | Approves or rejects jobs; accepts new packages a job needs (scope: Q38) | the owner |
| Factory manager (team lead or a designated person) | Manages the package allowlist | the owner |

## 4. Rules, ADRs and templates

### 4.1 Three tiers of "how we build" [PROPOSED]

| What | Where | Enforced by |
|---|---|---|
| Mechanical conventions (format, naming, imports) | linter / formatter config | CI, hooks |
| Architecturally significant decisions (structure, non-functional characteristics, dependencies, interfaces, construction techniques; Nygard) | `docs/adr/ADR-NNN-*.md` | Sensor where possible, otherwise review |
| Soft preferences, pointers | short `AGENTS.md` / `CLAUDE.md` (a map, ~100 lines) | Guide only |

Factory-wide rules live in `factory/rules/R-NNN-*.md` (template 4.3).

**[DECIDED] Keep/drop decisions:**
- First in the bootstrap interview (§5.5): every observed pattern gets keep / drop / undecided.
- Later as proposals in `fx retro`.
- Both are recorded as ADR status.

**Habit to keep:** a rule or ADR with status Accepted.
**Habit to drop:** three things:
1. a superseding ADR;
2. a ratchet: existing violations tolerated, new ones blocked, and the allowed count only goes down;
3. a migration ticket.

**A rule without a sensor is a wish.** Each rule records `Enforced by:`. Rules enforced by review only are listed and flagged. (synthesis, medium)

### 4.2 Proposed repo additions to DARDS [PROPOSED]

```
docs/FACTORY_DESIGN.md       # this file (add to protected_paths)
factory/
  layout.yaml                # station chain for the gateway guard (§9.2)
  rules/R-NNN-<slug>.md      # factory-wide rules
  templates/
    adr.md
    rule.md
    bug-report.md
    decision-record.schema.json
  evals/
    stages/<stage>/          # stage-replay fixtures + graders (§9.3)
docs/adr/ADR-NNN-<slug>.md   # project ADRs
ratchet.toml                 # violation budgets per dropped habit
```
DARDS already has `.claude/agents/`, `acceptance/`, `factory/config.json`, `factory/checks.sh` and `factory/jobs/`.

### 4.3 Rule template [PROPOSED]

```markdown
# R-NNN: <imperative, testable rule>
Status: Proposed | Accepted | Deprecated | Superseded by R-MMM
Scope: factory | project:<name> | path:<glob>
Applies to roles: <build, review, ...>
Rule: <one sentence>
Rationale: <why; link ADR / incident / job>
Enforced by: lint:<id> | test:<id> | hook:<name> | gate:<name> | review-only (flagged)
Ratchet: <baseline count, if migrating>
Owner: <human>
Review by: <date>
```

### 4.4 ADR template [PROPOSED] (Nygard + extras)

```markdown
# ADR-NNN: <decision as noun phrase>
Status: Proposed | Accepted | Deprecated | Superseded by ADR-MMM
Date: <yyyy-mm-dd>   Deciders: <humans>   Confidence: high | medium | low
## Context
## Options considered
## Decision
## Consequences
## Enforcement   <sensor(s) or "review-only">
## Supersedes    <ADR ids, if any>
```

### 4.5 Issue template [PROPOSED] (DARDS issues are Markdown files)

```markdown
# <title>
Type: feature | bug | refactor | chore
Source: owner | research-finding | bug-report
blocked_by: <issue refs, optional>
## Problem / desired outcome
## Acceptance criteria   (testable, numbered; each becomes ≥1 example test and, where values vary, a property)
## Out of scope
## Constraints           (relevant ADRs / rules by id)
## Clarifications        (interview Q&A, dated)
## Definition of Ready   [ ] criteria testable [ ] scope bounded [ ] no open blocking question [ ] sanitizer passed
```
Issue edits are refused once queued (DARDS `refuse_edits_after_label`). Spec changes after that go back through `fx feedback --spec`.

### 4.6 Production-bug rule [DECIDED principle, PROPOSED matrix]

**[DECIDED] Every bug gets at least one prevention action; how many scales with severity.**

**Classification per bug** (owner asked for established schemes):
- **Severity S1–S4** (below).
- **ODC defect type:** what the fix changed. ODC (IBM) defines seven values. From memory: assignment/initialization, checking, algorithm/method, function/class/object, timing/serialization, interface, relationship. (medium)
- **ODC trigger:** what surfaced the bug.
- **Escaping station:** intake/spec, build, gate/test gap, review miss, harness/rule gap, environment. This is factory-specific, close to ODC's "phase found".
- **CWE id** for security bugs.
- IEEE 1044 is the formal alternative taxonomy. In practice teams often classify severity only, so start small.

**Actions by severity** (synthesis):

| Severity | Typical case | Required actions |
|---|---|---|
| **S4 trivial** | cosmetic, no wrong result | fix; regression test if testable; classification |
| **S3 minor** | wrong behavior, low impact, workaround | S4 + regression test with fail-first proof + sibling search + stage-replay fixture for the escaping station |
| **S2 major** | user-visible degradation, wrong results, medium security finding | S3 + prevention (new or tightened sensor/rule, ratchet if the pattern exists elsewhere) + short postmortem |
| **S1 critical** | data loss, security breach, wrong financial / market results published, outage | S2 + full blameless postmortem + ADR if the design caused it + harness change gated by stage replay |

**Overrides (always a postmortem):**
- any Google SRE trigger: user-visible downtime or degradation beyond a threshold, data loss, on-call intervention (rollback), resolution time beyond a threshold, monitoring failure;
- the same ODC type × escaping station appearing twice (`fx retro`);
- an architecture-level cause, which also gets an ADR.

## 5. Intake

### 5.1 Sources [DECIDED]
- The owner's own requests, bug reports included (via `fx new`).
- Research findings, after the owner promotes them (§6.4).
- Prioritization stays human: nothing runs until the owner queues it (DARDS label).

### 5.2 Interview [DECIDED: fx interview; design PROPOSED]
**Goal (owner, 2026-12-19):** a short prompt starts an interview that produces a complete first issue, instead of writing it by hand and saving it into `factory/issues/`.

**Design:** a Claude Code skill `.claude/skills/interview/SKILL.md`, started as `/interview <rough idea>` in an interactive session, or as `./fx interview "<rough idea>"` (which opens that session).

1. **Read first.** Read `AGENTS.md`, the ADRs and the relevant code, read-only (e.g. the built-in `Explore` subagent), so the questions are informed.
2. **Ask.** Up to 5 questions, ranked by Impact × Uncertainty, one at a time, multiple choice where possible (`AskUserQuestion`).
3. **Draft.** Write the issue in the template (§4.5): problem, numbered testable acceptance criteria, out of scope, constraints (ADR ids), clarifications.
4. **Show and approve.** Show the plain text the agents will read; the owner approves or edits.
5. **Create** it through `factory/bin/job new-issue`, so it goes through the tracker interface: files today, the configured default tracker once several sources exist (§5.6).
6. **Queue** only after an explicit "yes". Applying the queue label is the trust boundary, so the interview never queues on its own.

Two more modes:
- `/interview <ref>` enriches an existing issue or ticket and posts the Q&A as a comment through the tracker.
- Terminal answers to an intake `NEEDS-INFO` stay possible through `fx answer`.

**Output is the issue, not `spec.md` [DECIDED 2026-12-19, Q31].** "Full first spec" here means a complete *requirements* spec: what and why, plus acceptance criteria. The technical `spec.md` and its black-box tests stay with the spec writer, for three reasons:
1. the test author stays independent of the person writing the requirements;
2. intake still rates risk and surfaces, which drive routing;
3. the sealed spec chain (spec → tests run on the base → build) stays intact.

Headless runs can't ask questions, so the interview always happens before the job enters the line.

**[DECIDED 2026-12-19] The interview is independent of the intake agent.** The interviewer works on the author's side: it helps the human write the issue. Intake works on the factory's side: it decides whether an issue enters the line. Keeping them apart is separation of duties (four-eyes principle): whoever helped write the ticket doesn't accept it. The guard between them is §5.7.

### 5.3 Sanitizing, readiness and freezing [PROPOSED]
1. A deterministic sanitizer strips invisible Unicode, zero-width characters, HTML comments and hidden markup.
2. The owner sees the plain-text issue (what the agents will read) before queueing.
3. Queueing freezes the issue (DARDS refuses edits after the label) and writes its provenance record (§9).

### 5.4 Flow control / anti-slop
- **[DECIDED] Capacity: measure first.** Concurrency stays 1. Log the owner's decision time per human action (needs-human → decision) from `events.jsonl` timestamps. That number is the drum.
- **[PROPOSED]** Cap work in progress on the human queue; complexity budget per diff (new dependency → ADR; size limit → split). DARDS has performance budgets only.

### 5.5 Bootstrap skill [PROPOSED; target DECIDED]
Interview skill for first-time setup of a repo; first target is **a real project of the owner's** (not dayahead):
1. Analyze the repo step by step: structure, build, tests, conventions, dependencies.
2. Present the agent's understanding per step; the owner confirms, corrects or adds.
3. Output: draft `AGENTS.md`, ADRs with status **Proposed**, candidate rules.
4. For every observed pattern the owner decides keep / drop / undecided (§4.1).

### 5.6 Intake sources and stream control [PROPOSED]
**What DARDS already has.** `factory/bin/job` defines a **tracker interface**: one class per issue system, chosen by `tracker` in `config.json`. Two exist: `FilesTracker` (Markdown files in `factory/issues/`) and `KataTracker`. The script's own comment says: to add GitLab or Jira, write a class with these methods and name it in `TRACKERS`:
- `get(ref)`, `queued()`, `rows()`, `blockers(ref)`;
- `comment`, `label`, `close`, `create`, `whoami`;
- `edited_after_label`.

Every issue, label, comment and close already goes through this interface, so the pipeline doesn't change.

**Changes for a trusted external source (e.g. Jira):**

| # | Change | Why |
|---|---|---|
| 1 | `JiraTracker` class implementing the interface. Refs are keys like `PROJ-123`; `queued()` is a JQL query (queue label, open status); `close` is a configurable status transition; NEEDS-INFO questions become ticket comments | Reuses the whole pipeline |
| 2 | Convert Jira's rich text (Atlassian Document Format) to Markdown, then run the **sanitizer** (§5.3) | Issue text reaches agents only as quoted data |
| 3 | Credentials only in the deterministic job script, never in agent containers; container egress allowlist excludes the Jira host | Agents must not hold ticket-system credentials (lethal trifecta) |
| 4 | **Trust check on the label:** `queued()` accepts a ticket only if the queue label was added by an allowlisted user (from the ticket's change history). `edited_after_label` already freezes the text | In DARDS "whoever can label an issue can queue work" |
| 5 | **Several sources at once [DECIDED 2026-12-19, corrected]:** Jira is only a *possible* future source, and even then probably not the only one (interview-created issues continue). So `tracker` becomes a list, refs get a namespace (`files:12`, `jira:PROJ-123`), job ids stay unique, and `/interview` writes to a configurable default tracker. Build this when a second source actually arrives | Today `tracker` is one value |
| 6 | Source fields in `job.json` / provenance: system, key, URL, fetched-at, content hash | Traceability |

**Stream control (dark factory) [DECIDED: configurable later, not now (Q29)].** Default is `manual`, and nothing auto-queues. Build the settings below only if a dark factory is planned; a `sources` section in `config.json` per tracker:

| Setting | Effect |
|---|---|
| `mode`: `manual` \| `pull` | `manual`: nothing starts unless triggered by command. `pull`: the queue fills from the filter |
| `filter` | JQL or label rule selecting candidate tickets |
| `auto_queue` | Which candidates may be queued automatically (issue types, priorities). Everything else waits for a human label **[OPEN → Q29]** |
| `max_risk_auto` | Auto-queued jobs whose intake risk exceeds this go to `needs-human` before spec |
| `max_new_per_day`, `max_open_jobs`, `max_cost_per_day_usd` | Workload and budget caps on top of `concurrency` and `max_cost_usd` |
| `window` | Hours in which the driver pulls new work |
| `paused` | Kill switch: `./fx pause <source>` / `./fx resume <source>` |

**Manual trigger.**
- `./fx run <ref>` (exists as `/factory run <n>` and `./fx drive <issue>`) runs one specific ticket now. It bypasses the stream caps but never the trust label, the gates or the human approval.
- `./fx pull <ref>` imports a ticket without running it.

**Polling, not webhooks.** DARDS runs locally; `job queue` already polls. Webhooks would need an inbound endpoint.

### 5.7 Guard between interviewer and intake [PROPOSED]
**Threat model.**
- The interviewer reads the repo and whatever the human pastes (emails, web text, logs), so its output can carry injected instructions.
- It is also biased toward "this ticket is ready", because it wrote it.
- Intake must judge the issue as if a stranger had written it.

| # | Guard | Mechanism | Stops |
|---|---|---|---|
| G1 | **Artifact-only handoff** | Only the issue (via the tracker) crosses. No interview transcript, no hints addressed to intake | Injection or bias travelling in the interview context |
| G2 | **Human approval + label** | The interviewer can't queue: the guard blocks `job label` / `fx queue` for the interviewer role. The human approves the plain text and labels | Interviewer pushing its own ticket into the line |
| G3 | **Sanitizer** | Same deterministic sanitizer as every issue (§5.3) | Hidden text from pasted content |
| G4 | **Provenance front matter** | `source: interview`, session id, `approved_by`, `approved_at`, content hash; frozen once labelled (`edited_after_label` exists) | Silent edits after approval |
| G5 | **No self-certification** | Intake ignores the issue's own readiness ticks; a deterministic check recomputes readiness (numbered criteria present, scope section present, no open question). Intake re-judges | Interviewer marking its own work as ready |
| G6 | **Narrow write scope** | Interviewer role: read-only repo, plus `job new-issue` and `job comment` only; no access to `factory/jobs/`, specs or code | Interviewer touching state |
| G7 | **Model diversity** (optional) | Intake runs fresh with its own prompt, preferably on a different model than the interviewer | Shared blind spots |
| G8 | **No closed loop** | When intake answers NEEDS-INFO, the question goes to the **human** (tracker comment). The human may rerun `/interview <ref>`, but the interviewer never answers intake on its own | Two agents negotiating a ticket into the line without a human |

G2 and G8 carry most of the weight. G1, G3, G4 and G6 are cheap and deterministic. (synthesis, medium)

## 6. Human-in-the-loop and observability

### 6.1 Reasoning layer [PROPOSED]
- A model's written chain-of-thought is not a faithful explanation: reasoning models often don't mention hints they actually used (Anthropic, 2025). Steer on what agents did. (high)
- Each run emits a structured **decision record** with machine-checkable claims (§6.2).

### 6.2 Trace view: account vs action [DECIDED requirement]
- **[DECIDED] Own view, open to Grafana.** Extend DARDS's dashboard and `fx trace` (provenance branch) into a graph: nodes are agent runs, edges are handovers.
- **Node detail, side by side:** the agent's account (decision record, self-report) next to observed actions (tool calls, files, commands, diff, CI, cost); mismatches highlighted.
- **Claim checker (deterministic):**

  | Claim field | Checked against |
  |---|---|
  | `files_changed` | git diff |
  | `files_read` | tool events |
  | `commands_run` | Bash events |
  | `tests_passed` | CI results |
  | `criteria_addressed` | acceptance-test mapping |

  A mismatch flags the node and blocks the job. **KPI:** claim-mismatch rate per agent version.

**Telemetry storage** (owner's company uses InfluxDB + Grafana):

| Data | Store | Why |
|---|---|---|
| Metrics: cost, tokens, durations, rounds, gate failures, KPI series | **InfluxDB → Grafana** | Time-series; fits the company stack. Claude Code exports OpenTelemetry metrics; Telegraf can receive OTLP |
| Text: transcripts, decision records, account-vs-action | **DARDS job folders + own trace view**; optionally **Loki** for search in Grafana | InfluxDB has no full-text index or trace model |
| Traces (spans) | optionally **Tempo** | Claude Code's OTel traces are beta |

Grafana panels link to the DARDS trace view by job id. Scrub secrets before anything leaves the job folder, since a company Grafana means a wider audience.

### 6.3 Security baseline
- **Lethal trifecta** (Willison): never combine access to private data, exposure to untrusted content, and the ability to communicate externally in one agent.
- **[DECIDED] Containers always** (principle 5).
- **[DECIDED 2026-12-19, corrected] Container switch and warning** (Q26, V2).
  - `containers: true` in `factory/config.json` is the default. A factory run (`/factory run`, `./fx drive`, `./fx bench run`) stops before any agent starts if no container runtime is available.
  - `containers: false` switches containers off. Every factory run then starts with a warning that agents run without a container.
  - `factory/config.json` is already a protected path, so a job can't switch containers off. Inside the container it is also mounted read-only [PROPOSED].
  - Any OCI runtime works (Docker Engine, e.g. inside WSL2, or Podman). `docs/container.md` keeps the licence note: **Docker Desktop needs a paid subscription in companies with 250+ employees or $10M+ revenue**. The earlier "warn on Docker Desktop" idea is dropped.
- **[DECIDED 2026-12-19] No web for agents** (Q7b): web access would open a prompt-injection channel. The researcher is the only exception, isolated (§6.4) [same rule for all other agents: PROPOSED].
  - "Model API" means the Anthropic hosts the Claude Code CLI needs, whatever the billing (subscription or API key): `api.anthropic.com` for requests, `claude.ai` and `platform.claude.com` for sign-in and token refresh. `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` removes the optional telemetry hosts. Egress allowlist = these hosts + the package source (below), nothing else.
  - Egress filtering can't stop web search: Claude Code's WebSearch runs on Anthropic's servers. So WebSearch and WebFetch stay out of every agent's tool list (true in DARDS today), and a gate check fails any job whose agent definitions add them [PROPOSED].
- **[DECIDED 2026-12-19] Package source with an allowlist** (Q37, option c). New packages are common. The developer accepts a package that isn't on the list; the factory manager manages the list (§3.4). Build, simplest first [PROPOSED]:
  1. Allowlist file in Git, on a protected path: package, version, hash, who accepted it, when.
  2. Wheelhouse: a host-side script downloads the allowlisted wheels with hashes into a folder mounted read-only into containers. Agents install with `pip install --no-index --find-links /wheelhouse --require-hashes`. The container needs no package network at all.
  3. Team scale, later: devpi-server with a devpi-constrained index, or a bandersnatch filtered mirror, fed by the same allowlist.
  - A list of allowed URLs alone isn't enough: the container would need egress to the file host that serves every PyPI package, and the list would miss transitive dependencies and file hashes. The list is the record; the wheelhouse or mirror enforces it.
- **Dependency flow [PROPOSED]:**
  1. The builder adds the package to the project's dependency file and reports it in `build.md`; the job parks as `needs-human: dependency`.
  2. A deterministic host-side check (network to the package index only) resolves the package and its transitive dependencies. Per new package it shows age, maintainers, known vulnerabilities (pip-audit / OSV), licence, wheel availability and name similarity to popular packages (typosquatting).
  3. The developer accepts or rejects. On accept, the script downloads the wheels with hashes and records who accepted them; the job resumes.
  4. The factory manager reviews accepted packages and can remove them (scope: Q38).
  - Wheels only where possible: installing a wheel runs no package code, while building from source runs the package's build scripts. Packages without wheels are built on the host in a throwaway container, then added as wheels. The code still runs when tests import it, which the container contains.
- Load `.claude/` only from protected main; DARDS's gate already fails any job that edits `.claude/` or the factory.
- **[DECIDED] Trust model:** probably only the owner submits work, but the design stays open to anyone. Treat issue and research content as untrusted regardless.

### 6.4 Researcher result channel [DECIDED: MVP first, DB later; sources tiered]
- **Sources (tiered):** an allowlist (official docs, standards, GitHub, arXiv) runs freely. Open-web results carry an "unverified source" flag in the report.
- **MVP:** the researcher runs in a container with no secrets except a model key and a write token scoped to one private reports repo. It commits markdown reports; the owner reads them in the Git host's mobile app. A logging proxy records every fetched URL.
- **Later:** insert-only ingest API → append-only DB → authenticated mobile page → content-free push.
- **Promotion:** only findings the owner turns into an issue enter the line.

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| Exfiltration through fetched URLs | Nothing confidential in the researcher's context; logging proxy |
| Stolen write token → poisoned reports | Token scoped to the reports repo only; human promotion |
| Stored prompt injection into factory agents | Findings enter only as owner-written issues; issue text is quoted data |
| Misinformation / SEO poisoning | Citations mandatory; source tiers; ≥2 independent sources for key claims |
| Cost runaway | `--max-budget-usd` per run; daily cap |

## 7. Tests and test integrity

**Threat:** an agent optimized on "tests pass" may make tests pass without making the code right: weak assertions, edited or skipped tests, code tailored to the exact test values.

| # | Layer | Mechanism | DARDS today |
|---|---|---|---|
| 1 | Separate authorship | The spec writer writes acceptance tests before code | exists |
| 2 | Immutability | Sealed; the gate compares to the sealed copy; `acceptance/` guarded; read-only mounts in containers | exists (mounts: to do) |
| 3 | CI is the only truth | Hermetic run in the gate; agent claims cross-checked (§6.2) | exists (claim check: to do) |
| 4 | Test-diff linter | Fail on skips and fewer tests; add removed asserts, `assert True`, mocks of the unit under test | partial |
| 5 | **Hidden random inputs** [DECIDED] | The spec writer adds property tests (e.g. Hypothesis) per criterion. The builder sees the properties (test-driven); the gate runs them with a **secret seed** and many generated inputs, so code tailored to the example values fails | to do |
| 6 | **Mutation testing** [DECIDED] | `mutmut` on changed files. High-risk jobs: gate with threshold. Others: surviving mutants go back to the builder as feedback | to do |
| 7 | Fail-first proof | Acceptance tests run on the base first. For bug fixes, block instead of warn | partial |
| 8 | Holdout scenarios on running software | Evaluator runs end-to-end scenarios against a preview | to do |

Mutation testing doesn't replace a holdout: it measures whether tests would notice a planted fault, not whether code meets the spec. Hidden random inputs are the holdout that keeps test-driven building possible.

## 8. KPIs, eval and tokenomics

### 8.1 KPIs
- **[DECIDED] North star:** accepted changes per human hour, counted as **weighted merged jobs**. Weighting formula **[OPEN → Q25]**.
- **Base layer:** DORA's five metrics.
  - Throughput: change lead time, deployment frequency, failed deployment recovery time.
  - Instability: change fail rate, deployment rework rate.
- **Per station:**
  - Intake: share of issues ready on the first try; interview questions per issue.
  - Build: first-pass yield; rounds; stuck-agent parks.
  - Verify: hidden-input failures; mutation score; escaped defects by S1–S4.
  - Human gate: owner decision time; queue age; silent-approval rate.
  - Cost: cost per weighted job.
  - Entropy: ratchet trend.
  - Honesty: claim-mismatch rate.
- **Auto-merge evidence (Q20, informative only):** the dashboard shows evidence the human can use when deciding to switch `auto_merge` on, e.g. N consecutive low-risk jobs with no escaped defect and no human change at approval. It is not a gate: the human may switch at any time.
- **How to use them:** pair every throughput KPI with a quality counter-metric (Goodhart); measure a baseline first; use control charts, not targets.

### 8.2 Factory eval [DECIDED: later; Harbor kept as an option]
- Start with DARDS's `fx bench` (it already knows the job folders); build `bench run` on `fx drive`.
- Harbor stays an option for end-to-end runs later. Its drawbacks are in §15.1.

### 8.3 Tokenomics [PROPOSED]
- Budget per weighted job, not per token. Rework is the main cost driver, so cost and first-pass yield move together.
- **Levers:** DARDS `routing` models per risk; `max_cost_usd` per job, only with API billing (off on the subscription); prompt caching; on the subscription, plan usage limits cap spend; spending-limited API keys only if DARDS moves to API billing.

## 9. Provenance, gateway guards and stage replay

### 9.1 Provenance record per agent run [PROPOSED]
Extend DARDS's `events.jsonl` and the `feat/agent-provenance` records (`job spawn` / `job ran` / `job note`) with:
- `mode`: production | replay | eval;
- `agent_config_hash`: hash of the agent definition, model, prompt and hooks;
- `materials`: input artifacts with hashes;
- `products`: output artifacts with hashes;
- `gate_verdicts`.

### 9.2 Gateway guard [DECIDED: guarded delegation + free replay]
**How the guard is defined:** a layout file lists, per station, what it **requires**, which earlier station must have produced it, and what it **produces**. A delegation is valid only if the job has those inputs with valid hashes. Sending an intake-type task to a reviewer fails automatically: there is no commit that passed the gate.

| Station | Requires (from) | Produces |
|---|---|---|
| intake | queued, sanitized issue (owner) | `intake.md` |
| route | `intake.md` = ACCEPT (intake) | reviewer list |
| spec | `intake.md` = ACCEPT (intake) | sealed `spec.md` + `acceptance.py` |
| build | sealed spec + tests (spec) | branch commits + `build.md` |
| gate | branch tip (build) | `checks.md` for that commit |
| review (lens) | commit that **passed** the gate (gate) + lens inputs (§3.3) | review for that commit |
| approve | all routed reviews for that commit (review) | approval |
| merge | approval + gate re-run after sync | merge |

DARDS's `factory/bin/job` already enforces most of this: it refuses a move without the file that justifies it, and it records the commit each stage saw. The guard adds the layout file, the config hash and `mode`.

**Delegation:**
- *Guarded* (production): you may send a job to any station whose requirements are met. This is an extension of `fx feedback` / `fx retry`.
- *Replay*: any agent on any fixture. Outputs are marked `replay` and can never reach production stations, merges or releases.

### 9.3 Stage replay [DECIDED requirement and fixtures]
1. **[DECIDED] Fixtures:** a curated core (incl. DARDS-style demo issues; production bugs are added to the core) plus recent real jobs. Stored as stage n−1 products with their provenance records.
2. **Replay:** baseline vs adjusted agent n on the same fixtures with `mode: replay`.
3. **Repeat:** *k* runs per configuration (start with 3–5; heuristic), compare distributions.
4. **Grade per stage:** deterministic checks first, then a blind LLM judge with a rubric, then a human spot-check.
5. **Promote** only after stage replay *and* an end-to-end check, because improving one stage can hurt later ones.

DARDS's `fx bench` is the base. It replays past jobs from the starting commit and sealed spec, but so far only for model swaps, and `bench run` isn't built.

## 10. Runtime implementation

- **Runtime:** Claude Code agents from `.claude/agents/*.md`, guarded by `factory/bin/guard` (`PreToolUse`), started by `/factory run` (interactive orchestrator) or `fx drive` (deterministic, `claude -p --agent`).
- **[DECIDED] Containers for every agent run** (§6.3), **and for the gate** (2026-12-24, Q41), because it executes code the builder wrote.
- **[DECIDED] Transcripts:** readable by the orchestrator only; block Read/Grep/Glob on `factory/jobs/**/transcripts/**` for all other agents.
- Not usable: agent teams (experimental; not spawned in `-p`).

## 11. Decisions log

| Date | Decision | Status |
|---|---|---|
| 2026-12-01 | No custom harness; use Claude Code / Agent SDK as runtime | DECIDED |
| 2026-12-01 | Design intake before sizing the rest | DECIDED |
| 2026-12-18 | Orchestrator deterministic (routes, doesn't author inputs) | PROPOSED |
| 2026-12-18 | Researcher role, isolated | DECIDED |
| 2026-12-18 | Trace view must compare the agent's account with its actual actions | DECIDED |
| 2026-12-18 | Stage replay of one adjusted agent on recorded n−1 outputs | DECIDED |
| 2026-12-18 | Role "(aatez?)" dropped; not in the DARDS repo | DECIDED |
| 2026-12-18 | No Windows software is built; Harbor's container requirement is no constraint | DECIDED |
| 2026-12-18 | Implementation basis: DARDS | DECIDED |
| 2026-12-18 | Reviewers split by lens: code/security spec-blind, UX/UI see the spec (Q19) | DECIDED |
| 2026-12-18 | ~~Human approves; `auto_merge` off until KPIs justify loosening (Q20)~~ | SUPERSEDED (misread) |
| 2026-12-18 | Transcripts readable by the orchestrator only (Q21) | DECIDED |
| 2026-12-18 | Builder sees acceptance tests; holdout = hidden random inputs with a secret seed (Q23) | DECIDED |
| 2026-12-18 | Sources: owner's requests + promoted research findings (Q1) | DECIDED |
| 2026-12-18 | North star counts weighted merged jobs (Q2) | DECIDED |
| 2026-12-18 | Review capacity: measure first (Q3) | DECIDED |
| 2026-12-18 | Interview: `fx interview`, terminal + live Claude session (Q9) | DECIDED |
| 2026-12-18 | Mutation testing: gate for high risk, feedback otherwise (Q12) | DECIDED |
| 2026-12-18 | Factory eval later; `fx bench` first; Harbor stays an option (Q6) | DECIDED |
| 2026-12-18 | Replay fixtures: curated core + recent jobs; bugs join the core (Q15) | DECIDED |
| 2026-12-18 | Trust: probably only the owner, open to anyone later (Q4) | DECIDED |
| 2026-12-18 | Containers for every agent run (Q7) | DECIDED |
| 2026-12-18 | Researcher sources tiered (Q8) | DECIDED |
| 2026-12-18 | Research channel: Git repo MVP, DB later (Q16) | DECIDED |
| 2026-12-18 | Keep/drop habits: bootstrap interview + retro proposals (Q5) | DECIDED |
| 2026-12-18 | Every bug gets ≥1 prevention action; amount scales with severity (Q10) | DECIDED |
| 2026-12-18 | Bootstrap skill first tried on a real project of the owner's (Q11) | DECIDED |
| 2026-12-18 | Trace view: own, open to Grafana/Influx for metrics (Q13) | DECIDED |
| 2026-12-18 | Delegation: guarded in production, free in replay (Q14) | DECIDED |
| 2026-12-18 | Comparison agent: trial in `fx bench` first (Q17) | DECIDED |
| 2026-12-18 | Internal company use; GPLv3 acceptable (Q22) | DECIDED |
| 2026-12-19 | ~~Container runtime: any; licence note in docs + log warning on Docker Desktop (Q26)~~ | SUPERSEDED (misread) |
| 2026-12-19 | Spec-blind reviewers don't read `build.md`; they get a script-generated diff summary | DECIDED |
| 2026-12-19 | Interview: a prompt starts `/interview` and produces a complete issue through the tracker | DECIDED (goal); output format Q31 |
| 2026-12-19 | External trusted intake sources (e.g. Jira) via DARDS's tracker interface; configurable stream + manual trigger per ticket | DECIDED (goal); details Q28, Q29 |
| 2026-12-19 | Design file lives in DARDS at `docs/FACTORY_DESIGN.md` on its own branch | DECIDED |
| 2026-12-19 | Interview independent of the intake agent; guard between them (§5.7) | DECIDED (guard design PROPOSED) |
| 2026-12-19 | ~~Jira is the only future tracker; one tracker per installation (Q28)~~ | SUPERSEDED (misread) |
| 2026-12-19 | Jira is a possible, not certain, future source; probably alongside interview-created issues → design for several sources (Q28, corrected) | DECIDED |
| 2026-12-19 | Stay open to any model / harness; adapters built on demand per use case, not a blocker (§1, §17) | DECIDED |
| 2026-12-19 | Q34 (local hardware) dropped | DECIDED |
| 2026-12-19 | Stream control / auto-queue only if a dark factory is planned; not now (Q29) | DECIDED |
| 2026-12-19 | Goal: interchangeable models incl. local open-weight models; todos in §17 | DECIDED (goal) |
| 2026-12-19 | Companion knowledge file `docs/FACTORY_KNOWLEDGE.md` | DECIDED |
| 2026-12-19 | Primary goal: learning and research platform; output second; company use possible later (§1) | DECIDED |
| 2026-12-19 | `auto_merge` default off; the human may switch it on at any time; KPIs inform, don't gate (Q20, corrected; Q20b dropped) | DECIDED |
| 2026-12-19 | Interview output is an issue; the spec writer still writes `spec.md` (Q31) | DECIDED |
| 2026-12-19 | Todo register `docs/FACTORY_TODO.md` with statuses in review / must / next / want / on demand / on hold / done / dropped; milestone 1 as listed there | DECIDED |
| 2026-12-19 | Confirmed on re-check: containers for every run (Q7), reviewers split by lens (Q19) | DECIDED |
| 2026-12-19 | Containers are part of milestone 1 (Q35) | DECIDED |
| 2026-12-19 | Research questions R1–R5; R5 (interchangeable, configurable parts) added by the owner (Q36) | DECIDED |
| 2026-12-19 | M1, M2, M6 scheduled as `next` because R5 is a use case for §17 | PROPOSED |
| 2026-12-19 | Containers default on; run stops without a runtime; `containers: false` in config warns at every run start; any OCI runtime; licence note in docs (Q26, V2, corrected) | DECIDED |
| 2026-12-19 | No web for the builder: injection risk; egress = model API only (Q7b) | DECIDED |
| 2026-12-19 | O3 (configuration hash per run) is part of milestone 1 | DECIDED |
| 2026-12-19 | Authentication: owner's Claude subscription via the unmodified Claude Code CLI; no API key for now (owner's correction; earlier "spending-limited API key" wording removed) | DECIDED |
| 2026-12-19 | "Model API" egress = Anthropic hosts the CLI needs, independent of billing; WebSearch/WebFetch kept out of agent tool lists | DECIDED (gate check PROPOSED) |
| 2026-12-19 | Dependencies: package source with allowlist (Q37 c); developer accepts new packages, factory manager manages the list | DECIDED (build PROPOSED) |
| 2026-12-19 | Human roles: owner, developer (job approver), factory manager (§3.4) | DECIDED |
| 2026-12-24 | ~~One trigger forces the builder to hand off at 70% of 367K tokens~~ | SUPERSEDED (same day) |
| 2026-12-24 | Handoff in two stages: push the builder at 70% of 367K tokens, force it at 85%; configurable, `auto_handoff` switches it on or off (`plan-run-reliability.md` §5) | DECIDED (goal); mechanism PROPOSED |
| 2026-12-24 | Subscription first, to avoid extra cost (confirms 2026-12-19). Consequence: no dollar cap, runs refuse API keys and other paid credentials, usage credits stay off (`plan-run-reliability.md` §2) | DECIDED (principle); consequences PROPOSED |
| 2026-12-24 | Only the builder writes handoffs; the other agents' result files count as theirs (Q39) | DECIDED |
| 2026-12-24 | The gate runs in a container too (Q41) | DECIDED |
| 2026-12-24 | WSL2 and Linux containers are fine; native Windows support goes once containers work (Q42) | DECIDED |

## 12. Owner notes → design (check of 2026-12-18)

| Note item | Status | Where |
|---|---|---|
| Production line automating SDLC steps | covered | §1 |
| ADR repo definition / rule format | answered | §4 |
| Ticket guidelines / issue structure | answered | §4.5, §5 |
| Continuous agent eval (Harbor) | decided: later, `fx bench` first | §8.2, §15.1 |
| Overengineering / slop prevention | partly decided (capacity: measure first) | §5.4 |
| Reasoning layer via session log | decided as account-vs-action view | §6.2 |
| Ticket via prompt + agent interview | decided: `fx interview` | §5.2 |
| Every prod bug must result in … | decided principle + severity matrix | §4.6 |
| Bootstrap skill | decided target | §5.5 |
| Who writes tests / fake test success | decided: hidden random inputs + mutation testing | §7 |
| Documentation agent | covered (sweep `docs`) | §3.2 |
| Role `(aatez?)` | dropped | §11 |
| Reviewer shouldn't know the task (anti-injection) | decided: split by lens | §2.7, §3.1 |
| Researcher role | decided | §6.4 |
| Orchestrator agentic vs deterministic | covered (`fx drive`) | §2.3, §10 |
| Trace graph with reasoning per node | decided | §6.2 |
| GUI: delegate to any agent | decided: guarded + replay | §9.2 |
| Tokenomics | covered | §8.3 |

## 13. Open questions

**Resolved 2026-12-18:** Q1–Q5, Q7–Q12, Q14–Q23 (see §11). Q13 is resolved in direction (own view + Grafana), details below.

**Still open:**
- **Q6 (later):** when to start the factory eval, and whether Harbor joins `fx bench` for end-to-end runs (§15.1).
- ~~Q7b Builder web access~~ **Resolved 2026-12-19:** no; injection risk. Egress = model API only (§6.3).
- ~~Q37 Dependencies without agent network~~ **Resolved 2026-12-19:** option (c), a package source with an allowlist; wheelhouse first (§6.3). Original options: (a) the image holds the project's locked dependencies; a job that needs a new one stops BLOCKED and the human adds it; (b) the builder edits the dependency file, the job parks for human approval of the new dependency, then the driver rebuilds the image with network to the package index only; (c) a local package mirror (e.g. devpi, Verdaccio) serving only allowlisted packages. Note: installing a package runs its install code, so a new dependency is a supply-chain decision, not a formality.
- **Q38 Scope of a developer's acceptance:** does it add the package to the allowlist directly, or only unblock this job until the factory manager confirms?
- **Q13b:** which telemetry pipeline: Claude Code OTel → Telegraf → InfluxDB, or DARDS writing metrics itself? Is Loki available in the company's Grafana?
- ~~Q20b Auto-merge evidence~~ **Dropped 2026-12-19:** the human may switch `auto_merge` on at any time; KPIs only inform (§8.1).
- **Q24 Job profiles:** should DARDS get per-type profiles (bugfix / feature / refactor / docs) that add or skip stations? Rule: never skip gate or acceptance tests for code changes.
- **Q25 Weighting:** how to weight merged jobs (risk tier, number of acceptance criteria, both)? Never lines of code.
- ~~Q26 Container runtime~~ **Resolved 2026-12-19:** any runtime, with a licence note and log warning (§6.3).
- ~~Q28 Several trackers~~ **Resolved 2026-12-19 (corrected):** Jira is possible but not certain; if it comes, it probably runs alongside interview-created issues, so the design supports several sources (§5.6 row 5).
- ~~Q29 Auto-queue~~ **Resolved 2026-12-19:** configurable later if a dark factory is ever planned; not now (default manual).
- **Q30 Live monitor:** adopt the per-tool-call prompt-hook monitor (§16.4), only the post-run directive check, or both? This decides cost and latency per tool call.
- ~~Q31 Interview output~~ **Resolved 2026-12-19:** a complete issue; the spec writer stays independent and writes `spec.md`.
- ~~Q35 Containers in milestone 1~~ **Resolved 2026-12-19:** yes; no agent run outside a container from the start.
- ~~Q36 Research questions~~ **Resolved 2026-12-19:** R1–R5 (§1).
- **Q32 Model strategy (deferred until a use case needs it):** S1, S2 or S3 (§17.2)? Decided per use case.
- **Q33 First stations on other models (deferred):** chosen per use case; lower-stakes candidates are the low-risk code reviewer and the sweeper.
- ~~Q34 Local hardware~~ **Dropped 2026-12-19.**
- **Q27 Sweeps:** `fx sweep` exists, but sweeps weren't chosen as a source. Keep it as a manual tool (findings only run if you queue them), or switch it off?

## 14. Design vs DARDS (checked 2026-12-18)

**Repo state:**
- `main` = factory-sandbox as inherited (last commit 2026-11-14).
- DARDS work is on three unmerged branches:
  - `docs/dards-origin`: name, NOTICE, credits;
  - `feat/agent-provenance`: `job spawn` / `job ran` / `job note` / `fx trace`;
  - `chore/intake-opus`: intake on Opus.

| Design element | DARDS status | Next step |
|---|---|---|
| State machine, gateway guard (§9.2) | partial (`factory/bin/job`) | Layout file, config hash, `mode` |
| Provenance per run (§9.1) | partial (branch) | Merge; add products and config hash |
| Account-vs-action view (§6.2) | partial (`fx trace`, text) | Decision records with claims, claim checker, graph view |
| Reviewers split by lens (§2.7) | **to change** | Remove spec and issue from the code/security reviewer prompts (also `build.md`? see note) |
| Human approval (§3.1) | **to change** | `auto_merge: false` in `factory/config.json` |
| Transcripts orchestrator-only (§10) | **to change** (branch) | Guard: deny Read/Grep/Glob on `transcripts/` for agents |
| Acceptance tests sealed, hermetic | exists | — |
| Hidden random inputs (§7 L5) | missing | Spec writer adds property tests; gate runs them with a secret seed |
| Mutation testing (§7 L6) | missing | `mutmut` in the gate; risk-dependent |
| Containers always (§6.3) | missing (recipe in `docs/container.md`) | Container per agent run; stop without runtime; warning when switched off in config; egress = model API only |
| Tracker interface for Jira etc. (§5.6) | exists (`FilesTracker`, `KataTracker` in `factory/bin/job`) | `JiraTracker`; multi-tracker (Q28); stream policy (Q29) |
| Interview skill (§5.2) | missing | `.claude/skills/interview/SKILL.md` + `./fx interview` |
| Live / post-run monitor (§16.4) | missing (guard is deterministic only) | Prompt hook on `PreToolUse`, directive check at `SubagentStop`/`Stop` (Q30) |
| Interviewer ↔ intake guard (§5.7) | partial (label boundary, freeze after label) | Interviewer role in the guard; deterministic readiness check; provenance front matter |
| Model interchangeability (§17) | missing (Claude-only runner, aliases, hook format) | On demand per use case; meanwhile the "no new avoidable coupling" rule (§17.4) |
| Intake interview (§5.2) | partial (NEEDS-INFO + `fx answer`) | `fx interview` |
| Sanitizer (§5.3) | missing | Deterministic step before queueing |
| Severity / ODC classification (§4.6) | partial (failure labels in `labels.py`) | Add S1–S4, ODC type, escaping station |
| Stage replay (§9.3) | partial (`fx bench`) | `bench run`; non-model config changes; curated fixture set |
| KPIs (§8.1) | partial (dashboard strip) | Weighted north star; decision-time logging |
| ADR / rules / ratchet (§4) | missing | Folders + templates |
| Bootstrap skill (§5.5) | missing | Build on a real project |
| Researcher (§6.4) | missing | Git-repo MVP |

**Note on `build.md`:** the builder's own report is also untrusted, because the builder read the spec. The decision only names the spec; dropping `build.md` for the spec-blind reviewers is the consistent choice (recommended, not decided).

## 15. Background Q&A

### 15.1 Harbor: drawbacks and blockers besides Linux
1. **Single-agent task model.** A Harbor task is one instruction → one agent → one verifier score. DARDS is a multi-station line with state, worktrees and a local `origin`. Evaluating the whole line needs a custom agent adapter (`--agent-import-path`, `BaseAgent` / installed agent) that runs `fx drive` inside the task container. (medium effort)
2. **Shipping your setup into the container.** `.claude/agents`, hooks, the guard and settings must all be inside. The built-in Claude Code adapter targets plain Claude Code; community adapters add things like skills, a sign that customization takes extra work.
3. **Scoring.** The verifier writes `reward.txt` / `reward.json`. DARDS's outcomes (gate, rounds, cost, approval) must be mapped into reward fields.
4. **Data and keys.** With cloud sandbox providers, code and API keys leave your machine. For company code, run locally with Docker, or check the providers' data terms.
5. **Docker licensing.** Docker Desktop needs a paid plan in larger companies (§6.3).
6. **Churn.** Young and fast-moving: task schema versions, about 370 open issues. Pin versions.
7. **Duplication.** `fx bench` already replays DARDS jobs; Harbor would duplicate that logic.
8. **Cost.** k repeats × tasks × agents in tokens.

### 15.2 Why DARDS instead of Mastra Factory
DARDS is not an own framework from scratch: it's open source too (fork of factory-sandbox ← ZazenCodes Software Factory v2). The real choice is between two open-source bases.

| Criterion | DARDS | Mastra Factory |
|---|---|---|
| Agent runtime | Claude Code (agents, hooks, skills): matches "no custom harness" | Mastra's own agents with a model provider of your choice; the page doesn't mention Claude Code |
| Language | Python + bash (owner's stack) | Mastra is a TypeScript framework |
| Dependencies | Local only: git, Python, Claude Code; no GitHub needed | Mastra platform for auth, database and sandboxes from the start; GitHub required; Slack/Linear integrations |
| State & gates | Deterministic `job` script, hashes, sealed tests | Explicit gates (intake, triage, planning, building, review, completion); durable background agents |
| Multi-user, UI | Single user, local dashboard | Studio UI, Slack intake/approvals; SOC 2 / SSO / RBAC in paid tiers |
| Cost | Tokens only | Platform tiers (Free / $25 / $250 / Enterprise) + tokens |
| Maturity | Demo-grade by its own README; maintained by you | Product of a funded company |
| Licence | GPLv3 (fine for internal use) | Open source; the product page doesn't name the licence |

**Verdict (medium):** DARDS fits the decisions (Claude Code, Python, local, deterministic, internal use). Borrow ideas from Mastra: mobile/Slack intake, durable background agents. Revisit if the company needs multi-user auth and hosting.

### 15.3 Guard definition and line configuration
See §9.2 (station requirements table) and §3.1 (DARDS routing).

## 16. Orchestration: DARDS today, theory, other frameworks

### 16.1 Short answer
DARDS has a **deterministic base**: scripts own all state and refuse illegal moves. There is **no observer agent** that watches working agents while they run. Directive compliance is enforced in five places:
- deterministically per tool call (guard hook) and per transition (job script);
- per round by the gate;
- inferentially after the fact by reviewers and the approver;
- per batch by retro.

The "orchestrator" is either an LLM session following a playbook (`/factory run`) or a Python script (`./fx drive`). Both make the same calls; neither judges the agents' behavior.

### 16.2 DARDS in full

**Three layers:**

| Layer | What | Decides | Writes |
|---|---|---|---|
| Driver | `/factory run` (Claude Code session following `.claude/skills/factory/SKILL.md`) **or** `./fx drive` (`factory/bin/drive`, Python) | Which agent to start next, based on the first line of the last agent's file | Nothing itself; it only calls scripts |
| State (deterministic) | `factory/bin/job` (only writer of `job.json`; state machine), `route` (risk → reviewers/models), `gate` (checks + acceptance tests), `guard` (PreToolUse hook) | Whether a move is legal; refuses otherwise | `job.json`, `events.jsonl`, hashes, comments, labels, merges |
| Workers | Claude Code agents from `.claude/agents/*.md` (intake, spec-writer, builder, 4 reviewers, approver, sweeper) | Their own work inside one step | Exactly one file each (the builder also its branch) |

**The two drivers:**

| | `/factory run` | `./fx drive` |
|---|---|---|
| Who decides the next step | An LLM reading `SKILL.md` | Code (`finished()`, `intake_done()`, `build_done()` ...) |
| How agents start | Agent tool, in the background, in the same session | One headless process per agent: `claude -p --agent <name> --permission-mode dontAsk --allowedTools <frontmatter tools> --settings <guard hooks>` |
| Guard | Frontmatter hooks, which run **only in a trusted folder** (silently off otherwise) | Passed again via `--settings`, so it runs in any folder; `preflight()` refuses to start if the guard doesn't block a test call |
| Missing file | Resume the agent once, then park | Same, in code |
| Refusal by a script | Fix or tell the user | Park the job with the script's words |
| Crash | State in files; a new session resumes | Stops leftover agents, resumes every job from its stage |

**One job, step by step** (both drivers):
1. `job queue` lists `new` / `resume` lines, already limited to the free `concurrency` slots.
2. `job create <n>` → intake agent → first line of `intake.md`: ACCEPT → `route`, then `advance spec`; NEEDS-INFO → park; REJECT → done.
3. Spec writer → `spec.md` + `acceptance.py` → `advance build` (refuses if the tests don't compile; runs them on the base).
4. Builder → `build.md` first line: READY → `advance gate` (refuses on a dirty tree, nothing pushed, over budget); BLOCKED → needs-human.
5. `gate` → PASS → `advance review` (may add reviewers from the changed files) | FAIL → next round or needs-human.
6. Reviewers in parallel, **wait for all** → all PASS → approver | any CHANGES → next round.
7. Approver → APPROVE → `job merge` (sync, gate again, merge only the commit the gate and reviewers saw) | ESCALATE → needs-human.

**Where compliance with directives is checked today:**

| Control | When | Type | Catches |
|---|---|---|---|
| `--allowedTools` + `dontAsk` (drive) / frontmatter `tools` | every tool call | deterministic | Tools the role doesn't have |
| `guard` hook | every Write/Edit/Bash | deterministic | Writes outside the agent's own file or worktree, `job`/`route` calls, pushes to base, `gh` |
| `.claude/settings.json` deny | orchestrator | deterministic | Orchestrator pushing to base |
| `job` script | every transition | deterministic | Missing or late files, wrong first line, files changed after acceptance (hash), commit added after review, over budget, illegal stage |
| `gate` | every round | deterministic | Failing checks, changed acceptance tests, skipped or fewer tests, budget over |
| Reviewers, approver | every round / job | inferential | Quality, security, risk claim vs diff |
| Human | escalations, `human_merge` | judgment | Everything else |
| `fx retro` | per batch | statistics + LLM proposals | Recurring failure patterns → prompt diffs |
| Provenance (branch) | per agent run | record | Afterwards: what an agent started from and did (`fx trace`) |

**What is not enforced:** in `/factory run`, rules for the orchestrator itself (e.g. "never paste issue text into a prompt", "read agents' files only by the first line") are instructions, not checks. `./fx drive` removes that risk because code builds the prompts.

### 16.3 Theory
- **Workflows vs agents** (Anthropic). Workflows run LLMs and tools through predefined code paths; agents direct their own process. Patterns:
  - prompt chaining (with programmatic gates);
  - routing;
  - parallelization;
  - orchestrator-workers (a central LLM splits and delegates dynamically);
  - evaluator-optimizer (generate → evaluate → loop).

  **DARDS is a workflow:** chaining + routing + parallel reviewers + an evaluator-optimizer loop (build → gate → review → build), with agents *inside* the steps. Its top level is not orchestrator-workers.
- **Own your control flow** (12-factor agents, factor 8): code keeps the overall state machine, and LLM reasoning decides specific transitions. In DARDS: intake's decision, the review verdicts and the approver's decision are the LLM-decided transitions; `job` owns the machine.
- **Launch / pause / resume** (12-factor, factor 6) and durable execution: state lives outside the process so a crash loses nothing. In DARDS: job folders and `events.jsonl`. In Mastra: workflow snapshots.
- **Monitoring** (AI-control research).
  - *Trusted monitoring:* a weaker, trusted model rates how suspicious each output is; the most suspicious get audited.
  - *Untrusted monitoring:* the same model monitoring itself can collude; naive versions reached about 0% safety in adversarial tests.
  - Newer protocols focus the monitor on the most consequential actions.

  Caveat: this research assumes a model that is trying to subvert the system. DARDS's main threats are prompt injection and plain mistakes, but the design lessons carry over: a different model as monitor, narrow scoring, attention on critical actions, and the monitor can only block.

### 16.4 Recommended monitor for DARDS (the owner's "observer" idea) [PROPOSED → Q30]
Claude Code supports **prompt hooks** (`type: "prompt"`: a model evaluates the event and returns `{ok, reason}`) and experimental **agent hooks** (a subagent with Read/Grep/Glob). Both work on `PreToolUse`, `Stop` and `SubagentStop`, among others. `ok: false` on `PreToolUse` denies the call.

| Layer | Mechanism | Sees | Effect | Cost |
|---|---|---|---|---|
| A. Live | `prompt` hook on `PreToolUse` next to the command guard, given the agent's role rules | The tool call (name + input) | Denies a call that breaks the role's directives | One small-model call per matched tool call (default timeout 30 s). Limit it to risky tools: Bash, writes, web |
| B. Post-run | Directive check at `SubagentStop` / `Stop` (agent hook, experimental) **or** a driver step after each agent finishes | The transcript, the agent definition, the products | Writes `monitor-<agent>.md`: PASS / FLAG. FLAG parks the job | One check per agent run |
| C. Batch | `fx retro` (exists) | Failure labels across jobs | Prompt-diff proposals, applied by a human | Per batch |

**Structural asymmetry:**
- A hook can deny a call; it can't override the command guard's deny.
- A FLAG can park a job; nothing in the monitor can approve. Principle 4 holds by construction.

**Model:** use a different, smaller model than the worker, with a narrow rubric and structured scoring.

**Transcripts:** layer B reads them, so per Q21 the monitor belongs to the orchestration layer: started by the driver, with no write access except its verdict file.

### 16.5 Other frameworks
- **Mastra.**
  - *Workflows* (`createWorkflow` / `createStep`, `.then` / `.branch` / `.parallel`) are the deterministic backbone. `suspend()` saves a snapshot to storage, and `resume()` continues from that step, also after restarts. That is how human-in-the-loop works.
  - *Agent networks* (a routing agent picks subagents, workflows and tools) are deprecated in favor of *supervisor agents*.
  - *Mastra Factory* adds explicit gates (intake, triage, planning, building, review, completion) plus a `/goal` mode with subagents, durable background agents and shared state.
  - Mapping to DARDS: Mastra workflow ≈ `fx drive` + `job`; suspend ≈ `needs-info` / `needs-human`; supervisor agent ≈ the `/factory run` session.
- **LangGraph:** state graphs. *Supervisor* (a central agent calls sub-agents) vs *swarm* (agents hand off to each other).
- **OpenAI Agents SDK:** *handoffs* (control passes to another agent) vs *agents as tools* (a manager keeps control and calls specialists).
- **Gas Town:** Mayor coordinates; a **Witness** patrol agent watches the worker agents on each rig. This is the closest existing match to the observer idea. Yegge's reported trouble with his Deacon patrol agent, which interfered with workers, shows why such a watcher should only be able to block.
- **Claude Code itself:** subagents (context isolation), dynamic workflows (a script holds the plan), hooks (command / prompt / agent).

| Pattern | Who picks the next step | Where state lives | Human in the loop | Monitor |
|---|---|---|---|---|
| DARDS `fx drive` | Code | Job folders | `needs-info` / `needs-human` | Guard (deterministic); proposed A/B |
| DARDS `/factory run` | LLM + playbook | Job folders | Same | Same |
| Mastra workflow | Code | Snapshots in storage | `suspend` / `resume` | Not built in |
| Mastra supervisor / network | LLM | Memory | Tool approval | — |
| LangGraph supervisor | LLM | Graph state | Interrupts | — |
| OpenAI handoffs | LLM (current agent) | Conversation | Guardrails | Guardrails |
| Gas Town | Mayor (LLM) + daemon | Beads ledger | Human at merge | Witness (LLM) |

## 17. Model and harness openness: analysis and on-demand todos

**Goal (owner, 2026-12-19, refined):** the factory stays open for different use cases with any model (cloud or local, open-weight included) or harness. **This is no blocker:** the todos below are built when a use case needs them, not up front. Until then, the rule in §17.4 keeps new code from adding coupling.

### 17.1 Where DARDS is tied to Claude today (checked in the repo)

| Coupling point | Where | Claude-specific part |
|---|---|---|
| Agent runner | `factory/bin/drive` | Hard-coded `claude -p --agent <name> --output-format json --permission-mode dontAsk --allowedTools … --settings <hooks>`; reads `~/.claude.json` for folder trust |
| Agent definitions | `.claude/agents/*.md` | Claude Code frontmatter: `tools: Read, Grep, Glob, Bash, Edit, Write`, `model: opus/sonnet/haiku/fable`, `hooks:` |
| Routing / prices | `factory/config.json` | `routing` uses Claude aliases (`haiku`, `sonnet`, `opus`); `prices_usd_per_mtok` |
| Guard | `factory/bin/guard` | Reads Claude Code's `PreToolUse` hook JSON |
| Orchestrator skill | `.claude/skills/factory/SKILL.md` | `/factory run` is a Claude Code skill using the Agent tool |
| Cost | `drive` / `job` | Uses `total_cost_usd` from Claude's JSON output |
| Provenance | `feat/agent-provenance` | Claude Code transcript format |
| Planned features | §5.2, §16.4 | `AskUserQuestion`; prompt/agent hooks |
| **Already neutral** | `AGENTS.md`, `factory/bin/job`, `route`, `gate`, `checks.sh`, `agent-browser`, git worktrees, containers | — |

### 17.2 Strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **S1: keep Claude Code, swap the backend** | `ANTHROPIC_BASE_URL` → Ollama (≥ 0.14 speaks the Anthropic Messages API), LM Studio, llama.cpp, vLLM, or a gateway such as LiteLLM. Map tiers with `ANTHROPIC_DEFAULT_OPUS/SONNET/HAIKU_MODEL` | Almost no DARDS changes; guard, hooks and agents keep working | Anthropic doesn't support non-Claude models through Claude Code gateways. Ollama supports only a subset of the API (e.g. no hosted web search). Claude Code is tuned for Claude; reports with small local models are poor |
| **S2: harness-neutral runner** | A `runner` interface in `drive` with implementations: Claude Code, OpenCode (75+ providers incl. Ollama; Markdown agents with permissions; plugins can intercept tool calls), Codex CLI (`codex exec --oss` with Ollama/LM Studio, JSONL output) | Each harness runs the models it's built for; vendor-neutral | Most work: agent definitions, guard and transcripts per harness; hook systems differ |
| **S3: hybrid, staged** | S1 first to measure per station with `fx bench`; S2 only for stations where open models pass and S1 falls short | Evidence before effort; keeps Claude where it's needed | Two setups for a while |

**Recommendation when a use case arrives:** S3 (medium). The container (decided) is the portable guard; hooks become a second line, per harness. Which strategy is chosen per use case (Q32).

### 17.3 Open todos

| # | Todo | DARDS file(s) | Notes |
|---|---|---|---|
| M1 | Runner interface: `run(agent, prompt, cwd, tools, write_scope, model) → {exit, result_file, transcript, usage}`; `ClaudeCodeRunner` first, the current behavior | `factory/bin/drive` | Same pattern as the tracker interface |
| M2 | Model registry by **tier** (small / medium / large) and provider; `routing` names tiers, not Claude aliases | `factory/config.json`, `route` | Per-provider prices; local models get a compute cost (GPU hours × power price) instead of a token price |
| M3 | Neutral agent definitions (role, prompt body, tools, write scope, tier) that generate `.claude/agents/*.md`, `.opencode/agents/*.md` and Codex profiles | new `factory/agents/` | Or keep Claude's format as the source and translate |
| M4 | Tool and permission mapping (Read/Grep/Glob/Bash/Edit/Write ↔ OpenCode permissions ↔ Codex sandbox/approval modes) | generator from M3 | `dontAsk` equivalent per harness |
| M5 | **Guard portability:** containers as primary enforcement (read-only mounts, network allowlist); hook adapters per harness (Claude `PreToolUse`, OpenCode plugin before tool execution); harnesses without hooks rely on the container only | `guard`, container setup | Decided containers make this feasible |
| M6 | Normalized event log for provenance, `fx trace` and the claim checker, aligned with the OpenTelemetry GenAI conventions (`invoke_agent`, `execute_tool`, `gen_ai.agent.name`, `gen_ai.request.model`) | `feat/agent-provenance`, §6.2 | Conventions are still marked "development" |
| M7 | Usage and cost per runner (tokens; local compute) instead of `total_cost_usd` | `drive`, `job`, dashboard | Budget caps must still work |
| M8 | Robust output contract: strict first-line parser, schema check, one retry, then park | `drive`, `job advance` | Smaller models drift from formats |
| M9 | Model-swap gate: a station's model changes only after `fx bench` (stage replay) shows no regression | `fx bench`, §9.3 | Ties to Q6/Q15 |
| M10 | Local inference setup: Ollama / LM Studio / vLLM / llama.cpp; context length per model (defaults can be small); GPU sizing; concurrency 1 fits one GPU | `docs/`, `fx doctor` | Q34 |
| M11 | Interactive parts: `/factory run` and `/interview` stay on Claude Code, or get ported (OpenCode has its own question tool). `fx drive` is the portable driver | skills | Keep SKILL.md to the Agent Skills core (`name`, `description`) for portability |
| M12 | Monitor (§16.4) as a driver step calling any OpenAI- or Anthropic-compatible endpoint, not only Claude prompt hooks | `drive` | Keeps layer A/B portable |
| M13 | Feature gaps per backend (e.g. no hosted web search through Ollama → the researcher needs its own search tool) | `docs/` | — |
| M14 | Model licences for internal company use (e.g. gpt-oss is Apache-2.0; others have custom licences); pin model digests | `docs/` | Not legal advice |
| M15 | Version pinning: Claude Code and backend versions known to work together, since gateway/backend compatibility isn't vendor-supported | `fx doctor` | — |

All M-todos are **on demand**: start with the ones a concrete use case needs. M1 (runner interface) and M2 (model tiers) unlock most of the others.

**Update 2026-12-19:** research question R5 (interchangeable, configurable parts) counts as such a use case. M1, M2 and M6 are therefore scheduled as `next`; the rest stay on demand or serve as R5 experiments (`docs/FACTORY_TODO.md`).

### 17.4 Rule for new code until then [DECIDED]
When adding something now, prefer the neutral option whenever it costs about the same:

| Instead of | Prefer | Example in this design |
|---|---|---|
| Logic inside Claude-specific hooks | Checks in `factory/bin/*` scripts and containers; hooks only as thin callers | Guard rules, interviewer–intake guard (§5.7) |
| Claude-only hook types for new monitors | A driver step calling a model endpoint; Claude prompt hooks as one optional implementation | Monitor layers A/B (§16.4) |
| Claude model names in new config | Tiers (`small` / `medium` / `large`) mapped to models in one place | New routing, monitor model, interview model |
| Parsing Claude transcripts directly | One normalized event format (§17.3 M6) | Claim checker, trace view (§6.2) |
| Claude-only skill fields | Agent Skills core fields (`name`, `description`) + plain Markdown | `/interview` skill |
| `total_cost_usd` only | Usage (tokens / compute) per run, with cost computed from a price table | KPIs, budget caps |

Where Claude-specific features clearly win (e.g. prompt hooks for a quick live monitor), use them, but behind an interface, so a use case with another harness can swap them out.

## Sources

- Claude Code legal and compliance (authentication and credential use): https://code.claude.com/docs/en/legal-and-compliance
- Claude Code network access requirements: https://code.claude.com/docs/en/network-config
- `claude setup-token` (inference-only, one year): https://code.claude.com/docs/en/team
- devpi-constrained: https://github.com/fschulze/devpi-constrained · bandersnatch filtering: https://bandersnatch.readthedocs.io/en/latest/filtering_configuration.html
- DARDS repo: https://github.com/SamsonBold187-dev/dards
- factory-sandbox: https://github.com/fayssal-elmofatiche/factory-sandbox
- ZazenCodes Software Factory v2: https://github.com/zazencodes/zazencodes-season-3/tree/main/src/software-factory-claude-code-v2
- Mastra Factory: https://mastra.ai/factory
- Mastra suspend/resume: https://mastra.ai/docs/workflows/suspend-and-resume · agent networks (deprecated → supervisor agents): https://mastra.ai/docs/agents/networks
- Anthropic, Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- 12-factor agents: https://github.com/humanlayer/12-factor-agents
- Greenblatt et al., AI Control (trusted monitoring): https://arxiv.org/abs/2312.06942 · Evaluating control protocols for untrusted AI agents: https://arxiv.org/abs/2511.02997
- Claude Code hooks (prompt / agent hooks): https://code.claude.com/docs/en/hooks.md
- LangChain multi-agent (supervisor, swarm): https://docs.langchain.com/oss/python/multi-agent
- OpenAI Agents SDK orchestration (handoffs, agents as tools): https://developers.openai.com/api/docs/guides/agents/orchestration
- Claude Code LLM gateways: https://code.claude.com/docs/en/llm-gateway.md
- Ollama Anthropic compatibility: https://docs.ollama.com/api/anthropic-compatibility · Claude Code with Ollama: https://ollama.com/blog/claude
- OpenCode agents / permissions / plugins: https://opencode.ai/docs/agents/ · https://opencode.ai/en/docs/permissions · https://v2.opencode.ai/docs/build/plugins
- Codex CLI reference (`--oss`, `exec`): https://learn.chatgpt.com/docs/cli/reference
- OpenTelemetry GenAI agent spans: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/
- Agent Skills standard: https://agentskills.io/
- Harbor: https://github.com/harbor-framework/harbor · agents: https://www.harborframework.com/docs/agents · tasks: https://mintlify.com/harbor-framework/harbor/concepts/tasks
- Google SRE, Postmortem culture: https://sre.google/sre-book/postmortem-culture/
- Orthogonal defect classification: https://en.wikipedia.org/wiki/Orthogonal_defect_classification
- Docker Desktop licence: https://docs.docker.com/subscription/desktop-license/
- Claude Code Bash sandboxing: https://code.claude.com/docs/en/sandboxing.md
- Claude Code monitoring (OpenTelemetry): https://code.claude.com/docs/en/monitoring-usage.md
- InfluxDB vs logs/traces: https://greptime.com/tech-content/2025-07-01-greptimedb-influxdb-comparison-observability
- Telegraf OpenTelemetry input: https://www.influxdata.com/integrations/opentelemetry-loki
- Böckeler, Harness engineering: https://martinfowler.com/articles/harness-engineering.html
- OpenAI, Harness engineering: https://openai.com/index/harness-engineering/
- StrongDM Software Factory: https://factory.strongdm.ai/
- Anthropic, Reasoning models don't always say what they think: https://www.anthropic.com/research/reasoning-models-dont-say-think
- in-toto: https://github.com/in-toto/in-toto
- Willison, The lethal trifecta: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- SWE Atlas (weak assertions vs mutants): https://arxiv.org/pdf/2605.08366
- GitHub Spec Kit `/clarify`: https://github.com/github/spec-kit
- Nygard, ADRs: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Ratchets: https://docs.rs/crate/ratchets
- DORA metrics: https://dora.dev/guides/dora-metrics/history/
- Claude Code headless / subagents / workflows: https://code.claude.com/docs/en/headless.md · https://code.claude.com/docs/en/sub-agents.md · https://code.claude.com/docs/en/workflows.md

## Changelog

- **2026-12-24 · v0.13:** Handoff trigger in two stages (70% push, 85% force). Dollar cap off while DARDS runs on the subscription.
- **2026-12-24 · v0.12:** Four owner decisions in §11: forced handoff trigger, builder-only handoffs, gate in a container, no native Windows support. §10 updated for the gate. Plans: `plan-implementation.md`, `plan-run-reliability.md`, `plan-context-forecast.md`.
- **2026-12-19 · v0.11:**
  - Authentication recorded: owner's subscription via the Claude Code CLI; "model API" egress clarified as billing-independent; API-key wording removed.
  - Server-side WebSearch noted: tool lists, not egress, keep it out.
  - Q37 resolved (package source with allowlist, wheelhouse first) with a dependency flow; new §3.4 human roles; new Q38.
- **2026-12-19 · v0.10:**
  - Q7b resolved: no web for agents (injection risk); egress = model API only.
  - Container switch corrected (V2): default on, run stops without a runtime, warning at run start when switched off; Docker Desktop warning dropped.
  - O3 moved into milestone 1. New Q37 (dependencies without network) blocks milestone 1.
- **2026-12-19 · v0.9:**
  - Research questions R1–R5 recorded in §1 (Q36).
  - Containers moved into milestone 1 (Q35); Q7b now blocks milestone 1.
  - §17.3: M1, M2, M6 scheduled for R5.
- **2026-12-19 · v0.8:**
  - Goal realigned: learning and research platform first (§1); company use possible later.
  - Q20 corrected: `auto_merge` default off, and the human may switch it on any time; Q20b dropped.
  - Q31 resolved (issue). Q7 and Q19 confirmed on re-check.
  - Statuses and milestone 1 moved to the new `docs/FACTORY_TODO.md`.
  - New open questions Q35 (containers in milestone 1) and Q36 (research questions).

- **2026-12-19 · v0.7:**
  - Q28 corrected: Jira is only a possible source and probably not the only one, so the design supports several sources.
  - Openness to any model or harness made a design principle (§1, principle 12, §17): built on demand, never a blocker.
  - New §17.4 "no new avoidable coupling" rule.
  - Q32 and Q33 deferred; Q34 dropped.
- **2026-12-19 · v0.6:**
  - Interview made independent of intake, with an 8-point guard (§5.7).
  - Q28 and Q29 resolved.
  - New §17 on model interchangeability: coupling points found in the repo, three strategies, 15 todos (M1–M15).
  - New open questions Q32–Q34.
  - Companion file `FACTORY_KNOWLEDGE.md` created.
- **2026-12-19 · v0.5:**
  - New §16 on orchestration: DARDS in full; workflow-vs-agent theory; 12-factor control flow; AI-control monitoring; Mastra, LangGraph, OpenAI, Gas Town.
  - Monitor design with prompt/agent hooks (§16.4).
  - New §5.6: tracker interface, Jira changes, stream control, manual trigger.
  - §5.2 rewritten: the interview skill starts from a prompt.
  - `build.md` removed for the spec-blind reviewers.
  - Container licence note and warning.
  - New open questions Q28–Q31.
- **2026-12-18 · v0.4:** All open questions asked in six rounds against DARDS; answers recorded (§11). Decisions:
  - reviewers split by lens; human approval; transcripts orchestrator-only;
  - hidden random inputs as the holdout; mutation testing risk-dependent;
  - `fx interview`; containers always;
  - tiered researcher with a Git-repo MVP;
  - severity matrix for bugs; guarded + replay delegation;
  - internal use under GPLv3.

  Added §15 (Harbor drawbacks, DARDS vs Mastra), the telemetry storage split (§6.2) and the guard definition table (§9.2). New open questions: Q7b, Q13b, Q20b, Q24–Q27.
- **2026-12-18 · v0.3:** Found the DARDS repo; added §14; Q18 resolved; Q19–Q23 added from conflicts with the repo.
- **2026-12-18 · v0.2:** Spec-blind reviewer; account-vs-action trace graph; provenance, gateway guard, stage replay; 7 test-integrity layers; Harbor facts; researcher channel.
- **2026-12-18 · v0.1:** Created from the chat (2026-11-30 → 2026-12-18); notes checked; templates and bug rule added.
