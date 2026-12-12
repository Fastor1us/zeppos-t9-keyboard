# HANDOFF — точка входа для нового чата (контекст ~248k, дальше пишем код)

Сразу читать (истина в порядке приоритета): `AGENTS.md` (главный), затем
`docs/ARCHITECTURE.md` (часть I = как устроен `reference/`, часть II = целевая
архитектура), `docs/DEVELOPMENT.md` (окружение, app.json, симулятор), два факта
в `docs/spikes/dictionary-sources.md` и `docs/spikes/settings-app-storage.md`.

## Статус (закрытые решения, не пересматривать)

- Имя продукта: **T9 Multi Keyboard** (`t9-multi-keyboard`), appId — placeholder
  `1000000` до `zeus preview`; официальное «T9 Keyboard» занято.
- Состоявшиеся решения (grill-раунды): ё в v1.0.0 не вводится (поиск ё=е, цикл 3
  = дежз; long-press любой клавиши = цифра; сенсорная модель «на подумать» в
  `FUTURE.md`), backspace long = очистить всё (пословное удерживание → FUTURE
  v1.x), haptics default on, словарь рамка 2 (wordfreq EN/RU Apache-2.0 +
  CC-BY-SA 4.0, LICENSE+NOTICE в пакет; CC0/PD-пути нет нигде — факт в spike),
  старт каталога emoji ~120, 1–9 по смайлику, `←`/`→` зациклено, центр = номер
  страницы серым + переключатель вкладок, overlay поля 1000 ms (возврат на
  исходную позицию, курсор не двигается), прыжки по краям поля 10 символов/слова
  (`cursorJumpMode/Step` в `t9.settings.v1`, два входа настроек), свайп по полю
  = панорамирование всегда, закрытие = свайп влево ВНЕ поля, одна строка + `↵`,
  `\n` всегда в системное поле, два входа настроек (overlay ⚙ + страница).
- Телефонный Settings App: **в v1.0.0 не поставляется** (пометка — AGENTS §4;
  подробности и цитаты — `docs/spikes/settings-app-storage.md`, единственная
  справка). Телефонного пути для keyboard widget нет (privacy-запрет
  companion/BLE; `settingsStorage` — телефонный). Не возвращаться, не обещать.
- `reference/` — только чтение. Словари без источника/лицензии не коммитить.
  Сеть/BLE/companion не добавлять. Одна дата-виджет, ровно один `appId`.

## Состояние «доки вычищены» (сделано в этом туре; мелочь на добивку)

Вычищено: почему-телефонного-выхода из планов (AGENTS §3.6 абзац удалён),
`RU-EN`/`t9-ru-en` → `Multi` (имена/app.json/заголовки), `телефон`/`phone`
слова убраны из планов (sweep-скрипт в `%TEMP%\opencode\_phone-sweep.ps1`,
ASCII-only). Residuals (пофиксить по желанию, 2 минуты, regex по 6 файлам,
кроме spike-файлов): «модульный Settings App» (косметика после sweep),
«Настройки с входа», «вход↔watch путь». Переписать по-человечески не обязательно
для кода — это фразовая косметика.

## Dedup (незакрыто, можно игнорировать до кода)

ARCHITECTURE.md часть II повторяет AGENTS §3 (настройки/emoji/ё/навигация/
хранилище). Идеал: часть II = «требования см. AGENTS §3», только дельты
(контракты модулей §15, поток §18, состояние §17, карта файлов). Не блокер —
AGENTS источник истины.

## Дальше (шаги для нового чата)

1. (среда, от владельца) Zeus CLI + симулятор/устройство по DEVELOPMENT §1–4;
   appId в Console — только перед `zeus preview` (не блокирует).
2. Phase 0 (2–4 дня): запустить `reference` на симуляторе, заполнить
   `docs/spikes/phase0.md` (чек-лист §6: API_LEVEL≥4.2, ability en-US+ru-RU,
   watch localStorage страницы↔виджет — backbone двух входов настроек;
   кириллица/emoji в TEXT; `inputText('\n')`; 466/480/390 safe-area; viewport
   500+; свайп-зоны; long-space 1000 ms; T9 500–1500; замеры build/поиск/5k-память).
   Факты, уже закрытые документами: телефонный вход (§4/spike), лицензии (spike).
3. Phase 1 (1–2 дня, можно СЕЙЧАС, симулятор не нужен): каркас файлов
   (app.json: имя/appId-placeholder/permissions/minVersion 4.2/вход ability
   en-US+ru-RU/platforms 466+480+390/data-widget один; pages/ скелет;
   data-widget/index.js скелет + safe-keyboard обёртка + theme.js белый акцент;
   keymaps.js РЕЕСТР языков en/ru + SYMBOL_SETS без подписей-спецсимволов на
   T9-клавишах; storage.js ключи t9.* с дефолтами; helpers/i18n, log;
   package.json: тесты+lint+build; `zeus build` зелёный; reference/ и docs/ не
   в .zab — проверить). Модуля `settings/` НЕТ.
4. Фазы 2–10 по AGENTS §6 (порядок и критерии приёмки там уже зафиксированы).

## Не делать (кратко)

- Не патчить прошивку, не глобальная замена системной клавиатуры, не обещать в
  store то, чего платформа не умеет (телефонный вход — из этого списка).
- Не переписывать `reference/`; не коммитить словари без лицензии.
- Не добавлять `VIEW_CONTAINER`/`SCROLL_LIST` без проверки; `keyboard.*` только
  через safe-keyboard, размеры через px(), цвета theme.js, строки i18n.js.

## Имя коммита (предложено, выбрать одно)

- ru: `docs(spec): финализировать спецификацию v1.0.0 (T9 Multi Keyboard)`
- en: `docs: lock v1.0.0 spec — 2-entry settings, no phone entry, T9 Multi Keyboard, ё deferred, field-jump nav`
- (первый код-коммит позже): `feat(scaffold): Phase 1 каркас — app.json/pages/data-widget/keymaps/storage/theme/i18n`

Git перед коммитом: `git status` (только AGENTS.md, docs/* изменены; новых
файлов нет), `git add -A`, commit именем выше, message body = 3 строки итога тура
(решения, справка §4/spike, dedup-дефолт).