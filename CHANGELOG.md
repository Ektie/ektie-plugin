# Changelog

## Unreleased

- Ads: with no ad write tools (ChatGPT), read performance only. Otherwise raising a daily budget, or changing one Ektie does not know, and enabling anything need `confirm: true` after the human agrees. Asked which campaign is best, name it with its own figure, not a platform total.
- ChatGPT connects to `https://app.ektie.io/mcp`. The plugin can read ad performance. It does not create a campaign or change ad spend.
- Local images and PDFs use `prepare_media_upload`, a raw PUT, and `complete_media_upload`. `upload_media` is for a public URL, or an icon under 100 KB. Do not base64 a file into the tool call.
- An image already in the chat goes to `upload_media` as `file` or `files`. ChatGPT fills `download_url` and `file_id`. Do not pass a `/mnt/data` path.
- The brand logo is `get_brand_kit` → `logo_files[].url`. Download that image. Do not redraw the wordmark, and do not ask the human to upload a logo when `logo_files` is present.

## 2.0.0

- MCP server now exposes direct tools (CRM, research and fit, email, sequences, forms, social posts, Google / Meta / Reddit ads, Creative Studio) instead of worker tools; results come back in full, with no job polling except Creative Studio.
- New `ektie-operator` skill: tool routing, call order, checks and approvals (`denied`, `needs_approval`, `human_override`), and best practices per area. Replaces `ektie-orchestrator`.
- Tool visibility follows existing Ektie role permissions; the separate MCP access groups are gone.

## Unreleased (pre-2.0)

- Marketplace copy leads with the customer problem (distribution) and hired GTM team, not the operator/orchestrator hook.

## 1.0.0

- Initial multi-host Ektie MCP + skills plugin (Claude Code, Cursor, Codex, portable skills).
- Remote HTTP MCP at `https://app.ektie.io/mcp` (hub OAuth).
- Orchestrator skill for named GTM worker tools + `agent_tool_job_status` polling.
