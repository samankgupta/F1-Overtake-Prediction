# F1 Overtake Prediction 🏎️

## Samank Gupta (https://github.com/samankgupta)

Predict whether a car will overtake the car ahead within the next X laps using lap-level telemetry and session data extracted via `fastf1` API.

Current version of the notebook only predicts if an overtake might happen in the next few laps (classification), future version would also try to predict when an overtake might happen.

---

## Files

- `F1_Overtake.ipynb` - main notebook (data extraction, processing, model).
- `f1_master_overtake_data.csv` - master dataset generated using [FastF1 API](https://docs.fastf1.dev/index.html).

---
