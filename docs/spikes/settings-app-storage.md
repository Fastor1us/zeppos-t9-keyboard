# Spike: Does the Zepp OS "Settings App" (phone-side) share storage with the watch-side app?

**Question:** Can the phone-side Settings App (configured via `module.setting.path` in
`app.json`, rendered inside Zepp App) write data that the watch-side Mini Program /
data-widget (keyboard widget) reads back from `localStorage` on next launch — i.e. is
there one shared key namespace across the phone Settings App, the watch pages and the
watch widget? Per official Zepp documentation only.

**Status of this document:** facts only, no product decisions. All quotes are copied
verbatim from docs.zepp.com (English unless marked `zh-CN`).

---

## 1. What the "Settings App" is, and where its data lives

### 1.1 `app.json` registration (`module.setting`)

Source: <https://docs.zepp.com/docs/reference/app-json/> ("Mini Program Configuration"),
`module: object` table:

> - `setting: object` — "The configuration of Settings App module." (min version `v2`)
>   - Properties: `path` (string, **YES** required) — "The path of Settings App."

The same page lists the sibling modules: `page` (Device App pages), `app-widget`
(shortcut cards), `secondary-widget`, `watch-widget`, `watchface`, `app-side`
("The configuration of companion module" — the Side Service), `app-service`
(Background Service, v3), `app-event` (System Event Listening, v3).

### 1.2 Where the Settings App runs

Source: <https://docs.zepp.com/docs/guides/framework/app-settings/intro/> ("Settings App — Introduction"):

> "The Settings App runs on Zepp Mobile, has UI interaction capabilities, and supports calls to the Settings App API."

Chinese (`zh-CN`, <https://docs.zepp.com/zh-cn/docs/guides/framework/app-settings/intro/>): identical meaning — 「设置应用」运行在 Zepp 移动端.

The overall architecture page (<https://docs.zepp.com/docs/guides/architecture/arc/>, "Overall Architecture") states the same for the whole app:

> "The complete Mini Program includes Device App, Settings App and Side Service."
> - "Device App — The Device App runs on a watch device ... The operating system of the watch device is Zepp OS"
> - "Settings App(optional) — Settings App runs in the Zepp App on mobile devices — Settings App draws UI by calling render function"
> - "Side Service(optional) — Side Service runs in the Zepp App on mobile devices — Side Service can communicate with external servers through Fetch API"

### 1.3 Settings App storage = `settingsStorage`, persisted **in Zepp App (phone)**

Source: <https://docs.zepp.com/docs/reference/side-service-api/settings-storage/> ("Settings Storage API"):

> "The settingsStorage API can store data persistently in the Zepp App."

> tip: "Both the 'Side Service' and the 'Settings App' can access the data stored via `settingsStorage`."
> "The event system of `settingsStorage` can be used to communicate between the two ends."

The Settings App receives it via `props.settingsStorage` (`AppSettingsPage` build
signature, see <https://docs.zepp.com/docs/guides/framework/app-settings/register/>):

> "Call the SettingsStorage API via `props.settingsStorage` for the purpose of data updates, view updates, and communication with companion services, see [SettingsStorage API](/docs/reference/side-service-api/settings-storage/)."
> info: "The Settings app is responsive, executing the `build` lifecycle function to re-render the view whenever the data in `SettingsStorage` changes."

API surface: `setItem(key, value)`, `getItem(key)`, `length`, `removeItem(key)`,
`clear()`, `toObject()`, plus `addListener('change', ...)` — which the docs say is
**only** for the Side Service ("This API only needs to be used in the Side Service.
The Settings App is 'responsive' to data changes in `settingsStorage`...").

Chinese architecture page is even more explicit that there is exactly **one**
settingsStorage per mini program, shared by Settings App and Side Service
(<https://docs.zepp.com/zh-cn/docs/guides/architecture/arc/>, 「伴生服务」与「设置应用」通过 Settings Storage API 进行通信):

> 「小程序中只存在一个 Settings Storage，图中为了更好地表示 get 和 set 两条数据路径，故绘制了两个 Settings Storage 图例」
> ("There is only one Settings Storage in the Mini Program; the two Settings Storage legends in the figure are drawn only to better show the get and set data paths.")

So: **the phone-side `settingsStorage` is a single namespace shared by the
phone-side Settings App and the phone-side Side Service, persisted in Zepp App on the
phone.** It is *not* the same object as the watch-side `localStorage`.

---

## 2. Is phone-side settingsStorage synchronized to the watch app's storage?

### 2.1 The decisive statement: Device App and Settings App cannot talk directly

Source: <https://docs.zepp.com/docs/guides/architecture/arc/> ("Communication Relationships"):

> "### BLE — BLE is used for communication between Device App and Side Service. The underlying BLE API is not user-friendly, so we provide the [ZML](https://github.com/zepp-health/zml) tool library..."
> (ZML: `this.request`/`onRequest` in Device App, `this.call`/`onCall` in Side Service.)

> "### Settings Storage — Communication between Settings App and Side Service relies on Settings Storage API."
> ("To facilitate the display of data relationships, two Settings Storage are drawn in the figure, which are actually the same thing.")

**caution box (the decisive quote):**

> "Direct communication between 'Device App' and 'Settings App' is not possible and requires a 'Side Service'."

Chinese version (same page, `zh-CN`), 「更多说明」:

> 「警告: 「设备应用」与「设置应用」间不可直接通信，需要借助「伴生服务」」

i.e. watch-side code and phone-side Settings App are **isolated from each other**;
the only documented bridge is the phone-side Side Service, reached from the watch
over BLE (ZML). No page documents any automatic sync of `settingsStorage`
(phone) into the watch app's `localStorage`, nor any "cloud sync" / "app data sync"
for settings.

### 2.2 Watch-side storage is a different API and namespace

Source: <https://docs.zepp.com/docs/guides/best-practice/persistence-storage/> ("Data Persistence", best practice):

> "Data persistence in Mini Programs can be achieved with the help of file system related APIs, i.e. reading and writing files. However, this is more tedious and can be done with the help of [`localStorage` API](/docs/reference/device-app-api/newAPI/storage/localStorage/)."

Source: <https://docs.zepp.com/docs/reference/device-app-api/newAPI/storage/localStorage/> ("LocalStorage"):

> "> Start from API_LEVEL `3.0`."
> "Locally stored key-value pairs, **data cleared after Mini Program uninstallation**. An instance keeps loaded data in memory, making it suitable for repeated reads and writes by reducing repeated file reads."
> "info: permission code: `device:os.local_storage`"
> Constructor: "Create a local storage instance. Uses the Mini Program local storage file by default, or a custom file path."

So the watch-side `localStorage` (`@zos/storage` `LocalStorage`, `device:os.local_storage`
permission, API_LEVEL 3.0+) is an **on-device** per-mini-program file. Nothing on that
page (or the sibling `ShareLocalStorage` / `ShareTypedStorage` / `sessionStorage`
pages, which are watch-internal sharing between app modules) mentions the phone,
Zepp App, or `settingsStorage`.

### 2.3 Documented phone→watch mechanisms (none of them "shared storage")

- **BLE via Side Service (ZML)** — the only documented Device App ↔ phone path
  (architecture page, §"BLE"). Requires a registered `module.app-side` Side Service
  and the ZML library on both ends.
- **settingsStorage events (phone-internal only)** — `addListener('change')` lets the
  Side Service react to Settings App writes; the Settings App re-renders on any
  write. Both ends are phone-side (Zepp App). No doc states these events reach the
  watch.
- **Fetch API** — Side Service → external server (phone-side network), explicitly
  *not* available to the keyboard widget (see 2.5).
- **`data:os.device.info`** — a `permissions` entry in `app.json` (device info, e.g.
  language/`getLanguage`-style data). It is a read-device-info permission, not a
  storage-sync mechanism. No doc ties it to settings sync.
- No doc page found for "cloud sync", "app data sync", or automatic
  phone→watch settings replication.

### 2.4 Key namespace across pages / widget / settings app — documented facts

| Layer | Storage API | Where it lives | Documented sharing |
| --- | --- | --- | --- |
| Watch pages (`pages/`) + watch data-widget | `LocalStorage` / `localStorage` (`@zos/storage`), `device:os.local_storage` | on the watch, "Mini Program local storage file", cleared on uninstall | Same app on the watch (app-wide local storage file); `ShareLocalStorage`/`ShareTypedStorage` exist for watch-internal app↔widget sharing |
| Phone Settings App (`module.setting.path`) | `props.settingsStorage` (`settingsStorage` API) | "persistently in the Zepp App" (phone) | Shared **only** with the phone Side Service (`module.app-side`) — "Both the 'Side Service' and the 'Settings App' can access the data stored via `settingsStorage`" |
| Phone Side Service (`module.app-side`) | `settings.settingsStorage` (+ `addListener`) | same single `settingsStorage` in Zepp App (phone) | Same single namespace as the Settings App (phone-internal) |

Documented isolation: "Direct communication between 'Device App' and 'Settings App'
is not possible and requires a 'Side Service'." There is **no** documented statement
that `settingsStorage` keys appear in the watch `localStorage` (or vice versa).

### 2.5 Keyboard-specific restriction (directly relevant to this project)

Source: <https://docs.zepp.com/docs/guides/keyboard/quick-start/> ("Custom Keyboard — Quick Start", API Limitations):

> "For user privacy protection, the 'Keyboard Widget' **cannot communicate with companion services and cannot use BLE-related APIs**"

So even the one documented phone↔watch bridge (Side Service over BLE) is explicitly
unavailable to a keyboard widget. Combined with 2.1, a keyboard widget has **no
documented path** to read phone-side `settingsStorage` — neither directly nor via a
Side Service.

---

## 3. Exact doc URLs used

- app.json reference (module.setting / module.app-side / module.app-service / module.app-event): <https://docs.zepp.com/docs/reference/app-json/>
- Settings App intro (runs on Zepp Mobile): <https://docs.zepp.com/docs/guides/framework/app-settings/intro/> (zh-CN: <https://docs.zepp.com/zh-cn/docs/guides/framework/app-settings/intro/>)
- Settings App register (`AppSettingsPage`, `props.settingsStorage`): <https://docs.zepp.com/docs/guides/framework/app-settings/register/>
- Settings App JS support: <https://docs.zepp.com/docs/guides/framework/app-settings/js-support/>
- Settings Storage API (persisted in Zepp App; shared by Side Service + Settings App): <https://docs.zepp.com/docs/reference/side-service-api/settings-storage/>
- Overall Architecture (Device App / Settings App / Side Service; BLE; "not directly" caution): <https://docs.zepp.com/docs/guides/architecture/arc/> (zh-CN: <https://docs.zepp.com/zh-cn/docs/guides/architecture/arc/>)
- Side Service intro ("runs in the Zepp App ... persistent storage ... Settings API"): <https://docs.zepp.com/docs/guides/framework/side-service/intro/>
- Data Persistence best practice (watch `localStorage` via `@zos/storage`): <https://docs.zepp.com/docs/guides/best-practice/persistence-storage/>
- LocalStorage API reference (API_LEVEL 3.0+, `device:os.local_storage`, cleared on uninstall): <https://docs.zepp.com/docs/reference/device-app-api/newAPI/storage/localStorage/>
- Custom Keyboard Quick Start (API_LEVEL 4.2; keyboard widget cannot use companion services / BLE): <https://docs.zepp.com/docs/guides/keyboard/quick-start/>
- Custom Keyboard intro: <https://docs.zepp.com/docs/guides/keyboard/intro/>
- GitHub sample index (t9-keyboard sample has no settings/ module; reference copy in this repo matches): <https://github.com/zepp-health/zeppos-samples/tree/main/application/4.2/t9-keyboard>, <https://github.com/zepp-health/zeppos-samples>
- Post-health-data sample (canonical Device App ↔ Side Service ↔ Settings App communication example): <https://github.com/zepp-health/zeppos-samples/tree/main/application/2.0/post-health-data> (linked from the architecture page)

---

## 4. Factual conclusion

**(b) Not documented / separate.**

1. The Settings App is a **phone-side** page (runs inside Zepp App on the phone),
   registered by `module.setting.path` (app.json, min version v2). Its storage is
   `settingsStorage`, which the docs say "can store data persistently **in the Zepp
   App**" — i.e. on the phone, in Zepp App's storage, not on the watch.
2. `settingsStorage` is documented as a **single namespace shared by exactly two
   phone-side components**: the Settings App and the Side Service ("Both the 'Side
   Service' and the 'Settings App' can access the data stored via `settingsStorage`";
   Chinese architecture page: "小程序中只存在一个 Settings Storage"). It is a
   different API and a different namespace from the watch-side `localStorage`
   (`@zos/storage` `LocalStorage`, `device:os.local_storage`, per-mini-program file
   on the watch, cleared on uninstall).
3. The docs **explicitly isolate** the two ends: "Direct communication between
   'Device App' and 'Settings App' is not possible and requires a 'Side Service'"
   (caution box, Overall Architecture). The only documented phone→watch path is BLE
   messaging through the Side Service (ZML: `this.call`/`onCall`,
   `this.request`/`onRequest`).
4. No official page documents any automatic synchronization of phone-side
   `settingsStorage` into the watch app's `localStorage`, no "cloud sync" / "app
   data sync" for settings, and no shared key namespace across phone Settings App,
   watch pages and watch widget. `data:os.device.info` is a device-info read
   permission, not a storage-sync mechanism.
5. For keyboards specifically, even the indirect bridge is closed: the Custom
   Keyboard docs state the keyboard widget "cannot communicate with companion
   services and cannot use BLE-related APIs" (privacy), so there is **no documented
   mechanism at all** for a phone Settings App to get data into a keyboard widget's
   storage.
6. What the docs *do* support (facts, not decisions): phone Settings App writes
   `settingsStorage` → phone Side Service observes via `addListener('change')` and
   re-renders the Settings App `build`; phone↔watch requires the Side Service over
   BLE (ZML); watch-side persistence uses `localStorage`/file system on the device.

**Confidence:** high for the isolation and the separate namespaces (explicit caution
box + two distinct storage APIs with distinct locations). The absence of any
documented sync mechanism is a negative finding from the official docs searched
(English + Chinese docs.zepp.com, app.json reference, framework guides, storage
references, keyboard guides, sitemap crawl); it is not contradicted by any page
found.
