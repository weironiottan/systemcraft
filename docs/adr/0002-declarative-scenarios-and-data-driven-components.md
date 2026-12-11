# ADR-0002: Declarative scenarios and data-driven components

**Status:** Accepted · **Date:** 2026-12-11

## Context

The product goal is near-unbounded content: ultimately any system design interview problem ("Grokking" scale). Content must be authorable by non-engineers and eventually by the community, without engine changes. Scenario and component authoring are the scaling bottleneck (see ADR-0003 context).

## Decision

1. **Scenarios are pure declarative data** (typed config): traffic phases, SLA, budget, allowed palette, starter graph, hints, narrative. A scenario author writes **no imperative logic**. Validation at load time (runtime schema check); scenarios are versioned artifacts.
2. **Components are data + one pure function.** A `ComponentDef` is metadata (name, icon, cost, ports, tier params) plus a pure `analyze()` implementing its behavioral abstraction (hit rates, capacities, fan-out, queue semantics). New components register in a single registry — no engine edits.
3. **Parameters are discrete tiers**, not free sliders — keeps UI/game balance sane and makes builds cheaply serializable.
4. **Component archetypes over bespoke components** where behavior is shared: a `cache` archetype parameterizes Redis/Memcached/CDN variants; a `store` archetype parameterizes Postgres/Cassandra/S3 within its expressiveness. A new archetype is created only for genuinely novel behavior. Archetypes are the primary lever for content scaling.
5. Anything requiring custom behavior belongs in a ComponentDef, never in a scenario.

## Consequences

- Adding scenario #50 or component #40 touches data files, not engine code; the engine has no per-scenario forks.
- Builds are serializable documents (`BuildGraph`), enabling save/share/replay and later server-side verification (ADR-0003 stage 2) for free.
- **Negative:** declarative purity constrains scenario expressiveness; exotic mechanics (timed chaos events, mid-run user actions) will pressure this rule and must be designed as *engine capabilities driven by scenario data*, not scenario scripts.
- **Negative:** the schema is now a compatibility surface — versioned scenario/engine pairings are required (already encoded as `engineVersion` in the grading function signature).
