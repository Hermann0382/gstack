# Producer Brief: JS-Rendered Page Scraping Layer
## SEO Engine — Stage 2 Content Extraction

**Status:** Ready to build  
**Priority:** Blocking — Stage 2 is required before Stage 3 can run  
**Owner:** Engineering  
**Spec:** `seo-engine-scraper-technical-spec.md`

---

## What This Is

Stage 2 of the pipeline scrapes the top 10 competitor pages returned by DataForSEO and extracts their content for analysis. The problem is that a significant portion of modern web pages — especially SaaS products, media sites, and content platforms — are built in React or other JS frameworks. Standard text extractors fetch the raw HTML, which on these pages is essentially empty. The actual content only appears after JavaScript runs in a real browser.

This feature adds a browser-based fallback layer that activates automatically when the standard extractor returns insufficient content. It uses a pre-built headless browser binary (from the gstack toolchain) that runs a persistent Chromium instance inside the worker container.

---

## Why It Matters

Without this, the pipeline silently produces bad output for any JS-rendered competitor page:
- The brief (Stage 3) is generated from thin or empty content
- Entity extraction (Stage 7) finds no entities because there's no text
- The gap analysis compares your content against nothing
- The output content misses the topics and entities that actually rank

This is not an edge case. React/SPA pages are common in competitive niches. A pipeline that can't handle them produces unreliable output on a significant fraction of real jobs.

---

## What It Unlocks

- **Reliable pipeline output** regardless of how competitors built their sites
- **Structured data extraction** — the browser layer pulls JSON-LD schema markup from competitor pages, giving the entity graph explicit Wikidata/DBpedia entity IDs rather than inferred ones from NLP alone. This is a quality step-change for the entity gap analysis.
- **Full semantic signal** — heading hierarchy, internal link structure, and meta signals are extracted alongside body text, giving later stages richer input
- **Observability into tech stack distribution** — the `fetch_method` field logged per page tells you over time what fraction of competitor pages require browser rendering

---

## How It Works (Plain Language)

For each of the 10 competitor URLs:

1. Try the fast path: fetch the HTML directly and extract text (Trafilatura)
2. If that returns less than 500 characters of body text, treat the page as JS-rendered
3. Launch a real headless Chrome browser, load the page, wait for JavaScript to finish
4. Extract: full body text, heading structure, schema markup, internal links, page meta
5. Write everything to the database under this job's Stage 2 output

The browser instance stays running between pages in the same job (warm), so only the first page pays the startup cost (~3 seconds). Subsequent pages take ~1–2 seconds each. Total browser time for a 10-page job where all pages need fallback: ~15–25 seconds.

---

## Dependencies

| Dependency | Status | Notes |
|-----------|--------|-------|
| Stage 1 (DataForSEO SERP pull) | Existing | Provides the 10 URLs |
| Trafilatura | Existing | Already in Python environment |
| browse binary | New | Pre-built binary, added to worker Docker image |
| Bun runtime | New | Required to run browse binary — ~60MB install |
| Playwright system libs (Chromium) | New | Added to worker Dockerfile — ~200MB |
| BROWSE_BINARY_PATH env var | New | Points to binary location in container |

**No new Python dependencies.** The browser is called via subprocess, not a Python library.

---

## Deployment Impact

- **Worker container image size:** +~260MB (Bun + Chromium system libs)
- **Worker RAM per instance:** +~350MB for the Chromium process
  - Existing floor: 2GB (already specified to accommodate spaCy)
  - No change to worker sizing required
- **No API costs** — the browse binary uses local Chromium, not a paid service
- **Cloud Run:** Not affected — browser layer only runs in always-on Celery workers, which are already on GCP VM / Railway (correct architecture decision, Cloud Run can't sustain this)

---

## Risks

| Risk | Likelihood | Mitigation |
|------|-----------|-----------|
| Chromium install adds significant build time to worker image | Medium | Cache the Playwright install layer in Docker |
| Some pages block headless browsers (bot detection) | Low-Medium | Not mitigated in v1 — log and mark as error, don't fail the job |
| browse daemon leaves orphaned Chromium processes on worker crash | Low | Browse manages its own cleanup; 30-min idle timeout kills daemon |
| Memory pressure if spaCy + Chromium both loaded simultaneously per worker | Low | Already accounted for in 2GB worker floor |

---

## Acceptance Criteria

- [ ] A job that includes JS-rendered competitor pages produces non-empty body text for those pages in `stage_outputs["2"]`
- [ ] `fetch_method` is logged as `"browse"` for pages that triggered the fallback
- [ ] `fetch_method` is logged as `"trafilatura"` for pages that did not need the fallback
- [ ] Schema markup (`schema_markup` array) is populated when JSON-LD exists on the page
- [ ] A single page failing browser extraction does not abort the Stage 2 task — the job continues with remaining pages
- [ ] Two concurrent Celery workers processing different jobs do not interfere with each other's browser instances
- [ ] Worker container builds successfully with browse binary and Chromium deps included

---

## Out of Scope (v1)

- Bypassing bot detection or fingerprint spoofing
- Capturing full HTTP response bodies from network requests (URL + status only)
- Parallel page scraping within a single job
- Competitor domain crawls (full-site, not just top-10 SERP pages)
- Mobile viewport rendering (desktop only in v1)
