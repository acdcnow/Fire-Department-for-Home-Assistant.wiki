# Design Documentation 2.2.0 (archived)

> **Archived - frozen as of commit `70f1186`, branch `main`, version 2.2.0.**
> This is the former front page of this wiki, **preserved verbatim** below the banner.
> It describes the design before the Home Assistant 2026.9 modernisation;
> the current line is documented in the
> [Architecture Design Document](Architecture-Design-Document),
> the [Software Design Document](Software-Design-Document) and the
> [Workflow Diagrams](Workflow-Diagrams).
>
> Archived on 2026-09-21. Do not update this page - it is a historical record.

---

## Contents (verbatim)

# Developer Documentation

## 1. Introduction

The **Fire Department Info** integration is a custom component for Home Assistant designed to scrape and parse fire department operations data from Austrian "WASTL" (Warn- und Alarmsystem) interfaces. It allows users to monitor active operations, deployed fire brigades, and completed missions.

## 2. Architecture Context Diagram (ACD)

This diagram illustrates how the integration interacts with Home Assistant and external data sources.

```mermaid
C4Context
    title System Context Diagram for Fire Department Integration

    Person(user, "Home Assistant User", "Views sensors and attributes")
    System(hass, "Home Assistant", "Smart Home Platform")
    
    System_Boundary(integration_boundary, "Fire Department Integration") {
        Container(integration, "Custom Component", "Python", "Manages config, sensors, and data fetching")
    }

    System_Ext(wastl, "WASTL / Web Server", "External Website", "Provides HTML tables of incidents (e.g., feuerwehr-krems.at)")

    Rel(user, hass, "Views Dashboard")
    Rel(hass, integration, "Loads & Initializes")
    Rel(integration, wastl, "Polls HTML Data", "HTTP/GET")
    Rel(integration, hass, "Updates States/Attributes", "State Machine")

```

## 3. System Design Document (SDD)

### 3.1 Component Overview

The integration follows the standard Home Assistant custom component structure:

| Component | File | Responsibility |
| --- | --- | --- |
| **Config Flow** | `config_flow.py` | Handles user setup (Region selection, Name) and Options flow (Interval, Page management). |
| **Sensor Platform** | `sensor.py` | Defines `FireDeptSensor` entities and the `FireDeptCoordinator`. |
| **Constants** | `const.py` | Stores region catalogs (`CATALOG`), default values, and parser types. |
| **Init** | `__init__.py` | Sets up the integration entry and listeners for option updates. |

### 3.2 Data Flow Logic

1. **Initialization**:
* The `async_setup_entry` function in `sensor.py` reads the configuration options.
* It initializes the `FireDeptCoordinator` with a shared `aiohttp.ClientSession`.
* Sensors are created for each "page" defined in the configuration (e.g., Active Ops, Deployed Forces).


2. **Data Fetching (Coordinator)**:
* The Coordinator runs at the defined `update_interval` (default: 60 min).
* It iterates through all configured pages and calls `fetch_and_parse(url, type)`.


3. **Parsing Logic (`process_row_smart`)**:
* The parser uses `BeautifulSoup` to find all table rows (`tr`).
* **Heuristic Detection**: It does not rely on fixed column indices. Instead, it searches for a "Time" column (containing `:` or `std`).
* Based on the location of the Time column, it calculates the relative positions of `District`, `Location`, and `Type`.



### 3.3 Class Diagram

```mermaid
classDiagram
    class FireDeptConfigFlow {
        +async_step_user()
        +async_get_options_flow()
    }
    class FireDeptOptionsFlowHandler {
        +async_step_init()
        +async_step_global_settings()
        +async_step_add_page()
    }
    class FireDeptCoordinator {
        +fetch_and_parse(url, type)
        +process_row_smart(row, type)
        -_async_update_data()
    }
    class FireDeptSensor {
        +native_value (count)
        +extra_state_attributes (list)
    }

    FireDeptConfigFlow ..> FireDeptOptionsFlowHandler : Creates
    FireDeptSensor --> FireDeptCoordinator : Subscribes

```

## 4. Configuration & Storage

* **Data Storage**: Configuration is stored in `core.config_entries`.
* **Options**:
* `region`: Determines the default set of pages to load from `CATALOG`.
* `pages`: A list of dictionaries containing `name`, `url`, and `type`.
* `update_interval`: Integer (15-600 minutes).



## 5. Parser Types

The system supports two parser logic modes defined in `const.py`:

1. **`incidents`**: Expects a layout with District, Location, Type, and Time.
2. **`departments`**: Expects a simpler layout with Department Name, Type, and Time.

---

## 6. Known defects of this line (added 2026-09-21)

Everything below was found while building 3.0.x on the branch `HA2026_09_dev`. It is kept
here so that the history of those decisions stays traceable; all of it is fixed on the
current line.

| # | Defect | Effect | Fixed in 3.0.x by |
| --- | --- | --- | --- |
| 1 | `manifest.json` `documentation` / `issue_tracker` point to `acdcnow/fire-department`, which does not exist | The integration page in Home Assistant links to a 404 | Correct repository URLs |
| 2 | The config flow offers nine federal states, but `CATALOG` only contains URLs for Lower Austria | Eight states can be configured and then create **no sensor at all** | `SUPPORTED_REGIONS` only lists states with sources |
| 3 | The WASTL parser treats column 4 as *district* | The alerting control centre (`Alarmzentrale`, `BAZ Krems/Donau`) is reported as the district | Explicit `station`, `municipality`, `district`, `district_code` fields |
| 4 | The brigade parser reads `row[time_idx - 2]` for both name and type | The brigade **number** (`140302`) is thrown away, the alert text lands in the wrong field | `parse_wastl_units` splits `140302 Gemeinde` into `brigade_code` + `brigade` |
| 5 | `split_datetime` treats `< 1 std.` as a time | Relative ages look like clock times, durations cannot be computed | `age` is a separate field, `started`/`ended` are ISO timestamps |
| 6 | `data_list` is a list of lists without a schema | Dashboards use magic indices (`row[0]`..`row[4]`), no field names, no aggregation | `incidents` as documented dictionaries |
| 7 | `aiohttp.ClientSession()` is created inside the platform setup | A session per entry, never closed - resource leak and warnings on reload | Home Assistant shared session (`async_get_clientsession`) |
| 8 | `import async_timeout` | `async-timeout` is no longer a Home Assistant dependency | `asyncio.timeout` |
| 9 | State kept in `hass.data[DOMAIN]` (and never cleaned up) | Stale data after reload, no typing | `entry.runtime_data` |
| 10 | `add_page` / `remove_page` steps and the `no_pages` abort have no translations | The options form shows raw keys like `add_page` | Complete `en.json` / `de.json` / `strings.json`, enforced by tests |
| 11 | No `async_set_unique_id` | The same federal state can be added many times | One entry per state, abort `already_configured` |
| 12 | `hacs.json` pins `homeassistant: 2026.1.0`, `requirements: ["beautifulsoup4"]` | Unnecessary dependency installation, wrong minimum version | No requirements, `homeassistant: 2026.9.0` |
| 13 | The options flow caches options in `self.options` / `self.pages` and rebuilds them from the config entry on every menu entry | Edits made before navigating back are silently lost | Options flow reads the entry once per flow, saves atomically |
| 14 | No diagnostics, no brand assets, no reload button, no migration | Poor debuggability, generic icon, breaking releases need a manual re-add | `diagnostics.py`, `brand/`, reload listener, `async_migrate_entry` |

For the full comparison see
[ADD section 8 - Deltas versus 2.2.0](Architecture-Design-Document#8-deltas-versus-220) and
the [CHANGELOG](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/CHANGELOG.md).