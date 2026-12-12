---
name: seo-audit-workflow
description: Order of work for a technical SEO audit with the Houtini SEO Audit Console tools - sync Search Console, crawl, audit, then explain the highest-value fixes. Use when the user asks to audit a site, find why traffic dropped, or decide what to fix first.
---

# SEO audit workflow

1. **Check the setup first.** Call `seo_audit_help`; it costs nothing and says which data sources are configured. Call `list_properties` to get the exact `siteUrl` (for example `sc-domain:example.com`).
2. **Load the data.** Run `sync_gsc` for the property, then `start_crawl`. Poll `check_sync_status` and `check_crawl_status` and don't audit half-loaded data.
3. **Audit.** Run `run_audit`, then `query_audit` to read the findings, which come ranked by recoverable clicks. Open with the three findings worth the most clicks, not the longest list.
4. **Explain each finding with evidence.** Use `query_data` to join it to the pages and queries involved. Use `inspect_urls` when Google's own view (coverage, chosen canonical) matters.
5. **Turn findings into fixes.** `fix_finding` writes redirects and internal-link changes. `suggest_pages` and `content_opportunities` cover content gaps.
6. **Paid lookups last.** DataForSEO tools (`ranked_keywords`, `keyword_volume`, `serp_features`, `pull_backlinks` and others) cost the user money on every call. Tell the user before calling them, and never loop them over many keywords or domains.
7. **Entities.** When a page's topic or brand identity is in question, `search_knowledge_graph` and `lookup_knowledge_graph_entities` show whether Google recognises the entity and how it describes it.

Report in plain language: the finding, the pages affected, the estimated clicks at stake, and the fix.
