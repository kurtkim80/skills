# Multi-Database Literature Search & Synthesis Protocol

## 1. Complementary Database Selection

| Domain                              | Primary Sources                                        | Notes                                                                       |
| ----------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| Computer Science, AI, Math, Physics | arXiv API, Semantic Scholar, Crossref                  | Check whether arXiv preprints have subsequent peer-reviewed venue versions. |
| Biomedical & Life Sciences          | PubMed (NCBI E-utilities), Europe PMC, bioRxiv/medRxiv | Use MeSH terms alongside free-text keywords in PubMed.                      |
| Broad Cross-Disciplinary            | OpenAlex, Crossref, Semantic Scholar                   | Useful for citation-chaining (forward/backward references).                 |

## 2. arXiv & Crossref Query Examples

```bash
# arXiv API Atom feed query (CS.IR / cs.CL example)
curl -sG "https://export.arxiv.org/api/query" \
  --data-urlencode "search_query=all:\"retrieval augmented generation\" AND cat:cs.CL" \
  --data-urlencode "start=0" \
  --data-urlencode "max_results=20" \
  --data-urlencode "sortBy=submittedDate"
```

- Always respect API rate limits (e.g., <= 1 request every 3 seconds on arXiv export API; include a contact/User-Agent header on Crossref/OpenAlex).

## 3. Evidence Extraction Schema

Track consistent columns across all included papers:

- `id` (DOI / PMID / arXiv ID)
- `title`, `authors`, `year`, `venue`, `peer_reviewed` (`true`/`false`)
- `study_type` (empirical, benchmark, survey, RCT, meta-analysis)
- `dataset_or_sample`, `method_summary`, `key_findings`, `limitations`
- `screening_status` (`included` / `excluded` + reason)
