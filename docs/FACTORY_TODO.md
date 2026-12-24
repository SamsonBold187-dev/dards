# FACTORY_TODO.md — DARDS todo register

> Living register. Version 0.8 · 2026-12-24 · goal, research questions, milestone 1 and status words **agreed**; other statuses and the order of `next` are proposals.
> Sources: `docs/FACTORY_DESIGN.md` (§ references), the DARDS repo (open PRs, "not built yet" notes), open questions (Qnn).

## Status legend (recommended wording; MoSCoW in brackets)

| Status | Meaning |
|---|---|
| `in review` | Code exists in an open PR |
| `must` | Needed for milestone 1 [Must] |
| `next` | Planned right after milestone 1 (staged) [Should] |
| `want` | Wanted, not scheduled yet [Could] |
| `on demand` | Built only when a use case needs it [Won't now] |
| `on hold` | Waiting for a decision (Qnn) [Won't now] |
| `done` / `dropped` | Finished / removed |

## Project goal (agreed 2026-12-19)
Learning and research platform: the main value is understanding how an agentic factory behaves; output comes second.
- Items that produce comparable evidence (bench, replay, provenance, trace view) rank before throughput items.
- Company-specific items (Jira, InfluxDB/Grafana, several users) stay `on demand`.
- Order within `next` follows the research questions below.

## Research questions (agreed 2026-12-19, Q36)
| ID | Question | Evidence (what gets measured) | Main items |
|---|---|---|---|
| R1 | Which agent setup works best? | First-pass yield, rounds, escaped defects, cost per weighted job, per configuration | O3, E1, E2, E3 |
| R2 | Do guardrails actually hold? | Claim-mismatch rate, hidden-input failures, mutation score, guard denials, escaped defects | I3, S1, T1–T3, O4, S3 |
| R3 | Where are humans really needed? | Decision time, what the human changes at approval, needs-human reasons | P1, P5 |
| R4 | What does it cost? | Tokens and cost per job and per station | P6, M7 |
| R5 | How to build agentic software from interchangeable, configurable parts, tested in the full factory? | Same job run with one part swapped (model, agent, station, harness); results compared | O2, Q24, M1, M2, M6, E2 |

## Milestone 1 (agreed 2026-12-19)
"DARDS runs the owner's own issues end to end with the review and approval rules decided so far":
- open PRs merged;
- human approval;
- spec-blind code and security reviewers;
- transcripts hidden from agents;
- interview-to-issue flow;
- decision-time logging;
- containers for every agent run (Q35): on by default, the factory run stops if no runtime is available, and switching them off in config gives a warning at every run start;
- no web for agents except the researcher (Q7b), with a gate check on agent tool lists (S5);
- package source with allowlist and the dependency flow (Q37, S4);
- O3: configuration hash per run, so milestone-1 runs can later be compared by setup (R1, R5).

## Order of `next` after milestone 1 (proposal)
1. P5 + P6: human interventions and cost per station (R3, R4). Small; collects data from the first runs.
2. O1: `fx drive` as the default for unattended runs (needed by E1).
3. E1: `fx bench run` (R1).
4. O2 + Q24: layout file and job profiles, so the line is configured, not coded (R5).
5. M1 + M2 + M6: runner interface, model tiers, normalized event log (R5).
6. E2: stage replay with one part swapped (R1, R5).
7. O4: account-vs-action view and claim checker (R2).
8. T1 + T2: hidden random inputs, mutation testing (R2).
9. I4: sanitizer.

## Register

### A. Repo housekeeping
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| A1 | PR #1: start DARDS from factory-sandbox (name, NOTICE, credits) | repo | `docs/dards-origin` | `done` (merged 2026-12-20) | — |
| A2 | PR #2: agent provenance (`job spawn/ran/note`, `fx trace`) | repo | `feat/agent-provenance` | `done` (merged 2026-12-20) | C3 |
| A3 | PR #3: intake on Opus instead of Fable | repo | `chore/intake-opus` | `done` (merged 2026-12-20) | — |
| A4 | Open a PR for the design docs | this chat | `docs/factory-design` | `must` | — |
| A5 | Add `docs/FACTORY_*.md` to `protected_paths` | §4.2 | `factory/config.json` | `must` | A4 |

### B. Decided config and prompt changes (small)
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| C1 | `auto_merge: false` as default; the human may switch it on at any time | Q20 | `factory/config.json` | `must` | — |
| C2 | Code/security reviewers spec-blind: no `spec.md`, `issue.md` or `build.md`; script-generated diff summary instead | Q19, §3.1 | `.claude/agents/reviewer-code.md`, `reviewer-security.md`, `factory/bin/job` | `must` | — |
| C3 | Guard: deny Read/Grep/Glob on `transcripts/` for all agents except the orchestrator | Q21 | `factory/bin/guard` | `must` | — |
| C4 | `containers` switch in `factory/config.json` (default on): stop the run if no runtime; warning at every run start when off; licence note in `docs/container.md` | Q26, V2 | `config.json`, `drive`, `fx`, `docs/container.md` | `must` | S1 |

### C. Intake
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| I1 | `/interview` skill + `./fx interview` (prompt → ranked questions → full issue) | §5.2 | `.claude/skills/interview/`, `fx` | `must` | I2, I3 |
| I2 | Issue template | §4.5 | `factory/templates/` | `must` | — |
| I3 | Interviewer–intake guard (G1–G8): interviewer role in guard, readiness recomputed, provenance front matter | §5.7 | `guard`, `job` | `must` | I1 |
| I4 | Deterministic sanitizer before queueing | §5.3 | `factory/bin/` | `next` | — |
| I5 | Several issue sources at once (namespaced refs) | Q28 | `job` tracker interface | `on demand` | second source |
| I6 | `JiraTracker` | §5.6 | `job` | `on demand` | I5 |
| I7 | Stream control / auto-queue (dark factory) | Q29 | `config.json`, `drive` | `on hold` | dark factory decision |

### D. Safety and isolation
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| S1 | Containers for every agent run; egress = Anthropic hosts the CLI needs + package source (no web, Q7b); inference-only `setup-token` credential instead of the mounted sign-in folder (proposed); `factory/config.json` mounted read-only | Q7, Q35, Q7b | `drive`, `docs/container.md` | `must` | — |
| S2 | Researcher, Git-repo MVP (tiered sources) | Q8, Q16, §6.4 | new skill/agent + reports repo | `want` | S1 |
| S3 | Live / post-run monitor (layers A/B) | §16.4 | `drive`, hooks | `on hold` | Q30 |
| S4 | Package source: allowlist file in Git (protected) + wheelhouse mounted read-only; dependency flow (park → host-side check → developer accepts → download with hashes → resume) | Q37 | new `factory/bin/deps`, `drive`, `job` | `must` | Q38 |
| S5 | Gate check: no agent definition lists WebSearch or WebFetch (server-side search bypasses egress) | §6.3 | `gate` / `checks.sh` | `must` | — |
| S6 | Team package server (devpi-constrained or bandersnatch) fed by the same allowlist | Q37 | — | `on demand` | company use |

### E. Test integrity
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| T1 | Hidden random inputs: spec writer adds property tests; gate runs them with a secret seed | Q23 | `spec-writer.md`, `gate` | `next` | — |
| T2 | Mutation testing: gate high risk, feedback otherwise | Q12 | `gate`, `checks.sh` | `next` | — |
| T3 | Test-diff linter extensions (removed asserts, `assert True`, mocks of the unit under test) | §7 L4 | `checks.sh` | `want` | — |
| T4 | Fail-first proof blocks (not warns) for bug fixes | §7 L6 | `job advance build` | `want` | K4 |
| T5 | Evaluator: holdout scenarios on running software | §7 L8 | new role | `want` | — |

### F. Orchestration and provenance
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| O1 | `fx drive` as the default for unattended runs | §16 | docs, `fx` | `next` | — |
| O2 | Gateway guard + configurable line: layout file, agent config hash, `mode` (production/replay) | §9.2, R5 | `job`, new `layout.yaml` | `next` | A2 |
| O3 | Provenance: products + config hash per run | §9.1, R1, R5 | `job` | `must` | A2 |
| O4 | Account-vs-action view: decision records with claims, claim checker, graph view | §6.2 | agents' output files, `job`, dashboard | `next` | A2, O3 |
| O5 | Guarded delegation + free replay from a UI | Q14, §9.2 | `fx`, dashboard | `want` | O2 |

### G. Eval and improvement
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| E1 | `fx bench run` (repo: "not built yet") | Q6, repo | `factory/bin/bench`, `drive` | `next` | O1 |
| E2 | Stage replay beyond model swaps; curated fixture core + recent jobs + bugs | Q15, §9.3 | `bench` | `next` | E1, O2 |
| E3 | Comparison-agent trial in bench | Q17 | `bench` | `want` | E1 |
| E4 | Harbor for end-to-end eval | Q6 | — | `on hold` | E1 results |
| E5 | Sweep scheduling (repo: "not built yet") | Q27 | `fx sweep` | `on hold` | Q27 |

### H. Rules, knowledge, bugs
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| K1 | `docs/adr/`, `factory/rules/`, ADR and rule templates | §4 | repo | `want` | — |
| K2 | Ratchet for dropped habits | §4.1 | `checks.sh` | `want` | K1 |
| K3 | Bootstrap skill, first on a real project of the owner's | Q11, §5.5 | `.claude/skills/bootstrap/` | `want` | K1 |
| K4 | Production-bug rule: S1–S4, ODC type, escaping station; bug template | Q10, §4.6 | `labels.py`, templates | `want` | — |

### I. KPIs and observability
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| P1 | Log owner decision time per human action (needs-human → decision) | Q3 | `job` events, dashboard | `must` | — |
| P2 | Weighted north star | Q2, Q25 | dashboard | `on hold` | Q25 |
| P3 | KPI extensions (DORA, mutation score, claim-mismatch rate) | §8.1 | dashboard | `want` | T2, O4 |
| P4 | Metrics export to InfluxDB/Grafana | Q13b | exporter | `on demand` | company use case |
| P5 | Record each human intervention: approve unchanged / change / reject, answered question, needs-human reason | R3 | `job` events, dashboard | `next` | P1 |
| P6 | Cost and tokens per station, not only per job (today `job` sums all of a job's transcripts) | R4 | `job`, dashboard | `next` | — |

### J. Openness to any model or harness
| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| M1, M2, M6 | Runner interface, model tiers, normalized event log | §17.3, R5 | `drive`, `config.json`, `job` | `next` | — |
| M7 | Usage per runner instead of Claude's transcript format | §17.3, R4 | `job` | `want` | M1, P6 |
| M3–M5, M8–M15 | Neutral agent definitions, tool mapping, guard portability, output contract, model-swap gate, local inference, … | §17.3 | various | `on demand` | a use case or R5 experiment |
| M-rule | "No new avoidable coupling" for new code | §17.4 | all new code | `active rule` | — |
| M-cred | Credential for R5 harness experiments: API key, other provider or local model (the subscription works only with the Claude Code CLI) | §1, R5 | — | `want` | an R5 experiment |

### K. Run reliability and task size (added 2026-12-24)
Plans: [plan-run-reliability.md](plan-run-reliability.md), [plan-context-forecast.md](plan-context-forecast.md). Order of all steps: [plan-implementation.md](plan-implementation.md).

| ID | Todo | Source | Where | Proposed | Depends on |
|---|---|---|---|---|---|
| L1 | Stay on the subscription: no dollar cap, refuse API keys and other paid credentials; prices for the 5.6 models as comparison figure | plan-run-reliability §2 | `config.json`, `drive`, `fx`, `job`, `container.md` | `must` | — |
| L2 | Run records `runs.jsonl` and `./fx metrics` | §6 | `job`, `drive`, `fx` | `must` | O3 |
| L3 | Wall and idle limits; session id before start; exit reasons; recovery | §2, §3 | `drive`, `job` | `must` | L2 |
| L4 | Builder checkpoints, machine handoff, continuation | §4 | `builder.md`, `guard`, `gate`, `drive` | `must` | L3 |
| L5 | `docs/decisions/` from `build.md` at merge | §4.6 | `job` | `next` | Q40 |
| L6 | Handoff trigger: push at 70%, force at 85% of 367K tokens, switch `auto_handoff` | §5 | `drive`, `guard`, `gate`, new `handoff-signal`, `config.json` | `must` (decided) | L3, L4 |
| L7 | Task shaping rules and context forecast (logging only) | plan-context-forecast | prompts, new `forecast` | `next` | L2 |
| L8 | Gate runs in a container | plan-implementation step 6 | `gate`, `Runner` | `must` (decided) | S1 |
| L9 | Drop native Windows support | plan-implementation step 6b | CI, `fx.cmd`, `portable.py`, docs | `next` (decided) | S1, L8 |

## Decisions still open
| Q | Question | Blocks |
|---|---|---|
| Q38 | Does a developer's package acceptance add it to the allowlist directly, or only unblock the job until the factory manager confirms? | S4 |
| Q13b | Telemetry pipeline details | P4 |
| Q24 | Job profiles per job type (now part of R5) | O2 |
| Q25 | Weighting of merged jobs | P2 |
| Q27 | Keep `fx sweep` as a manual tool? | E5 |
| Q30 | Monitor layers A/B | S3 |
| Q40 | One decisions file per merged job? | L5 |

## Interpretations to verify (possible misunderstandings)
| # | Recorded as | Ask |
|---|---|---|
| V1 | Containers for **every** run, incl. interactive `/factory run` | **Confirmed**, in milestone 1 (Q35) |
| V2 | "Note and log warning" = licence note + Docker Desktop warning; driver refuses to start without a runtime | **Corrected:** warning at run start when containers are switched off in config; default on, run stops without a runtime |
| V3 | Sources = own requests + promoted research findings; sweeps not a source | Should `fx sweep` stay as a manual tool? (Q27) |
| V4 | Intended use: internal use in one company | **Refined:** own learning and research first; company use possible later |
| V5 | Human approval for every job until KPIs justify auto-merge | **Corrected:** default off; human may switch on any time |
| V6 | Reviewers split: code/security spec-blind, UX/UI see the spec | **Confirmed** |
| V7 | Interview produces an issue, the spec writer still writes the spec | **Confirmed** (Q31 resolved) |

## Changelog
- **2026-12-24 · v0.8:** L6 in two stages (push 70%, force 85%). Q43 dropped: it contradicted the decision of 2026-12-19 to run on the subscription. L1 changed from repairing the dollar cap to removing it and refusing paid credentials.
- **2026-12-24 · v0.7:** Owner's answers: Q39 yes (only the builder writes handoffs), Q41 yes (gate in a container), Q42 yes (no native Windows support once containers work). L6 is now a decided, forced trigger at 70% of 367K tokens instead of a conditional one. New L9, new Q43.
- **2026-12-24 · v0.6:** A1 to A3 done. New section K (L1 to L8) from the owner's request for time limits, session resume, checkpoints, handoffs, metrics and context forecasting; statuses proposed. New Q39 to Q42. Implementation order moved to `plan-implementation.md`.
- **2026-12-19 · v0.5:** Authentication recorded (subscription via the CLI). Q37 resolved: package source with allowlist; S4 detailed; new S5 (no web tools gate check), S6, M-cred; new Q38.
- **2026-12-19 · v0.4:** Q7b resolved (no web for agents; injection risk). V2 corrected (config switch, warning when off, stop without runtime). O3 moved into milestone 1. New S4 and Q37 (dependencies without network), which now block milestone 1.
- **2026-12-19 · v0.3:** Research questions R1–R5 agreed (Q36), R5 added by the owner. Containers moved into milestone 1 (Q35); Q7b now blocks it. New items P5, P6. M1, M2, M6 moved to `next` for R5. Proposed order of `next`; O3 proposed for milestone 1.
- **2026-12-19 · v0.2:** Goal agreed (learning and research platform), milestone 1 and status words agreed. V1, V6, V7 confirmed; V4 refined; V5 corrected (auto-merge switchable any time). Q20b dropped, Q31 resolved; new Q35, Q36.
- **2026-12-19 · v0.1:** Register created from the design file, the repo (3 open PRs, 2 "not built yet" notes) and the open questions. All statuses proposed.
