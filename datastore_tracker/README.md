# Datastore Tracker Report
[![Update CKAN Datastore Stats](https://github.com/open-data/analytics-corporate-reporting/actions/workflows/action_datastore_tracker.yml/badge.svg)](https://github.com/open-data/analytics-corporate-reporting/actions/workflows/action_datastore_tracker.yml) ![GitHub last commit](https://img.shields.io/github/last-commit/open-data/analytics-corporate-reporting?path=datastore_tracker%2FREADME.md)
#### The Datastore Tracker Report captures stats on the Open.Canada.ca CKAN Datastore. 



| CSV | Description | Flatdata viewer |
|---|---|---|
| DS_num_tracker.csv | Daily datastore summary metrics (counts, sizes, uploaded/remote source). | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/DS_num_tracker.csv) |
| org_stats.csv | Organization-level usage (size, counts). | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/org_stats.csv) |
| ds-resources.csv | Resource list with datastore stats. | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/ds-resources.csv) |
| ds-dictionary-use.csv | Tracks if CKAN DS dictionary has been used. Count number of fields with data type, labels, and notes completed in each table  | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/ds-dictionary-use.csv) |
| res_views.csv | Captures list of resource views available | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/res_views.csv) |
| res_relations.csv | Resource relationship metadata. | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/res_relations.csv) |
| res_validation_status.csv | Status of ckanext-validation checks on resources. | [![Static Badge](https://img.shields.io/badge/Open%20in%20Flatdata%20Viewer-FF00E8?style=for-the-badge&logo=github&logoColor=black)](https://flatgithub.com/open-data/analytics-corporate-reporting?filename=datastore_tracker/res_validation_status.csv) |

#### Resource Validation Status
<!-- VALIDATION_STATUS_CHART_START -->

```mermaid
---
config:
  theme: dark
---
pie showData title Resource Validation Status
    "success": 1942
    "failure": 838
```

<!-- VALIDATION_STATUS_CHART_END -->

#### Resource View Types
<!-- RESOURCE_VIEW_TYPES_CHART_START -->

```mermaid
---
config:
  theme: dark
---
pie showData title Resource View Types
    "datatables_view": 1836
    "text_view": 72
    "openapi_view": 2
    "power_bi_view": 2
    "image_view": 1
```

<!-- RESOURCE_VIEW_TYPES_CHART_END -->

#### Resource counts by URL host and org
<!-- RESOURCE_COUNTS_START -->
| url_host | owner | resource_count |
|---|---|---|
| od-do.agr.gc.ca | aafc-aac | 3 |
| open.canada.ca | aafc-aac | 2 |
| open.canada.ca | cbsa-asfc | 4 |
| open.canada.ca | cer-rec | 2 |
| open.canada.ca | cfia-acia | 95 |
| open.canada.ca | cic | 1 |
| open.canada.ca | cnsc-ccsn | 22 |
| open.canada.ca | cra-arc | 364 |
| open.canada.ca | crtc | 2 |
| open.canada.ca | csa-asc | 3 |
| open.canada.ca | csec-cstc | 3 |
| open.canada.ca | csps-efpc | 1 |
| open.canada.ca | dfatd-maecd | 36 |
| open.canada.ca | dnd-mdn | 8 |
| open.canada.ca | ec | 21 |
| open.canada.ca | elections | 22 |
| open.canada.ca | esdc-edsc | 284 |
| open.canada.ca | fin | 13 |
| open.canada.ca | hc-sc | 84 |
| open.canada.ca | iaac-aeic | 2 |
| open.canada.ca | ic | 9 |
| open.canada.ca | irb-cisr | 9 |
| open.canada.ca | isc-sac | 10 |
| open.canada.ca | lac-bac | 6 |
| open.canada.ca | nrc-cnrc | 1 |
| open.canada.ca | nrcan-rncan | 23 |
| open.canada.ca | opc-cpvp | 4 |
| open.canada.ca | osfi-bsif | 33 |
| open.canada.ca | pc | 408 |
| open.canada.ca | pch | 3 |
| open.canada.ca | pco-bcp | 2 |
| open.canada.ca | phac-aspc | 6 |
| open.canada.ca | ps-sp | 2 |
| open.canada.ca | psc-cfp | 45 |
| open.canada.ca | rcmp-grc | 1 |
| open.canada.ca | ssc-spc | 13 |
| open.canada.ca | tbs-sct | 86 |
| open.canada.ca | tc | 17 |
| open.canada.ca | wd-deo | 5 |
| www.canada.ca | cra-arc | 177 |
| www.canada.ca | tbs-sct | 2 |
<!-- RESOURCE_COUNTS_END -->


#### Dictionary edit radar (by type)
<!-- DICT_RADAR_START -->
```mermaid
radar-beta
  axis T["Type"], L["Label"], N["Notes"]
  curve u["Upload"]{0.00052, 0.00102, 0.00099}
  curve r["Remote"]{0, 0, 0}

  showLegend true

  min 0
  graticule circle
  ticks 5
```
<!-- DICT_RADAR_END -->


#### Top 20 Orgs by View Count
<!-- TOP_20_OWNERS_CHART_START -->

```mermaid
---
config:
  theme: dark
---
pie showData title Top 20 Orgs by View Count
    "cra-arc": 541
    "pc": 410
    "esdc-edsc": 297
    "tbs-sct": 107
    "cfia-acia": 103
    "hc-sc": 88
    "psc-cfp": 45
    "dfatd-maecd": 36
    "osfi-bsif": 33
    "nrcan-rncan": 29
    "cnsc-ccsn": 27
    "ec": 22
    "elections": 21
    "tc": 18
    "fin": 15
    "ssc-spc": 15
    "isc-sac": 11
    "csa-asc": 9
    "ic": 9
    "irb-cisr": 9
```

<!-- TOP_20_OWNERS_CHART_END -->



#### Resource Relation Type
<!-- RESOURCE_RELATION_TYPE_CHART_START -->

```mermaid
---
config:
  theme: dark
---
pie showData title Resource Relation Type
    "defines": 2
    "references": 2
    "defined_by": 1
    "referenced_by": 1
```

<!-- RESOURCE_RELATION_TYPE_CHART_END -->
