## [Samank Gupta](https://github.com/samankgupta)

# F1 Overtake Prediction 🏎️

This project predicts overtaking events in Formula 1 races using telemetry and race data using FastF1 API. It includes both **regression models** (to predict laps to overtake) and **classification models** (to predict whether an overtake will happen in the next few laps).

## Features

- Predict `LapsToOvertake` for a chaser-defender pair using LSTM, GRU, Hybrid (CNN+LSTM), and Transformer models.
- Predict if an overtake will occur in the next X laps using a classification neural network.
- Handles sequence data with sliding windows of past laps.
- Data preprocessing with scaling, one-hot encoding, and handling missing values.


## Data

The project uses processed F1 telemetry and race data. Each row contains:

- Numerical features like `PaceDelta`, `GapToAhead`, `TyreLife`, `SectorTimes`, etc.
- Categorical features like `ChaserTyreAgeClass` and `DefenderTyreAgeClass`.
- Group identifiers: `Race`, `Year`, `Session`, `Chaser`, `Defender`, `CurrentLap`.
- Target:
  - Regression: `LapsToOvertake` (number of laps it will take for the chaser to overtake).
  - Classification: `OvertakeNextXLaps` (0/1 flag if overtake occurs in next X laps).


## Models

### Regression Models

1. **LSTM**
2. **GRU**
3. **Hybrid (CNN + LSTM)**
4. **Transformer**

### Classification Model

- Fully-connected neural network with dense layers, dropout, and batch normalization.


## Files

- `F1_Overtake.ipynb` - python notebook.
- `f1_master_overtake_data.csv` - master dataset generated using [FastF1 API](https://docs.fastf1.dev/index.html).


## Usage

```python
# Regression
from predict_overtake import predict_overtake

pred_laps = predict_overtake(model_gru, scaler, df_reg, 
                             race="Monaco Grand Prix", year=2025, session="R", 
                             chaser="ALB", defender="RUS", current_lap=48)
print("Predicted laps to overtake:", pred_laps)
```


```python
# Classification
from predict_overtake import predict_overtake_class

will_overtake = predict_overtake_class(model_class, scaler_class, df_class,
                                       race="Australian Grand Prix", year=2025, session="R",
                                       chaser="ANT", defender="HUL", current_lap=8)
print("Overtake likely:", will_overtake)
