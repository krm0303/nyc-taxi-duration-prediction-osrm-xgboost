# NYC Taxi Trip Duration Prediction with Traffic

This project predicts the total duration of NYC taxi trips by combining:
1. **OSRM (no-traffic)** travel time as the base estimate.
2. **XGBoost** model to predict traffic delay based on trip features.
3. Final prediction = OSRM time + predicted traffic delay.

## Workflow
1. Extract base travel time from OSRM running in Docker.
2. Collect and prepare NYC taxi trip dataset.
3. Train XGBoost model for traffic delay prediction.
4. Combine results for final trip duration prediction.

## Technologies Used
- Python
- Jupyter Notebook
- OSRM (Docker)
- XGBoost
- Pandas / NumPy / Scikit-learn

## Example
- **Base travel time (OSRM)**: 12 minutes
- **Predicted traffic delay**: 5 minutes
- **Final predicted duration**: 17 minutes

## Repository Contents
- `notebooks/` — Jupyter notebooks with code and analysis.
- `README.md` — This file.
- `.gitignore` — Files excluded from version control.

---

**Author**: Kasra  

