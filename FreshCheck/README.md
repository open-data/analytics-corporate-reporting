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
Generated at: `2026-12-05T20:24:19+00:00`
As of date: `2026-12-05`
Packages assessed: `48505`
Resources assessed: `246122`

### Split JSON Outputs
| File | Group | Jurisdiction values | Packages | Resources |
| --- | --- | --- | --- | --- |
| freshness_tree_federal.json | Federal | federal | 36336 | 167286 |
| freshness_tree_provincial.json | Provincial | provincial | 11883 | 77178 |
| freshness_tree_municipal_user.json | Municipal and user | municipal, user | 286 | 1658 |

### Package Jurisdictions
```mermaid
pie showData title Package jurisdiction
    "federal": 36336
    "provincial": 11883
    "municipal": 286
```

### Package Freshness Status
```mermaid
pie showData title Package freshness status
    "unknown": 38443
    "late": 5152
    "current": 4723
    "due_soon": 187
```

### Resource Freshness Status
```mermaid
pie showData title Resource freshness status
    "unknown": 175239
    "late": 39205
    "current": 30506
    "due_soon": 1172
```

### Package Update Timing
```mermaid
pie showData title Package timing against expected update date
    "Late > 1 year": 3605
    "Late 91-365 days": 1071
    "Late 31-90 days": 260
    "Late 8-30 days": 131
    "Late 1-7 days": 85
    "Due in 0-7 days": 187
    "Due in 8-30 days": 438
    "Current > 30 days": 4285
    "Unknown": 38443
```

### Departments Keeping Data Current
```mermaid
xychart-beta
    title "Departments with highest current package share"
    x-axis ["chrc-ccdp", "fintrac-canafe", "apa", "csps-efpc", "pei-ipe", "tf", "pwgsc-tpsgc", "ccohs-cchst", "ns-ne", "ic", "on", "cmc-mcc", "bc-cb", "cer-rec", "cmhc-schl"]
    y-axis "Current packages (%)" 0 --> 100
    bar [78, 75, 67, 60, 58, 50, 49, 45, 44, 41, 40, 36, 35, 32, 27]
```

### Skipped Jurisdictions
None.
<!-- FRESHCHECK_REPORT_END -->
