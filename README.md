# Houtini plugins for Claude

Two plugins from [Houtini](https://houtini.com). Each starts a local MCP server on your own computer and adds skills that show Claude how to use it. They run in Claude Code, and in Cowork on your own machine.

| Plugin | What it does |
|---|---|
| [Houtini SEO Audit Console](plugins/houtini-seo) | Technical SEO audits from your own Search Console history and a crawl of your site, with findings ranked by the clicks a fix could recover. |
| [Houtini AI Detect](plugins/houtini-ai-detect) | Checks drafts, files and web pages for AI authorship with open detector models that run on your machine. |

## Install

In Claude Code:

```
/plugin install houtini-seo --marketplace houtini-ai/houtini-plugins
```

```
/plugin install houtini-ai-detect --marketplace houtini-ai/houtini-plugins
```

Each plugin's README lists what it needs first, and every service it contacts. Nothing is sent to Houtini: see the [privacy policy](https://houtini.com/privacy-policy).

## Support

SEO Audit Console: [issues](https://github.com/houtini-ai/seo-audit/issues). AI Detect: [issues](https://github.com/houtini-ai/ai-detect/issues). Anything else: [houtini.com/contact](https://houtini.com/contact).

Houtini Ltd isn't affiliated with Anthropic. Claude is Anthropic's product.
