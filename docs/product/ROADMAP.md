# Roadmap — Dose of Quotes v1.0.0

| ID | Title | Type | Priority | Status | Acceptance criteria | Verification |
|---|---|---|---|---|---|---|
| APP-001 | Walking skeleton: schema-4 manifest + bundle + SDK connect | build | P0 | done-verified | `validate --strict` green; connects under harness; standalone fallback | validate + dev harness |
| APP-002 | Mood screen: 12 multi-select chips + custom input + primary action | build | P0 | done-verified | Chips toggle aria-pressed; input works alone; button enables on ≥1 input | harness + visual QA |
| APP-003 | AI dose engine: brief → llm.complete → JSON extract → retry → offline deck | build | P0 | done-verified | Dose renders from mock + real AI; AI failure yields offline dose, never blank | mock fixtures + real-AI dev run |
| APP-004 | Quote screen: golden-section typography, lens label, moment line | build | P0 | done-verified | Quote/author/lens/moment render; reveal animation; reduced-motion safe | visual QA |
| APP-005 | History + personalization: log doses, pattern summary, do-not-repeat list | build | P1 | done-verified | History persists APS app-scope (explicit scope); brief includes pattern+recent | harness `--storage aps` |
| APP-006 | Save flow: heart, status note naming destination, Saved sheet, unsave | build | P1 | done-verified | generate→save→reopen→find works; failures honest + rollback | harness + reload test |
| APP-007 | Theme (host-driven + prefers-color-scheme), a11y, responsive polish | build | P1 | done-verified | Light/dark swap live; focus rings; 320 px + wide layouts hold | visual QA both themes |
| APP-008 | Fixtures + validation + release candidate | build | P1 | done-verified | `validate --strict` clean; mock demo deterministic | validate + dev |
| APP-009 | Publish: push, sync-meta, cut 1.0.0, submit-review | release | P1 | proposed | User confirms version/changelog before submit-review (human gate) | apps status |
| APP-010 | Independent review fixes: contrast, dose-latch safety, state sanitization, focus trap, timeout/cancellation, dynamic SDK import, pagehide flush, report_error | harden | P1 | done-verified | All P2s + substantive P3s fixed; `validate --strict` green; rendered regression pass | validate + harness + screenshots |
| APP-011 | Writer portrait + atmospheric background (image.generate, r2Key caches, resign, medallion/veil fallbacks) + new icon + right-aligned byline | build | P1 | done-verified | Portrait + background generate in production and render under production CSP; byline right-aligned; icon crafted | production window screenshots |
| APP-012 | Ship 0.1.0: push → sync-meta → cut 0.1.0 (private, unpublished) | release | P1 | done-verified | Version 0.1.0 immutable + installed in owner's dashboard; runs with real AI | apps status + production window |
| APP-013 | Store release: submit-review → approval → release 0.1.0 | release | P1 | done-verified | **2026-11-29: v0.3.4 submitted for review** — status `pending_review`, pinned candidate 0.3.4; admin approval publishes to the store (no SLA) | apps status + console screenshot |
| APP-014 | UX round: unified left axis (optical hangs), centered quote, translation feature; cut 0.2.0/0.2.1 | build | P1 | done-verified | Axis computed-equal in production; quote centered; translate toggle + guards verified; versions cut private | production window + screenshots |
| APP-015 | App icon: user-supplied logo.png bundled + listing Logo URL set; icon.svg matched | build | P1 | done-verified | Launcher tile + listing render the marks | launcher screenshot |
| APP-016 | Any-language translation: on-demand picker (34 langs + Other… free text), chosen language pinned top + persisted, per-language cache; cut 0.3.0/0.3.1 | build | P1 | done-verified | Picker on demand ✔; pinned-top + remembered across doses ✔; full UI flow with fixture ✔; live AI pending quota | harness + production window |
| APP-017 | Chrome extension (MV3): offline mood-aware deck, same design system, popup 380×560, icons 16/48/128, storage-local history + saves | build | P1 | done-verified | Manifest valid (storage-only permission, no remote code); popup render-tested dark+light; mood→quote→save flow works | harness render + screenshots |
| APP-018 | GitHub publish (repo: manjayofficial01-ui/dose-of-quotes) + Homepage URL integrated in Anna listing | release | P1 | done-verified | Repo pushed (main); listing Homepage URL persists across reload | git log + listing reload round-trip |
| APP-019 | No-repeat ledger (400 seen keys, auto-migrated) + deck 69 entries in both targets; extension floating window (v1.1.0) with remembered bounds | build | P1 | done-verified | Production doses distinct, ledger grows + migrates; floating window opens/restores bounds; deck parity 69/69 | production state dump + harness |

Non-built (deliberate): sharing, categories, notifications, image export, chat artifacts — see CONCEPT.md non-goals.
