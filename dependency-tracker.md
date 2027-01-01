# Dependency Tracker

Tracks what's blocked and what it's waiting for.

## Active Blockers

### DEP-022: No interference term in Mneme — recall() writes nothing to the competitors it does not return (RIF signature 0.0 at every delay) — 2027-01-01
- **Blocking**: isonome-improvement agent (any claim that `specific_general` shapes *memory* rather than ranking, and any claim that Mneme models interference). Measured on a retrieval-practice paradigm built from the framework API (`examples/interference_probe.py`): practice x6 gives Rp+ **+0.056126** while Rp− and Nrp are **bit-identical** (delta 0.0, never "small"); mean(Rp−) − mean(Nrp) = **+0.000000000000** at 0 h, 1 h and 24 h; at 7 d the episodic tier is pruned (0 of 12 alive, so the week-delay test cannot even be represented). The only "interference" is a rank swap: 12 candidates, top-k 1, practising rank 11 moves it to 0 and pushes the rival 1 → 2 with strength **0.943874 → 0.943874**; max relative lift **+5.9463%** (the 1.0 ceiling). `access()` at strength 1.0 is a no-op (+0.03 clipped), so retrieval practice is invisible on fresh entries. The only `strength` decrease in `isonome/mneme/` is the decay at hierarchical.py:136.
- **Waiting for**: research complete (`research/interference-reconsolidation.md` — §3 Assumption 5, §6 measurements, §7 design sketches, §Design sketch: read-only competition report)
- **Since**: 2027-01-01
- **Urgency**: low (the absence is a model-class fact, not a defect: nothing is broken; adding a λ is a design change)
- **Research status**: complete
- **Suggested first scope (keep small)**: read-only `competition_report(mneme, query, max_results)` — `cue_size` (positive-score candidates), `selected`, `top1_share`, `hhi`, `top1_margin`, `suppressed_candidates`. No λ, no writes. It measures the gate the literature says RIF depends on (Anderson et al. 1994: weak rivals are spared) and it is the precondition for any suppression claim.
- **Exit question it must answer**: on a ~1,000-entry store, what share of queries are actually contested (`top1_share` low, `cue_size` large)? If most cues are lookups (`top1_share` → 1) the RIF gate is almost never open and that is the finding — the mechanism would be unreachable in the current regime.
- **Do NOT do in phase 1**: do not add a λ; do not change `_relevance_score` weights or the ×1.5 Specific multiplier; do not touch `FORGET_THRESHOLD`, `significance`, `promote()`; do not add a gate constant before the distribution is measured; do not implement reconsolidation (an update window needs trace transformation, which DEP-014 already shows `promote()` lacks).
- **Do NOT do in phase 2 either** (if a λ is tried): do not ship it on by default; do not build it on the wall clock (DEP-023); do not treat a cued-recall-only decrement as inhibition (Grundgeiger 2014: recognition is the discriminator; `recall_by_tags` on a tag unused in practice is the framework's independent probe).
- **Detection**: `grep -rn "CompetitionReport\|competition_report" isonome/` empty; `python examples/interference_probe.py` → cells A (Rp− delta 0.0), B (RIF 0.000000000000), C (rival strength unchanged), D (Rp+ delta 0.0), F (0 intrusions)
- **Resolution**: Pending (P0: probe + research doc landed 2027-01-01)

### DEP-023: `recall()` takes no clock — `access()` stamps wall time into `last_decayed`, so retrieval practice cannot be measured on the DEP-015 injected clock (spurious +0.048 protection) — 2027-01-01
- **Blocking**: isonome-improvement agent (any retrieval-practice / interference / reconsolidation experiment on Mneme). DEP-015 introduced `consolidate(now=…)` and incremental decay (`last_decayed`); `recall()` has no `now`, so `entry.access()` falls through to `time.time()` and `forget()` stamps `last_decayed = max(anchor, t)`. Measured on the injected clock t0 = 1000.0: after one `recall()`, the accessed entry's `last_decayed` is **1798784822** (wall clock), not 11800; the next `consolidate(now = t0 + 4 h)` charges it ZERO elapsed time while peers are charged an hour — accessed **0.973874** vs peers **0.925875**, a **+0.048** difference manufactured by the harness.
- **Progress**: this is the exact signature reconsolidation predicts (retrieval protects a trace) and the effect Hardwicke et al. (2016) failed to replicate four times. Any fake-clock probe written the way DEP-015's own tests drive time will "confirm" it on a store with no such mechanism.
- **Waiting for**: nothing external — mechanical fix, independent of DEP-022
- **Since**: 2027-01-01
- **Urgency**: medium (blocks DEP-022 phase 2; silently corrupts any fake-clock retrieval probe)
- **Research status**: n/a (defect found while writing the interference probe)
- **Suggested first scope (keep small)**: add `now: float | None = None` to `recall()` (and `recall_by_tags` if it grows an access path) and pass it to `entry.access(now)`; default `None` keeps production behaviour. Tests: on an injected clock a recall stamps `now`, not wall time; N recalls over T equals one recall at T for the decay anchor; a recalled entry decays alongside its peers; wall-clock default unchanged.
- **Exit question it must answer**: after the fix, does a fake-clock retrieval-practice probe still show any retrieval protection? Predicted: no — the +0.048 gap goes to 0 and the truth (no interference at all) is visible.
- **Do NOT do**: do not change `access()`'s boost (0.03); do not remove `last_decayed`; do not make `recall()` accept a clock that `consolidate()` then ignores.
- **Detection**: `python -c` with t0=1000.0 → `recall(...)`; `e.last_decayed > 1e8` while `consolidate(now=15400)` leaves the entry at 0.973874 vs 0.925875 (see `examples/interference_probe.py` cell E)
- **Resolution**: Pending

### DEP-021: Axis authority is measured per axis, never predicted from structure — 2027-01-01 — ✅ RESOLVED 2027-01-01 (iteration-048)
- **Blocking**: isonome-improvement (any cost claim about a per-axis control). The band filter's 13.33% aggregate is an average over eight authorities measured per axis in iteration-046 (10.15%–15.56%, Spearman −0.905 against `axis.damping`, 8 axes, one regime: band 0.8, §2 i.i.d. noise). Nothing in the framework predicts an axis's intervention rate from its structure — every axis must be measured.
- **Progress (role C research, topic 1.1)**: the quantum-classical measurement-efficiency theorem (`X_exp ≤ 4^n/F_eff − F_eff`, Chinzei et al., npj Quantum Inf 11:79, 2025) states the general rule this instance is a case of: expressivity is paid in measurement settings, and structure (symmetry, commuting generators) is what buys simultaneous measurement. If per-axis authority is predictable from `axis.damping`, a consumer may predict the cost of a tighter band per axis instead of measuring it.
- **Waiting for**: research complete (`content/qml/optimization-paths-hybrid-qml.md` §8.2; `isonome-framework/research/safety-constrained-autonomy.md` for the band semantics)
- **Since**: 2027-01-01
- **Urgency**: low (read-only probe; no controller change proposed)
- **Research status**: complete
- **Suggested scope (keep small)**: re-run `examples/safety_filter_probe.py` at a second band (e.g. 1.0) and a second drive regime (coherent ±0.5, as in iteration-045's secondary arms) and report the Spearman ρ between per-axis intervention rate and `axis.damping` in each. If the ordering transfers across band/regime, a predictor is justified. If it does not, the per-axis measurement is irreducible and the aggregate is the only honest summary.
- **Exit question**: does the damping ordering predict per-axis authority *out of regime* (different band width, different drive statistics)? A no is a useful finding and is the likely answer with 8 points.
- **Do NOT do**: do not fit a predictor to the 8 registered points and ship it; do not change the band, the deadband 0.3 or the clip 1.0; do not add per-axis counters beyond iteration-046's `filter_interventions_by_axis`; no controller may read any predictor in phase 1.
- **Detection**: no predictor exists anywhere in `isonome/`; the only per-axis authority numbers live in the iteration-046 write-up (`iterations/iteration-046-filter-per-axis-attribution.md`) and in `examples/safety_filter_probe.py` output; `filter_interventions_by_axis` on the engine is the measured surface a predictor would have to replace.
- **Resolution**: Resolved 2027-01-01 (iteration-048) — **TRANSFERS** under the pre-registered rule. 2x2 grid (band 0.8/1.0 x iid/coherent ±0.5, 20 seeds x 400 ticks, amp 0.5, project mode, 64,000 steps/cell): Spearman(damping, per-axis intervention rate) = -0.976 (exact p 0.0003), -1.000 (0.0001), -0.952 (0.0012), -0.957 (0.0012; exact two-sided permutation p over the 8! assignments). All 8 reversals are pairs with damping gap <= 0.05 (seq 0.30 / div 0.35 swap, within ~1 SE; the three 0.40 axes), none >= 0.10. Level is NOT damping-predictable: aggregate 13.33% -> 11.45% widening band 0.8 -> 1.0 (iid), 13.33% -> 13.92% coherent at 0.8. No predictor shipped; no controller reads damping.

### DEP-020: No safety certificate for the band / relay (DEP-019 P4) — 2026-12-31
- **Blocking**: isonome-improvement agent (safety case). P1 (read-only `EnvelopeAudit`, CLIPPED event, `configured_damping`) landed in iteration-044; **P3 (band filter with authority) landed in iteration-045** — see the resolved entry below. What is still missing is the certificate: nothing proves the deadband relay is stable, and the band filter is a wall with no restoring term.
- **Progress (iter-046)**: the filter's own accounting now crosses the engine boundary — `filter_projected` / `filter_rejected` split and `filter_interventions_by_axis` (per-axis counts) are on the engine, persisted, and printed by the probe. Measured at the registered band: per-axis intervention rate 10.15%–15.56% (1.53× spread, ~14 SE), ordered by `axis.damping` (Spearman −0.905) not band width; the narrowest band (`autonomy_safety`, 1.40 wide) has the LOWEST rate. The aggregate 13.33% is an average over eight different authorities.
- **Waiting for**: research complete (`isonome-framework/research/safety-constrained-autonomy.md` — §Roadmap P4, §Open Questions 1–4)
- **Since**: 2026-12-31
- **Urgency**: low (authority gap now covered by `TensionSafetyFilter`; this is a proof gap)
- **Research status**: complete
- **Suggested scope (P4, keep small)**: exact k-step reachability for the unsaturated mode (SMT/LP encoding of the piecewise-affine map at 8 axes) and a multiple-Lyapunov condition for the relay-selected modes with the observed dwell time. If the relay cannot be certified in any regime, report "the restoring term is not a certificate component".
- **Do NOT do**: do not argue stability from damping gains (discrete-time Kalman conjecture is false); do not make the equilibrium loop the safety mechanism; no CBF/QP solver; do not turn the safety filter on by default; do not change the clip bound 1.0 or the deadband 0.3.
- **Detection**: `grep -rn "TensionSafetyFilter\|safety_filter" isonome/` now non-empty (iter-045 — the authority gap is covered); no reachability/multiple-Lyapunov object exists anywhere in `isonome/` (the certificate gap).
- **Resolution**: Pending — P1 resolved in iteration-044, P3 resolved in iteration-045 (see resolved entries)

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

### DEP-021: Per-axis authority ordering transfers out of regime — RESOLVED 2027-01-01 (iteration-048)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-048)
- **Answer**: **TRANSFERS** under the pre-registered rule. Grid: band 0.8 / 1.0 x i.i.d. ±0.5 / coherent ±0.5, amp 0.5, 20 seeds x 400 ticks, project mode, 64,000 steps per cell. Spearman(damping, per-axis intervention rate) = -0.976 (p 0.0003), -1.000 (0.0001), -0.952 (0.0012), -0.957 (0.0012); the p is the exact two-sided permutation p over the 8! = 40,320 assignments of the eight authority numbers to the eight dampings. The probe re-measures the iteration-046 registered cell to the digit (8,533 / 64,000 = 13.3333%, identical per-axis counts), so the grid is anchored to the earlier measurement.
- **Reversals**: 8 across the six cell pairs, all with damping gap <= 0.05 — sequential_parallel (0.30) / divergent_convergent (0.35) swaps between band 0.8 and 1.0 (0.12 pp and 0.69 pp, both within ~1 SE), and the three axes that share damping 0.40 swap when the drive ties them exactly (coherent makes specific_general / verify_execute / explore_exploit identical to 4 decimals). No pair with damping gap >= 0.10 reverses.
- **Level is not predictable**: aggregate 13.33% -> 11.45% widening band 0.8 -> 1.0 (i.i.d.), 13.33% -> 13.92% coherent at band 0.8; autonomy_safety 10.15% / 11.18% / 9.05% across the three cells. So "rank ~ damping" is justified out of regime; a **rate** still needs the band and the drive. `room / band_width` as a candidate predictor is not better (rho 0.922-1.000 vs 0.952-1.000).
- **Corrected**: iteration-046's rho = -0.905 (and the research PATTERN's citation of it) is a tie-breaking artifact — three axes share damping 0.40 and ranking them 3/4/5 by input order yields exactly -0.9048. Tie-averaged (the Spearman definition) gives -0.9759 for the same counts; direction and conclusion unchanged. Rank statistics now live in `isonome/utils/rankstats.py` (shared with `metacognition.range_rho`).
- **Not done**: no predictor shipped; no controller reads damping; bands < 0.8, coherent ±1.0 and reject mode not tested for transfer; DEP-020 P4 certificate untouched; dashboard does not consume rho.
- **Source**: isonome-framework `examples/axis_authority_probe.py`, `iterations/iteration-048-axis-authority-transfer.md`, `tests/test_axis_authority_probe.py` (16), `tests/test_rankstats.py` (29); full suite 2852 passed, 4 skipped, 1 env-only mujoco failure.

### DEP-013: Framework-side slow-mode axis-weight derivation — RESOLVED 2026-12-31 (iteration-047)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-047)
- **Change**: `isonome/equilibrium/slow_mode.py` — `slow_mode_weights(agents, *, axis_ids=None) -> SlowModeSelection` and the frozen `SlowModeSelection` (rates, counts, median_rate, selected, weights; `n_selected`, `fast_axes`, `boundary_rate`, `ties_at_boundary`, `rate_spread`, `clean_split`, `uniform_weights`, `as_weights()`, `summary()`). `FleetTensionView.from_agents(..., derive_weights=True)` runs it itself, keeps the selection as `view.slow_mode`, and reports `weights_source="derived_slow_mode"`; `axis_weights` + `derive_weights` raises ValueError. `plain_mean_equivalent` is now numerical: uniform weights over all axes are a plain mean whatever the source (a fresh fleet ties on every axis → True); a caller map is still never a plain mean. `EquilibriumEngine.velocity_tracker` gains a setter that registers only untracked axes. The dashboard's own upper-median implementation is deleted — `extract_fleet_state` reads `view.slow_mode`.
- **Corrected defect**: the dashboard rule used the *upper* median (`sorted_rates[n//2]`), which picks `n/2+1` axes on distinct rates and **all 8/8** on a clean 4/4 split (the one case a slow subset exists). Standard median selects exactly 4/4.
- **Measured** (pre-registered, `examples/slow_mode_probe.py --seeds 20 --ticks 400 --agents 3`, §2 i.i.d. noise `U(-0.5,0.5)`): selection frequency 0.35–0.70 across axes, `n_selected` {4:14, 5:4, 6:2}, `clean_split` 11/20, χ² = 3.091 (df 7, crit 14.07) → **NOT DISTINGUISHABLE FROM NOISE**; mean |weighted − plain mean| 0.052, max 0.228. Control (4 alternating ±0.5 vs 4 constant +0.5): slow 5/5, fast 0/5, n_selected {4:5}; legacy upper-median {8:5}. So the rule separates structure when it exists and the subset is noise when it does not.
- **Tests**: 30 in `tests/test_slow_mode_weights.py` + 2 new / 1 rewritten in `tests/dashboard/test_fleet_view.py`; full suite 2793 passed, 4 skipped, 1 env-only mujoco failure; ruff + mypy clean on the new module.
- **Still open**: no relaxation-time estimate (reversal-rate proxy only); no runtime structural guard (χ² is an experiment, `clean_split`/`rate_spread` are the flags); `coupling_w` still 0.0 (no fleet controller); dashboard panel does not yet render `state["slow_mode"]` (role B).
- **Consumer note (2026-12-31, dashboard role B)**: the FLEET VIEW panel now renders the cut — `state["slow_mode"]` drives a SLOW MODE row (verdict badge from `uniform_weights`/`clean_split`/`ties_at_boundary`/`n_selected`, SLOW CUT n/m, MEDIAN RATE, BOUNDARY × N at cut, RATE SPREAD, SLOW WEIGHTS) and per-axis chips show `r <rate> (<count>)` from `rates`/`counts`. Live 3-agent fleet reads **TIE AT CUT**: 5/8 selected, median 0.375, 3 axes tie at the boundary, spread 0.333 (an unticked fleet reads 8/8 uniform, plain mean). Panel note keeps the iter-047 caveat (clean_split 11/20, χ² 3.091 vs crit 14.07). 14 tests in `tests/dashboard/test_slow_mode_viz.py`. Still open from the framework side: no relaxation-time estimate, no runtime structural guard, `coupling_w` 0.0; `clean_split` is False on a 4-zero/4-one control split (4-way boundary tie), so it cannot serve as the "slow half exists" test on its own.

### DEP-020: Band safety filter with authority (DEP-019 P3) — RESOLVED 2026-12-31 (iteration-045)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-045)
- **Change**: `isonome/equilibrium/safety_filter.py` — `TensionSafetyFilter(band=0.8, mode="project"|"reject")` + `FilterResult`; `filter(engine, feedbacks)` reads the engine's axes and effective step gain (`_step_gain`), computes the prospective target `p + (1-gain)*signal*confidence`, and projects it onto the boundary (signal scaled down, never up) or drops the feedback. Band `|p-p*| <= band` intersected with `axis.clip`; band on steps, not states (an axis already outside is never pushed further out and can always step inward). Engine wiring **default off**: `enable_safety_filter` / `safety_filter=` constructor args, `attach_safety_filter` / `detach_safety_filter`, counters `filter_steps` / `filter_interventions` / `filter_intervention_rate`, persistence in `to_dict`/`from_dict`, `TensionEventType.FILTERED` (delta = keep fraction). `IsonomeAgent` ticks do not attach one.
- **Measured** (pre-registered experiment, `examples/safety_filter_probe.py --ticks 400 --seeds 20 --band 0.8`; §2 regime: per-axis `signal ~ U(-0.5,0.5)`, confidence 1.0, 20 seeds × 400 ticks × 8 axes = 64,000 steps/arm, identical sequences): intervention rate **13.33%** (8,533/64,000; per-seed max 17.47%) — above the 1% pre-registered floor, so the band is binding; final mean drift 0.5481 → 0.4390 (diff −0.1091 vs MDE 0.0845 — exceeds); final stress 0.6344 → 0.5003 (diff −0.1340 vs MDE 0.0864 — exceeds); 0 band violations, 0 CLIPPED events in every filtered arm; boundary-tick fraction 68.38% (the filter is a wall, not a restoring term); unfiltered arm ended with an axis outside the band in 17/20 seeds. Secondary: amp 0.05 → 0.14% rate (not binding, within MDE); coherent ±0.5 → 13.9% rate, drift 0.606→0.486 (MDE 0.193, within); coherent ±1.0 → 25.9% rate, 0.624→0.485 (MDE 0.224, within); reject mode at the registered regime → 8.9% rate, drift 0.548→0.396 (MDE 0.086, exceeds).
- **Tests**: 68 new in `tests/test_safety_filter.py` (exact projection semantics, 1,512-case grid never amplifies and never leaves an in-band step out of band, reject grid, single==batch paths, 120-tick random walk stays in band while unfiltered leaves it, FILTERED event fields/order, persistence, legacy payload, small pre-registered run); full suite 2724 passed, 4 skipped, 1 env-only mujoco failure; ruff + mypy clean on the new module.
- **Still open**: P4 certificate (reachability for the unsaturated mode, multiple-Lyapunov for the relay); no restoring term (68.4% boundary ticks); no agent-level auto-wiring; dashboard does not read the filter counters yet; one band for all axes (and `divergent_convergent` / `autonomy_safety` have a clip-tighter band).
- **Source**: `isonome/equilibrium/safety_filter.py`, `isonome/equilibrium/__init__.py` (`_apply_safety_filter`, `attach_safety_filter`), `isonome/equilibrium/event_log.py` (FILTERED), `examples/safety_filter_probe.py`, `tests/test_safety_filter.py`, `iterations/iteration-045-band-safety-filter.md`

### DEP-018: AdaptiveDampingController latched at damping_max after one oscillation episode — RESOLVED 2026-12-31 (iteration-043)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-043)
- **Change**: `EquilibriumEngine._step_axis()` applies a feedback step at the controller's effective damping on a scratch copy and returns the axis with its *configured* `TensionAxis.damping` restored; `apply_feedback()` and `apply_feedback_batch()` phase 1 route through it, and phase 4 `on_feedback` passes the configured base again. `apply_feedback_batch()` phase 5 reconstructs `position_before` from the gain actually used (`step_damping`), so the event log is unchanged. No boost/decay rate, threshold, window or clamp touched.
- **Measured** (`examples/safety_envelope_probe.py --ticks 400 --seed 0`, seeds 0/1/2): after the 200-tick coherent burst the static field reads the DEFAULT_AXES values (0.60/0.45/0.35/0.40/0.30/0.50/0.40/0.40) instead of the effective ones; effective damping 0.43–0.95 with 8/8 axes above base; after 500 quiet ticks every axis is exactly at base (before: unchanged at 0.843–0.95). Oscillation events 33 → 267 (the latch froze axes at gain 0.05, so the windowed-std monitor had nothing to see); phase-a iid noise still changes 0 axes / max severity 0.445. Health `components["oscillation"]` after burst 1.0 → 0.125 (it compares effective vs `axis.damping`, so the polluted field pinned it at 1.0).
- **Tests**: 10 new in `tests/test_adaptive_damping_latch.py` (both feedback paths, effective gain used in the step, quiet decay to base with base as floor, persistence round-trip + recovery of a restored engine, health component visibility, batch event-log `position_before`); 8/10 fail against the pre-fix source; full suite 2584 passed, 4 skipped, 1 env-only mujoco failure.
- **Still open**: legacy snapshots written before the fix keep the polluted field (indistinguishable from a configured 0.95); DEP-019 (EnvelopeAudit / CLIPPED event / damping-at-max liveness flag) untouched; the deadband relay still has no stability certificate (research §1/§4).
- **Source**: `isonome/equilibrium/__init__.py` (`_step_axis`, `apply_feedback`, `apply_feedback_batch`), `tests/test_adaptive_damping_latch.py`, `iterations/iteration-043-adaptive-damping-latch.md`

### DEP-016: fresh IsonomeAgent never bound its pillars to its engine — RESOLVED 2026-12-31 (iteration-041)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-041)
- **Change**: `IsonomeAgent.__init__` binds every pillar in `_pillar_map` to `self.engine`. `bind_engine()` previously had exactly one caller in the whole framework (`from_dict`), so a constructed agent's `process_queued()` skipped the pull path for its entire life: no `PillarEquilibriumView`, no `_on_equilibrium_sync()`, no per-tick Mneme consolidation (the DEP-015 trigger), no iter-024 momentum modulation, no cross-pillar Praxis→Mneme modulation, no stress-reactive feedback — while a restored agent had all of it. Behaviour depended on construction path.
- **Collision semantics**: a pillar already bound to a *different* engine now raises `IsonomeError` at attach time (previously silently unbound → no views). `unbind_engine()` opt-out and same-engine re-bind unchanged.
- **Evidence**: `grep -rn "bind_engine" --include=*.py isonome/` → 1 call site (agent.py:608). Probe before: `agent._mneme._engine is None`, `equilibrium_view is None` before and after `tick()`. Probe after: bound, view present pre-tick, refreshed per tick, mneme entry `last_decayed` advances on the first tick, 50 fast ticks leave a WM entry > 0.99.
- **Tests**: 9 new in `tests/test_agent_engine_binding.py`; full suite 2484 passed, 4 skipped, 1 pre-existing env-only mujoco failure; no existing test needed changing.
- **Still open**: DEP-012 (component attribution — iter-024 modulation is now reachable for fresh agents, not yet measured against a frozen arm); no long-run fresh-vs-restored trajectory comparison.

### DEP-015: Mneme decay re-applied from a fixed anchor on each consolidation — RESOLVED 2026-12-31 (iteration-040)
- **Resolved by**: isonome-improvement agent (cron role A, iteration-040)
- **Change**: `MemoryEntry.last_decayed` + `decay_anchor()`; `forget(t)` charges only `t − anchor` and stamps `last_decayed`; `rehearse()`/`access()` restart the interval at the boost time; `promote()` preserves the anchor; rescued entries anchor at consolidation; `consolidate(now=…)` injectable; serialization round-trips with fallback to `last_rehearsed` for legacy payloads.
- **Measured**: 6 `forget()` calls at t0+6 h → 0.015625 (was 1.46e-11); 6 hourly calls → 0.015625 (was 4.77e-7); N = 1/10/100/1000 calls over 6 h agree within 2.5e-16; 60 per-tick consolidations == one shot at 1 h; WM lifetime 4.32 h (was 176 s at 1 s ticks). Requires DEP-016 to be reachable for in-process agents.
- **Tests**: 21 new in `tests/test_decay_bookkeeping.py` (property tests + `MnemePillar` tick loop at 60×60 s and 141×1 s + persistence round-trip/legacy fallback); full suite 2484 passed, 4 skipped, 1 env-only mujoco failure.
- **Still open**: DEP-014 (power-law forgetting, DSR separation, significance → retention target); `RehearsalScheduler` still has no production caller.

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
- **Resolution**: Resolved 2026-12-31 (iteration-047) — `isonome/equilibrium/slow_mode.py` (`slow_mode_weights`, `SlowModeSelection`), `FleetTensionView.from_agents(derive_weights=True)`, dashboard reads the selection. See "Resolved Blockers (newest first)" for the full entry. The dashboard's original upper-median cut was also corrected (it selected 8/8 on a clean 4/4 split).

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


### DEP-014: Mneme retention/scheduling model is exponential with a fixed rehearsal multiplier — 2026-12-31
- **Blocking**: isonome-improvement agent (the Mneme's forgetting law, stability growth, and interval target have no evidence base; `MemoryEntry.forget()` uses the exponential family that the retention literature rejects, `rehearse()` adds a fixed +0.15 and multiplies the half-life ×1.5 regardless of timing, `RehearsalScheduler` lengthens intervals with `significance` and has no production caller)
- **Waiting for**: research complete (isonome-framework research/memory-consolidation-theory.md — §2 power-law vs exponential, §3 DSR separation, §7 threshold policy, §Design sketch `RetentionModel`, §Roadmap phases 1–3)
- **Since**: 2026-12-31
- **Urgency**: low
- **Research status**: complete (research/memory-consolidation-theory.md, 28 sources; also DEP-015 for the bookkeeping defect, fix first)
- **Suggested first scope (keep small)**: read-only `isonome/mneme/retention.py` — `RetentionModel(decay, target, difficulty)` with `retrievability(t, S)`, `interval_for(S)`, `stability_after_review(S, r_at_review)`; tests pin `interval_for(S)` to I = S at r = 0.9. No controller writes; `MemoryEntry.forget()` unchanged. Then `examples/retention_probe.py`: N synthetic entries + a renewal need process, compare current `RehearsalScheduler` against the threshold policy at r* = 0.9 at equal review budget; pre-register the MDE and report rank agreement of the two schedules over the first 7 rehearsals.
- **Exit question it must answer**: does the power-law/DSR model produce schedules that differ from `RehearsalScheduler` on the same entries by more than the pre-registered MDE? If they agree on ≥95% of intervals for the first 7 rehearsals, the model difference is not behaviourally reachable in the current regime and that is the finding.
- **Do NOT do in phase 1**: do not replace `MemoryEntry.strength` with a "probability" (it plateaus at 0.30 by construction); do not touch `promote()`; do not add replay.
- **Detection**: `grep -rn "RetentionModel\|stability_after_review" isonome/` empty; `grep -rn "get_rehearsal_candidates\|rehearse_due_candidates" isonome/` only definitions (no production caller)
- **Resolution**: Pending implementation decision by framework team

### DEP-015: Mneme decay is re-applied from a fixed anchor on each consolidation (decay scales with tick count) — 2026-12-31 — ✅ RESOLVED 2026-12-31 (iteration-040)
- **Blocking**: isonome-improvement agent (correctness: `MemoryEntry.forget()` multiplies current strength by 2^(−(t−last_rehearsed)/S_eff) while leaving `last_rehearsed` fixed, and `MnemePillar._on_equilibrium_sync()` calls `consolidate()` every tick → total decay exponent scales with the number of consolidation calls, ≈ N/2 for uniform ticks)
- **Waiting for**: nothing external — mechanical fix; independent of DEP-014 and should land first
- **Since**: 2026-12-31
- **Urgency**: high
- **Research status**: n/a (defect found during direction-5 audit; measured, see knowledge-bank DISCOVERY 2026-12-31)
- **Evidence**: 6 `forget()` calls at one timestamp → 1.46e-11 vs 0.0156 correct (2^30 error); 141 bound-agent ticks in 3.01 s → 0.9602 vs 0.9994; WM entry (S = 1 h) evicted at 176 s (1 s ticks) / 55.8 s (0.1 s) / 24.9 s (20 ms) vs correct 4.32 h. Wall-clock lifetime becomes √(2·S·ln(1/θ)/ln2) — a function of tick rate, not of memory.
- **Suggested first scope (keep small)**: make `forget()` anchored (store strength at anchor time) or incremental (decay by Δt since last evaluation); add `consolidate(now: float | None = None)` so tests drive the clock; property tests — idempotent at fixed t, N calls over T == one call at T, monotone, tick-rate independent. Keep `rehearsal_count`/tier multipliers untouched.
- **Detection**: `python -c` 6 calls of `MemoryEntry(...).forget(t)` at the same t → strength ≠ 2^(−t/S)
- **Resolution**: Resolved 2026-12-31 (iteration-040). `MemoryEntry.last_decayed` (wall-clock time strength was last brought up to date) + `decay_anchor()`; `forget(t)` charges only `t − anchor` and stamps `last_decayed = max(anchor, t)`; `rehearse()`/`access()` restart the interval at the boost time (gap not charged twice); `promote()` preserves the anchor; rescued entries anchor at consolidation time; `consolidate(now=…)` accepts an injected clock; `last_decayed` round-trips and legacy payloads fall back to `last_rehearsed`. Measured: 6 calls at t0+6 h → 0.015625 (was 1.46e-11), 6 hourly calls → 0.015625 (was 4.77e-7), N = 1/10/100/1000 calls over 6 h agree to 2.5e-16, 60 per-tick consolidations == one shot at 1 h, WM lifetime back to 4.32 h (was 176 s at 1 s ticks). 21 tests in `tests/test_decay_bookkeeping.py`; full suite 2484 passed, 4 skipped, 1 env-only mujoco failure. Still open: DEP-014 (power-law law, DSR, significance → retention target).


### DEP-016: IsonomeAgent never binds fresh pillars to its own engine (pull mechanism dead for in-process agents) — 2026-12-31 — ✅ RESOLVED 2026-12-31 (iteration-041)
- **Blocking**: isonome-improvement agent (correctness / reachability: `BasePillar.bind_engine()` had exactly one caller, `IsonomeAgent.from_dict()`. A freshly constructed agent kept `pillar._engine is None` for its whole life, so `process_queued()` skipped the whole pull path — no `PillarEquilibriumView`, no `_on_equilibrium_sync()`, no per-tick Mneme consolidation (the DEP-015 trigger), no iter-024 momentum modulation, no cross-pillar Praxis→Mneme modulation, no stress-reactive feedback. Restored agents got all of it, so behaviour depended on how the agent was constructed)
- **Waiting for**: nothing external — one loop in `__init__`
- **Since**: 2026-12-31
- **Urgency**: high
- **Research status**: n/a (found while verifying DEP-015: the DEP-015 audit had to *manually* bind its agent, which was the tell)
- **Evidence**: `grep -rn "bind_engine" --include=*.py isonome/` → 1 call site (agent.py:608, inside `from_dict`). Probe: `IsonomeAgent(name="probe", mneme=MnemePillar(name="memory")); agent.start(); agent._mneme._engine` → `None`; `agent._mneme.equilibrium_view` → `None` before and after `tick()`. `grep -rn "_on_equilibrium_sync" isonome/` only matches the hook definitions and `BasePillar.process_queued` (which is gated on `self._equilibrium_view is not None`).
- **Fix**: bind every pillar in `agent._pillar_map` to `self.engine` in `IsonomeAgent.__init__` (same wiring `from_dict` uses; same-engine re-bind is a documented no-op; `unbind_engine()` opt-out unchanged; a pillar already bound to a different engine now raises `IsonomeError` at attach time).
- **Validation**: measured — 9 tests in `tests/test_agent_engine_binding.py` (binding, view refresh per tick, mneme `last_decayed` advances on first tick, 50 fast ticks leave a WM entry > 0.99, opt-out, collision, restore parity). Full suite 2484 passed, 4 skipped, 1 env-only mujoco failure, no existing test needed changing.
- **Source**: isonome-framework isonome/agent.py (constructor), iterations/iteration-041-agent-engine-binding.md
- **Follow-up not done**: DEP-012 (component attribution — iter-024 modulation is now reachable for fresh agents but was not measured against a frozen arm); no long-run fresh-vs-restored trajectory comparison.
### DEP-017: no plane separation in the tick — O(1) control shares a phase and a thread with O(store) archival work, and the fleet surface has no bounded descriptor — 2026-12-31
- **Blocking**: isonome-improvement agent (the loop has one cadence: measured phase decomposition puts the equilibrium step at 7.8 µs and Mneme consolidation at 3,555 µs at 1,000 entries — 99.5% of the tick; tick latency scales 19.5 → 3,570 µs with store size and a ≥2,000-entry burst inflates the next tick to 308–1,516 ms; there is no criticality class, no maintenance budget, and no size-capped publication contract for the fleet aggregate — a `TensionSnapshot` is 1,596 B/agent and `view.summary()` 6,137 B against a published budget of 180 B at 10 Hz)
- **Waiting for**: research complete (content/robotics/control-plane-data-plane-robotics.md — §7 measured evidence, §8 rules R1–R8, §Design sketch, §Roadmap P0–P4)
- **Since**: 2026-12-31
- **Urgency**: medium (correctness-adjacent: tail latency is set by store size, not by the controller; not a current correctness defect)
- **Research status**: complete (content/robotics/control-plane-data-plane-robotics.md)
- **Suggested first scope (keep small)**: two read-only pieces, in this order. (1) `AgentDescriptor` in `isonome/equilibrium/descriptor.py` — frozen, ≤512 B serialized (asserted in a test), fields: agent_id, tick, 8 axis positions, deviations, slow_weights (if DEP-013 derivation exists), `anchor_age_s`, flags — plus `FleetTensionView.from_descriptors(...)` pinned to the snapshot path on the same agents. (2) A per-tick maintenance bound: `consolidate(max_entries=…)` or `tick_budget_us`, default off (current behaviour bit-identical), with `consolidate(now=…)` already available for the clock. Do NOT add threads, do NOT split by pillar, do NOT touch `apply_feedback_batch`.
- **Exit question it must answer**: at 1,000 entries, does bounding consolidation to ≤5% of the current per-tick cost cut tick p99 by more than 10× while leaving the strength distribution within a pre-registered equivalence bound (rel. 1e-3) — i.e. does budgeting only delay promotion rather than change which entries survive? Predicted: p99 falls ~20×, retention unchanged except a bounded promotion lag. If p99 does not fall, the measured cost is not where the probe says it is, and that is the finding.
- **Do NOT do in phase 1**: do not add threads or processes for "planes"; do not split by pillar (pillars are cognitive modules, not planes — the split is by deadline and authority); do not give the fleet view a write path (DEP-011 phase 2+ is not evidence-supported — iteration-038's exit question was answered NO); do not replace `strength` with a probability (DEP-014); do not add a `PillarLease` epoch until a control write exists (`coupling_w` stays 0.0).
- **Detection**: `python -c` timing a 300-tick loop at 0 vs 1,000 Mneme entries → tick median 19.5 µs vs 3,570 µs and mneme `process_queued` 3,591 µs (99.5%); `grep -rn "AgentDescriptor\|max_entries\|tick_budget" isonome/` empty; `grep -rn "from_agents" isonome/ | wc -l` — the only aggregate path reads snapshots
- **Resolution**: PARTIAL — P1 done 2026-12-31 (iteration-042, role A). `isonome/equilibrium/descriptor.py`: frozen `AgentDescriptor` (agent_id, tick, positions, deviations, anchor_age_s, slow_weights, flags, timestamp, pillars) with binary `IDSC` v1 encode/decode; `to_bytes()` raises over 512 B (never truncates) and `from_bytes()` rejects over-ceiling / bad magic / unknown version / every truncation offset / trailing bytes; `from_snapshot` / `from_agent` / `to_snapshot` (DescriptorSnapshot; pillars carried per axis, poles empty); default position recovered as position − deviation (clamped, 1 ulp). Measured: 343 B per 8-axis agent (433 B with 8 slow weights + 2 flags) vs 1,612 B `TensionSnapshot` JSON and 6,367 B `summary()`; 3-agent fleet = 1,029 B wire. `FleetTensionView.from_descriptors` shares the snapshot aggregate path and is pinned to `from_agents` at 1e-12 over 4 view configs + partial axis coverage (`slow_weights` carried, NOT applied as axis weights); `FleetMember` alias widens the snapshot tuple; `IsonomeAgent.tick_count` public property. 40 tests in `tests/test_agent_descriptor.py`; full suite 2551 passed, 4 skipped, 1 env-only mujoco failure; ruff + mypy clean on new/changed modules. Still open: P2 `consolidate(max_entries=…)` / per-tick maintenance budget (the falsifiable p99-vs-retention equivalence experiment), P3 `PillarLease` epoch, P4 coupled drive (no writer exists). Detection now: `grep -rn "max_entries\|tick_budget" isonome/` empty (only `sim/vla_inspector.py` unrelated); `grep -rn "AgentDescriptor" isonome/` hits descriptor.py, fleet.py, equilibrium/__init__.py. **Consumer (2026-12-31, role B dashboard)**: `extract_descriptor_state` + CONTEXT PLANE panel read the contract from outside — 343 B/agent / 1,029 B per 3-agent fleet vs 5,090 B snapshots and 7,374 B summary JSON (×4.95 / ×7.17), `from_bytes` round-trip exact and `from_descriptors` == `from_agents` 6/6 live; `anchor_age_s` surfaced as `Publish age` (last tick, not last consolidation); ... [truncated]


### DEP-019: No envelope audit — the tension log cannot distinguish "returned to default" from "held at the clip", and there is no band-level safety filter — 2026-12-31
- **Blocking**: isonome-improvement agent (safety case: `TensionEventType` has FEEDBACK_APPLIED / DEFAULT_ADJUSTED / OSCILLATION_DETECTED / COOLDOWN_APPLIED / CONVERGENCE_SHIFTED / RESET but no CLIPPED event, so the clamp — which binds 10.2% of steps and holds an axis on the wall on 54% of noisy ticks — is invisible in the audit trail; `_check_oscillation` is a monitor embedded in the update path with no authority, and `SafetyGovernor` gates lifecycle mode, not trajectories; no component owns "is this axis inside the declared band")
- **Waiting for**: research complete (`isonome-framework/research/safety-constrained-autonomy.md` — §7, §Design sketch, §Roadmap P1/P3)
- **Since**: 2026-12-31
- **Urgency**: low (no physical plant behind the axis; this is a safety-case/traceability gap, and the read-only part is cheap)
- **Research status**: complete
- **Suggested first scope (keep small)**: read-only `EnvelopeAudit` (or `isonome/equilibrium/envelope.py`) that reports per tick: `boundary_axes`, `prospective_clip_binds`, `deadband_open` (stress > 0.3), `damping_min/max`, and `bounded_by ∈ {DYNAMICS, CLAMP}`; add `TensionEventType.CLIPPED` recorded when `clip` changes a target; expose `configured_damping` so an overwritten static field is detectable. Tests pin the probe's numbers on a synthetic trajectory (clip count, boundary occupancy, separation preserved until clip). No control-path change. Phase 2 (separate change): `TensionSafetyFilter(band=0.8)` default off, projection semantics, intervention-rate experiment.
- **Exit question it must answer**: for a declared band `p_max = 0.8`, on what fraction of steps would the filter intervene in the §2 noise regime, and does the filtered trajectory differ from unfiltered by more than the pre-registered MDE? If the intervention rate is < 1%, the band is not binding and that is the finding.
- **Do NOT do in phase 1**: do not make the equilibrium loop the safety mechanism; do not add a CBF/optimizer/QP solver; do not raise `TensionOscillationError` from inside `apply_feedback_batch` (it would leave a torn batch — `_check_oscillation` is called after each axis is written); do not touch the clip bound 1.0; do not retune the deadband threshold 0.3.
- **Detection**: `grep -n "CLIPPED\|EnvelopeAudit\|TensionSafetyFilter" isonome/` empty; `python examples/safety_envelope_probe.py --ticks 400 --seed 0` → boundary occupancy 0.54, prospective clip binds 0.1025, separation max_gap == start_gap
- **Resolution**: PARTIAL — P1 (read-only) RESOLVED 2026-12-31 in iteration-044 (role A). `TensionEventType.CLIPPED` recorded on both feedback paths when the clip changes a step's target (`delta` = signed amount removed); `TensionAxis.configured_damping` persisted (an overwritten static `damping` field is now detectable; pre-044 payloads still adopt the stored value); `isonome/equilibrium/envelope.py` `EnvelopeAudit`/`EnvelopeSample` (boundary_axes, prospective_clip_binds/steps, stress, deadband_open, damping_min/max, static_damping_changed, latched_axes, pinned_axes, `bounded_by()`, `saturated_axes()`, `from_engine`); `TensionEventLog.clip_stats()`; `_step_gain`/`_prospective_target` hoist the step arithmetic. Measured (`examples/envelope_audit_probe.py --ticks 300 --seed 0`): coherent ±0.5 dense = 384 binds / 2400 steps (16.0%), boundary occupancy 17.7%, audit binds == CLIPPED events in log; gaussian σ0.15 dense 4.4% binds / 30.0% occ vs the same amplitude sparse(0.25) = 0 binds (density, not amplitude, is what activates the clamp); pinned_axes fires on all 8 axes for 40/200 burst ticks (first at tick 12, eff 0.95 at the wall) and damping decays back to base in the quiet phase; polluted payload flagged on 8/8 axes, legacy payload not. 49 tests in `tests/test_envelope_audit.py`; 2 dashboard tests flipped to CLIPPED-present; full suite 2656 passed, 4 skipped, 1 env-only mujoco failure. **Still open: P3 band filter, P4 certificate → DEP-020.**
- **Source**: isonome-framework `isonome/equilibrium/event_log.py`, `isonome/equilibrium/__init__.py` (`_check_oscillation` 1645, `apply_feedback_batch` phase 2), `isonome/core/safety.py`; `examples/safety_envelope_probe.py`
- **Consumer note (2026-12-31, dashboard role B)**: the dashboard now reports the read-only part *outside* the framework as `state["safety_envelope"]` (`dashboard/server.py::SafetyEnvelopeProbe`, wrapping the iter-043 `_step_axis` choke point): bindings counted from the pre-clip candidate, per-tick wall occupancy, `clipped_event_type: false`, and a DEP-018 guard (`static_damping_clean` / `latched_axes`, base damping snapshotted before the first tick). It is a stopgap consumer, not the audit: it cannot see a bind that never goes through `_step_axis`, and it cannot mark a persisted pre-fix snapshot. When `EnvelopeAudit` + `TensionEventType.CLIPPED` land, the panel should switch to framework fields and drop the snapshot. Still open — nothing resolved.
