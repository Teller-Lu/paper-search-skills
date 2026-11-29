---
name: wos
description: >-
  Web of Science (WoS) academic literature router skill via Chrome DevTools MCP: API-first and DOM-fallback search, pagination, full record metadata (JIF/JCR), PDF download via publisher links, and Zotero/RIS/BibTeX/Excel export. Use whenever the user needs to search or export from Web of Science (webofscience.com).
---

# Web of Science (WoS) Router Skill

Operate Chrome via Chrome DevTools MCP (`mcp__chrome-devtools__*`) on Web of Science (`webofscience.com` or institutional proxy).

## Prerequisites & Core Rules

1. **API-first, DOM fallback**: Prefer `evaluate_script` with `fetch` to `POST /api/wosnx/core/runQuerySearch?SID={SID}` (extract `SID` from `performance.getEntriesByType('resource')`); fall back to URL navigation + DOM scraping ([wos-dom.md](./references/wos-dom.md)) when API is unavailable.
2. **Primary key**: WoS Accession Number (`WOS:UT`, e.g. `WOS:000779183600001`). Link search → detail → download → export via `WOS:UT`.
3. **Mandatory `initScript` on every `navigate_page`**:
   `initScript: "Object.defineProperty(navigator, 'webdriver', {get: () => undefined})"`
4. **Never use `wait_for` or `take_screenshot` for data**: Use polling loops inside `evaluate_script` to return structured JSON only.

## Operation Routing Table

Read **only** the reference file needed for the current operation:

| Task | Reference File | Notes |
| :--- | :--- | :--- |
| Search by topic/author/DOI/query (`/wos-search`) | [search.md](./references/search.md) | API-first `runQuerySearch` (`WOS.SCI`/`SSCI`/`CPCI-S`) + DOM fallback |
| Full record metadata (`/wos-paper-detail`) | [paper-detail.md](./references/paper-detail.md) | Abstract, JIF/JCR quartile, keywords, citations |
| Pagination (`/wos-navigate-pages`) | [navigate-pages.md](./references/navigate-pages.md) | Offset via `retrieve.first` or URL page navigation |
| Parse results from API/DOM | [parse-results.md](./references/parse-results.md) | NDJSON / DOM result extraction |
| Download PDF via publisher (`/wos-download`) | [download.md](./references/download.md) | Publisher full-text link resolution |
| Export Zotero/RIS/BibTeX/Excel (`/wos-export`) | [export.md](./references/export.md) | Export workflows + [push_to_zotero.py](./scripts/push_to_zotero.py) |
| DOM selector & API fallback reference | [wos-dom.md](./references/wos-dom.md) | Shared WoS DOM selectors and URL patterns |

## Typical Compound Workflows

1. **Search → Detail → Export / Download**: `search.md` → `paper-detail.md` (`WOS:UT`) → `export.md` / `download.md`.
