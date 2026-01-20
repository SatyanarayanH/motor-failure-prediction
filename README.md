# Motor Failure Prediction (RUL Estimation)

## Project Overview
This project implements a predictive maintenance system to estimate the **Remaining Useful Life (RUL)** of turbofan engines using sensor telemetry data. It focuses on identifying early degradation signals in high-pressure components to support proactive maintenance planning.

**Dataset:** NASA CMAPSS Turbofan Jet Engine Data Set (FD001)

## Key Results
* **18%+ Improvement:** Achieved a significantly lower Mean Absolute Error (MAE) compared to the linear baseline by implementing "Piecewise RUL" target engineering.
* **Key Predictors:** Identified **Low-Pressure Turbine Outlet Temperature (Sensor 4)** and **HPC Outlet Static Pressure (Sensor 11)** as the earliest indicators of failure.

## Technical Approach
1.  **Data Cleaning:** Removed low-variance sensors (e.g., Fan Inlet Pressure) to reduce noise.
2.  **Feature Engineering:** Developed "Temporal Memory" features (Rolling Means & Standard Deviations) to capture degradation trends and instability over time.
3.  **Modeling:** Trained a Random Forest Regressor on the engineered features, using a clipped RUL target (capped at 125 cycles) to stabilize training on healthy engines.

## How to Run
1.  Clone the repository.
2.  Install dependencies: `pip install -r requirements.txt`
3.  Download the NASA CMAPSS data and place the `train_FD001.txt` file in a folder named `CMaps/`.
4.  Run the notebook: `jupyter notebook rulnote.ipynb`