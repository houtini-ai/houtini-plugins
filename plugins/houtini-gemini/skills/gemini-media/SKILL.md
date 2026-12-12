---
name: gemini-media
description: Pick the right Houtini Gemini tool for an image, video, SVG, grounded-search or deep-research request, and check cost before slow or expensive jobs. Use when the user asks Claude to generate or edit an image, make a video, draw an SVG, or research with Google Search grounding.
---

# Gemini media and research tools

- **Images:** `generate_image` for new images, `edit_image` to change an existing one, `analyze_image` or `describe_image` to read one. `load_image_from_path` passes a local file in.
- **Video:** `generate_video` (Veo) is slow and billed per second of output. Confirm the length and the brief with the user first.
- **Vector graphics:** `generate_svg` for icons, diagrams and simple illustrations you can edit as code.
- **Grounded answers:** `gemini_chat` with search grounding for current facts. Report the sources it returns.
- **Deep research:** `gemini_deep_research` runs long and costs more. Use it for multi-source questions, not single lookups, and tell the user before starting.
- `gemini_prompt_assistant` improves a weak image or video prompt. `gemini_list_models` shows what the key can use.

Save outputs where the user can find them and say where they went.
