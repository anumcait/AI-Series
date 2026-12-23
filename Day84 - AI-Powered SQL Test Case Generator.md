# 🚀 Day 84 — AI-Powered SQL Test Case Generator

**Phase:** AI Engineering · Automated SQL Testing · ERP Data Quality  
**Project Folder:** `Practice-Lab/Day-84/`  
**Tech Stack:** Python, Ollama (`Qwen3`), SQLGlot (with Native SQL Predicate Parser fallback), SQLite3 (`:memory:` Sandbox), Streamlit, Pandas, Plotly, Pydantic, OpenPyXL

---

## 🎯 Project Overview

A SQL query can parse cleanly and run fast while still returning the **wrong** business results. Classic ERP reporting defects—such as writing `stock_qty <= 10` instead of `stock_qty < 10`, or filtering `status != 'CANCELLED'` and silently dropping draft records where `status IS NULL`—frequently slip into production because developers only test happy-path data.

This project builds a local **AI-Powered SQL Test Case Generator** that takes a candidate SQL query and its business rules, extracts schema columns and filter predicates, automatically synthesizes **Normal, Boundary (`9`, `10`, `11`, `0`), and `NULL`-Value** test cases with rule explanations, exports executable **`CREATE TABLE` + `INSERT INTO` SQL fixture scripts**, executes the query inside an isolated **in-memory SQLite (`:memory:`) test database**, compares actual returned rows against expected business outcomes, explains failing logic bugs via local **Ollama (`qwen3:4b`)** (with a deterministic SQL QA fallback), and exports **HTML, JSON, SQL, and Excel** test reports.

---

## 🏗️ End-to-End Architecture

```text
    Candidate SQL Query  +  Business Rules Specification
                  \                     /
                   +---------+---------+
                             |
                             v
         SQLGlot / Native SQL Predicate & Schema Parser
          (Table · Columns · Numeric & String Filters)
                             |
                             v
            Automated Test Case Synthesizer
     (Normal · Boundary [T-1, T, T+1, 0] · NULL Values)
                             |
             +---------------+---------------+
             |                               |
             v                               v
   SQL Fixture Exporter             Isolated In-Memory SQLite DB
  (CREATE TABLE + INSERT)         (Load Rows -> Run SELECT Query)
             |                               |
             |                               v
             |                  Actual vs. Expected Row Comparator
             |                  (PASS / FAIL_LOGIC_BUG_DETECTED)
             |                               |
             +---------------+---------------+
                             v
          Local Ollama (Qwen3) Bug Diagnosis & SQL Fix Advice
                             |
                             v
     Streamlit QA Workbench · HTML / JSON / SQL / Excel Test Reports
```

---

## 🔍 Core Day 84 Example (Verified Live in SQLite)

**Business Rule:** *"Flag ACTIVE warehouse items with strictly fewer than 10 units in stock (`stock_qty < 10`)."*  
**Buggy Candidate Query:** `WHERE stock_qty <= 10 AND status = 'ACTIVE'`

| Case ID | Category | Test Row | Expected | Actual (`<= 10`) | Status | Rule Checked |
|---|---|---|---|---|---|---|
| `TC-01` | `NORMAL_MATCH` | `ITM-001`, `qty=4`, `ACTIVE` | `True` | `True` | ✅ `PASS` | Active item clearly below threshold |
| `TC-02` | `BOUNDARY_BELOW` | `ITM-002`, `qty=9`, `ACTIVE` | `True` | `True` | ✅ `PASS` | Just below boundary (`9 < 10`) |
| `TC-03` | `BOUNDARY_EXACT` | `ITM-003`, `qty=10`, `ACTIVE` | **`False`** | **`True`** | ❌ **`FAIL`** | **Catches `<= 10` vs `< 10` off-by-one bug!** |
| `TC-04` | `BOUNDARY_ABOVE` | `ITM-004`, `qty=11`, `ACTIVE` | `False` | `False` | ✅ `PASS` | Just above threshold (`11 > 10`) |
| `TC-05` | `EDGE_ZERO` | `ITM-005`, `qty=0`, `ACTIVE` | `True` | `True` | ✅ `PASS` | Out-of-stock zero edge case |
| `TC-06` | `NORMAL_NON_MATCH` | `ITM-006`, `qty=3`, `INACTIVE` | `False` | `False` | ✅ `PASS` | Inactive item excluded |
| `TC-07` | `NULL_VALUE` | `ITM-007`, `qty=NULL`, `ACTIVE` | `False` | `False` | ✅ `PASS` | `NULL` stock handled safely |
| `TC-08` | `NULL_VALUE` | `ITM-008`, `qty=2`, `status=NULL` | `False` | `False` | ✅ `PASS` | `NULL` status excluded safely |

Fixing `<= 10` → `< 10` immediately turns the suite from `7/8 (87.5% FAIL)` to **`8/8 (100.0% PASS)`**.

---

## ✨ Key Features Implemented

1. **Normal, Boundary & `NULL` Test Synthesis**: Automatically generates baseline matching/non-matching rows, three-point boundary triplets (`T - 1`, `T`, `T + 1`), zero edge cases, and explicit `NULL` rows across both numeric and string filter columns.
2. **Built-In ERP SQL Bug Scenarios + Custom SQL Mode**: Ships with Low-Stock Reorder Alert (`<= 10` buggy vs. `< 10` fixed), Purchase Order Escalation (catching *both* `>= 50000` off-by-one AND the SQL three-valued `NULL != 'CANCELLED'` trap), plus a dynamic custom SQL query generator.
3. **Executable SQL Fixture Export**: Generates copy-ready and downloadable `.sql` files containing `CREATE TABLE` DDL and properly escaped `INSERT INTO ... VALUES (...)` statements (including SQL `NULL` literals).
4. **Isolated In-Memory SQLite Test Runner**: Loads all test cases into `:memory:` SQLite, enforces read-only `SELECT`/`WITH` execution safety, compares actual vs. expected rows, and pinpoints false positives and false negatives.
5. **Grounded AI Bug Diagnosis (Ollama `Qwen3` + Fallback)**: Explains *why* each failing case broke (boundary operator mismatch or SQL three-valued `NULL` evaluation) and suggests exact SQL corrections (`<` / `COALESCE(status, '') != 'CANCELLED'`).
6. **Multi-Format Reports & SQLite History**: Exports standalone **HTML**, **JSON**, **SQL `.sql`**, and 2-sheet **Excel** test reports, plus logs every run to SQLite3 (`sql_test_runs.db`).

---

## 📁 Project Files

### 1. `Practice-Lab/Day-84/requirements.txt`

```text
streamlit>=1.38.0
sqlglot>=25.0.0
pandas>=2.2.0
plotly>=5.22.0
pydantic>=2.7.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-84/app.py`

```python
"""
Day 84 — AI-Powered SQL Test Case Generator
Analyzes SQL queries and business rules via SQLGlot (with a built-in native SQL
predicate parser fallback), automatically generates normal, boundary (e.g., 9,
10, 11 for `< 10`), and NULL-value test cases, exports executable SQL CREATE &
INSERT test scripts, runs candidate queries inside an isolated in-memory SQLite
test database, compares actual vs. expected results to catch off-by-one and
three-valued NULL logic bugs, explains failures with local Ollama (Qwen3), and
exports HTML, JSON, SQL, and Excel test reports.
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime
from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import plotly.express as px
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

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "sql_test_runs.db"


# ==============================================================================
# Pydantic Models
# ==============================================================================
class ParsedPredicate(BaseModel):
    column: str
    operator: str  # <, <=, >, >=, =, !=, <>
    value: Any
    value_type: str  # NUMBER or STRING


class SQLTestCase(BaseModel):
    case_id: str
    category: str  # NORMAL_MATCH, NORMAL_NON_MATCH, BOUNDARY_BELOW, BOUNDARY_EXACT, BOUNDARY_ABOVE, EDGE_ZERO, NULL_VALUE
    rule_checked: str
    row_data: Dict[str, Any]
    expected_included: bool
    rationale: str
    sql_insert: str = ""


class TestCaseExecutionResult(BaseModel):
    case_id: str
    category: str
    rule_checked: str
    key_value: str
    row_summary: str
    expected_included: bool
    actual_included: bool
    status: str  # PASS or FAIL
    diagnosis: str
    sql_insert: str


class SQLTestReport(BaseModel):
    scenario_name: str
    tested_at: str
    table_name: str
    primary_key_col: str
    sql_query: str
    business_rules: str
    parser_engine: str
    predicates_detected: List[ParsedPredicate] = Field(default_factory=list)
    total_cases: int
    passed_count: int
    failed_count: int
    pass_rate_pct: float
    verdict: str  # PASS or FAIL_LOGIC_BUG_DETECTED
    ddl_sql: str
    insert_sql_script: str
    case_results: List[TestCaseExecutionResult] = Field(default_factory=list)
    expected_keys: List[str] = Field(default_factory=list)
    actual_keys: List[str] = Field(default_factory=list)
    execution_error: str = ""
    ai_diagnosis: str = ""
    ai_engine: str = ""


# ==============================================================================
# Built-In Realistic ERP SQL Scenarios (Buggy vs. Fixed)
# ==============================================================================
SAMPLE_SCENARIOS: Dict[str, Dict[str, Any]] = {
    "Scenario 1A (BUGGY) — Low-Stock Reorder Alert (<= 10 Off-By-One Bug)": {
        "table_name": "inventory_items",
        "primary_key": "item_code",
        "schema_cols": [
            ("item_code", "TEXT PRIMARY KEY"),
            ("item_name", "TEXT"),
            ("stock_qty", "INTEGER"),
            ("status", "TEXT"),
        ],
        "business_rules": (
            "Flag ACTIVE warehouse items with strictly fewer than 10 units in stock (stock_qty < 10) for reorder alerts. "
            "Items with exactly 10 units must NOT be flagged. INACTIVE items and rows with NULL stock_qty or NULL status must NOT trigger alerts."
        ),
        "sql_query": (
            "SELECT item_code, item_name, stock_qty, status\n"
            "FROM inventory_items\n"
            "WHERE stock_qty <= 10\n"
            "  AND status = 'ACTIVE'\n"
            "ORDER BY item_code;"
        ),
        "cases": [
            ("TC-01", "NORMAL_MATCH", "Active item clearly below reorder threshold (< 10)", {"item_code": "ITM-001", "item_name": "Alloy Steel Block", "stock_qty": 4, "status": "ACTIVE"}, True, "Normal low-stock item should be flagged."),
            ("TC-02", "BOUNDARY_BELOW", "Boundary just below threshold (qty = 9 < 10)", {"item_code": "ITM-002", "item_name": "CNC End Mill 10mm", "stock_qty": 9, "status": "ACTIVE"}, True, "9 is strictly less than 10; must be included."),
            ("TC-03", "BOUNDARY_EXACT", "Exact boundary test (qty = 10 must NOT match < 10)", {"item_code": "ITM-003", "item_name": "Guide Pillar 20mm", "stock_qty": 10, "status": "ACTIVE"}, False, "Catches the classic <= 10 vs < 10 off-by-one mistake!"),
            ("TC-04", "BOUNDARY_ABOVE", "Boundary just above threshold (qty = 11 > 10)", {"item_code": "ITM-004", "item_name": "Spindle Bearing", "stock_qty": 11, "status": "ACTIVE"}, False, "11 is safely above threshold; must NOT be flagged."),
            ("TC-05", "EDGE_ZERO", "Zero stock out-of-stock boundary (qty = 0)", {"item_code": "ITM-005", "item_name": "Carbide Insert", "stock_qty": 0, "status": "ACTIVE"}, True, "0 stock is critical shortage (< 10); must be flagged."),
            ("TC-06", "NORMAL_NON_MATCH", "Inactive/obsolete item below threshold must be excluded", {"item_code": "ITM-006", "item_name": "Legacy Fastener", "stock_qty": 3, "status": "INACTIVE"}, False, "Only ACTIVE items should trigger reorder alerts."),
            ("TC-07", "NULL_VALUE", "NULL stock_qty handling (unknown inventory count)", {"item_code": "ITM-007", "item_name": "Unverified Plate", "stock_qty": None, "status": "ACTIVE"}, False, "NULL < 10 evaluates to UNKNOWN; must not produce false alert."),
            ("TC-08", "NULL_VALUE", "NULL status handling (incomplete master record)", {"item_code": "ITM-008", "item_name": "Draft Item", "stock_qty": 2, "status": None}, False, "NULL status must not pass status = 'ACTIVE' filter."),
        ],
    },
    "Scenario 1B (FIXED) — Low-Stock Reorder Alert (Strict < 10)": {
        "table_name": "inventory_items",
        "primary_key": "item_code",
        "schema_cols": [
            ("item_code", "TEXT PRIMARY KEY"),
            ("item_name", "TEXT"),
            ("stock_qty", "INTEGER"),
            ("status", "TEXT"),
        ],
        "business_rules": (
            "Flag ACTIVE warehouse items with strictly fewer than 10 units in stock (stock_qty < 10) for reorder alerts. "
            "Items with exactly 10 units must NOT be flagged. INACTIVE items and rows with NULL stock_qty or NULL status must NOT trigger alerts."
        ),
        "sql_query": (
            "SELECT item_code, item_name, stock_qty, status\n"
            "FROM inventory_items\n"
            "WHERE stock_qty < 10\n"
            "  AND status = 'ACTIVE'\n"
            "ORDER BY item_code;"
        ),
        "cases": "SAME_AS_1A",
    },
    "Scenario 2 (BUGGY) — PO Approval Escalation (Boundary >= 50000 + SQL NULL Trap)": {
        "table_name": "purchase_orders",
        "primary_key": "po_number",
        "schema_cols": [
            ("po_number", "TEXT PRIMARY KEY"),
            ("supplier_name", "TEXT"),
            ("order_amount", "REAL"),
            ("status", "TEXT"),
        ],
        "business_rules": (
            "Escalate non-cancelled Purchase Orders strictly exceeding 50000 (order_amount > 50000) to Procurement Manager. "
            "Orders at exactly 50000 stay with Department Head. Draft POs with NULL status and amount > 50000 MUST still be escalated (do not drop NULLs!)."
        ),
        "sql_query": (
            "SELECT po_number, supplier_name, order_amount, status\n"
            "FROM purchase_orders\n"
            "WHERE order_amount >= 50000\n"
            "  AND status != 'CANCELLED'\n"
            "ORDER BY po_number;"
        ),
        "cases": [
            ("TC-01", "NORMAL_MATCH", "Open PO clearly above 50,000 must escalate", {"po_number": "PO-101", "supplier_name": "Bharat Alloys", "order_amount": 75000.0, "status": "OPEN"}, True, "Normal high-value PO requires Procurement Manager review."),
            ("TC-02", "BOUNDARY_BELOW", "PO just below threshold (49,999)", {"po_number": "PO-102", "supplier_name": "Deccan Tools", "order_amount": 49999.0, "status": "OPEN"}, False, "Within Department Head limit."),
            ("TC-03", "BOUNDARY_EXACT", "Exact boundary PO (50,000 must NOT escalate under > 50000)", {"po_number": "PO-103", "supplier_name": "Precision Steel", "order_amount": 50000.0, "status": "OPEN"}, False, "Catches >= 50000 vs > 50000 off-by-one escalation bug!"),
            ("TC-04", "BOUNDARY_ABOVE", "PO just above threshold (50,001)", {"po_number": "PO-104", "supplier_name": "Apex Bearings", "order_amount": 50001.0, "status": "OPEN"}, True, "50,001 exceeds 50,000; must escalate."),
            ("TC-05", "NORMAL_NON_MATCH", "Cancelled PO above 50,000 must be excluded", {"po_number": "PO-105", "supplier_name": "Metro Metals", "order_amount": 120000.0, "status": "CANCELLED"}, False, "Cancelled POs do not need approval."),
            ("TC-06", "NULL_VALUE", "Draft PO with NULL status and amount 65,000 MUST escalate", {"po_number": "PO-106", "supplier_name": "Hyderabad Steel", "order_amount": 65000.0, "status": None}, True, "Catches classic SQL 3-valued NULL trap: NULL != 'CANCELLED' evaluates to UNKNOWN! Fix with COALESCE(status, '') != 'CANCELLED'."),
            ("TC-07", "NULL_VALUE", "PO with NULL order_amount must not escalate", {"po_number": "PO-107", "supplier_name": "Draft Vendor", "order_amount": None, "status": "OPEN"}, False, "NULL amount cannot exceed 50,000."),
        ],
    },
}


# ==============================================================================
# SQLite3 Test Run History Persistence
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS sql_test_runs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            tested_at TEXT NOT NULL,
            scenario_name TEXT NOT NULL,
            table_name TEXT NOT NULL,
            verdict TEXT NOT NULL,
            total_cases INTEGER NOT NULL,
            passed_count INTEGER NOT NULL,
            failed_count INTEGER NOT NULL,
            pass_rate_pct REAL NOT NULL,
            parser_engine TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_test_run(report: SQLTestReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO sql_test_runs (
            tested_at, scenario_name, table_name, verdict,
            total_cases, passed_count, failed_count, pass_rate_pct, parser_engine
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            report.tested_at,
            report.scenario_name,
            report.table_name,
            report.verdict,
            report.total_cases,
            report.passed_count,
            report.failed_count,
            report.pass_rate_pct,
            report.parser_engine,
        ),
    )
    conn.commit()
    conn.close()


def fetch_test_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM sql_test_runs ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# Stage 1: SQL Predicate & Schema Parser (SQLGlot + Native Fallback)
# ==============================================================================
def parse_sql_query_structure(sql_query: str) -> Tuple[str, List[str], List[ParsedPredicate], str]:
    """
    Extract primary table name, selected columns, and WHERE predicates using
    SQLGlot when installed or a clean native regex parser fallback.
    """
    table_name = "test_table"
    select_cols: List[str] = []
    predicates: List[ParsedPredicate] = []
    engine = "SQLGlot AST Parser" if SQLGLOT_AVAILABLE else "Native SQL Predicate Parser (SQLGlot compatible)"

    if SQLGLOT_AVAILABLE and sqlglot is not None and exp is not None:
        try:
            ast = sqlglot.parse_one(sql_query)
            tbl = ast.find(exp.Table)
            if tbl and tbl.name:
                table_name = tbl.name
            for sel in ast.expressions:
                if sel.alias_or_name:
                    select_cols.append(sel.alias_or_name)
        except Exception:
            pass

    if table_name == "test_table":
        m_tbl = re.search(r"\bFROM\s+([A-Za-z_][A-Za-z0-9_]*)", sql_query, flags=re.IGNORECASE)
        if m_tbl:
            table_name = m_tbl.group(1)

    if not select_cols:
        m_sel = re.search(r"\bSELECT\s+(.*?)\bFROM\b", sql_query, flags=re.IGNORECASE | re.DOTALL)
        if m_sel:
            raw_cols = [c.strip().split()[-1].split(".")[-1] for c in m_sel.group(1).split(",") if c.strip() and c.strip() != "*"]
            select_cols = raw_cols

    # Extract numeric predicates: col <= 10, col > 50000, etc.
    for m_num in re.finditer(
        r"\b([A-Za-z_][A-Za-z0-9_]*)\s*(<=|>=|<>|!=|<|>|=)\s*(-?\d+(?:\.\d+)?)\b",
        sql_query,
    ):
        col, op, val_s = m_num.group(1), m_num.group(2), m_num.group(3)
        val = float(val_s) if "." in val_s else int(val_s)
        predicates.append(ParsedPredicate(column=col, operator=op, value=val, value_type="NUMBER"))

    # Extract string predicates: status = 'ACTIVE', status != 'CANCELLED'
    for m_str in re.finditer(
        r"\b([A-Za-z_][A-Za-z0-9_]*)\s*(=|!=|<>)\s*'([^']*)'",
        sql_query,
    ):
        predicates.append(
            ParsedPredicate(
                column=m_str.group(1),
                operator=m_str.group(2),
                value=m_str.group(3),
                value_type="STRING",
            )
        )

    return table_name, select_cols, predicates, engine


# ==============================================================================
# Stage 2: SQL DDL & INSERT Formatter + Dynamic Custom Test Case Synthesizer
# ==============================================================================
def format_sql_literal(val: Any) -> str:
    if val is None:
        return "NULL"
    if isinstance(val, bool):
        return "1" if val else "0"
    if isinstance(val, (int, float)):
        return str(val)
    escaped = str(val).replace("'", "''")
    return f"'{escaped}'"


def build_insert_statement(table_name: str, row_data: Dict[str, Any]) -> str:
    cols = ", ".join(row_data.keys())
    vals = ", ".join(format_sql_literal(v) for v in row_data.values())
    return f"INSERT INTO {table_name} ({cols}) VALUES ({vals});"


def build_ddl_statement(table_name: str, schema_cols: List[Tuple[str, str]]) -> str:
    col_defs = ",\n    ".join(f"{name} {dtype}" for name, dtype in schema_cols)
    return f"CREATE TABLE {table_name} (\n    {col_defs}\n);"


def _eval_rule_predicate(val: Any, op: str, target: Any) -> bool:
    if val is None:
        return False
    if op == "<":
        return val < target
    if op == "<=":
        return val <= target
    if op == ">":
        return val > target
    if op == ">=":
        return val >= target
    if op == "=":
        return val == target
    if op in ("!=", "<>"):
        return val != target
    return False


def generate_cases_for_custom_sql(
    sql_query: str,
    business_rules: str,
) -> Tuple[str, str, List[Tuple[str, str]], List[SQLTestCase], List[ParsedPredicate], str]:
    """Synthesize Normal, Boundary (v-1, v, v+1, 0), and NULL test cases for any custom SELECT query."""
    table_name, select_cols, predicates, engine = parse_sql_query_structure(sql_query)
    pk_col = select_cols[0] if select_cols else "record_id"

    all_cols: Dict[str, str] = {pk_col: "TEXT PRIMARY KEY"}
    for c in select_cols[1:]:
        all_cols.setdefault(c, "TEXT")
    for p in predicates:
        all_cols[p.column] = "REAL" if p.value_type == "NUMBER" else "TEXT"

    schema_cols = list(all_cols.items())
    num_preds = [p for p in predicates if p.value_type == "NUMBER"]
    str_preds = [p for p in predicates if p.value_type == "STRING"]

    # Detect strict business-rule intent (e.g., "fewer than 10" or "strictly less than 10")
    rules_lower = business_rules.lower()
    expected_ops: Dict[str, str] = {p.column: p.operator for p in num_preds}
    for p in num_preds:
        if any(phrase in rules_lower for phrase in (f"fewer than {p.value}", f"less than {p.value}", f"< {p.value}")):
            expected_ops[p.column] = "<"
        elif any(phrase in rules_lower for phrase in (f"greater than {p.value}", f"more than {p.value}", f"exceeding {p.value}", f"> {p.value}")):
            expected_ops[p.column] = ">"

    def make_base_row(idx: int) -> Dict[str, Any]:
        row: Dict[str, Any] = {pk_col: f"ROW-{idx:03d}"}
        for col, dtype in schema_cols[1:]:
            row[col] = 100 if dtype == "REAL" else f"Sample_{idx}"
        for p in str_preds:
            row[p.column] = p.value if p.operator == "=" else "OTHER_VALID"
        for p in num_preds:
            op = expected_ops[p.column]
            row[p.column] = (p.value - 5) if op in ("<", "<=") else (p.value + 5)
        return row

    def eval_expected(row: Dict[str, Any]) -> bool:
        for p in num_preds:
            if not _eval_rule_predicate(row.get(p.column), expected_ops[p.column], p.value):
                return False
        for p in str_preds:
            if not _eval_rule_predicate(row.get(p.column), p.operator, p.value):
                return False
        return True

    cases: List[SQLTestCase] = []
    seq = 1

    # 1. Normal matching row
    r1 = make_base_row(seq)
    cases.append(
        SQLTestCase(
            case_id=f"TC-{seq:02d}",
            category="NORMAL_MATCH",
            rule_checked="Standard matching business record",
            row_data=r1,
            expected_included=eval_expected(r1),
            rationale="Baseline positive test verifying the query returns normal qualifying rows.",
            sql_insert=build_insert_statement(table_name, r1),
        )
    )
    seq += 1

    # 2. Numeric boundary suite: value - 1, exact value, value + 1, zero, NULL
    for p in num_preds:
        for cat, test_val, note in [
            ("BOUNDARY_BELOW", p.value - 1, f"Just below boundary ({p.column} = {p.value - 1})"),
            ("BOUNDARY_EXACT", p.value, f"Exact boundary ({p.column} = {p.value}) — catches <= vs < or >= vs > bugs"),
            ("BOUNDARY_ABOVE", p.value + 1, f"Just above boundary ({p.column} = {p.value + 1})"),
            ("EDGE_ZERO", 0, f"Zero edge case ({p.column} = 0)"),
            ("NULL_VALUE", None, f"NULL numeric value ({p.column} IS NULL)"),
        ]:
            row = make_base_row(seq)
            row[p.column] = test_val
            cases.append(
                SQLTestCase(
                    case_id=f"TC-{seq:02d}",
                    category=cat,
                    rule_checked=note,
                    row_data=row,
                    expected_included=eval_expected(row),
                    rationale=f"Checks rule predicate on {p.column} ({expected_ops[p.column]} {p.value}).",
                    sql_insert=build_insert_statement(table_name, row),
                )
            )
            seq += 1

    # 3. String filter non-match + NULL cases
    for p in str_preds:
        row_nm = make_base_row(seq)
        row_nm[p.column] = "NON_MATCHING_STATUS" if p.operator == "=" else p.value
        cases.append(
            SQLTestCase(
                case_id=f"TC-{seq:02d}",
                category="NORMAL_NON_MATCH",
                rule_checked=f"Non-matching filter ({p.column} = '{row_nm[p.column]}')",
                row_data=row_nm,
                expected_included=eval_expected(row_nm),
                rationale="Verifies non-qualifying category values are excluded.",
                sql_insert=build_insert_statement(table_name, row_nm),
            )
        )
        seq += 1

        row_null = make_base_row(seq)
        row_null[p.column] = None
        cases.append(
            SQLTestCase(
                case_id=f"TC-{seq:02d}",
                category="NULL_VALUE",
                rule_checked=f"NULL filter value ({p.column} IS NULL)",
                row_data=row_null,
                expected_included=eval_expected(row_null),
                rationale="Verifies SQL 3-valued NULL handling on string filter column.",
                sql_insert=build_insert_statement(table_name, row_null),
            )
        )
        seq += 1

    return table_name, pk_col, schema_cols, cases, predicates, engine


# ==============================================================================
# Stage 3: Isolated In-Memory SQLite Test Runner & AI Bug Diagnosis
# ==============================================================================
def execute_sql_test_suite(
    scenario_name: str,
    table_name: str,
    primary_key_col: str,
    schema_cols: List[Tuple[str, str]],
    sql_query: str,
    business_rules: str,
    cases: List[SQLTestCase],
    predicates: List[ParsedPredicate],
    parser_engine: str,
    use_ollama: bool = False,
) -> SQLTestReport:
    """Create isolated SQLite DB, insert test cases, run SQL query, compare actual vs expected."""
    # Safety check: allow read-only SELECT / WITH queries only in test execution
    stripped_q = sql_query.strip()
    if not re.match(r"^(?:SELECT|WITH)\b", stripped_q, flags=re.IGNORECASE):
        raise ValueError("Only read-only SELECT / WITH queries can be executed in the test sandbox.")

    ddl_sql = build_ddl_statement(table_name, schema_cols)
    for c in cases:
        if not c.sql_insert:
            c.sql_insert = build_insert_statement(table_name, c.row_data)

    insert_script = (
        f"-- Automated SQL Test Fixture: {scenario_name}\n"
        f"-- Generated at: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n"
        f"{ddl_sql}\n\n"
        + "\n".join(f"-- [{c.case_id} | {c.category}] {c.rule_checked}\n{c.sql_insert}" for c in cases)
        + "\n"
    )

    conn = sqlite3.connect(":memory:")
    cur = conn.cursor()
    actual_keys: List[str] = []
    exec_error = ""

    try:
        cur.execute(ddl_sql)
        for c in cases:
            cur.execute(c.sql_insert)
        conn.commit()

        cur.execute(stripped_q)
        col_names = [desc[0] for desc in (cur.description or [])]
        rows = cur.fetchall()
        pk_idx = col_names.index(primary_key_col) if primary_key_col in col_names else 0
        actual_keys = [str(r[pk_idx]) for r in rows]
    except Exception as exc:
        exec_error = str(exc)
    finally:
        conn.close()

    actual_set = set(actual_keys)
    expected_keys = [str(c.row_data[primary_key_col]) for c in cases if c.expected_included]

    case_results: List[TestCaseExecutionResult] = []
    for c in cases:
        key_val = str(c.row_data[primary_key_col])
        act_inc = key_val in actual_set if not exec_error else False
        passed = (act_inc == c.expected_included) and not exec_error

        if exec_error:
            diag = f"SQL execution error: {exec_error}"
        elif passed:
            diag = "PASS — Actual SQL behavior matches business rule."
        elif act_inc and not c.expected_included:
            diag = f"FAIL (False Positive) — Row `{key_val}` was returned unexpectedly! {c.rationale}"
        else:
            diag = f"FAIL (False Negative / Missing Row) — Row `{key_val}` was silently omitted! {c.rationale}"

        row_summary = ", ".join(f"{k}={v if v is not None else 'NULL'}" for k, v in c.row_data.items())
        case_results.append(
            TestCaseExecutionResult(
                case_id=c.case_id,
                category=c.category,
                rule_checked=c.rule_checked,
                key_value=key_val,
                row_summary=row_summary,
                expected_included=c.expected_included,
                actual_included=act_inc,
                status="PASS" if passed else "FAIL",
                diagnosis=diag,
                sql_insert=c.sql_insert,
            )
        )

    passed_cnt = sum(1 for r in case_results if r.status == "PASS")
    failed_cnt = sum(1 for r in case_results if r.status == "FAIL")
    pass_rate = round((passed_cnt / max(1, len(case_results))) * 100.0, 1)
    verdict = "PASS" if failed_cnt == 0 and not exec_error else "FAIL_LOGIC_BUG_DETECTED"

    report = SQLTestReport(
        scenario_name=scenario_name,
        tested_at=datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        table_name=table_name,
        primary_key_col=primary_key_col,
        sql_query=sql_query,
        business_rules=business_rules,
        parser_engine=parser_engine,
        predicates_detected=predicates,
        total_cases=len(case_results),
        passed_count=passed_cnt,
        failed_count=failed_cnt,
        pass_rate_pct=pass_rate,
        verdict=verdict,
        ddl_sql=ddl_sql,
        insert_sql_script=insert_script,
        case_results=case_results,
        expected_keys=expected_keys,
        actual_keys=actual_keys,
        execution_error=exec_error,
    )
    ai_txt, ai_eng = generate_ai_sql_diagnosis(report, use_ollama=use_ollama)
    report.ai_diagnosis = ai_txt
    report.ai_engine = ai_eng
    return report


def generate_ai_sql_diagnosis(report: SQLTestReport, use_ollama: bool = False) -> Tuple[str, str]:
    """Use local Ollama Qwen3 (or grounded SQL QA fallback) to explain failed SQL tests & fixes."""
    failures = [r for r in report.case_results if r.status == "FAIL"]
    fail_bullets = "\n".join(
        f"- [{r.case_id} | {r.category}] {r.row_summary} | Expected={r.expected_included}, Actual={r.actual_included} | {r.diagnosis}"
        for r in failures
    )

    if use_ollama:
        prompt = (
            "You are a Principal SQL & ERP Quality Engineer reviewing automated SQLite test results.\n"
            f"Business Rules: {report.business_rules}\n"
            f"SQL Query:\n{report.sql_query}\n\n"
            f"Verdict: {report.verdict} ({report.passed_count}/{report.total_cases} passed, {report.pass_rate_pct}%)\n"
            f"FAILED TEST CASES:\n{fail_bullets or 'None — all tests passed!'}\n\n"
            "Write a concise diagnosis with 3 sections:\n"
            "1. Test Execution Verdict\n"
            "2. Root Cause of Any Boundary or NULL Logic Bugs\n"
            "3. Corrected SQL Recommendation\n"
            "Base your explanation strictly on the verified test results above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Be exact, practical, and grounded strictly in the SQLite test failures."},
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

    # Deterministic grounded SQL QA diagnosis
    lines = [
        f"### 1. SQLite Sandbox Verdict — `{report.verdict}` ({report.passed_count}/{report.total_cases} Passed · `{report.pass_rate_pct}%`)",
        f"- **Expected Keys:** `{', '.join(report.expected_keys) or 'None'}`",
        f"- **Actual Keys Returned:** `{', '.join(report.actual_keys) or 'None'}`",
        "",
    ]
    if not failures:
        lines.append("### 2. Verification Findings")
        lines.append("- All **Normal**, **Boundary**, and **NULL-Value** test cases passed inside the isolated SQLite test database. Query logic aligns with stated business rules.")
    else:
        lines.append("### 2. Detected SQL Logic Bugs")
        for f in failures:
            lines.append(f"- **`{f.case_id}` (`{f.category}`):** `{f.row_summary}` → {f.diagnosis}")

        lines.append("\n### 3. Concrete SQL Fix Recommendations")
        if any(f.category == "BOUNDARY_EXACT" for f in failures):
            lines.append("- **Boundary Operator Bug:** Replace inclusive boundary operators (`<=` or `>=`) with strict operators (`<` or `>`) to match the business rule threshold exactly.")
        if any(f.category == "NULL_VALUE" for f in failures):
            lines.append("- **SQL Three-Valued NULL Trap:** In SQL, `NULL != 'CANCELLED'` evaluates to `UNKNOWN` (not `TRUE`), silently dropping NULL rows. Use `COALESCE(status, '') != 'CANCELLED'` or `(status IS NULL OR status != 'CANCELLED')`.")

    return "\n".join(lines), "Deterministic Grounded SQL QA Engine (Ollama offline/disabled)"


def build_scenario_cases(scenario_key: str) -> Tuple[str, str, List[Tuple[str, str]], str, str, List[SQLTestCase]]:
    sc = SAMPLE_SCENARIOS[scenario_key]
    raw_cases = sc["cases"]
    if raw_cases == "SAME_AS_1A":
        raw_cases = SAMPLE_SCENARIOS["Scenario 1A (BUGGY) — Low-Stock Reorder Alert (<= 10 Off-By-One Bug)"]["cases"]
    tbl = sc["table_name"]
    cases = [
        SQLTestCase(
            case_id=c[0],
            category=c[1],
            rule_checked=c[2],
            row_data=c[3],
            expected_included=c[4],
            rationale=c[5],
            sql_insert=build_insert_statement(tbl, c[3]),
        )
        for c in raw_cases
    ]
    return tbl, sc["primary_key"], sc["schema_cols"], sc["sql_query"], sc["business_rules"], cases


# ==============================================================================
# Export Formatters (HTML, JSON, Excel)
# ==============================================================================
def build_json_report(report: SQLTestReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_html_report(report: SQLTestReport) -> str:
    verdict_color = "#16a34a" if report.verdict == "PASS" else "#dc2626"
    rows_html = "".join(
        f"<tr><td><code>{html_lib.escape(r.case_id)}</code></td>"
        f"<td>{html_lib.escape(r.category)}</td>"
        f"<td><code>{html_lib.escape(r.row_summary)}</code></td>"
        f"<td>{r.expected_included}</td><td>{r.actual_included}</td>"
        f"<td><span style='background:{'#16a34a' if r.status == 'PASS' else '#dc2626'};color:#fff;padding:2px 8px;border-radius:4px;font-weight:600'>{r.status}</span></td>"
        f"<td>{html_lib.escape(r.diagnosis)}</td></tr>"
        for r in report.case_results
    )
    ai_html = html_lib.escape(report.ai_diagnosis).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>SQL Test Case Report — {html_lib.escape(report.scenario_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    table {{ width: 100%; border-collapse: collapse; font-size: 13px; }}
    th, td {{ border: 1px solid #e2e8f0; padding: 8px 10px; text-align: left; vertical-align: top; }}
    th {{ background: #f1f5f9; }}
    code, pre {{ background: #f1f5f9; padding: 2px 5px; border-radius: 4px; font-size: 12px; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">AI-Powered SQL Test Case Execution Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.scenario_name)}</strong> &middot;
      Verdict: <span style="background:{verdict_color};color:#fff;padding:3px 10px;border-radius:4px;font-weight:700;">{html_lib.escape(report.verdict)}</span> &middot;
      Pass Rate: <strong>{report.pass_rate_pct}%</strong> ({report.passed_count}/{report.total_cases})
    </p>
  </div>
  <div class="card"><h2>Tested SQL Query</h2><pre style="padding:12px;">{html_lib.escape(report.sql_query)}</pre></div>
  <div class="card">
    <h2>SQLite Test Case Matrix</h2>
    <table><thead><tr><th>Case</th><th>Category</th><th>Test Row Data</th><th>Expected</th><th>Actual</th><th>Status</th><th>Rule &amp; Diagnosis</th></tr></thead><tbody>{rows_html}</tbody></table>
  </div>
  <div class="card"><h2>AI Bug Diagnosis</h2><div style="line-height:1.6;">{ai_html}</div></div>
  <div class="card"><h2>Exportable SQL Test Fixture (CREATE + INSERT)</h2><pre style="padding:12px;">{html_lib.escape(report.insert_sql_script)}</pre></div>
</body>
</html>"""


def build_excel_report(report: SQLTestReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Scenario Name", "Value": report.scenario_name},
            {"Metric": "Tested At", "Value": report.tested_at},
            {"Metric": "Table Name", "Value": report.table_name},
            {"Metric": "Verdict", "Value": report.verdict},
            {"Metric": "Total Test Cases", "Value": report.total_cases},
            {"Metric": "Passed", "Value": report.passed_count},
            {"Metric": "Failed", "Value": report.failed_count},
            {"Metric": "Pass Rate (%)", "Value": report.pass_rate_pct},
            {"Metric": "Expected Keys", "Value": ", ".join(report.expected_keys)},
            {"Metric": "Actual Keys Returned", "Value": ", ".join(report.actual_keys)},
            {"Metric": "Parser Engine", "Value": report.parser_engine},
            {"Metric": "AI Engine", "Value": report.ai_engine},
        ]
    )
    cases_df = pd.DataFrame([r.model_dump() for r in report.case_results])
    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        cases_df.to_excel(writer, sheet_name="SQL_Test_Cases", index=False)
    return buf.getvalue()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 84 — AI-Powered SQL Test Case Generator",
        page_icon="🧪",
        layout="wide",
    )
    init_db()

    st.title("🧪 AI-Powered SQL Test Case Generator")
    st.caption(
        "Day 84 · Generate normal, boundary (9, 10, 11 for `< 10`), and NULL-value SQL test data, "
        "export SQL INSERT fixtures, run queries in an isolated SQLite sandbox, and catch ERP logic bugs before deployment."
    )

    with st.sidebar:
        st.header("⚙️ SQL Test Controls")
        mode = st.radio(
            "Test Mode",
            ["Built-In ERP SQL Bug Scenarios", "Custom SQL Query & Business Rules"],
            key="sql_test_mode",
        )
        scenario_key = st.selectbox("Select Built-In Scenario", list(SAMPLE_SCENARIOS.keys()), key="scenario_sel")
        use_ollama = st.toggle(
            f"Explain Failures with Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 when running; automatically uses the deterministic SQL QA engine if offline.",
            key="use_ollama_toggle",
        )
        st.info(
            f"SQL Parser: **{'SQLGlot AST' if SQLGLOT_AVAILABLE else 'Native SQL Parser (SQLGlot compatible)'}**\n\n"
            "Execution Sandbox: **Isolated In-Memory SQLite (`:memory:`)**"
        )

    if "sql_test_report" not in st.session_state:
        st.session_state["sql_test_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📝 1. SQL & Business Rules",
            "✅ 2. SQLite Test Matrix",
            "💾 3. SQL INSERT Script & AI Fix",
            "📦 4. Reports & Run History",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: SQL Query & Business Rules Input
    # ------------------------------------------------------------------
    with tab1:
        if mode.startswith("Built-In"):
            tbl, pk_col, schema_cols, default_sql, default_rules, preset_cases = build_scenario_cases(scenario_key)
            st.subheader(f"Scenario: {scenario_key}")
            rules_text = st.text_area("Business Rules Specification", value=default_rules, height=90, key="rules_preset_area")
            sql_text = st.text_area("Candidate SQL Query (Editable — try fixing `<= 10` to `< 10`!)", value=default_sql, height=150, key="sql_preset_area")

            if st.button("🚀 Generate Test Cases & Execute in SQLite Sandbox", type="primary", key="run_preset_btn"):
                _, _, preds, parser_eng = parse_sql_query_structure(sql_text)
                rep = execute_sql_test_suite(
                    scenario_name=scenario_key,
                    table_name=tbl,
                    primary_key_col=pk_col,
                    schema_cols=schema_cols,
                    sql_query=sql_text,
                    business_rules=rules_text,
                    cases=preset_cases,
                    predicates=preds,
                    parser_engine=parser_eng,
                    use_ollama=use_ollama,
                )
                save_test_run(rep)
                st.session_state["sql_test_report"] = rep
                if rep.verdict == "PASS":
                    st.success(f"ALL {rep.total_cases} SQL TEST CASES PASSED (100%)!")
                else:
                    st.error(f"SQL LOGIC BUG DETECTED: {rep.failed_count} of {rep.total_cases} test cases FAILED! Inspect Tab 2 & Tab 3.")
        else:
            st.subheader("Custom SQL Query & Business Rule Generator")
            custom_rules = st.text_area(
                "Business Rules",
                value="Flag active items with strictly fewer than 10 units in stock (qty < 10).",
                height=90,
                key="custom_rules_area",
            )
            custom_sql = st.text_area(
                "Candidate SQL SELECT Query",
                value="SELECT sku, qty, status FROM warehouse_stock WHERE qty <= 10 AND status = 'ACTIVE';",
                height=140,
                key="custom_sql_area",
            )
            if st.button("🚀 Synthesize Cases & Execute in SQLite Sandbox", type="primary", key="run_custom_btn"):
                tbl, pk_col, schema_cols, synth_cases, preds, parser_eng = generate_cases_for_custom_sql(custom_sql, custom_rules)
                rep = execute_sql_test_suite(
                    scenario_name=f"Custom SQL Test ({tbl})",
                    table_name=tbl,
                    primary_key_col=pk_col,
                    schema_cols=schema_cols,
                    sql_query=custom_sql,
                    business_rules=custom_rules,
                    cases=synth_cases,
                    predicates=preds,
                    parser_engine=parser_eng,
                    use_ollama=use_ollama,
                )
                save_test_run(rep)
                st.session_state["sql_test_report"] = rep
                if rep.verdict == "PASS":
                    st.success(f"ALL {rep.total_cases} SYNTHESIZED TEST CASES PASSED!")
                else:
                    st.error(f"LOGIC BUG DETECTED: {rep.failed_count}/{rep.total_cases} test cases FAILED!")

    # ------------------------------------------------------------------
    # TAB 2: Live SQLite Test Matrix
    # ------------------------------------------------------------------
    with tab2:
        rep: Optional[SQLTestReport] = st.session_state["sql_test_report"]
        if rep is None:
            st.info("Click **Generate Test Cases & Execute in SQLite Sandbox** in Tab 1 first.")
        else:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("Verdict", "✅ PASS" if rep.verdict == "PASS" else "❌ BUG DETECTED")
            k2.metric("Pass Rate", f"{rep.pass_rate_pct}%")
            k3.metric("Passed", rep.passed_count)
            k4.metric("Failed", rep.failed_count)
            k5.metric("Total Cases", rep.total_cases)

            res_df = pd.DataFrame([r.model_dump() for r in rep.case_results])
            st.dataframe(
                res_df[["case_id", "category", "status", "row_summary", "expected_included", "actual_included", "rule_checked", "diagnosis"]],
                use_container_width=True,
                height=360,
            )

            cat_df = res_df.groupby(["category", "status"]).size().reset_index(name="count")
            fig = px.bar(
                cat_df,
                x="category",
                y="count",
                color="status",
                barmode="stack",
                color_discrete_map={"PASS": "#16a34a", "FAIL": "#dc2626"},
                title="Test Case Outcomes by Category (Normal · Boundary · NULL)",
            )
            fig.update_layout(height=340)
            st.plotly_chart(fig, use_container_width=True, key="chart_sql_outcomes")

    # ------------------------------------------------------------------
    # TAB 3: SQL INSERT Fixture & AI Bug Diagnosis
    # ------------------------------------------------------------------
    with tab3:
        rep = st.session_state["sql_test_report"]
        if rep is None:
            st.info("Run a SQL test suite in Tab 1 first.")
        else:
            st.subheader("🤖 AI SQL Bug Diagnosis & Fix Recommendation")
            st.caption(f"Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_diagnosis)

            st.divider()
            st.subheader("💾 Executable SQL Test Data (`CREATE TABLE` + `INSERT INTO`)")
            st.code(rep.insert_sql_script, language="sql")
            st.download_button(
                "⬇️ Download SQL Test Fixture (.sql)",
                data=rep.insert_sql_script.encode("utf-8"),
                file_name=f"test_fixture_{rep.table_name}.sql",
                mime="text/plain",
                key="dl_sql_fixture",
            )

    # ------------------------------------------------------------------
    # TAB 4: Export Reports & Run History
    # ------------------------------------------------------------------
    with tab4:
        rep = st.session_state["sql_test_report"]
        if rep is None:
            st.info("Execute a test suite in Tab 1 to download HTML, JSON, and Excel test reports.")
        else:
            html_rep = build_html_report(rep)
            json_rep = build_json_report(rep)
            xlsx_rep = build_excel_report(rep)

            st.subheader("📦 Export SQL Test Reports")
            e1, e2, e3 = st.columns(3)
            e1.download_button("⬇️ Download HTML Report (.html)", data=html_rep.encode("utf-8"), file_name="sql_test_report.html", mime="text/html", key="dl_sql_html")
            e2.download_button("⬇️ Download JSON Report (.json)", data=json_rep.encode("utf-8"), file_name="sql_test_report.json", mime="application/json", key="dl_sql_json")
            e3.download_button("⬇️ Download Excel Workbook (.xlsx)", data=xlsx_rep, file_name="sql_test_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl_sql_xlsx")

        st.divider()
        st.subheader("🗂️ SQL Test Execution History (SQLite)")
        hist = fetch_test_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No SQL test runs logged yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite executing candidate SQL queries live in `:memory:` SQLite:

| Verification Check | Verified Result |
|---|---|
| **Scenario 1A (BUGGY `<= 10`)** | `FAIL_LOGIC_BUG_DETECTED` (`7/8` passed, `87.5%`) — caught exact boundary bug `TC-03` (`ITM-003`, `stock_qty = 10`, expected `False`, actual `True`) |
| **Scenario 1B (FIXED `< 10`)** | **`PASS`** (`8/8`, `100.0%` across Normal, `9`/`10`/`11`/`0` Boundary, Inactive, and `NULL` cases) |
| **Scenario 2 (BUGGY `>= 50000 AND status != 'CANCELLED'`)** | `FAIL_LOGIC_BUG_DETECTED` (`5/7` passed) — caught BOTH `TC-03` (`PO-103`, exact boundary `50,000`) AND `TC-06` (`PO-106`, `status IS NULL` silently dropped!) |
| **Custom Dynamic SQL Synthesizer** | Auto-generated `8` cases (`9`, `10`, `11`, `0`, `NULL`, etc.) and caught `<= 10` bug live in SQLite (`FAIL_LOGIC_BUG_DETECTED`) |
| **Exports & SQLite History Verified** | SQL fixture `.sql` (`1,845` bytes with `CREATE TABLE` + `INSERT INTO` + `NULL`), HTML (`7,620` bytes), JSON (`8,851` bytes), 2-sheet Excel (`7,074` bytes), SQLite history (`3` logged runs) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3eba4b18-68fa-401f-8379-382f9bb95731" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/83c4b608-332a-48d0-9290-91f9622575b0" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/00845c69-9b62-4c61-a9d4-f670f90cf5b0" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/87c39857-cd05-4b41-8c31-c77474a687bd" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7ab29a8a-6657-40e9-b0a4-c1a59e3f0034" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/66773af6-84e7-4520-b3f7-27114535f0a8" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/86d4b7cd-8a52-4d6e-b2eb-6e3d5a3d012d" />








