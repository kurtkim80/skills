---
name: patent-search
description: Search and mine US patent metadata, claims counts, assignees, CPC classifications, and prior art using the PatentsView API. Use when conducting prior art searches, patent landscape analysis, or inventor/assignee mining; use literature-review for academic papers and deep-research for general web research.
---

# Patent Search

Run structured prior-art, assignee, inventor, and CPC-classification searches against the PatentsView Search API (`https://search.patentsview.org/api/v1/patent/`).

## Inspect First

Before executing patent queries, check:

- Whether `PATENTSVIEW_API_KEY` is configured in the environment (passed via `X-Api-Key` header; API limits apply per key, e.g., 45 req/min)
- Research goal: prior-art cutoff date (`patent_date`), freedom-to-operate (FTO), competitor portfolio tracking, or technology trend mining
- Required output fields (`patent_id`, `patent_title`, `patent_abstract`, `patent_date`, `assignees`, `inventors`, `cpc_current`)

## Search Workflow

1. **Combine Broad Keywords + CPC Codes:** Pair synonym groups (`_text_any`, `_text_phrase`) with Cooperative Patent Classification filters (`cpc_current.cpc_section_id`, `cpc_current.cpc_subsection_id`, `cpc_current.cpc_group_id`) so terminology differences do not hide relevant patents.
2. **Constrain Scope Explicitly:** Filter by `patent_type` (`utility`, `design`) and date range (`_gte`, `_lte`, `_lt` in `YYYY-MM-DD`)—especially cutoff dates for prior-art searches.
3. **Request Minimal Projections (`f`) & Paginate:** Request only needed fields in `f`, sort deterministically (`[{"patent_date": "desc"}]`), and paginate via `o.size` / cursor/after options cleanly while respecting the 45 req/min rate limit.
4. **Cross-Verify Claims & Legal Status:** Treat PatentsView abstracts and metadata as a discovery index; note that full claim construction, pending applications outside grant scope, and legal FTO opinions require inspecting official patent office records and legal counsel.

See [patentsview-query-guide.md](references/patentsview-query-guide.md) for JSON query operators, payload templates, and Python request helpers.

## Verification Checklist

- [ ] API key loaded from `PATENTSVIEW_API_KEY` environment variable (never hardcoded)
- [ ] Queries use explicit field projections (`f`) and date/type constraints
- [ ] Prior-art cutoff dates and non-US jurisdiction gaps explicitly documented
- [ ] All cited patent numbers, titles, and dates match retrieved API responses

## Reference

Adapted for this repository's standards with reference to PatentsView API documentation and `RobThePCGuy/patent-search`.
