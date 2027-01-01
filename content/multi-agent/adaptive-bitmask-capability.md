# Adaptive Bitmask Implementations: a mask over nouns cannot carry a grant

**Status**: researched 2027-01-01 (cron role C, topic 2.4)
**Category**: multi-agent / security / access control
**Quality**: 4/5
**Publishability**: ★☆☆ (engineering note) — the generalisable claim (§3.4, "an
authority model that is a scalar threshold over risk classes cannot state a
grant, and a bitmask over tools cannot state scope; ship the three-part scope")
is workshop-grade; the rest is a measurement of one framework
**Contribution**: ◆◆◇ (five measured cells; three read-only contracts; two
reachability defects in the delegation channel)
**Framework blockers registered**: DEP-038 (delegation reachable set is empty
under the default tension profile), DEP-039 (the delegation record describes the
decision procedure, not the grant), DEP-040 (threshold adaptation reads no
outcome scope — evidence collected at a risk class the gate never delegates
moves authority in another)
**Probe**: `examples/authority_bitmask_probe.py` (7 cells, ~2 s);
`tests/test_authority_bitmask_probe.py` (25 tests)

---

## 1. Summary

The topic asks for *dynamic permission/capability bitmasks that evolve based on
agent trust scores and task context*. Three things are supposed to compose: a
**bitmask** (the representation), a **trust score** (the driver), and **task
context** (the modulator). Measured against the 2026 agent-authorization
literature and against the framework's own authority surfaces
(`examples/authority_bitmask_probe.py`), each of the three is the wrong shape
for what it is being asked to do, and the composition is the interesting part:

| Question | Literature answer | What isonome has (measured) |
|---|---|---|
| Is authority a set of bits over a closed roster? | No — the field converged on **effect contracts**: authority is over *effects* (operation × label × sink × purpose × depth), not over tool names (AGAC; DelegateGuard; ToolFence) | **No capability surface at all**: 0 permission/capability/trust/mask/grant names over 8 authority classes; the only scope is `SubAgentSlot.dof_slice`, a joint-index slice. Tool names come from a 7-literal substring heuristic (`_infer_tool`) with an open payload path (default `"unknown"`) → 35 cells (7 tools × 5 risk classes) |
| How many policies can the representation state? | A mask over 4 cells states 16 policies; the ceiling is what you audit | **4** (`DDDD`, `EDDD`, `EEDD`, `EEED`) — one scalar threshold over risk. The gate is **tool-blind**: all 7 tools produce the same 4-symbol policy. A tool × risk mask would need 28 bits (10^8.43 states) |
| May a trust score *widen* authority? | No — monotonic attenuation is the invariant (macaroons, CAPMAS −99.5% privileges); trust gates grants at *capability-specific* thresholds, weakest-link, and revocation must cascade | Trust is not an input at all; the one adaptive knobs is `_adapt_threshold` (DEP-030 fixed) which now **tightens** on high accuracy — the correct direction, but see next row |
| Is the evidence scoped to what it licenses? | Grants are task- and purpose-scoped; a score earned on one thing does not license another | **No**: 20 successful outcomes at risk **LOW** — a class this gate *never delegates* (EXECUTE at threshold 2.0) — raise the threshold 2.0 → **2.856492** and flip **MODERATE** from DELEGATE to EXECUTE. `_adapt_threshold` reads no outcome scope; `DelegationOutcome.delegated_mode` is carried and never consulted |
| Can a delegation be narrowed, depth-bounded, revoked? | All three are the primitives (attenuate, depth bound, reference monitor + cascading revocation) | **None**: `DelegationRecord` has 12 fields and **0** describing the grant (no tool, no sink, no expiry, no depth); 0 `depth` tokens in `delegation.py`; the gate is consulted **once** (phase 1.7) and never re-checked at execution; a delegated action becomes `BLOCKED` and nothing executes it — no delegatee exists |
| Is the authority reachable? | A gate nobody can reach is not a control | **0 of 35** (tool × risk) cells can be delegated under the default tension profile: the risk gate (τ = 0.3) blocks everything ≥ MODERATE before phase 1.7 sees it, and the delegation gate (threshold 2.0) never delegates LOW. Reachable set is empty at default; `[MODERATE]` at neutral or autonomous(0.4); `[LOW]` via a critical metacognitive profile (7 cells) |
| Is a mask cheap enough? | Cost is not the constraint | `(mask & need) == need` **0.037 µs** vs `gate.check()` **8.54 µs** — 232× cheaper. The reason not to use a mask is expressiveness, not cost |

The single design sentence the literature and the measurements both support:
**a bitmask is a *ceiling*, not a *grant*.** In every shipped implementation
that adapts permissions to trust, the trust score never touches a bit — it
*selects a level* from a short, pre-written ladder (AWS: T1–T4), and the level's
permission table plus a static forbid set are what is enforced, deny-by-default,
outside the agent. What the framework lacks is not bits: it is a *grant object*
(`tools × max_risk × depth × expiry`) and one owner for the decision. The three
blockers registered here are all read-side or additive: the reachable-set
finding (DEP-038), the record-without-a-grant finding (DEP-039), and the
evidence-scope finding (DEP-040).

---

## 2. What the framework's authority actually is — measured

### 2.1 Three gates in series, one of which is enabled

A tick's action batch passes three decisions before anything executes
(`isonome/praxis/orchestrator.py::execute_batch`):

```
phase 1     risk gate        tau = 0.5 + 0.5 * autonomy_safety        blocked if risk/4 > tau
phase 1.5   confidence gate  theta = clip(0.7 - 0.2*autonomy, .3,.95)  blocked if calibrated < theta
phase 1.7   delegation gate  decision = gate.check(action)             DELEGATE -> BLOCKED
phase 2.5   verify depth     omega from ECE                             how much validation
phase 3     execute          executor_fn(action)                        no check of anything
```

The default tension profile is `autonomy_safety = -0.4` → **τ = 0.3**. Risk is
mapped as `risk/4`: TRIVIAL 0.00, LOW 0.25, MODERATE 0.50, HIGH 0.75,
CRITICAL 1.00. So at default every action at MODERATE or above is blocked by
phase 1 — before the delegation gate is consulted at all, because phase 1.7
skips ids already in `blocked_ids`.

### 2.2 There is no capability vocabulary (cell A)

Scanning `dir()` / dataclass fields of the eight authority-bearing surfaces
(`Action`, `DelegationRecord`, `DelegationOutcome`, `DelegationGate`,
`SubAgentSlot`, `Coordinator`, `SafetyGovernor`, `ActionOrchestrator`) for
`(perm|capab|mask|grant|trust|authoriz|revok|principal|attenuat|scope|acl|role)`:

- **0 hits.** No permission, capability, mask, trust, grant, revocation or
  principal field exists on any of them.
- **1 scope-like hit**: `SubAgentSlot.dof_slice` — the only object-level scope in
  the framework is physical (which joint indices a sub-agent's command vector
  may write). Authority is scoped over actuators and never over effects.
- `Action` carries `tool_name`, `risk`, `params`, `preconditions`, `tags`,
  `metadata` — `tool_name` is `repr=True` but **never read by the executor**:
  `_execute_single` calls `executor_fn(action)` and the callback decides
  everything. 0 `register_tool` / `tool_registry` / `TOOL_REGISTRY` symbols.

### 2.3 The roster is a substring heuristic, and it is open at the payload end (cell A)

The only producer of tool names in the framework is
`RecursiveReasoningEngine._infer_tool(description)`:

```python
if "read" in d or "fetch" in d or "get " in d:   return "fetch"
elif "write" in d or "create" in d or "save" in d: return "write"
...
return "execute"          # default, also the answer for "delete the database"
```

Measured: 24 representative descriptions → **7 distinct names**
(`analyze, execute, fetch, report, search, validate, write`); `"delete the
database"` maps to `execute` — the same bit as `"run the script"`. The praxis
payload path is open (`payload.get("tool_name", "unknown")`), so the effective
roster is the 7 heuristic names plus `"unknown"` plus any string a caller
supplies. **A bitmask over an open, unnormalised roster has no stable bit
assignment**; the addressable grid today is 7 × 5 = **35 cells**, and one of the
seven names (`execute`) absorbs every verb the heuristic does not recognise —
which is precisely the class of action where a capability would matter.

---

## 3. The bitmask, taken seriously

### 3.1 What a bitmask is, and what it is not

A permission bitmask is a subset of a **closed, ordered-free** set: `S ⊆ C`,
`|C| = k` bits, each independent. Linux capability sets are the canonical
instance: 64 bits, one per capability, with `CAP_LAST_CAP` at 40 today
(41 defined). Windows access masks are 32 bits. The properties that make masks
attractive in a kernel are exactly the properties that make them wrong for agent
authority:

1. **A bit has no argument.** `CAP_NET_BIND_SERVICE` does not say *which* port;
   the object-level decision is made elsewhere (LSM, seccomp, the file's
   capabilities).
2. **A bit has no time.** Expiry, single-use, and revocation are not expressible
   in the mask; they live in the credential's *envelope* (macaroon caveats,
   short-lived tokens, execution-count revocation).
3. **A bit has no lineage.** Whether this authority was *narrowed* from a parent
   or minted fresh is not in the value. Every capability system that has both
   delegation and confinement puts lineage outside the mask (macaroons hash-chain
   the caveats; Biscuit signs the whole chain; DelegateGuard walks ancestors to
   check revocation).

### 3.2 What the 2026 literature converged on — authority is over effects

Not one of the agent-authorization systems reviewed asserts authority over tool
*names*:

- **AGAC** (Wei & Xiong 2026) states the requirement directly: "authority is a
  task-scoped set of **effects** rather than a list of tool permissions", with
  five control planes (grant, plan, delegation, flow, state) and five results
  under explicit hypotheses: *delegation only attenuates; data cannot widen
  authority; mediation over effect contracts is sound; atomic reservations
  preserve shared limits under concurrency; label-preserving composition loses
  no restriction across enforcement points*. Its first fracture (F1) is exactly
  the framework's `_infer_tool` situation: **the request set is authored, not
  specified** — the agent writes the program it is then authorized under.
- **DelegateGuard** (Tran-Truong et al. 2026) constructs a grant over
  `purpose × labels × operations × sinks × delegation depth`, converts the
  user's authorization into a root grant, and makes delegation a narrowing
  predicate. Reported: blocks ungranted-sink exfiltration, authority
  amplification, revocation replay, purpose gaming and intra-tool label
  violations; two open models proposed attacker-goal actions on 42/45 and 44/45
  injected traces — **all blocked at execution**; a 90-run multi-turn study cut
  leakage 0.844 → 0.20 with full task completion at microsecond per-decision
  overhead.
- **CAPMAS** (Veski, Guerraoui & Froelicher 2026) splits *scoping* from
  *delegation*: a contrastive-learning semantic pipeline maps a natural-language
  query to a bounded privilege set (91% retrieval on 3,100 enterprise endpoints,
  17 ms), then Macaroons attenuate it offline — **−99.5% unnecessary privileges**
  versus propagating the user's full set, 30× faster delegation than OAuth 2.0
  Token Exchange (RFC 8693), half the network calls.
- **ToolFence** (2026) calls the unit a *capability*: "the abstract shape of an
  authorized action — a tool, its effect class, and the provenance constraints".
  **CapScope** (Bouras 2026) restricts tool use at the harness layer "without
  requiring the model to identify malicious text". **AgentCap** (2026)
  externalises the decision from the model and mediates every tool invocation
  through an MCP wrapper, issuing short-lived grants.
- **Trust-Gated Capability Control** (Nipu et al. 2026) supplies the one
  mechanism this topic actually asked for: grants are issued only when a
  composite trust score *and* the relevant prerequisite layers clear
  **capability-specific** thresholds. Three parts make it work: a cross-layer
  synergy operator whose `p → −∞` limit recovers the **weakest-link** rule, a
  no-regret (Hedge) estimator that shifts layer weights toward whichever layer
  is currently failing, and revocation with bounded latency when a prerequisite
  layer degrades. Its motivating result is the **Trust–Vulnerability Paradox**
  (Xu, Qi et al. 2025, arXiv:2510.18563): raising a *scalar* trust level
  monotonically increases over-exposure and authorization drift.

Read together: the field's answer to "adaptive bitmask" is *an effect contract
with an explicit attenuation predicate and a revocation path* — and the bitmask,
where it appears, is the **ceiling** (which capabilities this role may ever
hold), never the live grant.

### 3.3 What a bitmask cannot say — five unstatable propositions

Given a mask over the framework's own roster (7 tools), these five sentences
about a grant are not expressible:

| Sentence | Why a tool mask cannot carry it |
|---|---|
| "may `write` **this** report, not that one" | needs object scope (AGAC's *effect contract*; DelegateGuard's *sinks*; capabilities' designation+authority) |
| "may `execute` a read-only operation" | needs an effect class, which is not a property of the tool name (`execute` is the framework's default for everything unrecognised) |
| "may delegate this once, not again" | needs depth — 0 `depth` tokens in `delegation.py` |
| "may do it until tick 40" | needs expiry; `DelegationRecord` has a `timestamp` (when decided) and no expiry |
| "may do it because the parent still holds it" | needs lineage; the mask value is commutative, the delegation relation is not |

### 3.4 The expressiveness gap is 4 policies vs 16 vs 2^28 (cell B)

Measured on a real `DelegationGate` in OVERCONFIDENT mode (ECE 0.15,
`ece_threshold` 0.10), sweeping `overconfident_risk_threshold` over
`[1.0, 4.0]` in 0.01 steps and recording the decision over the four risk classes
that can delegate (LOW, MODERATE, HIGH, CRITICAL):

- **4 distinct policies**: `DDDD` (threshold at floor), `EDDD`, `EEDD`, `EEED`.
- A **mask over the same four cells** states 16.
- **Tool-blind**: all 7 tools × 4 risks produce the single vector `EDDD`; there
  is exactly **1** distinct per-tool policy. Authority is a function of the risk
  integer alone.
- A mask over the full grid (7 tools × 4 non-trivial risk classes) would need
  **28 bits** — 10^8.43 states, against the 4 the current representation can
  reach.

This is the honest framing of "should we add a bitmask": the framework's current
representation is *smaller* than a mask and *smaller than its own domain*. Before
a mask, the domain needs closing (§2.3) and the decision needs a second
dimension (§3.3). Neither is a security regression today: with 4 reachable
policies and no delegatee, the only thing at stake is auditability.

---

## 4. The trust score is the weaker input, not the mask

### 4.1 What a scalar trust score cannot carry

Three results, all pointing the same way:

1. **A scalar trust level is a vulnerability, not a defence.** The Trust–Vulnerability
   Paradox: (τ, scope, revocability) move together; raising τ monotonically
   raises over-exposure and authorization drift (Xu, Qi et al. 2025; used as
   premise by Nipu et al. 2026). AVS's production answer to this is a *floor*:
   "Safety is an independent floor, never averaged away by strong metrics". The
   composite must be weakest-link, not mean.
2. **Evidence must be per-capability.** Trust-Gated issues grants only when the
   score *and the relevant prerequisite layers* clear a **capability-specific**
   threshold — because a sleeper agent keeps behavioural trust high while a
   prerequisite layer (epistemic reliability) collapses. Measured in their
   simulation: composite trust stays within 0.007 of the analytic fixed point
   across 20,000 draws, and a compromised prerequisite triggers revocation within
   a few interactions.
3. **A scalar has no sample size.** Reputation systems separate estimate from
   evidence for this reason: the Beta reputation system carries `(α, β)` counts
   (Jøsang & Ismail 2002), subjective logic carries an opinion `(b, d, u)` with
   explicit *uncertainty*, and EigenTrust needs transitive weights *plus* a
   defence against Sybil collectives (Kamvar et al. 2003). `delegation_accuracy`
   in the framework is a single ratio over a 50-outcome window: "0.80 from 5
   outcomes" and "0.80 from 50" are the same number.

### 4.2 Evidence scope leakage (cell C) — the measured case

The question this topic really has to answer is not "which score" but **whose
evidence licenses which authority**. The framework already has a trust-like
adaptation (`_adapt_threshold`), so the question is measurable now.

Setup: an OVERCONFIDENT gate (ECE 0.15 > `ece_threshold` 0.10) with
`overconfident_risk_threshold = 2.0`, so its policy over (LOW, MODERATE, HIGH,
CRITICAL) is `EDDD`: LOW is **executed**, never delegated. Feed **20 successful
outcomes at risk LOW** (`DelegationOutcome(action_risk=1, actual_success=True,
feedback_to_calibrator=False)` so the mode stays OVERCONFIDENT).

Result:

```
threshold        2.0  →  2.856492      (= 2.0 × 1.02^18; adaptation starts at the 3rd outcome)
policy           EDDD →  EEDD          MODERATE flips DELEGATE → EXECUTE
risk classes flipped: [2]              a class where no evidence was collected
```

Two facts make this more than a technicality:

- **The outcomes could not have come from delegated actions.** LOW is below the
  threshold, so the gate EXECUTEs every LOW action; there is no delegation to
  observe. `record_outcome` accepts the outcome without checking that the action
  was delegated — the only validation is counting.
- **`delegated_mode` is carried and never consulted.** It appears 6 times in
  `delegation.py` (field, default, `to_dict`, `from_dict`) and **not at all** in
  `_adapt_threshold`. `adapt_reads_outcome_scope` is False for `action_risk`,
  `delegated_mode`, `action_id` and `tool`.

This is the same class of defect as DEP-030 (which was fixed in iteration-053:
`_adapt_threshold` used to move `ece_threshold`, the regime boundary, so 3
successes walked a MODERATE/EXECUTE gate into OVERCONFIDENT/DELEGATE). The
*knob* was fixed; the *evidence admission rule* was not. Any trust-driven mask
inherits this: a per-risk-class threshold adapted from pooled outcomes is a
single scalar in four hats.

### 4.3 What the framework's adaptation now does right

Worth recording, because it is the template: after DEP-030 the rule is
**trust tightens, it never widens**. High delegation accuracy (> 0.8) *raises*
the cutoff → fewer delegations; low accuracy (< 0.5) lowers it, floored at
LOW = 1.0, so the gate never closes entirely (a closed gate records no outcomes
and can never reopen); the ceiling is CRITICAL = 4.0, so a perfect stream narrows
without closing. That is the correct shape for a trust input under monotonic
attenuation: **evidence may remove authority; only a reviewed table may add it.**
The 2026 field agrees — AWS's ladder "promote slowly, demote immediately" and
its T1 floor, and Trust-Gated's "capability grants only when thresholds are
cleared" (a gate on the *grant*, not a widening of the mask).

---

## 5. Attenuation, depth, revocation — what isonome has (cell D)

### 5.1 The invariant

Monotonic attenuation: *a child capability can narrow any dimension but never add
authority its parent lacked* (DelegateGuard; CAPMAS's "monotonic privilege
reduction"; macaroons' caveats are append-only under a hash chain; AGAC's first
result). Attenuation is not a feature of the mask; it is a property of the
*operation that produces the child grant*, and it must be checked by something
outside the holder.

### 5.2 The record is a justification, not a grant

`DelegationRecord` has 12 fields:

```
action_id, action_description, action_risk (int 0-4), mode, decision, ece, bias,
reason, weak_dimensions, escalated, timestamp, weak_dimension_scores
```

- **0** describe the grant: no `tool_name` (not even the action's, which the
  `Action` does hold), no params, no sink, no expiry, no depth, no parent.
- **8** describe the decision procedure (`mode, decision, ece, bias, reason,
  weak_dimensions, escalated, weak_dimension_scores`). The record answers *why
  the gate fired*, not *what was permitted*.
- `action_description` is free text — it may contain a tool word, but it is not
  structured, not a roster member, and not checked.

So the audit trail for a delegated action cannot answer the only question an
audit asks: *what could the delegate have done?* That is DEP-039.

### 5.3 No attenuation, no depth, no re-check, no delegatee

- **0** `depth` tokens in `delegation.py`: "delegate once, not again" is
  unstatable (the recursive-MAS research direction 2.1 proposed a depth counter;
  it never landed in the gate).
- The gate is consulted at **1** call site (`phase 1.7`) and is **not re-checked
  at execution** (`recheck_at_execution: False`; 0 calls inside `_execute_single`).
  A grant that could change between decision and execution would not be seen —
  the "act after revocation" failure DelegateGuard's reference monitor exists to
  stop.
- A delegated action is set `BLOCKED`; the executor is **not** called
  (`executor_called_for_delegated: False`), and the only consumer of
  `DelegationDecision.DELEGATE` is the orchestrator marking it blocked
  (`consumers_of_DELEGATE_decision: 1`). **There is no delegatee.** The
  decision's entire effect is quarantine.

That is not a defect in itself — quarantining a poorly-calibrated agent's
high-risk action is a defensible safety posture, and it is what the gate was
built for. But it means "capability" has no holder: any bitmask a designer
added tomorrow would be issued to nobody, which is why §6's reachability
measurement matters more than the representation argument.

---

## 6. Reachability: two scalar gates in series (cells F, G)

Authority in this framework is the **conjunction** of two scalar thresholds in
series, and nobody has measured their intersection:

```
phase 1   risk gate:      pass iff risk/4 <= tau,  tau = 0.5 + 0.5 * autonomy_safety
phase 1.7 delegation:     DELEGATE iff risk >= overconfident_risk_threshold (2.0)
                          and not already blocked by phase 1
```

Measured over the 35-cell grid, one fresh orchestrator per risk class:

| tension profile | τ | reachable delegation classes | grid cells |
|---|---|---|---|
| default (`autonomy_safety = -0.4`) | 0.30 | **none** | **0 / 35** |
| neutral (`0.0`) | 0.50 | MODERATE only | 7 / 35 |
| autonomous (`0.4`) | 0.70 | MODERATE only | 7 / 35 |
| default + critical metacognitive profile | 0.30 | LOW only (effective threshold drops 2 → 1) | 7 / 35 |

Arithmetic the table implies (from `tau = 0.5 + 0.5a` and `blocked if risk/4 > tau`):
HIGH (q = 0.75) becomes reachable at `autonomy_safety ≥ 0.5`; CRITICAL (q = 1.0)
only at the axis ceiling `a = 1.0`. So the *default* configuration delegates
**nothing** (DEP-038); the only path to a delegated action in a default agent is
a **critical** metacognitive profile lowering the threshold to LOW — which is a
channel that was added for a different reason (DEP-003/iter-035) and is not
reachable without an attached probe.

Two consequences for any adaptive-mask design:

1. **Name the authority owner.** With two gates in series, "the mask" would be a
   third; the reachable set is the intersection of all three, and each gate's
   documentation currently describes its own condition as if it were the whole
   rule. A grant object should be produced by *one* decision that reads the other
   gates' verdicts as inputs, not by three independent booleans ANDed in an
   execution path.
2. **An unreachable control is indistinguishable from a broken one.** 0/35 at
   default is not visible anywhere in the framework: `stats['total_delegated']`
   stays 0 whether the gate is corrupt, absent, or simply never consulted. A
   reachable-set measurement is the cheapest acceptance test for any authority
   surface, and it is the one thing a mask would make *worse* to read (a mask has
   no "never reached" diagnostic — a threshold does).

---

## 7. What adaptive permission looks like when it ships

Observations, not recommendations — each is an implementation that exists and
what it reveals about the trust→permission link.

| System | Mechanism | What it reveals |
|---|---|---|
| **Linux capabilities** | 64-bit sets, 41 defined; a **bounding set** that can only be dropped from; `PR_SET_NO_NEW_PRIVS` (since 3.5) is a bit that **cannot be unset**, inherited across `fork`/`clone`/`execve`; seccomp filters, once installed, cannot be removed | The bits that *grant* are only half of a real mask. Systems that need confinement add **one-way bits** (monotone, irreversible) and a **ceiling** (bounding set). Adaptivity is expressed as irreversible narrowing, never as earned widening |
| **Windows access masks + MIC** | 32-bit access mask *plus* a Mandatory Integrity Level with a no-write-up rule | Where a scalar "level" is used it is **ordered** (a ladder), and it gates one direction (write-up denied). A bitmask alone could not express "this process may not write to a higher-integrity object" |
| **AWS IAM permissions boundary** | Effective permission = identity policy **∩** permissions boundary; the boundary "defines the maximum permissions … but does not grant permissions" | The shipped production pattern is exactly **two masks intersecting**: a static ceiling ∩ a dynamic set. Neither is adaptive; the *intersection* is the policy |
| **AWS "graduated autonomy"** | 5 weighted dimensions (accuracy 25, safety 20, consistency 20, compliance 20, efficiency 15) → 4 **tiers** T1 probation (0–40, read/list, two tools visible) … T4 autonomous (91–100, full, post-hoc audit); tier → Cedar policy with **forbid-wins**; "start every agent at T1. **Promote slowly, demote immediately**"; "Safety is an independent floor, never averaged away by strong metrics"; "deny by default, enforced outside the agent's process" | The most complete adaptive system in production uses **no bitmask at all**: trust selects a *tier*, the tier maps to a pre-written policy, and the policy is enforced by a deny-by-default PEP outside the agent. Trust never sets a bit. The ladder is short (4 levels) and the demotion rule is the opposite of the promotion rule |
| **Android auto-reset permissions**; **Chrome runtime host permissions**; **Deno permission prompts**; **iOS "limited" photo access** | Permission revocation by *disuse* (auto-reset after months unused); host permission granted at the moment of a **user gesture** (`activeTab`); per-run capability flags with prompts; user-selected gallery subset | The context signal that actually drives scoping is *the user's act at the moment of use*, not a trust score. Recency-of-use is the only trust-like signal that ships in the OSes, and it can only **remove** |
| **IETF draft-das-agentic-adaptive-authorization** | Dynamic trust outcomes `ALLOW / RESTRICT / ESCALATE`; the draft explicitly says it "does not define another general-purpose trust score" | Even the standards track declines to standardise the score and standardises only the three-valued outcome. The score is local; the outcome vocabulary is shared |
| **IETF draft-sato-soos-pt** (Progressive Trust) | Behavioural trust where "authority recommendations evolve in response to cryptographically verified evidence of actual performance" | The word is *recommendation*. Evidence moves a recommendation; a policy engine holds the authority |

Taken together: the shipping pattern is **score → tier → static policy → PEP
with deny-by-default**, with the score allowed to move the tier slowly upward
and immediately downward, and a floor (safety) that is never averaged. A bitmask
appears in exactly two roles: a **static ceiling** (bounding set / permissions
boundary) and a set of **irreversible narrowing bits** (no_new_privs, seccomp).

---

## 8. Design rules, ordered by evidence, cheapest first

R0. **Measure the reachable set before designing the representation.** Cell F
    says 0/35 under the default profile. A grant surface that is unreachable
    cannot be a security control; DEP-038 is the smallest thing to fix and it
    needs no new type (the report already counts `delegation_count`).

R1. **Do not add a bitmask.** Measured: a mask over the framework's own 4
    delegable risk classes states 16 policies against the current 4, but the
    domain it would index is an open roster (7 heuristic names + `unknown` +
    arbitrary payload strings) and the decision is tool-blind (1 distinct
    per-tool policy). Close the roster (a `frozenset` of known tools, canonical
    names, reject `"unknown"`) *before* any bit is assigned.

R2. **Ship a grant object, not a mask.** The minimum expressible grant is
    `GrantScope(tools: frozenset[str], max_risk: ActionRisk, depth: int,
    expires_tick: int | None, parent: str | None)`; a bitmask is the special case
    `depth=1, expires=None, tools=all-in-one-class`. `attenuate(parent, ...)` must
    return a scope that is a *subset* on every dimension (assert it, do not
    trust the caller), and `permits(scope, action, tick)` is the only predicate
    the executor consults.

R3. **Record the grant, not just the decision.** DEP-039: add `tool_name` (from
    the `Action`, already available) and a serialised `grant_scope` to
    `DelegationRecord`. The record then answers *what was permitted*; the eight
    decision-procedure fields stay as they are. Additive, old payloads readable.

R4. **Admit evidence by scope.** DEP-040: `_adapt_threshold` must ignore outcomes
    whose `action_risk` / `delegated_mode` is outside the set the gate actually
    delegates (or accept them only as a separate counter). The alternative —
    per-risk-class thresholds — is the same scalar in four hats; the measured
    leakage is one class flip per 20 outcomes.

R5. **The score may only tighten.** DEP-030's fix is the template and must stay:
    evidence raises the cutoff, a reviewed table sets the floor. A trust score
    never widens a mask; if widening is ever wanted, it is a *reviewed tier
    promotion* (AWS T1→T2), not an adaptive rule.

R6. **Weakest-link, not mean; sample size on the score.** Any composite trust
    must return `(score, n, weakest_dimension)`; the mean hides exactly the
    failing layer the sleeper-adversary result is about. The framework's
    `MetacognitiveProfile` already does the weakest-link part
    (`weak_dimension_scores`); it has no `n` per dimension in the summary.

R7. **Deny by default and enforce outside the holder.** isonome's executor is a
    Python callable the agent itself invokes; a grant check there is advisory in
    the same way a prompt is. The literature's answer is a reference monitor the
    holder cannot call into — for a framework, that means the check lives in the
    orchestration path (`_execute_single`) and the callback receives a *checked*
    action, not the check.

R8. **Expiry and re-check are one feature.** `expires_tick` is only meaningful if
    the predicate is evaluated at use time (`permits(scope, action, tick)`), not
    at decision time. Today the gate is consulted once and never again
    (`recheck_at_execution: False`).

Does-not-follow list (stated so a reader does not over-read the research):
this note does **not** recommend threads, sandboxing, a policy language, or a
trust score. It does not claim the current framework is insecure — with no
delegatee and no external effects beyond the caller's `executor_fn`, the exposed
surface is the caller's own. It claims the *representation* cannot carry a grant,
and that the two measured reachability defects are prerequisites for any such
change.

---

## 9. Cross-Domain Impact

| Framework surface | What this research changes / confirms |
|---|---|
| `praxis/delegation.py` — `DelegationGate` | The gate is a 4-policy scalar. DEP-039 (record the grant) and DEP-040 (admit evidence by scope) are both additive and neither touches the thresholds. The DEP-030 fix (iter-053) is confirmed as the right shape and is cited as R5 |
| `praxis/orchestrator.py` — three gates in series | DEP-038: the conjunction of phase 1 and phase 1.7 is empty at default — 0/35. The failure is structural (each gate documents its own condition), so the fix belongs in the reachable-set diagnostic, not in a threshold retune |
| `praxis/orchestrator.py::_execute_single` | 0 re-checks at execution; R7/R8 say the predicate belongs here, evaluated at use time |
| `cognition/reasoning.py::_infer_tool` | The 7-literal heuristic is the only roster. `"delete the database"` → `execute`; the default absorbs every unrecognised verb. Any roster work starts here (R1) |
| `core/coordination/coordinator.py` — `SubAgentSlot.dof_slice` | The one existing scope in the framework, and it is *physical* (a joint slice). A `GrantScope` over effects is its semantic complement; the merger's priority/weight fields are not a capability |
| `cognition/metacognition.py` — `MetacognitiveProfile` | Already carries the weakest-link structure (`weak_dimension_scores`, `severity`); missing per-dimension `n` (R6). Its critical-severity escalation is the only reachable delegation path at default (cell G) — so the *metacognitive* channel is now the operator of the delegation gate's only live path |
| DEP-011 / fleet coupling (direction 4) | If a fleet ever pools an authority (attention budget, fleet gate), the same two questions apply: who is the authority owner, and whose evidence licenses whose authority. Iteration-038 answered "no predictive value"; this adds *no authority surface exists to pool* (0 vocab hits) |
| DEP-017 / `AgentDescriptor` | The descriptor carries `flags` (2 bits today) and is the natural *ceiling* carrier (`AgentDescriptor.flags` is where an irreversible narrowing bit would go, e.g. `no_delegate`). Its 512 B ceiling is the constraint: a `GrantScope` of 7 tools × risk × depth × expiry fits in ~100 B, a 28-bit mask in 4 B — cost is not the constraint either way |
| Research direction 2.1 (recursive MAS) | Proposed a depth counter for recursion bounding. `depth` is 0 tokens in `delegation.py`: 2.1's proposal never reached the gate; DEP-039's `grant_scope` is where it should land |
| Research direction 4.1 (distributed contracts) | A cut labels logical time; a grant labels logical *authority*. Same defect shape: the payload carries the decision, not the object the decision refers to |
| vla-assist-governor / robotics | The `dof_slice` scope is a real capability on a real resource — the one place where "may write joints 4..11" is enforced by a merger. If governance ever needs semantic scopes, that is the existing pattern to extend (a slice is a capability with an empty-tools roster) |

### 9.1 The generalisable claim (for the write-up)

Two sentences, both falsifiable:

1. **A bitmask is a ceiling; a grant is a scope.** Every shipped adaptive
   permission system reviewed (Linux capabilities + bounding set + no_new_privs;
   AWS permissions boundary ∩ identity policy; AWS graduated autonomy T1–T4 with
   forbid-wins; Android auto-reset; Chrome runtime host permissions) uses bits
   only for a static ceiling or for irreversible narrowing, and uses a *short
   ordered ladder* plus a *pre-written policy* for the adaptive part. The trust
   score selects a tier; it never sets a bit. A design that lets a score set a
   bit has re-created the Trust–Vulnerability Paradox by construction.
2. **Adaptation without evidence scope is a single scalar in four hats.** A gate
   whose threshold is adapted from pooled outcomes, where the outcomes' risk
   class, mode, tool and delegation status are recorded and never read, will move
   authority in a class no evidence came from. Measured: 20 LOW-risk successes
   (a class the gate never delegates) flipped MODERATE from DELEGATE to EXECUTE
   (threshold 2.0 → 2.856492). The fix is an admission predicate, not a better
   score.

---

## 10. Open Questions

1. **Does a grant scope make the delegation gate reachable?** Cell F is a
   conjunction of two thresholds; a scope-based grant would be produced by one
   decision. Would the reachable set become non-empty by construction, or would
   the risk gate still dominate? Test: compute the reachable set from the
   predicate alone over the 35-cell grid at each profile.
2. **Is the tool-blind gate a bug or a feature?** A `DELETE`-class tool and a
   `fetch` tool are both `execute` at risk 2. If the roster closed at 7 names,
   would the gate be *safer* with per-tool authority, or would per-tool history
   make each threshold too thin to adapt (50-outcome window ÷ 7 tools)?
3. **What is the right `n` for a trust score?** The framework's probe has
   `MIN_SAMPLES = 10`; delegation needs 3 outcomes before adapting. Neither is
   empirically justified; the Beta reputation literature gives a principled
   `(α, β)`, but the mapping from "outcomes" to "evidence about *this* grant" is
   the open part.
4. **Should the record be the grant or the justification?** DEP-039 proposes
   adding the grant alongside the 8 decision fields. The alternative is two
   records (a decision log and a grant table). Which one scales with a fleet?
5. **Can `SubAgentSlot.dof_slice` be the prototype?** It is the only enforced
   scope; a `GrantScope` with `tools=frozenset()` and a slice is that object.
   Does a merger-enforced physical scope have the same failure modes (overlapping
   slices, negative slices) a semantic scope would?
6. **What does "revocation" mean when nothing is delegated?** The gate's only
   effect is quarantine. Until a delegatee exists, revocation is vacuous; the
   first real test of R7/R8 is whichever component first executes a delegated
   action.

---

## 11. Literature

Read at abstract level unless noted; the five primary 2026 agentic systems were
read to the mechanism description, the platform entries to their reference docs.

**Capability systems and access-control lineage**
1. Dennis, J. B., & Van Horn, E. C. (1966). *Programming Semantics for
   Multiprogrammed Computations.* Communications of the ACM 9(3), 143–155.
2. Saltzer, J. H., & Schroeder, M. D. (1975). *The Protection of Information in
   Computer Systems.* Proceedings of the IEEE 63(9), 1278–1308. (least privilege,
   complete mediation, fail-safe defaults)
3. Miller, M. S., Yee, K.-P., & Shapiro, J. S. (2003). *Capability Myths
   Demolished.* Technical Report SRL2003-02, Johns Hopkins University.
4. Miller, M. S. (2006). *Robust Composition: Towards a Unified Approach to
   Access Control and Concurrency Control.* PhD thesis, Johns Hopkins.
5. Sandhu, R. S., Coyne, E. J., Feinstein, H. L., & Youman, C. E. (1996).
   *Role-Based Access Control Models.* IEEE Computer 29(2), 38–47.
6. Park, J., & Sandhu, R. (2004). *The UCON_ABC Usage Control Model.* ACM
   TISSEC 7(1), 128–174.
7. Blaze, M., Feigenbaum, J., & Lacy, J. (1996). *Decentralized Trust
   Management.* IEEE S&P '96.
8. Klein, G., et al. (2009). *seL4: Formal Verification of an OS Kernel.* SOSP '09.
9. Watson, R. N. M., Anderson, J., Laurie, B., & Kennaway, K. (2010). *Capsicum:
   Practical Capabilities for UNIX.* USENIX Security '10.

**Attenuation, tokens, delegation chains**
10. Birgisson, A., Politz, J. G., Erlingsson, Ú., Taly, A., Vrable, M., &
    Lentczner, M. (2014). *Macaroons: Cookies with Contextual Caveats for
    Decentralized Authorization in the Cloud.* NDSS '14.
11. Biscuit authorization tokens (Clever Cloud / biscuitsec). Datalog
    policies over an offline-attenuable, public-key-verifiable token.
12. Hardt, D. (ed.) (2017). *The OAuth 2.0 Authorization Framework: Bearer Token
    Usage* — and RFC 8693 *OAuth 2.0 Token Exchange* (2020); RFC 9396 *OAuth 2.0
    Rich Authorization Requests* (2023).
13. Dawson, J., et al. (2026). *SADRA: Sound Capability-based Access Control
    System for Resource-Disaggregated Architectures.* arXiv:2609.31119.
    (capability model + object-capability references; cites 2609.06500's lineage)

**Trust scores and reputation**
14. Kamvar, S. D., Schlosser, M. T., & Garcia-Molina, H. (2003). *The EigenTrust
    Algorithm for Reputation Management in P2P Networks.* WWW '03.
15. Jøsang, A., & Ismail, R. (2002). *The Beta Reputation System.* Bled
    eConference.
16. Jøsang, A. (2016). *Subjective Logic: A Formalism for Reasoning Under
    Uncertainty.* Springer.
17. Xu, Z., Qi, M., Wu, S., Zhang, L., Wei, Q., He, H., & Li, N. (2025/2026).
    *The Trust Paradox in LLM-Based Multi-Agent Systems: When Collaboration
    Becomes a Security Vulnerability.* arXiv:2510.18563. (the Trust–Vulnerability
    Paradox: scalar τ, scope, revocability)

**Agentic authorization, 2026**
18. Wei, F., & Xiong, G. (2026). *Access Control for Agentic AI: From
    Permissions to Effects.* arXiv:2611.40914. (AGAC: five control planes, seven
    fractures, five results under explicit hypotheses; 55 systems mapped)
19. Nipu, M. M. H., Mitra, C., Nowshin, T. A., & Noumi, I. M. (2026).
    *Trust-Gated Capability Control: Breaking the Trust–Vulnerability Paradox in
    Multi-Agent LLM Systems.* arXiv:2610.07000. (cross-layer synergy operator,
    weakest-link limit, Hedge weights, capability-specific thresholds, bounded
    revocation latency; sleeper-adversary study, 20,000 draws)
20. Veski, R. M., Guerraoui, R., & Froelicher, D. (2026). *CAPMAS:
    Capability-Based Delegation of Privileges in Multi-Agent Systems.*
    arXiv:2609.06500. (semantic scoping + Macaroons; −99.5% privileges,
    30× vs RFC 8693, 17 ms / 91% on 3,100 endpoints)
21. Tran-Truong, P. T., Tran, H. V. N., Vo, K., & Truong, T.-M. (2026).
    *DelegateGuard: Purpose-Bound Capabilities for Delegated LLM Agent
    Workflows.* arXiv:2610.16005. (purpose × labels × operations × sinks × depth;
    cascading revocation; 42/45 and 44/45 injection traces blocked at execution;
    leakage 0.844 → 0.20)
22. Noyan, H. B. (2026). *Dynamic Capability Scoping for Enterprise AI Agents: A
    Synthetic Dataset and Three-Source Permission Architecture.*
    arXiv:2607.22445. (role ceiling ∩ task-context classifier ∩ prohibitions;
    "context-privilege mismatch")
23. Surapani, R. K., Kakitapelli, P. K. D., Morampudi, A., & Padi, P. (2026).
    *Authorization Architectures for Tool-Using AI Agents.* arXiv:2609.15906.
    (principal hierarchy human → deployer → orchestrator → sub-agent → endpoint;
    the tool invocation as the unit of analysis; seven structural requirements)
24. Bouras, D. S. (2026). *Authority Is Not a String: A Capability-Scoped
    Harness for Prompt-Injection-Resistant Coding Agents.* arXiv:2609.08371.
    (CapScope; harness-level tool restriction without classifying the text)
25. *ToolFence: Fine-Grained Authorization for Secure Tool-Using LLM Agents.*
    arXiv:2609.37196 (2026). (capability = tool + effect class + provenance)
26. *AgentCap: Capability-Based Runtime Authorization for Secure LLM Agent
    Execution.* arXiv:2611.00729 (2026). (externalised decision, MCP-mediated
    tool invocation, short-lived grants)
27. *Rethinking Access Control for AI Agents: Recent Advances and Open
    Challenges.* arXiv:2611.06764 (2026).
28. Yan, J., Chen, G., Meng, Y., & Zhu, H. (2026). *Governing AI Agent with
    Capability and Delegation Chain.* ACM CCS '26.
29. *Authorization Propagation in Multi-Agent AI Systems: Identity Governance as
    Infrastructure.* arXiv:2605.05440 (2026). (invocation-bound capability
    tokens, task-scoped envelopes, execution-count revocation)
30. *AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A.*
    arXiv:2603.24775 (2026). (Invocation-Bound Capability Tokens; append-only
    delegation chain)

**Standards and platform implementations (what ships)**
31. Das, S. (2026). *Adaptive Authorization for Agentic AI: Graduated and
    Escalated Execution Control for Critical Infrastructure.*
    IETF draft-das-agentic-adaptive-authorization-00. (ALLOW / RESTRICT /
    ESCALATE; explicitly declines to define another general trust score)
32. Sato, T. (2026). *Progressive Trust (PT): A Behavioural Trust Model for AI
    Agents.* IETF draft-sato-soos-pt-04. (authority *recommendations* evolve on
    cryptographically verified performance evidence)
33. AWS Architecture Blog (2026). *Closing the AI agent trust gap with graduated
    autonomy.* (5 weighted dimensions; T1–T4 tiers; Cedar forbid-wins; "promote
    slowly, demote immediately"; safety as an independent floor)
34. AWS Identity and Access Management docs. *Permissions boundaries for IAM
    entities* — effective permissions = identity-based policies ∩ boundary.
35. Linux man-pages. *capabilities(7)* (64-bit sets; bounding set drops only);
    Kernel docs. *No New Privileges Flag* (`no_new_privs` since 3.5, cannot be
    unset, inherited across fork/clone/execve); *seccomp(2)* (installed filters
    cannot be removed).
36. Microsoft Windows Internals / MIC documentation: access masks (32-bit) plus
    Mandatory Integrity Control with no-write-up.
37. Android developers. *Auto-reset permissions for unused apps*; Chrome
    developers. *Runtime host permissions / activeTab*; Deno.*Permissions*
    (`--allow-read=…`, prompt mode); Apple. *Limited photo library access.*

**Framework-internal (read and measured)**
38. isonome `praxis/delegation.py` (1090 lines), `praxis/orchestrator.py`
    (phases 1, 1.5, 1.7, 2.5, 3), `cognition/reasoning.py::_infer_tool`,
    `core/coordination/coordinator.py::SubAgentSlot`, `core/safety.py`.
39. DEP-030 (iteration-053) — `_adapt_threshold` moves the decision knob, not the
    regime boundary. The template for "trust tightens, never widens".
40. DEP-003 / iterations 034–037 — metacognitive probe, persistence, severity
    grading. Source of the critical-severity channel measured in cell G.
41. Research direction 2.1 (`content/multi-agent/recursive-mas-framework.md`) —
    the depth counter proposal that never reached the gate.
42. Research direction 4.1 (`content/systems/distributed-systems-architecture.md`)
    — the cut-label defect; same shape as a grant-without-a-grant here.

---

## 12. Reproduce

```bash
python examples/authority_bitmask_probe.py            # 7 cells, ~2 s
python examples/authority_bitmask_probe.py --json     # the numbers above
python examples/authority_bitmask_probe.py --cell C   # one cell
python -m pytest tests/test_authority_bitmask_probe.py -q   # 25 passed
```

Measured 2027-01-01 on the cron sandbox (Python 3.11.15). Probe cells take ~2 s
in total (cell A reads three package sources, cell F/G run 5 orchestrators
each). Full-suite status and ruff are recorded in the session summary of
`knowledge-bank.md`.

Nothing here changes a controller: the probe is read-only, the 25 tests pin
reads, and all three registered blockers (DEP-038/039/040) are read-side or
additive (one diagnostic, one extra record field, one admission predicate).
