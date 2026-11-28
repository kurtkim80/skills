# PatentsView Query Operators & Payload Templates

Base endpoint: `https://search.patentsview.org/api/v1/patent/`
Required header: `X-Api-Key: $PATENTSVIEW_API_KEY`

## 1. Operators Summary

- **Comparison:** `_eq`, `_neq`, `_gt`, `_gte`, `_lt`, `_lte`, `_begins`, `_contains`
- **Text Search:** `_text_all`, `_text_any`, `_text_phrase`
- **Logical:** `_and`, `_or`, `_not`

## 2. Prior Art & Assignee Payload Examples

```json
{
  "q": {
    "_and": [
      {
        "_or": [
          { "_text_phrase": { "patent_title": "wireless charging" } },
          { "_text_all": { "patent_abstract": "wireless power transfer" } }
        ]
      },
      { "_lt": { "patent_date": "2023-01-01" } },
      { "patent_type": "utility" }
    ]
  },
  "f": [
    "patent_id",
    "patent_title",
    "patent_abstract",
    "patent_date",
    "inventors.inventor_name_last",
    "assignees.assignee_organization",
    "cpc_current.cpc_group_id"
  ],
  "s": [{ "patent_date": "desc" }],
  "o": { "size": 100 }
}
```

## 3. Minimal Python Query Helper

```python
import os
import httpx

def search_patents(payload: dict) -> dict:
    api_key = os.environ["PATENTSVIEW_API_KEY"]
    resp = httpx.post(
        "https://search.patentsview.org/api/v1/patent/",
        headers={"X-Api-Key": api_key},
        json=payload,
        timeout=30.0,
    )
    resp.raise_for_status()
    return resp.json()
```
