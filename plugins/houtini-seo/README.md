# Houtini SEO Audit Console for Claude

Technical SEO worked from your own data, not from guesses. This plugin starts **SEO Audit Console**, a local MCP server. It pulls your Google Search Console history, crawls your site, checks URLs with Google's URL Inspection API, and keeps it all in one SQLite database on your machine, joined on a normalised URL. It runs 196 checks and ranks each finding by the clicks it is costing you, divided by the effort to fix it.

Four skills teach Claude SEO practice that depends on that joined data:

- **seo-audit**: one request collects the data, runs the audit and gets you a written SEO and content audit, with a PDF if you want it. It works at template level, checks claims against Google's own index data, and produces paste-ready fixes.
- **traffic-drop-diagnosis**: separates lost demand, lost rankings, lost click-through, deindexing and site changes, per page and with dates.
- **striking-distance-content**: finds page-two queries whose ranking page never answers them, checks for cannibalisation first, and drafts only from the page's own material.
- **recover-link-equity**: finds backlinks and internal PageRank leaking into 404s, redirect chains and unindexed pages, and builds a verified 301 map.

Ask in plain words, for example "audit my site, example.com" or "why did traffic drop in March?".

## Install

In Claude Code (v2.1.275 or later):

```
/plugin install houtini-seo --marketplace houtini-ai/houtini-plugins
```

## What you need

- A Google Cloud service account JSON key that is a user on your Search Console property (required).
- Optional: DataForSEO API credentials (SERP, keyword and backlink data), a Majestic key (Trust Flow), a Chrome UX Report API key (field Core Web Vitals), and a Gemini API key (checks facts on your pages against their sources). Merchant Center uses the Search Console key unless you give it a file of its own. Each optional tool explains what it needs when its key is missing.
- Node.js 22.12 or later. The server runs with `npx`, pinned to an exact version.

Claude Code asks for these values when you enable the plugin. Sensitive values are kept in its credential store. The server runs in Claude Code, and in Cowork on your own machine. It doesn't run in claude.ai chat, where the skills explain what's needed instead of guessing.

### Optional: the text-model add-on

Passage scoring, duplicate detection, drafting briefs, and the Research reports that compare what your pages say use small text models on your own computer. The package that runs them is about 470 MB, so it isn't part of the install. Add it once, on a Mac or Linux:

```
npm install --prefix ~/.seo-audit-console/model @huggingface/transformers@4.3.1
```

On Windows, in PowerShell:

```
npm install --prefix "$HOME\.seo-audit-console\model" @huggingface/transformers@4.3.1
```

Everything else works without it. Of the four skills, only **striking-distance-content** uses it.

## What it sends, and where

- **Google**: the Search Console API, URL Inspection API and Chrome UX Report API, with your own credentials. Some Research reports in the dashboard also use Google Analytics, Merchant Center, PageSpeed Insights or Gemini, only when you have set them up and run that report.
- **Your own site**: the crawler fetches your pages and checks your outbound links, as any crawler does. It respects robots.txt.
- **Public sources**: Wikidata, Wikipedia, Google News, Google's search status page, GDELT, Apple Podcasts, the Internet Archive, Nager.Date (public holidays) and the UK's Office for National Statistics, only when you run a tool or report that uses them. They get the topic, site address or country you asked about, never your Search Console figures. Settings in the dashboard lists each one and can turn it off. The server log report also reads the crawler address lists that AI companies publish.
- **Other websites**: some reports read public pages, such as a competitor's page or an article that mentions you.
- **Bing and Google notices**: telling Bing about changed pages (IndexNow) or Google about job listings happens only when you press the button for it.
- **DataForSEO and Majestic**: only when you have added their keys and run one of their tools. These calls are billed to your accounts. Every paid DataForSEO tool gives its price and waits for your yes before it buys anything. An audit is free unless you ask for ranking history too, about $0.21.
- **Hugging Face**: a one-time download of two small local models (about 175 MB in all) for passage scoring and duplicate detection, only if you have installed the add-on above. The models then run on your machine.
- **Nothing goes to Houtini.** Your data stays in a local SQLite file (`data_location` shows where). A local dashboard is served on 127.0.0.1.

## Licence

The plugin files are Apache-2.0. The SEO Audit Console server they start is under the Houtini Single User Licence. One person may use it free, including for their own paid work. Teams, organisations and hosted use need a commercial licence: hello@houtini.com.

## Support

Issues: https://github.com/houtini-ai/seo-audit/issues · Contact: https://houtini.com/contact
