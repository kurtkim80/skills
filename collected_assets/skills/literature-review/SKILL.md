---
name: literature-review
description: Conduct systematic, multi-database academic and technical literature reviews across PubMed, arXiv, bioRxiv, Semantic Scholar, and Crossref with structured screening, deduplication, and verified citations. Use when synthesizing research papers, running systematic reviews, or mining academic corpora; use deep-research for general web/product research and search-strategy for internal workspace search.
---

# Literature Review

Execute reproducible, multi-source academic literature searches, screening, data extraction, and citation-verified synthesis.

## Inspect First

Before starting a review, clarify or inspect:

- Research question (PICO or structured scope), target time window, and inclusion/exclusion criteria
- Available search tools/APIs (web search, PubMed E-utilities, arXiv API, Semantic Scholar, Crossref, local PDFs)
- Output requirements (synthesis report, evidence table, PRISMA-style screening counts, or citation style such as APA, Nature, or Vancouver)

## Systematic Workflow

1. **Scope & Search Protocol:** Decompose the topic into core concepts, synonyms, and boolean queries; search at least two complementary databases (e.g., PubMed + arXiv / Semantic Scholar) to avoid single-index bias.
2. **Collect & Deduplicate:** Capture title, authors, year, venue, DOI/arXiv ID/PMID, abstract, and URL; deduplicate records by normalized DOI, PMID, arXiv ID, or fuzzy title match.
3. **Two-Stage Screening:** Screen titles and abstracts against explicit inclusion/exclusion criteria first, then inspect full texts of shortlisted papers; log exclusion reasons and counts for transparency.
4. **Structured Extraction & Quality Appraisal:** Extract study design, sample/dataset size, methodology, primary metrics, and limitations into a consistent schema; distinguish peer-reviewed studies from unreviewed preprints.
5. **Thematic Synthesis & Citation Verification:** Organize findings by theme, consensus, and contradiction rather than paper-by-paper summaries. Verify every cited DOI, author list, year, and claim directly against retrieved records—never fabricate or guess bibliographic metadata.

See [search-and-synthesis-protocol.md](references/search-and-synthesis-protocol.md) for database query templates, evidence table schemas, and citation verification checks.

## Verification Checklist

- [ ] Search queries, date cutoffs, and databases searched are documented
- [ ] Preprints (arXiv/bioRxiv) are clearly labeled separately from peer-reviewed publications
- [ ] Every citation's title, authors, year, and DOI/ID verified from fetched tool output
- [ ] Contradictory findings, sample limitations, and evidence gaps explicitly reported

## Reference

Adapted for this repository's standards with reference to `K-Dense-AI/literature-review` and `langchain-ai/arxiv-search`.
