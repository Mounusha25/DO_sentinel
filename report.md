# Monitoring report, 2026-12-17T13:24:07+00:00

* Sites checked: 14 (failed: none)
* Retrain recommended: USGS-02344630, USGS-03290500, USGS-08065350
* Input drift alerts (two or more inputs far outside their normal year-to-year range): USGS-03293500
* Matured forecasts scored so far (forward holdout): 16156

## Forward holdout

| Forecaster | Horizon | n | MAE (mg/L) | 80% coverage |
|---|---|---|---|---|
| gbm | 1 h | 3124 | 0.096 | 0.81 |
| gbm | 3 h | 3128 | 0.175 | 0.81 |
| gbm | 6 h | 3128 | 0.255 | 0.82 |
| gbm | 12 h | 3123 | 0.323 | 0.83 |
| gbm | 24 h | 3093 | 0.383 | 0.84 |
| gbm_weather | 1 h | 112 | 0.104 | 0.80 |
| gbm_weather | 3 h | 112 | 0.196 | 0.84 |
| gbm_weather | 6 h | 112 | 0.315 | 0.82 |
| gbm_weather | 12 h | 112 | 0.386 | 0.77 |
| gbm_weather | 24 h | 112 | 0.508 | 0.70 |

## Sites

| Site | Model | Weather | Action | Input drift | Output drift | Retrain |
|---|---|---|---|---|---|---|
| USGS-01184000 | gbm | disabled | none | elevated | unknown | no |
| USGS-01654500 | gbm | disabled | none | major (1 major) | unknown | no |
| USGS-02110400 | gbm | disabled | none | major (1 major) | unknown | no |
| USGS-02110704 | gbm | disabled | none | major (1 major) | unknown | no |
| USGS-02336313 | gbm | disabled | none | moderate | unknown | no |
| USGS-02344630 | gbm | disabled | none | elevated | unknown | yes: MAE at 1 h is 3.71x its evaluation level; MAE at 3 h is 1.92x its evaluation level; MAE at 6 h is 1.29x its evaluation level; interval coverage 0.58 below 0.65 |
| USGS-03290500 | gbm | disabled | none | elevated | unknown | yes: 36% of DO missing over the last 7 days |
| USGS-03293500 | gbm | disabled | none | major (2 major) | unknown | no |
| USGS-05576195 | gbm | disabled | warning | major (1 major) | unknown | no |
| USGS-07143672 | gbm | disabled | none | elevated | unknown | no |
| USGS-08065350 | gbm | disabled | none | major (1 major) | unknown | yes: MAE at 1 h is 2.03x its evaluation level; MAE at 3 h is 1.53x its evaluation level; MAE at 6 h is 1.27x its evaluation level |
| USGS-08068000 | gbm | disabled | none | stable | unknown | no |
| USGS-08211200 | gbm | disabled | none | major (1 major) | unknown | no |
| USGS-10133650 | gbm | disabled | none | moderate | unknown | no |
