---
name: ads-search-terms
description: 'Mine the Google Ads search terms linked to a Search Console property with the GSC Wizard MCP tools: terms that spend without converting, single words and word pairs that waste money across many terms at once, the converting terms a negative must not block, and the terms the site already ranks for organically, turned into a negative keyword list with match type and level for the user to add in Google Ads. Use when the user asks for negative keywords, wasted ad spend, a search terms review or n-gram analysis.'
---

# Ads Search Terms

Review what people typed before the property's Google Ads showed, and build a negative keyword list the user can add in Google Ads. GSC Wizard reads Google Ads only: it never adds the negatives itself, so the output is a list to apply by hand.

## Step 1: Resolve the property

1. If the user's request or the conversation names a property, use it. Site URLs use GSC formats: `sc-domain:example.com` or `https://www.example.com/`.
2. Otherwise call `list_sites`. If exactly one plausible match exists, use it and say which one you picked. If several are plausible, ask the user which property to analyze before running anything else.
3. If any call fails with an authentication or subscription error, stop and tell the user to run `/mcp` to (re)authenticate, and that a GSC Wizard account with an active plan or trial plus a connected Google Search Console account is required.

## Step 2: Check the Ads link and set the range

Call `get_google_ads_setup`. When `linked` is false, follow Step 2 of the google-ads-audit skill to connect and link an account, then continue. Default to the last 28 settled days; for an account with little traffic per term use 90 days, because a term needs enough clicks before "no conversion" means anything.

## Step 3: Read the terms and the n-grams

1. `get_google_ads_search_terms` with filter "non_converting" (limit 100): terms with spend and zero conversions. Note `coveragePct` and `campaignCost`: Google hides low-volume terms, so the visible terms explain only part of the cost, and much less on Performance Max and Shopping.
2. The same tool with `ngram` 1 and then 2 (limit 50 each): every term's metrics summed into each word or word pair it contains. An n-gram with high cost and zero or very few conversions across many terms (`termCount`) is a stronger negative candidate than any single term. The `filter` parameter applies to whole terms only, so judge n-grams on their own conversions column.
3. For each candidate word, call the tool again with filter "converting" and `contains` set to that word (limit 20). Any converting term that contains it would be blocked by a broad negative on the word: then propose a phrase or exact negative on the wasteful terms instead, or no negative at all.
4. `get_paid_vs_organic` with segment "both_top3" (limit 50): terms where the site already ranks top 3 organically. These are not waste in the usual sense; they belong to the paid-vs-organic skill and a pause test, not to the negative list.

## Step 4: Decide each candidate

1. Never propose a brand term as a negative, and never a term that converted in the range. Check the property's branded keywords when in doubt (`get_branded_performance` lists the top branded queries).
2. Judge spend against the account's own numbers: a term or n-gram is a candidate when its clicks are at least what one conversion takes at the account's conversion rate (from `get_google_ads_overview` totals) and it has none. Below that, say "too early to judge" rather than proposing it.
3. Pick the match type and level:
   - Broad negative on a single word that is irrelevant everywhere (jobs, free, a competitor's product type the shop does not sell), added to a shared negative keyword list.
   - Phrase negative on a word pair that is wasteful only in that order.
   - Exact negative on one wasteful term whose words also appear in converting terms.
   - Campaign level when the term is wrong for one campaign but right for another.
4. Remember that negative keywords do not match close variants: plurals and misspellings need their own entries.

## Step 5: Present the results

1. Open with the total spend on non-converting terms in the range, its share of campaign cost, and `coveragePct`.
2. Show the negative list as a markdown table: negative keyword, match type, level (shared list or campaign name), spend in range, clicks, terms it covers, and the converting terms it was checked against. Cost is in the report currency; ctr and conversionRate are 0 to 100 percentages.
3. List the "too early to judge" terms and the top-3 organic terms separately, each with one line on why it is not on the list.
4. Tell the user to add the list in Google Ads (Tools, Shared library, Negative keyword lists, or the campaign's Negative keywords tab) and to read this report again after two to four weeks to check the spend moved.

## Grounding

Every number you report must name the tool it came from and the date range it covers, for example "clicks 12,340 (`get_site_summary`, 2026-09-21 to 2026-09-27)". For a table, state the tool and date range once on the line above it. If you derive a figure yourself (a delta, a sum, a share), say so and name the tool outputs it was computed from. Never report a number no tool returned.
