# SystemCraft

> **Learn system design by building systems — not by reading about them.**

SystemCraft is a browser game where you solve classic system design interview problems (URL shortener, news feed, chat, video streaming…) by *building* the architecture: drag components onto a canvas, wire load balancers to caches to databases, then press **RUN TRAFFIC** and watch animated requests flow through your topology while machines heat up under load. Pass criteria come straight from real interviews — p99 latency, availability, dropped requests, and a monthly cost budget.

Think **Factorio for distributed systems**: components are machines with capacities and costs, scenarios are recipes with SLAs, and the joy is in the ratios, the bottlenecks, and the moment your database saturates and requests start dropping during the viral spike.

**Status: design-complete, pre-build.** The engine, platform, and frontend architecture are fully specified (see [Docs](#docs) below); a working single-file prototype validated the core gameplay loop. The current SvelteKit scaffold in this repo predates the design phase and will be replaced by the Vite + React app skeleton (ADR-0009) as the first build task.

---

## How it plays

1. **Pick a scenario** — e.g. *URL Shortener*: "100M redirects/day, 10:1 read:write, p99 < 50ms during peak."
2. **Build** — drag machines (Load Balancer, Redis, PostgreSQL, Message Queue, CDN, Blob Store) from the palette and wire their ports. Tune tiers and replica counts in the inspector, all against a live cost budget.
3. **Run traffic** — phased waves (steady → peak → spike) hit your build. Requests animate down the wires, caches visibly absorb hits before they reach the database, nodes glow from green to red as they heat up, and overloaded machines shake, spark, and drop requests.
4. **Get graded** — a deterministic engine scores your architecture against the scenario's SLA and budget: pass/fail criteria, 1–3 stars, and a failure narrative that traces your bottleneck ("PostgreSQL ran at 132% — reads are spilling through from Redis misses during the spike").
5. **Iterate** — resize the cache, add a replica, wire in the queue, re-run. The failure spectacle *is* the teaching moment.

## Design principles

- **Grading is a pure function** — `(BuildGraph, ScenarioDef, engineVersion) → GradeReport`. Deterministic, instant, testable, and — later — verifiable server-side. Visuals *read* results; they can never influence them.
- **Everything is data** — scenarios are declarative config, components are metadata + one pure `analyze()` function. New scenarios and machines are data files, not engine code.
- **Static-first infrastructure** — the client runs the whole game; the platform grows a backend only when product demand earns one (ADR-0003).

## Docs

| Doc | What it covers |
|---|---|
| [Design document](docs/design.md) | Full game/engine/UI design, incl. what the working prototype validated |
| [Frontend module architecture](docs/frontend-module-architecture.md) | Layer diagram, run-time data flow, canvas adapter, store topology, file tree |
| [ADR-0001](docs/adr/0001-hybrid-simulation-engine.md) | Hybrid engine: deterministic analytical grading + cosmetic replay |
| [ADR-0002](docs/adr/0002-declarative-scenarios-and-data-driven-components.md) | Declarative scenarios & data-driven components (archetypes) |
| [ADR-0003](docs/adr/0003-gcp-staged-platform.md) | GCP staged platform: static-first, managed auth, serverless API |
| [ADR-0009](docs/adr/0009-frontend-stack-react.md) | Frontend stack: React + React Flow + Tailwind + Zustand, and why |
| [Reference sketch](docs/handoff/reference-sketch.html) | Single-file playable prototype — the executable spec for the interaction model, FX, and grading loop |

## Tech stack (decided)

- **App:** Vite + React + TypeScript, React Flow (`@xyflow/react`) behind a canvas adapter, Tailwind CSS 4, Zustand (+ snapshot undo on the build store), Vitest
- **Engine:** framework-agnostic TypeScript workspace packages — `engine`, `catalog`, `scenarios` — zero React deps, unit-testable headless
- **Platform (staged):** Firebase Hosting (static SPA) → Firebase Auth + Cloud Run + Cloud SQL Postgres (sync) → server-authoritative grading → community packs. All on GCP; each stage gated on product need.

## Roadmap

1. **M1 — Engine skeleton:** types, registry, validation, URL-shortener scenario, component `analyze()` implementations, grader — headless, test-first
2. **M2 — Canvas + build loop:** palette, drag/place, port wiring with cycle rejection, params, camera
3. **M3 — The moment of magic:** run → grade overlay → animated replay (flow current, thermal ramp, overload FX)
4. **M4 — Juice & correctness polish:** stars, persistence, learn pages, failure narratives, a11y
5. **M5 — Scenario #2 (News Feed):** proves the declarative format earns its keep — zero engine changes

## License

See [LICENSE](LICENSE).
