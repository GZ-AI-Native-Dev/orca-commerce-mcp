# ClipForge MCP Server

MCP stdio server for [ClipForge](https://github.com/xixihhhh/clipforge), kept in this repository so the Orca plugin and its server code ship and version together, independent of any other ClipForge integration.

This server is a thin wrapper over ClipForge's HTTP API: start a ClipForge instance first (`http://localhost:3000` by default), then let an Orca agent drive it through the tools below.

## Tools

| Tool | Purpose | LLM key |
| --- | --- | --- |
| `clipforge_create_video` | One sentence → script → free stock footage → free voiceover + subtitles → vertical video, returns a downloadable mp4 | yes |
| `clipforge_ingest_product` | Product link → title / price / images → project with the product attached | no |
| `clipforge_generate_script` | Generate a product-neutral narration shot script (with English stock search terms) | yes |
| `clipforge_product_script` | Generate a product-selling script for a project | yes |
| `clipforge_search_stock` | Search free commercial-use footage (Openverse / Wikimedia Commons first) | no |
| `clipforge_list_projects` | List ClipForge projects | no |
| `clipforge_compose` | Compose a project from an existing script + footage (free Edge TTS); optional karaoke subtitles, product card, AI label, CTA, BGM mood, ducking | no |
| `clipforge_list_voices` | List available free Edge TTS voices (zh / en / ja / ko / es) | no |
| `clipforge_get_video` | Read a project's latest compose result (status / download URL) without re-composing | no |
| `clipforge_master` | Read-only cut continuity and EBU R128 loudness analysis; explicit `apply` writes a new mastering file | no |
| `clipforge_transcript_inspect` | Paginated word transcript, stable word IDs, current revision and render state | no |
| `clipforge_find_clips` | Find clips by spoken phrase and target duration; local read-only preview plan | no |
| `clipforge_transcript_edit` | Dry-run or apply a text-based edit plan; default returns a diff, confirmed `apply` renders a new revision | no |
| `clipforge_timeline_export` | Export a text edit plan to OTIO / EDL / CSV; no database writes, no local absolute paths | no |
| `clipforge_qc` | Final video quality check | no |
| `clipforge_gate` | Release gate: script readiness + QC + licensing in one verdict | no |
| `clipforge_native_feel` | Native-feel check / enhancement | no |
| `clipforge_contact_sheet`, `clipforge_preview_gif` | Visual contact sheet / preview GIF for self-check | no |
| `clipforge_credits` | Asset licensing and credits | no |
| `clipforge_import_script`, `clipforge_update_shots` | Import a script or update shots in a project | no |
| `clipforge_cover`, `clipforge_carousel`, `clipforge_shop_qr`, `clipforge_end_card`, `clipforge_dub`, `clipforge_export_subtitle`, `clipforge_export_platform`, `clipforge_trends` | Cover, carousel, QR, end card, dubbing, subtitle export, platform export and trend helpers | varies |

Stock footage (Openverse / Wikimedia Commons) and voiceover (Microsoft Edge TTS) need **no API key**; only script generation needs an OpenAI-compatible LLM key.

> Safe footage-edit flow: inspect `latestRevision` and stable word IDs with `clipforge_transcript_inspect`, dry-run with `clipforge_transcript_edit` (`apply:false`) and show the diff, then reuse the same `operationId` with `apply:true` only after explicit confirmation. Stale revisions are rejected and retries are idempotent.

## Environment

| Variable | Required | Description |
| --- | --- | --- |
| `CLIPFORGE_BASE_URL` | no | ClipForge instance URL, default `http://localhost:3000` |
| `CLIPFORGE_LLM_BASE_URL` | for script generation | OpenAI-compatible endpoint |
| `CLIPFORGE_LLM_API_KEY` | for script generation | LLM API key |
| `CLIPFORGE_LLM_MODEL` | for script generation | Model name |
| `CLIPFORGE_PEXELS_KEY` | no | Extra Pexels video B-roll |
| `CLIPFORGE_PIXABAY_KEY` | no | Extra Pixabay video B-roll |

## Run locally

```bash
# Start a ClipForge instance first, e.g.:
docker run -d -p 3000:3000 -v clipforge-data:/data ghcr.io/xixihhhh/clipforge

# Then run this server (stdio):
node mcp/clipforge-mcp.mjs
```

Requires Node.js 18 or later and `npm install` in `mcp/` for `@modelcontextprotocol/sdk`.

## Orca

The Orca plugin manifest at the repository root launches this package through `npx` from this repository's GitHub release tarball. See the [repository README](../README.md).

## License

AGPL-3.0. See [LICENSE](LICENSE). Originally from [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge).
