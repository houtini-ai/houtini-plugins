---
name: traffic-drop-diagnosis
description: Diagnose why organic traffic fell, using Search Console history, crawl-to-crawl changes and URL Inspection in the Houtini SEO Audit Console (sync_gsc, query_data, detect_changes, inspect_urls, serp_features). Use when the user says clicks, traffic or rankings dropped, after a migration or redesign, or after a Google update.
---

# Traffic-drop diagnosis

A drop has one of five causes, and each needs a different fix: **demand fell, rankings fell, click-through fell at a stable rank, pages left the index, or the site changed**. The job is to find which one, for which pages, and when, with evidence. Guesses about "the algorithm" aren't a diagnosis.

**If the SEO Audit Console tools aren't in this session**, say so. This diagnosis needs the site's own Search Console history and crawl snapshots, so don't reason from public rank trackers instead.

## 1. Pin down the shape of the drop

- `sync_gsc` (incremental) with a `startDate` that covers at least 4 weeks before the drop.
- `query_data` on `gsc_site_totals`, grouped by date: find the day it starts. These are Google's own totals for the whole site. Then group `gsc_page_totals` by page and `gsc_query_totals` by query over the before and after windows to see where the loss sits.
- **Weight position by impressions when you aggregate.** A plain average of positions misleads.
- Page and site totals include anonymised queries that the query-level rows miss. Make it clear which one you're quoting.
- `search_analytics` is for a query and a page together. Don't add up its impressions for a query: a search that showed three of the site's pages is in it three times.

## 2. Separate the five causes, per affected page

| Pattern in the data | Cause | Next step |
|---|---|---|
| Impressions down, position flat | Demand fell (seasonality, the topic cooled) | Compare the same window last year. Often there's nothing to fix. |
| Position down | Rankings fell | Check what changed on the page (step 3) and who now outranks it. `ranked_keywords` scoped to the URL is a paid call, so pass on what it cost. |
| Position flat, CTR down | Something now sits above the result | Run the `ctr-below-expected` check, then `serp_features` (paid) to find the AI Overview, snippet or pack that appeared |
| Impressions to zero on some URLs | Left the index | `inspect_urls` on those URLs: coverage state, and Google's canonical versus yours |
| Drop starts on a deploy date | The site changed | Step 3 |

## 3. What changed on the site

- `detect_changes` diffs the two most recent crawls per URL by severity: 200 to 404 and a new noindex are critical, a canonical flip is high, a title change is medium. It needs two crawls, so if only one exists, `start_crawl` now and say the baseline is today.
- After a migration, check signal transfer. Redirects (`redirect_sources`), whether Google's canonical has moved (`url_inspection`), and whether clicks recovered on the new URLs (`search_analytics`), joined on the normalised URL. Equity that didn't transfer shows up as a redirect target with no canonical adoption and no click recovery.

## 4. Report

Give the cause, the pages it applies to, the date it started, and the evidence rows. Rank the pages by clicks lost. Then give the fix for each cause, using `fix_finding` for redirects and canonicals. Say plainly which pages simply lost demand and need no action.

Everything here except `serp_features` and `ranked_keywords` is free and local.

---

Licence: Apache-2.0. houtini.com - for help or enquiries contact hello@houtini.com
