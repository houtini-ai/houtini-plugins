# Houtini LM for Claude

> DRAFT for review. Not published.

Houtini LM gives Claude a second, cheaper pair of hands. It starts a local MCP server that connects to any OpenAI-compatible model endpoint: LM Studio, vLLM, Ollama, LiteLLM or OpenRouter. Claude can then send it bounded jobs such as boilerplate, file conversions, test scaffolds, first-pass reviews and embeddings, and keep its own tokens for planning and judgement.

The skill `delegate-to-local-model` tells Claude when a job suits the local model, how to brief it (the model has no tools, so everything it needs goes in the prompt), and that Claude checks the result before using it.

## Install

In Claude Code (v2.1.275 or later), assuming the marketplace repo is `houtini-ai/houtini-plugins`:

```
/plugin install houtini-lm --marketplace houtini-ai/houtini-plugins
```

## What you need

- A running model server. LM Studio on `http://localhost:1234` works with no other settings.
- Node.js 20 or later. The server runs with `npx`, pinned to an exact version.

## What it sends, and where

Prompts and file contents you choose to delegate go **only to the endpoint you configure**. That is your own machine for LM Studio, vLLM or Ollama, or a third party such as OpenRouter if you point it there. Nothing goes to Houtini. The `stats` tool reports token counts locally.

## Licence and support

Apache-2.0. Issues: https://github.com/houtini-ai/houtini-lm/issues
