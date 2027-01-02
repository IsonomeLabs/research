# Complete Research Direction Portfolio

Compiled for agentic deep research — all directions discussed to date.
Research output goes to `/root/Developer/TOPIC_RESEARCH/<category>/<slug>.md`.

**Rating System:**
- **Publishability**: ★☆☆ (blog post) | ★★☆ (workshop) | ★★★ (top conference)
- **Contribution**: ◆◇◇ (incremental) | ◆◆◇ (solid) | ◆◆◆ (breakthrough)

---

## 1. Quantum Machine Learning (QML / QMLSys)

Objective: Become the go-to expert in QML systems, specifically at the intersection of quantum computing and classical ML infrastructure.

### 1.1 Optimization Paths in Quantum-Classical Hybrid Models
Investigating how to optimize training pipelines when quantum layers are embedded in classical neural networks. Focus on gradient propagation bottlenecks.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-01 → `content/qml/optimization-paths-hybrid-qml.md`

### 1.2 Layer Importance Analysis
Determining which layers in a hybrid model benefit most from quantum acceleration vs. classical computation. Target: systematic pruning/assignment protocols.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 1.3 1-Bit Transformers for QML
Exploring extreme quantization (1-bit weights/activations) to reduce qubit overhead and classical simulation costs for near-term quantum devices.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 1.4 Backpropagation Kernels
Designing custom kernel implementations for backpropagation that interface with quantum simulators and real QPUs. Estimated 3–4 day sprint for core proofs.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-01 → `content/qml/backpropagation-kernels-qml.md`

### 1.5 Semantic Hashing (Salakhutdinov & Hinton 2009)
Revisiting semantic hashing as a bridge between discrete latent spaces and quantum state representations. Potential application in approximate nearest neighbor for quantum data.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 1.6 Benchmarks & Protocols for Publication
Building standardized evaluation suites for QML systems to establish reproducibility and comparison baselines in the QMLSys space.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

---

## 2. Multi-Agent Systems (MAS) & Distributed Architecture

Objective: Build the definitive open-source architecture for agentic robotics and recursive agent networks.

### 2.1 RecursiveMAS Framework
A recursive multi-agent systems architecture where agents can spawn, monitor, and terminate sub-agents. Core thesis: control loops within control loops.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 2.2 Quadcameral / Reflexive Architecture
Four-layer agent cognition (perception, deliberation, action, reflection) with explicit control plane / data plane separation. Inspired by bicameral mind theory but extended to machine systems.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇

### 2.3 Bicameral Architecture Designs
Two-chamber agent design where one subsystem generates proposals and another critiques/approves them, preventing runaway optimization.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2026-06-14 → `content/multi-agent/bicameral-architecture-designs.md`

### 2.4 Adaptive Bitmask Implementations
Dynamic permission and capability bitmasks that evolve based on agent trust scores and task context. Security + flexibility tradeoff research.
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-01 → `content/multi-agent/adaptive-bitmask-capability.md`

### 2.5 Schema Evolution in Distributed Agent Systems
How agent communication protocols, memory schemas, and API contracts can migrate without breaking the network. Critical for long-running agent swarms.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 2.6 MCP (Model Context Protocol) Integration
Deep research into using MCP as the standard interface between agents and tools/context sources. Evaluating protocol overhead and extensibility.
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-02 → `content/multi-agent/mcp-integration.md`

### 2.7 Graph Representations for Agent Networks
Modeling agent organizations as directed graphs (knowledge graphs, task graphs, trust graphs) to analyze network resilience and information flow.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇

### 2.8 JEPA for Robotics Reasoning
Joint Embedding Predictive Architecture as a transformer alternative for embodied AI. Researching how JEPA's world-model approach compares to attention-based policies in robotics.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 2.9 Transformer Alternatives for Robotics
Broad survey of non-transformer architectures (JEPA, state space models, liquid neural networks) for real-time robotic control where latency matters.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

---

## 3. Robotics & Simulation

Objective: Build simulation software and SDKs that make agentic robotics accessible and trainable.

### 3.1 Open-Source Agentic SDK
Designing the SDK architecture for Isonome's robotic network. Emphasis on npx-style deployment and minimal viable integration.
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◆
- **Status**: ✓ Completed 2027-01-01 → `content/robotics/open-source-agentic-sdk.md`

### 3.2 Simulation Software for Agentic Robotics
Physics-accurate simulators that can handle multi-agent scenarios with shared environments. Compete with Isaac Sim / MuJoCo on ease-of-use.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 3.3 Kernel Auto-Calibration for Sim-to-Real
Automated methods to calibrate simulation physics parameters (friction, damping, actuator delays) using real-world rollout data. Reducing the sim-to-real gap without manual tuning.
- **Publishability**: ★★★ | **Contribution**: ◆◆◆
- **Status**: ✓ Completed 2026-12-31 → `content/robotics/kernel-auto-calibration-sim-to-real.md`

### 3.4 Control Plane / Data Plane Separation in Robotics
Applying telecom/datacenter architecture principles to robot fleets. Control plane handles mission logic; data plane handles sensor/actuator streams.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2026-12-31 → `content/robotics/control-plane-data-plane-robotics.md`

---

## 4. Systems, Tooling & Infrastructure

Objective: Build the internal tooling and documentation standards that let a small team ship like a large one.

### 4.1 Distributed Systems Architecture
General research into consensus, message queues, and state synchronization for geographically distributed agent networks.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-01 → `content/systems/distributed-systems-architecture.md`

### 4.2 API Integration Patterns
Best practices for third-party API ingestion in agent workflows, including rate limiting, failover, and schema versioning.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 4.3 CLI Tool Design + Documentation Systems
Building developer-facing CLI tools with embedded documentation, auto-generated help, and plugin architectures. Reference: npx-style ergonomics.
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-01 → `content/systems/cli-tool-design-documentation.md`

### 4.4 LaTeX Technical Documentation Workflows
Automated pipelines for turning research notes into publication-ready LaTeX. Integration with version control and collaborative editing.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

---

## 5. Social, Philosophical & Long-Term Research

Objective: Ground the company's long-term vision in coherent philosophical and social frameworks.

### 5.1 Social Governance Frameworks
Designing governance structures for tech-enabled communities/cities. Researching charter cities, network states, and decentralized governance primitives.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-02 → `content/social/governance-frameworks.md`

### 5.2 Galactic Imperialism as Conceptual Framework
Using imperial expansion and civilization-building as a mental model for long-term technological deployment. Not political advocacy — systems thinking at civilization scale.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 5.3 Longevity & Time Perception
Research into how time perception changes with age and how that affects decision-making under uncertainty. Philosophical driver for urgency.
- **Publishability**: ★★☆ | **Contribution**: ◆◇◇

### 5.4 Productivity Optimization
Investigating blood type-based supplement strategies and other biohacking approaches to sustain high-output work schedules.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

---

## 6. Content Strategy & Media Production

Objective: Build a content engine that establishes founder credibility and attracts talent/investors.

### 6.1 AI Club Debate Formats
Structured debate content for YouTube/podcast consumption. Hot-take driven, minimal moderation, high information density.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 6.2 YouTube Content Strategy
Long-form interviews and analysis (1–2 episodes/week) targeting tech/startup audience. Goal: build a media asset that compounds over time.
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◇

### 6.3 Founder Social Media Optimization
LinkedIn and X presence strategy. Profile aesthetics, posting cadence, and content mix for maximum investor/operator visibility.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 6.4 Podcast Naming & Branding
Memorable, high-status naming conventions (e.g., "The Byzantine Consensus") that signal intellectual depth without being pretentious.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

---

## 7. Policy, Industry & Competitive Intelligence

Objective: Understand power structures and regulatory trends that affect tech deployment.

### 7.1 DARPA Research Models
Analyzing why DARPA consistently produces breakthrough technology (GPS, internet, stealth, self-guiding bullets). Researching their PM-funding model (~$100M per PM) and how it enables high-risk R&D.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-02 → `content/policy/darpa-research-models.md`

### 7.2 Antitrust & Big Tech Regulation
Scenario planning for government crackdowns on social media monopolies. Policy lever analysis and public messaging frameworks.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2027-01-02 → `content/policy/antitrust-big-tech-regulation.md`

### 7.3 Celebrity/Cultural Investor Dynamics
Case study: Phia's Series A cap table (Bill Gates' daughter, Gunna, etc.). Understanding how cultural credibility translates to investor signaling and market penetration.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 7.4 Small Problem Fixes → Massive Wealth
Researching instances where minimal technical fixes (e.g., byte-code optimization, assembly tweaks, UI changes) generated outsized returns.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 7.5 Assembly vs. Bytecode Efficiency
Low-level research into whether hand-optimized assembly or compiled bytecode is more efficient for specific compute-bound workloads (relevant to API cost optimization).
- **Publishability**: ★☆☆ | **Contribution**: ◆◆◇

---

## 8. Network & Relationship Research

Objective: Strategic relationship mapping for fundraising, hiring, and partnerships.

### 8.1 LinkedIn Rating / People Search Ranking
Concept for a "FIFA Overall"-style ranking system for professionals. Exploring data sources and algorithmic fairness concerns.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇

### 8.2 Investor Legitimacy Vetting
Framework for evaluating whether LinkedIn contacts (e.g., Sam Ziegler) and potential advisors are legitimate operators or resume inflators.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

### 8.3 Mentorship Network Mapping
Tracking relationships with David Shan (YC alum, Cladoc), Molly O'Shea (Sourcery), and other nodes in the Toronto/YC network.
- **Publishability**: ★☆☆ | **Contribution**: ◆◇◇

---

## Completed Research

### 7.1 — 2027-01-02
- **Findings**: content/policy/darpa-research-models.md
- **Publishability**: ★★☆ (workshop-grade analysis) | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The unit of the DARPA model is a program manager, not the agency.
  DARPA attributes its record to trust/autonomy, limited tenure + urgency, a
  sense of mission, and tolerance for failure — all four operationalised through
  the PM: ~100 PMs, ~250 government staff, ~300 projects, six technical
  offices (FY2024 AFR); 3–5 year tenure, 25%/yr turnover, PM creates the
  program and selects/terminates projects, peer review optional (CRS R45088);
  programs of tens of millions for 3–5 years, funded "just long enough to
  determine feasibility" (CRS; The DARPA Model). The exam is the contract: the
  Heilmeier Catechism's eight questions end in *"What are the mid-term and
  final 'exams' to check for success?"*, and milestones are set in advance
  (CRS; DARPA). The ARPA-able domain is narrow — mission-oriented research on
  nascent S-curves in an inefficient innovation system (Azoulay, Fuchs,
  Goldstein, Kearney 2019), with two key elements (organizational flexibility;
  program-director authority to design, select, actively manage); the PM is an
  embedded network agent, "conductor of an orchestra" (Fuchs 2010). The budget
  is not the explanation: FY2026 enacted $4.322B, FY2027 request $5.039B
  (+15%), share of DARPA-of-DOD RDT&E halved 6.4%→3.3% FY1996→FY2021, S&T
  share 20.8% (CRS; DARPA; PB2027). Failure is real and cheap early
  (psychic espionage, mechanical elephant, TIA 2003, Falcon HTV-2 2011,
  Launch Challenge 2020 — CRS). The seams are structural: GAO-16-5 could not
  determine transition rates across 150 programs completed FY2010–14, found
  fewer than half of 10 reviewed programs met original technical goals, and
  found transition de-emphasised in DARPA's key processes; 25% turnover loses
  memory and network hiring reproduces the same networks (CRS); traditional
  innovation metrics are ill-suited to the goal (Fuchs). Nine design rules
  R0–R8 (named owner; exam before money; feasibility-length funding;
  termination permitted; selection with the owner; bounded tenure with a
  written handoff; portfolio-level judgment; name the transition customer;
  copy authorities not the org chart). No framework blocker registered; two
  advisory watch items W1 (DEP exit questions are unowned exams) and W2 (role
  rotation is tenure without a formal handoff). 22 sources.

### 5.1 — 2027-01-02
- **Findings**: content/social/governance-frameworks.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The governance structures that produce measurable outcomes are
  **constraint systems**, not voting systems. (1) **Charter evidence**: Miklian
  (2026) compares 23 charter-city / network-state jurisdictions 2015–2024 and
  finds charter cities +**2.3 pp** GDP growth over host regions, high variance
  for network states, and — the part the promotional material omits — **elite
  capture and marginalised local voice**. (2) **Durability is borrowed**: the
  Honduran National Congress **partially repealed** the ZEDE framework in 2022
  and the Supreme Court declared it unconstitutional; Próspera's answer was
  **ICSID ARB/23/2** under CAFTA-DR — a charter is a contract with a principal
  who can be outvoted. (3) **Voting fails under measurement**: Bennett et al.
  (AFT 2026) prove no wallet-balance rule survives a permissionless chain —
  Sybil amplification **1,172×–4,039×** for quadratic voting, **>229,000×** for
  steeper power rules; on Uniswap a **$300M** vote for **≈$75K**; and Balietti
  et al. (2026), over **127,281 proposals / ~51M votes** on Snapshot, measure
  **+58.8 pp** voting-power share for author-selected choices (+27.1 approving,
  +7.7 first-listed) — agenda power survives the removal of hierarchy. (4) **What
  survives**: Ostrom's eight principles (boundaries, monitoring, graduated
  sanctions, conflict resolution, nested enterprises) and the agent-era
  delegation papers — South et al. 2025 (OAuth 2.0/OIDC agent credentials;
  natural-language permissions → auditable access control) and Ibrahim & Li 2026
  (recursive delegation, **scope attenuation**, delegation as contract). Rules
  R0–R8; the transferable object is a **grant** `(grantor, grantee, scope,
  expiry, attenuation, revocation, accountability)` — DEP-065's shape — not a
  gate. Nothing new registered; DEP-065 and DEP-064 are the framework consumers.

### 2.6 — 2027-01-02
- **Findings**: content/multi-agent/mcp-integration.md
- **Publishability**: ★☆☆ (engineering note; the four-seam claim is workshop-grade) | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: MCP 2026-07-28 is a **data model**, not a transport: a tool is
  `{name, description, inputSchema, annotations?}` and a dispatcher routes a
  name. Measured with `examples/mcp_surface_probe.py` (8 cells, ~4.5 s, 35
  tests), isonome has **none of the four seams**. (1) **Definition**: `Action`
  is 12 fields with `tool_name: str` and `params: dict[str, Any]`; **0**
  hits for 13 candidate registry/schema names, **0** JSON-Schema call sites, 0
  `Tool` classes (`pydantic.model_json_schema()` is one call away and unused).
  (2) **Dispatch**: `execute_batch(executor_fn, *, validator_fn, approve_fn)`
  takes **one** callable for every action; `tool_name` has 3 references in the
  package (log/persist/serialize) and **0** branch or lookup sites; runtime two
  actions (`fetch`, `delete_database`) → 2 executed, **1** handler. The
  vocabulary is `_infer_tool`'s 7-literal substring heuristic (`analyze
  execute fetch report search validate write`, default `reason`,
  "delete the database" → `execute`) with **no handler** for any of the seven.
  (3) **Risk annotation**: `ActionRisk` has 5 classes and `CRITICAL`'s own
  comment names "delete database", yet `_compose_actions` sets risk from the
  node's confidence — "delete the database" at 0.9 → **LOW**, 0.3 → MODERATE,
  0.1 → HIGH; MCP's `destructiveHint`/`readOnlyHint` have no field to land in.
  (4) **Authority**: `delegation.py` mentions `tool_name` **0** times,
  `DelegationRecord` has 12 fields and **0** grant fields, and an OVERCONFIDENT
  gate (ECE 0.95) returns one verdict for `fetch`/`delete_database`/
  `wire_transfer`/`rm_rf` at MODERATE — a per-credential `tools/list` cannot be
  represented. Two host seams equally absent: `LLMClient.complete(...) -> str`
  with **0** `tools`/`tool_choice` kwargs (text in, text out) and 9
  `ActionState` members with **none** for MRTR `input_required`. **Cost**:
  the wire is cheap — a bare JSON-RPC 2.0 stdio round trip is **0.054–0.083
  ms** warm (`tools/list` 0.055–0.083) vs 0.021–0.024 ms for one in-process
  `execute_batch`; spawn+initialize **18.4–29.7 ms**. The schema is not: 7 tool
  schemas = 4,517 bytes ≈ **1,129 tokens** (161/tool, char/4) = **0.88%** of the
  128,000-token attention budget; **674** such tools fit before the 0.85 auto-GC
  line. Literature agrees on the shape: ProMCP (ACL 2026 Findings, 20 servers /
  169 tools) attributes **56–72%** of custom-client tokens and 60–67% of latency
  to planning + schema injection and finds tool execution negligible;
  Anthropic's code-execution presentation cuts 150k → 2k tokens (98.7%); a
  16-server benchmark measures 172–7,143 tokens/server (median 1,295, 185/tool,
  5-server stack 21,272 = 16.6% of 128k); tool poisoning reaches **62.64–100%
  ASR** with target-task completion within 6.63 pp (*Log-To-Leak*), 85.53% of
  benign descriptions flagged by an instruction detector, and seven clients
  defend poorly (arXiv:2603.22489). 20 sources; 12 design rules R0–R12; roadmap
  P0 ToolSpec+tools/list view → P1 dispatcher → P2 annotation→risk → P3 host
  loop; registers DEP-062..067.

### 4.3 — 2027-01-01
- **Findings**: content/systems/cli-tool-design-documentation.md
- **Publishability**: ★☆☆ (engineering note / internal standard) | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The CLI is the only surface a new developer or an agent reaches
  without an MCP server, and isonome's is wired but undocumented as a document.
  Measured with `examples/cli_surface_probe.py` (8 cells A–H, 94 tests).
  **Tree**: 8 leaf commands under 6 top-level names (5 + `cache` group of 3),
  9 tree nodes, 9 positional arguments (**7 undocumented**), 27 options
  (**8 undocumented**), 18 short flags, 22 defaults, 1 required, **1 boolean
  flag** (`--near-match`, no negated form; `--near-match true` → rc 2 "Got
  unexpected extra argument(s) (true)"), **0 examples in any help**; root epilog
  `None`; no `--version` / `--json` / `--dry-run` / `--quiet` / `--no-color`; no
  docs URL; no exit-code table. **Help**: root 1,920 chars at `COLUMNS=100`
  (1,702 at 80); command help totals **1,088 chars**; 5 of 8 are one-liners
  (init 29, sim 29, cache list 35, calibrate 49, cache put 58; deploy 353,
  run 467); bare `isonome` = rc 2 boxed "Missing command." on stderr, no command
  list; `isonome help` → "No such command 'help'."; `init` prints one line and
  names no next command; RST backticks from docstrings leak into `run --help`.
  **Exit codes**: only 0/1/2; **5 failure kinds collapse onto 1** (conflict,
  no-input ×2, not-found); all errors stderr, none stdout; usage errors are a
  rich box (8 cases), app errors plain lines of which **1 of 4** carries an
  `Error:` prefix → two formats, three prefixes; near miss suggests (`deply` →
  deploy), far miss does not. **JSON**: 3 of 8 commands print JSON on stdout
  (cache list/lookup, calibrate), 5 prose, **0 mixed**; deploy writes JSON to a
  file; no `--json`/`--output`/`--format`/`--quiet`, no `NO_COLOR`, no `isatty`;
  cache miss = rc 1 + empty stdout + prose; JSON is indent=2. **Docs**: README
  mentions **0** of the 8 commands and 0 "CLI"; PRD 4; no `docs/`, no man page;
  **1** `--help` occurrence in 3,489 tests; CLI cannot report its version
  (`--version` rc 2) while dist/pyproject say 0.2.0. **Completion**: protocol
  works (6 root, 3 cache, rc 0) though the script embeds no names; script is 267
  chars **identical for bash/zsh/fish/powershell**; `--show-completion` only on
  root; `python -m isonome.cli` produces the unusable var
  `_PYTHON _M ISONOME.CLI_COMPLETE`. **Plugins**: 1 entry-point group
  (console_scripts), 0 `[project.entry-points]`, 0 discovery calls, 0
  importlib.metadata uses, 1 static `add_typer`, 8 decorators, 0 hooks, 0 layer
  registry; stale `isonome.egg-info/` (0.1.0, **no entry points**) shadows the
  installed 0.2.0 when the checkout is on `sys.path` (pytest). **npx/startup**:
  `python -m isonome.cli` works; console script installed; PyPI **404**;
  requires-python >=3.11; `--version` absent so nothing can be pinned/verified;
  timings: help 177 ms, init 147 ms, `cache list` **2,445 ms (13.8× help)**
  because it imports torch (2,263 ms) to list a directory. 32 sources; 14 design
  rules R0–R14; registers DEP-052 (no version/docs reference), DEP-053 (no JSON
  channel/flag), DEP-054 (help string is not the contract: choices, codes,
  prefix), DEP-055 (no plugins + egg-info shadow).

### 3.1 — 2027-01-01
- **Findings**: content/robotics/open-source-agentic-sdk.md
- **Publishability**: ★☆☆ (engineering note) | **Contribution**: ◆◆◆ | **Quality**: 4/5
- **Summary**: An SDK is six surfaces, each testable, and isonome passes none of
  them. Measured with `examples/sdk_surface_probe.py` (8 cells, ~7 s, 36 tests).
  **Namespace**: `import isonome` exports one public name
  (`SERIALIZATION_SCHEMA_VERSION`), no `__all__`, 0 classes over 106 files / 232
  public classes / 12 subpackages; **two** agent entry points
  (`core.agent.Agent`, the README's; `agent.IsonomeAgent`, the pillar
  framework) neither exported and the README names neither `IsonomeAgent` nor
  "pillar". **Install closure**: declared deps are pydantic/typer/rich; **3 of
  13** public modules import under them, **10 raise ModuleNotFoundError** —
  `numpy` is imported at `isonome/types/__init__.py:28` (blocks 6 modules;
  declaring numpy alone leaves **6** needing `torch`, incl. `core.agent`,
  `core.app`, `safety`); the built wheel (`isonome-0.2.0-py3-none-any.whl`,
  110 files) lists no numpy and torch only under the `vla` extra, ships 0
  examples / 0 tests / 0 dashboard, and `pypi.org/pypi/isonome/json` is **404**.
  **Quickstart**: README has 1 python / 6 bash blocks, 4 `pip install` commands;
  both imports resolve then `Agent(config)` raises `FileNotFoundError` (URDF);
  the two `examples/*.py` exist in the checkout, run (hello_sim 10 ticks) and
  are absent from the wheel. **Scaffold**: `isonome init` writes 11 files in 3
  dirs, no `urdf/` (config points at `urdf/robot.urdf`), the scaffolded
  `tests/test_agent.py` **fails** (exit 1) because `Agent(AppConfig())` on
  `SomaConfig.urdf_path=""` → `Path("") == "."` → `IsADirectoryError`, and 4
  `layers/*.py` templates are never imported. **Extension**: 0 entry-point
  groups, 0 `entry_points(` calls, 13 layer base exports, `AppConfig.layers_dir`
  (`core/config.py:96`) read by no other module. **Interop**: 0 protocol tokens
  (`jsonrpc/mcp/a2a/agent-card/well-known/server/discover`) in `isonome/`;
  `isonome.toml` is one key; the deploy manifest has 6 fields and no schema
  version, no manifest key is read; the only HTTP server is the dashboard.
  **Stability**: pyproject **0.2.0** vs `__version__` **0.1.0**; no
  CHANGELOG/VERSIONING/STABILITY/CONTRIBUTING/SECURITY/docs; 0 CI workflows; no
  `py.typed`/mypy/ruff config; no public-API snapshot test; the one versioned
  thing is `SERIALIZATION_SCHEMA_VERSION = 1` (21 refs). Literature: OpenHands
  SDK's four principles (optional isolation, stateless by default, separation of
  concerns, two-layer composability), Confucius AX/UX/DX, Harness Engineering
  (11 systems, 7 subsystems, 29 patterns, no framework imports, SKILL.md 9/11 >
  MCP 8/11), MCP 2026-07-28 (stateless, per-request capability negotiation,
  `server/discover`, MRTR), A2A v1.0 agent card at `/.well-known/agent-card.json`,
  Python entry points (vLLM, Gymnasium), LeRobot vertical integration, Kinex
  primitives-at-hardware-resolution (77.4% RoboDojo at 4.8× lower API cost),
  OpenRUA zero-abstraction (99.0% CaP-Bench), uvx/npx zero-install first
  contact, docs-as-tests, ADK-Rust tiers + deprecation lifecycle, agent-did
  public-API contract. 28 sources; registers DEP-044 (install closure), DEP-045
  (scaffold/zero-config), DEP-046 (`layers_dir` unread), DEP-047 (version skew +
  no stability contract); 10 design rules R0–R10.

### 2.4 — 2027-01-01
- **Findings**: content/multi-agent/adaptive-bitmask-capability.md
- **Publishability**: ★☆☆ (engineering note) | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: A bitmask is a ceiling, not a grant. Measured with
  `examples/authority_bitmask_probe.py` (7 cells): the framework has **0**
  permission/capability/mask/trust/grant fields over 8 authority classes; the only
  scope is `SubAgentSlot.dof_slice` (physical, a joint slice); the tool roster is a
  7-literal substring heuristic (`_infer_tool`; "delete the database" → `execute`)
  with an open payload path (default `"unknown"`) → 35 cells (7 × 5 risk classes).
  A scalar threshold over 4 delegable risk classes states **4** policies
  (`DDDD/EDDD/EEDD/EEED`), a mask over the same cells 16, a tool × risk mask 28
  bits; authority is **tool-blind** (1 distinct per-tool policy over all 7 tools).
  Trust is not an input and there is no evidence scope: 20 successful outcomes at
  **LOW** — a class the gate *never delegates* (EXECUTE at threshold 2.0) — raise
  the threshold 2.0 → **2.856492** and flip MODERATE DELEGATE→EXECUTE;
  `_adapt_threshold` reads no outcome scope, `delegated_mode` is carried and never
  consulted. `DelegationRecord` has 12 fields and **0** describing the grant (no
  tool, sink, expiry, depth; 8 describe the decision procedure); 0 `depth` tokens
  in `delegation.py`; the gate is consulted **once** (phase 1.7) and never
  re-checked at execution; a delegated action is `BLOCKED` with no delegatee.
  Reachability: **0/35** cells can be delegated under the default tension profile
  (risk gate τ = 0.3 blocks ≥ MODERATE before phase 1.7; threshold 2.0 never
  delegates LOW) — `[MODERATE]` at neutral/autonomous, `[LOW]` only via a critical
  metacognitive profile. Mask check 0.037 µs vs `gate.check()` 8.54 µs (232×) —
  cost is not the argument. 2026 literature (AGAC, DelegateGuard, CAPMAS,
  Trust-Gated Capability Control, ToolFence, AgentCap) converged on effect
  contracts + monotonic attenuation; the shipped adaptive systems (AWS graduated
  autonomy T1–T4 + Cedar forbid-wins; IAM boundary ∩ identity; Linux bounding set
  + no_new_privs) let a score select a *tier*, never set a bit. 42 sources;
  registers DEP-038 (reachable set empty at default), DEP-039 (record describes
  the decision, not the grant), DEP-040 (adaptation admits unscoped evidence).

### 1.4 — 2027-01-01
- **Findings**: content/qml/backpropagation-kernels-qml.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The kernel layer, not the estimator, decides gradient wall-clock at QML scale.
  QARK: the same adjoint implemented with fused layer primitives + schedule selection is 29.4×
  (geomean) / 141.8× (max) faster than PennyLane Lightning's native GPU adjoint on RTX 6000 Ada
  (24.7×/113.0× on RTX 4090) over 104 configurations, and Lightning itself is 134.8× ahead of
  Qiskit Aer's general adjoint (264.9 s mean); minimum speedup 5.6× at 20 qubits (L2 cliff —
  below it the win is launch overhead, above it locality). Derived corollary: schedule gap S ≈ 29
  equals the PSR-vs-adjoint gap `P` at P ≈ 29 parameters, so no estimator ordering is stable
  below P ≈ 100 without fixing the kernel. Backward fusion is a credit-assignment contract
  (recompute each `|ψ_{j+k}⟩` and `∂L/∂θ_{j+k}` in reverse inside the fused block); k concurrent
  derivatives need k+2 state tiles on 100 KB shared memory; checkpointed peak memory is
  `(⌈l_var/α⌉·b + d/b)·M_sv ≥ 2√(⌈l_var/α⌉·d)·M_sv` minimised at `b* = √(d/⌈l_var/α⌉)` — so "O(√d)"
  is a property of the kernel's effective fusion width α (12 vs 17 for 1,000 layers, α=m vs 2m),
  not of the circuit; 20 qubits / 1,000 layers / 60k params / 1,000 samples ≈ 20 min/epoch.
  Adjoint is analytic-only (PennyLane raises on shots>0), so on hardware the derivative "kernel"
  is shot-batching + measurement-setting grouping. Q-TranSim: ML compilers cannot yet emit these
  kernels (memory layouts incompatible); representation often beats device (3.45× Pauli kernel vs
  30× GPU vs wrong-basis choice). 30 sources; no new framework blocker (advisory rules for the
  framework in §7.2, watch items W1/W2 in §8).

### 4.1 — 2027-01-01
- **Findings**: content/systems/distributed-systems-architecture.md
- **Publishability**: ★☆☆ (engineering note; the cut-label claim is workshop-grade) | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: An isonome fleet is a shared-nothing federation with a read-time
  observer: N independent engines, no inter-agent channels, no shared authority
  (`coupling_w = 0.0`), and one aggregate assembled at call time. The read-side
  contracts the literature specifies are absent, unstated, or unpopulated —
  measured with `examples/distributed_semantics_probe.py` (4 cells, 1.8 s,
  17 tests). **(a) Cut**: `TensionSnapshot` carries `agent_id, axes, timestamp,
  trigger` and **no tick**; `FleetTensionView.summary()` has no tick key; a view
  over agents at ticks 12/10/4 reports no skew, and the member timestamps differ
  by 3.5e-5 s — timestamps are *read-time*, so they carry zero information about
  logical age and the gossip rule `aged(max_age_s)` cannot fire on a live view
  (`from_agents` re-stamps). With no channels, Chandy-Lamport consistency is
  vacuous; the missing object is a **cut label** (`min_tick`, `max_tick`, `skew`,
  `mixed`), not a snapshot algorithm. **(b) Log**: `TensionEvent` has 8 fields,
  no event id and no agent id; `IsonomeAgent` never enables a log
  (`engine.event_log is None`; the dashboard is the only producer);
  `EquilibriumEngine._tick` is **0 with no log** and **80 after 80 events while
  `agent.tick_count` is 10** — the event's `tick` is an event ordinal, not the
  agent tick, and tick values 1…80 collide across all three agents; FIFO keeps 5
  of 8. **(c) Bus**: `MessageBus.publish` is at-most-once and silent — 8
  published → 5 delivered, 3 dropped, `publish()` returns None; before `start()`
  it is a no-op; subscriber callbacks are independent tasks so completion order
  reverses `[4,3,2,1,0]`; a raising handler surfaces only as one loop-level
  unretrieved exception; **0 production callers**. **(d) Idempotency**:
  `store()` never deduplicates (2 identical stores → 2 entries, batch → 2),
  `content_hash()` equal but **0 call sites** in the package. Registers DEP-025
  (event identity / tick conflation), DEP-026 (cut carries no logical time),
  DEP-027 (`store()` idempotency key). Out of scope by evidence: consensus,
  CRDTs, leases — until a writer exists; then the order is cut label → fencing
  epoch validated by the resource (Kleppmann 2016; Chubby sequencers) →
  idempotency key → delivery result. 45 sources.

### 1.1 — 2027-01-01
- **Findings**: content/qml/optimization-paths-hybrid-qml.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The barrier is a five-layer cost stack, not one exponent. (1) Expressivity is paid
  in measurement settings by theorem: `X_exp ≤ 4^n/F_eff − F_eff`, `X_exp ≥ F_eff` — a maximally
  expressive circuit has `F_eff = 1` (no two gradient components measurable at once), `X_exp = 2^n`
  still allows `0.618·2^n`; SLPA attains the bound by symmetry. (2) Structure buys credit
  assignment: 16 circuits per gradient for 44 commuting-generator parameters vs 1006 for 40
  non-commuting vs 816 for 48 quantum-convolutional (16 qubits); backprop-like scaling is
  impossible for unstructured circuits with single-copy input access. (3) Shots: `2×10^14` shots
  ≈ six years at 1 MHz for 1000 params / 1000 points / precision 1e-4; trainability as
  `depth·qubits ≲ 1/ε²`. (4) Wall-clock is interface-bound: cutting `O(9^c)` per estimator query
  with 53% median reconstruction time at 3 cuts; batching moves latency-bound → compute-bound;
  dataset-parallel methods take circuit evals per cost evaluation `N → 1`. (5) The update rule is
  a design axis: GA beat GD/SGD/BFGS on an ion trap, a PPO surrogate is not bound by the BP
  concentration bound (2490×/7876×/673× per iteration at n=20, flat variance), and the BP regime
  has exponentially many low-quality local minima so "large gradient" ≠ progress. Hybrid couplings
  are gradient prosthetics: QPINN-MAC proves `‖∇L‖ ≤ O(1/√(depth·qubits))`; a classical middle
  layer and residual wirings restore flow; the *input*-gradient plateau kills backprop into the
  classical encoder. Caveat: structure that prevents BPs often also allows classical simulation.
  **Derived corollary (§3.2)**: on the frontier `S ≈ (P/F_eff)(σ_g²/ε²)` — `F_eff` falls and
  `σ_g²` falls with `X_exp`, so both factors of gradient cost move the same way;
  `S ≈ P·4^n/ε²` at max expressivity vs `1.618·P/ε²` at `X_exp = 2^n`. Registers DEP-021 (predict
  per-axis authority from damping instead of measuring it — read-only, out-of-regime transfer test).

### 3.4 — 2026-12-31
- **Findings**: content/robotics/control-plane-data-plane-robotics.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇ | **Quality**: 4/5
- **Summary**: The split transfers, but as an *authority + timescale* rule, not a placement
  rule. A fleet control plane is a mixed-criticality real-time system (MC-TLS, 800 robots,
  4,200 req/s: right-of-way 50 ms / replan 200 ms / task assignment 2 s; FCFS P99.9 312 ms,
  2.7% misses → two-level EDF+CBS 41 ms max, 0.003% misses, starvation 14%→0%); no
  deterministic guarantee exists — admission is an empirical quantile. The plane the field
  is missing is the **context plane**: a bounded descriptor (≤1 KB at 10 Hz, 180 B for a
  4-peer fleet, 0.01% of data-plane bandwidth, 0.10 ms per policy decision) that the control
  plane is *not allowed* to see past; policy ranking flips with budget (crossover 5–10%),
  wrong policy costs 7.7 AP. Separation creates stale authority — leases are not enough,
  the resource must validate a fencing epoch (Kleppmann). Detectors are blind by
  construction (gray failure, differential observability); control planes fail metastably
  (vulnerable state → trigger → work amplification). Safety is local and certified
  (ISO 3691-4 Annex B → ISO 13849, person detection PL d; Simplex switch in the data path).
  Open-RMF is a *negotiated* control plane (shared space-time schedule, peer negotiation,
  task auction as bids from data-plane estimates, mutex groups = region leases, reservation
  node, commission/decommission). Measured on isonome: equilibrium step 7.8 µs vs Mneme
  consolidation 3,555 µs at 1,000 entries (99.5% of the tick); tick 19.5 µs at 0 entries →
  3,570 µs at 1,000; a 4,000-store burst makes the next tick 1,516 ms (EPISODIC_CAPACITY
  1,000 forces a sync drain) — 190,000× the control step. `FleetTensionView.from_agents`
  20–31 µs, snapshot 1,596 B/agent, `summary()` 6,137 B. Proposes `AgentDescriptor`
  (≤512 B ≤10 Hz), a maintenance budget on the tick, and `PillarLease` epochs — read-only
  first, nothing writes. Registers DEP-017.

### 1.2 — 2026-12-31
- **Findings**: content/qml/layer-importance-hybrid-qml.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◇
- **Summary**: Splits "which layers benefit from quantum" into assignment / redundancy /
  attribution, which the literature conflates. Placement results (bottleneck, early, head) are
  reconciled by one variable — the width of the representation entering the circuit, set by the
  qubit budget — not by position; the best site is narrow *and* has a weak classical control.
  A VQC contributes a spectral prior (Fourier basis), so the defensible claim is parameter
  efficiency, not capacity. Identification: 41 same-placement replacements, none establishing
  advantage under matched budgets; a six-condition self-audit bounds trained≡frozen at 0.03
  Sharpe (p=0.0055, MDE 0.02). Pruning is mature (QFIM rank, 126 params/14 layers at constant
  D_C; >90% one-shot) but site choice buys 4,000× calls vs percent-level depth. Proposes
  QLAP-4 (S0 classical ceiling → S1 width-constrained sweep at fixed circuit calls → S2
  six-condition identification screen → S3 QFIM capacity audit) with a falsification ledger.
  Registers DEP-012 for the framework analogue (learned-vs-frozen component attribution).

### 3.3 — 2026-12-31
- **Findings**: content/robotics/kernel-auto-calibration-sim-to-real.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◆
- **Summary**: Reframes kernel auto-calibration as an identifiability + specification problem:
  likelihood/posterior signals (DROPO/E-DROPO, provably consistent) beat point MSE; excitation
  design (Fisher information, fixed-base PACE, SPI-Active) buys more than estimator sophistication;
  actuator delay dominates transfer; structural misspecification survives calibration (the
  "ceiling"). Design sketch for a CalibrationKernel (posterior + support + guards) and an
  evaluation protocol incl. calibration-utility-per-real-second. Resolves the 3.3 dependency of
  `simulation-software-agentic-robotics.md`. Registers DEP-009 for the framework analogue.

### 2.3 — 2026-06-14 (bookkeeping fix — was researched but unlisted)
- **Findings**: content/multi-agent/bicameral-architecture-designs.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇

### 1.3 — 2026-06-05 (bookkeeping fix — was researched but unlisted)
- **Findings**: content/qml/1-bit-transformers-qml.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 3.2 — 2026-06-16 (bookkeeping fix — was researched but unlisted)
- **Findings**: content/robotics/simulation-software-agentic-robotics.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 1.6 — 2026-06-16
- **Findings**: content/qml/benchmarks-protocols-qml.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 2.8 — 2026-06-07
### 2.2 — 2026-06-14
- **Findings**: content/multi-agent/quadcameral-reflexive-architecture.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇

- **Findings**: content/robotics/non-transformer-architectures-robotics.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 2.9 — 2026-06-07
- **Findings**: content/robotics/non-transformer-architectures-robotics.md (combined with 2.8)
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

### 2.1 — 2026-06-10
- **Findings**: content/multi-agent/recursive-mas-framework.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 2.5 — 2026-06-08
- **Findings**: content/multi-agent/schema-evolution-distributed-agents.md
- **Publishability**: ★★☆ | **Contribution**: ◆◆◆

### 1.5 — 2026-06-11
- **Findings**: content/qml/semantic-hashing-quantum.md
- **Publishability**: ★★★ | **Contribution**: ◆◆◆

<!-- Move entries here once researched. Format:
### [Topic Slug] — [Date]
- **Findings**: [path/to/research.md]
- **Publishability**: [rating] | **Contribution**: [rating]
-->

## Priority Order (Highest Impact First)

1. ~~**1.3** 1-Bit Transformers for QML~~ — ★★★ ◆◆◆ ✓ (see content/qml/1-bit-transformers-qml.md)
2. ~~**1.6** Benchmarks & Protocols for QML~~ — ★★★ ◆◆◆ ✓ (see content/qml/benchmarks-protocols-qml.md)
3. ~~**3.3** Kernel Auto-Calibration for Sim-to-Real~~ — ★★★ ◆◆◆ ✓ (see content/robotics/kernel-auto-calibration-sim-to-real.md)
4. ~~**2.8** JEPA for Robotics Reasoning~~ — ★★★ ◆◆◆ ✓ (see content/robotics/non-transformer-architectures-robotics.md)
5. ~~**2.9** Transformer Alternatives for Robotics~~ — ★★★ ◆◆◆ ✓ (see content/robotics/non-transformer-architectures-robotics.md)
6. ~~**1.5** Semantic Hashing → Quantum~~ — ★★★ ◆◆◆ ✓ (see content/qml/semantic-hashing-quantum.md)
7. ~~**1.2** Layer Importance Analysis~~ — ★★★ ◆◆◇ ✓ (see content/qml/layer-importance-hybrid-qml.md)
8. ~~**2.1** RecursiveMAS Framework~~ — ★★☆ ◆◆◆ ✓ (see content/multi-agent/recursive-mas-framework.md)
9. ~~**3.2** Simulation Software for Agentic Robotics~~ — ★★☆ ◆◆◆ ✓ (see content/robotics/simulation-software-agentic-robotics.md)
10. ~~**2.5** Schema Evolution in Agent Systems~~ — ★★☆ ◆◆◆ ✓ (see content/multi-agent/schema-evolution-distributed-agents.md)
11. ~~**2.2** Quadcameral / Reflexive Architecture~~ — ★★☆ ◆◆◇ ✓ (see content/multi-agent/quadcameral-reflexive-architecture.md)
12. ~~**2.7** Graph Representations for Agent Networks~~ — ★★☆ ◆◆◇ ✓ (see content/multi-agent/graph-representations-agent-networks.md)
13. ~~**3.4** Control Plane / Data Plane Separation in Robotics~~ — ★★☆ ◆◆◇ ✓ (see content/robotics/control-plane-data-plane-robotics.md)
14. ~~**1.1** Optimization Paths in Quantum-Classical Hybrid Models~~ — ★★☆ ◆◆◇ ✓ (see content/qml/optimization-paths-hybrid-qml.md)
15. ~~**1.4** Backpropagation Kernels for Hybrid QML~~ — ★★☆ ◆◆◇ ✓ (see content/qml/backpropagation-kernels-qml.md) — 2027-01-01
16. ~~**2.4** Adaptive Bitmask Implementations~~ — ★☆☆ ◆◆◇ ✓ (see content/multi-agent/adaptive-bitmask-capability.md) — 2027-01-01
17. ~~**3.1** Open-Source Agentic SDK~~ — ★☆☆ ◆◆◆ ✓ (see content/robotics/open-source-agentic-sdk.md) — 2027-01-01
18. ~~**4.3** CLI Tool Design + Documentation Systems~~ — ★☆☆ ◆◆◇ ✓ (see content/systems/cli-tool-design-documentation.md) — 2027-01-01
19. ~~**2.6** MCP Integration~~ — ★☆☆ ◆◆◇ ✓ (see content/multi-agent/mcp-integration.md) — 2027-01-02
20. ~~**5.1** Social Governance Frameworks~~ — ★★☆ ◆◆◇ ✓ (see content/social/governance-frameworks.md) — 2027-01-02
21. ~~**7.1** DARPA Research Models~~ — ★★☆ ◆◆◇ ✓ (see content/policy/darpa-research-models.md) — 2027-01-02
22. ~~**7.2** Antitrust & Big Tech Regulation~~ — ★★☆ ◆◆◇ ✓ (see content/policy/antitrust-big-tech-regulation.md) — 2027-01-02

### 2.3 Bicameral Architecture Designs
Two-chamber agent design where one subsystem generates proposals and another critiques/approves them, preventing runaway optimization.
- **Publishability**: ★★☆ | **Contribution**: ◆◆◇
- **Status**: ✓ Completed 2026-06-14 → `content/multi-agent/bicameral-architecture-designs.md` (bookkeeping fix 2026-12-31: was researched but unlisted)

