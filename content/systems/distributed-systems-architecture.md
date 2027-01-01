# Distributed Systems Architecture for Agent Fleets: Four Contracts an Isonome Fleet Cannot State

**Status**: researched 2027-01-01 (cron role C, topic 4.1)
**Category**: systems / tooling / infrastructure
**Quality**: 4/5
**Publishability**: ★☆☆ (engineering note) — the generalisable claim (§3.4, "a
shared-nothing fleet's cut problem is a labelling problem, not a snapshot
problem") is workshop-grade; the rest is a measurement of one framework.
**Contribution**: ◆◆◇ (three read-only contracts specified exactly; one
naming/tick defect; one measurement hazard for DEP-022)
**Framework blockers registered**: DEP-025 (event identity / tick conflation),
DEP-026 (fleet cut carries no logical time), DEP-027 (`store()` has no
idempotency key)
**Probe**: `examples/distributed_semantics_probe.py` (4 cells, 1.8 s);
`tests/test_distributed_semantics_probe.py` (17 tests)

---

## 1. Summary

An isonome fleet is a distributed system in the only sense that matters for this
literature: **N independent state machines, each with its own clock, read by an
observer that must assemble one answer out of N answers taken at different
times**. What the distributed-systems field calls the *contracts* of such a
system — a cut, an ordered log, delivery semantics, idempotent writes — are
either absent, unstated, or present only as an unpopulated surface. Measured on
the framework's own API (`examples/distributed_semantics_probe.py`):

| Contract | Surface that exists | What the probe measured | State |
|---|---|---|---|
| **Cut** (Chandy & Lamport 1985) | `FleetTensionView.from_agents()` over `TensionSnapshot`s | `TensionSnapshot` fields = `agent_id, axes, timestamp, trigger` — **no tick**; `view.summary()` has **no tick key**; a view over agents at ticks 12 / 10 / 4 reports **no skew**; member timestamps differ by **3.5×10⁻⁵ s** while the tick skew is **8** → timestamps are read-time, not event-time | absent |
| **Log** (Kreps et al. 2011) | `TensionEventLog` (bounded FIFO, default 1000) + `TensionEvent` | 8 fields, **no event id, no agent id**; `IsonomeAgent` **never enables a log** (`engine.event_log is None`); `EquilibriumEngine._tick` is **0 with no log** and **80 after 80 events while `agent.tick_count` is 10** → the event's `tick` is an event ordinal, not the agent tick; all three agents share tick values 1…80 (`tick` is not global); FIFO evicts oldest (5 kept of 8) | partial, mislabelled |
| **Delivery** (Kafka KRaft-era semantics; Helland 2012) | `MessageBus` (per-channel `asyncio.Queue`, default 100) | 8 published → **5 delivered, 3 dropped**, `publish()` returns `None`; publish before `start()` is a silent no-op; subscriber callbacks run as independent tasks → completion order **reversed** `[4,3,2,1,0]`; a raising handler surfaces only as a loop-level "Task exception was never retrieved" (1 report), never to the publisher; **0 production callers** | at-most-once, latent |
| **Idempotency** (Helland 2012; Kafka KIP-98) | `HierarchicalMneme.store()` | two identical stores → **2 entries** (batch duplicates → 2); `content_hash()` equal but **0 call sites in the package** | absent |

Three of the four are *model-class* facts, not defects: nothing is agreed, nothing
is sent, nothing is retried, so the cost of not having them is currently zero.
One is a defect in a claimed audit surface — **`TensionEvent.tick` is not the
agent tick and does not exist unless the log is enabled**, so an audit trail
cannot be aligned to the ticks a descriptor advertises (DEP-025). One is a
hazard for a measurement already on the backlog — **`store()` never deduplicates**,
so DEP-022's `competition_report` will count retried encodings as rivals and
inflate `cue_size` / HHI unless the caller dedupes first (DEP-027). And one is a
cheap read-surface addition that the fleet's *next* step will otherwise inherit
silently — **a fleet aggregate cannot say which ticks its members were at**
(DEP-026).

The single design sentence the literature licenses: *before a fleet may act on a
shared authority (a pooled budget, a fleet gate, a coupled drive), the aggregate
it acts on must carry the logical time of the cut it was built from.* The
framework has the aggregate and the descriptor; it does not have the cut.

---

## 2. What the system is, and is not — measured topology

### 2.1 The surfaces (all read-only in the current tree)

```
                         ┌──────────── one process ────────────┐
   agent 0               │  agent 1               agent 2      │
   ├─ EquilibriumEngine  │  ├─ EquilibriumEngine  …            │
   │   ├─ 8 TensionAxis  │  │   ├─ TensionAxis                 │
   │   ├─ TensionEventLog │  │   └─ _tick  (event ordinal)      │
   │   └─ _tick          │  └─ Mneme store                     │
   ├─ tick_count         │
   ├─ pillars (cog/praxis/mneme)                                │
   └─ snapshot() ──► TensionSnapshot {timestamp, axes, agent_id, trigger}
                                │
              FleetTensionView.from_agents()  ── read at wall time ──► aggregate
                                │
                     AgentDescriptor.from_agent() → IDSC v1 bytes (tick, positions, anchor_age_s, …)
```

Nothing crosses the boundary except:
1. `FleetTensionView.from_agents(agents)` — reads `agent.engine.snapshot()` off
   each agent **at call time** (`fleet.py:145`).
2. `AgentDescriptor.from_agent(agent)` — a 343 B binary read (433 B with 8 slow
   weights + 2 flags), the only format that carries `tick` and `anchor_age_s`
   (DEP-017 phase 1).
3. `MessageBus` — a typed async channel with **no production caller** (measured
   `production_callers: 0`; the only references are `tests/test_core.py`).

There is no shared authority and no write path from one agent to another: the
fleet's `coupling_w` is `0.0` by default and by evidence (iteration-038 answered
the prediction question **NO**: the fleet's worst-agent pick equals argmin
`EquilibriumHealthScore` on 100 % of 1,394 scored windows and both are
anti-predictive at 0.202/0.213 against 0.333 chance). The cross-pillar path is a
synchronous `apply_feedback` / `apply_feedback_batch` call inside one engine, not
a message.

So the honest classification: **a shared-nothing federation with a read-time
observer** — not a replicated store, not a consensus group, not an actor system.
The relevant literature is therefore not Paxos/Raft (there is nothing to agree
on) but the *read-side* theory: logical time, consistent cuts, log identity,
delivery semantics of the one channel that exists, and idempotence of writes.

### 2.2 Why this matters even while nothing is written

The observer is not free. Every fleet-level verdict the framework makes is
computed from a set of per-agent reads taken at different logical times:

- `FleetTensionView.weighted_deviation()` — weighted over slow-mode axes
  (DEP-013), the number a fleet gate would read.
- `summary()["stress"]` — mean and worst, with `mean_hides_worst` /
  `hidden_gap` flags.
- `per_axis()[...]["mean_hides_worst"]`, `saturation_exceeded` — per-axis flags.
- `aged(max_age_s)` — the gossip rule ("stale peers are dropped rather than
  averaged in").

A verdict computed from a non-simultaneous cut is not necessarily wrong; it is
**uninterpretable**, because the payload does not say whether the members were
sampled at the same logical time. That is the same distinction a database makes
between a snapshot read and a dirty read: the data may be identical, the
guarantee is not.

---

## 3. Contract 1 — Time and the cut

### 3.1 What the literature requires

- **Happens-before** (Lamport 1978): `a → b` iff a and b are in the same process
  and a precedes b, or a sends a message b receives, or transitive closure.
  Only this partial order is knowable; wall-clock order is not.
- **Consistent cut** (Chandy & Lamport 1985): a cut `C` is consistent iff for
  every event `e ∈ C` and every `f → e`, `f ∈ C`. Their algorithm records process
  states plus channel states using markers, and its purpose is *stable property
  detection*: a property that, once true, stays true, can be evaluated on any
  consistent cut.
- **Logical-physical clocks** (Kulkarni et al. 2014): HLC keeps a 64-bit
  timestamp close to physical time while preserving causality, and the paper's
  use case is exactly "identify consistent snapshots in distributed systems".
- **What a read must report**: a version/timestamp token. Spanner's read
  timestamps are bounded by TrueTime uncertainty and commit-wait (Corbett et al.
  2012); ZooKeeper's `zxid` is the comparable token (Hunt et al. 2010; Burrows
  2006 for Chubby's sequencers).

### 3.2 What the framework does

Measured (cell A, 3 agents ticked 12 / 10 / 4 times):

```
snapshot_fields                  ['agent_id', 'axes', 'timestamp', 'trigger']
snapshot_has_tick                False
view_summary_tick_keys           []
view_tick_attrs                  []
member_tick_counts               [12, 10, 4]      tick_skew 8
member_timestamp_skew_s          3.5e-05
descriptor_ticks                 [12, 10, 4]      descriptor_carries_tick True
```

Three facts follow.

**(a) The cut has no logical time.** `TensionSnapshot` has `timestamp` (a
`datetime`), `agent_id`, `axes`, `trigger`. There is no tick. `FleetTensionView`
holds `snapshots: tuple[FleetMember, ...]` and nothing derived from members'
ticks — no `min_tick`, `max_tick`, `skew`, or `mixed` flag exists in `summary()`
or on the view object. The one object that does carry a tick
(`AgentDescriptor.tick`, verified to equal `agent.tick_count` on all three
members) is the object the aggregate does **not** use.

**(b) The timestamp is a property of the reader, not of the producer.**
`EquilibriumEngine.snapshot()` constructs a fresh `TensionSnapshot` whose
`timestamp` defaults to `now()` *at read time*. So `from_agents()` produces
three timestamps that differ only by the microseconds of the loop
(3.5×10⁻⁵ s across three members — always sub-millisecond in repeated runs,
2.6–3.5×10⁻⁵ s) while the members' ticks differ by 8. The timestamp therefore
carries **zero** information about the state's logical age. This is not a bug —
it is what a point-sample means — but it makes the two things a consumer would
want to compute from it impossible:

- *"was this member stale when the view was built?"* — the age of a snapshot is
  ~0 by construction; the gossip rule in `aged(max_age_s)` ("stale peers are
  dropped rather than averaged in", `fleet.py:233`) can only fire on a view
  whose snapshots were *published* earlier. `from_agents()` re-stamps everything,
  so the rule is unreachable on a live view. The only age-carrying surface is
  `AgentDescriptor.anchor_age_s`.
- *"were the members at the same tick?"* — not recoverable at all.

**(c) Timestamps split on epoch.** `aged()` has to detect naive vs aware datetimes
(`naive = any(s.timestamp.tzinfo is None …)`) and normalise; the dashboard
independently classifies an epoch by magnitude (`all stamps >= 1e9` = wall,
`all < 1e8` = injected, else `mixed`) — recorded as a discovery in the previous
role-B run. That is the same problem as DEP-024 (`store()` has no clock) seen
from the read side: a timestamp without an epoch tag is not a time.

### 3.3 What a "cut" would have to be, given that there are no channels

A naive reading says "use Chandy-Lamport". But the framework has no in-flight
messages between agents: no agent sends anything to another. In Chandy-Lamport's
terms there are **no channels**, so *every* cut over the agents' local histories
is consistent — the algorithm's condition is vacuously satisfied. The missing
object is therefore not a snapshot algorithm but a **labelling rule**:

> **Proposition (§3.4).** In a shared-nothing fleet with no inter-agent channels,
> the consistency of any cut is automatic; the only thing that can be lost is
> the *simultaneity* of the cut, and that is lost silently, because the observer
> assembles the cut at read time and no member is asked for its logical time.

Consequences, in order of how cheaply they can be recovered:

1. **Member tick must be on the member's own snapshot.** The engine cannot supply
   the agent tick (its `_tick` is an event ordinal, §4.2); the agent can. Either
   `TensionSnapshot` grows `tick: int | None`, populated by
   `engine.snapshot(..., tick=self.tick_count)` at the caller, or `from_agents`
   attaches the descriptor's tick. The snapshot is frozen (`model_config =
   ConfigDict(frozen=True)`), so this is an additive field with a `None` default
   — legacy payloads keep working.
2. **The view must report the cut descriptor.** Cheapest honest shape:
   `{"min_tick": …, "max_tick": …, "skew": …, "mixed": bool, "members": n}`.
   A consumer that wants a simultaneous read can then require `skew == 0` (or
   `mixed is False`) and refuse to act on a mixed cut, exactly the way the
   dashboard withholds `damping_rho` with a machine-readable reason
   (`no_interventions`, `narrow_count_spread`) instead of printing a number.
3. **Do not "fix" this by timestamping more carefully.** Wall-clock skew between
   reads is not the problem (measured 3.5×10⁻⁵ s); the missing quantity is
   logical, and no amount of wall precision substitutes for it (§3.1).

### 3.5 What this rules out, and what it does not

- It does **not** justify consensus, locks or a coordinator. Nothing is written;
  nothing is agreed; adding agreement machinery would be a solution to a problem
  the evidence says does not exist yet (DEP-011 phase 2+ was already ruled
  unsupported by iteration-038's exit question).
- It **does** mean any future writer — a shared attention-budget pool, a fleet
  gate, a coupled drive, `PillarLease` epochs (DEP-017 P3) — inherits a
  read surface that cannot tell it which state the pool was computed from. The
  cheapest time to add the tick to the snapshot is before the first writer
  exists, because a snapshot schema change after a writer exists is a protocol
  change (§7).

---

## 4. Contract 2 — The log: identity, order, retention

### 4.1 What the literature requires of a log

A log (Kreps et al. 2011) is an append-only, totally ordered sequence with
**durable offsets**: every record has a position, consumers have a position,
and replay is reading from an offset. Event sourcing adds the same discipline to
state: state is a fold over an ordered event stream, and the identity of an
event is what makes a redelivery idempotent (§6). Kafka's idempotent producer
(KIP-98) makes this literal: a producer id plus a per-partition **sequence
number** is what lets the broker drop a retried batch.

Three properties are therefore the minimum: **identity** (a record can be named
and compared for equality), **order** (a total order within the scope a consumer
reads), **retention/offset** (what survives, and where a reader resumed from).
Attribution (which producer) is a fourth, because a merged audit trail without
it cannot be joined to anything.

### 4.2 What the framework has

Measured (cell B; 3 agents, 10 agent ticks each, one feedback per axis per tick
= 80 feedback applications per agent, event logs attached read-only):

```
event_fields                     ['axis_id', 'confidence', 'delta', 'event_type',
                                  'position_after', 'position_before',
                                  'source_pillar', 'tick']
has_event_id                     False
has_agent_id                     False
agent_has_event_log_by_default   True  (i.e. agent.engine.event_log is None)
events_per_agent                 {'e0': 80, 'e1': 80, 'e2': 80}
agent_ticks / event ticks        [10, 10, 10] / [80, 80, 80]
ticks_present_in_every_agent     80
max_events_per_tick              1
bounded_log_keeps / total        5 / 8     (FIFO evicts oldest)
```

Read against the four requirements:

- **Identity — absent.** No `event_id`, no offset field, no sequence number
  visible to a consumer. Two events with identical fields at the same tick are
  indistinguishable; a redelivered or re-recorded event cannot be detected.
- **Attribution — absent.** `TensionEvent` has `source_pillar` but no `agent_id`.
  An event log is per engine, so "which agent" is only implicit in *which file
  you read it from* — and the moment two logs are merged to build an audit
  trail, that information is gone. (`TensionEvent.to_dict()` has the same gap.)
- **Order — per engine only, and mislabelled as a tick.** `EquilibriumEngine._tick`
  increments **once per recorded event**, gated on the log being present
  (`self._tick += 1` appears only inside `if self._event_log is not None`
  branches at `equilibrium/__init__.py:1382, 1442, 1464, 1533, 1584, 1673, 1694,
  1729, 1783, 2018`). With a log attached, 80 feedback applications give
  `_tick == 80`; without a log, `_tick == 0` (measured: engine ticks `[0,0,0]`
  in cell A). Meanwhile `IsonomeAgent.tick_count` is 10. So the field named
  `tick` on every event is an **event ordinal that exists only if you attached
  a log**, not the agent tick a descriptor or a dashboard counter reports next
  to it. And because each agent's ordinal starts at 0, *all three agents share
  the tick values 1…80* — the numbers collide across agents and are not
  comparable. Any consumer that joins `TensionEvent.tick` to `AgentDescriptor.tick`
  (which is `agent.tick_count`) is off by a factor of 8 in this probe and has no
  way to tell.
- **Retention — bounded FIFO, no offset.** `TensionEventLog(max_events=1000)` by
  default; on overflow the oldest events are discarded (measured 5 kept of 8
  recorded, `total_events == 8`). There is no `dropped_before` offset, no
  consumer position, and `query(tick_range=…)` filters by a number that is the
  per-engine ordinal. Replay is "re-read the whole in-memory list"; a restart
  loses the log entirely unless a caller serialises it (`from_dict` exists, but
  nothing in `IsonomeAgent` does this — `from_dict` of the engine restores
  `_event_log` only if the payload carried one).
- **Reachability — off by default, and the only producer is the dashboard.**
  `IsonomeAgent` constructs `EquilibriumEngine(axes=axes)` with no
  `enable_event_log`, so a fresh agent's `engine.event_log is None`. The single
  place a fielded agent gets a log is `dashboard/server.py:1282`
  (`self.agent.engine._event_log = TensionEventLog()`), i.e. the audit trail
  exists only while a developer is watching. DEP-019's whole argument was that
  the tension log cannot distinguish "returned to default" from "held at the
  clip" — the deeper fact is that for the production agent path the log is
  empty.

### 4.3 What this does not say

The event log is not a Kafka replacement and should not become one. The point is
narrower: the framework has an audit surface whose *fields* claim three things
it does not have (a tick that means the agent tick, an identity, an attribution),
and whose *reachability* is a dashboard side effect. That is a read-only fix
(add `event_id`/`agent_id`/`agent_tick`, stop calling the event ordinal `tick`,
make `enable_event_log` a constructor argument of `IsonomeAgent`, document
retention), and it is the difference between an audit trail and a debug print.

---

## 5. Contract 3 — Delivery semantics of the only channel

### 5.1 What the literature requires

Internet-scale messaging settles on **at-least-once delivery plus idempotent
consumers** as the practical contract (Helland 2012: *"messages may be retried;
idempotence means that's OK"*; Helland & Campbell 2009, "Building on Quicksand",
same point). Kafka's guarantee ladder is the canonical exposition: at-most-once
(fire and forget), at-least-once (retry on no ack — the default in tuned
configs), and "exactly-once" which is *effectively-once*: an idempotent producer
(PID + per-partition sequence, KIP-98) lets the broker drop a retried batch, and
transactions extend it across partitions. Two properties are load-bearing:
**the producer must learn whether its send was accepted** (otherwise it cannot
retry), and **the consumer must be able to recognise a duplicate**.

Backpressure is the other half: a bounded queue with a drop-on-full policy is
at-most-once *by construction*, and the drop must be counted, otherwise the
producer's notion of "sent" silently diverges from the broker's. Little's law
(Little 1961) is what makes the drop inevitable: a queue of fixed size in front
of a slower consumer sheds load whenever arrival rate × time in system exceeds
the bound. Metastable failure (Bronson et al. 2021) is the regime where the
shedding itself becomes the amplifier.

### 5.2 What the framework has (measured)

`isonome/core/bus.py`, `MessageBus`:

```python
async def publish(self, channel, message):
    if not self._running:
        return                                   # silent no-op
    try:
        self._queues[channel].put_nowait(message)
    except asyncio.QueueFull:
        self._logger.warning("channel_full", ...)
        return                                   # silent drop
    for callback in self._subscribers[channel]:
        asyncio.create_task(callback(message))   # fire-and-forget fan-out
```

Measured (cell C):

```
maxsize 5, published 8  →  delivered 5, dropped 3
publish returns                       NoneType
publish before start() delivers       False
subscriber completion order           [4, 3, 2, 1, 0]   (sleep ∝ index)
handler raises → publisher notified?  no  (loop reported 1 unretrieved exception)
production callers                    0
```

So the channel's contract, stated exactly:

- **At-most-once, with silent loss.** `publish()` returns `None`: a caller
  cannot tell whether a message was queued, dropped at capacity, or discarded
  because the bus was not started. The only signal is a `channel_full` warning
  line. There is no drop counter and no error return.
- **No ordering guarantee at the handler.** Each subscriber callback is its own
  `asyncio.create_task`; two messages are processed concurrently, so a handler
  that awaits (the common case) can complete out of publish order — measured
  completion order `[4,3,2,1,0]` for publishes `0..4`. FIFO order of *retrieval*
  from the queue is preserved; *effect* order is not.
- **Handler failure is invisible to the publisher.** A raising subscriber is
  only reported at the loop level after GC ("Task exception was never
  retrieved", 1 report in the probe) — no ack, no retry, no dead-letter.
- **Dormant.** No production code publishes or subscribes. The live cross-pillar
  path is the synchronous feedback batch in the engine, which needs no delivery
  semantics at all because it is a function call.

This is not a list of defects in a working component — it is a list of the
conditions under which the component would become one. The moment a pillar
publishes a `CORTEX_ADVICE` or the fleet publishes a health verdict over the
bus, the framework has an at-most-once, out-of-order, silently-lossy channel, and
the literature says the failure looks like a dropped message nobody counted
(gray failure, §8) rather than a crash.

### 5.3 What the literature says to do instead, if the bus is ever used

1. Return a result from `publish()` — a boolean, or a token — and count the drops
   on the bus (`dropped_by_channel`). The dashboard pattern already in the tree
   (withhold a derived number *with a machine-readable reason*) applies.
2. Make the consumer idempotent rather than trying to make delivery exactly-once
   (§6). "Exactly-once" is a property of producer+broker+consumer, not of a
   `put_nowait`.
3. If ordering matters, that is a design statement: one task per channel, or a
   sequence number on the message and a reorder buffer in the consumer. Do not
   get ordering by accident from the queue and lose it at `create_task`.
4. If a "message" represents a state change that must not be lost, use the
   outbox shape (write the state and the intent in one durable step, let a relay
   publish) instead of a fire-and-forget publish (Richardson 2018; the dual-write
   problem). In isonome that would be: write the `TensionEvent` (or the Mneme
   entry) and let a reader publish — which is, note, what the read-only view
   already does.

---

## 6. Contract 4 — Idempotency and the identity of a write

### 6.1 What the literature requires

Helland (2012) states the rule that makes everything else composable: *messages
may be reordered, retried, and duplicated; idempotence means multiple
invocations are identical to exactly one*. The practical form is an
**idempotency key supplied by the caller and scoped to the operation** (Kafka:
producer id + sequence; payments APIs: a client-supplied key; Stripe, etc.), not
a content hash: two distinct experiences can have the same text, and the same
experience can be re-encoded with different tags. A content hash conflates the
first case and misses the second.

### 6.2 What the framework has (measured)

```
stores: 2 identical content   → 2 entries (distinct ids)
batch of 2 identical           → 2 entries
content_hash() equal           → True
content_hash() call sites in isonome/ → 0
```

`HierarchicalMneme.store()` (`mneme/hierarchical.py:637`) unconditionally
constructs a new `MemoryEntry`, evicts if at working capacity, and inserts.
There is no de-duplication path at all: `MemoryEntry.content_hash()` exists
(`hierarchical.py:254`), is tested (`tests/test_mneme.py:41`), and is called
nowhere in the package. So the framework has the *ingredient* of content-based
dedup and none of the policy.

Why this matters now rather than as hygiene:

- **DEP-022's first scope is a `competition_report`** (`cue_size`, `top1_share`,
  `hhi`, `top1_margin`, `suppressed_candidates`). A re-encoded or retried memory
  becomes a second competitor in the cue set: `cue_size` inflates, `top1_share`
  falls, HHI falls, and the report would say "the cue is contested" when what it
  measured was an encoding retry. Any probe of the interference gate must
  dedupe before counting, or report the duplicate rate as a covariate.
- **Mneme's capacity is the tick's cost driver.** Consolidation is ~3.7 µs per
  entry and 99.5 % of a 1,000-entry tick (DEP-017: equilibrium step 7.8 µs vs
  Mneme consolidation 3,555 µs; tick 19.5 µs → 3,570 µs as the store grows from 0
  to 1,000 entries; a ≥ 2,000-entry burst inflates the next tick to 308–1,516 ms
  because `EPISODIC_CAPACITY = 1000` forces a synchronously drained consolidation,
  and a 5,000-entry `consolidate()` took 2.44 s before pruning). Duplicate
  entries are therefore not free storage: they are permanent tick latency.
- **The retry shape is real for an LLM-driven loop.** Agents retry tool calls and
  re-ingest the same context; `store()` is the natural place a duplicate enters.

### 6.3 The design tension

A pure content-hash dedup is the wrong default: "I went to the market" twice on
different days is two memories (the literature on reconsolidation — direction 7 —
would say that repeated exposure is *how* a trace is strengthened, not a bug).
So the recommendation is not "dedup by content". It is:

- `store(..., idempotency_key: str | None = None)`: when supplied and already
  seen, return the existing entry (and record a `duplicate_suppressed` counter);
  when absent, current behaviour, bit-identical.
- Optionally expose a `content_hash()`-keyed *diagnostic* (count of duplicate
  hashes in the store, read-only) so a probe can report "this store carries 6 %
  duplicates" without changing what `store()` does.
- Do **not** make content-hash dedup the default; do **not** use the wall clock
  for a dedup window (DEP-023/024); do **not** touch `rehearse`/`access` boosts.
- Consumer note for DEP-022 phase 1: count duplicates before reporting `cue_size`
  (a `duplicate_count` field, or dedupe by `content_hash` inside the report).

---

## 7. What is out of scope today and what would have to exist first

The distributed-systems literature's most quoted results — FLP (Fischer, Lynch &
Paterson 1985), CAP (Gilbert & Lynch 2002), Paxos/Raft (Lamport 2001; Ongaro &
Ousterhout 2014), Byzantine agreement (Lamport, Shostak & Pease 1982; Castro &
Liskov 1999; Yin et al. 2019), CRDTs (Shapiro et al. 2011), Dynamo-style
eventual consistency (DeCandia et al. 2007; Vogels 2009) — are about *agreement
among writers*. The framework has no writers, so they are not "missing"; they are
not yet applicable. What *is* applicable is the precondition question: **what
must be true before a writer may be added?**

| If a writer is added… | The literature's precondition | Framework object to extend |
|---|---|---|
| a shared attention-budget pool (DEP-011 phase 2) | the resource must be able to validate a holder's authority — a **fencing token** monotonically increasing per grant, checked by the resource, not a timestamped lease (Gray & Cheriton 1989 give leases; Kleppmann 2016 is the standard statement that leases alone are unsafe: a paused holder resumes believing it holds the lock; Burrows 2006 §3.4 Chubby sequencers, and ZooKeeper's `zxid`, are the fix) | `AgentDescriptor` (add `epoch`/generation; check it on every write to the pool). DEP-017 P3 already proposes `PillarLease` epochs — the rule is: *the resource* validates the epoch, never the holder. |
| a fleet gate acting on `weighted_deviation()` | the aggregate must name the cut it acts on (§3) | `TensionSnapshot.tick` + cut descriptor on `FleetTensionView` |
| cross-agent messages (a bus that is actually used) | the consumer must be idempotent and the producer must learn the send's fate (§5, §6) | `MessageBus.publish` returns a result + drop counter; `store(idempotency_key=)`; outbox shape if a message carries durable intent |
| replay / audit of what happened | identity + order + retention (§4) | `TensionEvent` gains `event_id`, `agent_id`, `agent_tick`; `_tick` renamed or documented as an event ordinal; `IsonomeAgent(enable_event_log=…)` |
| a fleet of separate processes | failure detection that can tell slow from failed (§8) | the observer must not live in the process it observes; `anchor_age_s` is the only age signal that survives |

A useful negative result to keep: the framework's *only* existing federation
surface — the read-only aggregate — needs none of the above to keep working. It
needs one thing to become *statable*: the tick on the snapshot.

---

## 8. Failure detection in this topology: gray failure and metastable failure

Two papers describe failures a fleet observer will meet before it meets a crash:

- **Gray failure** (Huang et al. 2017): the failure is a *differential
  observability* problem — the system's own detectors do not notice what the
  application experiences. In isonome, the observer is the same process, the same
  event loop, and the same tick loop as the thing it observes: `IsonomeAgent.tick()`
  runs the equilibrium step (7.8 µs) and then Mneme consolidation (3,555 µs at
  1,000 entries) **in the same tick**. A congested store therefore makes the
  *dashboard's* read cadence slow at the same moment it makes the agent slow; the
  only detectable difference is `anchor_age_s` (descriptor) or a wall timestamp
  (snapshot). There is no separate health-cheap probe that is cheap *because it
  is not the tick*.
- **Metastable failure** (Bronson et al. 2021): a transient stressor pushes the
  system into a congested state it cannot exit without external work. The tick's
  cost is proportional to store size (3.7 µs/entry, 99.5 % of the tick at 1,000
  entries), and a burst large enough to exceed `EPISODIC_CAPACITY` triggers a
  synchronous drain — measured: a 4,000-store burst makes the next tick **1,516 ms**
  (≈190,000× the equilibrium step), and a 5,000-entry `consolidate()` took 2.44 s
  before pruning. That is the shape of a metastable failure: the work
  amplification is the store, the store grows when the agent is busy, and nothing
  in the tick bounds the drain (DEP-017's P2 maintenance budget is exactly the
  missing bound; `consolidate(now=…)` exists for the clock).

The measurement rule that follows for any fleet-level statistic: an aggregate
computed in the same tick as the work it summarizes will read "healthy" exactly
when the process is least able to answer — the same shape as the discovery from
the previous run ("a retention forecast computed at wall `now` cannot tell a
frozen store from a driving one": `lag = max(0, now - anchor)` clamps to 0 for a
future anchor). A read that wants to be a health check has to be *cheap by
construction*, not merely *recent*.

---

## 9. Design rules (ordered by evidence, cheapest first)

**R1 — put the logical time on the snapshot (DEP-026, low urgency).**
`TensionSnapshot.tick: int | None = None` (additive, frozen-safe); `from_agents`
fills it from `agent.tick_count` (or the caller supplies it via
`engine.snapshot(tick=agent.tick_count)`); `FleetTensionView` exposes a `cut`
descriptor `{min_tick, max_tick, skew, mixed, members}` in `summary()`.
*Exit question*: on a 3-agent fleet ticked unevenly, does the cut descriptor
report the skew exactly (`skew == 8` on the probe's 12/10/4 plan) and does
`mixed` flip at `skew > 0`? *Do not*: do not add agreement, do not change the
aggregate arithmetic, do not make `tick` required on snapshots (legacy payloads),
do not break `from_descriptors` parity.

**R2 — stop calling the event ordinal a tick, and give events an identity
(DEP-025, medium urgency — labelled a defect because the audit surface is
self-inconsistent).**
`TensionEvent` gains `event_id` (monotone per engine), `agent_id`, `agent_tick`
(the `IsonomeAgent.tick_count` at recording time); `EquilibriumEngine._tick`
documented as the event ordinal it is (or renamed internally, keeping the
serialized key unchanged for compatibility); `IsonomeAgent(…, enable_event_log:
bool = False, event_log_max_events: int = 1000)` so the audit trail is reachable
without the dashboard; `TensionEventLog` reports `dropped_before` (the offset of
the oldest retained event after FIFO eviction). *Exit question*: for two agents
ticked 10 times each with 8 axes, does `agent_tick` read 10 while the event
ordinal reads 80, and does a merged log keep the agent attribution? *Do not*:
do not enable the log by default (memory + per-event cost), do not change event
semantics for existing types, do not introduce a global counter (there is no
consensus).

**R3 — a bus that cannot report a drop is worse than no bus
(latent; only if the bus gets a caller).**
`publish()` returns a result (or `bool`), `MessageBus` counts
`dropped_by_channel`; subscriber callbacks either run sequentially per channel or
carry a sequence number; a raising handler is recorded, not only reported to the
loop. *Do not*: do not add retries to `publish` (at-least-once without
idempotency is worse than at-most-once); do not block `publish` on the handler;
do not add a second bus.

**R4 — an idempotency key on the write path (DEP-027, low urgency).**
`store(..., idempotency_key: str | None = None)` returning the existing entry on
a repeat key, with a `duplicate_suppressed` counter; read-only
`duplicate_content_count()` for probes; document that the key is caller-scoped
and *not* a content hash. *Exit question*: does DEP-022's `competition_report`
change its `cue_size` / HHI when the store is deduplicated by content hash first
(measured as a `duplicate_count` covariate)? *Do not*: do not default to
content-hash dedup, do not use a wall-clock dedup window (DEP-024), do not
change `rehearse`/`access` boosts.

**R5 — nothing above is a licence to build consensus, leases or CRDTs.**
No writer exists; iteration-038's fleet-prediction exit question was answered NO;
`coupling_w` is 0.0. If a writer appears, the order in this document is the
order of preconditions: cut label → fencing epoch (resource-validated, not
lease-timestamped) → idempotency key → delivery result. A `PillarLease` with a
wall-clock expiry and no epoch check is the exact design Kleppmann (2016) shows
is unsafe.

**R6 — the audit trail must not depend on a dashboard being open.**
`enable_event_log` is a constructor argument of `IsonomeAgent` (R2); the
dashboard keeps attaching its own log, but the framework must not treat
"someone is watching" as the precondition for the audit surface to exist.

---

## 10. Cross-Domain Impact

| Framework surface | What this research changes / confirms |
|---|---|
| **DEP-017** (`AgentDescriptor`, plane separation) | The descriptor is the only object carrying `tick` and `anchor_age_s`; it is therefore the de-facto cut carrier today. R1 makes the snapshot carry the tick so the aggregate need not depend on the 343 B wire format; the descriptor stays the wire format, the snapshot becomes the cut. The plane-separation finding (equilibrium step 7.8 µs vs consolidation 3,555 µs — 99.5 % of the tick) is also the §8 metastable-failure instance. |
| **DEP-011 phase 2** (shared attention pool, fleet gate, coupling) | Not supported by evidence (iteration-038 exit question NO). If it ever is, R1 is the precondition: a gate acting on a mixed cut acts on already-superseded state; a pooled budget needs a fencing epoch validated by the pool (Kleppmann 2016), not a timestamped lease. |
| **DEP-022** (no interference term; `competition_report`) | `store()` never deduplicates (measured: 2 entries, hashes equal, 0 call sites). Phase 1's `cue_size`/`top1_share`/`hhi` must dedupe or report a duplicate covariate, or the "contested cue" gate measures encoding retries. Registered as DEP-027. |
| **DEP-023 / DEP-024** (clock threading; `store()` wall-bound) | Same root problem from the read side: a timestamp without an epoch tag is not a time. `aged()` already detects naive/aware datetimes; the dashboard classifies epoch by magnitude. A `clock_source`/epoch tag on `MemoryEntry` would collapse three copies of `>= 1e9`. |
| **DEP-013 / slow-mode** (per-axis weights from reversal rates) | The slow-mode rates are computed from per-agent trackers read at wall time; they are a cut too. The self-same `skew` question applies when the dashboard renders `state["slow_mode"]` next to the fleet view. |
| **Dashboard (role B)** | The BAND FILTER guard ("withhold `damping_rho` with a machine-readable reason") is the pattern the cut descriptor should copy; `RHO_MIN_COUNT_SPREAD` and the cut's `skew`/`mixed` are the same shape: a derived number withheld when its denominator is thin. The new `cut` fields give the panel something honest to render instead of a 0 s lag. |
| **Research direction 2.x (multi-agent)** | "Graph representations / schema evolution / MCP" treat agent networks as *communication* graphs. This direction shows the opposite case for isonome today: a graph with no edges but a shared read. The graph question (`λ₂` algebraic connectivity, §2.7) is unaffected; the *edge* semantics are what §5–§6 specify. |
| **vla-assist-governor / robotics fleet** | The control-plane/data-plane work (direction 3.4) already names the missing quantity — a context plane with a bounded descriptor (`AgentDescriptor`, ≤512 B, 10 Hz). This direction adds the *time* half: a descriptor without a logical tick is a context without a cut. |

### 10.1 The generalisable claim (for the write-up)

Two sentences, each falsifiable:

1. **A shared-nothing fleet's cut is vacuous-looking but not free.** With no
   inter-agent channels, Chandy-Lamport consistency is automatic; what is lost is
   *simultaneity*, and it is lost silently because the observer stamps the
   snapshots at read time. Hence the minimal object is a **cut descriptor**
   (`min_tick`, `max_tick`, `skew`, `mixed`), not a snapshot algorithm. Any
   framework that aggregates independent agents by reading their current state
   has this problem; most report only the mean.
2. **The cheapest consistency audit is a counterfactual of the payload.** Every
   gap here was found by asking "what would a consumer of this field have to
   assume?" — `TensionEvent.tick` assumes the reader knows it is an ordinal;
   `TensionSnapshot.timestamp` assumes the reader knows it is read-time;
   `publish()` returning `None` assumes the caller never needs to know. Each
   assumption is invisible in the code and fatal in a join.

---

## 11. Open Questions

1. **Is the tick the right unit for a cut, or is the agent's tick a poor clock
   too?** A fleet tick is not a global tick; `agent.tick_count` is a per-agent
   counter that a fleet gate would have to compare against a policy's notion of
   "now". HLC (Kulkarni et al. 2014) exists precisely to give a comparable
   timestamp without a consensus round, and its format fits 64 bits. Whether the
   fleet ever needs it (vs a plain `(agent_id, tick)` pair with a skew report) is
   undecided; the probe's `tick_is_global: False` says the pair is the minimum.
2. **Does the event ordinal have a consumer that needs the agent tick?** The
   dashboard renders recent events; if it joins `recent_events[*].tick` to the
   tick counter, the 8× mismatch is a live display bug rather than a latent one.
   (Not observed in the grep — no consumer reads `.tick` from an event — but the
   field is exposed over the dashboard's `event_log` payload.)
3. **What is the right dedup identity for a memory?** Content hash (this doc's
   measurement: 0 callers), caller key, or `(content_hash, epoch)`? Direction 7
   established that repeated exposure strengthens a trace; that argues for a
   *caller key* distinguishing "the same event re-ingested" from "the same text
   seen again on another day".
4. **Is `anchor_age_s` a health signal or a staleness signal?** The descriptor
   reports "seconds since the agent last completed per-tick work", which is a
   liveness proxy; the equilibrium surface's `stuck` badges use health. The
   literature's gray-failure point (differential observability) says these two
   must be compared *across* the observer boundary — not computed in the same
   tick. An open probe: under the 4,000-store burst (1,516 ms tick), what does
   `anchor_age_s` read at the moment the tick is blocked? It should read the
   block, not 0.
5. **Does `aged()` have a caller at all?** `from_agents` re-stamps, so the gossip
   rule is only meaningful for a view built from descriptors whose snapshots were
   taken earlier (`from_descriptors`). Is there such a caller (the dashboard's
   fleet view?), and if not, is `aged()` a rule with no path? (Not measured here;
   a grep for `.aged(` across `isonome/` and `dashboard/` would answer it.)

---

## 12. Literature

**Time, cuts, snapshots**
1. Lamport, L. (1978). *Time, Clocks, and the Ordering of Events in a Distributed
   System.* Communications of the ACM 21(7), 558–565.
2. Chandy, K. M., & Lamport, L. (1985). *Distributed Snapshots: Determining Global
   States of Distributed Systems.* ACM Transactions on Computer Systems 3(1),
   63–75.
3. Kulkarni, S. S., Demirbas, M., Madappa, D., Avva, B., & Leone, M. (2014).
   *Logical Physical Clocks.* OPODIS 2014, LNCS 8878, 17–32.
4. Mattern, F. (1989). *Virtual Time and Global States of Distributed Systems.*
   Parallel and Distributed Algorithms (also Fidge 1988 for vector clocks).
5. Corbett, J. C. et al. (2012). *Spanner: Google's Globally-Distributed
   Database.* OSDI '12.
6. Hunt, P., Konar, M., Junqueira, F. P., & Reed, B. (2010). *ZooKeeper:
   Wait-free Coordination for Internet-scale Systems.* USENIX ATC '10.
7. Burrows, M. (2006). *The Chubby Lock Service for Loosely-Coupled Distributed
   Systems.* OSDI '06. (Sequencers, §3.4.)

**Agreement, availability, replication (cited for scope, not required here)**
8. Fischer, M. J., Lynch, N. A., & Paterson, M. S. (1985). *Impossibility of
   Distributed Consensus with One Faulty Process.* JACM 32(2), 374–382.
9. Gilbert, S., & Lynch, N. (2002). *Brewer's Conjecture and the Feasibility of
   Consistent, Available, Partition-Tolerant Web Services.* ACM SIGACT News 33(2).
10. Lamport, L. (2001). *Paxos Made Simple.* ACM SIGACT News 32(4).
11. Ongaro, D., & Ousterhout, J. (2014). *In Search of an Understandable Consensus
    Algorithm.* USENIX ATC '14.
12. Schneider, F. B. (1990). *Implementing Fault-Tolerant Services Using the State
    Machine Approach: A Tutorial.* ACM Computing Surveys 22(4).
13. Lamport, L., Shostak, R., & Pease, M. (1982). *The Byzantine Generals Problem.*
    ACM TOPLAS 4(3).
14. Castro, M., & Liskov, B. (1999). *Practical Byzantine Fault Tolerance.* OSDI '99.
15. Yin, M., Malkhi, D., Reiter, M. K., Gueta, G. G., & Abraham, I. (2019).
    *HotStuff: BFT Consensus with Linearity and Responsiveness.* PODC '19.
16. Shapiro, M., Preguiça, N., Baquero, C., & Zawirski, M. (2011). *Conflict-free
    Replicated Data Types.* SSS 2011.
17. DeCandia, G. et al. (2007). *Dynamo: Amazon's Highly Available Key-value
    Store.* SOSP '07.
18. Vogels, W. (2009). *Eventually Consistent.* Communications of the ACM 52(1).
19. Terry, D. B., Theimer, M. M., Petersen, K., Demers, A. J., Spreitzer, M. J., &
    Hauser, C. H. (1995). *Managing Update Conflicts in Bayou, a Weakly Connected
    Replicated Storage System.* SOSP '95.
20. van Renesse, R., & Schneider, F. B. (2004). *Chain Replication for Supporting
    High Throughput and Availability.* OSDI '04.
21. Lloyd, W., Freedman, M. J., Kaminsky, M., & Andersen, D. G. (2011). *Don't
    Settle for Eventual: Scalable Causal Consistency for Wide-Area Storage with
    COPS.* SOSP '11.

**Leases, fencing, locking**
22. Gray, C. G., & Cheriton, D. R. (1989). *Leases: An Efficient Fault-Tolerant
    Mechanism for Distributed File Cache Consistency.* SOSP '89, 202–210.
23. Kleppmann, M. (2016). *How to do Distributed Locking.* (Fencing tokens;
    Chubby sequencers; the paused-holder argument.) See also Kleppmann, M. (2017),
    *Designing Data-Intensive Applications*, ch. 8–9.
24. Kleppmann, M., & Beresford, A. R. (2017). *A Critique of the CAP Theorem.*
    (For the falsifiability framing; optional.)

**Logs, delivery, idempotence**
25. Kreps, J., Narkhede, N., & Rao, J. (2011). *Kafka: a Distributed Messaging
    System for Log Processing.* NetDB '11.
26. Gustafson, J., Junqueira, F. P., Mehta, A., Sriram, & Wang, G. (2017).
    *KIP-98 — Exactly Once Delivery and Transactional Messaging.* Apache Kafka.
27. Helland, P. (2012). *Idempotence Is Not a Medical Condition.* ACM Queue 10(4) /
    CACM 55(5), 56–65.
28. Helland, P., & Campbell, D. (2009). *Building on Quicksand.* CIDR '09.
29. Garcia-Molina, H., & Salem, K. (1987). *Sagas.* SIGMOD '87, 249–259.
    (Compensating transactions — the alternative to 2PC when the writer is
    long-lived.)
30. Richardson, C. (2018). *Microservices Patterns* (transactional outbox, dual
    write). Manning. (See also the Debezium outbox documentation.)
31. Birman, K. P., & Joseph, T. A. (1987). *Reliable Communication in the Presence
    of Failures.* ACM TOCS 5(1). (Virtual synchrony — what a bus must define to
    have any order guarantee at all.)

**Failure detection, tail, queues**
32. Huang, P., Guo, C., Zhou, L., Lorch, J. R., Dang, Y., Chintalapati, M., &
    Yao, R. (2017). *Gray Failure: The Achilles' Heel of Cloud-Scale Systems.*
    HotOS '17, 150–155.
33. Bronson, N., Aghayev, A., Charapko, A., & Zhu, T. (2021). *Metastable Failures
    in Distributed Systems.* HotOS '21, 221–227.
34. Dean, J., & Barroso, L. A. (2013). *The Tail at Scale.* CACM 56(2).
35. Little, J. D. C. (1961). *A Proof for the Queuing Formula: L = λW.* Operations
    Research 9(3).
36. Demers, A., Greene, D., Hauser, C., Irish, W., Larson, J., Shenker, S.,
    Sturgis, H., Swart, C., & Terry, D. (1987). *Epidemic Algorithms for Replicated
    Database Maintenance.* PODC '87.
37. Das, A., Gupta, I., & Motivala, A. (2002). *SWIM: Scalable Weakly-consistent
    Infection-style Process Group Membership Protocol.* DSN '02.
38. Armstrong, J. (2003). *Making Reliable Distributed Systems in the Presence of
    Software Errors.* PhD thesis, KTH. (Supervision trees — the actor-system
    alternative to a health check: let the supervisor restart, make the citizen
    idempotent.)

**Framework evidence cited (this repository, measured)**
39. `examples/distributed_semantics_probe.py` (this direction; cells A–D).
40. `tests/test_distributed_semantics_probe.py` (17 tests pinning the four gaps).
41. DEP-017 — `AgentDescriptor` / plane separation: 343 B descriptor vs 1,596 B
    snapshot, equilibrium step 7.8 µs vs Mneme consolidation 3,555 µs (99.5 % of
    the tick at 1,000 entries), 4,000-store burst → 1,516 ms next tick,
    5,000-entry `consolidate()` 2.44 s.
42. DEP-023 / DEP-024 — injected clock threading; `store()` wall-bound.
43. iteration-038 (DEP-011 phase 1) — fleet prediction exit question NO.
44. DEP-013 / iteration-047 — slow-mode axis weighting.
45. DEP-022 / research direction 7 — no interference term; `competition_report`
    phase 1 pending.

---

## 13. Reproduce

```bash
python examples/distributed_semantics_probe.py          # human-readable, 1.8 s
python examples/distributed_semantics_probe.py --json   # the numbers above
python -m pytest tests/test_distributed_semantics_probe.py -q   # 17 passed
```

Measured on 2027-01-01: full suite 2,926 passed, 4 skipped, 1 env-only mujoco
failure (`tests/test_sim_backend_gap.py::test_mjx_bridge_raises_without_jax`);
ruff clean on the probe and the test file.

Nothing in this document changes a controller: the probe is a read, the tests
pin reads, and the three registered blockers (DEP-025/026/027) are all read-side
or additive.
