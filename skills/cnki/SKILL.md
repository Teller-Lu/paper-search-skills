---
name: cnki
description: >-
  CNKI (中国知网) academic literature router skill via Chrome DevTools MCP: search, advanced search (SCI/EI/CSSCI/北大核心/CSCD), result parsing, pagination, paper details, journal lookup/indexing/TOC, PDF/CAJ download, and RIS/GB/T 7714/Zotero export. Use whenever the user needs to interact with CNKI (cnki.net).
---

# CNKI (中国知网) Router Skill

Operate Chrome via Chrome DevTools MCP (`mcp__chrome-devtools__*`) on `https://www.cnki.net`. User handles login manually.

## Prerequisites & Core Rules

1. **Tab selection**: Call `list_pages` → `select_page` for an open `cnki.net` tab (or `new_page` to `https://www.cnki.net`).
2. **Primary key**: CNKI `dbcode` + `filename` (extracted from detail URL / result row).
3. **Anti-bot Tencent slider captcha ("拖动下方拼图完成验证")**: Cannot be solved programmatically. **Stop immediately**, ask the user to complete the puzzle manually in Chrome, and wait for confirmation before continuing.
4. **Page management**: Journal/paper details often open in new tabs — use `list_pages` + `select_page` to switch; wait after navigation (`wait_for` / polling) and take fresh snapshots when needed.
5. **Pace operations**: Avoid rapid page cycling. Match the user's language.

## Operation Routing Table

Read **only** the reference file needed for the current operation:

| Task | Reference File | Notes |
| :--- | :--- | :--- |
| Keyword search (`/cnki-search`) | [search.md](./references/search.md) | Basic keyword search + result extraction |
| Filtered advanced search (`/cnki-advanced-search`) | [advanced-search.md](./references/advanced-search.md) | Author, title, journal, date range, SCI/EI/CSSCI/北大核心/CSCD |
| Parse open search results page | [parse-results.md](./references/parse-results.md) | Extract structured rows from current results page |
| Pagination & sort order | [navigate-pages.md](./references/navigate-pages.md) | Next/prev/page N, sort by date/citations/downloads |
| Paper full metadata | [paper-detail.md](./references/paper-detail.md) | Title, authors, affiliations, abstract, keywords, fund, classification |
| Journal search | [journal-search.md](./references/journal-search.md) | Find journal by name, ISSN, CN, or sponsor |
| Journal indexing & impact factor | [journal-index.md](./references/journal-index.md) | 北大核心/CSSCI/CSCD/SCI/EI indexing & impact factors |
| Journal issue TOC & cover PDF | [journal-toc.md](./references/journal-toc.md) | Browse issue table of contents & download original TOC PDF |
| Download paper PDF/CAJ | [download.md](./references/download.md) | Requires logged-in CNKI session |
| Export citation / push to Zotero | [export.md](./references/export.md) | RIS / GB/T 7714 / Zotero via [push_to_zotero.py](./scripts/push_to_zotero.py) |

## Typical Compound Workflows

1. **Search → Filter → Export**: `search.md` (or `advanced-search.md`) → `parse-results.md` → `paper-detail.md` (if abstract/fund needed) → `export.md` / `download.md`.
2. **Paper → Journal Level Check**: `search.md` → `paper-detail.md` → `journal-index.md` using the paper's journal name.
