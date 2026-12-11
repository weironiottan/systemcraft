# ADR-0003: GCP staged platform — static-first, managed auth, serverless API

**Status:** Accepted · **Date:** 2026-12-11 · **Amended by:** ADR-0009 (implementation stack: "SvelteKit app" reads as "React SPA"; hosting/staging model unchanged)

## Context

The game engine (per ADR-0001/0002) is pure, deterministic, isomorphic TypeScript — runnable in browser, worker, or server without modification. Infra needs will grow with content and social features, but paying that cost before product-market feedback would be premature. Team has chosen **GCP** as the platform. Requirement: login via a managed identity service rather than self-hosted auth.

## Decision

**Core principle: the most scalable architecture is needing no per-request backend.** The platform evolves in four stages, each triggered by a product need, not by anticipated scale:

**Stage 0 — Launch (now).** App compiled as a static SPA, deployed to **Firebase Hosting** (global CDN, atomic deploys, PR previews; GCS+HTTPS LB is the acceptable alternative). Zero backend. Progress in localStorage. Design rule enforced: **nothing request-per-user on the hot path** — no analytics beacons on interactions, no heartbeat saves. Survives any traffic spike by construction.

**Stage 1 — Sync & accounts** (triggered by real player demand for progress sync). **Firebase Auth** (Google/GitHub/email magic-link) issues OIDC ID tokens; **Cloud Run** hosts a thin stateless API (profiles, builds, progress); **Cloud SQL Postgres** for storage. Decision within the decision: **managed auth is the one Firebase service we adopt wholesale; the rest of the stack stays "vanilla GCP"** (Cloud Run + Postgres, not Firestore/server SDKs). Data is relational (users, scenarios, builds, grades, stars) and modest in size; Firestore's document/query model would fight leaderboard-type queries we know we'll want.

**Stage 2 — Social & anti-cheat** (triggered by leaderboards/shared builds going public). Grading moves server-authoritative: the *same* `@systemcraft/engine` module runs in Cloud Run to verify a serialized BuildGraph + scenario version against a claimed GradeReport. Determinism (ADR-0001) makes verification a pure replay — trivially horizontal. Leaderboards served from Postgres, Memorystore (Redis) for hot reads if needed.

**Stage 3 — Community packs** (triggered by third-party authoring). Pack format (versioned JSON) in Cloud Storage, Pub/Sub moderation pipeline, Cloud Run workers. Sandboxing community-authored `analyze()` logic (JSON DSL vs. WASM vs. curation) is explicitly deferred to its own future ADR.

**Monorepo layout (from day one):** pnpm workspaces — `engine` (pure, zero DOM/SDK deps), `catalog`, `scenarios`, `app` (SPA); `api` and `pack-tools` packages arrive with stages 1/3. The engine package's purity discipline guarantees the stage-2 lift is a mount, not a rewrite.

**Rejected alternatives, on record:** Firestore as primary store (lock-in + wrong query model for us); Go for the API (TS shares the engine module verbatim — parity outweighs raw throughput while the API is thin); Rust/WASM engine (v1 formulas are arithmetic; revisit if discrete-event arrives); microservices/Kubernetes (nothing in stages 0–2 has a shape that needs them).

## Consequences

- Stage 0 costs ~$0/month and cannot fall over from traffic; infra complexity arrives only alongside revenue/retention signals.
- Cloud Run's scale-to-zero means stage 1–2 idle costs remain negligible; per-request costs dominate and are manageable with rate limiting on Auth-gated endpoints.
- **Negative:** splitting "Firebase for auth/hosting" from "vanilla GCP for the rest" means two console surfaces; accepted as the price of auth-as-a-service without full Firebase convention lock-in.
- **Negative:** staging discipline must be defended socially — the temptation to build stage-2 infrastructure at stage 0 is real and this ADR is the memo against it.
- Operational assumptions recorded: single GCP project initially, IAM-managed deploy keys from CI, IaC (Terraform) introduced at stage 1 when Cloud SQL/IAM policies make imperative console work risky.
