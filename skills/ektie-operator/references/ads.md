# Ads: reading performance

This plugin reads ad results from Google, Meta, Reddit and OpenAI Ads. It does not create, launch, pause, resume or reprice a campaign, change a budget, bid, keyword or targeting, write ad copy, upload an audience, or make ad images. If the human wants any of that, they do it in Ektie. Do not reach the same result another way, and do not recommend a budget or status change for the human to apply from this connection.

## Reading performance

- `list_campaigns`, `get_campaign` and `campaign_performance` for Ektie campaigns: one business campaign across its platforms, with spend and results from the synced daily metrics.
- `list_ad_campaigns` for ids, platform, status and stored totals of each platform campaign. `ads_available_campaigns` lists campaigns running in the connected ad accounts that are not in Ektie; importing them is done by a person in Ektie.
- `ad_performance` for spend, clicks, CTR, conversions and cost per result by campaign or ad group / ad set over a date range. Its `totals` and top-level `converted` add up every row: asked which campaign is best or worst, name that campaign with its own row's figure, never a platform total or average. A row with no conversions has no cost per result, which does not make it the cheapest.
- `sync_openai_ads_reporting` refreshes stored OpenAI Ads metrics. It does not publish, pause or change a campaign.
- `ads_gaql_query` (Google, read-only) for search terms, assets and auction insights that `ad_performance` does not cover.
- The lookup tools (`ad_options`, `search_meta_targeting`, `search_google_targeting`, `search_reddit_targeting`, `keyword_ideas`, `list_ad_audiences`, `estimate_ad_reach`) answer questions about options, audiences, keyword volume and reach. They change nothing.
- Report the numbers the tool returned. Judge on enough data: a few days and a few hundred clicks before calling a winner. Native amounts are in each row's currency; never add them across currencies.
