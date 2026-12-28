# Architecture: the shared Cloudflare Pages + D1 pattern

This document describes, at a design level, how the six Black AI Studio kits are put together. It intentionally contains no kit source code. The production source is sold at [Black AI Studio](https://blackaistudio.gumroad.com); the live demos are linked from the [Demo Hub](https://blackai-kits-hub.pages.dev).

## 1. Pieces

| Piece | Role | Used by |
|---|---|---|
| Vite + React 19 + TypeScript SPA | Public pages, admin UI, embed views | All 6 kits |
| One config file (`src/config/...`) | Brand name, copy, colors, domain, categories | All 6 kits |
| Cloudflare Pages | Hosts the built static assets | All 6 kits |
| Pages Functions (`functions/`) | JSON API, admin API, redirects | Kits 02–06 |
| Cloudflare D1 (SQLite) | Persistent storage, created from `schema.sql` | Kits 02–06 |
| Cron Worker | Scheduled uptime checks written into D1 | Kit 05 |
| Embed script or iframe routes | Placing a widget on someone else's site | Kits 01, 02, 03, 05 |

The calculator kit (01) has no backend: every calculator is computed in the browser, and each one has a chrome-free `/embed/<slug>` route meant to be framed.

## 2. Mode A and Mode B

Every data-backed kit can run in two modes from the same frontend build.

**Mode A — browser sandbox.** No D1 binding and no Functions. The frontend calls its API; when the response is missing or is not JSON (for example, Pages serves the SPA shell for an unknown path), the app switches to bundled seed data and keeps visitor actions in `localStorage`. This is how local preview and all public demos run: nothing is shared between visitors, and there is no database to pollute or pay for.

**Mode B — deployed.** The buyer creates a D1 database, applies `schema.sql`, binds it in `wrangler.jsonc`, sets the `ADMIN_TOKEN` secret, and deploys. The same frontend now gets JSON from Pages Functions and reads and writes D1. The status kit additionally deploys its Cron Worker if scheduled checks are wanted.

The switch is driven by what the API returns, so there is no separate "demo build" of the application logic.

## 3. Data model patterns

The schemas are small and relational. The recurring patterns:

- **Uniqueness where duplicates would be wrong.** Waitlist emails and referral codes are `UNIQUE`; short-link slugs are `UNIQUE`.
- **Composite keys for dedupe.** Feature votes use `PRIMARY KEY (request_id, voter_hash)`, so one voter can hold at most one vote per request. Daily uptime uses `PRIMARY KEY (service_id, day)`.
- **Constrained enums.** Status, category, rating and featured flags are limited with `CHECK`, so bad values are rejected by the database even if a client is buggy.
- **Cascading children.** Votes belong to requests, clicks belong to links, checks and daily rows belong to services, incident updates belong to incidents, all with `FOREIGN KEY ... ON DELETE CASCADE`.
- **Indexes on read paths.** Status + vote ordering, published dates, referral lookups, click day, referrer and UTM source.
- **Append-only logs plus rollups.** Uptime checks and short-link clicks are appended; dashboards aggregate them (for example, a 14-day click window or 90-day uptime bars).

Schema changes are applied by running the shipped `schema.sql` with `wrangler d1 execute`. The files use `CREATE TABLE IF NOT EXISTS`, so re-running them on an existing database is safe.

## 4. Request handling

**Public reads** return only what a visitor should see. For example, the waitlist status endpoint returns a masked email, and public testimonial reads return approved items only.

**Public writes** (votes, reviews, signups, feature requests) validate and normalize input on the server. Forms that accept free text include a hidden honeypot field so simple bots are dropped; the changelog and testimonial submission endpoints also apply a per-IP rate limit. Where an IP is needed for abuse checks or analytics it is stored as a hash, not raw; the short-links kit uses a daily-rotating salt.

**Voting identity** uses a random id in an `HttpOnly` cookie. The server stores a SHA-256 hash derived from that id, and the vote counter only moves when the insert or delete actually changed a row, so repeated clicks don't drift the count. This is good enough to prioritize feature requests; it is not ballot-grade, because clearing cookies creates a new identity.

**Admin APIs** require a Bearer `ADMIN_TOKEN` and compare it in constant time. Several kits keep the admin API disabled until the token is configured and meets a minimum length, so a missing secret fails closed rather than leaving the admin open.

**Outbound URLs** that the server will fetch or redirect to (status checks, short-link destinations) must be `https` and are rejected if they point at localhost, private address ranges, IPv6 literals or metadata addresses. The status checker fetches with manual redirect handling so a redirect can't send the probe somewhere blocked.

## 5. Embedding on other sites

There are two embedding styles:

- **Iframe embeds** (calculator `/embed/<slug>`, testimonial wall / carousel / badge, status badge). An iframe is its own document, so the host page's CSS does not reach it. The testimonial embeds report their height to the host with `postMessage`; each message carries a widget id, and the host listener checks both the id and `event.origin`, so several embeds on one page resize independently.
- **Script embed** (changelog "What's New" drawer). One `<script>` tag loads a small widget that attaches an open Shadow DOM and resets inherited styles with `:host { all: initial }`. It builds elements with DOM APIs rather than `innerHTML`, allows only `http`/`https` links, and validates its accent color. It reads the changelog JSON feed, falls back to a static JSON file if the API is unavailable, and the feed is served with permissive CORS so other domains can load it.

## 6. Kit-specific notes

- **Changelog & voting:** upvote board, roadmap columns, changelog feed, Shadow DOM drawer.
- **Testimonials:** collection form, moderation states (`pending`, `approved`, `rejected`), three embed layouts, optional static-JSON operation.
- **Waitlist:** queue position is computed on read from join order and referral count, with flagged rows getting no referral bonus. Same-IP referrals, repeated IPs and disposable domains are flagged.
- **Status page:** services, checks, daily uptime, incidents and updates, maintenance windows. The Cron Worker (every 5 minutes in the shipped config) records checks and can post a webhook alert on status change. Known limits: a single failed request marks a major outage, with no retry and no second region.
- **Short links:** edge 302 redirects, click logging that does not delay the redirect (`waitUntil`), UTM builder, SVG QR codes, link-in-bio page.

## 7. Deploy outline (Mode B)

1. `npm install` and run the dev server to preview in Mode A.
2. Edit the single config file to rebrand (or let the bundled rebrand skill do it).
3. Create the D1 database, apply `schema.sql`, bind it, set `ADMIN_TOKEN`, deploy to Cloudflare Pages. Deploy the Cron Worker for the status kit if you want scheduled checks.

Each purchased kit includes the exact commands, `wrangler.jsonc`, `schema.sql`, a 3-step START-HERE guide, and 3 Claude Code Skills for rebranding, adding content and deploying.

---

Black AI Studio · Support: business@hongzhaotech.com
