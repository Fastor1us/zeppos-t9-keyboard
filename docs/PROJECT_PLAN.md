# Project Plan: T9 Keyboard for Amazfit T-Rex 3 Pro

> **Status:** superseded by [`../AGENTS.md`](../AGENTS.md). Kept as a short
> historical summary; all current requirements, phases and acceptance criteria
> live in `AGENTS.md`. Outdated here: dictionary sizes (20k/30k → now 5–10k),
> the old layout (now variant B), 466/480-only support (now +390), settings only
> in the app (now also keyboard overlay; companion side out of v1), emoji tab
> design (now paged catalog + recent tab).

## Summary of the original plan

**Goal:** a custom Zepp OS keyboard (Mini Program + Keyboard Widget) replacing
full-size input on a small round screen with T9: EN + RU, word prediction,
letters/numbers/symbols/emoji tabs, a default-language setting, Zepp Store
publication.

**Key platform facts** (still valid):

- Custom keyboards require API_LEVEL ≥ 4.2; the keyboard runs only where the
  system invokes it (notification replies, apps that open the system keyboard).
  It is not a global replacement.
- One custom keyboard enabled at a time; one `data-widget` per `appId`.
- The widget is isolated: no `SCROLL_LIST`/`VIEW_CONTAINER`, no вход/BLE —
  dictionaries and learning are local.
- Round screen with clipped corners: safe area, `px()`/`designWidth`, large
  touch targets.
- API_LEVEL matters, not the "Zepp OS 5/6" name.
- The official "T9 Keyboard" app exists — unique name and `appId` required.

**Original phases:** 0 feasibility → 1 scaffold → 2 input core → 3 EN T9 +
dictionary → 4 RU + language settings → 5 numbers/symbols/emoji → 6 UX polish
→ 7 host app/onboarding → 8 QA → 9 store publication. Estimate: 6–8 weeks
full-time; main slippage risk — dictionaries and RU prediction quality.

**Original v1.0 acceptance:** installs from the store; onboarding works; EN/RU
T9 without text loss; persistent default-language setting; numbers/symbols/
emoji inserted safely; top-5 EN ≥ 85%, RU ≥ 75%; cold start ≤ 700 ms,
candidates ≤ 150 ms; no P0/P1; honest store listing.

**Original top risks:** API_LEVEL < 4.2; dual `ability` unsupported;
`localStorage` not shared; emoji not rendering; dictionary memory/startup;
RU prediction quality; round-screen clipping; name conflict; store review;
text loss on pause/resume.

## Why it was superseded

After analysing the official sample (`./reference`, see `ARCHITECTURE.md`), the
plan was reworked: layout fixed to variant B in the reference geometry, voice
removed, settings made mandatory in three places (keyboard overlay, watch app
page (companion side out of v1), emoji redesigned into paged catalog + recent tab,
dictionaries reduced to 5–10k words, square 390 support added, long-text
viewport and newline defined. All of that — in `../AGENTS.md`.
