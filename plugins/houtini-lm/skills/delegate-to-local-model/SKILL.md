---
name: delegate-to-local-model
description: When and how to hand work to a local or cheap model through the Houtini LM tools (chat, code_task, code_task_files, custom_prompt, embed). Use when a task is bounded and bulky - boilerplate, conversions, test scaffolds, summaries of long files, first-pass reviews - and Claude's own tokens are better spent on judgement.
---

# Delegate to a local model

**Good jobs to delegate:** work with a clear spec and an output you can check. Boilerplate, format conversions, test scaffolding, docstrings, summarising long files, first-pass code review, embeddings.

**Keep it yourself:** anything that needs tool calls, live verification, reasoning across many files you haven't pasted in, or anything security-sensitive.

How to delegate:
1. Call `discover` or `list_models` once per session to see what is loaded and how large its context is.
2. Brief it completely. The model has no tools and no view of the repo, so put the files, the constraints and what done looks like in the prompt. Use `code_task_files` to pass files by path instead of pasting them.
3. Don't set `max_tokens` unless you need to; let the server choose.
4. Check what comes back before using it: run the tests, read the diff. You own the result.
5. Tell the user what you delegated and roughly what it saved. `stats` reports the token counts.
