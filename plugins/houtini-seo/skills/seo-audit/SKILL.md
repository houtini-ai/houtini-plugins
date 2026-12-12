---
name: seo-audit
description: Run a prioritised technical SEO audit of a site the user owns in Search Console, using the Houtini SEO Audit Console tools (refresh_property, run_audit, query_audit, list_templates, fix_finding). Use when the user asks to audit a site, asks what to fix first, or wants a technical SEO health check. Findings are ranked by the clicks at stake, backed by Google's own data.
---

# Prioritised technical SEO audit

A useful audit answers one question: **which fixes recover the most clicks for the least developer time?** A crawler on its own can't answer that. It has to know which URLs earn impressions (Search Console), what Google actually indexed (URL Inspection), and what the site serves (the crawl). The SEO Audit Console holds all three in one local database, joined on the normalised URL. Everything below depends on that join.

**If the SEO Audit Console tools aren't in this session** (for example in claude.ai chat, where local MCP servers don't run), say so. Explain that the audit needs the console running in Claude Code with a Search Console service account. Don't substitute a generic checklist and call it an audit.

## 1. Confirm the setup and the property

- Call `seo_audit_help` first; it's free. It says which sources are on (Search Console, DataForSEO, Majestic, CrUX) and what's missing.
- Call `list_properties` and use the `siteUrl` exactly as returned (`sc-domain:example.com` or `https://example.com/`). An empty list means the service account's email isn't a user on the property yet. Tell the user to add it in Search Console.

## 2. Load fresh data

- `refresh_property` syncs Search Console (incrementally), crawls, samples URL Inspection and pulls CrUX when its key is set. It runs as a background job, so poll `check_sync_status` every minute or two.
- On a large site, cap the crawl with `maxPages` and add `excludePatterns` for facets, filters and pagination. Never audit half-loaded data: wait for the job to complete.

## 3. Audit, then read the top of the list

- `run_audit` returns findings ranked by priority = traffic at stake × yield × certainty ÷ effort. Lead with the **top three by priority**, not the longest category.
- Pass `includeJudgement:true` only when the user wants the heuristic checks, and label those findings as judgement.
- Use `query_audit` on a check to see every affected URL with its full evidence.

## 4. Work at template level

Most technical faults come from a template, not a single page. Run `list_templates` and group findings by template. One fix to a template corrects every page in the cluster, so report "the product template's canonical points at the category" rather than 400 separate URLs.

## 5. Check against Google's own view before you claim anything

- Indexation claims come from `url_inspection` (coverage state, Google's canonical versus yours, last crawl time), not from the crawler's opinion.
- A **high**-internal-PageRank page that isn't indexed is a real anomaly worth investigating. A low-PageRank one needs internal links, not resubmission.
- Use `query_data` to aggregate in the database (status codes by folder, clicks by template) instead of dumping rows.

## 6. Turn findings into fixes

`fix_finding` returns paste-ready artefacts from the site's own data: JSON-LD blocks, 301 rules (htaccess, nginx or Next.js), and internal-link suggestions from the pages with the most internal PageRank. They are dry runs. Verify any redirect target with `probe_urls` before the user ships it.

## 7. Report

For each fix: what's wrong, the template or URLs affected, the clicks at stake (from Search Console), the evidence, and the artefact. Close with the dashboard link `run_audit` returns, or `export_report` for a file.

## Cost discipline

Everything in steps 1–6 is free and local. DataForSEO tools (`ranked_keywords`, `serp_features`, `pull_backlinks` and the other Labs tools) cost the user money on every live call. Name the call and why before making it. Never loop them over many keywords or domains.
