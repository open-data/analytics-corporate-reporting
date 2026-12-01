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
Generated at: `2026-12-01T01:53:37+00:00`
As of date: `2026-12-01`
Packages assessed: `48365`
Resources assessed: `244831`

### Split JSON Outputs
| File | Group | Jurisdiction values | Packages | Resources |
| --- | --- | --- | --- | --- |
| freshness_tree_federal.json | Federal | federal | 36317 | 167209 |
| freshness_tree_provincial.json | Provincial | provincial | 11762 | 75965 |
| freshness_tree_municipal_user.json | Municipal and user | municipal, user | 286 | 1657 |

### Package Jurisdictions
```mermaid
pie showData title Package jurisdiction
    "federal": 36317
    "provincial": 11762
    "municipal": 286
```

### Package Freshness Status
```mermaid
pie showData title Package freshness status
    "unknown": 38314
    "late": 5143
    "current": 4730
    "due_soon": 178
```

### Resource Freshness Status
```mermaid
pie showData title Resource freshness status
    "unknown": 174043
    "late": 39078
    "current": 30759
    "due_soon": 951
```

### Package Update Timing
```mermaid
pie showData title Package timing against expected update date
    "Late > 1 year": 3603
    "Late 91-365 days": 1073
    "Late 31-90 days": 268
    "Late 8-30 days": 80
    "Late 1-7 days": 119
    "Due in 0-7 days": 178
    "Due in 8-30 days": 466
    "Current > 30 days": 4264
    "Unknown": 38314
```

### Departments Keeping Data Current
```mermaid
xychart-beta
    title "Departments with highest current package share"
    x-axis ["chrc-ccdp", "fintrac-canafe", "apa", "csps-efpc", "pei-ipe", "tf", "pwgsc-tpsgc", "ns-ne", "ic", "on", "ccohs-cchst", "cmc-mcc", "bc-cb", "ab", "cmhc-schl"]
    y-axis "Current packages (%)" 0 --> 100
    bar [78, 75, 67, 60, 58, 50, 48, 44, 41, 41, 40, 36, 35, 27, 27]
```

### Skipped Jurisdictions
None.
<!-- FRESHCHECK_REPORT_END -->
