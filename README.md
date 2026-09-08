# Zambia Administrative Divisions / Zambia



## Overview

| Item | Details |
|------|---------|
| Province | 10 |
| District | 116 |
| Constituency | 156 |
| Ward | 1,853 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/zm](https://openadmindata.org/zm/) |
| API | [openadmindata.org/api/zm](https://openadmindata.org/api/zm/) |
| Flag | [PNG](https://onlygames.me/flags-png/zm/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Zambia National Anthem MP3](https://onlygames.me/national-anthems/zm/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/zmb) · [Population](https://nationdata.org/population/country/zmb) — via [NationData.org](https://nationdata.org) |

## Browse by Province

| # | Province | Districts | Constituencys | Wards | Link |
|---|----|----|----|----|------|
| 1 | Central | 11 | 15 | 180 | [Browse](divisions/central-zm101/) |
| 2 | Copperbelt | 10 | 22 | 253 | [Browse](divisions/copperbelt-zm102/) |
| 3 | Eastern | 15 | 20 | 206 | [Browse](divisions/eastern-zm103/) |
| 4 | Luapula | 12 | 15 | 169 | [Browse](divisions/luapula-zm104/) |
| 5 | Lusaka | 7 | 13 | 130 | [Browse](divisions/lusaka-zm105/) |
| 6 | Muchinga | 8 | 8 | 104 | [Browse](divisions/muchinga-zm106/) |
| 7 | Northern | 12 | 13 | 180 | [Browse](divisions/northern-zm107/) |
| 8 | North-Western | 11 | 12 | 162 | [Browse](divisions/north-western-zm108/) |
| 9 | Southern | 14 | 19 | 242 | [Browse](divisions/southern-zm109/) |
| 10 | Western | 16 | 19 | 227 | [Browse](divisions/western-zm110/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 10 province records |
| [all-district.json](data/all-district.json) | JSON | All 116 district records |
| [all-constituency.json](data/all-constituency.json) | JSON | All 156 constituency records |
| [all-ward.json](data/all-ward.json) | JSON | All 1,853 ward records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-3 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=district, 3=constituency, 4=ward |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{district-slug}/
divisions/{province-slug}/{district-slug}/{constituency-slug}/
```

Wards are listed inline in each constituency's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
Zambia Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/zambia-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
