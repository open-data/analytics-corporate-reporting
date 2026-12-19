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
Generated at: `2026-12-19T05:01:42+00:00`
As of date: `2026-12-19`
Packages assessed: `48594`
Resources assessed: `246688`

### Split JSON Outputs
| File | Group | Jurisdiction values | Packages | Resources |
| --- | --- | --- | --- | --- |
| freshness_tree_federal.json | Federal | federal | 36369 | 167531 |
| freshness_tree_provincial.json | Provincial | provincial | 11938 | 77496 |
| freshness_tree_municipal_user.json | Municipal and user | municipal, user | 287 | 1661 |

### Package Jurisdictions
```mermaid
pie showData title Package jurisdiction
    "federal": 36369
    "provincial": 11938
    "municipal": 287
```

### Package Freshness Status
```mermaid
pie showData title Package freshness status
    "unknown": 38512
    "late": 5208
    "current": 4747
    "due_soon": 127
```

### Resource Freshness Status
```mermaid
pie showData title Resource freshness status
    "unknown": 175612
    "late": 40013
    "current": 30154
    "due_soon": 909
```

### Package Update Timing
```mermaid
pie showData title Package timing against expected update date
    "Late > 1 year": 3794
    "Late 91-365 days": 901
    "Late 31-90 days": 248
    "Late 8-30 days": 151
    "Late 1-7 days": 114
    "Due in 0-7 days": 127
    "Due in 8-30 days": 507
    "Current > 30 days": 4240
    "Unknown": 38512
```

### Departments Keeping Data Current
```mermaid
xychart-beta
    title "Departments with highest current package share"
    x-axis ["chrc-ccdp", "fintrac-canafe", "apa", "csps-efpc", "pei-ipe", "ccohs-cchst", "pwgsc-tpsgc", "tf", "ns-ne", "ic", "on", "cmc-mcc", "bc-cb", "cer-rec", "ab"]
    y-axis "Current packages (%)" 0 --> 100
    bar [78, 75, 67, 60, 58, 52, 51, 50, 43, 40, 40, 36, 35, 32, 27]
```

### Skipped Jurisdictions
None.
<!-- FRESHCHECK_REPORT_END -->
