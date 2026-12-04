# 🚀 Day 68 — Build a Local AI-Powered Product Recommendation Engine 🛍️🧠📦

## Objective

Build an autonomous, 100% offline Hybrid Product Recommendation Engine using Python, SQLite3, Pandas, NumPy, Scikit-learn, Plotly, OpenPyXL, Streamlit, and local Ollama (Qwen3) designed for both e-commerce storefronts and B2B ERP sales workflows. By combining log-scaled User-User Collaborative Filtering, TF-IDF Content-Based Filtering, Market Basket Association Mining (Support, Confidence, Lift), and Segment Popularity cold-start fallbacks, the engine recommends high-affinity products for accounts like Customer 102, automatically filters out-of-stock SKUs based on unreserved ERP inventory, evaluates model performance via chronological Leave-Last-Order-Out Top-K backtesting (Precision@K, Recall@K, Hit Rate@K, Catalog Coverage), and uses local Qwen3 strictly to explain verified ranking signals and craft cross-sell sales briefings.

## Technologies Used

- Python
- Streamlit (Interactive Recommendation Workbench, Hybrid Weight Sliders, Similarity Explorer & Excel Export)
- Ollama – Qwen3 (Local AI Sales & Recommendation Explanation Assistant — Grounded Explanations Only)
- SQLite3 (Relational Customers, Products & Multi-Item ERP/E-Commerce Order Database)
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity`)
- Pandas & NumPy (Log1p Interaction Matrix, Min-Max Normalization & Market Basket Mining)
- Pydantic (`RecommendationItem` Schema)
- Plotly Express & Plotly Graph Objects (Signal Decomposition Bar, Market Basket Lift Scatter, Similarity Bars, Top-K Evaluation Charts)
- OpenPyXL (4-Sheet Recommendation Intelligence Excel Workbook)
- Requests (Local Model HTTP Gateway)

## Work Completed

1. **Relational ERP & E-Commerce Customer, Product & Order Database**
   - Engineered a normalized SQLite database (`recommendation_engine.db`) modeling 12 customer accounts (`CUST-101` through `CUST-112`, including featured B2B account `CUST-102` and cold-start account `CUST-112`), 16 industrial & e-commerce products with rich attribute metadata and real-time `stock_on_hand` / `reserved_qty` balances, and multi-item order baskets.
   - Deliberately included an out-of-stock SKU (`SKU-CNC-06`, 8 on hand / 8 reserved = 0 unreserved) and a 0-order account (`CUST-112`) to validate real-world availability filtering and cold-start handling.

2. **Four-Signal Hybrid Recommendation Engine**
   - **Collaborative Filtering**: Builds a $\ln(1 + \text{qty})$ user-item purchase matrix to dampen bulk quantity skew, computes User-User Cosine Similarity to identify nearest peer accounts, and predicts affinity for unpurchased SKUs.
   - **Content-Based Filtering**: Vectorizes `category + sub_category + brand + attributes` via `TfidfVectorizer` and computes purchase-weighted item cosine similarity.
   - **Market Basket Analysis (Frequently Bought Together)**: Mines pairwise order co-occurrences and scores Support, Confidence, and **Lift** ($\text{Confidence}(A \to B) / \text{Support}(B)$) to discover genuine cross-sell bundles.
   - **Segment Popularity & Cold-Start Resolution**: Automatically detects zero-order accounts and ranks segment bestsellers on Day 1.
   - **Real-Time Inventory Guardrail**: Excludes SKUs where `stock_on_hand - reserved_qty <= 0` and surfaces filtered items transparently in the UI.

3. **Chronological Offline Top-K Recommendation Evaluation**
   - Implemented a **Leave-Last-Order-Out Backtest** that holds out each multi-order customer's most recent order as unseen ground truth and benchmarks 5 strategies (`Hybrid Ensemble`, `Collaborative Only`, `Content-Based Only`, `Market Basket Only`, `Segment Popularity Baseline`) across **Precision@3**, **Recall@3**, **Hit Rate@3 (%)**, and **Catalog Coverage (%)**.

4. **Grounded Qwen3 Sales Explanation Assistant & Interactive Dashboard**
   - Built a 5-tab Streamlit console featuring interactive hybrid blending weight sliders, signal decomposition charts, a Market Basket Support-vs-Confidence Lift scatter plot, a Product-to-Product TF-IDF similarity explorer, grounded Qwen3 sales explanations, and a 4-sheet downloadable Excel workbook.

## Workflow

Customer & Product ERP Data → Log1p Interaction Matrix & TF-IDF Feature Engineering → 4 Parallel Engines (Collaborative Filtering, Content-Based TF-IDF, Market Basket Lift, Segment Popularity) → Min-Max Normalization & Weighted Hybrid Ranking → Real-Time Unreserved Inventory Filter → Offline Leave-Last-Order-Out Top-K Evaluation → Grounded Local Qwen3 Explanation → Interactive Streamlit Dashboard & Excel Report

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
import sqlite3
import datetime
import requests
import numpy as np
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import streamlit as st
from itertools import combinations
from typing import Dict, Any, List, Tuple
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "recommendation_engine.db"

st.set_page_config(
    page_title="Day 68 - AI Product Recommendation Engine",
    page_icon="🛍️",
    layout="wide"
)

# ==========================================
# ENTERPRISE CUSTOMER, PRODUCT & ORDER DB
# ==========================================
def init_recsys_db():
    """Initialize and seed realistic ERP sales & e-commerce customers, products, and multi-item order baskets."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS customers (
        customer_id VARCHAR(30) PRIMARY KEY,
        customer_name VARCHAR(120) NOT NULL,
        segment VARCHAR(50) NOT NULL,
        channel VARCHAR(30) NOT NULL,
        region VARCHAR(40) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS products (
        sku VARCHAR(30) PRIMARY KEY,
        product_name VARCHAR(120) NOT NULL,
        category VARCHAR(50) NOT NULL,
        sub_category VARCHAR(50) NOT NULL,
        brand VARCHAR(50) NOT NULL,
        attributes TEXT NOT NULL,
        unit_price DECIMAL(10,2) NOT NULL,
        stock_on_hand INT NOT NULL,
        reserved_qty INT NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS order_transactions (
        tx_id INTEGER PRIMARY KEY AUTOINCREMENT,
        order_id VARCHAR(30) NOT NULL,
        customer_id VARCHAR(30) NOT NULL,
        sku VARCHAR(30) NOT NULL,
        quantity INT NOT NULL,
        order_date DATE NOT NULL
    );
    """)

    cur.execute("SELECT COUNT(*) FROM customers;")
    if cur.fetchone()[0] == 0:
        customers_seed = [
            ("CUST-101", "AeroPrecision Machining",    "Enterprise Manufacturing", "ERP B2B",    "North America"),
            ("CUST-102", "Apex Industrial Solutions",  "Enterprise Manufacturing", "ERP B2B",    "North America"),
            ("CUST-103", "Titan CNC Fabricators",      "Enterprise Manufacturing", "ERP B2B",    "Europe"),
            ("CUST-104", "Vanguard Metalworks",        "Enterprise Manufacturing", "ERP B2B",    "North America"),
            ("CUST-105", "Nova Robotics Automation",   "Precision Robotics",       "E-Commerce", "North America"),
            ("CUST-106", "Kinetix Servo Systems",      "Precision Robotics",       "E-Commerce", "Asia-Pacific"),
            ("CUST-107", "Helios Mechatronics Lab",    "Precision Robotics",       "ERP B2B",    "Europe"),
            ("CUST-108", "Delta Plant Maintenance",    "MRO & Hydraulics",         "ERP B2B",    "North America"),
            ("CUST-109", "Summit Heavy Press Corp",    "MRO & Hydraulics",         "ERP B2B",    "Europe"),
            ("CUST-110", "Orion Fluid Dynamics",       "MRO & Hydraulics",         "E-Commerce", "North America"),
            ("CUST-111", "Prime Tooling Supply",       "Enterprise Manufacturing", "E-Commerce", "Asia-Pacific"),
            ("CUST-112", "NewTech Cold-Start Account", "Enterprise Manufacturing", "E-Commerce", "North America")
        ]
        cur.executemany("INSERT INTO customers VALUES (?, ?, ?, ?, ?);", customers_seed)

        # 16 Industrial & E-Commerce Products (1 SKU intentionally out of stock for availability filtering!)
        products_seed = [
            ("SKU-CNC-01", "Carbide 5-Flute End Mill Set",       "CNC Machining", "Cutting Tools",   "SandvikPro",  "carbide milling cnc steel titanium high-speed cutting tool",     185.00, 140, 20),
            ("SKU-CNC-02", "Synthetic CNC Machining Coolant 20L","CNC Machining", "Fluids",          "LubriTech",   "cnc coolant cutting fluid synthetic milling thermal lubrication", 110.00, 220, 30),
            ("SKU-CNC-03", "ER32 Precision Collet Chuck Kit",    "CNC Machining", "Tool Holding",    "SandvikPro",  "collet chuck cnc spindle milling tool holder precision",         240.00,  75, 10),
            ("SKU-CNC-04", "Digital Spindle Vibration Sensor",   "CNC Machining", "Diagnostics",     "VibraSense",  "vibration sensor cnc spindle predictive monitoring iot",         320.00,  45,  5),
            ("SKU-CNC-05", "Cobalt Twist Drill Master Pack",     "CNC Machining", "Cutting Tools",   "SandvikPro",  "cobalt drill bit cnc metal cutting machining high-speed",        145.00,  90, 15),
            ("SKU-CNC-06", "Ceramic High-RPM Spindle Bearings",  "CNC Machining", "Spindle Parts",   "NipponBear",  "ceramic bearing spindle cnc high-rpm replacement maintenance",   290.00,   8,  8),  # 0 UNRESERVED (OUT OF STOCK!)
            ("SKU-ROB-01", "Brushless AC Servo Motor 750W",      "Robotics",      "Actuators",       "KinetixPro",  "servo motor brushless actuator robotics automation motion",      480.00,  60, 10),
            ("SKU-ROB-02", "Optical Rotary Encoder 20-Bit",      "Robotics",      "Feedback Sensors","OptoTech",    "optical encoder rotary sensor servo robotics precision feedback",195.00,  85, 10),
            ("SKU-ROB-03", "Shielded Servo Power Cable 10m",     "Robotics",      "Cabling",         "KinetixPro",  "shielded cable servo motor power robotics automation industrial", 68.00, 310, 40),
            ("SKU-ROB-04", "Industrial PLC Motion Controller",   "Robotics",      "Controllers",     "AutoCore",    "plc controller motion robotics servo ethernet automation",       690.00,  35,  5),
            ("SKU-ROB-05", "Planetary Gearbox 10:1 Reducer",     "Robotics",      "Transmission",    "KinetixPro",  "planetary gearbox reducer torque servo motor robotics",          340.00,  50,  8),
            ("SKU-HYD-01", "High-Pressure Hydraulic Pump 200Bar","Hydraulics",    "Pumps",           "ApexHydro",   "hydraulic pump high-pressure heavy press fluid power",           820.00,  30,  5),
            ("SKU-HYD-02", "Viton Hydraulic Seal Repair Kit",    "Hydraulics",    "Seals & Gaskets", "ApexHydro",   "viton seal gasket hydraulic pump press maintenance repair",       75.00, 190, 20),
            ("SKU-HYD-03", "ISO VG 46 Hydraulic Oil Drum 20L",   "Hydraulics",    "Fluids",          "LubriTech",   "hydraulic oil fluid vg46 lubrication pump press thermal",         95.00, 160, 25),
            ("SKU-HYD-04", "Digital Hydraulic Pressure Gauge",   "Hydraulics",    "Diagnostics",     "VibraSense",  "pressure gauge digital hydraulic bar sensor diagnostics",        135.00,  70, 10),
            ("SKU-MRO-01", "Laser Shaft Alignment Kit",          "MRO Tools",     "Diagnostics",     "VibraSense",  "laser alignment shaft spindle motor maintenance preventive",     540.00,  22,  2)
        ]
        cur.executemany("INSERT INTO products VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?);", products_seed)

        # Deterministic, rich multi-item order baskets (CUST-112 stays empty for Cold-Start demonstration)
        # Note: CUST-102 intentionally bought CNC-01, CNC-02, CNC-05, HYD-04 so peers recommend CNC-03, CNC-04, MRO-01 (and filter out-of-stock CNC-06!)
        orders_seed = [
            # Customer 102 (Featured Scenario Account)
            ("ORD-2001", "CUST-102", "SKU-CNC-01", 6,  "2026-08-12"),
            ("ORD-2001", "CUST-102", "SKU-CNC-02", 4,  "2026-08-12"),
            ("ORD-2002", "CUST-102", "SKU-CNC-01", 4,  "2026-09-18"),
            ("ORD-2002", "CUST-102", "SKU-CNC-05", 5,  "2026-09-18"),
            ("ORD-2003", "CUST-102", "SKU-CNC-02", 6,  "2026-10-25"),
            ("ORD-2003", "CUST-102", "SKU-HYD-04", 2,  "2026-10-25"),
            # Peer Enterprise Manufacturing Accounts (Strong Co-Purchase Bundles)
            ("ORD-2004", "CUST-101", "SKU-CNC-01", 8,  "2026-07-10"),
            ("ORD-2004", "CUST-101", "SKU-CNC-02", 5,  "2026-07-10"),
            ("ORD-2004", "CUST-101", "SKU-CNC-03", 3,  "2026-07-10"),
            ("ORD-2005", "CUST-101", "SKU-CNC-03", 2,  "2026-09-02"),
            ("ORD-2005", "CUST-101", "SKU-CNC-04", 2,  "2026-09-02"),
            ("ORD-2005", "CUST-101", "SKU-CNC-06", 4,  "2026-09-02"),
            ("ORD-2006", "CUST-101", "SKU-CNC-01", 5,  "2026-11-01"),
            ("ORD-2006", "CUST-101", "SKU-MRO-01", 1,  "2026-11-01"),

            ("ORD-2007", "CUST-103", "SKU-CNC-01", 10, "2026-07-22"),
            ("ORD-2007", "CUST-103", "SKU-CNC-02", 8,  "2026-07-22"),
            ("ORD-2007", "CUST-103", "SKU-CNC-03", 4,  "2026-07-22"),
            ("ORD-2008", "CUST-103", "SKU-CNC-05", 6,  "2026-09-14"),
            ("ORD-2008", "CUST-103", "SKU-CNC-04", 3,  "2026-09-14"),
            ("ORD-2009", "CUST-103", "SKU-CNC-02", 6,  "2026-11-05"),
            ("ORD-2009", "CUST-103", "SKU-MRO-01", 2,  "2026-11-05"),

            ("ORD-2010", "CUST-104", "SKU-CNC-01", 5,  "2026-08-03"),
            ("ORD-2010", "CUST-104", "SKU-CNC-03", 3,  "2026-08-03"),
            ("ORD-2010", "CUST-104", "SKU-CNC-05", 4,  "2026-08-03"),
            ("ORD-2011", "CUST-104", "SKU-CNC-02", 5,  "2026-10-08"),
            ("ORD-2011", "CUST-104", "SKU-CNC-04", 2,  "2026-10-08"),
            ("ORD-2011", "CUST-104", "SKU-CNC-06", 2,  "2026-10-08"),

            ("ORD-2012", "CUST-111", "SKU-CNC-01", 4,  "2026-08-19"),
            ("ORD-2012", "CUST-111", "SKU-CNC-02", 3,  "2026-08-19"),
            ("ORD-2012", "CUST-111", "SKU-CNC-03", 2,  "2026-08-19"),
            ("ORD-2013", "CUST-111", "SKU-CNC-05", 3,  "2026-10-28"),
            ("ORD-2013", "CUST-111", "SKU-MRO-01", 1,  "2026-10-28"),

            # Precision Robotics Accounts
            ("ORD-2014", "CUST-105", "SKU-ROB-01", 4,  "2026-07-15"),
            ("ORD-2014", "CUST-105", "SKU-ROB-02", 4,  "2026-07-15"),
            ("ORD-2014", "CUST-105", "SKU-ROB-03", 8,  "2026-07-15"),
            ("ORD-2015", "CUST-105", "SKU-ROB-04", 2,  "2026-09-21"),
            ("ORD-2015", "CUST-105", "SKU-ROB-05", 4,  "2026-09-21"),
            ("ORD-2016", "CUST-105", "SKU-CNC-04", 2,  "2026-11-11"),

            ("ORD-2017", "CUST-106", "SKU-ROB-01", 6,  "2026-08-05"),
            ("ORD-2017", "CUST-106", "SKU-ROB-02", 6,  "2026-08-05"),
            ("ORD-2017", "CUST-106", "SKU-ROB-03", 10, "2026-08-05"),
            ("ORD-2018", "CUST-106", "SKU-ROB-05", 6,  "2026-10-12"),
            ("ORD-2018", "CUST-106", "SKU-ROB-04", 3,  "2026-10-12"),

            ("ORD-2019", "CUST-107", "SKU-ROB-01", 3,  "2026-08-29"),
            ("ORD-2019", "CUST-107", "SKU-ROB-03", 6,  "2026-08-29"),
            ("ORD-2020", "CUST-107", "SKU-ROB-02", 3,  "2026-10-30"),
            ("ORD-2020", "CUST-107", "SKU-ROB-04", 1,  "2026-10-30"),

            # MRO & Hydraulics Accounts
            ("ORD-2021", "CUST-108", "SKU-HYD-01", 2,  "2026-07-25"),
            ("ORD-2021", "CUST-108", "SKU-HYD-02", 8,  "2026-07-25"),
            ("ORD-2021", "CUST-108", "SKU-HYD-03", 6,  "2026-07-25"),
            ("ORD-2022", "CUST-108", "SKU-HYD-04", 3,  "2026-10-03"),
            ("ORD-2022", "CUST-108", "SKU-MRO-01", 1,  "2026-10-03"),

            ("ORD-2023", "CUST-109", "SKU-HYD-01", 3,  "2026-08-14"),
            ("ORD-2023", "CUST-109", "SKU-HYD-02", 10, "2026-08-14"),
            ("ORD-2023", "CUST-109", "SKU-HYD-03", 8,  "2026-08-14"),
            ("ORD-2024", "CUST-109", "SKU-HYD-04", 4,  "2026-10-19"),
            ("ORD-2024", "CUST-109", "SKU-CNC-02", 4,  "2026-10-19"),

            ("ORD-2025", "CUST-110", "SKU-HYD-01", 1,  "2026-09-09"),
            ("ORD-2025", "CUST-110", "SKU-HYD-02", 5,  "2026-09-09"),
            ("ORD-2025", "CUST-110", "SKU-HYD-03", 5,  "2026-09-09"),
            ("ORD-2026", "CUST-110", "SKU-HYD-04", 2,  "2026-11-08"),
            ("ORD-2026", "CUST-110", "SKU-MRO-01", 1,  "2026-11-08")
        ]
        cur.executemany(
            "INSERT INTO order_transactions (order_id, customer_id, sku, quantity, order_date) VALUES (?, ?, ?, ?, ?);",
            orders_seed
        )
        conn.commit()

    conn.close()

init_recsys_db()

# ==========================================
# PYDANTIC CONTRACTS
# ==========================================
class RecommendationItem(BaseModel):
    rank: int
    sku: str
    product_name: str
    category: str
    unit_price: float
    unreserved_stock: int
    in_stock: bool
    cf_score: float
    cb_score: float
    mba_score: float
    pop_score: float
    hybrid_score: float
    primary_driver: str
    reason_summary: str

# ==========================================
# HYBRID PRODUCT RECOMMENDATION ENGINE
# ==========================================
class ProductRecommendationEngine:
    """Combines Collaborative Filtering, Content-Based TF-IDF Similarity, Market Basket Lift, and Segment Popularity."""

    def __init__(self, customers_df: pd.DataFrame, products_df: pd.DataFrame, tx_df: pd.DataFrame):
        self.customers_df = customers_df.copy()
        self.products_df = products_df.copy()
        self.products_df["unreserved_stock"] = np.maximum(
            0, self.products_df["stock_on_hand"] - self.products_df["reserved_qty"]
        )
        self.tx_df = tx_df.copy()

        self.all_skus = self.products_df["sku"].tolist()
        self.sku_to_idx = {s: i for i, s in enumerate(self.all_skus)}

        # 1. Precompute Content-Based TF-IDF Matrix
        corpus = (
            self.products_df["category"] + " " +
            self.products_df["sub_category"] + " " +
            self.products_df["brand"] + " " +
            self.products_df["attributes"]
        )
        self.tfidf = TfidfVectorizer(stop_words="english")
        self.tfidf_matrix = self.tfidf.fit_transform(corpus)
        self.item_content_sim = cosine_similarity(self.tfidf_matrix)

        # 2. Precompute Log-Scaled User-Item Interaction Matrix for Collaborative Filtering
        self.interaction_df = self._build_interaction_matrix(self.tx_df)

        # 3. Precompute Market Basket Association Rules (Support, Confidence, Lift)
        self.mba_df = self._mine_market_basket_rules(self.tx_df)

    def _build_interaction_matrix(self, tx_df: pd.DataFrame) -> pd.DataFrame:
        cust_ids = self.customers_df["customer_id"].tolist()
        mat = pd.DataFrame(0.0, index=cust_ids, columns=self.all_skus)
        if not tx_df.empty:
            grouped = tx_df.groupby(["customer_id", "sku"])["quantity"].sum()
            for (cid, sku), qty in grouped.items():
                if cid in mat.index and sku in mat.columns:
                    # Log1p scaling dampens bulk fastener skew vs high-value machines
                    mat.loc[cid, sku] = float(np.log1p(qty))
        return mat

    @staticmethod
    def _mine_market_basket_rules(tx_df: pd.DataFrame) -> pd.DataFrame:
        """Compute pairwise Market Basket Support, Confidence, and Lift across multi-item orders."""
        if tx_df.empty:
            return pd.DataFrame(columns=["antecedent", "consequent", "co_orders", "support", "confidence", "lift"])

        baskets = tx_df.groupby("order_id")["sku"].apply(lambda s: sorted(set(s))).tolist()
        total_orders = len(baskets)
        if total_orders == 0:
            return pd.DataFrame(columns=["antecedent", "consequent", "co_orders", "support", "confidence", "lift"])

        item_counts: Dict[str, int] = {}
        pair_counts: Dict[Tuple[str, str], int] = {}
        for basket in baskets:
            for item in basket:
                item_counts[item] = item_counts.get(item, 0) + 1
            for a, b in combinations(basket, 2):
                pair_counts[(a, b)] = pair_counts.get((a, b), 0) + 1
                pair_counts[(b, a)] = pair_counts.get((b, a), 0) + 1

        rules = []
        for (a, b), co in pair_counts.items():
            sup_ab = co / total_orders
            sup_a = item_counts[a] / total_orders
            sup_b = item_counts[b] / total_orders
            conf = co / item_counts[a]
            lift = conf / sup_b if sup_b > 0 else 0.0
            rules.append({
                "antecedent": a,
                "consequent": b,
                "co_orders": co,
                "support": round(sup_ab, 3),
                "confidence": round(conf, 3),
                "lift": round(lift, 2)
            })
        if not rules:
            return pd.DataFrame(columns=["antecedent", "consequent", "co_orders", "support", "confidence", "lift"])
        return pd.DataFrame(rules).sort_values(["lift", "confidence", "co_orders"], ascending=False).reset_index(drop=True)

    @staticmethod
    def _minmax(arr: np.ndarray) -> np.ndarray:
        mx = float(np.max(arr)) if len(arr) > 0 else 0.0
        mn = float(np.min(arr)) if len(arr) > 0 else 0.0
        if mx - mn < 1e-9:
            return np.zeros_like(arr, dtype=float)
        return (arr - mn) / (mx - mn)

    def get_similar_products(self, sku: str, top_n: int = 5) -> pd.DataFrame:
        """Return most content-similar products to a reference SKU using TF-IDF cosine similarity."""
        idx = self.sku_to_idx[sku]
        sims = self.item_content_sim[idx]
        rows = []
        for j, score in enumerate(sims):
            if j == idx:
                continue
            p = self.products_df.iloc[j]
            rows.append({
                "sku": p["sku"],
                "product_name": p["product_name"],
                "category": p["category"],
                "brand": p["brand"],
                "unit_price": float(p["unit_price"]),
                "unreserved_stock": int(p["unreserved_stock"]),
                "cosine_similarity": round(float(score), 3)
            })
        return pd.DataFrame(rows).sort_values("cosine_similarity", ascending=False).head(top_n).reset_index(drop=True)

    def recommend_for_customer(
        self,
        customer_id: str,
        top_k: int = 5,
        weights: Tuple[float, float, float, float] = (0.40, 0.30, 0.20, 0.10),
        in_stock_only: bool = True,
        exclude_purchased: bool = True
    ) -> Tuple[pd.DataFrame, Dict[str, Any]]:
        """Generate ranked Hybrid recommendations with component-level explainability."""
        w_cf, w_cb, w_mba, w_pop = weights
        cust_row = self.customers_df[self.customers_df["customer_id"] == customer_id].iloc[0]
        segment = cust_row["segment"]

        user_vec = self.interaction_df.loc[customer_id].values
        purchased_mask = user_vec > 0
        purchased_skus = [self.all_skus[i] for i, m in enumerate(purchased_mask) if m]
        is_cold_start = len(purchased_skus) == 0

        # 1. Collaborative Filtering Score (User-User Cosine Similarity)
        all_mat = self.interaction_df.values
        u_idx = self.interaction_df.index.get_loc(customer_id)
        if not is_cold_start:
            user_sims = cosine_similarity(user_vec.reshape(1, -1), all_mat)[0]
            user_sims[u_idx] = 0.0  # Exclude self
            top_peer_indices = np.argsort(user_sims)[::-1][:4]
            peer_names = [
                f"{self.customers_df.iloc[p]['customer_id']} ({user_sims[p]:.2f})"
                for p in top_peer_indices if user_sims[p] > 0.05
            ]
            cf_raw = user_sims @ all_mat
        else:
            peer_names = []
            cf_raw = np.zeros(len(self.all_skus), dtype=float)

        # 2. Content-Based Filtering Score (Weighted Average Product Similarity)
        if not is_cold_start:
            cb_raw = (user_vec @ self.item_content_sim) / (float(np.sum(user_vec)) + 1e-9)
        else:
            cb_raw = np.zeros(len(self.all_skus), dtype=float)

        # 3. Market Basket Cross-Sell Score (Max Lift * Confidence from customer's purchased SKUs)
        mba_raw = np.zeros(len(self.all_skus), dtype=float)
        mba_trigger_map: Dict[str, str] = {}
        if not is_cold_start and not self.mba_df.empty:
            sub_rules = self.mba_df[self.mba_df["antecedent"].isin(purchased_skus)]
            for _, r in sub_rules.iterrows():
                c_idx = self.sku_to_idx[r["consequent"]]
                score = float(r["lift"] * r["confidence"])
                if score > mba_raw[c_idx]:
                    mba_raw[c_idx] = score
                    mba_trigger_map[r["consequent"]] = f"Bought with {r['antecedent']} (Lift {r['lift']}x)"

        # 4. Segment Popularity Score (Resolves Cold-Start gracefully!)
        seg_custs = self.customers_df[self.customers_df["segment"] == segment]["customer_id"].tolist()
        seg_tx = self.tx_df[self.tx_df["customer_id"].isin(seg_custs)]
        pop_raw = np.zeros(len(self.all_skus), dtype=float)
        if not seg_tx.empty:
            pop_counts = seg_tx.groupby("sku")["order_id"].nunique()
            for sku, cnt in pop_counts.items():
                pop_raw[self.sku_to_idx[sku]] = float(cnt)

        # Normalize scores to [0, 1]
        cf_norm = self._minmax(cf_raw)
        cb_norm = self._minmax(cb_raw)
        mba_norm = self._minmax(mba_raw)
        pop_norm = self._minmax(pop_raw)

        # Cold-start automatic weight shift to Segment Popularity
        if is_cold_start:
            hybrid_scores = pop_norm
        else:
            hybrid_scores = (w_cf * cf_norm) + (w_cb * cb_norm) + (w_mba * mba_norm) + (w_pop * pop_norm)

        candidates: List[Dict[str, Any]] = []
        filtered_out_of_stock: List[str] = []

        for i, sku in enumerate(self.all_skus):
            if exclude_purchased and purchased_mask[i]:
                continue
            prod = self.products_df.iloc[i]
            avail = int(prod["unreserved_stock"])
            in_stock = avail > 0

            if in_stock_only and not in_stock:
                if hybrid_scores[i] > 0.15:
                    filtered_out_of_stock.append(f"{sku} ({prod['product_name']})")
                continue

            # Determine dominant explainability driver
            if is_cold_start:
                driver = "Segment Popularity (Cold-Start)"
                reason = f"Top bestseller across the '{segment}' customer segment."
            else:
                comp_map = {
                    "Collaborative Peers": w_cf * cf_norm[i],
                    "Content Similarity": w_cb * cb_norm[i],
                    "Bought-Together Bundle": w_mba * mba_norm[i],
                    "Segment Popularity": w_pop * pop_norm[i]
                }
                driver = max(comp_map, key=comp_map.get)
                if driver == "Bought-Together Bundle" and sku in mba_trigger_map:
                    reason = mba_trigger_map[sku]
                elif driver == "Collaborative Peers":
                    reason = f"Frequently purchased by similar accounts ({', '.join(peer_names[:2])})."
                elif driver == "Content Similarity":
                    reason = f"Strong attribute match ({prod['category']} / {prod['brand']}) with past purchases."
                else:
                    reason = f"High adoption rate in the '{segment}' segment."

            candidates.append({
                "sku": sku,
                "product_name": prod["product_name"],
                "category": prod["category"],
                "unit_price": float(prod["unit_price"]),
                "unreserved_stock": avail,
                "in_stock": in_stock,
                "cf_score": round(float(cf_norm[i] * 100), 1),
                "cb_score": round(float(cb_norm[i] * 100), 1),
                "mba_score": round(float(mba_norm[i] * 100), 1),
                "pop_score": round(float(pop_norm[i] * 100), 1),
                "hybrid_score": round(float(hybrid_scores[i] * 100), 1),
                "primary_driver": driver,
                "reason_summary": reason
            })

        ranked_df = pd.DataFrame(candidates).sort_values("hybrid_score", ascending=False).head(top_k).reset_index(drop=True)
        ranked_df.insert(0, "rank", np.arange(1, len(ranked_df) + 1))

        meta = {
            "customer_id": customer_id,
            "customer_name": cust_row["customer_name"],
            "segment": segment,
            "channel": cust_row["channel"],
            "purchased_skus": purchased_skus,
            "is_cold_start": is_cold_start,
            "nearest_peers": peer_names,
            "filtered_out_of_stock": filtered_out_of_stock
        }
        return ranked_df, meta

    @classmethod
    def evaluate_offline_top_k(cls, customers_df: pd.DataFrame, products_df: pd.DataFrame, tx_df: pd.DataFrame, k: int = 3) -> pd.DataFrame:
        """Chronological Leave-Last-Order-Out Backtest measuring Precision@K, Recall@K, Hit Rate@K, and Coverage."""
        # Identify each customer's latest order_id as unseen holdout ground truth
        latest_orders = tx_df.sort_values("order_date").groupby("customer_id")["order_id"].last().to_dict()
        train_rows, test_map = [], {}
        for cid, last_oid in latest_orders.items():
            cust_tx = tx_df[tx_df["customer_id"] == cid]
            if cust_tx["order_id"].nunique() < 2:
                train_rows.append(cust_tx)
                continue
            train_part = cust_tx[cust_tx["order_id"] != last_oid]
            test_part = cust_tx[cust_tx["order_id"] == last_oid]
            # Only evaluate unseen new items bought in the latest order
            seen = set(train_part["sku"].tolist())
            unseen_gt = set(test_part["sku"].tolist()) - seen
            train_rows.append(train_part)
            if unseen_gt:
                test_map[cid] = unseen_gt

        train_df = pd.concat(train_rows, ignore_index=True)
        eval_engine = cls(customers_df, products_df, train_df)

        strategies = {
            "Hybrid Ensemble (CF+CB+MBA+Pop)": (0.40, 0.30, 0.20, 0.10),
            "Collaborative Filtering Only":    (1.00, 0.00, 0.00, 0.00),
            "Content-Based TF-IDF Only":       (0.00, 1.00, 0.00, 0.00),
            "Market Basket (MBA) Only":        (0.00, 0.00, 1.00, 0.00),
            "Segment Popularity Baseline":     (0.00, 0.00, 0.00, 1.00)
        }

        results = []
        total_catalog = len(products_df)
        for name, w in strategies.items():
            precs, recs, hits = [], [], []
            recommended_universe = set()
            for cid, gt_set in test_map.items():
                rec_df, _ = eval_engine.recommend_for_customer(
                    cid, top_k=k, weights=w, in_stock_only=False, exclude_purchased=True
                )
                pred_skus = set(rec_df["sku"].tolist())
                recommended_universe.update(pred_skus)
                overlap = len(pred_skus & gt_set)
                precs.append(overlap / k)
                recs.append(overlap / len(gt_set))
                hits.append(1.0 if overlap > 0 else 0.0)

            results.append({
                "Strategy": name,
                f"Precision@{k}": round(float(np.mean(precs)), 3),
                f"Recall@{k}": round(float(np.mean(recs)), 3),
                f"Hit Rate@{k} (%)": round(float(np.mean(hits) * 100), 1),
                "Catalog Coverage (%)": round(len(recommended_universe) / total_catalog * 100, 1),
                "Evaluated Accounts": len(test_map)
            })

        return pd.DataFrame(results).sort_values([f"Hit Rate@{k} (%)", f"Recall@{k}"], ascending=False).reset_index(drop=True)

    @staticmethod
    def build_excel_report(rec_df: pd.DataFrame, mba_df: pd.DataFrame, eval_df: pd.DataFrame, meta: Dict[str, Any]) -> bytes:
        """Export multi-sheet recommendation intelligence workbook."""
        buf = io.BytesIO()
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            pd.DataFrame([
                {"Field": "Customer ID", "Value": meta["customer_id"]},
                {"Field": "Customer Name", "Value": meta["customer_name"]},
                {"Field": "Segment", "Value": meta["segment"]},
                {"Field": "Cold-Start Account", "Value": meta["is_cold_start"]},
                {"Field": "Past Purchased SKUs", "Value": ", ".join(meta["purchased_skus"]) or "None"},
                {"Field": "Nearest Peer Customers", "Value": ", ".join(meta["nearest_peers"]) or "N/A"},
                {"Field": "Filtered Out-of-Stock Items", "Value": ", ".join(meta["filtered_out_of_stock"]) or "None"}
            ]).to_excel(writer, sheet_name="Customer Profile", index=False)
            rec_df.to_excel(writer, sheet_name="Top Recommendations", index=False)
            mba_df.head(30).to_excel(writer, sheet_name="Bought-Together Rules", index=False)
            eval_df.to_excel(writer, sheet_name="Offline Evaluation", index=False)
        return buf.getvalue()

    @staticmethod
    def ask_qwen3_sales_advisor(question: str, rec_df: pd.DataFrame, meta: Dict[str, Any], mba_df: pd.DataFrame) -> str:
        """Use local Qwen3 strictly to explain verified hybrid recommendation scores and craft a tailored sales pitch."""
        rec_lines = "\n".join([
            f"#{r['rank']} {r['sku']} ({r['product_name']}): Hybrid={r['hybrid_score']}/100 | "
            f"CF={r['cf_score']}, CB={r['cb_score']}, MBA={r['mba_score']}, Pop={r['pop_score']} | "
            f"Price=${r['unit_price']:.2f}, Stock={r['unreserved_stock']} | Driver={r['primary_driver']} ({r['reason_summary']})"
            for _, r in rec_df.iterrows()
        ])

        rel_mba = mba_df[mba_df["antecedent"].isin(meta["purchased_skus"])].head(5)
        mba_lines = "\n".join([
            f"- {r['antecedent']} -> {r['consequent']}: Confidence={r['confidence']*100:.0f}%, Lift={r['lift']}x ({r['co_orders']} shared orders)"
            for _, r in rel_mba.iterrows()
        ]) if not rel_mba.empty else "- No prior purchase pairs (Cold-start or single-item history)."

        context = f"""
Customer: {meta['customer_id']} — {meta['customer_name']} | Segment: {meta['segment']} | Channel: {meta['channel']}
Cold-Start Status: {meta['is_cold_start']}
Previously Purchased SKUs: {', '.join(meta['purchased_skus']) if meta['purchased_skus'] else 'None'}
Nearest Peer Customers (Cosine Similarity): {', '.join(meta['nearest_peers']) if meta['nearest_peers'] else 'N/A'}
Inventory Guardrail (Excluded Out-of-Stock): {', '.join(meta['filtered_out_of_stock']) if meta['filtered_out_of_stock'] else 'None'}

Verified Top Ranked Recommendations:
{rec_lines}

Top Frequently Bought-Together Association Rules:
{mba_lines}
"""

        system_prompt = (
            "You are a Principal B2B Sales Strategy & Recommendation Systems Advisor. "
            "Explain the personalized product recommendations strictly using the verified scores, Lift metrics, "
            "and inventory figures provided. Highlight why the top 3 items fit the customer, mention any out-of-stock "
            "items safely filtered out, and provide a concise cross-sell sales pitch."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Sales Manager Query:\n{question}\n\nVerified Recommendation Telemetry:\n{context}"}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            top_bullets = "\n".join([
                f"- **#{r['rank']} `{r['sku']}` — {r['product_name']}** (Hybrid Score: **{r['hybrid_score']}/100**, Price: **${r['unit_price']:.2f}**, Unreserved Stock: **{r['unreserved_stock']}**): "
                f"Primary Driver: *{r['primary_driver']}* — {r['reason_summary']}"
                for _, r in rec_df.head(3).iterrows()
            ])
            oos_note = (
                f"\n\n**🛡️ Inventory Availability Guardrail:** Excluded **{', '.join(meta['filtered_out_of_stock'])}** "
                f"(0 unreserved units) so the sales team never quotes out-of-stock parts."
                if meta["filtered_out_of_stock"] else ""
            )
            return f"""### 🛍️ Personalized Sales & Cross-Sell Briefing — `{meta['customer_id']}` ({meta['customer_name']})

**1. Customer Profile & Behavior:**
- **Segment:** `{meta['segment']}` ({meta['channel']}) | **Previously Purchased:** {', '.join(meta['purchased_skus']) if meta['purchased_skus'] else 'Cold-Start Account (0 prior orders)'}
- **Closest Peer Accounts:** {', '.join(meta['nearest_peers']) if meta['nearest_peers'] else 'Using Segment Popularity Cold-Start Fallback'}

**2. Top Recommended Products (Hybrid Ranking):**
{top_bullets}

**3. Frequently Bought-Together Cross-Sell Signals:**
{mba_lines}{oos_note}"""

# ==========================================
# STREAMLIT RECOMMENDATION CONSOLE
# ==========================================
st.title("🛍️ Day 68 — Local AI-Powered Product Recommendation Engine 🧠📦")
st.caption("Hybrid Collaborative + Content-Based TF-IDF + Market Basket Lift • Inventory-Aware Filtering • Cold-Start Resolution • Offline Precision@K Backtesting")

conn = sqlite3.connect(DB_PATH)
customers_df = pd.read_sql_query("SELECT * FROM customers;", conn)
products_df = pd.read_sql_query("SELECT * FROM products;", conn)
tx_df = pd.read_sql_query("SELECT * FROM order_transactions;", conn)
conn.close()

engine = ProductRecommendationEngine(customers_df, products_df, tx_df)

with st.sidebar:
    st.header("⚙️ Recommendation Engine Controls")
    st.text_input("AI Explanation Core", value=f"{MODEL_NAME} (Ollama — Grounded)", disabled=True)

    st.divider()
    st.subheader("👤 Target Customer Selection")
    cust_ids = customers_df["customer_id"].tolist()
    default_idx = cust_ids.index("CUST-102") if "CUST-102" in cust_ids else 0
    selected_cust = st.selectbox(
        "Select Customer Account:",
        options=cust_ids,
        index=default_idx,
        format_func=lambda c: f"{c} — {customers_df[customers_df['customer_id']==c]['customer_name'].values[0]}",
        key="sel_cust_rec"
    )
    top_k = st.slider("Top-K Recommendations:", min_value=3, max_value=8, value=5, key="sld_top_k")
    in_stock_only = st.checkbox("Enforce Inventory Availability Guardrail (Unreserved Stock > 0)", value=True, key="chk_instock")

    st.divider()
    st.subheader("⚖️ Hybrid Blending Weights")
    w_cf = st.slider("Collaborative Filtering (Peers)", 0.0, 1.0, 0.40, 0.05, key="w_cf")
    w_cb = st.slider("Content-Based (TF-IDF Attributes)", 0.0, 1.0, 0.30, 0.05, key="w_cb")
    w_mba = st.slider("Market Basket (Bought-Together Lift)", 0.0, 1.0, 0.20, 0.05, key="w_mba")
    w_pop = st.slider("Segment Popularity", 0.0, 1.0, 0.10, 0.05, key="w_pop")
    w_sum = (w_cf + w_cb + w_mba + w_pop) or 1.0
    norm_weights = (w_cf / w_sum, w_cb / w_sum, w_mba / w_sum, w_pop / w_sum)

# Run Hybrid Recommendation + Offline Evaluation
rec_df, meta = engine.recommend_for_customer(selected_cust, top_k=top_k, weights=norm_weights, in_stock_only=in_stock_only)
eval_df = ProductRecommendationEngine.evaluate_offline_top_k(customers_df, products_df, tx_df, k=3)

with st.sidebar:
    st.divider()
    xl_bytes = ProductRecommendationEngine.build_excel_report(rec_df, engine.mba_df, eval_df, meta)
    st.download_button(
        "📊 Download Recommendation Report (Excel)",
        data=xl_bytes,
        file_name=f"Recommendations_{selected_cust}_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        use_container_width=True,
        key="btn_dl_rec_xl"
    )

# Top KPI Telemetry Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Customer Account", meta["customer_id"])
k2.metric("Segment", meta["segment"].split()[0])
k3.metric("Past SKUs Bought", f"{len(meta['purchased_skus'])} SKUs")
k4.metric("Top Pick", rec_df.iloc[0]["sku"] if not rec_df.empty else "N/A")
k5.metric("Hybrid Hit Rate@3", f"{eval_df[eval_df['Strategy'].str.contains('Hybrid')]['Hit Rate@3 (%)'].values[0]}%")

if meta["is_cold_start"]:
    st.info(f"❄️ **Cold-Start Mode Active:** `{selected_cust}` has 0 prior orders. Automatically switched to Segment Popularity ranking for `{meta['segment']}`.")
if meta["filtered_out_of_stock"]:
    st.warning(f"🛡️ **Inventory Availability Guardrail:** Filtered out-of-stock SKU(s): **{', '.join(meta['filtered_out_of_stock'])}** (0 unreserved units).")

# Tabs
tab_rec, tab_mba, tab_sim, tab_eval, tab_data = st.tabs([
    "🎯 Personalized Recommendations & Qwen3",
    "🛒 Frequently Bought Together (MBA Lift)",
    "🔍 Product Similarity Explorer",
    "🧪 Offline RecSys Evaluation (Top-K)",
    "🗄️ Customer History & ERP Catalog"
])

# ----------------------------------------------------
# TAB 1: PERSONALIZED HYBRID RECOMMENDATIONS & QWEN3
# ----------------------------------------------------
with tab_rec:
    st.subheader(f"🎯 Top-{top_k} Hybrid Product Recommendations for {meta['customer_id']} ({meta['customer_name']})")

    fig_scores = px.bar(
        rec_df,
        x="sku",
        y=["cf_score", "cb_score", "mba_score", "pop_score"],
        barmode="group",
        title="Signal Decomposition Behind Recommended Products (0–100 Normalized Scores)",
        labels={"value": "Component Score (0-100)", "sku": "Recommended SKU", "variable": "Signal Engine"}
    )
    st.plotly_chart(fig_scores, use_container_width=True, key=f"fig_rec_decomp_{selected_cust}")

    st.dataframe(rec_df[[
        "rank", "sku", "product_name", "category", "unit_price", "unreserved_stock",
        "hybrid_score", "cf_score", "cb_score", "mba_score", "primary_driver", "reason_summary"
    ]].rename(columns={
        "rank": "Rank",
        "sku": "SKU",
        "product_name": "Product",
        "category": "Category",
        "unit_price": "Price ($)",
        "unreserved_stock": "Avail Stock",
        "hybrid_score": "Hybrid Score",
        "cf_score": "CF",
        "cb_score": "Content",
        "mba_score": "MBA",
        "primary_driver": "Primary Driver",
        "reason_summary": "Explanation"
    }), use_container_width=True)

    st.divider()
    st.subheader("🧠 Local Qwen3 Sales & Recommendation Explanation Assistant")
    default_q = f"Recommend products for {selected_cust} based on previous purchases and identify products that are frequently purchased together."
    sales_q = st.text_area("Sales Manager Question:", value=default_q, height=70, key="txt_sales_rec_q")

    if st.button("🚀 Generate AI Sales Explanation", type="primary", key="btn_qwen_rec"):
        with st.spinner("Qwen3 generating grounded cross-sell explanation..."):
            st.session_state[f"rec_qwen_{selected_cust}"] = ProductRecommendationEngine.ask_qwen3_sales_advisor(
                sales_q, rec_df, meta, engine.mba_df
            )

    if f"rec_qwen_{selected_cust}" in st.session_state:
        st.markdown(st.session_state[f"rec_qwen_{selected_cust}"])
    else:
        st.markdown(ProductRecommendationEngine.ask_qwen3_sales_advisor(default_q, rec_df, meta, engine.mba_df))

# ----------------------------------------------------
# TAB 2: FREQUENTLY BOUGHT TOGETHER (MARKET BASKET)
# ----------------------------------------------------
with tab_mba:
    st.subheader("🛒 Frequently Bought-Together Association Rules (Support, Confidence & Lift)")
    st.caption("Lift > 1.0 confirms that two products are genuinely bought together more often than random chance.")

    mba_top = engine.mba_df.head(20)
    fig_mba = px.scatter(
        mba_top,
        x="support",
        y="confidence",
        size="co_orders",
        color="lift",
        hover_data=["antecedent", "consequent", "co_orders"],
        title="Market Basket Rules: Support vs. Confidence (Colored by Lift)",
        labels={"support": "Support (Basket Frequency)", "confidence": "Confidence P(B|A)", "lift": "Lift"}
    )
    st.plotly_chart(fig_mba, use_container_width=True, key="fig_mba_scatter")
    st.dataframe(mba_top, use_container_width=True)

# ----------------------------------------------------
# TAB 3: CONTENT-BASED PRODUCT SIMILARITY EXPLORER
# ----------------------------------------------------
with tab_sim:
    st.subheader("🔍 Content-Based Product Similarity (TF-IDF Cosine Similarity)")
    ref_sku = st.selectbox(
        "Choose Reference Product SKU:",
        options=engine.all_skus,
        format_func=lambda s: f"{s} — {products_df[products_df['sku']==s]['product_name'].values[0]}",
        key="sel_ref_sku"
    )
    sim_df = engine.get_similar_products(ref_sku, top_n=6)
    fig_sim = px.bar(
        sim_df, x="sku", y="cosine_similarity", color="category", text_auto=".3f",
        title=f"Most Similar Products to {ref_sku} (TF-IDF Attribute Cosine Similarity)"
    )
    st.plotly_chart(fig_sim, use_container_width=True, key=f"fig_sim_{ref_sku}")
    st.dataframe(sim_df, use_container_width=True)

# ----------------------------------------------------
# TAB 4: OFFLINE RECSYS EVALUATION
# ----------------------------------------------------
with tab_eval:
    st.subheader("🧪 Offline Top-K Recommendation Evaluation (Leave-Last-Order-Out Backtest)")
    st.caption("Compares Collaborative, Content-Based, Market Basket, Popularity Baseline, and Hybrid Ensemble on held-out latest customer orders.")
    st.dataframe(eval_df, use_container_width=True)

    fig_eval = px.bar(
        eval_df,
        x="Strategy",
        y="Hit Rate@3 (%)",
        color="Catalog Coverage (%)",
        text_auto=".1f",
        title="Recommendation Strategy Hit Rate@3 (%) & Catalog Coverage"
    )
    st.plotly_chart(fig_eval, use_container_width=True, key="fig_eval_hit_rate")

# ----------------------------------------------------
# TAB 5: CUSTOMER PROFILE & ERP TABLES
# ----------------------------------------------------
with tab_data:
    st.subheader("🗄️ Customer Purchase History & ERP Product Catalog")
    t1, t2, t3 = st.tabs([f"Orders for {selected_cust}", "All Products & Unreserved Stock", "All Customers"])
    with t1:
        cust_orders = tx_df[tx_df["customer_id"] == selected_cust].merge(products_df[["sku", "product_name", "unit_price"]], on="sku", how="left")
        if not cust_orders.empty:
            st.dataframe(cust_orders, use_container_width=True)
        else:
            st.info(f"{selected_cust} has no prior order transactions (Cold-Start Account).")
    with t2:
        st.dataframe(engine.products_df, use_container_width=True)
    with t3:
        st.dataframe(customers_df, use_container_width=True)
```

## Initial Test & Verification Result

- **Featured Scenario (`CUST-102` — Apex Industrial Solutions)**:
  - Prior Purchased SKUs: `SKU-CNC-01`, `SKU-CNC-02`, `SKU-CNC-05`, `SKU-HYD-04`.
  - Closest Behavioral Peers: `CUST-111 (0.85)`, `CUST-103 (0.83)`, `CUST-104 (0.79)`, `CUST-101 (0.63)`.
  - **Inventory Availability Guardrail**: Automatically filtered out **`SKU-CNC-06` (Ceramic High-RPM Spindle Bearings)** due to `0` unreserved units (`stock_on_hand = 8`, `reserved_qty = 8`).
  - **Top-3 Ranked Hybrid Recommendations**:
    1. **`SKU-CNC-03` — ER32 Precision Collet Chuck Kit** (Hybrid: **68.3**, CF: 69.1, Content: 45.2, MBA: **100.0**).
    2. **`SKU-CNC-04` — Digital Spindle Vibration Sensor** (Hybrid: **37.3**, CF: 41.6, Content: 38.5, MBA: 23.9).
    3. **`SKU-MRO-01` — Laser Shaft Alignment Kit** (Hybrid: **35.8**, Primary Driver: *Bought-Together Bundle*, MBA: 76.7).
- **Cold-Start Validation (`CUST-112` — 0 prior orders)**:
  - Gracefully resolved via Segment Popularity fallback, returning `['SKU-CNC-01', 'SKU-CNC-02', 'SKU-CNC-03']`.
- **Offline Top-3 Leave-Last-Order-Out Evaluation (11 Multi-Order Accounts)**:
  - 🏆 **Hybrid Ensemble (CF+CB+MBA+Pop)**: **Precision@3 = 0.424**, **Recall@3 = 0.682**, **Hit Rate@3 = 81.8%**, **Catalog Coverage = 75.0%** (outperforming Collaborative Only at `45.5%`, Segment Popularity Baseline at `45.5%`, and Market Basket Only at `36.4%`).
- **Top Market Basket Association Rules**:
  - `SKU-ROB-01` (Servo Motor) $\to$ `SKU-ROB-03` (Shielded Power Cable): Confidence **100%**, Lift **8.67x**.
  - `SKU-HYD-01` (Hydraulic Pump) $\to$ `SKU-HYD-02` (Viton Seal Kit): Confidence **100%**, Lift **8.67x**.
- **Excel Report Export**: Generated 4-sheet `.xlsx` workbook cleanly in memory (`8,804 bytes`).

## Important Limitations

- Memory-based User-User cosine similarity scales quadratically ($O(U^2)$) with customer volume; large-scale enterprise catalogs require matrix factorization (SVD / ALS) or vector approximate nearest-neighbor retrieval (FAISS / pgvector).
- Pairwise Market Basket mining evaluates 2-item combinations ($A \to B$); multi-item bundle mining ($\{A, B\} \to C$) requires Apriori or FP-Growth.
- Offline Leave-Last-Order-Out backtesting estimates historical accuracy; production deployment requires online A/B testing measuring conversion lift and Average Order Value (AOV).

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3f6ed3d3-78da-4448-a346-a5fdf129f437" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a5c7029f-05c4-4dea-95d6-fb52cb03d9a2" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/e0aeccbc-3192-4b45-8a42-9aa0c2c432ce" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4750ae62-c9ea-43cd-b5c0-394a1d19796e" />





