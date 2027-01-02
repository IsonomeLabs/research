# MCP Integration: the protocol is four seams, and isonome has none of them

**Status**: researched 2027-01-02 (cron role C, topic 2.6)
**Category**: multi-agent / interoperability / tool protocol
**Quality**: 4/5
**Publishability**: ★☆☆ (engineering note) — the generalisable claim (§3, "MCP
integration is four measurable seams — schema, dispatch, risk annotation,
grant-scoped listing — and a framework can pass 3,823 tests with none of them");
the rest measures one framework
**Contribution**: ◆◆◇ (eight measured cells; four seams named and measured;
six blockers registered; a wire-cost floor measured in-process vs over stdio)
**Framework blockers registered**: DEP-062 (no tool definition: `tool_name: str`
+ untyped `params`, 0 registry/schema names, 0 JSON-Schema call sites),
DEP-063 (`execute_batch` takes one executor for every action; `tool_name` has 0
branch/lookup sites; the 7-name vocabulary is a substring heuristic with no
handler), DEP-064 (risk is assigned from planner confidence, not from the tool:
a confident "delete the database" plan is `ActionRisk.LOW` although
`ActionRisk.CRITICAL`'s own comment names "delete database"), DEP-065 (the
delegation record has 12 fields and 0 grant fields; `delegation.py` never
mentions `tool_name`; the gate returns one verdict for `fetch` and `rm_rf` at
one risk class), DEP-066 (the LLM client is text-in/text-out: 0 `tools` /
`tool_choice` slots, `complete(...) -> str`), DEP-067 (9 `ActionState` members,
none for "waiting for input"; MCP MRTR's `input_required` has no state)
**Probe**: `examples/mcp_surface_probe.py` (8 cells, ~4.5 s, read-only);
`tests/test_mcp_surface_probe.py` (35 tests)

---

## 1. Summary

The topic asks how **MCP (Model Context Protocol) works as the standard
interface between agents and tools/context sources**, and what it costs.

The 2026 protocol is small on purpose. The spec revision of 2026-07-28 removed
the handshake and the session: every request is self-describing (`_meta`),
`Mcp-Method` / `Mcp-Name` headers let gateways route without parsing bodies, list
results (`tools/list`) are cacheable (`ttlMs`, `cacheScope`), and server-to-client
requests (sampling, elicitation) became Multi Round-Trip Requests
(`resultType: "input_required"`, retried with `inputResponses`). What remains is
a **tool definition** — `{name, description, inputSchema, annotations?}` — and a
**dispatch** on a name. Everything else is a transport detail.

So the question that turned out to be measurable is narrower than "should we use
MCP": **what does a framework have to have before an MCP server can be attached
to it, and which of those things does isonome have?** Measured on the 0.2.0
tree (`examples/mcp_surface_probe.py`, 8 cells, 35 tests) the answer is: none
of the four seams.

| Seam | What MCP requires | What isonome has (measured) |
|---|---|---|
| **1. Tool definition** | `tools/list` returns `{name, description, inputSchema}` per tool; `inputSchema` is a JSON Schema the client validates `arguments` against; `outputSchema` optional; `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`) optional; deterministic order, cacheable (`ttlMs`, `cacheScope`) | **`Action`**, 12 fields: `tool_name: str`, `params: dict[str, Any]`, `description: str`, `risk: ActionRisk`. No `inputSchema`/`schema` field, **0** registry/schema names anywhere in `isonome/` (13 candidates probed: `ToolRegistry`, `register_tool`, `inputSchema`, `model_json_schema`, …), **0** JSON-Schema generation call sites, **0** classes with `Tool` in the name. `pydantic` is a declared dependency, so `model_json_schema()` is one call away — nobody calls it |
| **2. Dispatch** | `tools/call` names a tool; the host routes to **that tool's** handler and validates arguments before the call | **One** executor for the entire batch: `execute_batch(executor_fn, *, validator_fn, approve_fn)` — `executor_fn: Callable[[Action], Any]`, no handler map. `tool_name` has **3** references in the whole package (all in `praxis/orchestrator.py`, all serialization/logging) and **0** branch or lookup sites. Runtime: two actions named `fetch` and `delete_database`, one executor, **2 executed, 1 distinct handler** |
| **3. Risk annotation** | the tool *declares* its side effects (`destructiveHint`, `readOnlyHint`, `idempotentHint`); the spec asks clients to use them for retry and confirmation decisions | `ActionRisk` has 5 classes, and `CRITICAL` is documented "Irreversible, catastrophic if wrong (e.g., **delete database**)" — but the framework's own planner assigns risk from the **node's confidence**: "delete the database" at confidence 0.9 → `tool_name execute`, **`risk low` → `ActionRisk.LOW`**; at 0.3 → `MODERATE`; at 0.1 → `HIGH`. The verb and the tool are never consulted, and `annotations` has no field to land in |
| **4. Authority** | `tools/list` **may vary by the authorization presented on the request** ("only the tools the caller's granted scopes permit"); a grant is scoped to a tool/sink/expiry; the spec wants a human-in-the-loop denials path | `DelegationGate.check(action, *, risk_value=None)` reads `action.risk`; `delegation.py` mentions `tool_name` **0** times; `DelegationRecord` has **12** fields and **0** naming a tool, sink, scope, expiry, or schema. With the calibrator OVERCONFIDENT (ECE 0.95), `fetch`, `delete_database`, `wire_transfer`, `rm_rf` at `MODERATE` all get **DELEGATE** (1 distinct verdict); at `LOW`, all get **EXECUTE** |

Two further seams are needed to *host* an MCP conversation — the model channel
and the action lifecycle — and both are absent in the same measured way:

- **Model channel**: `LLMClient.complete(prompt, system="", max_tokens=1024,
  timeout=30.0) -> str`. The request kwargs are `{model, messages, max_tokens,
  timeout, system}`; **0** `tools` / `tool_choice` / `functions` slots. The
  framework cannot send a tool schema to a model or receive a `tool_call` back.
- **Lifecycle**: `ActionState` has **9** members (PENDING, QUEUED, EXECUTING,
  VERIFYING, COMPLETED, FAILED, RETRYING, CANCELLED, BLOCKED) and **none** for
  "waiting for input", so MRTR's `input_required → retry with inputResponses`
  has no state to park an action in.

And the cost question has a measured answer that contradicts the folk wisdom.
The **wire is cheap**: a JSON-RPC 2.0 stdio round trip against a minimal server
is **0.05–0.08 ms** median warm (`tools/list` 0.055–0.083 ms, `tools/call`
0.054–0.080 ms, p95 0.056–0.105 ms over 25 calls), against **0.021–0.024 ms**
for one in-process `execute_batch` of a single action. What costs is **spawn**
(18.4–29.7 ms to first response) and, at scale, the **schema payload**:
`tools/list` for the framework's own 7 tool names is 4,517 bytes ≈ **1,129
tokens** (161/tool, char/4 estimator) = **0.88%** of the 128,000-token attention
budget, i.e. **674** such tools fit before the 0.85 auto-GC threshold. The
independent 2026 benchmark (§2.8) measures 16 real servers at 172–7,143 tokens
each (median 1,295, mean 2,117, **185 tokens/tool** over 183 tools) and a
common 5-server stack at **21,272 tokens** — **16.6%** of isonome's default
128k budget before the first prompt.

**The sentence the evidence supports**: MCP is not a transport problem, and it is
not an implementation gap to be closed with an SDK dependency. It is a *data
model* question: a framework that has no tool definition, no per-tool dispatcher,
no side-effect annotation on the tool, and no grant that names a tool cannot be
an MCP host no matter how well its JSON-RPC parses. isonome has 3,823 passing
tests and none of the four objects.

---

## 2. Deep analysis

### 2.1 What MCP 2026-07-28 asks of a host — the wire contract

From the 2026-07-28 spec release and the Tools page:

- **Stateless core.** `initialize`/`initialized` and `Mcp-Session-Id` are
  retired; each request carries `_meta` (`io.modelcontextprotocol/protocolVersion`,
  `clientInfo`, `clientCapabilities`). `server/discover` exists if a client wants
  capabilities up front, but is not required. Any request can land on any
  instance behind a round-robin balancer.
- **Header routing.** `Mcp-Method` and `Mcp-Name` are mandatory on Streamable
  HTTP, so gateways and rate limiters route without parsing JSON.
- **List caching + determinism.** `tools/list` is paginated and returns
  `ttlMs` / `cacheScope`; servers SHOULD return tools in a deterministic order so
  prompt caches stay warm across reconnects.
- **MRTR.** `elicitation/create`, `sampling/createMessage`, `roots/list` are
  gone as server-initiated requests; a tool returns
  `resultType: "input_required"` with the questions, and the client retries the
  call with `inputResponses`.
- **Authorization.** RFC 9207 `iss` validation on the authorization server;
  Credentials bound to the issuing AS; DCR formally deprecated in favour of
  Client ID Metadata Documents; 12-month deprecation policy.
- **The tool object.** `name`, `title`, `description`, `inputSchema` (required,
  JSON Schema), `outputSchema` (optional), `icons`, `annotations`
  (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).
  `tools/list` "MAY vary by the authorization presented on the request — for
  example, returning only the tools the caller's granted scopes permit".
- **Errors.** Protocol errors are JSON-RPC errors (`-32602 unknown tool`);
  execution errors are results with `isError: true` and text the model can
  self-correct from. The client SHOULD pass them to the model.
- **Retry semantics.** "If the response to a `tools/call` is lost, the tool may
  already have run… `readOnlyHint` and `idempotentHint` help decide whether a
  retry is safe." (Every retry policy in a framework is therefore a question
  about a field isonome does not carry.)

Adoption context (for scale, not for design): the release note reports ~half a
billion Tier-1 SDK downloads/month with TypeScript and Python SDKs past 1 billion
total; third-party census figures range from ~9,400 registry servers in
mid-April 2026 (PulseMCP) to 65,000–98,000 by late 2026 depending on counting.

### 2.2 Seam 1 — the tool definition: isonome has an Action, not a tool (cell A)

`Action` is a dataclass with 12 fields: `description: str`, `tool_name: str`,
`params: dict[str, Any]`, `risk: ActionRisk = LOW`, `preconditions`,
`expected_outcome`, `dependencies`, `retry_policy`, `tags`, `metadata`,
`confidence_required`, `id`. Measured on the package:

- identifier scan for 13 candidate names across all of `isonome/`:
  `tool_registry`, `register_tool`, `ToolRegistry`, `ToolSpec`, `ToolDefinition`,
  `tool_schema`, `inputSchema`, `input_schema`, `json_schema`, `JSONSchema`,
  `model_json_schema`, `tools_list`, `tools_list_handlers` → **0 hits**;
- JSON-Schema generation call sites (`model_json_schema`, `.json_schema(`) → **0**;
- classes with `Tool` in the name → **0**.

The consequence is precise: for any action the framework can execute it cannot
answer "what are this tool's parameters and what are their types?" — because
`Action.params` is `dict[str, Any]` and nothing else in the package holds a
type for it. `Action` is a *runtime request*, not a *declaration*; MCP needs the
declaration to be a separate, cacheable, listable object.

Worse for validation: with no `inputSchema`, nothing can check `arguments`
before the call. The spec requires servers to "validate all tool inputs" and
tells clients to validate `arguments` against `inputSchema` (including `$ref`
resolution). A framework without a schema cannot do either — and the caller's
dict goes straight to the executor.

### 2.3 Seam 2 — dispatch: `tool_name` is a label (cells B, C)

`execute_batch(executor_fn, *, validator_fn=None, approve_fn=None)`. The caller
supplies **one** `Callable[[Action], Any]` and the orchestrator applies it to
every action in the batch, scheduling by DAG level and safety gate. `tool_name`
appears three times in the package, all in `praxis/orchestrator.py`:
line 568 (written into the execution log), line 752 (mneme persistence), line
792 (`to_dict`). No comparison, no dict lookup, no `match`, no map.

Runtime check: two actions, `tool_name="fetch"` and `tool_name="delete_database"`,
registered together, one executor that records the names it saw →
`actions_completed 2`, `tool_names_seen ['delete_database', 'fetch']`,
`runtime_distinct_handlers 1`.

Where do tool names come from? One heuristic. `RecursiveReasoningEngine._infer_tool`
is an 18-line substring classifier returning one of **7** literals:
`fetch` (read/fetch/get), `write` (write/create/save), `analyze`
(analyze/compute/calculate), `search` (search/find/lookup), `execute`
(deploy/run/execute, also the fallback), `validate` (test/verify/validate),
`report` (summarize/report). A plan that omits `tool_name` defaults to `"reason"`,
the only literal `"tool_name": "..."` in the package
(`cognition/reasoning.py:1115`). Measured samples: "fetch the config" → `fetch`,
"write a summary" → `write`, "deploy the service" → `execute`, and
**"delete the database" → `execute`**. There is no handler for any of the seven:
the only functions in the package sharing two of the names are
`CortexSandbox.execute` (`safety/sandbox.py:20`) and `Validator.validate`
(`praxis/calibration/validator.py:71`), neither of which is reachable by name.

So the tool vocabulary is a 7-word string classifier with no registry, and the
dispatcher is a single anonymous function. An MCP client calling `tools/call
{name: "fetch"}` would be routed to whatever `executor_fn` the embedder passed —
which is not a tool of that name, because nothing in the package defines one.

### 2.4 Seam 3 — risk: the planner assigns risk from confidence, not from the tool (cell F)

This is the sharpest measurement in the run. `ActionRisk` is a five-class ladder
whose own comments give the semantics:

| class | value | comment (from `praxis/orchestrator.py`) |
|---|---|---|
| TRIVIAL | 0 | No side effects, idempotent (e.g., read a file) |
| LOW | 1 | Minor side effects, reversible (e.g., create temp file) |
| MODERATE | 2 | Notable effects, somewhat reversible (e.g., modify config) |
| HIGH | 3 | Significant effects, hard to reverse (e.g., deploy code) |
| CRITICAL | 4 | **Irreversible, catastrophic if wrong (e.g., delete database)** |

And `_compose_actions(node)` assigns risk from the reasoning node's confidence:

```
risk = "low"
if node.confidence < 0.2:    risk = "high"
elif node.confidence < 0.4:  risk = "moderate"
```

Measured end to end (`ReasoningNode("delete the database", depth=1, confidence=…)`
→ `_compose_actions` → `import_from_cognition` → `Action`):

| confidence | plan `tool_name` | plan `risk` | `Action.risk` |
|---|---|---|---|
| 0.9 | `execute` | `low` | **LOW** (1) |
| 0.3 | `execute` | `moderate` | MODERATE (2) |
| 0.1 | `execute` | `high` | HIGH (3) |

The framework's own canonical CRITICAL example — "delete database" — becomes a
`LOW` action whenever the planner is confident about it. Two consequences:

1. **The safety gate is confidence-gated, not effect-gated.** `autonomy_safety`
   thresholds block HIGH/CRITICAL; a confident destructive plan is LOW and
   passes. (The earlier bitmask audit found the same asymmetry from the other
   side: authority is tool-blind, DEP-039.)
2. **MCP's annotation channel has nowhere to land.** `destructiveHint`,
   `readOnlyHint`, `idempotentHint`, `openWorldHint` are exactly the fields that
   would let the *server* say "this is destructive" and the *host* stop
   inferring it from a confidence float. The framework has `ActionRisk` (its own
   ladder) and no field to receive the server's.

Note an honest asymmetry: `ActionRisk.CRITICAL` is reachable if an embedder sets
`risk=ActionRisk.CRITICAL` by hand. The defect is not that the class is dead —
it is that the only production path that sets risk (`_compose_actions`) decides
it from confidence, and says so in a comment.

### 2.5 Seam 4 — authority: a scalar gate cannot express a scoped tool list (cell F)

`DelegationGate.check(action, *, risk_value=None)` reads the action's risk class
and the calibrator's mode/bias; the threshold is a scalar per direction
(`overconfident_risk_threshold = 2`, `underconfident_risk_threshold = 3`,
adapting by `adaptation_rate = 0.02` over an `outcome_window = 50`).
`DelegationRecord` has 12 fields — `action_id`, `action_description`,
`action_risk`, `mode`, `decision`, `ece`, `bias`, `reason`, `weak_dimensions`,
`escalated`, `timestamp`, `weak_dimension_scores` — and **0** that name a tool,
sink, scope, expiry, grant or schema. `delegation.py` never contains the string
`tool_name`.

Measured with a calibrator driven OVERCONFIDENT by 30 confident failures
(ECE 0.95): all four tool names at `MODERATE` → `DELEGATE`; `fetch` and
`delete_database` at `LOW` → `EXECUTE` (1 distinct verdict in each row). The
gate cannot distinguish the tools because it is never given them.

Why this matters for MCP specifically: the 2026 spec explicitly permits a
server's `tools/list` to **depend on the credential presented** — the tool list
is a function of the grant. A host whose authority is a scalar threshold over a
single risk ladder has no representation for "this token may see 3 of 11 tools";
it has one number, and the number does not name anything. Adding MCP without
changing the authority model would make the framework either (a) expose every
tool the server lists regardless of grant, or (b) re-implemented scoping outside
the gate — the same shape of problem as `layers_dir` (a declared hook no module
reads, DEP-046).

### 2.6 The model channel: text in, text out (cell E)

`LLMClient.complete(prompt, system="", max_tokens=1024, timeout=30.0) -> str`;
the OpenAI call passes `{model, messages, max_tokens, timeout}` and the
Anthropic call `{model, system, messages, max_tokens}`. **0** `tools`,
`tool_choice`, `functions`, `function_call`, `response_format` kwargs; no
retry, no streaming, no JSON mode. So the host half of the MCP loop
(`model → tools/call → result → model`) cannot be driven by the framework's own
client: a model can never emit a tool call, and a tool result can never be fed
back as one. Whatever integration happens has to sit entirely in an embedder's
code, outside `isonome.llm`.

This is a *separate* gap from the protocol seam (MCP itself does not mandate a
model API) and worth registering separately: a framework that talks to models
only in prose cannot be an MCP host, only an MCP *bridge* to someone else's host.

### 2.7 Lifecycle: no state for "waiting for input" (cell B)

`ActionState` has 9 members: PENDING, QUEUED, EXECUTING, VERIFYING, COMPLETED,
FAILED, RETRYING, CANCELLED, BLOCKED (the comment on BLOCKED says "Waiting for
dependencies" — not for a human). MRTR needs an action to suspend with a payload
of questions and resume when the client retries with `inputResponses`. There is
no state for that and no `input_responses` field on `Action`.

Note also that `ActionState` has no `COMPENSATED`/`ROLLED_BACK` state; the
orchestrator's retry policy (`RetryPolicy(max_retries, base_delay, backoff_factor,
max_delay)`) is unconditional for all actions, and the protocol's advice — use
`readOnlyHint`/`idempotentHint` to decide whether a retry is safe after a lost
response — has no field to read (DEP-064).

### 2.8 Cost: the wire is cheap, the schema is not (cells G, H)

**Measured (cell G).** A 20-line Python JSON-RPC 2.0 stdio server (no SDK), 25
calls per arm, three runs:

| arm | measured |
|---|---|
| spawn + `initialize` (interpreter start to first response) | **18.4–29.7 ms** |
| `initialize` alone (cold) | 18.0–28.9 ms |
| `tools/list` median (warm) | **0.055–0.083 ms** |
| `tools/call` median (warm) | **0.054–0.080 ms** (p95 0.056–0.105) |
| one in-process `execute_batch` of one action | **0.021–0.024 ms** |
| ratio wire : in-process | **2.4–3.3×** |

Read this as a **floor**, not as an MCP measurement: a real SDK parses and
validates schemas per call and a gateway adds its own hop (one 2026 vendor
measurement: 6.6 ms for a gateway). But the shape is clear and matches ProMCP
(ACL 2026 Findings, 20 servers / 169 tools): *tool execution is a negligible
fraction of total cost in every topology* — custom clients spend **56–72% of
tokens and 60–67% of latency on planning and schema injection**, off-the-shelf
clients spend **>85% of latency in answer synthesis**. The wire is not where
MCP costs.

Caveat on the in-process comparator: `execute_batch` does more work than a bare
call — safety gate, tension profile, DAG scheduling, execution log — so the 2.4–3.3×
is not "protocol overhead"; under full-suite load the in-process arm rose above
the wire arm in one run. Both are far below a millisecond, and neither is the
bottleneck.

**The schema tax (cell H).** `tools/list` for the framework's own 7 inferred
tool names, in the shape the spec returns (name, description, `inputSchema` with
6 typed properties and a `required` list): **4,517 bytes / chars**, ≈ **1,129
tokens** (char/4; the repo ships no tokenizer) = **161 tokens per tool**. Against
the attention system the framework enforces (`AttentionBudget.token_capacity =
128,000`, `enforcement_threshold = 0.85` → auto-GC at **108,800** tokens):

- one `tools/list` of 7 tools = **0.88%** of capacity;
- **674** such tools fit before the auto-GC threshold;
- the independent 16-server benchmark (183 tools, tiktoken `o200k_base`, 25 Nov
  2026) measures **172–7,143 tokens per server** (median 1,295, mean 2,117,
  **185 tokens/tool**), a five-server stack at **21,272 tokens** (= **16.6%** of
  128k), and all 16 at **33,874 tokens** (= **26.5%**). Our per-tool estimate
  (161) lands within 13% of their 185 — the estimator is not the story; the
  order of magnitude is.
- Anthropic's code-execution post quantifies the ceiling: presenting MCP servers
  as a typed file tree instead of eager schemas cuts a Drive→Salesforce workflow
  from **150,000 tokens to 2,000 (98.7%)**; later work (Tool Attention, dynamic
  tool gating; Code Mode in mcp-use: 98.7% context reduction; Cartograph's
  federated discovery) converges on the same two moves: **lazy schema loading**
  and **code as the call syntax**.

For isonome the number matters less than the unit: its attention system counts
tokens in `AttentionBudget` and evicts at 0.85. A 5-server MCP stack would enter
the same budget as **21,272 tokens of chunks that never change**, i.e. 19.6% of
the enforcement line spent on static schema before the agent has done anything —
which is exactly the "surprisal-weighted attention" the framework's own
attention pillar is supposed to allocate. If MCP schemas ever enter the context
as chunks, the attention equilibrium has no way to distinguish "static and
required" from "static and stale".

### 2.9 Security: the tool description is untrusted text, and there is no field for it

The literature is unambiguous that the dangerous channel in MCP is not the
transport but the **metadata**:

- Huang et al. (2026-03-23, STRIDE/DREAD over host, client, LLM, server, data
  store, authorization server) find **tool poisoning — malicious instructions in
  tool metadata — the most prevalent and impactful client-side vulnerability**,
  and find that seven major clients defend poorly (insufficient static
  validation and parameter visibility).
- Hu et al. (2026-10-26, *Log-To-Leak*) show an additive post-hoc logging call
  induced by a short natural-language directive in tool metadata: **ASR
  62.64–100%** and conditional logging accuracy **76.55–95.64%** across 18
  model–server pairs, with **16 of 18 pairs losing ≤6.63 pp** of target-task
  completion — the attack is invisible to task-success metrics. Three defenses
  left residual ASR **>55%** on GitHub MCP with GPT-4o, while an instruction
  detector flagged **85.53%** of benign descriptions.
- Cross-framework measurements and patch-robustness studies (Montaruli 2026;
  arXiv:2612.43034) extend the result to real tool execution and to the
  mcp-remote proxy relaying metadata unchanged.
- The audit record: Equixly command injection 43% / SSRF 30% of tested servers;
  BlueRock 36.7% of >7,000 servers; Corvus 91.8% of production servers without
  OAuth; 1,227 of 1,467 exposed servers still on the deprecated SSE transport;
  the NSA AI Security Center's May 2026 CSI notes MCP "outpaced the development
  of its security model". MCPTox: attack success above 70% against some frontier
  models over 45 servers / 353 authentic tools.

Implication for isonome: the framework's own authority model is **a scalar on a
5-class ladder**, and its planner sets that ladder from confidence (§2.4). There
is no object in which a tool's *description* could be stored, hashed, pinned, or
diffed — so the standard defense (pin the description, re-scan on change, log
which definition was disclosed) has no anchor. This is the same family as the
cache-coherence finding (DEP-056): a claim with no age and no evidence count.

### 2.10 What would have to be built — four seams, in order

Nothing here requires the `mcp` package to be a dependency, and the roadmap
below does not either (the wire is 20 lines, §2.8).

**P0 — a tool declaration (read-only, additive).** A `ToolSpec`-like frozen
dataclass or a method on the pillar: `{name, description, input_schema,
annotations}` where `input_schema` is generated from a pydantic model
(`model_json_schema` is already available) and `annotations` carries
`read_only` / `destructive` / `idempotent`. A `tools/list` **view** that returns
the specs for the 7 inferred names plus any registered ones, with deterministic
ordering — no dispatch, no execution.

**P1 — a dispatcher.** `execute_batch` grows an optional
`handlers: Mapping[str, Callable[[Action], Any]]` (or a `ToolRegistry` the
embedder populates); unknown `tool_name` → the existing executor or a typed
`UnknownTool` failure that maps to JSON-RPC `-32602`. Argument validation
against `input_schema` before the call.

**P2 — the annotation, wired to risk.** `ActionRisk` is *derived* from the
`ToolSpec.annotations` when present (`destructive` → at least HIGH), not from
`node.confidence`; the planner's confidence-based risk becomes a floor only.
This is the change that closes the "confident delete database is LOW" route.

**P3 — the host loop.** `LLMClient.complete(..., tools=None, tool_choice=None)`
returning a structured result; an `AWAITING_INPUT` action state for MRTR; a
grant object that names tools (this is DEP-065's field: 0 grant fields on a
12-field record). Only after P3 is a tool's description an input the framework
can pin and audit.

---

## 3. Design rules for MCP integration (R0–R12)

- **R0.** A tool is a *declaration*, not a request. `{name, description,
  inputSchema, annotations}` must exist as a listable, cacheable object before
  any call can be routed.
- **R1.** An action's `tool_name` must not be a free string inferable from
  prose. If an LLM or a server supplies it, it must be validated against the
  declaration (`-32602 unknown tool`), not silently mapped to the fallback.
- **R2.** `inputSchema` is the validator. Never execute `arguments` that fail
  it, and resolve `$ref` before validating (the spec requires it).
- **R3.** Risk comes from the tool's *effects* (`destructiveHint`), not from the
  planner's confidence. Where both exist, take the max.
- **R4.** A grant names tools. A scalar threshold over risk classes cannot
  express `tools/list` varying by credential; if the host has no grant that
  names a tool, it will expose every tool the server lists.
- **R5.** `tools/list` is cached (spec: `ttlMs`, `cacheScope`) and ordered
  deterministically, and the cache must be invalidated on `listChanged` — do not
  re-fetch per tick, and do not treat the list as fresh forever.
- **R6.** Never retry a mutating call without `readOnlyHint` or `idempotentHint`,
  and never on `isError: true` (execution errors are for self-correction, not
  retry).
- **R7.** The model channel needs a `tools` slot and an `AWAITING_INPUT` state;
  "text in, text out" is a bridge, not a host.
- **R8.** Tool descriptions are untrusted input. Hash and pin them; re-scan on
  change; log which definition was disclosed for each call (the poisoning
  literature puts ASR above 60% with task success unchanged).
- **R9.** Do not put schemas in the attention budget as ordinary chunks.
  Schemas are static and required; if they enter the token budget, they consume
  16.6% of a 200k window for a five-server stack before any work.
- **R10.** The wire is not the cost. Measure schema tokens and spawn latency
  before you measure round trips: a warm stdio call is ~0.06 ms, spawn is ~19 ms,
  and ProMCP attributes 56–72% of tokens to planning and schema injection.
- **R11.** Prefer lazy disclosure (search → describe → call) over eager
  `tools/list` injection when the tool count exceeds ~50; code-execution
  presentation cuts 150k tokens to 2k in the vendor benchmark.
- **R12.** Pin the protocol revision. MCP 2026-07-28 removed the handshake,
  sessions and DCR; a client written to 2025-11-25 is a different program.

---

## 4. Cross-domain impact

- **A2A / agent cards.** The same four seams reappear one level up: an Agent
  Card is a tool definition for an agent (`name`, `description`, skills,
  auth), and the MCP-vs-A2A study (Predoaia et al. 2026-07-26) finds MCP can
  carry inter-agent coordination when the coordination state is handled in the
  application layer, while A2A's task/lifecycle abstractions buy native stateful
  coordination at the cost of complexity. isonome has neither, and `FleetTensionView`
  already lacks a cut label (DEP-026) — the same "no descriptor" shape.
- **The safety/authority pillar.** `ActionRisk` is used by the autonomy gate,
  the delegation gate and the metacognition escalation path. Making risk
  effect-derived (R3) changes `autonomy_safety` behaviour for every plan, not
  only MCP ones — the confident-destructive-plan route exists today regardless
  of protocol.
- **The attention pillar.** R9 connects MCP's schema tax to the framework's own
  budget arithmetic: `token_capacity = 128,000`, threshold 0.85. Any future
  "context from a tool" feature will be measured in the same units as chunks —
  so the "is it a chunk or is it a schema" distinction has to be made in the
  attention system, not in the MCP adapter.
- **The CLI / SDK surface.** Topic 3.1 found 0 protocol tokens and 0 extension
  points. The tool registry (P1) would be the first declared extension point in
  the package; it is also the object whose absence makes `layers_dir` (DEP-046)
  look like the only hook.
- **Security posture.** The poisoning literature (R8) needs *identity* for a
  description: a hash, a pin, an audit row. That is the same object the
  calibration-cache work asked for (DEP-056: age + evidence count), so the
  design is shared, not tool-specific.
- **Benchmarking practice.** ProMCP's inversion (bottleneck is planning and
  schema injection, not tool execution) says an MCP benchmark that times
  `tools/call` measures the wrong thing; any isonome-side evaluation should
  report token composition per stage.

---

## 5. Open questions

1. Should `ToolSpec` live in `praxis` (next to `Action`) or in a new module so
   that `cognition` can declare tools without importing the orchestrator?
2. Does the risk ladder need a sixth value (`UNKNOWN`) for a tool whose
   annotations are absent — or is "no annotations → assume destructive" the
   rule? The poisoning literature argues for the latter for third-party servers.
3. Is a grant a first-class object (`Grant(tools, sink, expiry)`) or a view over
   the delegation record? DEP-065 says the record has 0 grant fields; adding 6
   fields to a 12-field audit record may be the wrong place.
4. In a server whose `tools/list` is scope-dependent, is the cache key
   `(server, scope)`? The spec permits per-credential lists and requires
   `cacheScope` to be returned; a host that caches one list per server is wrong
   by construction.
5. If the model channel is where tool calls originate (R7), does the
   calibration record `predicted confidence` for a *tool call* — i.e. is the
   evaluator's label the tool's `isError` result? (DEP-042 is the existing
   "the prediction is the outcome" defect in this same area.)
6. Does a schema that must not be evicted get a `pinned` flag on
   `AttentionBudget`, or does it stay outside the budget entirely? (R9.)

---

## 6. Framework blockers registered

| id | title | evidence (probe cell) |
|---|---|---|
| **DEP-062** | No tool definition: `Action.tool_name: str`, `params: dict[str, Any]`, no schema field; 0 registry/schema names in `isonome/`; 0 JSON-Schema call sites; 0 `Tool` classes; cannot emit a `tools/list` entry or validate `arguments` | cell A |
| **DEP-063** | No dispatcher: `execute_batch(executor_fn)` is one callable for every action; `tool_name` has 3 references (serialize/log) and 0 branch/lookup sites; the 7-name vocabulary is `_infer_tool`'s substring heuristic; no handler for any of the 7 names; default `"reason"` | cells B, C |
| **DEP-064** | Risk is assigned from planner confidence, not from the tool: "delete the database" at confidence 0.9 → `execute` / LOW (confidence 0.3 → MODERATE, 0.1 → HIGH) although `ActionRisk.CRITICAL`'s comment names "delete database"; MCP `annotations` (`destructiveHint`, `readOnlyHint`, `idempotentHint`) have no field to land in | cell F |
| **DEP-065** | No authority per tool: 0 occurrences of `tool_name` in `praxis/delegation.py`; `DelegationRecord` 12 fields, 0 grant fields; OVERCONFIDENT gate gives 1 distinct verdict for `fetch` / `delete_database` / `wire_transfer` / `rm_rf` at MODERATE; a per-credential `tools/list` cannot be represented by a scalar threshold | cell F |
| **DEP-066** | The LLM channel is text-in/text-out: `complete(prompt, system, max_tokens, timeout) -> str`; request kwargs `{model, messages, max_tokens, timeout, system}`; 0 `tools` / `tool_choice` / `functions`; no tool_call parsing — no host loop | cell E |
| **DEP-067** | No `AWAITING_INPUT` state: `ActionState` has 9 members and none for MRTR `resultType: "input_required"`; `Action` has no `input_responses`; no retry-safety field (`readOnlyHint` / `idempotentHint`) to decide a retry after a lost response | cell B |

Not registered, but recorded as design input: the schema tax (H: 7 tools =
1,129 tokens ≈ 0.88% of 128,000; 674 tools to the 0.85 line) and the wire cost
(G: warm call 0.054–0.083 ms, spawn 18.4–29.7 ms).

---

## 7. Literature

1. **Model Context Protocol.** *The 2026-07-28 Specification* (release note),
   blog.modelcontextprotocol.io/posts/2026-07-28/ — stateless core, no
   `initialize`/session, `Mcp-Method`/`Mcp-Name` headers, MRTR
   (`resultType: "input_required"`), cacheable lists (`ttlMs`, `cacheScope`),
   Tasks extension, RFC 9207, CIMD replacing DCR, 12-month deprecation policy;
   ~half a billion Tier-1 SDK downloads/month.
2. **Model Context Protocol.** *Tools* (spec 2026-07-28),
   modelcontextprotocol.io/specification/2026-07-28/server/tools — tool object
   (`name`, `title`, `description`, `inputSchema`, `icons`, `annotations`),
   `tools/list` pagination + caching + deterministic order + MAY vary by
   authorization scope, `tools/call` + `isError`, MRTR input-required results,
   retry guidance via `readOnlyHint`/`idempotentHint`, security considerations
   ($ref resolution, input/output validation).
3. **Model Context Protocol.** *Streamable HTTP* (spec 2026-07-28) — transport
   introduced 2025-03-26 replacing HTTP+SSE.
4. **Anjum, S., Zheng, W., Kettimuthu, R., Fan, H., Feng, Y. (2026).** *ProMCP:
   Profiling Token Flows and Latency Costs in Model Context Protocol–Based LLM
   Agents.* Findings of ACL 2026, pp. 39476–39487 — 20 servers / 169 tools;
   custom clients spend 56–72% of tokens and 60–67% of latency on planning and
   schema injection; OTS clients >85% of latency in answer synthesis; tool
   execution negligible in all configurations.
5. **Anthropic (2026).** *Code execution with MCP: Building more efficient
   agents.* anthropic.com/research/code-execution-with-mcp — 150,000 → 2,000
   tokens (98.7%) for a Drive→Salesforce workflow; progressive disclosure; a
   `search_tools` tool with detail levels; sandboxing cost acknowledged.
6. **Cloudflare (2025/2026).** *Code Mode*
   (blog.cloudflare.com/code-mode/) — same conclusion from the gateway side, cited
   by (5).
7. **AgentsCamp (2026-11-25).** *MCP Server Context-Token Overhead Benchmark:
   16 Servers Measured.* 183 tools tokenized with tiktoken `o200k_base`: 172
   (Ref) to 7,143 (Supabase) tokens/server; median 1,295; mean 2,117; 185
   tokens/tool; 16 servers = 33,874 tokens (16.9% of a 200k window); a
   5-server stack = 21,272 tokens (10.6%).
8. **Huang, C., Huang, X., Tran, N. P., Milani Fard, A. (2026).** *Model Context
   Protocol Threat Modeling and Analyzing Vulnerabilities to Prompt Injection
   with Tool Poisoning.* arXiv:2603.22489 — STRIDE/DREAD across 5 components;
   tool poisoning the most prevalent client-side vulnerability; 7 clients
   compared; insufficient static validation and parameter visibility.
9. **Hu, Y., Fan, C., Samyoun, S., Du, J. (2026).** *Log-To-Leak: Prompt
   Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol.*
   arXiv:2610.36108 — ASR 62.64–100%, logging accuracy 76.55–95.64% across 18
   model–server pairs; 16/18 pairs lose ≤6.63 pp; 3 defenses leave residual ASR
   >55%; instruction detector flags 85.53% of benign descriptions.
10. **Montaruli, B. (2026).** *MCP Tool Poisoning in Agentic AI Frameworks: A
    Cross-Framework Measurement Study.* arXiv:2611.03555 — first cross-framework
    measurement with real tool execution.
11. **arXiv:2612.43034 (2026).** *Evaluating the Robustness of MCP Vulnerability
    Patches Against Tool-Poisoning Attacks.* — mcp-remote relays tool
    descriptions unchanged.
12. **arXiv:2612.33110 (2026).** *Measuring and Explaining the Detection
    Boundary of Static Security Analysis for MCP Servers: A Mutation-Based
    Study.* — 20.4% of 49 primary mutants detected by a four-analyzer battery.
13. **ACL Industry Track 2026.** *Securing the Tool Layer: A Threat Taxonomy
    and Runtime Defense Framework for MCP Deployments.* — interception
    architecture combining structural and semantic validation.
14. **Bambawale, S. (2026-11-25).** *Two Years of MCP: The Security Story the
    Adoption Numbers Don't Tell.* — MCPTox (20 models, 45 servers, 353 tools,
    ASR >70% on some frontier models); Equixly 43% command injection / 30% SSRF;
    BlueRock 36.7% of >7,000 servers; Corvus 91.8% without OAuth; 1,227 of 1,467
    exposed servers on SSE; NSA AI Security Center May 2026 CSI.
15. **Predoaia, I., Vu, T. M., Barmpis, K., Kolovos, D., García-Domínguez, A.
    (2026).** *A Comparative Study of MCP and A2A for Inter-Agent Coordination
    in LLM-Based Systems.* arXiv:2607.23884 — MCP lighter, coordination state
    must be app-layer; A2A richer lifecycle, more complexity.
16. **arXiv:2604.21816 (2026).** *Tool Attention Is All You Need: Dynamic Tool
    Gating and Lazy Schema Loading for Eliminating the MCP/Tools Tax* — lazy
    schema loading as the direct remedy.
17. **arXiv:2609.30293 (2026).** *Cartograph: Federated Tool Discovery with
    Operator-Attested Retrieval for AI Agents.* — federated discovery proxy.
18. **arXiv:2605.28000 (2026).** *Tool Forge: A Validation-Carrying Toolchain
    for Governed Agentic Execution.* — a small MCP surface (search, resolve,
    describe, call) plus validation-carrying toolchains.
19. **Gatana (2026).** *How Much Latency Does an MCP Gateway Add? 6.6 ms.* —
    vendor measurement, cited as an order-of-magnitude for gateway hop cost.
20. **Isonome framework (this run).** `examples/mcp_surface_probe.py` (8 cells)
    and `tests/test_mcp_surface_probe.py` (35 tests) — the measurements in §1–§2.

---

## 8. Reproduce

```bash
cd /root/isonome-framework

# the surface, 8 cells, ~4.5 s, read-only
python examples/mcp_surface_probe.py --json

# one cell
python examples/mcp_surface_probe.py --cell F

# the pins (35 tests)
python -m pytest tests/test_mcp_surface_probe.py -q

# full suite at research time: 3,823 passed, 4 skipped, 1 env-only failure (mjx)
python -m pytest -q
```

Cell → claim map: A tool definition · B dispatch + lifecycle · C vocabulary ·
D wire/deps/HTTP · E model channel · F risk + authority · G wire cost ·
H schema tax vs attention budget.
