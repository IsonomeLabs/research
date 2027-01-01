# Open-Source Agentic SDK: the surface is the product, and isonome's surface does not import

**Status**: researched 2027-01-01 (cron role C, topic 3.1)
**Category**: robotics / agentic SDK / developer surface
**Quality**: 4/5
**Publishability**: ★☆☆ (engineering note) — the generalisable claim (§3.1, "an
SDK has six measurable surfaces and a package can pass 3,259 tests while
failing all six") is workshop-grade; the rest is a measurement of one package
**Contribution**: ◆◆◆ (eight measured cells; two install-closure defects; one
unbound extension point; a surface checklist + ten design rules)
**Framework blockers registered**: DEP-044 (the declared install cannot import
the agent), DEP-045 (`isonome init` scaffolds a project whose own test fails
and a zero-config Agent raises `IsADirectoryError`), DEP-046 (`layers_dir` is
declared and never read; the scaffolded layer templates are never imported),
DEP-047 (two version literals — pyproject 0.2.0 vs `__version__` 0.1.0 — and no
stability document, change log or CI)
**Probe**: `examples/sdk_surface_probe.py` (8 cells, ~7 s, read-only);
`tests/test_sdk_surface_probe.py` (36 tests)

---

## 1. Summary

The topic asks how to design an **open-source agentic SDK**: the developer-facing
package for an agentic robotics system, with *npx-style deployment and minimal
viable integration*. The question that turned out to be measurable is narrower
and more useful: **what is the surface a stranger meets, and does it work?**

An SDK is not the code it contains. It is six surfaces, each independently
testable: (1) the **namespace** (what `import` gives you), (2) the **install
closure** (what the declared dependencies actually install), (3) the
**quickstart** (what the README's commands do when run), (4) the **scaffold**
(what `init` writes and whether it runs), (5) the **extension surface** (how a
third party adds a component), and (6) the **stability contract** (what you
promise not to break, and how you say so). Measured on isonome 0.2.0
(`examples/sdk_surface_probe.py`, 8 cells):

| Surface | Question | What the field does | What isonome has (measured) |
|---|---|---|---|
| **Namespace** | What does `import isonome` give you? | A curated facade, few lines in the default case (OpenHands SDK: "a simple interface … a few lines of code in the default case"); DX is a first-class axis (Confucius: AX/UX/DX) | **One constant**: `top_level_public_names == ["SERIALIZATION_SCHEMA_VERSION"]`, no `__all__`, **0 classes** exported, over **106 modules / 232 public classes / 26 functions** (86.8% documented). **Two** agent entry points, neither exported and neither named in the README (`isonome.core.agent.Agent` is; `isonome.agent.IsonomeAgent`, the pillar framework, is not) |
| **Install closure** | Do the declared dependencies import the package? | Every top-level module the README names must import under the declared set; the closure is a contract | Declared deps: `pydantic`, `typer`, `rich` (3). **3 of 13** public modules import with them; **10 raise `ModuleNotFoundError`**. `numpy` is imported at `isonome/types/__init__.py:28` (so every pillar needs it); `torch` is needed at import by 6 modules (incl. `core.agent`, `core.app`, `safety`) and is declared only under the `[vla]` extra. The built wheel's `Requires-Dist` lists neither |
| **Quickstart** | Do the README's commands work? | Quickstarts tested in a clean env, in page order, in CI; "untested examples are reference-grade claims with tutorial-grade trust" | `pip install isonome` → **HTTP 404** (not published). The two README imports resolve; `Agent(config)` → **`FileNotFoundError`** (URDF). The two `python examples/…` commands exist in the checkout (2/2) and **ship 0 files in the wheel** (110 files: 0 examples, 0 tests, 0 dashboard) |
| **Scaffold** | Does `isonome init` produce a working project? | A scaffold is the highest-intent moment of a developer's life; Day-0 must run | **11 files**, no `urdf/` directory, yet `config.yaml` points at `urdf/robot.urdf` (target exists: **False**). The scaffolded `tests/test_agent.py` **fails** (`1 failed in 1.15s`) because it calls `Agent(AppConfig())` and `SomaConfig.urdf_path = ""` → `Path("") == "."` → `IsADirectoryError: Is a directory: '.'`. 4 layer templates are written and nothing imports them |
| **Extension** | How does a third party add a component? | Python's discovery mechanism is **entry-point metadata** (vLLM `vllm.general_plugins`, Gymnasium `gymnasium.envs`); plugins are discovered before they are imported; "everything is a plugin" (DeepSeek Harness / Cordis) | **0** declared entry-point groups, **0** `entry_points(` calls in the package. 13 layer base exports. `AppConfig.layers_dir = "layers"` is declared in `core/config.py:96` and **read by nothing else** — the 4 scaffolded layer templates are never imported |
| **Interop** | Does it speak to the rest of the 2026 agent ecosystem? | MCP 2026-07-28 is *stateless* with per-request capability negotiation and a mandatory `server/discover`; A2A v1.0 is a signed JSON **Agent Card** at `/.well-known/agent-card.json`; OpenRoIS ships an MCP server beside its SDKs | **0** protocol tokens (`jsonrpc`, `mcp`, `a2a`, `agent-card`, `well-known`, `server/discover`) anywhere in `isonome/`. `isonome.toml` is one key (`agent_name`). `deploy` writes a 6-field manifest with no schema version and validates nothing but `manifest.json`'s presence. The only HTTP server is the developer dashboard |
| **Stability** | What do you promise not to break? | Tiers + deprecation lifecycle (ADK-Rust: Stable/Beta/Experimental, N+2 minor grace); a declared **public API contract** = entry-point exports / `__all__`, snapshot-tested, with CI forbidding internal imports (agent-did); semver is "a contract with dependency resolvers" (Fern) | **Pre-1.0** (`0.2.0`) with **no** CHANGELOG, VERSIONING, STABILITY, DEPRECATION-POLICY, CONTRIBUTING or SECURITY file, **0** CI workflows, no `py.typed`, no mypy/ruff config, no public-API snapshot test. Two version literals disagree: `pyproject.toml` **0.2.0**, `isonome.__version__` **0.1.0**. One thing is versioned: `SERIALIZATION_SCHEMA_VERSION = 1` (21 references) |

The sentence the literature and the measurements both support: **an SDK is a
promise about a surface, and every promise must be executable.** The field's
2026 convergence is not on an API shape — OpenHands ships four packages with
optional isolation and immutable state; Confucius factors behaviour into loop
*extensions*; DeepSeek Harness makes the *loop itself* a plugin; LeRobot ships
datasets, policies and a hub behind one import; Kinex exposes raw ROS 2
primitives rather than pre-bundled tools; OpenRUA removes the harness
altogether and lets a coding agent drive ROS 2 directly. What they share is
that the surface is *tested*: examples are run by CI, plugins are discovered
through metadata, the public API is a snapshot, and the first command works.
isonome has 3,259 passing tests and a surface on which the *first* command
returns 404 and the *second* raises `IsADirectoryError`.

---

## 2. Deep analysis

### 2.1 What an SDK is: six surfaces, each with a test

The distinction worth keeping is between the **library** (the code, its tests,
its invariants) and the **surface** (the part a stranger is allowed to depend
on). A library can be healthy and an SDK absent; that is exactly the measured
case here. The six surfaces and their mechanical tests:

| Surface | Test | Fails when |
|---|---|---|
| Namespace | `declared_public_names(isonome/__init__.py)` + `__all__` present + docstring coverage | the package exports a constant and expects you to know 106 module paths |
| Install closure | for each public module, import it in a subprocess with every third-party top-level name **not** in `[project].dependencies` blocked | the README names a module the declared install cannot import |
| Quickstart | execute README code blocks in a clean venv, in page order; every `pip install X` must resolve on the index | the first command is a 404, or step 2 raises |
| Scaffold | `init` in a temp dir → the referenced paths exist → the scaffold's own `pytest` exits 0 → the zero-config entry point constructs | `init` output is not runnable |
| Extension | declared entry-point groups > 0 **and** at least one call site that reads them; a config key that no module reads is not an extension point | plugin metadata exists but nothing loads it |
| Stability | one version literal; a stability doc; a public-API snapshot test; CI | the version lives in two places and the contract in none |

Each row is one cell of `examples/sdk_surface_probe.py` (A–G, plus H for the
wheel). None of them requires reading the source to *have* an opinion; all of
them are cheap enough to be a CI job.

### 2.2 The namespace: 232 classes, exported 0, two roots

`isonome/__init__.py` is 7 lines: a docstring, `__version__ = "0.1.0"`, and
`SERIALIZATION_SCHEMA_VERSION = 1`. Measured:

- `dir(isonome)` after a bare import, minus dunders: **1** name.
- Package contents: **106** Python files, **12** subpackages, **232** public
  classes, **26** public functions, **224** documented (coverage 0.8682).
- `__all__` exists in 10 sub-`__init__` files and **not** at the root.
- Two agent entry points: `isonome.core.agent.Agent` (the layered VLA runtime,
  the README's subject: Soma / JEPA / Cortex / Reflex) and
  `isonome.agent.IsonomeAgent` (the five-pillar equilibrium architecture that
  this research series has measured for ten directions and 3,259 tests).
  Neither is reachable from the top level. The README contains neither the
  string `IsonomeAgent` nor the word `pillar`.

This is not a cosmetic complaint. The literature treats the facade as the
**contract**:

- **OpenHands** (MLSys 2026) rebuilt its agent core because V0 had "sprawling
  mutable configuration" and "tight coupling between research and production";
  V1's four principles are *optional isolation*, *stateless by default, one
  source of truth*, *strict separation of concerns* ("the agent core is
  decoupled from applications so that downstream systems … use it as a shared
  library rather than duplicating logic"), and *two-layer composability*
  (packages are the boundary; typed components are the extension). The stated
  goal of the interface is "only a few lines of code in the default case".
- **Confucius** names DX as one of three axes (alongside Agent Experience and
  User Experience) and defines it as observability, evaluation and modularity —
  i.e. what the developer can *see* and *replace*.
- **agent-did**'s deprecation policy writes the definition down: "the public
  API of the TypeScript SDK is what its entry point exports, and of the Python
  SDK the names in `agent_did_sdk.__all__`", with `sdk/tests/PublicSurface.test.ts`
  pinning the export map and a CI job failing when an example imports SDK
  internals.

Two roots without a facade is what a research codebase grows into. The fix is
a declared one, not a refactor: a root `__all__` naming the entry point(s) and
the config type, snapshot-tested. Which entry point is *the* SDK is a product
decision the measurement cannot make; it can only report that today a developer
who reads the README meets the layered runtime and never learns the pillar
framework exists.

### 2.3 The install closure: the declared set cannot import the agent

`pyproject.toml`:

```toml
dependencies = ["pydantic>=2.0", "typer>=0.9", "rich>=13.0"]
[project.optional-dependencies]
pi0 = ["lerobot"];  vla = ["transformers", "torch"];  sim = ["pybullet"]
dev = ["pytest>=7.0", "pytest-asyncio>=0.21", "ruff>=0.1"]
```

Measured by blocking every third-party top-level name not in the declared set
(`numpy, torch, scipy, transformers, pybullet, mujoco, networkx, websockets,
lerobot`) and importing each of 13 public modules in a fresh interpreter:

```
importable (3/13):   isonome, isonome.core.config, isonome.cli
ModuleNotFoundError: isonome.types, isonome.agent, isonome.equilibrium,
                     isonome.cognition, isonome.mneme, isonome.praxis,
                     isonome.safety, isonome.core.app, isonome.core.agent,
                     isonome.bridge
```

Blocking one package at a time localises the walls:

- **numpy** alone: `types, agent, equilibrium, cognition, mneme, praxis` fail.
  The first line is `isonome/types/__init__.py:28` — `import numpy as np` — and
  `isonome.types` is imported by every pillar, so numpy is not optional and was
  never declared.
- **torch** alone: `bridge, cognition, core.agent, core.app, praxis, safety`
  fail. torch is declared only under the `vla` extra, but the README's own
  `Agent` (`core.agent`), `IsonomeApp` (`core.app`) and the safety layer import
  it unconditionally.

The counterfactual is measurable too: **if numpy were declared**, 7 of 13
modules would import and the remaining 6 would still need torch. So the two
fixes have different sizes: numpy is a one-line dependency; torch is either a
heavy base dependency (the `vla` extra pulls torch + transformers) or a lazy
import in the six modules that need it — a decision, which is why it is
DEP-044's "waiting for".

The built wheel (`isonome-0.2.0-py3-none-any.whl`, hatchling, 110 files)
confirms the closure from the artefact side: `Requires-Dist: pydantic>=2.0,
rich>=13.0, typer>=0.9` plus extras (`torch; extra == 'vla'`), **no numpy**,
no `py.typed`, `examples/ 0`, `tests/ 0`, `dashboard/ 0`, and one entry point
`[console_scripts] isonome = isonome.cli:app`.

Why this matters more than a packaging nit: the README's first instruction is
`pip install isonome`, and its documented Python path is
`from isonome.core.config import AppConfig; from isonome.core.agent import Agent`.
Under the declared closure, the second import fails with `ModuleNotFoundError:
numpy` on any clean environment that did not already have numpy (which is to
say: every ML-free venv, and `core.agent` then fails again on torch).

### 2.4 The quickstart: three commands, zero working

The README is 143 lines: 1 Python block, 6 bash blocks, 4 `pip install`
commands (`isonome`, `isonome[pi0]`, `isonome[sim]`, `isonome[vla]`), 2 imports,
2 example scripts. Measured:

1. `pip install isonome` → **HTTP 404** from `pypi.org/pypi/isonome/json`. The
   package is not on the index; the first command of the quickstart cannot
   succeed for anyone.
2. `from isonome.core.config import AppConfig` + `from isonome.core.agent import Agent`
   → both resolve. Then the README's `AppConfig(agent_name=…, jepa={…}, soma={…})`
   constructs, and **`Agent(config)` raises `FileNotFoundError: 'my_robot.urdf'`**
   — `NaiveMapper.__init__` calls `ET.parse(urdf_path)` on the configured path
   with no existence check. The README offers no instruction to create a URDF
   before this snippet, and its "Project Structure" block lists `urdf/robot.urdf`
   without saying how to produce one.
3. `python examples/hello_sim.py` and `python examples/hello_kernel.py` exist in
   the checkout (both present) and `hello_sim.py` runs to completion (measured:
   10 ticks, "Done. Notice the persistent -0.15m error on axis 2"). Neither
   ships in the wheel: an installed user has no `examples/` directory, so both
   are checkout-only commands presented as the quickstart.

The README also states that the kernel-calibration pipeline lives in a **closed**
repository and that the open runtime consumes kernels it does not produce. That
is an honest boundary, and it is also the reason the quickstart cannot be a
single working path: the "calibrated kernel demo" is a demo of a file the open
install cannot make.

The docs-testing literature is blunt about the consequence: "test every sample
in CI or delete it — a broken example destroys trust instantly", quickstarts
should be run "in a clean environment, in page order", and "an API can work
perfectly and still deliver a bad developer experience" when the documented
onboarding path fails immediately. A `ghost-dev`-style onboarding agent would
log three friction events before the first tick.

### 2.5 The scaffold: `isonome init` writes a project that fails its own test

`isonome init demo` (exit 0) creates **11 files** in **3** directories:

```
config.yaml  isonome.toml  main.py  sim/world.json
layers/{__init__,reflex,jepa,cortex,plasticity}.py
tests/{__init__,test_agent}.py
```

Measured against what it references:

- `config.yaml` has `soma.urdf_path: urdf/robot.urdf`; the scaffold **creates no
  `urdf/` directory** and no URDF. Target exists: **False**.
- `tests/test_agent.py` calls `Agent(AppConfig())` (zero config). Run in the
  scaffold directory: `pytest -q` → **exit 1, "1 failed in 1.15s"**, stack:
  `core/agent.py:51 → core/layers/soma.py:121 → NaiveMapper.__init__ →
  ET.parse(PosixPath('.')) → IsADirectoryError: Is a directory: '.'`.
- Zero-config in isolation: `Agent(AppConfig())` → **`IsADirectoryError`**.
  `SomaConfig.urdf_path` defaults to `""`; `Path("")` is `Path('.')`; the
  error a new user sees names a directory, not a missing URDF.
- The 4 layer templates (`layers/reflex.py`, `jepa.py`, `cortex.py`,
  `plasticity.py`) subclass layer base classes from `isonome.core.layers`
  (13 exports). Nothing in the runtime imports them (see §2.6).

Three separate defects in one scaffold, and the ordering matters: the *first*
thing a new user runs (`pytest` in a freshly scaffolded project, or
`python main.py` which constructs `IsonomeApp(AppConfig())` and hits the same
`Agent` path) fails. The scaffold is the one artefact whose job is to be
evidence that the SDK works.

The fix is small and testable: write a minimal stub URDF (the repo already
carries `examples/robot_arm.urdf` with actuated joints) into `urdf/robot.urdf`,
and make the default `urdf_path: Optional[str] = None` such that a missing URDF
raises a **named** error (`MissingURDFError: soma.urdf_path is not set; run
`isonome init` or pass soma.urdf_path`) rather than a directory read. The exit
question (§6) is whether `isonome init demo && cd demo && pytest` then exits 0
and `Agent(AppConfig())` constructs.

### 2.6 The extension surface: `layers_dir` is a template, not a hook

A framework's extension mechanism is the part third parties are allowed to
plug into. In Python the standard answer is **entry-point metadata** — a
distribution advertises components in `[project.entry-points."group"]` and the
host reads them with `importlib.metadata.entry_points(group=…)`, so a plugin is
*discovered before it is imported* (the packaging guide lists entry points as
one of the three discovery approaches, beside naming conventions and namespace
packages). Shipped examples of exactly this: vLLM's `vllm.general_plugins`
group with a re-entrant `register` callable; Gymnasium's `gymnasium.envs`
group where the plugin's *namespace comes from the package metadata*, not from
the `register()` call.

Measured here:

- declared entry-point groups: **0** (only `[project.scripts]`).
- `entry_points(` call sites in `isonome/`: **0**.
- Layer base exports: **13** (`LayerBase, LayerState, ReflexLayer, JEPALayer,
  VLABackend, load_vla, CortexLayer, DiscrepancyBuffer, PlasticityLayer,
  KernelMetadata, SomaLayer, NaiveMapper, SomaKernel`).
- `AppConfig.layers_dir: str = "layers"` (`core/config.py:96`) — the only file
  in the package that mentions `layers_dir`. `core/agent.py` instantiates the
  layers directly; the scaffolded `layers/*.py` files are written to disk and
  read by nothing.

So the scaffold tells a new developer "customise by subclassing these four
layers in `layers/`", the config has a key that *looks* like it points there,
and the key is inert. A plugin contract that is declared and never read is
worse than no contract: it is a documented extension point that silently
ignores the extension. The minimal version is a `layers_dir` read in
`Agent.__init__` that imports each module and binds the subclass named in the
config (or `entry_points(group="isonome.layers")`), and DEP-046 is that fix,
with the do-not list: don't change `LayerBase` yet, don't make it mandatory.

The literature's other extension shape is worth naming because it is the
opposite pole: **DeepSeek Harness / Cordis** makes *everything* a plugin — the
model adapter, the tool registry, the session log, the sandbox, the agent loop
and the web UI — composed at boot from ordered layers; OpenClaw externalised
its provider and channel plugins into standalone packages with **manifest-first
metadata** (`openclaw.plugin.json`) discovered in a workspace directory, loaded
dynamically, registered through typed SDK contracts; Harness Engineering counts
plugin architectures among its 29 recurring patterns. Isonome's four layer
classes are already a good taxonomy (Reflex/JEPA/Cortex/Plasticity/Soma); the
missing 20% is the metadata that makes them *discoverable from outside*.

### 2.7 Interop: no wire protocol, one-key manifest, six-field deploy manifest

The 2026 agent ecosystem has two protocol surfaces that an SDK is expected to
meet at least one of:

- **MCP, spec version 2026-07-28** — JSON-RPC 2.0, **stateless**: protocol-level
  sessions and the initialize handshake were *removed*; version and client
  capabilities travel as per-request metadata (`io.modelcontextprotocol/protocolVersion`,
  `clientCapabilities`); the server advertises capabilities in answer to a
  mandatory `server/discover`; multi-round-trip requests (`resultType:
  "input_required"`) formalise elicitation; extensions are opt-in capabilities;
  servers "MUST NOT rely on prior requests over the same connection to
  establish context"; `tools/list` ordering must be deterministic; the tool set
  may vary by the credentials presented *on the request*, not by connection.
  The reference deployments (OpenRoIS ships an MCP server; MCP server configs
  are the common `npx` first contact) show the protocol is the *tool plane*.
- **A2A v1.0** — frozen 2026-03-12, v1.0.1 in May, moved into the Agentic AI
  Foundation in August 2026 (150+ organisations); discovery is a JSON **Agent
  Card** at `https://{domain}/.well-known/agent-card.json`, optionally signed
  (JWS); the card names skills, capabilities, transports (JSON-RPC / gRPC /
  HTTP+JSON) and auth. That is the *peer plane*.

Measured on isonome: **0** hits for `jsonrpc`, `mcp`, `a2a`, `agent-card`,
`well-known`, `server/discover` anywhere in `isonome/`. The only HTTP server in
the repository is `dashboard/server.py` (a developer visualiser, not an
interface). The project manifest `isonome.toml` is:

```toml
[tool.isonome]
agent_name = "demo"
```

one key, no capabilities, no version, no skills — the object A2A and MCP both
call a *manifest* is three orders of magnitude richer. `isonome deploy` writes a
6-field `deployment_manifest.json` (`source_package, package_manifest, robot_ip,
protocol, copied_config, deployed_at`), no schema version, and validates the
package only by "`manifest.json` is in the zip" (no key is read from it — the
probe's `package_manifest_keys_read` is empty).

Is this a *defect*? Not in the sense of a bug: the package is a runtime, not a
service. But this is the SDK topic, and the SDK's interop story is one of the
six surfaces. The cheapest version for a research framework is not a server; it
is a **capability object**: a `describe()` returning the things MCP's
`server/discover` and A2A's agent card ask for (name, version, protocol
versions, capabilities such as `tools`/`resources`, the skills/axes it exposes,
auth requirements). Isonome already produces most of the payload in
`IsonomeAgent.stats()` (77 flat keys including calibration ECE, health, stress,
tension axes). Publishing that is a serializer, not a redesign — and it is the
same object the dashboard already consumes.

The counter-position deserves a line, because it is the strongest empirical
result in this batch: **OpenRUA** (arXiv:2610.02459) gives an off-the-shelf
coding agent *only* a terminal and ROS 2 documentation and reports 99.0% on
CaP-Bench and 87.0% on LIBERO-PRO (Claude Opus 5) — a zero-abstraction harness
beating bespoke wrappers. And **Kinex** shows what "raw primitives" buys: with
only a Device layer of ROS 2 topics/services (joint_state, pose_state,
joint_target, stop service, `arm.urdf`), a coding agent writes its own IK and
reaches 77.4% on RoboDojo at 4.8× lower API cost, 41%→82% on RoboCasa with a
distilled skill library, and −32% wall time / −49% API cost on a physical
bimanual robot. The lesson for isonome is not "wrap everything"; it is that an
SDK's primitives must be at the *hardware's* resolution and documented well
enough that an agent can compose them — a pre-bundled `move` tool both caps the
agent and hides the interface worth documenting.

### 2.8 Stability: two version literals, no contract, no CI

Measured:

| Item | Value |
|---|---|
| `pyproject.toml` version | **0.2.0** |
| `isonome.__version__` | **0.1.0** |
| `importlib.metadata.version("isonome")` | **0.2.0** from the editable install's dist-info — or **0.1.0** from the gitignored in-tree `egg-info` whenever the repo root is on `sys.path`; the egg-info still carries the *old* dependency list (`numpy, scipy, networkx`) and no console script |
| wheel filename | `isonome-0.2.0-py3-none-any.whl` |
| `SERIALIZATION_SCHEMA_VERSION` | 1, **21** references in the package |
| CHANGELOG / VERSIONING / STABILITY / DEPRECATION-POLICY | none |
| docs/, CONTRIBUTING, SECURITY | none |
| `.github/workflows` | **0** |
| `py.typed` / mypy config / ruff config | none |
| public-API snapshot test | none |

Two version literals is the classic skew: a consumer reading
`isonome.__version__` gets 0.1.0 while pip resolves 0.2.0, and nothing compares
them. The probe reports three sources side by side (`distinct_version_literals
== ["0.1.0", "0.2.0"]`): pyproject/dunder 0.2.0 vs 0.1.0, and a metadata read
that changes with `sys.path`. The fix is structural (one source: `importlib.metadata.version("isonome")`,
or a hatchling dynamic version), not a bump.

The absence of a stability document matters more than the number, because the
field's practice is now explicit:

- **ADK-Rust** publishes a `STABILITY.md` with three tiers — *Stable* (semver, no
  unannounced breakage), *Beta* (breaking changes in minor, with migration
  guide), *Experimental* (may change without notice; pin exactly) — plus a
  deprecation lifecycle (annotate with replacement + removal version; grace
  period of N+2 minor releases; removal in the next major post-1.0).
- **agent-did** freezes "the public API contract" as the entry point exports /
  `__all__`, snapshots the signatures, and has a CI job that fails when an
  example imports an internal module — with the 1.0 criteria including "all
  release-critical workflows green for ≥30 consecutive days".
- **Fern** (Aug 2026) argues the version bump should be computed from the
  contract diff, not the commit log: "semver is a contract with dependency
  resolvers, not a changelog aesthetic", majors gated rather than blocked,
  deprecation via RFC 9745/8594 headers, previous major on a maintenance branch.
- For a 0.x research package the honest posture is not "stable" — it is
  *tiered*: name the modules a paper-reproducer may rely on (`SERIALIZATION_SCHEMA_VERSION`
  and `to_dict`/`from_dict` are already that), mark the rest experimental.

Haiku of the measured state: **one thing in this package is versioned, and it
is the serialization schema, not the API.** That is actually the right first
choice (checkpoint compatibility is what a paper needs); what is missing is
that the README never tells a reader which surface carries that promise.

### 2.9 What the field converges on (and what it disagrees about)

Convergent:

1. **The loop is the unit, and the surface is a small facade over it.** OpenHands
   V1: few-line default interface, immutable validated components, one
   conversation state object; Confucius: a unified orchestrator plus *extensions*
   that attach and participate in each iteration; Harness Engineering: seven
   canonical subsystems (loop, tools, context management, safety, orchestration,
   extension, observability) present in all 11 systems, with a 90-line
   minimum-viable scaffold that implements ten of the 18 recommendations.
2. **Documentation is executable or it is not documentation.** DocsAlive, the
   SOTA docs workflow, and the "ghost-dev" onboarding agent all reduce to: run
   the quickstart in a clean environment, in page order, in CI; quickstart from
   clean checkout to observable result in ≤5 minutes; "untested examples are
   reference-grade claims with tutorial-grade trust".
3. **Discovery is metadata.** Entry points (vLLM, Gymnasium), manifest files
   (OpenClaw's `openclaw.plugin.json`), well-known URIs (A2A agent card), and
   MCP's `server/discover` are the same idea at three layers: a host must be able
   to ask "what do you offer?" without importing you first.
4. **Zero-install first contact wins.** `npx`/`uvx`/`pipx run` (uv: 16 packages
   installed in 0.874 s; `uv init` 0.435 s; first `uv run` ≈ 1.68 s) set a
   seconds-scale expectation; DeepSeek Harness ships `npx @deepseek-ai/dsh web`
   as its first line, and MCP clients conventionally launch servers with `npx`.
   Topic 3.1's own brief says "npx-style deployment"; the measured equivalent
   here is that `pip install isonome` is a 404 and `uvx isonome` would be too.
5. **Frameworks are not imported.** Harness Engineering: across ~4M lines in 11
   production harnesses, *no* runtime imports a general-purpose agentic
   framework. The SDK a robotics company ships competes with "just use ROS 2
   directly" (OpenRUA) — so its value has to be in the intelligence layer and
   the reproducibility (Kinex's unified world clock; LeRobot's datasets and
   hub), not in hiding the hardware.

Contested:

- **Plugin everything** (DeepSeek Harness/Cordis: 219 packages, the loop itself a
  plugin) vs **minimal core** (Pi, Mini-SWE-Agent). Harness Engineering's
  longitudinal diff shows convergence becoming imitation (Codex adopting Claude
  Code's hook vocabulary; OpenHands reading its plugin format), but no winner.
- **MCP vs SKILL.md** as the extension currency: SKILL.md leads MCP 9/11 vs 8/11
  in the audited corpus; ACP is in 6 systems and gained the role of *harness
  hosting* (OpenHands runs rival harnesses as backends). For a Python SDK the
  implication is: expose the primitives as both a documented Python API *and*
  (later) an MCP server, because the agent-facing consumer may be a different
  model's harness.
- **Vertical integration** (LeRobot: middleware + datasets + inference + hub) vs
  **thin adapters** (OpenRoIS: one protocol, generated SDKs for three languages,
  adapters behind it). Both succeed; what neither does is leave the boundary
  undocumented.

---

## 3. Design rules for an open-source agentic SDK

R0 — **Measure six surfaces, not one.** Namespace, install closure, quickstart,
scaffold, extension, stability. A package with 3,259 passing tests can fail all
six; conversely a surface test is a subprocess, not a review.

R1 — **The install closure is a contract.** Every module the README names must
import under the declared dependency set. Test shape: import each public module
in a subprocess with every third-party name not in `[project].dependencies`
blocked (blocking `sys.modules` entries, not uninstalling). Measured counterexample:
3/13.

R2 — **The quickstart is a test, and its first command must exist on the
index.** Run README snippets in a clean venv in page order, in CI; a 404 on
`pip install` fails the build.

R3 — **A scaffold must pass its own tests.** `init` → temp dir → the project's
own `pytest` exits 0 → the documented entry point constructs. Anything else
teaches "this repo is broken" at the moment of highest intent.

R4 — **A default must be valid or absent, never silently wrong.** `""` →
`Path("")` → `"."` produced `IsADirectoryError` from a URDF parser. Prefer
`Optional[str] = None` plus a named error that prints the config key and the
fix.

R5 — **Export a facade and snapshot it.** A root `__all__`, one entry point
(the README's) and a re-export path for the other, a snapshot test of the
signatures, and a CI check that examples import only public names.

R6 — **Extension is metadata.** Declare `[project.entry-points."isonome.layers"]`
and read it with `importlib.metadata`; a config key nothing reads is a lie
(measured: `layers_dir`).

R7 — **Tier the stability contract even at 0.x.** Stable / Beta /
Experimental per module, a deprecation lifecycle with a grace period, and a
CHANGELOG generated from contract diffs rather than hand-written.

R8 — **One version literal.** Derive `__version__` from the installed metadata
(or declare it dynamic in the build backend). Two literals (0.2.0 / 0.1.0) is a
guaranteed skew.

R9 — **Publish a capability object before publishing a protocol.** A
`describe()` that answers MCP's `server/discover` and A2A's Agent-Card
questions (name, version, protocol versions, capabilities, skills, auth) is a
serializer; an MCP server over `tick`/`stats` is the next step; a signed agent
card at a well-known path is the third. A one-key `isonome.toml` is none of them.

R10 — **Expose primitives at hardware resolution and document them well
enough for an agent.** Pre-bundled high-level tools cap the agent (Kinex Table 6)
and a documented native interface can beat a wrapper outright (OpenRUA).
Zero-install first contact (`uvx`/`npx`) is the distribution to design for
after the index works.

---

## 4. Cross-domain impact

**isonome-framework (pillar system, `isonome.agent`).** The pillar framework is
the part of this repository that has produced ten research directions and 3,259
tests; it is *not* on the SDK surface (§2.2). Three consequences:
(a) the public facade decision (R5) is where the pillar framework becomes
consumable — `IsonomeAgent` + `AppConfig` in `__all__`, with `stats()` as the
observability contract; (b) the capability object (R9) is a serialization of
`stats()` that the dashboard already reads, so a `describe()` costs no new
state; (c) the open findings that are *about* observability — DEP-025 (event
tick is an ordinal, not the agent tick), DEP-026 (a fleet cut carries no logical
time), DEP-033 (a checkpoint carries counts but not the objects) — are exactly
what an SDK's `describe()`/`stats()` contract would have to state, so the SDK
surface is where they get fixed or formalised.

**Serialization and checkpoints.** `SERIALIZATION_SCHEMA_VERSION = 1` (21 refs)
is the only versioned contract in the package, and it is the right one: it is
what a paper reproducer depends on. The resume-fidelity direction (DEP-033..037)
established that the schema version is checked on restore (`saved_version >
SERIALIZATION_SCHEMA_VERSION` → refuse). An SDK whose stability doc names the
checkpoint format as the stable surface, and the Python API as Beta, would be
telling the truth with one document.

**Delegation / authority (topic 2.4, DEP-038..040).** The SDK's interop surface
is an authority surface: an MCP server exposes tools; an A2A agent card lists
skills; the 2026 MCP spec makes the tool list *vary by the credentials on the
request*. A `describe()` that reports capabilities without a grant is the same
gap DEP-039 found in `DelegationRecord` (a record that describes the decision
and not the grant) — the two should share a vocabulary.

**QML / generated SDKs (topic 1.4, OpenRoIS).** OpenRoIS generates three
language stacks from a single type source and ships an MCP server beside them;
the QML kernel research found the analogous point in the other direction — the
kernel schedule (a downstream representation choice) can dominate the estimator
by 29×. Representation decisions dominate; a hand-written facade that drifts
from the type source is the SDK form of that failure.

**Distributed systems (topic 4.1).** The wire-protocol surface is where the
distributed findings become visible to a consumer: `TensionSnapshot` carries no
tick (DEP-026), so any `describe()` built on it would publish a cut with no
logical time. An SDK is the first place a lab's *internal* observability
decisions become *external* promises.

**Policy / product.** `pip install isonome` is a 404: the open-source release
artifact does not exist on the index. Whatever the strategic decision about
publishing, the README's first command is currently a promise to a registry
that has never heard of the package.

---

## 5. Open questions

1. **Which agent is the SDK?** Two entry points (`core.agent.Agent` in the README,
   `agent.IsonomeAgent` in the research). The measurement cannot decide; the
   facade is meaningless until someone does.
2. **torch: declare or lazify?** Declaring it makes `pip install isonome` pull
   the `vla` stack (~GB) into every install; lazifying means touching six
   modules' import blocks (`bridge, cognition, core.agent, core.app, praxis,
   safety`). The measured 6-module set is small enough to check empirically: does
   `import isonome` stay torch-free after the change?
3. **Should examples ship in the wheel?** They are 2 of the 3 quickstart
   commands and 0 files of the 110-file wheel. Shipping them (or replacing them
   with `python -m isonome.demo`) changes what "installed" means.
4. **Is `layers_dir` meant to be a plugin hook or dead config?** DEP-046's exit
   question: after wiring it, does subclassing `ReflexLayer` in `layers/reflex.py`
   change behaviour of `Agent(AppConfig(layers_dir="layers"))`? If nobody wants
   that, delete the field and the four templates.
5. **Which surface is stable?** The honest 0.x answer is "the checkpoint schema
   and nothing else"; the useful answer names the modules a paper reproducer
   may pin.
6. **What would an agent-facing surface expose?** MCP `server/discover` wants
   capabilities; A2A wants skills; Kinex shows the primitives worth exposing
   (`joint_state`, `pose_state`, `joint_target`, `stop`). Isonome's equivalent
   is `tick`, `stats`, `submit_task`, `send_signal` — the `IsonomeAgent` method
   list is already 20 public methods over 5 pillars.

---

## 6. Framework blockers registered

All four are read-side or additive; none changes the equilibrium control path.
Full text in `/root/Developer/TOPIC_RESEARCH/dependency-tracker.md`.

- **DEP-044** — the declared install cannot import the agent. 3/13 public
  modules import under `pydantic/typer/rich`; numpy at `types/__init__.py:28`
  blocks 6; torch blocks 6 more (incl. `core.agent`, `core.app`). Suggested
  first scope: add `numpy>=1.24` to `[project].dependencies`; make torch lazy in
  the six modules; add a subprocess per-module import test. Exit question: in a
  clean venv with the declared set, does `import isonome.agent` succeed (predicted
  yes: 7/13, 6 still torch) and `import isonome.core.agent` after the lazy change?
- **DEP-045** — `isonome init` scaffolds a project whose own test fails (exit 1,
  `IsADirectoryError` via `Path("") == "."`) and whose `config.yaml` references
  `urdf/robot.urdf` that the scaffold never writes. Scope: write a stub URDF
  (reuse `examples/robot_arm.urdf`'s shape), make `SomaConfig.urdf_path`
  `Optional[str] = None`, raise a named `MissingURDFError`, and add a test that
  `init` in a tmp dir + `pytest` exits 0. Exit question: does
  `isonome init demo && cd demo && pytest` pass, and does `Agent(AppConfig())`
  construct?
- **DEP-046** — `layers_dir` declared in `core/config.py:96` and read nowhere;
  the 4 scaffolded layer templates are never imported; 0 entry-point groups, 0
  `entry_points(` calls. Scope: either read `layers_dir` in `Agent.__init__`
  (import each module, bind subclasses) or delete the field and the templates.
  Exit: does a `MyReflex(ReflexLayer)` in `layers/reflex.py` change behaviour?
  Do-not: don't make `LayerBase` load-bearing or mandatory.
- **DEP-047** — version identity and stability contract: `pyproject.toml` 0.2.0
  vs `isonome.__version__` 0.1.0; no CHANGELOG/VERSIONING/STABILITY; 0 CI
  workflows; no `py.typed`; no public-API snapshot. Scope: single version
  source, `STABILITY.md` with three tiers, CHANGELOG, a root `__all__` + snapshot
  test, one CI workflow that runs the probe's cells. Exit: does
  `python -c "import isonome, importlib.metadata as m; assert isonome.__version__ == m.version('isonome')"`
  pass after a build?

---

## 7. Literature

1. Wang, X. et al. (2026). *The OpenHands Software Agent SDK: A Composable and
   Extensible Foundation for Production Agents.* arXiv:2511.03690 (MLSys 2026).
   https://arxiv.org/html/2511.03690 — four principles (optional isolation;
   stateless by default with one state object; strict separation of concerns;
   two-layer composability); V0 post-mortem (monolithic, duplicated local MCP
   and tool implementations, sprawling mutable config); error taxonomy
   (infrastructure / SDK / LLM provider).
2. Wong, S., Qi, Z. et al. (2025/2026). *Confucius Code Agent: Scalable Agent
   Scaffolding for Real-World Codebases.* arXiv:2512.10398v5.
   https://arxiv.org/html/2512.10398v5 — Confucius SDK; AX / UX / DX axes;
   modular loop **extensions**; meta-agent synthesises configurations; trace UI.
3. Barbaste, P. (2026). *Harness Engineering: Anatomy, Architecture, and
   Evolution of Coding Agents — A Source-Code Study of Eleven Systems.*
   arXiv:2609.00006. https://arxiv.org/html/2609.00006 — seven canonical
   subsystems; 13 observations; 29 patterns; 18 recommendations; 90-line
   minimum-viable harness; no runtime imports a general-purpose agentic
   framework; SKILL.md 9/11 vs MCP 8/11; ACP in 6 systems and harness hosting;
   OpenClaw manifest-first plugin packages; the "tool → platform" turn.
4. Gao, C. et al. (2026). *Kinex: One Self-Improving Agent for Every Robot.*
   arXiv:2612.12448. https://arxiv.org/html/2612.12448 — Device (ROS 2) /
   Execution (asyncio, unified world clock) / Skill (progressive disclosure) layers;
   primitive expressiveness, real-sim consistency, compositionality; Table 6
   high-level `move` tool vs raw ROS 2 arm primitives; Code-as-Policy /
   Code-as-Skill; 77.4% RoboDojo at 4.8× lower API cost; RoboCasa 41%→82%;
   −32% wall time, −49% API cost on hardware.
5. Cadene, R. et al. (2026). *LeRobot: An Open-Source Library for End-to-End
   Robot Learning.* arXiv:2602.22818 (ICLR 2026).
   https://arxiv.org/html/2602.22818 — unified motor-control middleware API,
   `LeRobotDataset` (streaming), decoupled inference stack, hub identifiers
   (`lerobot/svla_so101_pickplace`) as a naming-convention registry.
6. Carrera Villalobos, S. et al. (2026). *OpenRoIS: A Community-Driven
   Open-Source Middleware Implementing the Robotic Interaction Service (RoIS)
   Framework.* arXiv:2609.21178. https://arxiv.org/html/2609.21178v1 — JSON-RPC
   2.0 over WebSocket at every hop; single-source type pipeline generating three
   language stacks; client SDKs (TS/C#/Unity) + Python adapter SDK; MCP server;
   browser inspector.
7. Chu, Z. et al. (2026). *OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor
   Policies.* arXiv:2610.02459. https://arxiv.org/abs/2610.02459 — zero-abstraction
   harness (terminal + ROS 2 docs only); 99.0% CaP-Bench, 87.0% LIBERO-PRO.
8. *Towards Agentic Robots* (2026). arXiv:2610.20442.
   https://arxiv.org/html/2610.20442 — survey; inconsistent composition of
   agentic functions; four research directions (benchmarking, deployment,
   efficient robot use, cross-embodiment).
9. Model Context Protocol. *Specification 2026-07-28* — Overview, Architecture,
   Basic, Tools. https://modelcontextprotocol.io/specification/2026-07-28 ,
   .../architecture , .../basic , .../server/tools — stateless; no initialization
   handshake; per-request `protocolVersion`/`clientCapabilities`;
   `server/discover`; MRTR / `input_required`; error-code policy; capability
   negotiation; `tools/list` determinism; tool set may vary by request credentials.
10. A2A Project (Linux Foundation). *Agent2Agent Protocol Specification v1.0*;
    *Agent Discovery*. https://a2a-protocol.org/latest/specification/ ;
    https://a2a-protocol.org/v1.0.0/topics/agent-discovery/ — Agent Card at
    `/.well-known/agent-card.json`; signed cards (JWS); transports. Press:
    Linux Foundation, *A2A Protocol Surpasses 150 Organizations* (2026-04-09).
    https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year
11. Python Packaging User Guide. *Entry points specification*; *Creating and
    discovering plugins*. https://packaging.python.org/en/latest/specifications/entry-points/ ;
    https://packaging.python.org/en/latest/guides/creating-and-discovering-plugins/
    — entry-point metadata, `importlib.metadata.entry_points(group=…)`, three
    discovery approaches.
12. vLLM. *Plugin System*. https://docs.vllm.ai/en/latest/design/plugin_system/ —
    `vllm.general_plugins` entry-point group, re-entrant registration.
13. Farama Foundation. *Gymnasium — Registry / Make and register*.
    https://gymnasium.farama.org/api/registry/ — `register(id, entry_point, …)`,
    `gymnasium.envs` entry-point group, namespace from package metadata,
    `check_env` API checker.
14. DeepSeek. *DeepSeek Harness (dsh)* — everything is a plugin (Cordis);
    `npx @deepseek-ai/dsh web` first contact. https://www.deepseek.com/en/harness/ ;
    flowtivity, *DeepSeek Harness (dsh): 95,000 GitHub Stars* (2026-08).
    https://flowtivity.ai/blog/deepseek-harness-open-source-agent-explained/
15. OpenClaw. *Plugin entry points (Plugin SDK reference)*.
    https://docs.openclaw.ai/plugins/sdk-entrypoints — typed entry helpers,
    manifest-first metadata, "pin and test the host versions your plugin supports".
16. *Agentic Design Frameworks — Field Report (Nov 2026)*.
    https://gist.github.com/banjoer/955658918585e428c9195239076603ec —
    runtime frameworks as stateful programs (graphs, checkpoints, handoffs,
    approval gates); "time-to-first-trajectory"; swap execution, not logic.
17. pipx. *Comparisons (pipx vs uv tool vs npx)*.
    https://pipx.pypa.io/latest/explanation/comparisons.html ; uv benchmark:
    https://jangwook.net/en/blog/en/uv-python-ai-development-setup-guide-2026/
    — `uvx`/`pipx run` one-shot runs; 0.874 s for 16 packages; `uv init` 0.435 s.
18. Agentskills.io. *Using scripts in skills*.
    https://agentskills.io/skill-creation/using-scripts — `uvx`/`pipx run` as the
    runtime for agent-invoked scripts.
19. DocsAlive. *Testing Read the Docs documentation examples* / *Testing README
    code examples*. https://docsalive.com/guides/readthedocs-docs-testing/ ;
    https://docsalive.com/guides/python-docs-testing/ — clean env, page order, CI.
20. SOTA docs workflow. *Documentation architecture rules*.
    https://github.com/martinholovsky/SOTA-skills/blob/main/skills/sota-docs-workflow/rules/01-documentation-architecture.md
    — quickstart from clean checkout in ≤5 min; "untested examples are
    reference-grade claims with tutorial-grade trust".
21. ghost-dev — onboarding agent that follows a README step by step in a fresh
    container and logs friction events. https://pypi.org/project/ghost-dev/
22. ADK-Rust. *STABILITY.md*. https://github.com/zavora-ai/adk-rust/blob/main/STABILITY.md
    — Stable/Beta/Experimental tiers; deprecation lifecycle (announce, N+2 minor
    grace, remove in next major).
23. agent-did. *DEPRECATION-POLICY.md* / *RELEASE-1.0-CRITERIA.md*.
    https://github.com/edisonduran/agent-did/blob/main/docs/RELEASE-1.0-CRITERIA.md
    — public API contract = entry-point exports / `__all__`; signature snapshot
    tests; CI forbidding internal imports from examples.
24. Fern (2026-08-28). *Handling breaking changes: automating semantic versioning
    for API SDKs*. https://buildwithfern.com/post/automating-semantic-versioning-api-sdks-claude
    — semver as a contract with dependency resolvers; bump from the contract
    diff; majors gated, not blocked; RFC 9745/8594 deprecation.
25. Open-RMF. *Happy Holidays from Open-RMF: Next-Gen Prototype Demos*
    (2026-12-24). https://discourse.openrobotics.org/t/happy-holidays-from-open-rmf-next-gen-prototype-demos/61407
    — Pixi + ROS 2 Lyrical for reproducible setup; integration test suite for
    agentic dev workflows; "no API stability guarantees yet".
26. CaMeL changelog (0.5.0) — SDK packaging milestone: typed public API surface,
    `AgentResult` frozen dataclass, `VERSIONING.md`. https://github.com/tichomir/camel/blob/main/CHANGELOG.md
27. ROSClaw — *An OpenClaw ROS 2 Framework for Agentic Robot Control and
    Interaction*, arXiv:2603.26997 (cited in [8]).
28. Harness Engineering's OpenClaw plugin architecture notes (in [3] §12.1):
    manifest-driven discovery in the workspace, dynamic load, typed SDK contracts.

---

## 8. Reproduce

```bash
# the surface, 8 cells, ~7 s, read-only
python examples/sdk_surface_probe.py --json
python examples/sdk_surface_probe.py --cell B      # install closure only

# the pins (36 tests)
python -m pytest tests/test_sdk_surface_probe.py -q

# the wheel (needs hatchling; cell H does this itself)
python -m hatchling build -t wheel -d /tmp/whl
python -c "import zipfile,glob;z=zipfile.ZipFile(glob.glob('/tmp/whl/*.whl')[0]);print(len(z.namelist()), sum(n.startswith('examples/') for n in z.namelist()))"

# the scaffold by hand
d=$(mktemp -d) && cd $d && isonome init demo && cd demo && python -m pytest tests -q

# the index
curl -s -o /dev/null -w '%{http_code}\n' https://pypi.org/pypi/isonome/json   # 404
```

Probe cells ↔ claims: A §2.2, B §2.3, C §2.4, D §2.5, E §2.6, F §2.7, G §2.8,
H §2.3 (wheel `Requires-Dist`). Tests:
`tests/test_sdk_surface_probe.py` (36, 6.4 s). Full framework suite at the time
of writing: 3259 passed, 4 skipped, 1 env-only jax/mujoco failure.
