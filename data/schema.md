# IC2026 DV — Normalized Schema

## Source

- Form: https://docs.google.com/forms/d/e/1FAIpQLSdL5M1Q4GkvOEFjuCpVeJptri6yiab0l_v9r0vSVarrD6hZtw/viewform
- Sheet: https://docs.google.com/spreadsheets/d/1O0H1ozAEeCEFRUBj_UPbLNw4eAq1CmbQAt3YKpE2A3Q/edit

## Tabs

| Tab | Role |
|-----|------|
| Form Responses 1 | Raw Form archive (do not rename columns A–H) |
| Reference | Lookup tables |
| Incidents | Working normalized rows + ops edits |
| Sitrep | Auto-updating dashboard |

## Reference blocks

### Afdelingen
`Parkeer`, `Dienstverlening`, `EHBO`

### Prioriteit (with rank)
| Prioriteit | Rank |
|------------|------|
| Critical | 1 |
| Hoog | 2 |
| Middel | 3 |
| Laag | 4 |

### Status
`Open`, `In behandeling`, `Afgesloten`

### Locaties
Hal 12 (NL), Hal 11, Hal 10, Hal 3 (MIVA), Hal 4, Hal 7 (Engels), Hal 8 (Food), Hal 9 (Pap), Hal 2, Openbare ruimte - Sector A, Openbare ruimte - Sector B, Openbare ruimte - Sector C, Openbare ruimte - Sector D, P4, AXA/Overig

### Sectoren (starter list — extend as needed)
| Locatie | Sector |
|---------|--------|
| Hal 12 (NL) | B12 |
| Hal 12 (NL) | 1J5 |
| Hal 11 | Algemeen |
| Hal 10 | Algemeen |
| Hal 3 (MIVA) | Algemeen |
| Hal 4 | Algemeen |
| Hal 4 | Q8 |
| Hal 7 (Engels) | Algemeen |
| Hal 8 (Food) | Algemeen |
| Hal 9 (Pap) | H3 |
| Hal 2 | Algemeen |
| Openbare ruimte - Sector A | Sector A |
| Openbare ruimte - Sector B | Sector B |
| Openbare ruimte - Sector C | Sector C |
| Openbare ruimte - Sector D | Sector D |
| P4 | Parkeervak entree |
| P4 | P4 algemeen |
| AXA/Overig | Overig |

### Incidenttypen — Parkeer
Toegang geblokkeerd, Capaciteit vol, Bewegwijzering, Bemanning, Materieel, Overig

### Incidenttypen — Dienstverlening
Medisch - Urgent, 112 gebeld; Medisch - EHBO; Beveiliging - ordeverstoorder/ gewelddadig persoon; Brand/ Rook; Andersdenkende - <2 personen; Andersdenkende - >2 personen; Demonstratie (binnen of buiten); Overlast door .... (niet-medisch); Vermist persoon (niet-medisch); Diefstal; Technisch (niet-medisch); Niet-Medisch Algemeen

### Incidenttypen — EHBO
Medisch urgent (112), Medisch EHBO, Overdracht ziekenhuis, Meerdere slachtoffers, Overig medisch

### Hulp_opties
EHBO, Beveiliging Jaarbeurs, 112 gebeld, Afd. HC Safety gebeld, Reiniging of installatie gebeld

## Incidents columns

| Column | Header | Editable by ops? |
|--------|--------|------------------|
| A | incident_id | No (generated) |
| B | timestamp | No |
| C | department | No (from form; legacy = Dienstverlening) |
| D | location | No |
| E | sector | No |
| F | incident_type | No |
| G | description | No |
| H | help_deployed | No |
| I | priority | No |
| J | reporter | No |
| K | status | **Yes** |
| L | action_owner | **Yes** |
| M | deadline | **Yes** |
| N | last_update | **Yes** |
| O | update_notes | **Yes** |
| P | closed_by | **Yes** |
| Q | closure_result | **Yes** |
| R | is_open | Derived |
| S | age_minutes | Derived |
| T | priority_rank | Derived |
| U | source_row | Internal (Form Responses row) |
| V | latitude | No (web app only) |
| W | longitude | No (web app only) |

## Legacy Form Responses mapping (cols A–H)

| Form col | Maps to |
|----------|---------|
| A Tijdstempel | timestamp |
| B Locatie | location |
| C Sector | sector |
| D Soort incident | incident_type (first value if multi) |
| E Omschrijving | description |
| F Directe hulp | help_deployed |
| G Prioriteit | priority |
| H Melder | reporter |

Ops columns O–V on Form Responses are copied into Incidents ops fields when present.
