# Houtini AI Detect for Claude

Checks writing for signs of AI authorship on your own machine. This plugin starts **ai-detect**, a local MCP server that runs open detector models over a draft, a file, a batch or one web page. You get a score for the whole document with its confidence, a score for each sentence, the patterns behind the flagged ones, and a local dashboard with the text highlighted.

One skill, **check-writing**, teaches Claude which tool to use and how to report the result: document score first, "inconclusive" when it is, and never as proof of who wrote something.

Ask in plain words, for example "does C:\drafts\post.md read as AI-written?" or "compare this draft with my edit".

## Install

In Claude Code:

```
/plugin install houtini-ai-detect --marketplace houtini-ai/houtini-plugins
```

## What you need

- Node.js 18 or later, for `npx`. The server is pinned to an exact version.
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) on your PATH. The server is written in Python, and `uv` supplies Python and installs its dependencies into its own cache. Without it the server prints install instructions and exits.
- Disk space: PyTorch and the other dependencies, plus 151 MB for the default model.

No account and no API key.

**The first start takes about a minute** while `uv` installs PyTorch, so Claude Code may report the server as slow or failed to connect the first time. To do that step beforehand, run this once in a terminal, then restart Claude Code:

```
npx -y --package @houtini/ai-detect@2.1.2 ai-detect --version
```

Run on Windows 11, Debian 12 and Ubuntu 24.04. Not tried on macOS; Intel Macs can't install it because there is no recent enough PyTorch build.

The server runs in Claude Code, and in Cowork on your own machine. It doesn't run in claude.ai chat.

## What it sends, and where

Detection runs on your machine. The network is used for:

- **npm and PyPI**: installing the server and its Python dependencies, on first start.
- **Hugging Face**: downloading a model the first time you use it. Your text isn't sent.
- **The page you ask it to scan**, when you give it a web address.
- **A vision endpoint**, only if you switch that option on in the dashboard and type in an address. It gets the page screenshot.

**Nothing goes to Houtini.** Text you check with a tool is also part of your Claude conversation, as anything you paste is. Give a file path instead and the server reads the file itself; Claude then sees the results, including the flagged sentences. Scans are kept in `~/.ai-detect` on your machine. Set the environment variable `AI_DETECT_HISTORY=off` to keep them in memory only. The dashboard is served on 127.0.0.1.

## How far to trust a score

Scores are evidence, not proof. In the project's own test, at a 5% false-positive rate, the default model caught 90% of AI passages but only 29% of AI sentences. That test was small (25 human and 31 AI passages, one AI generator, English only). Don't use a score as the only basis for a decision about a person.

## Licence

MIT, for the plugin and the server. Each model has its own licence, set by its authors: see [THIRD-PARTY-MODELS.md](https://github.com/houtini-ai/ai-detect/blob/main/THIRD-PARTY-MODELS.md).

## Support

Issues: https://github.com/houtini-ai/ai-detect/issues · Contact: https://houtini.com/contact
