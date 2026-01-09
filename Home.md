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