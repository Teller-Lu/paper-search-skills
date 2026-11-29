---
name: google-scholar
description: >-
  Google Scholar (谷歌学术) academic literature router skill via Chrome DevTools MCP: search, advanced search, cited-by citation tracking, full-text link discovery (PDF/DOI/Sci-Hub/publisher), pagination, and BibTeX/Zotero export. Use whenever the user needs to search or extract data from Google Scholar (scholar.google.com).
---

# Google Scholar Router Skill

Operate Chrome via Chrome DevTools MCP (`mcp__chrome-devtools__*`) on `https://scholar.google.com`. **DOM scraping only** (`evaluate_script` with CSS selectors — Google Scholar has no public API).

## Prerequisites & Core Rules

1. **Tab selection**: Call `list_pages` → `select_page` for a `scholar.google.com` tab (or `new_page` to `https://scholar.google.com/`).
2. **Primary key**: `data-cid` (Cluster ID attribute on `#gs_res_ccl .gs_r.gs_or.gs_scl`). Track `data-cid` across search, cited-by, fulltext, and export.
3. **CAPTCHA handling (`#gs_captcha_ccl` / `{error: 'captcha'}`)**: **Stop immediately**, ask the user to solve the CAPTCHA manually in Chrome, and wait for confirmation. Never retry automatically.
4. **Pace operations & preserve visibility**: Always `navigate_page` cleanly without rapid successive requests. Highlight free PDF/HTML links and citation counts (`Cited by N`).

## Operation Routing Table

Read **only** the reference file needed for the current operation:

| Task | Reference File | Notes |
| :--- | :--- | :--- |
| Keyword search (`/gs-search`) | [search.md](./references/search.md) | Structured results with `data-cid`, citations, full-text links |
| Filtered advanced search (`/gs-advanced-search`) | [advanced-search.md](./references/advanced-search.md) | Author, journal (`as_publication`), year (`as_ylo`/`as_yhi`), exact phrase, title-only |
| Citation tracking (`/gs-cited-by`) | [cited-by.md](./references/cited-by.md) | Find citing papers via `data-cid` |
| Full-text link discovery (`/gs-fulltext`) | [fulltext.md](./references/fulltext.md) | Direct PDF, DOI, Sci-Hub, publisher links |
| Pagination (`/gs-navigate-pages`) | [navigate-pages.md](./references/navigate-pages.md) | Next/previous/specific results page |
| Export BibTeX / push to Zotero (`/gs-export`) | [export.md](./references/export.md) | Cite dialog BibTeX extraction + [push_to_zotero.py](./scripts/push_to_zotero.py) |

## Typical Compound Workflows

1. **Search → Cited-by → Export**: `search.md` (or `advanced-search.md`) → pick `data-cid` → `cited-by.md` / `fulltext.md` → `export.md`.
