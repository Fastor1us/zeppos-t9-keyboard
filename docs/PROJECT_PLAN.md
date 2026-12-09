# Project Plan: T9 Keyboard for Amazfit T-Rex 3 Pro

> **Status:** superseded by [`../AGENTS.md`](../AGENTS.md).
> Kept for historical context. If they conflict, `AGENTS.md` wins.
> In particular, dictionary sizes (20k/30k), the old layout, and the 466/480-only
> assumptions in this file are outdated: current requirements are 5–10k words,
> variant B layout (no arrows, no extra bottom row), and 466/480/390 support.

This document describes scope, architecture, phases, and acceptance criteria.
Practical steps (environment, simulator, watch installation, logs) are in `docs/DEVELOPMENT.md`.

---

## 1. Goal

Build a custom Zepp OS keyboard that replaces the inconvenient full-size input
on a small round screen with **T9 input**:

- English and Russian, switchable;
- word prediction and candidate selection;
- separate tabs: **letters, numbers, symbols, emoji**;
- default language setting: **System / English / Russian**;
- published in the Zepp Store.

### v1.0 outcome

The user installs the app from the store, enables the keyboard in system settings,
selects it via the globe key while typing, and can:

1. type in English or Russian using T9;
2. switch languages with one key;
3. enter numbers, symbols, and emoji from separate tabs;
4. set the default language in the app settings;
5. reply to notifications and use apps that invoke the system keyboard.

---

## 2. Platform facts and constraints

| Parameter | Value |
| --- | --- |
| Device | Amazfit T-Rex 3 Pro, 44 mm — 466×466, 48 mm — 480×480, round screen |
| API_LEVEL (per docs) | 4.2; custom keyboards require **≥ 4.2** |
| Project type | Zepp OS Mini Program (`app`) + `data-widget` (Keyboard Widget) |
| Widget entry point | `DataWidget({...})`, exactly one call per file |
| Permissions | `device:os.input.method`, `data:os.device.info` |
| Widget languages | `runtime.ability[]`, `type: 2`, `name: en-US` / `ru-RU` |
| Enabling | Watch Settings → Keyboard → enable the custom keyboard |
| Switching | Globe key in the system keyboard; long-press opens the keyboard list |
| Concurrent | Only **one** custom keyboard; **one** widget per `appId` |

### 2.1. What to understand before starting

1. **This is not a global system keyboard replacement.**
   The custom keyboard is invoked by the system: in notification replies (where supported)
   and in apps that open the system keyboard themselves (including our test screen).
   You cannot intercept input in any third-party app.

2. **The widget is isolated.**
   `SCROLL_LIST` and `VIEW_CONTAINER` are unavailable, and there is no phone/BLE communication.
   Therefore, dictionaries and predictions are local only and ship inside the package.

3. **The screen is round and small.**
   All layout must account for clipped corners, two resolutions (466/480), and large touch targets.

4. **About "Zepp OS 6".**
   The official device list still lists the T-Rex 3 Pro as Zepp OS 5.0 / API_LEVEL 4.2
   (the documentation may lag behind firmware). What matters is **API_LEVEL**, not the OS name.
   Checking it on the real watch is the first project step.

5. **The official "T9 Keyboard" app already exists in the store.**
   The project needs its own unique name and `appId`; do not present it as the official app.

---

## 3. Scope

### 3.1. Included in v1.0

- T9 3×4 keyboard for EN and RU.
- Language switching inside the keyboard plus a default language setting.
- Candidates with prediction, selection, and current-word replacement.
- Caps/Shift, auto-capitalization, backspace with repeat, space, Enter, cancel.
- Synchronization with the system input field (`getTextContext`) and cursor handling.
- Tabs: letters / numbers / symbols / emoji.
- Multitap fallback for words missing from the dictionary.
- Learning user words locally, with a reset option.
- Host app: onboarding (enable/select keyboard), input test, settings, privacy.
- Support for 466×466 and 480×480.
- Zepp Store publication with EN/RU listings.

### 3.2. Not included in v1.0 (candidates for v1.1+)

- QWERTY mode and swipe typing.
- Voice input.
- Chinese/Japanese/Korean, Ukrainian, and other languages.
- Cloud predictions and dictionary downloads (prohibited by widget limitations).
- Themes, custom colors, sounds.
- Settings page in the Zepp App (`setting/` + `app-side`).
- Syncing learned words across devices.
- Multiple widgets per `appId` (not supported by the platform yet).

---

## 4. UX specification

### 4.1. Keyboard screen

Full screen, top to bottom:

```
┌──────────────────────────────────────┐
│  Input field / text preview          │  ~30–35% of height
│  (cursor, long-text scrolling)       │
├──────────────────────────────────────┤
│  Candidates: [word1] [word2] [word3] │  ~10%
│  (3–5 slots + page indicator)        │
├──────────────────────────────────────┤
│  1     2ABC   3DEF                   │
│  4GHI  5JKL   6MNO                   │  3×4, large keys
│  7PQRS 8TUV   9WXYZ                  │
│        0␠                            │
├──────────────────────────────────────┤
│  ⇧  │ 123 │ 😊 │ 🌐 │ ⌫ │ ⏎          │  ~15%
└──────────────────────────────────────┘
```

Exact dimensions depend on 466/480 and are tuned in Phase 6.
Target: a touch target of at least ~56×56 px (in designWidth units), inset from the circle edge.

### 4.2. Keys and gestures

| Element | Action |
| --- | --- |
| Letter keys 2–9 | Append a digit to the T9 sequence, refresh candidates |
| `1` | Punctuation (`. , ? ! ' " -`); on RU also `ё` |
| `0` | Space; double-tap inserts period + space |
| `⇧` | First capital → all caps (Caps Lock) → lowercase |
| `⌫` | Delete a character; long-press repeats |
| `⏎` | Commit input (`keyboard.sendFnKey(keyboard.ENTER)`) |
| `🌐` | Switch EN/RU; long-press opens the system keyboard picker (`SWITCH`/`SELECT`) |
| `123` | Numbers and basic symbols tab |
| `😊` | Emoji tab |
| `ABC` | Back to letters |
| Candidate | Replace the current word with the selected one |
| Swipe over candidates | Next/previous candidate page |
| Swipe over the input field | Move the cursor (if stable enough) |
| Long-press a letter | Alternative characters (optional, v1.1) |

### 4.3. T9 behavior

Current-word state:

- `sequence` — digits typed for the current word;
- `capsMode` — `lower | first | upper | lock`;
- `candidates[]` — words sorted by relevance;
- `selectedIndex` — selected candidate;
- `pendingChar` — multitap character (when the user abandons T9).

Rules:

1. The first letter-key press starts a word; each subsequent press appends a digit.
2. Candidates refresh after a short debounce (~150–250 ms) to keep the UI responsive.
3. Candidates: exact-length matches first, then prefix continuations.
4. Space/punctuation/Enter **commit** the current word (selected candidate or multitap),
   then insert the separator.
5. Backspace first shortens `sequence`; when the sequence is empty, it deletes a character
   from the system text.
6. If there are no candidates for a sequence, multitap works:
   repeated presses of the same key cycle letters (timeout ~600 ms).
7. Auto-capitalization: at the start of the text and after `. ! ?` + space; Caps Lock makes everything uppercase.
8. The `🌐` key switches language: reset `sequence`, redraw keys, do not touch already-entered text.
9. Switching language must not "swallow" the current word: commit it first, then switch.

### 4.4. Layouts

**EN, letters:**

| Key | Letters |
| --- | --- |
| 2 | a b c |
| 3 | d e f |
| 4 | g h i |
| 5 | j k l |
| 6 | m n o |
| 7 | p q r s |
| 8 | t u v |
| 9 | w x y z |

**RU, letters:**

| Key | Letters |
| --- | --- |
| 2 | а б в г |
| 3 | д е ж з |
| 4 | и й к л |
| 5 | м н о п |
| 6 | р с т у |
| 7 | ф х ц ч |
| 8 | ш щ ъ ы |
| 9 | ь э ю я |

`ё` is entered with the `1` key (a separate button) or searched as `е`; candidates keep `ё`.

**Numbers:** `1 2 3 / 4 5 6 / 7 8 9 / . 0 ⌫`.
**Symbols:** 2–3 pages: basic punctuation, brackets/currencies, math/rare symbols.
**Emoji:** 3–4 pages of ~24 symbols each (smileys, gestures, hearts, animals/food), plus a "recent" row.

### 4.5. Settings

Host app screen:

```
Default language
  ◉ System
  ○ English
  ○ Russian

[ Reset learned words ]
[ About / Privacy ]
```

- The value is stored locally (`settings.v1.defaultLang`: `system | en | ru`).
- "System": `getLanguage() === 4 → ru`, otherwise `en`.
- Changes apply the next time the keyboard opens/resumes.
- The `🌐` switch changes the language **for the current session**; the default setting is unchanged.
  (Optional in v1.1: "remember last language".)

---

## 5. Architecture

```
┌────────────────────────────────────────────────────────────┐
│ Mini Program Host (app)                                    │
│  pages/index.js       onboarding: isEnabled / isSelected   │
│  pages/settings.js    default language, reset learning     │
│  pages/privacy.js     privacy policy                       │
│  Input test: createKeyboard({ inputType: JSKB })           │
└───────────────────────────┬────────────────────────────────┘
                            │ shared appId / storage
┌───────────────────────────▼────────────────────────────────┐
│ Keyboard Widget (data-widget)                              │
│  index.js          DataWidget: onInit/build/onResume       │
│  keyboard-renderer  screen, keys, candidates, tabs         │
│  input-controller   text, cursor, commit, backspace        │
│  language           resolveLanguage(), EN/RU              │
│  keymaps            T9/numbers/symbols/emoji               │
│  t9-engine          sequence → candidates                  │
│  storage            settings, learned words                │
│  keyboard-safe      feature-detect wrapper over @zos/ui    │
└───────────────────────────┬────────────────────────────────┘
                            │
                ┌───────────▼───────────┐
                │ dict-en.js / dict-ru.js│  generated by build script
                └───────────────────────┘
```

### 5.1. Data flow

1. `onInit`: load settings, resolve language, prepare the dictionary (lazily/in the background).
2. `build`: `setContentRect`, render the input field, candidates, and keyboard.
3. Key press → `input-controller` → update `sequence`/text → `t9-engine` → render candidates.
4. Candidate/space selection → `keyboard.inputText()` / `backspace()` → sync `getTextContext()`.
5. `onResume`: re-read system text, settings, and language; redraw without losing input.
6. `onPause`: stop timers, save learned words (debounced), do not lose state.

### 5.2. Module contracts

| Module | Input | Output | Does not |
| --- | --- | --- | --- |
| `keyboard-safe` | API calls | values/`undefined`, logs | draw UI |
| `input-controller` | key/gesture | text and state changes | search words |
| `t9-engine` | `sequence`, `lang`, `max` | array of words | touch UI/system input |
| `keymaps` | `lang`, `tab`, `page` | key grid | know about text |
| `language` | setting, `getLanguage()` | `en`/`ru` | store text |
| `storage` | key/value | data | contain business logic |
| `keyboard-renderer` | state | widgets | decide how input works |

Pure modules (`t9-engine`, `language`, `keymaps`) must run in Node and be covered by unit tests.

### 5.3. Storage

`localStorage` (or a file in the app sandbox if `localStorage` is unavailable to the widget — verify in Phase 0):

```js
// key: 't9.settings.v1'
{
  defaultLang: 'system',   // 'system' | 'en' | 'ru'
  haptics: true,
  learnedEnabled: true
}

// key: 't9.learned.v1'
{
  en: ['hello', 'meeting'],
  ru: ['привет', 'встреча']
}
```

Constraints:

- learned words: at most ~2000 per language, LRU eviction;
- reset from settings;
- never sent to the phone/server;
- on corrupted data, safely fall back to defaults.

### 5.4. Default language algorithm

```js
function resolveLanguage(setting, systemLangCode) {
  if (setting === 'en') return 'en';
  if (setting === 'ru') return 'ru';
  return systemLangCode === 4 ? 'ru' : 'en'; // 4 = ru-RU
}
```

- `systemLangCode` comes from `getLanguage()` in `onInit` and `onResume`.
- If the API is unavailable or fails, use `en`.
- If the system language is Ukrainian/Kazakh/etc., use `en` (v1 has only two languages).
- A system language change while the keyboard is open applies on the next `onResume`.

---

## 6. Dictionaries and the T9 engine

### 6.1. Sources

| Language | Candidates | Requirement |
| --- | --- | --- |
| EN | public frequency lists + morphology (SCOWL, wordfreq, MIT/Apache lists) | a license that permits commercial distribution |
| RU | frequency list of word forms (OpenCorpora/Wiktionary and similar) | check CC BY-SA; use a clean source if necessary |

Rule: **do not add a dictionary to the repository until its license is verified**.
Keep the script and source manifest in `tools/`, and license texts in `assets/licenses/`.

### 6.2. Build pipeline

`tools/build-dictionaries.mjs`:

1. reads source lists (`word<TAB>frequency`);
2. normalizes: lower-case, `ё→е` for the RU key, drops words with invalid characters;
3. deduplicates and sorts by frequency;
4. limits size (v1: ~20k EN, ~30k RU; adjust based on measurements);
5. builds a compact index:
   - an array of words in frequency order;
   - `seq → [wordId]` (or prefix buckets);
6. serializes to a compact format (not pretty JSON);
7. writes `data-widget/engine/dict-en.js` / `dict-ru.js` with a header: source, license, date, version;
8. prints stats: words, unique sequences, size, sanity examples.

### 6.3. Loading and performance

Options (choose based on Phase 0/3 measurements):

- A: a ready index in a JS module, parsed at startup;
- B: a compact string with lazy parsing by prefix;
- C: dictionary as an asset read via `@zos/fs` (if allowed and faster).

Target budgets:

| Metric | Target |
| --- | --- |
| Cold widget start | ≤ 700 ms |
| First keyboard render | ≤ 1 s |
| Candidate refresh | ≤ 150 ms |
| Memory with 30k words | stable, no growth after 1000 key presses |
| Package size | ≤ 3 MB (verify the limit in the console) |

### 6.4. Prediction quality

Metrics on a held-out set (200–500 words per language):

- top-1 accuracy (first candidate);
- top-5 recall (the target word is among five);
- search latency.

v1 targets: EN top-5 ≥ 85%, RU top-5 ≥ 75%.
If lower, grow the dictionary, add word forms, or improve ranking—do not "tune" the tests.

---

## 7. Development phases

Estimates are for one developer, full-time. Part-time: multiply by 1.5–2.

### Phase 0. Feasibility check (2–4 days)

**Goal:** verify that the platform and device support everything planned before writing the product.

Tasks:

- [ ] Install Node.js 22 LTS and Zeus CLI.
- [ ] Enable Developer Mode in Zepp App and check the watch API_LEVEL (`getSystemInfo().minAPI`).
- [ ] Build and install the official `application/4.2/t9-keyboard` sample via `zeus preview`.
- [ ] Enable it as a keyboard, select it via the globe, and type in a notification reply.
- [ ] Verify that `DataWidget` opens on the T-Rex 3 Pro (44/48 mm).
- [ ] Verify `localStorage` read/write from both the widget and the app page (shared access).
- [ ] Verify Cyrillic in `TEXT` widgets (font, sizes, clipping).
- [ ] Verify emoji insertion via `keyboard.inputText` and their rendering in the preview.
- [ ] Verify `getLanguage()` from `@zos/settings` inside the widget (code 2/4).
- [ ] Verify `keyboard.setContentRect`, `getTextContext`, `inputText`, `backspace`, `sendFnKey`.
- [ ] Verify the `ability: [en-US, ru-RU]` config in one widget: does the keyboard appear
      under both system English and Russian, and does installation still work?
- [ ] Measure `build` time and the first candidate search on the real watch.
- [ ] Record results and limitations in `docs/spikes/phase0.md`.

**Done when:** there is a "works / does not work / needs a workaround" list,
and no critical feature is left unverified.

**Stop factors:** API_LEVEL < 4.2; the widget does not launch; the keyboard cannot be enabled;
`localStorage` is unavailable with no alternative; emoji/Cyrillic do not render and there is no acceptable fallback.

---

### Phase 1. Project scaffold (1–2 days)

Tasks:

- [ ] `zeus create` (Empty, APP, no app-side/setting, target platforms — T-Rex 3 Pro).
- [ ] Initialize git and `.gitignore` (`node_modules/`, `dist/`, `.zeus/`), first commit.
- [ ] Register the app at https://console.zepp.com/, get the `appId`, put it in `app.json`.
- [ ] Configure `app.json`: permissions, `minVersion: "4.2"`, `data-widget`, EN/RU i18n, 466/480 targets.
- [ ] Create the folder structure from `AGENTS.md`.
- [ ] Add a linter/formatter and Vitest; `npm test` on an empty test.
- [ ] Add `keyboard-safe.js` with feature detection and logging.
- [ ] Add `helpers/log.js`, theme constants, `px()` helpers.
- [ ] Build an "empty" widget: background, input field, one button, `DataWidget` lifecycle.
- [ ] Build placeholder pages: onboarding, settings, privacy.
- [ ] Verify installation on the watch and presence in the keyboard list.

**Done when:** the app installs, the widget can be enabled in system settings,
it opens and draws the screen; `zeus build` passes; tests run.

---

### Phase 2. Input core (3–5 days)

Tasks:

- [ ] `input-controller`: text, cursor, insertion, deletion, space, Enter, cancel.
- [ ] Sync with `getTextContext()` at startup and in `onResume`.
- [ ] `setContentRect` (per docs) plus a custom text preview with a cursor;
      the official T9 sample draws its own field and does not call `setContentRect` — verify what the firmware needs.
- [ ] Character-width cache (font atlas) for cursor positioning and long-text truncation;
      handle emoji separately (surrogate pairs and glyph width).
- [ ] Show the current T9 sequence via `keyboard.inputBuffer()`/`clearBuffer()`
      (as in the official sample) or in the custom preview.
- [ ] EN 3×4 keyboard with letters in multitap mode (the T9 engine is still a stub).
- [ ] Caps/Shift, auto-capitalization, double-space → period.
- [ ] Backspace with repeat on long press.
- [ ] Test screen in the app: `createKeyboard({ inputType: inputType.JSKB })`.
- [ ] Handle `onPause`/`onResume`, clear timers in `onDestroy`.
- [ ] Basic unit tests for input and cursor.

**Done when:** you can type "hello world", send a notification reply,
collapse/expand the keyboard—no text is lost and the cursor stays in place.

---

### Phase 3. T9 engine and English dictionary (4–6 days)

Tasks:

- [ ] `tools/build-dictionaries.mjs` v1: 20k EN words, frequencies, compact index.
- [ ] `t9-engine`: sequence → candidates, prefix search, ranking, cache, cancel stale requests.
- [ ] Debounce candidate updates; limit to 5–9 candidates.
- [ ] Candidate UI: 3–5 slots, swipe paging, page indicator.
- [ ] Selecting a candidate replaces the current word without text "flicker".
- [ ] Multitap fallback and reset timeout.
- [ ] Local learning: selected words get a higher weight.
- [ ] Unit tests: `43556 → hello/help`, caps, apostrophes, hyphens, empty sequence.
- [ ] Benchmark: cold start, search, memory.

**Done when:** EN T9 typing works in a real notification reply;
top-5 on the test set ≥ 85%; candidate latency within budget.

---

### Phase 4. Russian language and language settings (4–6 days)

Tasks:

- [ ] RU layout and keymap; `ё → е` normalization.
- [ ] RU dictionary of 30k word forms; tests for `привет`, `встреча`, `ёлка`, `съесть`.
- [ ] `language.js`: `resolveLanguage(setting, getLanguage())`.
- [ ] Settings page: 3 options, saving, selected-state indicator.
- [ ] Widget reads settings in `onInit`/`onResume`; fallback on error.
- [ ] `🌐` key: EN/RU switching, key redraw, sequence reset.
- [ ] App page i18n (EN/RU).
- [ ] Tests: all combinations of setting and system language.
- [ ] Verify: a system language change applies the next time the keyboard opens.

**Done when:** both layouts work; the setting survives a restart;
"System" correctly reacts to `getLanguage() = 2/4`.

---

### Phase 5. Numbers, symbols, emoji (3–5 days)

Tasks:

- [ ] Numbers tab; basic arithmetic/punctuation.
- [ ] Symbols tab: 2–3 pages, swipe, return to letters.
- [ ] Emoji tab: 3–4 pages, categories, recent row.
- [ ] Emoji insertion via `keyboard.inputText`, correct current-word commit.
- [ ] Surrogate-pair handling: backspace and cursor must not split an emoji.
- [ ] Fallback if emoji do not render: do not show "tofu" in the preview; limit the set.
- [ ] Tests for inserting/deleting emoji and digits in the middle of text.

**Done when:** all four tabs are available; numbers/symbols/emoji are inserted
into a notification reply; text is not corrupted.

---

### Phase 6. UX, adaptation, polish (3–5 days)

Tasks:

- [ ] Precise layout for 466×466 and 480×480, safe area inside the circle.
- [ ] Large touch targets, spacing, readability, contrast.
- [ ] Haptic feedback (if the API is available), without being intrusive.
- [ ] Press/candidate animations—minimal, no frame drops.
- [ ] Long-press `🌐` → system keyboard picker.
- [ ] Swipe over candidates and (optionally) over the input field to move the cursor.
- [ ] Empty states: no candidates, no text, no emoji.
- [ ] Profiling and optimization: timers, redraws, caching.

**Done when:** comfortable on both sizes; no clipped keys;
typing does not "stall"; perceived speed is comparable to the system keyboard.

---

### Phase 7. Host app and onboarding (2–4 days)

Tasks:

- [ ] `keyboard.isEnabled()` → if disabled, show instructions + `gotoSettings()`.
- [ ] `keyboard.isSelected()` → if not selected, show instructions + input test.
- [ ] Feature detection: if methods are missing (older firmware), always show instructions.
- [ ] Test field: `createKeyboard({ inputType: JSKB })`.
- [ ] Settings: default language, reset learning, about.
- [ ] Privacy: text is processed locally and is not transmitted.
- [ ] Screenshots/illustrations for the steps (2 steps: enable, select).
- [ ] Verify the full new-user path.

**Done when:** a new user can go from installation to typing in ≤ 2 minutes,
and the instructions match the actual firmware UI.

---

### Phase 8. QA and stabilization (4–6 days)

Tasks:

- [ ] Run the test matrix (section 8).
- [ ] Test both sizes, both layouts, all tabs.
- [ ] Test long text, cursor in the middle, empty input, and re-entry.
- [ ] 24-hour soak: open/close, keyboard switching, memory.
- [ ] Error handling: missing dictionary, corrupted storage, missing API.
- [ ] Remove excessive logs; enable the debug overlay only behind a flag.
- [ ] Beta with 3–5 real users via `zeus preview`.
- [ ] Fix P0/P1 issues and record known limitations.

**Done when:** no P0/P1 issues; the release checklist passes; there is a signed `docs/QA_REPORT.md`.

---

### Phase 9. Zepp Store publication (2–4 days + review)

Tasks:

- [ ] Verify the name is unique (the official "T9 Keyboard" name is taken).
- [ ] Icon 240×240 PNG, transparent background; screenshots 360×360, 3+.
- [ ] EN/RU listing: name, short and full description, what's new.
- [ ] Privacy policy: local processing, no collection/transmission.
- [ ] Declare permissions and the absence of SDK/network.
- [ ] `appId` in the package = `appId` in the console; version and `version.code` are correct.
- [ ] `zeus build`, upload the ZAB, submit for review.
- [ ] After approval: install from the store, verify onboarding and typing.
- [ ] Set up the update process (Version Upgrade, changelog).

**Done when:** the app is published and installs from the store;
a version update does not break user settings.

---

## 8. Test matrix

| Category | Checks |
| --- | --- |
| Devices | 466×466, 480×480 (simulator + at least one real device) |
| Languages | system EN, system RU; setting `system`/`en`/`ru`; `🌐` switching |
| Input | empty, short text, > 100 characters, cursor at start/middle/end |
| T9 | exact match, prefix, no candidates, uppercase, `ё`, apostrophe, hyphen |
| Tabs | numbers, symbols (all pages), emoji (all pages), return to letters |
| Keys | Shift/Caps, backspace (tap/long-press), space, double space, Enter, cancel |
| Lifecycle | `onInit`/`build`/`onPause`/`onResume`/`onDestroy`, switching to the system keyboard and back |
| Contexts | notification reply, in-app test field, re-entry |
| Errors | missing API, missing dictionary, corrupted settings, low memory |
| Performance | cold start, candidate latency, memory after 1000 key presses |
| Regression | after each phase—a smoke set of 10 scenarios |

---

## 9. Risks and mitigations

| # | Risk | Probability | Impact | Verification | Mitigation |
| --- | --- | --- | --- | --- | --- |
| 1 | Watch API_LEVEL is below 4.2 | low | blocker | Phase 0, Device info | stop and discuss with the user |
| 2 | Two `ability` entries in one widget are unsupported | medium | high | Phase 0 | one `ability` + internal switching; ask the community |
| 3 | `localStorage` is not shared between pages and the widget | medium | medium | Phase 0 | sandbox file / settings inside the widget |
| 4 | Emoji do not render in the preview | medium | medium | Phase 0/5 | limit the set, hide unsupported ones, do not break input |
| 5 | The dictionary does not fit memory or slows startup | high | high | Phase 3 | compact index, 10–30k words, lazy loading |
| 6 | Poor RU prediction quality | medium | high | Phase 4 | word forms, frequencies, learning, a test set |
| 7 | The round screen clips keys | medium | medium | Phase 6 | safe area, two sizes, manual review |
| 8 | `SCROLL_LIST` cannot be used | high | medium | Phase 3/5 | fixed slots + swipes |
| 9 | The name conflicts with the official T9 | high | medium | Phase 9 | unique name, check the store |
| 10 | Store review rejects privacy/description | medium | medium | Phase 9 | honest text, policy, screenshots |
| 11 | Text loss on pause/resume | medium | high | Phase 2/8 | `getTextContext` sync, lifecycle tests |
| 12 | Schedule | high | medium | weekly | MVP priority, move features to v1.1 |

---

## 10. Timeline

| Week | Content |
| --- | --- |
| 1 | Phase 0 + Phase 1: platform check, scaffold, watch installation |
| 2–3 | Phase 2 + Phase 3: input, EN T9, candidates, dictionary |
| 4 | Phase 4: RU, language settings, i18n |
| 5 | Phase 5 + start of Phase 6: tabs, adaptation, polish |
| 6 | Phase 6 + Phase 7: UX, onboarding, test field |
| 7 | Phase 8: QA, beta, fixes |
| 8 | Phase 9: publication + review (1–5 business days) |

Estimate: **6–8 weeks full-time**. Part-time: 10–14 weeks.
The most likely slippage is dictionaries and RU prediction quality (Phase 3–4).

---

## 11. Definition of Done for v1.0

- [ ] Installs from the Zepp Store on the T-Rex 3 Pro (44 and 48 mm).
- [ ] Can be enabled and selected following the official instructions; a newcomer completes onboarding.
- [ ] EN and RU T9 work; switching does not lose text.
- [ ] The default language setting (`system`/`en`/`ru`) persists and applies.
- [ ] Numbers, symbols, and emoji are available and inserted without corrupting text.
- [ ] Candidates: top-5 EN ≥ 85%, RU ≥ 75% on the test set.
- [ ] Cold start ≤ 700 ms, candidates ≤ 150 ms, memory stable.
- [ ] No P0/P1 issues; clean release logs; debug overlay disabled.
- [ ] Privacy policy published; no false claims in the description.
- [ ] `CHANGELOG.md` and update instructions exist.

---

## 12. Open decisions

Agree on these before Phase 1:

1. **App name.** Options: `T9 Keys`, `T9 Typing`, `T9 Multilingual`, `Amazfit T9`.
   Check availability in the console/store.
2. **Where settings live.** Recommendation: inside the app (guaranteed to work).
   A Zepp App settings page is optional in v1.1.
3. **Dictionary size.** Recommendation: 20k EN / 30k RU in v1.0, then adjust based on measurements.
4. **Remember the last language.** Currently: `🌐` applies to the session; the default is restored on new input.
   If different behavior is needed, add an option.
5. **QWERTY fallback.** Not in v1.0; decide whether it is needed at all.
6. **Paid features.** If planned, account for them now (but no network or accounts in v1).
