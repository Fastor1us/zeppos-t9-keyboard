# Development, Debugging, and Installing on the Watch

Practical guide for the T9 keyboard project (Amazfit T-Rex 3 Pro).
Requirements and phases — `../AGENTS.md`; architecture — `ARCHITECTURE.md`.

---

## 1. Environment

| Component | Requirement |
| --- | --- |
| OS | Windows 10/11 (PowerShell) |
| Node.js | 22 LTS (≥ 14 required by Zeus) |
| Zeus CLI | `npm i @zeppos/zeus-cli -g` |
| Zepp OS Simulator | separate app + watch model |
| Phone | Zepp App, watch paired |
| Watch | Amazfit T-Rex 3 Pro, API_LEVEL ≥ 4.2 |
| Account | Zepp (`zeus login`) + developer account in Console |

Check: `node -v`, `npm -v`, `zeus -v`. If `zeus` is not found, check
`npm config get prefix` and add it to `PATH`.

---

## 2. Creating the project

```powershell
zeus create t9-keyboard
```

Wizard: template `Empty`, type `APP`, no app-side component for typing
(no Settings App in v1 — companion-side settings are blocked-by-platform for
keyboard widgets, see `../AGENTS.md` 3.6 and `../docs/FUTURE.md` §6; platforms —
T-Rex 3 Pro (round 466/480) + square 390.

Move the contents into the repository root. Do not commit `node_modules/` or
`dist/`.

### 2.1. Registering the app

1. https://console.zepp.com/ → create app **T9 Multi Keyboard**
   (`t9-multi-keyboard`), copy the numeric `appId`.
2. Put it into `app.json → app.appId`. Do **not** reuse `1095465` from the
   official sample; placeholder `1000000` is fine until `zeus preview` (Q11:
   id does not block code start; rename later if needed).

### 2.2. Required `app.json` fields

```json
{
  "configVersion": "v3",
  "app": {
    "appId": 1000000,
    "appName": "T9 Multi Keyboard",
    "appType": "app",
    "version": { "code": 1, "name": "0.1.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "T9 multi-language keyboard for Amazfit watches (EN/RU in v1.0.0)"
  },
  "permissions": ["device:os.input.method", "data:os.device.info"],
  "runtime": { "apiVersion": { "compatible": "4.0", "target": "4.0", "minVersion": "4.2" } },
  "targets": {
    "default": {
      "module": {
        "page": { "pages": ["pages/index", "pages/settings", "pages/privacy", "data-widget/index"] },
        "data-widget": {
          "widgets": [{
            "name": "T9 Multi Keyboard",
            "path": "data-widget/index",
            "icon": "icon.png",
            "runtime": { "ability": [
              { "name": "en-US", "type": 2, "subType": [] },
              { "name": "ru-RU", "type": 2, "subType": [] }
            ] }
          }]
        }
      },
      "platforms": [
        { "st": "r", "sr": "w480" },
        { "st": "r", "sr": "w466" },
        { "st": "s", "sr": "w390" }
      ],
      "designWidth": 480
    }
  },
  "i18n": {
    "en-US": { "appName": "T9 Multi Keyboard" },
    "ru-RU": { "appName": "T9 Multi Клавиатура" }
  },
  "defaultLanguage": "en-US"
}
```

- `appId: 1000000` — placeholder; replace with the one from the console.
- `data-widget/index` stays in `pages` so the file is packaged; it never
  launches as a page.
- `minVersion: "4.2"` is mandatory; `widgets` — exactly one entry.
- Two `ability[]` languages — verify on the device (Phase 0); if only one is
  accepted, keep `en-US` and switch RU inside the keyboard.
- `platforms` with `st`/`sr` is the documented form; the official sample uses
  `dw`. Verify against your CLI version; if 466 scales wrong, use two targets
  with different `designWidth`.

---

## 3. Simulator

1. Download: https://docs.zepp.com/docs/guides/tools/simulator/download/
2. Install the **Tap-Windows** adapter, rename it to `tun`, configure IPv4 per
   https://docs.zepp.com/docs/guides/tools/simulator/setup/
3. Start the simulator, download a watch model (T-Rex 3 Pro or the closest
   round 480/466), open it.
4. Run `zeus dev` — rebuilds on changes; logs in the simulator **Console**;
   hardware buttons are emulated by `Home`, `End`, `Enter`, `Delete`, arrows.
5. `zeus status` — check the connection.

---

## 4. Installing on a real watch

1. **Developer Mode** in Zepp App: Profile → Settings → About → tap the Zepp
   icon 7 times (or Profile → Settings → Developer Mode).
2. `zeus login` — the same account as in the Zepp App.
3. `zeus preview` → pick a target → QR code.
4. Zepp App → Profile → Developer Mode → **Scan** → scan the QR; keep the вход
   near the watch with Bluetooth on.
5. Enable the keyboard: watch **Settings → Keyboard** → enable (only one custom
   keyboard at a time) → open any input field → tap **globe** → select it.
   Long-press globe opens the keyboard list.

If the keyboard is missing from the list: check API_LEVEL ≥ 4.2, `data-widget`
installed, `app.json` (minVersion, permissions, widgets), reinstall the preview
after config changes.

### In-app test

```js
import { createKeyboard, inputType, deleteKeyboard } from '@zos/ui';

createKeyboard({
  inputType: inputType.JSKB,
  text: '',
  onComplete: (_, result) => { console.log('input:', result.data); deleteKeyboard(); },
  onCancel: () => { deleteKeyboard(); }
});
```

---

## 5. Debugging

**No breakpoints** — logs, on-screen hints, unit tests, bisection.

### Logs

```js
import { log } from '@zos/utils';
const logger = log.getLogger('t9');
logger.log('build start');
```

- Simulator: **Console** window. Watch: Zepp App → Developer Mode → app →
  log screen.
- Never log user-entered text in release; log events and metrics; use levels;
  measure timings with `Date.now()`.

### Debug overlay

A widget layer behind a `DEBUG` flag: `lang`, `seq`, `cand`, `cursor`,
`isEnabled/isSelected`, timings, dictionary version/word count, last error.
Disabled in release.

### Unit tests off the watch

Keep UI-free logic as pure functions (`t9-engine`, `language`, `keymaps`,
input operations) and run `npm test`:

```js
expect(t9.search('43556', 'en')).toContain('hello');
expect(t9.search('564236', 'ru')).toContain('привет');
expect(resolveLanguage('system', 4)).toBe('ru');
expect(resolveLanguage('system', 2)).toBe('en');
```

### T9 debugging

1. Test the pure engine in Node on a word corpus first.
2. On the device, watch the overlay: sequence, candidate count, search ms.
3. No candidates → check normalization (`ё`, case, apostrophes), the word in
   the dictionary source, index loaded (`dict loaded: N words`).
4. Wrong candidates → frequencies, learned-word boost, sequence length.
5. Slow → measure `getSuggestions`, shrink the dictionary, enable cache, check
   the index is not rebuilt on every open.

### Common input/lifecycle issues

| Symptom | What to check |
| --- | --- |
| Text does not appear | field is our own `TEXT`; `keyboard.inputText` available; focus |
| Text duplicated | double sync of `getTextContext` + local state |
| Text lost on return | `onResume` must re-read the context |
| Cursor jumps | position recalculation; surrogate pairs |
| Dead after pause | timers not cleared/restored |
| Emoji = square | font lacks the glyph; limit the set |
| Settings not applied | re-read settings in `onResume` |

Rule: **system text is the source of truth** (`getTextContext`).
If a bug reproduces with the official sample, it is a platform limitation —
record it in `docs/spikes/`.

---

## 6. Build and publishing

```powershell
zeus build   # → dist/*.zab
```

Before uploading: `appId` matches the console; `version.code` incremented;
`minVersion 4.2` + permissions; debug overlay off; tested on 466/480/390;
settings work from the v1.0.0 entries (overlay, watch page — вход Settings App is
blocked-by-platform for keyboard widgets, see AGENTS 3.6 / FUTURE §6);
app UI follows the system language; dictionaries 5–10k with licenses; the full
path install → enable → select → type verified; `CHANGELOG.md` updated.

Publishing (https://console.zepp.com/ → your app → Submit): country, category,
devices, version, languages; icon 240×240 PNG (transparent), screenshots
360×360 (3+); privacy policy (local processing, no collection); declare
permissions, no SDK/network; review usually takes 1–5 business days; after
approval verify installation **from the store**.

Guide: https://docs.zepp.com/docs/guides/workout-extension/distribute/
The official **T9 Keyboard** exists — the name must be unique, the description
honest.

---

## 7. Useful links

- Docs: https://docs.zepp.com/docs/intro/ · keyboard guide:
  https://docs.zepp.com/docs/guides/keyboard/intro/ · keyboard API:
  https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/keyboard/ ·
  app.json: https://docs.zepp.com/docs/reference/app-json/ · language codes:
  https://docs.zepp.com/docs/reference/related-resources/language-list/ ·
  storage: https://docs.zepp.com/docs/guides/best-practice/persistence-storage/
- Console: https://console.zepp.com/
- Samples: https://github.com/zepp-health/zeppos-samples (official T9:
  `application/4.2/t9-keyboard`)
- Community: https://github.com/orgs/zepp-health/discussions,
  Discord https://t.zepp.com/t/b6e70

---

## 8. First-day checklist

1. [ ] Install Node.js 22 LTS and Zeus CLI.
2. [ ] Enable Developer Mode in the Zepp App; check API_LEVEL.
3. [ ] Start the simulator, download the T-Rex 3 Pro model (or closest).
4. [ ] Build the official T9 sample, install via `zeus preview`.
5. [ ] Enable it as a keyboard, type a notification reply.
6. [ ] Record results in `docs/spikes/phase0.md`.
7. [ ] Only then create your own project.

---

## 9. Common mistakes

| Problem | Cause / fix |
| --- | --- |
| `zeus: command not found` | PATH to npm global; restart terminal |
| Simulator does not connect | `tun` adapter not configured |
| QR does not scan | no `zeus login`; Developer Mode off; watch not paired |
| Keyboard not in the list | API_LEVEL < 4.2; not enabled; bad `data-widget` |
| Widget is blank | error in `build`; check logs |
| Cyrillic/emoji broken | font limitation; test on the device, limit the set |
| Text lost | sync `getTextContext` in `onResume` |
| Settings not applied | re-read settings in `onResume` |
| Package does not build | check `app.json`, `pages`/`data-widget` paths |
