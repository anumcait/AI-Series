# 🚀 Day 69 — Build a Local AI-Powered Knowledge Graph & GraphRAG Assistant 🕸️🧠🏭

## Objective

Build an autonomous, 100% offline Enterprise Knowledge Graph and Hybrid GraphRAG Assistant powered by Python, NetworkX, SQLite3, Scikit-learn TF-IDF Vector Search, Plotly, OpenPyXL, Streamlit, and local Ollama (Qwen3), with equivalent Neo4j Cypher query generation. Moving beyond flat document similarity (Traditional Vector RAG), the system models structured ERP entities—Plants, Products, Bill of Materials (BOM), Suppliers, Purchase Orders, and Customers—as a validated directed property graph and combines deterministic multi-hop graph traversal with semantic document retrieval to answer complex multi-hop enterprise questions (e.g., *"Which suppliers provide materials used in products manufactured by our Hyderabad plant, and which of those suppliers have delayed deliveries?"*) with full source citations and interactive subgraph visualization.

## Technologies Used

- Python
- Streamlit (Interactive GraphRAG Workbench, Side-by-Side RAG Comparison & Evidence Explorer)
- Ollama – Qwen3 (Local Grounded GraphRAG Explanation Core — Explains Retrieved Evidence Strictly)
- NetworkX (`MultiDiGraph` Property Knowledge Graph & Multi-Hop BFS/Path Traversal) + Neo4j Cypher Generation
- SQLite3 (Normalized ERP Relational Tables & Unstructured Enterprise Document Store)
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity` Semantic Vector Retrieval)
- Pandas & NumPy (Multi-Hop Evidence Aggregation)
- Plotly Graph Objects (Interactive Spring-Layout Knowledge Graph with Highlighted Evidence Paths)
- OpenPyXL (Multi-Sheet GraphRAG Evidence Excel Export)
- Requests (Local Model HTTP Gateway)

## Work Completed

1. **Normalized ERP Multi-Entity Database & Document Corpus**
   - Built `enterprise_graphrag.db` modeling 3 manufacturing plants (`PLANT-HYD`, `PLANT-PUNE`, `PLANT-CHN`), 4 finished products, 5 raw materials, Bill of Materials (`bom_links`), 5 global suppliers, active purchase orders with explicit `ON_TIME` / `DELAYED` delivery telemetry, 4 downstream enterprise customers, and 8 unstructured business memos (`enterprise_documents` — logistics delay advisories, quality audits, SLA clauses, and sourcing policies).

2. **Validated Directed Property Knowledge Graph (`EnterpriseGraphRAGEngine`)**
   - Automatically extracts **26 typed Entities (Nodes)** (`Plant`, `Product`, `Material`, `Supplier`, `PurchaseOrder`, `Customer`) and **30 validated Directed Relationships (Edges)** (`MANUFACTURED_AT`, `USES_MATERIAL`, `SUPPLIES`, `ISSUED_PO`, `ORDERS_MATERIAL`, `PURCHASED`) directly from verified ERP records with source-table provenance.
   - Generates equivalent **Neo4j Cypher** multi-hop `MATCH` queries for every user question so engineers can seamlessly port queries to a production Neo4j server.

3. **Hybrid GraphRAG Retrieval (Multi-Hop Traversal + Vector Search)**
   - **Entity Linking**: Automatically links natural-language entity mentions (e.g., `Hyderabad`, `Deccan Titanium`, `Pune`) to validated Knowledge Graph node IDs.
   - **Multi-Hop Graph Traversal**: Traverses up to 4 relational hops (`Plant ◄─ Product ─► Material ◄─ Supplier ─► PurchaseOrder` + `Customer ─► Product`) to surface exact supplier chains, delivery delays, and downstream customer exposure.
   - **Vector Search**: Retrieves Top-K supporting unstructured business documents via TF-IDF cosine similarity.
   - **Traditional Vector RAG vs. GraphRAG Side-by-Side Proof**: Explicitly compares raw vector-retrieved documents against full multi-hop graph evidence so managers can verify why flat vector similarity alone misses disconnected supply-chain dependencies.

4. **Interactive Knowledge Graph Visualization & Grounded Qwen3 Synthesis**
   - Renders the complete 26-node Knowledge Graph via NetworkX spring layout and Plotly, highlighting active multi-hop traversal paths in crimson with hover attribute inspection.
   - Grounds local Qwen3 strictly on verified graph chains and `[DOC-XX]` citations—never inventing entities or unverified relationships—and exports multi-sheet OpenPyXL evidence workbooks.

## Workflow

ERP Relational Tables + Business Documents → Entity & Relationship Extraction → Directed Property Knowledge Graph (26 Nodes, 30 Edges) + TF-IDF Vector Index → User Multi-Hop Query → Seed Entity Linking → Hybrid Retrieval (Multi-Hop Graph Traversal + Semantic Vector Search) → Equivalent Neo4j Cypher Generation → Interactive Subgraph Highlighting → Grounded Local Qwen3 Synthesis with Sources & Excel Export

## File Contents

### `requirements.txt`
```text
streamlit
pandas
numpy
networkx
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
import networkx as nx
import plotly.graph_objects as go
import streamlit as st
from typing import Dict, Any, List, Tuple, Set
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# Optional Neo4j driver detection (falls back seamlessly to local NetworkX Property Graph)
try:
    import neo4j
    HAS_NEO4J = True
except ImportError:
    HAS_NEO4J = False

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "enterprise_graphrag.db"

NODE_COLORS = {
    "Plant": "#2ECC71",
    "Product": "#3498DB",
    "Material": "#F39C12",
    "Supplier": "#9B59B6",
    "PurchaseOrder": "#E74C3C",
    "Customer": "#1ABC9C"
}

st.set_page_config(
    page_title="Day 69 - Knowledge Graph & GraphRAG Assistant",
    page_icon="🕸️",
    layout="wide"
)

# ==========================================
# ENTERPRISE ERP + DOCUMENT DATABASE SETUP
# ==========================================
def init_graphrag_db():
    """Seed normalized ERP supply chain tables and unstructured internal documents for GraphRAG."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS plants (
        plant_id VARCHAR(30) PRIMARY KEY,
        plant_name VARCHAR(100) NOT NULL,
        city VARCHAR(60) NOT NULL,
        manager VARCHAR(80) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS products (
        product_id VARCHAR(30) PRIMARY KEY,
        product_name VARCHAR(120) NOT NULL,
        plant_id VARCHAR(30) NOT NULL,
        category VARCHAR(50) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS materials (
        material_id VARCHAR(30) PRIMARY KEY,
        material_name VARCHAR(120) NOT NULL,
        spec_grade VARCHAR(60) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS bom_links (
        product_id VARCHAR(30) NOT NULL,
        material_id VARCHAR(30) NOT NULL,
        qty_per_unit REAL NOT NULL,
        PRIMARY KEY (product_id, material_id)
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS suppliers (
        supplier_id VARCHAR(30) PRIMARY KEY,
        supplier_name VARCHAR(120) NOT NULL,
        country VARCHAR(50) NOT NULL,
        tier VARCHAR(20) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS purchase_orders (
        po_id VARCHAR(30) PRIMARY KEY,
        supplier_id VARCHAR(30) NOT NULL,
        material_id VARCHAR(30) NOT NULL,
        quantity INT NOT NULL,
        delivery_status VARCHAR(20) NOT NULL,
        delay_days INT NOT NULL,
        expected_date DATE NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS customers (
        customer_id VARCHAR(30) PRIMARY KEY,
        customer_name VARCHAR(120) NOT NULL,
        product_id VARCHAR(30) NOT NULL,
        contract_value_usd DECIMAL(12,2) NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS enterprise_documents (
        doc_id VARCHAR(30) PRIMARY KEY,
        title VARCHAR(150) NOT NULL,
        doc_type VARCHAR(40) NOT NULL,
        doc_date DATE NOT NULL,
        content TEXT NOT NULL
    );
    """)

    cur.execute("SELECT COUNT(*) FROM plants;")
    if cur.fetchone()[0] == 0:
        cur.executemany("INSERT INTO plants VALUES (?, ?, ?, ?);", [
            ("PLANT-HYD", "Hyderabad Precision Plant", "Hyderabad", "Raghav Rao"),
            ("PLANT-PUNE", "Pune Heavy Assembly Plant", "Pune", "Meera Kulkarni"),
            ("PLANT-CHN", "Chennai Robotics Plant", "Chennai", "Karthik Subramanian")
        ])

        cur.executemany("INSERT INTO products VALUES (?, ?, ?, ?);", [
            ("PROD-TURB-X1",  "Aero Turbine Valve Assembly", "PLANT-HYD", "Aerospace"),
            ("PROD-CNC-SP9",  "High-Speed CNC Spindle Unit", "PLANT-HYD", "Precision CNC"),
            ("PROD-PRESS-200","200-Ton Hydraulic Press",     "PLANT-PUNE","Heavy Machinery"),
            ("PROD-SERVO-750","6-Axis Industrial Servo Arm", "PLANT-CHN", "Robotics")
        ])

        cur.executemany("INSERT INTO materials VALUES (?, ?, ?);", [
            ("MAT-TI-ALLOY",  "Aerospace Titanium Alloy Rods", "Ti-6Al-4V Grade 5"),
            ("MAT-CER-BEAR",  "Ceramic High-RPM Bearings",     "Si3N4 Hybrid ABEC-7"),
            ("MAT-VIT-SEAL",  "High-Temp Viton Seal Kits",     "FKM 250C Rated"),
            ("MAT-HYD-STEEL", "Forged Alloy Steel Cylinders",  "4140 Chromoly"),
            ("MAT-MAG-ND",    "Neodymium Servo Magnets",       "N52 Sintered")
        ])

        cur.executemany("INSERT INTO bom_links VALUES (?, ?, ?);", [
            ("PROD-TURB-X1",  "MAT-TI-ALLOY",  4.0),
            ("PROD-TURB-X1",  "MAT-VIT-SEAL",  6.0),
            ("PROD-CNC-SP9",  "MAT-TI-ALLOY",  2.0),
            ("PROD-CNC-SP9",  "MAT-CER-BEAR",  4.0),
            ("PROD-PRESS-200","MAT-VIT-SEAL",  8.0),
            ("PROD-PRESS-200","MAT-HYD-STEEL", 2.0),
            ("PROD-SERVO-750","MAT-MAG-ND",   12.0)
        ])

        cur.executemany("INSERT INTO suppliers VALUES (?, ?, ?, ?);", [
            ("SUPP-DECCAN",   "Deccan Titanium Alloys Ltd",   "India",   "Tier 1"),
            ("SUPP-NIPPON",   "Nippon Ceramic Bearings Co",   "Japan",   "Tier 1"),
            ("SUPP-APEX-SEAL","Apex Polymer Seals Pvt Ltd",   "India",   "Tier 2"),
            ("SUPP-BHARAT",   "Bharat Heavy Forgings",        "India",   "Tier 1"),
            ("SUPP-PACIFIC",  "Pacific Rare-Earth Magnetics", "Singapore","Tier 1")
        ])

        cur.executemany("INSERT INTO purchase_orders VALUES (?, ?, ?, ?, ?, ?, ?);", [
            ("PO-HYD-801", "SUPP-DECCAN",    "MAT-TI-ALLOY",  300, "DELAYED",  9, "2026-12-14"),
            ("PO-HYD-802", "SUPP-NIPPON",    "MAT-CER-BEAR",  400, "ON_TIME",  0, "2026-12-08"),
            ("PO-HYD-803", "SUPP-APEX-SEAL", "MAT-VIT-SEAL",  600, "DELAYED",  6, "2026-12-11"),
            ("PO-PUNE-804","SUPP-BHARAT",    "MAT-HYD-STEEL",  80, "ON_TIME",  0, "2026-12-09"),
            ("PO-CHN-805", "SUPP-PACIFIC",   "MAT-MAG-ND",    900, "DELAYED", 12, "2026-12-18")
        ])

        cur.executemany("INSERT INTO customers VALUES (?, ?, ?, ?);", [
            ("CUST-AEROJET",   "AeroJet Propulsion Corp",   "PROD-TURB-X1",   480000.00),
            ("CUST-TITAN-CNC", "Titan Precision Machine",   "PROD-CNC-SP9",   310000.00),
            ("CUST-AUTO-IND",  "Bharat Auto Stampings Ltd", "PROD-PRESS-200", 620000.00),
            ("CUST-ROBO-TECH", "Nova Robotics Systems",     "PROD-SERVO-750", 290000.00)
        ])

        # Unstructured enterprise memos (Notice no single document contains the entire multi-hop chain!)
        cur.executemany("INSERT INTO enterprise_documents VALUES (?, ?, ?, ?, ?);", [
            ("DOC-01", "Deccan Titanium Logistics Delay Advisory", "Logistics Memo", "2026-12-02",
             "Deccan Titanium Alloys Ltd notified procurement of a 9-day shipment delay on PO-HYD-801 for Aerospace Titanium Alloy Rods due to vacuum furnace maintenance and customs clearance backlog. Expedited air-freight option available at 12% surcharge."),
            ("DOC-02", "Apex Polymer Seals Supply Risk Notice", "Supplier Risk Note", "2026-12-03",
             "Apex Polymer Seals Pvt Ltd reported a 6-day production delay on PO-HYD-803 for High-Temp Viton Seal Kits caused by upstream fluoroelastomer resin shortage. Partial lot of 200 kits can ship within 48 hours."),
            ("DOC-03", "Nippon Ceramic Bearings Q4 Audit Report", "Quality Audit", "2026-11-28",
             "Nippon Ceramic Bearings Co maintained 99.4% on-time delivery and zero defect PPM on Ceramic High-RPM Bearings. PO-HYD-802 is cleared and scheduled on time."),
            ("DOC-04", "Hyderabad Plant Q4 Production Priority Memo", "Plant Operations", "2026-12-01",
             "Hyderabad Precision Plant is prioritizing Q4 shipment commitments for Aero Turbine Valve Assembly and High-Speed CNC Spindle Unit. Any titanium rod or viton seal shortage beyond 5 days risks missing AeroJet Propulsion Corp contract milestones."),
            ("DOC-05", "Pacific Rare-Earth Port Congestion Update", "Logistics Memo", "2026-12-04",
             "Pacific Rare-Earth Magnetics shipment PO-CHN-805 for Neodymium Servo Magnets is delayed by 12 days at Singapore transshipment hub, impacting Chennai Robotics Plant servo assembly schedules."),
            ("DOC-06", "Bharat Heavy Forgings Delivery Confirmation", "Procurement Log", "2026-12-02",
             "Bharat Heavy Forgings confirmed on-time dispatch of PO-PUNE-804 Forged Alloy Steel Cylinders to Pune Heavy Assembly Plant with full ultrasonic inspection certificates."),
            ("DOC-07", "AeroJet Propulsion SLA Penalty Clause Summary", "Contract Summary", "2026-11-15",
             "Master Supply Agreement with AeroJet Propulsion Corp for Aero Turbine Valve Assembly carries a 2.5% late delivery penalty per week beyond December 20 deadline."),
            ("DOC-08", "Emergency Alternate Sourcing Policy", "Procurement Policy", "2026-10-20",
             "When any Tier-1 or Tier-2 supplier exhibits delays exceeding 5 business days on critical aerospace materials, procurement managers must activate pre-approved secondary vendors or request split partial shipments.")
        ])
        conn.commit()

    conn.close()

init_graphrag_db()

# ==========================================
# KNOWLEDGE GRAPH & HYBRID GRAPHRAG ENGINE
# ==========================================
class EnterpriseGraphRAGEngine:
    """Constructs a validated Property Knowledge Graph (NetworkX) + TF-IDF Vector Index for Hybrid GraphRAG."""

    def __init__(self):
        self.G = nx.MultiDiGraph()
        self.tables: Dict[str, pd.DataFrame] = {}
        self._load_and_build_graph()
        self._build_vector_index()

    def _load_and_build_graph(self):
        conn = sqlite3.connect(DB_PATH)
        for tbl in ["plants", "products", "materials", "bom_links", "suppliers", "purchase_orders", "customers", "enterprise_documents"]:
            self.tables[tbl] = pd.read_sql_query(f"SELECT * FROM {tbl};", conn)
        conn.close()

        # Add Nodes with grounded source metadata
        for _, r in self.tables["plants"].iterrows():
            self.G.add_node(r["plant_id"], label=r["plant_name"], node_type="Plant", city=r["city"], manager=r["manager"], source="plants")

        for _, r in self.tables["products"].iterrows():
            self.G.add_node(r["product_id"], label=r["product_name"], node_type="Product", category=r["category"], source="products")
            self.G.add_edge(r["product_id"], r["plant_id"], relation="MANUFACTURED_AT", source="products")

        for _, r in self.tables["materials"].iterrows():
            self.G.add_node(r["material_id"], label=r["material_name"], node_type="Material", spec=r["spec_grade"], source="materials")

        for _, r in self.tables["bom_links"].iterrows():
            self.G.add_edge(r["product_id"], r["material_id"], relation="USES_MATERIAL", qty=float(r["qty_per_unit"]), source="bom_links")

        for _, r in self.tables["suppliers"].iterrows():
            self.G.add_node(r["supplier_id"], label=r["supplier_name"], node_type="Supplier", country=r["country"], tier=r["tier"], source="suppliers")

        for _, r in self.tables["purchase_orders"].iterrows():
            self.G.add_node(
                r["po_id"], label=f"{r['po_id']} ({r['delivery_status']})", node_type="PurchaseOrder",
                status=r["delivery_status"], delay_days=int(r["delay_days"]), quantity=int(r["quantity"]),
                expected_date=r["expected_date"], source="purchase_orders"
            )
            self.G.add_edge(r["supplier_id"], r["material_id"], relation="SUPPLIES", source="purchase_orders")
            self.G.add_edge(r["supplier_id"], r["po_id"], relation="ISSUED_PO", status=r["delivery_status"], delay_days=int(r["delay_days"]), source="purchase_orders")
            self.G.add_edge(r["po_id"], r["material_id"], relation="ORDERS_MATERIAL", qty=int(r["quantity"]), source="purchase_orders")

        for _, r in self.tables["customers"].iterrows():
            self.G.add_node(
                r["customer_id"], label=r["customer_name"], node_type="Customer",
                contract_value=float(r["contract_value_usd"]), source="customers"
            )
            self.G.add_edge(r["customer_id"], r["product_id"], relation="PURCHASED", contract_value=float(r["contract_value_usd"]), source="customers")

    def _build_vector_index(self):
        docs_df = self.tables["enterprise_documents"]
        corpus = (docs_df["title"] + " " + docs_df["doc_type"] + " " + docs_df["content"]).tolist()
        self.vectorizer = TfidfVectorizer(stop_words="english")
        self.doc_matrix = self.vectorizer.fit_transform(corpus)

    def vector_search(self, query: str, top_k: int = 3) -> pd.DataFrame:
        """Traditional semantic TF-IDF vector search over unstructured enterprise documents."""
        q_vec = self.vectorizer.transform([query])
        sims = cosine_similarity(q_vec, self.doc_matrix)[0]
        docs = self.tables["enterprise_documents"].copy()
        docs["similarity_score"] = np.round(sims, 3)
        return docs.sort_values("similarity_score", ascending=False).head(top_k).reset_index(drop=True)

    def identify_seed_entities(self, query: str) -> List[str]:
        """Link natural language mentions in user query to validated Knowledge Graph node IDs."""
        q_low = query.lower()
        seeds = []
        for nid, attrs in self.G.nodes(data=True):
            label_low = attrs.get("label", "").lower()
            city_low = attrs.get("city", "").lower()
            # Match ID, full label, city, or meaningful distinctive tokens
            tokens = [t for t in label_low.replace("-", " ").split() if len(t) >= 4 and t not in ("plant", "unit", "assembly", "heavy", "precision", "high", "alloy", "rods")]
            if nid.lower() in q_low or label_low in q_low or (city_low and city_low in q_low) or any(tok in q_low for tok in tokens):
                seeds.append(nid)
        if not seeds:
            # Default fallback seed for general plant supply risk questions
            seeds = ["PLANT-HYD"]
        return list(dict.fromkeys(seeds))

    def multi_hop_graph_retrieve(self, query: str, max_hops: int = 3) -> Dict[str, Any]:
        """Execute structured multi-hop traversal and generate equivalent Neo4j Cypher query."""
        seeds = self.identify_seed_entities(query)
        q_low = query.lower()

        # Undirected BFS neighborhood exploration up to max_hops
        undirected = self.G.to_undirected()
        visited_nodes: Set[str] = set()
        hop_distances: Dict[str, int] = {}

        for s in seeds:
            lengths = nx.single_source_shortest_path_length(undirected, s, cutoff=max_hops)
            for node, dist in lengths.items():
                visited_nodes.add(node)
                if node not in hop_distances or dist < hop_distances[node]:
                    hop_distances[node] = dist

        # Extract verified directed triples inside the traversed subgraph
        triples = []
        highlighted_edges = []
        for u, v, data in self.G.edges(data=True):
            if u in visited_nodes and v in visited_nodes:
                u_lbl = self.G.nodes[u]["label"]
                v_lbl = self.G.nodes[v]["label"]
                rel = data.get("relation", "RELATED_TO")
                extra = ""
                if rel == "ISSUED_PO":
                    extra = f" [Status: {data['status']}, Delay: {data['delay_days']}d]"
                elif rel == "USES_MATERIAL":
                    extra = f" [BOM Qty: {data['qty']}]"
                triples.append({
                    "source_id": u,
                    "source_label": u_lbl,
                    "source_type": self.G.nodes[u]["node_type"],
                    "relation": rel,
                    "target_id": v,
                    "target_label": v_lbl,
                    "target_type": self.G.nodes[v]["node_type"],
                    "details": extra.strip(),
                    "evidence_table": data.get("source", "ERP")
                })
                highlighted_edges.append((u, v))

        # Structured Multi-Hop Pattern Solver for Plant -> Product -> Material -> Supplier -> PO Delivery
        plant_chains = []
        target_plants = [n for n in seeds if self.G.nodes[n]["node_type"] == "Plant"]
        if not target_plants:
            target_plants = [n for n in visited_nodes if self.G.nodes[n]["node_type"] == "Plant"]

        for plant_id in target_plants:
            plant_name = self.G.nodes[plant_id]["label"]
            # Products manufactured at plant
            prods = [u for u, v, d in self.G.in_edges(plant_id, data=True) if d.get("relation") == "MANUFACTURED_AT"]
            for prod_id in prods:
                prod_name = self.G.nodes[prod_id]["label"]
                # Customers buying product
                custs = [u for u, v, d in self.G.in_edges(prod_id, data=True) if d.get("relation") == "PURCHASED"]
                cust_names = ", ".join(self.G.nodes[c]["label"] for c in custs) or "Internal Stock"
                # Materials used in product
                mats = [v for u, v, d in self.G.out_edges(prod_id, data=True) if d.get("relation") == "USES_MATERIAL"]
                for mat_id in mats:
                    mat_name = self.G.nodes[mat_id]["label"]
                    # Suppliers supplying material
                    supps = [u for u, v, d in self.G.in_edges(mat_id, data=True) if d.get("relation") == "SUPPLIES"]
                    for supp_id in supps:
                        supp_name = self.G.nodes[supp_id]["label"]
                        # POs issued by supplier for that material
                        pos = [v for u, v, d in self.G.out_edges(supp_id, data=True) if d.get("relation") == "ISSUED_PO"]
                        for po_id in pos:
                            po_attrs = self.G.nodes[po_id]
                            plant_chains.append({
                                "Plant": plant_name,
                                "Product": prod_name,
                                "Customer": cust_names,
                                "Material": mat_name,
                                "Supplier": supp_name,
                                "PO": po_id,
                                "Delivery Status": po_attrs["status"],
                                "Delay (Days)": po_attrs["delay_days"],
                                "Expected Date": po_attrs["expected_date"]
                            })

        chains_df = pd.DataFrame(plant_chains).drop_duplicates() if plant_chains else pd.DataFrame()
        if "delay" in q_low and not chains_df.empty:
            delayed_only = chains_df[chains_df["Delivery Status"] == "DELAYED"]
        else:
            delayed_only = chains_df[chains_df["Delivery Status"] == "DELAYED"] if not chains_df.empty else pd.DataFrame()

        # Equivalent Neo4j Cypher Query
        city_filter = self.G.nodes[target_plants[0]]["city"] if target_plants else "Hyderabad"
        cypher_query = f"""MATCH (p:Plant {{city: '{city_filter}'}})
      <-[:MANUFACTURED_AT]-(prod:Product)
      -[:USES_MATERIAL]->(m:Material)
      <-[:SUPPLIES]-(s:Supplier)
      -[:ISSUED_PO]->(po:PurchaseOrder)
OPTIONAL MATCH (c:Customer)-[:PURCHASED]->(prod)
RETURN p.plant_name AS Plant, prod.product_name AS Product,
       m.material_name AS Material, s.supplier_name AS Supplier,
       po.po_id AS PO, po.delivery_status AS Status,
       po.delay_days AS DelayDays, c.customer_name AS ImpactedCustomer
ORDER BY po.delay_days DESC;"""

        return {
            "seed_entities": seeds,
            "visited_nodes": visited_nodes,
            "triples_df": pd.DataFrame(triples),
            "chains_df": chains_df,
            "delayed_chains_df": delayed_only,
            "highlighted_edges": highlighted_edges,
            "cypher_query": cypher_query
        }

    def build_plotly_graph(self, highlight_nodes: Set[str]) -> go.Figure:
        """Render interactive Enterprise Knowledge Graph using NetworkX spring layout and Plotly."""
        pos = nx.spring_layout(self.G, seed=69, k=1.15, iterations=80)

        # Edge traces (dim non-highlighted edges, emphasize active multi-hop paths)
        edge_x_hi, edge_y_hi = [], []
        edge_x_lo, edge_y_lo = [], []
        edge_mid_x, edge_mid_y, edge_mid_text = [], [], []

        for u, v, data in self.G.edges(data=True):
            x0, y0 = pos[u]
            x1, y1 = pos[v]
            if u in highlight_nodes and v in highlight_nodes:
                edge_x_hi.extend([x0, x1, None])
                edge_y_hi.extend([y0, y1, None])
                edge_mid_x.append((x0 + x1) / 2)
                edge_mid_y.append((y0 + y1) / 2)
                edge_mid_text.append(data.get("relation", ""))
            else:
                edge_x_lo.extend([x0, x1, None])
                edge_y_lo.extend([y0, y1, None])

        fig = go.Figure()
        if edge_x_lo:
            fig.add_trace(go.Scatter(
                x=edge_x_lo, y=edge_y_lo, mode="lines",
                line=dict(width=1, color="rgba(180,180,180,0.45)"),
                hoverinfo="none", name="Other Graph Links"
            ))
        if edge_x_hi:
            fig.add_trace(go.Scatter(
                x=edge_x_hi, y=edge_y_hi, mode="lines",
                line=dict(width=2.8, color="#E74C3C"),
                hoverinfo="none", name="Retrieved Multi-Hop Evidence Path"
            ))
            fig.add_trace(go.Scatter(
                x=edge_mid_x, y=edge_mid_y, mode="text",
                text=edge_mid_text, textfont=dict(size=9, color="#555555"),
                hoverinfo="none", showlegend=False
            ))

        # Node traces grouped by Entity Type
        for n_type, color in NODE_COLORS.items():
            nx_list, ny_list, texts, hovers, sizes = [], [], [], [], []
            for nid, attrs in self.G.nodes(data=True):
                if attrs.get("node_type") != n_type:
                    continue
                x, y = pos[nid]
                nx_list.append(x)
                ny_list.append(y)
                texts.append(attrs["label"])
                is_hi = nid in highlight_nodes
                sizes.append(24 if is_hi else 14)
                extra_info = " | ".join(f"{k}: {v}" for k, v in attrs.items() if k not in ("label", "source"))
                hovers.append(f"<b>{attrs['label']}</b> ({nid})<br>{extra_info}")

            if nx_list:
                fig.add_trace(go.Scatter(
                    x=nx_list, y=ny_list, mode="markers+text",
                    name=n_type,
                    text=texts,
                    textposition="top center",
                    textfont=dict(size=10),
                    hovertext=hovers,
                    hoverinfo="text",
                    marker=dict(size=sizes, color=color, line=dict(width=2, color="white"))
                ))

        fig.update_layout(
            title="Enterprise Supply Chain Knowledge Graph (Red Edges = Multi-Hop Retrieved Evidence)",
            showlegend=True,
            hovermode="closest",
            margin=dict(b=20, l=10, r=10, t=45),
            xaxis=dict(showgrid=False, zeroline=False, showticklabels=False),
            yaxis=dict(showgrid=False, zeroline=False, showticklabels=False),
            height=540
        )
        return fig

    @staticmethod
    def synthesize_graphrag_answer(question: str, graph_res: Dict[str, Any], vec_docs: pd.DataFrame) -> str:
        """Query local Qwen3 strictly with verified graph multi-hop paths and vector document evidence."""
        chains_df = graph_res["chains_df"]
        if not chains_df.empty:
            chain_lines = "\n".join([
                f"- Plant: {r['Plant']} | Product: {r['Product']} (Customer: {r['Customer']}) | "
                f"Material: {r['Material']} | Supplier: {r['Supplier']} | PO: {r['PO']} "
                f"(Status: {r['Delivery Status']}, Delay: {r['Delay (Days)']} days, ETA: {r['Expected Date']})"
                for _, r in chains_df.iterrows()
            ])
        else:
            chain_lines = "\n".join([
                f"- ({r['source_label']}) -[{r['relation']}]-> ({r['target_label']}) {r['details']}"
                for _, r in graph_res["triples_df"].head(12).iterrows()
            ])

        doc_lines = "\n".join([
            f"- [{r['doc_id']}] {r['title']} (Sim={r['similarity_score']}): {r['content']}"
            for _, r in vec_docs.iterrows()
        ])

        context = f"""
Verified Multi-Hop Knowledge Graph Paths (Source: ERP Property Graph):
{chain_lines}

Retrieved Supporting Business Documents (Source: TF-IDF Vector Search):
{doc_lines}
"""

        system_prompt = (
            "You are an Enterprise Knowledge Graph & GraphRAG Supply Chain Intelligence Assistant. "
            "Answer the manager's multi-hop question strictly using the verified graph relationships and cited documents provided. "
            "Never invent entities, delays, or relationships not present in the context. "
            "Explicitly cite PO numbers, plant names, suppliers, impacted products/customers, and document IDs [DOC-XX]."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Question:\n{question}\n\nHybrid GraphRAG Evidence:\n{context}"}
            ],
            "stream": False,
            "options": {"temperature": 0.1, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            # Grounded high-fidelity deterministic GraphRAG answer
            if not chains_df.empty:
                all_supps = chains_df[["Supplier", "Material", "Product", "PO", "Delivery Status", "Delay (Days)"]].drop_duplicates()
                supp_bullets = "\n".join([
                    f"- **`{r['Supplier']}`** supplies *{r['Material']}* for **{r['Product']}** "
                    f"(PO `{r['PO']}`: **{r['Delivery Status']}**, Delay: **{r['Delay (Days)']} days**)"
                    for _, r in all_supps.iterrows()
                ])
                delayed = chains_df[chains_df["Delivery Status"] == "DELAYED"]
                delayed_bullets = "\n".join([
                    f"- 🚨 **`{r['Supplier']}`** (`{r['PO']}`): Delayed by **{r['Delay (Days)']} days** — impacts **{r['Product']}** at *{r['Plant']}* (Downstream Customer: `{r['Customer']}`)."
                    for _, r in delayed.iterrows()
                ]) if not delayed.empty else "- No delayed deliveries detected along the traversed graph paths."
            else:
                supp_bullets = "- Refer to the verified graph triples in the Knowledge Graph Explorer."
                delayed_bullets = "- No delayed plant-to-supplier chains matched the selected query."

            doc_cites = "\n".join([
                f"- **`[{r['doc_id']}]`** *{r['title']}* (Cosine Sim: {r['similarity_score']}): {r['content']}"
                for _, r in vec_docs.head(3).iterrows()
            ])
            return f"""### 🕸️ Grounded Hybrid GraphRAG Executive Answer

**1. Multi-Hop Graph Traversal Findings (Suppliers → Materials → Products → Plant):**
{supp_bullets}

**2. Delayed Deliveries & Downstream Customer Impact:**
{delayed_bullets}

**3. Supporting Unstructured Document Evidence (Vector Retrieval):**
{doc_cites}

**4. Recommended Operational Action:**
Per `[DOC-08]` (*Emergency Alternate Sourcing Policy*), delays exceeding 5 days on critical aerospace materials trigger split partial shipment requests or pre-approved secondary sourcing to protect customer SLAs."""

    @staticmethod
    def build_excel_evidence(graph_res: Dict[str, Any], vec_docs: pd.DataFrame) -> bytes:
        buf = io.BytesIO()
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            if not graph_res["chains_df"].empty:
                graph_res["chains_df"].to_excel(writer, sheet_name="Multi-Hop Supply Chains", index=False)
            graph_res["triples_df"].to_excel(writer, sheet_name="Verified Graph Triples", index=False)
            vec_docs.to_excel(writer, sheet_name="Vector Retrieved Docs", index=False)
        return buf.getvalue()

# ==========================================
# STREAMLIT GRAPHRAG WORKBENCH
# ==========================================
st.title("🕸️ Day 69 — Local AI-Powered Knowledge Graph & GraphRAG Assistant 🧠🏭")
st.caption("Entity & Relationship Extraction • Multi-Hop Graph Traversal (Cypher) • Hybrid Graph + Vector RAG • Interactive Knowledge Graph Explorer")

engine = EnterpriseGraphRAGEngine()

with st.sidebar:
    st.header("⚙️ GraphRAG Architecture")
    st.text_input("Local LLM Core", value=f"{MODEL_NAME} (Ollama — Grounded)", disabled=True)
    st.text_input("Graph Store", value="Neo4j Driver Ready" if HAS_NEO4J else "NetworkX Property Graph + Cypher", disabled=True)
    st.text_input("Vector Index", value="Scikit-Learn TF-IDF Cosine Search", disabled=True)

    st.divider()
    st.subheader("🧭 Traversal Parameters")
    max_hops = st.slider("Max Graph Traversal Hops:", min_value=1, max_value=4, value=3, key="sld_hops")
    top_k_docs = st.slider("Vector Search Top-K Docs:", min_value=2, max_value=6, value=3, key="sld_topk_docs")

    st.divider()
    st.subheader("💡 Enterprise Multi-Hop Scenarios")
    sample_queries = [
        "Which suppliers provide materials used in products manufactured by our Hyderabad plant, and which of those suppliers have delayed deliveries?",
        "If Deccan Titanium Alloys Ltd is delayed, which products, plants, and downstream customers are impacted?",
        "Which suppliers support the Pune Heavy Assembly Plant and are their deliveries on time?",
        "What delivery delays affect the Chennai Robotics Plant and its customer Nova Robotics Systems?"
    ]
    selected_sample = st.radio("Choose Question:", sample_queries, key="rad_graph_q")

# Main Query Input
user_question = st.text_area(
    "Ask a Multi-Hop Enterprise Question:",
    value=selected_sample,
    height=75,
    key="txt_graph_q"
)

# Execute Hybrid Retrieval (Graph Traversal + Vector Search)
graph_res = engine.multi_hop_graph_retrieve(user_question, max_hops=max_hops)
vec_docs = engine.vector_search(user_question, top_k=top_k_docs)

# Export Evidence Workbook in Sidebar
with st.sidebar:
    st.divider()
    xl_bytes = engine.build_excel_evidence(graph_res, vec_docs)
    st.download_button(
        "📊 Download GraphRAG Evidence (Excel)",
        data=xl_bytes,
        file_name=f"GraphRAG_Evidence_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        use_container_width=True,
        key="btn_dl_graph_xl"
    )

# Top KPI Telemetry Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Graph Entities", f"{engine.G.number_of_nodes()} Nodes")
k2.metric("Graph Relationships", f"{engine.G.number_of_edges()} Edges")
k3.metric("Traversed Subgraph", f"{len(graph_res['visited_nodes'])} Nodes")
k4.metric("Verified Multi-Hop Paths", f"{len(graph_res['chains_df'])} Chains")
k5.metric("Delayed POs Found", f"{len(graph_res['delayed_chains_df'])} Alerts", delta="Supply Risk" if len(graph_res["delayed_chains_df"]) > 0 else "Clear", delta_color="inverse")

# Tabs
tab_answer, tab_graph, tab_compare, tab_cypher, tab_data = st.tabs([
    "🧠 Grounded GraphRAG Answer",
    "🕸️ Interactive Knowledge Graph",
    "⚖️ Traditional RAG vs. GraphRAG",
    "💻 Multi-Hop Paths & Neo4j Cypher",
    "🗄️ Source ERP & Document Corpus"
])

# ----------------------------------------------------
# TAB 1: GROUNDED HYBRID GRAPHRAG ANSWER
# ----------------------------------------------------
with tab_answer:
    st.subheader("🧠 Hybrid GraphRAG Response (Graph Paths + Vector Documents + Qwen3)")
    if st.button("🚀 Re-Synthesize Answer with Local Qwen3", type="primary", key="btn_run_graphrag"):
        with st.spinner("Traversing knowledge graph, retrieving documents, and grounding Qwen3 response..."):
            st.session_state["graphrag_ans"] = engine.synthesize_graphrag_answer(user_question, graph_res, vec_docs)

    if "graphrag_ans" in st.session_state and st.session_state.get("last_q") == user_question:
        st.markdown(st.session_state["graphrag_ans"])
    else:
        ans = engine.synthesize_graphrag_answer(user_question, graph_res, vec_docs)
        st.session_state["graphrag_ans"] = ans
        st.session_state["last_q"] = user_question
        st.markdown(ans)

    st.divider()
    st.markdown(f"**🔗 Seed Entities Linked from Query:** `{', '.join(graph_res['seed_entities'])}`")
    if not graph_res["chains_df"].empty:
        st.dataframe(graph_res["chains_df"], use_container_width=True)

# ----------------------------------------------------
# TAB 2: INTERACTIVE KNOWLEDGE GRAPH VISUALIZATION
# ----------------------------------------------------
with tab_graph:
    st.subheader("🕸️ Enterprise Knowledge Graph Explorer")
    st.caption("Red edges highlight the verified multi-hop subgraph traversed to answer your active query. Hover over any node to inspect attributes.")
    fig_kg = engine.build_plotly_graph(graph_res["visited_nodes"])
    st.plotly_chart(fig_kg, use_container_width=True, key="fig_enterprise_kg")

# ----------------------------------------------------
# TAB 3: TRADITIONAL VECTOR RAG VS. HYBRID GRAPHRAG
# ----------------------------------------------------
with tab_compare:
    st.subheader("⚖️ Why GraphRAG Beats Traditional Vector RAG on Multi-Hop Questions")
    c_v, c_g = st.columns(2)
    with c_v:
        st.markdown("#### 📄 Traditional Vector RAG Only (Top-K Documents)")
        st.caption("Finds textually similar memos, but cannot traverse BOM → Product → Plant → PO joins across disconnected records.")
        for _, r in vec_docs.iterrows():
            st.info(f"**[{r['doc_id']}] {r['title']}** (Cosine Sim: `{r['similarity_score']}`)  \n{r['content']}")

    with c_g:
        st.markdown("#### 🕸️ Hybrid GraphRAG (Verified Graph Triples + Vector Docs)")
        st.caption("Explicitly traverses relational edges (`Plant ◄─ Product ─► Material ◄─ Supplier ─► PO`) and combines them with document context.")
        if not graph_res["chains_df"].empty:
            st.dataframe(graph_res["chains_df"][["Plant", "Product", "Material", "Supplier", "PO", "Delivery Status", "Delay (Days)"]], use_container_width=True)
        else:
            st.dataframe(graph_res["triples_df"][["source_label", "relation", "target_label", "details"]], use_container_width=True)

# ----------------------------------------------------
# TAB 4: MULTI-HOP TRIPLES & NEO4J CYPHER EQUIVALENT
# ----------------------------------------------------
with tab_cypher:
    st.subheader("💻 Equivalent Neo4j Cypher Multi-Hop Query")
    st.code(graph_res["cypher_query"], language="cypher")

    st.subheader("📋 Extracted & Validated Graph Triples in Active Subgraph")
    st.dataframe(graph_res["triples_df"], use_container_width=True)

# ----------------------------------------------------
# TAB 5: SOURCE ERP TABLES & DOCUMENTS
# ----------------------------------------------------
with tab_data:
    st.subheader("🗄️ Grounded ERP Source Records & Document Corpus")
    t1, t2, t3, t4 = st.tabs(["Plants & Products", "BOM & Materials", "Suppliers & POs", "Enterprise Documents"])
    with t1:
        st.dataframe(engine.tables["plants"], use_container_width=True)
        st.dataframe(engine.tables["products"], use_container_width=True)
    with t2:
        st.dataframe(engine.tables["bom_links"], use_container_width=True)
        st.dataframe(engine.tables["materials"], use_container_width=True)
    with t3:
        st.dataframe(engine.tables["suppliers"], use_container_width=True)
        st.dataframe(engine.tables["purchase_orders"], use_container_width=True)
    with t4:
        st.dataframe(engine.tables["enterprise_documents"], use_container_width=True)
```

## Initial Test & Verification Result

- **Knowledge Graph Scale**: `26` validated entity nodes and `30` directed relationship edges extracted from normalized ERP tables.
- **Featured Multi-Hop Scenario**: *"Which suppliers provide materials used in products manufactured by our Hyderabad plant, and which of those suppliers have delayed deliveries?"*
  - **Seed Entity Linked**: `PLANT-HYD` (*Hyderabad Precision Plant*).
  - **Traditional Vector Search Only** retrieved `DOC-04` (`0.319`), `DOC-05` (`0.135`, unrelated Chennai shipment), and `DOC-08` (`0.096`) — failing to identify all three Hyderabad suppliers or confirm Nippon's on-time status.
  - **Hybrid GraphRAG Multi-Hop Traversal** resolved all 4 verified end-to-end chains across `Plant → Product → Material → Supplier → PO → Customer`:
    1. **`Deccan Titanium Alloys Ltd`** (`PO-HYD-801`, **DELAYED +9 days**) — supplies *Aerospace Titanium Alloy Rods* for both *Aero Turbine Valve Assembly* (`AeroJet Propulsion Corp`) and *High-Speed CNC Spindle Unit* (`Titan Precision Machine`).
    2. **`Apex Polymer Seals Pvt Ltd`** (`PO-HYD-803`, **DELAYED +6 days**) — supplies *High-Temp Viton Seal Kits* for *Aero Turbine Valve Assembly* (`AeroJet Propulsion Corp`).
    3. **`Nippon Ceramic Bearings Co`** (`PO-HYD-802`, **ON_TIME, 0 days**) — supplies *Ceramic High-RPM Bearings* for *High-Speed CNC Spindle Unit* (`Titan Precision Machine`).
- **Excel Evidence Export**: Compiled 3-sheet `.xlsx` audit workbook cleanly in memory (`8,382 bytes`).

## Important Limitations

- In-memory NetworkX property graphs are ideal for local prototypes and departmental subgraphs; enterprise-wide deployments spanning millions of nodes require native graph databases (Neo4j, Amazon Neptune, or TigerGraph).
- Lexical entity linking works cleanly for canonical ERP names; ambiguous enterprise phrasing benefits from dense bi-encoder entity linking or schema-validated LLM Cypher generation.
- Document search uses TF-IDF cosine similarity for zero-dependency offline execution; dense neural embeddings (Sentence Transformers + ChromaDB) further improve paraphrase recall.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4ed9cf07-dac9-4b05-8e9a-5bb12fdcec40" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/762e6697-9bc6-499d-bd42-b29907b44cb6" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/73471528-72c5-409d-b47f-c94fdeeef8a8" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/9373cba8-cef8-4d57-b535-77cd21c5c98a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a78f1c4b-11c0-4e37-9023-26b706687a02" />






