# 🚀 Day 78 — Build an AI Training Dataset Preparation & Synthetic Data Generator

**Phase:** AI Engineering · Synthetic Data · LLM Training  
**Project Folder:** `Practice-Lab/Day-78/`  
**Tech Stack:** Python, Streamlit, Ollama (`Qwen3`), Pandas, NumPy, Pydantic, Scikit-learn (`TfidfVectorizer` + Cosine Similarity), Plotly, OpenPyXL, SQLite3, Hugging Face `datasets` (optional)

---

## 🎯 Project Overview

Fine-tuning a language model with LoRA or QLoRA is only as effective as the training dataset fed into it. Real enterprise records are frequently scattered across spreadsheets, CSV exports, JSON dumps, and SOP text files—filled with HTML markup, missing responses, boilerplate stubs, exact copies, and semantic near-duplicates.

This project builds a **Local AI-Powered Training Dataset Preparation & Synthetic Data Generator** tailored for **ERP & Manufacturing Operations** (Purchase Order Processing, Inventory Management, Production Planning, Supplier Management, Quality Inspection, and Database & DevOps Operations). It cleans and normalizes raw data while preserving raw sources untouched, enforces a **strict zero-leakage stratified Train/Evaluation split before synthetic generation**, synthesizes grounded multi-style variations using local **Ollama (`qwen3:4b`)** with a domain-grounded deterministic fallback, validates every record via **Pydantic** quality rubrics, removes exact and **TF-IDF semantic near-duplicates**, measures **domain entropy and lexical diversity**, and exports fine-tuning-ready **Alpaca & ChatML JSONL** files plus a multi-sheet **Excel Dataset Quality Report**.

---

## 🏗️ End-to-End Architecture

```text
   Raw Business Data (CSV / Excel / JSON / JSONL / TXT / Built-In 23-Row ERP Seed)
                                        |
                                        v
                     Stage 1: Cleaning & Normalization
           (Strip HTML, Fix Whitespace, Normalize Domains; Raw Preserved)
                                        |
                                        v
                   Stage 2: Pydantic Quality Validation
        (Reject Missing Responses, Short Stubs, Placeholder/Boilerplate)
                                        |
                                        v
           Stage 3: Exact Hash + TF-IDF Semantic Deduplication (Real)
                                        |
                                        v
        Stage 4: ZERO-LEAKAGE Stratified Train / Eval Split (Real Only!)
                      /                                  \
                     v                                    v
           TRAIN Real Seeds                     EVAL Holdout (100% Real)
                     |                           (NEVER Augmented/Leaked)
                     v                                    |
     Stage 5: Ollama Qwen3 / Grounded                     |
       Synthetic & Augmented Generator                    |
    (Paraphrase, Scenario, Troubleshooting, SOP)          |
                     |                                    |
                     v                                    |
      Stage 6: Post-Synthesis Validation                  |
        & TF-IDF Semantic Deduplication                   |
                     |                                    |
                     +------------------+-----------------+
                                        v
              Stage 7: Cross-Split Leakage Audit & Diversity Analytics
                (Exact Overlap = 0, Domain Entropy, Bigram Diversity)
                                        |
                                        v
          Fine-Tuning Ready JSONL (Alpaca & ChatML) + Excel Quality Report
```

---

## 🧠 Six Core Engineering Distinctions

| Concept A | Concept B | Practical Engineering Difference |
|---|---|---|
| **Raw Data** | **Structured Training Data** | Raw exports contain HTML tags, erratic spacing, inconsistent categories, and empty cells. Structured training data adheres to a typed schema (`instruction`, `context`, `response`, provenance metadata) serialized as valid JSONL. |
| **Real Data** | **Synthetic Data** | Real data (`REAL_SOURCE`) comes from verified human/enterprise records and must be preserved untouched. Synthetic data (`SYNTHETIC`) is AI-generated from grounded rules and must carry `parent_id` provenance and strict validation. |
| **Data Augmentation** | **Synthetic Data Generation** | Augmentation (`AUGMENTED`) rephrases or reformats an existing seed while keeping identical facts. Synthetic generation creates brand-new operational scenarios, troubleshooting cases, or SOP checklists grounded in seed rules. |
| **Dataset Cleaning** | **Dataset Validation** | Cleaning *repairs* recoverable formatting issues (e.g., rescuing `RAW-019` by stripping `<p>` tags). Validation *rejects* defective rows (e.g., `RAW-022` missing response, `RAW-023` `"TODO:"` stub) with explicit rejection reasons. |
| **Training Datasets** | **Evaluation Datasets** | Training combines real seeds + validated synthetic variations. Evaluation must contain **100% real unseen records** split *before* synthesis so zero synthetic copies leak across the train/eval boundary. |
| **Duplicate Detection** | **Data Diversity** | Duplicate detection prunes exact matches (SHA-256) and semantic near-duplicates (TF-IDF cosine >= threshold, catching repetitive synthetic rows). Data diversity measures domain balance entropy and unique bigram richness across the final corpus. |

---

## ✨ Key Features Implemented

1. **Multi-Format Ingestion & Built-In ERP Noise Benchmark**: Imports `.csv`, `.xlsx`, `.json`, `.jsonl`, and `.txt` files, plus includes a 23-row ERP & manufacturing seed dataset with intentional HTML noise (`RAW-019`), an exact duplicate (`RAW-020`), a semantic near-duplicate (`RAW-021`), an empty response (`RAW-022`), and a low-quality placeholder stub (`RAW-023`).
2. **Source Data Preservation & Deterministic Cleaning**: Leaves raw source records unmodified while stripping HTML markup, decoding entities, fixing whitespace, and standardizing domain names.
3. **Zero-Leakage Stratified Train/Eval Split**: Separates held-out real evaluation examples across every domain *prior* to synthetic data generation.
4. **Multi-Style Synthetic & Augmented Generation**: Generates `paraphrase_augmentation`, `scenario_synthetic`, `troubleshooting_synthetic`, and `executive_checklist` variations via local **Ollama (`qwen3:4b`)** with an automatic domain-grounded deterministic fallback when offline.
5. **Pydantic Schema Validation & Quality Scoring**: Scores every real and synthetic record (0–100) and automatically rejects incomplete, ultra-short, echoing, or boilerplate examples.
6. **Two-Stage Deduplication & Cross-Split Leakage Audit**: Combines canonical SHA-256 exact deduplication with Scikit-learn `TfidfVectorizer` (1–2 n-grams) cosine similarity near-duplicate detection—automatically pruning overly repetitive synthetic generations—and verifies `0` exact overlap between `TRAIN` and `EVAL`.
7. **Diversity Analytics & LoRA/QLoRA Exports**: Computes normalized domain Shannon entropy and bigram lexical diversity, renders interactive Plotly charts, exports `erp_train_alpaca.jsonl`, `erp_train_chatml.jsonl`, `erp_eval_holdout.jsonl`, a 5-sheet `dataset_quality_report.xlsx`, and logs run history in SQLite3.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-78/requirements.txt`

```text
streamlit>=1.38.0
pandas>=2.2.0
numpy>=1.26.0
scikit-learn>=1.5.0
plotly>=5.22.0
requests>=2.31.0
pydantic>=2.7.0
openpyxl>=3.1.2
datasets>=2.20.0
```

### 2. `Practice-Lab/Day-78/app.py`

```python
"""
Day 78 — Local AI-Powered Training Dataset Preparation & Synthetic Data Generator
Cleans raw ERP & manufacturing business data, splits strictly held-out evaluation
sets before augmentation, generates synthetic instruction-response variations with
local Ollama (Qwen3) + deterministic fallback, validates quality with Pydantic,
removes exact & TF-IDF semantic near-duplicates, measures data diversity, and
exports LoRA/QLoRA-ready JSONL datasets & Excel quality reports.
"""

from __future__ import annotations

import hashlib
import html
import io
import json
import math
import os
import re
import sqlite3
from datetime import datetime
from typing import Any, Dict, List, Optional, Tuple

import numpy as np
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field, ValidationError
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

try:
    from datasets import Dataset, DatasetDict  # type: ignore

    HF_DATASETS_AVAILABLE = True
except ImportError:
    Dataset = None
    DatasetDict = None
    HF_DATASETS_AVAILABLE = False

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "dataset_studio.db"

ERP_DOMAINS = [
    "Purchase Order Processing",
    "Inventory Management",
    "Production Planning",
    "Supplier Management",
    "Quality Inspection",
    "Database & DevOps Operations",
]

SYSTEM_PROMPT_CHATML = (
    "You are an enterprise ERP and manufacturing operations assistant. "
    "Provide structured, policy-grounded, actionable answers without inventing live ERP records."
)

GENERATION_STYLES = {
    "paraphrase_augmentation": {
        "label": "Paraphrase Augmentation (Augmented)",
        "source_type": "AUGMENTED",
        "description": "Rewrites user phrasing while preserving exact domain rules and facts.",
    },
    "scenario_synthetic": {
        "label": "Plant Scenario Q&A (Synthetic)",
        "source_type": "SYNTHETIC",
        "description": "Synthesizes an operational floor/ERP scenario grounded in the seed rule.",
    },
    "troubleshooting_synthetic": {
        "label": "Exception & Troubleshooting (Synthetic)",
        "source_type": "SYNTHETIC",
        "description": "Creates an exception-handling or root-cause question-answer example.",
    },
    "executive_checklist": {
        "label": "Structured SOP Checklist (Synthetic)",
        "source_type": "SYNTHETIC",
        "description": "Converts domain knowledge into a step-by-step operational SOP checklist.",
    },
}

BOILERPLATE_MARKERS = [
    "as an ai language model",
    "lorem ipsum",
    "insert answer here",
    "todo:",
    "tbd",
    "placeholder response",
]

# ==============================================================================
# Pydantic Schema
# ==============================================================================
class TrainingExample(BaseModel):
    example_id: str
    domain: str = Field(..., min_length=2)
    source_type: str = Field(default="REAL_SOURCE")
    generation_style: str = Field(default="original")
    parent_id: Optional[str] = None
    instruction: str = Field(..., min_length=1)
    context: str = Field(default="")
    response: str = Field(default="")
    quality_score: float = Field(default=0.0, ge=0.0, le=100.0)
    validation_status: str = Field(default="VALID")
    rejection_reason: str = Field(default="")
    split: str = Field(default="UNASSIGNED")
    duplicate_of: Optional[str] = None
    similarity_score: float = Field(default=0.0, ge=0.0, le=1.0)


# ==============================================================================
# Built-In Realistic Raw ERP & Manufacturing Seed Dataset (with Intentional Noise)
# ==============================================================================
RAW_ERP_SEED_DATA: List[Dict[str, Any]] = [
    # --- Purchase Order Processing (3 clean real seeds) ---
    {
        "example_id": "RAW-001",
        "domain": "Purchase Order Processing",
        "instruction": "Explain the standard purchase order approval workflow in a manufacturing ERP.",
        "context": "Mid-sized precision engineering plant using tiered budget controls.",
        "response": (
            "1. Purchase Requisition (PR) Creation: Department submits item code, quantity, required date, and cost center. "
            "2. Budget & Stock Verification: ERP checks available free stock and open POs to prevent duplicate buying. "
            "3. Tiered Approval Routing: PR routes to Department Head and Procurement Manager based on value thresholds. "
            "4. Supplier Selection & RFQ Comparison: Buyer compares approved vendor quotes, lead times, and quality ratings. "
            "5. Purchase Order Release: Approved PO is issued to the vendor with locked unit price, Incoterms, and delivery schedule."
        ),
    },
    {
        "example_id": "RAW-002",
        "domain": "Purchase Order Processing",
        "instruction": "How does three-way invoice matching prevent procurement overpayments?",
        "context": "Accounts payable verification before releasing vendor payment.",
        "response": (
            "Three-way matching compares three independent ERP documents before payment approval: "
            "1. Purchase Order (authorized quantities and contracted unit prices), "
            "2. Goods Receipt Note / GRN (actual physical quantity inspected and received at stores), and "
            "3. Supplier Invoice (billed quantity, tax, and price). "
            "Any variance beyond configured tolerance blocks automatic posting and triggers a procurement exception review."
        ),
    },
    {
        "example_id": "RAW-003",
        "domain": "Purchase Order Processing",
        "instruction": "What steps should a buyer take when a purchase order requires a quantity amendment after release?",
        "context": "Production schedule increased raw material demand after PO dispatch.",
        "response": (
            "1. Confirm whether partial goods have already been received against the open PO line. "
            "2. Issue a formal PO Change Order (revision number incremented) rather than editing historical audit records informally. "
            "3. Re-trigger approval workflow if the revised total value crosses the next financial authorization tier. "
            "4. Send the revised PO PDF to the supplier and obtain written delivery-date confirmation before updating MRP supply dates."
        ),
    },
    # --- Inventory Management (3 clean real seeds) ---
    {
        "example_id": "RAW-004",
        "domain": "Inventory Management",
        "instruction": "Differentiate between on-hand stock, reserved quantity, and available-to-promise inventory.",
        "context": "Stores and material planning team reviewing warehouse stock balances.",
        "response": (
            "On-hand stock is the total physical quantity currently sitting in warehouse bins. "
            "Reserved quantity is the portion of on-hand stock soft-allocated to active production work orders or confirmed customer sales orders. "
            "Available-to-promise (ATP) equals On-Hand minus Reserved plus confirmed incoming supply within the planning horizon. "
            "Actual physical stock is deducted only when Stores posts a Goods Issue transaction."
        ),
    },
    {
        "example_id": "RAW-005",
        "domain": "Inventory Management",
        "instruction": "How should safety stock and reorder point be calculated for critical CNC tooling materials?",
        "context": "Preventing line stoppages caused by supplier lead-time variability.",
        "response": (
            "1. Compute average daily consumption (ADC) from cleaned historical material issue logs, excluding one-off anomalies. "
            "2. Measure average and maximum supplier lead time in days. "
            "3. Calculate Safety Stock using demand and lead-time variability (e.g., Z-score multiplied by lead-time demand standard deviation). "
            "4. Set Reorder Point (ROP) = (Average Daily Consumption x Average Lead Time) + Safety Stock. "
            "5. Review quarterly as seasonal demand or supplier reliability shifts."
        ),
    },
    {
        "example_id": "RAW-006",
        "domain": "Inventory Management",
        "instruction": "What is ABC-XYZ inventory classification and how does it guide cycle counting?",
        "context": "Annual warehouse optimization and stock accuracy audit.",
        "response": (
            "ABC groups items by annual consumption value (A = top ~70-80% value, B = moderate, C = low-value fasteners/consumables). "
            "XYZ groups items by demand volatility (X = steady predictable usage, Y = seasonal/variable, Z = erratic). "
            "AX and AY items receive frequent cycle counts (weekly or monthly) and tighter reorder controls, whereas CZ items use min-max bins and annual verification."
        ),
    },
    # --- Production Planning (3 clean real seeds) ---
    {
        "example_id": "RAW-007",
        "domain": "Production Planning",
        "instruction": "Explain how Material Requirements Planning (MRP) explodes a Bill of Materials into shop-floor orders.",
        "context": "Weekly MRP run for custom mould-base manufacturing.",
        "response": (
            "1. Start from the Master Production Schedule (MPS) showing finished-good quantities and due dates. "
            "2. Explode multi-level Bills of Materials (BOM) to calculate gross component and raw-material requirements. "
            "3. Net gross requirements against available on-hand inventory and scheduled open purchase receipts. "
            "4. Offset net requirements backward by manufacturing and purchasing lead times. "
            "5. Generate planned Production Work Orders for in-house subassemblies and Purchase Requisitions for bought-out items."
        ),
    },
    {
        "example_id": "RAW-008",
        "domain": "Production Planning",
        "instruction": "How do you identify and manage a bottleneck work center in discrete manufacturing?",
        "context": "5-axis CNC machining cell experiencing rising work-in-process queues.",
        "response": (
            "1. Compare planned load hours against net available machine capacity across each work center using Rough-Cut Capacity Planning. "
            "2. Identify the resource with >95% utilization and growing upstream WIP queues. "
            "3. Protect bottleneck uptime by performing setup reduction (SMED), prioritizing quality checks upstream, and ensuring zero material starvation. "
            "4. Offload non-critical operations to alternate machines or schedule overtime before committing aggressive customer delivery dates."
        ),
    },
    {
        "example_id": "RAW-009",
        "domain": "Production Planning",
        "instruction": "What checks are required before releasing a planned work order to the shop floor?",
        "context": "Production control pre-release readiness verification.",
        "response": (
            "1. Verify BOM revision and engineering drawing version match the customer sales order specification. "
            "2. Run a material availability check to confirm all critical raw materials and hardware are in stock or reserved. "
            "3. Confirm CNC programs, fixtures, and calibrated gauges are ready at the assigned work center. "
            "4. Release the work order status in ERP so stores can pick kitted materials and operators can log labor hours."
        ),
    },
    # --- Supplier Management (3 clean real seeds) ---
    {
        "example_id": "RAW-010",
        "domain": "Supplier Management",
        "instruction": "Which KPIs should be included in a quarterly supplier performance scorecard?",
        "context": "Vendor evaluation across raw steel and precision fastener suppliers.",
        "response": (
            "A balanced supplier scorecard tracks four weighted dimensions: "
            "1. On-Time In-Full Delivery (OTIF %) comparing promised vs actual GRN dates and quantities, "
            "2. Quality Acceptance Rate (PPM defects and incoming inspection rejection percentage), "
            "3. Commercial Competitiveness (price variance against contract and invoice accuracy), and "
            "4. Responsiveness (RFQ turnaround time and Corrective Action Request closure speed)."
        ),
    },
    {
        "example_id": "RAW-011",
        "domain": "Supplier Management",
        "instruction": "How should procurement respond when a critical single-source supplier reports a material delay?",
        "context": "Supplier notifies a 5-day delivery slip on alloy steel plates.",
        "response": (
            "1. Log the revised ETA immediately against the open PO line so MRP recalculates impacted work orders. "
            "2. Check safety stock, unallocated inventory, and alternate approved steel grades with Engineering. "
            "3. Request partial air/express shipment of the urgent batch required to keep active CNC machines running. "
            "4. Escalate corrective action tracking and qualify a secondary backup vendor to eliminate long-term single-source risk."
        ),
    },
    {
        "example_id": "RAW-012",
        "domain": "Supplier Management",
        "instruction": "Outline the onboarding checklist for adding a new approved vendor to ERP master data.",
        "context": "Vendor governance and fraud prevention policy.",
        "response": (
            "1. Collect legal entity registration, tax/GST certificates, ISO 9001 quality accreditation, and verified bank account details. "
            "2. Conduct an independent bank-detail callback verification to prevent payment redirection fraud. "
            "3. Complete a sample trial lot inspection and quality audit sign-off. "
            "4. Create the vendor master record under dual-control approval with defined payment terms, currency, and approved commodity codes."
        ),
    },
    # --- Quality Inspection (3 clean real seeds) ---
    {
        "example_id": "RAW-013",
        "domain": "Quality Inspection",
        "instruction": "What is the standard procedure when incoming raw material fails quality inspection at GRN?",
        "context": "Receiving inspection detects surface rust and dimensional out-of-tolerance on steel shafts.",
        "response": (
            "1. Quarantine the rejected lot immediately in a physically segregated Non-Conforming Material (MRB) zone and block unrestricted stock posting in ERP. "
            "2. Raise a Non-Conformance Report (NCR) documenting batch number, defect photos, measured vs nominal tolerances, and affected PO line. "
            "3. Issue a Supplier Corrective Action Request (SCAR) and trigger Debit Note or Return-to-Vendor (RTV) workflow. "
            "4. Notify Production Planning immediately to evaluate schedule impact and arrange replacement stock."
        ),
    },
    {
        "example_id": "RAW-014",
        "domain": "Quality Inspection",
        "instruction": "Explain the role of First Article Inspection (FAI) before starting batch CNC production.",
        "context": "New tooling setup for a high-precision machined housing.",
        "response": (
            "First Article Inspection verifies the very first machined component produced after a new setup, CNC program change, or fixture adjustment. "
            "Quality inspectors measure 100% of critical-to-quality dimensions, surface roughness, and geometric tolerances against the controlled engineering drawing. "
            "Full batch production is authorized only after FAI sign-off is recorded, preventing systematic scrap across the entire lot."
        ),
    },
    {
        "example_id": "RAW-015",
        "domain": "Quality Inspection",
        "instruction": "How should Statistical Process Control (SPC) charts be used to detect machining drift?",
        "context": "Monitoring bore diameter tolerances during continuous production runs.",
        "response": (
            "1. Sample finished parts at fixed intervals and plot subgroup mean (X-bar) and range (R) values against calculated Upper and Lower Control Limits. "
            "2. Distinguish common-cause random variation from special-cause signals such as seven consecutive points trending upward (indicative of gradual tool wear). "
            "3. Intervene to adjust tool offsets or replace inserts when control rules trigger, before parts actually cross engineering specification limits."
        ),
    },
    # --- Database & DevOps Operations (3 clean real seeds) ---
    {
        "example_id": "RAW-016",
        "domain": "Database & DevOps Operations",
        "instruction": "What safeguards are required before running a schema migration on a production PostgreSQL ERP database?",
        "context": "Deploying an index and column update during a scheduled maintenance window.",
        "response": (
            "1. Take a verified point-in-time snapshot backup and confirm restore readiness in staging. "
            "2. Test both forward migration and rollback scripts against a production-sized anonymized clone to measure lock duration. "
            "3. Use non-blocking DDL patterns such as CREATE INDEX CONCURRENTLY and expand-contract column migrations to avoid table locks. "
            "4. Monitor active locks, replication lag, and query latency immediately after deployment."
        ),
    },
    {
        "example_id": "RAW-017",
        "domain": "Database & DevOps Operations",
        "instruction": "How do you diagnose and fix a slow ERP inventory report query in PostgreSQL?",
        "context": "Monthly stock movement report taking over 45 seconds to load.",
        "response": (
            "1. Run EXPLAIN (ANALYZE, BUFFERS) on the exact SQL query to inspect sequential scans, row estimation errors, and disk spill sorts. "
            "2. Check whether filter and join columns (such as item_id, warehouse_id, transaction_date) have appropriate composite B-tree indexes. "
            "3. Verify table bloat and stale statistics by running ANALYZE and reviewing autovacuum logs. "
            "4. Refactor correlated subqueries into window functions or pre-aggregated materialized views where real-time millisecond freshness is unnecessary."
        ),
    },
    {
        "example_id": "RAW-018",
        "domain": "Database & DevOps Operations",
        "instruction": "Describe a zero-downtime CI/CD deployment checklist for a containerized ERP microservice.",
        "context": "Releasing an updated FastAPI procurement service to Kubernetes/Docker.",
        "response": (
            "1. Pass automated unit, integration, contract, and container vulnerability scans in the CI pipeline. "
            "2. Tag immutable container images with the Git commit SHA rather than mutable latest tags. "
            "3. Configure readiness and liveness probes so traffic shifts only after the new container passes health checks. "
            "4. Roll out gradually (rolling update or blue-green), watch error rate and p95 latency dashboards, and keep an automated rollback trigger ready."
        ),
    },
    # --- Intentional Dirty / Defective Records to Demonstrate Cleaning, Validation & Dedup ---
    {
        "example_id": "RAW-019",
        "domain": "  purchase order processing  ",
        "instruction": "<p>Explain   how   blanket   purchase   orders   work   for   recurring   raw   materials.&nbsp;</p>",
        "context": "<div>Annual   steel   bar   supply   agreement.</div>",
        "response": (
            "<p>A blanket purchase order establishes negotiated unit prices, quality terms, and a maximum spend ceiling "
            "for recurring materials over a fixed period (typically 6-12 months). Instead of creating new POs every week, "
            "buyers issue scheduled release orders against the blanket agreement while ERP automatically tracks remaining balance and price compliance.</p>"
        ),
    },
    {
        "example_id": "RAW-020",
        "domain": "Purchase Order Processing",
        "instruction": "Explain the standard purchase order approval workflow in a manufacturing ERP.",
        "context": "Duplicate copy imported from legacy spreadsheet.",
        "response": (
            "1. Purchase Requisition (PR) Creation: Department submits item code, quantity, required date, and cost center. "
            "2. Budget & Stock Verification: ERP checks available free stock and open POs to prevent duplicate buying. "
            "3. Tiered Approval Routing: PR routes to Department Head and Procurement Manager based on value thresholds. "
            "4. Supplier Selection & RFQ Comparison: Buyer compares approved vendor quotes, lead times, and quality ratings. "
            "5. Purchase Order Release: Approved PO is issued to the vendor with locked unit price, Incoterms, and delivery schedule."
        ),
    },
    {
        "example_id": "RAW-021",
        "domain": "Purchase Order Processing",
        "instruction": "Explain the standard purchase order approval workflow inside a manufacturing ERP system.",
        "context": "Near-duplicate manual note imported from email.",
        "response": (
            "1. Purchase Requisition Creation: Department submits item code, quantity, required date, and cost center. "
            "2. Budget and Stock Verification: ERP checks available free stock and open POs to prevent duplicate buying. "
            "3. Tiered Approval Routing: PR routes to Department Head and Procurement Manager based on value thresholds. "
            "4. Supplier Selection and RFQ Comparison: Buyer compares approved vendor quotes, lead times, and quality ratings. "
            "5. Purchase Order Release: Approved PO is issued to vendor with locked unit price, Incoterms, and delivery schedule."
        ),
    },
    {
        "example_id": "RAW-022",
        "domain": "Inventory Management",
        "instruction": "How should damaged warehouse stock be written off in ERP?",
        "context": "Imported row with missing response.",
        "response": "",
    },
    {
        "example_id": "RAW-023",
        "domain": "Quality Inspection",
        "instruction": "What should an inspector do when a machined part fails tolerance?",
        "context": "Low-quality stub record.",
        "response": "Check ERP and reject it. TODO: add details.",
    },
]


# ==============================================================================
# Database Persistence (SQLite3 Run Audit History)
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS dataset_runs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            run_timestamp TEXT NOT NULL,
            source_name TEXT NOT NULL,
            raw_count INTEGER NOT NULL,
            valid_real_count INTEGER NOT NULL,
            synthetic_generated INTEGER NOT NULL,
            duplicates_removed INTEGER NOT NULL,
            rejected_count INTEGER NOT NULL,
            train_final_count INTEGER NOT NULL,
            eval_holdout_count INTEGER NOT NULL,
            exact_leakage_count INTEGER NOT NULL,
            diversity_score REAL NOT NULL,
            model_used TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_run_record(summary: Dict[str, Any], db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO dataset_runs (
            run_timestamp, source_name, raw_count, valid_real_count,
            synthetic_generated, duplicates_removed, rejected_count,
            train_final_count, eval_holdout_count, exact_leakage_count,
            diversity_score, model_used
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            summary["source_name"],
            summary["raw_count"],
            summary["valid_real_count"],
            summary["synthetic_generated"],
            summary["duplicates_removed"],
            summary["rejected_count"],
            summary["train_final_count"],
            summary["eval_holdout_count"],
            summary["exact_leakage_count"],
            summary["diversity_score"],
            summary["model_used"],
        ),
    )
    conn.commit()
    conn.close()


def fetch_run_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM dataset_runs ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# Stage 1: Multi-Format Ingestion & Cleaning Engine
# ==============================================================================
def normalize_domain_name(raw_domain: str) -> str:
    cleaned = re.sub(r"\s+", " ", (raw_domain or "").strip())
    if not cleaned:
        return "General ERP Operations"
    lower_map = {d.lower(): d for d in ERP_DOMAINS}
    if cleaned.lower() in lower_map:
        return lower_map[cleaned.lower()]
    return cleaned.title()


def clean_text_field(text: Any) -> Tuple[str, bool]:
    """Strip HTML tags, decode entities, remove control chars, collapse whitespace."""
    if text is None or (isinstance(text, float) and math.isnan(text)):
        return "", False
    original = str(text)
    cleaned = html.unescape(original)
    cleaned = re.sub(r"<[^>]+>", " ", cleaned)
    cleaned = re.sub(r"[\x00-\x08\x0b\x0c\x0e-\x1f\x7f]", "", cleaned)
    cleaned = cleaned.replace("\u00a0", " ")
    cleaned = re.sub(r"\s+", " ", cleaned).strip()
    changed = cleaned != original
    return cleaned, changed


def parse_uploaded_file(file_name: str, file_bytes: bytes) -> List[Dict[str, Any]]:
    """Parse CSV, Excel, JSON, JSONL, or plain TXT into raw instruction-response dicts."""
    ext = os.path.splitext(file_name.lower())[1]
    rows: List[Dict[str, Any]] = []

    if ext == ".csv":
        df = pd.read_csv(io.BytesIO(file_bytes))
        rows = df.to_dict(orient="records")
    elif ext in (".xlsx", ".xls"):
        df = pd.read_excel(io.BytesIO(file_bytes))
        rows = df.to_dict(orient="records")
    elif ext == ".json":
        parsed = json.loads(file_bytes.decode("utf-8", errors="replace"))
        if isinstance(parsed, list):
            rows = parsed
        elif isinstance(parsed, dict):
            rows = parsed.get("data", parsed.get("records", [parsed]))
    elif ext == ".jsonl":
        text = file_bytes.decode("utf-8", errors="replace")
        for line in text.splitlines():
            if line.strip():
                rows.append(json.loads(line))
    elif ext == ".txt":
        text = file_bytes.decode("utf-8", errors="replace")
        blocks = [b.strip() for b in re.split(r"\n\s*\n", text) if b.strip()]
        for idx, block in enumerate(blocks, start=1):
            instr_match = re.search(r"(?:Instruction|Question|Q)\s*:\s*(.+)", block, re.IGNORECASE)
            ctx_match = re.search(r"(?:Context|Input)\s*:\s*(.+)", block, re.IGNORECASE)
            resp_match = re.search(r"(?:Response|Answer|A)\s*:\s*(.+)", block, re.IGNORECASE | re.DOTALL)
            if instr_match and resp_match:
                rows.append(
                    {
                        "example_id": f"TXT-{idx:03d}",
                        "domain": "General ERP Operations",
                        "instruction": instr_match.group(1).strip(),
                        "context": ctx_match.group(1).strip() if ctx_match else "",
                        "response": resp_match.group(1).strip(),
                    }
                )
            else:
                lines = [ln.strip() for ln in block.splitlines() if ln.strip()]
                rows.append(
                    {
                        "example_id": f"TXT-{idx:03d}",
                        "domain": "General ERP Operations",
                        "instruction": lines[0] if lines else "",
                        "context": "Imported from plain text document.",
                        "response": " ".join(lines[1:]) if len(lines) > 1 else "",
                    }
                )
    else:
        raise ValueError(f"Unsupported file format: {ext}")

    normalized_input: List[Dict[str, Any]] = []
    for i, row in enumerate(rows, start=1):
        lower_row = {str(k).strip().lower(): v for k, v in row.items()}
        normalized_input.append(
            {
                "example_id": str(lower_row.get("example_id") or lower_row.get("id") or f"IMP-{i:03d}"),
                "domain": str(lower_row.get("domain") or lower_row.get("category") or "General ERP Operations"),
                "instruction": lower_row.get("instruction")
                or lower_row.get("question")
                or lower_row.get("prompt")
                or "",
                "context": lower_row.get("context") or lower_row.get("input") or "",
                "response": lower_row.get("response")
                or lower_row.get("answer")
                or lower_row.get("output")
                or "",
            }
        )
    return normalized_input


def clean_and_normalize_records(
    raw_records: List[Dict[str, Any]],
) -> Tuple[List[Dict[str, Any]], Dict[str, int]]:
    """
    Clean raw records WITHOUT mutating the caller's raw source list.
    Returns (cleaned_records, cleaning_stats).
    """
    cleaned_records: List[Dict[str, Any]] = []
    stats = {
        "total_raw": len(raw_records),
        "html_stripped": 0,
        "whitespace_fixed": 0,
        "domain_normalized": 0,
    }

    for idx, rec in enumerate(raw_records, start=1):
        raw_instr = str(rec.get("instruction") or "")
        raw_ctx = str(rec.get("context") or "")
        raw_resp = str(rec.get("response") or "")
        raw_dom = str(rec.get("domain") or "")

        if re.search(r"<[^>]+>", raw_instr + raw_ctx + raw_resp):
            stats["html_stripped"] += 1

        instr, ch1 = clean_text_field(raw_instr)
        ctx, ch2 = clean_text_field(raw_ctx)
        resp, ch3 = clean_text_field(raw_resp)
        if ch1 or ch2 or ch3:
            stats["whitespace_fixed"] += 1

        norm_dom = normalize_domain_name(raw_dom)
        if norm_dom != raw_dom:
            stats["domain_normalized"] += 1

        cleaned_records.append(
            {
                "example_id": str(rec.get("example_id") or f"REC-{idx:03d}"),
                "domain": norm_dom,
                "source_type": str(rec.get("source_type") or "REAL_SOURCE"),
                "generation_style": str(rec.get("generation_style") or "original"),
                "parent_id": rec.get("parent_id"),
                "instruction": instr,
                "context": ctx,
                "response": resp,
            }
        )

    return cleaned_records, stats


# ==============================================================================
# Stage 2: Quality Validation Engine (Pydantic + Deterministic Rubric)
# ==============================================================================
def validate_example_record(record: Dict[str, Any], min_quality_score: float = 60.0) -> TrainingExample:
    """Validate structure with Pydantic and evaluate response quality."""
    instr = (record.get("instruction") or "").strip()
    ctx = (record.get("context") or "").strip()
    resp = (record.get("response") or "").strip()
    reasons: List[str] = []
    score = 100.0

    # Hard completeness checks
    if not instr:
        reasons.append("MISSING_INSTRUCTION")
        score = 0.0
    elif len(instr) < 15:
        reasons.append("INSTRUCTION_TOO_SHORT (<15 chars)")
        score -= 35.0

    if not resp:
        reasons.append("MISSING_RESPONSE")
        score = 0.0
    elif len(resp) < 60:
        reasons.append("LOW_QUALITY_SHORT_RESPONSE (<60 chars)")
        score -= 45.0

    # Boilerplate / placeholder detection
    resp_lower = resp.lower()
    for marker in BOILERPLATE_MARKERS:
        if marker in resp_lower:
            reasons.append(f"PLACEHOLDER_OR_BOILERPLATE ('{marker}')")
            score -= 40.0

    # Echo / non-informative check
    if instr and resp and instr.lower() == resp_lower:
        reasons.append("RESPONSE_ECHOES_INSTRUCTION")
        score -= 50.0

    # Richness & structure rubric (when non-empty)
    if resp:
        word_count = len(resp.split())
        if word_count < 15:
            score -= 20.0
        elif word_count > 350:
            score -= 10.0

        has_structure = bool(re.search(r"(?:^|\s)(?:1\.|2\.|-|\*|step\s+\d)", resp_lower))
        if not has_structure and word_count < 35:
            score -= 10.0

        if not ctx:
            score -= 5.0

    score = round(max(0.0, min(100.0, score)), 1)
    status = "VALID" if (not reasons and score >= min_quality_score) else "REJECTED"
    if status == "REJECTED" and not reasons:
        reasons.append(f"BELOW_QUALITY_THRESHOLD ({score} < {min_quality_score})")

    try:
        return TrainingExample(
            example_id=str(record.get("example_id", "UNKNOWN")),
            domain=str(record.get("domain", "General ERP Operations")),
            source_type=str(record.get("source_type", "REAL_SOURCE")),
            generation_style=str(record.get("generation_style", "original")),
            parent_id=record.get("parent_id"),
            instruction=instr if instr else "[EMPTY]",
            context=ctx,
            response=resp,
            quality_score=score,
            validation_status=status,
            rejection_reason="; ".join(reasons),
            split=str(record.get("split", "UNASSIGNED")),
        )
    except ValidationError as exc:
        return TrainingExample(
            example_id=str(record.get("example_id", "UNKNOWN")),
            domain="Invalid",
            source_type=str(record.get("source_type", "REAL_SOURCE")),
            generation_style=str(record.get("generation_style", "original")),
            parent_id=record.get("parent_id"),
            instruction=instr or "[INVALID]",
            context=ctx,
            response=resp,
            quality_score=0.0,
            validation_status="REJECTED",
            rejection_reason=f"SCHEMA_ERROR: {exc.errors()[0]['msg']}",
            split="UNASSIGNED",
        )


# ==============================================================================
# Stage 3: Exact + Semantic Near-Duplicate Detection (Scikit-learn TF-IDF)
# ==============================================================================
def canonical_hash(instruction: str, response: str) -> str:
    norm = re.sub(r"[^a-z0-9]+", " ", f"{instruction} {response}".lower()).strip()
    return hashlib.sha256(norm.encode("utf-8")).hexdigest()


def deduplicate_examples(
    examples: List[TrainingExample],
    similarity_threshold: float = 0.82,
) -> Tuple[List[TrainingExample], List[TrainingExample]]:
    """
    Remove exact normalized duplicates and TF-IDF semantic near-duplicates
    among VALID examples. Preserves earlier (preferring REAL_SOURCE) examples.
    Returns (unique_valid, duplicates_flagged).
    """
    valid_items = [e for e in examples if e.validation_status == "VALID"]
    if not valid_items:
        return [], []

    # Sort so REAL_SOURCE always wins tie-breaks over AUGMENTED / SYNTHETIC
    priority = {"REAL_SOURCE": 0, "AUGMENTED": 1, "SYNTHETIC": 2}
    valid_items.sort(key=lambda x: (priority.get(x.source_type, 3), x.example_id))

    seen_hashes: Dict[str, str] = {}
    unique_kept: List[TrainingExample] = []
    duplicates_flagged: List[TrainingExample] = []

    # Pass 1: Exact normalized hash deduplication
    candidates_for_semantic: List[TrainingExample] = []
    for ex in valid_items:
        h = canonical_hash(ex.instruction, ex.response)
        if h in seen_hashes:
            dup = ex.model_copy(
                update={
                    "validation_status": "DUPLICATE",
                    "rejection_reason": f"EXACT_DUPLICATE of {seen_hashes[h]}",
                    "duplicate_of": seen_hashes[h],
                    "similarity_score": 1.0,
                }
            )
            duplicates_flagged.append(dup)
        else:
            seen_hashes[h] = ex.example_id
            candidates_for_semantic.append(ex)

    if len(candidates_for_semantic) <= 1:
        return candidates_for_semantic, duplicates_flagged

    # Pass 2: Semantic near-duplicate detection via TF-IDF cosine similarity
    corpus = [f"{e.instruction} {e.response}" for e in candidates_for_semantic]
    vectorizer = TfidfVectorizer(ngram_range=(1, 2), stop_words="english")
    tfidf_matrix = vectorizer.fit_transform(corpus)
    sim_matrix = cosine_similarity(tfidf_matrix)

    kept_indices: List[int] = []
    for idx, ex in enumerate(candidates_for_semantic):
        is_near_dup = False
        best_sim = 0.0
        best_partner_id = None
        for kept_idx in kept_indices:
            sim_val = float(sim_matrix[idx, kept_idx])
            if sim_val > best_sim:
                best_sim = sim_val
                best_partner_id = candidates_for_semantic[kept_idx].example_id
            if sim_val >= similarity_threshold:
                is_near_dup = True
                break

        if is_near_dup and best_partner_id:
            dup = ex.model_copy(
                update={
                    "validation_status": "DUPLICATE",
                    "rejection_reason": f"SEMANTIC_NEAR_DUPLICATE of {best_partner_id} (cosine={best_sim:.3f})",
                    "duplicate_of": best_partner_id,
                    "similarity_score": round(best_sim, 3),
                }
            )
            duplicates_flagged.append(dup)
        else:
            kept_indices.append(idx)
            unique_kept.append(ex)

    return unique_kept, duplicates_flagged


# ==============================================================================
# Stage 4: Zero-Leakage Stratified Train / Eval Split (BEFORE Synthetic Gen!)
# ==============================================================================
def split_real_train_eval(
    real_unique: List[TrainingExample],
    eval_ratio: float = 0.25,
) -> Tuple[List[TrainingExample], List[TrainingExample]]:
    """
    Strictly separate real source records into TRAIN_SEED and held-out EVAL
    *before* synthetic generation so evaluation data is never leaked into training.
    """
    by_domain: Dict[str, List[TrainingExample]] = {}
    for ex in real_unique:
        by_domain.setdefault(ex.domain, []).append(ex)

    train_seeds: List[TrainingExample] = []
    eval_holdout: List[TrainingExample] = []

    for domain in sorted(by_domain.keys()):
        group = sorted(by_domain[domain], key=lambda x: x.example_id)
        if len(group) == 1:
            train_seeds.append(group[0].model_copy(update={"split": "TRAIN"}))
            continue

        n_eval = max(1, int(round(len(group) * eval_ratio)))
        n_eval = min(n_eval, len(group) - 1)
        # Deterministic selection from end of sorted group for reproducible splits
        for ex in group[:-n_eval]:
            train_seeds.append(ex.model_copy(update={"split": "TRAIN"}))
        for ex in group[-n_eval:]:
            eval_holdout.append(ex.model_copy(update={"split": "EVAL"}))

    return train_seeds, eval_holdout


# ==============================================================================
# Stage 5: Synthetic Data Generation & Augmentation (Ollama Qwen3 + Fallback)
# ==============================================================================
def _call_ollama_synthetic(seed: TrainingExample, style_key: str) -> Optional[Dict[str, str]]:
    """Ask local Ollama Qwen3 to generate a grounded variation in strict JSON."""
    style_meta = GENERATION_STYLES[style_key]
    prompt = (
        f"You are generating a high-quality fine-tuning example for an ERP & Manufacturing LLM.\n"
        f"Domain: {seed.domain}\n"
        f"Generation Mode: {style_meta['label']} — {style_meta['description']}\n\n"
        f"SEED INSTRUCTION: {seed.instruction}\n"
        f"SEED CONTEXT: {seed.context}\n"
        f"SEED RESPONSE: {seed.response}\n\n"
        "RULES:\n"
        "1. Stay strictly grounded in the operational facts and procedures of the seed response.\n"
        "2. Do NOT invent fake customer names, live stock numbers, or unsupported financial policies.\n"
        "3. Use noticeably different wording and structure so it is not a near-duplicate.\n"
        "4. Return ONLY valid JSON with keys: \"instruction\", \"context\", \"response\"."
    )
    try:
        resp = requests.post(
            OLLAMA_URL,
            json={
                "model": MODEL_NAME,
                "messages": [
                    {"role": "system", "content": "Return valid JSON only. No markdown fences."},
                    {"role": "user", "content": prompt},
                ],
                "stream": False,
                "options": {"temperature": 0.4},
            },
            timeout=25,
        )
        resp.raise_for_status()
        content = resp.json().get("message", {}).get("content", "").strip()
        content = re.sub(r"<think>.*?</think>", "", content, flags=re.DOTALL).strip()
        json_match = re.search(r"\{.*\}", content, flags=re.DOTALL)
        if not json_match:
            return None
        parsed = json.loads(json_match.group(0))
        if all(k in parsed and isinstance(parsed[k], str) and parsed[k].strip() for k in ("instruction", "response")):
            return {
                "instruction": parsed["instruction"].strip(),
                "context": str(parsed.get("context", seed.context)).strip(),
                "response": parsed["response"].strip(),
            }
        return None
    except Exception:
        return None


def _deterministic_grounded_variation(seed: TrainingExample, style_key: str) -> Dict[str, str]:
    """
    Domain-grounded deterministic synthetic variation generator used when Ollama
    is offline or unavailable, ensuring distinct phrasing & authentic ERP value.
    """
    sentences = [s.strip() for s in re.split(r"(?<=[.!?])\s+", seed.response) if s.strip()]
    core_points = [re.sub(r"^\d+\.\s*", "", s) for s in sentences]
    topic_core = seed.instruction.rstrip("?.").strip()
    topic_lower = topic_core[0].lower() + topic_core[1:] if topic_core else "this procedure"

    if style_key == "paraphrase_augmentation":
        instr = f"During daily {seed.domain.lower()} operations, what is the recommended way to handle this requirement: {topic_lower}?"
        ctx = f"Rephrased operational inquiry for {seed.domain} team ({seed.context or 'standard plant workflow'})."
        bullets = " ".join(f"- Step {i}: {pt}" for i, pt in enumerate(core_points, start=1))
        resp = (
            f"In {seed.domain}, teams follow a controlled sequence to maintain auditability and accuracy: "
            f"{bullets} Always record supporting ERP transaction references before closing the activity."
        )
    elif style_key == "scenario_synthetic":
        instr = (
            f"A newly onboarded {seed.domain} coordinator asks how our plant executes the workflow behind '{topic_core}'. "
            f"Provide a practical shop-floor walkthrough."
        )
        ctx = f"Onboarding coaching scenario in a precision manufacturing plant ({seed.domain})."
        lead = core_points[0] if core_points else seed.response
        follow = " ".join(core_points[1:]) if len(core_points) > 1 else ""
        resp = (
            f"Scenario Guidance ({seed.domain}): Begin immediately by ensuring {lead} "
            f"Once that control gate is verified, continue through the remaining ERP checkpoints: {follow} "
            f"Document approvals inside the ERP audit trail so Finance, Stores, and Planning share one source of truth."
        ).strip()
    elif style_key == "troubleshooting_synthetic":
        instr = (
            f"What operational risks occur if teams skip controls related to '{topic_core}', "
            f"and how should exceptions be corrected?"
        )
        ctx = f"Exception-handling and audit-compliance review for {seed.domain}."
        controls = "; ".join(core_points[:3]) if core_points else seed.response
        resp = (
            f"Skipping governance in {seed.domain} leads to data discrepancies, unplanned delays, or audit findings. "
            f"To remediate exceptions cleanly, enforce these mandatory recovery checkpoints: {controls}. "
            f"Escalate unresolved variances to the department supervisor rather than performing informal manual overrides."
        )
    else:  # executive_checklist
        instr = f"Provide a concise SOP verification checklist for {seed.domain} covering: {topic_lower}."
        ctx = f"Quick-reference supervisor checklist ({seed.context or seed.domain})."
        checklist = " ".join(f"[Check {i}] {pt}" for i, pt in enumerate(core_points, start=1))
        resp = (
            f"SOP Verification Checklist — {seed.domain}: {checklist} "
            f"Sign-off Requirement: Confirm ERP status update and archive evidence for quarterly compliance review."
        )

    return {"instruction": instr, "context": ctx, "response": resp}


def generate_synthetic_variations(
    train_seeds: List[TrainingExample],
    selected_styles: List[str],
    use_ollama: bool = True,
    min_quality_score: float = 60.0,
) -> Tuple[List[TrainingExample], Dict[str, int]]:
    """
    Generate synthetic / augmented training variations strictly from TRAIN seeds.
    Returns (validated_candidates, generation_stats).
    """
    generated: List[TrainingExample] = []
    stats = {
        "attempted": 0,
        "ollama_hits": 0,
        "fallback_hits": 0,
        "valid_generated": 0,
        "rejected_generated": 0,
    }

    seq = 1
    for seed in train_seeds:
        for style_key in selected_styles:
            stats["attempted"] += 1
            style_meta = GENERATION_STYLES[style_key]
            payload = _call_ollama_synthetic(seed, style_key) if use_ollama else None
            if payload is not None:
                stats["ollama_hits"] += 1
            else:
                payload = _deterministic_grounded_variation(seed, style_key)
                stats["fallback_hits"] += 1

            raw_candidate = {
                "example_id": f"SYN-{seq:04d}",
                "domain": seed.domain,
                "source_type": style_meta["source_type"],
                "generation_style": style_key,
                "parent_id": seed.example_id,
                "instruction": payload["instruction"],
                "context": payload["context"],
                "response": payload["response"],
                "split": "TRAIN",
            }
            validated = validate_example_record(raw_candidate, min_quality_score=min_quality_score)
            if validated.validation_status == "VALID":
                stats["valid_generated"] += 1
            else:
                stats["rejected_generated"] += 1
            generated.append(validated)
            seq += 1

    return generated, stats


# ==============================================================================
# Stage 6: Leakage Audit & Diversity Analytics
# ==============================================================================
def audit_cross_split_leakage(
    train_final: List[TrainingExample],
    eval_holdout: List[TrainingExample],
    leak_threshold: float = 0.85,
) -> Dict[str, Any]:
    """Verify zero exact overlap and check semantic similarity between TRAIN and EVAL."""
    if not train_final or not eval_holdout:
        return {
            "exact_overlap_count": 0,
            "near_leakage_count": 0,
            "max_cross_split_similarity": 0.0,
            "status": "PASS",
        }

    train_hashes = {canonical_hash(e.instruction, e.response) for e in train_final}
    eval_hashes = {canonical_hash(e.instruction, e.response) for e in eval_holdout}
    exact_overlap = len(train_hashes.intersection(eval_hashes))

    train_texts = [f"{e.instruction} {e.response}" for e in train_final]
    eval_texts = [f"{e.instruction} {e.response}" for e in eval_holdout]

    vectorizer = TfidfVectorizer(ngram_range=(1, 2), stop_words="english")
    matrix = vectorizer.fit_transform(train_texts + eval_texts)
    train_mat = matrix[: len(train_texts)]
    eval_mat = matrix[len(train_texts) :]
    cross_sim = cosine_similarity(train_mat, eval_mat)

    max_sim = float(np.max(cross_sim)) if cross_sim.size > 0 else 0.0
    near_leaks = int(np.sum(np.max(cross_sim, axis=0) >= leak_threshold)) if cross_sim.size > 0 else 0

    return {
        "exact_overlap_count": exact_overlap,
        "near_leakage_count": near_leaks,
        "max_cross_split_similarity": round(max_sim, 3),
        "status": "PASS" if (exact_overlap == 0 and near_leaks == 0) else "WARNING",
    }


def compute_diversity_metrics(records: List[TrainingExample]) -> Dict[str, Any]:
    """Measure domain balance entropy, bigram lexical diversity, and token lengths."""
    if not records:
        return {
            "domain_balance_pct": 0.0,
            "bigram_diversity_pct": 0.0,
            "overall_diversity_score": 0.0,
            "avg_instruction_words": 0.0,
            "avg_response_words": 0.0,
            "real_ratio_pct": 0.0,
            "synthetic_ratio_pct": 0.0,
        }

    # Domain Shannon entropy normalized to [0, 100]
    counts: Dict[str, int] = {}
    for r in records:
        counts[r.domain] = counts.get(r.domain, 0) + 1
    total = len(records)
    if len(counts) > 1:
        entropy = -sum((c / total) * math.log2(c / total) for c in counts.values())
        max_entropy = math.log2(len(counts))
        domain_balance_pct = (entropy / max_entropy) * 100.0
    else:
        domain_balance_pct = 50.0

    # Bigram lexical diversity across responses
    all_bigrams: List[Tuple[str, str]] = []
    for r in records:
        tokens = re.findall(r"[a-z0-9]+", r.response.lower())
        all_bigrams.extend(zip(tokens, tokens[1:]))
    bigram_div_pct = (len(set(all_bigrams)) / len(all_bigrams) * 100.0) if all_bigrams else 0.0

    avg_instr_words = float(np.mean([len(r.instruction.split()) for r in records]))
    avg_resp_words = float(np.mean([len(r.response.split()) for r in records]))

    real_cnt = sum(1 for r in records if r.source_type == "REAL_SOURCE")
    real_pct = (real_cnt / total) * 100.0
    overall = round(0.5 * domain_balance_pct + 0.5 * min(100.0, bigram_div_pct * 1.4), 1)

    return {
        "domain_balance_pct": round(domain_balance_pct, 1),
        "bigram_diversity_pct": round(bigram_div_pct, 1),
        "overall_diversity_score": overall,
        "avg_instruction_words": round(avg_instr_words, 1),
        "avg_response_words": round(avg_resp_words, 1),
        "real_ratio_pct": round(real_pct, 1),
        "synthetic_ratio_pct": round(100.0 - real_pct, 1),
    }


# ==============================================================================
# Stage 7: End-to-End Orchestrator & Export Formatters
# ==============================================================================
def run_full_dataset_pipeline(
    raw_records: List[Dict[str, Any]],
    source_name: str,
    selected_styles: List[str],
    eval_ratio: float = 0.25,
    dup_threshold: float = 0.82,
    min_quality_score: float = 60.0,
    use_ollama: bool = True,
) -> Dict[str, Any]:
    """Execute the complete cleaning -> validation -> split -> synthesis -> dedup -> audit pipeline."""
    # 1. Clean raw records (source data preserved untouched)
    cleaned_raw, cleaning_stats = clean_and_normalize_records(raw_records)

    # 2. Validate raw real records
    validated_real = [validate_example_record(r, min_quality_score=min_quality_score) for r in cleaned_raw]
    rejected_real = [r for r in validated_real if r.validation_status == "REJECTED"]

    # 3. Deduplicate real records before splitting
    unique_real, real_duplicates = deduplicate_examples(validated_real, similarity_threshold=dup_threshold)

    # 4. Strict zero-leakage Train / Eval holdout split BEFORE synthetic generation
    train_seeds, eval_holdout = split_real_train_eval(unique_real, eval_ratio=eval_ratio)

    # 5. Generate synthetic / augmented examples ONLY from train_seeds
    synth_candidates, gen_stats = generate_synthetic_variations(
        train_seeds=train_seeds,
        selected_styles=selected_styles,
        use_ollama=use_ollama,
        min_quality_score=min_quality_score,
    )
    rejected_synth = [s for s in synth_candidates if s.validation_status == "REJECTED"]

    # 6. Combine train seeds + valid synthetic candidates and run final deduplication
    combined_train_pool = train_seeds + [s for s in synth_candidates if s.validation_status == "VALID"]
    train_final, synth_duplicates = deduplicate_examples(combined_train_pool, similarity_threshold=dup_threshold)

    # 7. Leakage audit & diversity metrics
    leakage_audit = audit_cross_split_leakage(train_final, eval_holdout, leak_threshold=0.85)
    diversity = compute_diversity_metrics(train_final)

    all_duplicates = real_duplicates + synth_duplicates
    all_rejected = rejected_real + rejected_synth
    model_used = (
        f"Ollama ({MODEL_NAME})"
        if gen_stats["ollama_hits"] > 0
        else "Deterministic Grounded Fallback (Ollama offline/disabled)"
    )

    summary = {
        "source_name": source_name,
        "raw_count": len(raw_records),
        "valid_real_count": len(unique_real),
        "synthetic_generated": gen_stats["valid_generated"],
        "duplicates_removed": len(all_duplicates),
        "rejected_count": len(all_rejected),
        "train_final_count": len(train_final),
        "eval_holdout_count": len(eval_holdout),
        "exact_leakage_count": leakage_audit["exact_overlap_count"],
        "diversity_score": diversity["overall_diversity_score"],
        "model_used": model_used,
    }
    save_run_record(summary)

    return {
        "summary": summary,
        "cleaning_stats": cleaning_stats,
        "gen_stats": gen_stats,
        "leakage_audit": leakage_audit,
        "diversity": diversity,
        "cleaned_raw": cleaned_raw,
        "train_final": train_final,
        "eval_holdout": eval_holdout,
        "duplicates": all_duplicates,
        "rejected": all_rejected,
    }


def export_alpaca_jsonl(records: List[TrainingExample]) -> str:
    """Export LoRA/QLoRA Alpaca instruction-input-output JSONL."""
    lines = []
    for r in records:
        row = {
            "instruction": r.instruction,
            "input": r.context,
            "output": r.response,
            "metadata": {
                "example_id": r.example_id,
                "domain": r.domain,
                "source_type": r.source_type,
                "generation_style": r.generation_style,
                "parent_id": r.parent_id,
                "split": r.split,
                "quality_score": r.quality_score,
            },
        }
        lines.append(json.dumps(row, ensure_ascii=False))
    return "\n".join(lines) + ("\n" if lines else "")


def export_chatml_jsonl(records: List[TrainingExample]) -> str:
    """Export ChatML messages JSONL compatible with TRL SFTTrainer & Qwen/Llama."""
    lines = []
    for r in records:
        user_msg = f"{r.instruction}\nContext: {r.context}" if r.context else r.instruction
        row = {
            "messages": [
                {"role": "system", "content": SYSTEM_PROMPT_CHATML},
                {"role": "user", "content": user_msg},
                {"role": "assistant", "content": r.response},
            ],
            "metadata": {
                "example_id": r.example_id,
                "domain": r.domain,
                "source_type": r.source_type,
                "split": r.split,
                "quality_score": r.quality_score,
            },
        }
        lines.append(json.dumps(row, ensure_ascii=False))
    return "\n".join(lines) + ("\n" if lines else "")


def build_hf_dataset_dict(
    train_records: List[TrainingExample],
    eval_records: List[TrainingExample],
) -> Optional[Any]:
    """Optional Hugging Face DatasetDict export when `datasets` package is installed."""
    if not HF_DATASETS_AVAILABLE or Dataset is None or DatasetDict is None:
        return None
    train_ds = Dataset.from_list([r.model_dump() for r in train_records])
    eval_ds = Dataset.from_list([r.model_dump() for r in eval_records])
    return DatasetDict({"train": train_ds, "validation": eval_ds})


def build_excel_quality_report(result: Dict[str, Any]) -> bytes:
    """Generate a multi-sheet Excel Dataset Quality Report."""
    output = io.BytesIO()
    summary = result["summary"]
    diversity = result["diversity"]
    leakage = result["leakage_audit"]
    cleaning = result["cleaning_stats"]

    summary_rows = [
        {"Metric": "Source Dataset", "Value": summary["source_name"]},
        {"Metric": "Raw Records Imported", "Value": summary["raw_count"]},
        {"Metric": "HTML Tags Stripped (Cleaning)", "Value": cleaning["html_stripped"]},
        {"Metric": "Whitespace/Encoding Fixed", "Value": cleaning["whitespace_fixed"]},
        {"Metric": "Valid Unique Real Examples", "Value": summary["valid_real_count"]},
        {"Metric": "Synthetic & Augmented Examples Generated", "Value": summary["synthetic_generated"]},
        {"Metric": "Duplicates Removed (Exact + Semantic)", "Value": summary["duplicates_removed"]},
        {"Metric": "Low-Quality / Incomplete Records Rejected", "Value": summary["rejected_count"]},
        {"Metric": "Final Training Dataset Size", "Value": summary["train_final_count"]},
        {"Metric": "Held-Out Unseen Evaluation Size (100% Real)", "Value": summary["eval_holdout_count"]},
        {"Metric": "Cross-Split Exact Leakage Count", "Value": leakage["exact_overlap_count"]},
        {"Metric": "Max Train-vs-Eval Semantic Similarity", "Value": leakage["max_cross_split_similarity"]},
        {"Metric": "Domain Balance Score (%)", "Value": diversity["domain_balance_pct"]},
        {"Metric": "Bigram Lexical Diversity (%)", "Value": diversity["bigram_diversity_pct"]},
        {"Metric": "Overall Diversity Score (0-100)", "Value": diversity["overall_diversity_score"]},
        {"Metric": "Generator Engine", "Value": summary["model_used"]},
    ]

    train_df = pd.DataFrame([r.model_dump() for r in result["train_final"]])
    eval_df = pd.DataFrame([r.model_dump() for r in result["eval_holdout"]])
    issues_df = pd.DataFrame([r.model_dump() for r in (result["rejected"] + result["duplicates"])])

    domain_rows = []
    all_kept = result["train_final"] + result["eval_holdout"]
    if all_kept:
        kept_df = pd.DataFrame([r.model_dump() for r in all_kept])
        for dom, grp in kept_df.groupby("domain"):
            domain_rows.append(
                {
                    "Domain": dom,
                    "Train_Real": int(((grp["split"] == "TRAIN") & (grp["source_type"] == "REAL_SOURCE")).sum()),
                    "Train_Synthetic_or_Augmented": int(
                        ((grp["split"] == "TRAIN") & (grp["source_type"] != "REAL_SOURCE")).sum()
                    ),
                    "Eval_Holdout_Real": int((grp["split"] == "EVAL").sum()),
                    "Avg_Quality_Score": round(float(grp["quality_score"].mean()), 1),
                }
            )
    domain_df = pd.DataFrame(domain_rows)

    with pd.ExcelWriter(output, engine="openpyxl") as writer:
        pd.DataFrame(summary_rows).to_excel(writer, sheet_name="Executive_Summary", index=False)
        train_df.to_excel(writer, sheet_name="Train_Dataset", index=False)
        eval_df.to_excel(writer, sheet_name="Eval_Holdout", index=False)
        issues_df.to_excel(writer, sheet_name="Rejected_And_Duplicates", index=False)
        domain_df.to_excel(writer, sheet_name="Domain_Diversity", index=False)

    return output.getvalue()


# ==============================================================================
# Streamlit Application UI
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 78 — AI Dataset Preparation & Synthetic Data Generator",
        page_icon="🧪",
        layout="wide",
    )
    init_db()

    st.title("🧪 AI Training Dataset Preparation & Synthetic Data Generator")
    st.caption(
        "Day 78 · Clean raw ERP/manufacturing data, separate real evaluation holdouts before synthesis, "
        "generate grounded synthetic variations with local Qwen3, deduplicate semantically, and export LoRA/QLoRA JSONL."
    )

    with st.sidebar:
        st.header("⚙️ Pipeline Controls")
        data_source_mode = st.radio(
            "Dataset Source",
            ["Built-In ERP & Manufacturing Seed (23 rows w/ noise)", "Upload File (CSV / Excel / JSON / JSONL / TXT)"],
            key="data_source_mode",
        )
        uploaded_file = None
        if data_source_mode.startswith("Upload"):
            uploaded_file = st.file_uploader(
                "Upload Raw Dataset",
                type=["csv", "xlsx", "xls", "json", "jsonl", "txt"],
                key="raw_dataset_uploader",
            )

        st.divider()
        st.subheader("🧬 Synthetic Generation Settings")
        use_ollama = st.toggle(
            f"Use Local Ollama ({MODEL_NAME})",
            value=False,
            help="When enabled, calls local Ollama Qwen3; falls back gracefully to the domain-grounded deterministic generator if Ollama is offline.",
            key="use_ollama_toggle",
        )
        selected_styles = st.multiselect(
            "Variation Styles per Train Seed",
            options=list(GENERATION_STYLES.keys()),
            default=["paraphrase_augmentation", "scenario_synthetic", "troubleshooting_synthetic"],
            format_func=lambda k: GENERATION_STYLES[k]["label"],
            key="selected_styles_multi",
        )

        st.divider()
        st.subheader("🛡️ Quality & Integrity Guardrails")
        eval_ratio = st.slider(
            "Held-Out Evaluation Split (Real Data Only)",
            min_value=0.15,
            max_value=0.40,
            value=0.25,
            step=0.05,
            key="eval_ratio_slider",
        )
        dup_threshold = st.slider(
            "Semantic Near-Duplicate Cosine Threshold",
            min_value=0.65,
            max_value=0.95,
            value=0.82,
            step=0.01,
            key="dup_threshold_slider",
        )
        min_quality_score = st.slider(
            "Minimum Quality Score (0-100)",
            min_value=40,
            max_value=90,
            value=60,
            step=5,
            key="min_quality_slider",
        )

        st.info(
            f"Hugging Face `datasets` library: **{'Installed' if HF_DATASETS_AVAILABLE else 'Optional (JSONL export active)'}**"
        )

    # Resolve input records
    raw_records = RAW_ERP_SEED_DATA
    source_name = "Built-In ERP & Manufacturing Seed (23 rows)"
    if uploaded_file is not None:
        try:
            raw_records = parse_uploaded_file(uploaded_file.name, uploaded_file.getvalue())
            source_name = uploaded_file.name
        except Exception as exc:
            st.error(f"Could not parse uploaded file: {exc}")
            st.stop()

    if "pipeline_result" not in st.session_state:
        st.session_state["pipeline_result"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📥 1. Raw Data & Cleaning",
            "🧬 2. Split & Synthetic Generator",
            "📊 3. Validation, Dedup & Diversity",
            "📦 4. LoRA/QLoRA Export & Audit",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: Raw Data & Cleaning
    # ------------------------------------------------------------------
    with tab1:
        st.subheader("Raw Source Preservation & Normalization Preview")
        cleaned_preview, c_stats = clean_and_normalize_records(raw_records)

        c1, c2, c3, c4 = st.columns(4)
        c1.metric("Raw Source Rows", c_stats["total_raw"])
        c2.metric("HTML Tags Stripped", c_stats["html_stripped"])
        c3.metric("Whitespace / Encoding Fixed", c_stats["whitespace_fixed"])
        c4.metric("Domains Normalized", c_stats["domain_normalized"])

        col_left, col_right = st.columns(2)
        with col_left:
            st.markdown("**Original Raw Records (Preserved Untouched)**")
            st.dataframe(pd.DataFrame(raw_records), use_container_width=True, height=340)
        with col_right:
            st.markdown("**Cleaned & Normalized Structured Schema**")
            st.dataframe(pd.DataFrame(cleaned_preview), use_container_width=True, height=340)

    # ------------------------------------------------------------------
    # TAB 2: Zero-Leakage Split & Synthetic Data Generator
    # ------------------------------------------------------------------
    with tab2:
        st.subheader("Zero-Leakage Train/Eval Split & Synthetic Example Generator")
        st.markdown(
            "> **Integrity Rule:** Real source examples are validated, deduplicated, and split into "
            "**Train Seeds** vs. **Held-Out Evaluation** *before* synthetic generation runs. "
            "Evaluation data is never augmented or leaked into the training set."
        )

        if st.button("🚀 Run Full Dataset Preparation & Synthetic Pipeline", type="primary", key="run_pipeline_btn"):
            if not selected_styles:
                st.warning("Select at least one synthetic/augmentation style in the sidebar.")
            else:
                with st.spinner("Cleaning, splitting, generating synthetic examples, validating & deduplicating..."):
                    st.session_state["pipeline_result"] = run_full_dataset_pipeline(
                        raw_records=raw_records,
                        source_name=source_name,
                        selected_styles=selected_styles,
                        eval_ratio=eval_ratio,
                        dup_threshold=dup_threshold,
                        min_quality_score=float(min_quality_score),
                        use_ollama=use_ollama,
                    )
                st.success("Pipeline completed! Inspect quality analytics in Tab 3 and download JSONL in Tab 4.")

        res = st.session_state["pipeline_result"]
        if res is not None:
            s = res["summary"]
            m1, m2, m3, m4, m5 = st.columns(5)
            m1.metric("Valid Unique Real", s["valid_real_count"])
            m2.metric("Synthetic Generated", s["synthetic_generated"])
            m3.metric("Final Train Rows", s["train_final_count"])
            m4.metric("Held-Out Eval Rows", s["eval_holdout_count"])
            m5.metric("Exact Leakage", s["exact_leakage_count"], delta="PASS" if s["exact_leakage_count"] == 0 else "LEAK!")

            st.markdown("**Generated Training Dataset (Real + Augmented + Synthetic)**")
            train_df = pd.DataFrame([r.model_dump() for r in res["train_final"]])
            st.dataframe(
                train_df[
                    [
                        "example_id",
                        "domain",
                        "source_type",
                        "generation_style",
                        "parent_id",
                        "quality_score",
                        "instruction",
                        "response",
                    ]
                ],
                use_container_width=True,
                height=340,
            )

            st.markdown("**Strictly Held-Out Evaluation Dataset (100% Real Unseen Examples)**")
            eval_df = pd.DataFrame([r.model_dump() for r in res["eval_holdout"]])
            st.dataframe(
                eval_df[["example_id", "domain", "source_type", "quality_score", "instruction", "response"]],
                use_container_width=True,
                height=220,
            )

    # ------------------------------------------------------------------
    # TAB 3: Quality Validation, Duplicate Detection & Diversity Analytics
    # ------------------------------------------------------------------
    with tab3:
        res = st.session_state["pipeline_result"]
        if res is None:
            st.info("Run the pipeline in **Tab 2** to inspect quality validation, duplicates, leakage audit, and diversity charts.")
        else:
            div = res["diversity"]
            leak = res["leakage_audit"]
            d1, d2, d3, d4 = st.columns(4)
            d1.metric("Overall Diversity Score", f"{div['overall_diversity_score']} / 100")
            d2.metric("Domain Balance Entropy", f"{div['domain_balance_pct']}%")
            d3.metric("Bigram Lexical Diversity", f"{div['bigram_diversity_pct']}%")
            d4.metric("Max Train-Eval Similarity", f"{leak['max_cross_split_similarity']:.3f}")

            train_df = pd.DataFrame([r.model_dump() for r in res["train_final"]])
            col_a, col_b = st.columns(2)
            with col_a:
                dom_counts = train_df.groupby(["domain", "source_type"]).size().reset_index(name="count")
                fig_dom = px.bar(
                    dom_counts,
                    x="domain",
                    y="count",
                    color="source_type",
                    title="Training Dataset Distribution by Domain & Provenance",
                    barmode="stack",
                )
                fig_dom.update_layout(xaxis_tickangle=-25, height=360)
                st.plotly_chart(fig_dom, use_container_width=True, key="chart_domain_provenance")

            with col_b:
                fig_qual = px.histogram(
                    train_df,
                    x="quality_score",
                    color="source_type",
                    nbins=10,
                    title="Validated Quality Score Distribution",
                )
                fig_qual.update_layout(height=360)
                st.plotly_chart(fig_qual, use_container_width=True, key="chart_quality_hist")

            st.markdown("### 🚫 Rejected Low-Quality / Incomplete Records")
            if res["rejected"]:
                rej_df = pd.DataFrame([r.model_dump() for r in res["rejected"]])
                st.dataframe(
                    rej_df[["example_id", "domain", "source_type", "quality_score", "rejection_reason", "instruction", "response"]],
                    use_container_width=True,
                )
            else:
                st.success("No records failed quality validation.")

            st.markdown("### 🔁 Detected Exact & Semantic Near-Duplicates")
            if res["duplicates"]:
                dup_df = pd.DataFrame([r.model_dump() for r in res["duplicates"]])
                st.dataframe(
                    dup_df[["example_id", "domain", "source_type", "duplicate_of", "similarity_score", "rejection_reason", "instruction"]],
                    use_container_width=True,
                )
            else:
                st.success("No exact or semantic near-duplicates detected.")

    # ------------------------------------------------------------------
    # TAB 4: Fine-Tuning JSONL Export & Run History
    # ------------------------------------------------------------------
    with tab4:
        res = st.session_state["pipeline_result"]
        if res is None:
            st.info("Run the pipeline in **Tab 2** to generate LoRA/QLoRA-ready JSONL files and Excel quality reports.")
        else:
            alpaca_train = export_alpaca_jsonl(res["train_final"])
            chatml_train = export_chatml_jsonl(res["train_final"])
            alpaca_eval = export_alpaca_jsonl(res["eval_holdout"])
            excel_bytes = build_excel_quality_report(res)
            audit_json = json.dumps(
                {
                    "summary": res["summary"],
                    "cleaning_stats": res["cleaning_stats"],
                    "gen_stats": res["gen_stats"],
                    "leakage_audit": res["leakage_audit"],
                    "diversity": res["diversity"],
                },
                indent=2,
            )

            st.subheader("📦 Export Fine-Tuning Ready Datasets (LoRA / QLoRA)")
            e1, e2, e3, e4 = st.columns(4)
            e1.download_button(
                "⬇️ Train JSONL (Alpaca)",
                data=alpaca_train.encode("utf-8"),
                file_name="erp_train_alpaca.jsonl",
                mime="application/jsonl",
                key="dl_alpaca_train",
            )
            e2.download_button(
                "⬇️ Train JSONL (ChatML)",
                data=chatml_train.encode("utf-8"),
                file_name="erp_train_chatml.jsonl",
                mime="application/jsonl",
                key="dl_chatml_train",
            )
            e3.download_button(
                "⬇️ Eval Holdout JSONL",
                data=alpaca_eval.encode("utf-8"),
                file_name="erp_eval_holdout.jsonl",
                mime="application/jsonl",
                key="dl_eval_holdout",
            )
            e4.download_button(
                "⬇️ Quality Report (.xlsx)",
                data=excel_bytes,
                file_name="dataset_quality_report.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                key="dl_excel_report",
            )

            with st.expander("Preview First 2 Lines of ChatML JSONL"):
                preview_lines = "\n".join(chatml_train.splitlines()[:2])
                st.code(preview_lines, language="json")

            st.download_button(
                "⬇️ Audit Summary (.json)",
                data=audit_json.encode("utf-8"),
                file_name="dataset_audit_summary.json",
                mime="application/json",
                key="dl_audit_json",
            )

        st.divider()
        st.subheader("🗂️ Pipeline Audit History (SQLite)")
        hist_df = fetch_run_history()
        if not hist_df.empty:
            st.dataframe(hist_df, use_container_width=True)
        else:
            st.caption("No pipeline runs logged yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite on the built-in 23-row ERP & manufacturing dataset (`dup_threshold=0.82`, `eval_ratio=0.25`, 3 variation styles):

| Verification Metric | Verified Result |
|---|---|
| Raw Records Imported | `23` |
| HTML-Dirty Record Cleaned & Rescued (`RAW-019`) | `1` (`<p>`/`<div>`/`&nbsp;` stripped, domain normalized) |
| Rejected Low-Quality / Incomplete Records | `2` (`RAW-022` `MISSING_RESPONSE`; `RAW-023` `LOW_QUALITY_SHORT_RESPONSE` + `PLACEHOLDER_OR_BOILERPLATE ('todo:')`) |
| Real Duplicates Caught Before Split | `2` (`RAW-020` exact cosine `1.000`; `RAW-021` semantic near-dup cosine `0.964`) |
| Valid Unique Real Records | `19` (`13` Train Seeds + `6` Held-Out Unseen Eval, 1 per domain) |
| Synthetic & Augmented Candidates Generated | `39` (`3` styles × `13` train seeds; `0` rejected) |
| Repetitive Synthetic Candidates Pruned by TF-IDF Dedup | `10` (cosine `0.825`–`0.886` against parent seeds) |
| Final Fine-Tuning `TRAIN` Size | `42` (`31.0%` Real, `69.0%` Augmented/Synthetic) |
| Final Held-Out `EVAL` Size | `6` (`100%` Real Unseen Examples) |
| Cross-Split Leakage Audit | **`PASS`** (`exact_overlap_count = 0`, `near_leakage_count = 0`, `max_cross_split_similarity = 0.075`) |
| Diversity Analytics | Domain Balance `98.1%`, Bigram Lexical Diversity `33.1%`, Overall Diversity `72.2 / 100` |
| Fine-Tuning Exports Verified | Valid `erp_train_alpaca.jsonl` (`42` rows), `erp_train_chatml.jsonl` (`42` 3-turn ChatML rows), `erp_eval_holdout.jsonl` (`6` rows), 5-sheet `dataset_quality_report.xlsx` (`23,852` bytes) |

---

## ▶️ How to Run Locally

```powershell
cd d:\AI-Series\Practice-Lab\Day-78
pip install -r requirements.txt
# Optional: start local Ollama with Qwen3 for live LLM synthetic generation
# ollama pull qwen3:4b
streamlit run app.py
```

---

## ⚠️ Production Guardrails

- **Never Split After Augmentation:** Always isolate the real held-out evaluation split *before* generating synthetic or paraphrased rows; otherwise near-duplicate copies leak into training and invalidate evaluation scores.
- **Guard Against Synthetic Repetition & Hallucination:** Always track `source_type` and `parent_id`, validate synthetic examples against automated rubrics, and prune overly similar synthetic rows with semantic deduplication.
- **Preserve Original Source Data:** Keep the immutable raw dataset separate from cleaned and synthetic outputs so every fine-tuned adapter remains traceable and auditable.
### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4ef6f587-c4c2-4282-adec-93123f6e8482" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/e30eb7b1-b20c-4a64-9547-77b60500d662" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/2e3a3a22-d81f-4cb2-978d-4d86fee1eb07" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f957cd84-8439-490e-b24e-c1be36bd5dd2" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4767e82d-38c2-48a0-adf8-15dff65f22cf" />




