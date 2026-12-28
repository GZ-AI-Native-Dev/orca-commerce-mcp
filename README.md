# orca-commerce-mcp

[English](#english) | [中文](#中文)

<p align="center"><img src="assets/cover.jpg" alt="Commerce MCP for Orca (orca-commerce-mcp)" width="800"></p>

## English

An Orca plugin that adds the **Xdesign** MCP server (the ClipForge MCP server) to the agents Orca launches. ClipForge is a local, open-source pipeline for e-commerce short-video ads: give it a product link or product photos, and it produces a vertical sales video — script, stock footage, voiceover, subtitles and composition — with quality gates before delivery.

This repository contains the Orca plugin manifest (declarative, no plugin code) and the full upstream `clipforge-mcp` server (v0.3.5, 41 tools — no reduced subset) under [`mcp/`](mcp/) so the plugin and its server are versioned and released together, independently of any other ClipForge integration. When enabled, Orca offers the `Xdesign` MCP server to its agents; the server itself is launched with `npx` from this repository's versioned release package.

### Showcase

Example outputs produced through the Xdesign MCP (`clipforge_*` tools). Click a clip name to play the finished video.

**Talking-head sales video** — product link or product photos in, a 15–30s vertical ad with native lip sync and subtitles out.

![Talking-head showcase](assets/scenarios/01-talking-head.webp)

[Espresso machine](assets/showcase/talking-espresso.mp4) · [No-rinse towel](assets/showcase/talking-towel.mp4) · [Clear drink tote](assets/showcase/talking-tote.mp4)

**Fashion ad** — street-style framing and material close-ups, no narration.

![Fashion showcase](assets/scenarios/02-fashion.webp)

[Cream halter dress](assets/showcase/fashion-halter.mp4) · [Rose-gold watch](assets/showcase/fashion-watch.mp4)

**Remake** — retake a reference video's scene, lighting and camera work with a new product and presenter.

![Remake showcase](assets/scenarios/03-remake.webp)

[LV OnTheGo tote](assets/showcase/lv-remake.mp4) · [Fish-snack pack](assets/showcase/fish-remake.mp4)

**Platform-ready exports** — one video laid out automatically for Douyin, Kuaishou, Xiaohongshu and TikTok Shop.

![Platform exports showcase](assets/scenarios/04-platforms.webp)

**Agent workflow** — the MCP tools cover creation, transcript-based footage editing, QC and delivery, and each area can be run on its own.

![MCP workflow overview](assets/scenarios/05-mcp-workflow.webp)

![ClipForge workspace](assets/clipforge-workspace.webp)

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

**From the Orca plugin directory** — search for **Commerce MCP for Orca** (or `orca-commerce-mcp`) in **Settings → Plugins** once the community listing is generated, or install directly from Git:

1. Open **Settings → Plugins → Add plugin → From a Git URL…**
2. Paste `https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.6`
3. Review the resolved version and commit, then choose **Install**

Or with the Orca CLI:

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

Orca reserves names starting with `orca-` (and `Orca`) for its official catalog, so the listed display name is **Commerce MCP for Orca** while the repository stays `orca-commerce-mcp`. The install identity is `gz-ai-native-dev.commerce-mcp`.

On Linux the CLI is `orca-ide`.

### Use

1. Make sure ClipForge is running at `http://localhost:3000` (or set `CLIPFORGE_BASE_URL`).
2. Enable the plugin and approve the `Xdesign` MCP server under **Settings → MCP servers → From plugins**.
3. Ask an Orca agent to use ClipForge, for example:

> Use clipforge to ingest this product link and create a 20-second vertical ad: `https://example.com/product`

The agent gets these tools (MCP server `Xdesign`, package `clipforge-mcp@0.3.5`, full upstream 41-tool set):

| Area | Tools |
| --- | --- |
| Create | `clipforge_create_video`, `clipforge_ingest_product`, `clipforge_generate_script`, `clipforge_product_script`, `clipforge_search_stock`, `clipforge_compose`, `clipforge_get_video`, `clipforge_list_projects`, `clipforge_list_voices` |
| Review & QC | `clipforge_qc`, `clipforge_gate`, `clipforge_native_feel`, `clipforge_master`, `clipforge_contact_sheet`, `clipforge_preview_gif`, `clipforge_credits` |
| Footage editing | `clipforge_transcript_inspect`, `clipforge_find_clips`, `clipforge_transcript_edit`, `clipforge_timeline_export`, `clipforge_import_script`, `clipforge_update_shots` |
| Caption revision | `clipforge_revise_subtitles` |
| Overlays & variants | `clipforge_list_ecommerce_overlay_presets`, `clipforge_compile_variant_matrix`, `clipforge_render_viral_dna`, `clipforge_beat_sync_plan`, `clipforge_visual_critic_prompt` |
| Exports & delivery | `clipforge_cover`, `clipforge_carousel`, `clipforge_shop_qr`, `clipforge_end_card`, `clipforge_dub`, `clipforge_export_subtitle`, `clipforge_export_platform`, `clipforge_trends`, `clipforge_export_jianying_draft`, `clipforge_export_review_page`, `clipforge_export_shot_manifest`, `clipforge_import_shot_manifest`, `clipforge_probe_video_relay` |

The full upstream 41-tool set is included: every one of the 30 tools from the dsh-commerce-plugin MCP copy (`clipforge-mcp@0.1.6`) is still present with the same or expanded parameters, plus 11 newer tools. Unprefixed aliases (for example `revise_subtitles`, `export_jianying_draft`) are also accepted at call time.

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

- The plugin is **declarative**: Orca downloads and reads only this repository's `orca-plugin.json`, assets and `mcp/` files; no plugin code runs in Orca.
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

本仓库是 **ClipForge** 的 Orca 插件：启用后，Orca 会把 **Xdesign** MCP 服务提供给其启动的 agent，让 agent 能调用本地 ClipForge 流水线——给一个商品链接或商品图，生成带货短视频（脚本、免费素材、配音、字幕、合成、质检与平台导出）。

本仓库包含 Orca 插件清单（`declarative` 声明式，不含插件代码）以及 [`mcp/`](mcp/) 下完整的上游 `clipforge-mcp` 服务源码（v0.3.5，41 个工具，无功能裁减），插件与 MCP 服务在同一仓库独立版本化、独立发布，不依赖也不影响其他 ClipForge 集成。启用后，Orca 会把 `Xdesign` MCP 服务提供给其启动的 agent；MCP 服务首次使用时通过 `npx` 从本仓库的版本化发布包下载并启动。

### 效果展示

以下成片均由 Xdesign MCP（`clipforge_*` 工具）生成，点成片名可播放。

**电商口播** — 给商品链接或商品图，产出 15–30 秒竖屏口播，原生口型，支持字幕。

![电商口播效果展示](assets/scenarios/01-talking-head.webp)

[咖啡机](assets/showcase/talking-espresso.mp4) · [免洗洗发巾](assets/showcase/talking-towel.mp4) · [透明饮料手提袋](assets/showcase/talking-tote.mp4)

**时尚广告** — 街头时装构图与材质特写，无口播。

![时尚广告效果展示](assets/scenarios/02-fashion.webp)

[奶油色挂脖长裙](assets/showcase/fashion-halter.mp4) · [玫瑰金腕表](assets/showcase/fashion-watch.mp4)

**复刻爆款** — 按参考视频的场景、光线与机位，换成新商品与新人物重拍。

![复刻爆款效果展示](assets/scenarios/03-remake.webp)

[LV OnTheGo 托特包](assets/showcase/lv-remake.mp4) · [馋典贝 黄鱼酥](assets/showcase/fish-remake.mp4)

**多平台导出** — 同一条带货视频自动适配抖音、快手、小红书与 TikTok Shop 尺寸。

![多平台导出效果展示](assets/scenarios/04-platforms.webp)

**MCP 工作流** — 创建、原片文字剪辑、质检与交付工具可按场景单独调用。

![MCP 工作流总览](assets/scenarios/05-mcp-workflow.webp)

![ClipForge 实例界面](assets/clipforge-workspace.webp)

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

在 **Settings → Plugins** 搜索 **Commerce MCP for Orca**（或 `orca-commerce-mcp`），或使用 **Add plugin → From a Git URL…** 粘贴：

```text
https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.6
```

确认版本与提交后点 **Install**。或使用 Orca CLI（Linux 下命令为 `orca-ide`）：

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

Orca 将 `orca-` 前缀和以 `Orca` 开头的名称保留给官方目录，所以社区目录展示名为 **Commerce MCP for Orca**（仓库仍为 `orca-commerce-mcp`），安装标识为 `gz-ai-native-dev.commerce-mcp`。

### 使用

1. 先启动 ClipForge（默认 `http://localhost:3000`，可用 `CLIPFORGE_BASE_URL` 改地址）。
2. 启用插件，并在 **Settings → MCP servers → From plugins** 批准 `Xdesign` 服务。
3. 在 Orca 里让 agent 使用 ClipForge，例如：

> 用 clipforge 导入这个商品链接，生成一条 20 秒的竖屏带货视频：`https://example.com/product`

可用工具覆盖：创建（`clipforge_create_video`、`clipforge_ingest_product`、`clipforge_compose` 等）、质检与门禁（`clipforge_qc`、`clipforge_gate`、`clipforge_contact_sheet` 等）、原片文字剪辑（`clipforge_transcript_*`、`clipforge_timeline_export` 等）、字幕/价格修订（`clipforge_revise_subtitles`）、贴片与变体（`clipforge_list_ecommerce_overlay_presets`、`clipforge_compile_variant_matrix` 等）与交付导出（`clipforge_cover`、`clipforge_shop_qr`、`clipforge_export_platform`、`clipforge_export_jianying_draft`、`clipforge_export_review_page` 等），完整 41 个工具列表见上方英文表格。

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

- 插件为声明式：Orca 只读取本仓库的 `orca-plugin.json`、资源文件与 `mcp/` 文件，不在 Orca 内运行插件代码。
- 首次使用时 `npx` 会从本仓库的 GitHub Release 下载固定版本的 `clipforge-mcp` 包（由 [`mcp/`](mcp/) 构建），并从 npm 安装 `@modelcontextprotocol/sdk`。
- MCP 服务只访问你配置的 ClipForge 实例、LLM 接口与素材源，不向本插件发布者发送数据。
- 本仓库的 Orca 插件清单、图片与文档采用 [MIT License](LICENSE)；`mcp/` 目录是来自 [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) 的 `clipforge-mcp` 拷贝，采用 **AGPL-3.0**（见 [`mcp/LICENSE`](mcp/LICENSE)），并作为本仓库的 Release 附件发布。ClipForge 主程序是独立作品，不包含在本仓库中。
