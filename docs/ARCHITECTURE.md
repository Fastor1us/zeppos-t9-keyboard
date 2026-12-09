# Архитектура T9 RU-EN Keyboard

Документ состоит из двух частей:

- **Часть I** — как устроен официальный пример из `./reference` (текущая архитектура).
- **Часть II** — целевая архитектура нашей клавиатуры и отличия от примера.

Статус: `./reference` — upstream-пример Zepp OS, наш код ещё не создан.
Подробный план реализации и требования — в корневом `AGENTS.md`.

---

# Часть I. Текущая архитектура `./reference`

## 1. Общая картина

`reference` — это **Zepp OS Mini Program** (`appType: "app"`), внутри которой есть два
входа:

1. **Обычные страницы приложения** (`pages/guidelines.js`) — онбординг: включить
   клавиатуру, выбрать её, проверить ввод.
2. **Keyboard Widget** (`data-widget/index.js`) — полноэкранная клавиатура, которую
   система вызывает вместо системной.

Клавиатура не является отдельным процессом и не «патчит» систему. Она рисует весь
интерфейс сама, а с системным полем ввода общается через API `@zos/ui.keyboard`.

### 1.1. Слои

```
┌─────────────────────────────────────────────────────────────┐
│ Система / приложение, в котором открыто поле ввода          │
│  keyboard.getTextContext / inputText / backspace / sendFnKey│
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│ safe-keyboard.js                                            │
│  feature detection + fallback для @zos/ui.keyboard          │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│ data-widget/index.js                                        │
│  DataWidget: state, lifecycle, orchestration                │
│                                                             │
│  ┌────────────────────┐  ┌───────────────────────────────┐  │
│  │ input / state      │  │ presentation                  │  │
│  │ multitap-handler   │  │ keyboard-renderer             │  │
│  │ keyboard-handlers  │  │ input-field-manager           │  │
│  │                    │  │ layouts (r/s)                 │  │
│  └─────────┬──────────┘  └───────────────────────────────┘  │
│            │                                                │
│  ┌─────────▼──────────┐                                     │
│  │ engine             │                                     │
│  │ t9-engine          │                                     │
│  │ dictionary         │                                     │
│  └────────────────────┘                                     │
└─────────────────────────────────────────────────────────────┘
```

### 1.2. Ключевая идея

- Пользователь видит **собственное поле ввода**, нарисованное `TEXT`-виджетом.
  Системное поле не используется как визуальное.
- Источник истины для текста — **системный контекст** (`keyboard.getTextContext()`)
  плюс локальная копия `state.full_text`.
- Ввод символов идёт через `keyboard.inputText()`, удаление — через
  `keyboard.backspace()`, полная очистка — через `keyboard.clearInput()`.
- Недописанное T9-слово показывается в системном буфере через
  `keyboard.inputBuffer(sequence, textColor, underlineColor)`. В примере
  подчёркивание **зелёное** (`0x00FF00`).
- Кандидаты ищутся **локально** по встроенному словарю; сети и телефона нет.

### 1.3. Сильные стороны примера

- Рабочий жизненный цикл `DataWidget` с прелоадером.
- Аккуратная обёртка над нестабильным `keyboard` API с fallback-ами.
- Ручные прозрачные hitbox-ы поверх картинок — надёжнее, чем события на `IMG`.
- Ручная прокрутка кандидатов свайпом (без `VIEW_CONTAINER`).
- Кэш ширины символов для курсора и обрезки длинного текста.
- Обработка emoji-суррогатов и «сердечка» `❤️` при backspace.
- Раздельные layout-файлы для круглого и квадратного экранов.

### 1.4. Главные ограничения примера

- Только английский (`ability: en-US`), русского словаря и раскладки нет.
- Словарь — около 500 слов, без частот и без сохранения обучения.
- Зелёный акцент в курсоре и подчёркивании T9.
- Кнопка голосового ввода рисуется всегда (при недоступности — `no_voice.png`).
- Подпись `1.,?` не соответствует полному набору символов.
- Кнопка `*` в T9-режиме фактически не работает как символьная.
- Настроек внутри клавиатуры нет; есть только страница онбординга.
- Стрелка Shift — узкая иконка 32×32.
- Emoji — фиксированные 12 ячеек, без страниц и недавних.
- Переноса строки нет: Enter отправляет/закрывает ввод.
- Длинный текст показывается одной строкой с обрезкой слева; нормальной
  прокрутки/панорамирования нет.
- Кэши T9 не ограничены; обучение не влияет на порядок после старта.

### 1.5. Порядок чтения кода

Если нужно быстро войти в проект, читать в таком порядке:

1. `app.json` — что за проект, какие permissions, какой widget, какие платформы.
2. `data-widget/index.js` — lifecycle и порядок сборки UI.
3. `data-widget/modules/keyboard-renderer.js` — что и где рисуется.
4. `data-widget/modules/keyboard-handlers.js` — что происходит по нажатиям.
5. `data-widget/modules/multitap-handler.js` — как работает T9/multitap.
6. `data-widget/modules/input-field-manager.js` — курсор, обрезка, клик по полю.
7. `data-widget/engine/t9-engine.js` + `dictionary.js` — откуда берутся слова.
8. `data-widget/index.r.layout.js` / `index.s.layout.js` — координаты и иконки.
9. `data-widget/modules/safe-keyboard.js` — граница с системой.

---

## 2. Карта файлов

| Путь | Роль | Ключевое содержимое |
| --- | --- | --- |
| `app.json` | Манифест | `appId 1095465`, permissions, `data-widget`, `ability en-US`, platforms `r/dw480`, `s/dw390` |
| `app.js` | Точка входа приложения | Пустой `App({...})` |
| `pages/guidelines.js` | Онбординг | 3 состояния: enable / select / ready; `createKeyboard` для теста |
| `data-widget/index.js` | Вход клавиатуры | `DataWidget`, state, lifecycle, сборка UI |
| `data-widget/index.r.layout.js` | Стили для round | Координаты, цвета, иконки |
| `data-widget/index.s.layout.js` | Стили для square | Другая сетка и иконки |
| `modules/keyboard-config.js` | Константы | T9-карты, symbol maps, emoji, режимы, таймауты |
| `modules/safe-keyboard.js` | Адаптер API | `keyboard.*`, feature detection, fallback |
| `modules/multitap-handler.js` | Multitap | `handleT9KeyPress`, `handleSymbolPress`, commit |
| `modules/input-field-manager.js` | Поле ввода | Курсор, мигание, ширина текста, клик по полю |
| `modules/keyboard-renderer.js` | Рендер | Сетка, иконки, кандидаты, emoji, hitbox-ы |
| `modules/keyboard-handlers.js` | Действия | Режимы, shift, backspace, space, enter, globe, voice |
| `modules/preloader.js` | Прелоадер | Фон + вращающийся spinner |
| `modules/font-atlas.js` | Ширины символов | Масштабирование базовой таблицы |
| `engine/t9-engine.js` | T9-движок | Индексы, поиск, кэш, чанки |
| `engine/dictionary.js` | Словарь | ~500 английских слов |
| `helpers/required.js` | Утилиты | Логи, `DeviceInfo`, `timeIt`, кэш `getImageInfo` |
| `assets/default.r/*` | Ресурсы round | Иконки, preloader, guidelines |
| `assets/default.s/*` | Ресурсы square | Иконки, preloader, guidelines |
| `dist/*` | Сборка | Результат `zeus build` |

---

## 3. Жизненный цикл

### 3.1. Запуск приложения

`app.json` перечисляет страницы в порядке:

```json
"pages": ["pages/guidelines", "data-widget/index"]
```

Первой открывается `pages/guidelines`, а `data-widget/index` добавлен в `pages`
специально, чтобы файл гарантированно попал в пакет. Как страница виджет не
запускается.

### 3.2. Онбординг `pages/guidelines.js`

При старте:

```js
state: {
  is_enabled: keyboard.isEnabled(),
  is_selected: keyboard.isSelected(),
  ...
}
```

`build()` выбирает один из экранов:

1. `!is_enabled` → инструкция «включите клавиатуру» + `keyboard.gotoSettings()`.
2. `!is_selected` → инструкция «выберите через globe» + кнопка «Show Keyboard».
3. Иначе → экран «всё готово» + тест ввода.

`onResume()` перечитывает `isEnabled/isSelected`, очищает и пересобирает страницу.
Тест ввода использует `createKeyboard({ onComplete, onCancel })`.

### 3.3. Виджет `data-widget/index.js`

```
onInit
  └─ activateDefaults(): скрыть status bar на square
  └─ new Preloader().show()

build
  └─ delayedBuild(50): дать прелоадеру отрисоваться

delayedBuild
  ├─ new MultitapHandler(this)
  ├─ new InputFieldManager(this, styles)
  ├─ new KeyboardRenderer(this, styles)
  ├─ new KeyboardHandlers(this)
  ├─ cursor_pos = full_text.length
  ├─ слой 1: FILL_RECT (фон)
  ├─ слой 2: STROKE_RECT (разделители)
  ├─ слой 3: InputFieldManager.createSingleLineInputField()
  ├─ слой 4: renderT9Grid(), renderIconButtons()
  ├─ updateKeyboardVisuals(), updateConfirmCancelButton()
  ├─ updateKeyboardState()
  ├─ t9_engine.init() (async)
  └─ preloader.hide()

onResume
  ├─ system_text = keyboard.getTextContext()
  ├─ если отличается: full_text = system_text, cursor в конец,
  │  сброс T9-состояния, keyboard.clearBuffer()
  ├─ updateSingleLineDisplay()
  ├─ renderScrollablePredictions([])
  └─ updateInputEmptyState()

onDestroy
  ├─ clearTimeout: multitap, longpress, prediction
  ├─ inputFieldManager.destroy()
  ├─ clearTimeout: scroll_reset_timer
  └─ preloader.destroy()
```

Особенности:

- `onPause` не реализован.
- `onResume` сбрасывает T9-состояние, если системный текст изменился.
- `t9_engine.init()` запускается после отрисовки, чтобы не блокировать UI.

---

## 4. Модель состояния

`DataWidget.state` — обычный объект, без реактивности; все изменения делаются
вручную через методы менеджеров.

| Поле | Смысл |
| --- | --- |
| `full_text` | Локальная копия текста; синхронизируется с системой |
| `cursor_pos` | Позиция курсора в `full_text` (0..length) |
| `cur_sequence` | Набранная T9-последовательность (цифры) |
| `candidates_arr` | Текущие кандидаты |
| `caps_mode` | `OFF / FIRST / ON / LOCK` |
| `keyboard_mode` | `T9 / NUMBERS / EMOJI` |
| `is_debug` | Флаг отладочной отрисовки |
| `cur_multitap_key` | Последняя нажатая цифра для multitap |
| `multitap_idx` | Индекс в списке букв/символов |
| `multitap_timer` | Таймер фиксации pending-символа |
| `longpress_timer` | Общий таймер долгого нажатия |
| `prediction_timer` | Debounce поиска кандидатов |
| `lastkey_time` | Время последнего нажатия (debounce) |
| `pending_char` | Символ, который ещё не вставлен в `full_text` |
| `is_in_multitap_mode` | Пользователь циклит буквы одной клавиши |
| `has_pending_char` | Есть ли `pending_char` |
| `is_input_empty` | Пустой ли ввод (для check/cancel) |
| `confirm_cancel_btn` | Ссылка на виджет кнопки |
| `ui.*` | Ссылки на все созданные виджеты |
| `is_scrolling_predictions` | Флаг прокрутки кандидатов |
| `scroll_offset` | Смещение ленты кандидатов |

`ui` хранит:

- `input_field_widget`, `cursor_widget`, `input_overlay`;
- `candidate_widgets_arr`, `prediction_widgets`, `prediction_touch_overlay`;
- `key_btns_arr`, `key_grid_map`;
- `shift_btn`, `mode_btn`, `smiley_btn`, `confirm_cancel_btn`;
- `emoji_btns`, `symbol_overlays`;
- `preloader_widget`, `loading_widget`, `loading_timer`;
- debug-бордеры.

---

## 5. Отрисовка

### 5.1. Порядок слоёв (z-order)

```
1. FILL_RECT                 фон на весь экран (0x2a2a2c)
2. STROKE_RECT × 2           верхний/нижний разделители (0x555555)
3. TEXT + FILL_RECT + overlay
                             поле ввода, курсор, прозрачный слой клика
4. TEXT × 2 на каждую клавишу
                             цифра (маленькая, серая) + буквы (белые)
5. FILL_RECT                 прозрачный hitbox клавиши
6. IMG + FILL_RECT           иконки и их увеличенные hitbox-ы
7. FILL_RECT + TEXT          кандидаты (фон + слово)
8. FILL_RECT                 прозрачный overlay ленты кандидатов
9. BUTTON × 12               emoji-сетка (создаётся при входе в режим)
10. TEXT                     symbol overlays для NUMBERS-режима
11. debug-виджеты            только при is_debug
```

### 5.2. Поле ввода

`InputFieldManager.createSingleLineInputField()`:

- `TEXT` с `styles.input_field`, ширина `max_width * 2` — обходной путь для
  широкого `❤️`;
- `FILL_RECT` курсора шириной 2 px, высотой `text_size + 4`, **зелёный**
  `0x00FF00`;
- прозрачный `FILL_RECT` поверх поля для клика;
- мигание курсора: 500 ms, alpha 255/80; во время multitap — постоянно видим.

`max_width` вычисляется как:

```js
backspace.x - input_field.x - px(4)
```

То есть поле заканчивается перед кнопкой backspace.

### 5.3. Сетка T9

Геометрия:

```js
btn_w = (grid.w - 2 * grid.col_gap) / 3
btn_h = (grid.h - 3 * grid.row_gap) / 4
```

Жёстко заданная раскладка:

```js
[
  ['1.,?', '2abc', '3def'],
  ['4ghi', '5jkl', '6mno'],
  ['7pqrs', '8tuv', '9wxyz'],
  ['0', '', '*']
]
```

Для каждой клавиши создаются:

1. `TEXT` цифры (серый, `olay_text_size`);
2. `TEXT` букв (белый, `text_size`);
3. debug-бордер (опционально);
4. прозрачный `FILL_RECT` с обработчиками.

На square-экране применяются вертикальные сдвиги `sq_num_y_shift` и
`sq_let_y_shift`, чтобы цифра и буквы не наезжали.

### 5.4. Иконки и hitbox-ы

`renderIconButtons()` создаёт:

| Иконка | Действие | Особенность |
| --- | --- | --- |
| `numbers` | T9 ↔ NUMBERS | В NUMBERS показывает `t9.png` |
| `voice` | голосовой ввод | Если недоступен — `no_voice.png`, handler пустой |
| `shift` | OFF/ON, long → LOCK | Hitbox 2.0×1.5 |
| `backspace` | удалить, long → очистить всё | — |
| `smiley` | EMOJI ↔ T9 | Hitbox 1.5×1.5, в emoji меняется на `t9.png` |
| `confirm/cancel` | submit / cancel | Один `IMG`, `src` меняется по `is_input_empty` |
| `globe` | short SWITCH, long SELECT | Системный переключатель |
| `space` | пробел | Short и long сейчас одинаковы |

Для `mode`, `shift`, `smiley` создаётся отдельный прозрачный `FILL_RECT`
увеличенного размера; сама картинка остаётся маленькой.

### 5.5. Лента кандидатов

`renderScrollablePredictions(predictions)`:

- до 5 кнопок;
- кнопка 85×32, gap 8, side margin 50;
- первая кнопка фон `0x252525`, остальные `0x1B1B1B`;
- текст 15 px: первая белая, остальные `0xA7A7A7`;
- для round вычисляется безопасная ширина по хорде окружности на высоте бара;
- для square `available_width = container_w + floor(device_width / 2)`, поэтому
  лента может уходить за экран и прокручиваться;
- прозрачный overlay ловит `CLICK_DOWN / MOVE / CLICK_UP`;
- свайп > 15 px прокручивает, тап < 300 ms и < 15 px выбирает кандидата.

Важно: `createScrollablePredictionBar()` с `VIEW_CONTAINER` в файле есть, но
**не используется**. Реальная прокрутка — ручная, через пересчёт координат.

### 5.6. Emoji

`renderEmojiGrid()`:

- использует те же 3×4 ячейки, что и T9;
- скрывает цифры/буквы/hitbox-ы клавиш;
- создаёт `BUTTON` для каждого непустого элемента `EMOJI_MAP`;
- `EMOJI_MAP` — 12 элементов, один `null`, итого 11 кнопок;
- кнопки кэшируются в `ui.emoji_btns` и потом только показываются/скрываются.

Страниц, категорий и недавних emoji нет.

### 5.7. NUMBERS-режим и символы

`updateKeyboardVisuals()` при `keyboard_mode === NUMBERS`:

- в `letter_text` кладёт цифру;
- скрывает маленький `num_text`;
- создаёт `symbol_overlays` — серые `TEXT` над клавишами;
- текст overlay = `NUMBER_SYMBOL_MAP[digit].slice(1).join('')`;
- заменяет hitbox клавиши на новый (старый скрывает).

Примеры `NUMBER_SYMBOL_MAP`:

```js
'1': ['1', '.', ',', '?', '!']
'2': ['2', '@', '#', '$']
'3': ['3', '%', '&', '_']
'4': ['4', '+', '-', '=']
'5': ['5', '/', '\\', '|']
'6': ['6', '[', ']', '{', '}']
'7': ['7', '<', '>', '^']
'8': ['8', ';', ':', '~']
'9': ['9', '`', '°', '±']
'0': []
'*': []
```

В T9-режиме symbol overlays скрыты, видны цифра и буквы.

### 5.8. Layout-файлы

`zosLoader:./[name].[pf].layout.js` выбирает `index.r.layout.js` или
`index.s.layout.js` в зависимости от платформы.

Round (`r`, design width 480):

| Элемент | Координаты |
| --- | --- |
| Фон | `0,0 480×480`, `0x2a2a2c` |
| Поле ввода | `x70 y70 w350 h40` |
| Сетка | `x110 y140 w260 h320`, gap 8 |
| Лента кандидатов | `x40 y10 w400 h50` |
| Numbers | `x21 y141` |
| Voice | `x12 y214` |
| Shift | `x31 y309` |
| Backspace | `x350 y60` |
| Smiley | `x403 y132` |
| Confirm/Cancel | `x408 y203` |
| Globe | `x395 y286` |
| Space | `x208 y394` |

Square (`s`, design width 390):

| Элемент | Координаты |
| --- | --- |
| Поле ввода | `x12 y64 w300 h50` |
| Сетка | `x111 y126 w257 h241`, row gap 32, col gap 16 |
| Лента кандидатов | `x78 y0 w233 h50` |
| Backspace | `x328 y59` |
| Voice | `x20 y133` |
| Smiley | `x20 y206` |
| Numbers | `x16 y293` |
| Globe | `x16 y352` |
| Shift | `x123 y394` |
| Space | `x205 y380` |
| Confirm/Cancel | `x304 y375` |

---

## 6. Потоки событий

### 6.1. Нажатие клавиши T9

`setupKeyTouchHandler(key_data)`:

```
CLICK_DOWN
  ├─ is_pressed = true
  ├─ highlight: alpha 60
  └─ longpress_timer = 700 ms
       └─ если всё ещё нажато: handleLongPress()

MOVE
  └─ если палец вышел за bounds: cancelPress() + fade

CLICK_UP
  ├─ очистить longpress_timer
  ├─ если не long и < 700 ms и прошло > 50 ms с прошлого:
  │    handleShortPress()
  └─ fadeKey()
```

`handleShortPress()`:

```js
if (mode === NUMBERS)          handleNumberPress(digit)
else if (digit === '1')        handleSymbolPress()
else if (digit === '0')        handleNumberPress('0')
else                           handleT9KeyPress(digit)
```

`handleLongPress()` всегда вызывает `handleNumberPress(digit)`, то есть вставляет
цифру напрямую (для `*` — `*`).

### 6.2. Универсальная кнопка

`setupUniversalButtonHandler(btn, id, shortCb, longCb)`:

- `CLICK_DOWN` — запускает `longpress_timer` (700 ms), если есть `longCb`;
- long — вызывает `longCb()` и сбрасывает `is_pressed`;
- `CLICK_UP` — если короткое и прошло > 50 ms, вызывает `shortCb()`.

Общий `state.longpress_timer` используется всеми кнопками; при одновременном
нажатии двух кнопок таймер перезаписывается.

### 6.3. Клик по полю ввода

`handleInputFieldClick(info)`:

1. `relative_x = info.x - input_field.x`;
2. `findCursorPositionFromClick(relative_x)` перебирает допустимые позиции
   (с учётом суррогатных пар) и выбирает ближайшую по `getCursorXPosition`;
3. фиксирует pending-символ, очищает `cur_sequence`;
4. ставит курсор, обновляет состояние.

### 6.4. Кандидаты

- `CLICK_DOWN` запоминает `x` и время.
- `MOVE` при `|dx| > 15` вызывает `handlePredictionScroll(dx)` и сдвигает
  `start_x`.
- `CLICK_UP` при `< 300 ms` и `< 15 px` вызывает `handlePredictionTap(x, y)`.
- `handlePredictionTap` вычисляет индекс кнопки по геометрии и вызывает
  `selectCandidateByIndex(index)`.

### 6.5. Смена режима

`handleModeSwitch()`:

```
commitPendingChar()
t9_engine.cancel()
T9 → NUMBERS → T9
EMOJI → NUMBERS
updateKeyboardVisuals()
updateKeyboardState()
vibrate()
```

`handleEmojiMode()`:

```
commitPendingChar()
EMOJI ↔ T9
updateKeyboardVisuals()
updateKeyboardState()
vibrate()
```

### 6.6. Выбор кандидата

`selectCandidateByIndex(index)`:

1. Берёт `word` из `candidates_arr`.
2. Считает `chars_to_remove = cur_sequence.length + (has_pending_char ? 1 : 0)`.
3. Ищет начало текущего слова, двигаясь назад **только по пробелам**.
4. Заменяет слово на `word + ' '`.
5. `keyboard.clearBuffer()`, `keyboard.backspace(actual_chars_to_remove)`,
   `keyboard.inputText(word + ' ')`.
6. Сбрасывает `scroll_offset`, `cur_sequence`, обновляет caps и UI.

Ограничение: поиск начала слова только по пробелам, поэтому слово с
приклеенной пунктуацией может замениться некорректно.

### 6.7. Ввод слова (упрощённо)

```
нажатие 4
  cur_sequence = '4'
  keyboard.inputBuffer('4', white, green)
  pending_char = 'g'
  таймер 1200 ms

нажатие 3 (до таймера)
  commitPendingChar() → вставляет 'g' в full_text
  cur_sequence = '43'
  keyboard.inputBuffer('43', ...)
  pending_char = 'd'

пауза 1200 ms
  commitPendingChar() → вставляет 'd'
  cur_sequence остаётся '43'
  кандидаты для '43' показываются в ленте
```

То есть T9-последовательность и уже вставленные буквы могут расходиться;
`getTypedPrefixForSequence()` учитывает этот префикс при капитализации
кандидатов.

---

## 7. Ввод, multitap и caps

### 7.1. T9

`MultitapHandler.handleT9KeyPress(digit)`:

- если это новая цифра — добавляет её в `cur_sequence` и вызывает
  `keyboard.inputBuffer(seq, white, green)`;
- если та же цифра нажата повторно в течение 1200 ms — циклит
  `pending_char` по `T9_LETTER_MAP[digit]`;
- иначе фиксирует предыдущий pending и ставит новый;
- ставит таймер 1200 ms на фиксацию pending;
- обновляет отображение.

`T9_LETTER_MAP`:

```js
2: abc, 3: def, 4: ghi, 5: jkl,
6: mno, 7: pqrs, 8: tuv, 9: wxyz,
0: 0, *: ['*', '#']
```

### 7.2. Символы на `1`

`handleSymbolPress()` использует:

```js
SYMBOL_MAP['1'] = ['.', ',', '?', '!', "'", '"', '1', '-', '(', ')']
```

Логика та же, что у T9: повторное нажатие циклит символ. После фиксации
`.`/`!`/`?` последовательность очищается.

### 7.3. Цифры и символы в NUMBERS

`handleNumberPress(digit)`:

- `0` и `*` вставляются сразу и сбрасывают multitap;
- для остальных: первый клик вставляет цифру и запускает multitap;
- повторный клик в течение 1200 ms заменяет последний символ на следующий из
  `NUMBER_SYMBOL_MAP[digit]` через `backspace(1)` + `inputText(char)`.

### 7.4. Caps

`CAPS_MODES = OFF / FIRST / ON / LOCK`.

- `FIRST` — заглавная только первая буква; после символа → `OFF`.
- `ON` — заглавная следующая; после символа → `OFF`.
- `LOCK` — все заглавные.
- `handleShift`: `OFF → ON`, `FIRST → OFF`, `ON → OFF`, `LOCK → OFF`.
- `handleCapsLock`: `LOCK`.
- `handleSpace`: если после пробела предыдущий символ `. ! ?`, ставит `FIRST`.

`commitPendingChar` проверяет несуществующий `CAPS_MODES.ALL_CAPS` — ветка
мертвая, но не ломает логику.

### 7.5. Backspace

`handleBackspace()`:

1. Фиксирует pending, сбрасывает multitap.
2. Если курсор в 0 — выход.
3. Определяет, сколько UTF-16 единиц удалить:
   - `❤️` = `0x2764 + 0xFE0F` → 2;
   - суррогатная пара `0xD800–0xDBFF` + `0xDC00–0xDFFF` → 2;
   - иначе 1.
4. Обновляет `full_text` и `cursor_pos`.
5. В T9-режиме пересобирает `cur_sequence` из текущего слова
   (`rebuildT9Sequence`), иначе очищает буфер.
6. Обновляет UI, вибрирует.

### 7.6. Пробел, Enter, Cancel, Globe, Voice

| Метод | Поведение |
| --- | --- |
| `handleSpace` | commit pending, вставить `' '`, очистить sequence, авто-cap после `. ! ?` |
| `handleSubmit` | commit, `syncFullTextToSystem`, очистить sequence, `sendFnKey(ENTER)` |
| `handleCancel` | `sendFnKey(CANCEL)` |
| `handleGlobeShortPress` | commit, sync, clear buffer/sequence, `sendFnKey(SWITCH)` |
| `handleGlobeLongPress` | commit, sync, clear buffer/sequence, `sendFnKey(SELECT)` |
| `handleVoicePress` | если доступно: commit, clear, `switchInputType(VOICE)` |
| `handleSelect` | commit, clear buffer/sequence, `sendFnKey(SELECT)` |
| `handleClearAll` | сброс всего, `keyboard.clearInput()`, caps = FIRST |

`syncFullTextToSystem()`:

```js
const system_text = keyboard.getTextContext();
if (system_text !== full_text) {
  keyboard.clearInput();
  keyboard.inputText(full_text);
}
```

Для длинного текста это две тяжёлые операции подряд.

---

## 8. T9-движок и словарь

### 8.1. Данные

`T9Engine` хранит:

| Поле | Назначение |
| --- | --- |
| `dictionary` | массив слов |
| `seq_cache` | `Map<"seq_max", words[]>` — кэш ответов |
| `freq_map` | `Map<word, count>` — частота (обучение) |
| `seq_map` | `Map<seq, words[]>` — слова по последовательности |
| `prefix_idx` | `Map<prefix, seq[]>` — все последовательности с данным префиксом |
| `pending_arr` | очередь запросов |
| `is_processing` | флаг обработки |
| `cur_seq` | текущая последовательность |
| `cancel_flag` | отмена устаревшего запроса |
| `is_ready` | готов ли индекс |
| `ready_callbs_arr` | отложенные запросы до готовности |

### 8.2. Построение индекса

`init()` → `setTimeout(0)` → `buildSeqMap()`:

1. Для каждого слова считается `wordToSeq(word)`.
2. Слова группируются в `seq_map`.
3. Каждая группа сортируется:
   - по частоте (`freq_map`) убыванию;
   - по длине возрастанию;
   - по алфавиту.
4. Для каждой последовательности строятся все префиксы:
   `prefix_idx[prefix].push(seq)`.

`wordToSeq`:

- приводит A–Z к a–z;
- берёт только буквы из `L2D_MAP`;
- небуквенные символы игнорирует.

### 8.3. Поиск

`getSuggestions(seq, typed_prefix, max_results, callback)`:

1. Если индекс не готов — кладёт запрос в `ready_callbs_arr`.
2. Если `seq` изменился — очищает очередь и ставит `cancel_flag`.
3. Кладёт запрос в `pending_arr`.
4. `processNext()` берёт **последний** запрос и запускает
   `getSuggestionsChunked`.

`getSuggestionsChunked`:

1. Проверяет `seq_cache`.
2. Берёт точные совпадения из `seq_map`.
3. Если не хватает — идёт по `prefix_idx.get(seq)` (все последовательности,
   начинающиеся с `seq`) и добавляет слова более длинных последовательностей.
4. Работает чанками по 20 последовательностей через `setTimeout(0)`, чтобы не
   блокировать UI.
5. Останавливается, когда набрано `max_results`, чанки кончились или 5 чанков
   подряд не дали новых слов.
6. Кэширует результат.
7. Применяет капитализацию по `typed_prefix`.

### 8.4. Ранжирование и обучение

- Частота используется только при построении `seq_map` на старте.
- `recordUsage(word)` увеличивает `freq_map` и очищает `seq_cache`, но **не
  пересортировывает** `seq_map`. Поэтому обучение почти не влияет на порядок.
- `freq_map` не сохраняется между запусками.

### 8.5. Словарь

`dictionary.js` — около 500 самых частых английских слов + ручные добавления
(`hello`, `thanks`, `zepp`, `amazfit`, ...) + числа + тех-слова. Размер ~5 KB.
Русского словаря нет.

### 8.6. Ограничения движка

- `seq_cache` не ограничен по размеру.
- `prefix_idx` хранит все префиксы всех последовательностей — память растёт
  с словарём.
- Нет ленивой загрузки по языкам.
- Нет ограничения на длину слова/последовательности.
- Нет сохранения обучения.
- Нет next-word/частотных подсказок.

---

## 9. `safe-keyboard.js`

Обёртка загружает API так:

```js
const zos_ui = __$$R$$__('@zos/ui');
if (zos_ui && zos_ui.keyboard) { ... }
```

Если метод недоступен — пишет предупреждение и использует fallback.

| Метод | Fallback |
| --- | --- |
| `setContentRect` / `getContentRect` | локальный объект |
| `getTextContext` | `''` |
| `inputText` | дописывает в локальную строку |
| `backspace` | обрезает локальную строку |
| `clearInput` | очищает локальную строку |
| `sendFnKey` | эмулирует backspace/enter/switch/select |
| `inputBuffer` / `getBuffer` / `clearBuffer` | локальная строка |
| `switchInputType` | no-op |
| `gotoSettings` | `router.launchApp({ url: 'Settings_keyboardScreen' })` |
| `checkVoiceInputAvailable` | `false` |
| `isEnabled` / `isSelected` | `true` |

Константы `BACKSPACE / ENTER / SWITCH / SELECT / CANCEL` берутся из API или
задаются числами 1–5.

---

## 10. Ресурсы и онбординг

### 10.1. Иконки

`assets/default.r/kb_icons`:

| Файл | Размер |
| --- | --- |
| `blank.png` | 64×64 |
| `cancel.png` | 64×64 |
| `check.png` | 64×64 |
| `delete.png` | 52×52 |
| `face.png` | 52×52 |
| `globe.png` | 64×64 |
| `no_voice.png` | 52×52 |
| `num.png` | 59×30 |
| `shift_off.png` | 32×32 |
| `shift_on.png` | 32×32 |
| `shift_on_caps.png` | 32×32 |
| `t9.png` | 47×32 |
| `voice.png` | 52×52 |

`default.s` — те же имена, другие картинки под square.

### 10.2. Онбординг

`pages/guidelines.js` использует `VIRTUAL_CONTAINER` с flex-layout и `vp()`
(пересчёт px в vw/vh от 480). Три состояния:

1. **Enable** — картинка `guidelines/keyboard_setting.png`, кнопка
   `keyboard.gotoSettings()`.
2. **Select** — картинка `guidelines/keyboard_enable.png`, кнопка
   «Show Keyboard» → `createKeyboard`.
3. **Ready** — «You're all set», кнопки «Show Keyboard» и «Exit».

`createElement` поддерживает вложенные контейнеры, `removeElement` рекурсивно
удаляет виджеты.

### 10.3. `app.json`

- `configVersion: v3`;
- `appId: 1095465` — **только пример**; наш `appId` выдаёт
  https://console.zepp.com/ при создании приложения, использовать чужой нельзя;
- `permissions: ["device:os.input.method", "data:os.device.info"]`;
- `runtime.apiVersion.minVersion: "4.2"`;
- `data-widget.widgets` — один виджет `English`, `ability: en-US`, `type: 2`;
- `platforms`: `{st:"r", dw:480}`, `{st:"s", dw:390}`;
- `i18n`: `en-US`, `zh-CN`.

---

## 11. Известные ограничения и баги примера

| # | Проблема | Где | Влияние | Направление исправления |
| --- | --- | --- | --- | --- |
| 1 | Только `en-US` | `app.json` | Нет русского в системном списке | Добавить `ru-RU` ability + внутренний переключатель |
| 2 | Нет RU-раскладки/словаря | `keyboard-config`, `dictionary` | Русский ввод невозможен | `keymaps.js`, `dict-ru.js` |
| 3 | Зелёный акцент | `input-field-manager`, `multitap-handler`, `keyboard-handlers` | Не соответствует строгому стилю | Заменить `0x00FF00` на белый |
| 4 | Кнопка voice всегда | `keyboard-renderer` | Лишняя кнопка в регионе без голоса | Удалить блок и ресурс из продукта |
| 5 | Подпись `1.,?` | `keyboard-renderer` | Не видно `!` и других символов | Генерировать подпись из `SYMBOL_MAP` |
| 6 | `*` в T9 не символьная | `keyboard-config`, `keyboard-renderer` | Нет `#` и символов | Сделать `*` полноценной символьной клавишей |
| 7 | Нет настроек в виджете | — | Нельзя быстро сменить язык/сбросить обучение | Кнопка `⚙` → overlay |
| 8 | Узкая стрелка Shift | assets 32×32 | Плохо нажимается/читается | Новый спрайт шире + hitbox |
| 9 | 12 emoji, без страниц | `keyboard-config`, `keyboard-renderer` | Мало смайликов | Каталог + страницы + recent |
| 10 | Нет переноса строки | `keyboard-handlers` | Enter только отправляет | Long-press space → `inputText('\n')` |
| 11 | Одна строка с обрезкой | `input-field-manager` | Неудобно при длинном тексте | Viewport + панорамирование/многострочность |
| 12 | `display_info.offset` undefined | `updateCursorPosition` | Потенциальный NaN | Убрать/переписать метод |
| 13 | `scroll_offset` не сбрасывается | `renderScrollablePredictions` | Кандидаты могут быть сдвинуты | Сбрасывать при новой sequence |
| 14 | `createScrollablePredictionBar` не используется | `keyboard-renderer` | Мёртвый код | Удалить или задействовать после проверки |
| 15 | `recordUsage` не влияет на порядок | `t9-engine` | Обучение бесполезно | Пересортировка/boost при запросе |
| 16 | Неограниченные кэши | `t9-engine` | Рост памяти | LRU + лимиты |
| 17 | `handleSubmit` делает clear+input | `keyboard-handlers` | Тормоза на длинном тексте | Синхронизировать только при расхождении |
| 18 | Preloader interval 1 ms | `preloader` | Лишняя нагрузка | 30–60 ms |
| 19 | `platforms` 480/390, не 466 | `app.json` | Нет точной адаптации к 466 | Добавить 466 |
| 20 | `CAPS_MODES.ALL_CAPS` нет | `multitap-handler` | Мёртвая ветка | Удалить |
| 21 | Общий `longpress_timer` | `keyboard-renderer` | Гонки при двух кнопках | Локальные таймеры |
| 22 | Пересоздание hitbox-ов | `createSymbolOverlays` | Лишние виджеты | Переиспользовать |

---

## 12. Что переиспользовать, а что заменить

### 12.1. Переиспользовать

- Каркас `DataWidget` и порядок слоёв.
- `safe-keyboard.js` с feature detection.
- Паттерн прозрачных hitbox-ов.
- `Preloader` (с уменьшенной частотой spinner).
- `font-atlas` и кэш ширин.
- Ручную прокрутку кандидатов (без `VIEW_CONTAINER`).
- Обработку суррогатов/`❤️`.
- Раздельные layout-файлы `r`/`s`.

### 12.2. Заменить

- Жёсткую раскладку `['1.,?', ...]` → `keymaps.js` + автоподписи.
- Зелёный акцент → `helpers/theme.js` (белый).
- Voice-блок → удалить.
- Односрочный input с обрезкой → viewport + scroll.
- 12 emoji → каталог + страницы.
- Словарь 500 слов → `dict-en.js` / `dict-ru.js` + `suggest.js`.
- `recordUsage` без эффекта → обучение с boost и LRU.
- `handleSubmit` → отдельный submit + newline.

### 12.3. Добавить

- `language.js` — выбор языка ввода + системный язык UI.
- `keymaps.js` — EN/RU, символы, легенды.
- `storage.js` — настройки, обучение, recent emoji.
- `settings.js` — модель настроек (`defaultLang`, `t9DelayMs`, haptics).
- `i18n.js` — строки UI по системному языку, fallback EN.
- `emoji-catalog.js` — категории и страницы.
- `settings-overlay.js` — настройки по кнопке `⚙`.
- `suggest.js` — объединение T9 + обучение + частотные/next-word.
- `theme.js` — монохромная тема.
- Тесты в `test/`.
- `tools/build-dictionaries.mjs` — 5–10 тыс. слов/язык.

---

# Часть II. Целевая архитектура нашей клавиатуры

## 13. Общая картина

Мы сохраняем каркас примера, но развязываем ответственность:

```
DataWidget (data-widget/index.js)
│  state: text, cursor, lang, mode, caps, sequence, viewport, candidates
│
├── language.js        выбор en/ru (setting + getLanguage) + UI language
├── keymaps.js         EN/RU T9, символы, легенды
├── storage.js         settings / learned / recent emoji
├── emoji-catalog.js   категории, страницы, recent
├── settings.js        модель настроек (defaultLang, t9DelayMs, haptics)
│
├── multitap-handler.js
├── keyboard-handlers.js
├── input-field-manager.js   viewport, курсор, arrows, scroll, newline
│
├── keyboard-renderer.js     keys, icons, candidates, emoji, settings
├── settings-overlay.js      настройки поверх клавиатуры
│
├── engine/
│   ├── t9-engine.js         seq → candidates
│   ├── suggest.js           merge + rank + limits
│   ├── dict-en.js           5–10k
│   └── dict-ru.js           5–10k
│
├── helpers/i18n.js          UI-строки по системному языку
└── safe-keyboard.js
```

Принципы:

- UI не решает, как вводить текст; handlers вызывают input-слой.
- Движок не знает про виджеты и системный ввод.
- Язык ввода и раскладка — данные, а не `if` по всему коду.
- Язык UI — отдельно, только через `helpers/i18n.js`; не зависит от языка
  ввода.
- Все лимиты (кандидаты, кэши, обучение, emoji, словарь) — в одном месте.
- Все настройки — через `storage.js` (`t9.settings.v1`).
- Все размеры — через `px()`, все цвета — через `theme.js`.

## 14. Целевая структура файлов

```
/
├── AGENTS.md
├── app.js
├── app.json
├── package.json
├── jsconfig.json
├── assets/
│   ├── default.r/
│   └── default.s/
├── helpers/
│   ├── required.js
│   ├── theme.js
│   ├── i18n.js           # UI-строки по системному языку
│   └── log.js
├── pages/
│   ├── index.js          # онбординг + тест ввода
│   ├── settings.js       # язык, T9 delay, haptics, reset, about
│   └── privacy.js
├── data-widget/
│   ├── index.js
│   ├── index.r.layout.js
│   ├── index.s.layout.js
│   ├── modules/
│   │   ├── safe-keyboard.js
│   │   ├── keyboard-config.js
│   │   ├── keymaps.js
│   │   ├── language.js
│   │   ├── storage.js
│   │   ├── settings.js
│   │   ├── emoji-catalog.js
│   │   ├── multitap-handler.js
│   │   ├── input-field-manager.js
│   │   ├── keyboard-renderer.js
│   │   ├── keyboard-handlers.js
│   │   ├── settings-overlay.js
│   │   ├── font-atlas.js
│   │   └── preloader.js
│   └── engine/
│       ├── t9-engine.js
│       ├── suggest.js
│       ├── dict-en.js
│       └── dict-ru.js
├── tools/
│   ├── build-dictionaries.mjs   # 5–10k слов/язык, источники и лицензии
│   └── validate-emoji.mjs
├── test/
│   ├── keymaps.test.js
│   ├── language.test.js
│   ├── t9-engine.test.js
│   ├── suggest.test.js
│   └── input.test.js
└── docs/
    ├── ARCHITECTURE.md
    ├── PROJECT_PLAN.md   # предыдущая версия
    ├── DEVELOPMENT.md
    └── spikes/
```

`reference/`, `first-view/`, `docs/` — не трогаем; в пакет они попадать не
должны (проверить `zeus build`).

## 15. Контракты модулей

| Модуль | Вход | Выход | Не делает |
| --- | --- | --- | --- |
| `safe-keyboard` | вызовы API | значения/fallback | не рисует UI |
| `language` | setting, `getLanguage()` | `en`/`ru` для ввода; `en`/`ru` для UI | не хранит текст |
| `keymaps` | lang, mode | сетка, легенды, наборы символов | не знает про текст |
| `storage` | ключ/значение | данные | не содержит бизнес-логики |
| `settings` | storage | модель настроек | не рисует |
| `i18n` | `ui_lang`, ключ | строка UI | не меняет язык ввода |
| `emoji-catalog` | page/category | массив emoji | не создаёт виджеты |
| `t9-engine` | seq, lang, max | массив слов | не трогает UI/систему |
| `suggest` | seq, prefix, lang, limits | до N кандидатов | не рисует |
| `multitap-handler` | digit, state | pending/commit | не рисует |
| `keyboard-handlers` | действие | изменение state/системы | не рисует напрямую |
| `input-field-manager` | state | виджеты текста/курсора | не ищет слова |
| `keyboard-renderer` | state | виджеты | не решает, как вводить |
| `settings-overlay` | state/storage | виджеты настроек | не меняет текст |
| `index.js` | lifecycle | сборка/координация | не содержит бизнес-логики |

## 16. Ключевые решения

### 16.1. Единый источник раскладки и подписей

`keymaps.js` содержит:

```js
T9_LAYOUT = {
  en: { '2': 'abc', ..., '9': 'wxyz' },
  ru: { '2': 'абвг', '3': 'дежз', '4': 'ийкл', '5': 'мноп',
        '6': 'рсту', '7': 'фхцч', '8': 'шщъы', '9': 'ьэюя' }
}

SYMBOL_SETS = {
  '1': ['.', ',', '?', '!', ':', ';', '-', '(', ')', '"', "'"],
  '*': ['*', '#', '+', '=', '/', '\\', '|', '~', '^', '°', '±'],
  ...
}
```

Правила:

- Видимая подпись клавиши **генерируется** из фактического набора.
- Если символы не влезают — показываем первые N и `…`.
- `1` обязательно показывает `!`.
- `*` показывает свои символы, а не пустоту.
- В NUMBERS-режиме подписи берутся из `NUMBER_SYMBOL_MAP`.
- Для RU в набор `1` добавляется `ё`; поиск нормализует `ё → е`.

### 16.2. Монохромная тема

`helpers/theme.js`:

```js
export const COLORS = {
  BG:        0x141416,
  SURFACE:   0x1E1E20,
  SURFACE_2: 0x2A2A2C,
  TEXT:      0xFFFFFF,
  TEXT_DIM:  0x9A9A9A,
  SEPARATOR: 0x4A4A4A,
  ACCENT:    0xFFFFFF,  // вместо зелёного
  PRESSED:   0xFFFFFF,  // с alpha 25–40
};
```

- Курсор — белый.
- Подчёркивание T9 (`inputBuffer`) — белое.
- Первый кандидат — белый текст на `SURFACE_2`; остальные — `TEXT_DIM`.
- Нажатие — белая подсветка с alpha, без зелёного/синего.
- Иконки — белые/монохромные; voice не используется.

### 16.3. Поле ввода и длинный текст

Целевое поведение:

- Полный текст хранится в `full_text` и в системе; системное поле — источник
  истины.
- В UI показывается **viewport** вокруг курсора, а не обрезанный хвост.
- Курсор всегда видим: при вводе/перемещении viewport сдвигается с запасом
  2–3 символа.
- Стрелок нет: точная навигация — тапом по графеме, прокрутка — свайпом,
  автоследование — при вводе и выборе кандидата.
- Свайп по полю — панорамирование (влево/вправо; вверх/вниз при многострочном
  preview); тап — постановка курсора к ближайшей графеме.
- Если платформа поддерживает `\n` в `TEXT`, preview многострочный
  (2–3 строки) с вертикальной прокруткой; иначе одна строка + маркер `↵` и
  горизонтальная панорама.
- Для производительности:
  - кэш ширин символов;
  - ограничение preview ~256 символами вокруг курсора;
  - полный текст не режется, режется только отображение;
  - не пересчитывать весь текст на каждый кадр.

### 16.4. Перенос строки

- Отдельной клавиши `↵` нет: сетка остаётся в геометрии reference.
- Short space → пробел; long space (700 ms) → `keyboard.inputText('\n')`
  (проверить на устройстве).
- `✓`/`✕` остаются для submit/cancel; они не заменяют newline.
- Если целевое поле однострочное и `\n` не поддерживается — документируем
  поведение и выбираем fallback: пробел, submit или отключение long-press
  space. Layout при этом не меняется.

### 16.5. Настройки: overlay + страница

Настройки обязательны в v1.0. Два входа:

1. **Внутри клавиатуры:** кнопка `⚙` → overlay; long space — newline.
2. **В приложении:** `pages/settings.js`.

Состав:

- язык ввода по умолчанию: `System / Русский / English`;
- **задержка T9:** `500 / 750 / 1000 / 1500 ms`, default `1000`; управляет
  commit pending и окном multitap, но не long-press (700 ms) и не debounce
  кандидатов (150 ms);
- haptics on/off;
- сброс обучения;
- очистка недавних emoji;
- about/privacy;
- опционально «System settings» → `keyboard.gotoSettings()`.

Правила:

- Overlay создаётся лениво и переиспользуется; закрытие — тап вне/кнопка.
- Long-press space вставляет newline и не открывает настройки.
- Язык интерфейса — системный, не язык ввода (см. 16.10).
- Изменения применяются сразу и сохраняются в `t9.settings.v1`.

### 16.6. Удаление voice

- Удалить блок voice из `renderIconButtons`.
- Удалить `handleVoicePress` из продукта.
- Не вызывать `checkVoiceInputAvailable()` при сборке UI.
- Освободившийся слот слева (round) отдать `⚙`; правую колонку оставить:
  `⌫`, `😊`, `✓/✕`, `🌐`.
- `😊` остаётся во втором ряду справа, как в reference.
- Пустую ячейку нижнего ряда сетки (`0 _ *`) оставить пустой или под `*`.
- `voice.png`/`no_voice.png` в продукт не копировать (в `reference` оставить).

### 16.7. Стрелка Shift

- Новые спрайты `shift_off/on/caps` шире: 44×32 или 48×32, белые.
- Обновить `x` в layout, чтобы центр совпадал.
- Hitbox оставить увеличенным (1.5–2.0×).
- Проверить, что не перекрывает `⚙`/`🌐`/space на 466, 480 и 390.

### 16.8. Emoji

- `emoji-catalog.js` — категории (smileys, gestures, hearts, animals, food,
  travel, objects, symbols) и страницы по 12.
- Всего 120–200 emoji; точный размер — после проверки рендера.
- 12 `BUTTON`-виджетов переиспользуются; страницы листаются свайпом.
- Recent — LRU до 12, хранится в `storage`.
- Backspace удаляет emoji целиком (суррогаты, `❤️`, по возможности ZWJ).
- Если какой-то emoji не рендерится — убрать из каталога, не показывать «тофу».

### 16.9. Словарь, автодополнение и переполнение

Источники кандидатов:

1. T9 exact + prefix (основной).
2. Learned words (boost).
3. Частотные слова (когда sequence пуст — опционально).
4. Next-word пары (опционально, v1.1).

Лимиты по умолчанию:

| Параметр | Лимит |
| --- | --- |
| Слов в словаре | 5 000–10 000 на язык (старт: 5 000 EN / 5 000 RU) |
| Видимых кандидатов | 5 |
| Генерируемых кандидатов | 20 |
| `seq_cache` | 256, LRU |
| `prefix_cache` | 128, LRU |
| Learned words | 500 на язык |
| Recent emoji | 12 |
| Emoji на страницу | 12 |
| Emoji в каталоге | 200 |
| Next-word пар | 2000 на язык |
| Символов preview | 256 вокруг курсора |
| Длина слова | 32 |
| Длина sequence | 32 |

Правила переполнения:

- Кандидаты дедуплицируются, сортируются, берутся первые 5; остальные
  доступны свайпом (до 20).
- При новой sequence `scroll_offset` сбрасывается.
- Кэши — LRU, очищаются при смене языка.
- Learned words — LRU, сохраняются debounced; при переполнении вытесняются
  самые старые/редкие.
- Emoji — только текущая страница в виджетах; каталог — данные.
- Preview — окно, полный текст не ограничивается.
- Словарь — 5–10 тыс. слов на язык, жёсткий лимит; слова с недопустимыми
  символами отбрасываются.

### 16.10. Язык ввода и язык UI

- `resolveLanguage(setting, systemCode)`:
  - `en` → en;
  - `ru` → ru;
  - `system` → `systemCode === 4 ? ru : en`.
- `resolveUiLanguage(systemCode)`:
  - `4` → ru;
  - `2` → en;
  - иначе en (fallback).
- `getLanguage()` читается в `onInit` и `onResume`.
- Globe short — переключение EN/RU внутри клавиатуры; long — системный picker.
- При переключении: commit pending, очистить sequence, перерисовать клавиши,
  не трогать уже введённый текст.
- `ability: [en-US, ru-RU]` — проверить; если не поддерживается, оставить
  `en-US` и переключать внутри.
- Язык UI (страницы, overlay, toasts) — всегда системный и **не** зависит от
  `defaultLang`/globe; строки — через `helpers/i18n.js`.
- `state.language` — только язык ввода; `state.ui_language` — только UI.

### 16.11. Хранение

```js
't9.settings.v1' = {
  defaultLang: 'system', // 'system' | 'ru' | 'en'
  t9DelayMs: 1000,       // 500 | 750 | 1000 | 1500
  haptics: true,
  learnedEnabled: true
}

't9.learned.v1' = {
  en: ['hello', 'meeting'],
  ru: ['привет', 'встреча']
}

't9.recentEmoji.v1' = ['😊', '👍']
```

- `localStorage`, если доступен и общий для страниц/виджета (Phase 0).
- Fallback — настройки только в памяти виджета; страницы показывают
  предупреждение.
- Повреждённые данные → дефолты, без падения.
- Сохранение — debounce 500 ms + onDestroy.

### 16.12. Производительность

| Метрика | Цель |
| --- | --- |
| Холодный старт виджета | ≤ 700 ms |
| Первый рендер | ≤ 1 s |
| Обновление кандидатов | ≤ 150 ms |
| Память после 1000 нажатий | стабильна |
| Словарь | 5–10 тыс. слов/язык |
| Размер пакета | ≤ 3 MB |
| Количество виджетов | ≤ 120 |

Меры:

- индексы строить чанками, не блокировать UI;
- словарь 5–10 тыс. слов/язык грузить лениво по языку;
- кэши ограничить;
- не создавать виджеты в цикле без пула;
- spinner — 30–60 ms, не 1 ms;
- длинный текст — viewport, не пересчёт всего текста на каждый кадр.

### 16.13. Раскладка: варианты и решение

Выбран **вариант B** — без стрелок, в геометрии `reference`:

- слева: `?123`, `⚙`, `⇧`;
- справа: `⌫`, `😊`, `✓/✕`, `🌐`;
- снизу: space;
- сетка: `1–9`, `0`, `*`, одна пустая ячейка;
- short space — пробел, long space — newline;
- short `🌐` — EN/RU, long `🌐` — системный picker;
- `⚙` — настройки, `✓/✕` — submit/cancel.

Почему:

- дополнительный нижний ряд не помещается на круглый экран, а `reference` уже
  использует оптимальную сетку;
- все функции остаются в существующих слотах: 3 слева, 4 справа, space снизу;
- свайп/тап + автоследование viewport закрывают длинный текст без стрелок;
- long-press space даёт newline без отдельной клавиши `↵`.

Отклонённые варианты:

- **A — стрелки `←`/`→` + `↵` в сетке:** не влезает в лимиты reference,
  требует лишних кнопок/перекомпоновки.
- **C — язык/настройки на long-press `0`/`*`:** конфликтует с long-press цифр
  и прячет функции.

Финальное решение фиксируется в `AGENTS.md` (раздел 3.3).

### 16.14. appId и Zepp Console

- `appId` выдаёт https://console.zepp.com/ при создании приложения; локально
  он не генерируется.
- Записать значение в `app.json` → `app.appId`.
- **Не использовать `1095465`** из `reference`.
- Временный placeholder допустим только для локальной сборки; перед
  `zeus preview` и публикацией `appId` должен совпадать с Console.

## 17. Целевая модель состояния

| Поле | Смысл |
| --- | --- |
| `full_text` | Полный текст |
| `cursor_pos` | Позиция курсора |
| `language` | Язык ввода: `en` / `ru` |
| `ui_language` | Язык интерфейса: `en` / `ru` (системный, fallback EN) |
| `default_language` | `system` / `ru` / `en` |
| `t9_delay_ms` | Задержка T9: 500 / 750 / 1000 / 1500 |
| `keyboard_mode` | `T9` / `NUMBERS` / `EMOJI` / `SETTINGS` |
| `caps_mode` | `OFF` / `FIRST` / `ON` / `LOCK` |
| `cur_sequence` | T9-последовательность |
| `pending_char` | Недописанный символ |
| `candidates_arr` | До 20 кандидатов |
| `candidate_page` | Страница ленты |
| `scroll_offset` | Смещение ленты |
| `viewport_start` | Начало видимого окна текста |
| `viewport_lines` | Для многострочного preview |
| `emoji_page` | Страница emoji |
| `emoji_category` | Категория |
| `settings_open` | Открыт ли overlay |
| `is_input_empty` | Пустой ввод |
| `ui.*` | Ссылки на виджеты |

## 18. Поток данных

1. `onInit`: загрузить `t9.settings.v1`, определить язык ввода и системный
   язык UI, показать preloader.
2. `build`: создать менеджеры, отрисовать слои, запустить ленивую загрузку
   словаря (5–10k).
3. Нажатие клавиши → handler → input-слой → обновить `full_text`/`sequence`;
   T9 delay берётся из настроек.
4. `suggest` → `t9-engine` + learned + frequent → до 20 кандидатов → рендер 5.
5. Выбор кандидата → заменить слово → `keyboard.backspace/inputText` →
   обновить состояние.
6. Space/Enter/Globe/`⚙`/свайп/тап → commit/sync/newline/настройки/курсор →
   обновить viewport.
7. `onResume`: перечитать `getTextContext`, настройки, язык ввода и UI;
   синхронизировать без потери ввода.
8. `onDestroy`: сохранить обучение/настройки, очистить таймеры и виджеты.

## 19. Матрица тестов

| Категория | Проверки |
| --- | --- |
| Устройства | 466×466, 480×480, 390×390; simulator + реальные |
| Языки | system EN/RU, setting system/ru/en, globe; UI на системном языке |
| Ввод | пусто, коротко, > 500 символов, курсор в начале/середине/конце |
| T9 | exact, prefix, нет кандидатов, caps, `ё`, апостроф, дефис |
| Режимы | T9, NUMBERS, EMOJI, настройки |
| Клавиши | shift/caps, backspace tap/long, space, long space (newline), `⚙`, enter, cancel |
| Настройки | язык, T9 delay, haptics, reset, recent; persist |
| Emoji | вставка, backspace, страницы, recent, отсутствие «тофу» |
| Lifecycle | init/build/pause/resume/destroy, переход в системную и обратно |
| Ошибки | нет API, нет словаря, битые настройки, мало памяти |
| Производительность | старт, кандидаты, память после 1000 нажатий; 5k/10k |
| Регрессия | 10 smoke-сценариев после каждой фазы |

## 20. Открытые вопросы

1. `appId` — получить в https://console.zepp.com/ после создания приложения.
2. Настройки — **решено:** overlay + страница приложения.
3. Перенос строки — **решено:** long-press space → `inputText('\n')`;
   отдельной клавиши `↵` нет.
4. Словари — **решено:** 5–10 тыс. слов/язык; старт по 5k.
5. Источник и лицензия EN/RU-словарей — открыто.
6. Размер emoji-каталога и набор категорий — 120–200, уточнить.
7. `0` — **решено:** цифра `0`.
8. Square 390 — **решено:** поддерживаем; `reference` это умеет.
9. Нужны ли next-word подсказки в v1 — открыто.
10. Включать ли haptics по умолчанию — открыто.
11. Задержка T9 — **решено:** 500/750/1000/1500 ms, default 1000.
12. Раскладка — **решено:** вариант B (16.13).
