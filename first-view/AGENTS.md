# AGENTS.md

> **Historical:** superseded by [`../AGENTS.md`](../AGENTS.md). Dictionary sizes,
> layout, language settings, and platform assumptions here are outdated.

Instructions for AI agents and developers working in this repository.

## 1. What this project is

A custom T9 keyboard for the **Amazfit T-Rex 3 Pro** (Zepp OS, API_LEVEL 4.2+).
The project is a **Zepp OS Mini Program** that registers a **Keyboard Widget**
(`data-widget`), plus regular app pages: onboarding, settings, and an input test screen.

Target product:

- T9 input on a 3×4 keypad instead of a full-size QWERTY keyboard;
- languages: **English** and **Russian**, switchable inside the keyboard;
- separate tabs: **letters / numbers / symbols / emoji**;
- "Default language" setting: **System / English / Russian**;
- published in the Zepp Store (the app store for Amazfit watches).

Status when these documents were created: **planning only, no code yet**.
The source of truth for scope is `docs/PROJECT_PLAN.md`.
The practical guide for building, debugging, and installing is `docs/DEVELOPMENT.md`.

## 2. What to read before making changes

1. `docs/PROJECT_PLAN.md` — phases, architecture, acceptance criteria.
2. `docs/DEVELOPMENT.md` — environment, simulator, watch installation, logs.
3. Official documentation (more current than any local notes):
   - Custom Keyboard: https://docs.zepp.com/docs/guides/keyboard/intro/
   - Quick Start: https://docs.zepp.com/docs/guides/keyboard/quick-start/
   - keyboard API: https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/keyboard/
   - DataWidget: https://docs.zepp.com/docs/reference/device-app-api/newAPI/global/DataWidget/
   - SYSTEM_KEYBOARD: https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/widget/SYSTEM_KEYBOARD/
   - app.json: https://docs.zepp.com/docs/reference/app-json/

If documentation and code disagree, **trust the documentation and the behavior on the device**, not assumptions.

## 3. Hard platform constraints

These cannot be "worked around" with refactoring. If a task requires violating them, discuss it with the user first.

### 3.1. The keyboard is not a global system replacement

- A custom keyboard works where the system invokes it:
  - notification replies (depending on region/firmware);
  - apps that open the system keyboard themselves via `SYSTEM_KEYBOARD` / `createKeyboard({ inputType: inputType.JSKB })`.
- You cannot intercept input in an arbitrary system app that is not on that list.
- The user enables the keyboard in **Settings → Keyboard** (System Settings → Preferences → Keyboard).
- Only **one** custom keyboard can be enabled at a time.
- One `appId` can contain **at most one** `data-widget` (`widgets` length 1).

### 3.2. Device and config requirements

- Requires **API_LEVEL ≥ 4.2** (check in Zepp App → Developer Mode → Device information; also `getSystemInfo().minAPI`).
- In `app.json`:
  - `runtime.apiVersion.minVersion: "4.2"`;
  - `permissions: ["device:os.input.method", "data:os.device.info"]`;
  - a `data-widget` module with `widgets[0].runtime.ability[].type: 2`.
- The widget must be created with `DataWidget({...})`, and **there must be exactly one call** per file.
- `ability.name` is a language tag (`en-US`, `ru-RU`); `appName` is shown in the system keyboard settings.
- Supporting two languages in one widget (`ability: [en-US, ru-RU]`) **must be verified by experiment** (Phase 0).
  If the system accepts only one `ability`, the second language still switches inside the keyboard.

### 3.3. Keyboard Widget limitations

- Drawing is limited to the screen bounds; the widget occupies the full screen.
- **Do not use** `SCROLL_LIST`, `VIEW_CONTAINER`, or similar scrolling/layered containers.
  Implement candidate and page scrolling manually: fixed slots + swipe gestures.
- **Do not** communicate with the companion service (`app-side`/phone) or use BLE.
- Therefore, **all dictionaries, predictions, and learning happen locally on the watch**. No cloud.

### 3.4. Screen

- The T-Rex 3 Pro comes in two sizes: **466×466 (44 mm)** and **480×480 (48 mm)**, both round.
- The device list lists it as Zepp OS 5.0, API_LEVEL 4.2.
  If the user says "Zepp OS 6", that is the firmware version; what matters is **API_LEVEL**.
- Round screen: corners are clipped. Keep all interactive elements inside a safe area and test on 466 and 480.
- Use `px()` and `designWidth` for dimensions, not magic pixel values.

### 3.5. System language

- `import { getLanguage } from '@zos/settings'` returns a **number**, not a string.
- Russian = `4`, English = `2`. Full table:
  https://docs.zepp.com/docs/reference/related-resources/language-list/
- "System" means: read `getLanguage()` when the keyboard opens/resumes;
  `4 → ru`, otherwise `en` (v1 supports only these two languages).

## 4. Planned repository structure

```
.
├── AGENTS.md
├── README.md
├── app.js
├── app.json
├── package.json
├── jsconfig.json
├── pages/
│   ├── index.js            # onboarding: enable/select keyboard, input test
│   ├── settings.js         # default language, reset learning, about
│   └── privacy.js          # privacy policy (local processing)
├── data-widget/
│   ├── index.js            # DataWidget: lifecycle, UI assembly
│   ├── index.r.layout.js   # layout (round screen), if zosLoader is used
│   ├── modules/
│   │   ├── keyboard-safe.js      # feature-detect wrapper around @zos/ui keyboard
│   │   ├── input-controller.js   # text, cursor, backspace, commit/cancel
│   │   ├── language.js           # resolveLanguage(), EN/RU state
│   │   ├── keymaps.js            # EN/RU T9, numbers, symbols, emoji
│   │   ├── keyboard-renderer.js  # rendering, candidate slots, tabs
│   │   ├── t9-engine.js          # candidate search, ranking, cache
│   │   ├── storage.js            # localStorage: settings, learned words
│   │   └── debug-overlay.js      # only when DEBUG
│   └── engine/
│       ├── dict-en.js            # GENERATED, do not edit by hand
│       └── dict-ru.js            # GENERATED, do not edit by hand
├── helpers/
│   └── log.js
├── tools/
│   └── build-dictionaries.mjs    # build compact dictionaries from sources
├── test/
│   ├── t9-engine.test.js
│   ├── language.test.js
│   └── keymaps.test.js
├── assets/
└── docs/
    ├── PROJECT_PLAN.md
    ├── DEVELOPMENT.md
    └── spikes/                   # on-device verification reports
```

The structure may change after `zeus create`, but keep the module boundaries:
**UI / input / language / engine / dictionaries / storage** must not be mixed in one file.

## 5. Commands

Run commands from the project root (PowerShell on Windows).

```powershell
# Install Zeus CLI (Node.js >= 14; Node 22 LTS recommended)
npm i @zeppos/zeus-cli -g

# Create the project (once; see docs/DEVELOPMENT.md for options)
zeus create t9-keyboard

# Develop in the simulator (requires a running Device Simulator)
zeus dev

# Build a preview and QR code for installing on the watch
zeus preview

# Build the ZAB package
zeus build

# Log in to a Zepp account (required for preview)
zeus login

# Check login/simulator status
zeus status

# Test pure logic
npm test
```

After scaffolding, add to `package.json`:

- `npm test` — Vitest (or equivalent) for `test/**`;
- `npm run dict:build` — dictionary generation;
- `npm run lint` / `npm run format` — ESLint + Prettier.

## 6. Code rules

- ES modules (`import`/`export`), syntax compatible with the QuickJS runtime in Zepp OS.
- Device code **must not** use Node.js APIs: `fs`, `path`, `process`, `Buffer`, etc.
  Node is used only in `tools/` and `test/`.
- All `keyboard.*` calls go **only** through `keyboard-safe.js`.
  Some firmware builds may lack methods; feature detection and fallbacks are required.
- Do not call `keyboard.setContentRect()` after the UI has been built unless necessary.
- Do not keep text "in the UI only": the source of truth is `keyboard.getTextContext()` plus our state;
  synchronize in `onResume` (as in the official T9 sample).
- All sizes and coordinates go through `px()`; never assume "the screen is always 480".
- All user-facing strings go through i18n (`en-US`, `ru-RU`), including settings and onboarding.
- No network requests and no telemetry.
- Do not log user-entered text in release builds.
- Comments should be meaningful, in English; documentation is in English.
- Formatting: 2 spaces, single quotes, semicolons, matching the official samples.

## 7. T9 and dictionary rules

- T9 letter mapping:
  - EN: `2 abc, 3 def, 4 ghi, 5 jkl, 6 mno, 7 pqrs, 8 tuv, 9 wxyz`.
  - RU: `2 абвг, 3 дежз, 4 ийкл, 5 мноп, 6 рсту, 7 фхцч, 8 шщъы, 9 ьэюя`; `ё` is searched as `е` (key 6).
- Normalization: lowercase; for RU, `ё → е` when building the sequence,
  but the candidate keeps its original spelling.
- Ranking: exact length matches first, then prefix continuations; frequency → length → alphabetical.
  User-learned words get a boost but do not fully displace high-frequency words.
- Dictionaries are generated by a script and **must not be edited by hand**.
  Each generated file's header must include the source, license, date, and script version.
- Check the license before adding a dictionary; it must be compatible with store distribution.
  Prefer MIT / Apache-2.0 / CC0 / public domain. Use CC BY-SA only after a legal review.
- Budgets (verify on the device): package ≤ 3 MB, cold widget start ≤ 700 ms,
  candidate refresh ≤ 150 ms, stable memory with 20k–50k words per language.

## 8. Testing

Minimum before a commit:

```powershell
npm test
zeus build
```

Required tests when changing logic:

- T9: sequence → expected candidates (including uppercase, `ё`, hyphens, apostrophes).
- Language: `system + getLanguage()=4 → ru`; `system + 2 → en`; explicit `en`/`ru`; unknown code → `en`.
- Keymaps: every EN/RU letter maps to exactly one digit; no dead keys.
- Input: backspace at start/middle/end; insertion in the middle; emoji (surrogate pairs) do not corrupt text.

UI change rules:

- Test on **466×466 and 480×480** (simulator plus at least one real device).
- Test empty input, long text (> 100 characters), and a cursor in the middle.
- Test the cycle: open keyboard → switch to the system keyboard → return (`onPause`/`onResume`).

## 9. Debugging

- Breakpoints are not supported. Logging is the primary tool.
- Device code:
  ```js
  import { log } from '@zos/utils';
  const logger = log.getLogger('t9');
  logger.log('...');
  ```
- View logs in the simulator Console or in Zepp App → Developer Mode → real-device logs.
- For input bugs, add a temporary debug overlay (sequence, candidates, cursor position,
  `isEnabled/isSelected`, timings). It is disabled in release builds by a flag.
- Do not "fix" a problem by disabling a feature. First reproduce it with the official T9 sample.
  If the official sample behaves the same way, it is a platform limitation; record it in `docs/spikes/`.

## 10. Release

Before publishing:

- `app.json`: `appId` matches the app in https://console.zepp.com/;
- `version.code` is incremented and `version.name` follows SemVer;
- `minVersion: "4.2"` and permissions are present;
- the name does not conflict with the official "T9 Keyboard" (check the store/console);
- icon and screenshots meet requirements (360×360 PNG, transparent background);
- a privacy policy exists: text is processed locally and is not collected or transmitted;
- the debug overlay and excessive logging are disabled;
- installation from the store has been tested, not only `zeus preview`.

## 11. Do not

- Do not replace the system keyboard by patching firmware; that is outside the Mini Program scope.
- Do not add network, BLE, or companion services for dictionaries/predictions.
- Do not use `SCROLL_LIST`/`VIEW_CONTAINER` in the widget.
- Do not store dictionaries as "just an array of strings" if they fail memory/startup budgets.
- Do not commit generated dictionaries without sources and licenses.
- Do not change `app.json` `appId` to the official or someone else's id.
- Do not promise in the store listing what the platform cannot do (e.g., "replaces the keyboard everywhere").

## 12. Open questions (ask the user)

- Final app name (the official "T9 Keyboard" name is already taken).
- Settings only inside the app, or also a page in the Zepp App (`setting/` + `app-side`).
- Target dictionary size and priority: prediction quality vs startup speed.
- Whether a QWERTY fallback mode is needed.
- Whether Ukrainian/other languages are planned after v1.
