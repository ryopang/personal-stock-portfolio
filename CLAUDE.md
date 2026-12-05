# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Project-specific instructions that layer on top of `~/.claude/CLAUDE.md`.

---

## Commands

```bash
npm run dev      # start dev server (localhost:3000)
npm run build    # production build + type-check
npm run lint     # ESLint (no --fix by default)
```

There is no test suite. TypeScript type-checking runs as part of `next build`.

---

## Project Overview

A personal Next.js investment portfolio tracker. Stocks, ETFs, and crypto in one place with live quotes, SVG charts, and AI analysis.

**Stack:** Next.js 16 (App Router) · TypeScript · Tailwind CSS v4 · Zustand v5 · SWR · yahoo-finance2 v3 · Upstash Redis · Vercel

---

## Critical Rules

### yahoo-finance2 v3
- Default export is a **class**, not an instance. Always use the singleton at `src/lib/yahoo.ts`.
- Calling methods on the class directly (not the instance) returns `never` — the TypeScript error will be misleading.

### Upstash Redis (@upstash/redis)
- `hgetall` / `hget` **auto-deserialize JSON**. Do NOT `JSON.stringify` before `hset` and do NOT `JSON.parse` after reading.
- Pass objects directly to `hset`; use values directly after `hgetall`.
- Never use `@vercel/kv` — it is deprecated. Always import from `@upstash/redis`.

### Tailwind CSS v4
- No `tailwind.config.js`. All design tokens (colors, spacing, themes) live in `src/app/globals.css` inside `@theme`.
- CSS custom properties (`var(--color-*)`) do NOT resolve inside React `style={{ }}` inline styles. Use hardcoded hex values instead.
  - Gain: `#dcfce7` (bg) / `#34C759` (text)
  - Loss: `#fee2e2` (bg) / `#FF3B30` (text)
  - Hover row: `#F2F2F7`

### Crypto symbols
- User-facing and Redis storage: `BTC`, `ETH`, etc.
- Yahoo Finance fetch: `BTC-USD`, `ETH-USD`, etc.
- Use `toYahooSymbol()` / `fromYahooSymbol()` from `src/lib/crypto-symbols.ts` to convert.

### Multiple portfolios (one per household member, plus a combined view)
- Every portfolio-scoped API route reads `?portfolio=<id>` via `parsePortfolioParam()` (`src/lib/portfolios.ts`); missing → `ryo`, unknown → 400. `/api/chat` takes `portfolio` in the body.
- Redis keys come from `portfolioKey(id, dataset)`. Ryo's keys are un-prefixed (`portfolio:holdings`); others are `portfolio:<id>:holdings` etc. Never hardcode these keys. Macro context is shared.
- Client code reads `activePortfolio` from `portfolioStore` and builds URLs with `withPortfolio()`. Components with per-person state are `key={activePortfolio}`'d in `Dashboard.tsx`.
- `rj` is a virtual, **read-only** portfolio (two members merged): `isCombinedPortfolio()` / `portfolioMembers()` in `portfolios.ts`. It has no Redis keys of its own except its cached analysis; every write route must reject it (403) and the UI passes no `onEdit`/`onDelete`. Lots carry an in-memory `owner` there.
- Auth is server-side: `src/proxy.ts` rejects every `/api/*` request (except `/api/auth`) without a valid signed session cookie, and `page.tsx` renders only the login screen (no holdings) until the cookie verifies. Never add an API route outside `/api`, and never read portfolio data before auth. The one exception is `GET /api/day-change`: the proxy lets it through only when an `Authorization` header is present, and the route itself checks a bearer token (`DAY_CHANGE_TOKEN`, fails closed if unset). It returns a single net-dollar figure, never holdings or quotes; keep it that way.

### Next.js page caching
- Use `export const dynamic = 'force-dynamic'` in route handlers that must always read fresh Redis data.

---

## Key Files

| File | Purpose |
|---|---|
| `src/lib/yahoo.ts` | yahoo-finance2 singleton — always import from here |
| `src/lib/redis.ts` | Upstash Redis singleton |
| `src/lib/holdings-service.ts` | Redis CRUD (keys come from `portfolioKey()`) |
| `src/lib/crypto-symbols.ts` | Symbol mapping helpers |
| `src/lib/calculations.ts` | Portfolio math (gain, return, cost basis) |
| `src/hooks/usePortfolio.ts` | Composites holdings + quotes → `HoldingWithMetrics[]` |
| `src/store/portfolioStore.ts` | Zustand store (in-memory only — Redis is source of truth) |
| `src/components/Dashboard.tsx` | Top-level client shell |
| `src/components/HoldingsSection.tsx` | Holdings table + mobile cards; grouping, sorting, filtering |
| `src/components/HoldingRow.tsx` | `HoldingTableRow`, `GroupSummaryTableRow`, `GroupCard`, `HoldingCard` |
| `src/components/ChartsView.tsx` | All three SVG charts (donut, trend, stock price) |
| `src/app/globals.css` | Tailwind v4 design tokens and component classes |

---

## Architecture Notes

**Charts are hand-rolled SVG** — no charting library. All three charts (industry donut, portfolio trend line, stock price) are pure SVG computed in React. Don't introduce a charting library.

**Redis is the source of truth** — Zustand holds in-memory UI state only. On server error, roll back by re-fetching from `/api/holdings`.

**Snapshots are written on every quote refresh** — one `DailySnapshot` per day stored in Redis. This powers the trend chart without background jobs. `GET /api/portfolio/snapshots` also backfills earlier days from purchase dates + Yahoo prices (`src/lib/history-backfill.ts`); recorded snapshots always win, and for Ryo only dates before his first stored snapshot are filled.

**Optimistic mutations** — add/edit/delete update Zustand immediately, then hit the API. Roll back to Redis state on failure.

**Manual refresh only** — `refreshInterval: 0` on all SWR calls. No auto-polling.

**AI providers** — four providers (Gemini 3.8 Flash, Claude Sonnet 5, Claude Sonnet 5.5, Claude Opus 5) unified behind the Vercel AI SDK (`streamText`). The registry lives in `src/lib/ai-providers.ts`; prompt text/builders in `src/lib/prompts.ts`. The provider is selectable in the UI per session. AI analysis is persisted to Redis; the chatbot is ephemeral and uses `useChat` from `@ai-sdk/react` (server responds via `toUIMessageStreamResponse`). Both AI routes are rate-limited per IP via `@upstash/ratelimit` (`src/lib/ratelimit.ts`).

**Macro context is user-maintained data, not code** — the market commentary injected into AI prompts lives in Redis (`portfolio:macro-context`, editable via Admin → Edit macro context). Never hardcode market conditions into prompt text; they go stale.

---

## Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `UPSTASH_REDIS_REST_URL` | Yes | Redis connection |
| `UPSTASH_REDIS_REST_TOKEN` | Yes | Redis auth |
| `GEMINI_API_KEY` | One of these | AI analysis + chatbot |
| `ANTHROPIC_API_KEY` | One of these | AI analysis + chatbot (Claude Sonnet/Opus) |
| `DASHBOARD_PASSWORD` | Yes in prod | Server-side login password (never `NEXT_PUBLIC_`) |
| `AUTH_SECRET` | No | Session-cookie signing key (defaults to the password) |
| `DAY_CHANGE_TOKEN` | No | Bearer token for `/api/day-change` (Mission Control badge); unset = 401 |

---

## Design System (globals.css)

| Token | Value |
|---|---|
| background | `#F5F5F7` |
| surface | `#FFFFFF` |
| primary text | `#1D1D1F` |
| secondary text | `#6E6E73` |
| accent | `#0071E3` |
| gain | `#34C759` |
| loss | `#FF3B30` |

Component classes available: `.card`, `.btn-primary`, `.btn-secondary`, `.input`, `.label`, `.error-text`

---

## Common Gotchas

- **Privacy mode** — monetary values site-wide blur when `<html class="privacy-mode">` is set. The summary card has a separate per-field toggle. Don't conflate the two.
- **`NEXT_PUBLIC_*` vars** are embedded in the client bundle — never put real secrets in them.
- **Multi-lot holdings** — the same symbol can appear multiple times (different lots). Deduplication by symbol is needed for counts (type tabs, mover badges, industry chips). See existing `new Set<string>()` pattern in `HoldingsSection.tsx` and `PortfolioSummary.tsx`.
- **Multi-lot grouping in the table** — `HoldingsSection` groups by symbol via `computeAggregate()`, sorts at the group level using the aggregate, and renders `GroupSummaryTableRow` (desktop) / `GroupCard` (mobile) for multi-lot symbols. Single-lot symbols render directly as `HoldingTableRow` / `HoldingCard`. The `expandedGroups: Set<string>` state tracks which groups are open.
- **Safari: no `position: relative` on table cells** — Safari does not properly support `position: relative` / absolute children on `<th>` or `<td>`. Use an inner wrapper `<div className="relative">` as the positioning context instead, or restructure to inline flex layout. The Investment column uses a fixed-width icon slot (`w-5`) in a flex row to avoid absolute positioning entirely.
- **Stock price chart** excludes crypto from the symbol dropdown (it has its own data shape from Yahoo).
- **`.env.local` is gitignored** — never commit real credentials. Reference `.env.example` for the full list of required variables.
