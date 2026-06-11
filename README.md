# Robot Predictive Maintenance Dashboard

This project is a small predictive-maintenance dashboard for a robotics setting. It uses simulated sensor readings from a robot drivetrain/motor system to predict whether the robot is at risk of a near-term mechanical or electrical failure.

The goal is to show a practical robotics workflow:

- collect or simulate sensor data
- train a classifier to detect failure risk
- inspect which sensor signals matter most
- provide a simple dashboard for testing new readings

## Features

- Synthetic robot sensor dataset generator
- Browser-based failure-risk scoring demo
- Python Random Forest prototype kept in `python_streamlit_prototype/src/maintenance_model.py`
- Model metrics: accuracy, precision, recall, F1 score, and confusion matrix
- Feature importance chart
- React/Vite dashboard for live predictions
- Example input controls for temperature, vibration, current, voltage, speed, torque, and operating hours
- Custom CSS frontend styling in `src/styles.css`
- Vercel deployment notes

## Project Structure

```text
.
├── index.html
├── package.json
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── data/
│   └── sample_sensor_data.csv
├── python_streamlit_prototype/
│   ├── app.py
│   ├── requirements.txt
│   ├── scripts/
│   ├── data/
│   └── src/
├── DEPLOYMENT.md
├── UI_CUSTOMIZATION_GUIDE.md
└── README.md
```

## Quick Start

For the Vercel-ready frontend:

```bash
npm install
npm run dev
```

For the optional Python prototype:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r python_streamlit_prototype/requirements.txt
python python_streamlit_prototype/scripts/generate_sample_data.py
cd python_streamlit_prototype
streamlit run app.py
```

The public Vercel deployment uses the React app at the repository root. The Streamlit/Python files are kept in `python_streamlit_prototype` as supporting artifacts.

## Frontend Styling

The main visual styling lives in `src/styles.css`.

For ideas on using UI inspiration sites without rebuilding the app, see `UI_CUSTOMIZATION_GUIDE.md`.

## Public Deployment

This app is now set up for Vercel. Import the GitHub repository into Vercel and use the default Vite settings:

- root directory: leave blank / repository root
- framework preset: `Vite`
- build command: `npm run build`
- output directory: `dist`

See `DEPLOYMENT.md` for the exact steps.

## Dataset

The included dataset is simulated. Each row represents one robot operating interval with sensor values such as motor temperature, vibration, current draw, battery voltage, wheel speed, torque, and hours of use.

The target column, `failure_risk`, is:

- `0`: normal operation
- `1`: elevated failure risk

The simulation intentionally makes failures more likely when the robot shows warning signs such as high temperature, high vibration, high current draw, voltage sag, high torque, or long runtime.

## Why This Matters for Robotics

Robotics teams care about reliability. A drivetrain motor, gearbox, wheel module, or battery system can fail during testing or competition. Predictive maintenance models can help identify risky operating patterns before a robot breaks.

This project is not a production maintenance system, but it demonstrates the core idea: using sensor data to turn raw robot telemetry into an actionable risk prediction.

## Possible Improvements

- Replace the synthetic data with real robot logs
- Add time-series features such as rolling averages
- Compare multiple models
- Add model export with `joblib`
- Add alert thresholds for pit crew diagnostics
- Connect the dashboard to a robot telemetry CSV
