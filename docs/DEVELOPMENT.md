# Development, Debugging, and Installing on the Watch

A practical guide for the T9 keyboard project for Amazfit T-Rex 3 Pro.
The plan and phases are in `docs/PROJECT_PLAN.md`; the rules for agents are in `AGENTS.md`.

---

## 1. What you need

| Component | Requirement |
| --- | --- |
| OS | Windows 10/11 (this project uses PowerShell) |
| Node.js | 22 LTS (Zeus CLI requires ≥ 14; try 20 LTS if you hit issues) |
| npm | ships with Node.js |
| Zeus CLI | `@zeppos/zeus-cli` |
| Zepp OS Simulator | separate application + a watch model |
| Phone | Zepp App, watch paired |
| Watch | Amazfit T-Rex 3 Pro, API_LEVEL ≥ 4.2 |
| Account | Zepp (for `zeus login` / preview) + a developer account in Console |

Check the environment:

```powershell
node -v
npm -v
zeus -v
```

Install the CLI:

```powershell
npm i @zeppos/zeus-cli -g
```

If PowerShell cannot find `zeus`, check `npm config get prefix` and add it to `PATH`,
or restart the terminal.

---

## 2. Creating the project

```powershell
cd C:\Users\Admin\Documents
zeus create t9-keyboard
```

Wizard answers (recommended):

| Question | Answer |
| --- | --- |
| Template | `Empty` |
| Application type | `APP` |
| Contains app-side component? | `No` (not needed for v1.0) |
| Contains settings component? | `No` (settings live inside the app + keyboard overlay) |
| Platforms | T-Rex 3 Pro (round 466/480) + square 390; refine later in `app.json` |

After scaffolding, move the contents into the root of this repository (or create the project
directly here if the folder is empty). Do not commit `node_modules/` or `dist/`.

### 2.1. Registering the app

1. Open https://console.zepp.com/.
2. Create an app named **T9 RU-EN Keyboard** (project `t9-ru-en-keyboard`) and copy its
   numeric `appId`.
3. Put the `appId` into `app.json` — it must match the console when you publish.
4. Do not reuse the official T9 sample's `appId` (`1095465`) or invent a number.

### 2.2. Required `app.json` fields

Reference (structure follows the official T9 sample, values are your own):

```json
{
  "configVersion": "v3",
  "app": {
    "appId": 1000000,
    "appName": "T9 RU-EN Keyboard",
    "appType": "app",
    "version": { "code": 1, "name": "0.1.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "T9 RU-EN keyboard for Amazfit watches"
  },
  "permissions": ["device:os.input.method", "data:os.device.info"],
  "runtime": {
    "apiVersion": {
      "compatible": "4.0",
      "target": "4.0",
      "minVersion": "4.2"
    }
  },
  "targets": {
    "default": {
      "module": {
        "page": { "pages": ["pages/index", "pages/settings", "pages/privacy", "data-widget/index"] },
        "data-widget": {
          "widgets": [{
            "name": "T9 RU-EN",
            "path": "data-widget/index",
            "icon": "icon.png",
            "runtime": {
              "ability": [
                { "name": "en-US", "type": 2, "subType": [] },
                { "name": "ru-RU", "type": 2, "subType": [] }
              ]
            }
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
    "en-US": { "appName": "T9 RU-EN Keyboard" },
    "ru-RU": { "appName": "T9 RU-EN Клавиатура" }
  },
  "defaultLanguage": "en-US"
}
```

Important:

- `appId: 1000000` is a **placeholder**; replace it with your own from the console.
- `data-widget/index` is listed in `pages`, as in the official T9 sample: this guarantees the file
  ends up in the package. `pages/index` opens first, so the widget never launches as a page.
- `minVersion: "4.2"` — without it the custom keyboard will not work.
- `widgets` — at most **one** entry.
- `ability[]` with two languages — **verify on the device** (Phase 0). If the firmware accepts
  only one entry, keep `en-US` and switch RU inside the keyboard.
- `platforms` with `st`/`sr` is the documented form; the official T9 sample uses `dw`.
  Check against your CLI/simulator version. If 466 scales incorrectly, create two targets with
  different `designWidth`. The official sample supports square 390 (`st:"s", dw:390`,
  `index.s.layout.js`, `assets/default.s`); we keep it too.

---

## 3. Simulator

### 3.1. Installation

1. Download Zepp OS Simulator:
   https://docs.zepp.com/docs/guides/tools/simulator/download/
2. Install the **Tap-Windows** virtual network adapter (needed for CLI ↔ simulator communication).
3. Rename the adapter to `tun`.
4. Configure the adapter's IPv4 settings per the official instructions (values shown in the screenshots):
   https://docs.zepp.com/docs/guides/tools/simulator/setup/
5. Start the simulator and download the watch model in "Device Simulator → Download manager".
6. Pick a model (T-Rex 3 Pro if available; otherwise the closest round 480/466 model) and open it.

### 3.2. Running the project

```powershell
cd C:\Users\Admin\Documents\amazfit-custom-software
zeus dev
```

- The CLI connects to the running simulator.
- On code changes the project rebuilds and restarts.
- Logs appear in the simulator's **Console** window.
- Physical watch buttons are emulated with the keyboard: `Home`, `End`, `Enter`, `Delete`, arrows.

Check that the simulator sees the project:

```powershell
zeus status
```

---

## 4. Installing on a real watch

### 4.1. Enable Developer Mode in the Zepp App

Two paths (depending on the app version):

- **Profile → Settings → About** → tap the Zepp icon **7 times** in a row until a dialog appears.
- Or **Profile → Settings** → find "Developer Mode".

Once enabled, a developer section appears in the profile.

### 4.2. Sign in to your account

```powershell
zeus login
```

A window/link for signing in opens. Use the same account as in the Zepp App.

### 4.3. Build a preview and install

```powershell
zeus preview
```

Pick a target (your watch size) and wait for the QR code in the terminal.

Then:

1. Open Zepp App → **Profile → Bound Devices** (or the developer section).
2. Scroll down → **Developer Mode** → **Scan**.
3. Scan the QR code from the terminal.
4. Wait for the installation to finish. The phone must be near the watch and Bluetooth must be on.

Alternative: `zeus build` → `dist/*.zab`; installing on the watch still requires preview/console,
but the file can be uploaded in the Console.

### 4.4. Enabling and selecting the keyboard

1. On the watch: **Settings → Keyboard** (Settings → Preferences → Keyboard).
2. Enable the installed keyboard. Only one custom keyboard can be enabled at a time.
3. Open any input field (a notification reply or the test field in our app).
4. Tap the **globe** icon → choose the keyboard.
5. Long-pressing the globe opens the keyboard list.

If the keyboard is missing from the list:

- check API_LEVEL (below 4.2 it will not appear);
- make sure a `data-widget` was installed, not just the pages;
- check `app.json` (`minVersion`, `permissions`, `widgets`);
- reinstall the preview after changing the config.

### 4.5. In-app test

Add a "Try input" button to the host app:

```js
import { createKeyboard, inputType, deleteKeyboard } from '@zos/ui';

createKeyboard({
  inputType: inputType.JSKB,
  text: '',
  onComplete: (_, result) => {
    console.log('input:', result.data);
    deleteKeyboard();
  },
  onCancel: () => {
    deleteKeyboard();
  }
});
```

This opens the system keyboard, which already uses the selected custom keyboard — handy for
debugging without sending notifications.

---

## 5. Debugging

### 5.1. The main limitation

**There are no breakpoints.** Debugging means logs, on-screen hints, unit tests, and bisection.
Design the code so business logic can be tested off the watch.

### 5.2. Logs on the device

```js
import { log } from '@zos/utils';

const logger = log.getLogger('t9');
logger.log('build start');
logger.warn('no dictionary candidate');
logger.error('keyboard API missing');
```

- In the simulator: the **Console** window.
- On a real watch: Zepp App → Developer Mode → mini program icon → log screen →
  the log-collection button → trigger the input → come back and read.
- "Settings App" logs may be unavailable on a real device — that is expected.

Rules:

- never log user-entered text in release builds;
- log events and metrics (`seq length`, `candidates count`, `ms`), not content;
- use levels (`log/warn/error`) so you can filter;
- measure timings in critical places: `Date.now()` before/after.

### 5.3. Screenshots and bridge

- **Screenshot** in the Zepp App (Developer Mode) — a capture of the watch screen.
- **Bridge mode**: `zeus bridge` + the Bridge button in the Zepp App.
  Details: https://docs.zepp.com/docs/guides/faq/developer-bridge-mode/
- Bridge is useful when you need to observe behavior without constant reinstalls.

### 5.4. Debug overlay (recommended)

Add a layer to the widget that is enabled by a `DEBUG` flag:

```
lang: en | seq: 43556 | cand: 5 | cursor: 12/18 | api: ok | build: 420ms | last: 38ms
```

Plus:

- `keyboard.isEnabled()` / `isSelected()`;
- which methods exist via `keyboard-safe.hasMethod(...)`;
- the last error from `try/catch`;
- dictionary version and word count.

In release builds the overlay is disabled and text is not logged.

### 5.5. Unit tests off the watch

Keep everything that does not draw UI as pure functions:

- `t9-engine`: `sequence + lang → candidates`;
- `language`: `resolveLanguage(setting, systemCode)`;
- `keymaps`: letter → digit, grid generation;
- `input-controller`: text and cursor operations (without `keyboard.*`).

```powershell
npm test
npm run test:watch
```

Minimal tests:

```js
// EN
expect(t9.search('43556', 'en')).toContain('hello');
expect(t9.search('4357', 'en')).toContain('help');

// RU
expect(t9.search('564236', 'ru')).toContain('привет');

// Language
expect(resolveLanguage('system', 4)).toBe('ru');
expect(resolveLanguage('system', 2)).toBe('en');
expect(resolveLanguage('ru', 2)).toBe('ru');
expect(resolveLanguage('system', 18)).toBe('en');
```

### 5.6. Debugging T9

1. First test the **pure engine** in Node against a word corpus.
2. Then on the device with the debug overlay: sequence, candidate count, search time.
3. If there are no candidates:
   - check normalization (`ё`, case, apostrophes);
   - check that the word exists in the dictionary (`grep` the source);
   - check that the index was built and loaded (log `dict loaded: N words`).
4. If the candidates are wrong:
   - inspect frequencies and sort order;
   - check whether a learned word overrides high-frequency ones;
   - check the sequence length (an extra digit changes the word).
5. If it is slow:
   - measure `getSuggestions` in ms;
   - shrink the dictionary, enable the cache, limit `maxResults`;
   - check that indexes are not rebuilt on every open.

### 5.7. Debugging input and lifecycle

Common issues:

| Symptom | What to check |
| --- | --- |
| Text does not appear in the field | the field is drawn by our own `TEXT` widget (as in the T9 sample) or by the system via `setContentRect`; `keyboard.inputText` is available; the widget has focus |
| Text is "duplicated" | double synchronization of `getTextContext` + local state |
| Text disappears after returning | `onResume` does not re-read the context; state was not saved |
| The cursor jumps | incorrect position recalculation; surrogate pairs are not handled |
| The keyboard stops responding after a pause | timers not cleared/restored; `onPause`/`onResume` |
| `getContentRect` does not work | the method is missing on the firmware; use a fallback |
| Emoji renders as a "square" | the font lacks the glyph; limit the set / hide it in the preview |

Rule: **the system text is the source of truth** (`getTextContext`), not just our state.
On `onResume` always re-read and compare.

### 5.8. Debugging onboarding

- `keyboard.isEnabled()` may be missing on some firmware —
  always show the instructions (the official recommendation).
- `keyboard.gotoSettings()` opens the system keyboard settings; if the method is missing,
  explain the path in text: Settings → Keyboard.
- Check `keyboard.isSelected()` after returning from settings (in the page's `onShow`/`onResume`).

---

## 6. Build and publishing

```powershell
zeus build
```

The output goes to `dist/`. Before uploading:

- [ ] `appId` matches the console;
- [ ] `version.code` has been incremented;
- [ ] `minVersion 4.2` and permissions are present;
- [ ] the debug overlay is disabled;
- [ ] tested on 466, 480 and 390;
- [ ] settings work (language, T9 delay, haptics, reset, recent);
- [ ] app UI follows the system language (EN/RU, fallback EN);
- [ ] dictionaries are 5–10k words per language; sources and licenses are documented;
- [ ] the full path is verified: install → enable → select → type;
- [ ] `CHANGELOG.md` and the store listing are updated.

Publishing:

1. https://console.zepp.com/ → your app → **Submit**.
2. Fill in country, category, package, supported devices, version, languages.
3. Upload the icon (240×240 PNG, transparent background) and screenshots (360×360 PNG, 3+;
   confirm the final requirements in the console — they may change).
4. Add a privacy policy: text is processed locally and is not transmitted.
5. Declare permissions; SDK/network — none.
6. Submit for review (usually 1–5 business days).
7. After approval, verify installation **from the store**, not only via preview.

Official publishing guide (general process, using Workout Extension as the example):
https://docs.zepp.com/docs/guides/workout-extension/distribute/

Important: the official **T9 Keyboard** app already exists. The name must be unique and the
description must not mislead users.

---

## 7. Useful links

### Official documentation

| Topic | Link |
| --- | --- |
| Introduction | https://docs.zepp.com/docs/intro/ |
| Quick Start | https://docs.zepp.com/docs/guides/quick-start/ |
| Zeus CLI | https://docs.zepp.com/docs/guides/tools/cli/ |
| Simulator | https://docs.zepp.com/docs/guides/tools/simulator/ |
| Simulator setup | https://docs.zepp.com/docs/guides/tools/simulator/setup/ |
| Developer Mode in Zepp App | https://docs.zepp.com/docs/guides/tools/zepp-app/ |
| Custom Keyboard: introduction | https://docs.zepp.com/docs/guides/keyboard/intro/ |
| Custom Keyboard: Quick Start | https://docs.zepp.com/docs/guides/keyboard/quick-start/ |
| keyboard API | https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/keyboard/ |
| DataWidget | https://docs.zepp.com/docs/reference/device-app-api/newAPI/global/DataWidget/ |
| SYSTEM_KEYBOARD | https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/widget/SYSTEM_KEYBOARD/ |
| app.json | https://docs.zepp.com/docs/reference/app-json/ |
| Device list | https://docs.zepp.com/docs/reference/related-resources/device-list/ |
| Language codes (`getLanguage`) | https://docs.zepp.com/docs/reference/related-resources/language-list/ |
| `getLanguage` API | https://docs.zepp.com/docs/reference/device-app-api/newAPI/settings/getLanguage/ |
| Data storage | https://docs.zepp.com/docs/guides/best-practice/persistence-storage/ |
| Debugging | https://docs.zepp.com/docs/guides/best-practice/debug/ |
| Developer Bridge | https://docs.zepp.com/docs/guides/faq/developer-bridge-mode/ |
| Publishing | https://docs.zepp.com/docs/guides/workout-extension/distribute/ |
| Console | https://console.zepp.com/ |

### Code samples

| Sample | Link |
| --- | --- |
| Official T9 keyboard | https://github.com/zepp-health/zeppos-samples/tree/main/application/4.2/t9-keyboard |
| Pinyin keyboard | https://github.com/zepp-health/zeppos-samples/tree/main/application/4.2/simple-keyboard |
| All samples | https://github.com/zepp-health/zeppos-samples |

### Community

- Community docs: https://docs.zepp.com/docs/guides/community/
- GitHub Discussions: https://github.com/orgs/zepp-health/discussions
- Discord: https://t.zepp.com/t/b6e70

---

## 8. First-day checklist

1. [ ] Install Node.js 22 LTS and Zeus CLI.
2. [ ] Enable Developer Mode in the Zepp App and find out the API_LEVEL.
3. [ ] Start the simulator and download the T-Rex 3 Pro model (or the closest one).
4. [ ] Build the official T9 sample and install it on the watch via `zeus preview`.
5. [ ] Enable it as a keyboard and type a reply to a notification.
6. [ ] Record in `docs/spikes/phase0.md`: what works, what does not, timings, limitations.
7. [ ] Only after that, create your own project.

---

## 9. Common mistakes

| Problem | Cause / fix |
| --- | --- |
| `zeus: command not found` | PATH to npm global; restart the terminal |
| Simulator does not connect | `tun` (Tap-Windows) not installed/configured; restart the simulator |
| QR code does not scan | `zeus login` not done; Developer Mode off; phone not paired with the watch |
| Keyboard is not in the list | API_LEVEL < 4.2; not enabled in settings; incorrect `data-widget` |
| Widget is blank | error in `build`; check logs; verify `DataWidget` (single call) |
| Cyrillic does not render | check font/size; use the system font; test on the device |
| Emoji are not visible | font limitation; do not promise all emoji; verify the set |
| Text is lost | synchronize `getTextContext` in `onResume`; do not reset state on `onPause` |
| Settings are not applied | the widget reads settings only at start; re-read in `onResume` |
| The package does not build | check `app.json`, `pages`/`data-widget` paths, API versions |

If a problem reproduces with the official T9 sample, it is a platform limitation, not your code.
Record it in `docs/spikes/` and look for a workaround instead of "fixing" it blindly.
