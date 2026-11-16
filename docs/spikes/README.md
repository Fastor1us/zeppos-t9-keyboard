# Phase 0: Platform Verification Results

Copy this file to `phase0.md` and fill it in after testing on the real watch.
Do not start Phase 1 without a completed report.

## Device

- Model: T-Rex 3 Pro (44 mm / 48 mm)
- Resolution: 466×466 / 480×480
- Firmware (Zepp OS):
- `getSystemInfo().minAPI`:
- `getSystemInfo().osVersion`:

## Checklist

| Check | Result | Comment |
| --- | --- | --- |
| API_LEVEL ≥ 4.2 | | |
| The official T9 sample installs | | |
| The keyboard can be enabled in settings | | |
| The keyboard can be selected via the globe key | | |
| Input works in a notification reply | | |
| `ability: [en-US, ru-RU]` is accepted | | |
| The widget is visible with system EN | | |
| The widget is visible with system RU | | |
| `localStorage` is shared between pages and the widget | | |
| Cyrillic in `TEXT` | | |
| Emoji are inserted via `inputText` | | |
| Emoji render in the preview | | |
| `getLanguage()` inside the widget | | |
| `setContentRect` / `getContentRect` | | |
| `getTextContext` / `inputText` / `backspace` | | |
| `sendFnKey(ENTER/BACKSPACE/SWITCH)` | | |
| `isEnabled` / `isSelected` / `gotoSettings` | | |
| Widget `build` time | | |
| Time of the first candidate search | | |

## Limitations and Workarounds

1.
2.
3.

## Conclusion

- [ ] Go: Phase 1 can start.
- [ ] No-go: reason and what must change in the plan.
