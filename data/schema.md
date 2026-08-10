# IC2026 DV — Relational Schema

## Tabs

| Tab | Role |
|-----|------|
| Form Responses 1 | Raw form archive (unchanged) |
| Reference | Lookup lists (priority, status, legacy type lists) |
| **Locations** | Dimension: `id \| name \| zone \| active` |
| **IncidentTypes** | Dimension: `id \| department \| name \| active` |
| **HelpOptions** | Dimension: `id \| name \| departments \| active` |
| **Incidents** | Fact table — stores **foreign keys**, not copied labels |
| **Incidents_view** | Read-only display (names joined from dimensions) |
| Sitrep | Dashboard — queries `Incidents_view` |

## Incidents columns (fact table)

| Col | Header | Stores |
|-----|--------|--------|
| A | incident_id | Generated ID |
| B | timestamp | Date/time |
| C | department | Parkeer / Dienstverlening / EHBO |
| D | **location_id** | FK → Locations |
| E | sector_row | Raster row A–M |
| F | sector_column | Raster column 1–22 |
| G | sector_label | Legacy free-text sector (form) |
| H | **incident_type_id** | FK → IncidentTypes |
| I | description | Free text |
| J | **help_option_ids** | Comma-separated FKs → HelpOptions |
| K | priority | Critical / Hoog / Middel / Laag (unchanged) |
| L | reporter | Melder |
| M–S | status … closure_result | Ops fields |
| T | is_open | Formula |
| U | age_minutes | Formula |
| V | priority_rank | Formula (1–4 from priority label) |
| W | source_row | Form row or `webapp` |
| X–Y | latitude, longitude | GPS (web app) |

## Incidents_view columns (for ops + Sitrep)

Human-readable join: `location_name`, `zone`, `sector`, `incident_type_name`, `help_deployed`, etc.

Refreshed automatically after sync and web-app submit via `refreshIncidentsView()`.

## Migration

In Apps Script, run once:

```javascript
migrateToRelationalSchema()
```

Then redeploy the web app (**Manage deployments → Edit → New version**).
