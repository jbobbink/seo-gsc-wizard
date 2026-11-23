---
name: ads-product-matrix
description: 'Sort the products in Google Shopping and Performance Max ads into heroes, sidekicks, villains, zombies and below-target products against their campaigns'' target ROAS with the GSC Wizard MCP tools, then add products that spend without converting, products shown but never clicked, catalog products that get no paid impression, and how the same products do in free listings. Use when the user asks which products earn their ad spend, which to exclude or bid down, why products get no impressions, or for a Shopping or Performance Max product review.'
---

# Ads Product Matrix

Judge every advertised product against the target its campaigns bid for, and turn the result into product-level actions for Shopping and Performance Max. GSC Wizard reads Google Ads and Merchant Center only; exclusions, listing groups and targets are changed by the user in Google Ads.

## Step 1: Resolve the property

1. If the user's request or the conversation names a property, use it. Site URLs use GSC formats: `sc-domain:example.com` or `https://www.example.com/`.
2. Otherwise call `list_sites`. If exactly one plausible match exists, use it and say which one you picked. If several are plausible, ask the user which property to analyze before running anything else.
3. If any call fails with an authentication or subscription error, stop and tell the user to run `/mcp` to (re)authenticate, and that a GSC Wizard account with an active plan or trial plus a connected Google Search Console account is required.

## Step 2: Check the Ads link and set the range

Call `get_google_ads_setup`. When `linked` is false, follow Step 2 of the google-ads-audit skill to connect and link an account, then continue. Default to the last 28 settled days; for a large catalog with few clicks per product, 90 days lets more products be judged.

## Step 3: Read the matrix

1. `get_product_matrix` (bucket "all", limit 50): the buckets with their totals, the rules used and the top products by cost.
   - hero: at or above target and inside the small set of products that bring most of the conversion value.
   - sidekick: at or above target, outside that set.
   - villain: enough clicks to judge, and either a ROAS far below target or no conversion where the account's conversion rate makes zero very unlikely.
   - below_target: enough clicks, under target but not far under.
   - no_conversions_yet: enough clicks and no conversion, but an average product could still show that.
   - zombie: too few clicks to judge.
   - no_impressions: in the Merchant Center catalog with no paid impression in the range.
2. Read `judgement` before any verdict: the last days of the range whose conversions are still coming in are left out of the buckets (`excludedFrom`, `excludedDays`), while the shown totals cover the whole range. Read `rules` for the click threshold and the fallback target, and `campaignTargets` for each campaign's own target. ROAS and targets are ratios (4 means 400%).
3. Run it again with bucket "villain" (limit 50), and with `groupBy` "brand", "category" or "product_type" when the catalog is large, to see whether the villains cluster.
4. When `gmc.state` is not linked, Merchant Center attributes (brand, category, price, availability) are empty and the no_impressions bucket cannot be filled: say so, and that linking Merchant Center to the property in the GSC Wizard app adds them.

## Step 4: Add the product detail

1. `get_google_ads_shopping` with filter "no_conversions" (limit 30): products with spend and no conversion, with their cost and clicks.
2. The same tool with filter "no_clicks" (limit 30): products that were shown and never clicked, which usually points at the title, the image or the price.
3. When Merchant Center is linked, `get_organic_shopping_performance` (limit 25): the same products in free listings. A villain that earns clicks for free is a candidate to stop paying for; a hero with no free clicks is a feed or listing quality question.
4. For products in no_impressions, point to the merchant-center-health skill for disapprovals and feed issues before anything else.

## Step 5: Present the results

1. Open with the product count, the cost and ROAS per bucket, and the revenue concentration (`concentration.top80Products` of `concentration.products` bring 80% of the value).
2. Show the villains as a markdown table: product, cost, clicks, conversions, ROAS, target ROAS, campaigns. Then the top heroes the same way. Money is in the report currency; when `currencyConversion` is present, say which accounts were converted.
3. Recommend at most six actions, each naming products or a group: exclude or move villains into a campaign with a lower target, give heroes room where campaigns lose impression share to budget (check with `get_google_ads_overview`), leave zombies and no_conversions_yet products alone until they have the clicks to judge, and fix titles or images of products shown but never clicked.
4. When `thresholds.exploratory` is not empty, label the buckets exploratory: they rest on a statistical guard set looser than suggested.

## Grounding

Every number you report must name the tool it came from and the date range it covers, for example "clicks 12,340 (`get_site_summary`, 2026-09-21 to 2026-09-27)". For a table, state the tool and date range once on the line above it. If you derive a figure yourself (a delta, a sum, a share), say so and name the tool outputs it was computed from. Never report a number no tool returned.
