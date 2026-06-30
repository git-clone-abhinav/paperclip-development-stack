# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Layout

This working directory is **not** a single git repo. It holds three independent trees:

- **`paperclip/`** — the main application (its own git repo). A pnpm + TypeScript monorepo: the Paperclip control plane. **Nearly all code work happens here.** It has its own detailed `AGENTS.md` and `doc/` — read those for anything non-trivial.
- **`companies/`** — separate git repo. A catalog of importable agent "companies" (org charts + agents + skills, e.g. `trail-of-bits-security/`, `gstack/`). Data/config, not application code. Imported into a running Paperclip via `npx paperclipai company import --from ./<dir>`.
- **`paperclip-mcp/`** — currently empty.

**All commands below run from inside `paperclip/`**, not this working-directory root. `cd paperclip` first.

## What Paperclip Is

A control plane for AI-agent "companies". You define a company, an org chart of agents (CEO, engineers, etc.), assign goals/issues, set token budgets, and monitor cost + work from one dashboard. The control plane **orchestrates** agents; it does not run them. Agents run externally (Claude Code, Codex, Cursor, OpenClaw, Hermes, …) via **adapters** and report back through **heartbeats**.

Two layers:
1. **Control plane** (`server/` + `ui/` + `packages/db`) — agent registry, org chart, issue/task assignment, budgets/cost tracking, approvals/governance, activity log, heartbeat monitoring.
2. **Execution adapters** (`packages/adapters/*`) — per-runtime definitions of how a heartbeat is invoked, observed, cancelled.

## Monorepo Structure (`paperclip/`)

pnpm workspace; packages published under the `@paperclipai/*` scope.

- `server/` — Express REST API + orchestration services (`src/routes/`, `src/services/`, `src/adapters/`, `src/realtime/`). Base API path `/api`.
- `ui/` — React 19 + Vite board UI; in dev served by the API server (same origin).
- `cli/` — the `paperclipai` CLI.
- `packages/db/` — Drizzle ORM. Schema in `src/schema/*.ts` (one file per table, many company-scoped). Dev uses embedded PGlite/Postgres — no manual DB setup.
- `packages/shared/` — shared types, constants, validators, API path constants.
- `packages/adapters/*` — built-in agent adapters. `packages/plugins/` — external adapter + plugin SDK system.

## Commands (run from `paperclip/`)

```sh
pnpm install
pnpm dev            # API + UI on http://localhost:3100 (embedded DB; idempotent — won't double-start)
pnpm dev:once       # no file watching; auto-applies pending migrations
pnpm dev:stop       # stop the managed dev runner

pnpm test           # cheap default — Vitest suite only
pnpm vitest run path/to/file.test.ts   # single file; add -t "name" to filter by test name
pnpm test:e2e       # Playwright E2E — opt-in, only when touching browser flows

pnpm typecheck      # pnpm -r typecheck
pnpm build          # pnpm -r build
pnpm db:generate    # generate migration after editing packages/db/src/schema/*.ts
```

Reset local dev DB: `rm -rf data/pglite && pnpm dev`. Health check: `curl http://localhost:3100/api/health`.

Prefer the narrowest relevant check. Run the full gate `pnpm -r typecheck && pnpm test:run && pnpm build` only before a PR-ready handoff or for broad changes; if something can't run, say so rather than skipping silently.

## Non-Obvious Rules

- **Company scoping is a hard invariant** — every entity is scoped to a company; routes/services must enforce boundaries, and agent API keys must never reach another company's data.
- **Keep contracts synchronized** — a schema/API change propagates in the same change across `packages/db` → `packages/shared` → `server` → `ui`.
- **Preserve control-plane invariants** — single-assignee tasks, atomic issue checkout/execution locks, approval gates, budget hard-stop auto-pause, activity-log entries for every mutation.
- **Do not commit `pnpm-lock.yaml` in PRs** — GitHub Actions owns it.
- **PRs must follow `.github/PULL_REQUEST_TEMPLATE.md`** — all sections, including **Model Used** (provider + exact model ID).

## Authoritative Docs

`paperclip/AGENTS.md` is the canonical, more-detailed contributor guide. For deep work read, in order: `AGENTS.md` → `doc/GOAL.md` → `doc/PRODUCT.md` → `doc/SPEC-implementation.md` (the V1 build contract) → `doc/DEVELOPING.md` → `doc/DATABASE.md`.
