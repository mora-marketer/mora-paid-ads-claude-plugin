# Changelog

Repository: https://github.com/mora-marketer/mora-paid-ads-claude-plugin

## 0.2.3 (2026-12-19)

- daily-check reads Dawn's review first: `get_campaign_review` for the campaigns that spent most, quoting its
  `comparison` lines as written, any `delivery_signals`, and a proposal waiting for approval, so Claude's morning
  check and Mora's own screen agree. When no campaign has a review it runs the same steps as before.

## 0.2.2 (2026-12-18)

- Who a campaign reached: the answer always says, in one line, that Google's ads are not broken down by who they
  reached, whenever the account runs Google ads.

## 0.2.1 (2026-12-18)

- The ad-account-check skill now loads for "stop this campaign", "switch off this ad", "who did this campaign reach"
  and "how is this LinkedIn campaign targeted", with steps for each: who it reached, beside its LinkedIn setup, and a
  stop proposed for an owner or admin to approve in Mora (only for a campaign Mora made).

## 0.2.0 (2026-12-18)

- Connects to `https://app.mora-marketer.com/api/mcp/paid-ads`, the same address as the "Mora AI - Paid Ads"
  connector, so the two share one sign-in. It lists 20 tools: the 15 before, plus who a campaign reached, a LinkedIn
  campaign's stored setup, one question asked of Meta or Google directly, a fresh read of an ad account, and a
  proposal to stop a campaign or switch off an ad, which waits for a workspace owner or admin to approve it in Mora.
  Copies on the older address get the same 20 tools from Mora's server.
- Links follow the GitHub organization's new name, `mora-marketer`.
- The skills and the account analyst say what 0.2.0 can do: who a Meta or LinkedIn campaign reached, a LinkedIn
  campaign's setup, and proposing a stop for an owner's approval, instead of calling those out of reach.

## 0.1.2 (2026-12-14)

- Install from Mora AI's plugin marketplace, `mora-marketer/plugins` (`/plugin install mora-paid-ads@mora-ai`), in Claude Code and the Claude app. The README and the setup skill no longer send people to Claude's directory, which doesn't list this plugin.
- The README links each skill, says to pick this plugin or Mora (which includes these reports), and moves the tool list, what the plugin sends and the questions to `docs/tools-and-data.md`.

## 0.1.1 (2026-12-11)

- The plugin is named Mora AI for Paid Ads, and its author is Mora AI, the publisher of the Mora plugin.
- The listing no longer leads with "read-only". What each skill reads and the setup steps are unchanged.

## 0.1.0 (2026-12-06)

- First release. Mora AI - Paid Ads connects to `https://app.mora-marketer.com/api/mcp?profile=paid`, which lists 15 tools: reads of the Meta, Google and LinkedIn ad accounts connected in Mora, a public page's ad tags, Shopify revenue by channel, and a note to Mora's team when an answer looks wrong. Ad reporting is ticked by default on Mora's sign-in page; the setup skill is named mora-paid-setup so it is not confused with the Mora AI plugin's mora-setup.
- Nine skills: mora-paid-setup, ad-account-check, paid-performance-overview, wasted-search-spend, what-changed, daily-check, budget-pacing, tracking-check and client-portfolio. Each says what to do when no ad account is connected yet, which windows the tools accept, and what it cannot read. The weekly briefing is part of paid-performance-overview: a 7-day ask gets one priority, what is working and what to ignore.
- Within one currency, a spend total across channels may be given once, labelled as a total; money is never added across currencies, and results, conversions and ROAS are never added across channels.
- ad-account-check and budget-pacing read Google impression share: lost to budget means more budget is the lever, lost to rank means it is not. ad-account-check reads tired ads across the five campaigns with the most spend, names each tired ad by its name, keeps data checks out of the three fixes, and reaches the Meta comparison of ads that state an offer, with each ad's opening line quoted, from a plain ask.
- Answers name no field or tool, give a ROAS basis in words, end with one Source line carrying both windows' dates, and list defaults under Open inputs instead of asking first. A missing permission is handled by reconnecting Mora and ticking the line it names.
- Two agents for Cowork and Claude Code, told to only read: paid-account-analyst and portfolio-analyst.
- An eval suite with mocked tools, kept on the `maintenance/evals` branch so the published branch holds only the plugin, `docs/mcp-contract.json`, a marketplace manifest for installing from this repository in Claude Code, and a README table naming all 15 tools.
- Split from the `mora` plugin, which keeps ad research and drafts. Nothing in an ad account is changed from Claude.
