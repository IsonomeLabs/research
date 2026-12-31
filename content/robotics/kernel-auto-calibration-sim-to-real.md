# Kernel Auto-Calibration for Sim-to-Real — Fitting the Physics Kernel to Real Rollouts

**Topic:** 3.3 from Research Directions Portfolio
**Date:** 2026-12-31
**Publishability:** ★★★ (top conference) | **Contribution:** ◆◆◆ (breakthrough potential)
**Status:** Research complete (first deep dive) — resolves the 3.3 dependency referenced by `simulation-software-agentic-robotics.md`

---

## Summary

"Kernel auto-calibration" is the loop that lets the simulation kernel correct its own physics
parameters from real-world rollouts, with no human in the loop: log real trajectories → fit
simulator parameters θ → re-fit → deploy policies trained in the corrected kernel → repeat.
The 2023–2026 literature has turned this from a hand-tuning ritual into a measurable,
mostly-solved engineering problem for legged hardware, and simultaneously shown where it
*stops* working.

**Five load-bearing claims:**

1. **It works with astonishingly little data when the excitation is right.** PACE fits ~49
   parameters per robot from ~20 s of fixed-base (in-air) joint-excitation trajectories and
   then transfers zero-shot to 13 platforms *without randomizing dynamics at all* (Bjelonic et
   al., 2026; 32% Cost-of-Transport reduction on ANYmal). SPI-Active reaches the same regime by
   *optimizing the excitation* rather than the model (42–63% over baselines).
2. **The binding constraint has moved from estimation to identifiability and specification.**
   The estimator is solved (CMA-ES on parallel sims; gradients when the engine is
   differentiable). What is not solved: which parameters are observable from the trajectories
   you actually have, and which part of the gap is *structural* (the parameterization cannot
   express the truth).
3. **The best calibration signal is a likelihood, not a point error.** DROPO (and E-DROPO)
   recovers a *distribution* over parameters by maximizing the likelihood of real data under a
   mixture simulator, and now has consistency proofs; a point-MSE fit has no principled way to
   hand the policy learner the *width* of what it does not know.
4. **What you calibrate is a small, specific set: delay, actuator nonlinearity, friction,
   damping, armature, bias, mass/CoM.** Actuator command delay and torque-speed saturation
   dominate transfer; contact/friction is the least identifiable and most confounding.
5. **Calibration is not a substitute for robustness — it re-shapes it.** A calibrated posterior
   narrows the randomization you need; residual structural error still requires learned
   actuator/residual models or ensemble-uncertainty safety penalties.

Reading of the field: the published frontier is *offline, per-robot, one-shot* calibration with
a point estimate. The open frontier — and the publishable gap — is **continuous in-field
auto-calibration**: a kernel that re-fits while deployed, detects drift, knows when it is no
longer predictive, and reports that uncertainty to the controller.

---

## Deep Analysis

### 1. The problem, stated as an inverse problem

Let the simulator kernel be a parameterized family of dynamics

  x_{t+1} = f(x_t, u_t; θ),  θ ∈ Θ ⊂ ℝ^d

with a nominal prior θ₀ from the URDF/asset. The real robot is f(·; θ*) plus an unmodeled
residual r. Calibration solves

  θ̂ = argmin_θ Σ_k Σ_{t=0}^{H-1} ‖x^r_{t+1,k} − f(x^r_{t,k}, u^r_{t,k}; θ)‖²_{W_x} + ‖θ − θ₀‖²_{W_θ}

over short clips c_k, started from the real state (SPI-Active's H-step sequential prediction
cost). Three distinct error sources fall out, and only the first is fixed by more data:

| Error source | Symbol | Diagnosed by | Fixed by |
|---|---|---|---|
| **Estimator noise** | ‖θ̂ − θ*‖ | posterior width / Fisher information | more or better-excited data |
| **Non-identifiability** | rank deficiency of the FIM | FIM eigenvalues | different excitation, fewer params |
| **Structural misspecification** | r ≠ 0, independent of θ | held-out residual with significant autocorrelation | changing the model class |

Most papers report only the first. The second is real: "Tune to Learn" (RSS 2026) shows
system-identification error under *identical* data collections varies by more than an order of
magnitude across controller-gain regimes — stiff, overdamped gains give the lowest modeling
error, because the closed-loop dynamics excite the parameters differently. **Calibration quality
is a property of (robot, controller, excitation) jointly, not of the robot.**

### 2. What to calibrate: the parameters that matter

Across identification studies the same small set recurs, and the same one dominates:

| Parameter family | Typical identified value | Why it matters | Identifiability |
|---|---|---|---|
| **Actuator command delay** | 24–40 ms (PACE); 0.1–0.7 s hydraulic (suspension study); 4–12 steps | **single most transfer-relevant term** | good, with fast commands |
| Torque-speed / saturation curve | PMSM energy model, torque-speed | limits high-velocity authority | good, needs speed sweeps |
| Coulomb friction + viscous damping | per-joint, 2 params each | gait efficiency, sticking | confounded with each other; needs velocity reversals |
| Armature / rotor inertia | per-joint scalar | effective inertia in PD loop | good with free-swing (in-air) data |
| Joint bias / zero offset | per-joint angle | systematic posture error | trivially identifiable |
| Mass, CoM, inertia | per-link | contact forces, balance | poor from in-air data; requires contact |
| Friction coefficient μ | per-pair | slipping, manipulation | **worst**; state- and velocity-dependent |

Note the scale: **d ≈ 5–50**, not thousands. PACE uses ~49 parameters for a legged robot;
SPI-Active identifies a similarly compact set on Go2 and G1. Any calibration routine in the
isonome sense should start with the delay/actuator/friction triage, because that is where the
measured transfer gains come from.

### 3. The signal menu — ranked by what it buys you

| Signal | Method | Estimator | Needs | Recovers | Empirical standing |
|---|---|---|---|---|---|
| Trajectory MSE (point fit) | SPI, PACE, Isaac `manipulator` | CMA-ES, Levenberg-Marquardt | no gradients needed | θ̂ (point) | strong, default |
| Distributional distance | Wasserstein / MMD (Miller et al. 2025) | CMA-ES | real trajectories | θ̂ robust to phase misalignment | good, tolerant of distributional drift |
| Likelihood / posterior | BayesSim, DROPO, E-DROPO | mixture-density estimator; gradient-free | offline dataset | **p(θ\|data)**, full covariance | best zero-shot transfer in comparisons; now provably consistent |
| Performance / return | BayRn (Bayes-opt over distribution params) | Gaussian-process BO | real returns (sparse) | no explicit system ID | data-efficient but sparse signal; "indirect SysID" |
| Gradients | DiffTaichi / gradSim / DPSI / OrbiSim / Isaac differential Featherstone | Adam / SGD | differentiable engine | θ̂ | fast and sample-efficient; gradients through contact are the known failure mode |
| Causality-guided | COMPASS | learned differentiable map (env params → trajectory discrepancy) | offline + sim | which params explain the gap | improves scaling vs. direct search |
| Online latent | RMA / flow-matching decoders | adapter network | sim randomization | ẑ_t ≈ θ* online, sub-second | handles *changing* dynamics, no explicit parameters |

Two practical readings:

- **Prefer likelihood over point MSE** whenever the downstream consumer is a policy or a gate
  that must represent uncertainty. DROPO's Gaussian p_φ(ξ) = N(μ, Σ) is both an estimate and
  the exact DR distribution to train against. E-DROPO adds an entropy bonus to stop Σ from
  collapsing; the consistency theorems (weak and strong, ICLR 2026) formalize the collapse to
  (ξ*, 0) as N → ∞ — i.e. **calibration is a limit we approach, not a state we reach.**
- **Gradient-free CMA-ES on massively parallel sims beats elegant differentiability** in
  practice for contact-rich systems, because the engines that are fast (Isaac Gym/Lab, MuJoCo
  MJX, Brax) are mostly non-differentiable or differ only approximately. Isaac Lab ships both
  paths (Adam on differentiable Featherstone for in-air, Levenberg-Marquardt for free-space
  manipulator identification) — a good indication that the community treats them as
  complementary, not competing.

### 4. Identifiability is per-trajectory, and that is the real design lever

Two 2026 results make this sharp:

- **Certified exciting trajectories** (Roux et al., 2026): design trajectories that make every
  parameter identifiable *in as little time as possible*, then certify that the FIM is
  well-conditioned before you go to hardware. This reframes data collection as experiment
  design, not data collection.
- **SPI-Active** maximizes the Fisher Information of collected trajectories by optimizing the
  *commands* of a pre-trained multi-behavior policy (hierarchical, so exploration stays safe).
  It is the strongest available evidence that excitation optimization is worth more than
  estimator sophistication: the gains (42–63%) come from informativeness, not from a better
  optimizer.
- **RS2R** ("Recursive Sim-to-Real", 2612.46234) makes the same point in reverse: the simulator
  stays predictive only along the manifold of trajectories actually played, and explicitly
  reports *where the simulator stops being predictive* as the limit on further self-improvement.
  Calibration therefore cannot be certified globally — only locally, in support of the data.

**Consequence for a kernel design:** the calibration object should be a triple
(θ̂, Σ̂, support) where *support* is the trajectory family the estimate is valid for. A point
parameter vector with no support statement is an overclaim.

### 5. The structural ceiling

Calibration cannot fix what the parameterization cannot express. Evidence:

- Hwangbo et al. (2019) replaced the *analytic actuator model* with a learned network — the
  step that made ANYmal zero-shot transfer work — because actuator losses were not expressible.
- DROPO is explicitly reported to "find a distribution capable of compensating for an
  unmodeled phenomenon": the fit absorbs structural error into parameter values. That is
  dangerous — it is a compensating fit, and it will not generalize off the support.
- Tac2Real (2603.28475) makes the confound explicit: real measurement parameters (k_real) are
  *also* unknown, so you cannot attribute a gap to the simulator alone. It calibrates both
  sides by alternating minimization. **Any calibration claim without a statement of what is
  held fixed is unfalsifiable.**
- COMPASS attacks the structural part directly by learning the causal map from parameters to
  gap rather than assuming monotone per-parameter effects.

So a calibrated kernel is well-described as

  gap_remaining(θ̂)  =  bias_struct(C)  +  bias_estimator(θ̂; data)  +  variance_estimator(Σ̂)

where C is the model class. The first term is a research problem, the second is a design
budget, the third is what a posterior gives you for free. Reporting only the third term is the
most common overclaim in this literature.

### 6. Closed-loop co-evolution: the loop the kernel wants to be

RS2R is the clearest instance of the loop we mean by "auto":

1. train a residual policy in the current simulator (safe RL, starting from the best real rollout);
2. keep the played trajectories fixed and re-fit the simulator's physical parameters to what the
   robot actually did;
3. restart from the best real behavior; repeat.

It succeeds end-to-end on a 54-joint bimanual piano task with no teleoperation and no robot
demonstrations, and — more usefully — it reports the *stopping rule*: new rounds stop helping
when the newly visited trajectories leave the region where the last fit was valid. That is the
identifiability statement from §4 reappearing as an algorithm-level convergence criterion.

Benchmarked against this, everything else in the literature is *one-shot*: collect, fit, train,
deploy, and hope. The gap between one-shot and recursive is the publishable space.

### 7. Design sketch: a CalibrationKernel

A minimal kernel-level abstraction that captures the above, phrased so it could live in a
physics kernel or an agent runtime:

```
CalibrationKernel:
  state:    θ̂, Σ̂ (posterior), support (trajectory family), last_accepted_at
  ingest:   real rollout (x, u, timestamps) → clip dataset
  score:    held-out H-step rollout MSE  +  log-likelihood
  propose:  θ' ~ optimizer  (CMA-ES on parallel sim, or gradient if engine allows)
  excite:   request trajectory that maximizes FIM  (if budget allows)
  accept:   accept θ' only if held-out loss improves AND posterior stays consistent
  guards:   (a) drift alarm when residual autocorrelation > τ
            (b) refuse to calibrate outside support
            (c) roll back on regression in closed-loop performance
            (d) never re-fit more parameters than the FIM supports (rank test)
  emit:     (θ̂, Σ̂, support, residual) → controller / policy / safety gate
```

Required guards, each motivated by a specific failure in the literature:
- **rank test** (never fit d params from rank-r FIM): certified-exciting-trajectories result;
- **support check**: RS2R's "where the simulator stops being predictive";
- **drift alarm**: non-stationarity is documented (wear, temperature, payload); online latent
  adaptation (RMA) exists precisely because parameters change after deployment;
- **compensating-fit refusal**: DROPO's evidence that a fit will happily absorb structural error;
- **ensemble-disagreement safety**: SPiDR (NeurIPS 2025) links constraint violation to
  *uncertainty* about the gap, quantified as disagreement among randomized dynamics models — so
  the guard that matters is the one that consumes Σ̂, not merely θ̂.

### 8. Evaluation protocol (what a paper must report)

No shared benchmark exists for calibration (the QML analogue is topic 1.6). A minimal scoring
protocol, assembled from what the strongest papers report:

| Quantity | Why it stops a false claim |
|---|---|
| d (number of params), and which families | hides dimensionality, invites overfitting claims |
| real data seconds, excitation type, FIM condition number | separates estimator quality from experiment design |
| held-out H-step rollout error vs. real (not train MSE) | train MSE is uninformative once fit is compensating |
| posterior width Σ̂ vs. error ‖θ̂ − θ_true‖ | detects overconfidence / variance collapse |
| zero-shot policy return, and SRCC | links calibration to the only thing that matters |
| **whether dynamics randomization was still used** | PACE's headline is "no randomization" — report it explicitly |
| calibration *utility*: Δpolicy return / Δ real-data seconds | cost-effectiveness of the loop |

The last row is the missing headline metric: most papers report "our gap is smaller", almost
none report "our gap is smaller per dollar of real hardware time".

### 9. Failure modes (checklist)

1. Confounded parameters — friction ↔ damping ↔ delay absorb each other (needs reversals/sweeps).
2. Compensating structural fit — the estimate is good on the support, wrong off it.
3. Overfitting to the current policy's trajectory manifold — the fit degrades exactly when the
   policy improves and changes its behavior (this is why PACE prefers fixed-base excitation: it
   is policy-independent).
4. Optimizer-only thinking — 42–63% came from excitation, not the optimizer.
5. Differentiability ≠ correctness — differentiable engines are still simplified (OrbiSim note:
   differentiability trades physical accuracy); contact gradients are the weak point.
6. Calibration to the wrong target — sim-to-sim calibration validates nothing about reality.
7. Non-stationarity — wear, temperature, payload; one-shot fits decay silently.
8. Claim inflation — reporting Σ→0 as "we reached reality" when bias_struct survives.

### 10. Open problems

1. **Continuous in-field calibration** with drift detection and a provable stopping/restart rule
   (RS2R is the only recursive instance; it is open-loop across rounds).
2. **Identifiability-aware parameterization**: choose d and the functional form from the FIM and
   the residual autocorrelation, rather than from the URDF.
3. **Joint sim/real calibration** under unknown real measurement parameters (Tac2Real's
   alternating minimization is a first step; when is the fixed point unique?).
4. **Active excitation for manipulation and contact-rich tasks** where safety forbids free
   exploration (SPI-Active is locomotion; manipulators remain open).
5. **Calibration-aware policy learning**: training against the posterior (DROPO) vs. the point
   estimate — how much of the remaining benefit is simply "we used Σ"? 
6. **A calibration benchmark** with ground-truth parameters and controlled structural
   misspecification (no such shared benchmark exists).
7. **Multi-agent and cognitive simulators**: calibrating the *interaction* dynamics of a fleet
   or an agent framework (see §Cross-Domain Impact) has no literature at all.

---

## Cross-Domain Impact

### IsonomeLabs / isonome-framework — the framework is a simulator and has never calibrated itself

The framework's `ConfidenceCalibrator` calibrates *confidence for outcomes*. It has no analogue
for calibrating the *dynamics parameters* of its own tension-axis controller against observed
behavior. That is precisely the kernel-auto-calibration problem. The mapping is one-to-one:

| Sim-to-real concept | isonome-framework counterpart |
|---|---|
| θ (≤50 physics params) | per-axis controller params: response gain, damping, decay rate, saturation/threshold, deadband, tick latency |
| fixed-base joint excitation (PACE) | controlled probe actions whose *only* purpose is to excite one axis — the kind of thing `AttentionBudget` already pays for |
| Fisher information / experiment design | attention-budget allocation: which probe maximizes information per unit of budget |
| posterior p(θ̂, Σ̂) | calibration confidence per axis (mean, variance), not one scalar |
| held-out H-step rollout error | prediction error of the next-k-tick tension trajectory, on held-out episodes |
| acceptance test | a gate exactly like `DelegationGate`: accept a re-fit only at MODERATE+ confidence |
| structural residual | axis behaviour the parameterization cannot express (needs a residual/learned term) |
| SPiDR ensemble-uncertainty safety | gate that refuses to trust an axis whose parameter posterior is too wide |

Concrete, bounded first step (registered as DEP-009): a **read-only CalibrationKernel estimator**
— accumulate (state, param) evidence per axis, fit one scalar per axis by least squares on
held-out tension-style trajectories, emit a posterior width, and never write to the controller.
It answers one question: *do the framework's axis parameters predict the agent's next few
ticks better after fitting?* If the answer is no, the framework's dynamics are structurally
misspecified and no amount of fitting will help — which is itself a valuable finding.

Two things the framework can contribute *back* to the literature, which is why this is a
★◆◆◆ topic rather than a survey:
- **the calibration loop is already instrumented** — every tick is logged and replayable, so
  "real data" costs nothing (no 20 s of fixed-base excitation; the agent just ticks).
- **the excitation cost is explicit** — attention budget gives a priced probe, something no
  robotics paper has. Calibration-utility-per-unit-attention is a novel metric.

### QML (topics 1.6 and 1.3)

Device calibration and simulator calibration are the same inverse problem. Topic 1.6's
hardware penalty H_penalty = exp(−α·depth·2q_error − β·qubits·readout_error) is an *unfitted*
prior; the same machinery here (likelihood-based fit, posterior on device error rates,
excitation = circuit family) would make it a posterior. Topic 1.3's noise-aware simulation needs
the same: a QML simulator calibrated against device rollouts is the quantum analogue of
"kernel auto-calibration". Two citable cross-links: identifiability of gate-error parameters
needs diverse circuits (the FIM argument), and structural error in device noise models (correlated
T1/T2, crosstalk) cannot be absorbed by a depolarizing parameter — same ceiling, same lesson.

### Safety / certification

SPiDR's link (constraint violation ↔ uncertainty about the gap) is the formal bridge from
calibration to safety: a calibrated posterior isn't bookkeeping, it's the input to a provable
safety penalty. Any deployment story that says "we certified the controller" and cannot produce
a Σ is incomplete.

---

## Literature

**Sampling-based / black-box identification (current frontier)**
1. Bjelonic, Tischhauser, Hutter (2026). *Towards bridging the gap: Systematic sim-to-real
   transfer for diverse legged robots.* arXiv:2509.06342 / IJRR. — PACE; ~49 params, fixed-base
   excitation, ~20 s data, CMA-ES, 13 robots, no dynamics randomization, −32% CoT.
2. Sobanbabu, He, He, Yang, Shi (2025). *Sampling-Based System Identification with Active
   Exploration for Legged Robot Sim2Real Learning.* arXiv:2505.14266 / CoRL 2025. — SPI-Active;
   Fisher-information excitation over commands of a pre-trained policy; +42–63%.
3. Miller, Yu, Brauckmann, Farshidian (2025). *Optimizing Simulation Parameters with
   Distributional Measures.* arXiv:2504.17857. — Wasserstein/MMD scoring for CMA-ES (Spot).
4. Roux, Gatineau, Bonnet, Flayols, Stasse, Souères (2026). *Certified Exciting Trajectories to
   Identify the Limbs of a Full-Size Humanoid for Sim-to-Real Imitation.* arXiv:2612.33252.
5. Kang et al. (2026). *Enhancing Sim-to-Real Transfer for a High-Gear-Ratio Quadruped Robot via
   Extended Actuator Dynamics Identification.* Machines 14(9):1031. — mixed-integer CMA-ES for
   integer delay.
6. NVIDIA Isaac Sim (2026). *System Identification Extension* — recipes:
   `drive_calibration_inair` (Adam, differentiable Featherstone), `manipulator`
   (Levenberg-Marquardt); parameter families incl. log-Cholesky inertia, command delay.

**Probabilistic / offline adaptive domain randomization**
7. Ramos, Possas, Fox (2019). *BayesSim.* arXiv:1906.01728. — likelihood-free posterior over
   simulator params; posterior wider than truth (over-estimates variance).
8. Tiboni, Arndt, Kyrki (2023). *DROPO: Sim-to-Real Transfer with Offline Domain Randomization.*
   arXiv:2201.08434. — likelihood-based fit of p_φ(ξ)=N(μ,Σ), gradient-free, best zero-shot in
   published comparisons, "compensates for an unmodeled phenomenon".
9. *Provable Sim-to-Real Transfer via Offline Domain Randomization* (ICLR 2026). arXiv:2506.10133.
   — weak/strong consistency of ODR: φ̂_N → (ξ*, 0); E-DROPO entropy bonus.
10. Muratore, Eilers, Gienger, Peters (2020). *Bayesian Domain Randomization (BayRn).*
    arXiv:2003.02471. — BO over the *distribution* params from sparse real returns.
11. *RF-DROPO* (2026). arXiv:2612.34831. — soft-robot ADR from as few as one real trajectory.
12. Tac2Real (2026). arXiv:2603.28475. — alternating minimization of sim and real parameter
    sets; acknowledges real measurement params are themselves unknown.

**Differentiable physics & structural identification**
13. Hu et al. (2019–2020) DiffTaichi; Murthy et al. (2021) gradSim (ICLR); DPSI (IJRR 2025,
    elastoplastic); *A Review of Differentiable Simulators* (2024) arXiv:2407.05560.
14. Huang, et al. (2023). *COMPASS: What Went Wrong? Closing the Sim-to-Real Gap via
    Differentiable Causal Discovery.* PMLR v229. — causal map env-params → gap.
15. Hwangbo et al. (2019). *Learning to Walk in Minutes Using Massively Parallel Deep RL* — learned
    actuator network replacing analytic model; zero-shot ANYmal.
16. *OrbiSim* (2026) arXiv:2605.16395 — world-model as differentiable engine; notes
    differentiability trades physical accuracy.

**Transferability, gap metrics, safety, theory**
17. Muratore, Ramos, Turk, Yu, Gienger, Peters (2022). *Robot Learning From Randomized
    Simulations: A Review.* Front. Robot. AI. — DR ↔ SysID framing; SOB; SPOTA.
18. Muratore, Gienger, Peters (2019/2021). *Assessing Transferability from Simulation to
    Reality for RL.* arXiv:1907.04685 — Simulation Optimization Bias.
19. Zhang et al. (2020). *Predicting Sim-to-Real Transfer of RL Policies with Probabilistic
    Dynamics Models.* arXiv:2009.12864 — NLL-of-target-trajectories as transfer metric.
20. Kadian et al. (2020) — Sim-vs-Real Correlation Coefficient (SRCC).
21. *The Reality Gap in Robotics: Challenges, Solutions, and Best Practices* (2025) arXiv:2510.20808.
22. SPiDR (NeurIPS 2025) — unsafe transfer ↔ uncertainty about the gap; ensemble disagreement.
23. *Tune to Learn: How Controller Gains Shape Robot Policy Learning* (RSS 2026) — SysID error
    varies >10× with controller gains.
24. Kumar, Fu, Pathak, Malik (2021). *RMA: Rapid Motor Adaptation.* RSS — online latent
    extrinsics, sub-second implicit system identification.

**Closed-loop / recursive**
25. Hu, Yong, Yang, Chai, Ma, Li, Cao, Li (2026). *Recursive Sim-to-Real: Co-Evolving a
    Simulator and a Policy through Physical Self-Improvement.* arXiv:2612.46234. — alternating
    policy/parameter optimization, 54-joint bimanual piano, reports where the simulator stops
    being predictive.

---

## Ratings

| Dimension | Score | Note |
|---|---|---|
| **Quality (1–5)** | **4** | Primary sources read directly for the load-bearing numbers (PACE, SPI-Active, ODR theory, RS2R); several 2026 preprints are unrefereed. Confounder analysis and the support/posterior framing are my synthesis, not quoted. |
| **Publishability** | ★★★ | The *recursive in-field* loop plus calibration-utility-per-attention is a top-conference shape; the survey half alone is workshop-grade. |
| **Contribution** | ◆◆◆ | Only paper that (a) reframes calibration as an identifiability-budget problem and (b) closes the loop on an agent runtime where data is free and excitation has a price. |

**Confidence:** high on the empirical claims (multiple independent sources agree); medium on the
"structural ceiling" formalism (synthesized from three papers, not a theorem); low on any claim
about what isonome should *expect* from self-calibration without running the DEP-009 estimator.

**Would reuse:** yes — §7 design sketch and §8 evaluation protocol are directly actionable.
