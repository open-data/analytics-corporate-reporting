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
Generated at: `2026-12-11T05:49:31+00:00`
As of date: `2026-12-11`
Packages assessed: `20833`
Resources assessed: `106514`

### Split JSON Outputs
| File | Group | Jurisdiction values | Packages | Resources |
| --- | --- | --- | --- | --- |
| freshness_tree_federal.json | Federal | federal | 15525 | 71821 |
| freshness_tree_provincial.json | Provincial | provincial | 5175 | 33773 |
| freshness_tree_municipal_user.json | Municipal and user | municipal, user | 133 | 920 |

### Package Jurisdictions
```mermaid
pie showData title Package jurisdiction
    "federal": 15525
    "provincial": 5175
    "municipal": 133
```

### Package Freshness Status
```mermaid
pie showData title Package freshness status
    "unknown": 16412
    "late": 2225
    "current": 2096
    "due_soon": 100
```

### Resource Freshness Status
```mermaid
pie showData title Resource freshness status
    "unknown": 74915
    "late": 17104
    "current": 13581
    "due_soon": 914
```

### Package Update Timing
```mermaid
pie showData title Package timing against expected update date
    "Late > 1 year": 1649
    "Late 91-365 days": 375
    "Late 31-90 days": 116
    "Late 8-30 days": 55
    "Late 1-7 days": 30
    "Due in 0-7 days": 100
    "Due in 8-30 days": 206
    "Current > 30 days": 1890
    "Unknown": 16412
```

### Departments Keeping Data Current
```mermaid
xychart-beta
    title "Departments with highest current package share"
    x-axis ["fintrac-canafe", "chrc-ccdp", "pei-ipe", "ic", "pwgsc-tpsgc", "ns-ne", "isc-sac", "apa", "prairiescan", "on", "ccohs-cchst", "bc-cb", "cer-rec", "cstm-mstc", "iic-iac"]
    y-axis "Current packages (%)" 0 --> 100
    bar [91, 67, 64, 48, 44, 42, 41, 40, 40, 38, 36, 34, 34, 31, 30]
```

### Skipped Jurisdictions
None.
<!-- FRESHCHECK_REPORT_END -->
