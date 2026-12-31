# Layer Importance Analysis in Hybrid Quantum–Classical Models

**Topic:** 1.2 from Research Directions Portfolio
**Publishability:** ★★★ (top conference — methods paper / position paper)
**Contribution:** ◆◆◇ (solid synthesis; the protocol is new, the evidence is not)
**Date:** 2026-12-31
**Status:** Research complete — first deep dive
**Self-rated quality:** 4/5 (broad primary-literature base, 30 sources; no original experiments run)

---

## Summary

"Which layers benefit most from quantum acceleration?" is three questions wearing one coat, and almost every paper that answers one answers it as if it were another:

1. **Assignment** — at which position in a classical pipeline does a quantum component earn its cost?
2. **Redundancy** — given a circuit, which gates/parameters can be removed with no change in the function class?
3. **Attribution** — given a measured hybrid result, is the quantum component responsible for it?

The literature on (2) is mature, quantitative and unambiguous. The literature on (1) is contradictory **by construction** and only becomes consistent once you notice that placement is reported without the two variables that actually control it: the *width of the representation entering the circuit* and the *strength of the classical control at the same position*. The literature on (3) is the youngest and is where the field's credibility currently sits — the single most informative number found in this survey is that a trained quantum circuit and the *same circuit with its parameters frozen* are equivalent to within 0.03 annualised Sharpe at p = 0.0055.

**Five findings that reorganise the question:**

**F1 — "Importance" in a hybrid model is a counterfactual, not a property of a layer.** The only identifiable quantity is a *replacement contrast*: exchange the quantum module for a classical module at the same position, on the same inputs, with matched capacity. A survey of 101 Earth-observation QML studies found 41 that do this correctly, and among them 19 favour the quantum/hybrid model, 2 favour the classical one, 12 are comparable and 8 are mixed — and **none establishes advantage under matched information and resource budgets** [1].

**F2 — The controlling variable of placement is not position, it is bandwidth.** A variational circuit can only ingest what fits through its qubit budget: 4–8 qubits means a 16–256-dimensional latent, and the classical path has to do the compression. That single constraint explains the "contradictory" placement results: the bottleneck of a U-Net (lowest spatial resolution, highest channel depth) [2], the reduced feature vector of a tabular pipeline [3], the low-dimensional code of an autoencoder [4] and the classifier head of a small backbone [5,6] are all the same *low-width* site. Placement studies that report "middle is best" [7], "bottleneck is best" [2], "early is best" [4] and "tail is best" [6] are not disagreeing about geometry; they are agreeing about width and disagreeing about which encoder had already discarded the task-relevant information.

**F3 — What the quantum layer actually contributes is a spectral prior, not capacity.** A VQC is a truncated Fourier series in its inputs [8,9]; multivariate universality of hybrid models comes mostly from the classical pre/post structure, with the quantum part acting as the nonlinearity [10]. The productive division of labour is therefore: classical layers for feature extraction and non-harmonic residual, quantum layer as a compact parameter-efficient basis for the periodic / band-limited / low-frequency part [11,12]. Where the task has that structure — Fourier mode mixing in neural operators [13], periodic-plus-spike time series [14] — the quantum layer is cheapest per parameter; where it does not, it is a nonlinearity that a matched classical layer usually matches [1,15].

**F4 — Training a quantum layer is currently indistinguishable from freezing it, and that is the test to run.** In a six-condition ablation (trained circuit, frozen circuit, parameter-matched classical surrogate, no circuit, circuit-only trained/frozen) through one code path, the trained-versus-frozen difference on 500 out-of-sample days is bounded inside 0.03 annualised Sharpe (p = 0.0055, minimum detectable effect 0.02). The circuit is *equivalent* to a frozen random feature, not merely "not significantly better". No condition is distinguishable from zero (best Deflated Sharpe Ratio 0.17) [16]. Anything called layer importance in a hybrid model should first survive this equivalence test.

**F5 — Pruning is solved locally and expensive globally.** Quantum-Fisher-information and tangent-space methods remove the majority of parameters with no loss in effective dimension: 126 parameters and 14 of 40 layers removed at constant D_C on 6 qubits [17]; >90% of trainable parameters removed in one shot with performance preserved or improved [18]; ≥25% parameter reduction while *improving* trainability out of a barren plateau [19]. Meanwhile the *systems* cost of a placement varies by four orders of magnitude at fixed model quality: on one Sentinel-2 tile at 1,000 shots/evaluation and 10 kHz shot rate, a per-pixel circuit takes ~140 days, a local 2×2 filter ~35 days, and a bottleneck circuit ~50 minutes [1]. Pruning gate count is a rounding error next to choosing the wrong site.

**Proposed protocol (QLAP-4)** — a four-stage assignment procedure with a falsification rule, described in §5:

| Stage | Question | Test |
|---|---|---|
| S0 Control | What does the best classical module at this position score? | parameter-matched same-position replacement [1,16,13] |
| S1 Sweep | Which positions are even eligible? | width ≤ qubit budget; sweep positions at fixed *circuit calls*, not fixed accuracy |
| S2 Identify | Is the circuit learning anything beyond a random feature? | trained vs frozen vs absent, equivalence bounds, pre-registered MDE [16] |
| S3 Assign | Is the surviving benefit worth the call multiplier? | cost C = N_u·G·S/R at the position's call count [1] |

Decision rule: assign the quantum layer only if (i) the same-position, parameter-matched classical control does not recover the effect, (ii) trained is separable from frozen beyond the pre-registered MDE, and (iii) the position's circuit-call multiplier is affordable. Any study that reports a placement without (i) has not measured importance.

---

## 1. What "layer importance" can mean, precisely

Classical layer-importance work (magnitude pruning, Taylor/LRP scores, depth pruning, layer-wise sensitivity) assumes a layer's importance is measured by the loss change when you *remove its contribution*. In a hybrid model that definition breaks in three specific ways:

**1.1 Removal is not a well-defined counterfactual for a quantum layer.** A parameterised gate at θ = 0 contributes the identity to the unitary, so a "zero-importance" quantum parameter leaves a structurally different but functionally identical circuit; conversely a gate with θ ≈ 0 can still have a large loss gradient through entanglement. The amplitude-pruning literature hits this directly: Q-AGASP notes |θ| is "a weak structural proxy", and it is "unreliable in isolation" [20]; Sim et al.'s PECT uses magnitude-based thresholds *only* because it drops the gate entirely rather than zeroing it [21]. In a QNN, the natural analogue of "effective width" is the **rank of the quantum Fisher information matrix**, not the parameter count [17,22].

**1.2 A quantum layer never sits alone.** Every published hybrid result is a joint result: classical encoder + circuit + classical head, all trained end-to-end. This has an identification consequence — a result can be consistent with (a) the circuit learning a useful nonlinearity, (b) the circuit acting as a fixed random feature, (c) the classical encoder doing all the work, or (d) sampling noise [16]. Until the controls of §4 are run, "layer importance" attaches to the wrong component. The remote-sensing review's most useful contribution is a ranking of control strength: a *replacement* (classical module at the same position, same inputs) is the strongest; an *ablation* (remove the quantum module) leaves the capacity argument open; comparisons against other classical models prove nothing about the quantum component; "no classical comparator" is not evidence [1].

**1.3 Importance is position-relative, not layer-relative.** The same circuit placed at a different site has a different call count, a different input width, a different classical control, and a different Fourier content available to it. There is no such object as "the importance of a variational layer" independent of placement.

This decomposition is the paper-shaped gap. The portfolio asked for "systematic pruning/assignment protocols"; pruning has protocols (§3), assignment has case studies (§2), identification has a protocol (§4) but it is one paper old. Nobody has written the unified protocol. That is the contribution offered here.

---

## 2. Placement: the evidence, reconciled

### 2.1 The case for the middle / bottleneck

**QuFeX / Qu-Net** (Jain & Kalev, *Quantum Sci. Technol.* 11, 015017, 2026) is the clearest design-rationale statement in the literature [2]:

- At the bottleneck of a U-Net, spatial resolution is lowest and channel depth highest, so a quantum layer can function "similarly to a bottleneck, compressing information while preserving essential details for the final stages of processing";
- it gives the flexibility to tailor hyperparameters — in particular the size of the input to the circuit — to the available quantum resources;
- parallel mixing of *k* feature maps costs *O*(1) circuit calls, so the parameter count (4 trainable parameters for an 8-qubit single layer) is **independent of the number of qubits**, decoupling capacity from hardware limits.

The authors explicitly name the open question: "these variations underscore the need for a comprehensive study of optimal quantum layer placement in hybrid networks, as well as a systematic approach to constructing effective quantum layers" [2].

Corroboration: a placement sweep over 10 hybrid quantum-classical CNN configurations on a QR-code (quishing) task found the mid-level substitution (C-Q-C-C) delivered the highest F1 and AUC, with early (Q-C-C-C) and late (C-C-Q-C) both above the all-classical baseline but short of mid-level [7]. QFireNet's re-implementation of QuFeX on Sen2Fire states the same rationale ("spatial resolution is lowest there (32×32 for a 512×512 input) while the channel depth is highest") and adds a caution that matters for assignment: ansatz design mattered more than qubit count — 8 qubits/1 layer F1 30.79 vs 4 qubits/2 layers 27.43, and a different 4-qubit 2-layer ansatz (QB-Net, 31.18) beat both [23].

### 2.2 The case for early

An HQC autoencoder study for network intrusion detection swept quantum-layer placement inside the encoder and concludes early placement (near the encoder input, before significant dimensionality reduction) yields significantly better results than late-stage placement, and that the two factors with consistent impact across the full ablation grid were early quantum placement and reconstruction-error scoring [4].

### 2.3 The case for late / the head

A four-paradigm CIFAR-10 study (PQC as front-end feature extractor vs back-end classifier, on CNN and ViT backbones, plus "reversed" CNN-QNN and QNN-ViT) concludes that for CNN-based hybrids a quantum classifier at the tail end is "a much more viable and efficient approach" — the classical backbone learns the representation and the circuit decides [6]. A related CERN dielectron regression study (hybrid vs quantum-centric, three ansätze each) finds richer expressivity and improved accuracy from the "classical harness over the quantum layer" while "purely quantum layers face challenges under NISQ constraints", concluding that quantum layers "may serve best as feature transformations within this hybrid pipeline" [24].

### 2.4 The negative-control side

The largest controlled study found by this survey systematically varies classical pre-processing depth, latent width, encoding, entanglement and observable over three medical modalities (1D ECG, 2D breast ultrasound, 3D chest CT; 5-fold CV, noise-free simulation) [15]:

- **Deeper classical pre-processing helps** — 3conv vs 1conv p < 0.01 and 3conv vs 0conv p < 0.001 on 2D; 3conv vs 0conv p < 0.01 on 3D. In the 1D modality the pre-processing depth is not significant.
- **Smaller latent is better**: 16 dims generally beat 256 dims for hybrid models (p < 0.001 in 1D).
- **The classical reference wins**: "across all modalities and both latent dimensions, the purely classical models consistently achieved significantly higher median performance than the hybrid models (p < 0.001 in most comparisons)".
- Amplitude encoding > angle encoding; QCNN best median on 2D/3D; Ang-Arb worst; entanglement effect positive but not significant; hybrid models have considerably wider interquartile ranges.
- Best hybrid configuration occasionally beats classical (Amp-Gen with 0conv, 16 dims, entanglement, global observable on MIT-BIH).

So the layer that carried performance in the most careful study to date was the *classical* one, and the quantum layer's best showing came with the *weakest* classical pre-processing (0conv) — the configuration where the circuit had to do the most. That is the shape of a substitution, not an addition.

### 2.5 Reconciliation: two variables, one latent constraint

| Study | Reported optimum | Width at the site | Classical control strength there |
|---|---|---|---|
| Qu-Net [2] | bottleneck | lowest (4×4 grid, 16 cells) | weak (a small conv block) |
| Quishing sweep [7] | mid (128→64) | medium | medium |
| NIDS autoencoder [4] | early (pre-reduction) | low, before reduction | weak |
| CIFAR-10 [6] | tail classifier | low (class logits) | weak (linear head) |
| Medical HQNN [15] | n/a — classical wins | 16 > 256 for hybrid | strong (3conv) |
| NAS for PPO [25] | classical dominates; best hybrid 11th | searched | searched |

Both columns move together: **the quantum circuit is favoured where the site is *narrow* (so the qubit budget is not violated and the call count is small) and where the classical alternative at that site is *weak*.** "Early" and "bottleneck" are the same column value in different coordinate systems. The single dissenting datum — deeper classical pre-processing improved hybrid scores in [15] — is not a contradiction: a stronger encoder produces a more informative *low-width* latent, which is what the circuit needs; the classical model at the same site improved even more.

Two design consequences follow, both stated in the literature and neither yet a design rule:

- **Width matching is the primary constraint.** Angle encoding costs n = d qubits in parallel or proportional depth sequentially; amplitude encoding costs ⌈log₂d⌉ qubits but an exponential state-preparation cost absent exploitable structure (a 64×64×13 Sentinel-2 patch with 53,248 scalars would need 16 qubits and of order 2¹⁶ gates) [1]. Every practical hybrid is therefore a *compression* problem first: the classical path must deliver a task-sufficient representation that fits the register.
- **Information already discarded cannot be recovered.** "A circuit receiving a globally pooled scene vector cannot recover spatial information, such as the location of a cloud boundary, that the encoder has discarded" [1]. This is the failure mode behind early-vs-late disagreement: a late site in a deep backbone may be narrow *and* lossy.

### 2.6 What the quantum layer is for, when it works

The honest theoretical statement is a division of labour, not a speed-up:

- Any QNN is a partial Fourier series in its data [8]; single-qubit data re-uploading models are universal approximators for univariate functions and the multivariate universality of hybrid QNNs "mostly comes from the classical structure", with the QNN acting as the activation σ(x) = e^{−ix} [10].
- Parallel Hybrid Networks — a VQC and an MLP on the same input, linearly combined — show the VQC creating "a smooth sinusoidal foundation" and the perceptrons "fill[ing] the non-harmonic gaps" [11]; on "periodic-plus-spikes" industrial time series the quantum branch supplies the low-frequency Fourier scaffold and the perceptron patches the residuals [14].
- The HQNN review states the claim in its strongest defensible form: the advantage sought is **efficiency rather than capacity** — "an economical route to a spectral structure a classical network could also represent, but typically only with more parameters" [12].
- The architectural consequence is already being tested in neural operators: PH-QFNO partitions Fourier modes across classical and quantum branches [26]; HQ-LP-FNO replaces a fraction of FNO spectral channel-mixing outputs with a mode-shared VQC mixer whose parameter count is independent of the Fourier mode budget, and co-designs a parameter-matched classical bottleneck control [13].

**Therefore:** the layer that "benefits most from quantum acceleration" is the layer whose required function class is (a) narrow in width, (b) periodic / band-limited / low-rank in spectral content, (c) not already computed by a strong classical predecessor, and (d) cheap in circuit calls at that position. That is a *four-condition* filter, not a position index. It is testable, and no surveyed study tests all four.

---

## 3. Redundancy: the pruning literature, which is the mature half

This is where the quantitative results are strongest, and they are directly usable as the "importance" instrument for a circuit at a fixed position.

### 3.1 Geometry-based capacity: QFIM rank and effective dimension

- **Haug, Bharti & Kim, "Capacity and quantum geometry of parametrized quantum circuits"** (PRX Quantum 2, 040309; arXiv:2102.01659) define the circuit's effective/parameter dimension D_C as the rank of the quantum Fisher information matrix and give an algorithm that deletes eigenvectors with eigenvalue zero and re-computes. Worked result: on a 6-qubit, 40-layer PQC, pruning removed 14 circuit layers and 114 parameters to 126 parameters with D_C = 126 unchanged [17].
- **Funcke et al., "Dimensional Expressivity Analysis"** (Quantum 5, 422, 2021) is the tangent-space version: if parameters outnumber the dimension of the circuit manifold, superfluous parameters exist and can be identified and removed — demonstrated on Qiskit's EfficientSU2(3, reps=N) [22].
- **Larocca et al., "Theory of overparametrization in QNNs"** (Nat. Comput. Sci. 3, 542, 2023) makes the regime explicit: overparametrisation is reached when parameter count exceeds the dimension of the dynamical Lie algebra generated by the ansatz, which grows exponentially with depth for generic ansätze [27]. This is the argument for *small* circuits at the assigned site: capacity should be measured against the Lie algebra, not against the parameter count.
- **Symmetry as a capacity argument** (Symmetric Pruning, ICLR 2023): the advantage of symmetric ansätze traces to a high effective quantum neural tangent kernel value *with low effective dimension*, requiring few parameters and shallow depth to reach over-parametrisation, and therefore a benign loss landscape [28]. Importance here is a *training-dynamics* property, not an accuracy property.

### 3.2 Sensitivity-based gate pruning: what the ranking criteria are worth

- **Q-AGASP** (trainability-aware gate pruning, 6-qubit noiseless testbed): ranks parameterised gates by gradient-weight sensitivity × quantum activation, plus a QFI-motivated variant targeting parameters with low gradient variance. Reports that the gate-selection criterion "plays a substantial role in preserving the optimization landscape of compressed circuits", and that seed/initialisation sensitivity dominates pooled variance (~7% std, one seed at 50.6% dense vs 34–36% for two others) [20].
- **LiePrune** (one-shot, structured): dual Lie-group / quantum-geometric representation; gates within a connected component of a closed Lie subgroup are merged into one effective generator chosen by Lie sensitivity S(O) = ‖∇_{X_i}L‖ with a bound on induced functional approximation error; >90% of trainable parameters removed while preserving or slightly improving performance on classification, generative modelling and VQE; scales linearly in gate count. Explicit caveat: chemically structured Hamiltonians (VQE) are substantially more sensitive to subgroup-wise merging than classification benchmarks [18].
- **QAdaPrune**: adaptive threshold chosen during training, prunes at fixed intervals; comparable accuracy with ≥25% fewer parameters, and in some cases *improves* trainability "even if the original quantum circuit gets stuck in a barren plateau" [19].
- **PECT** (Parameter-Efficient Circuit Training): magnitude-based pruning of parameter/gate subsets with a grow-back reallocation step, no prior knowledge of target state; exploited to prepare molecular ground states from heavily over-parameterised ansätze [21].
- **QFIM-based adaptive pruning** (Ohno, QMI 2024): one or zero hyper-parameters; analysis of the generalisation error bound via empirical Rademacher complexity and the classical Fisher–Rao norm shows redundant PQCs are over-parameterised, and for redundant circuits the bound is determined "regardless of the depth" [29].
- **Pruned-ADAPT-VQE** names the three mechanisms by which a parameter becomes dead: poor/incorrect operator selection, operator *reordering*, and *fading* operators whose θ → 0 during optimisation [30]. The middle mechanism is the under-appreciated one: importance is assigned by the optimiser's own path, not only by the ansatz.

### 3.3 The metric trap: effective dimension is geometry, not quality

- **"What Does the Effective Dimension of a Hybrid Quantum Neural Network Actually Measure?"** shows that the scalar practitioners log is the participation ratio of *Pauli-Z output sensitivities*, that each sensitivity is at most n times its QFIM diagonal entry on n qubits, and that a participation ratio of the QFIM *diagonal* overstates the full-matrix PR by an exact factor set by the off-diagonal mass. Conclusion: "the effective dimension therefore describes circuit geometry rather than model quality, so capacity, trainability, and accuracy each need their own diagnostic" [31].
- This is the most directly actionable methodological finding in the whole area: a cheap proxy (diagonal, or parameter-sensitivity PR) is not interchangeable with the quantity it proxies, and using it as an "importance" score will mis-rank layers in a way that is greatest exactly where entanglement is strongest (large off-diagonal mass).

### 3.4 What pruning gives the assignment problem

Pruning answers "how much of this circuit is load-bearing" at *fixed position*. It does not answer "should this circuit exist here at all". Two results bound that question from the other side:

- Gate-count, not depth, is what local depolarising noise scales with (layering analysis of ADAPT-VQE shows depth predicts susceptibility for global amplitude-damping and dephasing, while depolarising error scales with the number of (C)NOTs) [32]. So pruning's benefit is noise-saving only in the regimes where those error channels dominate.
- A width-matched comparison (8 features = 8 qubits, QuFeX inside three self-supervised frameworks on SOCOFing, CIFAR-10 control) explicitly raises the classical-simulability question: 8-qubit circuits are classically simulable, so a win must be attributed to the circuit or to its cost, not to "quantum advantage" [33]. Any assignment protocol for NISQ-scale sites has to state what would have counted as a classical simulable equivalent.

---

## 4. Attribution: the identifiability protocol

The single best-designed study in this survey is a *self-audit*: the authors re-tested their own previously published result with a protocol they describe as built to make the quantum contribution identifiable, and it returned the opposite answer [16]. Elements worth stealing wholesale:

**4.1 Six conditions through one code path.** Trained circuit; frozen circuit (same circuit, parameters frozen); parameter-matched classical surrogate occupying the same block; no circuit (block omitted); circuit alone, trained; circuit alone, frozen. All trained through identical code. This separates the circuit *learning* from the circuit *appearing*.

**4.2 Equivalence testing, not null-hypothesis testing.** "On 500 out-of-sample days two one-sided tests place the trained-versus-frozen difference inside 0.03 annualised Sharpe (p = 0.0055, minimum detectable effect 0.02): the circuit is equivalent to a frozen one, not merely indistinguishable from it." With the circuit as the head's only input the two are equivalent inside 0.25; against the network with no circuit the design resolves only 0.50. **No condition distinguishable from zero** (best Deflated Sharpe Ratio 0.17) [16].

*The methodological point generalises:* a non-significant difference from a baseline is not evidence of absence; only a pre-registered minimum detectable effect and an equivalence bound are. Half the QML placement literature reports the first and reads it as the second.

**4.3 Cost is a property of the trained cell.** Shot budget measured on the trained models' own inputs is 8,192 shots per security to preserve ranking at the median cell, against 256 shots needed on random inputs. The shot requirement is a learned property of the cell, so resource accounting done on random initialisations underestimates inference cost [16].

**4.4 Multiplicity and defensibility.** Four walk-forward folds × five seeds; bootstrap intervals; Deflated Sharpe Ratios; probability of backtest overfitting; family-wise error control; five classical baselines including a gradient-boosted tree; a locked holdout; and re-scoring their own earlier preprint over 241 (not 22) out-of-sample days, which "decomposes the advantage it claimed into four identifiable sources, one of which is a split adjustment applied in the wrong temporal direction that leaves more artefactual returns than performing no adjustment at all" [16].

**4.5 Search does not rescue placement.** Neural architecture search over hybrid spaces does not find winners either: in a regularized-evolution NAS for PPO, classical models dominated the leaderboard and the best hybrid model placed 11th among all unique models [25]. Q-PhotoNAS searches 3.7 × 10¹⁰ configurations and, notably, states two metrics that must both hold for a quantum layer to contribute anything: the layer must separate classes *internally*, and it must add information the classical stream cannot provide [34]. QNAS and the hybrid NAS survey formalise the search space as A = A_enc × A_var × A_meas × A_post with layer-wise rather than gate-wise spaces to keep cardinality tractable [35,36].

---

## 5. Proposed protocol: QLAP-4 (Quantum Layer Assignment Protocol)

A procedure an experimenter can run, with explicit failure criteria. Written so that a negative result is publishable.

**S0 — Classical ceiling at every candidate site.**
For each candidate position p in {early, mid, bottleneck, head} × {widths allowed by the qubit budget}, train the *strongest* classical module that fits there (a parameter-matched surrogate, MLP/conv block of the same width, same code path [13,16]). Record the ceiling. *Fail-fast:* if the classical ceiling is at the noise floor of the task, the experiment cannot detect importance; stop.

**S1 — Width-constrained sweep at fixed circuit calls.**
Only sites where the representation width d satisfies d ≤ 2^n (amplitude) or d ≤ n (parallel angle) are eligible; note the state-preparation cost (O(2ⁿ) CNOTs worst case) [1]. Sweep positions at fixed circuit calls per example, not fixed accuracy, and report the call multiplier relative to the bottleneck. *Reject* any site whose call multiplier exceeds the shot-rate budget: pixel-wise 1.2×10⁸ calls vs bottleneck 3.0×10⁴ on the same tile is a 4,000× difference at identical model quality [1].

**S2 — Identification screen (the non-negotiable step).**
Run the six conditions of §4.1 at the winning site. Pre-register a minimum detectable effect. Report an equivalence bound on (trained − frozen) and on (trained − parameter-matched classical). *Reject the assignment* if trained is equivalent to frozen inside the MDE — the circuit is a random feature and its "importance" belongs to its position and its width, not to its training. Also report the shot budget measured on trained inputs, not on random initialisation [16].

**S3 — Capacity audit and pruning.**
At the surviving site, compute the QFIM rank / effective dimension, and prune parameters in the null space while holding D_C fixed [17,22]. State explicitly which PR was computed — full-matrix or diagonal — and the off-diagonal mass, because a diagonal PR is not a full-matrix PR [31]. Check over-parametrisation against the dynamical Lie algebra dimension rather than parameter count [27]. Re-run S2 after pruning: a circuit that was equivalent to frozen before pruning and separable after is a policy-relevant finding; the reverse is a warning that the "importance" was over-parameterisation.

**S4 — Report the four conditions, not the position.**
The claim to publish is: at site p, width w, circuit calls c, with classical control K at that site, the quantum layer changes metric m by Δ (equivalence bound, MDE), with call multiplier c/c_bottleneck and shot budget s. Position alone is not a result.

**Falsification ledger**

| Claim | What would falsify it |
|---|---|
| "The quantum layer is the important layer" | a parameter-matched classical module at the same site recovers the effect [1,16] |
| "This placement is the right one" | the effect vanishing at fixed circuit calls when at another site [1] |
| "The circuit learned something" | trained ≡ frozen inside a pre-registered MDE [16] |
| "The circuit has high capacity" | a diagonal-PR artefact; check off-diagonal mass [31] |
| "The gain is from quantum structure" | a width-matched classical surrogate (including an exactly simulable 8-qubit equivalent) matching it [33] |
| "A bigger circuit will fix it" | Lie-algebra dimension already exceeded; QFIM rank says redundant [17,27] |

---

## 6. Cross-Domain Impact

### 6.1 For QMLSys (the stated objective of this portfolio)

The unit of accounting should be the **triple (site, width, calls)**, not the layer. Three concrete infrastructure consequences:

- **A placement sweep is a systems benchmark before it is a learning result.** Table 3 of the remote-sensing review — 38 years / 140 days / 35 days / 50 minutes / zero for kernel / per-pixel / filter / bottleneck / training-only placements on one tile, at stated shots and shot-rate — is the most useful table in the surveyed literature precisely because it reports no accuracy at all; the ratios between sites are invariant to the (unknown) shot rate and shot budget [1]. A QMLSys harness should emit this table for any model before any accuracy run.
- **Shot budget must be measured on the model's own inputs.** 8,192 vs 256 shots (trained cell vs random inputs) is a 32× error in the resource estimate, and it is a *learned* property [16]. Any autotuning or benchmarking layer that samples shot requirements at initialisation will systematically under-budget.
- **Circuit calls, not qubits, are the binding constraint at scale.** Qubit count sets width and thus the classical compressor; shot rate sets feasibility of any site that calls the circuit per token/pixel. The two are decoupled in QuFeX (parameter count independent of qubit count through O(1) circuit calls for k feature maps) [2] which is the right template for serving.

### 6.2 For the isonome-framework (the structural analogue)

The framework already assigns expensive resources to components — a metacognition probe, a delegation gate, a rehearsal scheduler, an adaptive damping controller, and now the fleet tension view (DEP-011) — on evidence that they change measured behaviour. The QLAP-4 discipline maps onto a *component-attribution* question the framework currently cannot answer:

- **"Is this component's trained signal distinguishable from a frozen one?"** The isonome analogue of trained-vs-frozen is *learned-vs-fixed*: a calibration profile, rehearsal schedule, or damping coefficient that has been adapted from experience, vs. the same component with its parameters held at their initial values for the episode. `confidence_calibrator`, `MetacognitiveProbe`, `DelegationGate`, `RehearsalScheduler` and `AdaptiveDampingController` are all adaptive components whose value is asserted by construction rather than measured by contrast. The finding from [16] — that a *trained* component can be statistically equivalent to a *frozen* one — is the failure mode to test for, and it is cheap to test: the same episode stream, two arms, the parameter dict frozen vs updated.
- **"A non-significant difference is not evidence of absence."** The framework's quality-feedback loop currently rates runs on behaviour change; the equivalence-bound discipline says a claim of "the component did nothing" needs a pre-registered detectable effect on the same metric. This is exactly the statistical form of the confidence-interval language already in the metacognition work (DEP-003) — an MDE is the width that a confidence interval has to be narrower than for the comparison to mean anything.
- **"Position and width, not the component."** The QML lesson generalises: an expensive component's contribution depends on *where* in the loop it sits (pre-tick vs post-tick; per-axis vs pillar-level) and on the *width* of the signal it consumes (how many axes, how many trials of probe window). Attention budget and rehearsal priority are the framework's width constraints.
- **"Don't use the cheap proxy as the quantity."** The diagonal-PR-for-full-PR trap [31] is the same mistake as using a per-axis scalar (e.g. mean ECE) where a matrix quantity (belief covariance trace) is what the gate actually needs — the open half of DEP-003. Validate a proxy against its target before using it in a decision.

Proposed registration: **DEP-012, component-attribution contrast** (§7 below) — read-only, self-observational, no behaviour change, same shape as the iter-035/037 advisory channels.

### 6.3 For robotics and edge deployment

- Placement is dominated by duty cycle: per-pixel or per-step circuits are infeasible at any plausible shot rate; the bottleneck/token-level site is the only one with a four-order-of-magnitude margin [1]. On a robot arm, 140 days/tile is 140 days/frame.
- Ansatz design dominated qubit count on the one segmentation benchmark that tested both (4-qubit/2-layer QB-Net 31.18 > 8-qubit/1-layer QuFeX 30.79; both > 4-qubit/2-layer QuFeX 27.43) [23] — so the edge design decision is not "how many qubits", it is which ansatz fits the duty-cycle budget.
- Noise scales with gate count (local depolarising) rather than depth for some channels, and pruning is therefore a noise intervention as well as a parameter intervention [32,18].

### 6.4 For the benchmark literature (topic 1.6)

A "layer importance" benchmark is well-defined only if it pins the confounds this survey found: qubit budget vs representation width, circuit calls per example, a parameter-matched same-position classical control, and a frozen-circuit arm. Any leaderboard entry reporting a hybrid accuracy without those four fields is comparing placements to encoders. The six-condition protocol [16] is a ready-made baseline requirement, and its reported Deflated Sharpe machinery is a template for the statistical reporting standard.

---

## 7. Proposed registration for the framework

**DEP-012: No component-attribution contrast (learned vs frozen arm)** — low urgency, read-only.
- **Blocking**: isonome-improvement (any claim that an adaptive component — calibration, probe, delegation gate, rehearsal schedule, damping — changed behaviour is asserted from traces, not from a frozen-parameter contrast on the same episode stream).
- **Waiting for**: this research doc; §6.2 for the mapping.
- **Suggested first scope (keep small)**: a read-only `ComponentAttribution` helper that, for one named adaptive component, replays an episode seed twice (parameters updated vs parameters frozen at their pre-episode values, everything else identical), reports the paired difference on the component's own output metric with an equivalence bound and a pre-registered minimum detectable effect. Writes nothing to any controller; a "frozen arm" that requires no new production code path.
- **Exit question it must answer**: is the adaptive component's output distinguishable from feeding it its own initial parameters, by more than the MDE? If no, the component is a random feature of its position and that is the finding.
- **Do NOT do in phase 1**: do not turn this into a general ablation harness; do not compare arms across different episode seeds; do not report p-values without an MDE.

---

## 8. Open questions

1. **Width vs. site, cleanly separated.** No surveyed study sweeps position *at fixed representation width*. That single experiment — same 16-dim input, same circuit, same parameter count, positioned early/mid/bottleneck/head — would settle whether "middle is best" is geometry or width. It is cheap on simulation and appears to be unrun.
2. **What is the quantum layer's "importance" for a *task* rather than an accuracy?** All the importance evidence is accuracy on classification/regression. For control (robot policies, query scheduling) the relevant quantity is sample efficiency per circuit call, and only the "fewer training data" claims in [15] gesture at it.
3. **Does the trained≡frozen equivalence hold at larger scales and on other tasks?** It is currently one self-audit on financial ranking. Its design deserves replication more than its result deserves generalisation: if trained≈frozen generalises, most published hybrid gains are position+width+parameter-count effects and the field's architecture claims need re-reading.
4. **Pruning the site, not the circuit.** Gate pruning buys percent-level depth savings; site pruning buys 4,000× call savings. Is there a *site*-granularity pruning theory — a way to rank sites by expected complementarity before training anything? The two-criterion statement from Q-PhotoNAS (internal separability + complementarity to the classical stream) [34] is the closest thing to a screening criterion and is untested as a pre-training screen.
5. **An equivalence-test standard for QML.** The field has "significantly better". It needs "different from frozen by more than δ, at confidence γ, on n episodes". Designing that reporting standard — with the MDE, the frozen arm, and the parameter-matched classical surrogate as mandatory fields — is a workshop paper on its own and plausibly a high-citation one.
6. **Off-diagonal mass as a diagnostic of hybrid capacity.** If diagonal-PR overstates full-PR by a factor set by the off-diagonal mass [31], then the *ratio* diagonal-PR/full-PR is a cheap entanglement-sensitive capacity diagnostic that no surveyed paper reports. Worth checking whether it predicts trainability as well as EQNTK does [28].

---

## 9. Literature

**Placement / architecture**

[1] *A Critical Review of Quantum Machine Learning for Remote Sensing: Where Quantum Components Fit and What the Evidence Shows.* arXiv:2612.32658 (2026). 101 studies reviewed; 41 same-placement replacements; 19 quantum / 2 classical / 12 comparable / 8 mixed; none establishes advantage under matched budgets; Table 3 placement-time estimates (38 years → 50 minutes).

[2] Jain, N. & Kalev, A. *QuFeX: quantum feature extraction module for hybrid quantum-classical deep neural networks.* Quantum Sci. Technol. 11, 015017 (2026); arXiv:2501.13165. Bottleneck placement rationale; O(1) circuit calls for k feature maps; 4 trainable params on 8 qubits.

[3] *Design Space Exploration of Hybrid Quantum–Classical Neural Networks.* Electronics 10(23), 2980 (2021). Systematic methodology for designing quantum layer(s) in HQCNNs; input layers reduce dimension before encoding, output layer post-processes.

[4] *Hybrid Quantum-Classical Autoencoders for Unsupervised Network Intrusion Detection.* arXiv:2512.05069. Ablation over placement, measurement, variational vs non-variational, latent regularisation; early placement significantly better than late.

[5] *An Evaluation of PQC Placement as Feature Extractor and Classifier in Hybrid Quantum CNN and ViT Models on CIFAR-10.* Springer (2026). Four paradigms (PQC as front-end feature extractor vs back-end classifier, on CNN and ViT backbones); tail quantum classifier most viable for CNN backbones.

[6] cf. [5] — the same CIFAR-10 placement study, cited for its "late/head" conclusion.

[7] *Quantum Kernel Based Classification for Quishing Detection: A Comparative Study of QKNN and QSVM.* arXiv:2611.37964. 10 HQCNN placement configurations; mid-level (C-Q-C-C) best; early and late above all-classical.

[23] *QFireNet: A Quantum-Enhanced U-Net for Wildfire Segmentation from Sentinel-2 Imagery.* arXiv:2607.14160. Bottleneck rationale; ansatz design > qubit count (QB-Net 4q2L 31.18 > QuFeX 8q1L 30.79 > QuFeX 4q2L 27.43).

[24] *Comparative Study of Quantum and Classical Layers in Hybrid Quantum Neural Networks.* Springer (2026). CERN dielectron regression; classical harness over quantum layer; "quantum layers may serve best as feature transformations".

**Controls / attribution**

[15] *The Role of Quantum in Hybrid Quantum-Classical Neural Networks: An Empirical Assessment.* arXiv:2601.04732. ECG / BreastMNIST / NoduleMNIST3D; 3conv vs 0conv p<0.001; latent 16 > 256; classical consistently higher median (p<0.001); amplitude > angle; entanglement n.s.

[16] Chen, C.-S., Zhang, X., Kuo, E.-J., Fu, R., Xie, Q., Zhang, F. *Trained, Frozen, or Absent: Identifying What a Quantum Layer Contributes to Cross-Sectional Equity Ranking.* arXiv:2611.10801 (2026). Six conditions; trained−frozen within 0.03 Sharpe (p=0.0055, MDE 0.02); best Deflated SR 0.17; 8,192 vs 256 shots; self-audit of own prior preprint.

[25] *Hybrid-Quantum Neural Architecture Search for The Proximal Policy Optimization Algorithm.* arXiv:2501.10673. Regularized-evolution NAS; classical dominated, best hybrid 11th.

[34] *Q-PhotoNAS: Hybrid Quantum Neural Architecture Search Framework on Photonic Devices.* arXiv:2605.22097. 3.7×10¹⁰ configurations; internal separability + complementarity metrics.

[35] *QNAS: A Neural Architecture Search Framework for Accurate and Efficient Quantum Neural Networks.* arXiv:2604.07013. Three-stage HQNN canonical form; joint accuracy/runtime/cutting-overhead.

[36] *Hybrid Quantum-Classical Neural Architecture Search.* arXiv:2605.18345. Search space A = A_enc × A_var × A_meas × A_post; layer-wise vs gate-wise cardinality.

[33] *A Width-Matched Comparison of Hybrid Quantum-Classical Self-Supervised Learning for Fingerprint Recognition.* INSPIRE 3209568. QuFeX inside SimCLR/MoCo v2/BYOL at matched width (8 features = 8 qubits); classical-simulability question raised explicitly.

**Theory: what a quantum layer computes**

[8] Schuld, M., Sweke, R., Meyer, J. J. *The effect of data encoding on the expressive power of variational quantum machine learning models.* Phys. Rev. A 103, 032430 (2021). Fourier-series characterisation of QNNs.

[9] *Power and limitations of single-qubit native QNNs* (NeurIPS 2022). Single-qubit re-uploading universal for univariate functions via partial Fourier series; hybrid multivariate universality "mostly comes from the classical structure", QNN as σ(x)=e^{−ix}.

[10] cf. [9] — multivariate UAP argument.

[11] *Parallel Hybrid Networks: an interplay between quantum and classical neural networks.* arXiv:2303.03227. VQC creates smooth sinusoidal foundation, MLP fills non-harmonic gaps.

[12] *Hybrid Quantum Neural Networks: Theory, Implementations, and Applications.* arXiv:2608.01194. Division of labour; advantage "of efficiency rather than capacity"; spectral structure at fewer parameters.

[14] *Forecasting steam mass flow in power plants using the parallel hybrid network.* arXiv:2307.09483. Periodic-plus-spikes; quantum branch low-frequency scaffold, perceptron branch non-harmonic residual.

**Capacity, pruning, redundancy**

[17] Haug, T., Bharti, K., Kim, M. S. *Capacity and Quantum Geometry of Parametrized Quantum Circuits.* PRX Quantum 2, 040309 (2021); arXiv:2102.01659. D_C = rank(QFIM); 6 qubits, 40 layers → 126 params, 14 layers removed, D_C unchanged.

[18] *LiePrune: Lie Group and Quantum Geometric Dual Representation* (one-shot structured pruning). arXiv:2512.09469. >90% trainable params removed; Lie sensitivity S(O)=‖∇_{X_i}L‖; VQE caveat.

[19] *QAdaPrune: Adaptive Parameter Pruning for Training Variational Quantum Circuits.* arXiv:2408.13352. ≥25% fewer params; can improve trainability from barren plateaus.

[20] *Trainability-Aware Quantum Gate Pruning for Variational Quantum Circuits Using Saliency and Quantum Fisher Information* (Q-AGASP). 6-qubit noiseless testbed; gate-selection criterion matters; |θ| unreliable in isolation; seed sensitivity ~7%.

[21] Sim, S., Romero, J., Gonthier, J. F., Kunitsa, A. *Adaptive pruning-based optimization of parameterized quantum circuits* (PECT). arXiv:2010.00629.

[22] Funcke, L., Hartung, T., Jansen, K., Kühn, S., Stornati, P. *Dimensional Expressivity Analysis of Parametric Quantum Circuits.* Quantum 5, 422 (2021). Tangent-space removal of superfluous parameters.

[27] Larocca, M., Ju, N., García-Martín, D., Coles, P. J., Cerezo, M. *Theory of overparametrization in quantum neural networks.* Nat. Comput. Sci. 3, 542 (2023); arXiv:2109.11676. Overparametrisation at dimension of the dynamical Lie algebra.

[28] *Symmetric Pruning in Quantum Neural Networks.* ICLR 2023; arXiv:2208.14057. EQNTK; high value with low effective dimension → few params, shallow depth to overparametrise.

[29] Ohno, H. *Adaptive pruning algorithm using a quantum Fisher information matrix for parameterized quantum circuits.* Quantum Machine Intelligence (2024). 0–1 hyper-parameters; Rademacher / Fisher–Rao error bound independent of depth for redundant PQCs.

[30] *Pruned-ADAPT-VQE: Compacting Molecular Ansätze by Removing Irrelevant Operators.* PMC12461939. Dead-parameter mechanisms: poor selection, reordering, fading.

[31] Khandakar, A., Ayari, M. A., et al. *What Does the Effective Dimension of a Hybrid Quantum Neural Network Actually Measure?* INSPIRE 3214099. Logged scalar = PR of Pauli-Z output sensitivities; sensitivity ≤ n × QFIM diagonal; diagonal PR overstates full-matrix PR by the off-diagonal mass; geometry ≠ quality.

[32] *Layering and subpool exploration for adaptive variational quantum eigensolvers.* Phys. Rev. A 109, 042413. Depth predicts susceptibility to global amplitude damping/dephasing; local depolarising error scales with CNOT count.

**Architectural analogues in neural operators**

[13] *Hybrid Fourier Neural Operator for Surrogate Modeling of Laser Processing with a Quantum-Circuit Mixer.* arXiv:2604.04828. Mode-shared VQC mixer replacing a fraction of spectral channel-mixing; parameter-matched classical bottleneck control co-designed.

[26] *Partitioned Hybrid Quantum Fourier Neural Operators for Scientific Machine Learning.* arXiv:2507.08746. Fourier operator partitioned across classical and quantum resources; tunable hybridisation.

---

## 10. Ratings

| Dimension | Rating | Reasoning |
|---|---|---|
| Publishability | ★★★ | A methods/position paper: "what a layer-importance claim in a hybrid model has to report". The six-condition protocol is one paper old (a self-audit), the placement reconciliation is new, and the miscalibration of the field is documented at scale (41 replacements, none establishing advantage). Venue fit: NeurIPS/ICML main or a QML workshop track; the reporting standard is a workshop paper in itself. |
| Contribution | ◆◆◇ | Solid, not breakthrough. No new theorem, no new experiment. The synthesis (F1–F5), the reconciliation of placement conflicts through representation width, and QLAP-4 are original framings built from existing measurements. If §8.1 (position sweep at fixed width) is run, that experiment alone upgrades this to ◆◆◆. |
| Evidence quality | 4/5 | 30 sources; the key quantitative claims come from primary papers with explicit protocols, and the most important are self-audits or large-scale reviews. Weak point: several 2026 preprints are unrefereed, and the placement case studies are small-dataset. |
| Gap confidence | 4/5 | The absence of a unified assignment protocol is well supported: the surveyed placement studies each call for such a study [2,1], and the NAS literature searches placement without a controlled protocol. Slightly lower than 5 because a paper doing this could exist outside the searched terms. |
