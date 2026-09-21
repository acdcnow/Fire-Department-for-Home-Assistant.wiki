# Adding a New Source

> Applies to integration **3.0.x** · branch `HA2026_09_dev`.
> For the archived architecture see
> [Design Documentation 2.2.0](Archive-2.2.0-Design-Documentation).

The integration is built around a **source catalogue**. This guide shows the two cases:

* **A. The page format is already supported** — you only add catalogue data (5 minutes).
* **B. The page format is new** — you add a parser plus catalogue data (about an hour).

---

## 1. The three places you touch

| File | What you change |
| :--- | :--- |
| `custom_components/fire_department/const.py` | `SOURCES` (and `REGIONS` for a new federal state) |
| `custom_components/fire_department/provider.py` | a `parse_*` function and the `PARSERS` registry (case B only) |
| `custom_components/fire_department/translations/{en,de}.json` + `strings.json` | selector labels for the new options |

Everything else — options flow, coordinator, entities, colouring, filtering, aggregates,
events, diagnostics — works without changes because it only knows about sources and
mission dictionaries.

---

## 2. Case A — the format is already supported

Open `const.py` and add an entry to `SOURCES`:

```python
"noe_active_district": {
    "id": "noe_active_district",
    "region": REGION_NOE,
    "url": "https://www.feuerwehr-krems.at/codepages/wastl/wastlmain/Bezirk_EinsatzAktuell.asp?bz=krems",
    "parser": PARSER_WASTL_INCIDENTS,   # existing parser
    "kind": KIND_ACTIVE,                # which sensor it feeds
    "window": "live",                   # freshness semantics for the UI
},
```

Then translate the new option in the selector (`selector.source.options.noe_active_district`)
in `translations/en.json`, `translations/de.json` **and** `strings.json`, and copy the JSON
to `strings.json`. Users pick it under **Configure → Data sources**, and it is also
available as a custom source without any code change:

> The options flow lets a user add **any** URL with a known parser as a custom source, so a
> catalogue entry is only needed for a *preset* (a sensible default per federal state).

---

## 3. Case B — a new page format

### 3.1 Write the parser in `provider.py`

```python
def parse_salzburg(
    html: str,
    source: dict,
    now: datetime,
    scheme: str = "severity",
    categories: list[str] | None = None,
) -> list[dict]:
    """Parse the Salzburg mission list.

    Columns: ``town | alert text | DD.MM.YYYY HH:MM`` (example).
    """
    incidents: list[dict] = []
    for row in parse_html_rows(html):          # forgiving <tr>/<td> extraction
        cells = [cell.plain for cell in row]
        if len(cells) < 3 or _is_header(row):
            continue
        stamp = next((text for text in cells if _WASTL_TS_RE.search(text)), None)
        if stamp is None:
            continue
        started, age = _wastl_moment(stamp)
        alert_type = cells[cells.index(stamp) - 1]
        letters, keyword, level = split_keyword(alert_type)
        incident = {
            "id": make_id(source["id"], stamp, cells[0], alert_type),
            "date": _DATE_DE_RE.search(stamp).group(0),
            "started": started,
            "age": age,
            "municipality": cells[0] or None,
            "type": alert_type or None,
            "keyword": keyword,
            "level": level,
            "category": category_for(letters, alert_type),
        }
        if _finish(incident, source, scheme, categories):
            incidents.append(incident)
    return incidents
```

Rules:

1. **Never raise on unexpected markup** — skip the row, log nothing per row.
2. **Anchor on the timestamp**, not on fixed column indices, and derive the other columns
   relative to it (this is what saved the integration when the WASTL pages changed).
3. **Always end with `_finish(...)`** — it fills `severity`, `color`, `kind`, `window`,
   `source`, `source_url`, `duration_minutes` and applies the category filter.
4. **Stable `id`** via `make_id(source_id, timestamp/date, place, alert text)` — the event
   support depends on it.
5. Omit keys you do not know instead of inventing values (`None` keys are dropped by the
   entity layer anyway).

### 3.2 Register the parser

```python
PARSERS = {
    "wastl_incidents": parse_wastl_incidents,
    "wastl_units": parse_wastl_units,
    "ooe": parse_ooe,
    "stmk_csv": parse_stmk_csv,
    "salzburg": parse_salzburg,        # new
}
```

Add `PARSER_SALZBURG = "salzburg"` to `const.py` (`PARSERS` there is the list used for
validation and translations) and translate `selector.parser.options.salzburg` in both
languages.

### 3.3 Add the source(s) and, if needed, the federal state

```python
"sbz_active": {
    "id": "sbz_active",
    "region": REGION_SBG,
    "url": "https://example.at/einsaetze/aktuell",
    "parser": PARSER_SALZBURG,
    "kind": KIND_ACTIVE,
    "window": "live",
    "filter": "ongoing",          # optional: keep only running rows
},
```

```python
REGIONS = {
    ...
    REGION_SBG: {KIND_ACTIVE: "sbz_active", KIND_HISTORY: "sbz_history"},
}
```

An empty `REGIONS` entry means "not selectable yet" — that is how Vienna, Carinthia,
Burgenland, Tyrol and Vorarlberg are currently marked. The config flow only lists states
that have at least one source (`SUPPORTED_REGIONS`).

### 3.4 Region label, colour and translations

* `REGION_LABELS` — used as the device model, e.g. `"Salzburg"`.
* `SOURCE_COLORS` — add a colour for the `source` colour scheme (optional; otherwise the
  generic `custom` grey is used).
* `selector.source.options.<id>`, `selector.region.options.<region>` and
  `selector.parser.options.<parser>` in `translations/en.json`, `translations/de.json`
  and `strings.json` (the copy must stay identical to the English file).

---

## 4. Getting the semantics right

| Field | How to derive it | Trap |
| :--- | :--- | :--- |
| `keyword` / `level` | `split_keyword(text)` | Two digit numbers are **type numbers**, not levels (`B06`, `T03V`) — the helper only sets `level` for a single digit |
| `category` | `category_for(letters, text)` | Falls back to text search (`brand`, `übung`, `öl`, `technisch`) and finally to the source colour |
| `severity` | `severity_for(category, level)` | If the source publishes its own severity (ÖO colour), set `row["severity"]` explicitly — it wins |
| `running` | Your parser | Needed by the `ongoing`/`closed` row filters; a row without the flag is dropped by both filters |
| `units` | `{name, code, started, ended}` | `expand_units` turns a mission into one row per brigade — used for "deployed brigades" when the source has no dedicated page |
| `date` | Keep the published format | Dashboards fall back to `date` when `time`/`age` is missing |
| `started` / `ended` | ISO with `Europe/Vienna` | Only when the source publishes a time; a missing time must stay `None` |

---

## 5. Helpers worth knowing

| Helper | Purpose |
| :--- | :--- |
| `decode_bytes(raw, hint)` | charset sniffing (declared → UTF-8 → cp1252), strips a BOM |
| `parse_html_rows(html)` | list of rows of `_Cell` (text, attributes, `b`/`a`/`li` elements) |
| `_wastl_moment(text)` | `19.09.2026 15:22:00` or `19.09.2026 < 1 std.` → `(started, age)` |
| `_ooe_moment` / `_ooe_end` | `19.09. 15:12` and short end times including the midnight rollover |
| `_resolve_year` | year guessing for `DD.MM.` stamps |
| `make_id`, `clean_text`, `_is_header`, `_cut_units` | id, whitespace and noise handling |
| `apply_row_filter`, `expand_units`, `summarize`, `sort_rows` | post-processing |

---

## 6. Test it

### 6.1 Without Home Assistant (required)

1. Put a small document with the **real structure** (own sample content is fine) into
   `tests/fixtures/` — do not commit third-party page content verbatim.
2. Add a loader and a test function to `tests/test_integration.py`:

```python
def test_parser_salzburg() -> None:
    print("\n[parser] Salzburg")
    text = P.decode_bytes((FIXTURES / "sbz_liste.html").read_bytes(), "utf-8")
    rows = P.parse_source(text, dict(const.SOURCES["sbz_active"]), datetime.now(P.TZ))
    equal(len(rows), 2, "row count")
    equal(rows[0]["municipality"], "Beispieldorf", "municipality")
    equal(rows[0]["keyword"], "B1", "keyword")
    equal(rows[0]["category"], "fire", "category")
    equal(rows[0]["severity"], "medium", "severity")
    equal(rows[0]["running"], True, "still running")
```

3. Also add the new URL to `fixtures/documents()` when the source belongs to a preset, so
   the whole setup/entity pipeline covers it.

```bash
python tests/test_integration.py      # must stay green, 0 failures
```

### 6.2 With the live page

```bash
python fd_validate.py                 # dev helper: downloads and parses all 9 sources
```

Add the new source to the `SOURCES` list in that helper and check that the row count,
the first rows and `summarize()` look plausible before you open a pull request.

### 6.3 With Home Assistant

Copy the folder into `config/custom_components/`, restart, add the integration for the new
state and open **Developer tools → States**:

* `sensor.<name>_active_operations` → state = number of missions, attribute `incidents`
* `sensor.<name>_operations_running` (`binary_sensor`) → `on` when something is running
* **Diagnostics** on the device page → shows per-source counts and `last_error`

---

## 7. Checklist

- [ ] `SOURCES` entry with `id`, `region`, `url`, `parser`, `kind`, `window` (+ optional `filter`, `expand`)
- [ ] Parser implemented, registered in `PARSERS` (both files) and `_finish` used
- [ ] `REGIONS` mapping added — or intentionally left empty with a README note
- [ ] `REGION_LABELS` (+ `SOURCE_COLORS`) updated
- [ ] Translations in `en.json`, `de.json` **and** `strings.json` (identical to English)
- [ ] Fixture + test function added, `python tests/test_integration.py` green
- [ ] Live validation run, row counts and categories plausible
- [ ] README "Supported regions" table updated, CHANGELOG entry added
- [ ] `robots.txt` of the new host checked, update interval reasonable
