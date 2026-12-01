# PromptLib

**English** | [فارسی](README.fa.md)

Live catalogue of AI prompts from [prompts.chat](https://prompts.chat) (Awesome ChatGPT Prompts) — same pattern as FrONT.

- `index.html` — single-file app: loads the live prompt catalogue, search, type filter, copy button, day/night theme, collapsible options drawer.
- `images.json` — snapshot of image prompts (title, image URL, description, content) generated from the prompts.chat API, so card images load from the same origin without CORS issues.

Data sources: prompts.chat REST API has no CORS headers, so the page reads the official synced `prompts.csv` via GitHub Raw / jsDelivr mirrors.
