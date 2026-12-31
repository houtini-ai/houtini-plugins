# SEO Audit Console for Claude

**Professional SEO audits in Claude: technical, content, internal links and AI search (AIO), with the fixes in order of the clicks they could win.** Then content planning, traffic-drop diagnosis and, with a DataForSEO account, keyword, competitor and backlink research. It all works from your own Search Console data and a crawl of your site.

Type one sentence, "Audit my site, yoursite.com", and Claude does the rest. It crawls your site, collects your Google Search Console history, asks Google how it sees your top pages and runs up to 196 checks. All of it goes into a database on your own computer, and Claude works from that. The audit costs nothing to run, because all it needs is Search Console, which is free.

## Your site's data, in a database on your own computer

Your search history, crawls and audits for a site are kept in a single file on your computer, an SQLite database. When you ask a question, Claude queries that file and gets back only the rows or totals it asked for. So even on a big site, the full set of data is never loaded into the conversation. After your first audit, only new days of search data are fetched, and what's already in the database stays there. Nothing is sent to Houtini.

## "Audit my site, yoursite.com"

When the checks are done, Claude writes you an SEO audit and a content audit, and offers both as a page you can print, or as a PDF with a free add-on. There's also a dashboard on your computer, which starts with a one-line verdict and the five things to do first ([see it on GitHub](https://github.com/houtini-ai/seo-audit)). Findings are ranked by the clicks a fix could win for the time it takes. For some of them Claude can write the fix for you to apply - a redirect, say, which sends an old address on to the right page. The tool never changes your site.

## "Why did traffic drop in March?"

The answer comes page by page, with dates. Claude separates five possible causes: fewer people searching, rankings you lost, fewer clicks from the same rankings, pages Google dropped and changes made to the site.

## "Crawl my site and show me what's broken"

Claude can crawl your site with the plugin's own crawler, which follows the links from page to page and keeps each page's title, headings, text and links, along with any errors. If your site relies on JavaScript, you can ask for a separate check that opens a sample of pages in a real browser. It shows you which have content or links that only appear once the scripts have run, or content that the scripts remove. That check needs Playwright, a free add-on.

## "Which pages are close to page one?"

Claude finds the searches where a page of yours sits on page two of Google and doesn't clearly answer what people were looking for. Before it suggests anything, it checks that two of your own pages aren't competing for the same search. Then it drafts the improvement, using only what the page already says.

## "Which links are going to waste?"

Claude finds the links that lead to a broken page, or to one that has moved. It covers the links on your own site and other sites' links to you, and builds a list of redirects to put them right, with each destination checked. For other sites' links it needs DataForSEO, which is paid.

## What it costs

SEO Audit Console is free for one person, and that includes your own paid work. Teams, and companies with more than one person, need a commercial licence. DataForSEO and Majestic are optional paid services. A paid DataForSEO lookup runs when you ask for it, and the reply says what it cost.

## Install

**You need Node.js 22.19 or later on your computer first.** The plugin won't start without it. If you don't have it, [download the version marked LTS](https://nodejs.org/en/download) and install it, then restart Claude.

**In the Claude app**, open **Plugins**, search for `houtini` and choose **Houtini SEO Audit Console**. Click **Add**, then **Continue** ([why Claude warns you](#why-claude-warns-you)), then **Open settings**. Enter the path to your Google key file, and click **Save** both times. Then start a new session, because the one you have open doesn't pick up the settings.

**In Claude Code** (v2.1.275 or later):

```
/plugin install houtini-seo --marketplace houtini-ai/houtini-plugins
```

The first start downloads the console, so it can take half a minute or more. If Claude says it couldn't connect, start another new session. If you see "Connection closed" or "'npx' is not recognized", Claude can't find Node.js: install it, then close Claude completely and open it again.

When it's running, ask Claude to "List my Search Console properties". It shows your sites and offers a first audit. You can also open the dashboard, where each site you can audit has a **Run first audit** button.

## What you need

- A Google Cloud service account JSON key that is a user on your Search Console property (required). [The setup guide](https://github.com/houtini-ai/seo-audit/blob/master/manual/getting-started.md) shows each screen, and it takes about ten minutes the first time.
- Optional: DataForSEO API credentials (SERP, keyword and backlink data), a Majestic key (Trust Flow), a Chrome UX Report API key (field Core Web Vitals), and a Gemini API key (checks facts on your pages against their sources). Merchant Center uses the Search Console key unless you give it a file of its own. Each optional tool explains what it needs when its key is missing.
- Node.js 22.19 or later, as above. Each release of the plugin starts one exact version of the server.

Claude Code asks for these values when you enable the plugin. Sensitive values are kept in its credential store. The server runs in Claude Code, and in Cowork on your own machine. It doesn't run in claude.ai chat, where the skills explain what's needed instead of guessing.

### Optional: the text-model add-on

Passage scoring, duplicate detection, drafting briefs, and the Research reports that compare what your pages say use small text models on your own computer. The package that runs them is about 470 MB, so it isn't part of the install. [The setup guide](https://github.com/houtini-ai/seo-audit/blob/master/manual/getting-started.md#the-text-model-add-on) shows how to add it.

Everything else works without it. Of the four skills, only **striking-distance-content** uses it.

## The four skills

- **seo-audit**: one request collects the data, runs the audit and gets you a written SEO and content audit, with a PDF if you want it. It works at template level, checks claims against Google's own index data, and produces paste-ready fixes.
- **traffic-drop-diagnosis**: separates lost demand, lost rankings, lost click-through, deindexing and site changes, per page and with dates.
- **striking-distance-content**: finds page-two queries whose ranking page never answers them, checks for cannibalisation first, and drafts only from the page's own material.
- **recover-link-equity**: finds backlinks and internal PageRank leaking into 404s, redirect chains and unindexed pages, and builds a verified 301 map.

## Why Claude warns you

When you add this plugin, Claude says it "can run code there without asking". It says that about plugins that run on your computer, and it's right to: this one is a program. It has to be, because it crawls your site and keeps your data on your own machine instead of ours. This is all it does there:

| | |
|---|---|
| **Runs** | One Node.js program, started by Claude. It starts no other program, unless you add Playwright for PDFs and JavaScript checks, which opens its own Chromium. |
| **Reads** | Its own data folder, and the Google key file you point it to. Its Settings page also looks in Claude's settings files, to tell you which of its keys are set. It shows the names, never the values, and doesn't change those files. |
| **Writes** | Its data folder (`Documents/seo-audit-console`, unless you choose another), a small settings file in your home folder, and a cache for the optional downloads. |
| **Opens** | A dashboard at `127.0.0.1`, which only your own computer can reach. |
| **Sends** | Only what [the next section](#what-it-sends-and-where) lists. Nothing goes to Houtini, and there is no telemetry. |
| **Spends** | Nothing, unless you add a paid DataForSEO or Majestic account. Then it pays only for lookups you ask for or put on a schedule. |

It never changes your website.

**Check it yourself.** All the code is in [the SEO Audit repo](https://github.com/houtini-ai/seo-audit). [Socket](https://socket.dev/npm/package/@houtini/seo-audit-console) scans each npm release, [CodeQL](https://github.com/houtini-ai/seo-audit/actions/workflows/github-code-scanning/codeql) scans the code, and [SECURITY.md](https://github.com/houtini-ai/seo-audit/blob/master/SECURITY.md) says what we have tested, what we found and what is still a risk.

**To remove it,** remove the plugin in Claude and delete the data folder. Then delete the service account in Google Cloud, so that its key stops working.

## What it sends, and where

- **Google**: the Search Console API, URL Inspection API and Chrome UX Report API, with your own credentials. Some Research reports in the dashboard also use Google Analytics, Merchant Center, PageSpeed Insights or Gemini, only when you have set them up and run that report.
- **Your own site**: the crawler fetches your pages and checks your outbound links, as any crawler does. It respects robots.txt.
- **Public sources**: Wikidata, Wikipedia, Google News, Google's search status page, GDELT, Apple Podcasts, the Internet Archive, Nager.Date (public holidays) and the UK's Office for National Statistics, only when you run a tool or report that uses them. They get the topic, site address or country you asked about, never your Search Console figures. Settings in the dashboard lists each one and can turn it off. The server log report also reads the crawler address lists that AI companies publish.
- **Other websites**: some reports read public pages, such as a competitor's page or an article that mentions you.
- **Bing and Google notices**: telling Bing about changed pages (IndexNow) or Google about job listings happens only when you press the button for it.
- **DataForSEO and Majestic**: only when you have added their keys and run one of their tools. These calls are billed to your accounts. A paid DataForSEO lookup runs when you ask for it, and the reply says what it cost. If you want the price first, ask for that instead. An audit is free unless you ask for ranking history too, about $0.21.
- **Hugging Face**: a one-time download of two small local models (about 175 MB in all) for passage scoring and duplicate detection, only if you have installed the add-on above. The models then run on your machine.
- **Nothing goes to Houtini.** Your data stays in a local SQLite file (`data_location` shows where). A local dashboard is served on 127.0.0.1.

## Everything you can do with SEO Audit Console

### Audit your site

- Audit a whole site from one sentence
- Get a written SEO and content audit
- See the five fixes to do first
- Work through every issue as a list of jobs
- Find what slows your pages down
- Ask your own questions of your site's data
- Read what each check looks for, and rerun it
- Get redirects, structured data and internal links ready to paste
- See what's new and what's fixed since the last audit
- See which pages have changed since the last crawl

### Crawl your site and fix its structure

- Crawl every page, image and link
- Check the schema (structured data) on your pages
- See what's only on a page once JavaScript has run
- Find your most linked pages that are broken or redirected
- Turn a list of broken addresses (404s) into redirects
- Find redirects that lead to another redirect
- Find pages other sites link to that your own site has buried\*
- Compare the pages you link to most with the pages people visit
- See how your sections link to each other
- Group pages built the same way, so one fix covers them all
- Check what any address on your site answers right now
- See how fast your pages are for real visitors
- Test one page's speed under fixed conditions\*
- Check your sitemaps against your pages

### Win more clicks

- Find quick wins just off page one
- Find pages that are losing clicks
- Find your own pages competing for one search
- See the subjects you cover, and where you're thin
- Find ideas for new pages
- Get one list of what to write, refresh and rewrite
- Get a writing brief from the page's own words
- Match a list of keywords to your pages
- Match your pages to the subjects they're about
- Find pages that say the same thing
- See why a page is losing to its rivals\*
- Separate searches for your brand from all the others

### Be found by AI

- See which pages Google's AI answers show
- Check whether AI assistants can read your site
- Find pages where the answer is missing or hard to find
- See whether AI assistants name you\*
- See which pages Google's AI answers show more, or less
- See what ChatGPT looks up to answer your customers\*
- Find searches where Google's AI answer is weak\*
- Decide what AI companies may take from your site

### Follow several sites

- See all your domains in one table
- Track chosen keywords for every domain\*
- Schedule audits every week or month
- Refresh the table of domains on a budget you set\*

### Know your market

- See the size of your market and your share of it\*
- Look up how many people search for a phrase\*
- See which searches come from people ready to buy\*
- See whether interest in a subject is rising\*
- See which videos rank for a subject\*
- Read the latest news on a subject
- See what any site ranks for\*
- Find searches a rival's page ranks for and yours doesn't\*
- Find whole subjects your competitors rank for and you don't\*
- See who links to you\*
- See your ranking history\*
- Find sites that link to your competitors and not to you\*

### Research keywords and competitors

- Check whether a keyword is worth targeting\*
- Get keyword ideas\*
- See the questions people ask\*
- See who ranks for a search, and why\*
- Find keywords your rivals rank for and you don't\*
- Find special results you could win, such as featured snippets\*
- See how visible any domain is\*
- Find out who you compete with in search\*
- See any site's top pages\*

### Plan your content

- Map what your site should cover
- Decide what to write, fix or merge next
- Find facts on your pages that may be out of date
- Plan how your pages should be organised
- Find internal links to add, sentence by sentence
- See what you've left out of a subject\*
- See what Wikipedia readers of your subjects click next
- See when interest in your subjects peaks
- Find old pages that still had value
- Find shop filters that deserve their own page\*
- See whose articles bring people in

### Measure and check

- Check that search engines can tell who you are
- See which sections of your site earn their keep
- Read your server logs to see what crawlers ask for
- Compare a staging site with the live one
- Pull prices, authors or dates from your pages
- Test whether a change worked
- Line up Google's updates with your clicks
- Find pages Google has dropped
- Forecast your clicks
- See what visitors do after the click
- Speed-test your busiest pages
- See your traffic from Discover, News and images
- Check your Merchant Center products
- Check your job listings for Google
- Compare Bing and Copilot with Google
- Tell Bing which pages have changed

### Earn links and coverage

- See links won and lost\*
- See which pages on a site earn the most links\*
- Find mentions of you that don't link\*
- Read Google's own list of your links
- Find where your topic is talked about\*
- Compare the audiences of two or three topics\*
- Find news stories to react to
- See what publications in your field cite
- Find dead or weak pages that those publications cite
- Find pages of yours a publication could use
- Plan stories around coming dates
- Follow your competitors' coverage\*

### Share the results

- Make a PDF report
- Download everything to Excel or CSV
- Send the whole dashboard as one file

\* Uses DataForSEO, a paid service. It runs when you ask for it, and the reply says what it cost.

## Licence

The plugin files are Apache-2.0. The SEO Audit Console server they start is under the Houtini Single User Licence. One person may use it free, including for their own paid work. Teams, organisations and hosted use need a commercial licence: hello@houtini.com.

## Support

Issues: https://github.com/houtini-ai/seo-audit/issues · Contact: https://houtini.com/contact
