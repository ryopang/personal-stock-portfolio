# Stock Performance Dashboard

A personal investment portfolio tracker built with Next.js. Track stocks, ETFs, and crypto in one place — with real-time quotes, performance charts, AI-powered analysis, and a portfolio-aware investment advisor chatbot.

**🔴 [Live Demo](https://porftolio-tracker-demo.vercel.app)** — a public, read-only deployment with a pre-loaded sample portfolio (stocks, ETFs, and crypto), real live Yahoo Finance quotes, and all charts and views fully interactive. No login, no setup, no API keys needed. AI analysis and chatbot responses are static pre-written content in this mode (see [Demo Mode](#demo-mode) below) rather than live LLM calls.

---

<p align="center">
<img width="800" height="742" alt="Screenshot 2026-07-31 at 10 46 47 AM" src="https://github.com/user-attachments/assets/ff6988a7-c80e-4079-ac11-218b4d6954d4" /> 

<img width="800" height="1142" alt="Screenshot 2026-07-31 at 10 46 57 AM" src="https://github.com/user-attachments/assets/724e5efb-263b-4c69-8911-2ec0eca20fd5" />  

<img width="800" height="990" alt="Screenshot 2026-07-31 at 10 47 06 AM" src="https://github.com/user-attachments/assets/0959a4b4-bfe5-4fb8-98ab-c00caa0b20d6" />  
</p>


---
## Features

### Multiple Portfolios
- **Profile switcher** — a single icon dropdown in the header, left of Admin (always visible, even when a portfolio is empty), shows the active profile's initial and switches Holdings, Charts and Analysis between three separate portfolios. It always starts on one profile and the tab you're on stays put when you switch
- **Identical functionality for everyone** — add / edit / delete / clear, CSV and historical imports, bulk purchase-date edits, trend snapshots, AI analysis and the chatbot all operate on the selected person's portfolio
- **AI output names the owner** — analysis reports open with "xxx's Portfolio Analysis" and refer to the owner by name; the chatbot does the same. The investment-profile prompt is shared by all three
- **Fully isolated data** — each person has their own holdings, daily snapshots and cached AI analysis in Redis; only the macro-context commentary is shared
- **r+J combined view** — a fourth switcher entry (`r+J`) shows Ryo's and Joey's holdings merged. It is **read-only**: edit/delete buttons are hidden, Add / Import / Edit dates / Clear all are disabled, and write routes return 403. Lots of the same symbol group together; expanding a multi-lot row tags each lot with a small **r** or **J** badge. In Charts, the industry table adds a per-person split (r / J) under Cost, Value, Daily and Total G/L for industries both of you hold; the trend line sums both histories. Analysis and the chatbot run on the combined holdings ("Ryo & Joey's Portfolio") and cache separately
- **One login for all profiles** — access is controlled by a single server-side password (see Security below); the login screen shows no portfolio data

### Holdings Management
- Add holdings via **symbol autocomplete search** — type a ticker and pick from live Yahoo Finance suggestions
- **Edit** any holding's quantity, cost basis, purchase date, industry label, or asset type
- **Delete** individual holdings with a confirmation prompt
- **Clear all** holdings via the Admin menu — requires typing `DELETE` to confirm, preventing accidental wipes
- **Import holdings in bulk via CSV** — upload a file mapping symbol, quantity, cost basis, date, type, and industry
- **Import historical snapshots** — load past portfolio value data to backfill the trend chart without waiting for organic snapshots to accumulate
- **Bulk edit purchase dates** — Admin modal to update purchase dates across multiple lots at once

### Portfolio Overview
- **Live total portfolio value** with a directional arrow indicator (up/down) colored by today's performance
- **Summary metrics row**: today's daily change (dollar + percent), total amount invested, and total all-time gain/loss; the daily gain/loss card has a colored left-border accent (green/red) for at-a-glance direction
- **👀 Movers button** in the portfolio summary card — click to filter the table to holdings with a daily move greater than 5%; click again to clear
- **Manual quote refresh** with a spinning indicator and optimistic UI; timestamp shows when prices were last fetched
- **Asset type tabs** (All / Stocks / ETFs / Crypto) — only tabs with holdings appear; each shows a unique symbol count badge
- **Industry filter chips** — one chip per industry detected in the current tab's holdings; click a chip to narrow the table to that sector; click again to clear
- **Column sorting** — click any table header (Investment, Price, Quantity, Avg Cost, Total Cost, Current Value, Daily Change, Total G/L, 52W Range) to sort ascending; click again to reverse
- **Table totals footer** — live aggregate of Total Cost, Current Value, Daily Change, and Total G/L across the currently filtered view
- **52-week range bar** — visual indicator of where the current price sits within the 52-week high/low for each holding
- **Multi-lot grouping** — holdings sharing the same ticker collapse into a single aggregate row with combined totals; click to expand individual lots in place, sorted by purchase date ascending
- **Purchase date in expanded lots** — each lot row shows its purchase date alongside the lot-specific cost basis and quantity; child rows are visually indented
- **Mobile card layout** — holdings render as stacked cards on small screens; grouped tickers show a full-detail summary card with lot count badge and expand to show each lot's card inline

### Charts

#### Industry Distribution Donut
- Visual pie/donut breakdown of portfolio by sector or industry label
- Hover a slice to see the industry name, allocation percentage, and current value in the center label
- Click a slice (or its row in the legend table) to **overlay that industry's cumulative gain/loss** on the Portfolio Trend chart
- Legend table shows cost, current value, daily change, and total G/L per industry; rows highlight on hover
- **Clear** button appears when an industry is selected

#### Portfolio Trend Line Chart
- Plots historical **portfolio value**, **total gain/loss**, or **total return %** — switchable via dropdown (**Trend**, **G/L**, **Return %**)
- Time range pills: **1W, 1M, 3M, 6M, YTD**, per-calendar-year buttons counting down from the latest year (e.g. `26'`, `25'`, `24'`), with **MAX** right after YTD
- **If not invested** icon toggle (Trend view; the benchmark toggle is icon-only too) — dashed grey line showing the period's starting value held as cash plus any money added since (step-ups in cost basis); the summary shows the gap vs cash and the tooltip shows the difference on any date
- **History from the first purchase** — days not covered by stored snapshots are rebuilt from each lot's purchase date and Yahoo closing prices, so every portfolio's chart runs from its first purchase. imported history is kept as-is and only extended earlier
- X-axis labels use calendar midpoints for clean, evenly-spaced date ticks regardless of partial periods
- Hover to see a crosshair + tooltip with the exact value for that date
- Period summary line above the chart shows start-to-end change for the selected range
- Industry overlay lines (dashed) appear automatically for all industries when none is selected; solid and primary when one is pinned
- Respects **privacy mode** — monetary values blur when privacy is enabled

#### Individual Stock Price Chart
- Per-symbol intraday and multi-year price history fetched from Yahoo Finance
- Symbol selector dropdown (deduplicated; sorted alphabetically)
- Time range pills: **Today, 1W, 1M, 3M, 6M, YTD, 1Y, 5Y, MAX**
- **Market Hours toggle** (Today view only) — filters to regular trading hours (9:30–16:00 ET); pre- and after-market sessions are shaded when the full day is shown
- Area fill gradient and colored price line (green if up, red if down from period open)
- Hover crosshair with a dot snapping to the nearest data point and a tooltip showing time, price, dollar change, and percent change
- Adaptive x-axis labels (time of day, weekday, week number, month, or year depending on range)

### Analysis Tab
- **Language toggle** — switch between English and Traditional Chinese (繁中); affects both AI analysis and the Investment Advisor chatbot
- **Market news** — broad market headlines fetched from Yahoo Finance
- **Portfolio news** — news filtered to your specific holdings; per-symbol pill filters to narrow by ticker
- **AI analysis** — LLM-generated portfolio commentary by a structured long-term analyst persona covering:
  - Portfolio health check and position quality
  - Per-position conviction ratings (STRONG HOLD / HOLD / MONITOR / EXIT)
  - Portfolio construction and diversification assessment
  - Strategic addition suggestions for new capital
  - Risk management (5-year horizon)
  - Do-nothing list (positions to hold patiently)
  - Watch items that carry forward between runs
  - Benchmark comparison against VTI/VOO (YTD and 1-year)
  - **Tax implication analysis** — each lot's purchase date and ST/LT classification (short-term ≤1 year, long-term >1 year) is included in the prompt; the AI applies NJ + federal tax rules to every sell recommendation
- **Provider selector** — choose from **Gemini 3.8 Flash**, **Claude Sonnet 5**, **Claude Sonnet 5.5**, or **Claude Opus 5** per session
- Analysis is **persisted to Redis** and survives page reloads; a "Regenerate" button refreshes it on demand
- **AI rate limiting** — 20 requests per hour per IP to protect against token abuse

### Investment Advisor Chatbot
- **Floating chat panel** — always-accessible button in the bottom-right corner; the page blurs behind the panel when it is open
- **Portfolio-aware context** — the LLM receives your full holdings, allocations, cost bases, and today's performance figures so answers are grounded in your actual situation
- **Multi-LLM** — switch between Gemini 3.8 Flash, Claude Sonnet 5, and Claude Opus 5 mid-session via the in-header dropdown
- **Streaming responses** with a stop button; a typing indicator appears while waiting for the first token
- **Suggested starter questions** — generic investing questions when the portfolio is empty; portfolio-specific prompts (concentration risk, drawdown analysis, trimming candidates) when holdings are loaded
- **Markdown rendering** — section headings, bullet lists, inline bold; tickers, percentages, and dollar amounts are syntax-highlighted in distinct colors
- **Multilingual** — responds in whichever language is set in the Analysis tab toggle
- **Rate limited** — shares the 20 req/hour per-IP limit with the analysis endpoint

### Admin
- **Macro context editor** — write free-form market commentary (e.g., current rate environment, sector outlook) that is stored in Redis and automatically injected into every AI analysis prompt; keeps AI context current without changing code
- **Lock** — ends your login session (clears the session cookie) and returns to the login screen
- **Bulk edit purchase dates** — update purchase dates across multiple lots in a single modal
- **Import** — unified entry that routes to CSV holdings import or historical snapshot import via a picker modal
- **Clear all holdings** — destructive wipe protected by a typed confirmation

### Demo Mode
- **[Live public demo](https://porftolio-tracker-demo.vercel.app)** — a separate Vercel deployment of the same codebase, gated behind `NEXT_PUBLIC_DEMO_MODE=true`, with zero data crossover to the real production portfolio
- **Realistic sample portfolio** — 10 symbols (AAPL, MSFT, NVDA, AMZN, GOOGL, JPM, VTI, QQQ, BTC, ETH) across 18 tax lots with realistic cost bases, hardcoded at build time
- **Real live data, no API keys** — quotes, 52-week ranges, and 90-day trend history are fetched live from Yahoo Finance same as production; no AI or Redis credentials are required to run the demo
- **Static AI content** — the Analysis tab and Investment Advisor chatbot show pre-written example output instead of calling a real LLM, so the demo costs nothing in AI tokens and needs no `GEMINI_API_KEY`/`ANTHROPIC_API_KEY`
- **Read-only by design** — Redis is swapped for a null stub and every mutation API route (add/edit/delete holdings, imports, admin settings) returns `403`; login is skipped entirely and the Admin menu shows a "Demo mode — read only" banner with all write actions greyed out

### UX Details
- **Dark mode by default** — new visitors start in dark mode; the toggle (sun/moon icon) persists the preference to `localStorage`
- **Global privacy mode** — eye icon in the header blurs all monetary values site-wide (useful for screen sharing); separate from the summary card's per-field toggle
- **Portfolio value toggle** — eye button on the summary card selectively hides sensitive figures (total value, invested, P&L amounts; today's daily change keeps the dollar amount but hides the percent); hidden by default on page load
- **Server-side login** — a password checked on the server issues a signed, HttpOnly session cookie (7 days). Every `/api/*` route and the page itself require it; a logged-out visitor receives the login screen only, with no holdings in the HTML or API responses
- **Toast notifications** — success and error feedback for add, edit, delete, and import operations
- **Accessible modals** — Escape key closes any open modal; focus-visible rings on all interactive elements; ARIA labels on icon buttons and SVG indicators
- **Sticky header** — portfolio summary, view tabs, and type/industry filter bar all remain visible while scrolling
- **Optimistic mutations** — add, edit, and delete operations update the UI immediately and roll back if the server request fails
- **Responsive layout** — works on mobile and desktop; table switches to card layout, column padding and fonts tighten on small screens

---

## Changelog

### October 2026 — security fix
- **Server-side login replaces the client-side password gate.** Previously `/api/holdings` and the other API routes were readable by anyone with the URL, and the password shipped in the public JavaScript bundle. Now `src/proxy.ts` returns `401` for every `/api/*` request without a signed HttpOnly session cookie, `/api/auth` handles a rate-limited login, and the page renders only the login screen until the session verifies. `NEXT_PUBLIC_DASHBOARD_PASSWORD` is replaced by the server-only `DASHBOARD_PASSWORD`. The Admin "Disable password" toggle became "Lock", and the lock-screen daily-change badge was removed (it needed data before login).

### September 2026 (latest) — v2.3.0
- **Claude Sonnet 5.5 added to AI Analysis** — new `claude-sonnet-5-5` provider (model `claude-sonnet-5-5`) in the analysis provider dropdown, with the same adaptive-thinking / low-effort / 1200-word settings as Sonnet 5. Uses the existing `ANTHROPIC_API_KEY`. Not yet added to the chatbot dropdown.

### September 2026 — v2.2.0
**Combined r+J portfolio.**
- **New `rj` portfolio** in the switcher (between Joey and Shela, with a divider above Shela). `src/lib/portfolios.ts` now has `isCombinedPortfolio()` / `portfolioMembers()`; `getHoldings('rj')` returns Ryo's and Joey's lots together, each tagged with an in-memory `owner` (never stored). `/api/portfolio/snapshots` sums the members' histories day by day (carrying a member's last value forward across gaps); AI prompts use `PORTFOLIO_OWNER_NAMES` ("Ryo & Joey").
- **Read-only by design** — holdings POST/PUT/DELETE, snapshot POST and import return 403 for `rj`, the UI hides/disables every write control, and the combined view never writes snapshots.
- **Owner badges and split table** — r / J tags on expanded lots; per-person split in the Charts industry table when both people hold the industry.
- **Chart polish for all profiles** — MAX sits next to YTD; mode dropdown renamed Trend / G/L / Return %; the benchmark and "If not invested" toggles are icon-only.
- **Known caveat** — the "If not invested" line derives added money from stored daily cost-basis changes, so it can differ from the sum of 2026-dated lots (e.g. reinvested sale proceeds count as new money).

### September 2026 — v2.1.0
**Trend chart and switcher polish.**
- **Switcher is now an icon dropdown** beside Admin, showing the active profile's initial instead of a segmented control under the date.
- **Full history for every portfolio** — the snapshots API rebuilds days not covered by stored snapshots from purchase dates and Yahoo prices (`src/lib/history-backfill.ts`, cached for an hour). Profiles with only a few days of recorded snapshots previously showed a short chart with no x-axis labels (the chart labels calendar midpoints, and a few days can contain none). The first profile's imported CSV range is untouched, and its chart now extends back to its first purchase. `MAX_DAYS` raised to 7300. Rebuilt history uses *current* holdings, so sold positions aren't reflected and there can be a step where it meets an imported range.
- **"If not invested" line** on the Portfolio Trend chart (see above).
- **Year pills count down** from the latest year next to YTD, with MAX on the right.

### September 2026 — v2.0.0
**Multi-portfolio release.** One dashboard now tracks three people's portfolios (a combined r+J view was added in v2.2.0) — Ryo, Joey and Shela — with identical functionality for each.

- **Portfolio switcher** — a Ryo | Joey | Shela toggle in the header switches Holdings, Charts and Analysis. It lives in the always-visible header (not the view tabs, which hide for an empty portfolio) so an empty portfolio can never strand you. Always starts on Ryo; switching keeps you on the same tab, clears mover/alert filters, and resets the chatbot conversation. Rapid A→B→A switching can't show stale data (the store is emptied on switch and late responses are discarded); a failed load shows a retry card instead of a misleading empty state.
- **Fully isolated per-person data** — holdings, daily snapshots (trend chart) and cached AI analysis each live under per-person Redis keys (`portfolio:joey:*`, `portfolio:shela:*`). Ryo's keys are unchanged, so **no data migration**. Macro context stays shared.
- **API: `?portfolio=ryo|joey|shela`** on `/api/holdings`, `/api/holdings/[id]`, `/api/portfolio/snapshots` (+ `/import`) and `/api/analysis`; `/api/chat` takes a `portfolio` body field. Missing → `ryo`, unknown → `400`. New `src/lib/portfolios.ts` holds ids, labels, key helpers and parsing. `getHoldings` / `getPortfolioWithMetrics` and the holdings CRUD helpers now take a portfolio id.
- **AI names the owner** — the analysis and chatbot prompts now say "Joey's portfolio" / "Shela's portfolio" / "Ryo's portfolio" instead of "my portfolio". Analysis reports open with "<Name>'s Portfolio Analysis" and refer to the owner by name rather than "you". The rest of the prompt (buy-and-hold, long-term profile) is shared unchanged.
- **Password gate stays Ryo-only** — unchanged behaviour and password; the lock screen's daily gain/loss badge is now explicitly guarded to Ryo's portfolio, so Joey's or Shela's numbers can never appear on it. Snapshot writes are filed under whichever person's holdings produced them.
- **Header is now a fixed "Investment Portfolios" title** — with per-person switching, a single editable portfolio name no longer made sense, so **Admin → Rename portfolio and the `/api/portfolio-name` route were removed**. (The old `portfolio:name` key is left untouched in Redis and is simply no longer read.)
- **Behaviour to know about** — the Admin menu, imports and Clear all act on whichever person is selected; the "Clear all" and other prompts operate on that portfolio only. Demo mode is unaffected (the switcher is hidden; the demo stays a single read-only portfolio).
- **Verification** — checked against real Redis: Joey's holding, snapshot and analysis cache stayed separate from Ryo's, Shela's empty state rendered, switching back restored all of Ryo's holdings, invalid portfolio ids returned 400, and the lock screen showed only Ryo's figure. Test data was removed afterward. Lint is unchanged from v0.1.2 (pre-existing issues only); no automated test suite exists.

### September 2026 — v0.1.2
- **Claude analysis no longer times out on Vercel Hobby** — Claude Sonnet 5 / Opus 5's adaptive extended thinking has no hard token cap, and for the full six-part portfolio analysis, combined reasoning + text generation routinely took 65–106s — past the Hobby plan's 60s function limit, so the request was killed mid-stream and the panel never finished loading. `maxOutputTokens` alone couldn't fix this (cutting it just truncated the answer instead of speeding it up), since the model only supports `thinking.type: 'adaptive'` — there's no API-level way to hard-cap reasoning tokens. Fixed by asking Claude for a shorter answer instead: a per-provider `wordLimit` is now injected into the analysis prompt (Claude only — Gemini's prompt is unchanged), paired with tuned `maxOutputTokens` per model (Opus reasons noticeably more than Sonnet at the same effort level, so it gets a tighter cap). Verified directly against the Anthropic API with the real prompt: Sonnet now finishes complete in ~50s, Opus in ~48s.
- **Gemini 3.8 Flash outages are upstream, not a bug** — confirmed by calling Google's API directly: `gemini-3.8-flash` returns a `503 UNAVAILABLE` ("high demand") while `gemini-2.5-flash` on the same key succeeds instantly. No code change; this clears on its own when Google's capacity for that model recovers.

### September 2026 — v0.1.1
- **AI analysis was broken end-to-end; fixed three compounding bugs** — (1) `createAnthropic()` could inherit a stray `ANTHROPIC_BASE_URL` env var that drops the required `/v1` path and 404s every Claude request, so `baseURL` is now pinned explicitly; (2) the streaming response was reading the wrong field off the model's `fullStream` (`part.delta` instead of `part.text`), which failed the TypeScript build entirely — the fix silently shipped a broken production deployment while the previous one stayed live; (3) Claude Sonnet 5 / Opus 5 default to adaptive extended thinking, and for the full portfolio-analysis prompt that thinking budget could consume the entire output token limit before any visible text was produced, leaving a blank panel — capped with `effort: 'low'` so real text starts flowing early. Also added `maxDuration = 60` (the Hobby-plan max) to both AI routes, since neither declared one and Vercel was capping them at the 10s default — nowhere near enough for a multi-thousand-word report.
- **Streaming errors now surface in the UI** — a failed model call used to render as a silent blank panel; `/api/analysis` now walks `fullStream` and writes a visible `⚠️ Analysis failed: …` message into the response instead of ending with zero bytes.
- **AI providers refreshed, Groq removed** — `gemini` now targets `gemini-3.8-flash` (was 3.5 Flash), and both Claude providers moved to their current-generation successors: `claude-sonnet-5` (was Sonnet 4.6) and `claude-opus-5` (was Opus 4.8). The Groq provider was dropped entirely — Groq shut down free/dev-tier access to `llama-3.3-70b-versatile` on 2026-08-16 with no in-place replacement wired up — leaving three providers instead of four. `@ai-sdk/groq` removed from dependencies.
- **README now links the live demo** — the public [demo deployment](https://porftolio-tracker-demo.vercel.app) (shipped June 2026, previously undocumented) now has a top-of-README link and a dedicated Demo Mode section describing how it works.

### July 2026
- **Daily gain/loss badge on the lock screen** — the password gate now shows a green/red `▲/▼ ±$X.XK today` badge so you can see how the portfolio is doing without unlocking. Reads from the same Zustand store + SWR quote cache Dashboard already populates, so it adds no extra Yahoo Finance requests; the Redis daily-snapshot write (previously tied to the same hook) was split out into a separate `usePortfolio()` wrapper so mounting the read-only badge doesn't double-write snapshots
- **Gemini upgraded to 3.5 Flash** — the `gemini` provider now targets `gemini-3.5-flash` instead of the retired `gemini-2.5-flash`. Google moved Pro-series models to paid-only on April 1, 2026, but Flash-class models (including 3.5 Flash) remain free via Google AI Studio; this keeps the free-tier provider on Google's current recommended model

### June 2026
- **Public-facing demo mode** — a `NEXT_PUBLIC_DEMO_MODE=true` flag enables a fully isolated demo deployment from the same GitHub repo with zero data crossover to production: a hardcoded 10-symbol/18-lot sample portfolio, real live Yahoo Finance prices, static pre-written AI analysis/chatbot content (no token cost, no API keys), a null Redis stub, `403` on every mutation route, and a "Demo mode — read only" Admin banner with the password gate skipped
- **AI analysis no longer cuts off** — removed the `maxOutputTokens: 4000` hard cap from `streamText`; the model now runs to its natural stopping point. Also fixed a `TextDecoder` flush bug that could silently drop the last bytes of a streaming response (most visible in Traditional Chinese output)
- **Markdown tables rendered as real tables** — `|`-delimited tables in AI analysis now render as proper HTML tables with a header row, alternating row backgrounds, and padding instead of raw pipe characters
- **AI analysis `---` dividers** — section separators now render as a single dotted line with 30 px spacing above and below instead of appearing as raw dashes
- **`#` heading support in AI analysis** — single-hash headings (e.g. `# 投資組合分析報告`) are now rendered as styled text instead of showing the literal `#`
- **Portfolio summary initial state** — on page load the daily gain/loss **dollar amount** is now visible while the total portfolio value and percentage remain hidden; clicking the eye icon reveals everything as before
- **Rename portfolio** — new Admin → "Rename portfolio" modal saves the portfolio name to Redis (`portfolio:name`) and updates the header immediately without a page reload
- **Merged import menu items** — "Import CSV" and "Import history" collapsed into a single "Import" entry that opens a picker letting you choose between Holdings (positions CSV) and Historical snapshots (trend chart backfill)
- **AI analysis table styling fixes** — tables now use theme-aware tokens (`bg-surface-secondary`, `border-border`) so they render correctly in both light and dark mode; column widths use `w-full` with `whitespace-nowrap` on the first column only, preventing horizontal scroll on narrow two-column tables (e.g. the "Do Nothing List") while keeping ticker names on one line

### June 2026
- **Per-lot tax classification in AI analysis** — each holding row in the AI prompt now includes the lot's exact purchase date and a `ST` (short-term, ≤1 year) or `LT` (long-term, >1 year) classification computed from today's date. Both English and Chinese system prompts updated to require the AI to use actual lot data instead of assuming all positions are long-term. This enables accurate NJ + federal tax cost estimates for any recommended sale.
- **Purchase date in expanded lot rows** — clicking a multi-lot group now reveals each lot's purchase date alongside its cost basis and quantity; child rows are indented and sorted by purchase date ascending
- **Bulk edit purchase dates modal** — Admin panel shortcut to update purchase dates across multiple lots at once
- **Purchase date field in add/edit modal** — cross-platform native date input with correct UTC/local handling
- **Colored left-border accent on summary cards** — the daily gain/loss card shows a green or red left border for at-a-glance direction
- **👀 Movers button moved to portfolio summary card** — the filter button is now inline with the summary metrics for easier discovery
- **Four AI providers** — added Claude Sonnet 4.6 and Claude Opus 4.8 alongside Gemini 2.5 Flash and Groq Llama 3.3 70B; all four available in both the analysis panel and the chatbot
- **Vercel AI SDK migration** — analysis and chat routes now use `streamText` + `toUIMessageStreamResponse` via the Vercel AI SDK; all four providers share a unified `ai-providers.ts` registry
- **AI routes assemble portfolio data server-side** — the analysis and chat API routes now fetch and compose holdings + quotes on the server, reducing client payload size
- **Structured analyst persona prompts** — both English and Chinese prompts rewritten with explicit buy-and-hold investment policy, NJ tax rules, and a six-part analysis structure (health check, conviction, construction, additions, risk, do-nothing list)
- **Benchmark comparison** — VTI/VOO YTD and 1-year return fetched and included in the AI analysis prompt
- **Watchlist carry-forward** — the previous analysis's "12-Month Watchlist" is extracted from Redis and passed to the next run so the AI evaluates prior triggers rather than generating a fresh unrelated list
- **Redis-backed macro context** — free-form market commentary edited in Admin is stored in Redis and injected into every AI analysis prompt; keeps context fresh without code changes
- **AI rate limiting** — 20 requests/hour per IP via `@upstash/ratelimit` (sliding window) on both `/api/analysis` and `/api/chat`
- **Password gate toggle** — enable/disable the client-side password gate from Admin without redeploying
- **Toast notifications** — success/error toasts for add, edit, delete, and import operations
- **Accessible modals** — Escape key, focus-visible rings, and ARIA labels added across all modals and interactive elements
- **Bug fixes** — date overflow, UTC/local mismatch on date inputs, falsy guard on zero-value holdings, uncontrolled input warnings

### March 2026
- **Stock price chart daily change fix** — the "Today" chart now uses the previous trading day's official close as its baseline (sourced from `chartPreviousClose` in Yahoo Finance chart metadata), so the displayed gain/loss and line color always match the Daily Change column in the holdings table
- **Multi-lot holding groups** — holdings with the same ticker collapse into a single aggregate row/card by default; click to expand and see individual lots underneath. The group row shows combined quantity, weighted-average cost basis, total value, daily change, total gain/loss, and 52W range. Sorting operates on the group aggregate
- **Mobile group cards** — collapsed groups on mobile render as full-featured summary cards with a lot-count badge and chevron toggle; expanded lots appear inline at the same indentation level
- **Safari cross-browser fix** — eliminated `position: relative` on `<th>`/`<td>` elements (unsupported in Safari); mover icons and the 👀 filter button now use inline flex layout with a fixed-width icon slot
- **Portfolio value toggle** — eye button on the summary card masks sensitive figures; hidden by default on page load
- **UI polish** — price column repositioned; mobile card touch targets enlarged; `-USD` suffix stripped from crypto symbol display; industry breakdown hides Cost column on mobile; industry rows show unique symbol count badge
- **Deduplication fixes** — mover counts, type tab counts, and industry chip counts now count each symbol only once across multi-lot holdings
- **Chatbot backdrop blur** — page blurs behind the Investment Advisor panel when open

### February 2026
- **Investment Advisor chatbot** — floating portfolio-aware chat panel with multi-LLM support, streaming responses, markdown rendering, and suggested starter questions
- **AI analysis persistence** — LLM portfolio commentary persisted to Redis; survives page reloads
- **Default dark mode** — new visitors start in dark mode; preference saved to `localStorage`
- **Password gate** — lightweight client-side access control with session persistence via `sessionStorage`

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Client state | Zustand v5 |
| Data fetching | SWR |
| Stock/crypto data | yahoo-finance2 |
| Persistence | Upstash Redis |
| AI (streaming) | Vercel AI SDK (`ai` + `@ai-sdk/*`) |
| AI providers | Gemini 3.8 Flash · Claude Sonnet 5 · Claude Sonnet 5.5 · Claude Opus 5 |
| Rate limiting | @upstash/ratelimit |
| Deployment | Vercel |

---

## Design Decisions

**No external charting library** — all charts (donut, trend line, stock price) are hand-rolled SVG with React. This keeps the bundle lean and gives full control over interaction behavior and styling.

**Redis as the source of truth** — holdings, portfolio snapshots, AI analysis results, and macro context are stored server-side in Redis. The portfolio is accessible from any device and survives browser cache clears. Zustand is used purely for in-memory UI state between renders.

**Manual refresh, not polling** — quotes are not auto-refreshed on a timer. The user explicitly triggers a refresh, which keeps Yahoo Finance API usage low and avoids stale-data surprises mid-session.

**One codebase, three portfolios** — every portfolio-scoped API route takes `?portfolio=ryo|joey|shela` (missing → `ryo`, unknown → `400`, so a typo can never write to the wrong person). Redis keys are namespaced per person, and Ryo's keys keep their original un-prefixed names so pre-existing data needed no migration:

| Data | Ryo | Joey / Shela |
|---|---|---|
| Holdings | `portfolio:holdings` | `portfolio:<id>:holdings` |
| Daily snapshots | `portfolio:snapshots` | `portfolio:<id>:snapshots` |
| AI analysis cache | `portfolio:analysis` | `portfolio:<id>:analysis` |

Macro context (`portfolio:macro-context`) is shared. Components that hold per-person state (charts, analysis, chatbot, holdings table) are keyed by the active portfolio so switching remounts them cleanly.

**Snapshots on demand** — each quote refresh writes a daily snapshot to Redis. This builds up a historical record over time that powers the trend chart, without requiring any scheduled jobs or background workers.

**Three AI providers behind a unified SDK** — Gemini, Claude Sonnet, and Claude Opus are registered in `src/lib/ai-providers.ts` and accessed through the Vercel AI SDK's `streamText`. Adding a new provider is a one-entry change to the registry. Responses stream token-by-token so the UI renders progressively.

**Structured analyst persona, not a generic prompt** — both the English and Chinese system prompts encode a specific investment policy (buy-and-hold, NJ tax rules, no derivatives) and a six-part output structure. This produces consistent, actionable analysis rather than generic commentary. Per-lot purchase dates and ST/LT classification are injected into every prompt so tax cost estimates are based on actual hold times.

**Macro context is user-maintained data** — market commentary injected into AI prompts lives in Redis and is editable via Admin. It is never hardcoded in prompt text, so it doesn't go stale between deploys.

**Server-side auth, with rate limiting as a second layer** — `src/proxy.ts` rejects every `/api/*` request (except `/api/auth`) without a valid HMAC-signed session cookie, and the page renders nothing portfolio-related until the cookie verifies. Login attempts are limited to 8 per 15 minutes per IP, and the AI routes keep their 20 requests/hour per-IP limit to cap token burn.

**Tailwind v4 with CSS design tokens** — the entire design system (colors, spacing, dark/light themes) is defined in `globals.css` using `@theme`. There is no `tailwind.config.js`.

**Optimistic mutations** — adding, editing, and deleting holdings update the UI immediately. If the server request fails, the UI rolls back to the last known good state from Redis.

---

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── analysis/      # AI analysis endpoint (streaming, rate-limited)
│   │   ├── auth/          # Login (POST, rate-limited) / logout (DELETE) — the only unauthenticated API route
│   │   ├── chat/          # Streaming Investment Advisor chatbot endpoint
│   │   ├── history/       # Per-symbol price history
│   │   ├── holdings/      # CRUD for portfolio holdings (?portfolio=ryo|joey|shela|rj)
│   │   ├── macro-context/ # Admin read/write for market commentary
│   │   ├── news/          # Market and portfolio news
│   │   ├── portfolio/     # Snapshot read/write
│   │   ├── quotes/        # Batch live price fetching
│   │   └── search/        # Symbol search (Yahoo Finance)
│   ├── page.tsx           # Server component — verifies session; login screen or SSR initial holdings
│   ├── layout.tsx
│   └── ...
├── proxy.ts               # Rejects every /api/* request without a valid session cookie (401)
├── components/
│   ├── Dashboard.tsx          # Top-level client shell
│   ├── PortfolioSummary.tsx
│   ├── HoldingsSection.tsx    # Holdings table + mobile cards; grouping, sorting, filtering
│   ├── HoldingRow.tsx         # HoldingTableRow, GroupSummaryTableRow, GroupCard, HoldingCard
│   ├── ChartsView.tsx         # All three SVG charts
│   ├── AnalysisTab.tsx        # News + AI analysis layout
│   ├── AIAnalysis.tsx         # LLM analysis panel; provider selector
│   ├── InvestmentChatbot.tsx  # Floating portfolio-aware chatbot; provider selector
│   ├── MacroContextModal.tsx  # Admin editor for Redis-backed macro commentary
│   ├── ImportPickerModal.tsx  # Picker modal routing to CSV or historical import
│   ├── EditPurchaseDatesModal.tsx  # Bulk purchase date editor
│   ├── ConfirmModal.tsx       # Reusable typed-confirmation dialog
│   ├── Toasts.tsx             # Global toast notification system
│   ├── MarketNews.tsx / PortfolioNews.tsx
│   ├── AddHoldingModal.tsx
│   ├── CSVImportModal.tsx
│   ├── HistoricalImportModal.tsx
│   ├── PasswordGate.tsx       # Login form (shown only when logged out)
│   └── SymbolSearch.tsx       # Autocomplete ticker search
├── hooks/
│   ├── usePortfolio.ts    # Composites holdings + live quotes → HoldingWithMetrics[]
│   └── useQuotes.ts
├── lib/
│   ├── auth.ts            # HMAC-signed session cookie create/verify (Web Crypto)
│   ├── yahoo.ts           # Yahoo Finance singleton
│   ├── redis.ts           # Upstash Redis singleton
│   ├── holdings-service.ts
│   ├── portfolios.ts      # Portfolio ids, labels, per-portfolio Redis keys, ?portfolio= parsing
│   ├── ai-providers.ts    # Provider registry (Gemini, Claude Sonnet, Claude Opus)
│   ├── prompts.ts         # All AI prompt text and builders
│   ├── ratelimit.ts       # @upstash/ratelimit config (20 req/hr per IP)
│   ├── macro-context.ts   # Redis read/write for macro commentary
│   ├── portfolio-server.ts # Server-side holdings + quotes assembly
│   ├── crypto-symbols.ts  # BTC → BTC-USD symbol mapping
│   ├── calculations.ts
│   ├── formatters.ts
│   └── types.ts
└── store/
    └── portfolioStore.ts  # Zustand store (in-memory only)
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- An [Upstash Redis](https://upstash.com) database (free tier works)
- At least one AI API key (see below)

### Environment Variables

Create a `.env.local` file in the project root:

```env
UPSTASH_REDIS_REST_URL=your_upstash_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_token

# AI providers — at least one required; set all to enable provider switching in the UI
GEMINI_API_KEY=your_google_ai_studio_key    # Gemini 3.8 Flash
ANTHROPIC_API_KEY=your_anthropic_key        # Claude Sonnet 5 / 5.5 + Opus 5

# Login password, checked server-side. Required in production (requests are rejected without it);
# in local dev, leave blank to disable the login. Never prefix it with NEXT_PUBLIC_.
DASHBOARD_PASSWORD=your_password
# Optional: separate key for signing session cookies (defaults to DASHBOARD_PASSWORD)
AUTH_SECRET=
# Optional: bearer token for GET /api/day-change (returns only today's net dollar change); unset = 401
DAY_CHANGE_TOKEN=
```

Get keys at: [aistudio.google.com](https://aistudio.google.com) · [console.anthropic.com](https://console.anthropic.com)

### Running Locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Deploying to Vercel

1. Push the repo to GitHub
2. Import into Vercel
3. Add the environment variables above in the Vercel project settings
4. Deploy

The Upstash Redis integration is available directly in the Vercel Storage dashboard if you prefer to provision it from there.
