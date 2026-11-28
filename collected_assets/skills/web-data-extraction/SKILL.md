---
name: web-data-extraction
description: Design and build reliable, compliant web data extraction and scraping pipelines across JSON APIs, SSR HTML, and browser-rendered pages. Use when collecting structured datasets from websites, handling pagination, deduplication, schema validation, or rate limits; use playwright-skill for E2E app testing and senior-data-engineer for downstream warehouse/ETL pipelines.
---

# Web Data Extraction

Collect structured, reproducible datasets from web sources using the lightest reliable transport layer first while respecting rate limits, site terms, and access controls.

## Inspect First

Before writing any scraper or extractor, inspect:

- Available project libraries (`httpx`, `curl`, `beautifulsoup4`, `selectolax`, `lxml`, `playwright`, `pydantic`)
- Target site structure: check whether data is served by a clean JSON/GraphQL endpoint, embedded SSR payloads (`__NEXT_DATA__`, RSC flight scripts, JSON-LD), or requires client-side JS rendering
- Access constraints: authentication requirements, `robots.txt` policies, rate limits, and whether anti-bot/CAPTCHA gates are present (never bypass CAPTCHAs, auth gates, or access controls)

## Extraction Hierarchy (Lightest First)

1. **Official API / Public JSON Endpoint:** Prefer documented REST/GraphQL endpoints or RSS/sitemaps when available—faster, cleaner, and less brittle than HTML parsing.
2. **SSR HTML & Embedded State:** Fetch static/SSR HTML with `httpx`/`requests` + HTTP headers, parse structured JSON-LD (`<script type="application/ld+json">`) or hydrated state before writing fragile CSS selectors.
3. **Headless Browser (Playwright) Only When Necessary:** Use browser rendering only for true client-side SPAs or infinite-scroll/stateful UIs where no underlying JSON endpoint is accessible.

See [extraction-and-resilience.md](references/extraction-and-resilience.md) for pagination, retry/backoff, checkpointing, deduplication, and Pydantic validation patterns.

## Pipeline Quality Rules

- **Schema-First Output:** Validate every extracted record against an explicit schema (Pydantic / Zod / JSON Schema) and write invalid records to a dead-letter log rather than silently corrupting the dataset.
- **Idempotency & Resumability:** Persist raw fetches or cursor checkpoints so interrupted runs resume cleanly without re-scraping completed pages; deduplicate by canonical URL or primary ID.
- **Polite Concurrency:** Bound concurrency, add jittered delays/rate limits, set descriptive `User-Agent` headers, and back off exponentially on `429`/`503` responses.
- **Provenance Tracking:** Attach `source_url`, `fetched_at` (UTC ISO-8601), and extractor version to each record.

## Verification Checklist

- [ ] Sample output verified against source pages for missing fields, encoding issues, and pagination completeness
- [ ] Schema validation and deduplication confirmed on extracted dataset (`.jsonl` / `.parquet` / `.csv`)
- [ ] Bounded concurrency, timeouts, and retry/backoff configured; no credentials or tokens hardcoded
- [ ] No CAPTCHA/anti-bot or access-control bypass logic present
