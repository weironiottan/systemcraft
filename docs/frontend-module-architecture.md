# Frontend Module Architecture

Stack per ADR-0009: Vite + React + TypeScript, React Flow behind a canvas adapter, Tailwind 4, Zustand, Vitest. Colors in the diagrams below: **purple = app module, green = framework-agnostic engine, amber = FX/replay**.

## 1 · Layered module map — who sits on whom

Strict downward dependency rule: a layer may only import from layers below it. The engine (green) never imports React. The FX layer (amber) talks to the DOM directly and reads engine output only — it is the only module allowed to bypass React's render for per-frame updates.

```
┌─────────────────────────────────────────────────────────────────┐
│ ROUTES / SCREENS                                                │
│   ScenarioSelect (/) · PlayScreen (/play/[slug]) · LearnScreen  │
├─────────────────────────────────────────────────────────────────┤
│ FEATURE MODULES  (app/src/features)                            │
│   BuildEditor · RunPanel · ReportOverlay · Tuner (dev) · Hud    │
├─────────────────────────────────────────────────────────────────┤
│ CANVAS ADAPTER  (app/src/canvas — the ONLY @xyflow/react site) │
│   CanvasController · MachineNode · PipeEdge                     │
│   InteractionGuard · RefRegistry                                │
├─────────────────────────────────────────────────────────────────┤
│ APP STATE  (Zustand)                                            │
│   buildGraphStore · runStore · uiStore · persist middleware     │
├─────────────────────────────────────────────────────────────────┤
│ FX / REPLAY  (app/src/fx — amber boundary)                      │
│   ReplayLoop · ThermalModel · PacketLayer · EdgeCurrent · FxBus │
├─────────────────────────────────────────────────────────────────┤
│ ENGINE — framework-agnostic TS workspace packages               │
│   @systemcraft/engine · @systemcraft/catalog                   │
│   @systemcraft/scenarios                                        │
└─────────────────────────────────────────────────────────────────┘
```

- Feature modules use the canvas adapter — never React Flow directly.
- Stores call the engine; the engine never knows stores exist.
- The FX layer reads PhaseResults (from runStore) + DOM refs (from RefRegistry) and **writes nothing to state**.

## 2 · Run-time data flow — the ADR-0001 contract, drawn

```
▶ Run button ──▶ validate() ──▶ analyze() ──▶ grade()
(RunPanel        (engine)       (engine,        (engine,
 dispatches       DAG check,     per-phase       PhaseResults
 startRun)        entries,       PhaseResult[])  → GradeReport)
   sinks)              │
                       ▼  stored in runStore — single source of truth
   ┌───────────┬───────────────┬───────────────┬──────────────────┐
   ▼           ▼               ▼               ▼                  │
ReportOverlay  Goals panel     HUD readout     ReplayLoop (amber)
reads           live per-       phase RPS,      drives ThermalModel,
GradeReport     criterion       drops counter   PacketLayer, EdgeCurrent,
(verdict,       pass/fail                       FxBus against registered
stars, narrative)                               DOM refs
```

**The wall:** no arrow exists from any consumer back to validate/analyze/grade. Changing packets, clamps, or FX can never change a verdict. This diagram is the review checklist: if a PR adds data flowing backwards across the wall, it violates ADR-0001.

## 3 · Canvas adapter internals — React Flow containment

Everything @xyflow/react touches lives inside one directory. The adapter translates bidirectionally: React Flow events → store actions; store state → React Flow props. The FX layer attaches via the RefRegistry without involving React re-renders.

- **`<CanvasController />`** — mounts ReactFlow with `nodeTypes`/`edgeTypes`; `isValidConnection` → cycle rejection (design doc §2.3); `onConnect` → `buildGraph.addEdge`; node/edge change events → store sync.
- **`<MachineNode />`** (per category) — icon, name, subtitle, util bar (ticks at 70/100), buffer bar (queue), heat halo, overload badge, ports with data-id, delete button. Registers/unregisters its DOM ref in **RefRegistry** on mount/unmount.
- **`<PipeEdge />`** — three stacked SVG strokes: pipe (static) / core (width ∝ rps) / dash current (animated). Throughput label pill. Stable edge DOM ids exposed for PacketLayer path lookups (`getPointAtLength`).

Adapter seams pay off twice: (1) if React Flow is ever replaced, only `canvas/` changes (ADR-0009); (2) per-frame heat/packet math never triggers React reconciliation — the profiler-proof split the reference sketch validated.

## 4 · Zustand store topology

**Writers → stores**
- BuildEditor → `buildGraphStore`: place/remove nodes, add/remove edges, set params. Every mutation keeps the store a serializable BuildGraph (save/share = `JSON.stringify`).
- RunPanel → `runStore`: `startRun()` calls engine validate→analyze→grade; `advancePhase()` driven by the phase timer.
- Tuner (dev) → scenario overrides in memory; never persisted.
- persist middleware → localStorage: progress `{slug: {stars, bestCost}}` + per-scenario autosave of buildGraphStore.

**Stores → readers**
- `buildGraphStore` → CanvasController (nodes/edges props), Hud (budget = Σ costs), runStore.startRun input.
- `runStore` → Goals/HUD/Report/FX: current phase result (goals, readout), GradeReport (overlay), full PhaseResults (ReplayLoop).
- `uiStore` → everyone: selection, camera intent, overlay visibility, dev flags. Selection drives Inspector contents.

**Slice rule:** stores don't call each other; orchestration (`startRun`) lives in runStore's action calling the engine directly. Cross-store reads happen in components via selectors, not store-to-store imports.

## 5 · Resulting file tree (app workspace)

```
app/src/
├── routes/                  // react-router
│   ├── ScenarioSelect.tsx
│   ├── play/[slug]/PlayScreen.tsx
│   └── learn/[slug]/LearnScreen.tsx
├── features/                // purple layer
│   ├── build-editor/    (Palette, Inspector, index)
│   ├── run-panel/       (RunControls, PhaseTimeline, GoalsPanel)
│   ├── report-overlay/
│   ├── hud/             (BudgetTicker, PhaseReadout, Toasts)
│   └── tuner/           // dev flag: import.meta.env.DEV
├── canvas/                  // ONLY @xyflow/react import site
│   ├── CanvasController.tsx
│   ├── MachineNode.tsx
│   ├── PipeEdge.tsx
│   ├── InteractionGuard.ts
│   └── RefRegistry.ts
├── fx/                      // amber layer
│   ├── ReplayLoop.ts
│   ├── ThermalModel.ts
│   ├── PacketLayer.ts
│   ├── EdgeCurrent.ts
│   └── FxBus.ts
├── state/
│   ├── buildGraphStore.ts   // + snapshot undo history (ADR-0009)
│   ├── runStore.ts
│   ├── uiStore.ts
│   └── persist.ts
└── engine/                  // thin re-export of @systemcraft/* packages

packages/engine · packages/catalog · packages/scenarios
   ← pnpm workspace, framework-agnostic, Vitest-covered
```

## Review gates encoded in this architecture

1. No file under `routes/` or `features/` may import `@xyflow/react` — enforce with ESLint `no-restricted-imports`.
2. Nothing under `fx/` may import Zustand or call store setters — reads via subscription only.
3. `packages/*` must build with zero React in the dependency graph.
4. Engine calls accept `(BuildGraph, ScenarioDef, engineVersion)` and return plain data — no DOM, no clock, no `Math.random` (that lives in `fx/` only).
