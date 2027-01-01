# Backpropagation Kernels for Hybrid Quantum-Classical Models — The Schedule Is the Estimate

**Topic:** 1.4 from Research Directions Portfolio (Backpropagation Kernels)
**Date:** 2027-01-01
**Publishability:** ★★☆ (workshop / systems paper; ★★★ if the cost-ratio corollary in §2 is measured across estimators and kernels)
**Contribution:** ◆◆◇ (solid synthesis; one derived cost ratio — "the schedule dominates the estimator below P ≈ S parameters" — that the benchmarking literature does not state)
**Status:** Research complete — first deep dive
**Self-rated quality:** 4/5 (30 sources, 2024–2026 primary for the GPU/compiler layer; every number below is quoted from a source or derived from quoted numbers, and derivations are marked; no experiments run in this repo)

---

## Summary

Topic 1.1 priced the *differentiation paths* (parameter-shift, adjoint, backprop-through) as
algorithms. This doc goes one layer below: a **backpropagation kernel** is the device-level function
that actually produces `∂L/∂θ` — the fused gate layer, the tile, the addressing map, the register
budget for the derivative batch, and the boundary where it hands a `torch.Tensor` back to autograd.
At that layer, three things the algorithm-level literature treats as constants turn out to be
variables, and one turns out to dominate.

**Five load-bearing claims:**

1. **The kernel schedule is worth more than the estimator choice.** The same adjoint method
   implemented two ways spans **29.4× (geometric mean) to 141.8× (max)** on a datacenter GPU and
   **24.7× to 113.0×** on a consumer GPU (QARK vs PennyLane Lightning's native GPU adjoint, 104
   circuit configurations, same numerical semantics) [1]. Stack that on Lightning's own
   **134.8×** geometric-mean advantage over a general-purpose simulator's adjoint (Qiskit Aer
   adjoint averages **264.9 s** per gradient) [1]. Meanwhile parameter-shift vs adjoint is a factor
   of `P` — the parameter count — because PSR costs `2P` circuit evaluations and adjoint costs two
   traversals. **Derived corollary (this doc):** with `S ≈ 29` the schedule gap equals the
   estimator gap at `P ≈ 29` parameters; for `P < S` a well-scheduled parameter-shift kernel is
   cheaper than a badly-scheduled adjoint kernel. "Adjoint beats parameter-shift" is a theorem
   about algorithms on *equal* kernels, and the field rarely runs equal kernels.
2. **Backward fusion is a credit-assignment contract, not a second forward fusion.** A forward
   fused gate block only needs its product; an adjoint block must **recover every parameter's
   gradient inside the fused region** — recomputing `|ψ_{j+k}⟩` and accumulating `∂L/∂θ_{j+k}` by
   iterating the gate index in reverse inside one kernel [2]. That is why "fuse the gates" is not
   one optimization but two with different constraints, and why a fused block that keeps only its
   endpoint has already lost the derivative.
3. **The derivative batch axis is a register budget, not free parallelism.** Computing `k`
   derivatives concurrently in one shared-memory-resident adjoint kernel needs `k + 2` state tiles
   [1]; on 100 KB of shared memory the tile shrinks as `k` grows. So the "batch the gradient"
   instinct (the one a torch user has) collides with occupancy: QARK's search space has to be
   pruned by the interaction between `k`, tile size and addressing before any measurement is useful.
4. **"O(√d) memory" is not a property of the circuit — it is a property of the kernel's fusion
   width.** With checkpointing at block size `b` over `d` layers, peak memory is
   `M_total(b) ≃ (⌈l_var/α⌉·b + d/b)·M_sv ≥ 2·√(⌈l_var/α⌉·d)·M_sv`, minimised at
   `b* = √(d / ⌈l_var/α⌉)`, where `l_var` is variational gates per layer, `M_sv` the size of one
   state vector, and `α` the *effective number of gates a kernel fuses into one staged tensor*
   (`α = m` fused gates; `α = 2m` with bfloat16 staging). For the 1,000-layer benchmark this gives
   `b* = √(1000/7) ≈ 12` (fused) and `b* = √(1000/3.5) ≈ 17` (mem-save) [2]. Without `α`, two
   "O(√d)" implementations cannot be compared — the coefficient is `√(⌈l_var/α⌉·M_sv²)`. A fused
   kernel buys memory as well as throughput: the two gains are the same parameter.
5. **Where there is no kernel to schedule, there is no speedup to win.** Adjoint is analytic by
   nature; PennyLane raises on `shots > 0` with adjoint and restricts `lightning.qubit` to
   expectation values [5]. On real QPUs there is no rewind of a measured state, so the derivative
   kernel degenerates into a measurement-setting/shot-batching kernel — and the 2025–26 hardware
   results say the cost there is interface latency and shot count, not FLOPs [1.1 §4–5]. Kernel
   engineering is a **simulation-side** story; it does not transfer to hardware as "faster
   gradients", only as "fewer and better-batched executions".

Reading of the field: the 2026 systems papers stopped asking *which* differentiation rule is best
and started asking *which schedule* to compile for the repeated workload. QARK calls the repeating
structure a regularity to exploit and caches its plan while circuit structure is fixed [1]; Kawase
calls the same thing a fusion problem in both directions and pairs it with checkpoint blocks [2];
Q-TranSim notes that ML compilers cannot even be pointed at batched circuit simulation because its
execution is not compatible with the tensor abstractions those compilers assume [10]. The gap this
doc names is that **no paper reports the estimator × kernel cross-product**: every "adjoint is
faster than PSR" claim in 2025–26 is a claim about default implementations, and the defaults differ
by up to two orders of magnitude.

---

## 1. What counts as a "backpropagation kernel" (scope boundary with 1.1)

Topic 1.1 asked where the gradient bottleneck is and answered with a five-layer cost stack at the
*algorithm* level: expressivity vs measurement settings, differentiation path, shot noise, interface,
optimizer. This doc assumes that stack and asks a different question: **given a chosen
differentiation path, what must a kernel do, and what does the kernel's own resource envelope
(registers, shared memory, L2, launch queue) decide that the algorithm does not?**

Concretely, four kernel classes appear in the 2025–26 literature:

| Class | What it computes | Where the cost lives | Representative |
|---|---|---|---|
| State-vector adjoint kernel | `⟨λ| ∂U/∂θ |ψ⟩` for every gate in one backward sweep | state-vector traffic, launches, tile registers | QARK [1], Lightning-GPU [6] |
| Fused forward+backward gate block | product of `m` consecutive gates and all `m` derivatives inside the block | register file (must hold `|ψ_{j..j+m}⟩`, `|λ_{j..j+m}⟩`) | Kawase [2] |
| Tensor-network backward contraction | gradients of a contracted network w.r.t. marked input tensors | contraction path, slicing, workspace | cuTensorNet `PrepareGradientsBackward` [3] |
| Autograd bridge kernel | batch axis over samples + `∂L/∂θ` into a `torch.Tensor` | batch memory, tracing/recompile, dtype staging | cuQML [4], Catalyst `@qjit` [5], JAQSI [7] |

The honest boundary: a "kernel" here includes the *compiler* that emits it. `@qjit` [5],
TensorCircuit-NG's AD/JIT/vmap stack [8] and Q-TranSim's tensor transpilation [10] are part of the
kernel story because the schedule that gets emitted is the thing that decides the wall clock.

---

## 2. The stack, with numbers

### 2.1 Three implementations of the same adjoint

Same task (adjoint gradient of a parametrised circuit), three implementations, RTX 6000 Ada:

| Implementation | What it is | Adjoint gradient cost |
|---|---|---|
| Qiskit Aer adjoint | general-purpose simulator, adjoint as a plugin path | **264.9 s** mean per gradient; > 24 qubits exceeds **12 h** [1] |
| PennyLane Lightning-GPU | dedicated GPU adjoint, Kokkos kernel suite [6] | **134.8×** geometric-mean faster than Aer [1] |
| QARK | fused layer primitives + adjoint + schedule selection | **29.4×** geomean / **141.8×** max faster than PL-GPU; **24.7× / 113.0×** on RTX 4090 [1] |

QARK's evaluation: 8 circuit families × 13 qubit-count configurations = 104 cases, 1,000
repetitions, mean end-to-end time from first GPU kernel launch to CPU result [1]. The reported
speedup is over the *native GPU adjoint* of a production library — not over a strawman.

### 2.2 Derived: the schedule/estimator ratio

Let `P` be the number of variational parameters, `S` the measured kernel-level speedup of a tuned
schedule over the reference implementation of the *same* estimator on the same device, and assume
the usual cost shapes from [1] (PSR: `2P` circuit evaluations; adjoint: two traversals, one forward
and one backward, plus recompute where checkpointing):

```
cost_PSR          ≈ 2P · c_eval
cost_adjoint      ≈ 2 · c_eval            (algorithm level, 1.1)
cost_adjoint_tuned≈ (2 · c_eval) / S      (schedule level, this doc)

=>  cost_PSR / cost_adjoint_tuned  ≈ P / S
```

With `S = 29.4` (Ada geomean) the crossover is `P ≈ 29`; with `S = 141.8` (max) it is `P ≈ 142`.

**Reading.** For small models — and every 2025–26 hybrid benchmark in the 4–16 qubit range has
`P` in the tens — the schedule decision is the same size as, or larger than, the estimator
decision. Two consequences:

- A benchmark that compares `diff_method="parameter-shift"` against `diff_method="adjoint"` on
  one simulator is measuring *default implementation quality*, not method quality, unless both
  paths share a schedule and a kernel. (This is the concrete reason 1.1's estimator rankings
  should be quoted with the implementation attached.)
- For large `P` (thousands of parameters), the estimator still wins asymptotically — `P/S`
  grows without bound. Kernel work is worth most exactly where QML research actually runs: small
  qubit counts, tens to hundreds of parameters.

Caveat, stated plainly: `S` is not a universal constant. It is 5.6× at 20 qubits and larger both
below and above (§2.3). The ratio is an order-of-magnitude argument, not a formula to plug in.

### 2.3 Why the speedup is not monotone: the L2 cliff

QARK's speedup over PL-GPU **falls to a minimum of 5.6× at 20 qubits and rises again beyond it** [1].
The paper's explanation, from profiler counters (GPU-active ratio, L2 hit rate, DRAM traffic):

- Below 20 qubits both kernels read and write inside L2; DRAM traffic is negligible (< 35 MB), so
  the advantage is almost entirely **GPU-active time ratio** (kernel launch + synchronisation
  overhead), and that advantage narrows as circuits grow.
- Beyond 20 qubits PL-GPU's L2 hit rate drops and DRAM traffic rises, so the advantage becomes
  **memory locality** and widens again.

Two things follow. (a) At small qubit counts the win is **launch overhead**, not arithmetic — a
kernel that reduces launches/syncs wins without changing a single FLOP. (b) At the cliff, the
number that matters is the cache-reuse footprint of the *schedule*, not the simulator's headline
"supports up to N qubits". Note also that RTX 6000 Ada has 96 MB L2 and 142 SMs while RTX 4090 has
72 MB and 128 SMs [1] — the cliff is device-specific.

### 2.4 What the schedule is choosing (QARK's option space)

QARK's design is worth restating as a pattern because it is the most explicit statement in the
literature of what a kernel schedule is [1]:

1. **Fusion partition `ℱ`** — which gates fuse into a block. The full space is "more than the Bell
   number `B_n`" partitions; pruning to blocks that fuse gates on a continuous qubit interval
   reduces it to `O(n log n)` candidates.
2. **Concurrent derivatives `k_g`** — per fusion group, `1 ≤ k_g ≤ (group's parameter count)`,
   constrained by the register equation (below).
3. **Amplitudes per thread `a_g`, threads per block `t_g`** — the occupancy choice.
4. **Address mapping `ℓ_g`** — which amplitude bits stay tile-local vs batched; any subset of the
   non-local bits of size `n − |L_g^local|`.

Selection is: prune by structure + hardware constraints, then **measure on representative shallow
layers**, then reuse the plan while the circuit structure is fixed — spreading the selection cost
over the repeated training iterations [1].

**The register constraint (this is the load-bearing equation for claim 3):** for a
shared-memory-resident adjoint, computing `k` derivatives in parallel requires `k + 2` state tiles,
and
`b_g = 2^{|L_g^local| + |L_g^batch|} ≤ min{a_g · …, shared-memory/block limit}` [1].
With 100 KB shared memory per SM, `k` and the tile size trade off directly.

**How much does the selection itself matter?** QARK's ablations [1]:

| Variant | What was removed | QARK's speedup over it |
|---|---|---|
| QARK-NP | search-space pruning replaced by random sampling from the full space | **15.2×** geomean, **47.2×** max |
| QARK-NS | no measurement; random config from the pruned space | **1.9×** geomean, **3.0×** max |

So: pruning + measurement is worth **15×** over "throw a valid config at it", and the measurement
step alone is worth **~2×** over a random member of the pruned set. The published 29.4× includes
both; a reader who wants only "did the tuning framework help" should quote 1.9–15.2×, not 29.4×.

**Cost of selection is amortised, and does not need to be repeated per depth:** speedup over
PL-GPU is roughly unchanged as the ansatz deepens from 8 to 40 layers at 16 qubits, i.e. a plan
chosen from *shallow* representatives remains good for the deep circuit [1]. This is the single
most transferable scheduling fact in the paper: **structure is stable during training, so choose
the schedule once, on a small instance, and keep it.**

---

## 3. Forward fusion vs backward fusion (claim 2 in full)

Kawase [2] is the clearest treatment of the asymmetry. Implementation: **Triton** kernels inside
**PyTorch**, wired into PyTorch autograd.

**Forward path.** Fuse `m` consecutive single-qubit gates on the same target qubit `t`:
`Fused Unitary = u^{(m)} ⋯ u^{(1)}`, then one pass over the state instead of `m` passes. This is
standard gate fusion.

**Backward path.** The naive version of the same trick needs `|ψ_j⟩, …, |ψ_{j+m−1}⟩` and
`|λ_j⟩, …, |λ_{j+m}⟩` in registers simultaneously [2]. The paper's alternative: start from the
stored `|ψ_{j+m}⟩` and the adjoint `|λ_{j+m}⟩`, and inside one kernel

1. each thread loads its assigned pairs of complex amplitudes;
2. iterate the fused gate index **in reverse**, `k = m … 1`, recomputing `|ψ_{j+k}⟩` from
   `|ψ_{j+k+1}⟩` and accumulating `∂L/∂θ_{j+k}`;
3. write out the `m` gradients.

Why this matters beyond implementation detail:

- **Fusion in the backward path changes what the block must expose.** A forward block's contract is
  "give me amplitudes, I give you amplitudes". A backward block's contract is "give me amplitudes
  and an adjoint vector, I give you `m` scalar derivatives and the new adjoint" — i.e. a fused
  block is *differentiable in its own right*, and every fused step must keep its scalar
  contribution recomputable. This is the same requirement that makes checkpointing possible (the
  block must be able to recompute its interior from its endpoints) and the same requirement that
  fails when someone fuses "suppress + record" steps and only stores the end state (see §7.2).
- **Memory-saving is a dtype/schedule decision inside the same kernel.** Staging the forward state
  in bfloat16 for the backward path halves the stored-state cost: the paper's "mem save" variant
  stores real/imag parts as bfloat16 for complex64 (or float32 for complex128). Measured: ~400 MB
  extra for the staged batched state, ~800 MB less than the PyTorch-native implementation [2].
  Cost: 5–10% slower on GH200 and 10–20% slower on RTX 4090 once ≥ 10 variational gates are fused
  [2]. A memory/throughput knob inside the kernel, not a hyperparameter of the model.

### 3.1 Headline numbers

- ≈ **20×** throughput improvement for a hardware-efficient ansatz (HEA) with ≥ 12 qubits, **> 30×**
  on a mid-range consumer GPU with limited memory bandwidth [2].
- With gradient checkpointing (`torch.utils.checkpoint`): a **20-qubit, 1,000-layer, 60,000-parameter**
  model over **1,000 samples** in ≈ **20 min/epoch** on GH200 — the paper's extrapolation to
  CIFAR-10 scale (tens of thousands of samples) is ~20 h/epoch [2].
- The cost model: `M_total(b) ≃ (⌈l_var/α⌉·b + d/b)·M_sv ≥ 2√(⌈l_var/α⌉·d)·M_sv`, minimised at
  `b* = √(d / ⌈l_var/α⌉)`. Definitions: `d` = HEA layers, `l_var`/`l_const` = variational/constant
  gates **per layer**, `α = m` fused gates (or `α = 2m` with bfloat16 staging of the stored
  outputs), `M_sv` = one state vector. For the 1,000-layer benchmark the paper's optima are
  **b* = √(1000/7) ≈ 12** (fused) and **b* = √(1000/3.5) ≈ 17** (mem-save), i.e. `⌈l_var/α⌉ = 7`
  and `3.5` respectively [2]. (The unfused native checkpointing baseline has the same shape with
  `l_var + l_const` in place of `⌈l_var/α⌉`.)

So claim 4 is literal: **`α` sits inside the square-root coefficient** (`2√(⌈l_var/α⌉·d)·M_sv`),
and the "O(√d)" bound only exists once a kernel has a fusion width. Two implementations that both
say "O(√d)" can differ by `√α` in the optimum block size and by `M_sv` (dtype) in absolute bytes.
The mem-save variant is the neat case: halving the stored dtype *doubles* `α` (α = 2m), which
lowers the memory floor (`2√(⌈l_var/2m⌉·d)·M_sv`) and *raises* the optimal block size, from
`b* = √(1000/7) ≈ 12` to `√(1000/3.5) ≈ 17`, because fewer stored states per block leave room for
a bigger block. (Its throughput cost — 5–20% at ≥ 10 fused gates — was measured above.)

### 3.2 What checkpointing assumes, and where it stops being valid

Checkpoint-and-recompute (used in [2] and discussed for optimal control in [25])
assumes the transition inside a block is **replayable**: recomputing `|ψ⟩` from a stored checkpoint
must give back exactly what was there. That holds for unitary state-vector evolution (and for the
fused blocks of [2]) because the kernel is deterministic and (in the simulation sense) invertible.

It does **not** hold for a transition with a clamp, a clip or a saturation: recomputation from a
checkpoint then gives a different state than the forward pass did, and the gradient silently
belongs to a different trajectory. This is the transferable warning: *checkpointing is a statement
about the transition function, not a memory trick.* Any framework that stores periodic snapshots
and "recomputes between them" must first establish that its transition is lossless (a clamp
breaks this — see §7.2 and the framework's saturation measurements in its own safety research).

---

## 4. The derivative batch axis (claim 3 in full)

The distinguishing feature of a QML kernel, as opposed to a circuit-simulation kernel, is a **batch
axis over data samples** and **gradients that flow into a classical tensor**. cuQML states it as a
product gap: "cuqml adds the two things CUDA-Q does not give a torch model — a batch axis over data
samples, and gradients that flow into a torch tensor" [4].

Why the batch axis is not free:

- **State memory scales with batch × 2^n.** Kawase's motivation for the whole paper is exactly
  this: QML simulation needs memory linear in batch size and exponential in qubit count, "making
  it challenging even for a 20-qubit quantum circuit" [2].
- **In adjoint, batch and derivative-batch compete for the same tile budget.** `k + 2` state tiles
  per block [1]; `k` concurrent derivatives shrink the amplitude tile. Batch over samples is a
  third axis on the same resource.
- **The optimizer loop, not the forward pass, is the workload.** QARK measures gradients, not
  statevectors, and reports that a 22-qubit EQNN needs > 10,000 iterations, so a 2 s gradient is
  5.56 h of training [1]. A 12% gradient-speed change is a 12% training-run change.

**The autograd boundary is a real interface with real failure modes.** Observed in the docs:

- **Analytic-only.** Adjoint and backprop are analytic; `shots > 0` raises
  (`DeviceError: Finite shots are not supported with adjoint + default.qubit`) [5]. So a kernel
  that wants to be adjoint-fast and shot-realistic cannot be both; the bridge has to pick, or
  expose two kernels.
- **Measurement-basis restrictions.** `lightning.qubit` adjoint supports expectation values only;
  `default.qubit` can differentiate other measurements in the Z basis and recommends
  `device_vjp=True` for scaling; state gradients need complex-aware AD and fail in Autograd
  without a scalarised loss [5].
- **Tracing / recompilation.** Catalyst compiles hybrid Python+PennyLane+JAX programs through
  `@qjit` to native code, "preserving control flow like conditional branches" [5]; JAQSI represents
  circuits as pure functions of numerical inputs to get vectorised batches and JIT [7]. The
  contract is: **structure must be static for the compiler; only numbers may change.** That is
  exactly the same condition QARK's plan reuse needs [1] and the same condition that makes
  checkpointing worthwhile [2]. Three independent papers converge on "structure fixed during
  training" as the exploitable invariant — which is the closest thing this literature has to a
  theorem.

**Adoption evidence that the bridge is the product (not the simulator):**

- cuQML 0.1.0 (PyPI, Dec 2026): CUDA-Q backend with batched adjoint gradient and torch interop;
  builds two CUDA-Q targets and four plugins on import [4].
- Catalyst 0.15/0.16: adjoint differentiation is the **default** on Lightning devices [5].
- JAQSI (Oct 2026): gate + pulse in one differentiable JAX model; gate and channel fusion;
  adjoint with a constant number of statevectors; at gate level "on par or an order of magnitude
  faster" than PennyLane/Qiskit/Qibo/Qulacs/QuTiP/dynamiqs up to 12 qubits, on par with Lightning
  beyond 18; pulse benchmarks ≥ 5× faster even with the closed-form solver disabled [7].
- TensorCircuit-NG (2026): JAX/TF/PyTorch backends, one end-to-end differentiable graph, automated
  data parallelism and model-parallel tensor-network slicing, near-linear speedup on GPU clusters
  for distributed variational algorithms, CIFAR-100 end-to-end QML [8].
- FlagQuantum (PyTorch-first, statevector/MPS/tensor-network, autograd) [12]; metalq (Metal
  backend with adjoint on GPU + PyTorch) [13]; SuperGrad (differentiable superconducting-processor
  simulator, backprop through pulse/Hamiltonian design, Quantum 9, 1722) [9]; PulserDiff (pulse
  differentiable extension for Pulser) [14].

---

## 5. Where the kernel layer is *not* the answer

### 5.1 ML compilers do not currently generate these kernels

Q-TranSim (PACT '26) is the sharpest statement of the gap: modern ML compilers (e.g. the PyTorch
compiler) can auto-generate optimised GPU kernels from high-level tensor programs, **but cannot be
applied to batch quantum circuit simulation because its execution is not compatible with the
tensor abstractions and memory layouts those compilers assume** [10]. Manual kernel development is
then the bottleneck: many kernels to write and maintain, long turnaround. The paper's own answer is
tensor transpilation to get batch simulation through a compiler pipeline.

Implication for anyone building QML infrastructure in 2027: the "just write it in Triton and let
torch.compile fuse it" path works *when* the layout is expressible as dense tensor ops (Kawase's
fused single-qubit blocks are, [2]); it does not work for the addressing-heavy, tile-local
adjoint kernels that QARK hand-tunes [1]. Both approaches are in use; the boundary is whether the
kernel's cost is arithmetic or addressing.

### 5.2 Representation beats device more often than people expect

Novák et al. [11] compare statevector, direct Pauli evolution and MPS on CPU/GPU across width,
depth, precision and core allocation:

- Direct Pauli evolution wins for **complex molecular** variational Hamiltonian ansätze; GPUs win
  for **wide spin** and hardware-efficient circuits.
- Matched NumPy Pauli updates: **3.45×** on two-layer full LiH; GPU ≈ **30×** over 18-thread Aer
  for 28-qubit, four-layer TFIM, both FP64.
- MPS is the right tool when limited entanglement allows compression.
- Corrected CPU FP32 can meet the tested tolerance, **but costs more than FP64** (correction
  overhead) — i.e. "use lower precision" is not a free 2× at the representation level (contrast the
  dtype staging in [2], which *is* nearly free because it is only for the checkpoint copy).

So kernel optimisation competes with representation choice: a 3.45× win from a better Pauli kernel
is smaller than the 30× from moving the whole evaluation to a GPU, and both are smaller than
choosing the wrong representation. This matches QARK's own framing: the choice of schedule depends
on circuit family, size and device, and no single analytical rule predicts it — measure on
representative layers [1].

### 5.3 Hardware: no rewind, so the kernel is a batcher

An adjoint sweep is a time-reversed traversal of the circuit's unitary. On a QPU, measurement ends
the state; there is no rewind, and even where mid-circuit structure permits an adjoint trick, the
finite-shot noise of the backward pass would be correlated with the forward one in ways the
estimator's variance formula does not cover. The published 2025–26 hardware results reflect this:
interface latency dominates iteration time and GA outperforms gradient methods on an ion trap
(doc 1.1 §4, [1.1 ref 12]); a workflow model shows batching shots per iteration moves a run from
latency-bound to compute-bound [1.1 ref 14]; a parallel-data method collapses executions per
cost-function evaluation from `N` to 1 [1.1 ref 15]; circuit cutting pays `O(9^c)` per estimator
query where classical reconstruction is a median 53% of per-query time [1.1 ref 13].

What survives from the kernel layer onto hardware is (a) **shot batching** (one launch/socket round
trip for many settings), (b) **measurement-setting grouping** (the gradient measurement efficiency
`F_eff` bound of [17] is literally a statement about how many gradient components a single setting
can read), and (c) **data loading** — the approximate-quantum-loader line (AQER: infidelity scales
linearly with total entanglement entropy across subsystems; validated to 50 qubits) [15] is the
"unmeasured kernel" on the hardware side, since a badly loaded input can cost more than any
gradient schedule can save.

---

## 6. A routing table (decision procedure)

| Situation | Do this | Why |
|---|---|---|
| Simulator, `P` < ~30, repeated training loop | Tune the **schedule** before the estimator; treat PSR and adjoint as both viable | schedule gap (S ≈ 29) ≥ estimator gap (`P`) [1] |
| Simulator, `P` ≥ ~100, structure fixed | adjoint + cached plan; consider fused backward blocks + checkpointing at `b* = √(d / ⌈l_var/α⌉)` | estimator gap dominates; optimal `b*` depends on kernel `α` [1][2] |
| Simulator, circuit > 18 qubits, single device | check the L2 cliff and dtype staging before quoting a speedup | speedup is non-monotone; min 5.6× at 20 qubits [1] |
| Shot-based / noisy estimation | adjoint is unavailable (analytic only); PSR with variance-minimising shifts [19], or gradient estimators with better scaling | `DeviceError` with finite shots [5]; extended PSR [19] |
| Real QPU | batch shots, group commuting settings, fix the data loader first | latency/shot bound, not FLOP bound [1.1 §4–5][15][17] |
| Deep circuit, low entanglement | MPS / direct Pauli representation, not a faster statevector kernel | representation wins: 3.45× (Pauli) and 30× (GPU) in [11] |
| Building a framework | give the device a **batch axis** and a **`∂L/∂θ` into the host tensor** at the boundary; keep structure static for the compiler | cuQML's product gap [4]; `@qjit` recompiles on structure change [5] |

---

## 7. Cross-Domain Impact

### 7.1 For QMLSys (the portfolio's stated objective)

- **Publishable claim to test.** The `P/S` crossover (§2.2) is a falsifiable claim, and no paper
  reports it. Experiment shape: pick 2 ansätze × 2 simulators × 2 estimators × 3 kernel schedules
  (default adjoint, default PSR, tuned) at 8/10/12/14/16 qubits, with `P` swept 4→128. Prediction:
  the tuned-PSR/tuned-adjoint ratio tracks `P` with slope 1, the two default implementations
  differ by ~10–100×, and therefore no estimator ordering is stable until `P > 100`.
- **Benchmark protocol** (what the field should report, and what 1.6's benchmark work should
  inherit): report GPU-active ratio, L2 hit rate and DRAM traffic alongside wall clock (QARK's
  choice [1]); report `b` and `α` whenever checkpointing is used [2]; report the baseline's
  identity (Aer adjoint 264.9 s is not "adjoint"). JAQSI's benchmark discipline — same suite
  across six simulators, with the closed-form solver disabled as a control — is the right shape
  [7].
- **The kernel gap is a compiler gap.** Q-TranSim's complaint [10] plus FlagQuantum/metalq/cuQML
  [12][13][4] says the practical moat in QMLSys is not the simulator but the compiler-and-autograd
  bridge. Anyone's "systems paper" here should be measured in `@qjit`-like support for
  mid-circuit/control-flow, batch axes and device-agnostic backends, not in qubit counts.

### 7.2 For the isonome-framework (the structural analogue)

The framework is not a quantum simulator, so the transfer is structural. Four rules from the
kernel layer that map onto concrete framework machinery:

**(a) Fusing steps is a credit-assignment contract.** A fused adjoint block must keep each
parameter's scalar contribution recoverable, or the gradient is wrong even though the end state is
right [2]. The framework's analogue is the cooldown manager (DEP-031): it merges the "suppress"
and "re-stamp the window" steps, and only the end state (last_tick) is kept, so the per-hit
attribution is lost and a 1-per-tick source pins at the 0.01 floor. Rule: **any fused handler must
keep the per-step contribution recoverable (a count, a weight, or a per-step record) — an endpoint
plus an absorbed step is a lost derivative.**

**(b) Checkpoint-and-recompute requires a replayable transition.** Checkpointing is valid because
unitary evolution is invertible and deterministic [2]. The framework's engine applies
`p ← clip(p + (1−d)·s·c)` — a clamp is information-destroying, and its own safety research
measured RMS saturation at 0.59–0.71 (vs 1/√3 = 0.577 for uniform-on-clip) and boundary occupancy
8–12%. Rule: **never recompute between stored snapshots of a clipped integrator; store the
checkpoints.** If a future feature wants "replay from tick k", the clamp has to be recorded with
its pre-image, not inferred.

**(c) Choose the schedule once, on a small instance, while structure is fixed.** QARK measures on
representative shallow layers and keeps the plan for the whole (deeper) run, with speedup flat from
8 to 40 layers [1]; Kawase's optimal checkpoint block depends on the kernel's `α`, a fixed
property of the schedule [2]. The framework's adaptive controllers currently *commit* to one
schedule (the safety research's measured latch: adaptive damping at 0.95 after 33 events, never
recovering in 500 quiet ticks; DEP-018). Rule: **make the choice among 2–3 candidate schedules
explicit, based on structural invariants (axis count, pillar mix, tick cadence), measured on a
short representative window, and amortised — rather than letting the first episode's response
become the permanent schedule.**

**(d) The batch axis is a missing surface, not a missing measurement.** A torch model had to be
handed a batch axis and a tensor gradient by cuQML, because the device's API stopped at scalar
calls [4]. The framework's only fleet-level aggregate (`FleetTensionView.from_agents`) reads
member snapshots one agent at a time; there is no batched per-agent view, which is why the
dashboard's fleet rows need an id→name side map and a hand-computed cut. This is not a defect — it
is the same "the consumer wants a batch and the producer offers a scalar" boundary. A batched
`snapshots(members)` (list-in, list-out, same tick) would be the framework's analogue of the batch
axis; no blocker registered, advisory only.

### 7.3 For robotics / edge deployment

Same lesson as 1.1 §8.3 with a kernel accent: on a robot, the derivative you can afford is
whichever one fits the latency budget of the control loop, and the kernel-level numbers say that
budget is decided by data movement (launch + cache), not by method. JAQSI's pulse-level path
(gate and channel fusion; single-term Hamiltonian evolution reduced to a scalar pulse-area
integral; cached execution plans and compiled solvers; ≥ 5× faster than other simulators even with
the closed-form solve disabled) [7] is the closest thing in this literature to "control-loop-grade
differentiable simulation" — and SuperGrad's target audience (design optimisation, optimal control
of a superconducting processor) [9] is the same "differentiable hardware model" need one level up.

---

## 8. Proposed registration for the framework

**No new blocker.** Unlike topics 4.1 and the direction-8 research, this topic has no code
dependency in `isonome-framework`: the framework has no quantum or gradient code, and the four
rules in §7.2 are advisory readings of already-registered items (DEP-018, DEP-031). Registering a
"liveness"-style blocker here would manufacture work.

Two watch items (not blockers), for whoever picks up the adaptive-schedule thread:

- **W1 (schedule selection).** Framework currently commits to one adaptive schedule per controller;
  the kernel literature's measured value of plan *selection* (1.9–15.2× over random valid configs,
  [1]) suggests measuring schedule choice on representative windows before asserting that an
  adaptive controller is "the" design.
- **W2 (recompute).** The framework has no recompute path today; if one is added for snapshots,
  the clamp (§7.2b) makes it invalid unless pre-images are recorded.

---

## 9. Open questions

1. **The `P/S` crossover, measured.** Does the tuned-PSR / default-adjoint ratio actually track `P`
   with slope 1 across simulators? And does the crossover sit near `P ≈ 30` on both a datacenter
   and a consumer GPU (QARK's own geomean changes from 29.4× to 24.7× between them [1])?
2. **Is `α` (effective gates per staged tensor) a portable parameter?** Kawase defines `α = m`
   (fused gates) and `α = 2m` with bfloat16 staging, and reports `⌈l_var/α⌉ = 7` (fused) and
   `3.5` (mem-save) as the per-layer stored-state count for a 1,000-layer single-qubit HEA [2];
   can `α` for a two-qubit-entangler block be predicted from the kernel's register use, making
   `b*` computable before measuring?
3. **Can the backward-fusion contract be expressed as a compiler pass?** Q-TranSim says ML
   compilers cannot express batched circuit execution [10]; Kawase's backward path is a fused
   "recompute-and-accumulate" loop, which *is* expressible as a scan with a checkpointed carrier —
   the question is whether a torch/Triton-level compiler can emit it without hand-written kernels.
4. **What is the shots-side analogue of schedule selection?** Adjoint is analytic-only [5]; on
   hardware the choice is between shot budgets, shift rules (extended PSR, variance-minimising
   shifts [19]; Bayesian PSR [20]) and grouping by measurement efficiency [17]. Is there a
   measured analogue of "the schedule dominates the estimator" for shot-budget allocation?
5. **Noise.** Every number in [1] and [2] is noiseless state-vector. JAQSI reports density-matrix
   gradient simulation up to 12 qubits one order of magnitude off the pack [7], and the
   channel-fusion path is the only head-to-head here — does a fused noisy backward pass (density
   matrix, `k+2` tiles becomes `k + 3` objects) keep the adjoint advantage, or does the channel
   structure put PSR back in front at realistic noise levels?
6. **Does the L2 cliff move with batch size?** QARK's cliff is at 20 qubits for single-circuit
   adjoint [1]; QML workloads are batched. If the cliff is really a working-set-per-tile
   question, batch should move it — a cheap, publishable measurement.

---

## 10. Literature

**Kernel-layer systems (primary for this doc)**

[1] Zhang, R., Liu, J., Wu, A., Pang, P., Sun, S., Feng, Y., Chen, Q., Leng, J., Guo, M.
*Making Repeated Variational Circuit Optimization Efficient on GPUs* (QARK). arXiv:2611.28571
(2026-11-21), cs.DC, 15 pp. — Aer adjoint mean 264.9 s (> 24 qubits > 12 h); PL-GPU 134.8× geomean
over Aer; 22-qubit EQNN 628 s → 2 s, 10,000 iterations ⇒ 5.56 h; QARK 29.4× geomean / 141.8× max
over PL-GPU on RTX 6000 Ada (142 SMs, 96 MB L2, 48 GB, 100 KB smem), 24.7× / 113.0× on RTX 4090
(128 SMs, 72 MB L2, 24 GB); 104 configurations (8 circuits × 13 qubit counts); 1,000 repetitions;
min 5.6× at 20 qubits; QARK-NP 15.2× / 47.2×; QARK-NS 1.9× / 3.0×; depth 8→40 speedup flat;
`k+2` state tiles; address/tile model `b_g = 2^{|L_g^local|+|L_g^batch|}`; BP `O(P·4^n)` memory.

[2] Kawase, Y. *Fast and memory-efficient classical simulation of quantum machine learning via
forward and backward gate fusion*. arXiv:2603.02804 (v1 2026-03-03, v2 2026-04-03). — Triton +
PyTorch, forward+backward fusion, reverse in-kernel gate iteration for `∂L/∂θ_{j+k}`;
`M_total(b) ≃ (⌈l_var/α⌉·b + d/b)·M_sv ≥ 2√(⌈l_var/α⌉·d)·M_sv`, minimised at
`b* = √(d/⌈l_var/α⌉)`; for 1,000 layers `b* = √(1000/7) ≈ 12` (fused) and `√(1000/3.5) ≈ 17`
(mem-save, α = 2m); `d`, `l_var` per layer, `M_sv` per state vector; ~20× throughput (HEA ≥ 12 qubits), > 30× on a limited-bandwidth consumer GPU;
20 qubits / 1,000 layers / 60,000 parameters / 1,000 samples ≈ 20 min/epoch (GH200); bfloat16
staging: ~400 MB extra, ~800 MB less than PyTorch native; 5–10% (GH200) / 10–20% (4090) slowdown
with mem-save at ≥ 10 fused gates.

[3] NVIDIA cuQuantum / cuTensorNet — *Code example (gradients computation): computing gradients via
backward propagation* (cuTensorNet ≥ v2.9 network-centric API: `cutensornetNetworkPrepareGradientsBackward`,
`cutensornetNetworkComputeGradientsBackward`, `cutensornetNetworkSetAdjointTensorMemory`). Docs,
cuQuantum 25.x–26.x.

[4] cuQML 0.1.0 (PyPI, published 2026-12-03). CUDA-Q simulation backend with batched adjoint
gradient and PyTorch interop; "a batch axis over data samples, and gradients that flow into a torch
tensor"; two CUDA-Q targets and four plugins built on import.

[10] Q-TranSim: *Batch Quantum Circuit Simulation using Tensor Transpilation*. PACT '26,
pp. 370–385, DOI 10.1145/3838684.3846839. BQSim memory-inefficient; PyTorch compiler cannot be
applied to BQCS because execution is not compatible with compiler tensor abstractions/memory
layouts; tensor transpilation as the bridge.

[11] Novák, V., Rečka, R., Knebl, O., Zelinka, I. *Efficient simulation of variational quantum
circuits: representation, accuracy and CPU/GPU allocation*. arXiv:2611.24444 (2026-11-18).
Statevector vs direct Pauli evolution vs MPS; matched NumPy Pauli updates 3.45× on 2-layer full
LiH; GPU ≈ 30× over 18-thread Aer, 28-qubit 4-layer TFIM, FP64; CPU FP32 corrected meets tolerance
but costs more than FP64.

**Frameworks, compilers, differentiable simulators**

[5] PennyLane Catalyst (0.15 / 0.16 dev release notes; Quick Start; *Unsupported gradient
configurations*, PennyLane 0.45.1 docs). `@qjit` JIT/AOT compilation of hybrid Python+PennyLane+JAX
programs preserving control flow; adjoint differentiation is the default on Lightning devices;
adjoint is analytic (`DeviceError: Finite shots are not supported with adjoint + default.qubit`);
`lightning.qubit` adjoint supports expectation values only; `default.qubit` Z-basis measurements
with `device_vjp=True`.

[6] Asadi, A., Dusko, A., Park, C.-Y., Michaud-Rioux, V., Schoch, I., Shu, S., Vincent, T.,
O'Riordan, L. J. *Hybrid quantum programming with PennyLane Lightning on HPC platforms*.
arXiv:2403.02512 (2024). CPU/GPU/HPC state-vector suite; SIMD intrinsics, multi-threading, batched
task-based multi-GPU execution, distributed forward and gradient execution; up to 30 qubits single
device, 41 multi-node.

[7] Strobl, M., Franz, M., Scheller, L., Kuehn, E., Mauerer, W., Streit, A. *JAQSI: Just Another
Quantum Simulator*. arXiv:2610.05086 (2026-10-04). JAX; circuits as pure functions; vectorised
batches + JIT; gate and channel fusion; adjoint with constant number of statevectors; pulse level:
single-term Hamiltonians reduced to scalar pulse-area integrals, cached execution plans and
compiled solvers; benchmark vs PennyLane, Qiskit, Qibo, Qulacs, QuTiP, dynamiqs — on par or ~1
order of magnitude faster up to 12 qubits, on par with Lightning beyond 18; pulse ≥ 5× faster even
with closed-form solve disabled (≤ 1.5× penalty when disabled).

[8] Zhang, S.-X. et al. *TensorCircuit-NG: A Universal, Composable, and Scalable Platform for
Quantum Computing and Quantum Simulation*. arXiv:2602.14167; Quantum Sci. Technol. 11, 0450h4
(2026). Unified differentiable graph over quantum circuits, tensor networks and neural networks on
JAX/TF/PyTorch; automated data parallelism and model-parallel tensor-network slicing; near-linear
speedup on GPU clusters; CIFAR-100 QML end-to-end.

[9] Wang, Z., Wu, F., Zhao, H.-H., Wan, X., Ni, X. *SuperGrad: a differentiable simulator for
superconducting processors*. Quantum 9, 1722 (2025), arXiv:2406.18155. Backpropagation through
Hamiltonian/pulse simulation for processor design, optimal control and data fitting.

[12] FlagQuantum 0.4.0 (PyPI, 2026) — PyTorch-first differentiable quantum computing framework;
statevector/MPS/tensor-network backends; autograd and standard optimizers.

[13] metalq (PyPI) — Metal backend with fully differentiable execution, adjoint differentiation on
GPU, PyTorch integration.

[14] PulserDiff — pulse differentiable extension for Pulser (INSPIRE 2924287; Nikhef).

**Data loading, measurement efficiency, gradient estimators (context)**

[15] AQER: *A Scalable and Efficient Data Loader for Digital Quantum Computers*. arXiv:2602.02165
(2026). Unified approximate-quantum-loader framework; achievable infidelity scales linearly with
total entanglement entropy across subsystems; experiments up to 50 qubits.

[16] Companion doc, topic 1.1: `content/qml/optimization-paths-hybrid-qml.md` — the five-layer
cost stack at algorithm level; PSR = `2P` evaluations; adjoint = two traversals, `O(2^n)` memory;
interface latency and shot batching (its refs [12]–[15]); the RL-gradient result (RLQ-Grad,
arXiv:2609.31066).

[17] Chinzei, K., Yamano, S., Tran, Q. H., Endo, Y., Oshima, H. *Trade-off between gradient
measurement efficiency and expressivity in deep quantum neural networks*. npj Quantum Inf. 11, 79
(2025). `X_exp ≤ 4^n/F_eff − F_eff`, `X_exp ≥ F_eff`; measurement efficiency is the number of
gradient components one setting can read.

[18] Heidari, M., Mozakka, M., Szpankowski, W. *Hadamard Test is Sufficient for Efficient Quantum
Gradient Estimation with Lie Algebraic Symmetries*. NeurIPS 2025.

[19] Lai, Z., Hu, J., An, D., Wen, Z. *Extended parameter shift rules with minimal derivative
variance for parameterized quantum circuits*. arXiv:2508.08802 (2025). Arbitrary Hermitian
generators; variance-minimising shifts; equidistant PSR optimal under weighted shots.

[20] Pedrielli, S., Anders, C. J., Funcke, L. et al. *Bayesian Parameter Shift Rule in Variational
Quantum Eigensolvers*. arXiv:2502.02625 (2025). GP posterior-mean derivative with uncertainty.

**Method foundations**

[21] Jones, T., Gacon, J. *Efficient calculation of gradients in classical simulations of
variational quantum algorithms*. arXiv:2009.02823 (2020). — the adjoint expectation-value gradient
PennyLane implements [5].

[22] Schuld, M., Bergholm, V., Gogolin, C., Izaac, J., Killoran, N. *Evaluating analytic gradients
on quantum hardware*. Phys. Rev. A 99, 032331 (2019).

[23] Mitarai, K., Negoro, M., Kitagawa, M., Fujii, K. *Quantum circuit learning*. Phys. Rev. A 98,
032309 (2018). — parameter-shift rule.

[24] Luo, H., Liu, J.-G., Zhang, P., Wang, L. *Yao.jl: Extensible, Efficient Framework for Quantum
Algorithm Design*. Quantum 4, 341 (2020). — adjoint differentiation in a compiled language.

[25] Checkpointing in optimal control: *Reducing Memory Requirements of Quantum Optimal Control*
(arXiv:2203.12717) and *Quantum Optimal Control via Semi-Automatic Differentiation*
(arXiv:2205.15044) — periodic checkpointing stores `O(C + N/C)` matrices for `N` time steps and
interval `C`; the classical ancestor of the `b*` trade-off in [2].

[26] *A Performance Model for Hybrid Quantum-Classical Workflows*. arXiv:2607.15426 (2026) —
`T_Q + T_C + communication`; batching shots moves latency-bound → compute-bound.

[27] *DistributedEstimator: Distributed Training of Quantum Neural Networks via Circuit Cutting*.
arXiv:2602.16233 (2026) — `O(9^c)` per estimator query; reconstruction median 53% of per-query
time at 3 cuts.

[28] Luu, N. T., Luu, D. T., Nam, P. N., Thang, T. C. *Modeling Quantum Neural Network Gradient
With Reinforcement Learning*. arXiv:2609.31066 (2026) — RLQ-Grad; cost scales with `P` not Hilbert
dimension.

[29] Dutta, T., Jin, A., Liu, C. H., Latorre, J. I., Mukherjee, M. *Practicality of training a
quantum-classical machine in the noisy intermediate-scale quantum era*. iScience 28, 113058
(2025) — ion-trap QPU; interface latency; GA beats gradient methods.

[30] AMD technical article, *Fast-Track Quantum Simulation with Xanadu's PennyLane Lightning on AMD
GPUs* (2025-12-09) — Lightning's AD interop and multi-vendor GPU portability; evidence that the
kernel layer is now vendor-differentiated.

---

## 11. Ratings

**Quality: 4/5.** Every quantitative claim is quoted from a primary source published 2024–2026 and
the derivations (§2.2 cost ratio, §3.1 `b*` dependence on `α`) are marked as derived from quoted
numbers, not measured here. Deductions: no experiments were run in this repo, so nothing here has
been reproduced; the two kernel papers [1][2] are single-lab results without independent
replication; the noise/density-matrix question (§9 Q5) is unresolved in the literature.

**Publishability: ★★☆** (workshop / systems-track paper as is). Path to ★★★: measure the `P/S`
crossover (§2.2) across two simulators, two GPUs and three kernel schedules — a 2-week experiment
with QARK-style public baselines, and a claim nobody has reported.

**Contribution: ◆◆◇.** Synthesis of a literature that has not been read together (the GPU-kernel
papers [1][2][10], the differentiable-framework papers [4][5][7][8], and the representation paper
[11] cite each other sparsely), plus two derived items: the schedule/estimator ratio `P/S` and the
"`O(√d)` is a property of `α`" reading of the checkpoint model [2].

**Relevance to the portfolio:** closes a topic that 1.1 explicitly deferred (the interface layer,
1.1 §5) and answers it at the layer where the cost actually sits. It also gives topic 1.6
(benchmarks) its reporting requirements: baseline identity, GPU-active ratio, L2/DRAM traffic, and
`(b, α)` whenever checkpointing is used.
