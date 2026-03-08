# Product Requirements Document
# AustinEAutos Content Engine v2.1

**Version:** 2.1
**Date:** February 2026
**Status:** Live in Production

---

## Overview

The AustinEAutos Content Engine is an automated social media content pipeline for Austin E Autos, a pre-owned vehicle dealership in Round Rock, TX that specializes in EVs and hybrids. It replaces manual social media content creation with an intelligent system that monitors inventory and produces brand-consistent, platform-ready posts every day.

## Problem

Creating social media content for a rotating inventory of ~100 vehicles across 5 platforms is:

- **Time-consuming** — Manual posting takes 30-45 minutes per vehicle across Instagram, Facebook, X, TikTok, and Reels
- **Inconsistent** — Without automation, posting frequency drops and brand voice drifts
- **Reactive** — New arrivals sit unlisted on social media for days when done manually
- **Expensive** — Hiring a social media manager costs $3-5K/month for what automation can do at ~$100/month

## Solution

A fully automated daily pipeline that turns inventory changes into ready-to-post social media content:

```
Scrape Inventory → Detect Changes → Generate AI Copy → Create Branded Image → Email for Approval → Distribute to Metricool → Log to Database
```

Every morning at 8:00 AM CST, the system:

1. Scrapes the dealership website for current inventory
2. Compares against the database to detect what changed
3. Classifies each vehicle as NEW_ARRIVAL, PRICE_DROP, or STILL_AVAILABLE
4. Filters out vehicles with placeholder images (< 3 photos); reclassifies them when real photos arrive
5. Generates AI-written copy for 5 social platforms
6. Creates a branded 1200x1200 image with the vehicle photo
7. Sends an approval email with everything included
8. Distributes scheduled posts to Metricool for Instagram, Facebook, X, and TikTok
9. Logs the post and updates the database

Posts are scheduled ~26 hours ahead in Metricool, giving the operator time to review, edit, and approve before anything goes live.

---

## Content Types

| Type | Trigger | What It Generates |
|------|---------|-------------------|
| **NEW_ARRIVAL** | Vehicle appears in inventory for the first time | Full post highlighting the vehicle, specs, and price |
| **PRICE_DROP** | Vehicle's price decreased since last check | Post emphasizing the savings and new lower price |
| **STILL_AVAILABLE** | Vehicle remains in inventory (no content generated) | Database update only — last seen date refreshed |

## Platform Targets

| Platform | Format | Constraints |
|----------|--------|-------------|
| **Instagram** | Caption + image | Up to 2,200 chars, 15-20 hashtags |
| **Facebook** | Post + image | 3-4 conversational sentences, 3-5 hashtags |
| **X (Twitter)** | Tweet + image | Max 280 characters, 2-3 hashtags |
| **TikTok** | Caption | Max 150 chars, casual trending style, 5-8 hashtags |
| **Reel** | Voiceover script | 15-second conversational script |

All content follows the [Brand Voice (SOUL)](SOUL.md) guide — no high-pressure sales language, transparent pricing, and authentic Austin/Round Rock references.

---

## Key Features

### Inventory Monitoring
- Daily automated scraping via Apify (existing actor)
- Change detection by comparing scraped data against database records
- Placeholder image filtering — vehicles with fewer than 3 images are skipped; when real dealer photos arrive, the vehicle is reclassified as NEW_ARRIVAL
- Price history tracking for every vehicle
- Sold/removed vehicle detection

### AI Content Generation
- GPT-4o with structured JSON output mode
- Brand voice injected via SOUL.md system prompt
- Platform-specific formatting and character limits
- Varied openings to avoid repetitive posts

### Branded Image Generation
- Professional rendering via Creatomate API ($41/mo Essential plan, 2,000 renders/month)
- 1200x1200 PNG with vehicle photo, gradient overlay, content-type badge, vehicle details, and branded footer
- Content-type color variants: NEW_ARRIVAL (red), PRICE_DROP (green), JUST_SOLD (charcoal)
- Dealer logo and website URL in branded footer bar
- Stored on Vercel Blob CDN
- Falls back to Satori/@vercel/og when Creatomate is not configured

### Approval Workflow
- Branded HTML email sent via Resend
- Includes inline image preview and all 5 platform captions
- Email includes Metricool CTA link when distribution is active
- Human reviews before any content goes live

### Social Media Distribution
- Automated scheduling via Metricool Advanced ($45/mo)
- 4 platforms: Instagram, Facebook, X (Twitter), and TikTok — each with platform-specific captions
- Posts scheduled ~26 hours ahead, giving the operator time to review and edit in the Metricool dashboard
- One API call per platform (Metricool uses a single text field per post)
- Graceful degradation — pipeline works without Metricool when env vars are not configured

### Pipeline Health
- Configurable rate limiting (default: 2 posts per run)
- Dead man's switch — alert email if no successful run by end of day
- Error monitoring via Sentry
- Full pipeline run logging with duration and stats

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | Next.js 14 (App Router) + TypeScript |
| Database | PostgreSQL via Supabase + Prisma ORM |
| Background Jobs | Inngest (serverless cron, retries, step functions) |
| AI | OpenAI GPT-4o (structured JSON output) |
| Image Generation | Creatomate Essential (Satori/@vercel/og fallback) |
| Email | Resend + React Email |
| Scraping | Apify (existing actor) |
| Image Storage | Vercel Blob |
| Social Distribution | Metricool Advanced |
| Hosting | Vercel Pro |
| Monitoring | Sentry |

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

## Success Criteria

| Metric | Target |
|--------|--------|
| Daily pipeline uptime | 95%+ over any 30-day period |
| Posts generated per day | 2 (configurable) |
| Content approval rate | 80%+ approved without edits |
| Time from inventory change to email | < 10 minutes |
| Monthly operating cost | < $200 |
| Image generation success rate | 100% |

---

## What's Explicitly Out of Scope

- **Multi-tenant / SaaS** — Single-tenant only for AustinEAutos
- **Direct OAuth publishing** — Social distribution is handled via Metricool, not direct platform OAuth
- **CRM integration** — No DealerSocket or other dealer CRM connections
- **Customer-facing features** — Internal tool only
- **Mobile app** — Web application; email approval works on mobile natively

---

## Background

This is v2.0 — a full rebuild of the original Content Engine that ran on Make.com, Google Sheets, Apify, Placid, and Gmail. The v1.0 system proved the concept works (running daily since February 2026 with 80%+ approval rate), but was fragile, hard to extend, and used a spreadsheet as a database. v2.0 replaces it with a proper application built for reliability and growth.

---

*Built by [Onada Bros](mailto:bryan@onadabros.com)*
