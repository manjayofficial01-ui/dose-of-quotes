# Dose of Quotes

One quote, tuned to your mood — **twice**:

1. **Anna App** (anna.partners) — AI-curated: your mood, the local moment, your
   quiet history, and a rotating interpretive lens. Includes translation into
   any language, AI writer portraits, and atmospheric backgrounds.
2. **Chrome extension** — the same experience, fully **offline**: a curated
   public-domain deck tagged by mood and time of day. No accounts, no feeds,
   no tracking, no API keys.

Both share one design language: display serif, centered quotes with true
hanging quotation marks, a strict alignment axis, warm-paper / deep-ink
themes, and WCAG AA contrast.

## Chrome extension

```
chrome-extension/
├── manifest.json   (MV3 — storage permission only)
├── popup.html/.css/.js
├── quotes.js       (curated deck + moods + lenses)
└── icons/          (16 / 48 / 128)
```

**Install (unpacked):**
1. Download or clone this repo.
2. Open `chrome://extensions`, enable **Developer mode**.
3. **Load unpacked** → select the `chrome-extension/` folder.
4. Pin **Dose of Quotes** to the toolbar and click it.

What it does: tap your moods (multi-select) or type them in your own words →
one beautifully typeset quote from the curated canon, matched to your mood and
the time of day. ♥ saves quotes (kept in `chrome.storage.local`, on this
device). The deck remembers recent doses to avoid repeats.

**Not included by design:** translation and AI portraits need an AI model;
the extension stays fully offline, so those live in the Anna app only.

## Anna App (anna.partners)

```
dose-of-quotes/
├── manifest.json   (schema 4 — bundle-only UI app)
├── app.json        (store listing)
├── bundle/         (static SPA: index.html · app.js · style.css · icon.svg · logo.png)
└── fixtures/       (mock LLM replies for `anna-app dev --mock-llm`)
```

Runs on **Anna's built-in AI** — no API keys anywhere. Every dose is chosen
from your moods, the local moment (time of day, weekday, timezone), your quiet
history, and one rotating lens (stoic · poetic · scientific · humorous ·
spiritual · literary · minimalist · rebel).

Features beyond the extension: translation into **any language** (34 built-in,
plus free-text), AI-generated writer portraits, atmospheric backgrounds,
durable cross-device state (APS app-scope storage).

Dev loop:
```bash
cd dose-of-quotes
anna-app validate --strict
anna-app dev --mock-llm fixtures/replies.jsonl   # offline, deterministic
anna-app dev --storage aps                        # real AI + durable storage
```

## Documentation

Product docs live in [`docs/product/`](docs/product/) — concept, sketch,
validation evidence (with production screenshots), roadmap.

## Status

- Anna app: **v0.3.5** — submitted for review (publishes on approval); installed privately in the dashboard
- Chrome extension: **v1.2.0** — load unpacked
  - 1.2.0: no-repeat ledger (400 seen quotes, auto-migrated), deck expanded to 69 curated lines
  - 1.1.0: floating window with remembered size/position
  - 1.0.0: initial release
