# Simulation Software for Agentic Robotics

**Research Date**: 2026-06-16
**Category**: robotics
**Corresponding Direction**: 3.2
**Status**: Draft — needs follow-up on Isaac Sim 5 updates and MuJoCo 3.2 multi-agent

---

## Executive Summary

Simulation is the bottleneck and the accelerant for agentic robotics. A robot that cannot practice in simulation must learn in the real world — an expensive and dangerous proposition. The ecosystem divides between **MuJoCo** (lightweight, open, great for control) and **NVIDIA Isaac Sim** / **Omniverse** (high-fidelity, GPU-accelerated, designed for ML at scale). A third camp — **SAPIEN**, **PyBullet**, and emerging physics engines like **Brax** / **2x2** (Google DeepMind) — targets the mid-market: fast enough for RL, accurate enough for sim-to-real.

For IsonomeLabs, the strategic choice is not "which simulator" but **which simulator stack layers are ours to own** versus rent from NVIDIA.

---

## 1. Landscape Map

| Engine | Fidelity | Speed | Open | Multi-Agent | ROS2 | Best For |
|--------|----------|-------|------|-------------|------|----------|
| MuJoCo 3.x | ★★★ | ★★★★★ | Yes | Manual | Via mujoco_ros | Control policies, fast RL |
| Isaac Sim 5 (Omniverse) | ★★★★★ | ★★★★ | Binary | Native | Native | Photoreal sim-to-real, fleet ops |
| SAPIEN 2 | ★★★★ | ★★★★ | Yes | Manual | Via bridge | Part manipulation, PartNet |
| PyBullet | ★★★ | ★★★ | Yes | Partial | Via ROS2 bridge | Prototyping, education |
| Brax (JAX) | ★★★ | ★★★★★★ | Yes | No | No | Massive-parallel RL |
| Genesis (2024) | ★★★★ | ★★★★★ | Yes | Yes | Planned | Differentiable physics, rendering |

---

## 2. Multi-Agent Simulation — The Unsolved Problem

All major simulators are designed around **one robot, one scene**. Agentic robotics requires **many agents, shared environment, distributed cognition**. Current approaches graft multi-agent on top with custom orchestration. Key gaps identified.

### 2.1 Synchronization Primitives
- MuJoCo and Isaac Sim both run on a single simulation time step. Adding N agents means either:
  - (a) sequential execution (slow)
  - (b) parallel scenes with no interaction (no shared state)
  - (c) custom C++/CUDA extensions (fragile, unmaintained)
- **Research gap**: A standard "multi-agent scene graph" that allows agents to subscribe to overlapping sub-scenes, with conflict resolution on shared objects.

### 2.2 Communication & Consensus in Sim
- Real agent swarms use ad-hoc radio / mesh. Simulator communication is either:
  - Perfect (ROS2 topic, zero latency) — unrealistic
  - Hard-disabled — no learning of fault tolerance
- **Research gap**: A configurable comms layer that drops packets, introduces latency, and models bandwidth contention. This is where network science and robotics meet.

### 2.3 Emergent Behaviors at Scale
- Google X / Intrinsic have published on 1000+ robot data collection. The simulation side lags.
- **Observation**: Simulation fidelity matters less than **diversity of scenarios** for generalization. Randomized scene generation (domain randomization on steroids) may be higher-ROI than chasing photorealism.

---

## 3. Sim-to-Real Stratification

| Strategy | Mechanism | When It Works |
|----------|-----------|---------------|
| Domain Randomization (DR) | Randomize physics/rendering params | High-dynamics tasks, abundant compute |
| System Identification | Fit sim params from real data | Low-dynamics, structured environments |
| Adaptation Modules | Learn g(sim→real) mapping | Transfer learning scenarios |
| RetinaGAN-style | GAN-based image translation | Vision-heavy, texture-critical |
| Differentiable Physics | Genesis, DiffTaCo | Gradient-based sim optimization |

- **Key finding**: Kernel auto-calibration (direction 3.3) sits at the intersection of System Identification + Differentiable Physics. Genesis's differentiable physics are a promising substrate for automated calibration.

---

## 4. IsonomeLabs — Strategic Fit

### 4.1 What We Should Build
1. **Sim Orchestration DSL**: A declarative format (YAML / TOML) to declare:
   - N agents, each with a policy endpoint
   - Shared environment assets
   - Communication topology (latency, drop rate)
   - Exit conditions + success metrics
2. **Scenario Generator API**: Python API to programmatically generate and register training scenarios, enabling automated curriculum learning.
3. **Bridge to Isonome Equilibrium**: Each agent's `EquilibriumEngine` state (tensions, saturations, as found in the framework) should be exposed as a simulation sensor. This lets the simulator observe the *cognitive* state of agents, not just their physical state.

### 4.2 What We Should Rent
- Rendering and physics: MuJoCo (control) or Isaac Sim (vision).
- Cloud orchestration: Kubernetes + Ray for multi-node simulation clusters.

### 4.3 Open Questions
- Should the simulator be real-time or step-driven? Real-time is necessary for human-in-the-loop / teleop. Step-driven is faster for RL.
- How do we version simulation scenarios alongside code? (Same problem as schema evolution — direction 2.5). Recommendation: git-tracked scenario configs, with content-addressed asset (USD / URDF) storage.

---

## 5. Next Steps

1. **Prototype**: Stand up a minimal multi-agent MuJoCo scene with 2 agents, shared object, and a simple consensus task (cooperative lift).
2. **Benchmark**: Compare MuJoCo (CPU), Brax (JAX/GPU), and Genesis for throughput on identical control tasks. Report sim-steps/second/agent.
3. **Integration**: Connect an EquilibriumEngine instance as a virtual sensor in MuJoCo, proving the cross-layer bridge.
4. **Direction 3.3 dependency — RESOLVED 2026-12-31**: kernel auto-calibration research is in
   `content/robotics/kernel-auto-calibration-sim-to-real.md` (sampling-based CMA-ES vs
   differentiable Sys-ID, excitation design, posterior-based offline ADR, the structural
   ceiling). Plug-in point for the 4.1/4.2 build: a `CalibrationKernel` (posterior + support +
   rank/drift guards) as described in §7 of that doc; §8 gives the reporting protocol.

---

## References

- MuJoCo 3.2 Release Notes (DeepMind, 2025)
- NVIDIA Isaac Sim 5.0 Documentation (NVIDIA, 2025)
- Genesis: A Generative Physics Engine for General-Purpose Robotics (2024) — genesis-embodied-ai.github.io
- Brax: A Physics Engine for Large Scale Rigid Body Simulation (Freeman et al., 2021)
- System Identification and Sim-to-Real Transfer via Differentiable Physics (DiffTaCo line of work, 2022–2024)
- Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World (Tobin et al., 2017)
