---
name: striking-distance-content
description: Find the pages and queries where content work pays most - page-two rankings whose body never answers the query, demand with no page, and cannibalising pages - from Search Console plus crawl data in the Houtini SEO Audit Console (query_audit, score_passages, draft_content, suggest_pages, find_duplicates). Use when the user asks what to write or rewrite, how to grow traffic from existing pages, or about content gaps.
---

# Striking-distance content: rewrite what Google already half-trusts

The fastest content wins come from demand Google is already showing the site: queries where a page earns impressions on page two but never answers the question in one clear passage. Finding them takes the site's own Search Console queries joined to the text of the page that ranks. A keyword tool can't do that.

**If the SEO Audit Console tools aren't in this session**, say so. Don't invent "striking-distance" keywords from general knowledge.

**The text-model add-on is optional.** `score_passages`, `find_duplicates` and `draft_content` need a separate package of about 470 MB. When it's missing, the tool returns the install command for the user's computer. Give the user that command and the size, and let them decide; don't install it yourself unless they say yes. Without it, carry on: read the ranking page's `body_chunks` with `query_data`, use `body-missing-top-query` for step 2, and say that passages were not scored.

## Order of work

1. **Check for cannibalisation before writing anything.** Run `query_audit` on `keyword-cannibalisation`. For each query, compare the competing pages' body sections. Heavy overlap means consolidate: 301 the weaker page, using `fix_finding`. Light overlap means differentiate the titles and H1s and link the pages to each other with distinct anchors. Writing more copy into a cannibalised query makes it worse.
2. **Find page-two queries the page doesn't answer.** Run `query_audit` on `striking-distance` (positions 11–20), then `score_passages`. It runs as a background job, so call `check_sync_status` until it's completed; the finished job lists each page's score. A small local model scores whether any single passage on the ranking page answers its top query. It scores only and can't invent anything. Weak scores become `weak-passage-answer` findings in the next `run_audit` with `includeJudgement:true`, and `body-missing-top-query` flags pages whose body never uses the query's terms. These are the highest-yield rewrites.
3. **Draft from the page's own material.** `draft_content` builds a grounded brief: the query gap, the page's own paragraphs as voice examples, and its relevant passages as the only permitted facts. Draft only the missing answer, as one extractable passage under a clear heading. Don't add facts the brief doesn't contain. Flag any that need the user's input.
4. **New pages only for demand with no page.** `suggest_pages` proposes pages from queries at rank 11+ that no existing page covers, clustered by intent, each with the existing page to link it from so it doesn't launch as an orphan. It's free.
5. **Remove near-duplicates.** `find_duplicates` is a background job too, and flags pages that say the same thing. Read each pair before recommending consolidation, because the model sees only about the first 200 words.

## Report

For each recommendation: the query, its impressions and current position (impression-weighted), the page, what the page is missing, and the drafted passage or the consolidation plan. Order by impressions at stake.

Re-run `score_passages` after the user re-crawls, to confirm the rewrite now answers the query.

---

Licence: Apache-2.0. houtini.com - for help or enquiries contact hello@houtini.com
