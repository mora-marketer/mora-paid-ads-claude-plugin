---
name: daily-check
description: "This skill should be used when the user asks for a daily or morning check of their Meta, Google and LinkedIn ad accounts in Mora, or asks whether anything is wrong with their ads today. It leads with Dawn's review of each campaign (Mora's daily ad review) and any change waiting for approval, then compares yesterday with the 6 days before it, and flags spend that stopped converting, delivery that stopped, big spend swings and accounts that need reconnecting. It asks no questions, so it is safe to run as a scheduled morning task. Not for a full audit (ad-account-check)."
---

# Daily check

This runs without asking questions, so it works as a scheduled task. If several workspaces exist and none is named, check each one and say so at the top.

## First run

- **Mora AI for Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure.
- **No ad account connected in Mora:** say so in one line with the connect link the tool's note carries (Settings > Connections in Mora), and stop.
- **A 403 asking for ad reporting:** the connection was approved without **Also read ad reporting**. Say in one line that the person reconnects Mora and leaves that line ticked (it only reads), and stop. A scheduled run cannot approve it.
- **Connected, nothing stored yet:** a new, healthy account with no stored days is waiting for its first sync. Say so and stop for that account.
- **A channel missing:** check the connected channels; name the missing one once.

## Dawn's review first

Dawn is Mora's daily ad review. Read what it says before the figures below, so this check and Mora's own screen agree.

1. `get_paid_campaign_performance` with `days: 7` for each connected channel, to list the campaigns that spent. Take the five with the most spend per channel.
2. `get_campaign_review` for each, with `provider`, `campaign_id` and `workspace_id` (all three are required; the workspace comes from `list_workspaces`). It is built when asked from the campaign's stored figures, so it needs no wait for the morning review.
3. Lead the answer with what the reviews say, per campaign, in Mora's own words:
   - `comparison.cost` and `comparison.judge`, quoted as written. They are the two lines Dawn shows: cost per result against the window before, and when results can be judged. Do not reword them or recompute them.
   - `judge_after.text` when `comparison` is empty and `judge_after` is not.
   - Each line of `delivery_signals`, on Meta.
   - A proposal that is waiting: `packet.proposals.open` (its `title`, `basis` and `createdAt`), with the `campaign_url` for the person to open it. Say it waits for the workspace owner or an admin to approve in Mora, and that nothing in the ad account has changed. Never describe a proposal as done unless its `status` says so.
4. When a campaign has no review (the tool answers that the campaign was not found, or `comparison` and `judge_after` are both null), say "Mora holds no review of this campaign yet" in one line. That is not a sign it is healthy. Carry on with that campaign through the steps below.
5. When no campaign returns a review at all (nothing spent, no ad account selected for the workspace, or Mora not set up for it), skip this section and run the steps below as they are. Give the answer shape below with no Dawn lines, and do not say Dawn found nothing.

Where Dawn's review and the figures below point different ways, give Dawn's lines first and the figures second, and say they differ.

## Steps

Then the account-level reads, for every channel and for any campaign above that had no review.

1. `get_paid_delivery_status` for the workspace (it lists every connected account). An account with `sync_healthy` false, or with `last_delivery_day` more than two days back while it was spending before, goes first in the answer. Its reconnect link is in `connection_health.reconnect_url` on the next step's result.
2. `get_paid_trend` with `days: 7` and `granularity: "daily"`, per provider. Compare yesterday with the average of the six days before it: spend, clicks, leads and purchases. Yesterday can be a partial day in the account's time zone; say so when it is. LinkedIn purchases are always null; use leads there.
3. Flag, in this order:
   - Spend that kept going while leads or purchases fell to zero for the last three days, on a channel that normally converts. Call it a possible tracking break and suggest the tracking-check skill.
   - A channel that spent the day before and nothing yesterday.
   - Spend more than 50% above or below the 6-day average.
4. Only for a flagged channel, `get_paid_campaign_performance` with `days: 7` and that `provider` to name the campaign behind it. On Meta or Google, `get_paid_change_log` with `days: 2` shows whether a budget or on/off change explains it (Mora does not watch LinkedIn for changes).

If the person is not running this on a schedule yet, offer once: Claude can run this skill every weekday morning as a scheduled task, and it asks nothing mid-run.

## What this cannot do

- Pause or change anything. Name where the person makes each change. A change Dawn proposed is approved in Mora by the workspace owner or an admin, never from this chat.
- Read today: the current day is incomplete, so the latest day read is yesterday.

## Rules

- Each channel and each currency on its own. Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use.
- A null figure is "not reported", never zero. A window Mora has not stored is "not measured".
- A move on fewer than about 10 conversions, or under 1,000 impressions, is noise.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I".

## Answer shape

1. Open with **All clear** or **Needs a look (N)**. A waiting proposal or a Dawn line that says a cost rose counts toward N.
2. **Dawn's review:** one line per campaign that has one (campaign, `comparison.cost`, `comparison.judge`), then any waiting proposal with its link. Leave this out when no campaign had a review.
3. **Table:** channel | currency | yesterday's spend | 6-day average | results yesterday (with label) | flag.
4. At most three bullets, each naming the campaign and the figure behind the flag.
5. **Source:** one plain line: Dawn's review where it was read, then Mora's read of the connected ad accounts, yesterday's date, the six days compared against, and the date read.
