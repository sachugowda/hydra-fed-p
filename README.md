# hydra-fed-p

Code for a study of federated vs. pooled vs. local groundwater-level forecasting
across Karnataka districts, using telemetry data from India's National Water Data
Portal (NWDP). Work in progress; a paper draft is in preparation.

**Task:** 7-day-ahead (28 six-hourly steps) groundwater level forecasting.
**Clients:** 22 Karnataka districts for training, 4 held-out districts
(Chikkamagaluru, Davanagere, Kalaburagi, Bidar) for unseen-district tests.
**Methods compared:** Persistence, Local, Centralized, FedAvg, FedProx, FedPer,
Ditto, and a similarity-weighted personalized aggregation (notebook 10).

## Notebooks (run in order on Kaggle)

| # | Notebook | What it does |
|---|---|---|
| 01 | `01_data_audit` | Download and audit CGWB/Karnataka 6-hourly groundwater telemetry; cleaning rules |
| 02 | `02_rainfall_acquisition` | Hourly rainfall telemetry: cleaning, rolling features |
| 03 | `03_gw_rainfall_merge_v2` | Nearest-station (haversine) groundwater-rainfall merge; continuous zero-filled rainfall |
| 04 | `04_static_hydrogeology_join` | Aquifer, basin, village and tank layers joined to stations (includes CRS fix) |
| 05 | `05_client_profile_similarity` | District profiles; S_static, S_dynamic and D_hydro similarity matrices |
| 06 | `06_local_centralized_fedavg_1step_exploratory` | Exploratory 1-step-ahead comparison. No seed set; superseded by 07. Used only to motivate the 7-day horizon |
| 07 | `07_7day_baseline_comparison` | Persistence, Local, Centralized, FedAvg on the 7-day task (seed 42) |
| 08 | `08_fedprox` | FedProx with mu sweep |
| 09 | `09_fedper_ditto` | FedPer and Ditto |
| 10 | `10_hydrofed_p` | Similarity-weighted aggregation, tau sweep and diagnostics |
| 11 | `11_unseen_district_generalization` | Zero-shot and few-shot tests on the 4 held-out districts |
| 12 | `12_modality_ablation` | Effect of rainfall, aquifer, basin and tank features |
| 13 | `13_multiseed_sweep` | Local, Centralized, FedAvg, FedProx, HydroFed-P over seeds 42, 1-5 (mean +/- std, paired per-district gaps). **v2:** invalid readings (gwl > 0 m) removed before lags, per-district target scaling, persistence baseline |

## Data

Data are not stored in this repository. The notebooks read Kaggle datasets under
the user `sachugowda` (for example `karnataka-multimodal-v1`,
`hydrofed-karnataka-similarity-v1`). Source data come from NWDP; check the
licence of each NWDP resource before redistributing processed data.

## Known limitations

- All reported runs use a single seed (42); multi-seed replication is planned.
- 31 districts appear in the data and similarity matrices; only 22 + 4 take part
  in the forecasting experiments (eligibility: at least 15 stations and 30,000 records).
- About 31.6% of merged rows have no matched rainfall value (staggered station deployment).
- Static hydrogeology features did not improve raw forecast accuracy in the ablation (notebook 12).

## Layout

- `notebooks/` the twelve notebooks with saved outputs
- `results/` final comparison CSVs (to be added)
- `paper/` manuscript files (to be added)
