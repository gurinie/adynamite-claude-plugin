---
name: marketing-analysis
description: Analyze marketing performance in Adynamite. Use when the user asks how campaigns, channels or ad accounts performed, wants to compare periods or channels, asks why sales, ROAS, spend or conversions changed, or wants numbers from Meta Ads, Google Ads, GA4, Search Console, Shopify or other sources connected to Adynamite.
---

Use Adynamite's connected MCP tools. Confirm permissions with `whoami` using its default arguments. Set `include_identity=true` only if the user explicitly asks which account is connected; do not echo unrelated identity or internal metadata. Then call `list_workspaces` and select the workspace requested by the user. Ask when multiple workspaces plausibly match; never combine customer scopes silently.

Call `list_workspace_sources` before provider analysis. Use its connection, capability, and permission state to choose supported tools. Use Google Ads resource and field discovery for unfamiliar structured queries. Prefer native search-term, placement, and change-history tools for those exact questions.

For an explicit request for stored Unit Economics or saved workbook facts, use the corresponding stored read tool and label the origin and freshness. For a shared Demo sample request, use `query_workspace_unit_economics`, `list_workspace_margins` and `list_workspace_goals`; label all seeded data as sample. Live source discovery is unsupported for shared sandbox samples. An unavailable real provider remains unavailable; sample data cannot substitute for that provider.

Fetch the requested period and comparison period explicitly. Keep account IDs, currencies, time zones, attribution windows, and metric definitions visible where they change the interpretation. Purchases, leads, generic conversions, revenue, and provider-qualified metrics are distinct. Workspace presets guide emphasis; fetched data determines which metrics can be reported.

Explain `data_state`, partial scope, capped scans, and pending reports truthfully. Poll a returned report handle within the tool's documented limits; stop on explicit throttling. An unavailable live source is an unavailable source, not permission to use stale warehouse data or scrape the provider UI.

Use returned rows and aggregates as evidence. Do not present partial scan totals as complete account totals. Keep the answer focused on the user's question and identify actionable findings without making provider changes.
