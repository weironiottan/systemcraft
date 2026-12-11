# SystemCraft — Design Document

**Status:** Draft v2.1 (prototype-validated; stack terminology updated for ADR-0009) · **Repo:** `weironiottan/systemcraft`
**Stack:** Vite + React + TypeScript, React Flow (`@xyflow/react`) behind a canvas adapter, Tailwind CSS 4, Zustand, Vitest

> **Changelog:** v2 folded in findings from the working prototype (single-file HTML sketch): core loop validated, thermal/flow FX specified, queue semantics promoted, wiring rules formalized, scenario tuner adopted. v2.1 updates stack references after the ADR-0009 switch (Svelte → React); all design behavior is unchanged.

---

## 0. What the prototype taught us (evidence, not theory)

We built a throwaway single-file prototype implementing the run→analyze→grade loop with a fixed graph, then iterated it into a build-mode version (drag parts in, wire ports, pan/zoom, queue, tuning panel). Findings that now bind the design:

1. **The loop is the game.** Watching the traffic wave hit, hunting the red glow, tuning, re-running — produces the intended Factorio-grade engagement *in a crude prototype*. The physics-visibility layer (heat, flow, drops) is not decoration; it carries the entire teaching payload.
2. **The "visuals read, never influence" contract held up perfectly.** Grading stayed deterministic while we radically changed animation intensity and FX — zero grading regressions during visual iteration. Locks in as ADR-0001.
3. **Thermal ramp is the right heat model.** Instant red-on-overload felt fake; nodes that *warm up slower than they cool down* (≈0.55 heat rate vs 0.9 cooling rate toward the utilization target) read as physical machines and buy dramatic tension during a phase ramp. Constant adopted: `heat += (target − heat) × min(1, rate × dt)` with those rates.
4. **Escalation needs three named stages**, not two: idle → **HEATING UP** (>65% util, amber) → **CRITICAL HEAT** (>85%, deep amber/red) → **OVERLOADED ⛔** (≥100%, red pulse + shake + sparks + "✗ dropped" ghosts). Named stages are copyable, teachable, and give QA/UX a vocabulary.
5. **Cache demand-consumption is legible as hell.** When Redis absorbs hits, the edge to Postgres visibly thins (edge label drops to the k/s range). Players interpret it instantly. This is the flagship "aha" mechanic — protect it in every component's design.
6. **A generic topological analyzer is not optional.** The hardcoded-chain version of the prototype broke the moment the graph became editable. The final analyzer — Kahn topological sort, even split across fan-out, per-category pure semantics — is small (≈60 lines) and handled arbitrary player-built topologies fine. V1 ships with this, not with special-cased graphs.
7. **Cycle prevention must live at wire-time, not run-time.** Rejecting a wire that would create a cycle *as the player drags it* (graph reachability check) felt helpful; catching a cyclic graph only at RUN with an error toast felt like a bug. Wire-time rejection, with the async-component exception deferred (§10).
8. **Players need a starter graph.** A blank canvas at scenario start felt like work, not play. Pre-loading the "naive" build (client→LB→DB, no cache) that *fails dramatically* on the spike is better than an empty palette: it gives an immediate, satisfying first run and plants the lesson.
9. **A queue is worth an entire scenario by itself.** The buffer-fill visualization (blue bar filling during the spike, then draining) made burst absorption visceral. Queue mechanics deserve first-class analyzer semantics (§3.5) rather than fan-through.
10. **In-browser scenario tuning is a designer's tool, not a player feature.** The ⚙️ Tune panel (phase RPS sliders, SLA knob, budget knob) turned out to be most valuable for *playtesting difficulty* — scenario numbers were tuned in 30 seconds that would have taken a rebuild cycle. Ship the panel behind a dev/debug flag; scenario authors and future level designers will live in it.
11. **Scope warning from the prototype process:** complexity grows fast. The "sketch" nearly doubled its budget just adding build mode + queue + tuning. This is precisely why the milestone ordering in §11 exists — never add a second scenario (M5) before the first one is polished (M4).

---

## 1. Vision

SystemCraft is a browser game where players **build** distributed systems rather than read about them. Instead of memorizing "when to use a cache," you place a load balancer, wire a Redis node in front of your database, watch animated request packets flow through the topology, and see whether your architecture survives a Black-Friday traffic wave — p99 latency, cost budget, and all.

The Factorio DNA: components are *machines* with capacities and costs; scenarios are *recipes* with pass criteria; the joy is in the ratios, the bottlenecks, and the moment the belt jams (here: the DB saturates and requests start dropping).

### Goals (v1)

- A playable vertical slice: **1 scenario (URL shortener)**, fully gradeable, with animated request flow, heat, and a working build/edit loop. *(The prototype has de-risked every one of these pieces individually.)*
- Component + scenario models designed from day one to support **many scenarios and community packs** without engine changes.
- Deterministic, fast "run" — grading must feel instant, like pressing a Factorio blueprint preview.

### Non-goals (v1)

- Real discrete-event queuing simulation (designed-for upgrade, not built now — see §10).
- Multiplayer, accounts, backend persistence. Progress = localStorage.
- Mobile-first UI. Desktop-first canvas experience.
- Physically accurate infra modeling (we model *behavioral* abstractions: hit rates, fan-out, capacities).

---

## 2. Core domain model

Three data domains, all plain serializable objects: **components**, **graphs**, and **scenarios**.

### 2.1 Components

A component is **data + one pure function**. Adding "Kafka" later means adding a definition, not engine code.

```ts
// engine/types.ts

/** How a component treats incoming demand. Determines analyzer traversal. */
type DemandKind = "read" | "write" | "subscribe" | "stream";

interface Port {
  id: string;              // "in", "db-shard-0"...
  kind: DemandKind;
}

/** Parameters are discrete tiers, not free sliders — keeps UI/game balance sane. */
interface ParamSpec {
  id: string;               // "tier" | "hitRate" | "replicas"
  label: string;
  tiers: ParamTier[];       // ordered, ascending
}
interface ParamTier {
  value: number | string;
  label: string;
  costMultiplier: number;   // scales baseCost
  effects: Record<string, number>;  // param-specific: { capacity: 5000 }, { hitRate: 0.8 } ...
}

interface ComponentDef {
  id: string;               // "redis-cache"
  name: string;
  icon: string;              // emoji/svg key — UI palette
  category: "edge" | "compute" | "storage" | "async" | "observability";
  baseCost: number;          // abstract $/mo for budget mechanic
  inputs: Port[];
  outputs: Port[];
  params: ParamSpec[];

  /**
   * The analytical brain of the component. Pure, deterministic, synchronous.
   * Given inflow on each input + resolved params, returns outflow per output,
   * added latency, utilization, and error rate. No math library needed in v1.
   */
  analyze(input: ComponentAnalyzeInput): ComponentAnalyzeOutput;
}

interface ComponentAnalyzeInput {
  inflows: Record<string, Inflow>;   // per input port: { rps, latencySoFar, kind }
  params: ResolvedParams;            // tier effects merged into one map
  scenario: ScenarioEnv;            // traffic phase context, constants (if needed)
}

interface ComponentAnalyzeOutput {
  outflows: Record<string, Outflow[]>;  // per output port: { rps, latencySoFar, kind }
  nodeStats: {
    utilization: number;    // 0..n;  >1 means saturation
    errorRate: number;      // 0..1; >0 triggers SLA/availability penalties
    latencyAddedMs: number;
    queueDepth: number;     // visual hint; informational in v1
  };
}
```

**Key decision — capacities, not servers.** A component's tier gives it a `capacity` (requests/sec it can serve). Utilization = inflow/capacity. This one number drives both grading (utilization > 1 ⇒ errors) and visuals (node heat color, smoke/flashing at >0.9).

**Routing semantics.** When a component has multiple outgoing edges from one output port, demand **splits evenly** in v1 (round-robin assumption). Per-edge weights remain an open question (§10) — they'd be a parameter on the *edge*, not the node.

### 2.2 Graph (player state)

The player's build is stored as a graph-library-compatible document — savable/loadable/sharable verbatim:

```ts
interface BuildGraph {
  nodes: Array<{ id: string; type: ComponentId; position: {x,y};
                params: Record<string, TierIndex>; label?: string }>;
  edges: Array<{ id: string; source: string; sourceHandle: string;
                 target: string; targetHandle: string }>;
}
```

### 2.3 Editing & wiring rules *(validated in prototype, formalized here)*

- **Placement:** drag from palette onto canvas (dnd); component arrives with default params; budget ticks live.
- **Wiring:** drag from an output port dot to an input port dot. **Rejected at wire-time if it would create a cycle** (reachability check over existing edges) — the wire simply doesn't latch, optionally with a subtle "blocked" wiggle. Async-cycle carve-out is deferred (§10); v1 graphs are DAGs.
- **Selection & mutation:** click selects (node or edge); Delete key or ✕ removes. Removing a node cascades to its edges.
- **Camera:** drag empty space to pan, wheel to zoom. Replay packets, halos and labels live in world space and scale with the camera.
- **Inspector params:** tier/replica changes recalc budget and subtitle immediately, no re-run needed.

### 2.4 Scenarios

Scenarios are **declarative config** — an author never writes imperative logic, only data. Anything needing custom behavior belongs in a ComponentDef.

```ts
interface Scenario {
  slug: string;                 // "url-shortener"
  title: string;
  blurb: string;                // the "interview prompt" narrative
  difficulty: 1..5;
  componentsAllowed: ComponentId[];   // subset visible in the palette
  entryPoints: Array<{ node: ComponentId; inputPort: string }>;   // fixed source nodes placed by scenario
  trafficPhases: TrafficPhase[];
  sla: Sla;
  budget: number;               // total monthly $ ceiling
  starterGraph?: BuildGraph;    // STRONGLY recommended — see §0.8
  hints: Hint[];                // gated reveals ("show hint" costs stars)
}

interface TrafficPhase {
  label: string;               // "Steady state", "Morning rush"
  durationSec: number;          // virtual seconds, drives animation
  rps: number;                  // arrival rate this phase
  readWriteRatio?: number;     // 0.9 => 90% reads
  payloadKB?: number;           // affects bandwidth-y scenarios (video)
}

interface Sla {
  p99LatencyMs: number;
  availabilityPercent: number;   // 99.9 => errors ≤ 0.1%
  droppedRequests: number;       // usually 0
  custom?: SlaCriterion[];       // e.g. "cache hit rate ≥ 60%" — data-defined
}
```

**Starter graphs.** Per prototype finding §0.8: a scenario should open on a pre-placed **intentionally naive** build that fails dramatically on the hardest phase. First-run experience = press RUN, watch it break, understand the scenario's pain. Empty-canvas starts are reserved for later difficulty tiers.

---

## 3. Simulation engine (hybrid)

Two cooperating halves with a strict contract between them:

```
┌───────────────────────────────────────────────┐
│  RUN (player presses ▶)                       │
│                                               │
│  1. VALIDATE  graph against scenario          │
│  2. ANALYZE   per traffic phase (deterministic,│
│              synchronous, <10ms target)       │
│  3. GRADE     analyze vs SLA + budget         │
│  4. REPLAY    tick loop animates packets      │
│              derived *entirely* from results   │
└───────────────────────────────────────────────┘
```

### 3.1 Analyzer (the truth) — generic graph traversal

Deterministic traversal over the *player's* graph (this is the prototype's final analyzer, formalized):

1. **Validate**: entry points present and connected; sinks exist (writes must terminate somewhere); graph is a DAG (wire-time prevention should guarantee this; run-time check is a safety net).
2. **Traversal**: Kahn topological order from entry points. Each visited node runs `component.analyze()`. Demand propagates edge by edge; **fan-out splits evenly** across a node's outgoing edges.
3. **Per-phase results**: `PhaseResult { perNode: Record<NodeId, NodeStats>, perEdge: Record<EdgeId, EdgeFlow>, totals }` where `EdgeFlow = { rps, avgLatencyMs, kind }`.

### 3.2 Latency & saturation model (deliberately simple)

- `p99 latency ≈ Σ(latencyAddedMs along path) × phaseSaturationPenalty`
- Saturation penalty: utilization `u` → multiplier `1/(1−u)` capped; `u ≥ 1` ⇒ node emits `errorRate = (u−1)/u` (dropping excess) and latency contribution explodes → guaranteed SLA fail. Simple, legible, tunable per component.
- Availability: `100 × (1 − weightedAvg(errorRate))`.

No stochastic elements in grading. Randomness exists **only** in replay (packet jitter). Identical builds always get identical grades — essential for fairness, leaderboards, and testing. *(Prototype note: the visual layer was rewritten twice with zero grade-relevant impact — the contract does its job.)*

### 3.3 Replay tick loop (cosmetic theater)

A rAF-driven loop that **reads** PhaseResults and manufactures the visual. Spec below is what the prototype validated; treat these as defaults, all tunable:

**Traffic flow**
- Each edge has three strokes: outer pipe (static, dark), core line (thickness ∝ throughput), and **flow current** (animated dash marching along the path; speed & opacity ∝ edge RPS). This was the single most-read load signal in the prototype.
- Throughput label on each edge (`12.4k/s`), pill-backed, colored red when the downstream node is saturated.
- Packets (sprite dots) spawn at a rate ∝ edge RPS (log-clamped so 35k RPS doesn't melt the browser); tinted **green** (reads), **orange** (writes), **red** (heading into a saturated node — fade/desaturate mid-flight as they "die").
- Caps: ~20 concurrent sprites per edge, ~400 total; degrade to dash-current-only when exceeded.

**Thermal / overload model**
- Each node carries a smoothed `heat` value easing toward its utilization: `heat += (util − heat) × min(1, rate × dt)`, **heating rate 0.55, cooling rate 0.9** (heats slower than it cools — machines, not lasers).
- Escalation states drive copy + FX, all derived from `heat`:
  - `> 65%` — **HEATING UP**: amber label under node, halo brightens (green→amber→red gradient by hue `150 − min(1,heat)×150`).
  - `> 85%` — **⚠ CRITICAL HEAT**: deeper red label.
  - `≥ 100%` — **OVERLOADED ⛔**: badge, border red, shake animation, halo full-blast, sparks fly off the node, **"✗ dropped" ghosts** rise from it as requests are shed.
- Utilization bar per node with tick marks at 70%/100%.

**FX vocabulary** (cheap CSS/SVG, no particle engine): spark particles, dropped-ghosts, queue-buffer bar (§3.5), pass overlay with confetti. Reusable and themeable, not bespoke per component.

### 3.4 Grader

```ts
interface GradeReport {
  passed: boolean;
  criteria: Array<{ id: string; label: string; value: number;
                    threshold: number; passed: boolean; severity: "fail"|"warn"|"pass" }>;
  stars: 0..3;            // 1 = passed, 2 = passed under budget·0.75, 3 = + all optional criteria
  failureNarrative: string[];   // "Redis node at 132% — reads are spilling
                                 // through to Postgres at 4k RPS."
  bottleneckChain: NodeId[];     // "trace the jam" teaching moment
}
```

`failureNarrative` and `bottleneckChain` are the pedagogical payoff. Prototype finding: even the *generic* narrative ("follow the red glow — that's the machine that can't keep up") landed well; per-component failure templates will land even better (M4 polish work).

### 3.5 Queue semantics (promoted from prototype)

The Message Queue is not fan-through. Per phase it is evaluated with **ingest/drain/buffer** semantics:

- `ingestCap` (e.g. 30k/s) — arrival above this is dropped immediately.
- `drainCap` (e.g. 8k/s) — the steady rate it can emit downstream; `outflow = min(inflow, drainCap)`.
- `excess = inflow − drainCap` accumulates into the **buffer** over the phase's virtual duration: `fill = excess × durationSec`.
- `bufCapacity` (e.g. 12k requests) — once the buffer fills, further excess becomes `dropped`.
- Latency contribution grows with backlog pressure (`+ up to 25ms × min(1, excess/drainCap)`).
- Visual: a **blue buffer bar** overlaying the node's utilization bar, filling during spike phases and draining after — the single most instructive animation in the prototype. Generic async components in v1 use this same contract (`ingest`, `drain`, `bufCapacity` in their tier effects); richer event-time semantics stay deferred (§10).

---

## 4. v1 Component catalog (6 machines)

| Component | Category | Params | Behavioral sketch |
|---|---|---|---|
| **Load Balancer** | edge | tier (capacity) | splits inflow evenly; ~1ms; upstream health check: a dead backend gets 0 traffic |
| **Redis Cache** | storage | tier (capacity, hitRate 60→95%) | consumes `hitRate` fraction of reads; rest flow onward; miss writes trigger write-through demand |
| **PostgreSQL** | storage | tier (capacity), replicas (read fan-out) | reads fan out to replicas; writes hit primary AND every replica |
| **S3 / Blob Store** | storage | tier (bandwidth) | terminal sink for big payloads; bandwidth vs cost tension |
| **Message Queue** | async | tier (ingest, drain, bufCapacity) | §3.5 semantics; absorbs bursts; sustained overflow ⇒ drops |
| **CDN** | edge | tier (cacheHitRate) | like a cache but placed at entry; serves read-heavy demand before it enters the build |

Fixed **Client/Users** source node auto-placed per scenario (entry point, not player-placeable).

Difficult wrinkle (flagged, not solved in v1): **write coherence** — v1 treats writes as simple fan-through with `latencyAddedMs`, and caches ignore writes. The scenario copy notes the simplification honestly.

Prototype tuning values adopted as v1 defaults (placeholder economy, for balance iteration via the tuner): LB $500/40k cap · Redis $400–1000, 15–40k cap, 80–90% hit · PG $550 per replica, 6k cap each · Queue $450, 30k ingest / 8k drain / 12k buffer.

---

## 5. Scenario #1: URL Shortener (design)

The canonical interview question, tuned to teach cache-first thinking.

- **Narrative**: "Bit.ly clone. 100M redirects/day, 10:1 read:write. p99 < 50ms during peak."
- **Traffic**: Steady 8k RPS (90% reads) → Peak 20k → 🔥 Viral spike 35k RPS. *(Numbers currently playtested good in the prototype: default naive build fails at the spike for the right reasons, and cache upsizing flips it to a pass.)*
- **Palette**: LB, Redis, Postgres, Queue, CDN, Blob — full palette available; scenario #1 is tutorial-adjacent.
- **Budget**: forces solving the spike with cache sizing, not infinite replicas.
- **Traps that teach**: connecting users straight to Postgres passes early phases, dies gloriously in the spike — and the player *watches* the packets pile up. Failure spectacle = core teaching mechanism.
- **Stars**: 1 pass SLA · 2 pass under 80% budget · 3 pass with stores < 50% peak load (headroom criterion).

### 5.1 Scenario tuner (dev tool, promoted from prototype)

A debug-flagged panel allowing live editing of: per-phase RPS, phase durations, p99 SLA threshold, budget ceiling, palette locks. Consumers: scenario authors and playtesters. Not exposed in normal play. Proven value: difficulty was tuned in-browser in seconds instead of edit-rebuild cycles.

---

## 6. Game UI / screens

```
/                      Scenario select: card grid, stars earned, locked states
/play/[slug]           The game screen
/learn/[slug]          Post-mortem encyclopedia: the "right answer" + concepts,
                       unlocked after first pass
```

**Play screen layout** (desktop-first) — exactly what the prototype implements:

```
┌────────────────────────────────────────────────────────────┐
│ TOPBAR   ⚡ Run ▶  │ Phase timeline │ 💰 $2,340/$4k │ ⚙ Tune │
├──────────┬──────────────────────────────────┬───────────────┤
│ PALETTE  │                                  │ INSPECTOR     │
│ (parts   │        REACT FLOW CANVAS        │ selected node │
│ list,    │   nodes = machines with heat     │ params/tiers, │
│ drag to  │   edges = pipes, animated       │ stats, remove │
│ place)   │   packets travel along edges    ├───────────────┤
│          │                                  │ GOALS panel:  │
│          │                                  │ SLA checklist │
│          │                                  │ live during ▶ │
└──────────┴──────────────────────────────────┴───────────────┘
```

Interaction model per §2.3 (drag-place, port-drag wiring with cycle rejection, pan/zoom, delete). Visual identity: clean diagram nodes inside a game-y shell — budget ticker, phase timeline, stars, run button, pass overlay. Heat hue `hsl(150 − heat×150)` across nodes; purple chrome for selection/accent only; amber for money.

---

## 7. Data flow & state management

No heavyweight state framework. Zustand stores carry it (ADR-0009):

- `buildGraphStore` — nodes, edges, params; always a serializable BuildGraph; snapshot-on-action undo history from day one
- `runStore` — run status, phase index, PhaseResults, GradeReport; `startRun()` orchestrates validate→analyze→grade
- `uiStore` — selection, camera intent, overlay visibility, dev flags
- Persist: `localStorage["systemcraft:progress"]` = `{ [slug]: { stars, bestCost, solvedGraphHash } }` and per-scenario autosaved `BuildGraph`
- Sharing builds later = serialize BuildGraph + scenario slug into a URL hash — free, because state is data from day one
- The canvas adapter bridges stores ↔ React Flow; the FX layer reads run state via subscription and touches the DOM directly for per-frame updates (see `docs/frontend-module-architecture.md` for the full module map and enforcement gates)

Performance posture (updated by prototype learnings): the analyzer is trivially fast even for arbitrary graphs. The real cost center is DOM sprites — the prototype's log-clamped packet spawn rate + caps (~20/edge, ~400 total) kept 60fps on modest hardware with ~10 nodes and full FX; keep those clamps, and make the replay layer skip spawning when the tab is hidden.

**Robustness rule from the prototype:** the rAF loop must be defensive — every DOM stat it touches may not exist yet (pre-run state), and one thrown error kills the whole visual layer silently. Guard clauses throughout the paint path; fail-soft, never fail-dead.

---

## 8. Repository structure

Monorepo layout (pnpm workspaces, per ADR-0003):

```
packages/
  engine/            ComponentDef, Scenario, BuildGraph, RunResult, GradeReport,
                     registry, validate, analyze (topological), grade — zero React deps
  catalog/           component definitions: lb, redis, postgres, queue, cdn, blob
                     (+ archetypes: cache, store, async — per ADR-0002)
  scenarios/         url-shortener.ts + slug registry + runtime validation
app/
  src/
    routes/          ScenarioSelect, play/[slug], learn/[slug]  (react-router)
    features/        build-editor, run-panel, report-overlay, hud, tuner (dev)
    canvas/          CanvasController, MachineNode, PipeEdge, InteractionGuard,
                     RefRegistry — the ONLY @xyflow/react import site
    fx/              ReplayLoop, ThermalModel, PacketLayer, EdgeCurrent, FxBus
    state/           buildGraphStore (+undo), runStore, uiStore, persist
```

The handoff artifact: the single-file prototype (`docs/handoff/reference-sketch.html`) remains the reference implementation of §3.3 and the interaction model — the coding agent ports behavior from it, not from prose alone. The current SvelteKit scaffold at the repo root predates the design phase and is replaced wholesale (ADR-0009).

Testing posture: `analyze`/`grade`/each ComponentDef's `analyze` are pure — the majority of unit tests, written as plain vitest specs against scenario fixtures (no DOM). Replay/UI tested manually in v1, with the prototype as regression oracle (same graph + params ⇒ same visible behaviors).

---

## 9. Risks / design tensions to watch

1. **Model fidelity vs legibility.** Every formula in §3.2 must survive a systems engineer's sniff test while staying explainable in a tooltip. If it needs a footnote to defend, simplify it.
2. **Degenerate solutions.** Players will find cheese (CDN + nothing). Star-3 headroom criteria and budget curves are the anti-cheese levers; scenario authors must playtest until the intended solution is also optimal-ish. *(The §5.1 tuner exists to make this cheap.)*
3. **Async semantics drift.** §3.5 covers v1 queue semantics; websocket hubs and event-time behavior still need real design. The async-cycle carve-out remains the pressure point.
4. **Sprite/DOM perf** — clamps defined in §7; revisit if scenarios exceed ~15 nodes.
5. **Prototype-to-product drift** *(learned the hard way)*: the prototype grew 2× in "just adding" features. Respect the milestone gate: no scenario #2 before #1 is polished.

---

## 10. Deferred decisions → future ADR backlog

Intentionally *not* decided here; each gets an ADR when the time comes:

- **ADR-0004 candidate**: discrete-event engine upgrade path (`analyze()` / `simulate()` twin interface; scenario/component formats unchanged).
- **ADR-0005 candidate**: community scenario/component packs — package shape, sandboxing `analyze()` (serialized JSON manifest? WASM? restricted DSL?), trust model.
- **ADR-0006 candidate**: edge parameters (weighted routing, stickiness) — moves routing semantics from engine default to edge data.
- **ADR-0007 candidate**: write-path realism (write-through vs write-back caches, replication lag as a *fail mode*, consistency criteria in SLAs).
- **ADR-0008 candidate**: async-cycle allowance — which components may participate in graph cycles (websocket hub etc.) and what wire-time validation does about them.

---

## 11. Milestone sketch (post-design-signoff, revised by prototype evidence)

1. **M1 — Engine skeleton**: types + registry + validate + URL shortener scenario data + LB/Redis/Postgres/Queue `analyze()` + grade — all testable headless, no UI. *"The game compiles to facts."* *(The prototype's analyzer is the 60-line reference for this.)*
2. **M2 — Canvas + build loop**: palette, drag/drop, port-wiring with cycle rejection, params, camera; BuildGraph round-trips. *(Interaction model fully specified by prototype §2.3.)*
3. **M3 — The moment of magic**: Run → analysis → grade overlay + replay animation with flow current, thermal ramp, overload FX. *(Proven delightful in crude form already; this milestone is fidelity, not feasibility.)*
4. **M4 — Juice & correctness polish**: stars, persistence, learn pages, per-component failure narratives, keyboard a11y, sprite clamps under load.
5. **M5 — Scenario #2** (News Feed) proving the declarative scenario format earns its keep — adding it touches zero engine code.
