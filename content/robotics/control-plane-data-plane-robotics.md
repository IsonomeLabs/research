# Control Plane / Data Plane Separation in Robotics: Research Findings

**Date**: 2026-12-31  
**Research Topic**: Topic 3.4 — Control Plane / Data Plane Separation in Robotics  
**Status**: Completed  
**Rating**: Publishability: ★★☆ | Contribution: ◆◆◇  
**Quality**: 4/5

---

## Summary

Topic 3.4 asked whether telecom/datacenter architecture principles — a control plane
that decides and a data plane that acts — transfer to robot fleets, and what a fleet
gains or loses by separating them. The short answer: the split transfers, but not in
the form the phrase suggests. In the networks it came from, separation was about
**authority and time**, not about which machine the code runs on: SDN let the decision
of *where traffic goes* evolve and scale separately from the act of *forwarding*, and
3GPP's CUPS let session state scale separately from packet throughput. A robot fleet
has the same axis, and it is under-exploited: almost all published fleet architectures
are *task* architectures (who gets which job) and almost none publish a **state
contract** between the planning plane and the moving parts.

Key findings:

1. **The fleet control plane is a mixed-criticality real-time system, and the
   literature now says so explicitly.** The most direct evidence is MC-TLS, a two-level
   scheduler evaluated on a production fleet of **800 mobile robots at 4,200 requests/s**
   (Meseguer-Valenzuela et al., 2026). The same "control plane" carries right-of-way
   grants (**50 ms** deadline), collision-avoidance replanning (**200 ms**), and task
   assignment (**2 s**) — a 40× spread in one service. Under FCFS, P99.9 latency was
   **312 ms** — 6× the *strictest* deadline — with a 2.7% deadline-miss rate. Splitting
   into a hard-real-time EDF+admission-control level and a constant-bandwidth-server
   level for soft requests cut misses to **0.003%** and task starvation from **14% to 0%**
   at 78% utilisation. Critically, the authors do **not** claim a deterministic guarantee:
   the admission control is an empirical upper-tail execution-time quantile. "The control
   plane" is not one criticality class.
2. **There is a third plane: the context plane.** The one paper that names it
   (arXiv:2609.00659, drone fleets) publishes a bounded descriptor — **≤ 1 KB at 10 Hz,
   180 B serialized for a four-peer fleet** — as the *only* thing the policy layer is
   allowed to reason over. Measured cost: **0.01% of data-plane bandwidth** and **0.10 ms
   per policy decision**. This is the missing primitive: a ceiling on what the control
   plane may know, so it cannot become a shadow copy of the data plane. The same paper
   reports that the *best* sharing policy flips with the byte budget (crossover between
   5% and 10% of full-sharing bandwidth; wrong policy costs up to **7.7 AP**), i.e. a
   fixed policy over a single context axis is provably wrong in at least one regime.
3. **Separating the planes creates a new failure class — stale authority — and a lease
   is not enough.** The standard answer from distributed systems is a fencing token:
   the *resource*, not the coordinator, must reject commands carrying a superseded
   epoch (Kleppmann 2016). For a fleet that means the motor/safety controller — the
   bottom of the data plane — must enforce the epoch, because the coordinator cannot
   know it has been superseded (pause, partition, restart). Our own framework produced a
   textbook instance of this failure before we had a name for it: a pillar whose
   `_engine` was nulled kept a cached `PillarEquilibriumView` and kept running
   `_on_equilibrium_sync` — the data plane executed a control object that was no longer
   authoritative (knowledge-bank DISCOVERY, role B, 2026-12-31). `unbind_engine()` exists;
   nothing enforces it at the point of use. Attach-time collision checks
   (`bind_engine` raising on a foreign engine, iteration-041) are ownership *at attach*,
   not authority *at execution*.
4. **The control plane's health detector is structurally blind to the data plane's
   experience.** Gray failure (Huang et al., HotOS 2017) is defined by *differential
   observability*: the failure detector's view and the application's view disagree, and
   nothing in the detector can notice. Every separated fleet has this shape — the
   fleet manager sees a robot that is registered, heartbeating, and ~100 ms stale
   while the robot's local planner is starved. The mitigation that actually works in
   our codebase is the data plane publishing **its own belief** (anchor age,
   `decay_lag_s`), not the control plane inferring it from a value.
5. **Fleet control planes fail metastably.** Bronson et al. (HotOS 2021) show a
   three-part pattern: a vulnerable state, a trigger, and a *sustaining effect* that
   amplifies load. A separated fleet control plane has the canonical ingredients —
   re-auction on robot loss, re-plan storms when a shared map changes, retry loops
   across planes. Measured in isonome: a burst of 4,000 Mneme stores makes the **next
   tick 1,516 ms** (steady state 3.6 ms) because `EPISODIC_CAPACITY = 1000` forces the
   overflow to be drained in one tick. That is work amplification at a capacity
   boundary, on the same thread as an **8 µs** equilibrium step. The archival plane's
   tail *is* the control plane's tail.
6. **Isolation is a certification requirement, not an aesthetic.** ISO 3691-4 makes
   ISO 13849 performance levels mandatory per safety function (Annex B lists them;
   person detection lands at PL d in the usual case). That safety-rated path cannot
   share a scheduler, a memory space, or a wire with the mission plane: Simplex-style
   runtime assurance puts a simple verified controller and a switch in the data path
   with the complex controller *advisory* (Sha 2001). The fleet manager is in the
   availability/efficiency loop, never in the safety loop.
7. **Separation does not imply a central authority — and robotics proves it.**
   Open-RMF's stated design assumption is that *"centralized command & control is not
   (always) an option"*. Its control plane is shared state, not an oracle: a shared
   space-time traffic schedule, peer-to-peer conflict negotiation, task auction where
   robots bid with their own local availability estimate, mutex groups as leases on
   regions, a reservation node for contested destinations, and commission/decommission
   that redistributes queued tasks. It also has **no stable wire protocol** by design —
   integrators use the SDKs. The lesson for a framework: the plane boundary is a *state
   contract*, and the contract's stability matters more than the algorithm behind it.
8. **Separate by deadline, not by layer name.** The failure mode of over-separation is
   a control plane on a polling loop that cannot meet the deadline it governs (a 1 Hz
   fleet manager cannot grant a 50 ms right-of-way). The rule that survives contact
   with the numbers: assign work to planes by its **deadline class**; the context plane
   is the low-rate channel that lets the slow class reason about the fast class without
   being on its critical path.

---

## Deep Analysis

### 1. What the telecom/datacenter split actually separated, and what it bought

The vocabulary comes from Software-Defined Networking. McKeown et al. (2008) proposed
OpenFlow as an open interface between a logically centralised controller and switches
that forward packets: the controller computes reachability/forwarding state; the switch
applies it at line rate. Kreutz et al. (2015) is the canonical survey and states the
three claimed properties plainly: (a) the control logic is decoupled from the
forwarding devices, (b) the network becomes **programmable** by a single software
abstraction, (c) each plane can be built and evolved on its own schedule — the control
plane can be replaced without touching switch hardware, and forwarding can be upgraded
without rewriting policy.

3GPP's CUPS did the same at a different seam: Release 14 (CT meeting, June 2017)
separated the EPC's control-plane nodes (SGW/PGW control function) from the user-plane
function, with the Sx interface and PFCP protocol between them. The point was not
latency; it was **independent scaling and independent placement**: subscriber session
state scales with signalling, packet throughput scales with bandwidth, and the user
plane can be dropped at an edge site (uplink classifier) without moving the control
plane. IETF/BBF carried the same pattern into broadband access (BNG CUPS;
Broadband Forum TR-458 reference architecture), which confirms it is a general
structuring rule for subscriber systems rather than a 4G-specific trick.

Google's B4 (Jain et al., SIGCOMM 2013) is the canonical existence proof that a
*logically* centralised control plane over a *physically distributed* data plane is
deployable at WAN scale — and is the reference most cited by robotics papers that want
a "fleet manager" role model.

Kubernetes/Borg contribute the second half of the idea, which robotics papers cite
less often: the control plane holds **desired state**, not commands, and the data plane
runs a *level-triggered* reconciliation loop (Verma et al. 2015, "Borg, Omega,
Andromeda"). Two consequences matter for a fleet:

- **Restart safety.** If the control plane dies or is partitioned, the data plane keeps
  executing the last desired state. Nothing needs to be re-issued when the controller
  returns, because reconciliation is idempotent.
- **The control plane is not the arbiter of truth about the world.** It is the arbiter
  of *intent*; the data plane is the arbiter of *what is actually true*.

What the split buys, stated as properties rather than slogans:

| Property | Mechanism | Fleet-reading |
|---|---|---|
| Authority separate from mechanism | declarations, not instructions | mission/right-of-way vs motor currents |
| Failure containment | a plane boundary is a fault boundary | fleet manager reboot must not stop a robot |
| Independent scaling | different state sizes | 800 robots × session state vs throughput |
| Independent evolution | stable contract, replaceable implementation | Open-RMF's "SDK, no wire protocol" |
| Certification scope | small certified core | ISO 13849 path untouched by updates |

What it costs:

- **A coherence problem.** The control plane's picture can be stale by construction;
  the answer is leases + fencing, not faster polling.
- **A detection problem.** Failures become differential (gray), not binary.
- **A second observability surface.** Two planes → two truths to reconcile.
- **Round-trip latency in the loop.** Every decision that needs the control plane pays
  for the trip; deadlines therefore constrain where the boundary can be.
- **Split-brain authority.** Two control planes (vendor tool + site manager) both believe
  they may command the same actuator.

### 2. The fleet control plane is a mixed-criticality real-time system

MC-TLS (Meseguer-Valenzuela et al., 2026, preprints.org 202611.0959) is the first
published account that treats a fleet manager's *request service* as a real-time
scheduling problem rather than a throughput problem. Its production baseline is worth
quoting in full because it puts numbers on a claim that is usually made qualitatively:

| Request class | Deadline | Note |
|---|---|---|
| Right-of-way grant | 50 ms | strictest; a late grant is a collision risk or a deadlock |
| Collision-avoidance replanning | 200 ms | 4× looser |
| Task assignment | 2 s | 40× looser than the strictest |

At 800 robots the peak arrival rate was **4,200 requests/s**. Under first-come-first-served
the P99.9 was **312 ms** and the deadline-miss rate **2.7%**; fixed-priority scheduling
starved task assignment (**14%** starvation, fairness index 0.72) while still missing
deadlines (**184 ms** P99.9, 0.62% misses). The two-level design (EDF + admission control
on empirical upper-tail execution-time quantiles for the hard level; constant-bandwidth
server with budget reduction under overload for the soft level) produced a **maximum
observed response of 41 ms** against a **47 ms** model-derived reference for a 50 ms
deadline, deadline misses **0.003%** (a ~900× reduction), starvation **0%**, fairness
0.98, utilisation **78%**, timeout-induced protection downtime **−63%**, and fleet
throughput **+7.8%**. Scalability runs covered 800 → 1,400 robots (0–75% above the
production baseline) at fixed server hardware.

Two honest limits, both stated by the authors and both important:

- **No deterministic deadline guarantee was established.** The admission test uses
  empirical quantiles, so the bound is statistical. The state of the art for a fleet
  control plane is measurement-backed assurance, not a schedulability proof.
- Fairness and protection are in tension: the mechanism that removes starvation (a
  reserved budget for soft requests) is the same one that keeps protection responses
  from jumping the queue under overload. That is a policy choice the scheduler encodes,
  and it belongs in the design document, not in the tuning constants.

Supporting layers. ROS 2's real-time story is now a surveyed body of work: Casini et al.
(2026) systematise executor scheduling (single- and multi-threaded), the metrics that
matter for robotics (response time, reaction time, **data age**), DDS communication
modes and delay bounding, micro-ROS for microcontrollers, and GPU management. The
relevant point for plane separation is that ROS 2 offers *no* criticality notion out of
the box: QoS profiles and executors are the only knobs, so criticality classes must be
recovered from the scheduling/timing analysis literature (or from an external
scheduler like MC-TLS). Below the middleware, TSN (IEEE 802.1Qbv's time-aware shaper,
gate-per-queue TDMA with guard bands — San Vicente Gutiérrez et al. 2018) gives
deterministic *data-plane* delivery on Ethernet, which is what lets a safety-rated
message class actually stay quiet when the mission class floods.

The ROS 2/edge-cloud literature is consistent on where the boundary is drawn in
practice: containerisation plus orchestration (KubeEdge, Kubernetes+ROS 2, CSAR's
LXC/LXD three-layer edge stack) separates **lifecycle and placement** from **execution**,
which is the datacenter split applied to compute, not to control. CSAR's own framing is
worth keeping: "traditional infrastructures often treat failure as an exception, whereas
CSAR treats it as a structural reality that must be contained" — its layer 0
(infrastructure core) is deliberately decoupled from experimental workloads so a bad
experiment cannot kill the lab. That is the fault-containment argument of §1, in a
robotics lab.

### 3. The third plane: context

The most transferable contribution in the recent literature is the *context plane*
(arXiv:2609.00659, autonomous drone fleets). The problem it addresses: cooperative
perception policies are fixed at design time or adapt to one signal, while an aerial
fleet's mission, bandwidth, formation and scene coverage all change during flight. The
authors quantify the cost of context-blind sharing on UAV3D using a released DiscoNet
checkpoint (no retraining):

- Mission-aware sharing matches full-sharing accuracy using **5–10% of the bytes**
  (sharing 10× less, ρ=0.1, costs 2.0 AP [0.8, 3.4]).
- The **best conflict-free policy changes with the budget**: at ρ=0.1 spreading across
  all four peers beats the best two-peer policy by +4.0 AP; at ρ=0.25 the advantage grows
  to +4.8 AP. The crossover sits between 5% and 10% of full-sharing bandwidth — a range a
  real wireless link crosses routinely. Picking the wrong policy loses up to **7.7 AP**.
- Two policies with identical full-scene accuracy differ by **5.9 AP** inside the
  mission region: one accuracy number can hide a mission failure.

The proposed interface is a descriptor — bounded, schema'd, low rate:

| Property | Value |
|---|---|
| Per-agent budget | ≤ 1 KB |
| Schema size (4-peer fleet) | 180 B serialized |
| Publication rate | ~10 Hz |
| Fields | 4 groups; scene summary is a *coverage* statement (16×16 BEV at 2 bits/cell: seen well / poorly / unseen / novel), not content |
| Bandwidth | ≈0.01% of the data plane |
| Policy decision cost | 0.10 ms |
| Replaceability | policies are lightweight and replaceable at runtime; existing schemes become fixed policies inside the interface |

The design idea to steal: **the control plane is not allowed to see the data plane.**
It sees a compressed statement about the data plane, published on a slow clock, whose
schema is the actual contract. A "coverage" field says what is known to be unseen —
which is exactly the kind of fact a control plane needs and a raw feature share cannot
cheaply convey. This is the robotics answer to the RD/quotient problem in our own
direction 2 (information-theoretic attention) and the "bounded descriptor" our
FleetTensionView lacks (§7).

### 4. Authority: leases, epochs, fencing

Kleppmann's distributed-locking analysis is the single most useful text here, and its
point is precisely that locks are not enough:

- A lock/lease achieves either **efficiency** (avoid duplicate work; a lost lock costs
  money) or **correctness** (avoid concurrent mutation; a lost lock corrupts state). The
  two cases need different machinery, and mistaking one for the other is the classic
  bug. A fleet control plane is a *correctness* case whenever it can command motion.
- A lease-holder can be paused (GC, VM migration, network stall) past the lease expiry;
  the new holder cannot detect it, and the old holder cannot know it was superseded.
  The only fix is a **fencing token**: a monotonically increasing number from the lease
  grant, carried with every write, and **rejected by the resource** if stale.

Map that to a fleet:

| Distributed-systems object | Fleet object |
|---|---|
| lease holder | active fleet controller / vendor fleet manager |
| lease | "you may command robot R until t" |
| fencing token | control **epoch** (monotone) |
| resource that validates | robot's motion/safety controller |
| stale write | a command from a paused or partitioned controller |

The consequence is an architectural invariant, not a nice-to-have: **if the control
plane can write anything the data plane acts on, the data plane must validate the
epoch.** Otherwise a network partition in the middle of a task re-auction is a two-master
robot. Open-RMF's mechanisms are the practical form of this rule: mutex groups are
region leases (a group is locked "regardless of what the traffic negotiation system
would allow"), the reservation node grants and parks (a lease with a queue), and
commission/decommission redistributes tasks (authority transfer with a defined
handover). Note where the enforcement lives in that stack: the safety monitor on the
robot — the thing wired into the 13849 path — is what actually stops for a person.
Control-plane lease state is a convention; only the bottom of the data plane is a
guarantee.

### 5. Failure modes of a separated plane

**(a) Gray failure / differential observability** (Huang et al., HotOS 2017). In
cloud-scale production the interesting outages are not fail-stop: a component is up,
heartbeating, but degraded, and the *failure detector* cannot see what the application
sees. The paper's diagnosis is that the fix is to bridge "different components'
perceptions of what constitutes failure". For a fleet, the classic pair is: control
plane sees "robot registered, last heartbeat 80 ms ago, queue empty"; the data plane
sees "localisation has not converged in 12 s". A heartbeat is a statement about the
*liveness of the process*, never about the *validity of its state*. Our own
codebase-level answer (§7, `decay_lag_s`) is to have the data plane publish the age of
its own last maintenance action, so the reader can compute pending loss
(1 − 2^(−lag/S)) without trusting a boolean.

**(b) Metastable failure** (Bronson et al., HotOS 2021). Definition: an open system with
uncontrolled load enters a bad state via a trigger, and a *sustaining effect*
(typically work amplification) keeps it there after the trigger is removed. The
vulnerable state can be the normal operating state. The fleet instances are structurally
obvious once you have the vocabulary: a robot loss triggers task re-auction, which
increases control-plane load, which delays right-of-way grants, which makes robots
time out and re-request, which re-triggers re-auction. Recovery requires a strong
corrective push (shed load / restart), exactly as the paper says. The design rule this
implies: **never make a timeout or a coordinate request trigger more work than the
original request**, and prefer admission control (bounded queues, explicit reject) over
unbounded retry. The MC-TLS admission control is that rule in the hard level; CBS
budget reduction is that rule in the soft level.

**(c) Tail at scale** (Dean & Barroso, CACM 2013). Mean latency is the wrong statistic
when a fleet has a per-request deadline: at 4,200 req/s, a 0.1% tail is 4 deadlines per
second. Hedging (duplicate requests) does not port to actuators — you cannot issue two
right-of-way grants — so the tail must be controlled by isolation and admission, not by
duplication. This is the same reason MC-TLS had to *schedulable* rather than retry.

**(d) Split-brain authority.** Two controllers, one robot. Only epochs + a data-plane
enforcement point solve it; RMF's assumption that different platforms have their own
fleet tools makes it the normal case.

**(e) Over-separation.** A slow plane governing a fast deadline. Diagnostics: if the
control plane's decision cadence is slower than the deadline of the thing it decides,
the boundary is in the wrong place. The right move is not to speed up the slow plane but
to move that decision class down into the data plane with a bounded policy (context
plane, §3) — i.e. change *what* is decided centrally, not *how fast* it is decided.

### 6. Safety: which plane owns the certified path

The industrial answer is unambiguous and does not depend on the fleet software:
**safety functions live in a certified path and the fleet manager is not in it.**

- ISO 3691-4 (driverless industrial trucks, 2020; Type C standard, replaced EN 1525)
  requires performance levels per safety function, listed in Annex B and met with
  ISO 13849-1. Person detection in the intended path lands at **PL d** in the usual
  case. A PL d function implies a safety-rated sensor and a safety-rated stop path —
  not "the fleet manager told it to stop".
- The Simplex architecture (Sha 2001) is the runtime-assurance template: a simple,
  verifiable controller (the safety monitor + baseline) stays in the loop; a complex
  performance controller is *advisory* and the monitor switches away when its behaviour
  leaves the safe envelope. Note the structural similarity to a control/data split: the
  complex part may be as sophisticated as you like, because it is not the thing that
  holds the invariant.
- Automotive practice (AUTOSAR Adaptive Platform) splits in a related way: platform-level
  execution/health management owns process lifecycle and degradation, while applications
  come and go; certification scope is the platform service, not the app.
- Below that, TSN's time-aware shaper gives the deterministic delivery that a safety
  message class requires; without it, "the safety messages are in a different plane" is
  a claim about software priority only.

The rule to write down: **the control plane must never be the only path for a safety
function.** If the fleet is unreachable, the robot must still stop for a person. That
is also the strongest argument for *desired-state* control (reconciliation) rather than
command streams: a dead controller leaves the robot in a defined, safe, local state.

### 7. Open-RMF: a negotiated control plane, not a central one

Open-RMF is the reference open implementation, and its design assumptions (ROSCon 2024
"The State of Open-RMF") are the most useful part for a framework designer:

- Robots from multiple vendors will be needed; their APIs and "levels of control" differ
  (AGV vs AMR); environments are dynamic; **"centralized command & control is not
  (always) an option"** — different platforms may have their own fleet tools, installed
  and maintained by different integrators.
- The control plane is therefore **shared state + negotiation**:
  - a **shared space-time traffic schedule** — robots publish intended trajectories;
  - **peer-to-peer negotiation** to resolve conflicts (conflict-based search);
  - **task auction** — platforms bid for a task with their own availability estimate;
  - **mutex groups** — a region/cluster locked so no robot may enter until unlocked;
  - **reservation node** — contested destination reserved, others parked and notified;
  - **commission/decommission** — take a robot out of service and automatically
    redistribute its queued tasks; recommission may immediately receive queued tasks.
- **No stable wire protocol (for now)**: algorithms change, so integrators use the C++/
  Python SDKs and the wire format stays private.

Three structural lessons:

1. **The contract is state, not calls.** The schedule is the interface. A framework that
   publishes "views" of state over a stable schema is doing the same thing.
2. **Authority is regional and time-bounded.** Mutex groups and reservations are leases
   on space-time, and they are the *right* granularity for a fleet — the robot is not
   exclusively owned by anyone; a corridor is.
3. **Bids are data-plane facts.** The auction decides centrally but each bid is a local
   availability estimate. The control plane reasons over data-plane-derived claims; it
   must never fabricate them (§5a). If the fleet manager computes "how available is this
   robot" from queue depth alone, it will systematically over-promise for a robot whose
   localisation has drifted.

### 8. Rules for drawing the boundary

Derived from the above, ordered by how much they cost to get wrong:

- **R1 — Assign by deadline, not by layer.** Build the table of deadlines first (50 ms /
  200 ms / 2 s), then place each decision class. Anything that must meet the strictest
  deadline belongs in the data plane with a bounded policy.
- **R2 — The data plane must survive the control plane.** It runs the last desired state,
  degrades capability, and never waits. Test it by killing the control plane mid-task.
- **R3 — Safety never depends on the control plane.** Certified path (ISO 13849 /
  Simplex monitor) is local, and the control plane's absence is a designed state.
- **R4 — The control plane sees a bounded descriptor, not the data plane.** Schema,
  size ceiling, publication rate. ("Coverage" style statements, which say what is
  unknown, are allowed and useful.)
- **R5 — The data plane publishes liveness about its own maintenance, not just values.**
  Age of the last action beats a boolean flag; the reader derives the risk.
- **R6 — Publish desired state, reconcile idempotently.** Commands are not restart-safe;
  desired state is.
- **R7 — Drain capacity boundaries incrementally.** A full queue must apply backpressure
  or reject; it must never be drained synchronously on the fast path.
- **R8 — Any control write carries an epoch the data plane validates.** No writer, no
  epoch needed — but the moment there is one, the check goes at the bottom.

---

## Cross-Domain Impact — mapping to isonome-framework

### What isonome is today (measured, not asserted)

`IsonomeAgent.tick()` is one thread, one cadence, six phases: drain feedback → apply to
the equilibrium engine → route inter-pillar signals → `pillar.process_queued()` →
execution outcomes → metacognition sync. `MnemePillar._on_equilibrium_sync()` calls
`consolidate()` every tick (the DEP-015 path, now anchored). Measured on a default agent
with a Mneme store (300 ticks; scratch probe, evidence below):

| Mneme entries | tick median | tick p99 | tick max | mneme `process_queued` median |
|---:|---:|---:|---:|---:|
| 0 | 19.5 µs | 28.3 µs | 64 µs | 9.5 µs |
| 100 | 363 µs | 452 µs | 610 µs | 364 µs |
| 1,000 | 3,570 µs | 5,738 µs | 49,604 µs | 3,591 µs |
| 5,000 | 3,617 µs | 3,801 µs | 2,531,803 µs | 3,647 µs |

Phase decomposition at 1,000 entries (median / p99 over 300 ticks):

| Phase | median | p99 |
|---|---:|---:|
| drain_feedback | 0.3 µs | 2.4 µs |
| **equilibrium engine** (apply_feedback_batch / snapshot) | **7.8 µs** | 51.5 µs |
| signal_routing | 0.3 µs | 1.0 µs |
| **pillar process_queued** (Mneme consolidation) | **3,554.7 µs** | 4,975.1 µs |
| exec_outcomes | 0.2 µs | 2.5 µs |
| metacog_sync | 0.2 µs | 1.1 µs |

And the boundary effect — a burst of stores, then the *next* tick (steady state after):

| burst | tick 1 | tick 2 | tick 3 | episodic after |
|---:|---:|---:|---:|---:|
| 500 | 1.98 ms | 1.94 ms | 1.75 ms | 500 |
| 1,000 | 3.73 ms | 3.59 ms | 3.60 ms | 1,000 |
| 2,000 | **308.19 ms** | 3.75 ms | 3.62 ms | 1,000 (cap) |
| 4,000 | **1,515.90 ms** | 3.89 ms | 3.65 ms | 1,000 (cap) |

`EPISODIC_CAPACITY = 1000`, `WORKING_CAPACITY = 7`, `SEMANTIC_CAPACITY = 10000`,
`FORGET_THRESHOLD = 0.05`. Consolidation costs ≈ 3.7 µs/entry; a `consolidate()` call on
5,000 pending entries took 2.44 s and then pruned to the 1,000 cap.

**The finding, stated as a plane problem:** the equilibrium step — the thing the loop
exists for, the analogue of the 50 ms right-of-way grant — is **7.8 µs** and costs O(1).
The archival step is **3,555 µs** at 1,000 entries, costs O(store), and its capacity
boundary produces a **1.5 s** tick. At 1,000 entries the control-relevant work is
**0.2%** of the tick; at the episodic cap the tail is **190,000×** the control step. There
is no criticality class, no cadence class, and no budget: this is exactly the MC-TLS
regime before its 50 ms / 200 ms / 2 s split, except the spread is already 3 orders of
magnitude.

The fleet aggregate has the same shape in miniature: `FleetTensionView.from_agents`
costs **20.1 / 23.4 / 30.6 µs** for 1 / 2 / 3 agents (≈10 µs per agent), a
`TensionSnapshot` serialises to **1,596 B** (8 axes × 197 B), and `view.summary()` is
**6,137 B** for a 3-agent fleet. At 10 Hz a 1,000-agent fleet would publish ~16 MB/s of
snapshots — the context-plane paper budgeted **1 KB at 10 Hz per agent**, with a 180 B
descriptor. So a fleet surface that consumes snapshots is, by construction, on the
wrong side of the descriptor ceiling.

### What maps to what

| Plane concept | isonome object today | Status |
|---|---|---|
| Data plane | `TensionSnapshot` stream, pillar queues, `process_queued` per tick | exists, unpaced, no criticality class |
| Control plane | `EquilibriumEngine` setpoints / damping / learning rates; slow-mode weights; delegation thresholds | exists; writes only from inside the tick |
| Context plane | `FleetTensionView` over full snapshots; dashboard `extract_fleet_state` | exists as a *reader*, not as a bounded published contract |
| Desired state | nothing (iter-041 binds pillars at construction; no declaration of intent) | absent |
| Lease / epoch | `bind_engine` collision check at attach; `unbind_engine` opt-out | attach-time only — no execution-time authority |
| Fault containment | pillar queues are per-pillar; the tick is one thread | partial |
| Liveness publication | `decay_lag_s`, `decay_stale`, `decay_lag_ratio` (dashboard, role B) | exists in the reader — should be in the framework |

### The three gaps this research names

1. **No criticality or cadence classes.** The 7.8 µs equilibrium step and the 3.5 ms
   archival pass are the same phase of the same loop. Rule R1/R7.
2. **No bounded descriptor.** The fleet view (and the dashboard) reads full snapshots;
   there is no `AgentDescriptor` with a size ceiling and a publication rate. Rule R4 —
   and this is the cheapest thing to fix because it is a read-only addition.
3. **No execution-time authority.** `coupling_w = 0.0`, so nothing writes today; but the
   moment DEP-011 phase 2+ adds a coupled drive, the pillar must validate an epoch — and
   the unbound-but-cached-view discovery proves the failure mode is already reachable
   for *reads*. Rule R8.

### Design sketch (phase 1 — read-only, small)

```python
# isonome/equilibrium/descriptor.py (sketch)
@dataclass(frozen=True)
class AgentDescriptor:
    """Bounded publication contract for the fleet control plane.

    Ceiling: 512 B serialized, published at <= 10 Hz. Nothing else crosses.
    """
    agent_id: str
    tick: int
    positions: Mapping[TensionID, float]        # 8 axes
    deviations: Mapping[TensionID, float]       # position - default_position
    slow_weights: Mapping[TensionID, float] | None   # DEP-013 derivation, if present
    anchor_age_s: float                         # liveness of per-tick maintenance
    flags: frozenset[str]                       # e.g. stale, unbound, over_budget

    def to_bytes(self) -> bytes: ...            # <= 512, asserted in tests
```

- `FleetTensionView.from_descriptors(...)` — same aggregates (Ω, signed deviation,
  offsets, reciprocal) computed from descriptors instead of snapshots; a test pins it to
  the snapshot path on the same agents (the dashboard already pins agreement the other
  way round, so this closes the loop).
- A **maintenance budget** on the tick: `consolidate(max_entries=k)` / `tick_budget_us`.
  Not a thread, not a scheduler — a bound. Because decay is anchored (iteration-040),
  budgeting changes *when* promotion happens, not the decay law, so the retention
  metrics should be invariant within an equivalence bound while p99 drops by orders of
  magnitude. That is a cheap, falsifiable experiment.
- **Epoch**: `PillarLease(epoch: int, expires_at: float)` on the pillar; any future
  `apply_coupling` / `write_setpoint` must present `epoch >= self._epoch`, and
  `unbind_engine()` bumps the epoch so a cached view is *provably* stale rather than
  merely stale.

### Falsifiable phase-1 experiment

Set up: one agent, Mneme store of 1,000 entries (working cap 7, episodic cap 1,000),
300 ticks at a fixed simulated clock; two arms, same entry stream:

- **arm A (today):** `consolidate()` unbounded every tick.
- **arm B (budgeted):** at most `k` entries consolidated per tick (k ∈ {1, 5, 20}),
  remainder deferred; `consolidate(now=…)` drives the clock.

Metrics: tick p99 and max; retention equivalence (strength distribution, tier counts,
promotion latency quantiles); ordering agreement of `_relevance_score` between arms.

**Exit question:** does bounding consolidation to ≤ 5% of the current per-tick cost
reduce tick p99 at 1,000 entries by more than 10× while leaving the strength
distribution within a pre-registered equivalence bound (rel. 1e-3) — and does it only
delay promotion rather than change which entries survive? Prediction from the anchored
decay: p99 falls by ~20× at this store size and retention is unchanged except for a
bounded promotion lag. If p99 does not fall, the cost is not where this measurement
says it is, and that is the finding.

**Do NOT do in phase 1:** do not add threads/processes for planes; do not split by
pillar (pillars are cognitive modules, not planes — the split is by deadline and
authority); do not give the fleet view any write path (DEP-011 phase 2+ is not
evidence-supported — iteration-038's exit question was answered NO); do not replace
`strength` with a probability (DEP-014).

### Proposed integration roadmap

| Phase | Deliverable | Evidence it lands on |
|---|---|---|
| P0 | tick phase decomposition + burst probe (this doc, §7) | measured here |
| P1 | `AgentDescriptor` ≤ 512 B + `from_descriptors`, equivalence-pinned to snapshots | R4; context-plane paper's budget |
| P2 | `consolidate(max_entries=…)` / per-tick maintenance budget | R1/R7; MC-TLS admission control |
| P3 | `PillarLease` epoch + rejection at execution time | R8; Kleppmann fencing |
| P4 | only if a writer exists: coupled-drive gated on epoch and deadline class | DEP-011 phase 2 gate |

---

## Open Questions

1. **What is the actual deadline table for an isonome tick?** There is no consumer with
   a stated deadline today, so "criticality class" cannot be assigned from requirements —
   only from measured cost. Who is the 50 ms class in a cognitive agent: tension
   admission, delegation gating, or nothing?
2. **Does budgeting consolidation change any *decision*?** Retention metrics may be
   invariant while delegation gating or recall ranking changes at the boundary. The
   probe should compare decision traces, not only store statistics.
3. **Is a 512 B descriptor enough for the fleet gate?** The context-plane paper measured
   180 B for 4 peers in a perception task; a tension descriptor has 8 axes and a
   history requirement (reversal rates for slow-mode weights, DEP-013). If reversal
   rates cannot be derived from descriptors, the weight derivation must move to the
   data plane and be published, not computed centrally.
4. **What is the fleet analogue of a mutex group?** Region leases are natural for
   space; for tension axes the analogue might be *budget leases* (a pillar may exceed
   its envelope for t seconds). Untested.
5. **Where does the safety monitor sit for a tension controller?** Simplex presumes a
   simple baseline model; the tension controller's equivalent is a clip/envelope. Does
   the envelope check belong below the equilibrium engine (always win) rather than as a
   feedback term?
6. **Can gray failure be detected from anchors alone?** `decay_lag_s` detects a stalled
   *maintenance* loop; a stalled *controller* (engine running, decisions not applied)
   has no anchor. What is the cheapest publication that distinguishes the two?

---

## Literature (annotated; what it gives / what it does not)

**Origins of the split**

- **McKeown et al. (2008), "OpenFlow: Enabling Innovation in Campus Networks"** — the
  original control/data separation interface. Gives the vocabulary; does not discuss
  latency deadlines, which is exactly the gap robotics has to fill.
- **Kreutz et al. (2015), "Software-Defined Networking: A Comprehensive Survey"** —
  three claimed properties: decoupling, programmability, independent evolution. Useful
  as the canonical statement of *what the split is for*.
- **Jain et al. (2013), "B4: Experience with a Globally-Deployed Software Defined WAN"** —
  existence proof at WAN scale; cited by robotics work that wants a fleet-manager role
  model.
- **3GPP (2017), "Control and User Plane Separation of EPC nodes (CUPS)"** — Release 14,
  Sx/PFCP; the scaling/placement argument in its purest form (~subscriber state vs
  packet throughput).
- **Broadband Forum TR-458** — CUPS reference architecture for wireline/BNG; shows the
  pattern is not cellular-specific.
- **Verma et al. (2015), "Borg, Omega, and Kubernetes"** — desired state + level-triggered
  reconciliation; the half of the idea robotics under-uses (restart safety).

**Fleet control planes**

- **Meseguer-Valenzuela et al. (2026), "Real-Time Scheduling of Mixed-Criticality Requests
  and End-to-End Latency Assurance in a Robot Fleet Management System"** — the most
  directly useful paper in this set: 800-robot production numbers, 50 ms/200 ms/2 s
  classes, FCFS P99.9 312 ms, two-level EDF+CBS 41 ms max, 0.003% misses, 0% starvation,
  78% utilisation. Honest limit: statistical admission, no deterministic guarantee.
- **"Fleets Need a Context Plane" (arXiv:2609.00659)** — the bounded descriptor: ≤1 KB at
  10 Hz, 180 B serialized, 0.01% of data-plane bandwidth, 0.10 ms decisions; budget-
  dependent policy ranking (crossover at 5–10%); mission-region accuracy hides cost.
  Does not test a tension/state-vector descriptor — that is ours to try.
- **Open-RMF, "The State of Open-RMF" (ROSCon 2024)** — negotiated control plane: shared
  space-time schedule, peer negotiation, task auction, mutex groups, reservation node,
  commission/decommission, "centralized command & control is not (always) an option",
  no stable wire protocol. Gives mechanisms; no deadline accounting.
- **open-rmf/free_fleet + fleet_adapter_template** — the adapter seam: fleet-specific
  APIs behind a stable task interface. The "SDK not protocol" choice in code.
- **CSAR: Containerized System Architecture for Robotics (arXiv:2606.30293)** — three-layer
  edge stack (infrastructure core / platform orchestration / compute); failure as a
  structural reality to be contained. Compute-plane separation, not control-plane.
- **Zhang et al. (2022), "Distributed Robotic Systems in the Edge-Cloud Continuum with
  ROS 2"** — survey of containerisation + Kubernetes-style orchestration; technology
  readiness; open questions on statefulness at the fog layer.
- **Meseguer Valenzuela & Blanes Noguera (2025), "Task Allocation in Mobile Robot Fleets:
  A Review"** — 52 of 1,440 screened works; TA/PP/MP split; the fleet-management
  literature is overwhelmingly TA-centric — which is the gap this document is about.
- **Task allocation survey / FORMAT-style fleet frameworks** — allocation cost metrics
  (energy, distance, robot count); none report control-plane latency, confirming the
  missing axis.

**Real-time and determinism**

- **Casini, Chen, Li, Reghenzani, Teper (2026), "A Survey of Real-Time Support, Analysis,
  and Advancements in ROS 2"** — executors, response/reaction time and **data age**,
  DDS delay bounding, micro-ROS, GPU. The metric vocabulary for criticality classes.
- **San Vicente Gutiérrez et al. (2018), "Time-Sensitive Networking for Robotics"** —
  802.1Qbv time-aware shaper, gate-per-queue TDMA with guard bands; deterministic
  Ethernet for the data plane.
- **5G/edge teleoperation (Glasgow, 5G low-latency teleoperation; URLLC surveys)** — what
  the network can promise a remote control loop; used here only for the deadline framing.

**Failure and authority**

- **Huang et al. (2017), "Gray Failure: The Achilles' Heel of Cloud-Scale Systems"** —
  differential observability; heartbeats are not state validity.
- **Bronson, Aghayev, Charapko, Zhu (2021), "Metastable Failures in Distributed Systems"** —
  vulnerable state, trigger, sustaining effect; recovery needs a strong push.
- **Dean & Barroso (2013), "The Tail at Scale"** — why the mean is the wrong statistic at
  4,200 req/s; hedging does not port to actuators.
- **Kleppmann (2016), "How to do distributed locking"** — efficiency vs correctness locks;
  lease-holder pause; **fencing tokens enforced by the resource**. The rule our framework
  does not yet implement.

**Safety**

- **Sha (2001), "Using Simplicity to Control Complexity" (Simplex architecture)** —
  simple verified controller + switch in the data path; complex controller advisory.
- **ISO 3691-4:2020** (driverless industrial trucks; Annex B lists required performance
  levels, met with ISO 13849-1; person detection typically PL d) — the certified path is
  local and cannot be commanded by a fleet manager.
- **TÜV Rheinland, "ISO 3691-4:2020 — A Standard for Automated Guided Vehicles"** —
  practical reading of the Annex B PL assignment; confirms the EN 1525 → ISO 3691-4 shift.
- **AUTOSAR Adaptive Platform — Explanation of Adaptive Platform Design (R25-11)** —
  platform-level lifecycle/health management separating certified services from
  applications.

---

## Quality Rating

**Quality: 4/5.** Reasons:

- *Strengths*: the claim "a fleet control plane is a mixed-criticality real-time system"
  is backed by production numbers from an 800-robot deployment, not by analogy; the
  context-plane descriptor is quantified (bytes, Hz, bandwidth fraction, decision cost)
  in a way that makes it directly implementable; the authority rule (fencing at the
  resource) is a precise, testable invariant, and our own codebase's cached-view bug is
  a clean instance of violating it. §7 is measured on the framework itself — phase
  decomposition, store-size scaling, capacity-boundary tail — rather than asserted.
- *Weaknesses*: no single paper studies control/data separation for *cognitive* state the
  way this document needs; the isonome mapping is constructed from three sources
  (MC-TLS for criticality, the context-plane paper for the descriptor, Kleppmann for
  authority) rather than from one theory. The 1,516 ms burst number is a single-thread
  measurement on a scratch probe, not a test in the suite (the mechanism is real —
  `EPISODIC_CAPACITY` forced a sync drain — but the magnitude depends on entry content
  length). Deadline classes for an isonome tick do not exist yet, so R1 is a rule without
  a table.
- *Publishability: ★★☆* (workshop) — "the missing plane is the context plane" is a
  defensible position statement, but the field has the descriptor paper and the
  mixed-criticality paper already; the contribution here is the synthesis plus the
  framework-side measurement.

---

## References

1. McKeown, Anderson, Balakrishnan, Parulkar, Peterson, Rexford, Shenker, Turner (2008).
   *OpenFlow: Enabling Innovation in Campus Networks.* ACM SIGCOMM CCR 38(2).
   https://doi.org/10.1145/1355734.1355746
2. Kreutz, Ramos, Veríssimo, Rothenberg, Azodolmolky, Uhlig (2015). *Software-Defined
   Networking: A Comprehensive Survey.* Proceedings of the IEEE / arXiv:1406.0440.
   https://arxiv.org/html/1406.0440v1
3. Jain et al. (2013). *B4: Experience with a Globally-Deployed Software Defined WAN.*
   ACM SIGCOMM. https://dl.acm.org/doi/10.1145/2486001.2486019
4. 3GPP (2017). *Control and User Plane Separation of EPC nodes (CUPS)* — Release 14, Sx/PFCP.
   https://www.3gpp.org/news-events/3gpp-news/cups
5. Broadband Forum. *TR-458: Wireless and Wireline Convergence with Control and User Plane
   Separation — Reference Architecture.* https://www.broadband-forum.org/pdfs/tr-458-1-0-1.pdf
6. Verma, Pedrosa, Korupolu, Oppenheimer, Tune, Wilkes (2015). *Borg, Omega, and
   Kubernetes: Lessons learned from three container-management systems over a decade.*
   ACM Queue / CACM. https://dl.acm.org/doi/10.1145/2898442.2898444
7. Meseguer-Valenzuela et al. (2026). *Real-Time Scheduling of Mixed-Criticality Requests
   and End-to-End Latency Assurance in a Robot Fleet Management System.* Preprints.org
   202611.0959. https://www.preprints.org/manuscript/202611.0959
8. *Fleets Need a Context Plane: Rethinking Cooperative Perception for Autonomous Drones.*
   arXiv:2609.00659. https://arxiv.org/html/2609.00659
9. Open Robotics (2024). *The State of Open-RMF.* ROSCon 2024.
   https://roscon.ros.org/2024/talks/The_State_of_Open-RMF.pdf
10. open-rmf. *free_fleet* — fleet management adapter library.
    https://github.com/open-rmf/free_fleet
11. open-rmf. *fleet_adapter_template.* https://github.com/open-rmf/fleet_adapter_template
12. *CSAR: Containerized System Architecture for Robotics.* arXiv:2606.30293.
    https://arxiv.org/html/2606.30293
13. Zhang, Keramat, Yu, Montero Hernández, Peña Queralta, Westerlund (2022). *Distributed
    Robotic Systems in the Edge-Cloud Continuum with ROS 2: a Review on Novel
    Architectures and Technology Readiness.* arXiv:2211.00985.
    https://arxiv.org/html/2211.00985v1
14. Meseguer Valenzuela, Blanes Noguera (2025). *Task Allocation in Mobile Robot Fleets:
    A Review.* arXiv:2501.08726. https://arxiv.org/pdf/2501.08726
15. Casini, Chen, Li, Reghenzani, Teper (2026). *A Survey of Real-Time Support, Analysis,
    and Advancements in ROS 2.* LITES / arXiv:2601.10722.
    https://arxiv.org/html/2601.10722v1
16. San Vicente Gutiérrez, Usategui San Juan, Zamalloa Ugarte, Mayoral Vilches (2018).
    *Time-Sensitive Networking for Robotics.* arXiv:1804.07643.
    https://arxiv.org/html/1804.07643
17. Huang, Guo, Zhou, Lorch, Dang, Chintalapati, Yao (2017). *Gray Failure: The Achilles'
    Heel of Cloud-Scale Systems.* HotOS 2017.
    https://www.microsoft.com/en-us/research/publication/gray-failure-achilles-heel-cloud-scale-systems/
18. Bronson, Aghayev, Charapko, Zhu (2021). *Metastable Failures in Distributed Systems.*
    HotOS 2021. https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf
19. Dean, Barroso (2013). *The Tail at Scale.* Communications of the ACM 56(2).
    https://dl.acm.org/doi/10.1145/2408776.2408794
20. Kleppmann (2016). *How to do distributed locking.*
    https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html
21. Sha (2001). *Using Simplicity to Control Complexity.* IEEE Software 18(4).
    https://ieeexplore.ieee.org/document/936213/
22. ISO (2020). *ISO 3691-4:2020 — Industrial trucks — Safety requirements and
    verification — Part 4: Driverless industrial trucks and their systems.*
23. TÜV Rheinland. *ISO 3691-4:2020 — A Standard for Automated Guided Vehicles.*
    https://origin.tuv.com/content-media-files/master-content/services/industrial-services/pdf/tuv-rheinland-automatic-guided-vehicles-whitepaper-en_neu.pdf
24. AUTOSAR (2025). *Explanation of Adaptive Platform Design, R25-11.*
    https://www.autosar.org/fileadmin/standards/R25-11/AP/AUTOSAR_AP_EXP_PlatformDesign.pdf
25. ROS 2 Documentation — Executors, QoS, and real-time design.
    https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Executors.html
26. KubeEdge (2021). *Intro to KubeEdge: Kubernetes Native Edge Computing Framework.*
    KubeCon NA 2021.
    https://static.sched.com/hosted_files/kccncna2021/a6/KubeCon_NA_2021-KubeEdge-Intro.pdf
27. *A Survey on Cloud Robotics Architecture and Model-Driven Reference Architecture for
    Decentralized Multicloud Heterogeneous Systems.* IEEE Access (2021).
    https://ieeexplore.ieee.org/document/9371712
28. *Resource Allocation and Service Provisioning in Multi-Agent Cloud Robotics: A
    Comprehensive Survey.* arXiv:2104.14270. https://arxiv.org/html/2104.14270
29. IETF. *Architecture for Control and User Plane Separation on BNG.*
    draft-wadhwa-rtgwg-bng-cups-01. https://datatracker.ietf.org/doc/html/draft-wadhwa-rtgwg-bng-cups-01.txt
30. EU-Project/5G teleoperation: *5G-based Low-Latency Teleoperation* (University of
    Glasgow). https://eprints.gla.ac.uk/303401/2/303401.pdf

**Framework-side evidence (this repo, measured in this session):**
isonome-framework `isonome/agent.py` (`tick()`), `isonome/mneme/pillar.py`
(`_on_equilibrium_sync` → `consolidate`), `isonome/mneme/hierarchical.py`
(`EPISODIC_CAPACITY`, `WORKING_CAPACITY`), `isonome/equilibrium/fleet.py`
(`from_agents`), `isonome/base.py` (`bind_engine`, `unbind_engine`).
