# US AI Legislative Intelligence Map

A single-file, zero-install interactive map of US state-level AI regulation, backed by live Google Gemini lookups.

## What it does

- Renders all 50 states as an interactive grid.
- Click the ✨ on any state tile for a live, AI-generated deep-dive briefing on that state's AI policy (key bills with clickable links to the state legislature website, regulatory focus, compliance outlook).
- Each deep dive includes a guaranteed-real Google Search fallback link scoped to that state, so even if an AI-suggested bill URL is imprecise, you can always reach the actual legislature page in one click.
- **Export Session** opens your browser's print dialog with a formatted report of every state deep-dive performed during your current tab session — choose "Save as PDF" to download. States are listed alphabetically. When 2+ states are in the session, the cover page includes a clickable table of contents that jumps directly to each state's section in the PDF (and each section has a "↑ Back to contents" link). All bill links remain clickable. Repeat visits to the same state are deduplicated (most recent fetch wins). Each entry includes the bill breakdown, timestamp, and (on paid tier) verified live-web sources. The default PDF filename is auto-generated to include the date and state IDs so exports don't overwrite each other.
- **Full Screen** for presentation mode.

Everything runs client-side in your browser. There is no backend, no database, no tracking, and no build step.

## How to run

1. Double-click `AI_Legislative_Intelligence_Map.html` to open it in your default browser.
2. A modal will prompt you for a Google Gemini API key every time you open the app. Paste your key. (Need one? The modal has a direct link — or visit https://aistudio.google.com/apikey for a free key.)
3. Click the ✨ on any state to get a live briefing.

If you'd rather serve it over `http://` instead of `file://`, from this folder run:

```
python3 -m http.server 8000
```

then open http://localhost:8000/AI_Legislative_Intelligence_Map.html.

## About your API key

- The app clears any previously-stored key on every load and asks for a fresh one. The key you paste is held only in the current tab's `sessionStorage`, is never written to disk, and is never sent anywhere except Google's Gemini endpoint.
- Click the **🔑 API Key** button in the header to update it at any time.
- Usage is billed to the API key's Google account. Free-tier Gemini keys have generous limits for this app's volume.

## Free tier vs. paid tier

When you save your key, the app automatically detects whether it's on Google's free or paid tier and tells you in the modal.

- **Free tier** — All features work, but Gemini's Google Search grounding is disabled, so bill citations come from the model's training data and URLs may be imprecise. The deep-dive modal shows an "AI-generated" disclaimer and a guaranteed Google Search fallback link for each state.
- **Paid tier** (billing enabled on the API key) — The app automatically enables Gemini's Google Search grounding. Deep-dive responses include a "✓ Verified sources" panel with real, live URLs fetched from the web at request time. Citations can be trusted.

To upgrade: visit https://ai.google.dev/pricing and enable billing on the Google Cloud project that owns your API key. No code changes needed — the app re-detects tier on every key save.

## Model

The app uses `gemini-2.5-flash` via Google's Generative Language API. To change it, edit the `GEMINI_MODEL` constant near the top of the `<script>` block in the HTML file.

## Files

- `AI_Legislative_Intelligence_Map.html` — the entire application. Ship this file.
- `README.md` — this file.

## Troubleshooting

- **"models/... is not found"** — Google has deprecated the model name. Run `curl "https://generativelanguage.googleapis.com/v1beta/models?key=YOUR_KEY"` to list available models and update `GEMINI_MODEL` in the HTML.
- **Deep dive modal shows "Request failed"** — your key is invalid, expired, or out of quota. Click 🔑 API Key to enter a new one.
- **Map renders as plain black text** — the HTML file has been corrupted (e.g., mis-saved with non-breaking spaces). Re-download the original.
