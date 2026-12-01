# 🚀 Day 65 — Build a Local AI-Powered Inventory Intelligence Agent 📊🧠📦

## Objective

Build an autonomous, 100% offline Inventory Intelligence Agent using Python, local Ollama (Qwen3), SQLite3, Pandas, NumPy, Scikit-learn, Plotly, OpenPyXL, and Streamlit. Moving beyond passive ERP stock tables, the agent continuously analyzes 90-day material consumption movements, forecasts 30-day SKU demand using linear trend regression, segments items across ABC Pareto value and FSN velocity classes, benchmarks Days of Supply (DOS) against supplier lead times, computes statistical Dynamic Reorder Points (ROP), exposes slow-moving and dead stock trapping working capital, answers natural-language managerial queries with grounded ERP analytics, and exports multi-sheet executive Excel workbooks.

## Technologies Used

- Python
- Streamlit (Interactive Inventory Intelligence Dashboard, Forecast Curves & Excel Export)
- Ollama – Qwen3 (Local Natural Language Inventory Advisor & Executive Briefing Core)
- SQLite3 (Relational ERP Inventory, Pending PO & 90-Day Stock Movement Ledger)
- Scikit-learn (`LinearRegression` 30-Day Demand Trend Forecasting)
- Pandas & NumPy (Time-Series Calendar Reindexing, Velocity Metrics & ABC/FSN Segmentation)
- Pydantic (Validated SKU Telemetry Schema)
- Plotly Express & Plotly Graph Objects (Risk Portfolio, Velocity vs. Valuation Bubble Chart, 30-Day Depletion Curve, Working Capital Bar Charts)
- OpenPyXL (Multi-Sheet Executive Excel Report Generation)
- Requests (Local Model HTTP Gateway)

## Work Completed

1. **Relational ERP Inventory & 90-Day Movement Database**
   - Constructed a normalized ERP database (`inventory_intelligence.db`) seeded with 10 industrial SKUs representing every warehouse health archetype (Critical Stockout Risk, Reorder Soon, Healthy/Optimal, Excess Overstock, Slow-Moving, and Non-Moving Dead Stock):
     - `items`: Master SKU catalog with physical stock on hand, reserved quantities, min/max thresholds, unit standard costs, supplier names, and delivery lead times.
     - `pending_pos`: Active in-transit supplier purchase orders factored into effective stock coverage.
     - `stock_movements`: 90 days of daily warehouse issue transactions capturing accelerating demand, steady usage, sparse slow-moving withdrawals, and 60–90 day dead-stock inactivity.

2. **30-Day Demand Forecasting & Statistical Replenishment Engine**
   - Engineered `InventoryIntelligenceEngine` to execute deterministic inventory analytics:
     - **Calendar Zero-Filling**: Reindexes daily store issues across the full 90-day window so zero-issue days are accurately included in Average Daily Usage (ADU) and daily volatility ($\sigma_d$).
     - **Linear Trend Forecasting**: Trains a Scikit-learn `LinearRegression` model per SKU to project the next 30 days of consumption and build a day-by-day projected stock depletion curve.
     - **Days of Supply (DOS)**: Calculates unreserved coverage ($\text{Net Available} / \text{Forecasted Daily Demand}$) and compares it directly against supplier lead times.
     - **Dynamic Safety Stock & Reorder Point**: Computes statistical safety buffers targeting a 95% cycle service level ($Z = 1.65$):
       $$\text{Safety Stock}_{\text{dynamic}} = \left\lceil 1.65 \cdot \sigma_d \cdot \sqrt{\text{Lead Time}} \right\rceil$$
       $$\text{Dynamic ROP} = \left\lceil (\text{Forecasted Daily Demand} \times \text{Lead Time}) + \text{Safety Stock}_{\text{dynamic}} \right\rceil$$

3. **Dual-Axis SKU Classification (ABC & FSN) & Working Capital Audit**
   - **ABC Pareto Value Tiers**: Classifies SKUs into Class A (top 80% annual consumption value), Class B (next 15%), and Class C (bottom 5%).
   - **FSN Velocity Tiers**: Categorizes materials into Fast-Moving (`F`), Slow-Moving (`S`, low burn rate or $>180$ days of supply), and Non-Moving / Dead Stock (`N`, zero issues for $60+$ days).
   - **Frozen Capital Quantification**: Calculates exact dollars trapped in excess units above `max_stock` and total obsolete value of Non-Moving (`N`) inventory.

4. **Grounded Natural Language Inventory Advisor (Local Qwen3)**
   - Built a conversational Q&A interface enabling managers to ask open-ended operational questions (e.g., *"Analyze our current inventory and identify materials that may run out in the next 30 days. Also identify slow-moving and excess stock."*).
   - Injects verified ERP metrics directly into the Qwen3 prompt context with a deterministic high-fidelity fallback report when Ollama is offline.

5. **Interactive Mission Control Dashboard & Multi-Sheet Excel Export**
   - Built a 5-tab Streamlit application featuring KPI telemetry cards, critical stockout alert banners, SKU velocity vs. valuation bubble plots, 30-day depletion curves with stockout/ROP reference lines, working capital trap charts, replenishment action plans, and a 1-click 4-sheet OpenPyXL Excel report download (`Executive Summary`, `Full SKU Risk Matrix`, `Reorder Action Plan`, `Slow & Dead Stock Audit`).

## Workflow

ERP Inventory Database (Items, Pending POs, 90d Movements) → Net Available & Effective Stock Calculation → Calendar Zero-Filling & Linear Regression 30-Day Forecast → ABC Value & FSN Velocity Classification → Days of Supply vs. Supplier Lead Time Risk Audit → Branch 1: Shortage Risk & Dynamic ROP Reorder Sizing / Branch 2: Slow-Moving, Excess & Dead Stock Frozen Capital Audit → Local Qwen3 Grounded Executive Briefing → Interactive Streamlit Dashboard & Multi-Sheet Excel Export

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
from typing import Dict, Any, List, Tuple
from pydantic import BaseModel, Field
from sklearn.linear_model import LinearRegression

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "inventory_intelligence.db"
SERVICE_LEVEL_Z = 1.65  # 95% target cycle service level

st.set_page_config(
    page_title="Day 65 - Inventory Intelligence Agent",
    page_icon="📊",
    layout="wide"
)

# ==========================================
# ENTERPRISE INVENTORY DATABASE SETUP
# ==========================================
def init_inventory_db():
    """Initialize and seed realistic industrial ERP inventory, pending POs, and 90-day usage history."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS items (
        sku VARCHAR(30) PRIMARY KEY,
        item_name VARCHAR(120) NOT NULL,
        category VARCHAR(50) NOT NULL,
        warehouse VARCHAR(30) NOT NULL,
        stock_on_hand INT NOT NULL,
        reserved_qty INT NOT NULL,
        min_stock INT NOT NULL,
        max_stock INT NOT NULL,
        unit_cost DECIMAL(10,2) NOT NULL,
        lead_time_days INT NOT NULL,
        supplier_name VARCHAR(100) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS pending_pos (
        po_number VARCHAR(30) PRIMARY KEY,
        sku VARCHAR(30) NOT NULL,
        quantity INT NOT NULL,
        expected_in_days INT NOT NULL,
        status VARCHAR(20) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS stock_movements (
        movement_id INTEGER PRIMARY KEY AUTOINCREMENT,
        sku VARCHAR(30) NOT NULL,
        tx_date DATE NOT NULL,
        movement_type VARCHAR(20) NOT NULL,
        quantity INT NOT NULL
    );
    """)

    cur.execute("SELECT COUNT(*) FROM items;")
    if cur.fetchone()[0] == 0:
        # 10 Industrial SKUs covering Critical Stockout, Reorder Soon, Healthy, Slow-Moving, Excess, and Dead Stock
        items_seed = [
            # Critical Stockout Risks (High velocity, stock < lead time demand)
            ("SKU-TI-101", "Aerospace Titanium Alloy Rods", "Raw Materials", "WH-EAST", 95, 35, 120, 450, 420.00, 14, "Vulcan Advanced Materials"),
            ("SKU-HYD-102", "High-Pressure Hydraulic Seals", "Maintenance", "WH-CENTRAL", 180, 40, 200, 800, 38.00, 10, "Apex Precision Hydraulics"),
            # Reorder Soon (Will stock out within 30 days)
            ("SKU-SNS-103", "Industrial Optical Sensor Pack", "Electronics", "WH-WEST", 140, 25, 100, 360, 310.00, 12, "OptoTech Photonics"),
            ("SKU-BRG-104", "Ceramic High-RPM Bearings", "Components", "WH-CENTRAL", 320, 60, 220, 900, 95.00, 15, "Nippon Precision Bearing"),
            # Healthy / Optimal Stock
            ("SKU-VLV-105", "Stainless Pneumatic Valve", "Mechanical", "WH-EAST", 240, 30, 100, 350, 185.00, 10, "EuroFluidics Engineering"),
            ("SKU-CPL-106", "Torque Shaft Coupling 40mm", "Mechanical", "WH-NORTH", 190, 20, 80, 280, 145.00, 12, "Rotary Dynamics Corp"),
            # Excess Overstock (Active usage, but way above max_stock)
            ("SKU-FAS-107", "Grade-8 Hex Flange Bolts (Box)", "Fasteners", "WH-SOUTH", 1450, 50, 200, 600, 42.00, 7, "Midwest Fastener Supply"),
            # Slow-Moving Inventory (Very low velocity, >180 days of supply)
            ("SKU-GKT-108", "Specialty Viton Ring Gaskets", "Seals", "WH-SOUTH", 620, 0, 100, 300, 65.00, 14, "PolymerTech Global"),
            # Non-Moving / Dead Stock (Zero consumption for 60-90 days)
            ("SKU-PLC-109", "Legacy PLC Control Module v2", "Electronics", "WH-WEST", 48, 0, 10, 40, 1150.00, 21, "Legacy Controls Inc"),
            ("SKU-DIE-110", "Obsolete Stamping Die Insert B4", "Tooling", "WH-NORTH", 32, 0, 5, 20, 780.00, 30, "Kestrel Tool & Die")
        ]
        cur.executemany("INSERT INTO items VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", items_seed)

        # Seed Pending Purchase Orders
        pos_seed = [
            ("PO-2026-901", "SKU-SNS-103", 80, 9, "IN_TRANSIT"),
            ("PO-2026-902", "SKU-VLV-105", 60, 6, "APPROVED"),
            ("PO-2026-903", "SKU-HYD-102", 120, 11, "IN_TRANSIT")
        ]
        cur.executemany("INSERT INTO pending_pos VALUES (?, ?, ?, ?, ?);", pos_seed)

        # Generate 90 days of deterministic realistic daily consumption movements
        rng = np.random.default_rng(seed=65)
        today = datetime.date.today()
        movements = []

        # Profile config: (base_daily_usage, trend_per_day, noise_std, active_days_prob, cutoff_days_ago)
        usage_profiles = {
            "SKU-TI-101":  (6.2,  0.04, 1.5, 0.90, 0),   # Rising fast consumption -> Stockout imminent
            "SKU-HYD-102": (16.5, 0.06, 3.2, 0.95, 0),   # High velocity -> Critical
            "SKU-SNS-103": (5.4,  0.02, 1.4, 0.85, 0),   # Moderate-high -> Reorder soon
            "SKU-BRG-104": (11.5, 0.01, 2.5, 0.90, 0),   # Steady high -> Reorder soon
            "SKU-VLV-105": (4.2,  0.00, 1.0, 0.85, 0),   # Balanced healthy
            "SKU-CPL-106": (3.1,  0.00, 0.8, 0.80, 0),   # Balanced healthy
            "SKU-FAS-107": (5.5, -0.01, 1.5, 0.85, 0),   # Active, but massive excess stock
            "SKU-GKT-108": (0.8,  0.00, 0.5, 0.25, 0),   # Slow-moving
            "SKU-PLC-109": (0.0,  0.00, 0.0, 0.00, 90),  # Dead stock: 0 issues in 90 days
            "SKU-DIE-110": (1.0,  0.00, 0.3, 0.10, 72),  # Dead stock: last issue >70 days ago
        }

        for day_offset in range(89, -1, -1):
            tx_date = (today - datetime.timedelta(days=day_offset)).isoformat()
            day_index = 89 - day_offset
            for sku, (base, trend, std, prob, cutoff) in usage_profiles.items():
                if day_offset < cutoff:
                    continue
                if prob == 0.0:
                    continue
                if rng.random() <= prob:
                    qty = int(max(1, round(base + trend * day_index + rng.normal(0, std))))
                    movements.append((sku, tx_date, "ISSUE", qty))

        cur.executemany(
            "INSERT INTO stock_movements (sku, tx_date, movement_type, quantity) VALUES (?, ?, ?, ?);",
            movements
        )
        conn.commit()

    conn.close()

init_inventory_db()

# ==========================================
# PYDANTIC TELEMETRY SCHEMA
# ==========================================
class SKUIntelligenceRecord(BaseModel):
    sku: str
    item_name: str
    category: str
    warehouse: str
    supplier_name: str
    stock_on_hand: int
    reserved_qty: int
    net_available: int
    pending_inbound: int
    effective_stock: int
    min_stock: int
    max_stock: int
    unit_cost: float
    lead_time_days: int
    avg_daily_usage_90d: float
    avg_daily_usage_30d: float
    usage_std: float
    forecast_daily_demand: float
    forecast_30d_demand: int
    days_since_last_issue: int
    days_of_supply_avail: float
    days_of_supply_effective: float
    safety_stock_dynamic: int
    dynamic_rop: int
    fsn_class: str
    abc_class: str
    risk_status: str
    recommended_reorder_qty: int
    reorder_capital_usd: float
    stock_value_usd: float
    excess_units: int
    frozen_capital_usd: float
    action_recommendation: str

# ==========================================
# INVENTORY INTELLIGENCE & FORECAST ENGINE
# ==========================================
class InventoryIntelligenceEngine:
    """Computes SKU velocity, linear demand forecasts, FSN/ABC classes, stockout horizons, and working capital traps."""

    @staticmethod
    def load_tables() -> Tuple[pd.DataFrame, pd.DataFrame, pd.DataFrame]:
        conn = sqlite3.connect(DB_PATH)
        items_df = pd.read_sql_query("SELECT * FROM items;", conn)
        pos_df = pd.read_sql_query("SELECT * FROM pending_pos;", conn)
        mov_df = pd.read_sql_query("SELECT * FROM stock_movements;", conn)
        conn.close()
        return items_df, pos_df, mov_df

    @staticmethod
    def forecast_sku_series(sku_mov: pd.DataFrame, horizon_days: int = 30) -> Tuple[pd.DataFrame, float, float, float, int]:
        """Build complete 90-day daily usage series and run LinearRegression forecast for the next 30 days."""
        today = datetime.date.today()
        date_range = pd.date_range(end=today, periods=90, freq="D")
        daily = pd.DataFrame({"tx_date": date_range})
        daily["tx_date_str"] = daily["tx_date"].dt.strftime("%Y-%m-%d")

        if not sku_mov.empty:
            grouped = sku_mov.groupby("tx_date", as_index=False)["quantity"].sum()
            daily = daily.merge(grouped, left_on="tx_date_str", right_on="tx_date", how="left", suffixes=("", "_m"))
            daily["quantity"] = daily["quantity"].fillna(0).astype(float)
            last_issue_str = sku_mov["tx_date"].max()
            days_since_last = (today - datetime.date.fromisoformat(last_issue_str)).days
        else:
            daily["quantity"] = 0.0
            days_since_last = 90

        daily["day_idx"] = np.arange(len(daily))
        adu_90 = float(daily["quantity"].mean())
        adu_30 = float(daily["quantity"].tail(30).mean())
        usage_std = float(daily["quantity"].std(ddof=0))

        # Fit Linear Regression trend over 90-day daily usage
        X = daily[["day_idx"]].values
        y = daily["quantity"].values
        model = LinearRegression()
        model.fit(X, y)

        future_idx = np.arange(len(daily), len(daily) + horizon_days).reshape(-1, 1)
        future_preds = np.clip(model.predict(future_idx), 0.0, None)

        # Guard against zero-usage dead stock predicting negative/noise values
        if adu_30 == 0.0 and days_since_last >= 60:
            future_preds = np.zeros(horizon_days)

        forecast_daily = float(np.mean(future_preds))
        future_dates = pd.date_range(start=today + datetime.timedelta(days=1), periods=horizon_days, freq="D")

        series_df = pd.concat([
            pd.DataFrame({"date": daily["tx_date"], "quantity": daily["quantity"], "type": "Historical Usage (90d)"}),
            pd.DataFrame({"date": future_dates, "quantity": np.round(future_preds, 2), "type": "Forecasted Usage (30d)"})
        ], ignore_index=True)

        return series_df, adu_90, adu_30, usage_std, days_since_last

    @classmethod
    def run_full_intelligence_audit(cls) -> Tuple[pd.DataFrame, Dict[str, pd.DataFrame]]:
        """Analyze every SKU and return master intelligence DataFrame + per-SKU forecast series."""
        items_df, pos_df, mov_df = cls.load_tables()
        records: List[Dict[str, Any]] = []
        forecasts_map: Dict[str, pd.DataFrame] = {}

        # Pre-calculate pending POs per SKU
        pending_map = pos_df.groupby("sku")["quantity"].sum().to_dict() if not pos_df.empty else {}

        # Compute annual consumption value for ABC classification
        raw_metrics = []
        for _, row in items_df.iterrows():
            sku = row["sku"]
            sku_mov = mov_df[mov_df["sku"] == sku]
            series_df, adu_90, adu_30, usage_std, days_since_last = cls.forecast_sku_series(sku_mov, horizon_days=30)
            forecasts_map[sku] = series_df

            forecast_daily = float(series_df[series_df["type"] == "Forecasted Usage (30d)"]["quantity"].mean())
            forecast_30d = int(round(forecast_daily * 30))
            annual_usage_val = adu_90 * 365.0 * float(row["unit_cost"])

            raw_metrics.append({
                "row": row,
                "adu_90": adu_90,
                "adu_30": adu_30,
                "usage_std": usage_std,
                "days_since_last": days_since_last,
                "forecast_daily": forecast_daily,
                "forecast_30d": forecast_30d,
                "annual_usage_val": annual_usage_val
            })

        # Compute ABC Pareto Classes based on annual consumption value
        total_annual_val = sum(m["annual_usage_val"] for m in raw_metrics) or 1.0
        sorted_by_val = sorted(raw_metrics, key=lambda x: x["annual_usage_val"], reverse=True)
        cum_val = 0.0
        abc_map: Dict[str, str] = {}
        for m in sorted_by_val:
            sku = m["row"]["sku"]
            cum_val += m["annual_usage_val"]
            share = cum_val / total_annual_val
            if m["annual_usage_val"] == 0:
                abc_map[sku] = "C"
            elif share <= 0.80:
                abc_map[sku] = "A"
            elif share <= 0.95:
                abc_map[sku] = "B"
            else:
                abc_map[sku] = "C"

        # Assemble complete intelligence record per SKU
        for m in raw_metrics:
            row = m["row"]
            sku = row["sku"]
            stock_on_hand = int(row["stock_on_hand"])
            reserved_qty = int(row["reserved_qty"])
            net_available = max(0, stock_on_hand - reserved_qty)
            pending_inbound = int(pending_map.get(sku, 0))
            effective_stock = net_available + pending_inbound
            min_stock = int(row["min_stock"])
            max_stock = int(row["max_stock"])
            unit_cost = float(row["unit_cost"])
            lead_time = int(row["lead_time_days"])

            forecast_daily = m["forecast_daily"]
            forecast_30d = m["forecast_30d"]
            usage_std = m["usage_std"]
            days_since_last = m["days_since_last"]

            # Days of Supply (DOS)
            dos_avail = round(net_available / forecast_daily, 1) if forecast_daily > 0.05 else 999.0
            dos_eff = round(effective_stock / forecast_daily, 1) if forecast_daily > 0.05 else 999.0

            # Dynamic Safety Stock & Reorder Point (95% service level)
            safety_stock_dyn = int(np.ceil(SERVICE_LEVEL_Z * usage_std * np.sqrt(lead_time))) if forecast_daily > 0.05 else 0
            dynamic_rop = int(np.ceil((forecast_daily * lead_time) + safety_stock_dyn))

            # FSN Classification (Fast / Slow / Non-Moving)
            if days_since_last >= 60 or m["adu_90"] < 0.05:
                fsn_class = "N (Non-Moving)"
            elif dos_avail > 180 or m["adu_90"] < 1.5:
                fsn_class = "S (Slow-Moving)"
            else:
                fsn_class = "F (Fast-Moving)"

            # Stock Valuation & Working Capital Trap
            stock_value = round(stock_on_hand * unit_cost, 2)
            excess_units = max(0, stock_on_hand - max_stock)
            if fsn_class.startswith("N"):
                frozen_capital = stock_value
            elif fsn_class.startswith("S") or excess_units > 0:
                frozen_capital = round(excess_units * unit_cost, 2)
            else:
                frozen_capital = 0.0

            # Risk Status & Action Logic
            if fsn_class.startswith("N"):
                risk_status = "DEAD / NON-MOVING ⚫"
                reorder_qty = 0
                action_rec = f"Freeze purchasing immediately. Liquidate, return to vendor, or write down {stock_on_hand} units (${stock_value:,.2f} trapped capital)."
            elif dos_avail <= lead_time or (dos_eff <= 15 and effective_stock < forecast_30d):
                risk_status = "CRITICAL STOCKOUT 🔴"
                reorder_qty = max(0, max_stock - effective_stock)
                action_rec = f"EXPEDITE ORDER: Stock covers only {dos_avail} days vs {lead_time}-day lead time. Order {reorder_qty} units from {row['supplier_name']}."
            elif dos_eff <= 30 or effective_stock <= dynamic_rop or net_available < min_stock:
                risk_status = "REORDER SOON 🟠"
                reorder_qty = max(0, max_stock - effective_stock)
                action_rec = f"Schedule replenishment of {reorder_qty} units before crossing Dynamic ROP ({dynamic_rop} units)."
            elif fsn_class.startswith("S") or stock_on_hand > max_stock:
                risk_status = "EXCESS / SLOW-MOVING 🟡"
                reorder_qty = 0
                action_rec = f"Reduce safety caps & halt reorders. Excess of {excess_units} units above max stock (${frozen_capital:,.2f} excess capital)."
            else:
                risk_status = "HEALTHY / OPTIMAL 🟢"
                reorder_qty = 0
                action_rec = f"Maintain current policy. Effective stock provides {dos_eff} days of healthy coverage."

            rec = SKUIntelligenceRecord(
                sku=sku,
                item_name=row["item_name"],
                category=row["category"],
                warehouse=row["warehouse"],
                supplier_name=row["supplier_name"],
                stock_on_hand=stock_on_hand,
                reserved_qty=reserved_qty,
                net_available=net_available,
                pending_inbound=pending_inbound,
                effective_stock=effective_stock,
                min_stock=min_stock,
                max_stock=max_stock,
                unit_cost=unit_cost,
                lead_time_days=lead_time,
                avg_daily_usage_90d=round(m["adu_90"], 2),
                avg_daily_usage_30d=round(m["adu_30"], 2),
                usage_std=round(usage_std, 2),
                forecast_daily_demand=round(forecast_daily, 2),
                forecast_30d_demand=forecast_30d,
                days_since_last_issue=days_since_last,
                days_of_supply_avail=dos_avail,
                days_of_supply_effective=dos_eff,
                safety_stock_dynamic=safety_stock_dyn,
                dynamic_rop=dynamic_rop,
                fsn_class=fsn_class,
                abc_class=abc_map[sku],
                risk_status=risk_status,
                recommended_reorder_qty=reorder_qty,
                reorder_capital_usd=round(reorder_qty * unit_cost, 2),
                stock_value_usd=stock_value,
                excess_units=excess_units,
                frozen_capital_usd=frozen_capital,
                action_recommendation=action_rec
            )
            records.append(rec.model_dump())

        intel_df = pd.DataFrame(records)
        return intel_df, forecasts_map

    @staticmethod
    def build_excel_report(intel_df: pd.DataFrame) -> bytes:
        """Generate a multi-sheet executive Excel Intelligence workbook in memory."""
        output = io.BytesIO()
        with pd.ExcelWriter(output, engine="openpyxl") as writer:
            # Sheet 1: Executive KPI Summary
            summary_rows = [
                {"KPI Metric": "Total Active SKUs Monitored", "Value": len(intel_df)},
                {"KPI Metric": "Total Inventory Valuation (USD)", "Value": round(intel_df["stock_value_usd"].sum(), 2)},
                {"KPI Metric": "Critical Stockout Risk SKUs", "Value": int(intel_df["risk_status"].str.contains("CRITICAL").sum())},
                {"KPI Metric": "Reorder Soon (<30 Days Coverage) SKUs", "Value": int(intel_df["risk_status"].str.contains("REORDER").sum())},
                {"KPI Metric": "Slow-Moving / Excess SKUs", "Value": int(intel_df["risk_status"].str.contains("EXCESS").sum())},
                {"KPI Metric": "Non-Moving / Dead Stock SKUs", "Value": int(intel_df["risk_status"].str.contains("DEAD").sum())},
                {"KPI Metric": "Frozen / Trapped Working Capital (USD)", "Value": round(intel_df["frozen_capital_usd"].sum(), 2)},
                {"KPI Metric": "Total Replenishment Capital Needed (USD)", "Value": round(intel_df["reorder_capital_usd"].sum(), 2)},
            ]
            pd.DataFrame(summary_rows).to_excel(writer, sheet_name="Executive Summary", index=False)

            # Sheet 2: Full SKU Matrix
            intel_df.to_excel(writer, sheet_name="Full SKU Risk Matrix", index=False)

            # Sheet 3: Reorder Action List
            reorder_df = intel_df[intel_df["recommended_reorder_qty"] > 0][[
                "sku", "item_name", "supplier_name", "net_available", "pending_inbound",
                "forecast_30d_demand", "days_of_supply_avail", "lead_time_days",
                "dynamic_rop", "recommended_reorder_qty", "reorder_capital_usd", "risk_status"
            ]]
            reorder_df.to_excel(writer, sheet_name="Reorder Action Plan", index=False)

            # Sheet 4: Slow & Dead Stock Audit
            slow_df = intel_df[intel_df["risk_status"].str.contains("EXCESS|DEAD")][[
                "sku", "item_name", "warehouse", "stock_on_hand", "max_stock",
                "days_since_last_issue", "fsn_class", "stock_value_usd", "frozen_capital_usd", "action_recommendation"
            ]]
            slow_df.to_excel(writer, sheet_name="Slow & Dead Stock Audit", index=False)

        return output.getvalue()

    @staticmethod
    def ask_qwen3_inventory_advisor(user_question: str, intel_df: pd.DataFrame) -> str:
        """Synthesize grounded natural-language answers and executive risk briefings via local Qwen3."""
        critical_df = intel_df[intel_df["risk_status"].str.contains("CRITICAL|REORDER")]
        slow_dead_df = intel_df[intel_df["risk_status"].str.contains("EXCESS|DEAD")]

        context_lines = [
            f"Total SKUs: {len(intel_df)} | Total Inventory Value: ${intel_df['stock_value_usd'].sum():,.2f}",
            f"Frozen Working Capital (Excess + Dead Stock): ${intel_df['frozen_capital_usd'].sum():,.2f}",
            f"Recommended Replenishment Spend: ${intel_df['reorder_capital_usd'].sum():,.2f}",
            "\n--- SHORTAGE & 30-DAY STOCKOUT RISKS ---"
        ]
        for _, r in critical_df.iterrows():
            context_lines.append(
                f"- {r['sku']} ({r['item_name']}): Net Avail={r['net_available']}, Pending PO={r['pending_inbound']}, "
                f"30d Forecast={r['forecast_30d_demand']}, DOS(Avail)={r['days_of_supply_avail']}d, Lead Time={r['lead_time_days']}d, "
                f"Status={r['risk_status']}, Recommend Order={r['recommended_reorder_qty']} units (${r['reorder_capital_usd']:,.2f})"
            )

        context_lines.append("\n--- SLOW-MOVING, EXCESS & DEAD STOCK ---")
        for _, r in slow_dead_df.iterrows():
            context_lines.append(
                f"- {r['sku']} ({r['item_name']}): Stock={r['stock_on_hand']} (Max={r['max_stock']}), "
                f"Days Since Last Issue={r['days_since_last_issue']}d, FSN={r['fsn_class']}, "
                f"Trapped Capital=${r['frozen_capital_usd']:,.2f}, Status={r['risk_status']}"
            )

        context_blob = "\n".join(context_lines)

        system_prompt = (
            "You are a Chief Supply Chain & Inventory Intelligence Officer. "
            "Answer the inventory manager's question strictly using the verified ERP metrics provided. "
            "Highlight exact SKUs, Days of Supply (DOS), supplier lead times, recommended reorder quantities, "
            "and frozen working capital figures. Structure your response clearly with actionable bullet points."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Inventory Manager Question:\n{user_question}\n\nVerified ERP Analytics:\n{context_blob}"}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            # High-fidelity grounded fallback report
            crit_bullets = "\n".join([
                f"- **`{r['sku']}` — {r['item_name']}** ({r['risk_status']}): Only **{r['net_available']} unreserved units** available "
                f"(+{r['pending_inbound']} in transit) against a 30-day forecasted demand of **{r['forecast_30d_demand']} units**. "
                f"Available stock lasts **{r['days_of_supply_avail']} days** (Supplier lead time: {r['lead_time_days']} days). "
                f"**Action:** Order **{r['recommended_reorder_qty']} units** (${r['reorder_capital_usd']:,.2f})."
                for _, r in critical_df.iterrows()
            ])
            slow_bullets = "\n".join([
                f"- **`{r['sku']}` — {r['item_name']}** ({r['risk_status']}): **{r['stock_on_hand']} units** on hand "
                f"(Max cap: {r['max_stock']}), **{r['days_since_last_issue']} days** since last warehouse issue. "
                f"Trapped Working Capital: **${r['frozen_capital_usd']:,.2f}**."
                for _, r in slow_dead_df.iterrows()
            ])
            return f"""### 🧠 Executive Inventory Intelligence Briefing

**1. 30-Day Stockout & Replenishment Risk Alert:**
{crit_bullets if crit_bullets else "- All active SKUs maintain >30 days of supply coverage."}

**2. Slow-Moving, Excess & Dead Stock Audit (Working Capital Trap):**
{slow_bullets if slow_bullets else "- No dead or excess stock detected."}

**3. Capital Optimization Summary:**
- **Immediate Replenishment Budget Needed:** **${intel_df['reorder_capital_usd'].sum():,.2f}**
- **Recoverable Working Capital Trapped in Excess/Dead Stock:** **${intel_df['frozen_capital_usd'].sum():,.2f}**
- **Strategic Recommendation:** Prioritize expediting critical Class-A/B materials whose Days of Supply fall below supplier lead time, while initiating vendor return or scrap write-down programs for Non-Moving (`N`) items inactive for over 60 days."""

# ==========================================
# STREAMLIT MISSION CONTROL DASHBOARD
# ==========================================
st.title("📊 Day 65 — Local AI-Powered Inventory Intelligence Agent 🧠📦")
st.caption("SKU Velocity & FSN/ABC Classification • 30-Day Demand Forecasting • Stockout Horizon Detection • Dead Stock & Working Capital Audit")

intel_df, forecasts_map = InventoryIntelligenceEngine.run_full_intelligence_audit()

with st.sidebar:
    st.header("⚙️ Intelligence Engine Controls")
    st.text_input("Local AI Model", value=f"{MODEL_NAME} (Ollama)", disabled=True)
    st.text_input("Forecasting Engine", value="Scikit-Learn Linear Trend (90d → 30d)", disabled=True)
    st.text_input("Target Service Level", value="95% (Z = 1.65)", disabled=True)

    st.divider()
    st.subheader("🔍 Filter Inventory Scope")
    selected_categories = st.multiselect(
        "Material Categories:",
        options=sorted(intel_df["category"].unique().tolist()),
        default=sorted(intel_df["category"].unique().tolist())
    )
    filtered_df = intel_df[intel_df["category"].isin(selected_categories)] if selected_categories else intel_df

    st.divider()
    st.subheader("📥 Export Intelligence Report")
    excel_bytes = InventoryIntelligenceEngine.build_excel_report(filtered_df)
    st.download_button(
        label="📊 Download Multi-Sheet Excel Report",
        data=excel_bytes,
        file_name=f"Inventory_Intelligence_Report_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        use_container_width=True,
        key="btn_download_excel_intel"
    )

# Top KPI Telemetry Strip
k1, k2, k3, k4, k5 = st.columns(5)
crit_count = int(filtered_df["risk_status"].str.contains("CRITICAL").sum())
reorder_count = int(filtered_df["risk_status"].str.contains("REORDER").sum())
dead_slow_count = int(filtered_df["risk_status"].str.contains("EXCESS|DEAD").sum())

k1.metric("Total Stock Valuation", f"${filtered_df['stock_value_usd'].sum():,.0f}")
k2.metric("Critical Stockout SKUs", f"{crit_count} SKUs", delta="Immediate Action" if crit_count > 0 else "Clear", delta_color="inverse")
k3.metric("Reorder Soon (<30d)", f"{reorder_count} SKUs")
k4.metric("Slow / Excess / Dead", f"{dead_slow_count} SKUs")
k5.metric("Frozen Working Capital", f"${filtered_df['frozen_capital_usd'].sum():,.0f}", delta="Capital Trapped", delta_color="inverse")

# Critical Alert Banner
if crit_count > 0:
    crit_skus = ", ".join(filtered_df[filtered_df["risk_status"].str.contains("CRITICAL")]["sku"].tolist())
    st.error(f"🚨 **CRITICAL STOCKOUT WARNING:** SKUs **{crit_skus}** have unreserved stock coverage shorter than their supplier lead time! Expedite purchase orders immediately.")

# Main Dashboard Tabs
tab_ai, tab_forecast, tab_slow, tab_reorder, tab_db = st.tabs([
    "🧠 AI Inventory Advisor & Risk Matrix",
    "📈 30-Day Demand Forecast & Depletion",
    "🐢 Slow-Moving, Excess & Dead Stock",
    "🛒 Replenishment Action Plan",
    "🗄️ Live ERP Data Tables"
])

# ----------------------------------------------------
# TAB 1: AI INVENTORY ADVISOR & RISK OVERVIEW
# ----------------------------------------------------
with tab_ai:
    st.subheader("💬 Ask the Local AI Inventory Intelligence Agent")
    sample_questions = [
        "Analyze our current inventory and identify materials that may run out in the next 30 days. Also identify slow-moving and excess stock.",
        "Which critical items have Days of Supply shorter than their supplier lead time, and how much capital is needed to replenish them?",
        "Break down our dead stock and excess inventory trapping working capital, and recommend corrective actions."
    ]
    chosen_q = st.selectbox("Quick Managerial Prompts:", sample_questions, key="sel_sample_q")
    user_q = st.text_area("Natural Language Inventory Query:", value=chosen_q, height=75, key="txt_inv_query")

    if "ai_inv_answer" not in st.session_state or st.button("🚀 Analyze Inventory with Qwen3", type="primary", key="btn_ask_qwen_inv"):
        with st.spinner("Synthesizing inventory risk analysis and working capital recommendations..."):
            st.session_state.ai_inv_answer = InventoryIntelligenceEngine.ask_qwen3_inventory_advisor(user_q, filtered_df)

    st.markdown(st.session_state.ai_inv_answer)

    st.divider()
    st.subheader("🗺️ Inventory Health & Risk Portfolio")
    c_chart1, c_chart2 = st.columns(2)
    with c_chart1:
        status_counts = filtered_df["risk_status"].value_counts().reset_index()
        status_counts.columns = ["Risk Status", "SKU Count"]
        fig_pie = px.pie(
            status_counts,
            names="Risk Status",
            values="SKU Count",
            hole=0.45,
            title="SKU Distribution by Inventory Risk Status"
        )
        st.plotly_chart(fig_pie, use_container_width=True, key="fig_risk_status_pie")

    with c_chart2:
        fig_scatter = px.scatter(
            filtered_df,
            x="forecast_daily_demand",
            y="stock_value_usd",
            size="stock_on_hand",
            color="risk_status",
            hover_name="item_name",
            hover_data=["sku", "days_of_supply_avail", "abc_class", "fsn_class"],
            title="SKU Velocity vs Stock Valuation (Bubble Size = Stock On Hand)",
            labels={"forecast_daily_demand": "Forecasted Daily Demand (Units/Day)", "stock_value_usd": "Inventory Value (USD)"}
        )
        st.plotly_chart(fig_scatter, use_container_width=True, key="fig_velocity_valuation_scatter")

    st.dataframe(
        filtered_df[[
            "sku", "item_name", "abc_class", "fsn_class", "net_available",
            "pending_inbound", "forecast_30d_demand", "days_of_supply_avail",
            "lead_time_days", "risk_status"
        ]].rename(columns={
            "sku": "SKU",
            "item_name": "Item Name",
            "abc_class": "ABC",
            "fsn_class": "FSN Velocity",
            "net_available": "Unreserved Stock",
            "pending_inbound": "Pending POs",
            "forecast_30d_demand": "30d Forecast",
            "days_of_supply_avail": "DOS (Days)",
            "lead_time_days": "Lead Time (d)",
            "risk_status": "Risk Status"
        }),
        use_container_width=True
    )

# ----------------------------------------------------
# TAB 2: 30-DAY DEMAND FORECAST & DEPLETION CURVE
# ----------------------------------------------------
with tab_forecast:
    st.subheader("📈 Historical Consumption (90d) & 30-Day Linear Demand Forecast")
    sku_options = filtered_df["sku"].tolist()
    selected_sku = st.selectbox(
        "Inspect Material SKU:",
        options=sku_options,
        format_func=lambda s: f"{s} — {filtered_df[filtered_df['sku'] == s]['item_name'].values[0]}",
        key="sel_forecast_sku"
    )

    sku_row = filtered_df[filtered_df["sku"] == selected_sku].iloc[0]
    series_df = forecasts_map[selected_sku]

    f1, f2, f3, f4 = st.columns(4)
    f1.metric("90d Avg Daily Usage", f"{sku_row['avg_daily_usage_90d']} /day")
    f2.metric("30d Recent Daily Usage", f"{sku_row['avg_daily_usage_30d']} /day")
    f3.metric("Next 30d Forecasted Demand", f"{sku_row['forecast_30d_demand']} units")
    f4.metric("Dynamic Reorder Point", f"{sku_row['dynamic_rop']} units")

    fig_usage = px.line(
        series_df,
        x="date",
        y="quantity",
        color="type",
        title=f"Daily Consumption & 30-Day Forecast — {sku_row['item_name']} ({selected_sku})",
        labels={"date": "Date", "quantity": "Units Consumed / Forecasted"}
    )
    st.plotly_chart(fig_usage, use_container_width=True, key=f"fig_usage_trend_{selected_sku}")

    # Projected 30-Day Stock Depletion Curve
    future_only = series_df[series_df["type"] == "Forecasted Usage (30d)"].copy().reset_index(drop=True)
    projected_stock = []
    running_stock = float(sku_row["net_available"])
    for idx, f_row in future_only.iterrows():
        running_stock -= float(f_row["quantity"])
        projected_stock.append(round(running_stock, 1))

    future_only["projected_unreserved_stock"] = projected_stock
    fig_deplete = go.Figure()
    fig_deplete.add_trace(go.Scatter(
        x=future_only["date"],
        y=future_only["projected_unreserved_stock"],
        mode="lines+markers",
        name="Projected Unreserved Stock (Without New Orders)",
        line=dict(color="#E74C3C", width=3)
    ))
    fig_deplete.add_hline(y=0, line_dash="dash", line_color="black", annotation_text="Stockout Line (0 Units)")
    fig_deplete.add_hline(y=sku_row["dynamic_rop"], line_dash="dot", line_color="orange", annotation_text=f"Dynamic ROP ({sku_row['dynamic_rop']})")
    fig_deplete.update_layout(
        title=f"Projected 30-Day Inventory Depletion Curve — {selected_sku}",
        xaxis_title="Forecast Date",
        yaxis_title="Projected Stock Balance (Units)"
    )
    st.plotly_chart(fig_deplete, use_container_width=True, key=f"fig_depletion_curve_{selected_sku}")

# ----------------------------------------------------
# TAB 3: SLOW-MOVING, EXCESS & DEAD STOCK
# ----------------------------------------------------
with tab_slow:
    st.subheader("🐢 Slow-Moving, Excess & Dead Stock Working Capital Audit")
    slow_df = filtered_df[filtered_df["risk_status"].str.contains("EXCESS|DEAD")]

    if not slow_df.empty:
        fig_trap = px.bar(
            slow_df,
            x="item_name",
            y="frozen_capital_usd",
            color="risk_status",
            text_auto="$.2s",
            title="Working Capital Trapped in Slow-Moving, Excess & Dead Stock (USD)",
            labels={"item_name": "Material", "frozen_capital_usd": "Frozen Capital (USD)"}
        )
        st.plotly_chart(fig_trap, use_container_width=True, key="fig_frozen_capital_bar")

        st.dataframe(
            slow_df[[
                "sku", "item_name", "warehouse", "stock_on_hand", "max_stock",
                "excess_units", "days_since_last_issue", "fsn_class",
                "frozen_capital_usd", "action_recommendation"
            ]].rename(columns={
                "sku": "SKU",
                "item_name": "Item Name",
                "warehouse": "Warehouse",
                "stock_on_hand": "On Hand",
                "max_stock": "Max Cap",
                "excess_units": "Excess Units",
                "days_since_last_issue": "Days Inactive",
                "fsn_class": "FSN Class",
                "frozen_capital_usd": "Frozen Capital ($)",
                "action_recommendation": "Recommended Action"
            }),
            use_container_width=True
        )
    else:
        st.success("🎉 No slow-moving, excess, or dead stock detected in the selected categories.")

# ----------------------------------------------------
# TAB 4: REPLENISHMENT ACTION PLAN
# ----------------------------------------------------
with tab_reorder:
    st.subheader("🛒 Automated Replenishment & Reorder Recommendations")
    reorder_df = filtered_df[filtered_df["recommended_reorder_qty"] > 0]

    if not reorder_df.empty:
        r1, r2, r3 = st.columns(3)
        r1.metric("SKUs Requiring Reorder", f"{len(reorder_df)} Items")
        r2.metric("Total Units to Order", f"{int(reorder_df['recommended_reorder_qty'].sum()):,} Units")
        r3.metric("Estimated Procurement Spend", f"${reorder_df['reorder_capital_usd'].sum():,.2f}")

        fig_reord = px.bar(
            reorder_df,
            x="sku",
            y=["net_available", "pending_inbound", "recommended_reorder_qty"],
            barmode="stack",
            title="Current Stock + In-Transit POs + Recommended Reorder Volume",
            labels={"value": "Units", "sku": "Material SKU", "variable": "Stock Component"}
        )
        st.plotly_chart(fig_reord, use_container_width=True, key="fig_replenishment_stack")

        st.dataframe(
            reorder_df[[
                "sku", "item_name", "supplier_name", "lead_time_days",
                "net_available", "pending_inbound", "dynamic_rop",
                "recommended_reorder_qty", "reorder_capital_usd", "action_recommendation"
            ]].rename(columns={
                "sku": "SKU",
                "item_name": "Item Name",
                "supplier_name": "Primary Supplier",
                "lead_time_days": "Lead Time (d)",
                "net_available": "Unreserved",
                "pending_inbound": "In-Transit",
                "dynamic_rop": "Dynamic ROP",
                "recommended_reorder_qty": "Order Qty",
                "reorder_capital_usd": "Est. Cost ($)",
                "action_recommendation": "Guidance"
            }),
            use_container_width=True
        )
    else:
        st.success("🟢 All monitored SKUs have sufficient coverage above their Dynamic Reorder Points.")

# ----------------------------------------------------
# TAB 5: LIVE ERP DATABASE TABLES
# ----------------------------------------------------
with tab_db:
    st.subheader("🗄️ Live Relational ERP Inventory Tables")
    items_raw, pos_raw, mov_raw = InventoryIntelligenceEngine.load_tables()
    dt1, dt2, dt3 = st.tabs(["Master Inventory", "Pending Purchase Orders", "90-Day Stock Movements (Latest 200)"])
    with dt1:
        st.dataframe(items_raw, use_container_width=True)
    with dt2:
        st.dataframe(pos_raw, use_container_width=True)
    with dt3:
        st.dataframe(mov_raw.sort_values("tx_date", ascending=False).head(200), use_container_width=True)
```

## Initial Test & Verification Result

- **Local Reasoning Core**: `qwen3:4b` running offline via Ollama.
- **Forecasting Engine**: Scikit-learn `LinearRegression` trained on 90-day zero-filled daily warehouse issues per SKU.
- **Live Verification Output (10 Industrial SKUs Audited)**:
  1. **Critical Stockout Risk 🔴 (2 SKUs)**:
     - `SKU-TI-101` (*Aerospace Titanium Alloy Rods*, Class A, Fast-Moving): 60 unreserved units, 0 pending PO, 30-day forecasted demand = 296 units, **DOS = 6.1 days** vs. 14-day supplier lead time $\to$ Recommended Order: **390 units**.
     - `SKU-HYD-102` (*High-Pressure Hydraulic Seals*, Class B, Fast-Moving): 140 unreserved units, 120 pending PO, 30-day forecasted demand = 645 units, **DOS = 6.5 days** vs. 10-day supplier lead time $\to$ Recommended Order: **540 units**.
  2. **Reorder Soon 🟠 (2 SKUs)**:
     - `SKU-SNS-103` (*Industrial Optical Sensor Pack*, Class A): 115 unreserved + 80 pending PO, 30-day forecast = 259 units, DOS = 13.3 days $\to$ Recommended Order: **165 units**.
     - `SKU-BRG-104` (*Ceramic High-RPM Bearings*, Class A): 260 unreserved, 30-day forecast = 364 units, DOS = 21.4 days $\to$ Recommended Order: **640 units**.
  3. **Healthy / Optimal 🟢 (2 SKUs)**:
     - `SKU-VLV-105` (DOS = 63.6 days) and `SKU-CPL-106` (DOS = 80.1 days) require 0 reorder.
  4. **Slow-Moving & Excess Overstock 🟡 (2 SKUs)**:
     - `SKU-FAS-107` (*Grade-8 Hex Flange Bolts*): 1,400 unreserved units (391.5 days of supply), trapping **$35,700.00** in excess capital.
     - `SKU-GKT-108` (*Specialty Viton Ring Gaskets*): 620 unreserved units against 30-day demand of 2 units, trapping **$20,800.00** in excess capital.
  5. **Non-Moving / Dead Stock ⚫ (2 SKUs)**:
     - `SKU-PLC-109` (*Legacy PLC Control Module v2*): 48 units, 0 usage in 90 days $\to$ **$55,200.00** trapped dead stock.
     - `SKU-DIE-110` (*Obsolete Stamping Die Insert B4*): 32 units, >70 days inactive $\to$ **$24,960.00** trapped dead stock.
  6. **Total Frozen Working Capital Identified**: **$136,660.00**.
  7. **Multi-Sheet Excel Export Verification**: Successfully generated 4-sheet `.xlsx` report in memory (`10,954 bytes`).

## Important Limitations

- Demand forecasting uses a linear regression trend over 90 days; strongly seasonal product lines require SARIMA, Prophet, or Holt-Winters seasonal decomposition models.
- Statistical safety stock assumes deterministic supplier lead times; supply chains experiencing erratic vendor shipping delays should incorporate lead-time variance ($\sigma_L$) into safety stock formulas.
- Data resides in a local SQLite replica; production factory deployments should connect directly to live PostgreSQL/SAP read-replicas via SQLAlchemy.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f027f4a9-42af-48e5-8eeb-88f24673d99b" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0caf0c67-adcb-4932-9363-47be8a5a59d4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8d322db4-c55b-4172-8cbd-9894ef9d4cd5" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3a457125-c036-4a3b-942f-6e3c34ef3f8b" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/5359b517-c08b-44f2-a5b0-81440dac4174" />






