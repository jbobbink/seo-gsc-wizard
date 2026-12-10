# Changelog

Users of the Claude Code plugin, the Cursor plugin, the Gemini CLI extension and the Antigravity plugin only receive changes when the `version` in all four manifests is bumped, so every entry here corresponds to one bump.

## 1.3.2 (2026-12-10)

- Claude plugin directory: the listing icon moves to `.claude-plugin/`, where the directory expects it; the Cursor manifest points at the same file. Image file names are no longer written out in this changelog.

## 1.3.1 (2026-12-10)

- Claude plugin directory: the SVG logo removed (the directory accepts SVG only from Verified organizations; the PNG logos stay), and two sentences in the paid-vs-organic skill reworded so they no longer read as handling a credential. No change to what the skills do.

## 1.3.0 (2026-11-28)

- Antigravity plugin: `.antigravity-plugin/plugin.json` and `mcp_config.json` make this repository an Antigravity plugin (`agy plugin install https://github.com/jbobbink/seo-gsc-wizard`), with the same 38 skills and the remote server. Sign-in is OAuth: Antigravity identifies itself with its published client metadata document, which the GSC Wizard authorization server accepts, so nothing has to be configured. New uncropped logo for its marketplace card.

## 1.2.1 (2026-11-23)

- README: the OpenClaw connection steps now live only on the [OpenClaw setup page](https://www.gscwizard.com/openclaw-continuous-seo-analysis.html). The README keeps the skill install and scheduling example. Skills and manifests are unchanged.

## 1.2.0 (2026-11-23)

- Four Google Ads skills, for the Google Ads tools that opened to every GSC Wizard account on 2026-11-22: google-ads-audit (linking, health score, setup checks, fix list by spend), paid-vs-organic (brand bidding, replaceable spend, SEO priorities from paid data), ads-search-terms (negative keyword list from terms and n-grams) and ads-product-matrix (Shopping and Performance Max products against target ROAS). All 16 Google Ads tools are now referenced by a skill. The tools only read Google Ads, so every skill ends with changes for the user to make there.
- README and manifest descriptions mention Google Ads.

## 1.1.3 (2026-11-09)

- Every skill description is now a single-quoted YAML string. 24 of the 34 had a plain description containing ": ", which strict YAML parsers reject; the skills CLI (`npx skills add`, which also feeds the skills.sh directory) skipped those files without a message, so only 10 skills installed through it. Wording is unchanged.
- README: install through the skills CLI, from this repository or from the website.

## 1.1.2 (2026-10-23)

- All repository tooling moved out: the OpenAI skill-bundle build, the skill check script and its tool list, `package.json` and the GitHub Actions workflow now live in the GSC Wizard monorepo and read this repository as a sibling checkout. The repository holds only what the agents load: manifests, skills, icons and docs.
- Four skills removed: annotations, feed-audit, seo-revenue and topic-clusters. The directory scan held every version since 1.1.0 on exactly these four files under "Uses a credential from the user's machine", although none of them reads anything outside the MCP tools; removing them tests whether the hold follows the files. They are unchanged in git history (commit 0dbf49b) and come back once the scan or a reviewer clears them. Until then, the annotation edit tools, the topic cluster tools, the feed audit tools and the GA4 ecommerce tool have no guided skill, but every MCP tool stays available.

## 1.1.1 (2026-10-18)

- Skills no longer use the arguments placeholder; they say "the user's request" instead. Claude Code appends the typed arguments to a skill without the placeholder, so nothing changes for users.
- Credential-sounding wording removed from every skill: the MCP connection scope is "read-only" or "write access", and app settings are described as connections rather than API keys. Response values such as `credentials_revoked` are unchanged.

## 1.1.0 (2026-10-18)

- 32 new skills, bringing the total to 38, so that every tool family on the MCP server has a guided workflow: traffic-drop, anomaly-check, ranking-changes, annotations, client-report, portfolio-overview, ctr-optimization, page-deep-dive, query-deep-dive, long-tail-analysis, branded-split, country-device, content-groups, topic-clusters, indexing-tracker, indexnow-submit, sitemap-audit, onpage-audit, core-web-vitals, site-migration, experiment-results, traffic-forecast, property-setup, ga4-overview, seo-revenue, ai-assistant-traffic, bing-performance, bing-crawl-health, yandex-performance, merchant-center-health, shopping-performance and feed-audit.
- `anomaly-check` is written for schedulers: one line when nothing happened, a dated finding when something did.
- Every skill is checked against the list of real tool names, the fixed grounding and error-handling wording, the provider-neutral word list of the OpenAI bundle, and the README skill table.
- README reorganised by category, with the read-only key behaviour described per write step.

## 1.0.1 (2026-09-29)

- Directory listing metadata (icon, support, privacy, terms and documentation URLs).
- Cursor plugin manifest, Gemini CLI extension manifest, Cline install guide and the 400x400 logo.

## 1.0.0 (2026-08-25)

- Initial release with six skills: site-audit, content-decay, cannibalization, quick-wins, weekly-report and indexing-health.
