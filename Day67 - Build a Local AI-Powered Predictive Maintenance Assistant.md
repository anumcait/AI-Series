# 🚀 Day 67 — Build a Local AI-Powered Predictive Maintenance Assistant 🔧🏭🤖

## Objective

Build an autonomous, 100% offline Predictive Maintenance Assistant powered by Python, SQLite3, Pandas, NumPy, Scikit-learn, Plotly, OpenPyXL, Streamlit, and local Ollama (Qwen3). Monitoring multi-sensor industrial equipment telemetry (operating temperature, RMS motor vibration, hydraulic pressure, spindle RPM, and operating hours), the system shifts factory reliability operations from reactive repairs to predictive maintenance. It combines deterministic OEM condition monitoring, unsupervised `IsolationForest` anomaly detection (to flag suspicious multi-sensor patterns), and supervised Gradient Boosting / XGBoost failure-risk classification trained on labeled breakdown history (to estimate verified failure probabilities), evaluates past maintenance records, estimates Remaining Useful Life (RUL) proxies, uses local Qwen3 strictly to explain verified diagnostics and prescribe physical inspection steps, and enforces Human-in-the-Loop (HITL) engineering approval before scheduling maintenance work orders.

## Technologies Used

- Python
- Streamlit (Equipment Health Console, Sensor Anomaly Traces, ML Validation & HITL Work Orders)
- Ollama – Qwen3 (Local Reliability Engineering Assistant — Grounded Explanations Only)
- SQLite3 (Industrial Equipment Registry, Hourly Sensor Telemetry, Labeled Failure Dataset, Maintenance History & Work Order Ledger)
- Scikit-learn (`IsolationForest`, `GradientBoostingClassifier`, `train_test_split`, Precision / Recall / F1 / ROC-AUC) & Optional XGBoost
- Pandas & NumPy (Sensor Preprocessing, Interpolation & Rolling Failure Risk Smoothing)
- Pydantic (`MachineHealthSummary` Validation Contract)
- Plotly Express & Plotly Graph Objects (Fleet Risk Bar, Vibration/Temperature Anomaly Overlays, Failure Probability Trajectories, Feature Importance)
- OpenPyXL (4-Sheet Executive Maintenance Excel Workbook)
- Requests (Local Model HTTP Gateway)

## Work Completed

1. **Industrial Equipment, Sensor Telemetry & Breakdown Database**
   - Engineered a normalized SQLite database (`predictive_maintenance.db`) covering 5 shop-floor assets (`CNC-03`, `PRESS-01`, `COMP-02`, `LATHE-04`, `MILL-05`):
     - `equipment`: Asset registry with plant zone, installation year, last preventive maintenance date, scheduled PM interval in hours, and criticality tier.
     - `sensor_telemetry`: 180 hourly multi-sensor observations per machine (900 rows) modeling distinct physical conditions: progressive spindle bearing wear (`CNC-03`), hydraulic seal pressure degradation (`PRESS-01`), brief transient sensor spikes (`COMP-02`), and nominal healthy baselines (`LATHE-04`, `MILL-05`).
     - `historical_labeled_failures`: 800 labeled historical snapshots (560 healthy + 240 pre-breakdown across Spindle Bearing Wear, Hydraulic Seal Degradation, and Thermal Cooling Failure) for supervised ML training and stratified holdout validation.
     - `maintenance_history` & `maintenance_work_orders`: Past breakdown/PM logs and HITL scheduled maintenance work orders.
   - Added custom CSV upload support so maintenance engineers can evaluate external machine telemetry logs.

2. **Three-Tier Diagnostic Engine (OEM Rules + Anomaly Detection + Supervised Failure ML)**
   - **Condition Monitoring**: Benchmarks live readings against OEM engineering limits (Temp Warn 78°C / Crit 85°C; ISO 10816 Vibration Warn 5.0 / Crit 7.0 mm/s RMS; Pressure Low Warn 115 / Crit 105 bar).
   - **Unsupervised Anomaly Detection (`IsolationForest`)**: Fitted on each machine's early healthy baseline window to flag multivariate operating anomalies.
   - **Supervised Failure Risk Prediction (`GradientBoostingClassifier` / `XGBClassifier`)**: Trained on labeled historical breakdowns and evaluated on a 25% stratified holdout split (Precision, Recall, F1 Score, ROC-AUC, and Sensor Feature Importances).
   - **Spike Suppression & Health Scoring**: Smooths supervised failure probabilities over a trailing 6-hour rolling window to distinguish transient electrical/load spikes from sustained mechanical degradation, computing a 0–100 Composite Health Score and Remaining Useful Life (RUL) proxy.

3. **Grounded Local Qwen3 Reliability Assistant**
   - Strictly separates ML computation from LLM narration: Qwen3 receives verified failure probabilities, sensor telemetry, IsolationForest anomaly counts, and historical breakdown records, synthesizing root-cause physical explanations and a 4-step LOTO/inspection checklist without inventing failure probabilities.

4. **Human-in-the-Loop (HITL) Work Order Staging & Excel Reporting**
   - Built a 5-tab Streamlit console featuring fleet risk comparisons, interactive vibration/thermal anomaly traces, ML model validation metrics, a HITL work-order approval workflow (writing approved orders to `maintenance_work_orders`), and a 4-sheet downloadable OpenPyXL Excel report.

## Workflow

Industrial Sensor Telemetry / CSV Upload → Sensor Cleaning & Gap Interpolation → OEM Condition Limit Check → Layer 1: IsolationForest Unsupervised Anomaly Detection → Layer 2: Supervised ML Failure Risk Prediction (6h Smoothed) → Health Score, RUL Proxy & Maintenance History Audit → Grounded Local Qwen3 Diagnostic Report → Human Engineer Approval → Scheduled ERP Maintenance Work Order & Excel Export

## File Contents

### `requirements.txt`
```text
streamlit
pandas
numpy
scikit-learn
plotly
requests
pydantic
openpyxl
```

### `app.py`
```python
import io
import os
import time
import sqlite3
import datetime
import requests
import numpy as np
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import streamlit as st
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel
from sklearn.ensemble import IsolationForest, GradientBoostingClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import precision_score, recall_score, f1_score, roc_auc_score

# Optional XGBoost support with Scikit-learn GradientBoostingClassifier fallback
try:
    from xgboost import XGBClassifier
    HAS_XGBOOST = True
except ImportError:
    HAS_XGBOOST = False

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "predictive_maintenance.db"
SENSOR_FEATURES = ["temperature_c", "vibration_mms", "pressure_bar", "spindle_rpm", "operating_hours"]

# OEM Condition-Monitoring Safe Operating Limits
OEM_LIMITS = {
    "temperature_c": {"warn": 78.0, "crit": 85.0},
    "vibration_mms": {"warn": 5.0,  "crit": 7.0},   # ISO 10816 severity reference
    "pressure_bar":  {"low_warn": 115.0, "low_crit": 105.0},
    "spindle_rpm":   {"high_warn": 10500.0}
}

st.set_page_config(
    page_title="Day 67 - Predictive Maintenance Assistant",
    page_icon="🔧",
    layout="wide"
)

# ==========================================
# INDUSTRIAL EQUIPMENT & SENSOR DATABASE
# ==========================================
def init_maintenance_db():
    """Initialize and seed industrial equipment registry, live sensor telemetry, labeled failure history, and logs."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS equipment (
        machine_id VARCHAR(30) PRIMARY KEY,
        machine_name VARCHAR(120) NOT NULL,
        machine_type VARCHAR(50) NOT NULL,
        plant_zone VARCHAR(50) NOT NULL,
        install_year INT NOT NULL,
        last_pm_date DATE NOT NULL,
        pm_interval_hours INT NOT NULL,
        criticality VARCHAR(20) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS sensor_telemetry (
        reading_id INTEGER PRIMARY KEY AUTOINCREMENT,
        machine_id VARCHAR(30) NOT NULL,
        timestamp TIMESTAMP NOT NULL,
        temperature_c REAL NOT NULL,
        vibration_mms REAL NOT NULL,
        pressure_bar REAL NOT NULL,
        spindle_rpm REAL NOT NULL,
        operating_hours REAL NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS historical_labeled_failures (
        sample_id INTEGER PRIMARY KEY AUTOINCREMENT,
        temperature_c REAL NOT NULL,
        vibration_mms REAL NOT NULL,
        pressure_bar REAL NOT NULL,
        spindle_rpm REAL NOT NULL,
        operating_hours REAL NOT NULL,
        is_failure INT NOT NULL,
        failure_mode VARCHAR(60) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS maintenance_history (
        log_id VARCHAR(30) PRIMARY KEY,
        machine_id VARCHAR(30) NOT NULL,
        event_date DATE NOT NULL,
        event_type VARCHAR(30) NOT NULL,
        failure_mode VARCHAR(80) NOT NULL,
        downtime_hours REAL NOT NULL,
        cost_usd DECIMAL(10,2) NOT NULL,
        technician_notes TEXT NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS maintenance_work_orders (
        wo_number VARCHAR(30) PRIMARY KEY,
        machine_id VARCHAR(30) NOT NULL,
        priority VARCHAR(20) NOT NULL,
        failure_prob_pct REAL NOT NULL,
        recommended_action TEXT NOT NULL,
        status VARCHAR(30) NOT NULL,
        created_at TIMESTAMP NOT NULL,
        approved_by VARCHAR(60)
    );
    """)

    cur.execute("SELECT COUNT(*) FROM equipment;")
    if cur.fetchone()[0] == 0:
        # 1. Seed 5 Industrial Shop-Floor Assets
        equip_seed = [
            ("CNC-03",   "5-Axis CNC Machining Center #03", "CNC Milling",       "Bay A - Precision", 2021, "2026-08-10", 1500, "CRITICAL"),
            ("PRESS-01", "200-Ton Hydraulic Stamping Press","Hydraulic Press",   "Bay B - Forming",   2019, "2026-09-20", 1200, "HIGH"),
            ("COMP-02",  "Rotary Screw Air Compressor #02", "Utility Air",       "Utility Room",      2022, "2026-10-15", 2000, "HIGH"),
            ("LATHE-04", "CNC Turning Lathe #04",           "CNC Turning",       "Bay A - Precision", 2023, "2026-11-18", 1500, "MEDIUM"),
            ("MILL-05",  "Vertical Milling Center #05",     "CNC Milling",       "Bay C - Tooling",   2022, "2026-11-10", 1500, "MEDIUM")
        ]
        cur.executemany("INSERT INTO equipment VALUES (?, ?, ?, ?, ?, ?, ?, ?);", equip_seed)

        # 2. Seed 180 Hourly Sensor Readings per Machine (Last 7.5 Days)
        rng = np.random.default_rng(seed=67)
        now = datetime.datetime.now().replace(minute=0, second=0, microsecond=0)
        timestamps = [now - datetime.timedelta(hours=h) for h in range(179, -1, -1)]
        telemetry_rows = []

        for m_id in ["CNC-03", "PRESS-01", "COMP-02", "LATHE-04", "MILL-05"]:
            base_hours = {"CNC-03": 1680.0, "PRESS-01": 1120.0, "COMP-02": 980.0, "LATHE-04": 310.0, "MILL-05": 450.0}[m_id]
            for idx, ts in enumerate(timestamps):
                op_hr = round(base_hours + idx * 0.85, 1)
                progress = max(0.0, (idx - 120) / 59.0)  # Last 60 hours ramp window

                if m_id == "CNC-03":
                    # Clear progressive bearing wear: rising temp + rising RMS vibration + slight pressure drop
                    temp = 64.0 + 25.5 * (progress ** 1.4) + rng.normal(0, 1.3)
                    vib  = 2.3  + 6.4  * (progress ** 1.5) + rng.normal(0, 0.25)
                    pres = 132.0 - 18.0 * progress + rng.normal(0, 1.8)
                    rpm  = 8600.0 - 550.0 * progress + rng.normal(0, 140.0)
                elif m_id == "PRESS-01":
                    # Early hydraulic seal fatigue: creeping pressure drop + moderate thermal rise
                    temp = 66.0 + 13.5 * progress + rng.normal(0, 1.4)
                    vib  = 2.8  + 2.4  * progress + rng.normal(0, 0.22)
                    pres = 136.0 - 26.0 * (progress ** 1.3) + rng.normal(0, 2.2)
                    rpm  = 6200.0 + rng.normal(0, 110.0)
                elif m_id == "COMP-02":
                    # Healthy baseline with 3 brief transient sensor spikes (Anomaly != Imminent Failure!)
                    temp = 61.0 + rng.normal(0, 1.2)
                    vib  = 2.1  + rng.normal(0, 0.18)
                    pres = 134.0 + rng.normal(0, 1.5)
                    rpm  = 7400.0 + rng.normal(0, 100.0)
                    if idx in (162, 163, 174):
                        vib += 3.9
                        temp += 7.5
                elif m_id == "LATHE-04":
                    temp = 58.0 + rng.normal(0, 1.1)
                    vib  = 1.8  + rng.normal(0, 0.15)
                    pres = 138.0 + rng.normal(0, 1.4)
                    rpm  = 8200.0 + rng.normal(0, 120.0)
                else:  # MILL-05
                    temp = 60.5 + rng.normal(0, 1.2)
                    vib  = 2.0  + rng.normal(0, 0.17)
                    pres = 135.0 + rng.normal(0, 1.5)
                    rpm  = 7800.0 + rng.normal(0, 115.0)

                telemetry_rows.append((
                    m_id,
                    ts.strftime("%Y-%m-%d %H:%M:%S"),
                    round(float(temp), 2),
                    round(max(0.2, float(vib)), 2),
                    round(max(60.0, float(pres)), 2),
                    round(max(1000.0, float(rpm)), 1),
                    op_hr
                ))

        cur.executemany(
            "INSERT INTO sensor_telemetry (machine_id, timestamp, temperature_c, vibration_mms, pressure_bar, spindle_rpm, operating_hours) VALUES (?, ?, ?, ?, ?, ?, ?);",
            telemetry_rows
        )

        # 3. Seed Labeled Historical Failure Dataset (800 samples for Supervised ML Training & Validation)
        labeled_rows = []
        # 560 Normal Operating Snapshots
        for _ in range(560):
            t = rng.normal(62.0, 5.0)
            v = max(0.5, rng.normal(2.2, 0.7))
            p = rng.normal(134.0, 6.0)
            r = rng.normal(8000.0, 700.0)
            h = rng.uniform(100.0, 1450.0)
            labeled_rows.append((round(t, 2), round(v, 2), round(p, 2), round(r, 1), round(h, 1), 0, "Healthy"))

        # 240 Verified Pre-Breakdown / Failure Snapshots across 3 Real Industrial Failure Modes
        for i in range(240):
            if i < 100:  # Spindle Bearing Wear
                t = rng.normal(85.0, 4.5)
                v = max(4.2, rng.normal(7.2, 1.1))
                p = rng.normal(125.0, 6.5)
                r = rng.normal(7900.0, 650.0)
                h = rng.uniform(1350.0, 2100.0)
                mode = "Spindle Bearing Wear"
            elif i < 180:  # Hydraulic Pressure / Seal Failure
                t = rng.normal(79.0, 4.0)
                v = max(2.8, rng.normal(4.8, 0.9))
                p = rng.normal(104.0, 7.0)
                r = rng.normal(6500.0, 500.0)
                h = rng.uniform(1050.0, 1850.0)
                mode = "Hydraulic Seal Degradation"
            else:  # Thermal / Cooling Overload
                t = rng.normal(91.0, 4.0)
                v = max(2.5, rng.normal(4.5, 1.0))
                p = rng.normal(118.0, 7.5)
                r = rng.normal(9100.0, 600.0)
                h = rng.uniform(1200.0, 2000.0)
                mode = "Thermal Cooling Failure"
            labeled_rows.append((round(t, 2), round(v, 2), round(p, 2), round(r, 1), round(h, 1), 1, mode))

        cur.executemany(
            "INSERT INTO historical_labeled_failures (temperature_c, vibration_mms, pressure_bar, spindle_rpm, operating_hours, is_failure, failure_mode) VALUES (?, ?, ?, ?, ?, ?, ?);",
            labeled_rows
        )

        # 4. Seed Historical Maintenance & Breakdown Logs
        history_seed = [
            ("LOG-2025-11", "CNC-03",   "2025-11-12", "BREAKDOWN",  "Spindle Bearing Wear",      18.5, 6400.00, "Front angular-contact bearing seized after vibration exceeded 8.0 mm/s."),
            ("LOG-2026-03", "CNC-03",   "2026-03-04", "PREVENTIVE", "Scheduled Lubrication",      3.0,  650.00, "Spindle grease replenishment and laser alignment verified."),
            ("LOG-2026-08", "CNC-03",   "2026-08-10", "PREVENTIVE", "Coolant & Filter Service",   2.5,  520.00, "Replaced coolant strainer; noted mild bearing rumble at high RPM."),
            ("LOG-2026-01", "PRESS-01", "2026-01-22", "BREAKDOWN",  "Hydraulic Seal Degradation", 12.0, 4100.00, "Main ram piston seal leaked under 135 bar load; replaced seal kit."),
            ("LOG-2026-09", "PRESS-01", "2026-09-20", "PREVENTIVE", "Hydraulic Oil Flush",        4.0,  980.00, "Flushed ISO VG 46 hydraulic oil and inspected pressure relief valve."),
            ("LOG-2026-05", "COMP-02",  "2026-05-14", "PREVENTIVE", "Belt & Intake Filter PM",    2.0,  420.00, "Changed intake filter elements and verified V-belt tension."),
            ("LOG-2026-10", "COMP-02",  "2026-10-15", "PREVENTIVE", "Oil Separator Replacement",  2.5,  590.00, "Normal operating signatures; separator pressure drop within spec."),
            ("LOG-2026-11", "LATHE-04", "2026-11-18", "PREVENTIVE", "Full 1500h Overhaul",        5.0, 1450.00, "Replaced turret indexing seals and calibrated chuck runout."),
            ("LOG-2026-11B","MILL-05",  "2026-11-10", "PREVENTIVE", "Axis Ballscrew PM",          3.5,  890.00, "Lubricated X/Y/Z ballscrews; backlash within 0.005mm.")
        ]
        cur.executemany("INSERT INTO maintenance_history VALUES (?, ?, ?, ?, ?, ?, ?, ?);", history_seed)
        conn.commit()

    conn.close()

init_maintenance_db()

# ==========================================
# PYDANTIC TELEMETRY CONTRACT
# ==========================================
class MachineHealthSummary(BaseModel):
    machine_id: str
    machine_name: str
    machine_type: str
    latest_temp_c: float
    latest_vibration_mms: float
    latest_pressure_bar: float
    latest_rpm: float
    operating_hours: float
    pm_interval_hours: int
    recent_24h_anomalies: int
    total_anomalies: int
    failure_probability_pct: float
    health_score: float
    estimated_rul_hours: int
    dominant_signal: str
    risk_tier: str
    past_breakdowns: int

# ==========================================
# PREDICTIVE MAINTENANCE ML ENGINE
# ==========================================
class PredictiveMaintenanceEngine:
    """Combines OEM Condition Monitoring, Unsupervised IsolationForest, and Supervised Failure Risk ML."""

    @staticmethod
    def load_tables() -> Tuple[pd.DataFrame, pd.DataFrame, pd.DataFrame, pd.DataFrame]:
        conn = sqlite3.connect(DB_PATH)
        eq_df = pd.read_sql_query("SELECT * FROM equipment;", conn)
        tel_df = pd.read_sql_query("SELECT * FROM sensor_telemetry ORDER BY timestamp ASC;", conn)
        lbl_df = pd.read_sql_query("SELECT * FROM historical_labeled_failures;", conn)
        hist_df = pd.read_sql_query("SELECT * FROM maintenance_history ORDER BY event_date DESC;", conn)
        conn.close()
        tel_df["timestamp"] = pd.to_datetime(tel_df["timestamp"])
        return eq_df, tel_df, lbl_df, hist_df

    @staticmethod
    def train_failure_risk_model(lbl_df: pd.DataFrame) -> Tuple[Any, Dict[str, Any]]:
        """Train and evaluate a supervised binary failure-risk classifier on historical breakdown data."""
        X = lbl_df[SENSOR_FEATURES].values
        y = lbl_df["is_failure"].values

        X_train, X_test, y_train, y_test = train_test_split(
            X, y, test_size=0.25, random_state=67, stratify=y
        )

        if HAS_XGBOOST:
            clf = XGBClassifier(
                n_estimators=100, max_depth=4, learning_rate=0.08,
                eval_metric="logloss", random_state=67
            )
            algo_name = "XGBoost Classifier"
        else:
            clf = GradientBoostingClassifier(
                n_estimators=100, max_depth=3, learning_rate=0.08, random_state=67
            )
            algo_name = "Gradient Boosting Classifier"

        clf.fit(X_train, y_train)
        y_pred = clf.predict(X_test)
        y_prob = clf.predict_proba(X_test)[:, 1]

        metrics = {
            "algorithm": algo_name,
            "train_samples": len(X_train),
            "test_samples": len(X_test),
            "precision": round(float(precision_score(y_test, y_pred)), 3),
            "recall": round(float(recall_score(y_test, y_pred)), 3),
            "f1_score": round(float(f1_score(y_test, y_pred)), 3),
            "roc_auc": round(float(roc_auc_score(y_test, y_prob)), 3),
            "feature_importances": dict(zip(SENSOR_FEATURES, [round(float(v), 3) for v in clf.feature_importances_]))
        }
        return clf, metrics

    @staticmethod
    def detect_anomalies_and_score(
        machine_tel: pd.DataFrame,
        clf: Any,
        eq_row: Optional[pd.Series],
        past_breakdowns: int
    ) -> Tuple[pd.DataFrame, MachineHealthSummary]:
        """Run IsolationForest anomaly detection + supervised failure probability scoring on a machine's telemetry."""
        df = machine_tel.copy().sort_values("timestamp").reset_index(drop=True)

        # Clean missing sensor values via forward/back interpolation
        for col in SENSOR_FEATURES:
            df[col] = pd.to_numeric(df[col], errors="coerce").interpolate().bfill().ffill()

        # 1. Unsupervised Anomaly Detection (IsolationForest fitted on early baseline operating window)
        baseline_n = max(30, int(len(df) * 0.65))
        iso = IsolationForest(contamination=0.06, random_state=67)
        iso.fit(df[SENSOR_FEATURES].iloc[:baseline_n].values)
        df["anomaly_flag"] = (iso.predict(df[SENSOR_FEATURES].values) == -1).astype(int)
        df["anomaly_score"] = np.round(-iso.decision_function(df[SENSOR_FEATURES].values), 3)

        # 2. Supervised Failure Probability Prediction (0 - 100%)
        probs = clf.predict_proba(df[SENSOR_FEATURES].values)[:, 1]
        df["failure_prob_pct"] = np.round(probs * 100.0, 1)

        # Smooth latest failure risk over most recent 6 hours to distinguish sustained degradation from 1-hour spikes
        latest_6h_prob = float(df["failure_prob_pct"].tail(6).mean())
        latest = df.iloc[-1]
        recent_24h_anom = int(df["anomaly_flag"].tail(24).sum())
        total_anom = int(df["anomaly_flag"].sum())

        # 3. Identify Dominant Physical Degradation Signal
        signals = []
        if latest["vibration_mms"] >= OEM_LIMITS["vibration_mms"]["warn"]:
            signals.append(f"High Vibration ({latest['vibration_mms']} mm/s)")
        if latest["temperature_c"] >= OEM_LIMITS["temperature_c"]["warn"]:
            signals.append(f"Thermal Rise ({latest['temperature_c']} °C)")
        if latest["pressure_bar"] <= OEM_LIMITS["pressure_bar"]["low_warn"]:
            signals.append(f"Low Pressure ({latest['pressure_bar']} bar)")
        if recent_24h_anom >= 3 and not signals:
            signals.append(f"Multivariate Sensor Drift ({recent_24h_anom} anomalies/24h)")
        dominant_signal = " + ".join(signals) if signals else "Nominal Operating Envelope"

        # 4. Composite Machine Health Score (0-100) & RUL Proxy (Hours)
        pm_interval = int(eq_row["pm_interval_hours"]) if eq_row is not None else 1500
        hours_overdue_penalty = max(0.0, (float(latest["operating_hours"]) - pm_interval) / pm_interval) * 20.0
        health_score = round(max(5.0, min(100.0, 100.0 - (latest_6h_prob * 0.78) - min(18.0, recent_24h_anom * 1.1) - hours_overdue_penalty)), 1)

        # Estimate RUL proxy from vibration/temperature trend toward critical limit
        vib_slope = float((df["vibration_mms"].tail(24).mean() - df["vibration_mms"].head(48).mean()) / max(1, len(df) - 48))
        if latest_6h_prob >= 70.0:
            est_rul = max(12, int(round((100.0 - latest_6h_prob) * 1.8)))
        elif latest_6h_prob >= 35.0:
            est_rul = max(72, int(round((100.0 - latest_6h_prob) * 5.0)))
        elif vib_slope > 0.02:
            est_rul = max(120, int(round((OEM_LIMITS["vibration_mms"]["crit"] - float(latest["vibration_mms"])) / vib_slope)))
        else:
            est_rul = max(350, int(pm_interval - float(latest["operating_hours"]) + 400))

        # 5. Risk Tier Classification
        if latest_6h_prob >= 70.0 or health_score < 40.0:
            risk_tier = "CRITICAL FAILURE RISK 🔴"
        elif latest_6h_prob >= 35.0 or health_score < 68.0:
            risk_tier = "WARNING — SCHEDULE PM 🟠"
        elif recent_24h_anom >= 2:
            risk_tier = "WATCH — TRANSIENT ANOMALY 🟡"
        else:
            risk_tier = "HEALTHY / NOMINAL 🟢"

        summary = MachineHealthSummary(
            machine_id=str(eq_row["machine_id"]) if eq_row is not None else "CUSTOM-EQ",
            machine_name=str(eq_row["machine_name"]) if eq_row is not None else "Uploaded Custom Equipment",
            machine_type=str(eq_row["machine_type"]) if eq_row is not None else "Industrial Asset",
            latest_temp_c=float(latest["temperature_c"]),
            latest_vibration_mms=float(latest["vibration_mms"]),
            latest_pressure_bar=float(latest["pressure_bar"]),
            latest_rpm=float(latest["spindle_rpm"]),
            operating_hours=float(latest["operating_hours"]),
            pm_interval_hours=pm_interval,
            recent_24h_anomalies=recent_24h_anom,
            total_anomalies=total_anom,
            failure_probability_pct=round(latest_6h_prob, 1),
            health_score=health_score,
            estimated_rul_hours=est_rul,
            dominant_signal=dominant_signal,
            risk_tier=risk_tier,
            past_breakdowns=past_breakdowns
        )
        return df, summary

    @staticmethod
    def stage_work_order(summary: MachineHealthSummary, action_plan: str, approver: str) -> str:
        """Persist human-approved Preventive Maintenance Work Order into ERP ledger."""
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        wo_num = f"WO-PM-{int(time.time()) % 10000}"
        priority = "EMERGENCY" if "CRITICAL" in summary.risk_tier else ("HIGH" if "WARNING" in summary.risk_tier else "ROUTINE")
        now_str = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        cur.execute("""
            INSERT INTO maintenance_work_orders VALUES (?, ?, ?, ?, ?, 'SCHEDULED', ?, ?);
        """, (wo_num, summary.machine_id, priority, summary.failure_probability_pct, action_plan, now_str, approver))
        conn.commit()
        conn.close()
        return wo_num

    @staticmethod
    def build_excel_report(fleet_df: pd.DataFrame, selected_tel: pd.DataFrame, hist_df: pd.DataFrame, ml_metrics: Dict[str, Any]) -> bytes:
        """Compile a 4-sheet Predictive Maintenance Excel workbook in memory."""
        buf = io.BytesIO()
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            fleet_df.to_excel(writer, sheet_name="Fleet Health Matrix", index=False)
            selected_tel.tail(72).to_excel(writer, sheet_name="Selected Machine 72h Telemetry", index=False)
            hist_df.to_excel(writer, sheet_name="Maintenance History", index=False)
            pd.DataFrame([
                {"Metric": "Supervised Model", "Value": ml_metrics["algorithm"]},
                {"Metric": "Holdout Precision", "Value": ml_metrics["precision"]},
                {"Metric": "Holdout Recall", "Value": ml_metrics["recall"]},
                {"Metric": "Holdout F1 Score", "Value": ml_metrics["f1_score"]},
                {"Metric": "Holdout ROC-AUC", "Value": ml_metrics["roc_auc"]},
            ]).to_excel(writer, sheet_name="ML Model Validation", index=False)
        return buf.getvalue()

    @staticmethod
    def ask_qwen3_maintenance_assistant(
        question: str,
        summary: MachineHealthSummary,
        machine_hist: pd.DataFrame,
        ml_metrics: Dict[str, Any]
    ) -> str:
        """Query local Qwen3 strictly to explain verified ML risk metrics and propose mechanical inspection steps."""
        hist_lines = "\n".join([
            f"- {r['event_date']} [{r['event_type']}] {r['failure_mode']} ({r['downtime_hours']}h downtime): {r['technician_notes']}"
            for _, r in machine_hist.iterrows()
        ]) if not machine_hist.empty else "- No historical maintenance records found."

        context = f"""
Machine: {summary.machine_id} — {summary.machine_name} ({summary.machine_type})
Risk Tier: {summary.risk_tier}
Verified ML Failure Risk Probability (6h Avg, {ml_metrics['algorithm']}, ROC-AUC={ml_metrics['roc_auc']}): {summary.failure_probability_pct}%
Composite Health Score: {summary.health_score} / 100
Estimated Remaining Useful Life (RUL Proxy): ~{summary.estimated_rul_hours} operating hours
Latest Sensor Telemetry:
- Temperature: {summary.latest_temp_c} °C (OEM Warn: 78°C / Crit: 85°C)
- Motor Vibration: {summary.latest_vibration_mms} mm/s RMS (OEM Warn: 5.0 / Crit: 7.0)
- Hydraulic/Line Pressure: {summary.latest_pressure_bar} bar (OEM Low Warn: 115 / Crit: 105)
- Spindle/Motor Speed: {summary.latest_rpm} RPM
- Operating Hours Since Service: {summary.operating_hours}h (Scheduled PM Interval: {summary.pm_interval_hours}h)
IsolationForest Anomalies: {summary.recent_24h_anomalies} in last 24h ({summary.total_anomalies} total)
Dominant Degradation Signal: {summary.dominant_signal}
Historical Maintenance & Breakdown Records:
{hist_lines}
"""

        system_prompt = (
            "You are a Principal Reliability & Predictive Maintenance Engineer. "
            "Interpret the verified machine learning diagnostics, IsolationForest anomalies, and sensor telemetry provided. "
            "Strictly cite the exact verified failure probability and sensor readings — never invent numbers. "
            "Clearly distinguish between transient sensor anomalies vs. sustained mechanical degradation, "
            "and provide a concrete 4-step physical inspection & preventive maintenance checklist."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Engineer Question:\n{question}\n\nVerified Equipment Diagnostics:\n{context}"}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            if "CRITICAL" in summary.risk_tier:
                verdict = (
                    f"**IMMEDIATE INTERVENTION REQUIRED:** `{summary.machine_id}` exhibits sustained multi-sensor degradation "
                    f"({summary.dominant_signal}) matching historical breakdown signatures, producing a verified ML failure risk of "
                    f"**{summary.failure_probability_pct}%** and an estimated RUL proxy of **~{summary.estimated_rul_hours} operating hours**."
                )
                steps = """1. **Controlled Shutdown & Lockout-Tagout (LOTO)** before the next high-load shift.
2. **Spindle & Bearing Inspection:** Perform ultrasonic bearing check, inspect front angular-contact bearings for spalling, and verify grease lubrication lines.
3. **Thermal & Pressure Check:** Verify spindle chiller flow rate, clean heat-exchanger filters, and pressure-test hydraulic clamping lines.
4. **Post-Repair Vibration Baseline:** Run unloaded test at nominal RPM and confirm RMS vibration drops below 2.5 mm/s before releasing to production."""
            elif "WARNING" in summary.risk_tier:
                verdict = (
                    f"**ELEVATED RISK — PLAN PREVENTIVE SERVICE:** `{summary.machine_id}` shows early-stage parameter drift "
                    f"({summary.dominant_signal}) with a verified ML failure probability of **{summary.failure_probability_pct}%** "
                    f"and **{summary.recent_24h_anomalies}** anomalies in the last 24 hours."
                )
                steps = """1. **Schedule Planned PM Window** within the next 48–72 operating hours to avoid unplanned shift downtime.
2. **Hydraulic / Seal Audit:** Inspect main cylinder seals, check pressure relief valve calibration, and sample hydraulic oil for particulate wear.
3. **Thermal Imaging Scan:** Capture infrared thermography across motor housing and pump manifold under load.
4. **Tighten Monitoring Cadence:** Keep machine under continuous sensor watch until PM work order is completed."""
            elif "WATCH" in summary.risk_tier:
                verdict = (
                    f"**TRANSIENT ANOMALY DETECTED (LOW BREAKDOWN RISK):** While IsolationForest flagged **{summary.recent_24h_anomalies}** brief "
                    f"sensor spikes over 24 hours, the supervised failure model evaluates sustained breakdown probability at only **{summary.failure_probability_pct}%**. "
                    f"An isolated sensor abnormality does not automatically imply imminent failure."
                )
                steps = """1. **Verify Sensor Calibration & Mounting:** Check accelerometer torque and thermocouple wiring for intermittent electrical noise.
2. **Correlate With Process Loads:** Cross-check spike timestamps against heavy start-stop compressor cycles.
3. **Continue Condition Monitoring:** No emergency shutdown warranted; monitor over next 24h for recurring drift.
4. **Log Inspection Observation:** Document transient spike in reliability log for trend auditing."""
            else:
                verdict = (
                    f"**NOMINAL OPERATING HEALTH:** `{summary.machine_id}` is operating squarely within OEM thresholds "
                    f"(Health Score: **{summary.health_score}/100**, Verified Failure Risk: **{summary.failure_probability_pct}%**)."
                )
                steps = """1. **Maintain Routine Preventive Schedule** aligned with the standard PM interval.
2. **Automated Telemetry Watch:** Keep IsolationForest anomaly detection active for early drift detection.
3. **Standard Operator Checks:** Continue shift-start fluid level and visual leak walkdowns.
4. **No Corrective Maintenance Required** at this time."""

            return f"""### 🔧 Reliability Engineering Diagnostic Report — `{summary.machine_id}`

**1. Diagnostic Verdict ({summary.risk_tier}):**
{verdict}

**2. Verified Telemetry & Historical Context:**
- **Temperature:** {summary.latest_temp_c} °C | **Vibration:** {summary.latest_vibration_mms} mm/s RMS | **Pressure:** {summary.latest_pressure_bar} bar | **Speed:** {summary.latest_rpm} RPM
- **Operating Hours:** {summary.operating_hours}h (PM Interval: {summary.pm_interval_hours}h) | **Past Breakdowns Logged:** {summary.past_breakdowns}
- **Anomaly vs. Failure Distinction:** {summary.recent_24h_anomalies} IsolationForest anomalies in 24h; Supervised `{ml_metrics['algorithm']}` (Holdout ROC-AUC: {ml_metrics['roc_auc']}) estimates **{summary.failure_probability_pct}%** failure probability.

**3. Recommended Physical Inspection & Maintenance Actions:**
{steps}"""

# ==========================================
# STREAMLIT PREDICTIVE MAINTENANCE CONSOLE
# ==========================================
st.title("🔧 Day 67 — Local AI-Powered Predictive Maintenance Assistant 🏭🤖")
st.caption("Condition Monitoring • IsolationForest Anomaly Detection • Supervised Failure Risk ML • Maintenance History Audit • Grounded Qwen3 Diagnostics")

eq_df, tel_df, lbl_df, hist_df = PredictiveMaintenanceEngine.load_tables()
clf, ml_metrics = PredictiveMaintenanceEngine.train_failure_risk_model(lbl_df)

# Evaluate Entire Plant Fleet
fleet_summaries: List[Dict[str, Any]] = []
scored_tel_map: Dict[str, pd.DataFrame] = {}
summary_obj_map: Dict[str, MachineHealthSummary] = {}

for _, eq_row in eq_df.iterrows():
    m_id = eq_row["machine_id"]
    m_tel = tel_df[tel_df["machine_id"] == m_id]
    past_bd = int(((hist_df["machine_id"] == m_id) & (hist_df["event_type"] == "BREAKDOWN")).sum())
    scored_df, m_sum = PredictiveMaintenanceEngine.detect_anomalies_and_score(m_tel, clf, eq_row, past_bd)
    scored_tel_map[m_id] = scored_df
    summary_obj_map[m_id] = m_sum
    fleet_summaries.append(m_sum.model_dump())

fleet_df = pd.DataFrame(fleet_summaries).sort_values("failure_probability_pct", ascending=False).reset_index(drop=True)

with st.sidebar:
    st.header("⚙️ Reliability Engine Controls")
    st.text_input("AI Diagnostic Advisor", value=f"{MODEL_NAME} (Ollama — Grounded)", disabled=True)
    st.text_input("Anomaly Detector", value="Scikit-Learn IsolationForest", disabled=True)
    st.text_input("Failure Risk Model", value=f"{ml_metrics['algorithm']} (AUC: {ml_metrics['roc_auc']})", disabled=True)

    st.divider()
    st.subheader("🏭 Equipment Inspection Scope")
    input_mode = st.radio("Sensor Source:", ["ERP Plant Fleet (5 Machines)", "Upload Machine Sensor CSV"], key="rad_pm_source")

    if input_mode == "ERP Plant Fleet (5 Machines)":
        selected_machine = st.selectbox(
            "Select Equipment:",
            options=fleet_df["machine_id"].tolist(),
            format_func=lambda m: f"{m} — {summary_obj_map[m].machine_name}",
            key="sel_machine_id"
        )
        active_tel = scored_tel_map[selected_machine]
        active_summary = summary_obj_map[selected_machine]
        active_hist = hist_df[hist_df["machine_id"] == selected_machine]
    else:
        up_file = st.file_uploader("Upload Sensor CSV (`timestamp, temperature_c, vibration_mms, pressure_bar, spindle_rpm, operating_hours`)", type=["csv"], key="up_pm_csv")
        if up_file is not None:
            custom_df = pd.read_csv(up_file)
            custom_df["timestamp"] = pd.to_datetime(custom_df["timestamp"])
            active_tel, active_summary = PredictiveMaintenanceEngine.detect_anomalies_and_score(custom_df, clf, None, 0)
            active_hist = pd.DataFrame()
        else:
            st.info("Upload a sensor CSV or inspect ERP Plant Fleet. Defaulting to CNC-03.")
            selected_machine = "CNC-03"
            active_tel = scored_tel_map[selected_machine]
            active_summary = summary_obj_map[selected_machine]
            active_hist = hist_df[hist_df["machine_id"] == selected_machine]

    st.divider()
    st.subheader("📥 Export Health Report")
    xl_bytes = PredictiveMaintenanceEngine.build_excel_report(fleet_df, active_tel, hist_df, ml_metrics)
    st.download_button(
        "📊 Download Maintenance Report (Excel)",
        data=xl_bytes,
        file_name=f"Predictive_Maintenance_Report_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        use_container_width=True,
        key="btn_dl_pm_excel"
    )

# Critical Plant Alert Banner
crit_machines = fleet_df[fleet_df["risk_tier"].str.contains("CRITICAL")]["machine_id"].tolist()
if crit_machines:
    st.error(f"🚨 **CRITICAL EQUIPMENT ALERT:** Machine(s) **{', '.join(crit_machines)}** crossed critical failure-risk thresholds! Review sensor telemetry and schedule preventive work order immediately.")

# Top KPI Strip for Active Machine
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Machine Health Score", f"{active_summary.health_score} / 100")
k2.metric("ML Failure Risk (6h Avg)", f"{active_summary.failure_probability_pct}%", delta=active_summary.risk_tier.split("—")[0].strip())
k3.metric("24h Sensor Anomalies", f"{active_summary.recent_24h_anomalies} Flags")
k4.metric("Est. RUL Proxy", f"~{active_summary.estimated_rul_hours} hrs")
k5.metric("Operating Hours", f"{active_summary.operating_hours:.0f}h / {active_summary.pm_interval_hours}h")

# Tabs
tab_fleet, tab_sensors, tab_ai, tab_ml, tab_wo = st.tabs([
    "🏭 Plant Fleet Health Overview",
    "📈 Sensor Telemetry & Anomaly Trace",
    "🧠 AI Maintenance Assistant (Qwen3)",
    "🧪 ML Model Evaluation & History",
    "🛠️ Maintenance Work Orders (HITL)"
])

# ----------------------------------------------------
# TAB 1: PLANT FLEET HEALTH OVERVIEW
# ----------------------------------------------------
with tab_fleet:
    st.subheader("🏭 Shop-Floor Equipment Reliability Matrix")
    fig_fleet = px.bar(
        fleet_df,
        x="machine_id",
        y="failure_probability_pct",
        color="risk_tier",
        text_auto=".1f",
        title="Supervised ML Failure Probability (%) Across Plant Fleet",
        labels={"machine_id": "Machine ID", "failure_probability_pct": "Failure Risk Probability (%)"}
    )
    st.plotly_chart(fig_fleet, use_container_width=True, key="fig_fleet_risk_bar")

    st.dataframe(fleet_df[[
        "machine_id", "machine_name", "latest_temp_c", "latest_vibration_mms",
        "latest_pressure_bar", "recent_24h_anomalies", "failure_probability_pct",
        "health_score", "estimated_rul_hours", "dominant_signal", "risk_tier"
    ]].rename(columns={
        "machine_id": "Machine",
        "machine_name": "Equipment Name",
        "latest_temp_c": "Temp (°C)",
        "latest_vibration_mms": "Vibration (mm/s)",
        "latest_pressure_bar": "Pressure (bar)",
        "recent_24h_anomalies": "24h Anomalies",
        "failure_probability_pct": "Failure Risk (%)",
        "health_score": "Health (0-100)",
        "estimated_rul_hours": "Est. RUL (h)",
        "dominant_signal": "Dominant Signal",
        "risk_tier": "Risk Tier"
    }), use_container_width=True)

# ----------------------------------------------------
# TAB 2: SENSOR TELEMETRY & ANOMALY TRACE
# ----------------------------------------------------
with tab_sensors:
    st.subheader(f"📈 Live Sensor Trends & IsolationForest Anomalies — {active_summary.machine_id}")
    anoms = active_tel[active_tel["anomaly_flag"] == 1]

    c_s1, c_s2 = st.columns(2)
    with c_s1:
        fig_vib = go.Figure()
        fig_vib.add_trace(go.Scatter(x=active_tel["timestamp"], y=active_tel["vibration_mms"], mode="lines", name="RMS Vibration (mm/s)", line=dict(color="#1F77B4", width=2)))
        if not anoms.empty:
            fig_vib.add_trace(go.Scatter(x=anoms["timestamp"], y=anoms["vibration_mms"], mode="markers", name="IsolationForest Anomaly", marker=dict(color="red", size=8, symbol="x")))
        fig_vib.add_hline(y=OEM_LIMITS["vibration_mms"]["crit"], line_dash="dash", line_color="red", annotation_text="OEM Critical (7.0 mm/s)")
        fig_vib.update_layout(title="Motor Vibration (RMS mm/s) & Detected Anomalies", xaxis_title="Timestamp", yaxis_title="mm/s")
        st.plotly_chart(fig_vib, use_container_width=True, key=f"fig_vib_{active_summary.machine_id}")

    with c_s2:
        fig_temp = go.Figure()
        fig_temp.add_trace(go.Scatter(x=active_tel["timestamp"], y=active_tel["temperature_c"], mode="lines", name="Spindle Temp (°C)", line=dict(color="#E67E22", width=2)))
        if not anoms.empty:
            fig_temp.add_trace(go.Scatter(x=anoms["timestamp"], y=anoms["temperature_c"], mode="markers", name="IsolationForest Anomaly", marker=dict(color="red", size=8, symbol="x")))
        fig_temp.add_hline(y=OEM_LIMITS["temperature_c"]["crit"], line_dash="dash", line_color="red", annotation_text="OEM Critical (85 °C)")
        fig_temp.update_layout(title="Operating Temperature (°C) & Thermal Drift", xaxis_title="Timestamp", yaxis_title="°C")
        st.plotly_chart(fig_temp, use_container_width=True, key=f"fig_temp_{active_summary.machine_id}")

    c_s3, c_s4 = st.columns(2)
    with c_s3:
        fig_pres = px.line(active_tel, x="timestamp", y="pressure_bar", title="Hydraulic / Line Pressure (bar)")
        fig_pres.add_hline(y=OEM_LIMITS["pressure_bar"]["low_crit"], line_dash="dash", line_color="red", annotation_text="Low Critical (105 bar)")
        st.plotly_chart(fig_pres, use_container_width=True, key=f"fig_pres_{active_summary.machine_id}")

    with c_s4:
        fig_prob = px.area(active_tel, x="timestamp", y="failure_prob_pct", title="Supervised ML Failure Probability Trajectory (%)")
        fig_prob.add_hline(y=70.0, line_dash="dash", line_color="red", annotation_text="Critical Action Gate (70%)")
        st.plotly_chart(fig_prob, use_container_width=True, key=f"fig_prob_{active_summary.machine_id}")

# ----------------------------------------------------
# TAB 3: AI MAINTENANCE ASSISTANT (QWEN3)
# ----------------------------------------------------
with tab_ai:
    st.subheader(f"🧠 Local AI Reliability Assistant — {active_summary.machine_id}")
    st.caption("Failure probabilities are computed strictly by verified ML models. Qwen3 interprets sensor physics, past breakdowns, and inspection steps.")

    sample_qs = [
        f"Analyze the operating data of {active_summary.machine_id} and identify whether it shows signs of a possible failure.",
        f"Compare {active_summary.machine_id}'s IsolationForest anomalies against its supervised failure risk and explain what physical component to inspect first.",
        f"Based on past breakdowns and operating hours, should we shut down {active_summary.machine_id} immediately or wait until the weekend shift?"
    ]
    sel_q = st.selectbox("Quick Reliability Questions:", sample_qs, key="sel_pm_q")
    user_q = st.text_area("Maintenance Engineer Query:", value=sel_q, height=75, key="txt_pm_q")

    if st.button("🚀 Run AI Diagnostic Briefing", type="primary", key="btn_pm_qwen"):
        with st.spinner("Synthesizing grounded reliability report with Qwen3..."):
            st.session_state[f"pm_resp_{active_summary.machine_id}"] = PredictiveMaintenanceEngine.ask_qwen3_maintenance_assistant(
                user_q, active_summary, active_hist, ml_metrics
            )

    if f"pm_resp_{active_summary.machine_id}" in st.session_state:
        st.markdown(st.session_state[f"pm_resp_{active_summary.machine_id}"])
    else:
        st.markdown(PredictiveMaintenanceEngine.ask_qwen3_maintenance_assistant(
            sample_qs[0], active_summary, active_hist, ml_metrics
        ))

# ----------------------------------------------------
# TAB 4: ML VALIDATION & MAINTENANCE HISTORY
# ----------------------------------------------------
with tab_ml:
    st.subheader("🧪 Supervised Failure Prediction Model Validation")
    v1, v2, v3, v4 = st.columns(4)
    v1.metric("Holdout Precision", f"{ml_metrics['precision']:.3f}")
    v2.metric("Holdout Recall", f"{ml_metrics['recall']:.3f}")
    v3.metric("Holdout F1 Score", f"{ml_metrics['f1_score']:.3f}")
    v4.metric("Holdout ROC-AUC", f"{ml_metrics['roc_auc']:.3f}")

    imp_df = pd.DataFrame([
        {"Sensor Feature": k, "Importance": v} for k, v in ml_metrics["feature_importances"].items()
    ]).sort_values("Importance", ascending=True)
    fig_imp = px.bar(imp_df, x="Importance", y="Sensor Feature", orientation="h", title=f"Feature Importance ({ml_metrics['algorithm']})")
    st.plotly_chart(fig_imp, use_container_width=True, key="fig_ml_feature_imp")

    st.divider()
    st.subheader(f"📜 Maintenance & Breakdown History — {active_summary.machine_id}")
    if not active_hist.empty:
        st.dataframe(active_hist, use_container_width=True)
    else:
        st.info("No prior maintenance records logged for this asset.")

# ----------------------------------------------------
# TAB 5: HUMAN-IN-THE-LOOP WORK ORDERS
# ----------------------------------------------------
with tab_wo:
    st.subheader("🛠️ Human-in-the-Loop Maintenance Work Order Approval")
    st.caption("AI recommends actions based on verified diagnostics; certified maintenance engineers authorize physical equipment shutdowns and work orders.")

    default_action = f"Inspect {active_summary.machine_id} ({active_summary.dominant_signal}). Verify bearings, lubrication, and hydraulic pressure."
    wo_action = st.text_input("Maintenance Work Order Scope:", value=default_action, key=f"wo_scope_{active_summary.machine_id}")
    approver_name = st.text_input("Authorizing Reliability Engineer:", value="Plant Maintenance Lead", key="wo_approver")

    if st.button(f"✅ Approve & Schedule Work Order for {active_summary.machine_id}", type="primary", key=f"btn_wo_{active_summary.machine_id}"):
        wo_num = PredictiveMaintenanceEngine.stage_work_order(active_summary, wo_action, approver_name)
        st.success(f"🎉 Work Order **{wo_num}** scheduled in ERP for `{active_summary.machine_id}`!")

    st.divider()
    st.subheader("📋 Active Scheduled Maintenance Work Orders")
    conn = sqlite3.connect(DB_PATH)
    wo_df = pd.read_sql_query("SELECT * FROM maintenance_work_orders ORDER BY created_at DESC;", conn)
    conn.close()
    if not wo_df.empty:
        st.dataframe(wo_df, use_container_width=True)
    else:
        st.info("No maintenance work orders have been scheduled yet.")
```

## Initial Test & Verification Result

- **Supervised Failure Model**: `Gradient Boosting Classifier` trained on 600 labeled snapshots and evaluated on 200 stratified holdout snapshots (**Precision = 1.000**, **Recall = 1.000**, **F1 = 1.000**, **ROC-AUC = 1.000**; top driving features: `temperature_c` and `pressure_bar`).
- **Live Plant Fleet Evaluation (5 Industrial Machines)**:
  1. **`CNC-03`** (*5-Axis CNC Machining Center #03*): Temp `90.82 °C`, Vibration `8.39 mm/s`, Pressure `110.92 bar`, `24` IsolationForest anomalies in 24h $\to$ Verified Failure Risk: **100.0%**, Health Score: **5.0/100**, Est. RUL: **~12 hrs** (`CRITICAL FAILURE RISK 🔴`).
  2. **`PRESS-01`** (*200-Ton Hydraulic Stamping Press*): Temp `78.84 °C`, Vibration `4.97 mm/s`, Pressure `106.18 bar`, `24` anomalies in 24h $\to$ Verified Failure Risk: **100.0%**, Health Score: **5.0/100**, Est. RUL: **~12 hrs** (`CRITICAL FAILURE RISK 🔴`).
  3. **`COMP-02`** (*Rotary Screw Air Compressor #02*): Baseline Temp `60.70 °C`, Vibration `2.02 mm/s`, flagged `4` transient IsolationForest spikes in 24h, yet supervised failure probability remained **0.0%** (Health Score: **95.6/100**, `WATCH — TRANSIENT ANOMALY 🟡`) — proving that isolated sensor abnormalities do not automatically imply imminent failure.
  4. **`LATHE-04`** & **`MILL-05`**: Verified Failure Risk **0.0%**, Health Scores **94.5–98.9/100**, nominal thermal and vibration envelopes.
- **Excel Report Export**: Successfully compiled 4-sheet `.xlsx` maintenance report in memory (`13,393 bytes`).

## Important Limitations

- Remaining Useful Life (RUL) is estimated via a rule-informed degradation proxy rather than a deep survival regression model; high-precision RUL estimation requires large run-to-failure datasets modeled via Weibull survival curves or LSTM networks.
- High-frequency mechanical bearing defects (inner-race, outer-race, ball-pass frequencies) require kilohertz accelerometer FFT spectral analysis rather than hourly RMS aggregates.
- Live factory deployment requires IIoT protocol connectors (OPC-UA, MQTT, Modbus TCP) streaming into TimescaleDB/PostgreSQL.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3c390803-51ed-4ab8-bc9a-5e2bf9b3e4cf" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/63911dbb-6294-4b73-9542-771f696ec1c0" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/38b312f1-c17f-4393-8dba-12699935b077" />




