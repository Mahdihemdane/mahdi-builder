---
name: web-scraping
description: >-
  Builds resilient, structured web scraping and data extraction pipelines using httpx, BeautifulSoup, or Playwright.
  Use this skill when extracting structured data from websites, feeds, or dynamic web pages.
---

# Web Scraping & Extraction Workflow

## Tool Selection

- **Static HTML / APIs**: Python `httpx` + `beautifulsoup4` (or `selectolax`) / Node `fetch` + `cheerio`. Fast and lightweight.
- **JavaScript-Rendered Pages**: **Playwright** (Python or TypeScript) when content requires DOM rendering or pagination clicks.

## Reliability & Ethics

1. **Respect Boundaries**:
   - Check `robots.txt` and target site terms; identify requests cleanly and apply polite rate limiting / concurrency caps.
   - Never attempt to bypass CAPTCHAs, anti-bot gates, or authentication paywalls—report blocks cleanly.
2. **Resilience**:
   - Add request timeouts, exponential backoff retries on transient `429` / `5xx` errors, and structured logging.
   - Separate **fetching** (HTML/network) from **parsing** (pure functions transforming HTML into Pydantic/Zod-validated records).
3. **Storage & Deduplication**:
   - Normalize extracted fields and deduplicate records using deterministic keys (e.g., canonical URL or content hash) before persisting to JSON, CSV, or DB.
4. **Testing**:
   - Save anonymized/minimal HTML fixture snippets in `tests/fixtures/` and test all parsers offline without hitting live websites during unit tests.
