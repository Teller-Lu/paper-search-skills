---
name: sciencedirect
description: >-
  ScienceDirect (Elsevier) academic literature router skill via Chrome DevTools MCP: search, advanced search, result parsing, pagination, article metadata, journal browsing, PDF download, and RIS/BibTeX/Zotero export. Use whenever the user needs to search or extract papers/journals from ScienceDirect.
---

# ScienceDirect Router Skill

Operate Chrome via Chrome DevTools MCP (`mcp__chrome-devtools__*`) on ScienceDirect (`https://www.sciencedirect.com` or institutional proxy `BASE_URL`).

## Prerequisites & Anti-Detection Rules

1. **Detect `BASE_URL` first**: Check open tabs via `list_pages` / `take_snapshot` to reuse direct or institutional proxy URL (WebVPN/EZProxy). If none is open, ask the user which URL to use.
2. **Primary key**: Article **PII** (Publisher Item Identifier, e.g. `S0957417426005245`). Preserve PIIs across detail, download, and export.
3. **Mandatory `initScript` on every `navigate_page`**:
   `initScript: "Object.defineProperty(navigator, 'webdriver', {get: () => undefined})"`
4. **Do NOT use `wait_for`**: ScienceDirect snapshots can exceed 250K+ chars. Use polling inside `evaluate_script` instead to return structured JSON only.
5. **Cloudflare / Login check**: After navigation, if a Cloudflare captcha / "Are you a robot" / login redirect appears, stop and ask the user to complete verification/login in Chrome, then continue. Space out navigations.

## Operation Routing Table

Read **only** the reference file needed for the current operation:

| Task | Reference File | Notes |
| :--- | :--- | :--- |
| Keyword search (`/sd-search`) | [search.md](./references/search.md) | URL-constructed keyword search + structured extraction |
| Filtered advanced search (`/sd-advanced-search`) | [advanced-search.md](./references/advanced-search.md) | Author, journal, year, title, keywords |
| Re-parse open search results page | [parse-results.md](./references/parse-results.md) | Extract results from current tab |
| Pagination, sort, page size (`/sd-navigate-pages`) | [navigate-pages.md](./references/navigate-pages.md) | Next/page N, sort order, results per page |
| Article metadata (`/sd-paper-detail`) | [paper-detail.md](./references/paper-detail.md) | Abstract, authors, keywords, DOI, references, PDF link |
| Browse journal (`/sd-journal-browse`) | [journal-browse.md](./references/journal-browse.md) | Journal info, impact factor, CiteScore, issues, articles |
| Download PDF (`/sd-download`) | [download.md](./references/download.md) | Requires institutional/subscriber access |
| Export RIS/BibTeX/Zotero (`/sd-export`) | [export.md](./references/export.md) | Batch/single export + [push_to_zotero.py](./scripts/push_to_zotero.py) |

## Typical Compound Workflows

1. **Search → Detail → Export / Download**: `search.md` (or `advanced-search.md`) → collect PIIs → `paper-detail.md` → `export.md` / `download.md`.
