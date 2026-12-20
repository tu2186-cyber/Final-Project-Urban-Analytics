# Subway Accessibility in Relation to Childcare Facilities in NYC

Effective subway accessibility for low-income children under 6 in New York City, and its relation to childcare and Universal Pre-K facilities.

**PLANA6921 Practicum: Urban Analytics for Social Good · Final Project**
Natalie Aramendia · Ahyun Hwang · Tandika Nisaa Utami

This repository contains the documented code and data behind the final report and presentation. The full analysis is in **`Final_Project_MTA.ipynb`**, which can be read directly on GitHub with all outputs shown.

---

## 1. Project summary

**Research question.** In NYC census tracts with higher proportions of low-income children under 6, does effective subway accessibility within 0.5 miles, accounting for ADA accessibility and elevator reliability, differ significantly from tracts with lower proportions, particularly in relation to childcare and Universal Pre-K facilities?

| PICO | Definition |
|---|---|
| Population (P) | Census tracts where more than 20% of children under 6 are low-income (below 200% of the federal poverty level) |
| Indicator (I) | Effective subway accessibility within 0.5 mile: station fully ADA accessible **and** average elevator availability ≥ 95% over the last 12 months |
| Comparison (C) | Census tracts where 20% or fewer of children under 6 are low-income |
| Outcome (O) | Differences in subway accessibility coverage between P and C, including access to childcare and Universal Pre-K facilities |

**Main results**

1. Childcare sites in P tracts are less often within 0.5 mile of an accessible elevator entrance than those in C tracts (26.8% vs 37.0%, −10.2 percentage points); Pre-K sites show a small opposite difference (+3.0 points). *(Descriptive)*
2. P tracts have lower mean subway coverage than C tracts (23.2% vs 28.7%, −5.5 points; Welch's t-test p = 0.002). *(Inferential)*
3. The stations whose upgrade would reach the most low-income children under 6 are 55 St, 50 St and Fort Hamilton Pkwy (Brooklyn); 12 of the top 20 candidates are in Brooklyn and 5 in the Bronx.

## 2. Repository contents

| File | Description |
|---|---|
| `Final_Project_MTA.ipynb` | Full analysis, organized by the three analytical steps |
| `README.md` | This file: data sources, how to reproduce, parameters, limitations |
| `requirements.txt` | Python packages |
| Data files (see Section 3) | The nine input files, stored in the same folder as the notebook |
| `station_priority_ranking.csv` | Output: ranking of candidate stations (Section 5.1) |
| `Fort_Hamilton_All_Bus_Routes_Map.png` | Output: neighborhood-scale map (Section 5.2 |

## 3. Data sources

All data are public. **The exact files used in this analysis are included in this repository**, next to the notebook. Using these files gives the same numbers as the report; downloading again from the original portals (links below) may give slightly different numbers because open data are updated regularly.

The notebook reads each file by the name below from the **same folder as the notebook**, so keep the file names unchanged.

| Dataset | Source | Status / vintage | File name used | Link |
|---|---|---|---|---|
| Age by Ratio of Income to Poverty Level (Table B17024), census tracts, NYC counties | U.S. Census Bureau | ACS 2024 5-year estimates | `ACSDT5Y2024.B17024-Data.csv` | https://data.census.gov/table/ACSDT5Y2024.B17024 |
| 2020 Census Tracts | NYC Department of City Planning (NYC Open Data) | Nov 2, 2026 | `2020_Census_Tracts_20261201.geojson` | https://data.cityofnewyork.us/City-Government/2020-Census-Tracts/63ge-mke6 |
| MTA Subway Stations | MTA (NY Open Data) | Dec 1, 2026 | `MTA_Subway_Stations_20261201.geojson` | https://data.ny.gov/d/39hk-dx4f |
| MTA Subway Entrances and Exits: 2024 | MTA (NY Open Data) | Dec 5, 2025 | `MTA_Subway_Entrances_and_Exits__2024_20261201.geojson` | https://data.ny.gov/d/i9wp-a4ja |
| MTA NYCT Subway Elevator and Escalator Availability: Beginning 2015 | MTA (NY Open Data) | Nov 13, 2026 | `MTA_NYCT_Subway_Elevator_and_Escalator_Availability__Beginning_2015_20261130.csv` | https://data.ny.gov/d/rc78-7x78 |
| Active NYC Health Code Regulated Child Care Programs | NYC Department of Health and Mental Hygiene (NYC Open Data) | Dec 1, 2026 | `Active_NYC_Health_Code_Regulated_Child_Care_Programs_20261130.csv` | https://data.cityofnewyork.us/d/gy3q-4tzp |
| Universal Pre-K (UPK) School Locations | NYC Department of Education (NYC Open Data) | Nov 26, 2024 | `Universal_Pre-K_(UPK)_School_Locations_20261130.csv` | https://data.cityofnewyork.us/d/kiyv-ks3f |
| MTA Bus Stops | MTA (NY Open Data) | Dec 2, 2026 | `MTA_Bus_Stops_20261213.geojson` | https://data.ny.gov/d/2ucp-7wg5 |
| MTA Bus Routes | MTA (NY Open Data) | Dec 2, 2026 | `MTA_Bus_Routes_20261213.geojson` | https://catalog.data.gov/dataset/mta-bus-routes |

## 4. Limitations

- **Distance-based access:** straight-line 0.5-mile catchments, not actual walking routes, street conditions or travel times.
- **Missing entrance data:** 38 of the 103 eligible stations have no mapped elevator entrance and are excluded from the catchments; with station-location proxies the P/C gap remains negative but shrinks (−5.46 → −3.09 points).
- **Population assumptions:** children are assumed to be evenly distributed within each census tract.
- **Facility access is spatial overlap only:** the analysis does not model complete trips (transfers, destination station, last-mile walk), and facility comparisons are descriptive.
- **Data versions:** open data are updated over time; results correspond to the versions listed in Section 3.
