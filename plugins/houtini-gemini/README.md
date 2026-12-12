# Houtini Gemini Tools for Claude

> DRAFT for review. Not published. The name contains Google's "Gemini" brand, so the directory may hold it for a reviewer under "Name matches a known brand". See plan.md.

This plugin starts a local MCP server that gives Claude Google's Gemini models as tools. It can generate and edit images, make short videos with Veo, draw SVGs, answer with Google Search grounding, and run deep-research jobs. In clients that support MCP Apps, images and videos preview inline. The `gemini-media` skill tells Claude which tool suits which request, and to check the cost with the user before it starts video or deep-research jobs.

## Install

In Claude Code (v2.1.275 or later), assuming the marketplace repo is `houtini-ai/houtini-plugins`:

```
/plugin install houtini-gemini --marketplace houtini-ai/houtini-plugins
```

## What you need

- A Gemini API key from Google AI Studio. Usage is billed to your Google account.
- Node.js 20 or later. The server runs with `npx`, pinned to an exact version.

## What it sends, and where

Prompts and any images you pass go to Google's Gemini API using your key. Generated files are saved locally. Nothing goes to Houtini.

## Licence and support

Apache-2.0. This is an independent project, not made or endorsed by Google. Issues: https://github.com/houtini-ai/gemini-mcp/issues
