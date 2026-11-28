---
name: confluence
description: Search, read, create, and update Confluence pages, spaces, CQL queries, and comments via an active Atlassian MCP server or Confluence REST API. Use when working specifically with Confluence documentation and knowledge bases; do not trigger for Jira issue tracking.
---

# Confluence Operations

Read, search, structure, and safely update Confluence spaces and pages using connected Atlassian MCP tools or documented REST endpoints.

## Inspect First

Before performing Confluence actions, inspect:

- Which Atlassian/Confluence tools or MCP server endpoints are actually connected and authenticated in the current environment
- Target Confluence Cloud vs. Data Center/Server deployment (API paths and storage format details differ)
- Target `spaceKey`, parent page ID, page version number, and whether pages use Atlas/ADF or Confluence Storage Format (XHTML)

## Core Workflow & Safety Rules

1. **Search Before Creating:** Run CQL or title/space searches first to avoid duplicating existing documentation pages.
2. **Preserve Structure & Version Numbers on Updates:** Always read the current page content and `version.number` before updating; increment `version.number` on updates and avoid unintentionally wiping macros, embedded attachments, or child-page references.
3. **Ask Confirmation Before Destructive or Broad Writes:** Never delete pages/spaces or overwrite shared team runbooks without explicit user confirmation of the target page ID and diff summary.
4. **Format Cleanly for Confluence:** Use clean headings, tables, status/info callout macros supported by the target format, and explicit links to related Jira keys or architecture docs.
5. **Scope Boundary:** Keep this skill strictly for Confluence knowledge-base operations; use dedicated Jira CLI/tools for issue workflows.

## Verification Checklist

- [ ] Target space, parent page, and page ID verified before write operations
- [ ] Page updates preserve existing macros/metadata and increment version cleanly
- [ ] Resulting page URL and summary of changes reported clearly

## Reference

Adapted for this repository's standards with reference to `disusered/dotfiles-universal` (`confluence`).
