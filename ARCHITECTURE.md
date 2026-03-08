# Architecture
# AustinEAutos Content Engine v2.1

**Stack:** Next.js 14 / TypeScript / Prisma / Supabase / Inngest / Vercel
**Status:** Live in Production — [austin-e-autos-app.vercel.app](https://austin-e-autos-app.vercel.app)

---

## System Overview

The Content Engine is a serverless Next.js application hosted on Vercel. It runs a daily automated pipeline orchestrated by Inngest that scrapes dealership inventory, detects changes, generates AI-powered social media content, delivers approval emails, and distributes scheduled posts to Metricool for publishing across Instagram, Facebook, X, and TikTok.

```
┌───────────────────────────────────────────────────────────────┐
│                       VERCEL (Hosting)                        │
│                                                               │
│   Next.js App (App Router)                                    │
│   ├── API Routes (pipeline trigger, health check)             │
│   ├── Image Generation (Creatomate → PNG → Vercel Blob)       │
│   └── Inngest Handler (receives + executes step functions)    │
│                                                               │
└───────┬──────────┬──────────────┬─────────────────────────────┘
        │          │              │
 ┌──────▼──────┐ ┌▼────────────┐ ┌▼────────────┐
 │  Supabase   │ │ Vercel Blob │ │   Sentry    │
 │ (PostgreSQL)│ │  (Images)   │ │ (Monitoring)│
 └─────────────┘ └─────────────┘ └─────────────┘

External Services:
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  Inngest │ │  Apify   │ │  OpenAI  │ │  Resend  │ │ Metricool│
│  (Cron)  │ │ (Scraper)│ │ (GPT-4o) │ │  (Email) │ │ (Social) │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

**Production URL:** https://austin-e-autos-app.vercel.app
**Database:** Supabase PostgreSQL (`us-west-2`)
**Deployment:** Vercel Pro (auto-deploy on push to `main`)

---

## Pipeline Flow

The core pipeline runs as an Inngest step function. Each step is independently retriable — if image generation fails, it retries that step without re-running the scraper or AI generation.

```
8:00 AM CST — Inngest cron triggers pipeline
       │
       ▼
1. CREATE PIPELINE RUN — Insert PipelineRun record (status: "running")
       │
       ▼
2. SCRAPE INVENTORY — Apify actor fetches latest data
       │                ~92 vehicles, validated with Zod
       ▼
3. COMPARE INVENTORY — Match scraped vehicles against database
       │
       ├── Not in DB ──────────────────────► NEW_ARRIVAL (insert)
       ├── Price decreased ────────────────► PRICE_DROP (update + record history)
       ├── Photos upgraded (< 3 → >= 3) ──► NEW_ARRIVAL (reclassify)
       ├── Same/higher price ──────────────► STILL_AVAILABLE (update lastSeen)
       └── Missing from scrape ────────────► Deactivated (marked sold)
       │
       ▼
4. UPDATE PIPELINE STATS — Write counts to PipelineRun record
       │
       ▼
5. SELECT VEHICLES — Filter out STILL_AVAILABLE
       │               Filter out < 3 images (placeholders)
       │               Sort by priority (NEW_ARRIVAL > PRICE_DROP)
       │               Limit to postsPerRun (default: 2)
       │
       ▼
   ┌─────────────────────────────────────────────────────┐
   │  FOR EACH SELECTED VEHICLE (durable Inngest steps): │
   │                                                     │
   │  a. GENERATE CONTENT — GPT-4o structured JSON       │
   │     │                  5 platform captions           │
   │     ▼                                               │
   │  b. GENERATE IMAGE — Creatomate 1200x1200 PNG        │
   │     │                Upload to Vercel Blob CDN      │
   │     ▼                                               │
   │  c. LOG POST — Insert Post record                   │
   │     │          Update Vehicle posting flags          │
   │     ▼                                               │
   │  d. SEND EMAIL — Resend approval email              │
   │     │            Inline image + 5 captions           │
   │     │            Metricool CTA when configured       │
   │     ▼                                               │
   │  e. DISTRIBUTE — 4 Metricool API calls              │
   │                  One per platform, scheduled ~26h    │
   │                  Skips gracefully if not configured  │
   └─────────────────────────────────────────────────────┘
       │
       ▼
6. FINALIZE PIPELINE RUN — Set status "completed", record duration
```

### Step-by-Step Detail

**1. Create PipelineRun** (`src/pipeline/index.ts`)
Inserts a `PipelineRun` record with `triggerType: "scheduled"` (or `"manual"`) and `status: "running"`. This record tracks the entire execution and is referenced by the dead man's switch.

**2. Scrape Inventory** (`src/pipeline/scraper.ts`)
Calls the Apify REST API to fetch the latest dataset from actor `89fz853XvNkAPXanb`. Each scraped vehicle is validated against a Zod schema. Invalid records are logged and skipped. Returns ~92 valid vehicles.

**3. Compare Inventory** (`src/pipeline/comparator.ts`)
Fetches all vehicles from the database (including inactive) and builds a stock-number lookup map. For each scraped vehicle:
- **Not in DB** → classified as `NEW_ARRIVAL`, inserted into the database
- **Price decreased** → classified as `PRICE_DROP`, price updated, old price recorded in `PriceHistory`
- **Photos upgraded** (had < 3 images, now has >= 3, not yet posted) → reclassified as `NEW_ARRIVAL` — this catches vehicles that initially had placeholder images from the manufacturer
- **Same/higher price** → classified as `STILL_AVAILABLE`, `lastSeen` timestamp updated
- **Missing from scrape** → deactivated (status set to `"sold"`, `isActive` set to `false`)

All upserts run in a Prisma transaction.

**4. Update Pipeline Stats** (`src/pipeline/index.ts`)
Writes `vehiclesScraped`, `newArrivals`, `priceDrops`, and `stillAvailable` counts to the `PipelineRun` record.

**5. Select Vehicles** (`src/pipeline/index.ts` — `selectVehiclesForPosting()`)
Filters out `STILL_AVAILABLE` vehicles (no content needed). Filters out vehicles with fewer than 3 images (placeholder photos from manufacturer listings). Sorts by priority (`NEW_ARRIVAL` first, then `PRICE_DROP`). Limits to `postsPerRun` (default: 2, configurable via `POSTS_PER_RUN` env var).

**6a. Generate Content** (`src/pipeline/content-generator.ts`)
Calls OpenAI GPT-4o with structured JSON output mode. The system prompt combines the SOUL.md brand voice with platform-specific formatting instructions. A single API call produces copy for all 5 platforms (Instagram, Facebook, X, TikTok, Reels). The response is validated against a Zod schema.

**6b. Generate Image** (`src/pipeline/image-generator.ts`)
Uses Creatomate's RenderScript API to render a professional 1200x1200 branded image. The template (`src/templates/creatomate-templates.ts`) builds a JSON composition with: vehicle photo (top 60%, object-fit cover), gradient overlay for depth, content-type badge with drop shadow (e.g., "NEW ARRIVAL" in red, "PRICE DROP" in green, "SOLD" in charcoal), vehicle name in Montserrat Bold, price + mileage in accent color, and a branded footer bar with the dealer logo and website URL. Creatomate renders the image server-side (~3-5 seconds), the result is downloaded from Creatomate's CDN and re-uploaded to Vercel Blob for permanent storage. Falls back to Satori/@vercel/og rendering when `CREATOMATE_API_KEY` is not configured.

**6c. Log Post** (`src/pipeline/post-logger.ts`)
Inserts a `Post` record with all 5 platform captions, the image URL, content type, and link to the `PipelineRun`. Updates the vehicle's posting flags (`postedNewArrival` or `postedPriceDrop`) to prevent duplicate posts.

**6d. Send Email** (`src/pipeline/email-sender.ts`)
Builds a branded HTML email using React Email components and sends it via Resend. The email includes the generated image inline, all 5 platform captions in labeled sections, a link to the vehicle listing, and a "Review in Metricool" CTA button when distribution is active.

**6e. Distribute** (`src/pipeline/distributor.ts`)
Makes 4 independent Metricool API calls — one per platform (Instagram, Facebook, X, TikTok) — each with its own platform-specific caption text. Posts are scheduled ~26 hours ahead to give the operator time to review, edit, or delete from the Metricool dashboard before they go live. The image URL is passed directly in the `media` array with `saveExternalMediaFiles: true` so Metricool fetches and caches it. Each platform failure is caught independently — one failing doesn't block the others. Updates the `Post` record with `distributedAt` and `distributionIds`. Skips entirely when Metricool env vars are not configured.

**7. Finalize PipelineRun** (`src/pipeline/index.ts`)
Sets `status: "completed"`, records `completedAt` timestamp, `postsGenerated` count, and `durationMs`. If any step threw an unrecoverable error, the pipeline is marked `status: "failed"` with the error message stored in the `errors` JSON field.

---

## Component Breakdown

### Scraper (`src/pipeline/scraper.ts`)
Fetches the latest dataset from Apify's REST API. The Apify actor (pre-existing) crawls austineautos.com and extracts vehicle details. Each record is validated against a Zod schema before passing downstream. Authentication uses `?token=` query parameter (not Bearer header).

### Comparator (`src/pipeline/comparator.ts`)
The core business logic. Queries all vehicles from the database (including inactive, to prevent unique constraint errors when deactivated vehicles reappear) and compares them against the scraped data by stock number. Handles four classification paths: new arrival, price drop, photo upgrade (placeholder → real), and still available. Reactivates inactive vehicles that reappear in inventory. Deactivates active vehicles missing from the scrape. Records price history for drops. All database operations run in a Prisma transaction.

### Content Generator (`src/pipeline/content-generator.ts`)
Calls OpenAI GPT-4o with structured JSON output mode. The system prompt combines the SOUL.md brand voice with platform-specific formatting instructions. Each call produces copy for all 5 platforms in a single request, validated against a Zod schema. Uses varied openings to avoid repetitive posts.

### Image Generator (`src/pipeline/image-generator.ts`)
Uses Creatomate's RenderScript API for professional image generation. Renders a branded 1200x1200 PNG with vehicle photo, gradient overlay, content-type badge (with drop shadow), vehicle details in Montserrat Bold, and a branded footer. Content-type color variants: NEW_ARRIVAL (red `#db2121`), PRICE_DROP (green `#16a34a`), JUST_SOLD (charcoal `#333333`). Falls back to Satori/@vercel/og when Creatomate is not configured. The template is defined in `src/templates/creatomate-templates.ts`; the Satori fallback is in `src/templates/vehicle-image.tsx`.

### Post Logger (`src/pipeline/post-logger.ts`)
Inserts a `Post` record in the database with all generated content and the image URL. Updates the vehicle's posting flags (`postedNewArrival`, `postedPriceDrop`) to prevent duplicate posts.

### Email Sender (`src/pipeline/email-sender.ts`)
Builds a branded HTML email using React Email components and sends it via Resend. The email includes the generated image inline, all 5 platform captions in labeled sections, a link to the vehicle listing, and a conditional "Review in Metricool" CTA button when Metricool is configured.

### Distributor (`src/pipeline/distributor.ts`)
Schedules posts to Metricool for 4 social platforms. Creates one scheduled post per platform since each has unique caption text. Uses the Metricool `POST /v2/scheduler/posts` API. Posts are scheduled ~26 hours ahead (`scheduleDelayHours: 26`). Image is passed via `media` array with `saveExternalMediaFiles: true`. Each platform is scheduled independently — one failure doesn't block others. Skips entirely when Metricool is not configured.

### Dead Man's Switch (`src/pipeline/dead-mans-switch.ts`)
A separate Inngest function that runs daily at midnight UTC (6 PM CST). Checks whether a successful pipeline run exists for that day. If not, sends an alert email via Resend.

---

## Database Schema

Four tables in PostgreSQL via Prisma ORM:

### Vehicle

| Field | Type | Description |
|-------|------|-------------|
| `id` | String (cuid) | Primary key |
| `stockNumber` | String (unique) | Dealer stock number, used for matching |
| `year` | Int | Vehicle year |
| `make` | String | Manufacturer |
| `model` | String | Model name |
| `trim` | String? | Trim level |
| `price` | Decimal(10,2) | Current listed price |
| `originalPrice` | Decimal(10,2)? | Original listing price |
| `mileage` | Int? | Odometer reading |
| `vin` | String? | VIN |
| `imageUrls` | Json | Array of image URLs from dealer site |
| `vehicleUrl` | String | Link to vehicle listing page |
| `status` | String | `"available"` or `"sold"` |
| `exteriorColor` | String? | Exterior color |
| `interiorColor` | String? | Interior color |
| `fuelType` | String? | Fuel type (Electric, Hybrid, etc.) |
| `engine` | String? | Engine description |
| `transmission` | String? | Transmission type |
| `bodyStyle` | String? | Body style (SUV, Sedan, etc.) |
| `drivetrain` | String? | Drivetrain (AWD, FWD, etc.) |
| `daysInStock` | Int? | Days on the lot |
| `firstSeen` | DateTime | When first scraped |
| `lastSeen` | DateTime | Most recent scrape that included this vehicle |
| `postedNewArrival` | Boolean | Whether a NEW_ARRIVAL post was created |
| `postedPriceDrop` | Boolean | Whether a PRICE_DROP post was created |
| `postedSold` | Boolean | Whether a JUST_SOLD post was created |
| `isActive` | Boolean | `false` when vehicle disappears from scrape |

Indexes: `stockNumber`, `isActive`, `lastSeen`, `fuelType`

### Post

| Field | Type | Description |
|-------|------|-------------|
| `id` | String (cuid) | Primary key |
| `vehicleId` | String | FK → Vehicle |
| `pipelineRunId` | String? | FK → PipelineRun |
| `contentType` | String | `NEW_ARRIVAL`, `PRICE_DROP`, etc. |
| `vehicleName` | String | e.g., "2024 Tesla Model 3 Long Range" |
| `igCaption` | Text | Instagram caption |
| `fbPost` | Text | Facebook post |
| `xPost` | String | X/Twitter tweet (280 chars) |
| `tiktokCaption` | String | TikTok caption (150 chars) |
| `reelScript` | Text | 15-second voiceover script |
| `imageUrl` | String? | Vercel Blob CDN URL |
| `approved` | Boolean | Whether human approved the post |
| `approvedAt` | DateTime? | When approved |
| `emailSentAt` | DateTime? | When approval email was sent |
| `distributedAt` | DateTime? | When distributed to Metricool |
| `distributionIds` | Json? | Metricool post IDs per platform |

Indexes: `vehicleId`, `contentType`, `createdAt`, `approved`, `distributedAt`

### PriceHistory

| Field | Type | Description |
|-------|------|-------------|
| `id` | String (cuid) | Primary key |
| `vehicleId` | String | FK → Vehicle |
| `price` | Decimal(10,2) | Price at the time of recording |
| `recordedAt` | DateTime | When the price was recorded |

Append-only table. Indexes: `vehicleId`, `recordedAt`

### PipelineRun

| Field | Type | Description |
|-------|------|-------------|
| `id` | String (cuid) | Primary key |
| `startedAt` | DateTime | When the run started |
| `completedAt` | DateTime? | When it finished |
| `status` | String | `"running"`, `"completed"`, or `"failed"` |
| `triggerType` | String | `"scheduled"` or `"manual"` |
| `vehiclesScraped` | Int | Total vehicles from Apify |
| `newArrivals` | Int | Count of NEW_ARRIVAL classifications |
| `priceDrops` | Int | Count of PRICE_DROP classifications |
| `stillAvailable` | Int | Count of STILL_AVAILABLE classifications |
| `postsGenerated` | Int | Number of posts created this run |
| `errors` | Json? | Error details if failed |
| `durationMs` | Int? | Total execution time in milliseconds |

Indexes: `startedAt`, `status`

### Relationships

```
Vehicle ──1:many──► Post
Vehicle ──1:many──► PriceHistory
PipelineRun ──1:many──► Post
```

---

## Project Structure

```
austin-e-autos-app/
├── src/
│   ├── app/api/               # API routes
│   │   ├── health/            #   GET /api/health — basic health check
│   │   ├── inngest/           #   Inngest webhook handler
│   │   └── pipeline/run/      #   POST /api/pipeline/run — manual trigger
│   ├── lib/                   # External service clients
│   │   ├── apify.ts           #   Apify REST API client
│   │   ├── db.ts              #   Prisma client singleton
│   │   ├── env.ts             #   Zod-validated environment variables
│   │   ├── creatomate.ts      #   Creatomate image rendering client (lazy init)
│   │   ├── metricool.ts       #   Metricool scheduling API client
│   │   ├── openai.ts          #   OpenAI GPT-4o client (lazy init)
│   │   └── resend.ts          #   Resend email client (lazy init)
│   ├── pipeline/              # Pipeline modules
│   │   ├── index.ts           #   Main pipeline orchestrator (daily + manual)
│   │   ├── scraper.ts         #   Apify inventory scraper
│   │   ├── comparator.ts      #   Vehicle classification + DB sync
│   │   ├── content-generator.ts #   GPT-4o content generation
│   │   ├── image-generator.ts #   Creatomate/Satori image rendering + Blob upload
│   │   ├── post-logger.ts     #   Post DB insert + vehicle flag updates
│   │   ├── email-sender.ts    #   Resend approval email
│   │   ├── distributor.ts     #   Metricool social media distribution
│   │   └── dead-mans-switch.ts #   Daily health check
│   ├── templates/             # Templates
│   │   ├── approval-email.tsx #   React Email approval template
│   │   ├── creatomate-templates.ts #   Creatomate RenderScript JSON builder
│   │   └── vehicle-image.tsx  #   Satori image template (fallback)
│   ├── prompts/               # GPT-4o prompts
│   │   ├── system-prompt.ts   #   Base system prompt with SOUL.md
│   │   └── content-types.ts   #   Per-content-type prompt builders
│   ├── types/                 # TypeScript + Zod schemas
│   │   ├── vehicle.ts         #   ScrapedVehicle, ClassifiedVehicle
│   │   ├── content.ts         #   GeneratedContent, ContentType
│   │   └── pipeline.ts        #   Pipeline-related types
│   └── config/                # Configuration
│       ├── site.ts            #   Site-wide constants
│       └── pipeline.ts        #   Pipeline config (postsPerRun, cron, etc.)
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── migrations/            # SQL migration files
├── tests/                     # Unit tests (23 tests)
├── inngest.config.ts          # Inngest client setup
└── .github/workflows/         # CI (lint, typecheck, test)
```

---

## Environment Variables

All environment variables are validated at runtime via Zod in `src/lib/env.ts`. Validation is lazy — it only runs when a property is first accessed, not at import time (to avoid breaking Vercel builds).

### Required

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Supabase PostgreSQL connection string (pooled) |
| `DIRECT_URL` | Direct Supabase connection (for migrations) |
| `OPENAI_API_KEY` | OpenAI API key (starts with `sk-`) |
| `APIFY_API_TOKEN` | Apify API token (starts with `apify_api_`) |
| `APIFY_ACTOR_ID` | Apify actor ID for the scraper |
| `APIFY_WEBHOOK_SECRET` | Webhook validation secret |
| `RESEND_API_KEY` | Resend email API key (starts with `re_`) |
| `APPROVAL_EMAIL_TO` | Email address for approval notifications |
| `APPROVAL_EMAIL_FROM` | Sender email address |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob store token |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `CREATOMATE_API_KEY` | — | Creatomate API key (enables professional image rendering) |
| `METRICOOL_API_TOKEN` | — | Metricool API auth token |
| `METRICOOL_USER_ID` | — | Metricool user ID |
| `METRICOOL_BLOG_ID` | — | Metricool blog/brand ID |
| `INNGEST_EVENT_KEY` | — | Inngest event key |
| `INNGEST_SIGNING_KEY` | — | Inngest webhook signing key |
| `SENTRY_DSN` | — | Sentry error tracking DSN |
| `POSTS_PER_RUN` | `2` | Max posts to generate per pipeline run |

---

## External Integrations

| Service | Purpose | Authentication | API |
|---------|---------|----------------|-----|
| **Apify** | Inventory scraping | `?token=` query param | REST — fetch latest dataset |
| **Creatomate** | Professional image rendering | `Authorization: Bearer` | `POST /v1/renders` (RenderScript JSON) |
| **OpenAI** | AI content generation | API key in header | Chat completions (GPT-4o, JSON mode) |
| **Resend** | Approval emails | API key in header | Send transactional email |
| **Vercel Blob** | Image CDN storage | Read/write token | Upload PNG, get public URL |
| **Metricool** | Social media scheduling | `X-Mc-Auth` header + `blogId`/`userId` query params | `POST /v2/scheduler/posts` |
| **Inngest** | Pipeline orchestration | Signing key | Cron triggers + step functions |
| **Sentry** | Error monitoring | DSN | Automatic error capture |

---

## Orchestration

Three trigger mechanisms, all managed via Inngest:

### Daily Pipeline (Cron)
- Schedule: `0 14 * * *` (8:00 AM CST / 2:00 PM UTC)
- Function ID: `daily-content-pipeline`
- Retries: 2 (with exponential backoff)
- Each pipeline step is a durable Inngest step — if a step fails, Inngest retries that step without re-running earlier steps

### Manual Trigger
- Endpoint: `POST /api/pipeline/run`
- Function ID: `manual-content-pipeline`
- Retries: 1
- Fires an `pipeline/manual-trigger` event that Inngest picks up

### Dead Man's Switch
- Schedule: `0 0 * * *` (6:00 PM CST / midnight UTC)
- Checks whether a successful pipeline run exists for that day
- Sends an alert email via Resend if no successful run is found

---

## Monthly Cost

| Service | Cost |
|---------|------|
| Vercel Pro | ~$20 |
| Supabase | ~$25 |
| Metricool Advanced | $45 |
| Creatomate Essential | $41 |
| OpenAI GPT-4o | ~$5-10 |
| Apify | ~$10 |
| Inngest | Free tier |
| Resend | ~$1-2 |
| Sentry | Free tier |
| **Total** | **~$160-195/mo** |

---

## Deployment Notes

Key lessons from production deployment:

- **Lazy client initialization** — SDK clients (OpenAI, Resend, Creatomate) must not be created at module scope in Next.js. Vercel's build step imports all modules for page data collection, triggering env validation before runtime env vars exist. Use lazy getter functions instead.
- **Creatomate SDK import** — The `creatomate` npm package has no default export. Must use `import { Client } from 'creatomate'`, not `import Creatomate from 'creatomate'`.
- **Comparator unique constraint** — The comparator must query all vehicles (including inactive) for its stock-number lookup map. If only active vehicles are queried, deactivated vehicles that reappear in inventory cause a unique constraint error on `stockNumber` during insert.
- **Apify authentication** — The Apify REST API uses `?token=` query parameters, not `Authorization: Bearer` headers.
- **Vercel Blob store** — Must be created as **Public** (not Private) to support `access: 'public'` uploads. Images need public URLs for email embedding and social media use.
- **Env var changes require redeploy** — Updating environment variables on Vercel does not take effect until a new deployment is created.
- **Metricool image handling** — The `normalize/image/url` endpoint does not work for Vercel Blob URLs. Instead, pass the URL directly in the `media` array with `saveExternalMediaFiles: true` — Metricool fetches and caches the image.
- **Vehicle reclassification** — Deleting a `Post` record and resetting the vehicle's `postedNewArrival` flag is not sufficient to make it reappear as a `NEW_ARRIVAL`. The vehicle must be deleted from the `Vehicle` table entirely so it gets re-scraped as new.

---

## Known Issues

1. **Manual pipeline has no try/catch** — If a step fails in the manual pipeline, the `PipelineRun` record stays in `"running"` status indefinitely.
2. **Metricool distribution IDs** — The API returns `id` in the response, but our code captures it as `"unknown"`. The response format may differ from what we expect.
3. **Resend sender domain** — `austineautos.com` domain not yet verified in Resend. Currently using `onboarding@resend.dev` as a temporary sender.
4. **Sentry not yet configured** — DSN env var is not set in production.

---

*Built by [Onada Bros](mailto:bryan@onadabros.com)*
