---
name: seo-audit
description: Run a full, prioritised SEO audit of a site the user owns in Search Console - technical, content, internal links and AI search - using the Houtini SEO Audit Console tools (refresh_property, run_audit, query_audit, list_templates, fix_finding, check_agent_readiness). Use when the user asks to audit a site, asks what to fix first, or wants a technical, content or AI search (AIO) health check. Findings are ranked by the clicks at stake, backed by Google's own data.
---

# Prioritised SEO audit

A useful audit answers one question: **which fixes recover the most clicks for the least developer time?** A crawler on its own can't answer that. It has to know which URLs earn impressions (Search Console), what Google actually indexed (URL Inspection), and what the site serves (the crawl). The SEO Audit Console holds all three in one local database, joined on the normalised URL. Everything below depends on that join.

**If the SEO Audit Console tools aren't in this session** (for example in claude.ai chat, where local MCP servers don't run), say so. Explain that the audit needs the console running in Claude Code with a Search Console service account. Don't substitute a generic checklist and call it an audit.

## 1. Confirm the setup and the property

- Call `seo_audit_help` first; it's free. It says which sources are on (Search Console, DataForSEO, Majestic, CrUX) and what's missing.
- Call `list_properties` and use the `siteUrl` exactly as returned (`sc-domain:example.com` or `https://example.com/`). An empty list means the service account's email isn't a user on the property yet. Tell the user to add it in Search Console.
- When the user only asked to see their properties, or none of them has been audited yet, don't stop at the list. Offer the two next steps in one sentence: an audit of a property they pick, which is free, and the dashboard. For example: "Shall I audit one of these? It's free, and I'll open the dashboard when it's done." Start neither until they answer.
- Until a site has been audited, the dashboard has no figures for it: its first page lists the sites with a **Run first audit** button each. If the user asks for the dashboard first, open it and tell them about the button, or offer to start the audit from here.

## 2. Load fresh data

- `refresh_property` is the whole audit in one call, and takes a plain domain. It syncs Search Console (new days only after the first time), crawls, samples URL Inspection, reads CrUX when its key is set, then runs the audit and updates the dashboard.
- The audit is free. Ranking history is left out unless you pass `ranks:true`, a **paid** DataForSEO call of about $0.21. Offer it, and pass `ranks:true` only when the user wants it: it buys the history straight away.
- It runs as a background job. Stay with it: call `check_sync_status` about once a minute until its state is `completed`, then do what its `next` field says. If you can't wait or set a timer, tell the user you can't alert them and that they can ask. To stop a site's running jobs, call `refresh_property` with `cancel:true`: the last finished crawl is kept.
- On a large site, cap the crawl with `maxPages`. To leave out facets, filters and pagination, run `start_crawl` with `excludePatterns` first, then `refresh_property` with `crawl:false`.
- If the result says a firewall refused the crawler, say so, and don't call the pages it couldn't read broken.

## 3. Audit, then read the top of the list

- The finished job gives you the facts, the findings and what to write. Use `run_audit` only to score data already held again, or to change its options. Findings are ranked by priority = traffic at stake × yield × certainty ÷ effort. Lead with the **top three by priority**, not the longest category.
- Pass `includeJudgement:true` only when the user wants the heuristic checks, and label those findings as judgement.
- Use `query_audit` on a check to see every affected URL with its full evidence.
- Cover AI search as well: `check_agent_readiness` is free, and says whether AI assistants may read the site and can find their way round it. The dashboard's AI visibility tab shows the pages Google's AI answers use, where Search Console reports it.

## 4. Work at template level

Most technical faults come from a template, not a single page. Run `list_templates` and group findings by template. One fix to a template corrects every page in the cluster, so report "the product template's canonical points at the category" rather than 400 separate URLs.

## 5. Check against Google's own view before you claim anything

- Indexation claims come from `url_inspection` (coverage state, Google's canonical versus yours, last crawl time), not from the crawler's opinion.
- A **high**-internal-PageRank page that isn't indexed is a real anomaly worth investigating. A low-PageRank one needs internal links, not resubmission.
- Use `query_data` to aggregate in the database (status codes by folder, clicks by template) instead of dumping rows.

## 6. Turn findings into fixes

`fix_finding` works from the site's own data. It returns JSON-LD for missing structured data, a 301 rule for a page that has gone or a redirect chain (htaccess, nginx or Next.js), the links to edit where internal links redirect, and internal-link suggestions from the pages with the most internal PageRank. A rule whose destination is only a guess comes commented out: show the user the guess and let them decide. Where markup only has missing fields, it names the fields for the user to fill in. Everything is a dry run. Verify any redirect target with `probe_urls` before the user ships it.

## 7. Report

For each fix: what's wrong, the template or URLs affected, the clicks at stake (from Search Console), the evidence, and the artefact. Give the dashboard link, and offer a PDF: `export_report` with `format:"a4"` and your written audit as `commentary`. The PDF needs the optional Playwright browser; without it the user gets an HTML page to print.

If site health changed since an audit made before 1.6.4, say that the way it is scored changed too: pages that are gone, redirected or kept out of Google no longer count as healthy. The first audit made on 1.7.0 leaves three structured data checks out of its new and fixed counts, because the checks changed and the site didn't. On a large site the score can also drop once on 1.8.4, which counts every affected page where it used to stop at 500.

## Cost discipline

Everything in steps 1–6 is free, apart from the ranking history in step 2 if the user asks for it. DataForSEO tools (`ranked_keywords`, `serp_features`, `pull_backlinks` and the other Labs tools) cost the user money on every live call. Each one buys as soon as it is called, and the reply says what it cost; `confirm:false` gives the price only, and an answer already stored comes back free. Make one when the user's question needs it, and pass the cost on in your answer. Never loop them over many keywords or domains.

---

Licence: Apache-2.0. houtini.com - for help or enquiries contact hello@houtini.com
