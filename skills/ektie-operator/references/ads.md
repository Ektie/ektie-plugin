# Ads: Google, Meta and Reddit

## First: can you change ads here?

Look at your tool list. If `create_ad_campaign`, `update_ad_budget` and `set_ad_status` are not in it (ChatGPT never gets them), you can only read: use [Reading performance](#reading-performance) and nothing else. Do not draft a campaign, set a budget, change bids, pause or resume a campaign, or upload an audience. If the human wants that, they do it in Ektie. A missing tool is final: do not reach the same result another way, and do not recommend a budget or status change for the human to apply from this connection. The lookup tools (`ad_options`, `search_*_targeting`, `keyword_ideas`, `list_ad_audiences`, `estimate_ad_reach`) then only answer questions.

When those tools are there, the rest of this page applies.

Ad platforms only accept their own ids and enum values. A draft with made-up targeting would not show in the Ads builder and would not launch, so Ektie rejects it. Look values up first, every time.

## The flow

1. **Options:** `ad_options` for the platform: objectives, optimization goals, bid strategies, CTAs, placements, Google campaign types / match types / language ids, RSA limits, and for Reddit the account's real pixels and funding instruments.
2. **Targeting lookups:**
   - Meta: `search_meta_targeting` (`interests, job_titles, industries, behaviors, employers, demographics, geo`). Job titles go in `work_positions`, employers in `work_employers`, each item `{id, name}` exactly as returned.
   - Google: `search_google_targeting` (`geo` for location ids, `user_interests`, `audience_segments`), `keyword_ideas` for keywords with volume and bids.
   - Reddit: `search_reddit_targeting` (`communities, interests, geo, keywords`). Put each result's `value` in the matching list. Keywords may be your own words.
   - Audiences: `list_ad_audiences` for existing custom, saved and lookalike audiences.
3. **Size check (Meta):** `estimate_ad_reach` before building the ad set.
4. **Draft:** `create_ad_campaign` (nothing is spent). The result lists what is still missing before launch. Fix with `update_ad_campaign` and `attach_ad_creative`.
5. **Launch:** show the human platform, budget, audience and ads; on a yes, `launch_ad_campaign` with `confirm: true`. Campaigns are created **paused**.
6. **Go live:** only when the human says so, `set_ad_status` with `status: enabled` and `confirm: true` (this starts spend).

If a value is rejected, the result includes `unresolved` with real `candidates`. Use one of them.

## Building good drafts

- Tie the campaign to an ICP (`icp_profile_id`) and write copy for that buyer's problem.
- **Google Search:** tight ad groups by theme; each ad group owns its keywords and responsive search ads (3 to 15 headlines of max 30 characters, 2 to 4 descriptions of max 90). Start keywords on PHRASE or EXACT; add negatives for job seekers, free, DIY. Over-limit copy is rejected: rewrite shorter, do not truncate mid-word.
- **Meta:** one campaign, ad sets that own their targeting and their ads (`ad_sets[].ads[]`); do not clone one creative across every ad set. Leads objectives need a Facebook `page_id`. `advantage_audience: false` keeps your targeting as hard filters.
- **Reddit:** pick communities where the buyer actually talks; text ads need headline and body, image / video / carousel ads also need media and a `final_url`. The pixel and funding instrument default to the integration settings; any you pass must come from `ad_options`.
- **Creative:** the brand mark comes from `get_brand_kit` → `logo_files[].url`. Download that image and place it. Do not redraw the wordmark, and do not ask the human to upload a logo when `logo_files` is present. An image already in the chat goes to `upload_media` as `file` or `files`, then `attach_ad_creative` with the returned `media_id`. Do not pass a `/mnt/data` path or base64. A local file the host can PUT uses `prepare_media_upload`, a raw PUT, then `complete_media_upload`. For new ad images call `generate_ad_image` on the draft (`campaign_id` + headline/CTA/prompt); it attaches itself. Creative Studio is video only — attach finished films with `attach_ad_creative` `studio_exports`.
- Budgets are daily, in the ad account currency. Start small and say so to the human.

## Live campaigns

| Change | Tool |
|---|---|
| Pause / enable / remove a campaign, ad group, ad set, keyword or ad | `set_ad_status` (`level` + the platform id field) |
| Daily budget, bidding strategy, target CPA | `update_ad_budget` (Reddit: per ad group) |
| Google keywords, bids, negatives | `update_keywords` |
| Locations, languages, audiences, demographics, schedule, devices, placements | `update_live_targeting` (lists replace the current ones) |
| New or edited ads | `update_ad_copy` |
| New ad group / ad set | `add_ad_group` |
| Copy a Meta campaign or ad set (paused) | `duplicate_ad_campaign` |

- **Spend going up needs `confirm: true`.** `update_ad_budget` asks for it when the new daily budget is higher than the current one, and when Ektie does not know the current budget. `set_ad_status` asks for it to enable, on every platform. Without it the tool returns `confirmation_required`: show the human the campaign and the new budget or status, and call again with `confirm: true` only after they say yes in this conversation. Lowering a budget, pausing and removing do not ask.
- Removing cannot be undone: confirm it with the human even though the tool does not ask.
- Reddit ads cannot be edited after creation except name and click URL; create a new ad instead. Reddit campaigns cannot be removed here; pause them.

## Reading performance

- `list_ad_campaigns` for ids, platform, status and stored totals.
- `ad_performance` for spend, clicks, CTR, conversions and cost per result by campaign or ad group / ad set over a date range. Its `totals` and top-level `converted` add up every row: asked which campaign is best or worst, name that campaign with its own row's figure, never a platform total or average. A row with no conversions has no cost per result, which does not make it the cheapest.
- `sync_openai_ads_reporting` refreshes stored OpenAI Ads metrics. It does not publish, pause or change a campaign.
- `ads_gaql_query` (Google, read-only) for search terms, assets and auction insights that `ad_performance` does not cover.
- Report the numbers the tool returned. Judge on enough data: a few days and a few hundred clicks before calling a winner. Recommend one change at a time.
