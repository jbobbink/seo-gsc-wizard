---
name: paid-vs-organic
description: 'Compare Google Ads with organic search for one property using the GSC Wizard MCP tools: an estimate of the paid spend organic results would likely replace, brand bidding cost where the site already ranks first, paid search terms joined to the same Search Console queries, the SEO priority list of terms that convert in paid while organic sits on page one or two, and landing pages that pay for traffic with no organic presence. Use when the user asks whether brand bidding is worth it, how much ad spend overlaps organic, or which keywords SEO should take over from paid.'
---

# Paid vs Organic

Put the Google Ads search spend next to the property's organic results and answer three questions: what the overlap costs, whether brand bidding earns its money, and where SEO should take over from paid. GSC Wizard only reads Google Ads; any change happens in Google Ads, made by the user.

## Step 1: Resolve the property

1. If the user's request or the conversation names a property, use it. Site URLs use GSC formats: `sc-domain:example.com` or `https://www.example.com/`.
2. Otherwise call `list_sites`. If exactly one plausible match exists, use it and say which one you picked. If several are plausible, ask the user which property to analyze before running anything else.
3. If any call fails with an authentication or subscription error, stop and tell the user to run `/mcp` to (re)authenticate, and that a GSC Wizard account with an active plan or trial plus a connected Google Search Console account is required.

## Step 2: Check the Ads link and the brand keywords

1. Call `get_google_ads_setup`. When `linked` is false, follow Step 2 of the google-ads-audit skill to connect and link an account, then continue. Report `historyGaps` and `accessLostAt` when set.
2. Brand terms come from the property's branded keywords. The Ads tools return how many there are (`brandKeywords` or `brand`). When there are none, every term counts as non-brand: say so, and offer to add the brand names with `update_site` (ask before writing). Read `get_branded_performance` for the organic branded click share, and check its top branded queries: a generic word saved as a branded keyword (a category name, for example) moves generic spend into the brand figures, so flag any you see.

## Step 3: Set the date range

Default to the last 28 settled days, which the tools use when the dates are omitted. For a brand bidding decision, also run Step 4 over the last 90 days when the user asks for a steadier figure: one month of brand spend moves with promotions.

## Step 4: Gather the evidence

1. `get_replaceable_spend` (limit 25): every paid search term joined to the same query in Search Console, its cost weighted by the share of ad clicks that are not incremental at that organic position. The weights are a research prior, Google's 2012 meta-analysis of 390 search ad pause studies: about 50% of ad clicks are incremental at organic position 1, 82% at positions 2 to 4, 96% at 5 to 10, and 99% to 100% with no organic result on page one. Report the totals, the brand and non-brand split and the four position buckets. Run it again with brand "brand" when the brand side needs its own term list.
2. `get_paid_vs_organic` (limit 25, segment "all"): the segments with their cost and clicks. both_top3 is paid spend where the site already ranks top 3 (the candidates for a pause test, brand first); both_4_20 is the SEO priority list, terms paid proves convert while organic sits on page one or two; paid_only is a content gap; organic_not_read means Search Console was read up to its row cap and the term may rank past it, so never count those as gaps. Run it again with segment "both_4_20" (limit 30) for the priority list itself.
3. `get_google_ads_landing_pages` with `noOrganicOnly` true (limit 20): pages that receive paid clicks and have no organic impressions in the range.
4. `get_search_scorecard` (limit 20): one row per landing page with Ads, Search Console and GA4 figures. Its filter "paid_converts_worse" finds pages whose paid visitors convert far below their organic ones, tested with a false discovery rate. GA4 is read live from the property's own quota; pass `ga4` false when the user does not use GA4 or asks for Ads and Search Console only.

## Step 5: Interpret honestly

1. The replaceable spend is an estimate at a study average, not a measurement of this account. A single advertiser can sit far from that average in either direction, and only a pause or geo test on this account measures it. Say this every time you give the figure.
2. Report the coverage before the conclusions: `coverage.joinedShareOfCampaignCostPct` (the share of all campaign cost the joined terms carry) and `organicNotReadCost`. Google Ads hides low-volume terms and Search Console anonymises rare queries, so a missing match is not proof of no overlap.
3. Brand bidding is more than replaceable cost: competitors bidding on the brand, sitelinks and promotions, and brand terms that convert far better in paid can all justify it. Present the estimate as the question to test, not as the verdict.
4. organicValueAtCpc prices organic clicks at the paid CPC of the same query, and estimated organic conversions use the paid conversion rate; label both as estimates.

## Step 6: Present the results

1. Open with three lines: total paid search cost in the range, the estimated replaceable part (with the brand share), and the cost in the both_4_20 segment.
2. Show two tables: the brand terms with the most replaceable cost (term, cost, organic position, bucket, replaceable cost), and the SEO priority list (term, paid cost, paid conversions, organic position, organic clicks). Money is in the report currency; when `currencyConversion` is present, say which accounts were converted.
3. Recommend at most five actions, for example a two to four week pause test on the top brand terms in one market with the date written down, content or internal links for the strongest both_4_20 terms, and a look at landing pages that pay with no organic presence. Name the term or page in each.

## Grounding

Every number you report must name the tool it came from and the date range it covers, for example "clicks 12,340 (`get_site_summary`, 2026-09-21 to 2026-09-27)". For a table, state the tool and date range once on the line above it. If you derive a figure yourself (a delta, a sum, a share), say so and name the tool outputs it was computed from. Never report a number no tool returned.
