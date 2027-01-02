# Social Governance Frameworks: the charter is the primitive, the vote is the bottleneck

**Status**: researched 2027-01-02 (cron role C, topic 5.1)
**Category**: social / governance / institutional design
**Quality**: 4/5
**Publishability**: ★★☆ (workshop-grade survey with a transferable claim; the
empirical sections are other people's measurements, the synthesis is ours)
**Contribution**: ◆◆◇ (the primitive list that survives contact with evidence —
boundaries, monitoring, graduated sanctions, conflict resolution, nested
delegation, attenuation — and the finding that every voting-based alternative is
the part that fails under measurement)
**Sources**: 24 (see §7)
**Framework blockers registered**: none new — the topic supports the existing
DEP-065 (`praxis/delegation.py` has 12 fields / 0 grant fields, one verdict for
`fetch` and `rm_rf`) and DEP-064 (annotations have no field to land in). No
framework code was changed by this run.

---

## 1. Summary

The topic asks **how governance structures for tech-enabled communities and
cities actually work** — charter cities, network states, and the decentralized
governance primitives that come with them — and what of that is transferable to
a multi-agent framework that has to grant authority to tools.

Three findings, in order of how well the evidence supports them:

1. **The charter is the primitive, not the vote.** The governance structures
   that produce measurable outcomes are constraint systems: boundaries,
   monitoring, graduated sanctions, conflict resolution, and a right to
   organise (§2.4, Ostrom 1990), enforced by a delegation chain with scope
   attenuation (§2.5). Voting mechanisms are the part of the design that every
   empirical study finds broken (§2.3).
2. **A charter's durability is borrowed from an external sovereign, not from
   its own design.** Próspera's ZEDE framework was partly repealed by the
   Honduran National Congress in 2022 and declared unconstitutional by its
   Supreme Court; the project's answer was an ICSID arbitration under
   CAFTA-DR (§2.2). No internal governance feature predicted that, and none
   could have prevented it.
3. **Turnout-weighted mechanisms fail the same way the token does.** Quadratic
   voting is not anti-plutocratic on a permissionless chain: a wallet-splitting
   attacker's power grows at least linearly in token holdings, Sybil
   amplification 1,172×–4,039× across five live DAOs, and >229,000× under
   steeper power rules (§2.3). The bias that survives is agenda power:
   author-selected ballot choices receive +58.8 pp of voting-power share over
   127,281 proposals (§2.3).

For the framework the transferable object is **a grant, not a gate**: a
(tool, scope, expiry, attenuable, revocable, accountable-to-issuer) record.
That is DEP-065, and this topic is the external evidence for its shape.

---

## 2. Deep analysis

### 2.1 What the subjects are, in one paragraph each

- **Charter city** (Romer, 2009–): a new urban area with a governance charter
  written for it and a host state that recognises it. The charter is the
  product; land and labour flow to it if the charter is credible.
- **ZEDE / Próspera** (Honduras): a territorial unit created by a 2013
  constitutional amendment, with a distinct fiscal and legal framework and
  autonomy from the national government. Próspera, on Roatán, is one of three
  ZEDEs; its council is led by Honduras Próspera Inc., which holds a veto vote;
  population 2,000 (2024). Described as a modern iteration of Romer's charter
  city — Romer has criticised its libertarian ideology.
- **Network state** (Srinivasan, 2022): an online community with the capacity
  for collective action that later acquires territory and recognition; a
  "startup society" that bootstraps from a cloud of digital communities to a
  physical jurisdiction.
- **DAO**: token-weighted on-chain voting over protocol parameters, with the
  treasury and the proposal queue on a public ledger. The largest live sample of
  governance data (127,281 proposals, ~51 million votes on Snapshot alone).
- **Mini-public / sortition**: a randomly selected deliberative body, used as a
  complement to (or replacement for) election or stake-weighted voting.

### 2.2 Outcome evidence: modest, concentrated, and reversible

Miklian (2026) runs the first systematic quantitative comparison across **23
jurisdictions, 2015–2024**, using economic output, capital flows and governance
indicators:

- charter cities show a measurable but **modest economic advantage over their
  host regions — +2.3 percentage points of GDP growth**;
- network-state-affiliated projects show **high variance**, with successes
  concentrated in financial services and software where jurisdictional
  arbitrage is the advantage;
- the aggregate numbers hide distribution: **elite capture is prevalent and
  local community voice is systematically marginalised**, and the "win-win"
  language of promotional material does not match observed power asymmetry.

The Próspera case is the clearest natural experiment on the *durability* claim
(§2.4's point 2). The legal ground moved under the charter:

- 2022: the Honduran National Congress **partially repealed** the 2013 ZEDE
  enabling legislation;
- the Supreme Court of Honduras **declared it unconstitutional**;
- the company's response was **ICSID Case No. ARB/23/2** under the CAFTA-DR
  investment chapter (three claimants: Honduras Próspera Inc., St. John's Bay
  Development Company LLC, Próspera Arbitration Center LLC), i.e. the charter
  was defended with the host state's *trade* law, not its constitutional order.

That is a general property of charters, not a Honduras story: **a charter is a
contract with a principal who can be outvoted by another principal.** Its
stability is the stability of the host, and exit is only as available as the
host permits. For a framework, the analogue is: a grant written by an external
principal (the operator) is only as durable as that principal's commitment.

### 2.3 The voting layer is where every design fails under measurement

**Sybil amplification is structural, not an implementation bug.** Bennett,
Vander Vos, Le & Belenkiy (AFT 2026) model on-chain voting with realistic
frictions (per-wallet splitting and voting costs, fixed setup costs, minimum
balances) and prove that **no voting rule deriving power solely from wallet
balance can succeed on a permissionless chain**: whenever a wallet of any size
yields non-zero power, a Sybil attacker who splits achieves total power growing
**at least linearly** in holdings; for concave rules that are positive,
increasing and finite, the optimal strategy is **asymptotically linear**
regardless of the cost scheme. Replaying the ten most recent finalised
proposals of five major DAOs (ENS, Compound, Uniswap, Arbitrum, ZKsync) under
linear, quadratic, logarithmic and β=0.25 voting:

| rule | measured Sybil amplification |
|---|---|
| quadratic voting | **1,172× – 4,039×** |
| steeper power rules | **> 229,000×** |
| Uniswap, quadratic | a **$300M** vote captured for **≈$75K** in token + gas |
| Uniswap, single wallet, same budget | **≈1/259** of the power needed to win |

The safe reading is not "QV is bad": it is that **cost is the only defence, and
the cost of splitting is the gas fee**. Any governance mechanism whose power is
a function of a transferable quantity (tokens, stake, votes) is a market for
that quantity.

**What bias survives without any stake at all is agenda power.** Balietti,
Saggese & Strohmaier (2026) use 127,281 proposals and ~51M votes on Snapshot
(2020–2023) and relate each choice's voting-power share to position, stance,
and whether the *author selected* the choice:

| feature | voting-power share delta |
|---|---|
| author-selected choice | **+58.8 pp** |
| approving stance | +27.1 pp |
| first-listed position | +7.7 pp |

About one third of the author bias is the author's own voting power; the
advantage is smaller in the largest protocols and in high-participation
proposals; the results survive alternative specifications. Their conclusion is
the one that transfers: **the agenda power that management holds in corporate
voting persists without a formal hierarchy**, and ballot design plus the
visibility of proposers' preferences are governance choices, not neutral
implementation details.

This is why the earlier topics in this portfolio kept landing on the same
shape: in a framework whose planner proposes actions, "who writes the
proposal" is the strongest governance lever there is (the planner's confidence
sets `Action.risk`, DEP-064), and a vote over proposals is downstream of it.

### 2.4 What survives contact with evidence: Ostrom's primitives, and their gap

Ostrom's eight design principles (1990) remain the only empirically derived
list of governance primitives in common use:

1. clearly defined boundaries (who has rights to what);
2. proportional equivalence between benefits and costs (rules match local
   conditions);
3. collective-choice arrangements (those affected can modify the rules);
4. monitoring, accountable to the users or by the users themselves;
5. graduated sanctions;
6. rapid, low-cost, local conflict-resolution arenas;
7. minimal recognition of the right to organise;
8. for larger systems: **nested enterprises** (appropriation, provision,
   monitoring, enforcement, conflict resolution in layers).

Note what is **not** on the list: no voting rule, no token, no market. The list
is a constraint-and-recourse architecture. It is also the ancestor of every
serious agent-authorization design (§2.5) — scope attenuation is principle 1,
graduated sanctions is principle 5, nested enterprises is a recursive
delegation chain.

The empirical caveat is real. Baldwin (2024, *Policy Studies Journal*) reviews
the field and finds the literature **cannot yet say whether polycentric
governance causes outcomes** over long time horizons: the evidence is mostly
cross-sectional snapshots of designed systems, and the frameworks for studying
long-term change are missing. Polycentricity is a *property of a system over
time*, not a design you can ship in a charter. Translate: do not claim a
governance architecture is working until you have the trajectory — which is
exactly the argument for the framework's own monitoring (audit logs and
liveness monitors), not for its voting.

### 2.5 The part that transfers: delegation as a contract with attenuation

Two 2025–2026 papers define the agent-facing version of these primitives.

**South, Marro, Hardjono, Mahari, Whitney, Greenwood, Chan & Pentland (2025)**
— *Authenticated Delegation and Authorized AI Agents* (arXiv:2501.09674):
extend **OAuth 2.0 and OpenID Connect** with agent-specific credentials and
metadata so that a human can delegate and **restrict** permissions and scope to
an agent while keeping a clear chain of accountability; a framework for
translating flexible **natural-language permissions into auditable access
control configurations**. The design choice is that the delegation is
*authenticated* and the scope is *derived from prose* but audited as
configuration.

**Ibrahim & Li (2026)** — *Overlaying Governance: A Compositional Authorization
Framework for Delegation and Scope in Agentic AI* (arXiv:2606.03518): argues
static IAM (fixed principals, explicit requests, static scopes) cannot express
agency; needs **recursive delegation, contextual boundaries, dynamic scoping
as executable governance primitives**, and **resource-scope attenuation** to
bound the "agentic access envelope". Their move: treat delegation as a
**contractual term** rather than a static token-based consent credential, and
define a **compositional operator** that overlays recursive delegation chains
onto existing relational policies without rewriting them; with formal proofs
and an empirical evaluation.

Put next to Ostrom and the DAO evidence, the convergent shape is:

```
grant = (grantor, grantee, scope, expiry, attenuation_rule,
         revocation_rule, accountability_ref)
```

- **scope + attenuation** (principle 1, and the only part of MCP's
  `annotations` that is about authority) — a delegatee can never hold more
  than the grantor;
- **revocation** — the grantor, or the grantor's grantor, can withdraw;
- **graduated sanctions** (principle 5) — an unknown tool, a malformed call and
  a destructive call are different failures, not one boolean;
- **monitoring** (principle 4) — the grant must be readable by the party that
  issued it (this is the fleet control-plane problem, DEP-017's `AgentDescriptor`);
- **nested delegation** (principle 8) — a delegatee can delegate further only
  with an attenuation step, which is what a *chain* is.

### 2.6 What does not transfer

- **Exit as a signal.** Hirschman's exit/voice/loyalty frame assumes leaving is
  cheap and legible. In a charter city exit is a move (costly, physical); in a
  DAO it is a token sale (liquid, and therefore also a governance weapon); in
  an agent fleet it is not available to the agent at all. The framework cannot
  copy "members can leave" as a control; it can only copy "a principal can
  revoke".
- **Citizenship as the boundary.** Principle 1 is a territorial boundary for a
  city. For a fleet the boundary is the *grant table*, and its membership
  changes per call.
- **Sortition.** Randomly selected mini-publics have measurable public support
  (Pilet et al. 2023, 15 countries) and a serious epistemic defence (lottocracy,
  Res Publica 2024) but their legitimacy is contested precisely where they
  acquire power ("empowered mini-publics", *Journal of Deliberative Democracy*).
  Nothing in that literature applies to an agent that must act per call; it
  applies to the *board* that writes the charter.

### 2.7 The practical rule

If a governance design's authority depends on a transferable quantity, an
attacker buys it (measured: 1,172×–4,039× amplification). If it depends on the
proposer's discretion, the proposer wins (measured: +58.8 pp share for
author-selected choices). What is left is a **constraint system with
recourse**: boundaries, monitoring, graduated sanctions, conflict resolution,
nested delegation — and the *charter* itself, whose durability is the host's
promise, not the design's.

---

## 3. Design rules for governance primitives (R0–R8)

- **R0** — Do not build a governance mechanism out of a transferable quantity.
  Measured: any wallet-balance rule is at best linear under splitting
  (1,172×–4,039× for QV across five DAOs). If a mechanism needs to be
  Sybil-resistant, resistance must come from a non-transferable identity, not
  from a cost curve.
- **R1** — Model authority as a **grant record**, not a threshold. A scalar gate
  cannot name a scope, an expiry or a revocation path; a record can.
- **R2** — A grant only **attenuates** on delegation: a delegatee's scope is a
  subset of the grantor's, and the chain is accountable to the root.
- **R3** — Every grant is **revocable by the grantor and by any ancestor**; the
  revocation path is part of the record, not an out-of-band admin action.
- **R4** — Distinguish failure classes as sanctions: unknown tool, malformed
  args, scope violation, destructive call without approval are four distinct
  outcomes (principle 5 is *graduated*, not binary).
- **R5** — Authority must be **readable by the party that issued it** (monitoring
  is accountable to the issuer): a grant that cannot be listed is not a grant.
- **R6** — Nested delegation (principle 8) is a chain where each hop is a grant;
  no hop may widen scope. Enforce at the hop, not at the end.
- **R7** — Treat the **proposer as a governor**. Agenda power survives the
  removal of hierarchy (+58.8 pp author-selected share): if the planner chooses
  the action set, that choice is the governance surface, and the framework's
  risk assignment (DEP-064) belongs there.
- **R8** — Do not call a governance architecture validated on cross-sectional
  evidence alone; polycentric systems are a long-run property (Baldwin 2024).
  Instrument the trajectory.

---

## 4. Cross-domain impact

**isonome-framework — DEP-065 (`praxis/delegation.py`).** The topic's shape
matches DEP-065 exactly: the delegation record is 12 fields with 0 grant fields,
`tool_name` is never mentioned, and `DelegationGate` returns one verdict for
`fetch` and `rm_rf` at one risk class. R1–R6 say what to add: a grant record
keyed by tool with a scope (the `ToolSpec.annotations` from DEP-062 are the
closest existing surface), an expiry, an attenuation rule, a revocable-by field,
and a distinct `scope_violation` failure class beside the `-32602` unknown-tool
failure DEP-063 just added. The dispatcher (`praxis/dispatch.py`) is the natural
place to check a grant: it already resolves a `tool_name` before the handler
runs, and it already has an error code.

**isonome-framework — DEP-064 (risk from annotations).** R7 is the warning: the
risk ladder is assigned by the planner's confidence, which is the agenda power
of the system. The annotation (`destructive`) is the external check on the
proposer; the research predicts the proposer's bias wins wherever the two
disagree and only the external check is recorded.

**Fleet control plane (DEP-017).** R5's "readable by the issuer" is the same
contract as `AgentDescriptor` (~343 B/agent) — a fleet monitor that cannot list
the grants it issued cannot say whether authority is being used inside its
scope. The descriptor has `flags`; a grant table is the thing that would give
those flags a referent.

**Company practice.** The charter evidence (2.3 pp GDP, elite capture,
repealed legality) is a caution against "we will write a charter and it will
hold": an organisation that wants a governance design should expect its
durability to come from the commitments of the party that can revoke it, and
should instrument the trajectory rather than publish the design.

**Multi-agent governance (topic 2.1, 2.6).** The MCP seam left `annotations`
declared but unread (DEP-064) and authority unprejudiced (DEP-065). This topic
supplies the reason those two are the right next seams rather than a voting
scheme: the protocol's `annotations` are the only external signal about side
effects, and authority is a scope problem, not a consensus problem.

---

## 5. Open questions

1. **Is a grant chain enough, or does attenuation need arithmetic?** Ibrahim &
   Li define a relational attenuation over scopes; the framework's scopes would
   be tool-name sets intersected with risk classes. Whether "subset" is enough
   or an ordered lattice is needed is untested.
2. **What is the agent analogue of "local community voice"?** Miklian's critique
   is that the people inside the jurisdiction do not get a vote. In a fleet,
   the agents are not principals — but the *operators* who run them are, and
   the framework has no representation of operator consent at all.
3. **Can agenda power be measured?** Balietti et al. measure the author-selected
   share on Snapshot. The framework analogue is "what fraction of actions the
   planner proposed are approved without modification"; it is computable from
   the execution log and has not been computed.
4. **Durability.** Is the framework's own configuration (autonomy thresholds,
   risk bounds) stored where it can be read against what was actually granted?
   (DEP-017's descriptor is the first object that could carry an `anchor_age_s`
   for authority.)

---

## 6. Framework blockers registered

None new. DEP-065 (no authority per tool) and DEP-064 (risk from confidence) are
already registered and are the framework-side consumers of this topic; this
research is their external evidence base. No framework code changed in this run
beyond iteration-068 (DEP-063), which is unrelated to the topic.

**Mapping of rules to the open blockers**

| rule | blocker it informs |
|---|---|
| R1, R2, R3, R6 | DEP-065 (grant record, scope attenuation, revocation, nested) |
| R4 | DEP-063 (failure classes: `-32602` exists; scope violation does not) |
| R5 | DEP-017 (a monitor readable by the issuer) |
| R7 | DEP-064 (proposer's confidence is the governance surface) |
| R8 | DEP-017 / fleet-level monitoring (trajectory, not snapshot) |

---

## 7. Literature

1. **Ostrom, E. (1990).** *Governing the Commons: The Evolution of Institutions
   for Collective Action.* Cambridge University Press. — Eight design
   principles (quoted from the Ecology & Society table 3, `vol9/iss1/art18`).
2. **Miklian, J. (2026).** *Sovereignty for Sale? Quantifying the 'Network
   State' Economy.* Forthcoming draft, Centre for Global Sustainability,
   University of Oslo. — 23 jurisdictions, 2015–2024; charter cities +2.3 pp
   GDP growth over host regions; elite capture; local voice marginalised.
3. **Bennett, A., Vander Vos, P., Le, D. V., & Belenkiy, M. (2026).** *Concave
   is the New Linear: The Impossibility of Anti-Plutocratic DAO Governance.*
   AFT 2026; arXiv:2605.18990. — Sybil amplification 1,172×–4,039× (QV),
   >229,000× (steeper power rules); Uniswap $300M vote for ≈$75K; optimal
   concave strategy asymptotically linear.
4. **Balietti, S., Saggese, P., & Strohmaier, M. (2026).** *Voting Biases in
   Decentralized Autonomous Organization (DAO) Governance.* arXiv:2607.09435v2.
   — 127,281 proposals, ~51M votes on Snapshot, 2020–2023; author-selected
   +58.8 pp, approving +27.1 pp, first-listed +7.7 pp.
5. **Baldwin, E., et al. (2024).** *Empirical research on polycentric
   governance: Critical gaps and a framework for studying long-term change.*
   Policy Studies Journal, 52(2). doi:10.1111/psj.12518. — the empirical record
   cannot yet attribute outcomes to polycentricity; long-run study missing.
6. **South, T., Marro, S., Hardjono, T., Mahari, R., Whitney, C. D., Greenwood,
   D., Chan, A., & Pentland, A. (2025).** *Authenticated Delegation and
   Authorized AI Agents.* arXiv:2501.09674. — OAuth 2.0 / OIDC extension;
   agent credentials; natural-language permissions → auditable access control.
7. **Ibrahim, A., & Li, Y. (2026).** *Overlaying Governance: A Compositional
   Authorization Framework for Delegation and Scope in Agentic AI.*
   arXiv:2606.03518. — recursive delegation, dynamic scoping, resource-scope
   attenuation, delegation as a contractual term, composable overlay.
8. **Pilet, J.-B., et al. (2023).** *Public support for deliberative citizens'
   assemblies selected through sortition: Evidence from 15 countries.*
   European Journal of Political Research. doi:10.1111/1475-6765.12541.
9. **Guerrero, A. / lottocracy debate (2024).** *Res Publica* 30:145–157,
   doi:10.1007/s11158-023-09589-0 — the epistemic case for sortition and its
   critics.
10. **Journal of Deliberative Democracy (2024).** *Empowered Mini-Publics: A
    Shortcut or Democratically Legitimate?* — legitimacy contest when
    mini-publics acquire power.
11. **Wikipedia, *Próspera*** (accessed 2027-01-02) — ZEDE created by 2013
    constitutional amendment; Honduras Próspera Inc. holds a veto vote in the
    council; population 2,000 (2024); Romer's critique of its ideology.
12. **ICSID Case No. ARB/23/2** — *Honduras Próspera Inc., St. John's Bay
    Development Company LLC, and Próspera Arbitration Center LLC v. Republic of
    Honduras* (CAFTA-DR investment chapter); multiple awards/decisions on file.
13. **U.S. Department of State (2025/2026).** *Report to Congress on United
    States Investment in Próspera ZEDE.* — 2022: National Congress partially
    repealed the 2013 ZEDE legislation; Supreme Court declared it
    unconstitutional.
14. **Polity Atlas, *Próspera (Roatán, Honduras)* / *Network State*** —
    reference entries used for the definitional layer and the "private charter
    jurisdiction" framing.
15. **Srinivasan, B. (2022).** *The Network State.* — the originating text;
    definition used in §2.1.
16. **Romer, P. (2009–).** Charter cities proposal — the originating frame;
    Romer's criticism of Próspera's ideology (via 11).
17. **Hirschman, A. O. (1970).** *Exit, Voice, and Loyalty* — the frame used in
    §2.6 for what does not transfer.
18. **Garrod, J.** *The Real World of Balaji Srinivasan's The Network State*
    (conference paper) — critique of the network state as a form.
19. **“If the news is fake, imagine history”: The network state and the second
    bourgeois revolution**, *Progress in Economic Geography* (2024),
    S2949694224000233 — critical geography reading of the network-state form.
20. **European Journal of Political Research / Eureflect summary** — network
    state experiments in Montenegro and Malaysia remain dependent on host
    countries for basic governance.
21. **AFA (2025/2026).** *Centralized Governance in Decentralized
    Organizations* — systematic documentation of governance centralisation in
    DAOs (abstract only; cited for the centralisation finding, not for
    numbers).
22. **dezeen (2025-12-18).** *Sam Venis documents infrastructure at "political
    experiment" Próspera in Honduras* — field documentation of the built
    environment.
23. **Sovereignty Atlas / Polity Atlas guides** — Próspera cost and
    governance-structure reference (grey literature).
24. **IsonomeLabs internal**: `content/multi-agent/mcp-integration.md` §2.4–2.5
    (annotations unread, 12-field delegation record with 0 grant fields),
    `research/safety-constrained-autonomy.md` (authority as a band, not a
    verdict) — the framework-side referents this topic updates.

---

## 8. Reproduce

This is a survey run — no framework probe. The quantitative claims are all
quoted from the cited papers; the numbers to re-check if a source changes are:

| claim | source | where |
|---|---|---|
| 23 jurisdictions, 2015–2024, +2.3 pp GDP | Miklian 2026 | abstract |
| 1,172×–4,039× QV Sybil amplification, >229,000× power rule | Bennett et al. 2026 | abstract, Table 1 |
| $300M vote for ≈$75K, single-wallet ≈1/259 | Bennett et al. 2026 | abstract |
| 127,281 proposals / ~51M votes, +58.8 / +27.1 / +7.7 pp | Balietti et al. 2026 | abstract, §3 |
| eight design principles | Ostrom 1990 | Table 3, Ecology & Society 9(1):18 |
| ZEDE partial repeal 2022, Supreme Court unconstitutional | U.S. State Dept report | Summary |
| ICSID ARB/23/2 under CAFTA-DR | ICSID | case page / awards |
| 2,000 population (2024), HPI veto vote | Wikipedia Próspera | infobox / Governance |

**Ratings.** Quality 4/5 — the empirical core is strong (three independent
quantitative studies with large samples) but the synthesis is ours and the
charter-city outcome literature is one draft paper. Publishability ★★☆ —
workshop-grade survey; Contribution ◆◆◇ — the transferable claim is the
primitive split (constraint-and-recourse vs transferable quantity) and the
grant shape for DEP-065, both of which are usable without new experiments.
