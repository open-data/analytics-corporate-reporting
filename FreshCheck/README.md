# FreshCheck

FreshCheck measures whether Open Canada packages and their resources appear current
against the package frequency metadata in the JSONL metadata feed.

The generator reads `https://open.canada.ca/static/od-do-canada.jsonl.gz`, builds
hierarchical package trees, and writes three JSON files grouped by package
`jurisdiction`:

| Output file | Jurisdiction values |
|---|---|
| `freshness_tree_federal.json` | `federal` |
| `freshness_tree_provincial.json` | `provincial` |
| `freshness_tree_municipal_user.json` | `municipal`, `user` |

Each package record contains the organization name, package id, metadata dates,
frequency, jurisdiction, and nested resource records. Each package and resource
also receives:

| Field | Meaning |
|---|---|
| `expected_update_date` | `metadata_modified` plus the package `frequency` interval. |
| `days_until_expected_update` | Positive values mean the item is not due yet; negative values mean it is late. |
| `freshness_status` | `current`, `due_soon`, `late`, or `unknown`. |

Frequency values are parsed as ISO 8601 date durations such as `P1D`, `P1W`,
`P1M`, `P3M`, `P6M`, and `P1Y`. Month and year frequencies use calendar-aware
month addition.

Run locally:

```bash
python3 FreshCheck/fresh_check.py
```

Smoke test without committing generated outputs:

```bash
python3 FreshCheck/fresh_check.py \
  --limit 25 \
  --output-dir FreshCheck/smoke_output \
  --readme FreshCheck/smoke_README.md
rm -rf FreshCheck/smoke_output FreshCheck/smoke_README.md
```

<!-- FRESHCHECK_REPORT_START -->
Generated at: `2026-12-28T06:12:24+00:00`
As of date: `2026-12-28`
Packages assessed: `48624`
Resources assessed: `244509`

### Split JSON Outputs
| File | Group | Jurisdiction values | Packages | Resources |
| --- | --- | --- | --- | --- |
| freshness_tree_federal.json | Federal | federal | 36395 | 167752 |
| freshness_tree_provincial.json | Provincial | provincial | 11942 | 75092 |
| freshness_tree_municipal_user.json | Municipal and user | municipal, user | 287 | 1665 |

### Package Jurisdictions
```mermaid
pie showData title Package jurisdiction
    "federal": 36395
    "provincial": 11942
    "municipal": 287
```

### Package Freshness Status
```mermaid
pie showData title Package freshness status
    "unknown": 38538
    "late": 5212
    "current": 4731
    "due_soon": 143
```

### Resource Freshness Status
```mermaid
pie showData title Resource freshness status
    "unknown": 174709
    "late": 39558
    "current": 29375
    "due_soon": 867
```

### Package Update Timing
```mermaid
pie showData title Package timing against expected update date
    "Late > 1 year": 3797
    "Late 91-365 days": 942
    "Late 31-90 days": 257
    "Late 8-30 days": 130
    "Late 1-7 days": 86
    "Due in 0-7 days": 143
    "Due in 8-30 days": 487
    "Current > 30 days": 4244
    "Unknown": 38538
```

### Departments Keeping Data Current
```mermaid
xychart-beta
    title "Departments with highest current package share"
    x-axis ["fintrac-canafe", "chrc-ccdp", "apa", "csps-efpc", "pei-ipe", "ccohs-cchst", "tf", "pwgsc-tpsgc", "ns-ne", "ic", "on", "cmc-mcc", "bc-cb", "ab", "cstm-mstc"]
    y-axis "Current packages (%)" 0 --> 100
    bar [79, 78, 67, 60, 58, 52, 50, 48, 46, 41, 40, 36, 35, 27, 26]
```

### Skipped Jurisdictions
None.
<!-- FRESHCHECK_REPORT_END -->
