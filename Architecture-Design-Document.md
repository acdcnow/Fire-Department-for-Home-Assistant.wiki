# Architecture Design Document (ADD)

> **Applies to:** integration **3.0.x** · branch `HA2026_09_dev` · commit `ef11d3c` ·
> pre-release **3.0.0-beta.1** · Home Assistant **2026.9+**
>
> The archived line is described in
> [Design Documentation 2.2.0](Archive-2.2.0-Design-Documentation).

---

## 1. Purpose and scope

### 1.1 In scope

* Reading **publicly available mission overview pages** of Austrian fire brigade
  organisations and turning them into Home Assistant entities.
* A **declarative source catalogue** that describes address, parser, sensor kind, time
  window and row filter per source, so a new federal state is a data change and not a
  code change.
* **Robust parsing** of hand written, legacy HTML tables and of delimiter separated
  feeds, including the encoding quirks of the individual servers.
* A **normalised mission model** (category, keyword, severity, colour, duration,
  involved brigades) that is identical for every source.
* Home Assistant integration mechanics: config flow, options flow with reload,
  coordinator, sensors, binary sensor, diagnostics, brand assets, migration.

### 1.2 Out of scope

* Authentication — all sources used here are public pages without a login.
* Fire brigade internal systems, alarm dispatch, pager/Funk data or anything that is not
  already published for the general public.
* Automatically publishing mission data to other systems (no MQTT, no REST endpoints).
* Historical long term analysis. The windows of the sources are the limit of the data;
  long term statistics are Home Assistant's business (the sensors are `measurement`).
* Guaranteeing completeness or correctness of the published data — the integration
  mirrors what the organisations publish, nothing more.

---

## 2. Stakeholders and requirements

| Stakeholder | Interest |
| :--- | :--- |
| Home Assistant user in Austria | Live view of the missions around them, automations, dashboards |
| Integration maintainer | Low maintenance effort, sources that can be changed without touching the logic |
| Developer extending the integration | Clear separation between fetching, parsing and entity layer |
| Data source operators (fire brigade servers) | Minimal, polite load — no hammering, identifiable user agent |

### 2.1 Functional requirements

| ID | Requirement | Where implemented |
| :--- | :--- | :--- |
| **FR-1** | One config entry per federal state, created through the UI | `config_flow.py` |
| **FR-2** | Running missions, deployed brigades and mission history as separate sensors | `const.py` (kinds), `sensor.py` |
| **FR-3** | A binary sensor that is `on` while at least one mission is running | `binary_sensor.py` |
| **FR-4** | Every mission carries keyword, category, severity and colour | `provider.py` |
| **FR-5** | Colour scheme selectable per entry (severity, category, source, source colour, off) | options flow, `provider.color_for` |
| **FR-6** | Category filter, so only relevant mission types are shown | options flow, `provider._finish` |
| **FR-7** | Update interval configurable (5–720 min, default 30) | options flow, coordinator |
| **FR-8** | Options changes take effect without a restart (reload) | `__init__.py`, `ConfigEntry.add_update_listener` |
| **FR-9** | Automations can subscribe to new and finished missions | coordinator → `fire_department_new_incident` / `_incident_closed` |
| **FR-10** | Sources can be swapped per sensor, extra sources can be added | options flow (`sources`, `add_page`, `remove_page`) |
| **FR-11** | Aggregated counters (`by_category`, `by_district`, `brigades`, …) for dashboards | `provider.summarize`, `entity.py` |
| **FR-12** | Diagnostics download from the device page | `diagnostics.py` |
| **FR-13** | Existing 1.x/2.x config entries keep working | `async_migrate_entry` |
| **FR-14** | Only federal states with a working source are offered | `const.SUPPORTED_REGIONS` |

### 2.2 Non-functional requirements

| ID | Requirement |
| :--- | :--- |
| **NFR-1** | **Zero Python requirements** — nothing is installed during setup |
| **NFR-2** | A failing source must not take the whole entry down |
| **NFR-3** | Home Assistant state attributes stay below the 16 KiB limit |
| **NFR-4** | At most one request per source URL and refresh cycle (deduplication) |
| **NFR-5** | Requests are identifiable and modest (descriptive user agent, ≥ 5 min interval) |
| **NFR-6** | Everything user visible is translatable (English + German, complete) |
| **NFR-7** | Parsing logic is testable without Home Assistant and without network |
| **NFR-8** | Home Assistant 2026.9 APIs only, no deprecated calls |

---

## 3. Context

### 3.1 Business context

Austrian fire brigades publish their missions per federal state, not nationwide:

* **Lower Austria** runs the WASTL network. The pages of the district alert centre of
  Krems are the public overview: current missions, brigades in action and a history list.
* **Upper Austria** publishes a mission list per time window on `einsaetze.ooelfv.at`,
  including a colour coded severity chip and the alarm times of every brigade.
* **Styria** provides the map/list application of the LFV; its list view is fed by a
  delimiter separated endpoint.
* Vienna, Salzburg, Carinthia, Burgenland, Tyrol and Vorarlberg publish news or map pages
  but no machine readable mission list — they are documented as candidates in the README
  and can be added as custom sources later.

### 3.2 Technical context and constraints

| Constraint | Consequence for the design |
| :--- | :--- |
| No API, only HTML tables and one CSV | Parser per page format, not "one parser to rule them all" |
| Hand written legacy markup (unclosed `<li>`, unquoted attributes, `&nbsp;` chains) | A forgiving table parser instead of strict DOM navigation |
| **Wrong or missing charset headers** (WASTL is `windows-1252` without a header, ÖO is UTF-8, Styria is UTF-8 with BOM) | Content based encoding detection (`provider.decode_bytes`) |
| Relative timestamps (`< 1 std.`) and date-only rows | Partial timestamps are allowed, `started`/`ended` may be absent, `date_only` flags it |
| Styrian keywords are type numbers (`B06`, `T03V`), NÖ ones are levels (`B1`) | `level` is only derived for single digit keywords |
| Pages can be reorganised at any time | Column detection based on the timestamp cell, header rows skipped by content |
| Home Assistant drops attributes above 16 KiB | Configurable row cap (`max_items`, default 25), state is unaffected |

---

## 4. System context

```mermaid
C4Context
    title System context - Fire Department Austria

    Person(user, "Home Assistant user", "Views dashboards, builds automations")
    System(hass, "Home Assistant", "Home automation platform")

    System_Boundary(boundary, "Fire Department Austria (custom integration)") {
        Container(integration, "fire_department", "Python", "Config flow, coordinator, parsers, entities")
    }

    System_Ext(wastl, "WASTL pages (Lower Austria)", "feuerwehr-krems.at - HTML tables")
    System_Ext(ooe, "Mission list (Upper Austria)", "einsaetze.ooelfv.at - HTML list")
    System_Ext(stmk, "Mission list (Styria)", "einsatzuebersicht.lfv.steiermark.at - CSV")

    Rel(user, hass, "Configures and uses")
    Rel(hass, integration, "Loads, polls, reloads")
    Rel(integration, wastl, "GET every update interval", "HTTPS")
    Rel(integration, ooe, "GET every update interval", "HTTPS")
    Rel(integration, stmk, "GET every update interval", "HTTPS")
    Rel(integration, hass, "States, attributes, events, diagnostics")
```

---

## 5. Component decomposition

Five layers, strictly separated. Only the top two know that Home Assistant exists.

| Layer | Module | Responsibility |
| :--- | :--- | :--- |
| **Presentation** | `sensor.py`, `binary_sensor.py`, `entity.py` | Entities, attributes, availability, device grouping |
| **Orchestration** | `coordinator.py`, `__init__.py` | Lifecycle, polling, deduplicated download, events, migration |
| **Translation** | `provider.py` | Document → mission dictionaries, normalisation, filtering, aggregation |
| **Configuration** | `config_flow.py`, `const.py` | UI flows, source catalogue, validation, option schema |
| **Support** | `diagnostics.py`, `brand/`, `strings.json`, `translations/` | Observability, presentation assets, localisation |

### 5.1 Responsibilities

| Module | Lines | Key entry points |
| :--- | ---: | :--- |
| `provider.py` | 842 | `parse_source`, `PARSERS`, `decode_bytes`, `summarize`, `expand_units`, `color_for` |
| `config_flow.py` | 347 | `FireDepartmentConfigFlow`, `FireDepartmentOptionsFlow` |
| `const.py` | 271 | `SOURCES`, `REGIONS`, `build_sources`, `KINDS`, option keys |
| `coordinator.py` | 167 | `FireDepartmentCoordinator._async_update_data`, `_notify_bus` |
| `__init__.py` | 159 | `async_setup_entry`, `async_unload_entry`, `async_reload_entry`, `async_migrate_entry` |
| `entity.py` | 104 | `FireDepartmentEntity` (device info, availability, shared attributes) |
| `sensor.py` | 93 | `FireDepartmentSensor` |
| `binary_sensor.py` | 83 | `FireDepartmentActiveBinarySensor` |
| `diagnostics.py` | 41 | `async_get_config_entry_diagnostics` |

### 5.2 The source catalogue — the central abstraction

A *source* is a dictionary in `const.SOURCES` that fully describes one page:

```python
"stmk_history": {
    "id": "stmk_history",
    "region": REGION_STMK,
    "url": STMK_CSV_URL,
    "parser": PARSER_STMK_CSV,   # which parser reads it
    "kind": KIND_HISTORY,        # which sensor it feeds
    "window": "24h",             # freshness semantics for the UI
    "filter": "closed",          # row filter applied after parsing
    "expand": "units",           # optional post-processing
}
```

* `REGIONS` maps a federal state to `{kind: source id}` — that is the whole preset.
* `build_sources(options)` materialises the configured sources of an entry, merging the
  presets with user defined custom sources and removing duplicates.
* The coordinator and the parsers only ever see this structure, never a hard coded URL.

This is what makes "add a federal state" a catalogue change plus one parser function.

---

## 6. Architectural decisions

| ID | Decision | Rationale | Consequence |
| :--- | :--- | :--- | :--- |
| **AD-1** | Declarative source catalogue instead of per-state code paths | 2.2.0 hard coded three URLs for one state and left eight states broken | New states are data; the options flow can offer sources generically |
| **AD-2** | Parsing lives in a Home Assistant free module (`provider.py`) | Parsers are the risky part; they must be testable and reviewable alone | Tests run with a plain interpreter, no HA needed |
| **AD-3** | Standard library `html.parser` instead of BeautifulSoup | Removes the only runtime dependency and the CSS-selector temptation to depend on markup details | A small custom `TableParser` (≈ 90 lines) had to be written and tested |
| **AD-4** | Encoding detection from the bytes instead of the header | WASTL sends `text/html` without a charset but is `windows-1252`; others are UTF-8 (with/without BOM) | `decode_bytes` tries the declared charset, then UTF-8, then cp1252 |
| **AD-5** | Normalised mission dictionaries with optional keys | The UI needs one stable schema for three different sources | Small attributes, `None` keys are omitted |
| **AD-6** | Stable ids (`sha1` over source + timestamp + place + type) | Detecting new and finished missions must survive restarts | Events are reliable, no duplicate notifications |
| **AD-7** | Deduplicate downloads by URL | All three Styrian sensors read the same CSV | One HTTP request per URL per refresh |
| **AD-8** | Partial failure tolerance, per-source availability | One dead page must not blind the other sensors | The entry only fails when *no* source can be read |
| **AD-9** | Options are the single source of truth, changes reload the entry | 2.2.0 duplicated page state in the flow and lost edits | Every options action saves and reloads; no restart, no stale coordinators |
| **AD-10** | Cap the row list, keep the state exact | Home Assistant drops attributes > 16 KiB | `max_items` (default 25) limits the list, the count stays correct |
| **AD-11** | Severity/category are *derived* values, raw values are kept | Sources use different schemes; heuristics must be overridable | `keyword`, `level` and `type` are always present next to `severity` |
| **AD-12** | Brand assets shipped locally | Since HA 2026.3 local `brand/` files win over the brands CDN | No upstream brand PR, icon updates are a commit |
| **AD-13** | Device per config entry, `entry_type: service` | One federal state = one device groups all sensors and links the repo | Device page shows documentation/issue links, tidy entity ids |

---

## 7. Cross-cutting concerns

### 7.1 Error handling strategy

| Layer | Failure | Behaviour |
| :--- | :--- | :--- |
| Download | Timeout (20 s), non-200, oversized body | URL marked as failed, `last_error` set, other URLs continue |
| Parse | Unexpected markup, missing columns | Row is skipped; a parser crash is logged and only skips that source |
| Coordinator | **All** URLs failed | `UpdateFailed` → entities become unavailable, HA retries later |
| Entity | Its own source missing from the data | Only that entity is `unavailable` |
| Config flow | Bad URL, unknown parser | Form validation error, nothing is saved |

### 7.2 Dependency policy

* `manifest.json`: `"requirements": []` — the integration installs nothing.
* Only Home Assistant APIs and the Python standard library are used
  (`csv`, `re`, `hashlib`, `html.parser`, `zoneinfo`, `asyncio`).
* `asyncio.timeout` (Python 3.11+) replaced the removed `async_timeout` package.
* The HTTP session is Home Assistant's shared session
  (`async_get_clientsession`) — no manual `ClientSession` management.

### 7.3 Logging

* `_LOGGER.warning` for a source that could not be read (with URL and reason).
* `_LOGGER.exception` for parser crashes (with traceback, once per refresh).
* `_LOGGER.debug` for setup summary and options flow state.
* No logging of user credentials (there are none) and no per-row logging.

### 7.4 Data sources and fair use

| Source | Host | Notes |
| :--- | :--- | :--- |
| WASTL NÖ | `feuerwehr-krems.at` | `robots.txt` only disallows the internal infoscreen `eldisdata.asp`; the three mission pages are allowed |
| ÖO | `einsaetze.ooelfv.at` | Public mission list, plain HTML with a 120 s meta refresh |
| ST | `einsatzuebersicht.lfv.steiermark.at` | Public app endpoint of the state map |

The integration sends
`HomeAssistant-FireDepartment/3.0 (+https://github.com/acdcnow/fire-department-for-Home-Assistant)`
as user agent, never requests more than one document per URL per cycle and enforces a
minimum interval of 5 minutes. These are volunteer run servers; the default is 30
minutes.

### 7.5 Attributes, units and naming

* State value = number of rows (missions or brigades) — never truncated.
* `incidents` = the newest `max_items` rows, newest first, `truncated: true` when cut.
* Aggregates are pre-computed dictionaries (`by_category`, `by_district`, `by_keyword`,
  `brigades`) so Lovelace templates stay trivial.
* Timestamps are ISO 8601 with the `Europe/Vienna` offset; `date` keeps the source
  format for display.
* Entity naming uses translation keys (`active_operations`, `deployed_fire_brigade`,
  `completed_missions`) with `has_entity_name`, so ids follow the device name.

### 7.6 Localisation

`strings.json` mirrors `translations/en.json`; `translations/de.json` is complete for
every config/options step, error, abort reason, selector option and entity name. The
test suite fails if a selector key used in the code has no translation in either
language.

---

## 8. Deltas versus 2.2.0

| Area | 2.2.0 | 3.0.x |
| :--- | :--- | :--- |
| Federal states | Lower Austria only (8 of 9 selectable but broken) | Lower Austria, Upper Austria, Styria; only working states selectable |
| Data model | `data_list` = list of lists `[date, time, district, location, type]` | `incidents` = list of dictionaries with 20+ documented keys |
| Columns | Control centre reported as *district*, brigade number dropped | `station`, `municipality`, `district`, `district_code`, `brigade_code` |
| Parsing | BeautifulSoup + "find the column with a colon" | Four parsers, timestamp anchored, encoding aware, unit expansion |
| Timestamps | `< 1 std.` treated as a time | Relative age kept separate from `started`/`ended`, durations derived |
| Dependencies | `beautifulsoup4` (+ `async_timeout` import that is not a HA dependency) | none |
| HTTP | Own `ClientSession` per entry, never closed | HA shared session, deduplicated per URL |
| State | `hass.data[DOMAIN]` | `entry.runtime_data` |
| Options | Interval + page list, edits could be lost | Interval, colour scheme, category filter, row cap, per-sensor source, custom sources |
| Reload | Update listener, no migration | Update listener + migration + documented manual reload |
| Colours / filter | none | five colour schemes, category filter, legend attribute |
| Automation | none | two bus events |
| Entities | 3 sensors per entry | sensors per source + binary sensor, one device, diagnostics |
| i18n | `add_page`/`remove_page`/`no_pages` untranslated | complete, enforced by tests |
| Brand | none | `brand/` icon + logo (1x/2x) |

---

## 9. Quality attributes

| Attribute | Scenario | How it is met |
| :--- | :--- | :--- |
| **Reliability** | The Styrian server is down | Only the Styrian sensors are `unavailable`; Lower Austria keeps updating |
| **Maintainability** | A state changes its URL | One entry in `const.SOURCES` (or a custom source in the options) |
| **Testability** | A parser change must be verifiable | `provider.py` is HA free; fixtures + 272 assertions run offline |
| **Performance** | Three sensors, one CSV | One request per URL, parsing of a few kB, no state writes outside the coordinator |
| **Security** | No secrets involved | Public pages only; diagnostics contain no personal data |
| **Usability** | A user only wants the big fires | Category filter + colour scheme in the options, no YAML |
| **Observability** | "Why is nothing coming in?" | `last_error` attribute, diagnostics download, log entries |

---

## 10. Risks and trade-offs

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| A source changes its markup | A sensor returns 0 or is unavailable | Timestamp anchored parsing, `last_error`, tests with fixtures, parsers are small |
| A source disappears or blocks scraping | Sensor lost | Multiple sources per region possible, custom sources, README documents alternatives |
| Heuristic severity is wrong for a mission | A colour/counter is off | Raw `keyword`/`level`/`type` are always exposed |
| Attributes grow beyond 16 KiB | HA drops the attributes | `max_items` cap, default 25, documented |
| Missing times (date-only sources) | Sorting/“since” looks coarse | `date_only` flag, `age`/`date` fallbacks in the dashboards |
| Legal/organisational: scraping public pages | Objection by an operator | Fair use section, honest user agent, minimum interval, unofficial disclaimer |
| Six states unsupported | Users ask for them | Explicit “not supported yet” table with candidate pages, `Adding a New Source` guide |

---

## 11. Extension points and roadmap

1. **New federal state** — add a parser (if the format is new), a `SOURCES` entry and a
   `REGIONS` mapping; the config flow picks it up automatically. See
   [Adding a New Source](Adding-a-New-Source).
2. **New page format** — implement `def parse_x(html, source, now, scheme, categories)`
   and register it in `PARSERS`; add the parser translation to both languages.
3. **More derived values** — `provider.summarize` and `sensor.extra_state_attributes`
   are the place for new aggregates (e.g. missions per hour).
4. **Services** — a `fire_department.refresh` service would be a thin wrapper around
   `coordinator.async_request_refresh`; not implemented because
   `homeassistant.update_entity` already covers it.
5. **Candidate states** — Vienna, Salzburg, Carinthia, Burgenland, Tyrol and Vorarlberg
   once a machine readable list exists (see the README table).
6. **Long term statistics** — if the sources ever publish reliable counts per day, a
   `total_increasing` sensor could be added; today the windows are too short.

---

## 12. References

* [Software Design Document](Software-Design-Document) — module level design
* [Workflow Diagrams](Workflow-Diagrams) — visual documentation
* [Adding a New Source](Adding-a-New-Source) — developer guide
* [Archived 2.2.0 documentation](Archive-2.2.0-Design-Documentation)
* [Home Assistant developer documentation](https://developers.home-assistant.io/)
* [GitDiagram](https://gitdiagram.com/acdcnow/fire-department-for-home-assistant)
