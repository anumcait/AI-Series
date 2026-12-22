# 🚀 Day 83 — AI-Powered Document Version Comparison

**Phase:** AI Engineering · Document Intelligence · Policy & Contract Governance  
**Project Folder:** `Practice-Lab/Day-83/`  
**Tech Stack:** Python, PyMuPDF (`pymupdf`), python-docx, Scikit-learn (`TfidfVectorizer` + Cosine Similarity), difflib, Ollama (`Qwen3`), Streamlit, Pandas, Plotly, Pydantic, OpenPyXL, SQLite3

---

## 🎯 Project Overview

When an enterprise updates a manufacturing purchase policy, supplier contract, or quality SOP from `v1.0` to `v2.0`, manually reading two versions side-by-side is slow and error-prone—a single changed digit (`₹50,000` → `₹75,000` or `±0.05mm` → `±0.02mm`) can invalidate ERP approval workflows or CNC acceptance rules if missed.

This project builds a local **AI-Powered Document Version Comparison** tool that ingests two **PDF, Word (`.docx`), Markdown, or plain-text** documents, aligns sections semantically across versions, renders **word-level red/green color-highlighted diffs**, extracts exact **numeric, currency, duration, and tolerance policy deltas**, distinguishes **CRITICAL/HIGH substantive requirement changes** from **LOW cosmetic rephrases**, generates grounded executive business impact briefs using local **Ollama (`qwen3:4b`)** (with a deterministic Policy Analyst fallback), and exports standalone **color-highlighted HTML, JSON, and Excel** comparison reports.

---

## 🏗️ End-to-End Architecture

```text
    Old Document (PDF / DOCX / TXT)     +     New Document (PDF / DOCX / TXT)
                  \                                       /
                   +------------------+------------------+
                                      |
                                      v
           Multi-Format Text Extractor (pymupdf / python-docx / UTF-8)
                                      |
                                      v
           Clause Segmentation & Semantic Alignment (TF-IDF + SequenceMatcher)
                                      |
             +------------------------+------------------------+
             |                        |                        |
             v                        v                        v
     Word-Level Color         Numeric / Policy         Importance & Category
     Inline HTML Diff         Delta Extractor          Classifier (CRITICAL -> LOW)
             |                        |                        |
             +------------------------+------------------------+
                                      |
                                      v
             Local Ollama (Qwen3) Grounded Business Impact Brief
                                      |
                                      v
      Streamlit Diff Explorer · Plotly Charts · HTML / JSON / Excel Reports
```

---

## 🔍 Core Day 83 Example (Verified Live)

Comparing **Manufacturing Purchase Policy `v1.0` → `v2.0`** (`61.5%` overall semantic similarity):

| Change ID | Importance | Type | Section | Extracted Policy Delta | Why It Matters |
|---|---|---|---|---|---|
| `DOC-02` | 🔴 `CRITICAL` | `MODIFIED` | Section 2: Purchase Approval Limits | `₹50,000 → ₹75,000`; `₹2,50,000 → ₹5,00,000` | High similarity (`77.9%`), yet **CRITICAL**: ERP purchase approval workflow tiers must be updated. |
| `DOC-03` | 🔴 `CRITICAL` | `MODIFIED` | Section 3: Competitive Supplier Quotation (RFQ) | `at least 3 quotes → at least 2 quotes`; `₹1,50,000` | Changes buyer RFQ compliance gates. |
| `DOC-06` | 🔴 `CRITICAL` | `ADDED` | Section 5: Mandatory Three-Way Invoice Matching | `±2%` tolerance; `24 hours` | Introduces binding AP matching gate & emergency SLA. |
| `DOC-04` | 🟠 `HIGH` | `MODIFIED` | Section 4: Vendor Payment Terms | `Net 30 days` (MSME) | Finance/AP payment schedule must enforce MSME 30-day terms. |
| `DOC-05` | 🟠 `HIGH` | `REMOVED` | Section 6: Verbal Telephonic Approvals | `₹30,000`, `5 working days` removed | Legacy verbal exception path is retired. |
| `DOC-01` | ⚪ `LOW` | `MODIFIED` | Section 1: Policy Purpose & Scope | None (`sim = 75.1%`) | Cosmetic wording polish—zero ERP workflow impact. |

---

## ✨ Key Features Implemented

1. **Multi-Format Ingestion (PDF, Word, Text)**: Extracts paragraphs from PDFs (`pymupdf`), paragraphs + tables from Word `.docx` files (`python-docx`), and UTF-8 `.txt`/`.md` files, plus includes two realistic manufacturing scenarios (Purchase Policy `v1.0 → v2.0` & CNC Quality Inspection SOP `v2.1 → v3.0`).
2. **Semantic Clause Alignment**: Pairs corresponding sections across versions using combined title + TF-IDF similarity so newly inserted or removed sections never scramble downstream diffs.
3. **Word-Level Color-Highlighted Inline Diffs**: Renders clean green highlights (`#dcfce7`) for additions and red strikethroughs (`#fee2e2`) for deletions inside both the Streamlit UI and exported HTML reports.
4. **Numeric, Currency, Duration & Tolerance Delta Extractor**: Automatically detects shifts in `₹/$` limits, `Net XX days` payment terms, `±X.XXmm` engineering tolerances, percentages, and quotation quantities.
5. **Substantive vs. Cosmetic Importance Classification**: Ranks every change as `CRITICAL`, `HIGH`, `MEDIUM`, or `LOW` so reviewers immediately prioritize high-risk policy shifts over harmless phrasing tweaks.
6. **Grounded Ollama (`Qwen3`) Business Impact Brief**: Summarizes only verified clause diffs and exact extracted values into an executive business impact brief and department action checklist.
7. **Multi-Format Exports & SQLite History**: Downloads standalone color-highlighted HTML reports, JSON diff payloads, 2-sheet Excel workbooks, and stores comparison history in SQLite3.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-83/requirements.txt`

```text
streamlit>=1.38.0
pymupdf>=1.24.0
python-docx>=1.1.0
scikit-learn>=1.5.0
pandas>=2.2.0
numpy>=1.26.0
plotly>=5.22.0
pydantic>=2.7.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-83/app.py`

```python
"""
Day 83 — AI-Powered Document Version Comparison
Compares two versions of PDF, Word (.docx), or plain-text business documents,
detects added, removed, and modified clauses, computes TF-IDF semantic text
similarity, extracts exact numeric/monetary/policy deltas, highlights inline
word-level diffs in color, categorizes changes by business importance, explains
workflow impact with local Ollama (Qwen3) + grounded fallback, and exports
HTML, JSON, and Excel comparison reports.
"""

from __future__ import annotations

import difflib
import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime
from typing import Any, Dict, List, Optional, Tuple

import numpy as np
import pandas as pd
import plotly.express as px
import requests
import streamlit as st
from pydantic import BaseModel, Field
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

try:
    import pymupdf  # PyMuPDF

    PYMUPDF_AVAILABLE = True
except ImportError:
    pymupdf = None
    PYMUPDF_AVAILABLE = False

try:
    from docx import Document as DocxDocument

    DOCX_AVAILABLE = True
except ImportError:
    DocxDocument = None
    DOCX_AVAILABLE = False

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "doc_comparisons.db"

POLICY_CRITICAL_TERMS = {
    "approval", "limit", "threshold", "budget", "payment", "penalty", "tolerance",
    "mandatory", "must", "shall", "prohibited", "verbal", "compliance", "audit",
    "three-way", "invoice", "quarantine", "retention", "emergency", "rfq", "quotes",
}

IMPORTANCE_ORDER = {"CRITICAL": 4, "HIGH": 3, "MEDIUM": 2, "LOW": 1}


# ==============================================================================
# Pydantic Models
# ==============================================================================
class ValueDelta(BaseModel):
    old_value: str
    new_value: str
    category: str  # CURRENCY, DURATION, QUANTITY, TOLERANCE, PERCENT


class ClauseChange(BaseModel):
    change_id: str
    change_type: str  # ADDED, REMOVED, MODIFIED
    importance: str  # CRITICAL, HIGH, MEDIUM, LOW
    category: str  # Policy Limit, Requirement / Compliance, Commercial Terms, Process Removal, Wording / Cosmetic
    section_title: str
    semantic_similarity: float = Field(..., ge=0.0, le=1.0)
    old_text: str = ""
    new_text: str = ""
    inline_diff_html: str = ""
    value_deltas: List[ValueDelta] = Field(default_factory=list)
    business_impact: str
    recommended_action: str


class DocumentComparisonReport(BaseModel):
    comparison_name: str
    compared_at: str
    old_doc_name: str
    new_doc_name: str
    overall_similarity_pct: float
    total_changes: int
    added_count: int
    removed_count: int
    modified_count: int
    critical_count: int
    high_count: int
    medium_count: int
    low_count: int
    changes: List[ClauseChange] = Field(default_factory=list)
    ai_summary: str = ""
    ai_engine: str = ""


# ==============================================================================
# Built-In Realistic Manufacturing Policy & SOP Comparison Scenarios
# ==============================================================================
SAMPLE_SCENARIOS: Dict[str, Dict[str, str]] = {
    "Manufacturing Purchase Policy (v1.0 → v2.0)": {
        "old_name": "Manufacturing_Purchase_Policy_v1.0.txt",
        "new_name": "Manufacturing_Purchase_Policy_v2.0.txt",
        "old_text": """Section 1: Policy Purpose & Scope
This policy defines standard procurement guidelines for purchasing raw materials, CNC tooling, and maintenance spares across the manufacturing plant.

Section 2: Purchase Approval Limits
Department Heads are authorized to approve Purchase Requisitions up to ₹50,000 per order. Orders above ₹50,000 and up to ₹2,50,000 require Procurement Manager approval. Any purchase order exceeding ₹2,50,000 must be approved by the Plant Director.

Section 3: Competitive Supplier Quotation (RFQ) Rules
Buyers must collect at least 3 competitive supplier quotes for every purchase exceeding ₹25,000 before releasing a Purchase Order.

Section 4: Vendor Payment Terms
Standard payment terms for all approved raw-material and engineering suppliers shall be Net 45 days from Goods Receipt Note (GRN) and verified invoice receipt.

Section 6: Verbal Telephonic Purchase Approvals
In urgent production cases, Department Heads may grant verbal telephonic purchase approval up to ₹30,000 and log the ERP Purchase Order within 5 working days.""",
        "new_text": """Section 1: Policy Purpose & Scope
This policy establishes standard procurement procedures for purchasing raw materials, CNC tooling, and maintenance spare parts across our manufacturing facility.

Section 2: Purchase Approval Limits
Department Heads are authorized to approve Purchase Requisitions up to ₹75,000 per order. Orders above ₹75,000 and up to ₹5,00,000 require Procurement Manager approval. Any purchase order exceeding ₹5,00,000 must be approved by the Plant Director.

Section 3: Competitive Supplier Quotation (RFQ) Rules
Buyers must collect at least 2 competitive supplier quotes for purchases between ₹25,000 and ₹1,50,000, and 3 quotes for orders exceeding ₹1,50,000 before releasing a Purchase Order.

Section 4: Vendor Payment Terms
Standard payment terms for general suppliers remain Net 45 days, while registered MSME vendors shall be paid strictly within Net 30 days from Goods Receipt Note (GRN) and verified invoice receipt.

Section 5: Mandatory Three-Way Invoice Matching & Emergency Procurement
All supplier invoices must pass automated three-way matching (PO, GRN, and Invoice) within a ±2% quantity/price tolerance before Accounts Payable release. Emergency breakdown spares require written digital ERP approval within 24 hours.""",
    },
    "CNC Quality Inspection & Incoming GRN SOP (v2.1 → v3.0)": {
        "old_name": "CNC_Quality_Inspection_SOP_v2.1.txt",
        "new_name": "CNC_Quality_Inspection_SOP_v3.0.txt",
        "old_text": """Section 1: Incoming Inspection Scope
All alloy steel plates, guide pillars, and machined housings delivered to Stores must undergo incoming quality verification prior to unrestricted stock release.

Section 2: Dimensional Tolerance Standards
Critical bore diameters and flatness checks on mould bases shall be accepted within a dimensional tolerance of ±0.05mm against the controlled engineering drawing.

Section 3: First Article Inspection (FAI)
Quality inspectors must inspect the first component after every new CNC fixture setup and record manual measurements on the paper inspection logsheet.

Section 4: Quality Record Retention
Completed inspection sheets and Non-Conformance Reports (NCR) shall be archived for 3 years for ISO 9001 audit compliance.""",
        "new_text": """Section 1: Incoming Inspection Scope
All alloy steel plates, guide pillars, and precision machined housings received at Stores must complete incoming quality verification before unrestricted stock release.

Section 2: Dimensional Tolerance Standards
Critical bore diameters and flatness checks on mould bases shall be accepted within a tightened dimensional tolerance of ±0.02mm against the controlled engineering drawing.

Section 3: First Article Inspection (FAI)
Quality inspectors must inspect the first component after every new CNC fixture setup and upload mandatory high-resolution defect/CMM inspection photos directly into the ERP Quality module before batch release.

Section 4: Quality Record Retention
Completed digital inspection records, CMM reports, and Non-Conformance Reports (NCR) shall be archived for 5 years for ISO 9001 and customer traceability audits.""",
    },
}


# ==============================================================================
# SQLite3 Comparison Audit History
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS doc_comparisons (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            compared_at TEXT NOT NULL,
            comparison_name TEXT NOT NULL,
            old_doc_name TEXT NOT NULL,
            new_doc_name TEXT NOT NULL,
            overall_similarity_pct REAL NOT NULL,
            total_changes INTEGER NOT NULL,
            critical_count INTEGER NOT NULL,
            high_count INTEGER NOT NULL,
            medium_count INTEGER NOT NULL,
            low_count INTEGER NOT NULL,
            ai_engine TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_comparison_history(report: DocumentComparisonReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO doc_comparisons (
            compared_at, comparison_name, old_doc_name, new_doc_name,
            overall_similarity_pct, total_changes, critical_count,
            high_count, medium_count, low_count, ai_engine
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            report.compared_at,
            report.comparison_name,
            report.old_doc_name,
            report.new_doc_name,
            report.overall_similarity_pct,
            report.total_changes,
            report.critical_count,
            report.high_count,
            report.medium_count,
            report.low_count,
            report.ai_engine,
        ),
    )
    conn.commit()
    conn.close()


def fetch_comparison_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM doc_comparisons ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# Stage 1: Multi-Format Text Extraction (PDF, DOCX, TXT, MD)
# ==============================================================================
def extract_text_from_bytes(file_name: str, file_bytes: bytes) -> str:
    """Extract clean paragraph-structured text from PDF, Word (.docx), TXT, or Markdown."""
    ext = os.path.splitext(file_name.lower())[1]
    if ext in (".txt", ".md"):
        return file_bytes.decode("utf-8", errors="replace").strip()

    if ext == ".pdf":
        if not PYMUPDF_AVAILABLE or pymupdf is None:
            raise RuntimeError("PyMuPDF (pymupdf) is required to read PDF files.")
        doc = pymupdf.open(stream=file_bytes, filetype="pdf")
        pages = [page.get_text("text").strip() for page in doc]
        doc.close()
        return "\n\n".join(p for p in pages if p)

    if ext == ".docx":
        if not DOCX_AVAILABLE or DocxDocument is None:
            raise RuntimeError("python-docx is required to read Word (.docx) files.")
        doc = DocxDocument(io.BytesIO(file_bytes))
        blocks: List[str] = []
        for para in doc.paragraphs:
            txt = para.text.strip()
            if txt:
                blocks.append(txt)
        for tbl in doc.tables:
            for row in tbl.rows:
                cells = [c.text.strip() for c in row.cells if c.text.strip()]
                if cells:
                    blocks.append(" | ".join(cells))
        return "\n\n".join(blocks)

    raise ValueError(f"Unsupported file format '{ext}'. Supported: .pdf, .docx, .txt, .md")


# ==============================================================================
# Stage 2: Clause Segmentation, Semantic Similarity & Value Delta Engine
# ==============================================================================
def split_into_clauses(text: str) -> List[Tuple[str, str]]:
    """Split document text into (section_title, full_clause_text) blocks."""
    raw_blocks = [b.strip() for b in re.split(r"\n\s*\n+", text.strip()) if b.strip()]
    clauses: List[Tuple[str, str]] = []
    for idx, blk in enumerate(raw_blocks, start=1):
        lines = [ln.strip() for ln in blk.splitlines() if ln.strip()]
        if not lines:
            continue
        if len(lines) >= 2 and (len(lines[0]) <= 95 or re.match(r"^(?:Section|Clause|Article|\d+\.)", lines[0], re.I)):
            title = lines[0]
            body = " ".join(lines[1:])
            full = f"{title}\n{body}"
        else:
            first_sent = lines[0][:70] + ("..." if len(lines[0]) > 70 else "")
            title = f"Clause {idx}: {first_sent}"
            full = " ".join(lines)
        clauses.append((title, full))
    return clauses


def compute_text_similarity(text_a: str, text_b: str) -> float:
    """Compute blended unigram TF-IDF cosine & lexical similarity (0.0 to 1.0)."""
    a = (text_a or "").strip()
    b = (text_b or "").strip()
    if not a and not b:
        return 1.0
    if not a or not b:
        return 0.0
    if a == b:
        return 1.0
    seq_sim = difflib.SequenceMatcher(None, a.lower(), b.lower()).ratio()
    try:
        vec = TfidfVectorizer(ngram_range=(1, 1), stop_words="english")
        mat = vec.fit_transform([a, b])
        cos_sim = float(cosine_similarity(mat[0:1], mat[1:2])[0][0])
        return round(max(0.0, min(1.0, 0.55 * cos_sim + 0.45 * seq_sim)), 3)
    except ValueError:
        return round(seq_sim, 3)


def build_inline_color_diff_html(old_text: str, new_text: str) -> str:
    """Render word-level inline diff with green insertions and red strikethrough deletions."""
    old_tokens = re.findall(r"\S+|\s+", old_text or "")
    new_tokens = re.findall(r"\S+|\s+", new_text or "")
    matcher = difflib.SequenceMatcher(None, old_tokens, new_tokens)
    parts: List[str] = []
    for tag, i1, i2, j1, j2 in matcher.get_opcodes():
        if tag == "equal":
            parts.append(html_lib.escape("".join(old_tokens[i1:i2])))
        elif tag == "delete":
            removed = html_lib.escape("".join(old_tokens[i1:i2]))
            parts.append(f"<span style='background:#fee2e2;color:#991b1b;text-decoration:line-through;padding:1px 3px;border-radius:3px;'>{removed}</span>")
        elif tag == "insert":
            added = html_lib.escape("".join(new_tokens[j1:j2]))
            parts.append(f"<span style='background:#dcfce7;color:#166534;font-weight:600;padding:1px 3px;border-radius:3px;'>{added}</span>")
        elif tag == "replace":
            removed = html_lib.escape("".join(old_tokens[i1:i2]))
            added = html_lib.escape("".join(new_tokens[j1:j2]))
            parts.append(
                f"<span style='background:#fee2e2;color:#991b1b;text-decoration:line-through;padding:1px 3px;border-radius:3px;'>{removed}</span>"
                f"<span style='background:#dcfce7;color:#166534;font-weight:600;padding:1px 3px;border-radius:3px;'>{added}</span>"
            )
    return "".join(parts).replace("\n", "<br/>")


def extract_numeric_policy_tokens(text: str) -> List[Tuple[str, str]]:
    """Extract currency values, tolerances, durations, percentages, and key quantities."""
    patterns = [
        ("CURRENCY", r"(?:₹|\$|€|£|INR\s*|USD\s*)\d[\d,]*(?:\.\d+)?"),
        ("TOLERANCE", r"±\s*\d+(?:\.\d+)?\s*(?:mm|cm|%|kg|g)"),
        ("DURATION", r"\b(?:Net\s+)?\d+\s*(?:working\s+days|days|hours|months|years)\b"),
        ("PERCENT", r"\b\d+(?:\.\d+)?%"),
        ("QUANTITY", r"\b(?:at\s+least\s+)?\d+\s+(?:competitive\s+supplier\s+quotes|quotes|suppliers|approvals)\b"),
    ]
    found: List[Tuple[str, str]] = []
    for cat, pat in patterns:
        for m in re.finditer(pat, text or "", flags=re.IGNORECASE):
            val = re.sub(r"\s+", " ", m.group(0)).strip().rstrip(",.;:")
            if val and (cat, val) not in found:
                found.append((cat, val))
    return found


def extract_value_deltas(old_text: str, new_text: str) -> List[ValueDelta]:
    """Compare extracted numeric/monetary/duration tokens between old and new clauses."""
    old_toks = extract_numeric_policy_tokens(old_text)
    new_toks = extract_numeric_policy_tokens(new_text)

    old_by_cat: Dict[str, List[str]] = {}
    new_by_cat: Dict[str, List[str]] = {}
    for c, v in old_toks:
        old_by_cat.setdefault(c, []).append(v)
    for c, v in new_toks:
        new_by_cat.setdefault(c, []).append(v)

    deltas: List[ValueDelta] = []
    for cat in sorted(set(old_by_cat.keys()) | set(new_by_cat.keys())):
        o_list = [v for v in old_by_cat.get(cat, []) if v not in new_by_cat.get(cat, [])]
        n_list = [v for v in new_by_cat.get(cat, []) if v not in old_by_cat.get(cat, [])]
        for o_val, n_val in zip(o_list, n_list):
            deltas.append(ValueDelta(old_value=o_val, new_value=n_val, category=cat))
        if len(n_list) > len(o_list):
            for extra in n_list[len(o_list) :]:
                deltas.append(ValueDelta(old_value="(none)", new_value=extra, category=cat))
        elif len(o_list) > len(n_list):
            for removed in o_list[len(n_list) :]:
                deltas.append(ValueDelta(old_value=removed, new_value="(removed)", category=cat))
    return deltas


def classify_clause_change(
    change_type: str,
    section_title: str,
    old_text: str,
    new_text: str,
    sim: float,
    deltas: List[ValueDelta],
) -> Tuple[str, str, str, str]:
    """Classify importance, business category, impact summary, and recommended action."""
    combined_l = f"{section_title} {old_text} {new_text}".lower()
    has_currency = any(d.category == "CURRENCY" for d in deltas)
    has_tolerance = any(d.category == "TOLERANCE" for d in deltas)
    has_duration = any(d.category == "DURATION" for d in deltas)
    has_policy_kw = any(kw in combined_l for kw in POLICY_CRITICAL_TERMS)

    if change_type == "ADDED":
        imp = "CRITICAL" if (has_currency or has_tolerance or "mandatory" in combined_l or "three-way" in combined_l) else ("HIGH" if has_policy_kw else "MEDIUM")
        cat = "Requirement / Compliance" if has_policy_kw else "New Policy Content"
        impact = f"New clause '{section_title}' introduces binding operational controls or compliance obligations not present in the previous version."
        action = "Update ERP validation rules, notify department leads, and train affected operators before policy effective date."
        return imp, cat, impact, action

    if change_type == "REMOVED":
        imp = "HIGH" if has_policy_kw else "MEDIUM"
        cat = "Process Removal"
        impact = f"Clause '{section_title}' was completely removed; legacy exceptions or workflows previously permitted are no longer authorized."
        action = "Decommission deprecated approval paths in ERP and communicate sunset rules to department approvers."
        return imp, cat, impact, action

    # MODIFIED
    delta_summary = "; ".join(f"{d.old_value} → {d.new_value}" for d in deltas)
    if has_currency or has_tolerance:
        imp = "CRITICAL"
        cat = "Policy Limit" if has_currency else "Quality / Tolerance Spec"
        impact = f"Substantive threshold change detected ({delta_summary}); ERP approval routing or QC acceptance rules require immediate review."
        action = "Reconfigure ERP workflow approval thresholds / QC inspection tolerances and test with sample transactions."
    elif has_duration or deltas:
        imp = "HIGH"
        cat = "Commercial Terms" if "payment" in combined_l else "Requirement / Compliance"
        impact = f"Operational terms or numeric requirements changed ({delta_summary}), directly affecting vendor SLA, quoting, or audit compliance."
        action = "Update Accounts Payable payment schedules, buyer RFQ checklists, and supplier master terms."
    elif sim >= 0.72 and not deltas:
        imp = "LOW"
        cat = "Wording / Cosmetic"
        impact = f"Minor phrasing update (semantic similarity {sim * 100:.1f}%) with no detected shift in financial limits or mandatory controls."
        action = "No ERP configuration changes needed; archive for document version control."
    else:
        imp = "HIGH" if has_policy_kw else "MEDIUM"
        cat = "Requirement / Compliance"
        impact = f"Substantive requirement wording changed (similarity {sim * 100:.1f}%), altering how teams execute '{section_title}'."
        action = "Review modified obligations with the process owner and update internal SOP training checklists."
    return imp, cat, impact, action


def compare_documents(
    old_text: str,
    new_text: str,
    old_doc_name: str,
    new_doc_name: str,
    comparison_name: str = "Document Version Comparison",
    use_ollama: bool = False,
) -> DocumentComparisonReport:
    """Align clauses across two document versions, detect semantic & lexical diffs, and generate impact report."""
    old_clauses = split_into_clauses(old_text)
    new_clauses = split_into_clauses(new_text)
    overall_sim_pct = round(compute_text_similarity(old_text, new_text) * 100.0, 1)

    # Greedy semantic + title matching between old and new clauses
    matched_new: set[int] = set()
    pairs: List[Tuple[Optional[int], Optional[int], float]] = []

    for i, (o_title, o_full) in enumerate(old_clauses):
        best_j: Optional[int] = None
        best_score = 0.0
        for j, (n_title, n_full) in enumerate(new_clauses):
            if j in matched_new:
                continue
            title_sim = difflib.SequenceMatcher(None, o_title.lower(), n_title.lower()).ratio()
            body_sim = compute_text_similarity(o_full, n_full)
            combined = 0.45 * title_sim + 0.55 * body_sim
            if combined > best_score:
                best_score = combined
                best_j = j
        if best_j is not None and best_score >= 0.42:
            matched_new.add(best_j)
            pairs.append((i, best_j, compute_text_similarity(o_full, new_clauses[best_j][1])))
        else:
            pairs.append((i, None, 0.0))

    for j in range(len(new_clauses)):
        if j not in matched_new:
            pairs.append((None, j, 0.0))

    changes: List[ClauseChange] = []
    for o_idx, n_idx, sim in pairs:
        if o_idx is not None and n_idx is not None:
            o_title, o_full = old_clauses[o_idx]
            n_title, n_full = new_clauses[n_idx]
            if o_full.strip() == n_full.strip():
                continue
            deltas = extract_value_deltas(o_full, n_full)
            imp, cat, impact, action = classify_clause_change("MODIFIED", n_title, o_full, n_full, sim, deltas)
            changes.append(
                ClauseChange(
                    change_id=f"DOC-{len(changes) + 1:02d}",
                    change_type="MODIFIED",
                    importance=imp,
                    category=cat,
                    section_title=n_title,
                    semantic_similarity=sim,
                    old_text=o_full,
                    new_text=n_full,
                    inline_diff_html=build_inline_color_diff_html(o_full, n_full),
                    value_deltas=deltas,
                    business_impact=impact,
                    recommended_action=action,
                )
            )
        elif o_idx is not None:
            o_title, o_full = old_clauses[o_idx]
            deltas = extract_value_deltas(o_full, "")
            imp, cat, impact, action = classify_clause_change("REMOVED", o_title, o_full, "", 0.0, deltas)
            changes.append(
                ClauseChange(
                    change_id=f"DOC-{len(changes) + 1:02d}",
                    change_type="REMOVED",
                    importance=imp,
                    category=cat,
                    section_title=o_title,
                    semantic_similarity=0.0,
                    old_text=o_full,
                    new_text="",
                    inline_diff_html=build_inline_color_diff_html(o_full, ""),
                    value_deltas=deltas,
                    business_impact=impact,
                    recommended_action=action,
                )
            )
        elif n_idx is not None:
            n_title, n_full = new_clauses[n_idx]
            deltas = extract_value_deltas("", n_full)
            imp, cat, impact, action = classify_clause_change("ADDED", n_title, "", n_full, 0.0, deltas)
            changes.append(
                ClauseChange(
                    change_id=f"DOC-{len(changes) + 1:02d}",
                    change_type="ADDED",
                    importance=imp,
                    category=cat,
                    section_title=n_title,
                    semantic_similarity=0.0,
                    old_text="",
                    new_text=n_full,
                    inline_diff_html=build_inline_color_diff_html("", n_full),
                    value_deltas=deltas,
                    business_impact=impact,
                    recommended_action=action,
                )
            )

    changes.sort(key=lambda c: (-IMPORTANCE_ORDER.get(c.importance, 0), c.change_id))

    report = DocumentComparisonReport(
        comparison_name=comparison_name,
        compared_at=datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        old_doc_name=old_doc_name,
        new_doc_name=new_doc_name,
        overall_similarity_pct=overall_sim_pct,
        total_changes=len(changes),
        added_count=sum(1 for c in changes if c.change_type == "ADDED"),
        removed_count=sum(1 for c in changes if c.change_type == "REMOVED"),
        modified_count=sum(1 for c in changes if c.change_type == "MODIFIED"),
        critical_count=sum(1 for c in changes if c.importance == "CRITICAL"),
        high_count=sum(1 for c in changes if c.importance == "HIGH"),
        medium_count=sum(1 for c in changes if c.importance == "MEDIUM"),
        low_count=sum(1 for c in changes if c.importance == "LOW"),
        changes=changes,
    )
    ai_txt, ai_eng = generate_ai_impact_summary(report, use_ollama=use_ollama)
    report.ai_summary = ai_txt
    report.ai_engine = ai_eng
    return report


# ==============================================================================
# Stage 3: Local Ollama Qwen3 Business Impact Engine + Grounded Fallback
# ==============================================================================
def generate_ai_impact_summary(report: DocumentComparisonReport, use_ollama: bool = False) -> Tuple[str, str]:
    """Generate an executive business impact summary grounded strictly in verified document diffs."""
    diff_lines = []
    for c in report.changes:
        d_str = ", ".join(f"{d.old_value} -> {d.new_value}" for d in c.value_deltas) or "Textual / structural update"
        diff_lines.append(
            f"- [{c.importance} | {c.change_type}] {c.section_title} ({c.category}): {d_str} | Impact: {c.business_impact}"
        )

    if use_ollama:
        prompt = (
            "You are an Enterprise Governance & ERP Policy Analyst comparing two versions of a business document.\n"
            f"Comparison: {report.old_doc_name} -> {report.new_doc_name} (Overall Similarity: {report.overall_similarity_pct}%)\n"
            f"Changes: {report.total_changes} total ({report.critical_count} CRITICAL, {report.high_count} HIGH, {report.low_count} LOW).\n\n"
            f"VERIFIED DETECTED CHANGES:\n" + ("\n".join(diff_lines) or "No changes detected.") + "\n\n"
            "Write a concise business impact brief with 3 sections:\n"
            "1. Key Policy & Numeric Shifts\n"
            "2. Operational & ERP Workflow Impact\n"
            "3. Required Department Sign-Off & Action Plan\n"
            "Cite ONLY the verified changes and exact numbers listed above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Stay strictly grounded in the verified document changes."},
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

    # Deterministic grounded executive summary
    lines = [
        f"### 1. Executive Document Comparison Summary (`{report.overall_similarity_pct}%` Semantic Similarity)",
        f"- **Documents:** `{report.old_doc_name}` → `{report.new_doc_name}`",
        f"- **Detected Changes:** **{report.total_changes}** total (**{report.critical_count} CRITICAL**, **{report.high_count} HIGH**, **{report.medium_count} MEDIUM**, **{report.low_count} LOW/Cosmetic**).",
        "",
        "### 2. Substantive Policy & Numeric Value Shifts",
    ]
    key_changes = [c for c in report.changes if c.importance in ("CRITICAL", "HIGH")]
    if key_changes:
        for c in key_changes:
            deltas_txt = "; ".join(f"`{d.old_value}` → `{d.new_value}`" for d in c.value_deltas)
            suffix = f" ({deltas_txt})" if deltas_txt else ""
            lines.append(f"- **`{c.importance}` · {c.change_type} — {c.section_title}**{suffix}: {c.business_impact}")
    else:
        lines.append("- No critical or high-importance policy shifts detected; edits are cosmetic or minor.")

    lines.append("\n### 3. Required Workflow & Department Action Plan")
    if key_changes:
        for idx, c in enumerate(key_changes[:5], start=1):
            lines.append(f"{idx}. **{c.section_title}:** {c.recommended_action}")
    else:
        lines.append("1. Approve editorial update and publish revised document version.")

    return "\n".join(lines), "Deterministic Grounded Policy Analyst (Ollama offline/disabled)"


# ==============================================================================
# Export Formatters (Color-Highlighted HTML, JSON, Excel)
# ==============================================================================
def build_json_report(report: DocumentComparisonReport) -> str:
    return json.dumps(report.model_dump(), indent=2, ensure_ascii=False)


def build_html_report(report: DocumentComparisonReport) -> str:
    imp_colors = {"CRITICAL": "#dc2626", "HIGH": "#d97706", "MEDIUM": "#2563eb", "LOW": "#64748b"}
    cards = []
    for c in report.changes:
        bg = imp_colors.get(c.importance, "#475569")
        deltas_html = (
            "<p><strong>Extracted Value Deltas:</strong> "
            + ", ".join(f"<code>{html_lib.escape(d.old_value)} &rarr; {html_lib.escape(d.new_value)}</code>" for d in c.value_deltas)
            + "</p>"
            if c.value_deltas
            else ""
        )
        cards.append(
            f"<div class='card' style='border-left:5px solid {bg};'>"
            f"<h3 style='margin:0 0 8px;'><code>{html_lib.escape(c.change_id)}</code> "
            f"<span style='background:{bg};color:#fff;padding:2px 8px;border-radius:4px;font-size:12px;'>{html_lib.escape(c.importance)}</span> "
            f"<span style='background:#e2e8f0;color:#0f172a;padding:2px 8px;border-radius:4px;font-size:12px;'>{html_lib.escape(c.change_type)}</span> "
            f"{html_lib.escape(c.section_title)}</h3>"
            f"{deltas_html}"
            f"<div style='background:#f8fafc;border:1px solid #e2e8f0;padding:12px;border-radius:6px;line-height:1.6;font-size:13px;'>{c.inline_diff_html}</div>"
            f"<p style='margin:10px 0 4px;'><strong>Business Impact:</strong> {html_lib.escape(c.business_impact)}</p>"
            f"<p style='margin:0;color:#0f766e;'><strong>Recommended Action:</strong> {html_lib.escape(c.recommended_action)}</p>"
            f"</div>"
        )
    ai_html = html_lib.escape(report.ai_summary).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Document Version Comparison Report — {html_lib.escape(report.comparison_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 18px; margin-bottom: 16px; }}
    code {{ background: #f1f5f9; padding: 2px 5px; border-radius: 4px; font-size: 12px; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">AI-Powered Document Version Comparison Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.old_doc_name)}</strong> &rarr; <strong>{html_lib.escape(report.new_doc_name)}</strong> &middot;
      Semantic Similarity: <strong>{report.overall_similarity_pct}%</strong> &middot;
      Total Changes: <strong>{report.total_changes}</strong> (Critical: {report.critical_count}, High: {report.high_count}, Low: {report.low_count})
    </p>
  </div>
  <div class="card"><h2>AI Executive Business Impact Summary</h2><div style="line-height:1.6;">{ai_html}</div></div>
  <h2>Color-Highlighted Clause Differences</h2>
  {''.join(cards) if cards else '<div class="card">Documents are identical.</div>'}
</body>
</html>"""


def build_excel_report(report: DocumentComparisonReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Comparison Name", "Value": report.comparison_name},
            {"Metric": "Compared At", "Value": report.compared_at},
            {"Metric": "Old Document", "Value": report.old_doc_name},
            {"Metric": "New Document", "Value": report.new_doc_name},
            {"Metric": "Overall Semantic Similarity (%)", "Value": report.overall_similarity_pct},
            {"Metric": "Total Changes", "Value": report.total_changes},
            {"Metric": "Added / Removed / Modified", "Value": f"{report.added_count} / {report.removed_count} / {report.modified_count}"},
            {"Metric": "Critical / High / Medium / Low", "Value": f"{report.critical_count} / {report.high_count} / {report.medium_count} / {report.low_count}"},
            {"Metric": "AI Explanation Engine", "Value": report.ai_engine},
        ]
    )
    diff_rows = [
        {
            "Change_ID": c.change_id,
            "Importance": c.importance,
            "Type": c.change_type,
            "Category": c.category,
            "Section": c.section_title,
            "Similarity_%": round(c.semantic_similarity * 100.0, 1),
            "Value_Deltas": "; ".join(f"{d.old_value} -> {d.new_value}" for d in c.value_deltas),
            "Business_Impact": c.business_impact,
            "Recommended_Action": c.recommended_action,
            "Old_Text": c.old_text,
            "New_Text": c.new_text,
        }
        for c in report.changes
    ]
    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        pd.DataFrame(diff_rows).to_excel(writer, sheet_name="Document_Changes", index=False)
    return buf.getvalue()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 83 — AI-Powered Document Version Comparison",
        page_icon="📄",
        layout="wide",
    )
    init_db()

    st.title("📄 AI-Powered Document Version Comparison")
    st.caption(
        "Day 83 · Compare PDF, Word (.docx), or text document versions, highlight red/green inline diffs, "
        "extract numeric/policy shifts (e.g., ₹50,000 → ₹75,000), score semantic similarity, and explain business impact with Ollama Qwen3."
    )

    with st.sidebar:
        st.header("⚙️ Comparison Controls")
        input_mode = st.radio(
            "Document Source Mode",
            ["Built-In Policy & SOP Demos", "Upload Two Files (PDF / Word / TXT)", "Paste / Edit Both Versions"],
            key="doc_input_mode",
        )
        scenario_key = st.selectbox("Sample Policy Scenario", list(SAMPLE_SCENARIOS.keys()), key="scenario_sel")
        use_ollama = st.toggle(
            f"Generate Impact Brief with Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 when available; falls back cleanly to the grounded Policy Analyst engine if offline.",
            key="use_ollama_toggle",
        )
        st.info(
            f"PDF Parser (PyMuPDF): **{'Ready' if PYMUPDF_AVAILABLE else 'Unavailable'}**\n\n"
            f"Word Parser (python-docx): **{'Ready' if DOCX_AVAILABLE else 'Unavailable'}**"
        )

    sc = SAMPLE_SCENARIOS[scenario_key]
    old_name, new_name = sc["old_name"], sc["new_name"]
    old_text, new_text = sc["old_text"], sc["new_text"]
    comp_name = scenario_key

    if input_mode.startswith("Upload"):
        u1, u2 = st.columns(2)
        with u1:
            f_old = st.file_uploader("Upload OLD Version (PDF / DOCX / TXT)", type=["pdf", "docx", "txt", "md"], key="old_doc_up")
        with u2:
            f_new = st.file_uploader("Upload NEW Version (PDF / DOCX / TXT)", type=["pdf", "docx", "txt", "md"], key="new_doc_up")
        if f_old and f_new:
            try:
                old_text = extract_text_from_bytes(f_old.name, f_old.getvalue())
                new_text = extract_text_from_bytes(f_new.name, f_new.getvalue())
                old_name, new_name = f_old.name, f_new.name
                comp_name = f"{old_name} → {new_name}"
            except Exception as exc:
                st.error(f"Extraction error: {exc}")
                st.stop()
        else:
            st.warning("Upload both OLD and NEW files (using built-in policy demo until both files are provided).")
    elif input_mode.startswith("Paste"):
        p1, p2 = st.columns(2)
        with p1:
            old_text = st.text_area("OLD Document Text", value=old_text, height=260, key="old_paste")
        with p2:
            new_text = st.text_area("NEW Document Text", value=new_text, height=260, key="new_paste")
        old_name, new_name = "Old_Document_v1.txt", "New_Document_v2.txt"
        comp_name = "Custom Document Comparison"

    if "doc_report" not in st.session_state:
        st.session_state["doc_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📥 1. Load & Compare Documents",
            "🎨 2. Color-Highlighted Diff Explorer",
            "🤖 3. AI Business Impact & Similarity",
            "📦 4. Export Reports & History",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: Load & Compare
    # ------------------------------------------------------------------
    with tab1:
        if st.button("🚀 Compare Document Versions & Analyze Impact", type="primary", key="run_doc_cmp_btn"):
            with st.spinner("Aligning clauses, computing semantic similarity, extracting policy deltas, and analyzing impact..."):
                rep = compare_documents(
                    old_text=old_text,
                    new_text=new_text,
                    old_doc_name=old_name,
                    new_doc_name=new_name,
                    comparison_name=comp_name,
                    use_ollama=use_ollama,
                )
                save_comparison_history(rep)
                st.session_state["doc_report"] = rep
            st.success(f"Comparison complete! Similarity: **{rep.overall_similarity_pct}%** | Total Changes: **{rep.total_changes}**")

        c_left, c_right = st.columns(2)
        with c_left:
            st.subheader(f"OLD — {old_name}")
            st.code(old_text, language="text")
        with c_right:
            st.subheader(f"NEW — {new_name}")
            st.code(new_text, language="text")

    # ------------------------------------------------------------------
    # TAB 2: Color-Highlighted Visual Diff Explorer
    # ------------------------------------------------------------------
    with tab2:
        rep: Optional[DocumentComparisonReport] = st.session_state["doc_report"]
        if rep is None:
            st.info("Click **Compare Document Versions & Analyze Impact** in Tab 1 first.")
        else:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("Semantic Similarity", f"{rep.overall_similarity_pct}%")
            k2.metric("🔴 CRITICAL", rep.critical_count)
            k3.metric("🟠 HIGH", rep.high_count)
            k4.metric("🟢 Added / 🔴 Removed", f"+{rep.added_count} / -{rep.removed_count}")
            k5.metric("✏️ Modified Clauses", rep.modified_count)

            imp_filter = st.multiselect(
                "Filter by Importance",
                options=["CRITICAL", "HIGH", "MEDIUM", "LOW"],
                default=["CRITICAL", "HIGH", "MEDIUM", "LOW"],
                key="imp_filter_multi",
            )
            for c in [ch for ch in rep.changes if ch.importance in imp_filter]:
                badge = {"CRITICAL": "🔴", "HIGH": "🟠", "MEDIUM": "🔵", "LOW": "⚪"}.get(c.importance, "⚪")
                with st.expander(f"{badge} {c.change_id} | [{c.importance} · {c.change_type}] {c.section_title} ({c.category})", expanded=(c.importance in ("CRITICAL", "HIGH"))):
                    if c.value_deltas:
                        delta_pills = " · ".join(f"**{d.category}:** `{d.old_value}` → `{d.new_value}`" for d in c.value_deltas)
                        st.markdown(f"📌 **Extracted Policy Deltas:** {delta_pills}")
                    st.markdown(
                        f"<div style='background:#f8fafc;border:1px solid #e2e8f0;padding:12px;border-radius:8px;line-height:1.65;font-size:14px;'>{c.inline_diff_html}</div>",
                        unsafe_allow_html=True,
                    )
                    st.markdown(f"**Business Impact:** {c.business_impact}")
                    st.markdown(f"**Recommended Action:** {c.recommended_action}")

    # ------------------------------------------------------------------
    # TAB 3: AI Business Impact & Similarity Analytics
    # ------------------------------------------------------------------
    with tab3:
        rep = st.session_state["doc_report"]
        if rep is None:
            st.info("Run document comparison in Tab 1 to view AI business impact and charts.")
        else:
            st.subheader("🤖 AI-Powered Business Impact Brief")
            st.caption(f"Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_summary)

            if rep.changes:
                ch_df = pd.DataFrame(
                    [
                        {
                            "Change": f"{c.change_id}: {c.section_title[:32]}",
                            "Importance": c.importance,
                            "Type": c.change_type,
                            "Similarity_%": round(c.semantic_similarity * 100.0, 1),
                        }
                        for c in rep.changes
                    ]
                )
                g1, g2 = st.columns(2)
                with g1:
                    imp_counts = ch_df["Importance"].value_counts().reset_index()
                    imp_counts.columns = ["Importance", "Count"]
                    fig_imp = px.bar(
                        imp_counts,
                        x="Importance",
                        y="Count",
                        color="Importance",
                        color_discrete_map={"CRITICAL": "#dc2626", "HIGH": "#d97706", "MEDIUM": "#2563eb", "LOW": "#64748b"},
                        title="Detected Changes by Business Importance",
                    )
                    fig_imp.update_layout(height=340)
                    st.plotly_chart(fig_imp, use_container_width=True, key="chart_doc_imp")
                with g2:
                    fig_sim = px.bar(
                        ch_df,
                        x="Change",
                        y="Similarity_%",
                        color="Importance",
                        color_discrete_map={"CRITICAL": "#dc2626", "HIGH": "#d97706", "MEDIUM": "#2563eb", "LOW": "#64748b"},
                        title="Clause Semantic Similarity Score (Lower = Bigger Rewrite)",
                    )
                    fig_sim.update_layout(xaxis_tickangle=-20, yaxis_range=[0, 105], height=340)
                    st.plotly_chart(fig_sim, use_container_width=True, key="chart_doc_sim")

    # ------------------------------------------------------------------
    # TAB 4: Export Reports & Audit History
    # ------------------------------------------------------------------
    with tab4:
        rep = st.session_state["doc_report"]
        if rep is None:
            st.info("Run a comparison in Tab 1 to export HTML, JSON, and Excel reports.")
        else:
            html_rep = build_html_report(rep)
            json_rep = build_json_report(rep)
            xlsx_rep = build_excel_report(rep)

            st.subheader("📦 Export Document Comparison Reports")
            e1, e2, e3 = st.columns(3)
            e1.download_button("⬇️ Download HTML Diff Report (.html)", data=html_rep.encode("utf-8"), file_name="document_diff_report.html", mime="text/html", key="dl_doc_html")
            e2.download_button("⬇️ Download JSON Diff Data (.json)", data=json_rep.encode("utf-8"), file_name="document_diff_report.json", mime="application/json", key="dl_doc_json")
            e3.download_button("⬇️ Download Excel Workbook (.xlsx)", data=xlsx_rep, file_name="document_diff_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl_doc_xlsx")

        st.divider()
        st.subheader("🗂️ Document Comparison History (SQLite)")
        hist = fetch_comparison_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No document comparisons saved yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite covering both policy scenarios, real binary PDF & DOCX extraction, color-highlighted HTML diffing, and multi-format exports:

| Verification Check | Verified Result |
|---|---|
| **Scenario 1: Manufacturing Purchase Policy (`v1.0 → v2.0`)** | Overall Similarity `61.5%` · `6` total changes (`1` Added · `1` Removed · `4` Modified; `3` CRITICAL · `2` HIGH · `0` MEDIUM · `1` LOW) |
| Critical Policy Limit Delta (`Section 2`) | `₹50,000 → ₹75,000` and `₹2,50,000 → ₹5,00,000` (`CRITICAL`, `sim = 0.779`) |
| Added & Removed Clauses | Added `Section 5: Mandatory Three-Way Invoice Matching` (`±2%`, `24 hours`, `CRITICAL`); Removed `Section 6: Verbal Telephonic Purchase Approvals` (`₹30,000`, `HIGH`) |
| Cosmetic vs. Substantive Separation | `Section 1: Policy Purpose & Scope` cleanly classified as `LOW` (`Wording / Cosmetic`, `sim = 0.751`, `0` policy deltas) |
| **Scenario 2: CNC Quality Inspection SOP (`v2.1 → v3.0`)** | Detected tolerance tightening `±0.05mm → ±0.02mm` (`CRITICAL`) and retention extension `3 years → 5 years` (`HIGH`) |
| Binary PDF & Word (`.docx`) Extraction | In-memory `pymupdf` PDF & `python-docx` Word extraction passed with zero warnings (`PASS`) |
| Exports & SQLite History Verified | Color-highlighted HTML (`15,609` bytes with `#dcfce7`/`#fee2e2` diffs), JSON (`16,484` bytes), 2-sheet Excel (`7,875` bytes: `Executive_Summary`, `Document_Changes`), SQLite history (`2` runs) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8b91c7d4-e267-4b5e-9ccf-e9989fd8fb74" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/37a308f3-bdba-412d-8889-b9520199dd9c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a8409a35-d90c-4a81-93a5-9c178e8d6c5a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a62df821-8703-486e-9439-56b4798661ab" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/875f762c-4f4a-4bf0-897e-5e9c48b09735" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0f78e01a-6a63-4471-a615-f28d0eaa3b82" />






