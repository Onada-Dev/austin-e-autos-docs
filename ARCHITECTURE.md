# Architecture
# AustinEAutos Content Engine v2.0

**Stack:** Next.js 14 / TypeScript / Prisma / Supabase / Inngest / Vercel
**Status:** Live in Production — [austin-e-autos-app.vercel.app](https://austin-e-autos-app.vercel.app)

---

## System Overview

The Content Engine is a serverless Next.js application hosted on Vercel. It runs a daily automated pipeline orchestrated by Inngest that scrapes inventory, detects changes, generates content, and delivers approval emails.

```
┌──────────────────────────────────────────────────────────┐
│                      VERCEL (Hosting)                     │
│                                                          │
│   Next.js App (App Router)                               │
│   ├── API Routes (pipeline trigger, health check)        │
│   ├── Image Generation (Satori → PNG)                    │
│   └── Inngest Handler (receives + executes functions)    │
│                                                          │
└──────────┬───────────┬──────────────┬────────────────────┘
           │           │              │
    ┌──────▼──────┐ ┌──▼──────────┐ ┌▼────────────┐
    │  Supabase   │ │ Vercel Blob │ │   Sentry    │
    │ (PostgreSQL)│ │  (Images)   │ │ (Monitoring)│
    └─────────────┘ └─────────────┘ └─────────────┘

External Services:
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  Inngest │  │  Apify   │  │ OpenAI   │  │  Resend  │
│  (Cron)  │  │ (Scraper)│  │ (GPT-4o) │  │  (Email) │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

---

## Pipeline Flow

The core pipeline runs as an Inngest step function. Each step is independently retriable — if image generation fails, it retries that step without re-running the scraper or AI generation.

```
8:00 AM CST — Inngest cron triggers pipeline
       │
       ▼
1. SCRAPE — Fetch latest inventory from Apify dataset
       │     ~100 vehicles as validated JSON
       ▼
2. COMPARE — Look up each vehicle in the database
       │
       ├── NEW_ARRIVAL ────► Insert vehicle record
       ├── PRICE_DROP ─────► Update price, record history
       └── STILL_AVAILABLE ► Update last_seen timestamp
       │
       │  (Rate limit: max N vehicles per run)
       ▼
3. GENERATE COPY — GPT-4o produces 5 platform captions
       │              Structured JSON output, Zod-validated
       ▼
4. GENERATE IMAGE — Satori renders 1200x1200 branded PNG
       │               Upload to Vercel Blob CDN
       ▼
5. SEND EMAIL — Resend delivers approval email
       │           Inline image + all 5 captions
       ▼
6. LOG POST — Insert post record, update vehicle flags
```

Steps 3-6 repeat for each qualifying vehicle (up to the configured rate limit).

---

## Component Breakdown

### Scraper (`src/pipeline/scraper.ts`)
Fetches the latest dataset from Apify's REST API. The Apify actor (pre-existing) crawls austineautos.com and extracts vehicle details. The scraper validates each record against a Zod schema before passing it downstream.

### Comparator (`src/pipeline/comparator.ts`)
The core business logic. Queries all active vehicles from the database and compares them against the scraped data by stock number:
- **New vehicles** → classified as NEW_ARRIVAL, inserted into DB
- **Price decreased** → classified as PRICE_DROP, price updated, history recorded
- **Same or higher price** → classified as STILL_AVAILABLE, last_seen updated
- **Missing from scrape** → flagged as potentially sold, deactivated after threshold

### Content Generator (`src/pipeline/content-generator.ts`)
Calls OpenAI GPT-4o with structured JSON output mode. The system prompt combines the SOUL.md brand voice with platform-specific formatting instructions. Each call produces copy for all 5 platforms in a single request, validated against a Zod schema.

### Image Generator (`src/pipeline/image-generator.ts`)
Uses Satori (HTML/CSS → SVG) and @vercel/og (SVG → PNG) to render a branded 1200x1200 image. The template includes the vehicle's photo, name, price, a content type badge, and a red brand bar. The resulting PNG is uploaded to Vercel Blob and the public URL is stored.

### Email Sender (`src/pipeline/email-sender.ts`)
Builds a branded HTML email using React Email components and sends it via Resend. The email includes the generated image inline, all 5 platform captions in labeled sections, and a link to the vehicle listing.

### Post Logger (`src/pipeline/post-logger.ts`)
Inserts a Post record in the database with all generated content and the image URL. Updates the vehicle's posting flags (`postedNewArrival`, `postedPriceDrop`) to prevent duplicate posts.

---

## Infrastructure

| Service | Role | Why This Choice |
|---------|------|-----------------|
| **Vercel** | Hosting + serverless functions | Next.js native, auto-scaling, zero-config deploys |
| **Supabase** | PostgreSQL database | Managed Postgres, existing account, connection pooling |
| **Inngest** | Pipeline orchestration | Serverless cron, step functions with retries, no Redis needed |
| **Vercel Blob** | Image storage | CDN-backed, integrated with Vercel, simple API |
| **Apify** | Web scraping | Existing actor already built and proven for this dealership |
| **OpenAI** | AI content generation | GPT-4o structured output mode for reliable JSON responses |
| **Resend** | Transactional email | Modern API, React Email support, good deliverability |
| **Sentry** | Error monitoring | Free tier, captures pipeline errors with context |

---

## Data Model

Four tables in PostgreSQL via Prisma ORM:

### Vehicle
Tracks every vehicle seen in inventory. Key fields: `stockNumber` (unique), year/make/model/trim, `price`, `originalPrice`, `mileage`, `imageUrls` (JSON array), `fuelType`, `firstSeen`, `lastSeen`, `isActive`, and posting flags (`postedNewArrival`, `postedPriceDrop`, `postedSold`).

### Post
Logs every piece of generated content. Links to a Vehicle and optionally a PipelineRun. Stores all 5 platform captions (`igCaption`, `fbPost`, `xPost`, `tiktokCaption`, `reelScript`), the `imageUrl`, `contentType`, and approval tracking (`approved`, `approvedAt`, `emailSentAt`).

### PriceHistory
Records every price change for a vehicle. Simple append-only table: `vehicleId`, `price`, `recordedAt`. Used to show price drop amounts in generated content.

### PipelineRun
Logs each pipeline execution with stats: `vehiclesScraped`, `newArrivals`, `priceDrops`, `postsGenerated`, `status`, `durationMs`, and any `errors` (JSON). Used by the dead man's switch to verify the pipeline ran successfully.

```
Vehicle ──1:many──► Post
Vehicle ──1:many──► PriceHistory
PipelineRun ──1:many──► Post
```

---

## Orchestration

### Daily Pipeline (Inngest Cron)
Runs at `0 14 * * *` (8:00 AM CST / 14:00 UTC). Each step in the pipeline is a durable Inngest step — if a step fails, Inngest retries it with exponential backoff without re-running earlier steps.

### Manual Trigger
`POST /api/pipeline/run` endpoint triggers the same pipeline on demand, useful for testing or re-running after a fix.

### Dead Man's Switch
A separate Inngest function runs daily at midnight UTC (6:00 PM CST). It checks whether a successful pipeline run exists for that day. If not, it sends an alert email.

---

## External Integrations

| Integration | How It's Used | Authentication |
|-------------|--------------|----------------|
| **Apify** | REST API to fetch latest scraper dataset | API token in env var |
| **OpenAI GPT-4o** | Chat completions with JSON output mode | API key in env var |
| **Resend** | Send transactional approval emails | API key in env var |
| **Vercel Blob** | Upload generated images, get public CDN URLs | Read/write token in env var |

---

## Project Structure

```
austin-e-autos-app/
├── src/
│   ├── app/api/          # API routes (health, pipeline trigger, Inngest handler)
│   ├── lib/              # Client wrappers (Apify, OpenAI, Resend, Blob, DB, env)
│   ├── pipeline/         # Pipeline modules (scraper, comparator, content-gen, image-gen, email, logger)
│   ├── templates/        # Satori image template, React Email template
│   ├── prompts/          # GPT-4o system prompt and content type builders
│   ├── types/            # TypeScript + Zod schemas (vehicle, content, pipeline)
│   └── config/           # Site config and pipeline config
├── prisma/               # Database schema
├── tests/                # Unit tests (comparator, content validation, scraper)
├── inngest.config.ts     # Inngest client setup
└── .github/workflows/    # CI (lint, typecheck, test)
```

---

## Deployment Notes

Key lessons from production deployment:

- **Lazy client initialization** — SDK clients (OpenAI, Resend) must not be created at module scope in Next.js. Vercel's build step imports all modules for page data collection, triggering env validation before runtime env vars exist. Use lazy getter functions instead.
- **Apify authentication** — The Apify REST API uses `?token=` query parameters, not `Authorization: Bearer` headers.
- **Vercel Blob store** — Must be created as **Public** (not Private) to support `access: 'public'` uploads. Images need public URLs for email embedding and social media use.
- **Env var changes require redeploy** — Updating environment variables on Vercel does not take effect until a new deployment is created.

---

*Built by [Onada Bros](mailto:bryan@onadabros.com)*
