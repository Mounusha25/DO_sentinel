# Monitoring report, 2027-01-02T06:42:31+00:00

* Sites checked: 14 (failed: none)
* Retrain recommended: USGS-07143672, USGS-08211200
* Input drift alerts (two or more inputs far outside their normal year-to-year range): none
* Matured forecasts scored so far (forward holdout): 18766

## Forward holdout

| Forecaster | Horizon | n | MAE (mg/L) | 80% coverage |
|---|---|---|---|---|
| gbm | 1 h | 3649 | 0.092 | 0.81 |
| gbm | 3 h | 3652 | 0.166 | 0.82 |
| gbm | 6 h | 3652 | 0.243 | 0.83 |
| gbm | 12 h | 3632 | 0.313 | 0.84 |
| gbm | 24 h | 3621 | 0.376 | 0.84 |
| gbm_weather | 1 h | 112 | 0.104 | 0.80 |
| gbm_weather | 3 h | 112 | 0.196 | 0.84 |
| gbm_weather | 6 h | 112 | 0.315 | 0.82 |
| gbm_weather | 12 h | 112 | 0.386 | 0.77 |
| gbm_weather | 24 h | 112 | 0.508 | 0.70 |

## Sites

| Site | Model | Weather | Action | Input drift | Output drift | Retrain |
|---|---|---|---|---|---|---|
| USGS-01184000 | gbm | disabled | maintenance | elevated | unknown | no |
| USGS-01654500 | gbm | disabled | none | elevated | unknown | no |
| USGS-02110400 | gbm | disabled | none | elevated | unknown | no |
| USGS-02110704 | gbm | disabled | none | stable | unknown | no |
| USGS-02336313 | gbm | disabled | none | stable | unknown | no |
| USGS-02344630 | gbm | disabled | none | stable | unknown | no |
| USGS-03290500 | gbm | disabled | none | stable | unknown | no |
| USGS-03293500 | gbm | disabled | none | major (1 major) | unknown | no |
| USGS-05576195 | gbm | disabled | warning | major (1 major) | unknown | no |
| USGS-07143672 | gbm | disabled | none | moderate | unknown | yes: MAE at 1 h is 1.61x its evaluation level; interval coverage 0.57 below 0.65; 51% of DO missing over the last 7 days |
| USGS-08065350 | gbm | disabled | none | elevated | unknown | no |
| USGS-08068000 | gbm | disabled | none | stable | unknown | no |
| USGS-08211200 | gbm | disabled | none | major (1 major) | unknown | yes: MAE at 1 h is 1.25x its evaluation level; MAE at 3 h is 1.32x its evaluation level |
| USGS-10133650 | gbm | disabled | none | elevated | unknown | no |
