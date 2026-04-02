# Technical Spec: JS-Rendered Page Scraping Layer
## SEO Engine — Stage 2 (Content Extraction) — Browse Binary Integration

**Status:** Ready for implementation  
**Stage:** Pipeline Stage 2 (Content Extraction)  
**Depends on:** Stage 1 (DataForSEO SERP pull) complete  
**Feeds into:** Stage 3 (Brief generation via Claude API)

---

## 1. Problem Statement

Trafilatura extracts clean article text from server-rendered HTML efficiently. It fails silently on React/SPA pages — returning either empty content or thin boilerplate (nav, footer, cookie banners). These pages require a real browser to execute JavaScript before the DOM contains meaningful content.

The current design has a Playwright fallback but no defined:
- Detection heuristic (when to trigger fallback)
- Extraction sequence (which signals to pull)
- Isolation model (how concurrent Celery workers share/avoid Chromium instances)
- Output schema (what Stage 2 writes to `stage_outputs`)

This spec defines all four.

---

## 2. Integration Architecture

```
Stage 1 output: top-10 SERP URLs (from DataForSEO)
        ↓
Stage 2 Celery task: scrape_serp_pages(job_id, urls)
        ↓
    For each URL:
    ┌─────────────────────────────────────────┐
    │  1. Trafilatura fetch (fast, no browser) │
    │  2. Check: body_text length < 500 chars? │
    │     YES → browse fallback               │
    │     NO  → use Trafilatura result        │
    └─────────────────────────────────────────┘
        ↓
Stage 2 output: normalized page objects → stage_outputs JSONB
        ↓
Stage 3: Brief generation (Claude API)
```

---

## 3. Detection Heuristic

**Threshold:** `len(body_text.strip()) < 500`

This catches:
- Pure SPAs (React, Vue, Angular) that return an empty `<div id="root">`
- Lazy-loaded content pages where Trafilatura gets nav/footer only
- Soft 200s that return a loading spinner in HTML

**Do not** trigger the fallback on network errors or hard HTTP failures — those should be retried once then marked as `fetch_error`, not sent to the browser.

```python
TRAFILATURA_MIN_CHARS = 500

def needs_browser_fallback(text: str | None) -> bool:
    if not text:
        return True
    return len(text.strip()) < TRAFILATURA_MIN_CHARS
```

---

## 4. Browse Binary Integration

### 4.1 What the binary is

`browse` is a compiled Bun executable (single binary, no Node runtime needed). It manages a persistent Playwright/Chromium daemon per state directory. The CLI communicates with the daemon via HTTP on localhost with bearer token auth.

State is stored in a JSON file. The path is controlled by the `BROWSE_STATE_FILE` environment variable — this is the isolation handle.

### 4.2 Python subprocess wrapper

```python
# scraper/browse_client.py

import subprocess
import os
import json
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

BROWSE_BINARY = os.environ.get("BROWSE_BINARY_PATH", "/usr/local/bin/browse")
BROWSE_TIMEOUT_SECONDS = 30


def _get_worker_state_dir() -> str:
    """
    Each Celery worker gets its own state directory to avoid
    sharing a single Chromium instance across concurrent workers.
    Keyed by worker name (set by Celery) or PID as fallback.
    """
    worker_name = os.environ.get("CELERY_WORKER_NAME", f"pid-{os.getpid()}")
    # Sanitise for filesystem use
    safe_name = worker_name.replace("@", "_").replace(".", "_")
    state_dir = Path(f"/tmp/gstack-browse/{safe_name}")
    state_dir.mkdir(parents=True, exist_ok=True)
    return str(state_dir / "browse.json")


def run_browse(command: str, *args: str, state_file: str | None = None) -> str:
    """
    Run a single browse command. Returns stdout as string.
    Raises subprocess.CalledProcessError on non-zero exit.
    """
    if state_file is None:
        state_file = _get_worker_state_dir()

    env = {**os.environ, "BROWSE_STATE_FILE": state_file}

    result = subprocess.run(
        [BROWSE_BINARY, command, *args],
        capture_output=True,
        text=True,
        timeout=BROWSE_TIMEOUT_SECONDS,
        env=env,
    )

    if result.returncode != 0:
        raise RuntimeError(
            f"browse {command} failed (exit {result.returncode}): {result.stderr.strip()}"
        )

    return result.stdout.strip()
```

### 4.3 Per-page extraction sequence

Run these commands in order for every browser-fallback page. Use a single `state_file` per Celery worker (the daemon stays warm between pages in the same job).

```python
# scraper/browser_extractor.py

import json
import logging
from .browse_client import run_browse

logger = logging.getLogger(__name__)

# JS expressions — kept here not inline for readability and testability
_JS_HEADINGS = (
    "JSON.stringify(Array.from(document.querySelectorAll('h1,h2,h3,h4'))"
    ".map(el => ({tag: el.tagName, text: el.textContent.trim()})))"
)

_JS_SCHEMA = (
    "JSON.stringify(Array.from("
    "document.querySelectorAll('script[type=\"application/ld+json\"]'))"
    ".map(s => { try { return JSON.parse(s.textContent) } catch { return null } })"
    ".filter(Boolean))"
)

_JS_META = (
    "JSON.stringify({"
    "title: document.title,"
    "description: (document.querySelector('meta[name=description]') || {}).content || '',"
    "canonical: (document.querySelector('link[rel=canonical]') || {}).href || ''"
    "})"
)


def extract_page_via_browser(url: str, state_file: str) -> dict:
    """
    Full extraction sequence for a JS-rendered page.
    Returns a structured dict matching the PageContent schema.
    """
    try:
        run_browse("goto", url, state_file=state_file)
        run_browse("wait", "--networkidle", state_file=state_file)

        body_text  = run_browse("text", state_file=state_file)
        links_raw  = run_browse("links", state_file=state_file)
        headings   = json.loads(run_browse("js", _JS_HEADINGS, state_file=state_file))
        schema     = json.loads(run_browse("js", _JS_SCHEMA, state_file=state_file))
        meta       = json.loads(run_browse("js", _JS_META, state_file=state_file))

        # links comes back as "text → href" lines
        links = []
        for line in links_raw.splitlines():
            if " → " in line:
                text, href = line.split(" → ", 1)
                links.append({"text": text.strip(), "href": href.strip()})

        return {
            "body_text": body_text,
            "word_count": len(body_text.split()),
            "headings": headings,
            "schema_markup": schema,
            "links": links,
            "meta": meta,
        }

    except Exception as e:
        logger.error(f"Browser extraction failed for {url}: {e}")
        raise
```

### 4.4 Concurrency isolation model

Each Celery worker process gets one Chromium daemon, reused across all pages in a job.

```
Worker A (state: /tmp/gstack-browse/worker_1/browse.json)
  → scrapes pages 1–10 of job X sequentially
  → Chromium stays warm between pages

Worker B (state: /tmp/gstack-browse/worker_2/browse.json)
  → scrapes pages 1–10 of job Y simultaneously
  → completely separate Chromium instance
```

The browse daemon auto-shuts down after 30 minutes of idle. No cleanup code needed between jobs — the next job reuses the warm instance if within 30 minutes, or auto-restarts if not.

**RAM budget per worker:** ~750MB (spaCy en_core_web_lg) + ~350MB (Chromium) = ~1.1GB minimum. Your 2GB floor is correct. Don't run more than 1 Celery worker per 2GB of available RAM if both spaCy and browse are loaded simultaneously.

---

## 5. Full Stage 2 Celery Task

```python
# tasks/stage_2_scrape.py

import trafilatura
import logging
from celery import shared_task
from datetime import datetime, timezone

from scraper.browse_client import _get_worker_state_dir
from scraper.browser_extractor import extract_page_via_browser
from db.pipeline import write_stage_output, get_stage_output

logger = logging.getLogger(__name__)

TRAFILATURA_MIN_CHARS = 500
INTER_REQUEST_DELAY_SECONDS = 0.3


def _extract_via_trafilatura(url: str) -> dict | None:
    downloaded = trafilatura.fetch_url(url)
    if not downloaded:
        return None
    text = trafilatura.extract(downloaded, include_links=True, include_tables=True)
    if not text:
        return None
    return {"body_text": text, "word_count": len(text.split())}


@shared_task(bind=True, max_retries=2)
def scrape_serp_pages(self, job_id: str, urls: list[str]):
    """
    Stage 2: scrape top-10 SERP pages.
    Trafilatura-first with browse fallback for JS-rendered pages.
    """
    import time

    state_file = _get_worker_state_dir()
    results = []

    for url in urls:
        page_result = {
            "url": url,
            "fetch_method": None,
            "extracted_at": datetime.now(timezone.utc).isoformat(),
            "content": None,
            "error": None,
        }

        try:
            # Attempt 1: Trafilatura (fast, no browser)
            traf_result = _extract_via_trafilatura(url)

            if traf_result and len(traf_result["body_text"].strip()) >= TRAFILATURA_MIN_CHARS:
                page_result["fetch_method"] = "trafilatura"
                page_result["content"] = traf_result
            else:
                # Attempt 2: Browse fallback (JS-rendered page)
                logger.info(f"Trafilatura thin/empty for {url} — using browser fallback")
                browser_result = extract_page_via_browser(url, state_file)
                page_result["fetch_method"] = "browse"
                page_result["content"] = browser_result

        except Exception as e:
            logger.error(f"All extraction methods failed for {url}: {e}")
            page_result["error"] = str(e)

        results.append(page_result)
        time.sleep(INTER_REQUEST_DELAY_SECONDS)

    # Write to stage_outputs JSONB
    write_stage_output(job_id, stage=2, data={"pages": results})

    # Chain to Stage 3
    from tasks.stage_3_brief import generate_brief
    generate_brief.delay(job_id)
```

---

## 6. Output Schema (stage_outputs JSONB)

Written to `pipeline_jobs.stage_outputs` under key `"2"`.

```json
{
  "2": {
    "pages": [
      {
        "url": "https://competitor.com/article",
        "fetch_method": "browse",
        "extracted_at": "2025-04-02T10:23:45+00:00",
        "content": {
          "body_text": "Full rendered body text...",
          "word_count": 1842,
          "headings": [
            {"tag": "H1", "text": "Main title"},
            {"tag": "H2", "text": "Section heading"}
          ],
          "schema_markup": [
            {
              "@context": "https://schema.org",
              "@type": "Article",
              "name": "...",
              "about": {"@type": "Thing", "sameAs": "https://www.wikidata.org/wiki/Q..."}
            }
          ],
          "links": [
            {"text": "anchor text", "href": "https://..."}
          ],
          "meta": {
            "title": "Page title",
            "description": "Meta description",
            "canonical": "https://..."
          }
        },
        "error": null
      }
    ]
  }
}
```

**Key fields for downstream stages:**

| Field | Used by | Purpose |
|-------|---------|---------|
| `body_text` | Stage 3 (Brief), Stage 7 (spaCy NER) | Raw content for NLP + brief |
| `headings` | Stage 4 (Outline), Stage 7 | Topic structure |
| `schema_markup[].about.sameAs` | Entity graph | Wikidata/DBpedia entity IDs |
| `schema_markup[].mentions` | Entity graph | Co-occurring entities |
| `links` | Stage 6 (Internal linking) | pgvector anchor matching |
| `fetch_method` | Observability | Track browse fallback rate |
| `error` | Retry logic | Identify failed pages |

---

## 7. Deployment: Container Setup

### 7.1 Dockerfile additions (Celery worker image)

```dockerfile
# Install Bun runtime (needed to run the browse binary)
RUN curl -fsSL https://bun.sh/install | bash
ENV PATH="/root/.bun/bin:$PATH"

# Copy pre-built browse binary
COPY browse/dist/browse /usr/local/bin/browse
RUN chmod +x /usr/local/bin/browse

# Install Playwright system dependencies (Chromium)
RUN apt-get update && apt-get install -y \
    libglib2.0-0 libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 \
    libcups2 libdrm2 libdbus-1-3 libxkbcommon0 libatspi2.0-0 \
    libx11-6 libxcomposite1 libxdamage1 libxext6 libxfixes3 libxrandr2 \
    libgbm1 libpango-1.0-0 libcairo2 libasound2 \
    && rm -rf /var/lib/apt/lists/*

# Install Chromium via Playwright
RUN bunx playwright install chromium

# State directory for browse daemon
RUN mkdir -p /tmp/gstack-browse
```

### 7.2 Environment variables

```env
BROWSE_BINARY_PATH=/usr/local/bin/browse
CELERY_WORKER_NAME=worker@hostname   # set by Celery automatically
```

### 7.3 Railway / GCP VM worker startup

No special configuration needed. Browse daemons start on first use and self-manage. Each `celery worker` process gets its own Chromium instance via the `CELERY_WORKER_NAME` isolation.

---

## 8. Error Handling

| Failure mode | Behaviour |
|-------------|-----------|
| Trafilatura returns None | Route to browse fallback |
| Trafilatura returns < 500 chars | Route to browse fallback |
| Browse binary not found | Raise `RuntimeError` at task start — fail fast, don't silently skip |
| Browse `goto` timeout (30s) | Log error, mark page `error`, continue to next URL |
| Browse daemon crash mid-job | CLI auto-restarts daemon on next command |
| All methods fail for a URL | Record `error` in output, do not abort job — partial results are valid |
| Celery task retry | `stage_outputs["2"]` already written pages are NOT re-scraped — check for existing output before starting |

---

## 9. Observability

Log these per-page for monitoring browse fallback rate and detecting regressions:

```python
logger.info(
    "stage_2_page_scraped",
    extra={
        "job_id": job_id,
        "url": url,
        "fetch_method": page_result["fetch_method"],  # "trafilatura" | "browse"
        "word_count": page_result["content"]["word_count"] if page_result["content"] else 0,
        "error": page_result["error"],
    }
)
```

**Target metric:** browse fallback rate should be 20–40% of scraped pages (typical SPA prevalence in competitive SEO niches). If it's 0%, the detection heuristic is broken. If it's 80%+, check if Trafilatura is regressing.

---

## 10. Not In Scope

- Fingerprint spoofing / bot detection evasion (browse uses default Playwright UA)
- Parallel within-job scraping (sequential with 0.3s delay is sufficient for 10 pages)
- Full network response body capture (URL + status is sufficient for Stage 2; revisit for Stage 7 if needed)
- Competitor domain crawls (separate job type, separate spec)
