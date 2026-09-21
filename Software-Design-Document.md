# Software Design Document (SDD)

> **Applies to:** integration **3.0.x** · branch `HA2026_09_dev` · commit `ef11d3c` ·
> pre-release **3.0.0-beta.1** · Home Assistant **2026.9+**
>
> Design rationale, decisions and requirements live in the
> [Architecture Design Document](Architecture-Design-Document); the visual side is in
> [Workflow Diagrams](Workflow-Diagrams).

---

## 1. Module inventory

```
custom_components/fire_department/
├── __init__.py         159 lines   entry lifecycle, platforms, migration
├── const.py            271 lines   domains, option keys, source catalogue, regions
├── provider.py         842 lines   HA free parsing and normalisation (the core)
├── coordinator.py      167 lines   polling, deduplicated download, bus events
├── entity.py           104 lines   shared entity base (device, availability, attributes)
├── sensor.py            93 lines   count sensors with the mission list as attributes
├── binary_sensor.py     83 lines   "operations running" per active source
├── config_flow.py      347 lines   config flow + options flow (menu with four steps)
├── diagnostics.py       41 lines   config entry diagnostics
├── manifest.json                   domain, version, links, requirements: []
├── strings.json                    translation source (identical to en.json)
├── translations/en.json            English
├── translations/de.json            German
└── brand/                          icon.png, icon@2x.png, logo.png, logo@2x.png

tests/
├── ha_stub.py          571 lines   minimal Home Assistant stand-in
├── test_integration.py 743 lines   22 test functions, 272 assertions
└── fixtures/                       documents in the format of all three sources

dashboard files/                     four ready to paste Lovelace cards + README
```

Total integration code: **2 107 lines** Python (without tests, JSON and assets).

---

## 2. Structural view

```mermaid
classDiagram
    direction LR

    class FireDepartmentConfigFlow {
        +VERSION = 2
        +MINOR_VERSION = 1
        +async_step_user()
        +async_get_options_flow()$
    }
    class FireDepartmentOptionsFlow {
        +async_step_init() menu
        +async_step_general()
        +async_step_sources()
        +async_step_add_page()
        +async_step_remove_page()
        -_save()
    }
    class FireDepartmentCoordinator {
        +sources: list
        +color_scheme: str
        +categories: list
        +max_items: int
        +failed_sources: set
        +last_error: str
        +fetched_at: datetime
        +_async_update_data()
        +_download(session, url)
        +_notify_bus(data)
    }
    class FireDepartmentEntity {
        +rows: list
        +row_count: int
        +available: bool
        +device_info: DeviceInfo
        +source_attributes: dict
        +rows_attributes: dict
    }
    class FireDepartmentSensor {
        +native_value: int
        +extra_state_attributes: dict
    }
    class FireDepartmentActiveBinarySensor {
        +is_on: bool
        +extra_state_attributes: dict
    }

    FireDepartmentSensor --|> FireDepartmentEntity
    FireDepartmentActiveBinarySensor --|> FireDepartmentEntity
    FireDepartmentEntity --|> CoordinatorEntity
    FireDepartmentEntity --> FireDepartmentCoordinator : reads data
    FireDepartmentConfigFlow ..> FireDepartmentOptionsFlow : creates
    FireDepartmentCoordinator ..> provider : parse_source / summarize
```

`provider.py` is deliberately **not** part of this diagram: it is a pure function library
(four parser functions, helpers, aggregation) without classes or state, imported by the
coordinator and the entities.

---

## 3. Interface contracts

### 3.1 `provider.parse_source()`

```python
def parse_source(
    text: str,                    # decoded document
    source: dict,                 # catalogue entry (url, parser, kind, window, filter, expand)
    now: datetime | None = None,  # reference time, defaults to "now" in Europe/Vienna
    scheme: str = "severity",     # colour scheme
    categories: list[str] | None = None,  # category whitelist, None/[] = all
) -> list[dict]:                  # normalised missions, source order
```

Steps: resolve `PARSERS[source["parser"]]` → parse → `apply_row_filter(…, source["filter"])`
→ `expand_units(…)` when `source["expand"] == "units"`. Unknown parser → `ValueError`.

### 3.2 Parser function contract

Every parser has the same signature and is a pure function of its inputs:

```python
def parse_xxx(html: str, source: dict, now: datetime,
              scheme: str = "severity",
              categories: list[str] | None = None) -> list[dict]
```

| Parser id | Document | Recognised columns |
| :--- | :--- | :--- |
| `wastl_incidents` | `Land_EinsatzAktuell.asp`, `Land_EinsatzHistorie.asp` | `[icon] · Leitstelle · Gemeinde · Einsatzart · DD.MM.YYYY [HH:MM]` |
| `wastl_units` | `Land_FFimEinsatz.asp` | `[icon] · Nummer + Gemeinde · Einsatzart · DD.MM.YYYY [< 1 std.]` |
| `ooe` | `einsaetze.ooelfv.at/einsatz/*` | colour chip + `Town (District): Type` + one `<li>` per brigade |
| `stmk_csv` | `Public.aspx?view=24` | `date;assigned_units;tycod;s_name;esz;dgroup;sub_tycod` |

Each parser ends with `_finish(row, source, scheme, categories)`, which fills
`severity`, `color`, `kind`, `window`, `source`, `source_url`, `duration_minutes` and
applies the category filter (returns `False` = drop the row).

### 3.3 Mission dictionary (the normalised model)

Keys without a value are omitted to keep state attributes small.

| Key | Type | Always? | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | str(16) | ✅ | `sha1` of source + timestamp + place + alert text |
| `source`, `source_url` | str | ✅ | Where the row came from |
| `kind` | str | ✅ | `active_operations` / `deployed_fire_brigade` / `completed_missions` |
| `window` | str | ✅ | `live`, `24h`, `month`, `custom` |
| `date` | str | ✅ | As published (`19.09.2026`) |
| `started`, `ended` | ISO str | — | With `Europe/Vienna` offset, when the source publishes a time |
| `duration_minutes` | int | — | Only when `started` **and** `ended` are known |
| `time` | str | — | `HH:MM` as published |
| `age` | str | — | WASTL relative text (`< 1 std.`) |
| `date_only` | bool | — | Source publishes a date without a time (Styria) |
| `station` | str | — | Alerting control centre (NÖ: `Alarmzentrale`, `BAZ Krems/Donau`) |
| `municipality` | str | ✅ | Town / municipality |
| `district`, `district_code` | str | — | Full name (ÖO only) and abbreviation (`BR`, `LB`, …) |
| `type` | str | ✅ | Alert text as published |
| `keyword` | str | — | `B1`, `T1`, `T03V`, `B06`, `SOF1`, `U1` |
| `level` | int | — | Only for single digit keywords (`B1` → 1) |
| `category` | str | ✅ | `fire`, `technical`, `hazardous`, `exercise`, `special`, `other` |
| `severity` | str | ✅ | `high`, `medium`, `low`, `info` |
| `color` | str | ✅ | `#rrggbb` or `None` when the scheme is `none` |
| `source_color` | str | — | Raw colour chip (ÖO: `red`, `yellow`, `blue`) |
| `running` | bool | — | `true` = running, `false` = finished |
| `unit_count` | int | — | Involved brigades (Styria: `assigned_units`) |
| `units` | list[dict] | — | `{name, code, started, ended}` per brigade |
| `brigade`, `brigade_code` | str | — | Set on `deployed_fire_brigade` rows |

**Derivation rules**

* `keyword`/`level` ← `^\s*([A-Za-z]{1,4})([0-9]{1,2})([A-Za-z]?)\b`; only a single
  digit is a severity level, so Styrian type numbers (`B06`) do not fake a level.
* `category` ← keyword letter (`B`→fire, `T`→technical, `S`/`G`→hazardous, `U`→exercise,
  `SOF`/`BA`→special), otherwise keyword text search, otherwise the ÖO colour chip.
* `severity` ← `exercise` → `info`; `level ≥ 2` → `high`; `level == 1` → `medium`;
  `level == 0` → `low`; no level → `medium` for fire, otherwise `low`. The ÖO chip
  (`red`/`yellow`/`blue`) overrides it, because it is the operator's own assessment.
* `color` ← `color_for(scheme, category, severity, source, source_color)`.

### 3.4 `const.build_sources()`

```python
def build_sources(options: dict) -> list[dict]
```

`options[CONF_SOURCES]` (`{kind: source id}`) is expanded through `SOURCES`; user defined
`options[CONF_PAGES]` entries become `id: "custom_<index>"` sources with
`label`/`url`/`parser`/`kind`/`window`/`filter`/`expand`. Duplicates (same URL + parser +
filter) are dropped, so the shared Styrian CSV stays a single source.

### 3.5 Coordinator contract

| Member | Meaning |
| :--- | :--- |
| `data` | `{source_id: [mission, …]}` newest first |
| `failed_sources` | ids whose URL could not be read in the last cycle |
| `last_error` | `"<url>: <ExceptionType>: <message>"` or `None` |
| `fetched_at` | UTC timestamp of the last successful cycle |
| `_async_update_data()` | Raises `UpdateFailed` **only** when no source could be read |

### 3.6 Entity contract

| Member | Sensor | Binary sensor |
| :--- | :--- | :--- |
| state | `row_count` | `is_on = row_count > 0` |
| `unique_id` | `<entry>_<source id>` | `<entry>_<source id>_active` |
| `translation_key` | the kind (`active_operations`, …) | `active_operations` |
| `available` | `last_update_success` **and** source present in `data` | same |
| attributes | `source_attributes` + `rows_attributes` + kind specifics | count, `by_category`, `latest_incident`, `source_attributes` |
| device | one `DeviceInfo` per entry (`entry_type: service`) | same device |

`rows_attributes` = `count`, `incidents` (capped), `truncated`, `max_items`,
`latest_incident`, `by_category`, `by_district`, `by_keyword`, `brigades`,
`filter_categories`, `color_scheme`, `color_legend`.
`source_attributes` = `source_id`, `source_url`, `source_parser`, `source_window`,
`source_label`, `fetched_at`, `last_error`.
Kind specifics: history sensors add `average_duration_minutes` + `average_duration`,
active sensors add `longest_running`.

### 3.7 Bus events

| Event | Fired when | Payload |
| :--- | :--- | :--- |
| `fire_department_new_incident` | an id appears in an **active** source that was not there before | `entry_id`, `source`, `region`, `incident` |
| `fire_department_incident_closed` | an id disappears from an **active** source | same |

The first refresh of a coordinator only primes the id cache, so a Home Assistant restart
does not replay the whole mission list as "new".

---

## 4. Component design

### 4.1 `__init__.py` — entry lifecycle

* `PLATFORMS = (Platform.SENSOR, Platform.BINARY_SENSOR)`.
* `async_setup_entry`: `build_sources(entry.options)` → `FireDepartmentCoordinator` →
  `async_config_entry_first_refresh()` → `entry.runtime_data = coordinator` →
  forward platforms → register `add_update_listener(async_reload_entry)`.
  No sources configured → error log and `return False`.
* `async_unload_entry`: `async_unload_platforms`. The coordinator is shut down
  automatically (`config_entry.async_on_unload(self.async_shutdown)` in HA core).
* `async_reload_entry`: `hass.config_entries.async_reload(entry.entry_id)` — this is the
  "reload" behind every options change and behind **⋮ → Reload**.
* `async_migrate_entry`: v1 → v2 (see §5.5). Future versions are refused.

### 4.2 `config_flow.py`

* `FireDepartmentConfigFlow(VERSION=2, MINOR_VERSION=1)`; `async_step_user` offers name,
  federal state (`SUPPORTED_REGIONS` only), interval, colour scheme and category filter.
  `async_set_unique_id(region)` + `_abort_if_unique_id_configured()` → one entry per
  state. `async_create_entry(title=name, data={}, options={…})` — everything lives in the
  options, `data` stays empty on purpose.
* `FireDepartmentOptionsFlow(OptionsFlow)` — no `__init__` argument, the config entry is
  read through the `self.config_entry` property *after* initialisation. `async_step_init`
  shows a menu with `general`, `sources`, `add_page`, `remove_page`; every sub-step calls
  `_save()` → `async_create_entry(title="", data=self._options)`, which finishes the flow
  and triggers the reload listener.
* Validation: URL must start with `http(s)://` (`invalid_url`), parser must be in
  `PARSERS` (`invalid_parser`); `remove_page` aborts with `no_pages` when nothing is
  configured.

### 4.3 `const.py`

Option keys, defaults (`DEFAULT_UPDATE_INTERVAL = 30`, `DEFAULT_MAX_ITEMS = 25`,
`DEFAULT_COLOR_SCHEME = "severity"`), limits (`MIN_UPDATE_INTERVAL = 5`,
`MAX_UPDATE_INTERVAL = 720`, `MAX_MAX_ITEMS = 200`), the three kinds with icons,
`PARSERS`, the **nine source definitions** in three regions, `REGIONS`,
`SUPPORTED_REGIONS`, `REGION_LABELS` (device model), `build_sources()` and the two event
names. Category constants are re-exported from `provider` so both modules agree.

### 4.4 `provider.py`

**4.4.1 Decoding** — `decode_bytes(raw, charset_hint)`: honour a plausible declared
charset, else try UTF-8, else cp1252, else UTF-8 with replacement. `iso-8859-1` hints are
ignored because servers label cp1252 content that way. A BOM is stripped.

**4.4.2 HTML tables** — `TableParser(HTMLParser)` collects `<tr>`/`<td>` rows into
`_Cell` objects (text, attributes, inline elements `b`/`strong`/`a`/`li`). It copes with
unclosed `<li>` (flushed on the next `<li>` or the parent end tag), void tags, unquoted
attributes and nested unknown elements. `parse_html_rows()` filters empty rows,
`_is_header()` drops rows whose cells are exactly `Zeit`, `Feuerwehr` or `Einsatzart`.

**4.4.3 Parsers**

* `parse_wastl_incidents` / `parse_wastl_units` — find the cell containing a timestamp
  (`_WASTL_TS_RE`) at index ≥ 3 / ≥ 2 and derive the other columns **relative to that
  index**, so an extra column does not break the mapping. The brigade cell
  `140302 Gemeinde` is split into `brigade_code` and `brigade`.
* `parse_ooe` — two cell rows: the chip carries `background-color` → `source_color`; the
  second cell provides the municipality (`<b>`), district code (`<a>` text) and full
  district name (`<a title>`); `<li>` entries give per-brigade times. `_ooe_end()`
  reconstructs the day for the short end time (`15:10 – 15:34`) and rolls over midnight.
* `parse_stmk_csv` — `csv.DictReader(delimiter=";")`; `running = assigned_units > 0`,
  `keyword` from `sub_tycod`, `district_code` from `dgroup` (no full district name is
  published in this feed), `date_only = True`.

**4.4.4 Normalisation** — `split_keyword`, `category_for`, `severity_for`, `color_for`,
`color_legend`, `_finish`, `make_id`, `_resolve_year` (year guessing for `DD.MM.`),
`humanize_duration`.

**4.4.5 Post-processing** — `apply_row_filter` (`ongoing`/`closed` via the `running`
flag), `expand_units` (mission → one row per brigade, used by ÖO and Styria),
`summarize` (four counters), `sort_rows` (newest first).

### 4.5 `coordinator.py`

* `__init__(hass, entry, sources, interval, color_scheme, categories, max_items)` sets
  `self.sources` etc. and calls `super().__init__(…, config_entry=entry,
  update_interval=timedelta(minutes=interval))` — required for
  `async_config_entry_first_refresh()`.
* `_async_update_data()`:
  1. `async_get_clientsession(hass)` (shared, never closed by the integration),
  2. build the set of unique URLs (`dict.fromkeys`) and download each **once**,
  3. record failures per URL, set `failed_sources` and `last_error`,
  4. parse per source, `sort_rows`, keep going on parser errors,
  5. `UpdateFailed` when nothing could be read, otherwise `fetched_at = utcnow()` and
     `_notify_bus(data)`.
* `_download()` — 20 s timeout (`asyncio.timeout`), non-200 → `UpdateFailed`,
  > 2 MiB → `UpdateFailed`, charset extracted from `Content-Type`, `decode_bytes`.
* `_notify_bus()` — per active source, compare `{id: row}` with the previous cycle, fire
  the two events, seed the cache silently on the first run.

### 4.6 `entity.py`

`FireDepartmentEntity(CoordinatorEntity)` holds `entry`, `source`, `source_id` and adds:
`rows`, `row_count`, `available` (own source!), `device_info`
(`DeviceEntryType.SERVICE`, `configuration_url` = source URL, model = region label),
`source_attributes`, `rows_attributes` (including the `max_items` cap and
`truncated` flag).

### 4.7 `sensor.py`

One `FireDepartmentSensor` per configured source; `native_value = row_count`,
`state_class = MEASUREMENT`, icon per kind, `should_poll = False`. Custom sources get
`_attr_name = label` instead of a translation key. Adds `average_duration_minutes` /
`average_duration` for history sources and `longest_running` (oldest mission with a
timestamp) for active sources.

### 4.8 `binary_sensor.py`

One `FireDepartmentActiveBinarySensor` per **active** source: `is_on = row_count > 0`,
`device_class = SAFETY`, `icon = mdi:fire-alert`, attributes = count, `by_category`,
`latest_incident`, source metadata.

### 4.9 `diagnostics.py`

Returns entry metadata (title, version, minor version, options), the effective source
list, update interval, colour scheme, filter, `max_items`, `last_update_success`,
`failed_sources`, `last_error`, `fetched_at` and per source `count` plus the first two
rows. No credentials exist, so nothing needs redaction; mission data is public.

---

## 5. Dynamic behaviour

### 5.1 Initial setup

```mermaid
sequenceDiagram
    autonumber
    participant HA as Home Assistant
    participant Init as __init__.py
    participant Coord as coordinator
    participant Src as Source (HTTPS)
    participant Ent as sensor and binary sensor

    HA->>Init: async_setup_entry(entry)
    Init->>Init: build_sources(entry.options)
    Init->>Coord: FireDepartmentCoordinator(...)
    Init->>Coord: async_config_entry_first_refresh()
    Coord->>Src: GET each unique URL (20 s timeout)
    Src-->>Coord: HTML / CSV
    Coord->>Coord: decode_bytes -> parse_source -> sort_rows
    Coord-->>Init: data {source_id: [missions]}
    Init->>HA: entry.runtime_data = coordinator
    Init->>Ent: async_forward_entry_setups(sensor, binary_sensor)
    Ent->>Ent: one entity per source (+ binary per active source)
    Init->>HA: add_update_listener(reload on options change)
```

### 5.2 Update cycle

Every `update_interval` minutes the coordinator repeats the download/parse/notify cycle.
Entities read `coordinator.data` — they never fetch themselves (`should_poll = False`).
`homeassistant.update_entity` on any entity triggers the same cycle.

### 5.3 New and finished mission detection

```mermaid
flowchart LR
    A[cycle N-1: cache ids] --> C{compare per active source}
    B[cycle N: current ids] --> C
    C -->|id only in N| D[fire new_incident]
    C -->|id only in N-1| E[fire incident_closed]
    C -->|unchanged| F[nothing]
    G[first refresh] --> H[seed cache silently]
```

### 5.4 Options change

`async_step_*` → `_save()` → `async_create_entry` → HA writes the options → the update
listener calls `async_reload_entry` → unload + `async_setup_entry` again with the new
sources/interval/colours. Entities keep their `unique_id`, so history and dashboards stay
intact; entities whose source was removed are cleaned up by Home Assistant.

### 5.5 Migration 1.x/2.x → 3.0

`async_migrate_entry` runs before setup for `version == 1`:

1. read the legacy `pages` list (each `{name, url, type}`),
2. map `type` → parser (`incidents` → `wastl_incidents`, `departments` → `wastl_units`),
3. match the URL against `SOURCES`; a match becomes a **source id preset**,
4. everything else is kept as a **custom source** with the kind derived from the legacy
   name (`active_operations`, `deployed_fire_brigade`, `completed_missions`, otherwise
   history),
5. if nothing matched, fall back to the Lower Austrian defaults so the entry still works,
6. fill in the new options (`color_scheme`, `filter_categories`, `max_items`,
   `update_interval`) and update the entry to `version = 2, minor_version = 1`.

### 5.6 Custom sources

`add_page` builds `{name, url, parser, kind, window, filter?}`; `build_sources` turns it
into a source with `id = "custom_<index>"` and the user label as entity name.
`remove_page` filters by index. Because custom sources use the same parsers and the same
coordinator, they automatically get colouring, filtering, aggregates and events.

---

## 6. Error handling matrix

| Condition | Detection | Reaction |
| :--- | :--- | :--- |
| HTTP != 200 | `_download` | URL marked failed, `last_error`, others continue |
| Timeout > 20 s | `asyncio.timeout` | same |
| Body > 2 MiB | `_download` | same |
| Undecodable bytes | `decode_bytes` fallback chain | worst case UTF-8 with replacement, parsing still runs |
| Unknown parser id | `parse_source` | `ValueError`, logged as exception, source skipped |
| Unexpected markup | row/parse guards | affected rows skipped, other rows survive |
| No timestamp cell found | parser | row skipped (header rows too) |
| All sources failed | coordinator | `UpdateFailed` → entities unavailable, HA retries |
| Own source failed | `entity.available` | only that entity unavailable |
| Category filter removes everything | `_finish` | sensor state `0`, `count = 0` — legitimate |
| Attributes too large | `max_items` cap | list truncated, `truncated: true` |
| Bad URL / parser in the options | flow validation | form error, nothing saved |
| Entry with no usable source | `async_setup_entry` | error log, `return False` |

---

## 7. Localisation

* `strings.json` is a byte-identical copy of `translations/en.json` (verified by the test
  suite); `translations/de.json` is the German version.
* Keys: `config.step.user.*`, `config.abort.already_configured`, `config.error.*`,
  `options.step.{init,general,sources,add_page,remove_page}.*`, `options.abort.no_pages`,
  `options.error.*`, `selector.{region,color_scheme,category,source,parser,kind,window,
  row_filter}.options.*`, `entity.{sensor,binary_sensor}.*`.
* `errors` are provided in **both** `config.error` and `options.error`, because Home
  Assistant resolves the namespace from the flow type.
* The test suite fails when a `translation_key` used in `config_flow.py` has no entry in
  either language, or when an option (`SUPPORTED_REGIONS`, `COLOR_SCHEMES`, `PARSERS`,
  `KINDS`, `WINDOWS`, `SOURCES`, categories) is not translated.

---

## 8. Build, verification and release

### 8.1 Test harness without Home Assistant

```bash
python tests/test_integration.py        # 22 test functions, 272 assertions, exit code 0/1
```

* `tests/ha_stub.py` injects minimal `homeassistant.*` modules (`ConfigEntry`, `ConfigFlow`,
  `OptionsFlow`, `DataUpdateCoordinator`, `CoordinatorEntity`, `DeviceInfo`,
  `DeviceEntryType`, selectors, a fake `aiohttp` session, `SensorEntity`,
  `BinarySensorEntity`) and links the submodules so `from homeassistant import …` works.
* Fixtures reproduce the three page formats; the WASTL ones are encoded to `cp1252` on
  purpose to exercise the encoding detection.
* Covered: all four parsers, helpers, filters, colour schemes, `setup_entry`/`unload`/
  `reload`, entity values and attributes, row cap, category filter, events, partial and
  total failure, shared-URL deduplication, custom sources, diagnostics, config flow,
  options flow (all four steps + validation + abort), migration, translations, manifest
  and brand assets.
* `FD_LIBS` may point to a directory with `voluptuous` (needed for the flow schemas).

### 8.2 Live validation

`fd_validate.py` (development helper, not shipped) downloads the nine live source
configurations, parses them and prints counts plus one sample row. Last run: **9/9
configurations parsed, 0 failures, 0 exceptions**.

### 8.3 Brand assets

`brand/icon.png` (256), `icon@2x.png` (512), `logo.png` (1024×256), `logo@2x.png`
(2048×512) — drawn with Pillow at 4× and downsampled with LANCZOS. Since Home Assistant
2026.3 local brand files win over the brands CDN, so no upstream PR is needed.

### 8.4 Release checklist

1. `python tests/test_integration.py` → all green, plus a live validation run.
2. Bump `manifest.json` version and `hacs.json` `homeassistant` minimum.
3. Update `CHANGELOG.md` and, when the data model changed, the migration section of the
   README.
4. Commit on `HA2026_09_dev`, push, create an annotated tag (no `v` prefix).
5. Publish the GitHub release and mark it **pre-release** while it is a beta.
6. Update the wiki: landing page version table, ADD/SDD headers, a new diagram when the
   topology changed.

---

## 9. Coding conventions

* `from __future__ import annotations`, PEP 604 unions, no PEP 695 aliases (the test
  harness also runs on Python 3.11).
* Type hints on every public function; docstrings explain *why*, not *what*.
* No Home Assistant import in `provider.py` — enforced by review, keeps tests trivial.
* Constants and catalogue data live in `const.py`, parsing knowledge in `provider.py`,
  Home Assistant knowledge in the platform modules.
* Private helpers are prefixed with `_`; public API of a module is its top-level
  functions/classes.
* Translations are part of the change, not a follow-up.
* Files are UTF-8; German umlauts are allowed in translations and docs.

---

## 10. Traceability

| Requirement | Implementation | Tests |
| :--- | :--- | :--- |
| FR-1 | `config_flow.async_step_user`, `async_set_unique_id` | `test_config_flow` |
| FR-2 | `const.KINDS`, `sensor.py` | `test_entities`, `test_upper_austria_setup` |
| FR-3 | `binary_sensor.py` | `test_entities` |
| FR-4 | `provider.split_keyword`, `category_for`, `severity_for` | `test_parser_*`, `test_parser_helpers` |
| FR-5 | `provider.color_for`, `color_legend` | `test_parser_upper_austria`, `test_parser_helpers` |
| FR-6 | `provider._finish`, options `filter_categories` | `test_category_filter`, `test_max_items_and_filter` |
| FR-7 | options `general`, coordinator interval | `test_setup_entry` |
| FR-8 | `async_reload_entry` + update listener | `test_setup_entry`, `test_options_flow` |
| FR-9 | `coordinator._notify_bus` | `test_events` |
| FR-10 | options `sources`, `add_page`, `remove_page` | `test_options_flow`, `test_custom_source` |
| FR-11 | `provider.summarize`, `entity.rows_attributes` | `test_entities` |
| FR-12 | `diagnostics.py` | `test_diagnostics` |
| FR-13 | `async_migrate_entry` | `test_migration` |
| FR-14 | `const.SUPPORTED_REGIONS` | `test_config_flow`, `test_translations` |
| NFR-1 | `manifest.json` `requirements: []` | `test_manifest` |
| NFR-2 | coordinator partial failure, `entity.available` | `test_partial_failure`, `test_total_failure` |
| NFR-3 | `max_items` cap | `test_max_items_and_filter` |
| NFR-4 | `dict.fromkeys` URL set | `test_shared_url_is_fetched_once` |
| NFR-6 | translations + strings | `test_translations` |
| NFR-7 | `tests/ha_stub.py`, fixtures | whole suite |

---

## 11. References

* [Architecture Design Document](Architecture-Design-Document)
* [Workflow Diagrams](Workflow-Diagrams)
* [Adding a New Source](Adding-a-New-Source)
* [Archived 2.2.0 documentation](Archive-2.2.0-Design-Documentation)
* [README](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/README.md) ·
  [CHANGELOG](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/CHANGELOG.md)
