# Data

Only the files the core study reads are in this repository.

| Folder | Rivers | Source | Licence |
|---|---|---|---|
| `saugeen/saugeenday_dataset.tsf` | Saugeen at Walkerton, Ontario (daily, 1915–1979) | Monash Time Series Forecasting Archive (Godahewa et al. 2021), via Zenodo | CC BY 4.0 |
| `denmark/` | Gudenå (35320397), Storå (12430456), Skjern Å (13230551) | CAMELS-DK (Liu et al. 2024, GEUS) | CC BY 4.0 |
| `denmark_test/` | 10 more Danish rivers (Køge Å, Kolding Å, Havelse Å, Tuse Å, Rohden Å, Brøns Å, Hover Å, Brede Å, Vejle Å, Villestrup Å) | CAMELS-DK | CC BY 4.0 |
| `denmark_rain/precipitation_mm_per_day.csv` | catchment precipitation (mm/day) of the 13 Danish rivers, one column per station, 1989-01-02 to 2019-12-31 | CAMELS-DK | CC BY 4.0 |
| `usa/` | Flathead (USGS 12358500, Montana), Nehalem (14301000, Oregon), Blanco (08171000, Texas), Gila (09430500, New Mexico) | USGS National Water Information System, daily mean discharge | public domain (US Government) |

- The `denmark/` files are readable copies of the CAMELS-DK station files (one row per day, 1989-01-02 to 2023-12-31). The study uses only `flow_observed_m3s` (observed flow); the other columns are weather and model output.
- The `denmark_test/` files hold only `date` and `flow_observed_m3s`, 1990–2019.
- `denmark_rain/` is used only to check the cycle (notebooks 7 and 8), never in the decomposition or the features. It starts in 1989 so that the 12-month rain total exists from 1990.
- The `usa/` files hold 1990–2019: `flow_observed_m3s` (USGS cubic feet per second × 0.0283168) and the USGS qualifiers (`A` = approved, `e` = estimated). The Nehalem misses 2017-05-05.
- CAMELS-DK gives station numbers only. The river names are the named river at each gauge in OpenStreetMap.

Please cite the original datasets when using these files.
