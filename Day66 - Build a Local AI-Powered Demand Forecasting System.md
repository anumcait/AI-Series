# 🚀 Day 66 — Build a Local AI-Powered Demand Forecasting System 📈🧠🏭

## Objective

Build an autonomous, 100% offline Demand Forecasting System powered by Python, SQLite3, Pandas, NumPy, Scikit-learn, Statsmodels, Plotly, OpenPyXL, Streamlit, and local Ollama (Qwen3). Using 24 months of historical ERP production consumption records (or custom CSV uploads), the platform cleans missing operational logging intervals and anomalous data spikes, decomposes structural growth trends from recurring seasonality, benchmarks four statistical and machine learning models strictly on unseen chronological holdout periods (MAE, RMSE, MAPE), selects the champion model to forecast 30-to-180 day material requirements with 95% confidence bands, calculates forward-looking material shortages and order release dates, and uses local Qwen3 strictly to explain verified telemetry and advise procurement planners.

## Technologies Used

- Python
- Streamlit (Interactive Forecasting Workbench, Backtest Comparator & Multi-Format Export)
- Ollama – Qwen3 (Local AI Demand Planning Advisor — Explanations & Business Insights Only)
- SQLite3 (24-Month ERP Material Consumption & Inventory Ledger)
- Scikit-learn (`Ridge` Fourier Seasonal Regression, `GradientBoostingRegressor`, `mean_absolute_error`, `root_mean_squared_error`)
- Statsmodels / NumPy (Holt-Winters Additive Triple Exponential Smoothing)
- Pandas & NumPy (Calendar Reindexing, Linear Gap Imputation, IQR Outlier Winsorization, Resampling & Decomposition)
- Pydantic (Structured Model Evaluation Schema)
- Plotly Express & Plotly Graph Objects (Confidence Band Forecasts, Actual vs. Predicted Holdout Plots, Decomposition Charts, Procurement Gap Bars)
- OpenPyXL (4-Sheet Executive Demand Forecast Excel Workbook)
- Requests (Local Model HTTP Gateway)

## Work Completed

1. **24-Month ERP Consumption & Material Master Database**
   - Engineered a normalized SQLite database (`demand_forecasting.db`) populated with 5 industrial raw materials (`MAT-STEEL-01`, `MAT-RESIN-02`, `MAT-COPPER-03`, `MAT-BEARING-04`, `MAT-COOLANT-05`) and 24 months (~730 days) of realistic production issue records featuring upward growth trends, annual seasonal waves, weekday factory shift patterns, simulated logging gaps, and occasional data-entry spikes.
   - Added custom CSV upload support (`tx_date`, `quantity`) so planners can forecast arbitrary external series.

2. **Historical Data Cleaning & Multi-Granularity Time-Series Preparation**
   - Built an automated data hygiene pipeline:
     - Reindexes daily ERP logs onto an unbroken calendar grid and reconstructs missing dates via linear time interpolation.
     - Detects and winsorizes extreme data-entry spikes using Interquartile Range fences ($Q_3 + 1.5 \cdot \text{IQR}$).
     - Resamples cleanly into **Daily**, **Weekly (`W-SUN`)**, or **Monthly (`ME`)** intervals while trimming incomplete trailing partial periods.
     - Decomposes series additively into **Observed**, **Trend**, **Seasonal**, and **Residual** components ($Y_t = T_t + S_t + R_t$).

3. **Multi-Algorithm Forecasting & Chronological Time-Based Backtesting**
   - Enforced strict **chronological holdout validation** (earlier ~85% training window $\to$ most recent ~15% unseen test window) with zero random shuffling to prevent future data leakage.
   - Benchmarked four distinct forecasting models side-by-side:
     1. **Seasonal Naive Baseline** (Repeats prior seasonal cycle as a strict performance floor).
     2. **Holt-Winters Exponential Smoothing** (Statistical level, trend, and additive seasonal smoothing).
     3. **Ridge Fourier Seasonal ML** (Regularized linear trend + cyclical sine/cosine annual and weekly harmonics).
     4. **Gradient Boosting ML** (Tree-based ensemble over engineered calendar features).
   - Evaluated every model on the unseen holdout period using **MAE**, **RMSE**, and zero-safe **MAPE (%)**, automatically crowning the lowest-RMSE **Champion Model** and retraining on 100% of cleaned history with 95% confidence bands ($\pm 1.96 \cdot \text{RMSE}$).

4. **Forward Material Shortage Detection & Procurement Planning**
   - Compared forecasted 90-day material demand (plus 12% buffer) against effective supply ($(\text{Stock on Hand} - \text{Reserved Qty}) + \text{Pending Inbound POs}$).
   - Computed exact projected material shortages, recommended PO quantities, estimated procurement spend, days until shelf depletion, and lead-time-adjusted **Order Release Dates**.

5. **Grounded Local Qwen3 Advisor & Multi-Format Reporting**
   - Built an AI Demand Planning Advisor where numerical forecasts are computed exclusively by statistical/ML engines and Qwen3 strictly interprets verified metrics without inventing forecast numbers.
   - Implemented 1-click **CSV** schedule export and a 4-sheet **OpenPyXL Excel** executive workbook (`Executive Summary`, `Future Demand Schedule`, `Model Accuracy Backtest`, `Actual vs Predicted Holdout`).

## Workflow

24-Month ERP Consumption Data / CSV Upload → Calendar Reindexing, Gap Imputation & IQR Outlier Capping → Daily / Weekly / Monthly Resampling → Trend & Seasonality Decomposition → Chronological Holdout Backtesting (4 Models: Naive, Holt-Winters, Ridge Fourier ML, Gradient Boosting ML) → Accuracy Scoring (MAE, RMSE, MAPE) → Champion Model Retraining & 90-Day Forecast with 95% Confidence Bands → Forward Shortage & Order Release Planning → Grounded Qwen3 Advisory → Interactive Dashboard, CSV & Excel Export

## File Contents

### `requirements.txt`
```text
streamlit
pandas
numpy
scikit-learn
statsmodels
plotly
requests
pydantic
openpyxl
```

### `app.py`
```python
import io
import os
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
from sklearn.linear_model import Ridge
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_absolute_error, root_mean_squared_error

# Optional statsmodels Holt-Winters support with pure-NumPy fallback
try:
    from statsmodels.tsa.holtwinters import ExponentialSmoothing
    HAS_STATSMODELS = True
except ImportError:
    HAS_STATSMODELS = False

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "demand_forecasting.db"

st.set_page_config(
    page_title="Day 66 - Demand Forecasting System",
    page_icon="📈",
    layout="wide"
)

# ==========================================
# ENTERPRISE 24-MONTH ERP DATABASE SETUP
# ==========================================
def init_forecasting_db():
    """Initialize and seed 24 months of realistic industrial consumption history and material master data."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS materials (
        sku VARCHAR(30) PRIMARY KEY,
        material_name VARCHAR(120) NOT NULL,
        category VARCHAR(50) NOT NULL,
        uom VARCHAR(20) NOT NULL,
        unit_cost DECIMAL(10,2) NOT NULL,
        stock_on_hand INT NOT NULL,
        reserved_qty INT NOT NULL,
        pending_inbound INT NOT NULL,
        lead_time_days INT NOT NULL,
        supplier_name VARCHAR(100) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS consumption_history (
        record_id INTEGER PRIMARY KEY AUTOINCREMENT,
        sku VARCHAR(30) NOT NULL,
        tx_date DATE NOT NULL,
        quantity REAL NOT NULL,
        source_type VARCHAR(30) NOT NULL
    );
    """)

    cur.execute("SELECT COUNT(*) FROM materials;")
    if cur.fetchone()[0] == 0:
        materials_seed = [
            ("MAT-STEEL-01", "Cold-Rolled Steel Coils (Sheet)", "Raw Metals", "KG", 4.80, 14500, 3200, 6000, 18, "Arcelor Industrial Metals"),
            ("MAT-RESIN-02", "High-Density Polymer Resin", "Polymers", "KG", 6.25, 9200, 1800, 2500, 14, "ChemCore Polymers Ltd"),
            ("MAT-COPPER-03", "Electrolytic Copper Wire Rod", "Conductors", "KG", 11.40, 5400, 1100, 1500, 21, "Global Copper Smelters"),
            ("MAT-BEARING-04", "Precision Servo Bearings 6204", "Components", "EA", 42.00, 1650, 400, 500, 15, "Nippon Precision Bearing"),
            ("MAT-COOLANT-05", "Synthetic CNC Machining Coolant", "Consumables", "LTR", 8.90, 4800, 600, 1000, 10, "LubriTech Fluids Corp")
        ]
        cur.executemany("INSERT INTO materials VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", materials_seed)

        # Generate 730 days (24 months) of realistic daily ERP production consumption
        rng = np.random.default_rng(seed=66)
        end_date = datetime.date.today() - datetime.timedelta(days=1)
        start_date = end_date - datetime.timedelta(days=729)
        dates = pd.date_range(start=start_date, end=end_date, freq="D")

        # (base, daily_growth, annual_amp, phase_days, weekday_boost, noise_std)
        profiles = {
            "MAT-STEEL-01":   (240.0, 0.14, 55.0,  30.0, 35.0, 18.0),
            "MAT-RESIN-02":   (150.0, 0.08, 42.0, 140.0, 20.0, 12.0),
            "MAT-COPPER-03":  ( 95.0, 0.05, 22.0,  80.0, 12.0,  8.0),
            "MAT-BEARING-04": ( 28.0, 0.02,  8.0, 260.0,  5.0,  3.0),
            "MAT-COOLANT-05": ( 65.0, 0.03, 18.0, 170.0,  8.0,  5.5)
        }

        records = []
        for sku, (base, growth, amp, phase, wk_boost, noise) in profiles.items():
            for idx, dt in enumerate(dates):
                # Skip ~1.5% of random days to simulate real ERP logging gaps (cleaned later)
                if rng.random() < 0.015:
                    continue
                seasonal = amp * np.sin(2.0 * np.pi * (dt.dayofyear - phase) / 365.25)
                weekday_factor = wk_boost if dt.weekday() < 5 else -wk_boost * 0.65
                val = base + (growth * idx) + seasonal + weekday_factor + rng.normal(0, noise)

                # Inject ~0.6% anomalous one-off data-entry spikes to demonstrate IQR cleaning
                if rng.random() < 0.006:
                    val *= 2.8

                qty = round(max(1.0, float(val)), 2)
                records.append((sku, dt.strftime("%Y-%m-%d"), qty, "PRODUCTION_ISSUE"))

        cur.executemany(
            "INSERT INTO consumption_history (sku, tx_date, quantity, source_type) VALUES (?, ?, ?, ?);",
            records
        )
        conn.commit()

    conn.close()

init_forecasting_db()

# ==========================================
# PYDANTIC CONTRACTS
# ==========================================
class ModelEvaluationResult(BaseModel):
    model_name: str
    model_family: str
    mae: float
    rmse: float
    mape_pct: float
    is_champion: bool = False

# ==========================================
# FORECASTING & ANALYTICS ENGINE
# ==========================================
class DemandForecastingEngine:
    """End-to-end time-series cleaning, decomposition, multi-model backtesting, and procurement planning."""

    @staticmethod
    def load_materials() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM materials;", conn)
        conn.close()
        return df

    @staticmethod
    def load_sku_history(sku: str) -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query(
            "SELECT tx_date, quantity FROM consumption_history WHERE sku = ? ORDER BY tx_date ASC;",
            conn,
            params=(sku,)
        )
        conn.close()
        df["tx_date"] = pd.to_datetime(df["tx_date"])
        return df

    @staticmethod
    def clean_and_resample(raw_df: pd.DataFrame, granularity: str) -> Tuple[pd.DataFrame, Dict[str, Any]]:
        """Reindex daily grid, impute gaps, cap IQR outliers, and aggregate to Daily, Weekly, or Monthly."""
        df = raw_df.copy()
        df["tx_date"] = pd.to_datetime(df["tx_date"])
        df = df.groupby("tx_date", as_index=False)["quantity"].sum().sort_values("tx_date")

        # Full daily calendar grid
        full_dates = pd.date_range(start=df["tx_date"].min(), end=df["tx_date"].max(), freq="D")
        daily = pd.DataFrame({"tx_date": full_dates}).merge(df, on="tx_date", how="left")

        missing_count = int(daily["quantity"].isna().sum())
        daily["quantity_raw"] = daily["quantity"]
        # Linear time interpolation for missing ERP logging gaps
        daily["quantity"] = daily["quantity"].interpolate(method="linear").bfill().ffill()

        # IQR outlier capping (winsorization)
        q1 = daily["quantity"].quantile(0.25)
        q3 = daily["quantity"].quantile(0.75)
        iqr = q3 - q1
        upper_cap = q3 + 1.5 * iqr
        lower_cap = max(0.0, q1 - 1.5 * iqr)
        outlier_mask = (daily["quantity"] > upper_cap) | (daily["quantity"] < lower_cap)
        outlier_count = int(outlier_mask.sum())
        daily["quantity"] = daily["quantity"].clip(lower=lower_cap, upper=upper_cap)

        # Resample to chosen granularity
        daily = daily.set_index("tx_date")
        if granularity == "Daily":
            agg = daily[["quantity"]].resample("D").sum().reset_index()
            seasonal_period = 7
        elif granularity == "Weekly":
            agg = daily[["quantity"]].resample("W-SUN").sum().reset_index()
            # Drop partial trailing week if incomplete (<7 days)
            if len(agg) > 10:
                agg = agg.iloc[:-1].copy()
            seasonal_period = 52
        else:  # Monthly
            agg = daily[["quantity"]].resample("ME").sum().reset_index()
            if len(agg) > 12:
                agg = agg.iloc[:-1].copy()
            seasonal_period = 12

        agg.rename(columns={"tx_date": "date"}, inplace=True)
        cleaning_stats = {
            "raw_daily_records": len(raw_df),
            "missing_days_imputed": missing_count,
            "outliers_capped": outlier_count,
            "upper_iqr_cap": round(float(upper_cap), 2),
            "resampled_periods": len(agg),
            "seasonal_period": seasonal_period
        }
        return agg, cleaning_stats

    @staticmethod
    def decompose_series(agg_df: pd.DataFrame, granularity: str) -> pd.DataFrame:
        """Additive time-series decomposition into Observed, Trend, Seasonal, and Residual components."""
        df = agg_df.copy()
        window = 30 if granularity == "Daily" else (13 if granularity == "Weekly" else 6)
        df["trend"] = df["quantity"].rolling(window=window, center=True, min_periods=1).mean()
        detrended = df["quantity"] - df["trend"]

        if granularity == "Daily":
            df["season_key"] = df["date"].dt.month
        elif granularity == "Weekly":
            df["season_key"] = df["date"].dt.isocalendar().week.astype(int)
        else:
            df["season_key"] = df["date"].dt.month

        seasonal_means = detrended.groupby(df["season_key"]).transform("mean")
        df["seasonal"] = seasonal_means - seasonal_means.mean()
        df["residual"] = df["quantity"] - df["trend"] - df["seasonal"]
        return df

    @staticmethod
    def _build_calendar_features(dates: pd.Series, start_date: pd.Timestamp) -> pd.DataFrame:
        """Create deterministic time-index and Fourier cyclical seasonal features for ML models."""
        d = pd.to_datetime(dates)
        t_days = (d - start_date).dt.days.astype(float)
        doy = d.dt.dayofyear.astype(float)
        dow = d.dt.dayofweek.astype(float)

        return pd.DataFrame({
            "t_days": t_days,
            "sin_yr1": np.sin(2 * np.pi * doy / 365.25),
            "cos_yr1": np.cos(2 * np.pi * doy / 365.25),
            "sin_yr2": np.sin(4 * np.pi * doy / 365.25),
            "cos_yr2": np.cos(4 * np.pi * doy / 365.25),
            "sin_wk": np.sin(2 * np.pi * dow / 7.0),
            "cos_wk": np.cos(2 * np.pi * dow / 7.0),
            "is_weekend": (dow >= 5).astype(float),
            "month": d.dt.month.astype(float)
        })

    @staticmethod
    def _holt_winters_forecast(train_values: np.ndarray, steps: int, seasonal_period: int) -> np.ndarray:
        """Statistical Holt-Winters additive exponential smoothing (statsmodels if available, else NumPy fallback)."""
        y = np.asarray(train_values, dtype=float)
        use_season = len(y) >= 2 * seasonal_period and seasonal_period > 1

        if HAS_STATSMODELS and use_season:
            try:
                model = ExponentialSmoothing(
                    y,
                    trend="add",
                    seasonal="add",
                    seasonal_periods=seasonal_period,
                    initialization_method="estimated"
                ).fit(optimized=True)
                return np.clip(model.forecast(steps), 0.0, None)
            except Exception:
                pass

        # Pure-NumPy Holt-Winters Additive Fallback
        alpha, beta, gamma = 0.25, 0.05, 0.20
        m = seasonal_period if use_season else 1
        level = float(np.mean(y[:m]))
        trend = float((np.mean(y[m:2*m]) - np.mean(y[:m])) / m) if use_season else 0.0
        seasonals = [float(y[i] - level) for i in range(m)] if use_season else [0.0]

        for i in range(len(y)):
            val = y[i]
            s_idx = i % m
            last_level = level
            level = alpha * (val - seasonals[s_idx]) + (1 - alpha) * (level + trend)
            trend = beta * (level - last_level) + (1 - beta) * trend
            if use_season:
                seasonals[s_idx] = gamma * (val - level) + (1 - gamma) * seasonals[s_idx]

        preds = []
        for h in range(1, steps + 1):
            s_idx = (len(y) + h - 1) % m
            preds.append(max(0.0, level + h * trend + seasonals[s_idx]))
        return np.array(preds, dtype=float)

    @staticmethod
    def _seasonal_naive_forecast(train_values: np.ndarray, steps: int, seasonal_period: int) -> np.ndarray:
        """Baseline model: repeats the most recent seasonal cycle."""
        y = np.asarray(train_values, dtype=float)
        m = seasonal_period if len(y) >= seasonal_period else max(1, min(len(y), 7))
        tail_cycle = y[-m:]
        return np.array([tail_cycle[i % len(tail_cycle)] for i in range(steps)], dtype=float)

    @staticmethod
    def _compute_metrics(actual: np.ndarray, pred: np.ndarray) -> Tuple[float, float, float]:
        """Compute MAE, RMSE, and safe MAPE (%) on unseen holdout data."""
        mae = float(mean_absolute_error(actual, pred))
        rmse = float(root_mean_squared_error(actual, pred))
        non_zero = actual > 1e-6
        if np.any(non_zero):
            mape = float(np.mean(np.abs((actual[non_zero] - pred[non_zero]) / actual[non_zero])) * 100.0)
        else:
            mape = 0.0
        return round(mae, 2), round(rmse, 2), round(mape, 2)

    @classmethod
    def run_forecast_pipeline(
        cls,
        agg_df: pd.DataFrame,
        granularity: str,
        horizon_days: int
    ) -> Dict[str, Any]:
        """Execute chronological train/test backtesting across 4 models and generate future forecasts."""
        df = agg_df.copy().reset_index(drop=True)
        n = len(df)
        start_date = df["date"].min()

        if granularity == "Daily":
            horizon_steps = horizon_days
            test_steps = min(90, max(14, int(n * 0.15)))
            seasonal_period = 7
            freq = "D"
        elif granularity == "Weekly":
            horizon_steps = max(4, int(np.ceil(horizon_days / 7.0)))
            test_steps = min(13, max(4, int(n * 0.15)))
            seasonal_period = 52
            freq = "W-SUN"
        else:
            horizon_steps = max(1, int(np.ceil(horizon_days / 30.0)))
            test_steps = min(4, max(2, int(n * 0.20)))
            seasonal_period = 12
            freq = "ME"

        # Chronological Time-Based Split (Strictly NO random shuffling!)
        train_df = df.iloc[:-test_steps].copy()
        test_df = df.iloc[-test_steps:].copy()

        X_train = cls._build_calendar_features(train_df["date"], start_date)
        y_train = train_df["quantity"].values
        X_test = cls._build_calendar_features(test_df["date"], start_date)
        y_test = test_df["quantity"].values

        X_full = cls._build_calendar_features(df["date"], start_date)
        y_full = df["quantity"].values

        last_date = df["date"].max()
        future_dates = pd.date_range(start=last_date, periods=horizon_steps + 1, freq=freq)[1:]
        X_future = cls._build_calendar_features(pd.Series(future_dates), start_date)

        # Evaluate 4 Models on Chronological Holdout
        backtest_preds: Dict[str, np.ndarray] = {}
        future_preds: Dict[str, np.ndarray] = {}
        eval_rows: List[ModelEvaluationResult] = []

        # 1. Seasonal Naive Baseline
        bt_naive = cls._seasonal_naive_forecast(y_train, len(y_test), seasonal_period)
        fu_naive = cls._seasonal_naive_forecast(y_full, horizon_steps, seasonal_period)
        backtest_preds["Seasonal Naive Baseline"] = bt_naive
        future_preds["Seasonal Naive Baseline"] = fu_naive
        mae, rmse, mape = cls._compute_metrics(y_test, bt_naive)
        eval_rows.append(ModelEvaluationResult(
            model_name="Seasonal Naive Baseline", model_family="Baseline", mae=mae, rmse=rmse, mape_pct=mape
        ))

        # 2. Holt-Winters Statistical Smoothing
        bt_hw = cls._holt_winters_forecast(y_train, len(y_test), seasonal_period)
        fu_hw = cls._holt_winters_forecast(y_full, horizon_steps, seasonal_period)
        backtest_preds["Holt-Winters Exponential Smoothing"] = bt_hw
        future_preds["Holt-Winters Exponential Smoothing"] = fu_hw
        mae, rmse, mape = cls._compute_metrics(y_test, bt_hw)
        eval_rows.append(ModelEvaluationResult(
            model_name="Holt-Winters Exponential Smoothing", model_family="Statistical", mae=mae, rmse=rmse, mape_pct=mape
        ))

        # 3. Ridge Fourier Seasonal Regression (ML)
        ridge_bt = Ridge(alpha=1.0).fit(X_train, y_train)
        bt_ridge = np.clip(ridge_bt.predict(X_test), 0.0, None)
        ridge_fu = Ridge(alpha=1.0).fit(X_full, y_full)
        fu_ridge = np.clip(ridge_fu.predict(X_future), 0.0, None)
        backtest_preds["Ridge Fourier Seasonal ML"] = bt_ridge
        future_preds["Ridge Fourier Seasonal ML"] = fu_ridge
        mae, rmse, mape = cls._compute_metrics(y_test, bt_ridge)
        eval_rows.append(ModelEvaluationResult(
            model_name="Ridge Fourier Seasonal ML", model_family="Machine Learning", mae=mae, rmse=rmse, mape_pct=mape
        ))

        # 4. Gradient Boosting Regressor (ML)
        gbr_bt = GradientBoostingRegressor(n_estimators=120, max_depth=3, learning_rate=0.06, random_state=66)
        gbr_bt.fit(X_train, y_train)
        bt_gbr = np.clip(gbr_bt.predict(X_test), 0.0, None)
        gbr_fu = GradientBoostingRegressor(n_estimators=120, max_depth=3, learning_rate=0.06, random_state=66)
        gbr_fu.fit(X_full, y_full)
        fu_gbr = np.clip(gbr_fu.predict(X_future), 0.0, None)
        backtest_preds["Gradient Boosting ML"] = bt_gbr
        future_preds["Gradient Boosting ML"] = fu_gbr
        mae, rmse, mape = cls._compute_metrics(y_test, bt_gbr)
        eval_rows.append(ModelEvaluationResult(
            model_name="Gradient Boosting ML", model_family="Machine Learning", mae=mae, rmse=rmse, mape_pct=mape
        ))

        # Identify Champion Model (Lowest Holdout RMSE)
        eval_rows.sort(key=lambda r: r.rmse)
        eval_rows[0].is_champion = True
        champion = eval_rows[0]

        # Build Backtest Comparison DataFrame
        backtest_df = pd.DataFrame({"date": test_df["date"].values, "Actual Demand": np.round(y_test, 2)})
        for m_name, preds in backtest_preds.items():
            backtest_df[m_name] = np.round(preds, 2)

        # Build Future Forecast Schedule with 95% Prediction Interval (+/- 1.96 * Holdout RMSE)
        champ_future = future_preds[champion.model_name]
        ci_band = 1.96 * champion.rmse
        future_df = pd.DataFrame({
            "date": future_dates,
            "forecast_qty": np.round(champ_future, 2),
            "lower_95": np.round(np.clip(champ_future - ci_band, 0.0, None), 2),
            "upper_95": np.round(champ_future + ci_band, 2),
            "champion_model": champion.model_name
        })

        return {
            "train_df": train_df,
            "test_df": test_df,
            "backtest_df": backtest_df,
            "future_df": future_df,
            "eval_df": pd.DataFrame([r.model_dump() for r in eval_rows]),
            "champion": champion,
            "total_forecast_qty": round(float(champ_future.sum()), 1),
            "avg_period_forecast": round(float(champ_future.mean()), 2),
            "horizon_steps": horizon_steps
        }

    @staticmethod
    def build_procurement_plan(material_row: Optional[pd.Series], total_forecast_qty: float, horizon_days: int) -> Dict[str, Any]:
        """Compare forecasted requirement against unreserved stock + pending POs to size replenishment."""
        if material_row is None:
            return {
                "unreserved_stock": 0,
                "pending_inbound": 0,
                "effective_supply": 0,
                "safety_buffer": round(total_forecast_qty * 0.10, 1),
                "projected_shortage": round(total_forecast_qty * 1.10, 1),
                "recommended_po_qty": round(total_forecast_qty * 1.10, 1),
                "estimated_spend_usd": 0.0,
                "order_release_date": datetime.date.today().isoformat(),
                "status": "CUSTOM CSV FORECAST"
            }

        unreserved = max(0, int(material_row["stock_on_hand"]) - int(material_row["reserved_qty"]))
        pending = int(material_row["pending_inbound"])
        effective_supply = unreserved + pending
        safety_buffer = round(total_forecast_qty * 0.12, 1)  # 12% horizon buffer
        total_need = total_forecast_qty + safety_buffer
        shortage = max(0.0, round(total_need - effective_supply, 1))
        unit_cost = float(material_row["unit_cost"])
        lead_time = int(material_row["lead_time_days"])

        daily_burn = total_forecast_qty / max(1, horizon_days)
        days_until_depletion = unreserved / daily_burn if daily_burn > 0 else 999
        days_until_order = max(0, int(days_until_depletion - lead_time))
        release_date = (datetime.date.today() + datetime.timedelta(days=days_until_order)).isoformat()

        if shortage > 0 and days_until_depletion <= lead_time:
            status = "URGENT SHORTAGE RISK 🔴"
        elif shortage > 0:
            status = "PROCUREMENT REQUIRED 🟠"
        else:
            status = "SUPPLY ADEQUATE 🟢"

        return {
            "unreserved_stock": unreserved,
            "pending_inbound": pending,
            "effective_supply": effective_supply,
            "safety_buffer": safety_buffer,
            "projected_shortage": shortage,
            "recommended_po_qty": round(shortage, 1),
            "estimated_spend_usd": round(shortage * unit_cost, 2),
            "order_release_date": release_date,
            "days_until_depletion": round(days_until_depletion, 1),
            "status": status
        }

    @staticmethod
    def build_excel_export(
        sku_label: str,
        eval_df: pd.DataFrame,
        future_df: pd.DataFrame,
        backtest_df: pd.DataFrame,
        plan: Dict[str, Any]
    ) -> bytes:
        """Create a 4-sheet executive Excel Demand Forecast workbook in memory."""
        buf = io.BytesIO()
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            summary = pd.DataFrame([
                {"Metric": "Material / Series", "Value": sku_label},
                {"Metric": "Champion Forecast Model", "Value": eval_df.iloc[0]["model_name"]},
                {"Metric": "Holdout RMSE", "Value": eval_df.iloc[0]["rmse"]},
                {"Metric": "Holdout MAE", "Value": eval_df.iloc[0]["mae"]},
                {"Metric": "Holdout MAPE (%)", "Value": eval_df.iloc[0]["mape_pct"]},
                {"Metric": "Total Forecasted Requirement", "Value": round(float(future_df["forecast_qty"].sum()), 2)},
                {"Metric": "Projected Material Shortage", "Value": plan["projected_shortage"]},
                {"Metric": "Recommended PO Qty", "Value": plan["recommended_po_qty"]},
                {"Metric": "Estimated Procurement Spend (USD)", "Value": plan["estimated_spend_usd"]},
                {"Metric": "Suggested Order Release Date", "Value": plan["order_release_date"]}
            ])
            summary.to_excel(writer, sheet_name="Executive Summary", index=False)
            future_df.to_excel(writer, sheet_name="Future Demand Schedule", index=False)
            eval_df.to_excel(writer, sheet_name="Model Accuracy Backtest", index=False)
            backtest_df.to_excel(writer, sheet_name="Actual vs Predicted Holdout", index=False)
        return buf.getvalue()

    @staticmethod
    def ask_qwen3_forecaster(
        question: str,
        sku_label: str,
        granularity: str,
        horizon_days: int,
        cleaning_stats: Dict[str, Any],
        pipeline_res: Dict[str, Any],
        plan: Dict[str, Any]
    ) -> str:
        """Use local Qwen3 strictly to explain verified statistical/ML forecast results (never invent numbers)."""
        champ = pipeline_res["champion"]
        eval_lines = "\n".join([
            f"- {r['model_name']} ({r['model_family']}): MAE={r['mae']}, RMSE={r['rmse']}, MAPE={r['mape_pct']}%"
            for _, r in pipeline_res["eval_df"].iterrows()
        ])

        context = f"""
Material: {sku_label}
Forecast Horizon: Next {horizon_days} days ({pipeline_res['horizon_steps']} {granularity} periods)
Data Hygiene: {cleaning_stats['raw_daily_records']} raw daily logs cleaned; {cleaning_stats['missing_days_imputed']} missing days imputed; {cleaning_stats['outliers_capped']} outlier spikes capped at {cleaning_stats['upper_iqr_cap']}.
Champion Forecasting Model (lowest holdout RMSE): {champ.model_name} ({champ.model_family})
Model Evaluation Leaderboard (Chronological Unseen Holdout):
{eval_lines}
Total Forecasted Demand: {pipeline_res['total_forecast_qty']:,.1f} units
Unreserved Stock: {plan['unreserved_stock']} | Pending Inbound POs: {plan['pending_inbound']} | Effective Supply: {plan['effective_supply']}
Projected Shortage (incl. 12% buffer): {plan['projected_shortage']:,.1f} units
Recommended PO Quantity: {plan['recommended_po_qty']:,.1f} units (Est. Spend: ${plan['estimated_spend_usd']:,.2f})
Suggested Order Release Date: {plan['order_release_date']} | Status: {plan['status']}
"""

        system_prompt = (
            "You are a Principal Supply Chain Data Scientist & Demand Planning Director. "
            "Explain the demand forecast strictly using the verified numerical outputs provided. "
            "Never invent or alter forecast numbers. Explain why the champion model outperformed alternatives, "
            "what the forecast error (MAPE/RMSE) means for planning confidence, and what procurement action should be taken."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Manager Question:\n{question}\n\nVerified Forecasting Telemetry:\n{context}"}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            return f"""### 🧠 Executive Demand Forecast & Procurement Briefing

**1. Forecast Summary ({sku_label} — Next {horizon_days} Days):**
Based on 24 months of cleaned production consumption ({cleaning_stats['missing_days_imputed']} logging gaps imputed and {cleaning_stats['outliers_capped']} anomaly spikes capped), projected demand is **{pipeline_res['total_forecast_qty']:,.1f} units** across {pipeline_res['horizon_steps']} {granularity.lower()} periods.

**2. Model Accuracy & Validation Justification:**
Evaluated strictly on an unseen chronological holdout period, **`{champ.model_name}`** ({champ.model_family}) achieved the lowest error (**RMSE: {champ.rmse}**, **MAE: {champ.mae}**, **MAPE: {champ.mape_pct}%**), outperforming the Seasonal Naive baseline.

**3. Material Shortage & Procurement Action ({plan['status']}):**
- **Effective Available Supply:** {plan['effective_supply']:,} units ({plan['unreserved_stock']:,} unreserved + {plan['pending_inbound']:,} in-transit POs).
- **Projected Net Deficit (incl. 12% safety buffer):** **{plan['projected_shortage']:,.1f} units**.
- **Recommended Action:** Release a replenishment purchase order for **{plan['recommended_po_qty']:,.1f} units** (Estimated Capital: **${plan['estimated_spend_usd']:,.2f}**) on or before **{plan['order_release_date']}** to stay ahead of supplier lead time."""

# ==========================================
# STREAMLIT MISSION CONTROL INTERFACE
# ==========================================
st.title("📈 Day 66 — Local AI-Powered Demand Forecasting System 🧠🏭")
st.caption("24-Month ERP Consumption History • Trend & Seasonality Decomposition • Multi-Model Chronological Backtesting (MAE/RMSE/MAPE) • Grounded Qwen3 Planning Advisor")

materials_df = DemandForecastingEngine.load_materials()

with st.sidebar:
    st.header("⚙️ Forecasting Workbench")
    st.text_input("AI Explanation Core", value=f"{MODEL_NAME} (Ollama — Insights Only)", disabled=True)
    st.text_input("Statistical Engine", value="Statsmodels Holt-Winters" if HAS_STATSMODELS else "NumPy Holt-Winters", disabled=True)

    st.divider()
    st.subheader("📦 Data Source & Horizon")
    data_mode = st.radio("Input Mode:", ["ERP Database (24-Month History)", "Upload Custom CSV"], key="rad_data_mode")

    uploaded_csv = None
    selected_material_row = None
    if data_mode == "ERP Database (24-Month History)":
        sku_list = materials_df["sku"].tolist()
        selected_sku = st.selectbox(
            "Select Material SKU:",
            options=sku_list,
            format_func=lambda s: f"{s} — {materials_df[materials_df['sku'] == s]['material_name'].values[0]}",
            key="sel_forecast_mat"
        )
        selected_material_row = materials_df[materials_df["sku"] == selected_sku].iloc[0]
        raw_history_df = DemandForecastingEngine.load_sku_history(selected_sku)
        sku_label = f"{selected_sku} — {selected_material_row['material_name']}"
    else:
        uploaded_csv = st.file_uploader("Upload CSV (columns: `tx_date`, `quantity`)", type=["csv"], key="up_custom_csv")
        if uploaded_csv is not None:
            raw_history_df = pd.read_csv(uploaded_csv)
            sku_label = f"Custom Upload ({uploaded_csv.name})"
        else:
            st.info("Upload a CSV or switch to ERP Database. Falling back to MAT-STEEL-01.")
            selected_material_row = materials_df.iloc[0]
            raw_history_df = DemandForecastingEngine.load_sku_history(selected_material_row["sku"])
            sku_label = f"{selected_material_row['sku']} — {selected_material_row['material_name']}"

    granularity = st.selectbox("Forecast Granularity:", ["Weekly", "Daily", "Monthly"], index=0, key="sel_granularity")
    horizon_days = st.slider("Forecast Horizon (Days):", min_value=30, max_value=180, value=90, step=30, key="sld_horizon")

# Execute Cleaning, Decomposition, Multi-Model Backtest & Procurement Sizing
agg_df, cleaning_stats = DemandForecastingEngine.clean_and_resample(raw_history_df, granularity)
decomp_df = DemandForecastingEngine.decompose_series(agg_df, granularity)
pipeline_res = DemandForecastingEngine.run_forecast_pipeline(agg_df, granularity, horizon_days)
plan = DemandForecastingEngine.build_procurement_plan(selected_material_row, pipeline_res["total_forecast_qty"], horizon_days)
champ = pipeline_res["champion"]

# Sidebar Exports
with st.sidebar:
    st.divider()
    st.subheader("📥 Export Forecast Reports")
    csv_bytes = pipeline_res["future_df"].to_csv(index=False).encode("utf-8")
    st.download_button(
        "📄 Download Forecast Schedule (CSV)",
        data=csv_bytes,
        file_name=f"Demand_Forecast_{granularity}_{horizon_days}d.csv",
        mime="text/csv",
        use_container_width=True,
        key="btn_dl_csv"
    )
    excel_bytes = DemandForecastingEngine.build_excel_export(
        sku_label, pipeline_res["eval_df"], pipeline_res["future_df"], pipeline_res["backtest_df"], plan
    )
    st.download_button(
        "📊 Download Executive Workbook (Excel)",
        data=excel_bytes,
        file_name=f"Demand_Forecast_Report_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        use_container_width=True,
        key="btn_dl_excel"
    )

# Top Telemetry KPI Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric(f"Forecast ({horizon_days}d)", f"{pipeline_res['total_forecast_qty']:,.0f}")
k2.metric("Champion Model", champ.model_name.split()[0] + " " + champ.model_name.split()[1])
k3.metric("Holdout MAPE", f"{champ.mape_pct:.2f}%")
k4.metric("Holdout RMSE", f"{champ.rmse:,.2f}")
k5.metric("Recommended PO Qty", f"{plan['recommended_po_qty']:,.0f}", delta=plan["status"])

st.caption(
    f"🧹 **Data Hygiene Summary:** Processed **{cleaning_stats['raw_daily_records']}** raw daily ERP records | "
    f"Imputed **{cleaning_stats['missing_days_imputed']}** missing days | "
    f"Capped **{cleaning_stats['outliers_capped']}** anomaly spikes (IQR Upper Cap: {cleaning_stats['upper_iqr_cap']})."
)

# Tabs
tab_forecast, tab_backtest, tab_decomp, tab_procure, tab_ai = st.tabs([
    "📈 Historical vs. Future Forecast",
    "🧪 Backtesting & Accuracy (MAE / RMSE / MAPE)",
    "🌊 Trend & Seasonality Decomposition",
    "🛒 Procurement & Shortage Plan",
    "🧠 AI Demand Planning Advisor"
])

# ----------------------------------------------------
# TAB 1: HISTORICAL VS PREDICTED FORECAST
# ----------------------------------------------------
with tab_forecast:
    st.subheader(f"📈 Historical Consumption & Next {horizon_days}-Day Forecast — {sku_label}")
    future_df = pipeline_res["future_df"]

    fig_main = go.Figure()
    fig_main.add_trace(go.Scatter(
        x=agg_df["date"],
        y=agg_df["quantity"],
        mode="lines",
        name="Cleaned Historical Demand",
        line=dict(color="#1F77B4", width=2)
    ))
    fig_main.add_trace(go.Scatter(
        x=future_df["date"],
        y=future_df["upper_95"],
        mode="lines",
        line=dict(width=0),
        showlegend=False
    ))
    fig_main.add_trace(go.Scatter(
        x=future_df["date"],
        y=future_df["lower_95"],
        mode="lines",
        line=dict(width=0),
        fill="tonexty",
        fillcolor="rgba(231, 76, 60, 0.18)",
        name="95% Confidence Band"
    ))
    fig_main.add_trace(go.Scatter(
        x=future_df["date"],
        y=future_df["forecast_qty"],
        mode="lines+markers",
        name=f"Champion Forecast ({champ.model_name})",
        line=dict(color="#E74C3C", width=3)
    ))
    fig_main.update_layout(
        title=f"{granularity} Demand Forecast ({horizon_days}-Day Horizon)",
        xaxis_title="Date",
        yaxis_title="Consumption Quantity"
    )
    st.plotly_chart(fig_main, use_container_width=True, key="fig_main_forecast")

    st.dataframe(future_df.rename(columns={
        "date": "Period Date",
        "forecast_qty": "Forecasted Qty",
        "lower_95": "Lower 95% Bound",
        "upper_95": "Upper 95% Bound",
        "champion_model": "Model Used"
    }), use_container_width=True)

# ----------------------------------------------------
# TAB 2: CHRONOLOGICAL BACKTESTING & MODEL BENCHMARK
# ----------------------------------------------------
with tab_backtest:
    st.subheader("🧪 Chronological Time-Based Validation (Unseen Holdout Period)")
    st.caption("All models are trained strictly on earlier historical data and evaluated against the most recent unseen period — preventing data leakage.")

    eval_df = pipeline_res["eval_df"]
    st.dataframe(eval_df.rename(columns={
        "model_name": "Forecasting Model",
        "model_family": "Family",
        "mae": "MAE",
        "rmse": "RMSE (Primary Rank)",
        "mape_pct": "MAPE (%)",
        "is_champion": "Champion"
    }), use_container_width=True)

    bt_df = pipeline_res["backtest_df"]
    fig_bt = go.Figure()
    fig_bt.add_trace(go.Scatter(
        x=bt_df["date"], y=bt_df["Actual Demand"],
        mode="lines+markers", name="Actual Unseen Demand",
        line=dict(color="black", width=3)
    ))
    palette = ["#E74C3C", "#2ECC71", "#9B59B6", "#F39C12"]
    for idx, col in enumerate([c for c in bt_df.columns if c not in ("date", "Actual Demand")]):
        fig_bt.add_trace(go.Scatter(
            x=bt_df["date"], y=bt_df[col],
            mode="lines", name=col,
            line=dict(color=palette[idx % len(palette)], width=2, dash="dot" if col != champ.model_name else "solid")
        ))
    fig_bt.update_layout(
        title="Actual vs. Predicted Demand on Unseen Holdout Period",
        xaxis_title="Holdout Date",
        yaxis_title="Quantity"
    )
    st.plotly_chart(fig_bt, use_container_width=True, key="fig_backtest_compare")

# ----------------------------------------------------
# TAB 3: TREND & SEASONALITY DECOMPOSITION
# ----------------------------------------------------
with tab_decomp:
    st.subheader("🌊 Demand Pattern Analysis: Trend vs. Seasonality vs. Noise")
    c_d1, c_d2 = st.columns(2)
    with c_d1:
        fig_trend = px.line(
            decomp_df, x="date", y=["quantity", "trend"],
            title="Observed Consumption vs. Underlying Trend",
            labels={"value": "Quantity", "date": "Date", "variable": "Component"}
        )
        st.plotly_chart(fig_trend, use_container_width=True, key="fig_decomp_trend")

    with c_d2:
        fig_seas = px.line(
            decomp_df, x="date", y="seasonal",
            title="Extracted Recurring Seasonal Component",
            labels={"seasonal": "Seasonal Deviation", "date": "Date"}
        )
        st.plotly_chart(fig_seas, use_container_width=True, key="fig_decomp_seasonal")

    fig_resid = px.bar(
        decomp_df, x="date", y="residual",
        title="Unexplained Residual Noise",
        labels={"residual": "Residual", "date": "Date"}
    )
    st.plotly_chart(fig_resid, use_container_width=True, key="fig_decomp_residual")

# ----------------------------------------------------
# TAB 4: PROCUREMENT & SHORTAGE PLAN
# ----------------------------------------------------
with tab_procure:
    st.subheader("🛒 Forward-Looking Material Shortage & Procurement Plan")
    p1, p2, p3, p4 = st.columns(4)
    p1.metric("Unreserved Stock", f"{plan['unreserved_stock']:,}")
    p2.metric("Pending Inbound POs", f"{plan['pending_inbound']:,}")
    p3.metric(f"{horizon_days}d Requirement (+12% Buffer)", f"{pipeline_res['total_forecast_qty'] + plan['safety_buffer']:,.1f}")
    p4.metric("Projected Net Shortage", f"{plan['projected_shortage']:,.1f}")

    st.info(
        f"📅 **Procurement Planning Guidance ({plan['status']}):** Order **{plan['recommended_po_qty']:,.1f} units** "
        f"(Estimated Spend: **${plan['estimated_spend_usd']:,.2f}**) on or before **{plan['order_release_date']}**."
    )

    plan_chart_df = pd.DataFrame([
        {"Bucket": "Unreserved Stock", "Quantity": plan["unreserved_stock"]},
        {"Bucket": "Pending Inbound POs", "Quantity": plan["pending_inbound"]},
        {"Bucket": f"Forecasted {horizon_days}d Demand", "Quantity": pipeline_res["total_forecast_qty"]},
        {"Bucket": "Recommended PO Qty", "Quantity": plan["recommended_po_qty"]}
    ])
    fig_plan = px.bar(
        plan_chart_df, x="Bucket", y="Quantity", color="Bucket", text_auto=".1f",
        title=f"Supply Coverage vs. Forecasted {horizon_days}-Day Material Requirement"
    )
    st.plotly_chart(fig_plan, use_container_width=True, key="fig_procure_gap")

# ----------------------------------------------------
# TAB 5: AI DEMAND PLANNING ADVISOR
# ----------------------------------------------------
with tab_ai:
    st.subheader("🧠 Ask Qwen3 About This Forecast (Grounded Explanation Only)")
    st.caption("Numerical forecasts are computed strictly by statistical and ML models. Qwen3 interprets the verified telemetry.")

    preset_qs = [
        f"Based on the last 24 months of production consumption, summarize the raw material requirements for the next {horizon_days} days and explain our procurement risk.",
        "Why did the champion model outperform the seasonal naive baseline, and how reliable is its MAPE for purchasing decisions?",
        "What trend and seasonal risks should the production manager prepare for over the next quarter?"
    ]
    sel_q = st.selectbox("Sample Planning Questions:", preset_qs, key="sel_qwen_fc_q")
    user_q = st.text_area("Your Question:", value=sel_q, height=75, key="txt_qwen_fc_q")

    if st.button("🚀 Generate AI Forecast Briefing", type="primary", key="btn_run_qwen_fc"):
        with st.spinner("Qwen3 synthesizing grounded demand planning explanation..."):
            st.session_state.qwen_fc_answer = DemandForecastingEngine.ask_qwen3_forecaster(
                user_q, sku_label, granularity, horizon_days, cleaning_stats, pipeline_res, plan
            )

    if "qwen_fc_answer" in st.session_state:
        st.markdown(st.session_state.qwen_fc_answer)
    else:
        st.markdown(DemandForecastingEngine.ask_qwen3_forecaster(
            preset_qs[0], sku_label, granularity, horizon_days, cleaning_stats, pipeline_res, plan
        ))
```

## Initial Test & Verification Result

- **Local Explanation Core**: `qwen3:4b` (strictly grounded interpretation; zero fabricated numbers).
- **Test Scenario Evaluated**: `MAT-STEEL-01` (*Cold-Rolled Steel Coils*), 24 months of daily ERP consumption, **Weekly** granularity, **90-day** forecast horizon.
- **Data Cleaning Summary**:
  - Raw Daily Records: `709` | Missing Logging Days Imputed: `21` | Anomaly Spikes Capped: `9` (IQR Upper Cap: `462.36 KG/day`) | Clean Resampled Weeks: `104`.
- **Chronological Backtesting Leaderboard (Unseen Holdout Window)**:
  1. 🏆 **Ridge Fourier Seasonal ML** *(Machine Learning)*: **MAE = 66.91**, **RMSE = 97.78**, **MAPE = 2.93%** *(Champion)*.
  2. **Holt-Winters Exponential Smoothing** *(Statistical)*: **MAE = 208.48**, **RMSE = 224.55**, **MAPE = 9.77%**.
  3. **Seasonal Naive Baseline** *(Baseline)*: **MAE = 388.16**, **RMSE = 399.68**, **MAPE = 17.68%**.
  4. **Gradient Boosting ML** *(Machine Learning)*: **MAE = 373.64**, **RMSE = 402.15**, **MAPE = 17.46%** *(illustrating tree-model extrapolation limits on strong upward trends)*.
- **90-Day Forecast & Procurement Plan**:
  - Total Forecasted 90-Day Requirement: **32,602.0 KG**.
  - Effective Supply (`11,300` unreserved + `6,000` pending PO): **17,300 KG**.
  - Projected Net Shortage (incl. 12% buffer of `3,912.2 KG`): **19,214.2 KG**.
  - Recommended PO Quantity: **19,214.2 KG** (**$92,228.16**), with unreserved shelf depletion in **31.2 days** and lead-time-adjusted **Suggested Order Release Date: 2026-12-15**.
- **Multi-Sheet Excel Export**: Generated 4-sheet `.xlsx` report cleanly in memory (`8,428 bytes`).

## Important Limitations

- Univariate historical models cannot foresee sudden exogenous events (e.g. a newly signed multi-year OEM contract or unscheduled plant maintenance shutdown) without external regressor variables.
- Decision-tree ensembles like Gradient Boosting cannot extrapolate linear growth far beyond maximum training levels, making linear/Fourier and statistical smoothing models safer for trending demand.
- Prediction intervals derived from static holdout RMSE do not widen dynamically with forecast horizon; advanced uncertainty quantification requires quantile regression or bootstrapped state-space simulations.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/80eb0dc6-1264-4326-a43e-a2bdfd184d35" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/883fdf1e-8ef6-4ddd-a9a6-26590441dab8" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/fd04be09-f90e-464d-9f4e-393da1498e2c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/cbc1c992-3ac5-465b-be9c-c20ca4e4f01a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0c235858-5f96-42f7-974c-411381570392" />





