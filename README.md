# Ektie MCP and Skills Plugin

Finding customers is the hard part. [Ektie](https://ektie.com) runs your go-to-market work in one place: CRM, email and sequences, forms and social posts, with an AI team you can hire to keep working after you close the tab.

With this plugin your assistant reads and changes your Ektie workspace: it creates, updates and deletes CRM records, notes, tasks and lists, records research and ICP fit, finds new prospects and their work emails, saves email drafts for you to send, builds sequences and enrolls contacts (which sends their emails), creates forms, and creates and schedules social posts. Anything that sends, publishes or deletes asks you first. Ads are read only: it reports how your campaigns perform, and cannot create a campaign or change ad spend. It does not generate images, video or audio.

This plugin lets you work in Ektie directly from [Claude Code](https://claude.com/claude-code), [Cursor](https://cursor.com), [Codex](https://developers.openai.com/codex/cli), ChatGPT, and other agents, with the same checks your team works under.

## Installation

### Claude Code

```text
/plugin install ektie@claude-plugins-official
```

Use once the plugin is on the Claude marketplace. The plugin connects to `https://app.ektie.io/mcp/plugin`; authenticate to your Ektie workspace via OAuth on first use.

Until then, load this repository as a local Claude plugin. A custom connector you add yourself at `https://app.ektie.io/mcp` gets every tool your Ektie role allows, including ones this plugin leaves out.

### Cursor

```text
/add-plugin ektie
```

Use once the plugin is on the [Cursor Marketplace](https://cursor.com/marketplace). This installs the skill and MCP server together; authenticate via OAuth on first use.

### Codex

```sh
codex plugin marketplace add <org>/ektie-plugin
codex plugin add ektie@ektie
```

Start a new Codex session after install. The plugin installs the `ektie-operator` skill and the Ektie MCP server (`https://app.ektie.io/mcp`); sign in to your workspace via OAuth on first use.

### ChatGPT

Upload this plugin. ChatGPT connects to the MCP server declared in `mcp.json`:

```text
https://app.ektie.io/mcp
```

Sign in on **app.ektie.io**, pick a workspace, Approve. ChatGPT can read campaign performance. It cannot create a campaign or change ad spend.

### Other agents (skills only)

```bash
npx skills add <org>/ektie-plugin -y -a <agent>
```

Examples: `gemini-cli`, `opencode`. Drop `-y` to pick skills interactively; add `-g` for a user-level install. See [supported agents](https://github.com/vercel-labs/skills#supported-agents).

This path installs skills only. Point the agent at `https://app.ektie.io/mcp` separately for tools.

## Requirements

- An Ektie workspace on a plan that includes MCP access
- OAuth sign-in on `https://app.ektie.io/mcp` (your client opens Ektie in the browser the first time it connects)
- The tools you see follow your Ektie role's permissions, the same ones the app uses

## Features

### MCP server

Remote server: `https://app.ektie.io/mcp`. Your assistant does the thinking and the writing; each tool does one job directly in Ektie and returns the full result.

| Area | Tools |
|---|---|
| Schema and lookup | `describe_workspace`, `search_records`, `get_record`, `run_report`, `describe_tables`, `query_database`, `list_team` |
| Records and hygiene | `create_records`, `update_records`, `delete_records`, `crm_hygiene_report`, `cleanup_low_fit_contacts` |
| Notes, tasks, lists | `add_note`, `update_note`, `create_task`, `update_task`, `list_lists`, `create_list`, `add_to_list`, `remove_from_list` |
| Signals and intelligence | `add_signal`, `add_intelligence`, `update_intelligence` |
| Prospecting, ICP fit, research, enrichment | `search_people`, `list_icps`, `set_fit`, `complete_research`, `enrich_records`, `complete_enrichment` |
| Email | `list_email_accounts`, `draft_email` (the human sends drafts from Ektie) |
| Sequences | `list_sequences`, `create_sequence`, `update_sequence_steps`, `set_sequence_status`, `enroll_in_sequence`, `exit_sequence`, `sequence_stats` |
| Forms | `list_forms`, `create_form`, `update_form`, `list_form_submissions` |
| Media and social posts | `upload_media`, `prepare_media_upload`, `complete_media_upload`, `list_content_channels`, `create_social_post`, `update_social_post`, `schedule_social_post` |
| Ad reporting (read only) | `list_campaigns`, `get_campaign`, `campaign_performance`, `list_ad_campaigns`, `ads_available_campaigns`, `ad_performance`, `sync_openai_ads_reporting`, `ads_gaql_query`, `keyword_ideas`, `ad_options`, `search_meta_targeting`, `search_google_targeting`, `search_reddit_targeting`, `list_ad_audiences`, `estimate_ad_reach` |
| Workspace | `get_ai_context`, `ai_context`, `get_brand_kit`, `brand_kit` |

### Skills

| Skill | Purpose |
|---|---|
| [`ektie-operator`](skills/ektie-operator/SKILL.md) | Which tool to use when, the order to call them in, how to handle checks and approvals, and best practices for records, research, email, sequences, forms, posts and reading ad results |

## How to work

1. Start with `describe_workspace` and the matching `list_*` tool so you use real field slugs, option values and ids.
2. Write the content yourself: emails, posts, notes, research, sequence steps, ad copy.
3. Before anything that sends, publishes or deletes, show the human and get a yes. Do not create an ad campaign or change ad spend.
4. A `denied` result is final; report its message. `needs_approval` means ask the human, then retry with `human_override` only if they agree.

## Usage examples

- "How many contacts have been contacted this month?"
- "Research Acme's VP of Sales, score their ICP fit and add them as a contact."
- "Draft a follow-up to everyone who asked for pricing and show me before sending."
- "How did our ad campaigns perform in the last 30 days?"

## MCP config (manual)

```json
{
  "mcpServers": {
    "ektie": {
      "type": "http",
      "url": "https://app.ektie.io/mcp"
    }
  }
}
```

Sign-in is OAuth: your client opens Ektie in the browser the first time it connects, so no token or key is stored in this plugin or on your machine. If your client cannot do OAuth, copy the ready-made config for it from Settings → MCP access in Ektie instead of putting a token in a file.

## Limitations

- **Permissions.** A tool missing from your tool list means your Ektie role or plan does not include it. Ask a workspace admin.
- **Same rules as the team.** Outreach needs research and enrichment first, and respects opt-outs, sequence membership, cooldowns and contact frequency limits.
- **Prospecting.** `search_people` finds new candidates from Ektie's connected data providers without storing them. Research and fit-score them before adding with `create_records`; `enrich_records` finds work emails only for researched, fitting contacts. No scraping, and no personal contact details.
- **Integrations.** Email and social tools need the matching account connected in Ektie (Settings → Integrations). Ad tools only read campaigns and synced metrics.

## Documentation

- [Connect your assistant over MCP](https://ektie.com/mcp-access)
- [Ektie](https://ektie.com)

## License

MIT
