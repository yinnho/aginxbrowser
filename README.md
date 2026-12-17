<div align="center">

# ⚠️ This project has moved

**AginxBrowser is now [Diting (`yinnho/diting`)](https://github.com/yinnho/diting).**

Same engine, same team, new name. **All active development, releases, and
issues live at the new address** — this repository is frozen at v0.6.4 and
kept readable for history.

</div>

---

<div align="center">

[![diting stars](https://img.shields.io/github/stars/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/stargazers)
[![diting release](https://img.shields.io/github/v/release/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/releases/latest)
[![Glama MCP](https://glama.ai/mcp/servers/yinnho/diting/badges/score.svg)](https://glama.ai/mcp/servers/yinnho/diting)

</div>

# → [github.com/yinnho/diting](https://github.com/yinnho/diting)

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary — zero Chromium, zero Docker, zero Node.js.**
HTTP API, Firecrawl v1/v2 (`/v1/scrape`, `/v1/search`, `/v1/map`), CDP (Playwright `connectOverCDP`), native WebMCP, 21-engine meta-search, and a built-in 15-tool MCP stdio server (`diting mcp`).

If you starred this repo, star [diting](https://github.com/yinnho/diting) —
that's where all current and future releases land.

```bash
# Homebrew (macOS / Linux)
brew install yinnho/tap/diting

# Official release binary (Linux / macOS / Windows)
curl -fsSL https://diting.aginx.net/install.sh -o install.sh && sh install.sh

# Built-in 15-tool MCP stdio server (zero Node.js)
diting mcp

# Agent skill (skills.sh)
npx skills add yinnho/diting
```

## Migration notes

| | here (aginxbrowser) | new ([diting](https://github.com/yinnho/diting)) |
|---|---|---|
| Last release | v0.6.4 (frozen) | [Latest release (`v0.16.x+`)](https://github.com/yinnho/diting/releases/latest) |
| Homepage | `browser.aginx.net` | [diting.aginx.net](https://diting.aginx.net/) |
| Binary name | `aginxbrowser` | `diting` |
| Homebrew | `homebrew-aginxbrowser` (frozen) | `brew install yinnho/tap/diting` |
| MCP Registry | `net.aginx/aginxbrowser` (legacy) | `io.github.yinnho/diting` + `diting mcp` stdio |
| Agent Skill | `npx skills add yinnho/aginxbrowser` | `npx skills add yinnho/diting` |
| Config dir | `~/.aginxbrowser` | `~/.diting` (env bridge in place) |
| Env prefix | `AGINXBROWSER_*` | `DITING_*` (old names still accepted) |
| HTTP API | same shape — port your calls, only the process name changes |

Old v0.6.x release assets stay up so existing installs keep working; they will not receive updates.

## Why the rename

The engine grew its own identity: own V8 integration, own runtime
(`diting_runtime`), own CSS/layout/paint/WebCrypto stack — no Chromium anywhere.
The new name owns that story. Full continuity notes in the
[new repo's docs](https://github.com/yinnho/diting/tree/main/docs).

---

*The Chinese README carries the same migration notice:
[中文迁移说明](README.zh-CN.md).*
