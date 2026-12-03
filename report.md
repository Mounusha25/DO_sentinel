# Monitoring report, 2026-12-03T00:59:18+00:00

* Sites checked: 14 (failed: none)
* Retrain recommended: USGS-02344630, USGS-05576195, USGS-08065350
* Input drift alerts (two or more inputs far outside their normal year-to-year range): none
* Matured forecasts scored so far (forward holdout): 13265

## Forward holdout

| Forecaster | Horizon | n | MAE (mg/L) | 80% coverage |
|---|---|---|---|---|
| gbm | 1 h | 2551 | 0.099 | 0.80 |
| gbm | 3 h | 2554 | 0.176 | 0.80 |
| gbm | 6 h | 2556 | 0.252 | 0.81 |
| gbm | 12 h | 2537 | 0.315 | 0.84 |
| gbm | 24 h | 2507 | 0.363 | 0.86 |
| gbm_weather | 1 h | 112 | 0.104 | 0.80 |
| gbm_weather | 3 h | 112 | 0.196 | 0.84 |
| gbm_weather | 6 h | 112 | 0.315 | 0.82 |
| gbm_weather | 12 h | 112 | 0.386 | 0.77 |
| gbm_weather | 24 h | 112 | 0.508 | 0.70 |

## Sites

| Site | Model | Weather | Action | Input drift | Output drift | Retrain |
|---|---|---|---|---|---|---|
| USGS-01184000 | gbm | disabled | none | elevated | major | no |
| USGS-01654500 | gbm | disabled | none | elevated | major | no |
| USGS-02110400 | gbm | disabled | none | stable | major | no |
| USGS-02110704 | gbm | disabled | none | elevated | major | no |
| USGS-02336313 | gbm | disabled | none | stable | major | no |
| USGS-02344630 | gbm | disabled | none | stable | major | yes: MAE at 1 h is 4.91x its evaluation level; MAE at 3 h is 2.34x its evaluation level; MAE at 6 h is 1.52x its evaluation level; interval coverage 0.48 below 0.65 |
| USGS-03290500 | gbm | disabled | none | stable | major | no |
| USGS-03293500 | gbm | disabled | none | stable | major | no |
| USGS-05576195 | gbm | disabled | none | elevated | unknown | yes: 81% of DO missing over the last 7 days |
| USGS-07143672 | gbm | disabled | none | elevated | major | no |
| USGS-08065350 | gbm | disabled | none | major (1 major) | major | yes: MAE at 1 h is 4.31x its evaluation level; MAE at 3 h is 2.98x its evaluation level; MAE at 6 h is 2.14x its evaluation level; MAE at 12 h is 1.60x its evaluation level; MAE at 24 h is 1.53x its evaluation level; interval coverage 0.53 below 0.65 |
| USGS-08068000 | gbm | disabled | none | major (1 major) | major | no |
| USGS-08211200 | gbm | disabled | none | major (1 major) | major | no |
| USGS-10133650 | gbm | disabled | none | elevated | major | no |
