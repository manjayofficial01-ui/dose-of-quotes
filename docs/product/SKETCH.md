# Dose of Quotes — Sketch (flows, IA, wireframes, data, design system)

## User flows

**Flow A — First dose (happy path)**
1. Open app → Mood screen (chips + custom input + primary button).
2. Tap 1–5 mood chips (multi-select, `aria-pressed`) *and/or* type free text.
3. "Get my dose" enables → tap → loading dots (~0.6 s min) → Dose screen.
4. Read. Heart to save, "Another dose" for the next lens, or "‹ Moods" back.

**Flow B — #mention from chat**: `open_app_view('main')` with payload
`{ moods?: string[], text?: string, dose?: bool }` → chips prefill →
`dose: true` triggers the dose automatically.

**Flow C — Save & find**: heart (optimistic) → persist APS app-scope + mirror →
status note names the destination ("Saved to your library" / "Saved on this
device only" / "Couldn't save just now" + rollback). Saved sheet lists quotes;
× removes; reopen resumes from storage (APS-first, mirror fallback).

**Error / empty paths**: AI fail/unparseable → 1 retry → offline deck + "offline
dose" note (never blank). Empty saved sheet: "Quotes you ♥ while reading live
here." Custom-only (no chips) is valid; nothing selected → primary disabled.

## Information architecture

Single view `main`, three in-app states + one overlay:
`mood` ⇄ `dose` (loading → quote) · overlay: `saved` sheet.

## Wireframes (ASCII, structure only)

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ DOSE OF QUOTES          ♥ 2  │        │ ‹ Moods                      │
│                              │        │              ○ A STOIC TAKE  │  ← lens dot+label (38.2%)
│  How are you feeling?        │        │                              │
│                              │        │   “You have power over your  │
│  (Happy)(Calm)(Tired)        │        │    mind — not outside        │
│  (Sad)(Anxious)(Hopeful)     │        │    events. Realize this,     │
│  (…12 chips, multi-select)   │        │    and you will find         │
│                              │        │    strength.”                │
│  ( Or type it — any words… ) │        │            — Marcus Aurelius │
│                              │        │                              │
│                              │        │  Fri evening · 21:43 · Nepal │
│  [        Get my dose      ] │        │  ♥    ( Another dose )       │
└──────────────────────────────┘        └──────────────────────────────┘
```

## Data model (storage, scope `app`, explicit on every call)

- `dose/history` → `{v:1, entries:[{t, m:[moodIds], c, q, a, l, s}]}` cap 60
- `dose/saved`   → `{v:1, items:[{t, q, a, l}]}` cap 100
- localStorage mirrors (`doq/history`, `doq/saved`) = instant boot only;
  APS is source of truth (gotcha #7/#8). Sizes ≈ 15 KB + 20 KB ≪ 256 KB.

## AI contract (`anna.llm.complete`, stateless, one call per dose)

- `systemPrompt`: curator rules → reply ONLY `{"quote","author","lens"}`;
  lens = requested lens verbatim; real attributable quote ≤ 28 words; meet the
  mood honestly, then move one degree toward light; never reuse RECENT.
- user brief: `MOODS / THEIR WORDS / MOMENT (weekday, time-part, HH:MM,
  tz—country) / PATTERN (doses, week's frequent moods, saves) / LENS /
  RECENT (≤8 first-words)`.
- `temperature 0.85 · maxTokens 320`; check `stopReason` — `maxTokens` = fail →
  retry once → offline deck (`{q,a,v:[low|high|calm|seeking],t}` ~40 quotes,
  valence-matched, recent-aware).

## Design system (graphic-design principles → tokens)

- **Type**: display serif (Georgia/Iowan/Palatino stack — CSP-safe) for ask,
  quote, author; system sans for chrome. Golden-ratio scale
  (16 → 26 → 42; quote `clamp(1.5rem, 2.2vw+1rem, 2.4rem)`, lh 1.4).
- **Grid**: 8-pt spacing; content column max 620 px; 24 px gutters.
- **Golden section**: quote block top edge at 38.2% of stage height
  (flex `382:618` spacers); author 20 px under quote.
- **Contrast**: ink `#201D18` on paper `#F6F3ED` (≈14:1); muted `#6E675C`
  (≈5.6:1); faint `#A59D8F` decorative only. Dark: `#ECE7DC` on `#161410`.
- **Symmetry ↔ asymmetry**: symmetric chrome, asymmetric composition — lens
  row + quote left-anchored at the golden cut, author indented; heart left /
  pill centered / ghost spacer right.
- **Color restraint**: neutral surface; ONE chromatic accent `#A8552F`
  (heart-saved, focus warmth) + one muted hue per lens (decorative dot/rule
  only, never text).
- **Motion**: 260 ms fade-up reveal; pulsing loading dots; all off under
  `prefers-reduced-motion`.
- **A11y**: `aria-pressed` chips, `aria-live` quote region, focus-visible
  rings, 44 px targets, Escape closes sheet, labels on all icon buttons.

## Lens palette (decorative hues)

stoic `#6B7D6A` · poetic `#A26E7C` · scientific `#5E7E97` · humorous `#C08A3E`
· spiritual `#8B6FA0` · literary `#7C6455` · minimalist `#8A8A8A` · rebel `#B0503F`
