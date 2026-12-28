---
name: check-writing
description: Check a draft, file, folder or web page for signs of AI authorship with the local ai-detect models, and report the result honestly. Use when someone asks whether text reads as AI-written, wants to check a draft before publishing, wants to compare a draft with an edit, or wants to scan a batch of files or pages.
---

# Check writing for AI authorship

ai-detect runs open detector models on the user's own machine. If its tools aren't in this session, say so and stop: they need the plugin's local server, which runs in Claude Code and in Cowork on the user's own computer. Never estimate a score yourself or offer your own impression as if it were a detector result.

## Pick the call

| The user has | Use |
|---|---|
| A file on disk (`.txt`, `.md`) | `detect_ai_file` with the absolute path. The text then never has to enter the conversation |
| Text pasted into the chat | `detect_ai_text` |
| One web page | `detect_ai_url`. It needs the optional web extra; if the tool says so, pass on its instructions |
| A draft and an edit of it | `compare_texts` |
| Several files or pages | `scan_batch`, up to 200 at a time |

Start with the default model. For a result somebody will act on, run it again with two to five models, given as comma-separated ids, and see whether they agree. `list_models` gives their sizes and licences. Larger models are downloads of up to 1.7 GB, so say the size before starting one.

If a call returns `status: "downloading"`, pass on its message and check `get_model_status` later. Don't call the detect tool in a loop.

## Report it

1. Give the document score first, with its confidence and any notes. Use `assessment`, not the raw sentence average.
2. If the text is under about 150 words, or the models disagree, say the result is inconclusive. Don't pick a side.
3. Then the flagged sentences worth a second look, with the patterns named in the result. A single-sentence score is a rough signal: in the project's own test the default model caught 29% of AI sentences at a 5% false-positive rate.
4. Give the `dashboard_url` so the user can see the highlighted text.

## Limits to state when they matter

- A score is evidence, not proof. About one human text in twenty is flagged at the calibrated cut-off, and formal prose is flagged more often.
- The models were only tested on English.
- If the result could be used against a person, such as a student, applicant, employee or freelancer, say plainly that a score can't establish who wrote something and shouldn't be the only basis for a decision. Suggest asking about their drafts and process.

## After the scan

ai-detect highlights and names patterns. It doesn't rewrite. If the user then asks for an edit, edit for clarity and for their own voice, not to bring a score down, and don't promise that an edit will pass any detector.
