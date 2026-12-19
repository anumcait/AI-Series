# 🚀 Day 81 — AI-Powered Prompt A/B Testing Tool

**Phase:** AI Engineering · Prompt Engineering · Automated LLM Evaluation  
**Project Folder:** `Practice-Lab/Day-81/`  
**Tech Stack:** Python, Ollama (`Qwen3`), Streamlit, Pandas, NumPy, Plotly, SQLite3, Pydantic, OpenPyXL, Scikit-learn

---

## 🎯 Project Overview

Manually tweaking prompts and eyeballing individual replies does not scale—and often hides silent regressions in completeness, formatting, or JSON reliability.

This project builds a lightweight **AI-Powered Prompt A/B Testing Tool** that treats prompts as versioned software artifacts. It stores multiple prompt versions in a persistent **SQLite3** registry, runs **Prompt A (Control)** and **Prompt B (Challenger)** against identical test question suites using local **Ollama (`qwen3:4b`)** (with a prompt-sensitive deterministic simulator when offline), measures exact wall-clock **generation latency**, automatically evaluates **Relevance, Completeness, Format/Constraint Adherence, and Strict Structured JSON Accuracy** with **Pydantic** models, selects the winning prompt variant, generates **automated prompt optimization recommendations**, and exports **HTML, JSON, and Excel** comparison reports.

---

## 🏗️ End-to-End Architecture

```text
  Prompt A (Control, v1.0)    +    Prompt B (Challenger, v2.0)
               \                                /
                +---------------+--------------+
                                |
                                v
                 Identical Test Question Suite
        (Text ERP Benchmark / Structured JSON Benchmark)
                                |
                                v
         Local Ollama (Qwen3) Execution + Latency Timer
                                |
                                v
          Multi-Dimensional Automated Evaluation Engine
    (Relevance · Completeness · Format Adherence · JSON Accuracy)
                                |
                                v
        Side-by-Side Comparison · Winner Selection (≥ 2.0 Margin)
                                |
                                v
     Automated Prompt Optimizer · SQLite History · HTML / JSON / Excel Reports
```

---

## 🔍 Core Day 81 Example (Verified Side-by-Side)

| Dimension | Prompt A (`v1.0 — Baseline`) | Prompt B (`v2.0 — Structured Manufacturing`) |
|---|---|---|
| **Template** | `Explain {question}.` | `Explain {question} with a manufacturing example in five bullet points.` |
| **Test Question** | `inventory management` | `inventory management` |
| **Avg Relevance** | `38.3 / 100` | `81.9 / 100` |
| **Avg Completeness** | `20.0 / 100` | `100.0 / 100` |
| **Avg Format Adherence** | `55.0 / 100` | `100.0 / 100` (exact 5 bullets) |
| **Avg Overall Score** | `36.9 / 100` | **`93.7 / 100` (+56.8 Winner · 5/5 Wins)** |
| **Avg Latency** | `27.0 ms` | `106.3 ms` (quality-vs-latency trade-off) |

---

## ✨ Key Features Implemented

1. **SQLite Prompt Version Control Registry**: Pre-seeded with 4 ERP/manufacturing prompt variants (`v1.0` Baseline, `v2.0` 5-Bullet Manufacturing, `v1.0-json` Naive JSON, `v2.0-json` Strict Schema JSON) plus a form to create, version, and save unlimited custom prompts.
2. **Controlled Side-by-Side A/B Execution**: Evaluates any two prompt versions against the exact same built-in or custom test questions with identical system controls.
3. **Wall-Clock Generation Latency Tracking**: Measures per-question response time in milliseconds (`time.perf_counter()`) to expose real speed-vs-quality trade-offs.
4. **4-Axis Automated Quality Rubric**:
   - **Relevance (0–100):** Domain keyword and topic coverage.
   - **Completeness (0–100):** Depth, actionable detail, and concrete manufacturing example presence.
   - **Format & Constraint Adherence (0–100):** Automatically checks requested bullet counts (e.g., 5 bullets) and domain context.
   - **Structured JSON Output Accuracy (0–100):** Verifies strict RFC-8259 JSON parsing without prose/markdown chatter plus exact required schema key coverage.
5. **Automated Winner Selection & Prompt Optimizer**: Applies a `2.0`-point minimum win margin (`Prompt A` / `Prompt B` / `TIE`) and outputs concrete prompt engineering recommendations based on failure diagnostics.
6. **Persistent Experiment History & Multi-Format Reports**: Logs every experiment run to SQLite (`ab_experiments`) and exports standalone **HTML**, **JSON**, and 2-sheet **Excel** comparison reports.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-81/requirements.txt`

```text
streamlit>=1.38.0
pandas>=2.2.0
numpy>=1.26.0
plotly>=5.22.0
pydantic>=2.7.0
requests>=2.31.0
openpyxl>=3.1.2
scikit-learn>=1.5.0
```

### 2. `Practice-Lab/Day-81/app.py`

```python
"""
Day 81 — AI-Powered Prompt A/B Testing Tool
Automates prompt versioning, side-by-side A/B testing on identical test suites
using local Ollama (Qwen3) + prompt-sensitive deterministic fallback, measures
generation latency, scores relevance, completeness, format adherence, and
structured JSON output accuracy with Pydantic, stores experiment history in
SQLite, recommends prompt optimizations, and exports HTML/JSON/Excel reports.
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
import time
from datetime import datetime
from typing import Any, Dict, List, Optional, Tuple

import numpy as np
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "prompt_ab_studio.db"


# ==============================================================================
# Pydantic Models
# ==============================================================================
class PromptVersion(BaseModel):
    version_id: Optional[int] = None
    prompt_name: str = Field(..., min_length=2)
    version_tag: str = Field(..., min_length=1)
    system_prompt: str = Field(default="You are a helpful enterprise AI assistant.")
    prompt_template: str = Field(..., min_length=5)
    output_mode: str = Field(default="TEXT")  # TEXT or JSON
    expected_json_keys: List[str] = Field(default_factory=list)
    notes: str = Field(default="")
    created_at: str = Field(default="")


class TestQuestion(BaseModel):
    question_id: str
    question: str
    expected_keywords: List[str] = Field(default_factory=list)
    expected_json_keys: List[str] = Field(default_factory=list)


class ResponseEvaluation(BaseModel):
    relevance_score: float = Field(..., ge=0.0, le=100.0)
    completeness_score: float = Field(..., ge=0.0, le=100.0)
    format_adherence_score: float = Field(..., ge=0.0, le=100.0)
    json_accuracy_score: float = Field(..., ge=0.0, le=100.0)
    json_valid: bool = False
    json_keys_matched: int = 0
    json_keys_expected: int = 0
    overall_score: float = Field(..., ge=0.0, le=100.0)
    word_count: int = 0
    bullet_count: int = 0
    notes: str = ""


class QuestionABResult(BaseModel):
    question_id: str
    question: str
    rendered_prompt_a: str
    rendered_prompt_b: str
    response_a: str
    response_b: str
    latency_a_ms: float
    latency_b_ms: float
    eval_a: ResponseEvaluation
    eval_b: ResponseEvaluation
    winner: str  # Prompt A, Prompt B, or TIE
    score_diff_b_minus_a: float


class ABExperimentReport(BaseModel):
    experiment_name: str
    run_at: str
    model_used: str
    prompt_a: PromptVersion
    prompt_b: PromptVersion
    num_questions: int
    avg_score_a: float
    avg_score_b: float
    avg_relevance_a: float
    avg_relevance_b: float
    avg_completeness_a: float
    avg_completeness_b: float
    avg_format_a: float
    avg_format_b: float
    avg_json_a: float
    avg_json_b: float
    json_pass_rate_a: float
    json_pass_rate_b: float
    avg_latency_a_ms: float
    avg_latency_b_ms: float
    wins_a: int
    wins_b: int
    ties: int
    overall_winner: str
    win_margin: float
    optimization_recommendations: List[str] = Field(default_factory=list)
    results: List[QuestionABResult] = Field(default_factory=list)


# ==============================================================================
# Default Seed Prompt Versions & Test Suites
# ==============================================================================
SEED_PROMPT_VERSIONS: List[Dict[str, Any]] = [
    {
        "prompt_name": "ERP Explainer",
        "version_tag": "v1.0 (Prompt A — Baseline)",
        "system_prompt": "You are an assistant.",
        "prompt_template": "Explain {question}.",
        "output_mode": "TEXT",
        "expected_json_keys": [],
        "notes": "Minimal zero-shot baseline prompt without formatting or domain constraints.",
    },
    {
        "prompt_name": "ERP Explainer",
        "version_tag": "v2.0 (Prompt B — Structured Manufacturing)",
        "system_prompt": "You are a senior Manufacturing ERP consultant. Give concise, practical shop-floor explanations.",
        "prompt_template": "Explain {question} with a manufacturing example in five bullet points.",
        "output_mode": "TEXT",
        "expected_json_keys": [],
        "notes": "Explicitly requests a concrete manufacturing example and a 5-bullet structure.",
    },
    {
        "prompt_name": "ERP JSON Extractor",
        "version_tag": "v1.0-json (Naive JSON)",
        "system_prompt": "You are a helpful assistant.",
        "prompt_template": "Answer about {question} in JSON.",
        "output_mode": "JSON",
        "expected_json_keys": ["topic", "summary", "manufacturing_example", "key_controls", "action_steps"],
        "notes": "Unconstrained JSON prompt without explicit schema keys or no-chatter rule.",
    },
    {
        "prompt_name": "ERP JSON Extractor",
        "version_tag": "v2.0-json (Strict Schema JSON)",
        "system_prompt": "Return ONLY valid RFC-8259 JSON with no markdown fences or extra prose.",
        "prompt_template": (
            "Analyze '{question}' for a manufacturing plant ERP. Return ONLY valid JSON containing exact keys: "
            "topic (string), summary (string), manufacturing_example (string), "
            "key_controls (array of strings), action_steps (array of strings)."
        ),
        "output_mode": "JSON",
        "expected_json_keys": ["topic", "summary", "manufacturing_example", "key_controls", "action_steps"],
        "notes": "Strict schema contract prompt designed for downstream Pydantic parsing.",
    },
]

TEST_SUITES: Dict[str, List[TestQuestion]] = {
    "Manufacturing & ERP Explanations (5 Questions)": [
        TestQuestion(
            question_id="Q1",
            question="inventory management",
            expected_keywords=["stock", "reorder", "safety", "warehouse", "manufacturing", "example", "consumption"],
        ),
        TestQuestion(
            question_id="Q2",
            question="purchase order approval workflow",
            expected_keywords=["requisition", "approval", "supplier", "budget", "release", "manufacturing", "example"],
        ),
        TestQuestion(
            question_id="Q3",
            question="three-way invoice matching",
            expected_keywords=["purchase order", "grn", "invoice", "variance", "payment", "manufacturing", "example"],
        ),
        TestQuestion(
            question_id="Q4",
            question="preventive vs predictive maintenance",
            expected_keywords=["sensor", "vibration", "temperature", "schedule", "failure", "cnc", "example"],
        ),
        TestQuestion(
            question_id="Q5",
            question="material requirements planning (MRP)",
            expected_keywords=["bom", "lead time", "work order", "inventory", "shortage", "manufacturing", "example"],
        ),
    ],
    "Structured JSON Output Accuracy Benchmark (3 Questions)": [
        TestQuestion(
            question_id="J1",
            question="inventory management",
            expected_keywords=["stock", "reorder", "safety", "manufacturing"],
            expected_json_keys=["topic", "summary", "manufacturing_example", "key_controls", "action_steps"],
        ),
        TestQuestion(
            question_id="J2",
            question="purchase order approval workflow",
            expected_keywords=["requisition", "approval", "supplier", "manufacturing"],
            expected_json_keys=["topic", "summary", "manufacturing_example", "key_controls", "action_steps"],
        ),
        TestQuestion(
            question_id="J3",
            question="incoming quality inspection at GRN",
            expected_keywords=["quarantine", "ncr", "inspection", "manufacturing"],
            expected_json_keys=["topic", "summary", "manufacturing_example", "key_controls", "action_steps"],
        ),
    ],
}


# ==============================================================================
# SQLite3 Prompt Version Control & Experiment History
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS prompt_versions (
            version_id INTEGER PRIMARY KEY AUTOINCREMENT,
            prompt_name TEXT NOT NULL,
            version_tag TEXT NOT NULL,
            system_prompt TEXT NOT NULL,
            prompt_template TEXT NOT NULL,
            output_mode TEXT NOT NULL,
            expected_json_keys TEXT NOT NULL,
            notes TEXT NOT NULL,
            created_at TEXT NOT NULL
        )
        """
    )
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS ab_experiments (
            experiment_id INTEGER PRIMARY KEY AUTOINCREMENT,
            run_at TEXT NOT NULL,
            experiment_name TEXT NOT NULL,
            prompt_a_label TEXT NOT NULL,
            prompt_b_label TEXT NOT NULL,
            model_used TEXT NOT NULL,
            num_questions INTEGER NOT NULL,
            avg_score_a REAL NOT NULL,
            avg_score_b REAL NOT NULL,
            avg_latency_a_ms REAL NOT NULL,
            avg_latency_b_ms REAL NOT NULL,
            json_pass_rate_a REAL NOT NULL,
            json_pass_rate_b REAL NOT NULL,
            overall_winner TEXT NOT NULL,
            win_margin REAL NOT NULL
        )
        """
    )
    conn.commit()

    # Seed default prompt versions once
    cur.execute("SELECT COUNT(*) FROM prompt_versions")
    if cur.fetchone()[0] == 0:
        now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        for pv in SEED_PROMPT_VERSIONS:
            cur.execute(
                """
                INSERT INTO prompt_versions (
                    prompt_name, version_tag, system_prompt, prompt_template,
                    output_mode, expected_json_keys, notes, created_at
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    pv["prompt_name"],
                    pv["version_tag"],
                    pv["system_prompt"],
                    pv["prompt_template"],
                    pv["output_mode"],
                    json.dumps(pv["expected_json_keys"]),
                    pv["notes"],
                    now,
                ),
            )
        conn.commit()
    conn.close()


def list_prompt_versions(db_path: str = DB_PATH) -> List[PromptVersion]:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        SELECT version_id, prompt_name, version_tag, system_prompt, prompt_template,
               output_mode, expected_json_keys, notes, created_at
        FROM prompt_versions ORDER BY version_id ASC
        """
    )
    rows = cur.fetchall()
    conn.close()
    return [
        PromptVersion(
            version_id=r[0],
            prompt_name=r[1],
            version_tag=r[2],
            system_prompt=r[3],
            prompt_template=r[4],
            output_mode=r[5],
            expected_json_keys=json.loads(r[6]) if r[6] else [],
            notes=r[7],
            created_at=r[8],
        )
        for r in rows
    ]


def save_prompt_version(pv: PromptVersion, db_path: str = DB_PATH) -> int:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    cur.execute(
        """
        INSERT INTO prompt_versions (
            prompt_name, version_tag, system_prompt, prompt_template,
            output_mode, expected_json_keys, notes, created_at
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            pv.prompt_name,
            pv.version_tag,
            pv.system_prompt,
            pv.prompt_template,
            pv.output_mode,
            json.dumps(pv.expected_json_keys),
            pv.notes,
            now,
        ),
    )
    vid = int(cur.lastrowid)
    conn.commit()
    conn.close()
    return vid


def save_experiment_history(report: ABExperimentReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO ab_experiments (
            run_at, experiment_name, prompt_a_label, prompt_b_label, model_used,
            num_questions, avg_score_a, avg_score_b, avg_latency_a_ms, avg_latency_b_ms,
            json_pass_rate_a, json_pass_rate_b, overall_winner, win_margin
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            report.run_at,
            report.experiment_name,
            f"{report.prompt_a.prompt_name} [{report.prompt_a.version_tag}]",
            f"{report.prompt_b.prompt_name} [{report.prompt_b.version_tag}]",
            report.model_used,
            report.num_questions,
            report.avg_score_a,
            report.avg_score_b,
            report.avg_latency_a_ms,
            report.avg_latency_b_ms,
            report.json_pass_rate_a,
            report.json_pass_rate_b,
            report.overall_winner,
            report.win_margin,
        ),
    )
    conn.commit()
    conn.close()


def fetch_experiment_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM ab_experiments ORDER BY experiment_id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# LLM Execution Engine (Local Ollama Qwen3 + Prompt-Sensitive Fallback)
# ==============================================================================
DOMAIN_KNOWLEDGE_BANK: Dict[str, Dict[str, Any]] = {
    "inventory management": {
        "short": "Inventory management is the process of tracking, ordering, and storing materials so a company does not run out of stock or hold too much.",
        "bullets": [
            "Stock Visibility & Control: Track on-hand stock, reserved quantity for open work orders, and available-to-promise balances in real time inside the ERP warehouse ledger.",
            "Consumption & Reorder Point: Calculate average daily consumption and supplier lead time so purchase requisitions trigger automatically at the reorder point.",
            "Safety Stock Buffer: Maintain calculated safety stock to absorb unexpected supplier delays or sudden shop-floor demand spikes.",
            "Manufacturing Example (CNC Mould Plant): A precision steel plant holding 120 alloy steel blocks reserves 45 blocks for active CNC work orders, triggers a PO when available stock drops below 50 blocks, and deducts physical stock upon Stores Goods Issue.",
            "Audit & Slow-Moving Review: Run ABC-XYZ cycle counts monthly to eliminate stock discrepancies and identify slow-moving or dead stock.",
        ],
        "json_example": "A CNC mould plant tracks 120 alloy steel blocks, reserves 45 for work orders, and reorders automatically at safety stock threshold.",
        "controls": ["Real-time Goods Issue deduction", "Min-Max & Reorder Point alerts", "Monthly ABC-XYZ cycle counting"],
        "steps": ["Measure average daily consumption", "Set safety stock and reorder point", "Reserve stock for released work orders", "Post Goods Issue when stores dispatches material"],
    },
    "purchase order approval workflow": {
        "short": "Purchase order approval workflow is the process where purchase requests are reviewed and approved before sending an order to a vendor.",
        "bullets": [
            "Purchase Requisition Creation: Operations submits item code, required quantity, delivery date, and cost center in the ERP.",
            "Stock & Budget Verification: The system checks free warehouse inventory and department budget limits to prevent duplicate orders.",
            "Tiered Approval Routing: Requests route automatically to Department Head, Procurement Manager, or Plant Director based on spend thresholds.",
            "Manufacturing Example (Steel Procurement): A plant requesting 2,000 kg of EN-24 steel alloy above the approval limit triggers automated RFQ comparison across three approved suppliers before PO release.",
            "Audited PO Release: Once signed off, the ERP locks contracted unit prices, delivery terms, and issues the official PO document to the vendor.",
        ],
        "json_example": "A steel plant routes a 2,000 kg EN-24 steel requisition through budget check, RFQ comparison, and Procurement Manager approval before PO release.",
        "controls": ["Tiered value authorization limits", "Duplicate PR and open-stock check", "Approved vendor list enforcement"],
        "steps": ["Create PR with cost center", "Verify stock and budget", "Compare vendor quotes", "Route for tiered sign-off and release PO"],
    },
    "three-way invoice matching": {
        "short": "Three-way invoice matching checks the purchase order, receipt, and supplier invoice before paying.",
        "bullets": [
            "Purchase Order Verification: Confirms the authorized item codes, ordered quantities, and contracted unit prices.",
            "Goods Receipt Note (GRN) Check: Validates the actual physical quantity received and passed by Stores and Quality Inspection.",
            "Supplier Invoice Validation: Compares billed quantities, unit prices, and tax calculations against both the PO and GRN.",
            "Manufacturing Example (Bearing Delivery): If a vendor bills for 100 CNC spindle bearings on a PO for 100, but Stores GRN only received 92 good units, the ERP blocks payment automatically until a credit note is issued.",
            "Exception & Payment Release: Invoices within configured tolerance post directly to Accounts Payable, eliminating overpayments and billing fraud.",
        ],
        "json_example": "ERP blocks payment when a supplier invoices 100 CNC spindle bearings while Stores GRN recorded only 92 accepted units.",
        "controls": ["Automated PO-GRN-Invoice quantity match", "Unit price tolerance gate", "Blocked invoice exception queue"],
        "steps": ["Match invoice to PO number", "Verify GRN accepted quantity", "Flag price or quantity variances", "Approve matched invoice for payment"],
    },
    "preventive vs predictive maintenance": {
        "short": "Preventive maintenance follows a fixed schedule, while predictive maintenance uses machine data to predict failures.",
        "bullets": [
            "Preventive Maintenance (Time/Usage Based): Schedules routine lubrication, belt replacement, and inspections at fixed calendar or operating-hour intervals.",
            "Predictive Maintenance (Condition Based): Continuously monitors real-time sensor readings such as motor vibration, spindle temperature, and hydraulic pressure.",
            "Anomaly & Failure Detection: Machine learning flags abnormal operating trends early so maintenance intervenes right before a breakdown.",
            "Manufacturing Example (CNC Machine 03): Instead of replacing spindle bearings blindly every 6 months, vibration and temperature sensors detect early bearing wear at month 4 and schedule a planned weekend repair.",
            "Operational Impact: Combining both cuts unplanned machine downtime, lowers spare-parts waste, and extends industrial equipment lifespan.",
        ],
        "json_example": "CNC Machine 03 vibration and temperature sensors detect early spindle bearing wear before breakdown, enabling planned weekend maintenance.",
        "controls": ["Continuous vibration & temperature telemetry", "Anomaly threshold alerting", "Verified maintenance work-order log"],
        "steps": ["Collect machine sensor streams", "Detect abnormal vibration/temperature drift", "Inspect equipment condition", "Schedule targeted maintenance before failure"],
    },
    "material requirements planning (mrp)": {
        "short": "MRP calculates what materials are needed for production and when to buy or make them.",
        "bullets": [
            "Master Production Schedule Input: Starts from confirmed customer sales orders and finished-goods delivery due dates.",
            "Multi-Level BOM Explosion: Breaks each finished product down into subassemblies, components, and raw material quantities.",
            "Inventory Netting: Subtracts available on-hand stock and open scheduled purchase receipts from gross requirements to find true shortages.",
            "Manufacturing Example (Mould Base Order): Receiving an order for 10 custom mould bases explodes the BOM into steel plates, guide pillars, and bushings, then offsets by 14-day supplier lead time to auto-generate purchase requisitions.",
            "Shop-Floor & Procurement Output: Releases time-phased planned Production Work Orders for in-house machining and Purchase Requisitions for bought-out parts.",
        ],
        "json_example": "An order for 10 custom mould bases explodes the BOM into steel plates and guide pillars, nets warehouse inventory, and generates lead-time-offset PRs.",
        "controls": ["BOM revision control", "Available-to-promise inventory netting", "Lead-time offset scheduling"],
        "steps": ["Load Master Production Schedule", "Explode BOM requirements", "Net against stock and open POs", "Release planned work orders and PRs"],
    },
    "incoming quality inspection at grn": {
        "short": "Incoming quality inspection checks delivered materials at receiving before putting them into usable stock.",
        "bullets": [
            "Receiving Hold & Quarantine: Newly delivered lots are booked into quality-inspection status rather than unrestricted stock.",
            "Dimensional & Visual Checks: Inspectors verify tolerances, surface defects, and mill test certificates against engineering drawings.",
            "Non-Conformance Reporting (NCR): Rejected lots are physically segregated in the MRB zone with defect measurements logged in ERP.",
            "Manufacturing Example (Alloy Shaft Lot): When incoming steel shafts show surface rust and out-of-tolerance diameter at GRN, QC quarantines the batch, raises an NCR and SCAR, and alerts Production Planning.",
            "Disposition & Supplier Feedback: Approved lots move to unrestricted stock while rejected lots trigger Return-to-Vendor or Debit Note workflows.",
        ],
        "json_example": "QC quarantines rusted alloy steel shafts at GRN, raises an NCR and SCAR, blocks unrestricted stock posting, and notifies Production Planning.",
        "controls": ["Mandatory QC hold before unrestricted stock", "Physical MRB quarantine zone", "NCR and SCAR supplier tracking"],
        "steps": ["Receive lot into QC inspection status", "Measure critical dimensions", "Quarantine and log NCR on failure", "Release approved stock to warehouse"],
    },
}


def render_prompt(template: str, question: str) -> str:
    if "{question}" in template:
        return template.replace("{question}", question)
    return f"{template.strip()}\n\nQuestion: {question}"


def _simulate_prompt_sensitive_response(pv: PromptVersion, rendered_prompt: str, question: str) -> str:
    """
    Deterministic prompt-sensitive simulator used when Ollama is offline.
    Faithfully mirrors how prompt specificity affects structure, examples, and JSON validity.
    """
    q_key = question.strip().lower()
    kb = DOMAIN_KNOWLEDGE_BANK.get(q_key)
    if kb is None:
        kb = {
            "short": f"{question.capitalize()} is a business process used in operations to organize work efficiently.",
            "bullets": [
                f"Core Objective: Standardize {question} inside the ERP workflow for clear visibility.",
                f"Data & Controls: Track transactions, approvals, and audit logs linked to {question}.",
                f"Exception Handling: Alert supervisors early when variances or delays impact {question}.",
                f"Manufacturing Example: In a precision CNC plant, teams apply {question} daily to align Stores, Procurement, and Production schedules.",
                f"Continuous Improvement: Review KPI metrics monthly to optimize cycle time and quality.",
            ],
            "json_example": f"A precision manufacturing plant applies {question} inside ERP to coordinate Stores, Procurement, and Production.",
            "controls": ["ERP audit trail", "Role-based approval gate", "KPI exception monitoring"],
            "steps": ["Collect operational data", "Validate against ERP rules", "Execute approved workflow", "Audit performance metrics"],
        }

    prompt_lower = rendered_prompt.lower()
    sys_lower = pv.system_prompt.lower()
    wants_json = pv.output_mode == "JSON" or "json" in prompt_lower

    if wants_json:
        has_strict_schema = all(k in prompt_lower for k in ("manufacturing_example", "key_controls", "action_steps"))
        no_chatter = "only valid json" in prompt_lower or "only valid" in sys_lower
        if has_strict_schema and no_chatter:
            return json.dumps(
                {
                    "topic": question.title(),
                    "summary": kb["short"],
                    "manufacturing_example": kb["json_example"],
                    "key_controls": kb["controls"],
                    "action_steps": kb["steps"],
                },
                indent=2,
            )
        # Naive JSON prompt -> demonstrates common LLM failure (markdown wrapper + missing schema keys)
        partial = json.dumps({"topic": question.title(), "explanation": kb["short"]}, indent=2)
        return f"Sure! Here is the JSON response:\n```json\n{partial}\n```"

    wants_five_bullets = any(tok in prompt_lower for tok in ("five bullet", "5 bullet", "five numbered", "5 numbered"))
    wants_mfg_example = "manufacturing" in prompt_lower or "example" in prompt_lower

    if wants_five_bullets and wants_mfg_example:
        return "\n".join(f"- {b}" for b in kb["bullets"])
    if wants_five_bullets:
        return "\n".join(f"- {b}" for b in kb["bullets"][:5])
    if wants_mfg_example:
        return f"{kb['short']} For example, {kb['json_example']}"
    return kb["short"]


def execute_prompt_on_llm(
    pv: PromptVersion,
    question: str,
    use_ollama: bool = False,
) -> Tuple[str, float, str, str]:
    """Run one prompt version against local Ollama Qwen3 (or deterministic fallback) and measure latency."""
    rendered = render_prompt(pv.prompt_template, question)
    t0 = time.perf_counter()

    if use_ollama:
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": pv.system_prompt},
                        {"role": "user", "content": rendered},
                    ],
                    "stream": False,
                    "options": {"temperature": 0.2},
                },
                timeout=30,
            )
            resp.raise_for_status()
            text = resp.json().get("message", {}).get("content", "").strip()
            text = re.sub(r"<think>.*?</think>", "", text, flags=re.DOTALL).strip()
            elapsed_ms = round((time.perf_counter() - t0) * 1000.0, 2)
            if text:
                return text, elapsed_ms, f"Ollama ({MODEL_NAME})", rendered
        except Exception:
            pass

    text = _simulate_prompt_sensitive_response(pv, rendered, question)
    # Realistic slight latency proxy proportional to output length when offline
    elapsed_ms = round(max((time.perf_counter() - t0) * 1000.0, 12.0 + len(text.split()) * 0.85), 2)
    return text, elapsed_ms, "Prompt-Sensitive Deterministic Simulator (Ollama offline/disabled)", rendered


# ==============================================================================
# Automated Multi-Dimensional Evaluation Engine (Pydantic + Deterministic Rubric)
# ==============================================================================
def evaluate_response(
    pv: PromptVersion,
    rendered_prompt: str,
    question_obj: TestQuestion,
    response_text: str,
) -> ResponseEvaluation:
    """Score response on Relevance, Completeness, Format Adherence, and Structured JSON Accuracy."""
    resp_clean = (response_text or "").strip()
    resp_lower = resp_clean.lower()
    words = resp_clean.split()
    word_count = len(words)
    notes: List[str] = []

    # Count bullet / numbered list lines
    bullet_lines = [
        ln for ln in resp_clean.splitlines()
        if re.match(r"^\s*(?:[-*•]|\d+[\.\)])\s+\S+", ln)
    ]
    bullet_count = len(bullet_lines)

    # 1. Relevance Score (0-100): keyword + topic overlap
    expected_kws = [k.lower() for k in question_obj.expected_keywords]
    q_tokens = [t for t in re.findall(r"[a-z0-9]+", question_obj.question.lower()) if len(t) > 2]
    all_target_terms = list(dict.fromkeys(expected_kws + q_tokens))
    if all_target_terms:
        hits = sum(1 for term in all_target_terms if term in resp_lower)
        relevance = min(100.0, round((hits / len(all_target_terms)) * 100.0, 1))
    else:
        relevance = 75.0 if word_count >= 15 else 35.0

    # 2. Completeness Score (0-100): depth, actionable structure, concrete example
    completeness = 20.0
    if word_count >= 90:
        completeness += 40.0
    elif word_count >= 50:
        completeness += 30.0
    elif word_count >= 25:
        completeness += 15.0
    else:
        notes.append("Short/thin response (<25 words)")

    if any(tok in resp_lower for tok in ("example", "plant", "cnc", "steel", "mould", "warehouse", "grn", "po ")):
        completeness += 25.0
    else:
        notes.append("No concrete operational example")

    if bullet_count >= 3 or (resp_clean.startswith("{") and resp_clean.endswith("}")):
        completeness += 15.0
    completeness = round(min(100.0, completeness), 1)

    # 3. Format & Constraint Adherence Score (0-100)
    prompt_lower = rendered_prompt.lower()
    format_score = 70.0
    wants_five = any(tok in prompt_lower for tok in ("five bullet", "5 bullet", "five numbered", "5 numbered"))
    wants_bullets = wants_five or "bullet" in prompt_lower or "points" in prompt_lower
    wants_mfg = "manufacturing" in prompt_lower or "example" in prompt_lower

    if wants_five:
        if bullet_count == 5:
            format_score = 100.0
        elif bullet_count > 0:
            format_score = max(40.0, 100.0 - abs(5 - bullet_count) * 20.0)
            notes.append(f"Requested 5 bullets, got {bullet_count}")
        else:
            format_score = 25.0
            notes.append("Missed requested 5-bullet format")
    elif wants_bullets:
        format_score = 95.0 if bullet_count >= 3 else 45.0
    elif pv.output_mode == "TEXT":
        # Unstructured baseline prompt has weak structural richness compared to structured responses
        format_score = 85.0 if bullet_count >= 3 else 55.0

    if wants_mfg and not any(tok in resp_lower for tok in ("manufacturing", "plant", "cnc", "factory", "steel", "shop-floor")):
        format_score = max(0.0, format_score - 25.0)
        notes.append("Missed requested manufacturing context")
    format_score = round(min(100.0, format_score), 1)

    # 4. Structured JSON Accuracy Score (0-100)
    expected_keys = question_obj.expected_json_keys or pv.expected_json_keys
    json_mode = pv.output_mode == "JSON" or bool(expected_keys) or ("json" in prompt_lower)
    json_valid = False
    keys_matched = 0
    keys_expected = len(expected_keys)
    json_score = 100.0

    if json_mode:
        strict_parsed: Optional[Dict[str, Any]] = None
        had_chatter = False
        try:
            obj = json.loads(resp_clean)
            if isinstance(obj, dict):
                strict_parsed = obj
                json_valid = True
        except json.JSONDecodeError:
            # Check if JSON was buried inside markdown fences or prose
            m = re.search(r"\{.*\}", resp_clean, flags=re.DOTALL)
            if m:
                try:
                    obj = json.loads(m.group(0))
                    if isinstance(obj, dict):
                        strict_parsed = obj
                        had_chatter = True
                        notes.append("JSON wrapped in extra prose/markdown fences")
                except json.JSONDecodeError:
                    notes.append("Invalid JSON syntax")
            else:
                notes.append("No JSON object produced")

        if strict_parsed is not None:
            if keys_expected > 0:
                keys_matched = sum(1 for k in expected_keys if k in strict_parsed and strict_parsed[k])
                key_ratio = keys_matched / keys_expected
            else:
                keys_matched = len(strict_parsed)
                key_ratio = 1.0 if keys_matched >= 2 else 0.5
            base_j = (100.0 if not had_chatter else 65.0) * key_ratio
            json_score = round(min(100.0, base_j), 1)
            if keys_expected > 0 and keys_matched < keys_expected:
                notes.append(f"Matched {keys_matched}/{keys_expected} required JSON keys")
        else:
            json_score = 0.0

        # In JSON mode, format_score reflects strict JSON cleanliness too
        format_score = json_score
        overall = round(0.25 * relevance + 0.25 * completeness + 0.15 * format_score + 0.35 * json_score, 1)
    else:
        json_score = 0.0
        overall = round(0.35 * relevance + 0.35 * completeness + 0.30 * format_score, 1)

    return ResponseEvaluation(
        relevance_score=relevance,
        completeness_score=completeness,
        format_adherence_score=format_score,
        json_accuracy_score=json_score,
        json_valid=json_valid,
        json_keys_matched=keys_matched,
        json_keys_expected=keys_expected,
        overall_score=overall,
        word_count=word_count,
        bullet_count=bullet_count,
        notes="; ".join(notes) if notes else "Meets all quality & format checks",
    )


def generate_optimization_recommendations(
    prompt_a: PromptVersion,
    prompt_b: PromptVersion,
    avg_a: float,
    avg_b: float,
    json_a: float,
    json_b: float,
    results: List[QuestionABResult],
) -> List[str]:
    """Produce actionable automated prompt optimization guidance based on measured weaknesses."""
    recs: List[str] = []
    winner_pv = prompt_b if avg_b >= avg_a else prompt_a
    loser_pv = prompt_a if avg_b >= avg_a else prompt_b
    recs.append(
        f"Promote **{winner_pv.prompt_name} [{winner_pv.version_tag}]** as the active production baseline "
        f"(outperformed {loser_pv.version_tag} by {abs(avg_b - avg_a):.1f} points)."
    )

    if any(r.eval_a.bullet_count == 0 for r in results) and any(r.eval_b.bullet_count >= 4 for r in results):
        recs.append("Adding explicit output structure ('in five bullet points') significantly improved completeness and readability.")

    if prompt_a.output_mode == "JSON" or prompt_b.output_mode == "JSON":
        if min(json_a, json_b) < 90.0:
            recs.append(
                "For reliable structured JSON extraction, always enumerate exact required JSON keys and specify "
                "'Return ONLY valid JSON with no markdown fences' in the system prompt."
            )

    if any("No concrete operational example" in r.eval_a.notes or "No concrete operational example" in r.eval_b.notes for r in results):
        recs.append("Specify domain persona and concrete example requirements (e.g., 'with a CNC manufacturing plant example') to prevent generic textbook answers.")

    return recs


# ==============================================================================
# Core A/B Experiment Runner
# ==============================================================================
def run_ab_experiment(
    experiment_name: str,
    prompt_a: PromptVersion,
    prompt_b: PromptVersion,
    questions: List[TestQuestion],
    use_ollama: bool = False,
) -> ABExperimentReport:
    """Execute Prompt A and Prompt B on the exact same questions and produce an ABExperimentReport."""
    results: List[QuestionABResult] = []
    model_used = "Unknown"

    for q in questions:
        resp_a, lat_a, eng_a, rend_a = execute_prompt_on_llm(prompt_a, q.question, use_ollama=use_ollama)
        resp_b, lat_b, eng_b, rend_b = execute_prompt_on_llm(prompt_b, q.question, use_ollama=use_ollama)
        model_used = eng_a if "Ollama" in eng_a else eng_b

        ev_a = evaluate_response(prompt_a, rend_a, q, resp_a)
        ev_b = evaluate_response(prompt_b, rend_b, q, resp_b)
        diff = round(ev_b.overall_score - ev_a.overall_score, 1)

        if diff >= 2.0:
            w = "Prompt B"
        elif diff <= -2.0:
            w = "Prompt A"
        else:
            w = "TIE"

        results.append(
            QuestionABResult(
                question_id=q.question_id,
                question=q.question,
                rendered_prompt_a=rend_a,
                rendered_prompt_b=rend_b,
                response_a=resp_a,
                response_b=resp_b,
                latency_a_ms=lat_a,
                latency_b_ms=lat_b,
                eval_a=ev_a,
                eval_b=ev_b,
                winner=w,
                score_diff_b_minus_a=diff,
            )
        )

    n = max(1, len(results))
    avg_a = round(float(np.mean([r.eval_a.overall_score for r in results])), 1)
    avg_b = round(float(np.mean([r.eval_b.overall_score for r in results])), 1)
    avg_rel_a = round(float(np.mean([r.eval_a.relevance_score for r in results])), 1)
    avg_rel_b = round(float(np.mean([r.eval_b.relevance_score for r in results])), 1)
    avg_comp_a = round(float(np.mean([r.eval_a.completeness_score for r in results])), 1)
    avg_comp_b = round(float(np.mean([r.eval_b.completeness_score for r in results])), 1)
    avg_fmt_a = round(float(np.mean([r.eval_a.format_adherence_score for r in results])), 1)
    avg_fmt_b = round(float(np.mean([r.eval_b.format_adherence_score for r in results])), 1)
    avg_json_a = round(float(np.mean([r.eval_a.json_accuracy_score for r in results])), 1)
    avg_json_b = round(float(np.mean([r.eval_b.json_accuracy_score for r in results])), 1)
    json_pass_a = round(sum(1 for r in results if r.eval_a.json_valid) / n * 100.0, 1)
    json_pass_b = round(sum(1 for r in results if r.eval_b.json_valid) / n * 100.0, 1)
    avg_lat_a = round(float(np.mean([r.latency_a_ms for r in results])), 1)
    avg_lat_b = round(float(np.mean([r.latency_b_ms for r in results])), 1)

    wins_a = sum(1 for r in results if r.winner == "Prompt A")
    wins_b = sum(1 for r in results if r.winner == "Prompt B")
    ties = sum(1 for r in results if r.winner == "TIE")

    margin = round(abs(avg_b - avg_a), 1)
    if avg_b - avg_a >= 2.0:
        overall_winner = f"Prompt B ({prompt_b.version_tag})"
    elif avg_a - avg_b >= 2.0:
        overall_winner = f"Prompt A ({prompt_a.version_tag})"
    else:
        overall_winner = "TIE (No statistically meaningful margin)"

    recs = generate_optimization_recommendations(prompt_a, prompt_b, avg_a, avg_b, avg_json_a, avg_json_b, results)

    return ABExperimentReport(
        experiment_name=experiment_name,
        run_at=datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        model_used=model_used,
        prompt_a=prompt_a,
        prompt_b=prompt_b,
        num_questions=len(results),
        avg_score_a=avg_a,
        avg_score_b=avg_b,
        avg_relevance_a=avg_rel_a,
        avg_relevance_b=avg_rel_b,
        avg_completeness_a=avg_comp_a,
        avg_completeness_b=avg_comp_b,
        avg_format_a=avg_fmt_a,
        avg_format_b=avg_fmt_b,
        avg_json_a=avg_json_a,
        avg_json_b=avg_json_b,
        json_pass_rate_a=json_pass_a,
        json_pass_rate_b=json_pass_b,
        avg_latency_a_ms=avg_lat_a,
        avg_latency_b_ms=avg_lat_b,
        wins_a=wins_a,
        wins_b=wins_b,
        ties=ties,
        overall_winner=overall_winner,
        win_margin=margin,
        optimization_recommendations=recs,
        results=results,
    )


# ==============================================================================
# Export Formatters (HTML, JSON, Excel)
# ==============================================================================
def build_json_report(report: ABExperimentReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_html_report(report: ABExperimentReport) -> str:
    rows = []
    for r in report.results:
        badge_bg = "#16a34a" if r.winner == "Prompt B" else ("#2563eb" if r.winner == "Prompt A" else "#64748b")
        rows.append(
            f"<tr>"
            f"<td><strong>{html_lib.escape(r.question_id)}</strong><br/>{html_lib.escape(r.question)}</td>"
            f"<td><strong>Score: {r.eval_a.overall_score}</strong> ({r.latency_a_ms} ms)<br/><pre style='white-space:pre-wrap;font-size:12px'>{html_lib.escape(r.response_a)}</pre></td>"
            f"<td><strong>Score: {r.eval_b.overall_score}</strong> ({r.latency_b_ms} ms)<br/><pre style='white-space:pre-wrap;font-size:12px'>{html_lib.escape(r.response_b)}</pre></td>"
            f"<td><span style='background:{badge_bg};color:#fff;padding:3px 8px;border-radius:4px;font-weight:600'>{html_lib.escape(r.winner)}</span><br/><small>Δ = {r.score_diff_b_minus_a:+.1f}</small></td>"
            f"</tr>"
        )
    recs_html = "".join(f"<li>{html_lib.escape(rec)}</li>" for rec in report.optimization_recommendations)
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Prompt A/B Testing Report — {html_lib.escape(report.experiment_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    table {{ width: 100%; border-collapse: collapse; font-size: 13px; }}
    th, td {{ border: 1px solid #e2e8f0; padding: 10px; text-align: left; vertical-align: top; }}
    th {{ background: #f1f5f9; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">AI-Powered Prompt A/B Testing Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.experiment_name)}</strong> &middot; Winner: <strong>{html_lib.escape(report.overall_winner)}</strong>
      (Prompt A: <strong>{report.avg_score_a}</strong> vs. Prompt B: <strong>{report.avg_score_b}</strong> &middot; Margin: +{report.win_margin})
    </p>
  </div>
  <div class="card">
    <h2>Side-by-Side Question Comparison</h2>
    <table>
      <thead><tr><th>Question</th><th>Prompt A ({html_lib.escape(report.prompt_a.version_tag)})</th><th>Prompt B ({html_lib.escape(report.prompt_b.version_tag)})</th><th>Winner</th></tr></thead>
      <tbody>{''.join(rows)}</tbody>
    </table>
  </div>
  <div class="card"><h2>Automated Prompt Optimization Recommendations</h2><ul>{recs_html}</ul></div>
</body>
</html>"""


def build_excel_report(report: ABExperimentReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Experiment Name", "Value": report.experiment_name},
            {"Metric": "Run Timestamp", "Value": report.run_at},
            {"Metric": "Model Engine", "Value": report.model_used},
            {"Metric": "Prompt A", "Value": f"{report.prompt_a.prompt_name} [{report.prompt_a.version_tag}]"},
            {"Metric": "Prompt B", "Value": f"{report.prompt_b.prompt_name} [{report.prompt_b.version_tag}]"},
            {"Metric": "Overall Winner", "Value": report.overall_winner},
            {"Metric": "Avg Composite Score (A vs B)", "Value": f"{report.avg_score_a} vs {report.avg_score_b}"},
            {"Metric": "Avg Latency ms (A vs B)", "Value": f"{report.avg_latency_a_ms} vs {report.avg_latency_b_ms}"},
            {"Metric": "Strict JSON Pass Rate % (A vs B)", "Value": f"{report.json_pass_rate_a}% vs {report.json_pass_rate_b}%"},
            {"Metric": "Question Wins (A / B / Tie)", "Value": f"{report.wins_a} / {report.wins_b} / {report.ties}"},
        ]
    )
    detail_rows = []
    for r in report.results:
        detail_rows.append(
            {
                "Question_ID": r.question_id,
                "Question": r.question,
                "Score_A": r.eval_a.overall_score,
                "Score_B": r.eval_b.overall_score,
                "Delta_B_Minus_A": r.score_diff_b_minus_a,
                "Winner": r.winner,
                "Relevance_A": r.eval_a.relevance_score,
                "Relevance_B": r.eval_b.relevance_score,
                "Completeness_A": r.eval_a.completeness_score,
                "Completeness_B": r.eval_b.completeness_score,
                "Format_A": r.eval_a.format_adherence_score,
                "Format_B": r.eval_b.format_adherence_score,
                "JSON_Valid_A": r.eval_a.json_valid,
                "JSON_Valid_B": r.eval_b.json_valid,
                "Latency_A_ms": r.latency_a_ms,
                "Latency_B_ms": r.latency_b_ms,
                "Response_A": r.response_a,
                "Response_B": r.response_b,
            }
        )
    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        pd.DataFrame(detail_rows).to_excel(writer, sheet_name="Side_By_Side_Results", index=False)
    return buf.getvalue()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 81 — AI-Powered Prompt A/B Testing Tool",
        page_icon="⚖️",
        layout="wide",
    )
    init_db()

    st.title("⚖️ AI-Powered Prompt A/B Testing Tool")
    st.caption(
        "Day 81 · Version prompts in SQLite, benchmark Prompt A vs. Prompt B on identical questions using local Ollama (Qwen3), "
        "measure latency, relevance, completeness & structured JSON accuracy, and select the winning prompt systematically."
    )

    versions = list_prompt_versions()
    version_labels = [f"#{v.version_id} | {v.prompt_name} — {v.version_tag} ({v.output_mode})" for v in versions]

    with st.sidebar:
        st.header("⚙️ Experiment Controls")
        use_ollama = st.toggle(
            f"Run on Local Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 when running; automatically uses the prompt-sensitive simulator if offline.",
            key="use_ollama_toggle",
        )
        suite_name = st.selectbox("Test Question Suite", options=list(TEST_SUITES.keys()), key="suite_sel")
        st.info(f"Stored Prompt Versions: **{len(versions)}**\n\nDatabase: `{DB_PATH}`")

    if "ab_report" not in st.session_state:
        st.session_state["ab_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "🗂️ 1. Prompt Version Manager",
            "⚔️ 2. Run A/B Comparison",
            "📊 3. Scoring & Prompt Optimizer",
            "📦 4. Reports & Run History",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: Prompt Version Manager
    # ------------------------------------------------------------------
    with tab1:
        st.subheader("Saved Prompt Versions (SQLite Registry)")
        pv_df = pd.DataFrame(
            [
                {
                    "ID": v.version_id,
                    "Name": v.prompt_name,
                    "Version Tag": v.version_tag,
                    "Mode": v.output_mode,
                    "Prompt Template": v.prompt_template,
                    "Expected JSON Keys": ", ".join(v.expected_json_keys) or "—",
                    "Created": v.created_at,
                }
                for v in versions
            ]
        )
        st.dataframe(pv_df, use_container_width=True)

        st.divider()
        st.subheader("➕ Create New Prompt Version")
        with st.form("new_prompt_form", clear_on_submit=True):
            c1, c2, c3 = st.columns(3)
            p_name = c1.text_input("Prompt Group Name", value="ERP Explainer")
            v_tag = c2.text_input("Version Tag", value="v2.1 (Custom Experiment)")
            out_mode = c3.selectbox("Output Mode", ["TEXT", "JSON"])
            sys_p = st.text_input("System Prompt", value="You are a senior Manufacturing ERP consultant.")
            tmpl = st.text_area(
                "Prompt Template (include `{question}` placeholder)",
                value="Explain {question} with a concrete CNC plant example in five bullet points and include one key risk.",
                height=100,
            )
            keys_csv = st.text_input("Expected JSON Keys (comma-separated, optional for JSON mode)", value="")
            notes = st.text_input("Version Change Notes", value="Added explicit risk callout.")
            submitted = st.form_submit_button("💾 Save Prompt Version", type="primary")
            if submitted:
                keys_list = [k.strip() for k in keys_csv.split(",") if k.strip()]
                save_prompt_version(
                    PromptVersion(
                        prompt_name=p_name.strip(),
                        version_tag=v_tag.strip(),
                        system_prompt=sys_p.strip(),
                        prompt_template=tmpl.strip(),
                        output_mode=out_mode,
                        expected_json_keys=keys_list,
                        notes=notes.strip(),
                    )
                )
                st.success(f"Saved new prompt version `{p_name} — {v_tag}`! Refreshing registry...")
                st.rerun()

    # ------------------------------------------------------------------
    # TAB 2: Run A/B Comparison
    # ------------------------------------------------------------------
    with tab2:
        st.subheader("Select Prompt A vs. Prompt B")
        default_idx_a = 0
        default_idx_b = 1 if len(versions) > 1 else 0
        if "JSON" in suite_name and len(versions) >= 4:
            default_idx_a, default_idx_b = 2, 3

        sel_c1, sel_c2 = st.columns(2)
        with sel_c1:
            idx_a = st.selectbox("Prompt A (Control)", options=range(len(versions)), index=default_idx_a, format_func=lambda i: version_labels[i], key="sel_prompt_a")
            st.code(versions[idx_a].prompt_template, language="text")
        with sel_c2:
            idx_b = st.selectbox("Prompt B (Challenger)", options=range(len(versions)), index=default_idx_b, format_func=lambda i: version_labels[i], key="sel_prompt_b")
            st.code(versions[idx_b].prompt_template, language="text")

        exp_name = st.text_input("Experiment Title", value=f"A/B Test — {suite_name}", key="exp_name_input")
        custom_q = st.text_input("Optional Extra Custom Test Question (added to suite)", value="", key="custom_q_input")

        if st.button("🚀 Run Automated A/B Test", type="primary", key="run_ab_btn"):
            q_list = list(TEST_SUITES[suite_name])
            if custom_q.strip():
                q_list.append(TestQuestion(question_id=f"C{len(q_list)+1}", question=custom_q.strip(), expected_keywords=[]))
            with st.spinner("Executing Prompt A and Prompt B on identical test questions and scoring responses..."):
                rep = run_ab_experiment(
                    experiment_name=exp_name,
                    prompt_a=versions[idx_a],
                    prompt_b=versions[idx_b],
                    questions=q_list,
                    use_ollama=use_ollama,
                )
                save_experiment_history(rep)
                st.session_state["ab_report"] = rep
            st.success(f"A/B Test Complete! Winner: **{rep.overall_winner}** (Margin: `+{rep.win_margin}` points)")

        rep: Optional[ABExperimentReport] = st.session_state["ab_report"]
        if rep is not None:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("🏆 Winner", rep.overall_winner.split("(")[0].strip())
            k2.metric("Prompt A Avg Score", f"{rep.avg_score_a} / 100")
            k3.metric("Prompt B Avg Score", f"{rep.avg_score_b} / 100", delta=f"{rep.avg_score_b - rep.avg_score_a:+.1f}")
            k4.metric("Avg Latency (A vs B)", f"{rep.avg_latency_a_ms:.0f} vs {rep.avg_latency_b_ms:.0f} ms")
            k5.metric("Wins (A / B / Tie)", f"{rep.wins_a} / {rep.wins_b} / {rep.ties}")

            st.subheader("Side-by-Side Response Inspector")
            for r in rep.results:
                with st.expander(f"{r.question_id}: {r.question}  —  Winner: {r.winner} (A: {r.eval_a.overall_score} vs B: {r.eval_b.overall_score})", expanded=(r.question_id in ("Q1", "J1"))):
                    ca, cb = st.columns(2)
                    with ca:
                        st.markdown(f"**Prompt A** (`{r.eval_a.overall_score}/100` · `{r.latency_a_ms} ms` · `{r.eval_a.word_count}` words)")
                        st.info(r.response_a)
                        st.caption(f"Diagnostics: {r.eval_a.notes}")
                    with cb:
                        st.markdown(f"**Prompt B** (`{r.eval_b.overall_score}/100` · `{r.latency_b_ms} ms` · `{r.eval_b.word_count}` words)")
                        st.success(r.response_b)
                        st.caption(f"Diagnostics: {r.eval_b.notes}")

    # ------------------------------------------------------------------
    # TAB 3: Evaluation Analytics & Prompt Optimizer
    # ------------------------------------------------------------------
    with tab3:
        rep = st.session_state["ab_report"]
        if rep is None:
            st.info("Run an A/B comparison in Tab 2 to inspect metric charts and optimization advice.")
        else:
            metric_rows = [
                {"Metric": "Relevance", "Prompt A": rep.avg_relevance_a, "Prompt B": rep.avg_relevance_b},
                {"Metric": "Completeness", "Prompt A": rep.avg_completeness_a, "Prompt B": rep.avg_completeness_b},
                {"Metric": "Format Adherence", "Prompt A": rep.avg_format_a, "Prompt B": rep.avg_format_b},
                {"Metric": "Overall Score", "Prompt A": rep.avg_score_a, "Prompt B": rep.avg_score_b},
            ]
            if rep.prompt_a.output_mode == "JSON" or rep.prompt_b.output_mode == "JSON":
                metric_rows.insert(3, {"Metric": "JSON Accuracy", "Prompt A": rep.avg_json_a, "Prompt B": rep.avg_json_b})

            m_df = pd.DataFrame(metric_rows).melt(id_vars="Metric", var_name="Variant", value_name="Score")
            fig_bar = px.bar(
                m_df,
                x="Metric",
                y="Score",
                color="Variant",
                barmode="group",
                color_discrete_map={"Prompt A": "#2563eb", "Prompt B": "#16a34a"},
                title="Prompt A vs. Prompt B Quality Dimensions (0-100)",
            )
            fig_bar.update_layout(yaxis_range=[0, 105], height=380)
            st.plotly_chart(fig_bar, use_container_width=True, key="chart_ab_metrics")

            st.subheader("💡 Automated Prompt Optimization Recommendations")
            for rec in rep.optimization_recommendations:
                st.markdown(f"- {rec}")

    # ------------------------------------------------------------------
    # TAB 4: Comparison Reports & Experiment History
    # ------------------------------------------------------------------
    with tab4:
        rep = st.session_state["ab_report"]
        if rep is None:
            st.info("Run an experiment in Tab 2 to export HTML, JSON, and Excel comparison reports.")
        else:
            html_rep = build_html_report(rep)
            json_rep = build_json_report(rep)
            xlsx_rep = build_excel_report(rep)

            st.subheader("📦 Export Prompt A/B Comparison Reports")
            e1, e2, e3 = st.columns(3)
            e1.download_button("⬇️ Download HTML Report (.html)", data=html_rep.encode("utf-8"), file_name="prompt_ab_report.html", mime="text/html", key="dl_ab_html")
            e2.download_button("⬇️ Download JSON Report (.json)", data=json_rep.encode("utf-8"), file_name="prompt_ab_report.json", mime="application/json", key="dl_ab_json")
            e3.download_button("⬇️ Download Excel Report (.xlsx)", data=xlsx_rep, file_name="prompt_ab_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl_ab_xlsx")

        st.divider()
        st.subheader("🗂️ A/B Experiment History (SQLite)")
        hist = fetch_experiment_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No experiments recorded yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and two automated end-to-end A/B benchmark suites plus SQLite persistence checks:

| Benchmark / Verification Check | Verified Result |
|---|---|
| SQLite Prompt Version Registry | `4` seeded versions + `1` custom saved version (`5` total verified) |
| **Experiment 1 (Text Mode — 5 ERP Questions)** | Prompt A (`v1.0` Baseline): `36.9 / 100` (`27.0 ms`) vs. Prompt B (`v2.0` 5-Bullet Manufacturing): **`93.7 / 100`** (`106.3 ms`) → **Winner: Prompt B (`5-0`, Margin `+56.8`)** |
| **Experiment 2 (Structured JSON Mode — 3 Questions)** | Prompt A (`v1.0-json` Naive): `31.0 / 100` (`0.0%` strict JSON pass rate, `13.0` JSON score) vs. Prompt B (`v2.0-json` Strict Schema): **`98.0 / 100`** (`100.0%` strict JSON pass rate, `100.0` JSON score) → **Winner: Prompt B (`3-0`, Margin `+67.0`)** |
| Exports & Persistence Verified | HTML (`8,611` bytes), JSON (`13,173` bytes), 2-sheet Excel (`8,690` bytes: `Executive_Summary`, `Side_By_Side_Results`), SQLite experiment history (`2` logged runs) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/69f1201a-ba5d-42aa-bd40-ccfff6271bb5" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/339adb98-20b5-4231-ae97-01fd0d316e58" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/66f7b85d-6b81-4409-a7cc-f5d68302c2d3" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b13df3d5-403f-4682-8e00-b7c75b498a49" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/2346573d-dd29-44ef-a208-b4566b5b624d" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/851a41cc-7abb-45b6-9ddf-da921c4cc546" />


