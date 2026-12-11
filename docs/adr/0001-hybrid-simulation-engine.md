# ADR-0001: Hybrid simulation — deterministic analytical grading + cosmetic replay

**Status:** Accepted · **Date:** 2026-12-11

## Context

SystemCraft grades player-built architectures against scenario SLAs (p99 latency, availability, dropped requests, budget). The game must feel alive — visible request flow, machines heating up — while producing fair, reproducible results. Full discrete-event simulation is expensive to build and hard to keep deterministic; pure heuristics ("did you place a cache?") are neither credible nor fun. An interactive prototype validated that players read animated traffic and thermal state as the primary feedback channel, and that visual changes never affected outcomes.

## Decision

The engine is a **hybrid of two decoupled halves with a one-way data contract**:

1. **Analyzer (authoritative):** a synchronous, deterministic, pure function. Input: `(BuildGraph, ScenarioDef, engineVersion)` → per-traffic-phase results (per-node utilization, per-edge flow, latency, drops). No randomness, no wall clock, no environment state. Demand propagation: topological traversal, even split across fan-out, per-component pure `analyze()` semantics (caches consume demand; queues use ingest/drain/buffer semantics).
2. **Replay (cosmetic):** a render-loop layer that *derives* animation entirely from analyzer output — packet spawn rate/velocity, flow-current intensity, thermal ramp (heat eases toward utilization at 0.55 heat / 0.9 cooling rates), overload FX. Randomness exists only here, for jitter.

The invariant: **grading never reads from the replay layer; replay never mutates analyzer results.** Animation fidelity can change freely (clamps, FX, packets vs. dashes) with zero grading impact.

## Consequences

- Identical builds always receive identical grades — prerequisite for fairness, testing, and future server-side verification.
- Grading is instant (<10ms for realistic graphs), enabling "blueprint-preview" UX.
- **Positive:** a true discrete-event engine can later replace or augment the analyzer *behind the same interface* (proposed as `analyze()` + optional `simulate()` twin) without touching scenarios, components, or UI.
- **Negative:** the analysis is approximate; every formula must be defensible in a tooltip. Perceived realism is a balance-tuning task, not a physics achievement.
- Testing: analyzer and grader are pure-function unit-testable against scenario fixtures; replay is tested visually against the reference sketch.
