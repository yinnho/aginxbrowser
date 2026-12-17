<div align="center">

# ⚠️ 本项目已迁移

**AginxBrowser 已更名为 [Diting（`yinnho/diting`）](https://github.com/yinnho/diting)。**

同一引擎、同一团队、新名字。**所有活跃开发、发版与 issue 都在新址**——
本仓库冻结在 v0.6.4，仅作历史可读保留。

</div>

---

<div align="center">

[![diting stars](https://img.shields.io/github/stars/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/stargazers)
[![diting release](https://img.shields.io/github/v/release/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/releases/latest)
[![Glama MCP](https://glama.ai/mcp/servers/yinnho/diting/badges/score.svg)](https://glama.ai/mcp/servers/yinnho/diting)

</div>

# → [github.com/yinnho/diting](https://github.com/yinnho/diting)

**单二进制 Rust + V8 网页与信息引擎（零 Chromium、零 Docker、零 Node.js）**——
自托管 Firecrawl v1/v2 & Playwright CDP 替代方案，内置 15 工具 MCP stdio 服务器（`diting mcp`）、原生 WebMCP 与 21 引擎聚合搜索。

如果你 star 过本仓库，请移步 star
[diting](https://github.com/yinnho/diting)——所有新版本都在那里发。

```bash
# Homebrew（macOS / Linux）
brew install yinnho/tap/diting

# 官方预编译二进制（Linux / macOS / Windows）
curl -fsSL https://diting.aginx.net/install.sh -o install.sh && sh install.sh

# 内置 15 工具 MCP stdio 服务器（零 Node.js）
diting mcp

# Agent Skill（skills.sh）
npx skills add yinnho/diting
```

## 迁移对照

| | 本仓库（aginxbrowser） | 新仓库（[diting](https://github.com/yinnho/diting)） |
|---|---|---|
| 最后版本 | v0.6.4（冻结） | [最新版（`v0.16.x+`）](https://github.com/yinnho/diting/releases/latest) |
| 官网 | `browser.aginx.net` | [diting.aginx.net](https://diting.aginx.net/) |
| 二进制名 | `aginxbrowser` | `diting` |
| Homebrew | `homebrew-aginxbrowser`（冻结） | `brew install yinnho/tap/diting` |
| MCP 注册 | `net.aginx/aginxbrowser`（旧） | `io.github.yinnho/diting` + 原生 `diting mcp` |
| Agent Skill | `npx skills add yinnho/aginxbrowser` | `npx skills add yinnho/diting` |
| 配置目录 | `~/.aginxbrowser` | `~/.diting`（环境变量桥接兼容） |
| 环境变量前缀 | `AGINXBROWSER_*` | `DITING_*`（旧名仍接受） |
| HTTP API | 形状一致——迁移只需换进程名 | |

旧 v0.6.x release 资产保留可用（存量安装不受影响），但不再更新。

---

*[English migration notice](README.md)*
