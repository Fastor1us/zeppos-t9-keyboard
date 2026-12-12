# Архитектура T9 Multi Keyboard

- **Часть I** — как устроен официальный пример `./reference`.
- **Часть II** — целевая архитектура нашей клавиатуры.

Требования и план — в корневом `AGENTS.md` (при конфликте он главнее).

---

# Часть I. Текущая архитектура `./reference`

## 1. Общая картина

`reference` — Zepp OS Mini Program (`appType: "app"`) с двумя входами:

1. `pages/guidelines.js` — онбординг (включить / выбрать клавиатуру, тест ввода).
2. `data-widget/index.js` — полноэкранный Keyboard Widget, вызываемый системой.

Клавиатура рисует весь UI сама и общается с системным полем через
`@zos/ui.keyboard`. Пользователь видит собственное поле ввода (`TEXT`-виджет);
источник истины — системный контекст (`keyboard.getTextContext()`) + локальная
копия `state.full_text`. T9-последовательность показывается через
`keyboard.inputBuffer(seq, white, green)` — подчёркивание зелёное. Кандидаты
ищутся локально по встроенному словарю (~500 слов EN); сети нет.

### Слои

```
Система (поле ввода)
  keyboard.getTextContext / inputText / backspace / sendFnKey
        │
safe-keyboard.js            — feature detection + fallback
        │
data-widget/index.js        — DataWidget: state, lifecycle, orchestration
  ├── multitap-handler.js / keyboard-handlers.js   (input/state)
  ├── keyboard-renderer.js / input-field-manager.js / layouts (presentation)
  └── engine/t9-engine.js + dictionary.js
```

### Сильные стороны примера

- Рабочий lifecycle `DataWidget` с прелоадером; обёртка над `keyboard` API с
  fallback-ами.
- Прозрачные hitbox-ы поверх картинок; ручная прокрутка кандидатов без
  `VIEW_CONTAINER`.
- Кэш ширин символов; обработка суррогатов и `❤️` при backspace.
- Раздельные layout-файлы для round/square.

### Ограничения примера

Только EN; словарь ~500 слов без частот и обучения; зелёный акцент; кнопка
voice всегда; подпись `1.,?` не соответствует набору; `*` в T9 не работает как
символьная; нет настроек; Shift узкий (32×32); 12 emoji без страниц; нет
переноса строки; одна строка с обрезкой вместо viewport; кэши T9 не ограничены.

### Порядок чтения кода

1. `app.json` → 2. `data-widget/index.js` → 3. `keyboard-renderer.js` →
4. `keyboard-handlers.js` → 5. `multitap-handler.js` →
6. `input-field-manager.js` → 7. `t9-engine.js` + `dictionary.js` →
8. `index.r/s.layout.js` → 9. `safe-keyboard.js`.

## 2. Карта файлов

| Путь | Роль |
| --- | --- |
| `app.json` | Манифест: `appId 1095465`, permissions, `data-widget`, `ability en-US`, platforms `r/480`, `s/390` |
| `pages/guidelines.js` | Онбординг: 3 состояния (enable/select/ready), `createKeyboard` |
| `data-widget/index.js` | `DataWidget`, state, lifecycle, сборка UI |
| `index.r.layout.js` / `index.s.layout.js` | Координаты/стили round / square |
| `modules/keyboard-config.js` | T9-карты, symbol maps, emoji, режимы, таймауты |
| `modules/safe-keyboard.js` | Адаптер `keyboard.*`, feature detection, fallback |
| `modules/multitap-handler.js` | `handleT9KeyPress`, `handleSymbolPress`, commit |
| `modules/input-field-manager.js` | Курсор, мигание, ширина текста, клик по полю |
| `modules/keyboard-renderer.js` | Сетка, иконки, кандидаты, emoji, hitbox-ы |
| `modules/keyboard-handlers.js` | Режимы, shift, backspace, space, enter, globe, voice |
| `modules/preloader.js` | Фон + spinner |
| `modules/font-atlas.js` | Ширины символов |
| `engine/t9-engine.js` / `dictionary.js` | Индексы, поиск, кэш; ~500 слов |
| `helpers/required.js` | Логи, `DeviceInfo`, `timeIt` |
| `assets/default.r|s/*` | Иконки, preloader, guidelines |

## 3. Жизненный цикл

- `app.json` перечисляет `pages: [pages/guidelines, data-widget/index]`; виджет
  в `pages` добавлен, чтобы файл попал в пакет, как страница он не запускается.
- Онбординг: `is_enabled = keyboard.isEnabled()`, `is_selected = isSelected()`;
  три экрана; `onResume` перечитывает флаги и пересобирает страницу.

Виджет:

```
onInit → activateDefaults() (скрыть status bar на square) → Preloader.show()
build  → delayedBuild(50):
  new MultitapHandler/InputFieldManager/KeyboardRenderer/KeyboardHandlers
  слои: FILL_RECT фон → STROKE_RECT разделители → поле ввода →
        renderT9Grid(), renderIconButtons() → updateKeyboardVisuals() →
        t9_engine.init() (async) → preloader.hide()
onResume:
  system_text = getTextContext(); при расхождении: full_text = system_text,
  курсор в конец, сброс T9, clearBuffer(); обновить поле и состояние
onDestroy: очистить таймеры, inputFieldManager.destroy(), preloader.destroy()
```

`onPause` не реализован; `t9_engine.init()` — после отрисовки, чтобы не
блокировать UI.

## 4. Модель состояния

`DataWidget.state` — обычный объект, без реактивности.

| Поле | Смысл |
| --- | --- |
| `full_text`, `cursor_pos` | Текст и курсор (синхронизированы с системой) |
| `cur_sequence`, `candidates_arr` | T9-последовательность, кандидаты |
| `caps_mode` | `OFF / FIRST / ON / LOCK` |
| `keyboard_mode` | `T9 / NUMBERS / EMOJI` |
| `cur_multitap_key`, `multitap_idx`, `multitap_timer` | Multitap |
| `pending_char`, `has_pending_char`, `is_in_multitap_mode` | Незафиксированный символ |
| `longpress_timer`, `prediction_timer`, `lastkey_time` | Общий таймер long-press, debounce |
| `is_input_empty`, `confirm_cancel_btn` | Для check/cancel |
| `is_scrolling_predictions`, `scroll_offset` | Лента кандидатов |
| `ui.*` | Ссылки на все виджеты |
| `is_debug` | Отладочная отрисовка |

## 5. Отрисовка

### 5.1. Порядок слоёв

```
1. FILL_RECT            фон (0x2a2a2c)
2. STROKE_RECT × 2      разделители (0x555555)
3. TEXT + FILL_RECT + overlay   поле ввода, курсор, слой клика
4. TEXT × 2 на клавишу  цифра (серая) + буквы (белые)
5. FILL_RECT            прозрачный hitbox клавиши
6. IMG + FILL_RECT      иконки и увеличенные hitbox-ы
7. FILL_RECT + TEXT     кандидаты
8. FILL_RECT            overlay ленты кандидатов
9. BUTTON × 12          emoji (при входе в режим)
10. TEXT                symbol overlays NUMBERS-режима
11. debug-виджеты       при is_debug
```

### 5.2. Поле ввода

`TEXT` с шириной `max_width * 2` (обход для широкого `❤️`); курсор —
`FILL_RECT` 2 px, **зелёный** `0x00FF00`, мигание 500 ms (alpha 255/80), во
время multitap — постоянно видим; прозрачный overlay для клика.
`max_width = backspace.x - input_field.x - px(4)`.

### 5.3. Сетка T9

`btn_w = (grid.w - 2*col_gap)/3`, `btn_h = (grid.h - 3*row_gap)/4`.
Жёсткая раскладка: `['1.,?','2abc','3def'] / ['4ghi','5jkl','6mno'] /
['7pqrs','8tuv','9wxyz'] / ['0','','*']`. На каждую клавишу: `TEXT` цифры,
`TEXT` букв, опциональный debug-бордер, прозрачный hitbox. На square — сдвиги
`sq_num_y_shift`/`sq_let_y_shift`.

### 5.4. Иконки и hitbox-ы

| Иконка | Действие | Особенность |
| --- | --- | --- |
| `numbers` | T9 ↔ NUMBERS | В NUMBERS — `t9.png` |
| `voice` | голосовой ввод | Если нет — `no_voice.png`, пустой handler |
| `shift` | OFF/ON, long → LOCK | Hitbox 2.0×1.5 |
| `backspace` | удалить, long → очистить всё | — |
| `smiley` | EMOJI ↔ T9 | Hitbox 1.5×1.5, в emoji — `t9.png` |
| `confirm/cancel` | submit / cancel | Один `IMG`, `src` по `is_input_empty` |
| `globe` | short SWITCH, long SELECT | Системный переключатель |
| `space` | пробел | Short и long одинаковы |

### 5.5. Лента кандидатов

До 5 кнопок 85×32 (gap 8, margin 50); первая — фон `0x252525`, текст белый,
остальные `0x1B1B1B` / `0xA7A7A7`. Для round ширина — по хорде окружности; для
square лента может уходить за экран. Overlay ловит CLICK_DOWN/MOVE/UP: свайп >
15 px прокручивает, тап < 300 ms и < 15 px выбирает. `VIEW_CONTAINER`-вариант в
коде есть, но **не используется** — прокрутка ручная.

### 5.6. Emoji

`renderEmojiGrid()` использует те же 3×4 ячейки, скрывает клавиши, создаёт
`BUTTON` для непустых элементов `EMOJI_MAP` (12 элементов, один `null` → 11
кнопок). Кнопки кэшируются в `ui.emoji_btns`. Страниц, категорий и recent нет.

### 5.7. NUMBERS-режим

При `NUMBERS`: в `letter_text` кладётся цифра, `num_text` скрывается, создаются
серые `symbol_overlays` = `NUMBER_SYMBOL_MAP[digit].slice(1).join('')`, hitbox
клавиши заменяется. Пример: `'1': ['1','.',',','?','!']`, `'6': ['6','[',']','{','}']`.

### 5.8. Layout-файлы

`zosLoader:./[name].[pf].layout.js` выбирает `r` (design width 480) или `s`
(390) по платформе. Ключевые координаты round: поле `x70 y70 w350 h40`, сетка
`x110 y140 w260 h320`, лента `x40 y10 w400 h50`, space `x208 y394`. Square:
поле `x12 y64 w300 h50`, сетка `x111 y126 w257 h241`, space `x205 y380`.

## 6. Потоки событий

### 6.1. Нажатие клавиши T9

`CLICK_DOWN` → highlight + `longpress_timer` (700 ms) → `handleLongPress()`
(всегда вставляет цифру напрямую). `MOVE` вне bounds → отмена. `CLICK_UP` →
при коротком нажатии `handleShortPress()`:

```js
if (mode === NUMBERS)   handleNumberPress(digit)
else if (digit === '1') handleSymbolPress()
else if (digit === '0') handleNumberPress('0')
else                    handleT9KeyPress(digit)
```

### 6.2. Универсальная кнопка

`setupUniversalButtonHandler(btn, id, shortCb, longCb)`: общий
`state.longpress_timer` (700 ms) — при одновременном нажатии двух кнопок
таймер перезаписывается (известный дефект).

### 6.3. Клик по полю ввода

`handleInputFieldClick`: `relative_x = info.x - input_field.x` → ближайшая
допустимая позиция (с учётом суррогатов) → commit pending, очистка sequence,
установка курсора.

### 6.4. Кандидаты

Свайп `|dx| > 15` → `handlePredictionScroll`; тап (< 300 ms, < 15 px) →
индекс по геометрии → `selectCandidateByIndex(index)`: заменяет текущее слово
(поиск начала слова **только по пробелам**) на `word + ' '` через
`clearBuffer` + `backspace` + `inputText`; сбрасывает `scroll_offset` и
sequence.

### 6.5. Смена режима

`handleModeSwitch`: commit pending, `t9_engine.cancel()`, T9 → NUMBERS → T9
(из EMOJI → NUMBERS), перерисовка, вибрация. `handleEmojiMode`: EMOJI ↔ T9.

### 6.6. Ввод слова (упрощённо)

```
нажатие 4:  seq='4', inputBuffer('4', white, green), pending='g', таймер 1200 ms
нажатие 3:  commit 'g' в full_text, seq='43', pending='d'
пауза:      commit 'd', кандидаты для '43' в ленте
```

Sequence и вставленные буквы могут расходиться; `getTypedPrefixForSequence()`
учитывает префикс при капитализации.

## 7. Ввод, multitap и caps

- **T9:** новая цифра → в `cur_sequence` + `inputBuffer`; та же цифра в течение
  1200 ms → цикл `pending_char` по `T9_LETTER_MAP`; иначе commit + новый
  pending; таймер 1200 ms.
- **`1` (символы):** `SYMBOL_MAP['1'] = ['.',',','?','!',"'",'"','1','-','(',')']`,
  цикл как в T9; после `.`/`!`/`?` sequence очищается.
- **NUMBERS:** `0` и `*` вставляются сразу; остальные — цифра + multitap по
  `NUMBER_SYMBOL_MAP` (замена через `backspace(1)` + `inputText`).
- **Caps:** `OFF/FIRST/ON/LOCK`; `handleShift`: OFF→ON, остальные → OFF;
  `handleCapsLock` → LOCK; после пробела за `. ! ?` → `FIRST`. Ветка
  `CAPS_MODES.ALL_CAPS` в `commitPendingChar` — мёртвая (константы нет).
- **Backspace:** commit pending; учёт UTF-16 (`❤️` = 2 единицы, суррогатная
  пара = 2); в T9 пересобирает sequence из текущего слова.
- **Space/Enter/Cancel/Globe:** commit + вставка/отправка/`sendFnKey`.
  `handleSubmit` → `syncFullTextToSystem()`: при расхождении
  `clearInput() + inputText(full_text)` — две тяжёлые операции на длинном тексте.

## 8. T9-движок и словарь

`T9Engine`: `dictionary`, `seq_cache`, `freq_map`, `seq_map`, `prefix_idx`,
очередь `pending_arr`, `cancel_flag`, `is_ready`.

- **Индекс:** `init()` → `buildSeqMap()`: `wordToSeq` (lower-case, только буквы
  `L2D_MAP`) → группировка в `seq_map` → сортировка (частота → длина →
  алфавит) → все префиксы в `prefix_idx`.
- **Поиск:** `getSuggestions(seq, typed_prefix, max, cb)`; не готов → очередь;
  `processNext()` берёт последний запрос; `getSuggestionsChunked` — чанки по 20
  последовательностей через `setTimeout(0)`, стоп по max/концу/5 пустым чанкам;
  кэш; капитализация по `typed_prefix`.
- **Обучение:** `recordUsage` растит `freq_map` и чистит `seq_cache`, но не
  пересортировывает `seq_map` — почти не влияет на порядок; не сохраняется.
- **Словарь:** ~500 слов EN, ~5 KB; RU нет.
- **Ограничения:** неограниченные кэши и `prefix_idx`; нет ленивой загрузки,
  лимитов длины, persist обучения, next-word.

## 9. `safe-keyboard.js`

Загрузка `__$$R$$__('@zos/ui')`; при отсутствии метода — предупреждение +
fallback: `setContentRect` → локальный объект, `getTextContext` → `''`,
`inputText`/`backspace`/`clearInput` → локальная строка, `sendFnKey` → эмуляция,
`inputBuffer` → локальная строка, `switchInputType` → no-op, `gotoSettings` →
`router.launchApp('Settings_keyboardScreen')`, `checkVoiceInputAvailable` →
`false`, `isEnabled`/`isSelected` → `true`. Константы `BACKSPACE/ENTER/SWITCH/
SELECT/CANCEL` — из API или числа 1–5.

## 10. Ресурсы и онбординг

- Иконки `assets/default.r|s/kb_icons`: blank/cancel/check/globe (64×64),
  delete/face/voice/no_voice (52×52), num (59×30), shift_* (32×32), t9 (47×32).
- Онбординг `pages/guidelines.js`: `VIRTUAL_CONTAINER` + flex + `vp()`; три
  состояния с картинками и кнопками (`gotoSettings`, `createKeyboard`, Exit).
- `app.json`: `configVersion v3`, `appId 1095465` (**пример, не использовать**),
  `minVersion "4.2"`, один виджет `ability en-US type 2`, platforms `r/480`,
  `s/390`, i18n `en-US`/`zh-CN`.

## 11. Известные ограничения и баги примера

| # | Проблема | Направление исправления |
| --- | --- | --- |
| 1 | Только `en-US` | `ru-RU` ability + внутренний переключатель |
| 2 | Нет RU-раскладки/словаря | `keymaps.js`, `dict-ru.js` |
| 3 | Зелёный акцент | Белый в `theme.js` |
| 4 | Voice всегда | Удалить блок и ресурсы |
| 5 | Подпись `1.,?` | Генерировать из `SYMBOL_MAP` |
| 6 | `*` не символьная | Полноценная символьная клавиша |
| 7 | Нет настроек | `⚙` → overlay |
| 8 | Узкая Shift | Спрайт шире + hitbox |
| 9 | 12 emoji без страниц | Каталог + страницы + recent |
| 10 | Нет переноса строки | Long space → `inputText('\n')` |
| 11 | Одна строка с обрезкой | Viewport + панорамирование |
| 12 | `display_info.offset` undefined | Убрать/переписать метод |
| 13 | `scroll_offset` не сбрасывается | Сброс при новой sequence |
| 14 | Мёртвый `createScrollablePredictionBar` | Удалить или задействовать |
| 15 | `recordUsage` бесполезен | Boost при запросе |
| 16 | Неограниченные кэши | LRU + лимиты |
| 17 | `handleSubmit` clear+input | Синхронизировать при расхождении |
| 18 | Preloader interval 1 ms | 30–60 ms |
| 19 | Нет платформы 466 | Добавить |
| 20 | Мёртвая ветка `ALL_CAPS` | Удалить |
| 21 | Общий `longpress_timer` | Локальные таймеры |
| 22 | Пересоздание hitbox-ов | Переиспользовать |

## 12. Что переиспользовать / заменить / добавить

- **Переиспользовать:** каркас `DataWidget` и порядок слоёв; `safe-keyboard.js`;
  hitbox-паттерн; `Preloader` (spinner 30–60 ms); `font-atlas`; ручную
  прокрутку кандидатов; обработку суррогатов; раздельные layout r/s.
- **Заменить:** жёсткую раскладку → `keymaps.js` + автоподписи; зелёный →
  `theme.js`; voice → удалить; однострочный input → viewport; 12 emoji →
  каталог + страницы + recent; словарь 500 → `dict-en/ru.js` + `suggest.js`;
  `recordUsage` → обучение с boost; `handleSubmit` → submit + newline.
- **Добавить:** `language.js`, `keymaps.js`, `storage.js`, `settings.js`,
  `i18n.js`, `emoji-catalog.js`, `settings-overlay.js`, `suggest.js`,
  `theme.js`, тесты, `tools/build-dictionaries.mjs` (`settings/` — модульный
  Settings App — в v1.0.0 не поставляется: 3.6 AGENTS, FUTURE §6).

---

# Часть II. Целевая архитектура

## 13. Общая картина

```
DataWidget (data-widget/index.js)
│  state: text, cursor, lang, ui_lang, mode, caps, sequence, viewport, candidates
├── language.js        язык ввода (setting + getLanguage) и язык UI
├── keymaps.js         EN/RU T9, символы, легенды
├── storage.js         settings / learned / recent emoji
├── emoji-catalog.js   категории, страницы, вкладки catalog/recent
├── settings.js        модель настроек
├── multitap-handler.js
├── keyboard-handlers.js
├── input-field-manager.js   viewport, курсор, scroll, newline
├── keyboard-renderer.js     keys, icons, candidates, emoji
├── settings-overlay.js      настройки поверх клавиатуры
├── engine/t9-engine.js + suggest.js + dict-en.js + dict-ru.js
├── helpers/i18n.js          UI-строки по системному языку
└── safe-keyboard.js

pages/     онбординг, настройки (страница), privacy
(вход Settings App — v1.0.0 не поставляется: blocked-by-platform,
 FUTURE §6; см. AGENTS 3.6 и docs/spikes/settings-app-storage.md)
```

Принципы: UI не вводит текст; движок не знает про виджеты; раскладки — данные;
язык UI — отдельно через `i18n.js`; лимиты в одном месте; настройки — через
`storage.js`; размеры — `px()`; цвета — `theme.js`.

## 14. Целевая структура файлов

```
/
├── app.js / app.json / package.json / jsconfig.json
├── assets/default.r/ + default.s/
├── helpers/    required.js, theme.js, i18n.js, log.js
├── pages/      index.js (онбординг), settings.js, privacy.js
├── data-widget/
│   ├── index.js, index.r.layout.js, index.s.layout.js
│   ├── modules/  safe-keyboard, keyboard-config, keymaps, language, storage,
│   │             settings, emoji-catalog, multitap-handler, input-field-manager,
│   │             keyboard-renderer, keyboard-handlers, settings-overlay,
│   │             font-atlas, preloader
│   └── engine/   t9-engine, suggest, dict-en, dict-ru
├── tools/      build-dictionaries.mjs, validate-emoji.mjs
├── test/       keymaps, language, t9-engine, suggest, input
└── docs/       ARCHITECTURE.md, DEVELOPMENT.md, FUTURE.md, spikes/
```

`reference/` и `docs/` не попадают в пакет (проверить `zeus build`).
Фичи после v1.0.0 — в `docs/FUTURE.md`, здесь не описываются.

## 15. Контракты модулей

| Модуль | Вход | Выход | Не делает |
| --- | --- | --- | --- |
| `safe-keyboard` | вызовы API | значения/fallback | UI |
| `language` | setting, `getLanguage()` | `en`/`ru` ввода и UI | хранить текст |
| `keymaps` | lang, mode | сетка, легенды, символы | знать про текст |
| `storage` | ключ/значение | данные | бизнес-логика |
| `settings` | storage | модель настроек | рисовать |
| `i18n` | `ui_lang`, ключ | строка | менять язык ввода |
| `emoji-catalog` | вкладка/страница | массив emoji | создавать виджеты |
| `t9-engine` | seq, lang, max | слова | UI/система |
| `suggest` | seq, prefix, lang, limits | до N кандидатов | рисовать |
| `multitap-handler` | digit, state | pending/commit | рисовать |
| `keyboard-handlers` | действие | state/система | рисовать напрямую |
| `input-field-manager` | state | виджеты текста/курсора | искать слова |
| `keyboard-renderer` | state | виджеты | решать ввод |
| `settings-overlay` | state/storage | виджеты настроек | менять текст |
| `index.js` | lifecycle | сборка/координация | бизнес-логика |

## 16. Ключевые решения

### 16.1. Реестр языков: раскладки и подписи

Архитектура языконезависима: язык = запись в реестре (`keymaps.js`), а не
`if` по коду. Запись содержит T9-раскладку, наборы символов, нормализацию и
словарь `dict-<lang>.js`. В v1.0.0 — EN и RU; новый язык = новая запись +
словарь.

```js
T9_LAYOUT = {
  en: { '2': 'abc', ..., '9': 'wxyz' },
  ru: { '2': 'абвг', ..., '9': 'ьэюя' }   // ё ищется как е (key 3);
                                           // в v1.0.0 не вводится (цикл 3 = дежз)
}
SYMBOL_SETS = { '1': [...], '*': [...] }
NUMBER_SYMBOL_MAP = { '1': ['1', '.', ...], ... }
```

Подписи клавиш: в режиме букв — только цифра + буквы (спецсимволы не
показываются); в режиме NUMBERS — цифра белым чуть крупнее + спецсимволы
серым рядом. Спецсимволов на клавишу немного, подпись помещается целиком —
без обрезки с `…`. Для RU в набор `1` **не** добавляется `ё`: в v1.0.0 ё не
вводится (цикл 3 = `д→е→ж→з→д`, удержание = цифра; поиск ё→е). Ввод ё —
`docs/FUTURE.md` «На подумать» (не в очереди).

### 16.2. Монохромная тема

`helpers/theme.js` → `COLORS`: BG `0x141416`, SURFACE `0x1E1E20`, SURFACE_2
`0x2A2A2C`, TEXT `0xFFFFFF`, TEXT_DIM `0x9A9A9A`, SEPARATOR `0x4A4A4A`, ACCENT
и PRESSED — белые. Курсор и подчёркивание T9 белые; первый кандидат белый на
`SURFACE_2`; нажатие — белая подсветка с alpha.

### 16.3. Поле ввода и длинный текст

Viewport вокруг курсора (~256 символов), курсор всегда видим (запас 2–3
символа). Тап по полю: не на край — курсор к графеме (3.5 AGENTS); по левому
краю поля — прыжок назад, по правому — вперёд (шаг `cursorJumpStep`=10
символов, режим `chars`/`words` — настройка, курсор следует, быстрые тапы =
серия). Свайп по полю — панорамирование **всегда** (в т.ч. влево); закрытие —
свайп влево вне поля (3.3 AGENTS). Удержание поля без движения **1000 ms** —
полноэкранный overlay всего текста с переносом строк (просмотр: скролл пальцем
вверх/вниз, отпускание — возврат на позицию до открытия, курсор не двигается);
в поле одна строка + `↵`, `\n` всегда уходит в системное поле. Кэш ширин; не
пересчитывать весь текст на кадр.

### 16.4. Перенос строки

Short space → пробел; long space (700 ms) → `keyboard.inputText('\n')`;
`✓`/`✕` — submit/cancel. Если `\n` не поддерживается — fallback
(пробел/submit/отключить long space) фиксируется в `docs/spikes/phase0.md`;
layout не меняется.

### 16.5. Настройки: overlay + страница (два входа)

Два входа v1.0.0: `⚙` → overlay (ленивый, переиспользуемый); `pages/settings.js`.
Состав: активные языки (вкл/выкл, см. 16.10), задержка T9 (500/750/1000/1500,
default 1000), вкладка emoji по умолчанию (`catalog/recent`), haptics (default
on), `cursorJumpMode` (`chars`/`words`) + `cursorJumpStep` (default 10) — та же
навигация поля, что в 16.3, сброс обучения, about/privacy, опц.
`keyboard.gotoSettings()`.

Правила: все входы пишут в watch `localStorage` `t9.settings.v1` (страницы,
overlay, виджет — одно мини-приложение, проверить Phase 0); «последняя запись
побеждает»; виджет перечитывает на `onResume`; UI настроек — системный язык;
long space — newline, не настройки.

**Телефонного входа в v1 нет.** Settings App (`settings/`) не кладётся в пакет:
`settingsStorage` живёт в Zepp App (вход) и виджету недоступен, вход↔watch
путь (Side Service по BLE) для keyboard widget запрещён документацией
(«cannot communicate with companion services and cannot use BLE-related APIs»).
`docs/spikes/settings-app-storage.md` (URL + цитаты). FUTURE: «На подумать».
DoD #19 / трассировка #19 переформулированы: настройки = overlay + страница.

### 16.6. Удаление voice

Удалить блок voice из `renderIconButtons`, `handleVoicePress`, не вызывать
`checkVoiceInputAvailable()`; ресурсы `voice.png`/`no_voice.png` в продукт не
копировать. Освободившийся слот слева → `⚙`.

### 16.7. Стрелка Shift

Спрайты 44×32 или 48×32, белые; центр совпадает со старым; hitbox 1.5–2.0×;
проверить отсутствие перекрытий на 466/480/390.

### 16.8. Emoji: страницы и вкладки

- `emoji-catalog.js`: категории (smileys, gestures, hearts, animals, food,
  travel, objects, symbols), страницы по 12, всего 120–200; 12
  `BUTTON`-виджетов переиспользуются.
- **Вкладки (v1.0.0):** `catalog` (заготовленные страницы, 120–200 всего, по 12) и
  `recent` (MRU 12, в storage; порядок обновляется при повторном входе в EMOJI,
  без учёта частоты; частотный порядок и ручная очистка — `FUTURE.md`). Recent
  пуст → открывается catalog. Каталог в v1: клавиши `1`–`9` — по одному
  «ходовому» смайлику (старт ~120); кастомизация каталога с входа — FUTURE §3.
- **Нижний ряд сетки в EMOJI-режиме** (вместо `0`, `space`, `*`):
  - `←` / `→` — листание страниц (плюс свайп по сетке), **зациклено** (последняя
    → вправо → 1-я; 1-я → влево → последняя);
  - центр (позиция `0`, цифра не вводится) — **номер текущей страницы серым**
    (`TEXT_DIM`) + значок переключателя вкладки (круговые стрелки, белый);
    тап → `catalog ↔ recent`. «0 серым» из 3.7 = этот номер страницы.
- Настройка `emojiDefaultTab` (в overlay, на странице; входа нет — 16.5) —
  какая вкладка открывается при входе в EMOJI.
- Backspace удаляет emoji целиком; неродендерящиеся emoji исключаются.

### 16.9. Словарь и переполнение

Источники кандидатов: T9 exact+prefix → learned boost → частотные (опц.) →
next-word (опц., v1.1). Лимиты: словарь 5–10k/язык (старт 5k), кандидаты 20/5,
`seq_cache` 256, `prefix_cache` 128, learned 500/язык, recent emoji 12, emoji
200/каталог, next-word 2000/язык, preview 256, слово/sequence 32. Дедуп,
сортировка, сброс `scroll_offset` при новой sequence, LRU везде, очистка кэшей
при смене языка.

### 16.10. Язык ввода, активные языки и язык UI

```js
// Реестр поддерживаемых языков: { code: { name, langCode, layout, dict } }
SUPPORTED_LANGS = { en: {...}, ru: {...} }   // v1.0.0; расширяется данными

resolveActiveLangs(saved, systemCode)
// по умолчанию: системный язык (если поддерживается) + всегда en
resolveLanguage(activeLangs, systemCode)
// дефолт ввода: системный, если активен; иначе первый активный (en)
resolveUiLanguage(code)         // есть строки → язык, иначе en
```

`getLanguage()` читается в `onInit`/`onResume` (числовой код: `2 → en`,
`4 → ru`, иначе fallback). Globe short — цикл по **активным** языкам (порядок
списка; настройка порядка — `docs/FUTURE.md`), long — системный picker. При
переключении: commit pending, очистить sequence, перерисовать клавиши, текст
не трогать. `ability: [en-US, ru-RU]` — проверить; если не поддерживается —
`en-US` + переключение внутри. `state.language` ≠ `state.ui_language`;
активные языки — `state.active_langs` из настроек.

### 16.11. Хранение

```js
't9.settings.v1' = {
  activeLangs: null,          // null → дефолт: системный + en; иначе ['en','ru']
  t9DelayMs: 1000,            // 500 | 750 | 1000 | 1500
  emojiDefaultTab: 'catalog', // 'catalog' | 'recent'
  haptics: true,
  learnedEnabled: true
}
't9.learned.v1'    = { en: [...], ru: [...] }
't9.recentEmoji.v1' = ['😊', '👍']
```

`localStorage` на часах — ключ `t9.settings.v1`, общий для overlay,
`pages/settings.js` и виджета (одно мини-приложение; проверить в Phase 0).
Fallback — настройки только в памяти виджета. Битые данные → дефолты. Debounce
500 ms + onDestroy. **Настройки с входа в v1 нет** (16.5): `settingsStorage`
— модульный API Zepp App, виджету недоступен; вход↔watch путь (Side Service
по BLE) для keyboard widget запрещён документацией.

### 16.12. Производительность

| Метрика | Цель |
| --- | --- |
| Холодный старт виджета | ≤ 700 ms |
| Первый рендер | ≤ 1 s |
| Кандидаты | ≤ 150 ms |
| Память после 1000 нажатий | стабильна |
| Словарь | 5–10k/язык |
| Пакет | ≤ 3 MB |
| Виджетов | ≤ 120 |

Меры: индексы чанками, ленивая загрузка словаря по языку, ограниченные кэши,
пулы виджетов, spinner 30–60 ms, viewport вместо пересчёта всего текста.

### 16.13. Раскладка

Верхний ряд: поле ввода + `⌫` справа. Слева `?123`, `⚙`, `⇧`; справа `😊`,
`✓/✕`, `🌐`; нижний ряд сетки: `0`, `space`, `*`. Short space — пробел, long
space — newline. `✓` отправляет при непустом вводе, `✕` закрывает при пустом;
закрытие при тексте — свайп влево. Отклонены: A (стрелки + `↵` — не влезает),
C (long-press `0`/`*` — конфликты). См. `AGENTS.md` 3.3.

### 16.14. appId

`appId` — из https://console.zepp.com/, в `app.json → app.appId`. Не
`1095465`. Placeholder `1000000` допустим только до `zeus preview` (старт кода
не блокирует; id получает владелец Console-аккаунта). Имя приложения —
**«T9 Multi Keyboard»** (`t9-multi-keyboard`): официальное «T9 Keyboard»
занято, продукт мультиязычный (не RU-EN); переименование позже при
необходимости (Q11).

## 17. Целевая модель состояния

| Поле | Смысл |
| --- | --- |
| `full_text`, `cursor_pos` | Текст, курсор |
| `language`, `ui_language` | Язык ввода / язык UI |
| `active_langs` | Активные языки (из настроек) |
| `t9_delay_ms` | Задержка T9 |
| `emoji_default_tab`, `emoji_tab`, `emoji_page` | Вкладка и страница emoji |
| `cursor_jump_mode`, `cursor_jump_step` | Прыжки по краям поля (`chars`/`words`, 10) |
| `keyboard_mode` | `T9 / NUMBERS / EMOJI / SETTINGS` |
| `caps_mode` | `OFF / FIRST / ON / LOCK` |
| `cur_sequence`, `pending_char` | T9-ввод |
| `candidates_arr`, `candidate_page`, `scroll_offset` | Кандидаты |
| `viewport_start`, `viewport_lines` | Viewport текста |
| `settings_open` | Overlay |
| `is_input_empty`, `ui.*` | Состояние и виджеты |

## 18. Поток данных

1. `onInit`: загрузить `t9.settings.v1` (watch `localStorage`; входного
   входа нет — 16.5), определить язык ввода и UI, показать preloader.
2. `build`: менеджеры, слои, ленивая загрузка словаря.
3. Клавиша → handler → input-слой → `full_text`/sequence; T9 delay из настроек.
4. `suggest` → до 20 кандидатов → рендер 5.
5. Выбор кандидата → замена слова → `backspace`/`inputText` → обновить state.
6. Space/Enter/Globe/`⚙`/свайп/тап → commit/sync/newline/настройки/курсор.
7. `onResume`: перечитать `getTextContext`, настройки, языки; синхронизировать
   без потери ввода.
8. `onDestroy`: сохранить настройки/обучение/recent, очистить таймеры.

## 19. Матрица тестов

См. `AGENTS.md`, раздел 7 (источник истины). Дополнительно здесь: вкладки emoji
(catalog/recent, дефолт, переключение тапом по индикатору), зацикленное
листание `←`/`→`, 1–9 по смайлику; прыжки курсора по краям поля (10
символов/слова, настройка `cursorJumpMode/Step`), overlay-просмотр (1000 ms,
перенос строк, возврат на исходную позицию); зоны жестов (по полю — всегда
панорамирование, закрытие — свайп влево вне поля); ё не вводится (поиск как е).
Телефонный вход настроек — тестируется отсутствие модуля в пакете (16.5).

## 20. Открытые вопросы

Закрыто до Phase 0 (см. `AGENTS.md` §13): `appId` placeholder до preview; лицензии
словарей — рамка 2 (`docs/spikes/dictionary-sources.md`); emoji ~120 (1–9
ходовые, расширение после тофу); haptics on; Settings App — общего хранилища
для keyboard widget нет (blocked-by-platform), модуль settings/ в v1 убран. Осталось:
проверить watch `localStorage` страницы↔виджет (Phase 0, backbone двух входов);
коды `getLanguage()` — при добавлении языка.
