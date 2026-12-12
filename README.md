# EV Adoption Forecasting

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Science-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--learn-Forecasting-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Streamlit-Interactive%20Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

**What might the next few years of electric-vehicle adoption look like across different regions?**

This project explores that question using historical EV population data and machine-learning forecasting. It was developed as part of the AICTE Skills4Future Green Skills internship programme with Edunet Foundation and Shell India.

## Explore the dashboard

### Overview and regional trends
<img src="https://github.com/user-attachments/assets/ae145533-cfaf-4e89-a652-fe47b636f826" alt="EV adoption forecasting dashboard overview" width="100%">

### Single-region forecast
<img src="https://github.com/user-attachments/assets/1b81779f-0a27-4526-9371-05d875a17119" alt="Single region forecast" width="100%">

### Compare regions
<img src="https://github.com/user-attachments/assets/a1942895-91e3-454a-8efd-5261b25342e1" alt="Multi-region comparison" width="100%">

## What you can explore

- Forecast EV adoption for a selected region.
- Compare up to three regions side by side.
- View historical data alongside predicted trends.
- Map input CSV columns for year, region and EV count, making the app adaptable to supported CSV schemas.

## How it works

```mermaid
flowchart LR
    A[Historical EV data] --> B[Select year, region and count columns]
    B --> C[Prepare regional time series]
    C --> D[Machine-learning forecast]
    D --> E[Interactive Streamlit dashboard]
    E --> F[Regional trends and comparisons]
```

## Technology

Python · Pandas · NumPy · Scikit-learn · Plotly · Matplotlib · Streamlit · Joblib

## Run locally

```bash
git clone https://github.com/Shrushti77/EV_Charging_Pred.git
cd EV_Charging_Pred

python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

If the repository does not already include the required data/model artefacts, prepare the expected files described by the application: `preprocessed_ev_data.csv` and, optionally, `forecasting_ev_model.pkl`.

## A note on interpretation

Forecasts are model-based estimates from the available historical data, not guarantees of future adoption. Results depend on the dataset, selected columns and model assumptions.

---

<p align="center"><strong>From historical signals to a view of the road ahead.</strong></p>
