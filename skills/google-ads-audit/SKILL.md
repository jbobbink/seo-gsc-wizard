---
name: google-ads-audit
description: 'Audit a Google Ads account linked to a Search Console property with the GSC Wizard MCP tools: link and import the account if needed, then the 0 to 100 health score and its 13 setup checks, spend and ROAS against the previous period, Quality Score and its landing page component, wasted search term spend and recent account changes, merged into a fix list ranked by the spend each fix affects. Use when the user asks for a Google Ads audit, an account health check, what to fix first in Google Ads, or whether their Ads setup is sound.'
---

# Google Ads Audit

Audit the Google Ads accounts linked to one property and turn the findings into a ranked fix list. Every GSC Wizard Google Ads tool is read-only towards Google Ads: nothing here changes a bid, budget, campaign or setting. The user makes each change in Google Ads; say that once, near the top of the answer.

## Step 1: Resolve the property

1. If the user's request or the conversation names a property, use it. Site URLs use GSC formats: `sc-domain:example.com` or `https://www.example.com/`.
2. Otherwise call `list_sites`. If exactly one plausible match exists, use it and say which one you picked. If several are plausible, ask the user which property to audit before running anything else.
3. If any call fails with an authentication or subscription error, stop and tell the user to run `/mcp` to (re)authenticate, and that a GSC Wizard account with an active plan or trial plus a connected Google Search Console account is required.

## Step 2: Check the link and the stored history

Call `get_google_ads_setup` for the property.

1. When `linked` is false, call `list_google_ads_accounts`. If it reports `googleAccounts: 0`, the user has not granted Google Ads access yet: tell them to open the property in the GSC Wizard app, go to Google Ads Overview and use Connect Google Ads, then come back. Otherwise show the linkable accounts (name, customer id, currency) and ask which to link. Manager accounts cannot be linked; the accounts under them can.
2. Only after the user picks an account, call `link_google_ads_account` with that `customerId`, then `sync_google_ads` to import the newest months at once. A full 16-month history usually needs more than one run and the background sync continues it, so audit what is stored and say how far the import got.
3. When accounts are linked, read per account: `historyComplete`, `importedFrom`, `lastSyncAt`, `lastError`, `historyGaps` (months Google kept refusing) and `accessLostAt` (the linking user lost access to the account). Report any of these that are set before the findings, because they limit what the audit can see. A collaborator only sees Google Ads when the property owner turned it on for them; relay a refusal of that kind as it is worded.
4. Never call `unlink_google_ads_account` as part of an audit. Call it only when the user explicitly asks to disconnect an account, and first warn that it deletes the Google Ads data GSC Wizard stored for that property (the Google Ads account itself is untouched).

## Step 3: Set the date range

Default to the last 28 settled days, which every Ads tool uses when `startDate` and `endDate` are omitted, compared with the previous period of the same length. Recent days are still collecting conversions and impression share settles about 3 days after the fact, so do not read a dip in the last few days as a real decline.

## Step 4: Gather the evidence

These calls are independent; run them together where possible.

1. `get_google_ads_health` (status "all", itemLimit 5): the score and the 13 checks. Each check has a status (fail, not_checked, pass), what it found, why it matters, how to fix it in Google Ads, the campaigns or URLs concerned and the spend they stand for. A check marked not_checked counts neither way, so a score over few checks says less; give `score.checksRun` next to the score.
2. `get_google_ads_overview` (campaignLimit 15): totals against the previous period, the split by campaign type and the top campaigns with search impression share. A share with a bound of below_10 or above_90 is Google's clamp: write it as "under 10%" or "over 90%", never as the number.
3. `get_google_ads_keywords` (limit 25): the impression-weighted Quality Score and its three components. Below-average landing page experience is the component work on the page itself can move; call it again with `belowAverageLandingPageOnly` true when the first read shows any.
4. `get_google_ads_search_terms` with filter "non_converting" (limit 25): search terms with spend and no conversion. Report `coveragePct`: on a Shopping or Performance Max heavy account the visible terms explain only part of the cost.
5. `get_google_ads_change_history` (limit 50): structural changes in the range, to explain any sharp move in the overview. Google's API returns 30 days of changes, so GSC Wizard holds them from the first sync on; an empty list early on means "not stored yet", not "nothing changed".

When `currencyConversion` is present, the money of accounts in another currency was converted at ECB rates into the report currency; say so once. When `currencyWarning` is set, relay it and do not add figures across currencies yourself.

## Step 5: Build the fix list

1. Start from the failing health checks, ordered by `affectedSpend`. Add the evidence from Step 4 that points at the same campaigns: wasted terms in a campaign without negatives, a below-average landing page in a campaign that lost impression share to rank.
2. For each fix give the campaign or ad group, what to change in Google Ads (take the wording from the check's `fix`), the spend it affects and the evidence behind it. Group fixes that share one change.
3. List the not_checked checks separately with what they need: for paid landing pages without an inspection result, offer to inspect the most expensive ones with `bulk_inspect_urls` (it uses the property's URL Inspection quota, so ask first); for the stale bids and budgets check, the change history has to cover the threshold's number of days.
4. When `thresholds.changed` is not empty, say the property uses its own settings for these checks; when `thresholds.exploratory` is not empty, label the affected results exploratory.

## Step 6: Present the results

1. Open with the health score (with checks run), spend, conversions and ROAS against the previous period, and any link or history problem from Step 2.
2. Show the fix list as a markdown table: priority, fix, where, spend affected, evidence. Cost is in the account or report currency; ctr and conversionRate are already 0 to 100 percentages, and ROAS is a ratio (7.2 means 720%).
3. Close with the three changes worth making this week, each naming the campaign and the expected effect in plain terms. Point to the paid-vs-organic skill when brand terms or terms the site ranks for carry much of the spend, and to the ads-search-terms skill for a full negative keyword pass.

## Grounding

Every number you report must name the tool it came from and the date range it covers, for example "clicks 12,340 (`get_site_summary`, 2026-09-21 to 2026-09-27)". For a table, state the tool and date range once on the line above it. If you derive a figure yourself (a delta, a sum, a share), say so and name the tool outputs it was computed from. Never report a number no tool returned.
