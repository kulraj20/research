# Data

Only the files the core study reads are in this repository.

| Folder | Rivers | Source | Licence |
|---|---|---|---|
| `saugeen/saugeenday_dataset.tsf` | Saugeen at Walkerton, Ontario (daily, 1915–1979) | Monash Time Series Forecasting Archive (Godahewa et al. 2021), via Zenodo | CC BY 4.0 |
| `denmark/` | Gudenå (35320397), Storå (12430456), Skjern Å (13230551) | CAMELS-DK (Liu et al. 2024, GEUS) | CC BY 4.0 |
| `denmark_test/` | 10 more Danish rivers (Køge Å, Kolding Å, Havelse Å, Tuse Å, Rohden Å, Brøns Å, Hover Å, Brede Å, Vejle Å, Villestrup Å) | CAMELS-DK | CC BY 4.0 |

- The `denmark/` files are readable copies of the CAMELS-DK station files (one row per day, 1989-01-02 to 2023-12-31). The study uses only `flow_observed_m3s` (observed flow); the other columns are weather and model output.
- The `denmark_test/` files hold only `date` and `flow_observed_m3s`, 1990–2019.
- CAMELS-DK gives station numbers only. The river names are the named river at each gauge in OpenStreetMap.

Please cite the original datasets when using these files.
