# Workflow Diagrams

> **Applies to:** integration **3.0.x** · branch `HA2026_09_dev` · commit `ef11d3c`
>
> This page holds the visual documentation: the repository architecture map produced with
> [GitDiagram](https://gitdiagram.com) plus the hand-maintained workflow and sequence
> diagrams. The reasoning behind them lives in the
> [Architecture Design Document](Architecture-Design-Document) and the
> [Software Design Document](Software-Design-Document).

---

## 1. Repository architecture (GitDiagram)

### 1.1 The map of the 2.2.0 line (default branch `main`)

Generated with **[GitDiagram](https://gitdiagram.com/acdcnow/fire-department-for-home-assistant)**
on 2026-09-21 — **16 components, 17 connections**. GitDiagram always indexes the
repository **default branch**, which is `main` (2.2.0). The diagram is reproduced here in
the same component/connection structure so that it stays editable in this wiki.

```mermaid
flowchart TD

subgraph group_configuration["Configuration"]
  node_config_flow["Config Flow<br/>[config_flow.py]"]
  node_options_flow["Options Flow<br/>[config_flow.py]"]
  node_region_catalog["Region Catalog<br/>[const.py]"]
  node_config_entry["Config Entry"]
end

subgraph group_runtime["Integration Runtime"]
  node_integration_setup["Integration Setup<br/>[__init__.py]"]
  node_sensor_setup["Sensor Setup<br/>[sensor.py]"]
  node_coordinator["Update Coordinator<br/>[sensor.py]"]
  node_http_fetcher["HTTP Fetcher<br/>[sensor.py]"]
  node_html_parser["HTML Parser<br/>[sensor.py]"]
  node_row_normalizer["Row Normalizer<br/>[sensor.py]"]
end

subgraph group_processing["Data Processing"]
  node_sensor_entities["Sensor Entities<br/>[sensor.py]"]
  node_sensor_states["Sensor States"]
end

subgraph group_presentation["Presentation"]
  node_dashboard_views["Dashboard Views<br/>[dashboard files]"]
  node_admin(("Administrator"))
  node_home_assistant(("Home Assistant"))
  node_wastl{{"WASTL Pages"}}
end

node_admin -->|"submits setup"| node_config_flow
node_config_flow -->|"reads regions"| node_region_catalog
node_config_flow -->|"creates entry"| node_config_entry
node_admin -->|"changes options"| node_options_flow
node_options_flow -->|"updates entry"| node_config_entry
node_integration_setup -->|"loads entry"| node_config_entry
node_sensor_setup -->|"reads entry"| node_config_entry
node_integration_setup -->|"forwards setup"| node_sensor_setup
node_sensor_setup -->|"creates coordinator"| node_coordinator
node_coordinator -->|"fetches pages"| node_http_fetcher
node_http_fetcher -->|"requests HTML"| node_wastl
node_wastl -->|"passes HTML"| node_html_parser
node_html_parser -->|"passes rows"| node_row_normalizer
node_row_normalizer -->|"returns records"| node_coordinator
node_coordinator -->|"supplies data"| node_sensor_entities
node_sensor_entities -->|"publishes states"| node_sensor_states
node_dashboard_views -->|"reads sensors"| node_sensor_states
```

Everything (config flow, coordinator, HTTP client, HTML parser, normaliser and the
entities) lives in **two files** — `sensor.py` alone carries four responsibilities. The
GitDiagram summary of that line reads: *"… publishes counts plus detailed `data_list`
attributes … The sampled source directly supports Lower Austria; other configured regions
have no active pages."* Both sentences describe exactly the problems 3.0.x fixes
(see [ADD §8](Architecture-Design-Document#8-deltas-versus-220)).

### 1.2 The map of the 3.0.x line (branch `HA2026_09_dev`)

```mermaid
flowchart TD

subgraph group_configuration["Configuration"]
  node_config_flow["Config Flow + Options Flow<br/>[config_flow.py]"]
  node_source_catalog["Source Catalogue<br/>9 sources / 3 regions<br/>[const.py]"]
  node_config_entry["Config Entry<br/>version 2 (options only)"]
end

subgraph group_orchestration["Polling Orchestration"]
  node_integration_setup["Integration Setup + Migration<br/>[__init__.py]"]
  node_coordinator["Coordinator (dedup. download, events)<br/>[coordinator.py]"]
end

subgraph group_translation["Translation (HA free)"]
  node_provider["parse_source dispatcher<br/>[provider.py]"]
  node_wastl_parser["WASTL parsers<br/>incidents / units"]
  node_ooe_parser["ÖO parser<br/>list + colour chip"]
  node_stmk_parser["Styria parser<br/>CSV"]
  node_helpers["normalisation + filters<br/>keyword, severity, colour, units"]
end

subgraph group_entities["Home Assistant Entities"]
  node_base_entity["Entity base (device, availability)<br/>[entity.py]"]
  node_sensors["Count sensors<br/>[sensor.py]"]
  node_binary["Operations running<br/>[binary_sensor.py]"]
  node_diagnostics["Diagnostics<br/>[diagnostics.py]"]
  node_brand["Brand assets<br/>[brand/]"]
end

node_admin(("Administrator"))
node_ha(("Home Assistant"))
node_wastl{{"WASTL pages (NÖ)"}}
node_ooe{{"einsatzliste (ÖO)"}}
node_stmk{{"LFV list (ST)"}}
node_events["Bus events: new_incident / incident_closed"]

node_admin -->|"configures state"| node_config_flow
node_config_flow -->|"maps kinds to sources"| node_source_catalog
node_config_flow -->|"creates / updates"| node_config_entry
node_integration_setup -->|"build_sources(options)"| node_config_entry
node_integration_setup -->|"creates"| node_coordinator
node_integration_setup -->|"forwards platforms"| node_sensors
node_integration_setup -->|"forwards platforms"| node_binary
node_coordinator -->|"one request per URL"| node_wastl
node_coordinator -->|"one request per URL"| node_ooe
node_coordinator -->|"one request per URL"| node_stmk
node_coordinator -->|"parse_source()"| node_provider
node_provider --> node_wastl_parser
node_provider --> node_ooe_parser
node_provider --> node_stmk_parser
node_wastl_parser --> node_helpers
node_ooe_parser --> node_helpers
node_stmk_parser --> node_helpers
node_helpers -->|"mission dictionaries"| node_coordinator
node_coordinator -->|"data[source_id]"| node_base_entity
node_base_entity --> node_sensors
node_base_entity --> node_binary
node_coordinator -->|"fires"| node_events
node_ha -->|"reads states"| node_sensors
node_ha -->|"triggers"| node_binary
node_ha -->|"downloads"| node_diagnostics
node_ha -->|"shows"| node_brand
```

Differences to the 2.2.0 map: the parsing responsibilities moved out of `sensor.py` into a
Home Assistant free `provider.py`, a second platform (binary sensor), a shared entity base,
diagnostics and brand assets were added, and the region catalogue became a **source**
catalogue that three federal states and any custom page share.

---

## 2. Initial setup workflow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant CF as Config Flow
    participant HA as Home Assistant
    participant Init as __init__.py
    participant C as Coordinator
    participant S as Sources
    participant E as Entities

    U->>CF: Add integration: state, interval, colours, filter
    CF->>CF: async_set_unique_id(state) -> abort if configured
    CF->>HA: async_create_entry(title, data={}, options={...})
    HA->>HA: async_migrate_entry (only for version 1 entries)
    HA->>Init: async_setup_entry(entry)
    Init->>Init: build_sources(entry.options)
    Init->>C: FireDepartmentCoordinator(...)
    Init->>C: async_config_entry_first_refresh()
    C->>S: GET every unique URL, deduplicated, 20 s timeout
    S-->>C: HTML or CSV, windows-1252 / UTF-8 / UTF-8+BOM
    C->>C: decode_bytes -> parse_source -> sort_rows
    alt no source readable
        C-->>Init: UpdateFailed -> ConfigEntryNotReady, HA retries
    else at least one source
        C-->>Init: data = {source_id: [missions]}
    end
    Init->>HA: entry.runtime_data = coordinator
    Init->>E: forward sensor + binary_sensor
    E->>HA: states and attributes
    Init->>HA: register reload listener
```

---

## 3. Periodic update workflow

```mermaid
flowchart TD
    A[Coordinator tick every 5-720 min] --> B[collect unique URLs from sources]
    B --> C{URL already downloaded this cycle?}
    C -->|yes| D[reuse the document from the cache]
    C -->|no| E[GET with UA, 20 s timeout]
    E --> F{HTTP 200 and body under 2 MiB?}
    F -->|no| G[mark URL failed and set failed_sources plus last_error]
    F -->|yes| H[decode_bytes: hint, then UTF-8, then cp1252]
    H --> D
    D --> I[parse_source per source]
    I --> J{parser or filter error?}
    J -->|yes| K[log exception, skip this source only]
    J -->|no| L[sort_rows newest first]
    L --> M[data: source_id -> list of missions]
    G --> M
    M --> N{any source produced data?}
    N -->|no| O[UpdateFailed -> entities unavailable]
    N -->|yes| P[fetched_at = utcnow, notify bus]
    P --> Q[entities read coordinator.data]
    Q --> R[only entities whose source is missing go unavailable]
```

---

## 4. New and finished missions → automations

```mermaid
sequenceDiagram
    autonumber
    participant C as Coordinator
    participant Bus as HA event bus
    participant A as Automation

    Note over C: first refresh -> cache ids silently, no events
    C->>C: current = {id: mission} for each active source
    C->>C: previous = cache from the last cycle
    loop every id only in current
        C->>Bus: fire_department_new_incident {entry_id, source, region, incident}
    end
    loop every id only in previous
        C->>Bus: fire_department_incident_closed {entry_id, source, region, incident}
    end
    Bus->>A: trigger: event_type == fire_department_new_incident
    A->>A: notify with trigger.event.data.incident.municipality
```

Only sources of kind `active_operations` take part, and the very first refresh of a
coordinator (Home Assistant start) seeds the cache without firing anything.

---

## 5. Parsing pipeline per source format

```mermaid
flowchart LR
    subgraph group_noe["N\u00d6 - WASTL tables"]
        N1[TableParser rows] --> N2[find timestamp cell with index at least 3]
        N2 --> N3[station, municipality and type read left of it]
        N3 --> N4[absolute time or relative age]
    end
    subgraph group_ooe["\u00d6\u00d6 - mission list"]
        O1[chip td style gives source_color] --> O2[b tag gives municipality]
        O2 --> O3[a tag gives district code and title gives district]
        O3 --> O4[li entries give per brigade times]
        O4 --> O5[short end time HH MM gets the day from the start]
    end
    subgraph group_st["ST - CSV"]
        S1[DictReader delimiter semicolon] --> S2[assigned_units gives running]
        S2 --> S3[sub_tycod gives keyword, dgroup gives district code]
        S3 --> S4[date only, started at 00 00, date_only]
    end
    N4 --> C[normalise: keyword, level, category, severity, colour, duration, id]
    O5 --> C
    S4 --> C
    C --> F{category filter active?}
    F -->|row not wanted| X[drop row]
    F -->|ok| G{source filter ongoing or closed?}
    G --> H{expand units?}
    H -->|yes| I[one row per brigade]
    H -->|no| J[mission rows]
    I --> K[sort_rows]
    J --> K
```

---

## 6. Colour scheme and category filter

```mermaid
flowchart TD
    A[keyword e.g. 'B1' / 'T03V' / 'SOF1'] --> B[letters + digits split]
    B --> C[category: fire / technical / hazardous / exercise / special / other]
    B --> D[level: only single digit keywords]
    C --> E[severity: info, high, medium, low]
    D --> E
    F[ÖO colour chip red/yellow/blue] -->|overrides| E
    C --> G{colour scheme}
    E --> G
    G -->|severity| H[high #dc2626, medium #f59e0b, low #2563eb, info #6b7280]
    G -->|category| I[fire #dc2626, technical #2563eb, hazardous #16a34a, ...]
    G -->|source| J[NÖ #c1121f, ÖO #1d4ed8, ST #15803d]
    G -->|source_color| K[colour reported by the page]
    G -->|none| L[color = null]
    H --> M[mission.color + color_legend attribute]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N[Lovelace: border-left: 6px solid mission.color]
```

---

## 7. Options change and reload

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant OF as Options Flow
    participant HA as Home Assistant
    participant Init as __init__.py
    participant C as Coordinator

    U->>OF: Configure -> menu (general / sources / add_page / remove_page)
    OF->>OF: read entry.options into local state
    U->>OF: submit a step
    OF->>OF: validate (URL, parser) and merge into options
    OF->>HA: async_create_entry(title="", data=options)
    HA->>HA: write entry.options
    HA->>Init: update listener -> async_reload_entry
    Init->>HA: async_reload(entry_id)
    HA->>Init: async_unload_entry -> async_setup_entry
    Init->>C: new coordinator with the new interval / colours / sources
    C->>C: first refresh, cache primed silently
    HA->>U: entities back, unique ids and history preserved
```

---

## 8. Migration of a 1.x/2.x entry

```mermaid
flowchart TD
    A[entry.version == 1] --> B[read legacy options.pages]
    B --> C[map legacy type: incidents -> wastl_incidents, departments -> wastl_units]
    C --> D{URL matches a known SOURCES url?}
    D -->|yes| E[store the preset source id for that kind]
    D -->|no| F[keep as custom source, kind from the legacy name]
    E --> G{any preset found?}
    F --> G
    G -->|no| H[fall back to the Lower Austrian defaults]
    G -->|yes| I[fill colour scheme, filter, max_items, interval]
    H --> I
    I --> J[async_update_entry version=2, minor_version=1]
    J --> K[normal setup runs with source ids]
```

---

## 9. Diagram for the archived 2.2.0 line

The archived design is documented in
[Design Documentation 2.2.0](Archive-2.2.0-Design-Documentation). Its class structure was
`FireDeptConfigFlow` → `FireDeptOptionsFlowHandler`, one `FireDeptCoordinator` that
downloaded **and** parsed everything inside `sensor.py` (`fetch_and_parse`,
`process_row_smart`, `clean_text`, `split_datetime`) and a `FireDeptSensor` reading
`coordinator.data[idx]` as `len(data)`. The GitDiagram map in
[§1.1](#11-the-map-of-the-220-line-default-branch-main) shows the same structure.
