# Fire Department Austria — Documentation

Welcome to the documentation hub for the **Fire Department Austria** custom integration
(domain `fire_department`). It publishes the current fire department missions of
Austrian federal states into Home Assistant — running missions, deployed brigades and
the mission history.

> **This wiki documents two lines of the integration at the same time.**
> `main` (2.2.0) is no longer developed, the current work happens on the branch
> `HA2026_09_dev` (3.0.x, Home Assistant 2026.9+). Use the tables below to pick the
> right document — or jump straight to
> **[Current (3.0.x)](#-current-line--integration-30x)** /
> **[Archived (2.2.0)](#️-archived-line--integration-220)**.

---

## 🚦 Which documentation do I need?

| Your situation | Read |
| :--- | :--- |
| You run the **pre-release 3.0.0-beta.1** from branch `HA2026_09_dev` (Home Assistant 2026.9+) | **[Current documentation](#-current-line--integration-30x)** |
| You run **v2.2.0** from `main`, or any older release | **[Archived documentation](#️-archived-line--integration-220)** |
| You want to understand *why* something is built the way it is | [Architecture Design Document](Architecture-Design-Document) |
| You want to understand *how* it works module by module | [Software Design Document](Software-Design-Document) |
| You want to see the flows and diagrams | [Workflow Diagrams](Workflow-Diagrams) |
| You want to add another federal state or page format | [Adding a New Source](Adding-a-New-Source) |
| You only want to install and use the integration | [README](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/README.md) |

---

## 🟢 Current line — integration 3.0.x

**Branch `HA2026_09_dev`** · version **3.0.0-beta.1** (pre-release) · commit `ef11d3c` ·
requires **Home Assistant 2026.9+**

| Document | Contents |
| :--- | :--- |
| 🏛️ **[Architecture Design Document](Architecture-Design-Document)** | Scope, stakeholders, requirements, context, component decomposition, architectural decisions, cross-cutting concerns, quality attributes, risks and the deltas versus 2.2.0. |
| 🛠️ **[Software Design Document](Software-Design-Document)** | Module inventory, class structure, interface contracts, the mission dictionary schema, every component, dynamic behaviour, error matrix, localisation, test and release process. |
| 📈 **[Workflow Diagrams](Workflow-Diagrams)** | The GitDiagram repository map plus setup, update, parsing, event, reload and migration workflows as Mermaid diagrams. |
| ➕ **[Adding a New Source](Adding-a-New-Source)** | Step-by-step developer guide: new federal state, new parser, catalogue entry, tests, translations. |
| 📊 **[Dashboard files](https://github.com/acdcnow/fire-department-for-Home-Assistant/tree/HA2026_09_dev/dashboard%20files)** | Ready to paste, colour coded Lovelace cards. |

### What is new in 3.0.x

* **Three federal states instead of one**: Lower Austria (WASTL), **Upper Austria** and
  **Styria** — each with running missions, deployed brigades and history.
* **New data model**: missions are dictionaries (`incidents`) with `started`/`ended`,
  `municipality`, `district`, `keyword` (`B1`, `T03V`, `SOF1`), `category`, `severity`,
  `color`, `units` and durations. The old `data_list` list-of-lists is gone.
* **Colour option**: `severity`, `category`, `source`, `source_color` or `none`, plus a
  `color_legend` attribute for dashboards.
* **Category filter**: fire, technical, hazardous goods, exercise, special, other.
* **`Operations running` binary sensor** (`device_class: safety`).
* **Automation events** `fire_department_new_incident` and
  `fire_department_incident_closed`.
* **Custom sources** in the options with four selectable parsers.
* **Diagnostics**, **brand icons**, one device per federal state with working
  Documentation / Issue tracker links.
* **No Python requirements** any more — a small standard library HTML parser replaced
  BeautifulSoup, so nothing is installed during setup.
* **Home Assistant 2026.9 compatibility**: `ConfigFlowResult`, `entry.runtime_data`,
  `DeviceInfo` from `helpers.device_registry`, `asyncio.timeout`, options changes
  reload the entry, automatic migration of 1.x/2.x config entries.
* **272 assertions** across 22 test functions run without Home Assistant
  (`python tests/test_integration.py`).

### Installation of the pre-release

1. HACS → Integrations → ⋮ → **Custom repositories** →
   `https://github.com/acdcnow/fire-department-for-Home-Assistant`, category *Integration*.
2. Enable **Show beta versions** for the repository and download **3.0.0-beta.1**, or
   install the tag manually from the
   [releases page](https://github.com/acdcnow/fire-department-for-Home-Assistant/releases).
3. Restart Home Assistant. The existing config entry is migrated on the first start and
   reloads itself.

---

## 🗄️ Archived line — integration 2.2.0

**Branch `main`** · version **2.2.0** · commit `70f1186` · Home Assistant 2026.1 era

These pages are kept unchanged for reference. They describe the design **before** the
2026.9 modernisation and still contain the defects that were fixed on the current line.

| Document | Notes |
| :--- | :--- |
| 🗄️ **[Design Documentation 2.2.0 (ACD + SDD)](Archive-2.2.0-Design-Documentation)** | The former front page of this wiki, preserved verbatim, plus a list of known defects. |
| 🗄️ **[GitDiagram map of the 2.2.0 line](Workflow-Diagrams#1-repository-architecture-gitdiagram)** | Repository map of the old code as generated by GitDiagram. |

> Moving from 2.2.0 to 3.0.x is a **breaking change**: 3.0.x needs Home Assistant
> 2026.9 or newer and replaces the `data_list` attribute with `incidents`.
> `hacs.json` pins `homeassistant: 2026.9.0`, so HACS only offers the release to
> compatible systems.

---

## 📦 Supported regions

| Federal state | Source | 2.2.0 | 3.0.x |
| :--- | :--- | :--- | :--- |
| **Lower Austria** | WASTL tables of the district alert centre (`feuerwehr-krems.at`) | ✅ | ✅ |
| **Upper Austria** | Mission list of the Oö. Landes-Feuerwehrverband (`einsaetze.ooelfv.at`) | ❌ | ✅ |
| **Styria** | Mission list of the LFV Steiermark (`einsatzuebersicht.lfv.steiermark.at`) | ❌ | ✅ |
| Vienna, Salzburg, Carinthia, Burgenland, Tyrol, Vorarlberg | no verified machine readable list yet | ❌ | ❌ |

The 2.2.0 line offered all nine federal states in the config flow, but only Lower
Austria had URLs — the other eight created entries without a single sensor. 3.0.x only
offers states that really have a source and documents the candidate pages of the rest in
the [README](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/README.md#supported-regions).

---

## 🔗 Links

* [Repository](https://github.com/acdcnow/fire-department-for-Home-Assistant)
* [Releases](https://github.com/acdcnow/fire-department-for-Home-Assistant/releases) ·
  [3.0.0-beta.1](https://github.com/acdcnow/fire-department-for-Home-Assistant/releases/tag/3.0.0-beta.1)
* [Issues](https://github.com/acdcnow/fire-department-for-Home-Assistant/issues)
* [Changelog](https://github.com/acdcnow/fire-department-for-Home-Assistant/blob/HA2026_09_dev/CHANGELOG.md)
* [GitDiagram](https://gitdiagram.com/acdcnow/fire-department-for-home-assistant)

> Unofficial project. Not affiliated with, endorsed by or connected to any fire brigade,
> the ÖBFV or any federal fire brigade association. All data comes from publicly
> reachable pages — see
> [Data sources and fair use](Architecture-Design-Document#74-data-sources-and-fair-use).
