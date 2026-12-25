# FACTORY_KNOWLEDGE.md — Theory, options and alternatives for DARDS

> Living reference. Version 0.5 · last updated 2026-12-19 · see Changelog at the end.
> Decisions live in `docs/FACTORY_DESIGN.md`; this file explains the *why* and the *alternatives*. References like "Design §7" point there.
> Confidence: **high** = established/primary source; **medium** = practitioner source or own synthesis; **low** = single report or unverified.

---

## 1. Theory

### 1.1 Flow, quality and operations

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| Theory of Constraints / drum-buffer-rope | A system's throughput equals its bottleneck's. The bottleneck (drum) sets the pace, and the release of work (rope) is tied to it | Human review is the drum; intake is the rope (Design §2.1, §5.4) | high | Goldratt, *The Goal* |
| Lean overproduction | Producing more than the next step can absorb is the worst waste | Anti-slop: work-in-progress cap, humans prioritize (Design §5.4) | high | Toyota Production System |
| Goodhart's law | A measure that becomes a target stops being a good measure | Pair every throughput KPI with a quality counter-metric (Design §8.1) | high | Goodhart (1975) |
| Statistical process control | Control charts separate normal noise from real (special-cause) variation | KPIs as trend charts, not targets | high | Shewhart / Deming |
| DORA metrics | Throughput: lead time, deploy frequency, recovery time. Instability: change fail rate, deployment rework rate (added 2024) | Base KPI layer (Design §8.1) | high | [DORA history](https://dora.dev/guides/dora-metrics/history/) |
| AI and delivery stability | DORA 2024: more AI adoption went with lower throughput and stability; 2025: throughput recovered, instability remained | Why instability metrics matter in a factory | medium | [TechTarget on DORA](https://www.techtarget.com/searchsoftwarequality/news/366631712/Google-DORA-Software-delivery-caught-up-to-AI-coding-tools) |
| Postmortem triggers | Postmortem on user-visible downtime, data loss, on-call intervention, long resolution time, monitoring failure | Bug matrix overrides (Design §4.6) | high | [Google SRE book](https://sre.google/sre-book/postmortem-culture/) |
| Orthogonal Defect Classification | Per bug: defect type (what the fix changed) and trigger (what surfaced it); their distribution measures the process | Bug classification fields (Design §4.6) | high | [ODC](https://en.wikipedia.org/wiki/Orthogonal_defect_classification) |
| IEEE 1044 | Formal standard classification for software anomalies | Heavier alternative to ODC | high | IEEE 1044 |

### 1.2 Harness and agent design

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| Harness engineering: guides and sensors | Every control is a guide (before the agent acts) or a sensor (after), and runs computationally or inferentially. Prefer computational | Principle 2; "a rule without a sensor is a wish" | high | [Böckeler](https://martinfowler.com/articles/harness-engineering.html) |
| OpenAI harness engineering | Human attention is the scarce resource; a short AGENTS.md as a map; continuous "garbage collection" agents | North star; `fx sweep` | high | [OpenAI](https://openai.com/index/harness-engineering/) |
| Workflows vs agents | Workflows: LLMs and tools on predefined code paths. Agents: LLMs direct themselves. Patterns: chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer | DARDS = workflow with agents inside steps (Design §16.3) | high | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) |
| 12-factor agents | Own your control flow: code keeps the state machine, the LLM decides specific transitions; launch/pause/resume | `job` owns state; `fx drive` (Design §16) | medium | [12-factor agents](https://github.com/humanlayer/12-factor-agents) |
| Long-running harnesses | An initializer session sets up the environment and progress log; a separate evaluator, because agents overrate their own work | Initializer/bootstrap; evaluator role | high | [Anthropic harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |
| Role inflation | SDLC personas optimize for explainability, not effectiveness. A role needs its own decision rights, context or independence | Principle 8 | medium | Practitioner critique (paddo.dev) |
| Context isolation (subagents) | A subagent starts fresh; only its final result returns | Read-only analysis inside a run; split rules (Design §2.9) | high | [Claude Code subagents](https://code.claude.com/docs/en/sub-agents.md) |
| AGENTS.md / Agent Skills / MCP | Cross-tool standards: AGENTS.md instructions; SKILL.md skills (open standard since Dec 2025, 30+ tools); MCP for tools. Plugins and hooks are not portable | Portability plan (Design §17) | medium | [agentskills.io](https://agentskills.io/) |

### 1.3 Verification and test integrity

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| Scenarios as holdout sets | Tests stored outside the codebase so agents can't game them; "satisfaction" = share of trajectories that satisfy the user; digital twins of external services | Holdout thinking; evaluator | high | [StrongDM factory](https://factory.strongdm.ai/) |
| Weak assertions / "test theater" | Agent tests often pass on broken mutants; LLM assertions often encode actual rather than expected behavior | Mutation testing, hidden random inputs (Design §7) | high | [SWE Atlas](https://arxiv.org/pdf/2605.08366) · [agent test patches](https://arxiv.org/html/2606.18168v1) |
| Mutation testing | Plant small faults; tests that still pass are weak. Measures test strength, not spec conformance | High-risk gate, feedback otherwise | high | mutmut / Cosmic Ray docs |
| Property-based testing | State properties; a generator tries many inputs. A secret seed at the gate gives "visible tests, hidden data" | Holdout that keeps test-driven building possible | high | Hypothesis docs |
| Fail-first proof | A regression test must fail on the old code | Bug rule (Design §4.6, §7) | high | Standard TDD practice |
| Ratchets | Existing violations tolerated, new ones blocked; the budget only goes down | Dropping habits (Design §4.1) | high | [Ratchets](https://docs.rs/crate/ratchets) |

### 1.4 Security, trust and monitoring

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| Lethal trifecta | Private data + untrusted content + external communication in one agent = exfiltration risk | Researcher isolation; no tracker credentials in agents | high | [Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) |
| Agents Rule of Two | At most two of: untrusted input, sensitive access, state change / external communication | Secondary check | medium | Meta (wording not re-checked) |
| CoT faithfulness | Reasoning models often don't mention hints they used; chain-of-thought monitoring alone is unreliable | Account-vs-action view (Design §6.2) | high | [Anthropic](https://arxiv.org/html/2505.05410v1) |
| AI control: trusted monitoring | A weaker trusted model scores suspicion; the top cases are audited. A model monitoring itself can collude | Monitor design (Design §16.4) | high | [AI Control](https://arxiv.org/abs/2312.06942) |
| Asymmetric authority | Inferential checks may block, never clear a block; when unsure, block | Principle 4 | medium | Synthesis |
| Supply-chain provenance (in-toto) | A layout defines steps and who may perform them; signed link records chain inputs to outputs | Gateway guard (Design §9) | high | [in-toto](https://github.com/in-toto/in-toto) |
| Sandbox ≠ security boundary | Claude Code's Bash sandbox catches mistakes; containers/VMs limit what the agent can reach | Containers always (Design §6.3) | high | [Claude Code sandboxing](https://code.claude.com/docs/en/sandboxing.md) |
| Separation of duties | Whoever wrote a ticket doesn't accept it | Interviewer vs intake (Design §5.7) | high | Four-eyes principle |
| Subscription vs API credentials | Subscription sign-in is for Claude Code and Anthropic's own apps; the Agent SDK and other harnesses need API keys | DARDS stays on the CLI while on the subscription (Design §1) | high | [Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) |
| Server-side tools bypass egress filters | Web search runs on the provider's side, so only the tool allowlist stops it | No WebSearch/WebFetch in agent tool lists (Design §6.3) | high | Anthropic API docs (web search is a server tool) |
| Wheels vs source builds | Installing a wheel runs no package code; building from source runs the package's build scripts | Wheels-only package source (Design §6.3) | high | [pip install](https://pip.pypa.io/en/stable/cli/pip_install/) |

### 1.5 Decisions and requirements

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| ADRs | Record architecturally significant decisions (structure, non-functional, dependencies, interfaces, construction); mark superseded ones | Three tiers (Design §4.1) | high | [Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) |
| ADR dilution | Putting every decision into ADRs turns them into "Any Decision Records" | Conventions go to linters / AGENTS.md | medium | [InfoQ](https://www.infoq.com/articles/architectural-decision-record-purpose) |
| Spec-driven clarification | At most 5 targeted questions, ranked by Impact × Uncertainty, answers written back into the spec | Interview (Design §5.2) | high | [GitHub Spec Kit](https://github.com/github/spec-kit) |

### 1.6 Observability

| Concept | Key idea | Applied in DARDS | Conf. | Source |
|---|---|---|---|---|
| OTel GenAI conventions | Standard spans/attributes for agents (`invoke_agent`, `execute_tool`, `gen_ai.agent.name`); status: development | Normalized event log (Design §17 M6) | medium | [OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) |
| Metrics vs logs vs traces | InfluxDB is for metrics (no full-text index, no trace model); logs → Loki, traces → Tempo | Telemetry split (Design §6.2) | medium | [Greptime comparison](https://greptime.com/tech-content/2025-07-01-greptimedb-influxdb-comparison-observability) |

---

## 2. Configuration and production-line options

Each table lists the options, trade-offs and the current choice.

### 2.1 Driver
| Option | Pros | Cons | Choice |
|---|---|---|---|
| `/factory run` (LLM session + playbook) | Interactive, flexible, answers questions about jobs | Orchestrator rules are instructions only; guard off in untrusted folders | Interactive work |
| `./fx drive` (Python) | Deterministic; guard passed explicitly; preflight check | Less flexible; no conversation | **Unattended / dark factory** (Design §16) |

### 2.2 Approval
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Human always | Safest; builds trust data | Human becomes the bottleneck | **Default** (Q20) |
| Agent approver, auto-merge low/medium | Throughput | Rubber-stamp risk | Human may switch on any time; KPIs inform, don't gate |
| Human for medium + high | Middle ground | Needs a reliable risk rating | Option |

### 2.3 Reviewer inputs
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Spec-blind (diff + CI + diff summary) | Spec-borne injection can't reach the reviewer | Can't judge conformance (tests do that) | **Code, security** |
| Spec-aware | Judges the intended flow | Injection path | **UX, UI** |
| + `build.md` | Builder's explanation | Carries spec content; untrusted | Approver and UX/UI only |

### 2.4 Holdout methods
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Hidden twin tests | Concrete hidden cases | Extra writing; can still leak patterns | — |
| Hidden random inputs (property tests, secret seed) | Keeps test-driven building; catches value tailoring | Needs property thinking per criterion | **Chosen** (Q23) |
| Both | Strongest | Most effort | Option |
| Hide all acceptance tests | Pure holdout | Breaks test-driven building | Rejected |

### 2.5 Mutation testing
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Gate everywhere | Strongest | Slow, costly | — |
| **Gate high risk, feedback otherwise** | Balanced | Threshold tuning | **Chosen** (Q12) |
| Not now | Cheap | Weak tests slip through | — |

### 2.6 Interview and intake
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Terminal `fx answer` | Simple | One question at a time; terminal only | Kept |
| Live `/interview` session | Ranked questions, repo-aware, full issue | Needs a human present | **Chosen** (Design §5.2) |
| Interview inside the intake agent | One step fewer | Mixes author and gatekeeper; no four-eyes | **Rejected** (Design §5.7) |
| Output = issue | Spec writer stays independent | Two steps | **Chosen** (Q31) |
| Output = `spec.md` | Faster | Skips intake risk rating and independent test author | — |

### 2.7 Intake sources and stream control
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Files tracker | Local, simple | Single user | **Now** |
| Jira tracker | Company source of truth | Rich-text conversion, credentials, label trust | **Possible future source, not certain** (Q28) |
| Several trackers at once | Interview issues and Jira side by side | Namespacing, complexity | **Design for it; build when a second source arrives** (Q28) |
| Manual queueing | Human controls load | Human effort | **Now** |
| Auto-queue with caps (dark factory) | Throughput without humans | Trust, risk caps needed | Later, if ever (Q29) |

### 2.8 Isolation and runtime
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Containers always | Credentials and home folder out of reach | Setup, slower, licence check | **Chosen** (Q7) |
| Bash sandbox only | Cheap | Not a security boundary | Second line |
| Docker Desktop | Easy on Windows | Paid in companies with 250+ employees or $10M+ revenue | Allowed; licence note in docs |
| Docker Engine in WSL2 / Podman | Free | More setup | Recommended |
| Containers switchable off in config | Runs where no runtime exists | Weaker isolation | Allowed; warning at every run start (V2) |
| Builder with web access | Can read docs, install packages | Opens a prompt-injection channel | **Rejected** (Q7b) |
| No web; egress = model API only | Closes the injection channel | No package installs inside agent runs | **Chosen** (Q7b) |
| Dependencies: pre-installed only, new ones → human | Simplest; nothing installs unseen | Jobs block on every new package | Option (Q37) |
| Dependencies: builder proposes, human approves, driver rebuilds image | Supply-chain check at one point; jobs continue after approval | Rebuild time; one more human step | Option (Q37) |
| Dependencies: local mirror with package allowlist (devpi, Verdaccio) | No human step for allowlisted packages | Extra service to run and curate | **Chosen direction** (Q37); team scale |
| Package source as wheelhouse (folder, no server) | No package network in the container; simplest | One machine; a host script to maintain | **Proposed first step** (Q37) |
| URL allowlist only, no mirror | Simple list | Container needs egress to the file host serving every package; misses transitive dependencies and hashes | Rejected |

### 2.9 Monitoring
| Option | Pros | Cons | Choice |
|---|---|---|---|
| A: live prompt hook per risky tool call | Stops bad calls before they happen | Cost and latency per call; Claude-specific today | Q30 |
| B: post-run directive check | One check per run; sees the whole transcript | After the fact; needs transcript access | Q30 |
| C: batch retro | Exists; finds patterns | Slow feedback | Exists |

### 2.10 Telemetry
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Own trace view on job files | Account vs action; full control | Build effort | **Chosen** (Q13) |
| InfluxDB + Grafana | Company stack; metrics | Not for text | Metrics |
| Loki / Tempo | Logs and traces in Grafana | More infrastructure | Option |
| Langfuse / Mastra Studio | Ready-made LLM tracing | Another tool; data leaves the job folder | Option |

### 2.11 Research channel
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Git repo MVP | Simple; mobile via Git app | Weak schema and sanitizing | **First** (Q16) |
| Insert-only API + DB + mobile page | Strong isolation, schema | Build and run effort | Later |

### 2.12 Eval and replay
| Option | Pros | Cons | Choice |
|---|---|---|---|
| `fx bench` (in-repo) | Knows DARDS's job folders | `bench run` not built; model swaps only | **First** |
| Harbor | Standard task format, cloud sandboxes, RL rollouts | Single-agent model, adapter needed (§3.1) | Option, later (Q6) |
| Fixtures: curated core + recent jobs (+ bugs) | Comparable and fresh | Curation effort | **Chosen** (Q15) |

### 2.13 KPI unit
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Merged job | Simple | Tiny jobs inflate it | — |
| **Weighted merged job** | Fairer | Weighting formula open (Q25) | **Chosen** (Q2) |
| Shipped outcome | Closest to value | Needs a deployment signal | Later |

### 2.14 Model strategy (Design §17)
| Option | Pros | Cons | Choice |
|---|---|---|---|
| S1: Claude Code with another backend | Minimal change | Unsupported by Anthropic for non-Claude models; API subset; weak with small models | Measure first |
| S2: harness-neutral runner | Vendor-neutral | Most work | Where S1 falls short |
| S3: staged hybrid | Evidence before effort | Two setups for a while | Recommended when needed (Q32) |
| **Stay open, build on demand** | No up-front cost; never blocks a use case | Adapter work arrives later, per use case | **Decided** (Design §1, §17.4) |

### 2.15 Authentication (Design §1)
| Option | Pros | Cons | Choice |
|---|---|---|---|
| Subscription via the Claude Code CLI | No per-token bill; how DARDS works today | CLI only (no Agent SDK, no other harness); plan usage limits; personal credential | **Chosen** |
| API key (Claude Console) | Works with the Agent SDK and other harnesses; spend limit per key | Pay per token | Later, if R5 or company use needs it |
| Other provider or local model | Harness freedom (R5) | Setup; quality varies | On demand (Design §17) |

---

## 3. Open-source add-ons and replacements

Licences are listed only where verified; otherwise "check".

### 3.1 Factory frameworks and evaluation
| Component | What | Role for DARDS | Licence | Pros | Cons |
|---|---|---|---|---|---|
| **DARDS base** (factory-sandbox ← ZazenCodes Software Factory v2) | Claude-Code-native factory: Python/bash, deterministic `job` script | Current basis | GPLv3 | Fits decisions; small, auditable | Demo-grade; single maintainer |
| **Mastra Factory** | TypeScript agent platform with gates (intake → completion), `/goal` subagents, durable agents | Alternative basis | Open source; licence not named on the product page | Multi-user, Studio UI, Slack, funded vendor | Mastra platform for auth, DB and sandboxes from the start; GitHub required; own agent runtime |
| **Gas Town** | Agent orchestration on a Beads ledger: Mayor, Polecats, Witness, Refinery | Idea source (watcher, merge queue) | check | Proven roles | Different stack |
| **Harbor** | Evaluation framework for agents in containers (Terminal-Bench 2.0 harness) | Factory eval, later | Apache-2.0 | Standard tasks; parallel cloud runs; RL rollouts | Single-agent task model; must ship DARDS's agents/hooks into containers; cloud runs move code off the machine; fast-changing |
| **GitHub Spec Kit** | Spec-driven workflow incl. `/clarify` | Interview pattern | check | Proven question pattern | Own workflow around it |

**Harbor drawbacks besides Linux** (Design §15.1):
1. single-agent model → a custom adapter must run `fx drive`;
2. agent setup must be shipped into each container;
3. reward mapping;
4. data and keys leave the machine with cloud sandboxes;
5. Docker licensing;
6. churn;
7. duplicates `fx bench`;
8. token cost.

**Why DARDS over Mastra** (Design §15.2): DARDS fits "no custom harness / use Claude Code", Python, local-first, deterministic state, internal use. Mastra is stronger for multi-user hosting. Revisit if the company needs that.

### 3.2 Test integrity
| Component | Role | Licence | Pros | Cons |
|---|---|---|---|---|
| mutmut | Mutation testing for Python | check | Simple CLI; target changed files | Slow on large suites |
| Cosmic Ray | Mutation testing for Python | check | Distributed runs | More setup |
| Hypothesis | Property-based testing | check | Mature; seeds supported | Needs property design |
| Ratchets (Rust crate) / similar baselines | Progressive lint budgets | check | Monotonic debt reduction | One more tool |

### 3.3 Provenance and supply chain
| Component | Role | Licence | Pros | Cons |
|---|---|---|---|---|
| in-toto | Layouts + signed link metadata | check | Standard model for the gateway guard | Built for build pipelines; adapt to agents |
| pip wheelhouse (`pip download` + `--no-index --find-links`) | Folder of approved wheels | MIT (pip) | No server; no container network | One machine; host script to maintain |
| bandersnatch | Filtered PyPI mirror (allowlist plugins, requirements files) | AFL-3.0 | Static files behind any web server | Allowlist must cover transitive dependencies (check) |
| devpi-server + devpi-constrained | Caching index; a constrained index passes only listed releases (`constraints=*` blocks the rest) | devpi-constrained MIT; devpi-server check | Team server with users and ACLs | A service to run |
| pip-audit | Checks dependencies against known vulnerabilities | check | Deterministic input to the developer's decision | Known vulnerabilities only |
| Verdaccio | npm registry proxy, same pattern for JavaScript | check | — | Only if a project uses npm |

### 3.4 Observability
| Component | Role | Pros | Cons |
|---|---|---|---|
| OpenTelemetry + Telegraf → InfluxDB → Grafana | Metrics (cost, tokens, rounds, KPIs) | Company stack | Text unsuitable |
| Grafana Loki / Tempo | Logs / traces | Searchable text and spans in Grafana | Extra services |
| Langfuse | LLM tracing UI | Ready-made | Data leaves the job folder |
| Mastra Studio | Traces for Mastra apps | Integrated | Tied to Mastra |

### 3.5 Isolation
| Component | Role | Pros | Cons |
|---|---|---|---|
| Docker Engine (WSL2) | Container runtime | Free | Setup on Windows |
| Podman | Daemonless runtime | Free; rootless | Compatibility quirks |
| Docker Desktop | Runtime + UI | Easiest | Paid in larger companies |
| Claude Code Bash sandbox | OS-level sandbox for shell commands | Cheap | Not a security boundary; WSL2 on Windows |

### 3.6 Harnesses and local inference (model interchangeability)
| Component | Role | Pros | Cons | Conf. |
|---|---|---|---|---|
| **Claude Code + `ANTHROPIC_BASE_URL`** | Keep the harness, swap the backend; tiers via `ANTHROPIC_DEFAULT_*_MODEL` | DARDS unchanged | Anthropic doesn't support non-Claude models through gateways; API subset on local servers | high |
| **Ollama** (≥ 0.14) | Local/cloud models behind Anthropic- and OpenAI-compatible APIs | One server for Claude Code, Codex and OpenCode | Subset of the Anthropic API (no hosted web search); small models struggle with Claude Code's tool use | high |
| LM Studio / llama.cpp / vLLM | Local inference servers | Choice of runtimes; vLLM for throughput | Per-server compatibility differs | medium |
| LiteLLM | Gateway translating between API formats | Routes Claude Code to many providers | Extra service; unsupported by Anthropic for non-Claude models | medium |
| **OpenCode** | Open-source harness, 75+ providers incl. Ollama/LM Studio; Markdown agents with permissions; plugins intercept tool execution | Model-agnostic; close to DARDS's agent format | Plugins run with full user rights; fast-moving docs | medium |
| **Codex CLI** | OpenAI's harness; `codex exec --oss` with Ollama/LM Studio; JSONL output; own sandbox | Strong non-interactive mode; gpt-oss is Apache-2.0 | Different agent/skill config | medium |
| Goose, Cline, Aider | Other open harnesses | More choice | Not evaluated here | low |
| AGENTS.md, Agent Skills (SKILL.md), MCP | Portable standards | Write once, use in many harnesses | Hooks and plugins stay tool-specific | medium |

### 3.7 Orchestration frameworks (reference)
| Component | Model | Fit for DARDS |
|---|---|---|
| Mastra workflows | Deterministic steps; suspend/resume with snapshots | Same idea as `fx drive` + `job` |
| Mastra supervisor agents (networks deprecated) | LLM routes to subagents | Like `/factory run` |
| LangGraph | State graph; supervisor or swarm | Reference only |
| OpenAI Agents SDK | Handoffs vs agents as tools | Reference only |

---

## Changelog
- **2026-12-19 · v0.5:** Authentication options (2.15); package-source options; supply-chain components (3.3); three theory rows (credentials, server-side tools, wheels).
- **2026-12-19 · v0.4:** Container options updated (switch with warning; no web for agents); dependency options for Q37.
- **2026-12-19 · v0.3:** Approval: `auto_merge` default off, switchable by the human any time. Interview output = issue chosen.
- **2026-12-19 · v0.2:** Tracker options corrected (Jira possible, several sources designed for); model strategy: stay open, build on demand.
- **2026-12-19 · v0.1:** Created from the chat of 2026-11-30 → 2026-12-19: theory (6 areas), 14 option tables, open-source components incl. model interchangeability.
