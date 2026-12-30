---
name: supervised-campaign-management
description: Prepare or edit ad campaigns through Adynamite with exact previews and explicit confirmation. Use when the user asks to create, launch, pause, change the budget of, or otherwise edit a campaign, ad set, ad group, ad, keyword or product in an ad or commerce account connected to Adynamite.
---

Resolve the requested workspace and provider resource through Adynamite discovery tools. Confirm the user's intended operation, exact resource, current state, and missing campaign settings. Installation grants read-only OAuth access by default. Actual campaign changes require separate consent for the relevant `adynamite.mcp.write.<provider>` scope, plus the existing workspace role, provider permissions and activated capability. OAuth consent does not approve a specific campaign change: an exact validated preview and explicit manager confirmation are still required. For a read-only explanation or demonstration, describe these steps only; do not request a scope upgrade, run change validation or commit an edit.

Before preparation or editing, read `get_campaign_workflow` with `workflow="prepare"` or `workflow="edit"` for the selected operation. For campaign preparation, preserve the chosen objective, budgets, targeting, copy, media, and schedule. Ask for consequential missing choices. Use supported upload and preparation tools; new campaigns remain paused for provider review. Do not enable delivery as part of preparation.

In Meta campaigns, one concept is one ad. Put the feed file (4:5 or 1:1) in `asset_id` and the vertical 9:16 file in `story_asset_id` of the same creative. Never create a separate ad or ad set for each format of the same concept. If a format is missing, ask for it. Read the notes that validation returns about duplicate or missing formats and resolve them with the manager before asking for approval.

To check how creatives look in feed, Stories and Reels, read `get_campaign_workflow` with `workflow="check"` when the tool lists that option. Run this check after a paused build and before handing it to the manager. Report a placement as checked only when you have actually seen it.

For a supported edit, fetch current state and call the tool in `execution_mode=validate`. Show the exact proposed change, its scope, delivery/budget consequences, warnings, and required acknowledgements. Request explicit approval before committing. A previous preview or general request to optimize is not approval to stop campaigns, increase spend, or change unrelated resources.

Commit the approved payload using the returned `confirmation_token` and only acknowledgements the user actually supplied. Do not alter the payload after approval. If validation expires or the state changes, validate again and obtain approval for the new preview.

Inspect the commit receipt and available provider read-back. Distinguish confirmed, pending, partial, failed, and uncertain outcomes. Reuse the documented idempotency flow; never blindly retry an uncertain provider write or create a duplicate successor. Report unsupported operations clearly instead of substituting another provider, account, or workflow.
