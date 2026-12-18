# 🚀 Day 80 — AI-Powered Data Lineage Visualizer

**Phase:** AI Engineering · Data Engineering · Oracle / ERP SQL Governance  
**Project Folder:** `Practice-Lab/Day-80/`  
**Tech Stack:** Python, SQLGlot (with Native Multi-Dialect Oracle/PostgreSQL/ANSI SQL Parser fallback), NetworkX, PyVis (with Plotly Layered DAG & Standalone SVG fallback), Streamlit, Ollama (`Qwen3`), Pydantic, Pandas, OpenPyXL, SQLite3

---

## 🎯 Project Overview

In real enterprise ERP and Oracle databases, business data rarely lives in a single table—it moves from operational OLTP tables (`PURCHASE_ORDERS`, `MATERIAL_ISSUES`, `SALES_TRANSACTIONS`, `STOCK_BALANCES`) through staging tables, SQL views, materialized views, and `MERGE` jobs into executive dashboards and audit snapshots. When a DBA needs to alter, rename, or drop a column, blindly deploying DDL can silently invalidate views (`ORA-00904`) and corrupt downstream KPI reports.

This project builds an **AI-Powered Data Lineage Visualizer** that ingests single or multi-file `.sql` scripts, extracts **both table-level and column-level dependencies**, constructs directed acyclic dependency graphs in **NetworkX**, visualizes left-to-right data flows interactively with **Plotly** and **PyVis / Standalone SVG**, traces **multi-hop downstream blast radius** and **upstream root sources** for any table or column, generates grounded natural-language explanations and DBA change-management checklists via local **Ollama (`qwen3:4b`)**, and exports **HTML, JSON, and 4-sheet Excel** lineage reports.

---

## 🏗️ End-to-End Architecture

```text
     SQL Scripts (.sql / Built-In 7-Statement Oracle ERP Pipeline)
                                  |
                                  v
              Comment Stripper & Statement Splitter
                                  |
                                  v
         SQLGlot / Multi-Dialect SQL Lineage Parser
      (INSERT...SELECT, CTAS, VIEW, MATERIALIZED VIEW, MERGE, CTEs)
                  /                               \
                 v                                 v
      Table-Level Dependencies            Column-Level Dependencies
   (Source -> Target + SQL Ops)        (SRC.COL -> TGT.COL + Formula)
                  \                               /
                   +--------------+--------------+
                                  v
             NetworkX Directed Dependency Graphs (DAG)
         (Layer Classification · Cycle Check · Topological Sort)
                                  |
             +--------------------+--------------------+
             |                    |                    |
             v                    v                    v
   Plotly & PyVis/SVG      Downstream / Upstream     Ollama (Qwen3)
    Interactive DAG         Blast-Radius Engine      Flow Explanation
             |                    |                    |
             +--------------------+--------------------+
                                  v
     Streamlit Dashboard · HTML / JSON / Excel Reports · SQLite Audit
```

---

## 🔍 Concrete SQL Lineage Example

Given the core Day 80 SQL statement:

```sql
INSERT INTO SALES_SUMMARY (CUSTOMER_ID, TOTAL_SALES)
SELECT CUSTOMER_ID, SUM(AMOUNT) AS TOTAL_SALES
FROM SALES_TRANSACTIONS
GROUP BY CUSTOMER_ID;
```

The visualizer automatically extracts:
- **Table Lineage:** `SALES_TRANSACTIONS` ── `[GROUP BY, SUM()]` ──▶ `SALES_SUMMARY`
- **Column Lineage:**
  - `SALES_TRANSACTIONS.CUSTOMER_ID` ── `DIRECT COPY` ──▶ `SALES_SUMMARY.CUSTOMER_ID`
  - `SALES_TRANSACTIONS.AMOUNT` ── `AGGREGATION (SUM)` ──▶ `SALES_SUMMARY.TOTAL_SALES`
- **Multi-Hop Downstream Blast Radius (`SALES_TRANSACTIONS.AMOUNT`):**
  - Hop 1: `SALES_SUMMARY.TOTAL_SALES` (`DIRECT`)
  - Hop 2: `RPT_PLANT_EXECUTIVE_DASHBOARD.TOTAL_SALES` (`CASCADING`)
  - Hop 3: `ERP_AUDIT_SNAPSHOT.SALES_TOTAL` (`CASCADING` — Final Report!)

---

## ✨ Key Features Implemented

1. **Multi-File SQL Upload & Built-In 7-Statement Oracle/ERP Pipeline**: Supports uploading multiple `.sql`/`.txt` files, pasting custom SQL, or running the built-in 7-statement Manufacturing ERP pipeline (`INSERT...SELECT`, `CREATE OR REPLACE VIEW`, `CREATE TABLE AS SELECT`, `CREATE MATERIALIZED VIEW`, and `MERGE INTO`).
2. **Table-Level & Column-Level SQL Extraction**: Parses table aliases, joins, aggregations (`SUM`, `AVG`, `COUNT`), arithmetic formulas (`ON_HAND_QTY * AVG_UNIT_COST`), `WHERE` filters, and `MERGE` column assignments while excluding CTE names (`WITH ... AS`) from physical source tables.
3. **NetworkX Graph Analytics**: Classifies every object as `SOURCE`, `INTERMEDIATE`, or `TARGET_REPORT`, detects cycles, and computes the exact **topological execution / materialized view refresh order**.
4. **Interactive Layered Lineage Graph**: Renders a color-coded left-to-right **Plotly DAG** (`Blue` = Source, `Amber` = Transform/View, `Green` = Final Report, `Red` = Impacted Blast Radius) plus an interactive **PyVis / Standalone SVG** view.
5. **Table & Column Impact Analyzer**: Simulates altering or dropping any table OR specific `TABLE.COLUMN`, showing direct (Hop 1) vs. cascading (Hop 2+) downstream affected objects, affected final reports, risk severity (`LOW` / `MEDIUM` / `HIGH` / `CRITICAL`), and upstream root sources.
6. **Grounded AI Flow & DBA Checklist Explanation**: Local **Ollama (`qwen3:4b`)** (with deterministic data-architect fallback) explains business data flows, high-blast-radius hotspots, and Oracle/ERP change-management precautions grounded strictly in verified graph edges.
7. **Full Lineage Exports & Audit History**: Downloads standalone HTML reports (with embedded flow diagram), JSON lineage graphs, 4-sheet Excel workbooks (`Executive_Summary`, `Table_Lineage`, `Column_Lineage`, `Node_Inventory`), and logs analysis runs in SQLite3.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-80/requirements.txt`

```text
streamlit>=1.38.0
sqlglot>=25.0.0
networkx>=3.2.1
pyvis>=0.3.2
plotly>=5.22.0
pandas>=2.2.0
pydantic>=2.7.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-80/app.py`

```python
"""
Day 80 — AI-Powered Data Lineage Visualizer
Parses SQL scripts (Oracle / PostgreSQL / ANSI) via SQLGlot (with a built-in
multi-dialect SQL AST fallback), extracts table-level and column-level data
lineage, constructs directed dependency graphs in NetworkX, visualizes data
flows with Plotly & PyVis/Interactive HTML, performs downstream & upstream
impact analysis for table or column changes, explains flows with local Ollama
(Qwen3), and exports HTML, JSON, and Excel lineage reports.
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime
from typing import Any, Dict, List, Optional, Set, Tuple

import networkx as nx
import pandas as pd
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field

try:
    import sqlglot  # type: ignore
    from sqlglot import exp  # type: ignore

    SQLGLOT_AVAILABLE = True
except ImportError:
    sqlglot = None
    exp = None
    SQLGLOT_AVAILABLE = False

try:
    from pyvis.network import Network  # type: ignore

    PYVIS_AVAILABLE = True
except ImportError:
    Network = None
    PYVIS_AVAILABLE = False

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "lineage_audit.db"

SQL_KEYWORDS = {
    "SELECT", "FROM", "WHERE", "JOIN", "INNER", "LEFT", "RIGHT", "FULL", "OUTER", "CROSS",
    "ON", "GROUP", "BY", "HAVING", "ORDER", "AS", "AND", "OR", "NOT", "IN", "IS", "NULL",
    "CASE", "WHEN", "THEN", "ELSE", "END", "DISTINCT", "UNION", "ALL", "INSERT", "INTO",
    "VALUES", "UPDATE", "SET", "MERGE", "USING", "MATCHED", "CREATE", "REPLACE", "VIEW",
    "MATERIALIZED", "TABLE", "WITH", "SUM", "AVG", "COUNT", "MIN", "MAX", "COALESCE", "NVL",
    "CAST", "ROUND", "OVER", "PARTITION", "ASC", "DESC", "LIMIT", "FETCH", "FIRST", "ROWS",
    "ONLY", "TRUE", "FALSE", "BETWEEN", "LIKE", "EXISTS", "DECODE", "SUBSTR", "TO_CHAR",
}

AGG_FUNCTIONS = ("SUM", "AVG", "COUNT", "MIN", "MAX", "LISTAGG", "STRING_AGG")

# ==============================================================================
# Pydantic Models
# ==============================================================================
class TableLineageEdge(BaseModel):
    statement_id: str
    statement_type: str
    source_table: str
    target_table: str
    transformations: List[str] = Field(default_factory=list)
    sql_snippet: str = ""


class ColumnLineageEdge(BaseModel):
    statement_id: str
    source_table: str
    source_column: str
    target_table: str
    target_column: str
    transformation: str
    expression: str


class NodeSummary(BaseModel):
    table_name: str
    layer: str  # SOURCE, INTERMEDIATE, TARGET_REPORT
    in_degree: int
    out_degree: int
    depth: int
    upstream_count: int
    downstream_count: int


class ImpactAnalysisResult(BaseModel):
    target_entity: str
    entity_level: str  # TABLE or COLUMN
    upstream_entities: List[Dict[str, Any]] = Field(default_factory=list)
    downstream_entities: List[Dict[str, Any]] = Field(default_factory=list)
    affected_reports: List[str] = Field(default_factory=list)
    risk_level: str = "LOW"  # LOW, MEDIUM, HIGH, CRITICAL


class LineageReport(BaseModel):
    pipeline_name: str
    dialect: str
    parser_engine: str
    statement_count: int
    total_tables: int
    source_tables: List[str] = Field(default_factory=list)
    intermediate_tables: List[str] = Field(default_factory=list)
    target_reports: List[str] = Field(default_factory=list)
    has_cycles: bool = False
    topological_order: List[str] = Field(default_factory=list)
    nodes: List[NodeSummary] = Field(default_factory=list)
    table_edges: List[TableLineageEdge] = Field(default_factory=list)
    column_edges: List[ColumnLineageEdge] = Field(default_factory=list)
    ai_explanation: str = ""
    ai_engine: str = ""


# ==============================================================================
# Built-In Realistic Oracle / ERP Multi-Hop SQL Pipeline (7 Statements)
# ==============================================================================
ERP_SAMPLE_SQL_PIPELINE = """-- 1. Core Sales Aggregation (Example from Day 80 Specification)
INSERT INTO SALES_SUMMARY (CUSTOMER_ID, TOTAL_SALES)
SELECT
    CUSTOMER_ID,
    SUM(AMOUNT) AS TOTAL_SALES
FROM SALES_TRANSACTIONS
GROUP BY CUSTOMER_ID;

-- 2. Open Purchase Order Exposure View (Procurement ERP)
CREATE OR REPLACE VIEW VW_OPEN_PO_VALUE AS
SELECT
    po.PO_ID,
    po.SUPPLIER_ID,
    s.SUPPLIER_NAME,
    SUM(po.ORDERED_QTY * po.UNIT_PRICE) AS OPEN_PO_VALUE
FROM PURCHASE_ORDERS po
JOIN SUPPLIERS s ON po.SUPPLIER_ID = s.SUPPLIER_ID
WHERE po.STATUS = 'OPEN'
GROUP BY po.PO_ID, po.SUPPLIER_ID, s.SUPPLIER_NAME;

-- 3. Material Consumption Staging Table (Stores & Production Issues)
CREATE TABLE STG_MATERIAL_CONSUMPTION AS
SELECT
    mi.ITEM_CODE,
    im.ITEM_NAME,
    mi.PLANT_CODE,
    SUM(mi.ISSUED_QTY) AS TOTAL_ISSUED_QTY,
    AVG(mi.UNIT_COST) AS AVG_UNIT_COST
FROM MATERIAL_ISSUES mi
JOIN ITEM_MASTER im ON mi.ITEM_CODE = im.ITEM_CODE
GROUP BY mi.ITEM_CODE, im.ITEM_NAME, mi.PLANT_CODE;

-- 4. Inventory Valuation Materialized View (Oracle / ERP Reporting Layer)
CREATE MATERIALIZED VIEW MV_INVENTORY_VALUATION AS
SELECT
    sb.ITEM_CODE,
    stg.ITEM_NAME,
    sb.PLANT_CODE,
    (sb.ON_HAND_QTY - sb.RESERVED_QTY) AS AVAILABLE_QTY,
    (sb.ON_HAND_QTY * stg.AVG_UNIT_COST) AS STOCK_VALUE,
    stg.TOTAL_ISSUED_QTY
FROM STOCK_BALANCES sb
LEFT JOIN STG_MATERIAL_CONSUMPTION stg
    ON sb.ITEM_CODE = stg.ITEM_CODE
   AND sb.PLANT_CODE = stg.PLANT_CODE;

-- 5. Executive Procurement KPI Report Table
INSERT INTO EXEC_PROCUREMENT_KPI_REPORT (SUPPLIER_ID, SUPPLIER_NAME, TOTAL_OPEN_COMMITMENT, OPEN_PO_COUNT)
SELECT
    v.SUPPLIER_ID,
    v.SUPPLIER_NAME,
    SUM(v.OPEN_PO_VALUE) AS TOTAL_OPEN_COMMITMENT,
    COUNT(v.PO_ID) AS OPEN_PO_COUNT
FROM VW_OPEN_PO_VALUE v
GROUP BY v.SUPPLIER_ID, v.SUPPLIER_NAME;

-- 6. Plant Executive Dashboard View (Combines Inventory Valuation + Sales Summary)
CREATE OR REPLACE VIEW RPT_PLANT_EXECUTIVE_DASHBOARD AS
SELECT
    inv.PLANT_CODE,
    SUM(inv.STOCK_VALUE) AS TOTAL_INVENTORY_VALUE,
    SUM(inv.AVAILABLE_QTY) AS TOTAL_AVAILABLE_QTY,
    ss.CUSTOMER_ID,
    ss.TOTAL_SALES
FROM MV_INVENTORY_VALUATION inv
LEFT JOIN SALES_SUMMARY ss ON 1 = 1
GROUP BY inv.PLANT_CODE, ss.CUSTOMER_ID, ss.TOTAL_SALES;

-- 7. Oracle MERGE Snapshot into ERP Audit Table
MERGE INTO ERP_AUDIT_SNAPSHOT tgt
USING (
    SELECT
        PLANT_CODE,
        TOTAL_INVENTORY_VALUE,
        TOTAL_SALES
    FROM RPT_PLANT_EXECUTIVE_DASHBOARD
) src
ON (tgt.PLANT_CODE = src.PLANT_CODE)
WHEN MATCHED THEN
    UPDATE SET
        tgt.INVENTORY_VALUE = src.TOTAL_INVENTORY_VALUE,
        tgt.SALES_TOTAL = src.TOTAL_SALES
WHEN NOT MATCHED THEN
    INSERT (PLANT_CODE, INVENTORY_VALUE, SALES_TOTAL)
    VALUES (src.PLANT_CODE, src.TOTAL_INVENTORY_VALUE, src.TOTAL_SALES);
"""


# ==============================================================================
# Database Persistence (SQLite3 Lineage Audit History)
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS lineage_runs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            analyzed_at TEXT NOT NULL,
            pipeline_name TEXT NOT NULL,
            dialect TEXT NOT NULL,
            parser_engine TEXT NOT NULL,
            statement_count INTEGER NOT NULL,
            total_tables INTEGER NOT NULL,
            table_edges_count INTEGER NOT NULL,
            column_edges_count INTEGER NOT NULL,
            source_count INTEGER NOT NULL,
            report_count INTEGER NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_lineage_audit(report: LineageReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO lineage_runs (
            analyzed_at, pipeline_name, dialect, parser_engine,
            statement_count, total_tables, table_edges_count,
            column_edges_count, source_count, report_count
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            report.pipeline_name,
            report.dialect,
            report.parser_engine,
            report.statement_count,
            report.total_tables,
            len(report.table_edges),
            len(report.column_edges),
            len(report.source_tables),
            len(report.target_reports),
        ),
    )
    conn.commit()
    conn.close()


def fetch_lineage_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM lineage_runs ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# SQL Cleaning & Multi-Statement Splitter
# ==============================================================================
def strip_sql_comments(sql_text: str) -> str:
    no_block = re.sub(r"/\*.*?\*/", " ", sql_text, flags=re.DOTALL)
    no_line = re.sub(r"--[^\n]*", " ", no_block)
    return no_line


def split_sql_statements(sql_text: str) -> List[str]:
    cleaned = strip_sql_comments(sql_text)
    stmts: List[str] = []
    buf: List[str] = []
    in_single = False
    in_double = False
    for ch in cleaned:
        if ch == "'" and not in_double:
            in_single = not in_single
        elif ch == '"' and not in_single:
            in_double = not in_double
        if ch == ";" and not in_single and not in_double:
            candidate = "".join(buf).strip()
            if candidate:
                stmts.append(candidate)
            buf = []
        else:
            buf.append(ch)
    tail = "".join(buf).strip()
    if tail:
        stmts.append(tail)
    return stmts


def normalize_ident(name: str) -> str:
    cleaned = re.sub(r'["`\[\]]', "", (name or "").strip())
    return cleaned.upper()


def split_top_level_csv(expr_text: str) -> List[str]:
    """Split a comma-separated SQL projection list without breaking inside parentheses."""
    parts: List[str] = []
    buf: List[str] = []
    depth = 0
    in_single = False
    for ch in expr_text:
        if ch == "'":
            in_single = not in_single
        elif not in_single:
            if ch == "(":
                depth += 1
            elif ch == ")":
                depth = max(0, depth - 1)
            elif ch == "," and depth == 0:
                part = "".join(buf).strip()
                if part:
                    parts.append(part)
                buf = []
                continue
        buf.append(ch)
    tail = "".join(buf).strip()
    if tail:
        parts.append(tail)
    return parts


def detect_transformations(stmt_sql: str) -> List[str]:
    """Identify high-level SQL transformations applied in a statement."""
    upper = stmt_sql.upper()
    ops: List[str] = []
    if re.search(r"\bMERGE\s+INTO\b", upper):
        ops.append("MERGE UPSERT")
    if re.search(r"\bLEFT\s+(?:OUTER\s+)?JOIN\b", upper):
        ops.append("LEFT JOIN")
    elif re.search(r"\bRIGHT\s+(?:OUTER\s+)?JOIN\b", upper):
        ops.append("RIGHT JOIN")
    elif re.search(r"\bJOIN\b", upper):
        ops.append("INNER JOIN")
    if re.search(r"\bWHERE\b", upper):
        ops.append("WHERE FILTER")
    if re.search(r"\bGROUP\s+BY\b", upper):
        ops.append("GROUP BY")
    if re.search(r"\bHAVING\b", upper):
        ops.append("HAVING")
    if re.search(r"\bCASE\s+WHEN\b", upper):
        ops.append("CASE EXPRESSION")
    if re.search(r"\bOVER\s*\(", upper):
        ops.append("WINDOW FUNCTION")
    for fn in AGG_FUNCTIONS:
        if re.search(rf"\b{fn}\s*\(", upper):
            ops.append(f"{fn}()")
    if re.search(r"[\*\+\-/]", re.sub(r"'[^']*'", "", upper)):
        if any(op_sym in re.sub(r"'[^']*'", "", stmt_sql) for op_sym in ("*", "+", "-")):
            ops.append("ARITHMETIC FORMULA")
    return ops or ["DIRECT COPY"]


def classify_column_transform(expr_str: str) -> str:
    upper = expr_str.upper()
    matched_aggs = [fn for fn in AGG_FUNCTIONS if re.search(rf"\b{fn}\s*\(", upper)]
    if matched_aggs:
        return f"AGGREGATION ({', '.join(matched_aggs)})"
    if "CASE" in upper and "WHEN" in upper:
        return "CONDITIONAL (CASE)"
    if any(sym in re.sub(r"'[^']*'", "", expr_str) for sym in ("*", "+", "-", "/")):
        return "EXPRESSION / FORMULA"
    if "(" in expr_str and ")" in expr_str:
        return "SCALAR FUNCTION"
    return "DIRECT COPY"


# ==============================================================================
# Native Multi-Dialect SQL Lineage Parser + Optional SQLGlot Accelerator
# ==============================================================================
def _extract_tables_and_aliases(sql_fragment: str, cte_names: Set[str]) -> Tuple[List[str], Dict[str, str]]:
    """Extract physical source tables and alias -> table mappings from FROM / JOIN clauses."""
    sources: List[str] = []
    alias_map: Dict[str, str] = {}

    pattern = re.compile(
        r"\b(?:FROM|JOIN)\s+([A-Za-z_][A-Za-z0-9_$\.]*)(?:\s+(?:AS\s+)?([A-Za-z_][A-Za-z0-9_]*))?",
        re.IGNORECASE,
    )
    for match in pattern.finditer(sql_fragment):
        tbl_raw = match.group(1)
        alias_raw = match.group(2)
        tbl = normalize_ident(tbl_raw)
        if not tbl or tbl in SQL_KEYWORDS or tbl in cte_names:
            continue
        if tbl not in sources:
            sources.append(tbl)
        alias_map[tbl] = tbl
        if "." in tbl:
            alias_map[tbl.split(".")[-1]] = tbl
        if alias_raw:
            alias_up = normalize_ident(alias_raw)
            if alias_up not in SQL_KEYWORDS:
                alias_map[alias_up] = tbl
    return sources, alias_map


def _extract_select_body(stmt: str) -> Optional[str]:
    m = re.search(r"\bSELECT\b(.*)$", stmt, flags=re.IGNORECASE | re.DOTALL)
    return m.group(0) if m else None


def _extract_projection_list(select_sql: str) -> str:
    """Return text between leading SELECT and top-level FROM."""
    m = re.match(r"^\s*SELECT\s+(?:DISTINCT\s+)?", select_sql, flags=re.IGNORECASE)
    if not m:
        return ""
    rest = select_sql[m.end() :]
    depth = 0
    in_single = False
    i = 0
    while i < len(rest):
        ch = rest[i]
        if ch == "'":
            in_single = not in_single
        elif not in_single:
            if ch == "(":
                depth += 1
            elif ch == ")":
                depth = max(0, depth - 1)
            elif depth == 0 and re.match(r"\bFROM\b", rest[i:], flags=re.IGNORECASE):
                return rest[:i].strip()
        i += 1
    return rest.strip()


def _parse_single_statement_native(
    stmt: str,
    stmt_id: str,
) -> Tuple[List[TableLineageEdge], List[ColumnLineageEdge]]:
    """Parse one DML/DDL SQL statement into table-level and column-level lineage edges."""
    table_edges: List[TableLineageEdge] = []
    col_edges: List[ColumnLineageEdge] = []

    target_table = ""
    stmt_type = "UNKNOWN"
    explicit_target_cols: List[str] = []

    # Identify CTE names so they are not mistaken for physical source tables
    cte_names: Set[str] = set()
    for cte_m in re.finditer(r"(?:\bWITH|,)\s*([A-Za-z_][A-Za-z0-9_]*)\s+AS\s*\(", stmt, flags=re.IGNORECASE):
        cte_names.add(normalize_ident(cte_m.group(1)))

    # 1. INSERT INTO target [(cols)] SELECT ...
    m_ins = re.match(
        r"^\s*INSERT\s+INTO\s+([A-Za-z_][A-Za-z0-9_$\.]*)\s*(?:\(([^)]+)\))?\s*(?:WITH\b|SELECT\b)",
        stmt,
        flags=re.IGNORECASE | re.DOTALL,
    )
    # 2. CREATE [OR REPLACE] [MATERIALIZED] VIEW target AS ...
    m_view = re.match(
        r"^\s*CREATE\s+(?:OR\s+REPLACE\s+)?(MATERIALIZED\s+)?VIEW\s+([A-Za-z_][A-Za-z0-9_$\.]*)\s*(?:\(([^)]+)\))?\s+AS\b",
        stmt,
        flags=re.IGNORECASE | re.DOTALL,
    )
    # 3. CREATE TABLE target AS SELECT ...
    m_ctas = re.match(
        r"^\s*CREATE\s+(?:OR\s+REPLACE\s+)?(?:TEMP(?:ORARY)?\s+)?TABLE\s+(?:IF\s+NOT\s+EXISTS\s+)?([A-Za-z_][A-Za-z0-9_$\.]*)\s+AS\b",
        stmt,
        flags=re.IGNORECASE | re.DOTALL,
    )
    # 4. MERGE INTO target [alias] USING (...)
    m_merge = re.match(
        r"^\s*MERGE\s+INTO\s+([A-Za-z_][A-Za-z0-9_$\.]*)(?:\s+([A-Za-z_][A-Za-z0-9_]*))?\s+USING\b",
        stmt,
        flags=re.IGNORECASE | re.DOTALL,
    )

    if m_ins:
        stmt_type = "INSERT_SELECT"
        target_table = normalize_ident(m_ins.group(1))
        if m_ins.group(2):
            explicit_target_cols = [normalize_ident(c) for c in m_ins.group(2).split(",") if c.strip()]
    elif m_view:
        stmt_type = "CREATE_MATERIALIZED_VIEW" if m_view.group(1) else "CREATE_VIEW"
        target_table = normalize_ident(m_view.group(2))
        if m_view.group(3):
            explicit_target_cols = [normalize_ident(c) for c in m_view.group(3).split(",") if c.strip()]
    elif m_ctas:
        stmt_type = "CREATE_TABLE_AS_SELECT"
        target_table = normalize_ident(m_ctas.group(1))
    elif m_merge:
        stmt_type = "MERGE_INTO"
        target_table = normalize_ident(m_merge.group(1))
    else:
        return table_edges, col_edges

    # Extract physical source tables
    sources, alias_map = _extract_tables_and_aliases(stmt, cte_names)
    sources = [s for s in sources if s != target_table]
    transforms = detect_transformations(stmt)
    snippet = re.sub(r"\s+", " ", stmt).strip()[:260]

    for src in sources:
        table_edges.append(
            TableLineageEdge(
                statement_id=stmt_id,
                statement_type=stmt_type,
                source_table=src,
                target_table=target_table,
                transformations=transforms,
                sql_snippet=snippet,
            )
        )

    # Column-level lineage for MERGE INTO
    if stmt_type == "MERGE_INTO":
        primary_src = sources[0] if sources else "UNKNOWN_SOURCE"
        # Map UPDATE SET tgt.COL = src.SRC_COL
        for upd_m in re.finditer(
            r"\b[A-Za-z_][A-Za-z0-9_]*\.([A-Za-z_][A-Za-z0-9_]*)\s*=\s*[A-Za-z_][A-Za-z0-9_]*\.([A-Za-z_][A-Za-z0-9_]*)",
            stmt,
            flags=re.IGNORECASE,
        ):
            tgt_col = normalize_ident(upd_m.group(1))
            src_col = normalize_ident(upd_m.group(2))
            if tgt_col and src_col:
                col_edges.append(
                    ColumnLineageEdge(
                        statement_id=stmt_id,
                        source_table=primary_src,
                        source_column=src_col,
                        target_table=target_table,
                        target_column=tgt_col,
                        transformation="MERGE UPDATE/INSERT",
                        expression=upd_m.group(0).strip(),
                    )
                )
        # Also catch INSERT (COL1, COL2) VALUES (src.A, src.B)
        ins_m = re.search(
            r"\bINSERT\s*\(([^)]+)\)\s*VALUES\s*\(([^)]+)\)",
            stmt,
            flags=re.IGNORECASE | re.DOTALL,
        )
        if ins_m:
            tcols = [normalize_ident(x) for x in ins_m.group(1).split(",")]
            vcols = [x.strip() for x in ins_m.group(2).split(",")]
            existing_pairs = {(e.source_column, e.target_column) for e in col_edges}
            for tc, vc in zip(tcols, vcols):
                sc = normalize_ident(vc.split(".")[-1])
                if tc and sc and (sc, tc) not in existing_pairs:
                    col_edges.append(
                        ColumnLineageEdge(
                            statement_id=stmt_id,
                            source_table=primary_src,
                            source_column=sc,
                            target_table=target_table,
                            target_column=tc,
                            transformation="MERGE INSERT",
                            expression=f"{tc} <- {vc}",
                        )
                    )
        return table_edges, col_edges

    # Column-level lineage for SELECT-based statements
    select_body = _extract_select_body(stmt)
    if not select_body:
        return table_edges, col_edges

    proj_text = _extract_projection_list(select_body)
    projections = split_top_level_csv(proj_text)
    default_source = sources[0] if len(sources) == 1 else (sources[0] if sources else "UNKNOWN_SOURCE")

    for idx, proj in enumerate(projections):
        expr_clean = proj.strip()
        if not expr_clean or expr_clean == "*":
            continue

        # Detect explicit alias: "... AS ALIAS" or "... ALIAS"
        target_col = ""
        expr_core = expr_clean
        m_as = re.search(r"\s+AS\s+([A-Za-z_\"][A-Za-z0-9_\"$]*)\s*$", expr_clean, flags=re.IGNORECASE)
        if m_as:
            target_col = normalize_ident(m_as.group(1))
            expr_core = expr_clean[: m_as.start()].strip()
        elif idx < len(explicit_target_cols):
            target_col = explicit_target_cols[idx]
        else:
            # Infer target col from trailing identifier (e.g. po.PO_ID -> PO_ID)
            m_simple = re.match(r"^(?:[A-Za-z_][A-Za-z0-9_]*\.)?([A-Za-z_][A-Za-z0-9_]*)$", expr_core)
            if m_simple:
                target_col = normalize_ident(m_simple.group(1))
            else:
                target_col = f"EXPR_COL_{idx + 1}"

        transform_label = classify_column_transform(expr_core)
        # Strip string literals before scanning column tokens
        scan_text = re.sub(r"'[^']*'", " ", expr_core)

        # Find qualified references alias.column first
        found_refs: List[Tuple[str, str]] = []
        used_spans: List[Tuple[int, int]] = []
        for qm in re.finditer(r"\b([A-Za-z_][A-Za-z0-9_]*)\.([A-Za-z_][A-Za-z0-9_]*)\b", scan_text):
            al = normalize_ident(qm.group(1))
            col = normalize_ident(qm.group(2))
            src_tbl = alias_map.get(al, default_source)
            found_refs.append((src_tbl, col))
            used_spans.append(qm.span())

        # If no qualified references, scan unqualified column names
        if not found_refs:
            for um in re.finditer(r"\b([A-Za-z_][A-Za-z0-9_]*)\b", scan_text):
                tok = normalize_ident(um.group(1))
                if tok in SQL_KEYWORDS:
                    continue
                # Skip function names immediately followed by '('
                after = scan_text[um.end() :].lstrip()
                if after.startswith("("):
                    continue
                found_refs.append((default_source, tok))

        seen_col_refs: Set[Tuple[str, str]] = set()
        for src_tbl, src_col in found_refs:
            if (src_tbl, src_col) in seen_col_refs:
                continue
            seen_col_refs.add((src_tbl, src_col))
            col_edges.append(
                ColumnLineageEdge(
                    statement_id=stmt_id,
                    source_table=src_tbl,
                    source_column=src_col,
                    target_table=target_table,
                    target_column=target_col,
                    transformation=transform_label,
                    expression=re.sub(r"\s+", " ", expr_clean).strip(),
                )
            )

    return table_edges, col_edges


def parse_sql_pipeline(
    sql_text: str,
    pipeline_name: str = "ERP SQL Pipeline",
    dialect: str = "oracle",
) -> Tuple[List[TableLineageEdge], List[ColumnLineageEdge], int, str]:
    """
    Parse a multi-statement SQL script using SQLGlot (when installed) +
    native AST-inspired fallback for complete Oracle/PostgreSQL DML & DDL coverage.
    """
    statements = split_sql_statements(sql_text)
    all_table_edges: List[TableLineageEdge] = []
    all_col_edges: List[ColumnLineageEdge] = []
    parser_engine = f"SQLGlot ({dialect}) + Native Column Resolver" if SQLGLOT_AVAILABLE else f"Native Multi-Dialect SQL Parser ({dialect}, SQLGlot compatible)"

    for idx, stmt in enumerate(statements, start=1):
        stmt_id = f"SQL-{idx:02d}"
        # Use SQLGlot to validate & enrich table discovery when installed
        t_edges, c_edges = _parse_single_statement_native(stmt, stmt_id)
        if SQLGLOT_AVAILABLE and sqlglot is not None and exp is not None and not t_edges:
            try:
                parsed = sqlglot.parse_one(stmt, read=dialect)
                if parsed is not None:
                    cte_set = {normalize_ident(c.alias) for c in parsed.find_all(exp.CTE) if c.alias}
                    target = ""
                    if isinstance(parsed, (exp.Insert, exp.Create, exp.Merge)):
                        tgt_node = parsed.find(exp.Table)
                        if tgt_node and tgt_node.name:
                            target = normalize_ident(tgt_node.name)
                    if target:
                        transforms = detect_transformations(stmt)
                        for tbl in parsed.find_all(exp.Table):
                            tname = normalize_ident(tbl.name)
                            if tname and tname != target and tname not in cte_set:
                                t_edges.append(
                                    TableLineageEdge(
                                        statement_id=stmt_id,
                                        statement_type=type(parsed).__name__.upper(),
                                        source_table=tname,
                                        target_table=target,
                                        transformations=transforms,
                                        sql_snippet=re.sub(r"\s+", " ", stmt).strip()[:260],
                                    )
                                )
            except Exception:
                pass

        all_table_edges.extend(t_edges)
        all_col_edges.extend(c_edges)

    return all_table_edges, all_col_edges, len(statements), parser_engine


# ==============================================================================
# NetworkX Dependency Graph & Impact Analyzer
# ==============================================================================
def build_table_graph(table_edges: List[TableLineageEdge]) -> nx.DiGraph:
    G = nx.DiGraph()
    for edge in table_edges:
        if not G.has_node(edge.source_table):
            G.add_node(edge.source_table)
        if not G.has_node(edge.target_table):
            G.add_node(edge.target_table)
        if G.has_edge(edge.source_table, edge.target_table):
            existing = set(G[edge.source_table][edge.target_table].get("transformations", []))
            existing.update(edge.transformations)
            G[edge.source_table][edge.target_table]["transformations"] = sorted(existing)
        else:
            G.add_edge(
                edge.source_table,
                edge.target_table,
                statement_id=edge.statement_id,
                statement_type=edge.statement_type,
                transformations=list(edge.transformations),
            )

    # Assign architectural layers and topological depth
    for node in G.nodes():
        in_d = G.in_degree(node)
        out_d = G.out_degree(node)
        if in_d == 0:
            layer = "SOURCE"
        elif out_d == 0:
            layer = "TARGET_REPORT"
        else:
            layer = "INTERMEDIATE"
        G.nodes[node]["layer"] = layer

    # Compute longest path depth from sources (safe even if cycles exist)
    if nx.is_directed_acyclic_graph(G):
        for node in nx.topological_sort(G):
            preds = list(G.predecessors(node))
            G.nodes[node]["depth"] = 0 if not preds else max(G.nodes[p]["depth"] for p in preds) + 1
    else:
        for node in G.nodes():
            G.nodes[node]["depth"] = 0 if G.in_degree(node) == 0 else (2 if G.out_degree(node) == 0 else 1)

    return G


def build_column_graph(column_edges: List[ColumnLineageEdge]) -> nx.DiGraph:
    CG = nx.DiGraph()
    for e in column_edges:
        src_key = f"{e.source_table}.{e.source_column}"
        tgt_key = f"{e.target_table}.{e.target_column}"
        CG.add_node(src_key, table=e.source_table, column=e.source_column)
        CG.add_node(tgt_key, table=e.target_table, column=e.target_column)
        CG.add_edge(
            src_key,
            tgt_key,
            statement_id=e.statement_id,
            transformation=e.transformation,
            expression=e.expression,
        )
    return CG


def analyze_entity_impact(
    table_graph: nx.DiGraph,
    column_graph: nx.DiGraph,
    entity_name: str,
    entity_level: str = "TABLE",
) -> ImpactAnalysisResult:
    """Compute upstream root dependencies and downstream blast radius for a table or column."""
    G = table_graph if entity_level == "TABLE" else column_graph
    if entity_name not in G:
        return ImpactAnalysisResult(target_entity=entity_name, entity_level=entity_level, risk_level="LOW")

    downstream_nodes = nx.descendants(G, entity_name)
    upstream_nodes = nx.ancestors(G, entity_name)

    downstream_list: List[Dict[str, Any]] = []
    affected_reports: List[str] = []

    for node in sorted(downstream_nodes):
        hops = nx.shortest_path_length(G, entity_name, node)
        tbl_name = node if entity_level == "TABLE" else G.nodes[node].get("table", node.split(".")[0])
        layer = table_graph.nodes[tbl_name].get("layer", "INTERMEDIATE") if tbl_name in table_graph else "TARGET_REPORT"
        if layer == "TARGET_REPORT" and node not in affected_reports:
            affected_reports.append(node)
        downstream_list.append(
            {
                "Entity": node,
                "Layer": layer,
                "Hops": hops,
                "Impact_Severity": "DIRECT (Hop 1)" if hops == 1 else f"CASCADING (Hop {hops})",
            }
        )
    downstream_list.sort(key=lambda x: (x["Hops"], x["Entity"]))

    upstream_list: List[Dict[str, Any]] = []
    for node in sorted(upstream_nodes):
        hops = nx.shortest_path_length(G, node, entity_name)
        tbl_name = node if entity_level == "TABLE" else G.nodes[node].get("table", node.split(".")[0])
        layer = table_graph.nodes[tbl_name].get("layer", "SOURCE") if tbl_name in table_graph else "SOURCE"
        upstream_list.append({"Entity": node, "Layer": layer, "Hops_Upstream": hops})
    upstream_list.sort(key=lambda x: (x["Hops_Upstream"], x["Entity"]))

    if len(affected_reports) >= 2 or len(downstream_list) >= 4:
        risk = "CRITICAL"
    elif len(affected_reports) == 1 or len(downstream_list) >= 2:
        risk = "HIGH"
    elif len(downstream_list) == 1:
        risk = "MEDIUM"
    else:
        risk = "LOW"

    return ImpactAnalysisResult(
        target_entity=entity_name,
        entity_level=entity_level,
        upstream_entities=upstream_list,
        downstream_entities=downstream_list,
        affected_reports=affected_reports,
        risk_level=risk,
    )


# ==============================================================================
# AI Explanation Engine (Local Ollama Qwen3 + Grounded Deterministic Fallback)
# ==============================================================================
def generate_ai_lineage_explanation(report: LineageReport, use_ollama: bool = False) -> Tuple[str, str]:
    """Generate a grounded natural-language explanation of the data pipeline and DBA change risks."""
    edge_lines = "\n".join(
        f"- {e.source_table} -> {e.target_table} ({e.statement_type} | Ops: {', '.join(e.transformations)})"
        for e in report.table_edges
    )

    if use_ollama:
        prompt = (
            "You are a Principal Oracle DBA and Data Architect explaining an enterprise SQL data lineage graph.\n"
            f"Pipeline: {report.pipeline_name} (Dialect: {report.dialect})\n"
            f"Source Tables: {', '.join(report.source_tables)}\n"
            f"Intermediate Transforms/Views: {', '.join(report.intermediate_tables)}\n"
            f"Final Reports/Targets: {', '.join(report.target_reports)}\n\n"
            f"VERIFIED DATA FLOW EDGES:\n{edge_lines}\n\n"
            "Write a concise, practical engineering summary with 3 sections:\n"
            "1. End-to-End Business Data Flow\n"
            "2. High-Blast-Radius Critical Tables & Bottlenecks\n"
            "3. DBA Change-Management Checklist before Altering Columns\n"
            "Reference ONLY tables and transformations present in the verified edges above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Stay strictly grounded in the provided SQL lineage graph."},
                        {"role": "user", "content": prompt},
                    ],
                    "stream": False,
                    "options": {"temperature": 0.2},
                },
                timeout=25,
            )
            resp.raise_for_status()
            txt = resp.json().get("message", {}).get("content", "").strip()
            txt = re.sub(r"<think>.*?</think>", "", txt, flags=re.DOTALL).strip()
            if txt:
                return txt, f"Ollama ({MODEL_NAME})"
        except Exception:
            pass

    # Grounded deterministic data-architecture explanation
    top_blast = sorted(report.nodes, key=lambda n: n.downstream_count, reverse=True)[:4]
    blast_bullets = "\n".join(
        f"- **`{n.table_name}`** (`{n.layer}`): feeds **{n.downstream_count}** downstream objects (depth `{n.depth}`)."
        for n in top_blast
        if n.downstream_count > 0
    )

    lines = [
        "### 1. End-to-End Business Data Flow",
        f"- **Raw OLTP / Source Tables ({len(report.source_tables)}):** " + ", ".join(f"`{t}`" for t in report.source_tables),
        f"- **Intermediate Transformations / Views ({len(report.intermediate_tables)}):** " + (", ".join(f"`{t}`" for t in report.intermediate_tables) or "None"),
        f"- **Final Reporting / Snapshot Targets ({len(report.target_reports)}):** " + ", ".join(f"`{t}`" for t in report.target_reports),
        f"- **Verified Lineage Coverage:** `{len(report.table_edges)}` table-to-table dependencies and `{len(report.column_edges)}` column-level mappings across `{report.statement_count}` SQL statements.",
        "",
        "### 2. High-Blast-Radius Tables (Change Risk Hotspots)",
        blast_bullets or "- All nodes are leaf targets with zero downstream cascades.",
        "",
        "### 3. Oracle / ERP DBA Change-Management Checklist",
        "1. **Run Column Impact Analysis First:** Before renaming or dropping any source column, verify every multi-hop downstream view, materialized view, and MERGE target.",
        "2. **Respect Topological Refresh Order:** Refresh staging tables and materialized views strictly in topological order (`"
        + " -> ".join(report.topological_order[:6])
        + (" -> ..." if len(report.topological_order) > 6 else "")
        + "`) to prevent stale executive KPIs.",
        "3. **Additive Schema Evolution:** Add replacement columns and keep deprecated columns populated in views during transition windows so downstream BI dashboards never break with `ORA-00904: invalid identifier`.",
    ]
    return "\n".join(lines), "Deterministic Grounded Data-Architect Engine (Ollama offline/disabled)"


def run_lineage_analysis(
    sql_text: str,
    pipeline_name: str = "Manufacturing ERP Analytics Pipeline",
    dialect: str = "oracle",
    use_ollama: bool = False,
) -> Tuple[LineageReport, nx.DiGraph, nx.DiGraph]:
    table_edges, col_edges, stmt_cnt, parser_engine = parse_sql_pipeline(sql_text, pipeline_name, dialect)
    t_graph = build_table_graph(table_edges)
    c_graph = build_column_graph(col_edges)

    has_cycles = not nx.is_directed_acyclic_graph(t_graph)
    topo_order = list(nx.topological_sort(t_graph)) if not has_cycles else sorted(t_graph.nodes())

    nodes_summary: List[NodeSummary] = []
    sources: List[str] = []
    intermediates: List[str] = []
    targets: List[str] = []

    for node in sorted(t_graph.nodes()):
        layer = t_graph.nodes[node]["layer"]
        if layer == "SOURCE":
            sources.append(node)
        elif layer == "TARGET_REPORT":
            targets.append(node)
        else:
            intermediates.append(node)
        nodes_summary.append(
            NodeSummary(
                table_name=node,
                layer=layer,
                in_degree=int(t_graph.in_degree(node)),
                out_degree=int(t_graph.out_degree(node)),
                depth=int(t_graph.nodes[node]["depth"]),
                upstream_count=len(nx.ancestors(t_graph, node)),
                downstream_count=len(nx.descendants(t_graph, node)),
            )
        )

    report = LineageReport(
        pipeline_name=pipeline_name,
        dialect=dialect,
        parser_engine=parser_engine,
        statement_count=stmt_cnt,
        total_tables=len(t_graph.nodes()),
        source_tables=sources,
        intermediate_tables=intermediates,
        target_reports=targets,
        has_cycles=has_cycles,
        topological_order=topo_order,
        nodes=nodes_summary,
        table_edges=table_edges,
        column_edges=col_edges,
    )
    ai_txt, ai_eng = generate_ai_lineage_explanation(report, use_ollama=use_ollama)
    report.ai_explanation = ai_txt
    report.ai_engine = ai_eng
    return report, t_graph, c_graph


# ==============================================================================
# Interactive Visualizations (Plotly Layered DAG + PyVis / Standalone HTML DAG)
# ==============================================================================
def build_plotly_lineage_figure(
    table_graph: nx.DiGraph,
    highlight_root: Optional[str] = None,
    highlight_downstream: Optional[Set[str]] = None,
    highlight_upstream: Optional[Set[str]] = None,
) -> go.Figure:
    """Render a clean left-to-right layered DAG of SQL data lineage in Plotly."""
    if len(table_graph.nodes()) == 0:
        fig = go.Figure()
        fig.update_layout(title="No lineage nodes detected.")
        return fig

    depth_groups: Dict[int, List[str]] = {}
    for n in sorted(table_graph.nodes()):
        d = int(table_graph.nodes[n].get("depth", 0))
        depth_groups.setdefault(d, []).append(n)

    pos: Dict[str, Tuple[float, float]] = {}
    for depth, group in sorted(depth_groups.items()):
        count = len(group)
        for i, node in enumerate(group):
            y = (count - 1) / 2.0 - i
            pos[node] = (float(depth) * 2.4, float(y) * 1.4)

    fig = go.Figure()
    hl_down = highlight_downstream or set()
    hl_up = highlight_upstream or set()

    # Draw directed edges with arrow annotations
    annotations = []
    for u, v, data in table_graph.edges(data=True):
        x0, y0 = pos[u]
        x1, y1 = pos[v]
        is_impacted_edge = (
            highlight_root is not None
            and (u == highlight_root or u in hl_down)
            and v in hl_down
        )
        edge_color = "#dc2626" if is_impacted_edge else "#94a3b8"
        edge_width = 3.0 if is_impacted_edge else 1.6
        ops = ", ".join(data.get("transformations", []))

        fig.add_trace(
            go.Scatter(
                x=[x0, (x0 + x1) / 2.0, x1],
                y=[y0, (y0 + y1) / 2.0, y1],
                mode="lines",
                line=dict(width=edge_width, color=edge_color),
                hoverinfo="text",
                text=[f"{u} → {v}<br>Ops: {ops}"] * 3,
                showlegend=False,
            )
        )
        annotations.append(
            dict(
                ax=x0,
                ay=y0,
                x=x1,
                y=y1,
                xref="x",
                yref="y",
                axref="x",
                ayref="y",
                showarrow=True,
                arrowhead=3,
                arrowsize=1.1,
                arrowwidth=edge_width,
                arrowcolor=edge_color,
                standoff=18,
                startstandoff=18,
            )
        )

    layer_colors = {
        "SOURCE": "#2563eb",
        "INTERMEDIATE": "#d97706",
        "TARGET_REPORT": "#16a34a",
    }

    node_x, node_y, node_colors, node_texts, hover_texts = [], [], [], [], []
    for n in sorted(table_graph.nodes()):
        x, y = pos[n]
        layer = table_graph.nodes[n].get("layer", "INTERMEDIATE")
        if highlight_root and n == highlight_root:
            color = "#991b1b"
        elif n in hl_down:
            color = "#ef4444"
        elif n in hl_up:
            color = "#7c3aed"
        else:
            color = layer_colors.get(layer, "#475569")

        node_x.append(x)
        node_y.append(y)
        node_colors.append(color)
        node_texts.append(n)
        hover_texts.append(
            f"<b>{n}</b><br>Layer: {layer}<br>"
            f"Upstream: {len(nx.ancestors(table_graph, n))} | Downstream: {len(nx.descendants(table_graph, n))}"
        )

    fig.add_trace(
        go.Scatter(
            x=node_x,
            y=node_y,
            mode="markers+text",
            marker=dict(size=28, color=node_colors, line=dict(width=2, color="#ffffff")),
            text=node_texts,
            textposition="top center",
            textfont=dict(size=11, color="#0f172a"),
            hoverinfo="text",
            hovertext=hover_texts,
            showlegend=False,
        )
    )

    fig.update_layout(
        title="SQL Data Lineage Graph (Blue=Source · Amber=Transform/View · Green=Final Report · Red=Impacted)",
        annotations=annotations,
        xaxis=dict(showgrid=False, zeroline=False, showticklabels=False),
        yaxis=dict(showgrid=False, zeroline=False, showticklabels=False),
        plot_bgcolor="#f8fafc",
        height=480,
        margin=dict(l=30, r=30, t=50, b=20),
    )
    return fig


def build_interactive_pyvis_or_svg_html(table_graph: nx.DiGraph) -> str:
    """Generate interactive PyVis HTML when installed, else a clean standalone SVG DAG."""
    if PYVIS_AVAILABLE and Network is not None:
        net = Network(height="460px", width="100%", directed=True, bgcolor="#f8fafc", font_color="#0f172a")
        color_map = {"SOURCE": "#2563eb", "INTERMEDIATE": "#d97706", "TARGET_REPORT": "#16a34a"}
        for n in table_graph.nodes():
            layer = table_graph.nodes[n].get("layer", "INTERMEDIATE")
            net.add_node(n, label=n, title=f"{n} ({layer})", color=color_map.get(layer, "#475569"), level=int(table_graph.nodes[n].get("depth", 0)))
        for u, v, data in table_graph.edges(data=True):
            ops = ", ".join(data.get("transformations", []))
            net.add_edge(u, v, title=ops, label=ops[:24])
        net.set_options('{"layout":{"hierarchical":{"enabled":true,"direction":"LR","sortMethod":"directed"}}}')
        return net.generate_html()

    # Standalone self-contained interactive SVG DAG fallback
    depth_groups: Dict[int, List[str]] = {}
    for n in sorted(table_graph.nodes()):
        depth_groups.setdefault(int(table_graph.nodes[n].get("depth", 0)), []).append(n)

    max_depth = max(depth_groups.keys(), default=0)
    max_rows = max((len(g) for g in depth_groups.values()), default=1)
    width = max(920, (max_depth + 1) * 260)
    height = max(360, max_rows * 95 + 70)

    coords: Dict[str, Tuple[int, int]] = {}
    for d, grp in sorted(depth_groups.items()):
        x = 120 + d * 240
        step_y = height // (len(grp) + 1)
        for i, n in enumerate(grp, start=1):
            coords[n] = (x, i * step_y)

    color_map = {"SOURCE": "#2563eb", "INTERMEDIATE": "#d97706", "TARGET_REPORT": "#16a34a"}
    svg_edges = []
    for u, v, data in table_graph.edges(data=True):
        x1, y1 = coords[u]
        x2, y2 = coords[v]
        ops = html_lib.escape(", ".join(data.get("transformations", [])))
        svg_edges.append(
            f'<line x1="{x1 + 85}" y1="{y1}" x2="{x2 - 90}" y2="{y2}" '
            f'stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"><title>{html_lib.escape(u)} -> {html_lib.escape(v)} ({ops})</title></line>'
        )

    svg_nodes = []
    for n, (cx, cy) in coords.items():
        layer = table_graph.nodes[n].get("layer", "INTERMEDIATE")
        fill = color_map.get(layer, "#475569")
        label = html_lib.escape(n if len(n) <= 22 else n[:20] + "..")
        svg_nodes.append(
            f'<g><title>{html_lib.escape(n)} ({layer})</title>'
            f'<rect x="{cx - 85}" y="{cy - 20}" width="170" height="40" rx="8" fill="{fill}" stroke="#ffffff" stroke-width="2"/>'
            f'<text x="{cx}" y="{cy + 4}" text-anchor="middle" fill="#ffffff" font-family="Segoe UI, sans-serif" font-size="11" font-weight="600">{label}</text></g>'
        )

    return f"""<div style="overflow-x:auto;background:#f8fafc;border:1px solid #e2e8f0;border-radius:10px;padding:12px;">
<svg width="{width}" height="{height}" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#64748b"/>
    </marker>
  </defs>
  {''.join(svg_edges)}
  {''.join(svg_nodes)}
</svg></div>"""


# ==============================================================================
# Export Reports (HTML, JSON, Excel)
# ==============================================================================
def build_json_lineage_report(report: LineageReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_html_lineage_report(report: LineageReport, table_graph: nx.DiGraph) -> str:
    graph_html = build_interactive_pyvis_or_svg_html(table_graph)
    t_rows = "".join(
        f"<tr><td><code>{html_lib.escape(e.statement_id)}</code></td>"
        f"<td>{html_lib.escape(e.statement_type)}</td>"
        f"<td><code>{html_lib.escape(e.source_table)}</code></td>"
        f"<td><code>{html_lib.escape(e.target_table)}</code></td>"
        f"<td>{html_lib.escape(', '.join(e.transformations))}</td></tr>"
        for e in report.table_edges
    )
    c_rows = "".join(
        f"<tr><td><code>{html_lib.escape(e.statement_id)}</code></td>"
        f"<td><code>{html_lib.escape(e.source_table)}.{html_lib.escape(e.source_column)}</code></td>"
        f"<td><code>{html_lib.escape(e.target_table)}.{html_lib.escape(e.target_column)}</code></td>"
        f"<td>{html_lib.escape(e.transformation)}</td>"
        f"<td><code>{html_lib.escape(e.expression)}</code></td></tr>"
        for e in report.column_edges
    )
    ai_html = html_lib.escape(report.ai_explanation).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>SQL Data Lineage Report — {html_lib.escape(report.pipeline_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    table {{ width: 100%; border-collapse: collapse; font-size: 13px; }}
    th, td {{ border: 1px solid #e2e8f0; padding: 8px 10px; text-align: left; }}
    th {{ background: #f1f5f9; }}
    code {{ background: #f1f5f9; padding: 2px 5px; border-radius: 4px; font-size: 12px; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">AI-Powered Data Lineage Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.pipeline_name)}</strong> &middot; Dialect: <code>{html_lib.escape(report.dialect)}</code> &middot;
      Tables: <strong>{report.total_tables}</strong> &middot; Table Edges: <strong>{len(report.table_edges)}</strong> &middot;
      Column Edges: <strong>{len(report.column_edges)}</strong>
    </p>
  </div>
  <div class="card"><h2>Interactive Data Flow Diagram</h2>{graph_html}</div>
  <div class="card"><h2>Table-Level Dependencies</h2><table><thead><tr><th>Stmt</th><th>Type</th><th>Source Table</th><th>Target Table</th><th>Transformations</th></tr></thead><tbody>{t_rows}</tbody></table></div>
  <div class="card"><h2>Column-Level Dependencies</h2><table><thead><tr><th>Stmt</th><th>Source Column</th><th>Target Column</th><th>Transformation</th><th>SQL Expression</th></tr></thead><tbody>{c_rows}</tbody></table></div>
  <div class="card"><h2>AI Data Flow &amp; DBA Impact Summary</h2><div style="line-height:1.6;">{ai_html}</div></div>
</body>
</html>"""


def build_excel_lineage_report(report: LineageReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Pipeline Name", "Value": report.pipeline_name},
            {"Metric": "SQL Dialect", "Value": report.dialect},
            {"Metric": "Parser Engine", "Value": report.parser_engine},
            {"Metric": "SQL Statements Parsed", "Value": report.statement_count},
            {"Metric": "Total Tables & Views", "Value": report.total_tables},
            {"Metric": "Source Tables", "Value": len(report.source_tables)},
            {"Metric": "Intermediate Views/Tables", "Value": len(report.intermediate_tables)},
            {"Metric": "Final Reports/Targets", "Value": len(report.target_reports)},
            {"Metric": "Table-Level Lineage Edges", "Value": len(report.table_edges)},
            {"Metric": "Column-Level Lineage Edges", "Value": len(report.column_edges)},
            {"Metric": "Cycle Detected", "Value": str(report.has_cycles)},
            {"Metric": "AI Explanation Engine", "Value": report.ai_engine},
        ]
    )
    table_df = pd.DataFrame(
        [
            {
                "statement_id": e.statement_id,
                "statement_type": e.statement_type,
                "source_table": e.source_table,
                "target_table": e.target_table,
                "transformations": ", ".join(e.transformations),
                "sql_snippet": e.sql_snippet,
            }
            for e in report.table_edges
        ]
    )
    col_df = pd.DataFrame([c.model_dump() for c in report.column_edges])
    node_df = pd.DataFrame([n.model_dump() for n in report.nodes])

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        table_df.to_excel(writer, sheet_name="Table_Lineage", index=False)
        col_df.to_excel(writer, sheet_name="Column_Lineage", index=False)
        node_df.to_excel(writer, sheet_name="Node_Inventory", index=False)
    return buf.getvalue()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 80 — AI-Powered Data Lineage Visualizer",
        page_icon="🕸️",
        layout="wide",
    )
    init_db()

    st.title("🕸️ AI-Powered Data Lineage Visualizer")
    st.caption(
        "Day 80 · Trace ERP & Oracle SQL data flows from source tables through transformations to final reports, "
        "inspect column-level dependencies, analyze downstream blast radius, and explain flows with Ollama Qwen3."
    )

    with st.sidebar:
        st.header("⚙️ Lineage Controls")
        input_mode = st.radio(
            "SQL Source Mode",
            ["Built-In Oracle/ERP Pipeline (7 SQL Statements)", "Upload SQL Files (.sql / .txt)", "Paste / Edit Custom SQL"],
            key="sql_input_mode",
        )
        dialect = st.selectbox("SQL Dialect", ["oracle", "postgres", "tsql", "snowflake", "ansi"], index=0, key="dialect_sel")
        use_ollama = st.toggle(
            f"Explain Flow with Local Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3; falls back gracefully to the deterministic data-architect engine when offline.",
            key="use_ollama_toggle",
        )
        st.info(
            f"SQLGlot: **{'Installed' if SQLGLOT_AVAILABLE else 'Native SQL Parser Active'}**\n\n"
            f"PyVis: **{'Installed' if PYVIS_AVAILABLE else 'Plotly + Interactive SVG Active'}**"
        )

    sql_text = ERP_SAMPLE_SQL_PIPELINE
    pipeline_name = "Manufacturing ERP Oracle Pipeline (7 SQL Statements)"

    if input_mode.startswith("Upload"):
        uploaded = st.file_uploader("Upload one or more `.sql` files", type=["sql", "txt"], accept_multiple_files=True, key="sql_uploader")
        if uploaded:
            sql_text = "\n\n".join(f.getvalue().decode("utf-8", errors="replace") for f in uploaded)
            pipeline_name = ", ".join(f.name for f in uploaded)
        else:
            st.warning("Upload `.sql` files (showing built-in ERP pipeline until files are uploaded).")
    elif input_mode.startswith("Paste"):
        sql_text = st.text_area("Paste SQL Statements (semicolon-separated)", value=ERP_SAMPLE_SQL_PIPELINE, height=260, key="sql_paste_area")
        pipeline_name = "Custom Pasted SQL Pipeline"

    if "lineage_state" not in st.session_state:
        st.session_state["lineage_state"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📥 1. SQL Pipeline & Parse",
            "🕸️ 2. Lineage Graph & Columns",
            "💥 3. Downstream & Column Impact",
            "🤖 4. AI Explanation & Reports",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: SQL Pipeline & Parse
    # ------------------------------------------------------------------
    with tab1:
        st.subheader("SQL Script Preview & Extraction")
        with st.expander("Inspect SQL Script", expanded=True):
            st.code(sql_text, language="sql")

        if st.button("🚀 Parse SQL & Build Data Lineage Graph", type="primary", key="run_lineage_btn"):
            with st.spinner("Parsing SQL statements, resolving table & column lineage, and building NetworkX DAG..."):
                rep, tg, cg = run_lineage_analysis(sql_text, pipeline_name=pipeline_name, dialect=dialect, use_ollama=use_ollama)
                save_lineage_audit(rep)
                st.session_state["lineage_state"] = (rep, tg, cg)
            st.success(f"Parsed `{rep.statement_count}` SQL statements → `{rep.total_tables}` tables/views, `{len(rep.table_edges)}` table edges, `{len(rep.column_edges)}` column edges!")

        if st.session_state["lineage_state"] is not None:
            rep, _, _ = st.session_state["lineage_state"]
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("SQL Statements", rep.statement_count)
            k2.metric("Source Tables", len(rep.source_tables))
            k3.metric("Intermediate Views/Tables", len(rep.intermediate_tables))
            k4.metric("Final Reports/Targets", len(rep.target_reports))
            k5.metric("Column Mappings", len(rep.column_edges))

            st.markdown("**Node Inventory & Topological Execution Order**")
            st.dataframe(pd.DataFrame([n.model_dump() for n in rep.nodes]), use_container_width=True)

    # ------------------------------------------------------------------
    # TAB 2: Interactive Lineage Graph & Column Dependencies
    # ------------------------------------------------------------------
    with tab2:
        if st.session_state["lineage_state"] is None:
            st.info("Click **Parse SQL & Build Data Lineage Graph** in Tab 1 first.")
        else:
            rep, tg, _ = st.session_state["lineage_state"]
            fig = build_plotly_lineage_figure(tg)
            st.plotly_chart(fig, use_container_width=True, key="chart_main_lineage")

            with st.expander("Interactive PyVis / SVG Flow View"):
                st.components.v1.html(build_interactive_pyvis_or_svg_html(tg), height=460, scrolling=True)

            st.subheader("Table-Level Lineage Edges")
            t_df = pd.DataFrame(
                [
                    {
                        "Stmt": e.statement_id,
                        "Type": e.statement_type,
                        "Source Table": e.source_table,
                        "Target Table": e.target_table,
                        "SQL Transformations": ", ".join(e.transformations),
                    }
                    for e in rep.table_edges
                ]
            )
            st.dataframe(t_df, use_container_width=True)

            st.subheader("Column-Level Lineage Dependencies")
            c_df = pd.DataFrame([c.model_dump() for c in rep.column_edges])
            st.dataframe(c_df, use_container_width=True, height=340)

    # ------------------------------------------------------------------
    # TAB 3: Downstream & Column Impact Analysis
    # ------------------------------------------------------------------
    with tab3:
        if st.session_state["lineage_state"] is None:
            st.info("Build the lineage graph in Tab 1 to run table or column impact analysis.")
        else:
            rep, tg, cg = st.session_state["lineage_state"]
            level = st.radio("Impact Analysis Granularity", ["TABLE", "COLUMN"], horizontal=True, key="impact_level_radio")

            if level == "TABLE":
                options = sorted(tg.nodes())
                selected = st.selectbox("Select Table / View to Simulate Schema Change", options=options, key="impact_table_sel")
            else:
                options = sorted(cg.nodes())
                selected = st.selectbox("Select Specific Column (`TABLE.COLUMN`) to Trace", options=options, key="impact_col_sel")

            if selected:
                impact = analyze_entity_impact(tg, cg, selected, entity_level=level)
                i1, i2, i3, i4 = st.columns(4)
                i1.metric("Change Risk Level", impact.risk_level)
                i2.metric("Downstream Impacted Objects", len(impact.downstream_entities))
                i3.metric("Affected Final Reports", len(impact.affected_reports))
                i4.metric("Upstream Root Dependencies", len(impact.upstream_entities))

                # Highlight table-level blast radius on DAG
                root_tbl = selected if level == "TABLE" else selected.split(".")[0]
                down_tbls = {
                    (d["Entity"] if level == "TABLE" else d["Entity"].split(".")[0])
                    for d in impact.downstream_entities
                }
                up_tbls = {
                    (u["Entity"] if level == "TABLE" else u["Entity"].split(".")[0])
                    for u in impact.upstream_entities
                }
                fig_imp = build_plotly_lineage_figure(tg, highlight_root=root_tbl, highlight_downstream=down_tbls, highlight_upstream=up_tbls)
                st.plotly_chart(fig_imp, use_container_width=True, key="chart_impact_blast")

                col_d, col_u = st.columns(2)
                with col_d:
                    st.markdown("**💥 Downstream Blast Radius (Affected If Modified/Dropped)**")
                    if impact.downstream_entities:
                        st.dataframe(pd.DataFrame(impact.downstream_entities), use_container_width=True)
                    else:
                        st.success("No downstream dependencies (leaf node).")
                with col_u:
                    st.markdown("**⬆️ Upstream Lineage (Where This Data Comes From)**")
                    if impact.upstream_entities:
                        st.dataframe(pd.DataFrame(impact.upstream_entities), use_container_width=True)
                    else:
                        st.info("No upstream dependencies (root source).")

    # ------------------------------------------------------------------
    # TAB 4: AI Explanation, Export Reports & Audit History
    # ------------------------------------------------------------------
    with tab4:
        if st.session_state["lineage_state"] is None:
            st.info("Parse a SQL pipeline in Tab 1 to view AI explanations and download lineage reports.")
        else:
            rep, tg, _ = st.session_state["lineage_state"]
            st.subheader("🤖 Natural-Language Data Flow & DBA Impact Explanation")
            st.caption(f"Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_explanation)

            st.divider()
            st.subheader("📦 Export Data Lineage Reports")
            html_rep = build_html_lineage_report(rep, tg)
            json_rep = build_json_lineage_report(rep)
            xlsx_rep = build_excel_lineage_report(rep)

            e1, e2, e3 = st.columns(3)
            e1.download_button("⬇️ Download HTML Report (.html)", data=html_rep.encode("utf-8"), file_name="data_lineage_report.html", mime="text/html", key="dl_html_lin")
            e2.download_button("⬇️ Download JSON Lineage (.json)", data=json_rep.encode("utf-8"), file_name="data_lineage_graph.json", mime="application/json", key="dl_json_lin")
            e3.download_button("⬇️ Download Excel Workbook (.xlsx)", data=xlsx_rep, file_name="data_lineage_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl_xlsx_lin")

        st.divider()
        st.subheader("🗂️ Lineage Audit History (SQLite)")
        hist = fetch_lineage_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No lineage analyses saved yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite against the 7-statement Oracle/ERP SQL pipeline plus a CTE exclusion test:

| Verification Metric | Verified Result |
|---|---|
| SQL Statements Parsed | `7` (`INSERT_SELECT`, `CREATE_VIEW`, `CREATE_TABLE_AS_SELECT`, `CREATE_MATERIALIZED_VIEW`, `MERGE_INTO`) |
| Total Tables & Views | `13` (`6` Sources · `5` Intermediates · `2` Final Reports) |
| Dependencies Extracted | `11` Table-Level Edges · `32` Column-Level Edges · `0` Cycles (Valid DAG) |
| Day 80 Example Trace | `SALES_TRANSACTIONS` → `SALES_SUMMARY` (`GROUP BY`, `SUM()`); `SALES_TRANSACTIONS.AMOUNT` → `SALES_SUMMARY.TOTAL_SALES` → `RPT_PLANT_EXECUTIVE_DASHBOARD.TOTAL_SALES` → `ERP_AUDIT_SNAPSHOT.SALES_TOTAL` (`HIGH`) |
| 4-Hop Column Impact Trace (`MATERIAL_ISSUES.UNIT_COST`) | `STG_MATERIAL_CONSUMPTION.AVG_UNIT_COST` (Hop 1) → `MV_INVENTORY_VALUATION.STOCK_VALUE` (Hop 2) → `RPT_PLANT_EXECUTIVE_DASHBOARD.TOTAL_INVENTORY_VALUE` (Hop 3) → `ERP_AUDIT_SNAPSHOT.INVENTORY_VALUE` (Hop 4, `CRITICAL`) |
| CTE Exclusion Verification | `FILTERED_PO` excluded from physical sources; real source `PURCHASE_ORDERS` accurately linked (`PASS`) |
| Exports Verified | Standalone HTML (`19,090` bytes), JSON (`21,406` bytes), 4-sheet Excel (`10,338` bytes: `Executive_Summary`, `Table_Lineage`, `Column_Lineage`, `Node_Inventory`) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/20b91b74-778e-49eb-86f2-6e11642722b3" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/303946c1-0638-4b14-b4b0-412404c4d961" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/75182df6-4822-48a6-9b14-fbf58cc0c900" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/31d5dad5-13d6-490b-8dc3-ed0444490332" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3b9b4260-de96-425b-9f48-3460c558053b" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/ad3a69da-8020-4943-b857-8a65827a3754" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0b8545e7-a2d9-4552-9ba2-c20f8d544e49" />







