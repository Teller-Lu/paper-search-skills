# Paper Search Skills (`v1.0.3`)

[English](#english) | [中文](#中文)

A unified academic literature plugin bundling **4 platform Router Skills** (covering 30 progressive-disclosure sub-workflows) + **4 orchestrator agents** across **CNKI (中国知网)**, **Google Scholar**, **ScienceDirect (Elsevier)**, and **Web of Science** — all powered by Chrome DevTools MCP.

---

<a id="english"></a>

## English

### Coverage (`v1.0.3` Router Architecture)

Each database is consolidated into a single lightweight **Router Skill** (`SKILL.md` with routing table & anti-bot rules) plus modular `references/*.md` and `scripts/push_to_zotero.py` loaded on demand:

| Database | Router Skill | Sub-workflows (`references/`) | Agent | Primary Key |
|---|---|---|---|---|
| [CNKI (中国知网)](https://www.cnki.net) | `cnki` | 10 (`search`, `advanced-search`, `parse-results`, `navigate-pages`, `paper-detail`, `journal-search`, `journal-index`, `journal-toc`, `download`, `export`) | `cnki-researcher` | `dbcode` / `filename` |
| [Google Scholar](https://scholar.google.com) | `google-scholar` | 6 (`search`, `advanced-search`, `cited-by`, `fulltext`, `navigate-pages`, `export`) | `gs-researcher` | `data-cid` |
| [ScienceDirect (Elsevier)](https://www.sciencedirect.com) | `sciencedirect` | 8 (`search`, `advanced-search`, `parse-results`, `navigate-pages`, `paper-detail`, `journal-browse`, `download`, `export`) | `sd-researcher` | `PII (S...)` |
| [Web of Science](https://www.webofscience.com) | `wos` | 7 (`search`, `paper-detail`, `navigate-pages`, `parse-results`, `download`, `export`, `wos-dom`) | `wos-researcher` | `WOS:UT` |

### Prerequisites

- AI coding agent supporting `SKILL.md` + Chrome DevTools MCP (Antigravity, Claude Code, Codex, etc.)
- Chrome browser
- [Zotero](https://www.zotero.org/) desktop app (optional, for citation export)
- Python 3 (optional, for `scripts/push_to_zotero.py`)
- Institutional login for ScienceDirect / Web of Science PDF download

### Installation

#### Antigravity
Copy or install this repository as a plugin under `~/.gemini/config/plugins/paper-search/` (root `plugin.json` ships with `"disabled": true` for on-demand activation), alongside the official **Chrome DevTools** Marketplace plugin.

#### Claude Code
1. Install Chrome DevTools MCP:
   ```bash
   claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
   ```
2. Copy `skills/` and `agents/` into `.claude/` (or install via marketplace).

### Project Structure

```text
paper-search-skills/
├── plugin.json                 # Antigravity native manifest (v1.0.3)
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── cnki/                   # Router SKILL.md + references/ (10) + scripts/
│   ├── google-scholar/         # Router SKILL.md + references/ (6) + scripts/
│   ├── sciencedirect/          # Router SKILL.md + references/ (8) + scripts/
│   └── wos/                    # Router SKILL.md + references/ (7) + scripts/
└── agents/
    ├── cnki-researcher.md
    ├── gs-researcher.md
    ├── sd-researcher.md
    └── wos-researcher.md
```

---

<a id="中文"></a>

## 中文

一站式学术文献检索插件（`v1.0.3`），采用 **4 个平台 Router Skill + `references/` 按需披露架构**（整合原 30 个子技能与 4 个调度 Agent），覆盖 **CNKI 中国知网**、**Google Scholar 谷歌学术**、**ScienceDirect (Elsevier)** 与 **Web of Science**，全部通过 Chrome DevTools MCP 执行。

### 覆盖范围（`v1.0.3` 路由架构）

每个平台仅暴露 1 个顶层 `SKILL.md` 路由入口（含主键、反爬策略与操作路由表），具体步骤脚本拆入 `references/*.md` 与 `scripts/push_to_zotero.py` 按需读取，大幅降低会话常驻上下文占用：

| 数据库 | Router Skill | 子流程（`references/`） | Agent | 主键 |
|---|---|---|---|---|
| [CNKI 中国知网](https://www.cnki.net) | `cnki` | 10 个（检索、高级检索、解析、翻页、详情、期刊检索/收录/目录、下载、导出） | `cnki-researcher` | `dbcode` / `filename` |
| [Google Scholar 谷歌学术](https://scholar.google.com) | `google-scholar` | 6 个（检索、高级检索、施引追踪、全文链接、翻页、导出） | `gs-researcher` | `data-cid` |
| [ScienceDirect (Elsevier)](https://www.sciencedirect.com) | `sciencedirect` | 8 个（检索、高级检索、解析、翻页、详情、期刊浏览、下载、导出） | `sd-researcher` | `PII (S...)` |
| [Web of Science](https://www.webofscience.com) | `wos` | 7 个（检索、详情、翻页、解析、下载、导出、`wos-dom`） | `wos-researcher` | `WOS:UT` |

### 核心设计

- **渐进式路由（Router Skill）** — 平时仅注入 4 条平台技能摘要，执行特定任务时再按路由表读取对应的 `references/*.md`。
- **单次异步脚本** — 通过 Chrome DevTools MCP 的 `evaluate_script` 直接提取结构化 JSON，避免截图识别或超长快照。
- **验证码感知** — 检测腾讯滑块（CNKI）、Google reCAPTCHA、Cloudflare 等挑战并暂停等待人工处理。
- **Zotero 推送** — 各平台内置 `scripts/push_to_zotero.py`，支持通过 Zotero Connector API 推送条目。

---

## License

MIT
