# orca-commerce-mcp

[English](#english) | [中文](#中文)

<p align="center"><img src="assets/cover.jpg" alt="Xdesign — 电商广告，一键出片" width="800"></p>

## English

An Orca plugin that adds the **Xdesign** MCP server (41 tools) to the agents Orca launches. Xdesign is an e-commerce short-video ad pipeline: give it a product link or product photos, and it produces a vertical sales video — script, stock footage, voiceover, subtitles and composition — with quality gates, platform exports and editable drafts before delivery.

This repository contains the Orca plugin manifest (declarative, no plugin code) and the full `xdesign-mcp` server (`v0.4.0`, 41 tools — no reduced subset) under [`mcp/`](mcp/), versioned and released together. When enabled, Orca offers the `Xdesign` MCP server to its agents; the server is launched with `npx` from this repository's versioned release package.

### Showcase

**Hover-to-play gallery:** [Open the interactive showcase](https://gz-ai-native-dev.github.io/orca-commerce-mcp/showcase.html). Hover any card to play its video, move away to pause, with sound toggle — 电商口播, 复刻爆款 and 时尚广告 are all covered. The showcase assets and hover design come from the original [`dsh-commerce-plugin`](https://github.com/GZ-AI-Native-Dev/dsh-commerce-plugin) presentation.

<p align="center"><a href="https://gz-ai-native-dev.github.io/orca-commerce-mcp/showcase.html"><img src="assets/scenarios/01-talking-head.webp" alt="Xdesign 电商口播效果展示" width="760"></a></p>

**Talking-head sales video** — product link or product photos in, a 15–30s vertical ad with native lip sync and subtitles out.

`咖啡机` · `免洗洗发巾` · `透明饮料手提袋`

<p align="center"><img src="assets/scenarios/03-remake.webp" alt="Xdesign 复刻爆款效果展示" width="760"></p>

**Remake** — retake a reference video's scene, lighting and camera work with a new product and presenter.

`LV OnTheGo 托特包` · `馋典贝 黄鱼酥`

<p align="center"><img src="assets/scenarios/02-fashion.webp" alt="Xdesign 时尚广告效果展示" width="760"></p>

**Fashion ad** — street-style framing and material close-ups, no narration.

`奶油色挂脖长裙` · `玫瑰金腕表`

**Xdesign workspace** — creation config, task timing, recent jobs and output preset.

![Xdesign workspace](assets/scenarios/04-workspace.webp)

**Production architecture** — four modes across a nine-stage pipeline with project memory and hard gates.

![Xdesign architecture](assets/scenarios/05-architecture.webp)

**One-click commerce ads** — a product link in, a short sales video out.

![Xdesign banner](assets/scenarios/06-banner.webp)

The live hover gallery plays all 9 clips in the original showcase (3 talking-head, 2 remake pairs with original/remake clips, 2 fashion ads): the [showcase page](https://gz-ai-native-dev.github.io/orca-commerce-mcp/showcase.html) loads each video only while the pointer rests on its card.

### Requirements

- **Orca** `>= 1.4.276` (supports `contributes.mcpServers`)
- **Node.js** `>= 18` (for `npx` and the MCP server)
- **A local Xdesign service**, by default at `http://localhost:3000` (override with `XDESIGN_BASE_URL`); if you already run the local service from `dsh-commerce-plugin`, Xdesign connects to it directly.

### Install

**From the Orca plugin directory** — search for **Xdesign** (or `orca-commerce-mcp`) in **Settings → Plugins**, or install directly from Git:

1. Open **Settings → Plugins → Add plugin → From a Git URL…**
2. Paste `https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.8`
3. Review the resolved version and commit, then choose **Install**

Or with the Orca CLI:

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

The plugin is listed in Orca as **Xdesign** and its MCP server is also named **Xdesign**. The repository stays `orca-commerce-mcp` (Orca reserves `orca-` names for its official catalog), and the install identity is `gz-ai-native-dev.commerce-mcp`.

On Linux the CLI is `orca-ide`.

### Use

1. Make sure the local Xdesign service is running at `http://localhost:3000` (or set `XDESIGN_BASE_URL`).
2. Enable the plugin and approve the `Xdesign` MCP server under **Settings → MCP servers → From plugins**.
3. Ask an Orca agent to use Xdesign, for example:

> Use xdesign to ingest this product link and create a 20-second vertical ad: `https://example.com/product`

The agent gets these tools (MCP server `Xdesign`, package `xdesign-mcp@0.4.0`, full 41-tool set):

| Area | Tools |
| --- | --- |
| Create | `xdesign_create_video`, `xdesign_ingest_product`, `xdesign_generate_script`, `xdesign_product_script`, `xdesign_search_stock`, `xdesign_compose`, `xdesign_get_video`, `xdesign_list_projects`, `xdesign_list_voices` |
| Review & QC | `xdesign_qc`, `xdesign_gate`, `xdesign_native_feel`, `xdesign_master`, `xdesign_contact_sheet`, `xdesign_preview_gif`, `xdesign_credits` |
| Footage editing | `xdesign_transcript_inspect`, `xdesign_find_clips`, `xdesign_transcript_edit`, `xdesign_timeline_export`, `xdesign_import_script`, `xdesign_update_shots` |
| Caption revision | `xdesign_revise_subtitles` |
| Overlays & variants | `xdesign_list_ecommerce_overlay_presets`, `xdesign_compile_variant_matrix`, `xdesign_render_viral_dna`, `xdesign_beat_sync_plan`, `xdesign_visual_critic_prompt` |
| Exports & delivery | `xdesign_cover`, `xdesign_carousel`, `xdesign_shop_qr`, `xdesign_end_card`, `xdesign_dub`, `xdesign_export_subtitle`, `xdesign_export_platform`, `xdesign_trends`, `xdesign_export_jianying_draft`, `xdesign_export_review_page`, `xdesign_export_shot_manifest`, `xdesign_import_shot_manifest`, `xdesign_probe_video_relay` |

The full 41-tool set is included: every one of the 30 tools from the `dsh-commerce-plugin` MCP set is still present with the same or expanded parameters, plus 11 newer tools. Unprefixed aliases (for example `revise_subtitles`, `export_jianying_draft`) are also accepted at call time.

Every paid generation is meant to be confirmed with you by the agent before submission; stock footage (Openverse / Wikimedia Commons) and Edge TTS voiceover need no API key.

### Configuration

The plugin declares no secrets. The MCP server reads these environment variables from the environment Orca inherits (export them before launching Orca):

| Variable | Required | Purpose |
| --- | --- | --- |
| `XDESIGN_BASE_URL` | No | Local Xdesign service URL, default `http://localhost:3000` |
| `XDESIGN_LLM_BASE_URL` | For script generation | OpenAI-compatible LLM endpoint |
| `XDESIGN_LLM_API_KEY` | For script generation | LLM API key |
| `XDESIGN_LLM_MODEL` | For script generation | LLM model name |
| `XDESIGN_PEXELS_KEY` | No | Extra Pexels video B-roll |
| `XDESIGN_PIXABAY_KEY` | No | Extra Pixabay video B-roll |

If the local service runs on another host or port, export `XDESIGN_BASE_URL` before starting Orca.

### Privacy and network

- The plugin is **declarative**: Orca downloads and reads only this repository's `orca-plugin.json`, assets and `mcp/` files; no plugin code runs in Orca.
- On first use, `npx` downloads the pinned `xdesign-mcp` package from this repository's GitHub release (built from [`mcp/`](mcp/)) and its dependency (`@modelcontextprotocol/sdk`) from npm.
- The MCP server talks to your local Xdesign service (default localhost) and to the LLM endpoint / stock sources you configure. Nothing is sent to the publisher of this plugin.

### MCP server source and local run

The server source lives in [`mcp/`](mcp/):

```bash
cd mcp
npm install
node xdesign-mcp.mjs          # stdio MCP server, talks to XDESIGN_BASE_URL

# build a release tarball after changing the server
npm pack --pack-destination ../dist
```

### Licensing

- The Orca plugin manifest, images, showcase page and docs in this repository are released under the [MIT License](LICENSE).
- The `mcp/` directory is licensed under **AGPL-3.0** (see [`mcp/LICENSE`](mcp/LICENSE)) and is packaged as this repository's release asset.
- The local video pipeline service is a separate work and is not included in this repository.

---

## 中文

本仓库是 **Xdesign** 的 Orca 插件：启用后，Orca 会把 **Xdesign** MCP 服务提供给其启动的 agent，让 agent 调用本地 Xdesign 流水线——给一个商品链接或商品图，生成带货短视频（脚本、免费素材、配音、字幕、合成、质检、平台导出与可编辑草稿）。

本仓库包含 Orca 插件清单（`declarative` 声明式，不含插件代码）以及 [`mcp/`](mcp/) 下完整的 `xdesign-mcp` 服务源码（v0.4.0，41 个工具，无功能裁减），插件与 MCP 服务在同一仓库独立版本化、独立发布。启用后，Orca 会把 `Xdesign` MCP 服务提供给其启动的 agent；MCP 服务首次使用时通过 `npx` 从本仓库的版本化发布包下载并启动。

### 效果展示

**鼠标悬停播放：** [打开交互式效果展示页](https://gz-ai-native-dev.github.io/orca-commerce-mcp/showcase.html)，鼠标停在卡片上即播放、移开即暂停，可开关声音；电商口播、复刻爆款、时尚广告全部收录。展示素材与悬停交互沿用原插件 [`dsh-commerce-plugin`](https://github.com/GZ-AI-Native-Dev/dsh-commerce-plugin) 的效果展示设计。

<p align="center"><a href="https://gz-ai-native-dev.github.io/orca-commerce-mcp/showcase.html"><img src="assets/scenarios/01-talking-head.webp" alt="Xdesign 电商口播效果展示" width="760"></a></p>

**电商口播** — 给商品链接或商品图，产出 15–30 秒竖屏口播，原生口型，支持字幕。

`咖啡机` · `免洗洗发巾` · `透明饮料手提袋`

<p align="center"><img src="assets/scenarios/03-remake.webp" alt="Xdesign 复刻爆款效果展示" width="760"></p>

**复刻爆款** — 按参考视频的场景、光线与机位，换成新商品与新人物重拍。

`LV OnTheGo 托特包` · `馋典贝 黄鱼酥`

<p align="center"><img src="assets/scenarios/02-fashion.webp" alt="Xdesign 时尚广告效果展示" width="760"></p>

**时尚广告** — 街头时装构图与材质特写，无口播。

`奶油色挂脖长裙` · `玫瑰金腕表`

**Xdesign 工作台** — 创作配置、任务耗时、最近任务与成片预设。

![Xdesign 工作台](assets/scenarios/04-workspace.webp)

**生产架构** — 四种模式 × 九阶段流水线，项目记忆与硬闸门贯穿全链。

![Xdesign 生产架构](assets/scenarios/05-architecture.webp)

**电商广告一键出片** — 给一个商品链接，直接生成带货短视频。

![Xdesign 电商广告](assets/scenarios/06-banner.webp)

交互页包含原插件效果展示的全部 9 段视频（3 段电商口播、2 组复刻爆款的原片与复刻成片、2 段时尚广告）；只有鼠标悬停到某张卡片时才会加载并播放对应视频。

### 前置条件

- **Orca** `>= 1.4.276`（支持 `contributes.mcpServers`）
- **Node.js** `>= 18`
- **运行中的本地 Xdesign 服务**，默认地址 `http://localhost:3000`（可用 `XDESIGN_BASE_URL` 覆盖）；如果你已经在运行 `dsh-commerce-plugin` 自带的本地服务，Xdesign 可以直接连接。

### 安装

在 **Settings → Plugins** 搜索 **Xdesign**（或 `orca-commerce-mcp`），或使用 **Add plugin → From a Git URL…** 粘贴：

```text
https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp#v0.1.8
```

确认版本与提交后点 **Install**。或使用 Orca CLI（Linux 下命令为 `orca-ide`）：

```bash
orca plugin install gz-ai-native-dev.commerce-mcp
```

插件在 Orca 中的展示名与 MCP 服务名均为 **Xdesign**；仓库仍为 `orca-commerce-mcp`（Orca 将 `orca-` 名称保留给官方目录），安装标识为 `gz-ai-native-dev.commerce-mcp`。

### 使用

1. 先启动本地 Xdesign 服务（默认 `http://localhost:3000`，可用 `XDESIGN_BASE_URL` 改地址）。
2. 启用插件，并在 **Settings → MCP servers → From plugins** 批准 `Xdesign` 服务。
3. 在 Orca 里让 agent 使用 Xdesign，例如：

> 用 xdesign 导入这个商品链接，生成一条 20 秒的竖屏带货视频：`https://example.com/product`

可用工具覆盖：创建（`xdesign_create_video`、`xdesign_ingest_product`、`xdesign_compose` 等）、质检与门禁（`xdesign_qc`、`xdesign_gate`、`xdesign_contact_sheet` 等）、原片文字剪辑（`xdesign_transcript_*`、`xdesign_timeline_export` 等）、字幕/价格修订（`xdesign_revise_subtitles`）、贴片与变体（`xdesign_list_ecommerce_overlay_presets`、`xdesign_compile_variant_matrix` 等）与交付导出（`xdesign_cover`、`xdesign_shop_qr`、`xdesign_export_platform`、`xdesign_export_jianying_draft`、`xdesign_export_review_page` 等），完整 41 个工具列表见上方英文表格。

### 配置

插件清单不保存任何密钥。MCP 服务从 Orca 继承的环境变量读取配置（在启动 Orca 前 `export`）：

| 变量 | 必需 | 用途 |
| --- | --- | --- |
| `XDESIGN_BASE_URL` | 否 | 本地 Xdesign 服务地址，默认 `http://localhost:3000` |
| `XDESIGN_LLM_BASE_URL` | 生成脚本时 | OpenAI 兼容 LLM 接口地址 |
| `XDESIGN_LLM_API_KEY` | 生成脚本时 | LLM Key |
| `XDESIGN_LLM_MODEL` | 生成脚本时 | 模型名 |
| `XDESIGN_PEXELS_KEY` | 否 | 额外 Pexels 视频素材 |
| `XDESIGN_PIXABAY_KEY` | 否 | 额外 Pixabay 视频素材 |

素材（Openverse / Wikimedia Commons）与配音（Edge TTS）免 Key；仅脚本生成需要 LLM Key。每笔付费生成 agent 都会先说明模型、用途与费用，确认后再提交。

### MCP 服务源码与本地运行

MCP 服务源码在 [`mcp/`](mcp/)：

```bash
cd mcp
npm install
node xdesign-mcp.mjs          # stdio MCP 服务，连接 XDESIGN_BASE_URL

# 修改服务后重新打发布包
npm pack --pack-destination ../dist
```

### 隐私与许可

- 插件为声明式：Orca 只读取本仓库的 `orca-plugin.json`、资源文件与 `mcp/` 文件，不在 Orca 内运行插件代码。
- 首次使用时 `npx` 会从本仓库的 GitHub Release 下载固定版本的 `xdesign-mcp` 包（由 [`mcp/`](mcp/) 构建），并从 npm 安装 `@modelcontextprotocol/sdk`。
- MCP 服务只访问你配置的本地 Xdesign 服务、LLM 接口与素材源，不向本插件发布者发送数据。
- 本仓库的 Orca 插件清单、图片、效果展示页与文档采用 [MIT License](LICENSE)；`mcp/` 目录采用 **AGPL-3.0**（见 [`mcp/LICENSE`](mcp/LICENSE)），并作为本仓库的 Release 附件发布。本地视频流水线服务是独立作品，不包含在本仓库中。
