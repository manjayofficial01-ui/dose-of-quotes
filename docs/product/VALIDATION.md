# Validation — Dose of Quotes

**Date:** 2026-11-28 · All claims below are `observed` (command/harness/browser evidence) unless marked otherwise.

## Static gates

| Check | Command | Result |
|---|---|---|
| JS syntax | `node --input-type=module --check < bundle/app.js` | OK (after each edit) |
| Manifest schema + UI static + Host-API linter | `anna-app validate --strict` | ✓ passed (dispatcher 0.36.0) — run 3× (initial, after location fix, after repeat-guard fix) |
| Environment | `anna-app doctor` | uv ✓; runtime cache ✓; 1 env wart: `~/.anna-app/dev.key` mode 666 vs 0600 — Windows ACL↔POSIX mapping (inheritance removed, owner-only grant applied; NTFS still reports group-read). Harness ran fine regardless |

## Harness runs (observed)

| Run | Flags | Verified |
|---|---|---|
| 1 | `anna-app dev --mock-llm fixtures/replies.jsonl` | Boot ✓; SDK connect ✓; `window.hello/set_title/ready` ✓; `storage.get {scope:"app"}` ✓; chips/aria-pressed ✓; custom input ✓; primary enable/disable ✓; mock dose → quote render ✓; lens dot+label ✓; moment line ✓; heart → note "Saved to your library" ✓; Saved sheet render + unsave button ✓; harness theme toggle → app light/dark swap live ✓ (`onThemeChange`); repeat-guard retry observed on the wire ✓ |
| 2 | `anna-app dev --storage aps` (real AI, production-parity scope gate) | Real `llm.complete` dose ✓ (Buddha quote, lens `spiritual` echoed verbatim → "A quiet whisper"); `--storage aps` strict gate accepted every call (explicit scope) ✓; **generate → save → reopen → find: PASS** — after `tab.reload()` the ♥ badge restored and the Saved sheet contained the exact quote; RPC log shows real APS objects (`generation:2`, `etag`, `size_bytes:215`, `updated_at:2026-11-28T17:27:44Z`, `is_latest:true`) for both `dose/history` and `dose/saved` ✓ |

## Wire-level personalization brief (observed in harness RPC log)

```
MOODS: sad, tired
MOMENT: Saturday night, 11:07 PM (Asia/Katmandu)
PATTERN: 1 dose so far. This week they often felt: tired ×1, hopeful ×1.
LENS: rebel
RECENT (never repeat): "You have power over your mind —"
Return only: {"quote":"...","author":"...","lens":"rebel"}
```
`temperature:0.85, maxTokens:320` — as designed. Lens shuffle-bag rotation observed across doses (rebel → minimalist).

## Visual QA (rendered, in-app browser @ 1280×1000 and harness iframe 520×720)

- Pass A silhouette: focal point unmistakable on both screens; no card soup. ✔
- Pass B type/spacing: serif quote scale balanced, no bad breaks at 520px; small-caps lens label legible. ✔
- Pass C surfaces: chips, hairlines, focus rings, pill/heart states consistent in both themes. ✔
- Pass D adverse: dark + light verified rendered; `[hidden]` leak found and **fixed** (`.screen{display:flex}` overrode UA `[hidden]` — added `[hidden]{display:none!important}`); 320px handled via media query (static). Reduced-motion + forced reflow of reveal animation: implemented, not rendered-verified (`inferred`).
- Pass E interaction: full keyboard-focusable controls, Escape closes sheet, Enter submits custom mood (implemented; Enter path code-reviewed, not key-driven-tested `inferred`).

## Defects found → fixed (this cycle)

| Sev | Defect | Fix | Verified |
|---|---|---|---|
| P1 | `[hidden]` overridden by author `display` rules → dose-screen elements + ♥0 badge leaked onto mood screen | Global `[hidden]{display:none!important}` | Rendered re-check ✔ |
| P2 | Country derived from browser **locale** ("Kathmandu, United States") — locale ≠ location | Country dropped from UI; raw IANA tz passed to AI (which knows the country); city shown only | Rendered re-check ✔ |
| P3 | AI repeating a seen quote after nudge still displayed the repeat | Fall back to offline deck (seen-filtered) as last resort | Code + validate ✔ (path `inferred`, rare with real AI) |

## Independent review round (Stage 9, fresh-eyes subagent)

**Verdict: FIX-FIRST (no P0/P1)** — 4 P2 + 7 P3 findings. All P2s and the
substantive P3s fixed the same day; re-validated + re-verified in harness.

| Sev | Finding | Fix | Re-verified |
|---|---|---|---|
| P2 | `--ink-3` (~2.4:1 light) used for real text: moment line, empty state, unsave, placeholder | Those now use `--ink-2` (≈5:1 light / 6.9:1 dark); `--ink-3` reserved for loader dots | validate + rendered regression ✔ |
| P2 | `startDose` not exception-safe → one throw wedged `dosing=true` forever (core task dead) | try/catch/finally; latch + button states reset in `finally`; loader cleared on error | rendered regression ✔ |
| P2 | Persisted mirror/APS state trusted without shape checks → malformed data reached render/dose paths | `sanitizeEntries`/`sanitizeItems` (Array.isArray + field-type checks + caps); hydrate merges instead of overwrites | code + validate ✔ |
| P2 | Saved sheet `aria-modal` without focus trap; focus return no-op after last item removed | Tab trap cycling sheet focusables; `focusAfterClose()` falls back to heart/custom when the ♥ button hides | rendered: Tab wrap + Escape close + focus target confirmed ✔ |
| P3 | Hydrate overwrote concurrent local mutations | APS merges into live state (dedupe by t+quote; saved rebuilt APS-first) | code ✔ |
| P3 | "Saved on this device only" overstated durability | Wording now "Saved for this session only" | code ✔ |
| P3 | No dose cancellation; actions active during load | Dose-generation token (stale doses never render); heart/another disabled while dosing; 20 s app-side timeout per AI call | rendered ✔ |
| P3 | `dose:true` payload could no-op silently | `p.dose && !dosing` now always attempts a dose (startDose guards empty) | code ✔ |
| P3 | Static SDK import made standalone fallback dead code | Dynamic `import()` in try/catch | code ✔ |
| P3 | Debounce tail could drop the last history entry on close | `pagehide` flush (mirror sync + APS best-effort) | observed: flush visible in RPC log ✔ |
| P3 | All failures swallowed; `report_error` unused | AI-failure streak → one `window.report_error` per failure cycle | code ✔ |

**Regression caught by the visual pass after these fixes:** the `startDose`
rewrite initially dropped `setLoading(false)` from the success path — quote
rendered invisibly behind the loader dots. Screenshot caught it; fixed and
re-verified (`cardVisible:true`, loader hidden, quote shown). This is why the
QA loop renders, not just reads.

**Fallback chain proven live:** mock harness re-served an already-seen quote →
repeat-guard → retry → still seen → offline deck → fresh, mood-fitting quote
served with honest "offline dose" label (`storage.set` flush observed in RPC log).

## Production round (2026-11-29, anna.partners live)

Signed into the production dashboard with the user's session (handle
`manjaydongol` confirmed). Draft existed (id 1079); working build pushed
(rev 1), listing synced via `sync-meta` (name/category/tagline now correct),
version **0.1.0 cut** (bundle_ready, Unpublished — store visibility still
gated behind submit-review, untouched).

Verified **inside the production dashboard window** (real iframe runtime,
production CSP, user's CU credits):

| Check | Result |
|---|---|
| Launch: launcher tile → window | ✓ (serves `/anna-apps/manjaydongol/dose-of-quotes/0.1.0/`) |
| Real AI dose | ✓ Rumi, lens "A quiet whisper", honest moment line "Sunday deep night · 12:09 AM · Katmandu" |
| Writer portrait (image.generate, production) | ✓ line-art portrait faded in beside the right-aligned "— Rumi" |
| Atmospheric background per (moods+lens) | ✓ generated, rendered behind the quote at 30% + paper veil |
| Production CSP + `external_origins` | ✓ R2 images render inside the sandboxed production iframe |
| Durable storage continuity | ✓ ♥2 saved quotes from the harness APS round-trip visible in production |
| Writer name placement | ✓ right-hand side byline (`justify-content: flex-end`) |

Not yet done (gated): `Submit v0.1.0 for review` — irreversible, awaiting the
user's explicit go-ahead. Launcher tile shows a placeholder glyph because the
store **listing logo** is a separate upload (PNG ≤2 MB) not yet set; the
window icon (icon.svg) ships in the bundle.

## 0.2.x round (2026-11-29, user design feedback)

| Item | Change | Verified |
|---|---|---|
| Zigzag chrome | Wordmark, ‹ Moods, lens label, heart now share one left axis: ghost-button left padding removed, lens dot hangs −16 px into the margin, label text on the axis | Production window: lens/back x both 299.2 (computed) ✔ |
| Centered quote | Quote text centered (`text-align: center`, `text-indent: −0.45em` hanging mark, ghost glyph re-centered above) | Production: `textAlign: center` + screenshot ✔ |
| Translation | "Translate" under the byline → `llm.complete` literary translation into the reader's first non-English browser language (`navigator.languages`, e.g. ne-NP for this user); toggle Show original / Show translation; maxTokens 700; 20 s bound; guards against JSON/degenerate output; honest failure note | Toggle flow + label cycling verified in harness ✔; real call formed correctly but blocked by account quota (see below) |
| Versions | 0.2.0 + 0.2.1 cut (private, unpublished); installed window auto-served 0.2.0, then 0.2.1 on relaunch | iframe URL + production screenshots ✔ |
| True hanging marks (0.2.2, user feedback) | `text-indent` approach shifted whole first line left under centering — replaced with negative-margin spans (`.hq` −0.45em left, `.tq` −0.35em right): marks live OUTSIDE the line's measured width, letters center exactly; parser also strips wrapping quotes models add | Production v0.2.2: hang span computed −17.28px, centered one-line render screenshot ✔ |
| App icon (0.2.4, user feedback) | Launcher/listing showed "D" placeholder — listing **logo** is separate from bundle `icon.svg` and needs a raster logo. User supplied `icon.png` (512², 21 KB) → bundled as `logo.png`, cut 0.2.4, set as listing Logo URL in Developer Console (`…/0.2.4/logo.png`), saved; window `icon.svg` redrawn to match (flat white marks on `#2B2925`, glyph placed via the same calibrated metrics) | Public URL serves 200 image/png ✔; console preview + reload round-trip ✔; launcher tile renders the marks ✔ |
| Any-language translation (0.3.0–0.3.2, user feedback) | Language **picker appears only on Translate click** (hidden before); 34-language list + **"Other language…"** free-text (any language, incl. low-resource like Newari); **chosen language pinned to the top of the list + preselected**, persisted in APS prefs across sessions; per-language cache (no double-billing); Enter in the Other field submits. **0.3.2 (user request): the Translate button now toggles — the click right after a translation shows hides it, the next shows it again (cached)**; while hidden a small "language" chip re-opens the picker | Mock harness: full toggle sequence verified (show → hide → show; chip appears only while hidden) ✔; pinned-top + preselected after new dose ✔; runtime `ReferenceError` (`selectedLanguage` dropped in a refactor) caught via in-iframe error capture and fixed ✔. Live AI translation blocked by account quota (still 0.0 CU — request format verified on the wire earlier); engages when quota returns. Production window serves 0.3.2 ✔ |
| Chrome extension (1.0.0) | MV3 manifest (storage-only permission, no remote code, no API keys); popup 380×560 render-tested dark + light; mood → curated deck quote → ♥ save flow works; deck remembers recent doses; fully offline by design (translation/portraits stay in the Anna app) | Harness render + screenshots ✔ |
| GitHub + listing integration | Repo `manjayofficial01-ui/dose-of-quotes` pushed (main, 25 files); Anna listing **Homepage URL** set to the repo and persisted across a console reload round-trip | git push output + listing reload ✔ |
| Floating window (extension 1.1.0) | Detached quote window (400×640) opened from the popup's "Open as floating window" link; **size + position remembered** across sessions (bounds persisted via `chrome.storage`); UI identical to the popup | float.html render + bounds persistence code ✔ |
| No-repeat ledger (0.3.3/0.3.4, user feedback) | Dedicated **seen-ledger** (400 normalized keys, FIFO) in both targets: Anna `dose/seen` (APS + mirror), extension `doq_seen` (chrome.storage); **auto-migrates from history** (pre-ledger doses count); AI brief widened to 12 recent; offline deck + AI retry both filter the ledger; **deck expanded 42 → 69** lines (both targets, parity-checked) | Production v0.3.4: ledger 24→25 keys, doses distinct (`distinctFromPrev: true`) ✔; migration seeded from history ✔; harness 4/4 unique doses ✔; deck parity 69/69 ✔ |
| Store review (2026-11-29, user-requested) | **v0.3.4 submitted for review** — app status `pending_review`, review candidate pinned to 0.3.4; console + CLI both confirm "In review"; admin approval publishes to the App Store immediately (no SLA) | `apps submit-review` output + console screenshot ✔ |

**Account quota:** during verification the account hit `APP_QUOTA_EXCEEDED`
(remainingCu 0.0). Effects observed: real doses fall back to the offline deck
(labeled "offline dose"), translation honestly reports "Translation
unavailable right now". No code defect — features engage when quota returns.
Production window auto-served 0.2.0 on launch and the code path was verified
in the harness with an RPC-visible, correctly formed request.

## Known limitations (honest)

- Mobile form factor not declared; harness "Mobile" button disabled by the harness itself. Responsive CSS covers min 360×560 statically.
- Dev `doctor` key-permission wart (above) is environmental, not an app defect.
- Visual QA ran at harness-fixed iframe sizes; real window resize 560→1600 h not pixel-tested (`unknown`).
- Offline deck (~44 quotes) is finite; with AI unreachable repeatedly, repeats can occur once the deck's fresh pool is exhausted by design.
