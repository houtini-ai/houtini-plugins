# Houtini SEO Audit Console for Claude

> DRAFT for review. Not published. Written by Claude from the repos at HEAD on 12 Dec 2026; Richard to edit before any submission.

Run a full technical SEO audit from Claude Code. The plugin starts two local MCP servers. **SEO Audit Console** pulls your Google Search Console history, crawls the site, checks URLs with Google's URL Inspection API, and saves it all in one SQLite database on your machine. It then runs 158 checks and ranks the findings by the clicks each one is costing you. **Google Knowledge Graph** looks up how Google understands the entities on your pages.

A skill, `seo-audit-workflow`, shows Claude the order to work in. Sync, then crawl, then audit, then the free queries before any paid lookups. So you can just ask "audit example.com and tell me what to fix first".

## Install

In Claude Code (v2.1.275 or later), assuming the marketplace repo is `houtini-ai/houtini-plugins`:

```
/plugin install houtini-seo --marketplace houtini-ai/houtini-plugins
```

## What you need

- A Google Cloud service account JSON key with read access to your Search Console properties (required).
- Optional: DataForSEO API credentials for SERP, keyword and backlink data, a Majestic key, a CrUX API key, and a Knowledge Graph API key. Every optional tool explains what it needs when its key is missing.
- Node.js 20 or later. The servers run with `npx`, pinned to an exact version.

Claude Code asks for these values when you enable the plugin and keeps the sensitive ones in its credential store.

## What it sends, and where

- **Google**: Search Console API, URL Inspection API, Chrome UX Report API and Knowledge Graph Search API, using your own credentials.
- **Your own site**: the crawler fetches your pages, as any crawler does.
- **DataForSEO and Majestic**: only when you add their keys and call one of their tools. These calls are billed to your accounts.
- **Nothing goes to Houtini.** Data stays in a local SQLite file (see the `data_location` tool).

The server also serves a local dashboard on 127.0.0.1.

## Licence

The plugin files are Apache-2.0. The SEO Audit Console server they start is under the Houtini Single User Licence: free for one person, including their own paid work. Teams and organisations need a commercial licence (hello@houtini.com). Google Knowledge Graph MCP is MIT.

## Support

Issues: https://github.com/houtini-ai/seo-audit/issues · Contact: https://houtini.com/contact
