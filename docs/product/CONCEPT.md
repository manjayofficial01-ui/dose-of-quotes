# Dose of Quotes — Concept (refined 2026-11-28)

**Mode:** `build` (master-application-skill) · **Target:** Anna App (anna.partners), bundle-only UI app
**Slug:** `dose-of-quotes` · **AI:** Anna's built-in AI via `anna.llm.complete` (no API keys)

## Problem

Quote apps are content dumps: category trees, feeds, ads, share buttons. A quote that
*lands* — that fits how you actually feel, right now, today — takes scrolling.
And generic "motivation" quotes actively fail people on hard days.

## Refined concept (deltas from the raw idea)

Raw idea: user picks moods (+ custom text) → AI picks best quote using moods,
history, time, country/location, "various perspectives" → minimal typographic card.

Refinements applied:

1. **Multi-select moods, one action.** Feelings are mixed ("tired but hopeful");
   chips are multi-select, then a single primary action. No per-mood browsing.
2. **Custom mood text is first-class**, not an afterthought. Free text goes to the
   AI verbatim — "dreading tomorrow's exam" curates differently than "Sad".
3. **"Various perspectives" = a named rotating lens.** 8 lenses (stoic, poetic,
   scientific, humorous, spiritual, literary, minimalist, rebel) rotate via a
   shuffle-bag so consecutive doses differ in voice, not just words. The lens is
   the *only* metadata shown on the quote screen — one small-caps label + hue dot.
4. **Location = timezone, not GPS.** The sandboxed bundle shouldn't ask for
   geolocation permission. Country/city + local time derive from
   `Intl.DateTimeFormat().resolvedOptions().timeZone` + `Intl.DisplayNames` —
   zero permission prompts, satisfies "time of use + country/location".
5. **History is invisible personalization.** Every dose logs mood/lens/quote/time;
   a compact pattern summary (streaks, saves) feeds the next curation; recent
   quotes are passed as a do-not-repeat list. No history screen in v1.
6. **Save is the only curation act the user makes** — one heart. Reviewers test
   generate → save → reopen → find, so a minimal "Saved" sheet is included.
7. **Never a dead screen.** If the AI call fails (quota/offline), a built-in
   public-domain deck tagged by mood-valence + time-of-day serves an
   "offline dose" — same typography, honest label.
8. **Design as content.** The quote *is* the interface: serif display type,
   golden-section placement, warm-paper / deep-ink themes, one hue accent per
   lens, 8-pt grid, WCAG 2.2 AA contrast. Everything else is chrome and gets out
   of the way.

## Core jobs (what users hire this for)

1. Express how I feel in seconds (tap chips or type words).
2. Receive **one** quote that fits me *now* — mood, moment, place, pattern, lens.
3. Keep the dose flowing (another dose, different lens) without re-entering.
4. Keep what resonates (heart → Saved) and feel remembered, not tracked.

## Users

Single-user personal use to start (the developer + anna.partners users);
anyone who wants a reflective minute rather than a content feed.

## Success metrics

- Time-to-first-quote < 10 s from open.
- Save rate (hearts ÷ doses) — resonance signal.
- Repeat opens (does it become a daily ritual?).
- AI JSON-parse success ≥ 95% of doses (fallback covers the rest).

## Constraints

- Platform: Anna App manifest schema 4, static SPA bundle, sandboxed iframe,
  CSP `default-src 'none'` (no external fonts/scripts → system font stacks).
- `llm.complete` ≤ 8 192 tokens out (we use ~320); CU quota billed to user.
- Storage ≤ 256 KB (dev runtime_state; keep history capped at 60 entries).
- No backend of our own; no API keys in bundle (hard rule).

## Non-goals (v1)

Accounts/auth · social sharing · quote categories/browse · notifications or
daily scheduling · image backgrounds / image export · settings forms ·
chat artifacts (results stay inside the app window).

## Riskiest assumptions

| # | Assumption | Mitigation |
|---|---|---|
| 1 | AI returns clean quote JSON on tiny budgets | Strict JSON-only prompt + robust extractor + 1 retry + offline deck fallback |
| 2 | Personalization feels right with little history | History enters the brief as light context, never as hard rules |
| 3 | CU cost per dose acceptable | maxTokens 320, one call per dose, short brief |
| 4 | Timezone is an acceptable "location" proxy | No permission friction; explicit design decision (this document) |
