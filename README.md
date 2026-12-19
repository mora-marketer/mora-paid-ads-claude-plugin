# Mora AI for Paid Ads

Ask how your Meta, Google and LinkedIn ads did this week or this month and get each channel's spend, results, cost per result and ROAS against the period before, in its own currency. It finds Google search terms that spent without a conversion, Google campaigns held back by budget, and budget or on/off changes on Meta and Google, and sets each Meta ad's opening line and offer beside its results. Money is never added across currencies.

Every tool reads, apart from two. Claude can propose stopping a campaign or switching off an ad, and nothing changes until a workspace owner or admin approves it in Mora. It can also send Mora's team a note when an answer looks wrong. It never changes a budget, bid or audience, and never spends money.

## What you can ask

- "Audit my ad account and tell me the three things to fix first."
- "Which Google search terms spent money in the last 30 days without a conversion?"
- "Give me a Monday summary of Meta, Google and LinkedIn: what moved, why, and the one thing to fix."

Claude answers with your own numbers, one channel and one currency at a time, and says what it could not measure.

## What it needs

- A Mora account. Signing up is free.
- At least one ad account (Meta Ads, Google Ads or LinkedIn Ads) connected in Mora, under **Settings** > **Connections** in the workspace you want read. Mora syncs it; figures appear after the first sync.
- **Also read ad reporting** left ticked on Mora's sign-in screen. It is ticked by default and only reads.

Two reads work before any ad account is connected: which ad tags a public page carries (`check_site_tracking`) and, with a Shopify store connected in Mora, store revenue by channel (`get_revenue_attribution`).

## Install and connect

**Claude Code.** Add Mora AI's plugin marketplace, then install the plugin:

```
/plugin marketplace add mora-marketer/plugins
/plugin install mora-paid-ads@mora-ai
```

Claude Code doesn't update plugins from marketplaces outside Anthropic's own by itself: run
`/plugin marketplace update mora-ai`, or turn on auto-update for `mora-ai` under `/plugin` > **Marketplaces**.

**Claude on the web, Desktop and Cowork.** Open **Customize** > **Plugins** > **Add** > **Add marketplace**, paste
`mora-marketer/plugins`, add **Mora AI for Paid Ads**, then select **Connect** under **Connectors**.

Mora's sign-in opens in your browser. With several workspaces, tick the ones Claude may read and select **Continue**;
with one, Mora uses it. On **Review access**, leave **Also read ad reporting** ticked. The other lines start unticked
and this plugin needs none of them, except **Propose stopping campaigns and switching off ads** if you want Claude to
be able to propose a stop for your approval, and **Report answers that look wrong** if you want it to be able to tell
Mora's team about a wrong answer. Then select **Allow**. No API key or token is pasted anywhere.

**Pick this or Mora, not both.** The [Mora plugin](https://github.com/mora-marketer/mora-claude-plugin)
already includes every paid report here, plus your brand, posts and the ad library. Install this one if you only want
paid reporting.

This repository is also a marketplace on its own (`/plugin install mora-paid-ads --marketplace
mora-marketer/mora-paid-ads-claude-plugin`). The connector address, for adding it by hand:
`https://app.mora-marketer.com/api/mcp/paid-ads`.

## Skills

Each skill is a workflow Claude follows with Mora's tools. Open one to read exactly what it does; in Claude Code, run it by name.

| Skill | Run in Claude Code | What it does |
| --- | --- | --- |
| [Setup](skills/mora-paid-setup/SKILL.md) | `/mora-paid-ads:mora-paid-setup` | Connecting the plugin and an ad account, and a first read |
| [Ad account check](skills/ad-account-check/SKILL.md) | `/mora-paid-ads:ad-account-check` | Mora's account scorecard, tired ads, Google campaigns held back by budget, and whether Meta ads that state an offer do better |
| [Paid performance overview](skills/paid-performance-overview/SKILL.md) | `/mora-paid-ads:paid-performance-overview` | Spend, results and ROAS per channel and currency against the period before; a weekly summary with one priority |
| [Wasted search spend](skills/wasted-search-spend/SKILL.md) | `/mora-paid-ads:wasted-search-spend` | Google search terms that spent without converting, and negatives to review (search terms exist only on Google) |
| [What changed](skills/what-changed/SKILL.md) | `/mora-paid-ads:what-changed` | Budget and on/off changes on Meta and Google, made in Mora or outside it (Mora does not watch LinkedIn for changes) |
| [Daily check](skills/daily-check/SKILL.md) | `/mora-paid-ads:daily-check` | Dawn's review and waiting changes, then yesterday against the 6 days before; safe to run as a scheduled task |
| [Budget pacing](skills/budget-pacing/SKILL.md) | `/mora-paid-ads:budget-pacing` | Month-to-date spend against budget, and the month-end projection |
| [Tracking check](skills/tracking-check/SKILL.md) | `/mora-paid-ads:tracking-check` | Pixel and tags on the site, and conversion setup in each account |
| [Client portfolio](skills/client-portfolio/SKILL.md) | `/mora-paid-ads:client-portfolio` | One row per client workspace, with the ones that need attention |

In Cowork and Claude Code the plugin also adds two agents: `paid-account-analyst` (one brand's accounts, in depth) and `portfolio-analyst` (every client workspace). Neither can run commands or edit files, and both are told to only read. On this connection nothing in an ad account changes unless a workspace owner or admin approves a proposal in Mora.

The 20 tools behind these skills, what the plugin sends and fetches, and common questions: [docs/tools-and-data.md](docs/tools-and-data.md).

## What it never does

- Change, pause or switch on a campaign, ad set or ad by itself. It can only propose stopping a campaign or switching off an ad, which waits for a workspace owner or admin to approve it in Mora.
- Change a budget, bid, keyword, negative keyword or audience.
- Spend money or publish anything.
- Add money across currencies, or add results, conversions or ROAS across channels. Within one currency, a total of spend across channels is given once and labelled as a total.
- Say who made a change outside Mora: Mora sees that a budget or status changed, not who changed it. LinkedIn is not watched for changes.

It also does not read organic posts or your brand profile, does not check whether a landing page carries an ad's offer, and does not make ads. For ad research and drafts, use the `mora` plugin (Mora AI).

## More

Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora. Support: support@mora-marketer.com. See also [docs/tools-and-data.md](docs/tools-and-data.md), [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

This repository (https://github.com/mora-marketer/mora-paid-ads-claude-plugin) holds the connector settings, skills and agents. The server runs inside Mora and is not published here. MIT licensed.
