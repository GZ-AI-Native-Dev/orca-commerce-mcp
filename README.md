# ClipForge Commerce MCP for Orca

[English](#english) | [中文](#中文)

<p align="center"><img src="assets/cover.jpg" alt="ClipForge Commerce MCP for Orca" width="800"></p>

## English

An Orca plugin that adds the **ClipForge** MCP server to the agents Orca launches. ClipForge is a local, open-source pipeline for e-commerce short-video ads: give it a product link or product photos, and it produces a vertical sales video — script, stock footage, voiceover, subtitles and composition — with quality gates before delivery.

This repository contains the Orca plugin manifest (declarative, no plugin code) and the `clipforge-mcp` server source under [`mcp/`](mcp/) so the plugin and its server are versioned and released together, independently of any other ClipForge integration. When enabled, Orca offers the `clipforge` MCP server to its agents; the server itself is launched with `npx` from this repository's versioned release package.

### Requirements

- **Orca** `>= 1.4.276` (supports `contributes.mcpServers`)
- **Node.js** `>= 18` (for `npx` and the MCP server)
- **A running ClipForge instance**, by default at `http://localhost:3000`

Start ClipForge with Docker:

```bash
docker run -d -p 3000:3000 -v clipforge-data:/data ghcr.io/xixihhhh/clipforge
```

Or run it from the [ClipForge](https://github.com/xixihhhh/clipforge) source (`pnpm dev` / `pnpm start`).

### Install

**From the Orca plugin directory** — search for **ClipForge Commerce MCP** in **Settings → Plugins** once the community listing is generated, or install directly from Git:

1. Open **Settings → Plugins → Add plugin → From a Git URL…**
2. Paste `https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.1`
3. Review the resolved version and commit, then choose **Install**

Or with the Orca CLI:

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

On Linux the CLI is `orca-ide`.

### Use

1. Make sure ClipForge is running at `http://localhost:3000` (or set `CLIPFORGE_BASE_URL`).
2. Enable the plugin and approve the `clipforge` MCP server under **Settings → MCP servers → From plugins**.
3. Ask an Orca agent to use ClipForge, for example:

> Use clipforge to ingest this product link and create a 20-second vertical ad: `https://example.com/product`

The agent gets these tools (MCP server `clipforge`, package `clipforge-mcp@0.1.6`):

| Area | Tools |
| --- | --- |
| Create | `clipforge_create_video`, `clipforge_ingest_product`, `clipforge_generate_script`, `clipforge_product_script`, `clipforge_search_stock`, `clipforge_compose`, `clipforge_get_video`, `clipforge_list_projects`, `clipforge_list_voices` |
| Review & QC | `clipforge_qc`, `clipforge_gate`, `clipforge_native_feel`, `clipforge_master`, `clipforge_contact_sheet`, `clipforge_preview_gif`, `clipforge_credits` |
| Footage editing | `clipforge_transcript_inspect`, `clipforge_find_clips`, `clipforge_transcript_edit`, `clipforge_timeline_export`, `clipforge_import_script`, `clipforge_update_shots` |
| Delivery | `clipforge_cover`, `clipforge_carousel`, `clipforge_shop_qr`, `clipforge_end_card`, `clipforge_dub`, `clipforge_export_subtitle`, `clipforge_export_platform`, `clipforge_trends` |

Every paid generation is meant to be confirmed with you by the agent before submission; stock footage (Openverse / Wikimedia Commons) and Edge TTS voiceover need no API key.

### Configuration

The plugin declares no secrets. The MCP server reads these environment variables from the environment Orca inherits (export them before launching Orca):

| Variable | Required | Purpose |
| --- | --- | --- |
| `CLIPFORGE_BASE_URL` | No | ClipForge instance URL, default `http://localhost:3000` |
| `CLIPFORGE_LLM_BASE_URL` | For script generation | OpenAI-compatible LLM endpoint |
| `CLIPFORGE_LLM_API_KEY` | For script generation | LLM API key |
| `CLIPFORGE_LLM_MODEL` | For script generation | LLM model name |
| `CLIPFORGE_PEXELS_KEY` | No | Extra Pexels video B-roll |
| `CLIPFORGE_PIXABAY_KEY` | No | Extra Pixabay video B-roll |

If ClipForge runs on another host or port, export `CLIPFORGE_BASE_URL` before starting Orca.

### Privacy and network

- The plugin is **declarative**: Orca downloads and reads only this repository's `orca-plugin.json`, images and `mcp/` files; no plugin code runs in Orca.
- On first use, `npx` downloads the pinned `clipforge-mcp` package from this repository's GitHub release (built from [`mcp/`](mcp/)) and its dependency (`@modelcontextprotocol/sdk`) from npm.
- The MCP server talks to your ClipForge instance (default localhost) and to the LLM endpoint / stock sources you configure. Nothing is sent to the publisher of this plugin.

### MCP server source and local run

The server source lives in [`mcp/`](mcp/):

```bash
cd mcp
npm install
node clipforge-mcp.mjs          # stdio MCP server, talks to CLIPFORGE_BASE_URL

# build a release tarball after changing the server
npm pack --pack-destination ../dist
```

### Licensing

- The Orca plugin manifest, images and docs in this repository are released under the [MIT License](LICENSE).
- The `mcp/` directory is a vendored copy of `clipforge-mcp` from [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge), licensed under **AGPL-3.0** (see [`mcp/LICENSE`](mcp/LICENSE)), and is packaged as this repository's release asset.
- The ClipForge application itself is a separate work by [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) and is not included in this repository.

---

## 中文

本仓库是 **ClipForge** 的 Orca 插件：启用后，Orca 会把 `clipforge` MCP 服务提供给其启动的 agent，让 agent 能调用本地 ClipForge 流水线——给一个商品链接或商品图，生成带货短视频（脚本、免费素材、配音、字幕、合成、质检与平台导出）。

本仓库包含 Orca 插件清单（`declarative` 声明式，不含插件代码）以及 [`mcp/`](mcp/) 下的 `clipforge-mcp` 服务源码，插件与 MCP 服务在同一仓库独立版本化、独立发布，不依赖也不影响其他 ClipForge 集成。启用后，Orca 会把 `clipforge` MCP 服务提供给其启动的 agent；MCP 服务首次使用时通过 `npx` 从本仓库的版本化发布包下载并启动。

### 前置条件

- **Orca** `>= 1.4.276`（支持 `contributes.mcpServers`）
- **Node.js** `>= 18`
- **运行中的 ClipForge 实例**，默认地址 `http://localhost:3000`

最省事的启动方式（Docker）：

```bash
docker run -d -p 3000:3000 -v clipforge-data:/data ghcr.io/xixihhhh/clipforge
```

也可以从 [ClipForge](https://github.com/xixihhhh/clipforge) 源码运行（`pnpm dev` / `pnpm start`）。

### 安装

在 **Settings → Plugins → Add plugin → From a Git URL…** 粘贴：

```text
https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.1
```

确认版本与提交后点 **Install**。或使用 Orca CLI（Linux 下命令为 `orca-ide`）：

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

### 使用

1. 先启动 ClipForge（默认 `http://localhost:3000`，可用 `CLIPFORGE_BASE_URL` 改地址）。
2. 启用插件，并在 **Settings → MCP servers → From plugins** 批准 `clipforge` 服务。
3. 在 Orca 里让 agent 使用 ClipForge，例如：

> 用 clipforge 导入这个商品链接，生成一条 20 秒的竖屏带货视频：`https://example.com/product`

可用工具覆盖：创建（`clipforge_create_video`、`clipforge_ingest_product`、`clipforge_compose` 等）、质检与门禁（`clipforge_qc`、`clipforge_gate`、`clipforge_contact_sheet` 等）、原片文字剪辑（`clipforge_transcript_*`、`clipforge_timeline_export` 等）与交付导出（`clipforge_cover`、`clipforge_shop_qr`、`clipforge_export_platform` 等），完整列表见上方英文表格。

### 配置

插件清单不保存任何密钥。MCP 服务从 Orca 继承的环境变量读取配置（在启动 Orca 前 `export`）：

| 变量 | 必需 | 用途 |
| --- | --- | --- |
| `CLIPFORGE_BASE_URL` | 否 | ClipForge 地址，默认 `http://localhost:3000` |
| `CLIPFORGE_LLM_BASE_URL` | 生成脚本时 | OpenAI 兼容 LLM 接口地址 |
| `CLIPFORGE_LLM_API_KEY` | 生成脚本时 | LLM Key |
| `CLIPFORGE_LLM_MODEL` | 生成脚本时 | 模型名 |
| `CLIPFORGE_PEXELS_KEY` | 否 | 额外 Pexels 视频素材 |
| `CLIPFORGE_PIXABAY_KEY` | 否 | 额外 Pixabay 视频素材 |

素材（Openverse / Wikimedia Commons）与配音（Edge TTS）免 Key；仅脚本生成需要 LLM Key。每笔付费生成 agent 都会先说明模型、用途与费用，确认后再提交。

### MCP 服务源码与本地运行

MCP 服务源码在 [`mcp/`](mcp/)：

```bash
cd mcp
npm install
node clipforge-mcp.mjs          # stdio MCP 服务，连接 CLIPFORGE_BASE_URL

# 修改服务后重新打发布包
npm pack --pack-destination ../dist
```

### 隐私与许可

- 插件为声明式：Orca 只读取本仓库的 `orca-plugin.json`、图片与 `mcp/` 文件，不在 Orca 内运行插件代码。
- 首次使用时 `npx` 会从本仓库的 GitHub Release 下载固定版本的 `clipforge-mcp` 包（由 [`mcp/`](mcp/) 构建），并从 npm 安装 `@modelcontextprotocol/sdk`。
- MCP 服务只访问你配置的 ClipForge 实例、LLM 接口与素材源，不向本插件发布者发送数据。
- 本仓库的 Orca 插件清单、图片与文档采用 [MIT License](LICENSE)；`mcp/` 目录是来自 [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) 的 `clipforge-mcp` 拷贝，采用 **AGPL-3.0**（见 [`mcp/LICENSE`](mcp/LICENSE)），并作为本仓库的 Release 附件发布。ClipForge 主程序是独立作品，不包含在本仓库中。
