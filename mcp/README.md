# xdesign-mcp

Xdesign MCP server (`v0.4.0`, 41 tools) — the local standard-io wrapper used by the Xdesign Orca plugin.

Give it a product link or product photos and drive the complete e-commerce short-video pipeline: script, stock footage, voiceover, subtitles, composition, quality checks, A/B variants, Jianying/CapCut drafts and platform exports.

Stock footage (Openverse / Wikimedia Commons) and Edge TTS voiceover are keyless; only script generation needs an OpenAI-compatible LLM key. Every paid generation is confirmed before submission.

## Requirements

- Node.js `>= 18`
- A running local Xdesign service, by default at `http://localhost:3000` (override with `XDESIGN_BASE_URL`)

## Run directly

```bash
npx -y --package https://github.com/GZ-AI-Native-Dev/orca-commerce-mcp/releases/download/v0.1.8/xdesign-mcp-0.4.0.tgz xdesign-mcp
```

Or from this repository:

```bash
npm install
node xdesign-mcp.mjs
```

## Tools (`v0.4.0` — 41 MCP tools)

| Area | Tools |
| --- | --- |
| Create | `xdesign_create_video`, `xdesign_ingest_product`, `xdesign_generate_script`, `xdesign_product_script`, `xdesign_search_stock`, `xdesign_compose`, `xdesign_get_video`, `xdesign_list_projects`, `xdesign_list_voices` |
| Review & QC | `xdesign_qc`, `xdesign_gate`, `xdesign_native_feel`, `xdesign_master`, `xdesign_contact_sheet`, `xdesign_preview_gif`, `xdesign_credits` |
| Footage editing | `xdesign_transcript_inspect`, `xdesign_find_clips`, `xdesign_transcript_edit`, `xdesign_timeline_export`, `xdesign_import_script`, `xdesign_update_shots` |
| Caption revision | `xdesign_revise_subtitles` |
| Overlays & variants | `xdesign_list_ecommerce_overlay_presets`, `xdesign_compile_variant_matrix`, `xdesign_render_viral_dna`, `xdesign_beat_sync_plan`, `xdesign_visual_critic_prompt` |
| Exports & delivery | `xdesign_cover`, `xdesign_carousel`, `xdesign_shop_qr`, `xdesign_end_card`, `xdesign_dub`, `xdesign_export_subtitle`, `xdesign_export_platform`, `xdesign_trends`, `xdesign_export_jianying_draft`, `xdesign_export_review_page`, `xdesign_export_shot_manifest`, `xdesign_import_shot_manifest`, `xdesign_probe_video_relay` |

All 41 tools are included — the full 30-tool `dsh-commerce-plugin` MCP set (same or expanded parameters) plus 11 newer tools. Unprefixed aliases (for example `revise_subtitles`, `export_jianying_draft`) are also accepted at call time.

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `XDESIGN_BASE_URL` | No | Local Xdesign service URL, default `http://localhost:3000` |
| `XDESIGN_LLM_BASE_URL` | For script generation | OpenAI-compatible LLM endpoint |
| `XDESIGN_LLM_API_KEY` | For script generation | LLM API key |
| `XDESIGN_LLM_MODEL` | For script generation | LLM model name |
| `XDESIGN_PEXELS_KEY` | No | Extra Pexels video B-roll |
| `XDESIGN_PIXABAY_KEY` | No | Extra Pixabay video B-roll |

## License

[AGPL-3.0-only](LICENSE)
