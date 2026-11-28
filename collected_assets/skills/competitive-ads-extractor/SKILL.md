---
name: competitive-ads-extractor
description: Extract, categorize, and analyze competitor advertisements from public ad libraries (Meta Ad Library, LinkedIn Ad Library, Google Ads Transparency Center) to uncover messaging, pain points, hooks, and creative formats. Use when auditing competitor ad strategies or building creative briefs; use marketing-strategy-pmm for broader positioning and executing-marketing-campaigns for launching campaigns.
---

# Competitive Ads Extractor

Collect and synthesize competitor ad creatives from public ad transparency libraries into structured messaging insights and creative test hypotheses.

## Inspect First

Before extracting or analyzing ads, clarify or inspect:

- Target competitors, geographic market/country filter, and platforms (Meta Ad Library, LinkedIn Ad Library, Google Ads Transparency Center)
- Available access method (official Ad Library API, browser inspection, or user-provided exports/screenshots—never bypass CAPTCHAs or login walls)
- Analysis goal (messaging angles, landing-page alignment, creative format mix, or longevity/winning-ad signals)

## Extraction & Analysis Workflow

1. **Capture Structured Ad Metadata:** Record advertiser name, platform, active/start date (longevity is a strong proxy for profitable spend), media format (static, carousel, UGC video, motion), primary copy, headline, CTA, and destination URL/domain.
2. **Cluster by Pain Point & Hook:** Group extracted ads by the core problem highlighted, target persona, value proposition, and opening hook (stat, question, social proof, contrast/before-after).
3. **Evaluate Creative & Funnel Alignment:** Compare ad promises against the linked landing page headline, social proof, and offer friction (free trial, demo, lead magnet).
4. **Synthesize Actionable Patterns:** Output a structured comparison matrix highlighting:
   - Top recurring angles and longest-running creatives
   - Messaging gaps / underserved objections competitors ignore
   - Concrete creative & copy test hypotheses for the user's own campaigns

## Verification Checklist

- [ ] Extracted ad copy, dates, and URLs trace directly to observed ad library records (no fabricated examples)
- [ ] Long-running active ads distinguished from short-lived tests
- [ ] Findings organized into reusable messaging themes, format breakdown, and testable hypotheses

## Reference

Adapted for this repository's standards with reference to `ComposioHQ/awesome-claude-skills` (`competitive-ads-extractor`).
