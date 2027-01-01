# Optimization Paths in Quantum-Classical Hybrid Models — Where the Gradient Bottleneck Actually Is

**Topic:** 1.1 from Research Directions Portfolio
**Date:** 2027-01-01
**Publishability:** ★★☆ (workshop / systems paper; ★★★ if the cost corollary in §3.2 is proved and measured)
**Contribution:** ◆◆◇ (solid synthesis; one derived frontier corollary that the field has not stated)
**Status:** Research complete — first deep dive
**Self-rated quality:** 4/5 (22 sources, mostly 2025–26 primary; the sharp claims are theorems from primary papers or derivations from them; no experiments run here)

---

## Summary

"Gradient propagation bottlenecks in hybrid quantum-classical models" is usually answered with one
number — the barren-plateau exponent. That answer is 2018's answer. The 2025–26 literature has
replaced it with a **five-layer cost stack** in which no single layer is the bottleneck and the
smallest one depends on the deployment: expressivity vs. measurement efficiency, the
differentiation path, shot noise, the quantum-classical interface, and the update rule itself.

**Five load-bearing claims:**

1. **Expressivity is paid for in measurement settings, and the price is now a theorem.** For deep
   QNNs with dynamical Lie algebra dimension `X_exp`, gradient measurement efficiency `F_eff` (the
   mean number of gradient components measurable *simultaneously*) obeys
   `X_exp ≤ 4^n/F_eff − F_eff` and `X_exp ≥ F_eff` [1]. Consequences: a maximally expressive circuit
   (`X_exp = 4^n − 1`) has `F_eff = 1` — *no two gradient components can be measured at once* — while
   `X_exp = 2^n` still permits `F_eff ≈ 0.618·2^n`. The bound is achieved by a structured ansatz
   (SLPA), so it is a frontier, not a limitation of cleverness [1].
2. **Structure buys credit assignment where no estimator can.** Backprop-like scaling is known to be
   impossible for unstructured circuits with single-copy access to the input state, but structured
   circuits that are *not known to be classically simulable* reach it: at 16 qubits, a
   commuting-generator circuit with 44 parameters needs **16** circuit evaluations per gradient while a
   non-commuting circuit with 40 parameters needs **1006** (63×) and a quantum-convolutional circuit
   with 48 parameters needs **816** [2]. This is the same trade-off as (1), measured on hardware
   simulators.
3. **The literal gradient is frequently the worse update rule on real hardware.** On an ion-trap
   QPU with data re-uploading, a genetic algorithm outperforms GD/SGD/BFGS on the same task, because
   the measurement postulate forbids reading a gradient without disturbing the state and because the
   interface latency dominates iteration time [12]. Separately, a classical PPO policy that proposes
   parameter updates (no differentiation through the circuit) keeps a near-flat gradient-variance
   curve where backprop, parameter-shift and adjoint each decay 1–2 orders of magnitude by n = 20;
   it reports 2490×/7876×/673× per-iteration speedups at n = 20 and +10% top-1 accuracy up to 12
   qubits [10]. Two independent routes to "do not pay for the derivative".
4. **Wall-clock is interface-bound before it is algorithm-bound, and the field only started measuring
   that in 2026.** Circuit cutting has `O(9^c)` per-estimator-query overhead and classical
   reconstruction reaches a **median 53% (p95 58%)** of per-query time at three cuts [13]; a
   workflow-level model now decomposes runtime into quantum compute, classical compute and
   communication and shows batching shots moves a workflow from *latency-bound* to *compute-bound*
   [14]; a 2026 method collapses circuit executions per cost-function evaluation from `N` (dataset
   size) to 1 [15]. Every one of these is a stage measurement — no paper composes them.
5. **Hybrid couplings are gradient prosthetics, and they come with a simulability caveat.** Adding
   multiplicative + additive classical-quantum couplings converts exponential gradient decay into
   polynomial: `‖∇L‖ ≤ O(1/√(depth × qubits))` with a trainability condition `depth·qubits ≲ 1/ε²`
   [7]. A classical layer sandwiched between quantum ones restores propagation to the quantum block
   [8]; residual quanvolutional blocks (`O1+O2`) propagate gradients where plain deep stacks do not
   [9]. But: a separate 2026 result proves inverse-polynomial variance is *equivalent to the state
   and observable concentrating on a low-dimensional invariant subspace* — and notes that structure
   which provably prevents barren plateaus **often also allows classical simulation** [17].

Reading of the field: the published frontier is "which ansatz/estimator minimises gradient cost per
step". The open frontier — and the publishable gap — is a **composite, stage-level cost model with a
measured wall-clock breakdown**: shots per step × steps × (quantum + classical + communication time),
with the optimizer's own cost included. §9 gives a routing table; §6 gives the corollary.

---

## 1. The five gaps a gradient must cross

| # | Gap | Quantity | State of the art (2025–26) |
|---|---|---|---|
| 1 | expressivity ↔ measurement efficiency | `X_exp = dim g` vs `F_eff` | Bound proven and achieved: `X_exp ≤ 4^n/F_eff − F_eff` [1] |
| 2 | differentiation path | circuits per gradient | PSR `2P`; adjoint `O(1)` traversals but `O(2^n)`; structured `P/F_eff` [2, 11, 22] |
| 3 | shot noise | shots per gradient component | `M ≈ σ_g²/ε²`; worked example: `2×10^14` shots ≈ 6 years at 1 MHz [2] |
| 4 | interface | upload, queue, round trip, cutting | measured to dominate; `O(9^c)` cutting, 53% reconstruction [13]; latency→compute transition via batching [14] |
| 5 | update rule | optimizer | GF beats GD on NISQ [12]; BP regimes have exponentially many bad local minima [6]; RL surrogate [10] |

Three things this table is meant to make obvious:

- Gap 1 is a **theorem**, gaps 2–3 are **arithmetic**, gaps 4–5 are **measurements**. Papers that
  argue about one gap while quoting a number from another are comparing incomparable regimes (e.g.
  a PSR shot count against an adjoint wall-clock).
- Gap 4 is the only one that grows with *hardware deployment* rather than with model size, and it
  is the least standardised: two 2026 papers measure it in incompatible units [13, 14].
- Gap 5 is where the field is currently moving fastest and where the evidence is thinnest (one
  ion-trap experiment, one RL surrogate, one negative result on traps).

---

## 2. Gap 1 — expressivity is paid in measurement settings

### 2.1 The theorem

For a deep QNN whose parameterised unitaries generate a dynamical Lie algebra `g`, define
`X_exp = dim(g)` (the paper's measure of expressivity; `X_exp ≤ 4^n − 1`) and `F_eff` as the mean
number of gradient components that can be estimated simultaneously. Then [1]:

```
X_exp  ≤  4^n / F_eff  −  F_eff          (9)
X_exp  ≥  F_eff                          (10)
```

Solving (9) for `F_eff`:

```
F_eff  ≤  ( sqrt(X_exp² + 4^(n+1)) − X_exp ) / 2
```

which is **decreasing in `X_exp`** and gives the two endpoints the paper states:

| `X_exp` | `F_eff` upper bound | meaning |
|---|---|---|
| `4^n − 1` (hardware-efficient `{X_j, Y_j, Z_jZ_{j+1}}`) | 1 | no two gradient components at once |
| `2^n` | `0.618 · 2^n` | ~62% of components simultaneously |
| `O(poly(n))` (equivariant / problem-tailored) | `≈ 2^n` | nearly everything at once |

The paper's reading: *"more expressive QNNs require higher measurement costs per parameter, while
reducing expressivity to suit a given task can increase gradient measurement efficiency"* — the
inductive-bias argument (equivariant ansätze) recast as a measurement-cost argument.

Two supporting facts the paper leans on, both worth carrying separately:

- the cost function's parameter-space variance concentrates as `Var_θ[C(θ)] ~ 1/dim(g) = 1/X_exp`
  [1, §"background"], i.e. expressivity and flatness are the same axis;
- the DLA framework (`g`-dimension) already predicted barren plateaus from expressivity, input
  entanglement and observable locality together [5], and the 2025 review unifies ansatz, initial
  state, observable, loss and noise as BP sources [4].

### 2.2 The achievable bound

`SLPA` (stabilizer–logical product ansatz) attains the inequality by exploiting the symmetric
structure of the circuit, and numerically (Qulacs, 1000 shots per circuit) reduces the sample
complexity needed for training "drastically" relative to well-designed parameter-shift circuits
while keeping accuracy and trainability [1]. Note what is doing the work: **symmetry**, not a better
estimator. `F_eff` is a property of which generators commute / which Pauli products can be grouped
into one measurement setting.

### 2.3 What this rules out

- A universal `O(1)`-circuit gradient for unstructured circuits. The efficiency is bounded *by the
  algebra*, so any claim of "our estimator cuts gradient cost by X" is implicitly a claim about an
  ansatz class. Papers that report a generic speed-up without naming `X_exp` cannot be compared.
- "Just add expressivity" as a free move. On this frontier, expressivity raises the number of
  measurement settings; there is no regime where a maximally expressive unstructured circuit is
  cheap to differentiate.

---

## 3. Gap 2 — the differentiation path

### 3.1 Three paths, three cost shapes

| path | circuits per gradient | memory | where it applies |
|---|---|---|---|
| parameter-shift (PSR) | `2P` (one pair per parameter) | `O(2^n)` per circuit | any gate with a 2-term shift rule; default on hardware [11] |
| adjoint | ~2 traversals of the circuit | `O(2^n)` (two statevectors) | simulation, or machine with mid-circuit storage [22] |
| structured / parallel | `P / F_eff`, e.g. **16 circuits for 44 params** [2] | `O(2^n)` | commuting generators, quantum-convolutional, SLPA [1, 2] |

The no-go that frames all of this: Bowles et al. state that backpropagation-like scaling "is known
to be impossible given access to only single copies of an unknown input state" [2] — i.e. the
classical reason backprop is cheap (reusing stored activations) has no quantum analogue when the
state cannot be copied and measuring destroys it [12]. Their answer is to change the circuit class,
not the algorithm.

### 3.2 The same trade-off, measured

Their 16-qubit toy classification comparison (all reported in the paper's Table 1) [2]:

| model | parameters | circuits per gradient |
|---|---|---|
| A — commuting generators (up to 3-body) | 44 | **16** |
| B — non-commuting | 40 | 1006 |
| C — quantum-convolutional | 48 | 816 |
| D — separable | 48 | 6 |

Read as the frontier: **A vs B is 63× fewer circuits at the same parameter scale** (44 vs 40), with
competitive accuracy and roughly two orders of magnitude lower training cost. D (6 circuits) is the
low-expressivity end and "performs very poorly" — the bound does not say low expressivity is cheap
*and* sufficient.

A corollary worth stating explicitly (ours, derived from [1], not in the papers):

> On the frontier, the two factors of gradient cost move together rather than trading off. Shots
> per gradient step are `S ≈ (P / F_eff) · (σ_g² / ε²)`. The theorem makes `F_eff` decreasing in
> `X_exp`; the concentration results make `σ_g²` also decreasing in `X_exp` [1, 4, 5]. So `S` is
> increasing in `X_exp` on **both** factors — at `X_exp = 4^n − 1`, `S ≈ P · 4^n / ε²`; at
> `X_exp = 2^n`, `S ≈ 1.618 · P / ε²`. The "trade-off" in [1] is expressivity vs. measurement
> efficiency, not cost vs. cost: for *gradient-based* training there is no interior optimum to find,
> only a frontier to move down.

Caveat to carry: this uses `σ_g²` inherited from the concentration literature and constant factors
ignored; `F_eff` is a *mean*, so a per-step variance term exists; and the bound is on achievable
efficiency, so `S` is a lower bound that only SLPA-like ansätze approach.

### 3.3 Estimator-level refinements (small, real, and easy to miss)

- **Extended PSR (EPSR)** [11]: an infinite family of valid shift sets; one can *choose shifts to
  minimise derivative variance*, and arbitrary Hermitian generators `H` in `U = exp(iHx)` are
  allowed (older rules need Pauli-word generators). Under a *weighted-shot* scheme the equidistant
  PSR is globally variance-optimal (Theorem 3, minimum `r^d`). Practical content: PSR shots are
  not a fixed cost; for a fixed total shot budget, shift choice is a free variance reduction.
- **Bayesian PSR** [20]: put a GP with a VQE kernel over the objective and take the *posterior
  derivative*; the same observations give a gradient estimate **and** its uncertainty, which is what
  a step-size rule needs.
- **Variance bookkeeping** [21]: PSR costs `O(R²N/ε²)` circuit evaluations; naive finite differences
  cost `O(N/(ε²δ²))` — same `1/ε²` scaling with a `1/δ²` penalty that is unfavourable at small `δ`,
  which is the precision reason PSR replaced finite differences in the first place.
- **Grouping is the whole game at scale**: adjoint shifts the cost from shots to simulation
  `O(L·2^n)` time / `O(2^n)` memory [22]; PSR's problem is `2P`; structured circuits only win if the
  measurement grouping is realisable (commutation structure), which is what `F_eff` abstracts.

---

## 4. Gap 3 — shot noise is the arithmetic nobody budgets

Two anchors:

- **Worked example (the best single number in this survey).** One epoch of gradient descent over
  1000 data points, a 1000-parameter quantum model, gradient precision `10^-4`: `2×10^14` circuit
  shots; at a continuous 1 MHz clock that is **about six years** [2]. That is one epoch, one small
  model, precision `10^-4`.
- **Trainability as an inequality, not a vibe.** QPINN-MAC's own statement of the condition:
  the gradient scale `O(1/√(depth·qubits))` must exceed `ε_grad`, i.e. `depth·qubits ≲ O(1/ε_grad²)`
  [7]. Squaring is where the `1/ε²` in every shot budget comes from.

Consequence for reading the literature: any hybrid paper that reports accuracy without (shots per
step, precision, steps) is reporting a non-comparable number, and the review literature already
says so in different words — "gradient-based optimisation with `10^3`–`10^4` iterations, each
requiring multiple circuit evaluations" is quoted as a reason classical optimisation can dominate
total energy [19].

---

## 5. Gap 4 — the interface: where wall-clock actually goes

2026 is the year this stopped being folklore. Five findings, in increasing order of specificity:

1. **The measurement postulate is a cost, not a metaphor.** "the measurement postulate of quantum
   mechanics forbids gradient measurement without affecting the intermediate states" [12]; each
   gradient component is a fresh circuit, so `2P` circuits is a physical statement about disturbance,
   not just about compile time.
2. **Data upload and parameter drift are separate first-order problems on real hardware.** The
   ion-trap NISQ study lists four: (1) transferring classical data to the quantum machine, (2)
   drift in operating parameters, (3) optimizer choice, (4) latency inherent in the
   classical–quantum interface — and identifies (4) as the dominant time cost in its setup [12].
3. **Cutting multiplies the query count exponentially in cuts.** `O(9^c)` overhead per estimator
   query (not per run), classical reconstruction a median 53% / p95 58% of per-query time at three
   cuts, and training time an order of magnitude worse at three cuts than the uncut baseline [13].
   A 2026 follow-up shows the exponential-in-cuts barrier is *not universal* for structured
   observable families: a learning-based cutting protocol gets polynomial sampling overhead for
   target-observable classes [16] — so cutting cost is ansatz/observable structure again.
4. **Batching is the lever that changes which regime you are in.** A workflow model decomposes
   runtime into `T_Q` (quantum), `T_C` (classical) and communication; implementations that batch many
   shots per iteration and add per-cycle classical processing "shift the workflow from latency-bound
   toward compute-bound", reducing the classical↔quantum communication ratio [14]. This is the
   single most actionable infrastructure knob in the survey: *batch before you optimise*.
5. **Data-side parallelism collapses the per-evaluation circuit count.** A 2026 method processes a
   whole dataset with superposition oracles, reducing circuit executions per cost-function
   evaluation from `N` to 1 — with the authors' own caveat that this counts circuit evaluations and
   depth, *not* wall-clock [15]. Exactly the caveat a reader has to apply to every number in this
   section.

What is missing: no paper composes these stages. Cutting papers report per-query fractions, workflow
papers report stage shares, QML sys papers report per-iteration timings — nobody reports the
composite shots × steps × (T_Q + T_C + T_comm) for a training run end to end, and no benchmark pins
it (topic 1.6's protocol is the natural home).

---

## 6. Gap 5 — the update rule is now a design axis

### 6.1 Negative results that should reframe the question

- **Gradient quality is not the same as trainability.** In the BP regime there exist exponentially
  many low-quality local minima that optimise only a few loss terms, so "most regions with large
  gradients are vicinities of poor local minima" [6]. A method that reports *larger gradient norm*
  has not shown it trains better; it may have shown it found a trap faster.
- **Gradient-based is empirically worse on real noisy hardware.** On the ion-trap data-re-uploading
  classifier, a genetic algorithm beat GD/SGD/BFGS; the GA treats the QPU as a black box and
  converges as long as drift stays low [12]. One experiment, one platform — but it is the only
  head-to-head on hardware in this survey, and its direction is unambiguous.
- **The whole estimator class can be replaced.** RLQ-Grad trains a spectrally-normalised PPO policy
  to emit parameter updates from (parameters, loss, accuracy, previous update) [10]. Its claims:
  the surrogate's variance is "not constrained by the barren plateau concentration bound" because it
  is not differentiating through `U(θ)`; cost scales with the number of trainable parameters, not
  the Hilbert-space dimension; near-flat variance curve where backprop/PSR/adjoint decay 1–2 orders
  of magnitude by n = 20; under 2 MB of memory; 2490× / 7876× / 673× faster per iteration than
  backprop / PSR / adjoint at n = 20 (`0.0042→219.41 s`, `0.0067→693.96 s`, `0.0027→59.32 s` from
  n = 2 to 20); +10% top-1 accuracy over gradient baselines up to 12 qubits; matches dedicated BP
  mitigations on CIFAR-10 at 14–20 qubits where evolutionary and gradient-free optimizers collapse
  to chance. Read the caveat hard: a policy that does not read gradients is not *solving* the BP, it
  is *avoiding the need for the gradient* — and it needs a training signal of its own (loss/accuracy
  feedback), which for a quantum model is the same `P`-parameter observation stream it replaces. Its
  real claim is a **cost** claim (per iteration), and the comparison is per-iteration, not
  per-unit-progress.

### 6.2 What the optimizers cost (a checklist, not a ranking)

From the EPSR paper's taxonomy [11]: derivative-free (COBYLA, Nelder–Mead, Powell, SPSA),
gradient-based (BFGS, L-BFGS, Adam, AMSGrad, quantum natural gradient, RCD), structure-optimising
(classical reconstruction of `f(θ_j)` from single-parameter scans). The observation that matters
for hybrid systems: **quantum natural gradient** needs the QFIM, i.e. `O(P²)`-ish additional
measurements per step — the same trade-off as Gap 1 appearing in the optimizer's own budget; and
any second-order method amplifies estimator variance into the step (this is why PSR variance
reduction [11] and posterior-uncertainty gradients [20] matter at all).

---

## 7. What hybrid coupling actually fixes (and what it does not)

This is the "hybrid" half of the question, and it is where the gradient can die at the *join*, not
in either half:

1. **Couplings restore a polynomial gradient bound — with a proof.** QPINN-MAC introduces
   multiplicative and additive couplings between a classical PINN stream and a quantum circuit and
   proves (a) universal approximation for the ODE class, (b) `‖∇L‖ ≤ O(1/√(depth · qubits))`, i.e.
   gradient decay polynomial instead of the random-circuit `Var[∂L] ~ O(e^{-αN})`, and (c) the
   trainability condition `depth · qubits ≲ O(1/ε_grad²)` [7]. Classical-MLP gradients in the same
   architecture are unaffected by qubit count — so the hybrid has a *second*, un-barren path, which
   is precisely the mechanism.
2. **A classical layer in the middle is a gradient bridge.** QCQ-CNN (quantum conv filter → shallow
   classical CNN → trainable VQC) reports that the classical parameter block lets gradient-based
   optimisation propagate across the network and reduces BP risk — while explicitly noting that
   hybrid stacks can also *exacerbate* BPs, and using batch size 1 for the quantum layers [8].
3. **Residual blocks decide whether the gradient reaches layer 2.** In deep quanvolutional nets,
   only specific residual wirings (`O1+O2`, `(X+O1)+O2`) carry gradient through *both*
   quanvolutional layers; plain stacks do not [9]. Deep quantum-adjacent stacks reproduce the
   classical vanishing-gradient problem, and the classical fix works.
4. **The *input*-gradient plateau is the hybrid-specific one.** RLQ-Grad's Corollary 2 distinguishes
   a *weight* plateau from an *input-gradient* plateau — the latter obstructs input-space
   optimisation (feature attribution, adversarial studies) and, critically, **backpropagation into
   the classical encoder of a hybrid** [10]. A hybrid model can thus have a healthy weight gradient
   and a dead encoder gradient; papers that report only training loss cannot see this.
5. **Fair-comparison counterweight.** Not everything is a plateau story: connecting the *Fisher
   information spectrum* to effective dimension, Abbas et al. show well-designed QNNs can have
   higher effective dimension than parameter-matched feedforward nets and train faster, with a more
   evenly spread Fisher spectrum — verified on hardware [3]. The variable is *design*, which is the
   same conclusion as [1] from the other direction.
6. **The caveat that keeps this honest.** A 2026 representation-theory result gives inverse-polynomial
   gradient variance exactly when the state and observable are concentrated on low-dimensional
   invariant subspaces of the ansatz group, and offers a polynomial-time decision procedure for
   trainability at inverse-polynomial tolerance [17]. Its own limitation sentence: structure that
   provably prevents barren plateaus *often also allows classical simulation*, so the authors "make
   no claim of quantum advantage". Any "our structure removes the BP" claim therefore has to state
   where the classical-simulability line falls — the same discipline topic 1.2 applied to
   trained-vs-frozen circuits.

---

## 8. Cross-Domain Impact

### 8.1 For QMLSys (the portfolio's stated objective)

- **Emit the frontier, not the accuracy.** A harness should report `(n, X_exp or ansatz class,
  F_eff, P, circuits per gradient, shots, precision, steps)` for any training run. Every one of
  those is cheap to know; only the last three are usually logged, and the first five are what make
  two numbers comparable. Bowles' Table 1 (44/16, 40/1006, 48/816, 48/6) is the format.
- **Batch first, then optimise.** The clean "shifts the workflow from latency-bound toward
  compute-bound" result [14] means the first autotuning move on any stack is shots-per-call, not
  ansatz or optimizer. A benchmark that fixes batching and varies the optimizer is measuring the
  wrong variable.
- **Per-query, not per-run, is the unit for cutting.** `O(9^c)` per estimator query means cutting's
  cost multiplies by the *number of gradient queries* [13]; a single-epoch PSR run of a 1000-param
  model would pay it `~10^3·1000` times. Any "we support 40 qubits by cutting" claim must state
  how many queries the training loop makes.
- **Variance, not mean, is the interface to the optimizer.** Posterior-gradient methods [20] and
  variance-optimal shifts [11] both exist because a step-size rule wants the variance; a systems
  layer that only returns a mean gradient is throwing away the quantity that decides whether the
  step is a step.

### 8.2 For the isonome-framework (the structural analogue)

The framework has no gradients — it is a zero-order, structure-heavy controller that reads tension
per tick and steps. That is *not* a weakness relative to this literature; it is the regime the
ion-trap study says gradient-free methods win in [12]. The transferable content is the accounting
discipline:

- **`F_eff` ↔ simultaneous axis reads.** The engine's `snapshot()` reads all 8 tension axes per tick
  at one price because the axes are independent scalars — measurement efficiency is maximal *by
  construction*. That is the same property that makes a commuting-generator circuit cheap: the
  structure (commutation / independence) is what buys `F_eff`. Worth stating in the framework's own
  docs: the 8-axis read is a full-simultaneous-measurement design, and a future axis that breaks
  independence (a coupled, non-commuting quantity) would cost per-axis reads.
- **Expressivity is not free in credit assignment either.** The framework's expressivity knob is
  the number of axes/thresholds/adaptive components. Gaps 1 and 5 both say: expressivity is paid in
  the number of measurements needed to attribute it. The measured example already in the bank is
  iteration-046's per-axis filter authority: 10.15%–15.56% intervention rate, ordered by
  `axis.damping` (Spearman −0.905), not by band width. If authority is predictable from a
  structural variable (damping), a consumer can *predict* rather than *measure* an axis's cost —
  which is exactly "reduce expressivity / add structure to buy measurement efficiency" in the
  framework's terms. §10 registers the read-only check.
- **The plateau analogy is real and worth carrying:** in a BP regime, "large gradient" can mean "near
  a trap" [6]. In isonome terms, a large *response to intervention* (e.g. a big drift after a band
  projection) can be the sweep of a control that is about to oscillate, not progress — the same
  confusion the framework already had to fix once when it distinguished *still safe* from *still
  acting* (direction 8's liveness question). Any metric of "the intervention worked" should be a
  multiple-step outcome, not a single-step response size.
- **The input-gradient plateau ↔ the frozen/pinned knob.** A hybrid can have good weight gradients
  and a dead encoder gradient [10]. The framework's analogue is an adaptive component that responds
  well while the quantity it is *supposed* to be tracking is pinned (the iter-043 damping-latch
  defect is exactly this shape: the oscillation monitor was healthy while the effective damping was
  a latch). Worth generalising as a self-check: for each adaptive component, ask which *input* it
  depends on, and whether that input's gradient (in the sense: its sensitivity) is measured at all.

### 8.3 For robotics / edge deployment

- `depth · qubits ≲ 1/ε²` [7] and `2×10^14` shots/epoch [2] are the two constraints that decide
  whether a quantum layer fits a control loop at all. A 50 Hz loop allows ~20 ms per step: even the
  best 2026 structured ansatz is orders of magnitude away for any `P` above a handful, which is why
  the placement literature independently landed on "bottleneck/token-level sites only".
- Cutting is not an edge option: `O(9^c)` per query [13] makes a per-step circuit unaffordable, and
  reconstruction is the majority of the per-query time.

### 8.4 For the benchmark literature (topic 1.6)

A "hybrid training cost" benchmark is well-defined only if it pins: `n`, ansatz class / `X_exp`,
`P`, `F_eff` (or measurement groupings), shots per circuit, precision, steps, batching policy, and
the classical↔quantum round-trip count. Any leaderboard entry reporting accuracy per iteration
without those fields is comparing a per-step cost to a per-run cost — the same class of error the
remote-sensing review found in placement studies (topic 1.2, F1).

---

## 9. A routing table (decision procedure, not a recommendation)

Given `(n, P, hardware?, noise?, budget)`:

| situation | path | why |
|---|---|---|
| `P` small (≤ ~50), simulator, `n ≤ 20` | PSR; adjoint if `P` > ~2×`L` | `2P` circuits is cheap; adjoint needs `O(2^n)` memory but two traversals [22] |
| `P` large, simulator | adjoint, or structured ansatz if the task allows it | backprop scaling requires structure; adjoint is the only `O(1)`-traversal general path [2, 22] |
| commuting generators available (grouping realisable) | parallel/structured gradients | 16 vs 1006 circuits at equal `P` [2]; `F_eff` up by construction [1] |
| symmetry known (equivariance, stabilizer structure) | symmetry-reduced ansatz (SLPA-class) | achieves the bound; expressivity spent on the problem, not the ansatz [1] |
| real QPU, noisy, small budget | derivative-free / GA / SPSA; or a learned surrogate | GF beat GD/BFGS on ion trap [12]; RL surrogate reported flat variance and ms-scale iterations [10] |
| `P` at max expressivity, any hardware | expect `F_eff = 1`, `S ≈ P·4^n/ε²` shots/step | theorem + derived corollary [1], §3.2 |
| qubits > device, need cutting | stop; check query count first | `O(9^c)` per estimator query; reconstruction 53% of per-query time at `c=3` [13] |
| many data points per step | batch/parallel-data path before anything else | `N → 1` circuit per cost evaluation [15]; batching moves latency→compute [14] |

---

## 10. Proposed registration for the framework

**DEP-021: axis authority is measured per axis, never predicted from structure** — low urgency,
read-only, research complete.
- **Blocking**: isonome-improvement (any cost claim about a per-axis control — the band filter's
  13.33% aggregate is an average over eight authorities measured per axis in iteration-046; nothing
  in the framework predicts an axis's intervention rate from its structure).
- **Waiting for**: this research doc, §8.2; iteration-046's measured ordering (10.15%–15.56%,
  Spearman −0.905 vs `axis.damping`, 8 axes, one regime: band 0.8, §2 i.i.d. noise).
- **Suggested first scope (keep small)**: a read-only probe that asks whether the *ordering*
  transfers: re-run `examples/safety_filter_probe.py` at a second band (e.g. 1.0) and a second
  regime (coherent ±0.5, as in iteration-045's secondary arms) and report the Spearman ρ against
  `axis.damping` in each. If the ordering transfers, a consumer may *predict* which axis a tighter
  band costs most without measuring it (structure buying measurement efficiency, the [1] trade-off
  in the framework's terms). If it does not, the per-axis measurement is irreducible and the
  aggregate is the only honest summary.
- **Exit question**: does the damping ordering predict per-axis authority out of regime (different
  band width, different drive statistics)? A no is a useful finding and is the likely answer with
  8 points.
- **Do NOT do in phase 1**: do not fit a predictor to the 8 registered points and ship it; do not
  change the band, deadband or clip; do not add per-axis counters beyond what iteration-046 already
  exposes; no controller reads the predictor in this phase.

---

## 11. Open questions

1. **The composite cost model does not exist.** Every 2026 paper measures one stage (`shots/step`,
   `circuits/gradient`, `T_comm`, reconstruction fraction). A single measured
   `shots × steps × (T_Q + T_C + T_comm)` for one training run, with stage breakdown, would settle
   which gap is binding at each `(n, P, hardware)` — and is a systems paper, not a theory paper.
2. **Is the frontier corollary (§3.2) provable as stated?** `S ≈ (P/F_eff)(σ_g²/ε²)` uses a
   *parameter-space* concentration result (`Var_θ[C] ~ 1/X_exp`) as a proxy for *gradient* variance.
   The DLA literature has the gradient variance directly [5]; deriving the product bound from the
   DLA expression (rather than from the cost value) is a short, checkable calculation that nobody
   appears to have published.
3. **What is the optimal `F_eff`/`X_exp` split for a *task*?** The theorem is a frontier, not a
   prescription; the inductive-bias literature says "encode the symmetry", the equivariant ansatz
   literature measures it, but no paper sweeps the trade-off at fixed task and fixed shot budget.
4. **Why did gradient-free win on the ion trap, and where does it stop?** One platform, one task,
   one GA. The mechanism candidates (drift, measurement disturbance, interface latency, local
   minima) are named [12] but not separated. A sweep on a noise model with controlled drift would
   turn this from an anecdote into a regime boundary.
5. **Does the input-gradient plateau (the hybrid-specific one) have an analogue in the classical
   encoder's own training?** [10] names it; no paper measures the encoder's gradient variance as a
   function of `n` in a hybrid. If it decays exponentially, then every hybrid with a classical
   front-end is secretly training a tiny effective encoder.
6. **Cheap trainability certificates.** [17] gives a polynomial-time decision procedure; is there a
   *design* rule (a cheap sufficient condition on the ansatz's representation) that a practitioner
   can check before building the circuit? That would turn trainability from an after-the-fact
   diagnosis into an architecture constraint, and is the most likely place for the next ◆◆◆ result.

---

## 12. Literature

**Expressivity ↔ measurement efficiency (Gap 1)**

[1] Chinzei, K., Yamano, S., Tran, Q. H., Endo, Y., Oshima, H. *Trade-off between gradient
measurement efficiency and expressivity in deep quantum neural networks.* npj Quantum Inf. **11**,
79 (2025). Theorem 1: `X_exp ≤ 4^n/F_eff − F_eff`, `X_exp ≥ F_eff`; SLPA attains the bound; 1000
shots/circuit, Qulacs; `Var_θ[C] ~ 1/dim(g)`; max expressivity `4^n−1` ⟹ `F_eff = 1`.

[4] Larocca, M., Thanasilp, S., Wang, S., Sharma, K., Biamonte, J., Coles, P. J., Cincio, L.,
McClean, J. R., Holmes, Z., Cerezo, M. *Barren plateaus in variational quantum computing.*
Nat. Rev. Phys. **7**, 174–189 (2025). BP as a curse of dimensionality from unstructured operation
in an exponentially large Hilbert space; ansatz, initial state, observable, loss and noise can each
induce a BP; exponential concentration.

[5] Ragone, M. et al. *A unified theory of barren plateaus for deep parameterized quantum circuits.*
Nat. Commun. **15**, 7172 (2024). Fontana, E. et al. *The adjoint is all you need: characterizing
barren plateaus in quantum ansätze.* Nat. Commun. **15**, 7171 (2024). Loss concentration fixed by
DLA dimension, input-state entanglement, observable locality.

[17] Xie, W. et al. *Structure makes quantum circuits trainable.* arXiv:2611.18378 (2026).
Gradient-variance bounds via the tensor-square representation decomposition; inverse-polynomial
variance iff state/observable concentrate on low-dimensional invariant subspaces; polynomial-time
trainability decision procedure; **structure that prevents BPs often also allows classical
simulation — no quantum-advantage claim**.

**Differentiation paths and estimator variance (Gaps 2–3)**

[2] Bowles, J., Wierichs, D., Park, C.-Y. *Backpropagation scaling in parameterised quantum
circuits.* Quantum **9**, 1873 (2025), arXiv:2306.14962v4. Structured circuits; Table 1 (A 44/16,
B 40/1006, C 48/816, D 48/6); 16-qubit toy classification, ~2 orders of magnitude lower training
cost; `2×10^14` shots ≈ six years at 1 MHz for 1000 params, 1000 points, precision `10^-4`;
backprop-like scaling impossible with single-copy input access.

[11] Lai, Z., Hu, J., An, D., Wen, Z. *Extended parameter shift rules with minimal derivative
variance for parameterized quantum circuits.* arXiv:2508.08802 (2025). EPSR: arbitrary Hermitian
generators, infinite shift family, variance-minimising shifts; equidistant PSR globally optimal
under weighted-shot (Theorem 3, minimum `r^d`); optimizer taxonomy (COBYLA/Nelder–Mead/Powell/SPSA;
BFGS/L-BFGS/Adam/AMSGrad/QNG/RCD).

[20] *Bayesian Parameter Shift Rule in Variational Quantum Eigensolvers.* arXiv:2502.02625 (2025).
GP with a VQE kernel; posterior-mean derivative with uncertainty.

[21] *Gradients, parallelism, and variance of quantum estimates.* arXiv:2509.11214 (2025). PSR
`O(R²N/ε²)`; finite differences `O(N/(ε²δ²))`; variance propagation with and without LCU.

[22] Zhang, R. et al. *Making Repeated Variational Circuit Optimization Efficient on GPUs.*
arXiv:2611.28571 (2025). PSR = `2P` evaluations; adjoint = two traversals, `O(2^n)` memory for two
statevectors; GPU adjoint baseline.

**Interface, cutting, workflow (Gap 4)**

[12] Dutta, T., Jin, A., Liu, C. H., Latorre, J. I., Mukherjee, M. *Practicality of training a
quantum-classical machine in the noisy intermediate-scale quantum era.* iScience **28**, 113058
(2025). Ion-trap QPU, data re-uploading, no simulator; GA beats GD/SGD/BFGS; four challenges (data
upload, parameter drift, optimizer choice, interface latency); measurement postulate forbids
gradient measurement without disturbing intermediate states; interface latency dominant.

[13] *DistributedEstimator: Distributed Training of Quantum Neural Networks via Circuit Cutting.*
arXiv:2602.16233 (2026). `O(9^c)` overhead per estimator query; reconstruction median 53% / p95 58%
of per-query time at 3 cuts; an order of magnitude training-time penalty at 3 cuts; parallelism does
not translate to wall-clock because of aggregation/coordination.

[14] *A Performance Model for Hybrid Quantum-Classical Workflows.* arXiv:2607.15426 (2026). Runtime
`T_Q + T_C + communication`; batching shots per iteration shifts latency-bound → compute-bound;
identifies when hardware speedups expose communication as the bottleneck.

[15] *Parallel data processing in quantum machine learning.* Sci. Rep. **16**, 36485 (2026).
Circuit executions per cost-function evaluation `N → 1`; authors' caveat: counts evaluations and
depth, not wall-clock.

[16] *Learning Enables Exponential-to-Polynomial Sampling Overhead Scaling in Circuit Cutting.*
arXiv:2512.19623 (2025). Exponential-in-cuts barrier not universal for structured observable
families; learning-based protocol.

**Optimizers and trainability (Gap 5)**

[6] Nemkov, N. A., Kiktenko, E. O. et al. *Barren plateaus swamped with traps.* Phys. Rev. A
**111**, 012441 (2025). Exponentially many low-quality local minima in the BP regime; "most regions
with large gradients are vicinities of poor local minima".

[10] Luu, N. T., Luu, D. T., Nam, P. N., Thang, T. C. *Modeling Quantum Neural Network Gradient With
Reinforcement Learning.* arXiv:2609.31066 (2026). RLQ-Grad: spectrally-normalised PPO policy emits
parameter updates; variance not constrained by the BP bound; cost scales with `P` not Hilbert
dimension; n ≤ 20; flat variance vs 1–2 orders of magnitude decay; 2490×/7876×/673× per-iteration
speedup at n = 20 (backprop 0.0042→219.41 s, adjoint 0.0027→59.32 s, PSR 0.0067→693.96 s from n = 2
to 20); <2 MB memory; +10% top-1 up to 12 qubits; CIFAR-10 at 14–20 qubits equal to BP mitigations
where evolutionary/gradient-free collapse; **Corollary 2: input-gradient BP blocks backprop into the
classical encoder**.

[18] *Escaping Barren Plateaus in Variational Quantum Algorithms Using Negative Learning Rate in
Quantum Internet of Things.* arXiv:2511.22861 (2025). Alternating positive/negative learning-rate
phases as a plateau escape heuristic. (Low weight: single-experiment heuristic.)

**Hybrid coupling and gradient flow**

[7] Lantigua, S., Giraldi, G., Portugal, R. *A Classical-Quantum Hybrid Architecture for
Physics-Informed Neural Networks (QPINN-MAC).* arXiv:2511.07216 (2025). Multiplicative + additive
couplings; universal approximation for the ODE class; `‖∇L‖ ≤ O(1/√(depth·qubits))`; trainability
condition `depth·qubits ≲ O(1/ε_grad²)`; classical-MLP gradients unaffected by qubit count.

[8] Long, C. et al. *Hybrid quantum-classical-quantum convolutional neural networks.* Sci. Rep.
**15**, 31780 (2025). Quantum conv filter → shallow classical CNN → trainable VQC; classical
parameter block propagates gradient; notes hybrids can also exacerbate BPs; batch size 1 for
quantum layers.

[9] *Deep quanvolutional neural networks with enhanced trainability and gradient propagation.*
Sci. Rep. **15**, 21764 (2025). Residual wirings `O1+O2` / `(X+O1)+O2` propagate gradient through
both quanvolutional layers; plain stacks do not.

**Review / framing**

[19] *A review of quantum machine learning algorithms, applications, and emerging advantages.*
Springer, vol. 29, art. 226 (2026), DOI 10.1007/s10791-026-10085-1. Hybrid overhead from state
preparation, repeated evaluations and quantum–classical communication; `10^3`–`10^4` optimiser
iterations each with multiple circuit evaluations; data re-uploading's sequential-call overhead.

---

## 13. Ratings

| Dimension | Rating | Reasoning |
|---|---|---|
| Publishability | ★★☆ | Workshop-grade as it stands: a synthesis plus two original framings (the five-gap stack and the frontier corollary). ★★★ if §3.2 is proved from the DLA gradient-variance expression rather than the cost variance, and §11.1's composite cost measurement is run on one stack. Venue fit: QML systems workshop, or a benchmarking/systems track (NeurIPS Datasets & Benchmarks style). The routing table is the part a practitioner would actually cite. |
| Contribution | ◆◆◇ | Solid, not breakthrough. No new theorem and no new experiment; the §3.2 corollary is a derivation and is flagged as such. The synthesis is load-bearing: the field's numbers live in five literatures that do not cite each other (measurement efficiency, differentiation, shots, cutting/workflow, optimizers), and the product bound (§3.2) makes "which gap dominates" answerable instead of rhetorical. |
| Evidence quality | 4/5 | 22 sources, ~15 of them 2025–26 primary. The sharpest numbers are theorems from peer-reviewed papers (npj QI, Quantum, Nat Rev Phys, Nat Commun, iScience, Phys Rev A). Weak points: several key systems claims are 2026 preprints; RLQ-Grad's headline speedups are per-iteration and self-reported; the ion-trap negative result is a single platform; the derived corollary is ours and not peer-reviewed. |
| Gap confidence | 4/5 | "No composite cost model exists" is supported by the stage-level split across [13], [14], [15] — each names only its own stage. Slightly below 5: a systems paper composing them could exist outside the searched terms, and the benchmark literature (topic 1.6) is a plausible home I did not exhaustively re-check. |
| Framework relevance | 3/5 | The framework has no quantum layer, so the mechanical relevance is low; the transferable content is accounting discipline (§8.2) and one read-only probe (§10). Rated honestly rather than inflated: this is portfolio research for the QML systems objective, not a isonome work item. |

**What would move this to ◆◆◆:** deriving the product bound from the DLA gradient variance and
measuring it (one simulation sweep at fixed `n` over ansatz classes, reporting `F_eff`, gradient
variance, and shots-to-precision-as-ε) — a one-GPU-week experiment that would make the "frontier"
claim quantitative rather than qualitative.
