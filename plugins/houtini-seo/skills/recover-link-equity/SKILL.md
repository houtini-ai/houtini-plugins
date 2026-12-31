---
name: recover-link-equity
description: Recover authority a site is wasting - backlinks and internal PageRank flowing into 404s, redirect chains and orphaned or unindexed pages - by joining backlinks, the crawl's link graph and URL Inspection in the Houtini SEO Audit Console (pull_backlinks, triage_404s, fix_finding, probe_urls). Use when the user asks about broken links, 404s, redirects, a site migration clean-up, or internal linking.
---

# Recover wasted link equity

Links a site has already earned are cheaper than new ones. When a backlink points at a 404, or internal links pour PageRank into a redirect chain or a page Google won't index, that authority is lost until someone fixes it. Finding the waste means joining three things on the normalised URL: who links to each URL (backlinks), how the site links internally (the crawl's link graph and internal PageRank), and what Google indexed (URL Inspection).

**If the SEO Audit Console tools aren't in this session**, say so. A public backlink checker alone can't see the internal graph or Google's index.

## 1. Dead URLs with value

- `pull_backlinks` is **paid** (DataForSEO). Say so, then run it once; results are cached. It runs as a background job, so call `check_sync_status` until it's completed.
- `triage_404s` turns the crawl's 404s and 410s into a redirect map. For each dead URL it weighs backlinks, referring domains, clicks and impressions, and picks the closest live page by slug. It then checks live that the URL isn't already redirected or back up, so a stale crawl never produces a wrong 301. The results come in three buckets: **redirect**, **review** and **ignore**.
- Ship only the **redirect** bucket without discussion. Present the **review** bucket to the user with reasons.

## 2. Internal links that leak

- Run `query_audit` on `redirect-chain`, `internal-links-to-redirects` and `broken-internal-links` from the latest `run_audit`. For a redirect chain, `fix_finding` writes a rule that makes it one hop (htaccess, nginx or Next.js). For internal links that go through a redirect, it lists the pages to edit and the address to use. For a broken link, a rule whose destination is only a guess comes commented out: show the user the guess first.
- Find pages with impressions but few internal links (in-degree in `pages`, clicks and impressions in `gsc_page_totals`). `fix_finding` suggests internal links to them from the site's highest-PageRank indexable pages.

## 3. Equity versus the index

Join `url_inspection` coverage with internal PageRank:
- A low-PageRank page that isn't indexed needs internal links. Resubmitting it won't help.
- A **high**-PageRank page that isn't indexed is the anomaly. Look at its canonical, its noindex and its rendering (`render_pages` if JavaScript is involved).

## 4. Verify before shipping

Check every proposed 301 target with `probe_urls`: final status 200, one hop, canonical to itself. Everything `fix_finding` produces is a dry run. Nothing is written to the site.

## Report

A paste-ready redirect map ordered by referring domains then clicks; internal-link additions as source page → target page → suggested anchor; and the unindexed high-PageRank pages, each with its likely cause. State which steps used paid calls.

---

Licence: Apache-2.0. houtini.com - for help or enquiries contact hello@houtini.com
