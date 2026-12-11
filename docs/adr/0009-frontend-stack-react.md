# ADR-0009: Frontend stack — React + React Flow, Tailwind-only styling, Zustand state

**Status:** Accepted · **Date:** 2026-12-11 · **Supersedes:** the SvelteKit/`@xyflow/svelte` stack inherited from the original repo scaffold

## Context

The project began on SvelteKit with `@xyflow/svelte` (chosen in the original repo scaffold). Team fluency is not a differentiator — the project will be **built primarily by coding agents**, and the lead's stated top priority is **avoiding dependence on any framework or library at risk of deprecation or stagnant maintenance**. The repo is still an empty scaffold, the engine is framework-agnostic TS (ADR-0001/0002), and the validated interactive prototype uses raw DOM/SVG patterns that port to any framework — so switching cost today is near zero, and strictly increasing over time.

## Decision

**Switch to React.** The stack is:

- **Vite + React + TypeScript** — no Next.js; stage 0 (ADR-0003) is a static SPA, so server machinery is unearned complexity.
- **@xyflow/react (React Flow) for the canvas**, wrapped behind a canvas adapter seam: all graph-library interaction passes through one `app/src/canvas/` layer, so a future renderer change is contained.
- **Tailwind CSS 4 for styling; no component library.** Bespoke game chrome (animated meters, thermal colors, overlays, timeline strips) fights prebuilt widget kits; vendor the rare widget pattern instead. (This also cuts the previous Flowbite-Svelte dependency, which had a rocky Svelte 5 compatibility story.)
- **Zustand for UI state** (see rationale below), with **snapshot-based undo history on the build store from day one**.
- **Vitest** for the pure engine's tests.

### Why React, on the longevity criterion

1. React carries the strongest deprecation insurance in frontend history — its production install base sustains the ecosystem even under worst-case stewardship scenarios.
2. React Flow is xyflow's flagship and commercial funding center, maintained since ~2019; if the vendor ever narrows scope, it is the last product at risk — whereas Svelte Flow is the newest, smallest-community port in the family.
3. Agent-heavy construction favors React decisively: the largest corpus of patterns for exactly our problems (node editors, HUDs, rAF FX loops), meaning fewer hallucinated APIs and more recoverable mistakes.

### Why Zustand (and not Redux Toolkit / Jotai / Context)

The app's state is three medium-sized, document-shaped stores (build graph, run results, UI) whose hottest per-frame updates deliberately live *outside* React in the FX layer. That profile favors the smallest library that solves it:

- **Zustand:** plain serializable state + subscribe — persistence is the official `persist` middleware, stores are usable outside components (the FX layer reads run state), zero providers/boilerplate.
- **Redux Toolkit** — the safe mainstream answer, strongest for time-travel debugging and agent-enforced uniformity; rejected on ceremony for three stores, but revisitable. Undo capability is compensated for by the requirement below.
- **Jotai** — excellent for many small atoms; wrong shape for a handful of documents with cross-document derived views (budget = Σ node costs).
- **Context + useReducer** — fine for UI flags; not a real pub/sub and unusable by non-React consumers.

**Requirement:** the build store ships with **snapshot-on-action undo history** from the first implementation (BuildGraph is small JSON, so snapshots are cheap) — do not retrofit. Mechanical enforcement (ESLint `no-restricted-imports`) replaces Redux's structural guardrails: see the review gates in `docs/frontend-module-architecture.md`.

## Consequences

- **Positive:** the deepest dependency in the stack (the canvas) is also the most maintained; agent productivity is maximized; hiring/collaboration pool is largest; state remains least-library.
- **Negative:** the existing SvelteKit scaffold is discarded — accepted as trivial loss (boilerplate only); design doc references to Svelte runes/SvelteKit routes read as Zustand stores / React Router routes.
- **Negative:** React's churn (major versions, ever-shifting idioms) is real; mitigated by pinning versions and keeping the engine package framework-agnostic, per ADR-0001/0002.
- The reference sketch remains valid regardless of framework: its engine math is plain TS-shaped JS and its FX/interaction model is a framework-independent behavior spec.

## Future ADR backlog (stubbed, not decided)

- **ADR-0004 candidate:** discrete-event engine upgrade path (`analyze()` / `simulate()` twin interface).
- **ADR-0005 candidate:** community pack format & sandboxing (DSL vs. WASM vs. curation).
- **ADR-0006 candidate:** edge parameters (weighted routing, stickiness).
- **ADR-0007 candidate:** write-path realism (write-through/back caches, replication lag as a fail mode, consistency SLAs).
- **ADR-0008 candidate:** async graph cycles — which components may loop, and what wire-time validation does about them.
