# Self-Hosted Cloudflare Kits — Demos & Architecture

Six small tools that SaaS products usually rent by the month, rebuilt as source-code kits you deploy on your own Cloudflare Pages account: embeddable calculators, a testimonial wall, a public changelog with feature voting, a referral waitlist, a status page with uptime history, and branded short links with a link-in-bio page and UTM analytics.

This repository holds the **public architecture notes, the live demo links, and one minimal illustrative embed snippet**. It does **not** contain the production source of any kit. The full source kits are sold by [Black AI Studio](https://blackaistudio.gumroad.com).

**Try everything first, no signup:** [Live Demo Hub](https://blackai-kits-hub.pages.dev)

> The public demos run in **browser sandbox Mode A**: static builds with no database behind them. Votes, reviews, signups, test link clicks and status-admin edits stay in your own browser. **Mode B** (Cloudflare Pages Functions + D1 persistence) turns on when you deploy a kit yourself with D1 bound and `ADMIN_TOKEN` set. The status demo has no Cron Worker attached, so it is not checking a live endpoint. The calculator kit is browser-only by design, so its demo is the full product.

## Stack

- **Frontend:** Vite + React 19 + strict TypeScript. Brand, copy and links live in one config file per kit.
- **Backend (5 of 6 kits):** Cloudflare Pages Functions for the JSON API, Cloudflare D1 (SQLite) for storage.
- **Status kit extra:** a separate Cron Worker that checks `https` endpoints on a schedule and writes results into the same D1 database.
- **Calculator kit:** static only, no backend.
- **Hosting:** designed for the Cloudflare Pages + D1 free tiers.

## The six kits

| # | Kit | Live demo | Source kit | Hosted SaaS it replaces |
|---|---|---|---|---|
| 01 | Embeddable Calculator Site Kit | [blackai-calc-demo.pages.dev](https://blackai-calc-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/embeddable-calculator-site-kit/LAUNCH20) | Calconic (Light $6/mo) |
| 02 | Testimonial Wall & Collector Kit | [blackai-testimonials-demo.pages.dev](https://blackai-testimonials-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/testimonial-wall-collector-kit/LAUNCH20) | Senja (Starter $29/mo) |
| 03 | Public Changelog, Roadmap & Feature Voting Kit | [blackai-changelog-demo.pages.dev](https://blackai-changelog-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/changelog-roadmap-voting-kit/LAUNCH20) | Canny (Pro $79/mo, billed yearly) |
| 04 | Self-Hosted Waitlist & Referral Queue Kit | [blackai-waitlist-demo.pages.dev](https://blackai-waitlist-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/waitlist-referral-queue-kit/LAUNCH20) | LaunchList (Collect $19/mo) |
| 05 | Self-Hosted Status Page & Uptime Monitor Kit | [blackai-status-demo.pages.dev](https://blackai-status-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/self-hosted-status-page-uptime-monitor-kit/LAUNCH20) | Instatus (Pro $20/mo) / Statuspage (Hobby $29/month) |
| 06 | Self-Hosted Short Links, Link-in-Bio & UTM Analytics Kit | [blackai-shortlinks-demo.pages.dev](https://blackai-shortlinks-demo.pages.dev) | [Gumroad](https://blackaistudio.gumroad.com/l/short-links-utm-analytics-kit/LAUNCH20) | Dub.co (Pro $24/mo) / Bitly ($29/mo) |

SaaS prices are the paid entry tiers checked on each vendor's pricing page on Dec 28, 2026. Most of these tools also have free tiers with limits.

### Pricing

| License | List price | With `LAUNCH20` (20% off) | What it covers |
|---|---|---|---|
| Solo Builder License | $39 per kit, one-time | $31.20 per kit | Personal projects and your own single-company products, unlimited domains you own |
| Agency / Unlimited Client License | $79 per kit, one-time | $63.20 per kit | Everything in Solo, plus unlimited client deployments and white-label delivery for that one kit |
| [Self-Hosted Founder Stack — 6-Kit Solo Bundle](https://blackaistudio.gumroad.com/l/self-hosted-founder-stack-bundle/LAUNCH20) | $99 launch price | $79.20 | All 6 kits, 01–06 ($234 bought separately, save $135). Solo: your own and single-company projects |
| [Self-Hosted Founder Stack — 6-Kit Agency / Unlimited Client License](https://blackaistudio.gumroad.com/l/self-hosted-founder-stack-bundle/LAUNCH20) | $199 | $159.20 | All 6 kits for unlimited paying-client deployments and white-label delivery ($474 bought separately, save $275), including `CLIENT-HANDOFF-CHECKLIST.md`. Choose **Agency / Unlimited Client License** at checkout |
| [All-Access Pass v1.4.1](https://blackaistudio.gumroad.com/l/all-access-bundle/LAUNCH20) | $179 | $143.20 | All 6 self-hosted kits, including Kit 06 Short Links, plus 12 founder & agent kits (18 kits). Solo license: personal and single-company use; client projects need the $199 Founder Stack Agency license |

The Gumroad links in this README open checkout with promo code `LAUNCH20` already applied (20% off). If the discount does not show, enter `LAUNCH20` manually in the discount field. Neither license allows reselling or redistributing the raw source.

## Architecture at a glance

```mermaid
flowchart LR
  subgraph A["Mode A — browser sandbox (public demos, local preview)"]
    V1["Visitor browser"] --> SPA1["React 19 SPA"]
    SPA1 -->|"API missing or not JSON"| SEED["Bundled seed JSON"]
    SPA1 --> LS["localStorage<br/>(votes, reviews, signups,<br/>test clicks, admin edits)"]
  end

  subgraph B["Mode B — deployed by the buyer"]
    V2["Visitor / customer site"] --> PAGES["Cloudflare Pages<br/>static assets"]
    V2 -->|"embed: iframe or<br/>Shadow DOM script"| PAGES
    PAGES --> FN["Pages Functions<br/>functions/api/*"]
    ADMIN["Admin UI"] -->|"Bearer ADMIN_TOKEN<br/>(constant-time compare)"| FN
    FN --> D1[("Cloudflare D1<br/>schema.sql")]
    CRON["Cron Worker<br/>(status kit only)"] -->|"scheduled https checks"| D1
    R["Short link /r/slug<br/>(short-links kit)"] --> FN
    FN -->|"302 + click log via waitUntil"| R
  end
```

Mode A is the same frontend with no database bound: it detects that the API isn't answering with JSON and falls back to seed data plus `localStorage`. Mode B is the same frontend with Pages Functions and D1 behind it.

More detail: [ARCHITECTURE.md](ARCHITECTURE.md).

## Why buy instead of prompting from scratch with AI?

Fair question. Claude Code or Cursor can produce a working changelog or waitlist page quickly, and if you enjoy building these, you should. What takes the weekend is not the first working version. It is the edge cases that only appear once real visitors, a second embed, or a hostile request shows up. These are the five that the kits already handle:

1. **D1 schema with the constraints in the database, not only in the UI.** Votes are deduplicated by `PRIMARY KEY (request_id, voter_hash)`, so a double click can't count twice. Emails and short-link slugs are `UNIQUE`. Status values and ratings are limited with `CHECK`. Child rows use `FOREIGN KEY ... ON DELETE CASCADE`, and the lookup columns have indexes. Each data kit ships a ready `schema.sql`.
2. **Admin auth and input validation.** Admin APIs compare the Bearer `ADMIN_TOKEN` in constant time, and some kits refuse to enable the admin API at all until the token is set and long enough (fail closed). Public forms validate input and add honeypot fields; the changelog and testimonial forms also rate-limit submissions per IP. The status checker and the short-link redirector reject destinations that point at localhost, private ranges, IPv6 literals or metadata addresses.
3. **Embeds that survive someone else's website.** The changelog "What's New" drawer is one script tag that renders inside an open Shadow DOM with `:host { all: initial }`, so the host page's CSS can't restyle it. It builds DOM nodes instead of assigning `innerHTML` and only allows `http`/`https` links. The testimonial, calculator and status-badge embeds use iframes, and the testimonial embeds resize themselves with `postMessage`, tagging each message with a widget id and checking `e.origin` so two embeds on one page don't resize each other.
4. **Two runtimes from one codebase.** Mode A runs with zero database for instant previews and demos; Mode B binds D1 for real persistence. You can rebrand and review a kit locally before creating any Cloudflare resource.
5. **Setup that doesn't depend on reading the whole codebase.** Every kit has a 3-step START-HERE guide (preview, rebrand in one config file, deploy) and 3 bundled Claude Code Skills for rebranding, adding content and deploying.

Bugs found and fixed while auditing the kits, as examples of what "works on my machine" misses: a voter hash that differed between the first visit and later visits, so un-voting silently failed; a malformed `Cookie` header that threw and returned a 500; iframe resize collisions when two widgets share a page; and an unmasked email on the public waitlist status endpoint.

## Preview the deliverable before you buy

Digital downloads are final sale, with one exception: the 14-Day Cloudflare Deploy Guarantee. Follow `START-HERE.md`. If you still cannot deploy Mode B on Cloudflare Pages + D1, email business@hongzhaotech.com within 14 days and we will fix it or refund you. Here is a read-only look at what a kit ZIP actually contains. Only file names, the brand config values and checklist headings are shown; no application source or backend code is included.

**Folder structure — Kit 02 Testimonial Wall & Collector Kit (v1.0.1)**

```text
testimonial-wall-collector-kit/
├── START-HERE.md                 # 3-step guide: preview, rebrand, deploy
├── INSTALL-WITH-CLAUDE.md        # same setup, driven by Claude Code
├── README.md
├── LICENSE.txt
├── .claude/
│   └── skills/
│       ├── deploy-cloudflare/SKILL.md
│       ├── import-testimonials/SKILL.md
│       └── rebrand-wall/SKILL.md
├── index.html                    # page title, description, favicon
├── package.json
├── schema.sql                    # D1 tables for reviews
├── wrangler.jsonc                # Pages project + D1 binding
├── vite.config.ts
├── tsconfig.json, tsconfig.app.json, tsconfig.node.json, tsconfig.functions.json
├── .dev.vars.example             # local ADMIN_TOKEN placeholder
├── .gitignore
├── public/
│   └── _redirects
├── functions/
│   └── api/
│       ├── admin.ts              # admin API (moderation)
│       └── testimonials.ts       # public reviews API
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── config/
    │   └── site.ts               # the one file you edit to rebrand
    ├── data/
    │   └── testimonials.json     # sample reviews (Mode A)
    ├── components/
    │   ├── Header.tsx
    │   ├── StarRating.tsx
    │   └── TestimonialCard.tsx
    ├── lib/
    │   ├── api.ts
    │   ├── csv.ts
    │   ├── embed.ts
    │   └── types.ts
    ├── pages/
    │   ├── WallPage.tsx
    │   ├── CollectPage.tsx
    │   ├── AdminPage.tsx
    │   ├── EmbedPage.tsx
    │   └── EmbedBuilderPage.tsx
    └── styles/
        └── app.css
```

**Rebranding is one config file — `src/config/site.ts`, before and after (excerpt)**

```diff
 export const siteConfig: SiteConfig = {
-  brandName: "Craftline",
-  brandMonogram: "CL",
-  domain: "https://reviews.example.com",
-  dataMode: "static",
-  headline: "Loved by builders who ship every week.",
+  brandName: "Your Client Co.",
+  brandMonogram: "YC",
+  domain: "https://reviews.yourclient.com",
+  dataMode: "d1",
+  headline: "What our customers say about us.",
   // palette, tags and embed defaults continue below
 };
```

**Agency handoff checklist — `CLIENT-HANDOFF-CHECKLIST.md` headings (Founder Stack Agency license)**

```text
CLIENT HANDOFF CHECKLIST — Agency White-Label Delivery (6-Kit Founder Stack)
  Per-kit table: project folder, D1 database / binding, public Mode B check, admin, embed
  1 · Pre-handoff: brand & config swap
  2 · Cloudflare setup on the client's account
  3 · Security & live smoke test
  4 · Client handoff packet (copy & fill)
```

## Illustrative embed snippet

[`examples/mode-a-embed.html`](examples/mode-a-embed.html) is a small, original host page that shows how a public demo embed is placed on another site with an `<iframe>`. It points at the public calculator demo and is only an illustration of the embedding pattern.

## What's in this repo

| File | Purpose |
|---|---|
| `README.md` | Overview, kit table, architecture diagram, "why buy" notes |
| `ARCHITECTURE.md` | Deeper walkthrough of the shared Cloudflare Pages + D1 pattern |
| `examples/mode-a-embed.html` | Minimal illustrative iframe embed of a public demo |
| `LICENSE` | MIT, applies to the documentation and example in this repo only |

**Free starter and live Mode B proof**

- Free Cloudflare Pages + D1 starter ($0+): https://blackaistudio.gumroad.com/l/qghqe
- Live Mode B proof recording: https://blackai-kits-hub.pages.dev/#mode-b-proof
- Live Mode B site: https://blackai-modeb-proof.pages.dev/

## Links

- Live Demo Hub: https://blackai-kits-hub.pages.dev
- Live Mode B proof: https://blackai-modeb-proof.pages.dev/
- Free starter: https://blackaistudio.gumroad.com/l/qghqe
- Store: https://blackaistudio.gumroad.com
- Support: business@hongzhaotech.com

---

Black AI Studio
