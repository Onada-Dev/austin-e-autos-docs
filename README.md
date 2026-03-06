# AustinEAutos Content Engine v2.0

Automated social media content pipeline for AustinEAutos — a pre-owned vehicle dealership in Round Rock, TX specializing in EVs and hybrids.

## What This System Does

Every morning at 8:00 AM, the Content Engine automatically:

1. **Scans** the AustinEAutos website for inventory changes
2. **Detects** new arrivals, price drops, and still-available vehicles
3. **Writes** social media copy for Instagram, Facebook, X, TikTok, and Reels using AI
4. **Generates** a branded image for each post
5. **Emails** everything for human review before publishing
6. **Distributes** scheduled posts to Metricool for 4 social platforms
7. **Logs** all content to a database for tracking and analytics

## Documentation

- **[Product Requirements (PRD)](PRD.md)** — What the system does, why it exists, and how it works
- **[Architecture](ARCHITECTURE.md)** — Technical design, pipeline flow, infrastructure, and data model
- **[Brand Voice (SOUL)](SOUL.md)** — Brand identity guide that shapes all generated content

## Status

**v2.0 — Live in Production** (deployed February 2026)

Full rebuild replacing the v1.0 no-code pipeline (Make.com + Google Sheets + Apify + Placid + Gmail) with a professional-grade Next.js application. The pipeline runs daily at 2 PM UTC (8 AM CST), scraping ~92 vehicles and generating AI-powered social media content. Now includes automated social media distribution via Metricool across Instagram, Facebook, X, and TikTok.

**Live URL:** [austin-e-autos-app.vercel.app](https://austin-e-autos-app.vercel.app)

---

*Built by [Onada Bros](mailto:bryan@onadabros.com)*
