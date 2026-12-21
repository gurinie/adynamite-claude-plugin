# Adynamite for Claude

Ask Claude about your ad accounts and get answers from live data. The plugin connects Claude to [Adynamite](https://adynamite.com) and adds two skills that tell Claude how to work with it.

## What you can do

- Check how campaigns, channels and accounts performed across Meta Ads, Google Ads, Microsoft Ads, TikTok, Snapchat, Amazon Ads, GA4, Search Console, Shopify, WooCommerce and Klaviyo.
- Compare two periods or two channels, with currency, attribution and metric definitions kept visible.
- Find out why sales, ROAS or spend moved: search terms, placements and change history are read from the platforms.
- Prepare campaign changes. Claude shows the exact preview first and applies a change only after you confirm it.

Example prompts:

- "Which workspaces and sources can I analyze?"
- "Compare Google Ads and Meta for the last two weeks against the two weeks before."
- "Why did ROAS drop on the Acme store last week?"
- "Lower the budget of the Brand Search campaign to $80 a day. Show me the preview first."

## Setup

1. Install the plugin from the Claude directory, or in Claude Code run:

   ```
   /plugin marketplace add gurinie/adynamite-claude-plugin
   /plugin install adynamite@adynamite
   ```

2. Connect the Adynamite connector and sign in with your Adynamite account. The first sign-in grants read-only access.
3. To let Claude make changes, approve write access for the platform when Claude asks. Every change still needs a preview and your confirmation.

You need an Adynamite account with at least one connected source. Sign up at [adynamite.com](https://adynamite.com).

## Skills

- **marketing-analysis**: reads performance from the workspace you name, compares periods and channels, and reports partial or unavailable data as it is.
- **supervised-campaign-management**: prepares and edits campaigns through validated previews, explicit approval and provider receipts. New campaigns stay paused.

## Privacy and support

Adynamite reads only the workspaces and sources your account can access. See the [privacy policy](https://adynamite.com/privacy-policy) and [terms of use](https://adynamite.com/terms-of-use). For help, visit [adynamite.com/support](https://adynamite.com/support).

## License

The plugin files are released under the MIT License. Use of the Adynamite service is governed by its terms of use.
