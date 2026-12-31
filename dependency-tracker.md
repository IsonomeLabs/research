# Dependency Tracker

Tracks what's blocked and what it's waiting for.

## Active Blockers

*No active blockers.*

## Resolved Blockers

### ### DEP-001: [short title] — YYYY-MM-DD
- **Blocking**: [which agent]
- **Waiting for**: [research topic slug or external input]
- **Since**: YYYY-MM-DD
- **Urgency**: critical | high | medium
- **Research status**: queued | in-progress (by which cron) | complete
- **Resolution**: [empty until resolved]
-->

## Resolved Blockers

<!-- Move here when research completes -->

## Resolved Blockers (newest first)

### DEP-011: No fleet-level equilibrium surface — RESOLVED 2026-12-31 (iteration-038, phase 1 of 4)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-038)
- **Change**: `isonome/equilibrium/fleet.py` — frozen read-only `FleetTensionView` over N `TensionSnapshot`s (re-exported from `isonome.equilibrium`). Keeps medium saturation Ω (`mean|dev|/envelope`, unsigned, `saturation_exceeded`), signed `fleet_deviation`, and per-agent `offsets` (carried, never averaged) separate; `weighted_deviation()` weights a caller-selected axis subset and flags `plain_mean_equivalent` when weights are uniform; `aged()` drops stale peers; `reciprocal()` reports duplicate/unidentified agents; `summary()` reports a relative stress verdict (mean→worst gap, worst-agent attribution); `coupled_drive()` computes own + w·fleet but is never applied. `coupling_w = 0.0` default → no behaviour change.
- **Exit question answered NO** (`examples/fleet_view_probe.py`, 4 seeds × 200 ticks × 3 agents, independent vs common-mode feedback): the fleet worst-agent pick is the same agent as argmin `EquilibriumHealthScore` on 100% of the 1,394 scored windows, and both are anti-predictive for "agent with most sign reversals in the next 5 ticks" (0.202/0.213 vs 0.333 chance); the *calmest* agent (0.484/0.495) and previous-window top oscillator (0.434/0.521) both beat chance. Mean reversion dominates — no evidence for phase-3 coupling or for shareable axis structure that predicts the next oscillator.
- **Tests**: 71 new in `tests/test_fleet_tension_view.py` (incl. dashboard cross-surface agreement on mean_position/spread/mean_deviation/worst_agent and lockstep trajectory equivalence); full suite 2430 passed, 4 skipped, 2 pre-existing env-only mujoco failures.
- **Still open (phase 2+)**: shared attention-budget pool as common stomach; fleet gate; any coupled drive. None justified by evidence until a regime exists where a fleet aggregate beats `health_score`. Untested: task-driven regime rather than synthetic feedback; alternative aggregates (spread, Ω) vs health without drift information.

### DEP-010: CognitionPillar.serialize() drops the metacognition probe window — RESOLVED 2026-12-31 (iteration-037)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-037)
- **Change**: `CognitionPillar.serialize()` now embeds `"metacognition": self.metacognition.to_dict()`; `restore()` rebuilds the probe via `MetacognitiveProbe.from_dict()` from a window-shaped payload only (rejects `dimensions`-shaped summaries, tolerates malformed/non-dict payloads → empty probe + warning), and `IsonomeAgent.from_dict()` calls `_sync_metacognitive_profile()` before returning so the gate is warm pre-tick.
- **Verified live**: agent with 20 trials (severity `critical`) → `to_dict` → `from_dict` → trials 20 / boundary 20 / profile identical / gate profile attached / severity `critical`; dashboard `pillar_serialize_includes_probe` now `True`, `round_trip_ok` `True`. Old pre-037 payload: 0 trials, severity `none` (behaviour unchanged).
- **Tests**: 22 new in `tests/test_cognition_metacognition_snapshot.py`; full suite 2349 passed, 1 env-only mujoco failure.
- **Still open**: DEP-003's hard half (ECE → belief-state `trace(Σ_t)`) is untouched; payload grows by the window (~5.6 KB at 36 trials).

## Stale Resolution Queue

<!-- Items that were resolved but the improvement cron hasn't acted on yet.
     The improvement cron MUST clear this queue before going SILENT. -->

## Active Blockers

### ### DEP-004: ReflectionPillar (Fourth Pillar) Extraction — 2026-06-14
- **Blocking**: isonome-improvement agent (formalizing four-chamber architecture)
- **Waiting for**: Quadcameral architecture research (theory + integration roadmap)
- **Since**: 2026-06-14
- **Urgency**: medium
- **Research status**: complete (content/multi-agent/quadcameral-reflexive-architecture.md) — unified theory + 5-phase integration roadmap
- **Resolution**: Pending implementation decision by framework team

### ### DEP-005: Global Workspace Broadcast Mechanism — 2026-06-14
- **Blocking**: isonome-improvement agent (cross-pillar communication upgrade)
- **Waiting for**: Broadcast-based inter-pillar communication design (Global Workspace Theory mapping)
- **Since**: 2026-06-14
- **Urgency**: low
- **Research status**: complete (content/multi-agent/quadcameral-reflexive-architecture.md — Section 3.3)
- **Resolution**: Pending implementation decision by framework team

### ### DEP-006: EVOC Meta-Reasoning for Deliberation Stopping — 2026-06-14
- **Blocking**: isonome-improvement agent (deliberation budget control)
- **Waiting for**: Expected Value of Computation formalism for LLM deliberation stopping criterion
- **Since**: 2026-06-14
- **Urgency**: low
- **Research status**: complete (content/multi-agent/quadcameral-reflexive-architecture.md — Section 2.6)
- **Resolution**: Pending implementation decision by framework team

### ### DEP-002: Predictive-SSM Architecture Implementation — 2026-06-07
- **Blocking**: isonome-improvement agent (JEPALayer upgrade to SSM+JEPA)
- **Waiting for**: Mamba/SSM temporal backbone integration research (architecture spec + training recipe)
- **Since**: 2026-06-07
- **Urgency**: medium
- **Research status**: complete (content/robotics/non-transformer-architectures-robotics.md) — architecture proposed, implementation pending
- **Resolution**: Pending implementation decision by framework team

### ### DEP-003 (progress 2026-12-31): Belief-State Calibration for DelegationGate — 2026-06-07
- **Progress (improvement cron, iteration-036)**: closed both consumer-flagged gaps on iter-035. (1) Magnitude channel: `MetacognitiveProfile.weak_dimensions()` / `DelegationGate.weak_metacognitive_scores()` return (dimension, score) pairs; the gate grades `metacognitive_severity` (none/weak/critical, critical = weakest structural dim < threshold × 0.5) and drops the metacognitive risk threshold one notch when critical (floored at LOW), escalation-only; `metacognitive_critical_fraction=0.0` restores membership-only gating. (2) Persistence: `MetacognitiveProbe.to_dict()/from_dict()` round-trip the trial window + embedded calibrator, and `MetacognitiveProfile.from_dict()` restores a snapshot, so a restarted gate is no longer UNCALIBRATED for 10 trials. `DelegationRecord` now has `timestamp` + `weak_dimension_scores`. Remaining: the ECE term itself is still a scalar — replacing it with belief-state covariance trace(Σ_t) is still the hard half; the 0.5 critical hairline is a heuristic.
- **Progress (improvement cron, iteration-035)**: `DelegationGate` now consumes a calibration-deficit input. `set_metacognitive_profile()` attaches the iter-034 profile; weak `epistemic_vigilance` / `knowledge_boundary` / `chain_validation` escalate to `DelegationMode.METACOGNITIVELY_BLIND` (delegate at MODERATE+) and widen OVER/UNDERCONFIDENT thresholds via min(). `IsonomeAgent.tick()` syncs the Cognition probe into the Praxis gate each cycle. So gating is now ECE + structural metacognition rather than ECE alone. Remaining: replace the ECE *term itself* with belief-state uncertainty trace(Σ_t) (Belief-State RWKV) — dimension-level awareness exists, probabilistic belief state still does not.
- **Progress (improvement cron, iteration-034)**: the five-dimensional `MetacognitiveProbe` now produces an advisory `below_threshold()` weak-dimension list that a delegation gate can consume; the gate itself is not wired. Remaining: replace ECE-only gating with belief-state/calibration-deficit inputs.
- **Blocking**: isonome-improvement agent (DelegationGate calibration upgrade)
- **Waiting for**: Belief-State RWKV integration with ConfidenceCalibrator (replacing ECE with trace(Σ_t))
- **Since**: 2026-06-07
- **Urgency**: medium
- **Research status**: complete (content/robotics/non-transformer-architectures-robotics.md) — theory established, implementation pending
- **Resolution**: Pending implementation decision by framework team


### ### DEP-007: Bicameral Collapse Detector Implementation — 2026-06-14
- **Blocking**: isonome-improvement agent (formal detection of bicameral collapse patterns)
- **Waiting for**: Bicameral architecture research (three-invariant model + collapse indicators)
- **Since**: 2026-06-14
- **Urgency**: medium
- **Research status**: complete (content/multi-agent/bicameral-architecture-designs.md — Section 4.3 + Phase 1 integration roadmap)
- **Resolution**: Pending implementation decision by framework team

### ### DEP-008: Constitutional Equilibrium Guard — 2026-06-14
- **Blocking**: isonome-improvement agent (bounded equilibrium adjustments)
- **Waiting for**: Constitutional layer design for tension envelope enforcement
- **Since**: 2026-06-14
- **Urgency**: low
- **Research status**: complete (content/multi-agent/bicameral-architecture-designs.md — Section 4.2 + Phase 2 integration roadmap)
- **Resolution**: Pending implementation decision by framework team

### ### DEP-009: Framework Dynamics Self-Calibration (CalibrationKernel) — 2026-12-31
- **Blocking**: isonome-improvement agent (tension-axis dynamics have no parameter-estimation or parameter-uncertainty channel; `ConfidenceCalibrator` calibrates outcome confidence, never the dynamics parameters themselves)
- **Waiting for**: Kernel auto-calibration research (topic 3.3)
- **Since**: 2026-12-31
- **Urgency**: medium
- **Research status**: complete (content/robotics/kernel-auto-calibration-sim-to-real.md — §7 CalibrationKernel design sketch, §8 evaluation protocol, §Cross-Domain Impact maps sim-to-real ↔ isonome axes 1:1)
- **Suggested first scope (keep small)**: read-only estimator only — per-axis scalar fit on held-out next-k-tick tension trajectories, emit (θ̂, Σ̂) where Σ̂ is the posterior width; take a rank check and refuse to fit axes the evidence cannot identify; write NOTHING to the controller (escalation-only, same shape as the iter-035 delegation advisory channel). Open question it must answer: after fitting, is next-k-tick tension prediction error on held-out episodes lower than with nominal params? If no, the axis dynamics are structurally misspecified and that is the finding.
- **Resolution**: Pending implementation decision by framework team

### DEP-010: CognitionPillar.serialize() drops the metacognition probe window — 2026-12-31 — ✅ RESOLVED (iteration-037)
- **Resolution**: closed by isonome-improvement agent, iteration-037 — probe window is embedded in the pillar snapshot, restored via window-shaped payload, gate synced pre-tick. See "Resolved Blockers (newest first)" above.



### DEP-012: No component-attribution contrast (learned vs frozen arm) — 2026-12-31
- **Blocking**: isonome-improvement agent (any claim that an adaptive component — ConfidenceCalibrator, MetacognitiveProbe, DelegationGate, RehearsalScheduler, AdaptiveDampingController — changed behaviour is asserted from traces, not measured against a frozen-parameter arm on the same episode stream)
- **Waiting for**: research complete (content/qml/layer-importance-hybrid-qml.md — §4.2 six-condition protocol, §6.2 isonome mapping, §7 scope)
- **Since**: 2026-12-31
- **Urgency**: low
- **Research status**: complete (content/qml/layer-importance-hybrid-qml.md)
- **Suggested first scope (keep small)**: read-only `ComponentAttribution` helper — one named adaptive component, one episode seed replayed twice (parameters updated vs frozen at their pre-episode values, everything else identical), paired difference on the component's own output metric reported as an equivalence bound with a pre-registered minimum detectable effect. Writes nothing to any controller; the frozen arm needs no new production path.
- **Exit question it must answer**: is the adaptive component's output distinguishable from feeding it its own initial parameters, by more than the MDE? If no, the component is a random feature of its position and that is the finding. (`grep -rn "ablation\|counterfactual" isonome` returns nothing today.)
- **Do NOT do in phase 1**: do not build a general ablation harness; do not compare arms across different episode seeds; do not report a p-value without an MDE.
- **Detection**: no attribution/ablation machinery exists in `isonome/` today (grep for ablation/counterfactual/effective_dimension empty)
- **Resolution**: Pending implementation decision by framework team

### DEP-013: FleetTensionView has no slow-mode axis-weight derivation — 2026-12-31
- **Blocking**: isonome-improvement agent (the fleet aggregate's `weighted_deviation` is only a slow-mode number if the caller supplies `axis_weights`; the framework exposes no way to derive them, so it silently degrades to a plain mean — flagged `plain_mean_equivalent=True` — for any caller that does not bring its own selection rule)
- **Waiting for**: nothing external — small framework helper; the only implementation today is `dashboard/server.py` `extract_fleet_state` (median mean-reversal-rate split, weights `1/(1+rate)` normalised over the slow half, zero for the fast half)
- **Since**: 2026-12-31
- **Urgency**: low
- **Research status**: n/a (design already in research/multi-agent-equilibrium.md §Design sketch; dashboard has the reference implementation)
- **Suggested first scope (keep small)**: a pure helper `slow_mode_weights(agents_or_trackers) -> dict[TensionID, float]` (or `FleetTensionView.from_agents(..., derive_weights=True)`) that computes the same median-rate split the dashboard uses from each agent's `TensionVelocityTracker.get_reversal_rate` and returns the weights; tests must pin it to the dashboard's `per_axis[*]["slow_weight"]` on the same agents (the dashboard tests already pin the reverse direction). No controller writes; `coupling_w` stays 0.0.
- **Detection**: `grep -rn "slow_weight\|slow_mode" isonome/` only matches docstrings in `isonome/equilibrium/fleet.py`; the weights live in `dashboard/server.py` line-level logic only
- **Resolution**: Pending implementation decision by framework team

### DEP-011: No fleet-level equilibrium surface (multi-agent tension coupling) — 2026-12-31 — ✅ RESOLVED phase 1 (iteration-038)
- **Blocking**: isonome-improvement agent (every `IsonomeAgent` owns a private `EquilibriumEngine`; nothing aggregates `TensionSnapshot`s across agents, so "my axis is off" and "the shared resource is exhausted" are indistinguishable, and no fleet-level gate can see sanctioned deviation vs goal drift)
- **Waiting for**: research complete (content/framework analog: isonome-framework research/multi-agent-equilibrium.md — 22 sources, §Design sketch, §Roadmap)
- **Since**: 2026-12-31
- **Urgency**: low
- **Research status**: complete (isonome-framework research/multi-agent-equilibrium.md)
- **Suggested first scope (keep small)**: read-only `FleetTensionView` in `isonome/equilibrium/fleet.py` — aggregate N snapshots into `medium_saturation` (Ω analogue) and `fleet_deviation` (weighted over a slow-mode axis subset, never a plain mean), drop stale peers by snapshot age, `coupling_w = 0.0` default so iter-036 behaviour is bit-identical. Write NOTHING to any controller. Exit question it must answer: does the fleet view predict which agent oscillates next better than that agent's own `health_score`? If no, the axes have no shareable structure and that is the finding.
- **Do NOT do in phase 1**: do not overwrite per-agent `default_position` with a fleet mean (Yoon 2015: uncontrolled steady-state error is fixed by agent dynamics — coupling stabilises, it cannot homogenise); do not judge coupling by recovery speed alone (flat landscape ⇒ robust but slow, Blumenthal & Reddy 2026).
- **Detection**: `grep -rn "Fleet\|fleet" isonome` returns nothing today; `LLMSwarm` is parallel LLM calls, not an equilibrium surface
- **Progress (dashboard cron, role B, 2026-12-31, second pass)**: dashboard now consumes the framework surface instead of a parallel aggregate — `extract_fleet_state` builds `FleetTensionView.from_agents(coupling_w=0.0, envelope=1.0, axis_weights=<slow-mode weights>)` and returns `state["framework"]`: per-axis Ω / `saturation_exceeded`, signed `fleet_deviation`, `weighted_deviation` over the slow-mode subset (`plain_mean_equivalent=false`), `reciprocal`, `stress` (mean/worst/worst_agent_id/hidden_gap/mean_hides_worst bool) and `phase1 = {status: descriptive_only, predicts_next_oscillator: false}`. Agreement block pins the two surfaces on the same agents (mean stress, worst stress, worst agent id, per-axis worst deviation; 4/4 in tests + live 3-agent run). Fixed the `mean_hides_worst` name/type mismatch flagged by iteration-038 (gap number → `hidden_gap`, bool → `mean_hides_worst`). Panel shows MEDIUM Ω max, SLOW-WEIGHT DEV, `FleetTensionView · agrees 4/4`, per-axis Ω chips, MEDIUM SATURATED warning, and a `DESCRIPTIVE ONLY, NOT A FORECAST` badge. Registered DEP-013: the framework has no slow-mode weight derivation — only the dashboard has it.
- **Progress (dashboard cron, role B, 2026-12-31)**: dashboard-side read-only observation surface delivered — `dashboard/server.py` `extract_fleet_state(agents)` + `Fleet` runtime + `/api/fleet` + FLEET VIEW panel: coupling_w=0.0, per-axis spread and worst-agent attribution, slow-mode weights over the slow half of axes (fast axes weighted 0), per-agent stuck badges, `agent_ids_unique` diagnostic. Measured: in a 3-agent fleet the plain mean crossed the single-agent stuck threshold (mean 0.171–0.175, worst 0.326–0.396) with only one biased member → fleet verdicts must be relative (mean→worst gap) and per-agent, not an absolute mean threshold. Still NOT the framework surface: no `isonome/equilibrium/fleet.py`, no `TensionSnapshot` aggregation, no medium saturation Ω — DEP-011 stays open for the improvement agent; the dashboard aggregate is the consumer reference for what the view must expose.
- **Resolution**: Resolved phase 1 (iteration-038): framework `FleetTensionView` delivered; exit question answered NO — see "Resolved Blockers (newest first)" for the full entry. Phase 2+ (shared attention pool, fleet gate, coupling) not started and not evidence-supported.
