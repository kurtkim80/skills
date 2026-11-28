# Web Data Extraction & Pipeline Resilience Reference

## 1. Transport Selection Matrix

| Target Pattern                    | Preferred Tooling                         | Avoid                                 |
| --------------------------------- | ----------------------------------------- | ------------------------------------- |
| Public REST/GraphQL or sitemap    | `httpx` + `json` / `xml.etree`            | Launching Chromium for JSON endpoints |
| Server-rendered HTML / JSON-LD    | `httpx` + `selectolax` / `beautifulsoup4` | Regex HTML parsing                    |
| Client-rendered SPA / dynamic DOM | `playwright` (wait for network/selector)  | Arbitrary fixed `sleep()` waits       |

## 2. Retry, Rate Limit & Checkpoint Pattern

```python
import json, time
from pathlib import Path
import httpx

def fetch_with_backoff(client: httpx.Client, url: str, retries: int = 3) -> httpx.Response:
    for attempt in range(retries):
        resp = client.get(url, timeout=20.0)
        if resp.status_code in (429, 500, 502, 503, 504) and attempt < retries - 1:
            retry_after = float(resp.headers.get("Retry-After", 2 ** attempt))
            time.sleep(min(retry_after, 30.0))
            continue
        resp.raise_for_status()
        return resp
    raise RuntimeError(f"Exhausted retries for {url}")
```

## 3. JSONL + Deduplication Best Practices

- Stream records incrementally to `.jsonl` (`append` + `flush`) instead of holding huge lists in memory.
- Maintain a `seen_ids` set loaded from existing output at startup so interrupted crawls resume cleanly.
- Normalize dates to ISO-8601 UTC, strip HTML entities/whitespace, and preserve raw source URLs for downstream auditing.
