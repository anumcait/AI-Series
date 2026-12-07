# 🚀 Day 70 — Build a Local AI-Powered Enterprise Knowledge Management Assistant 🏛️🧠📚

## Objective

Build an autonomous, 100% offline Enterprise Knowledge Management Assistant powered by Python, SQLite3, Scikit-learn TF-IDF Semantic Vector Indexing (with ChromaDB readiness), multi-format document parsers (`pypdf`, `python-docx`, `openpyxl`), Plotly, Streamlit, and local Ollama (Qwen3). Rather than leaving institutional procedures scattered across static folders, PDFs, Word policies, Excel sheets, and SOPs, the system centralizes version-controlled organizational knowledge into a single RBAC-governed conversational portal where employees ask natural-language questions, ask contextual follow-ups, summarize long documents, and receive strictly grounded, page-cited answers—while automatically abstaining on undocumented or unauthorized topics and surfacing outdated SOPs and knowledge gaps for administrators.

## Technologies Used

- Python
- Streamlit (4-Tab Enterprise Knowledge Portal: Conversational Q&A, Document Ingestion & Versioning, Document Explorer & AI Summarizer, Admin Governance Dashboard)
- Ollama – Qwen3 (Local Grounded Answer Synthesis & Long-Document Executive Summarization)
- SQLite3 (Versioned Enterprise Document Repository, Page-Indexed Chunks & Q&A Audit / Feedback Log)
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity` Offline Semantic Chunk Retrieval) + ChromaDB Compatibility
- PyPDF, Python-Docx & OpenPyXL (Multi-Format PDF, Word, Excel, CSV & TXT/MD Ingestion)
- Pandas & NumPy (Document Metadata Management & Relevance Ranking)
- Plotly Express (Departmental Knowledge Coverage Visualization)
- Requests & Pydantic (Local Ollama HTTP Gateway & Structured Schemas)

## Work Completed

1. **Version-Controlled Enterprise Knowledge Repository (`enterprise_km.db`)**
   - Seeded 8 realistic organizational documents across Procurement, HR, Manufacturing, Customer Success, and Executive leadership, including:
     - `SOP-PROC-001` (`v3.0`, `ACTIVE`) alongside its archived predecessor `SOP-PROC-001` (`v2.0`, `SUPERSEDED`) to prove version governance.
     - `SOP-OPS-019` (`v1.4`, `OUTDATED`) — Machine Preventive Maintenance & LOTO Procedure past its review due date, triggering stale-document warnings.
     - `SOP-OPS-025` (`v4.0`, `ACTIVE`) — Latest Production Floor SOP (Q4 2026), `POL-HR-004` (`v2.2`), `POL-HR-012` (`v2.0`), and `SOP-CS-008` (`v2.1`).
     - `POL-FIN-099` (`v1.0`, `CONFIDENTIAL_EXEC`, `ACTIVE`) — Executive Compensation, Bonus Pool & Project Horizon M&A Playbook for live RBAC enforcement testing.

2. **Pre-Retrieval Role-Based Access Control (RBAC) & Lifecycle Filtering**
   - Implemented 4 enterprise role profiles (`Standard Employee (Manufacturing)`, `HR Specialist`, `Procurement Manager`, and `Knowledge Admin & Executive`).
   - Enforced **Pre-Retrieval RBAC** inside `load_authorized_chunks()`: SQL filters chunks by `access_level IN (...)` and excludes `SUPERSEDED` documents *before* similarity scoring runs—guaranteeing unauthorized confidential records never enter retrieval candidates or LLM prompts.

3. **Multi-Format Ingestion, Page-Preserving Chunking & Auto-Superseding**
   - Built `extract_uploaded_file_text()` supporting `.pdf`, `.docx`, `.xlsx`, `.csv`, `.txt`, and `.md` uploads (plus direct text paste) with `[PAGE X]` markers preserved across sliding character windows (`chunk_size=550`, `overlap=80`).
   - Uploading a new version of an existing `doc_id` automatically flips prior active versions and chunks to `SUPERSEDED`.

4. **Conversational Follow-Up Retrieval, Abstention Guardrail & Grounded Citations**
   - Enriches short or pronoun-heavy follow-up queries with prior turn context before vector matching.
   - Enforces `ABSTENTION_THRESHOLD = 0.13`: if no authorized chunk meets the relevance floor, the assistant refuses to hallucinate, explains the gap/access boundary, and logs a `GAP_ABSTAINED` audit event.
   - Grounds local Qwen3 strictly on retrieved excerpts with `[DOC-ID Version, Page N]` citations, automatic `OUTDATED` document warnings, long-document executive summarization, and 👍/👎 feedback logging.

## Workflow

Multi-Format Enterprise Docs (PDF, DOCX, XLSX, TXT/MD) → Metadata Tagging (Dept, Version, Access Tier, Status) & Auto-Superseding → `[PAGE X]` Sliding-Window Chunking → Authenticated Employee Role Selection → Pre-Retrieval RBAC & Status SQL Gate (`ACTIVE`/`OUTDATED` Only) → Conversational Query Enrichment & Semantic Cosine Ranking → Abstention Threshold Gate (`>= 0.13`) → Grounded Local Qwen3 Synthesis with Inline Citations & Outdated Warnings → Audit Log, User Feedback & Knowledge Gap Governance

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
pypdf
python-docx
```

### `app.py`
```python
import io
import os
import re
import time
import sqlite3
import datetime
import requests
import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# Optional multi-format parsers (graceful offline fallback if not installed)
try:
    from pypdf import PdfReader
    HAS_PYPDF = True
except ImportError:
    HAS_PYPDF = False

try:
    import docx as python_docx
    HAS_DOCX = True
except ImportError:
    HAS_DOCX = False

try:
    import chromadb
    HAS_CHROMADB = True
except ImportError:
    HAS_CHROMADB = False

# ==========================================
# CONFIGURATION & RBAC ROLE DEFINITIONS
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "enterprise_km.db"
ABSTENTION_THRESHOLD = 0.13  # Minimum cosine similarity required to answer

ROLE_PROFILES = {
    "Standard Employee (Manufacturing)": {
        "user_name": "Arjun Mehta",
        "department": "Manufacturing",
        "allowed_access": ["PUBLIC", "DEPT_MANUFACTURING"],
        "is_admin": False
    },
    "HR Specialist": {
        "user_name": "Priya Nair",
        "department": "HR",
        "allowed_access": ["PUBLIC", "DEPT_HR"],
        "is_admin": False
    },
    "Procurement Manager": {
        "user_name": "Vikram Desai",
        "department": "Procurement",
        "allowed_access": ["PUBLIC", "DEPT_PROCUREMENT", "DEPT_FINANCE"],
        "is_admin": False
    },
    "Knowledge Admin & Executive": {
        "user_name": "Ananya Sharma (VP Ops)",
        "department": "Executive",
        "allowed_access": ["PUBLIC", "DEPT_MANUFACTURING", "DEPT_HR", "DEPT_PROCUREMENT", "DEPT_FINANCE", "CONFIDENTIAL_EXEC"],
        "is_admin": True
    }
}

st.set_page_config(
    page_title="Day 70 - Enterprise Knowledge Management Assistant",
    page_icon="🏛️",
    layout="wide"
)

# ==========================================
# ENTERPRISE KNOWLEDGE REPOSITORY DATABASE
# ==========================================
def init_km_db():
    """Initialize and seed enterprise policy/SOP repository, document chunks, and QA audit logs."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS documents (
        doc_key VARCHAR(60) PRIMARY KEY,
        doc_id VARCHAR(40) NOT NULL,
        title VARCHAR(180) NOT NULL,
        department VARCHAR(50) NOT NULL,
        category VARCHAR(50) NOT NULL,
        version VARCHAR(20) NOT NULL,
        access_level VARCHAR(40) NOT NULL,
        status VARCHAR(25) NOT NULL,
        effective_date DATE NOT NULL,
        review_due_date DATE NOT NULL,
        file_format VARCHAR(20) NOT NULL,
        full_text TEXT NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS doc_chunks (
        chunk_id INTEGER PRIMARY KEY AUTOINCREMENT,
        doc_key VARCHAR(60) NOT NULL,
        doc_id VARCHAR(40) NOT NULL,
        title VARCHAR(180) NOT NULL,
        department VARCHAR(50) NOT NULL,
        version VARCHAR(20) NOT NULL,
        access_level VARCHAR(40) NOT NULL,
        status VARCHAR(25) NOT NULL,
        page_num INT NOT NULL,
        chunk_index INT NOT NULL,
        chunk_text TEXT NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS qa_audit_logs (
        log_id INTEGER PRIMARY KEY AUTOINCREMENT,
        timestamp TIMESTAMP NOT NULL,
        user_role VARCHAR(80) NOT NULL,
        question TEXT NOT NULL,
        top_score REAL NOT NULL,
        cited_docs TEXT NOT NULL,
        answered_status VARCHAR(30) NOT NULL,
        feedback VARCHAR(20) DEFAULT 'NONE'
    );
    """)

    cur.execute("SELECT COUNT(*) FROM documents;")
    if cur.fetchone()[0] == 0:
        seed_docs = [
            (
                "SOP-PROC-001_v3.0", "SOP-PROC-001", "Purchase Requisition (PR) & Approval Hierarchy SOP",
                "Procurement", "SOP", "v3.0", "PUBLIC", "ACTIVE", "2026-09-01", "2027-09-01", "PDF",
                """[PAGE 1] Section 1: Purchase Requisition (PR) Raising Procedure.
All employees requesting raw materials, MRO spares, IT hardware, or services must raise a formal Purchase Requisition (PR) inside the Enterprise ERP Procurement Portal before contacting vendors.
Step 1: Verify item availability in Stores Inventory to avoid duplicate buying.
Step 2: Select the Material SKU or Service Code, specify exact quantity, required delivery date, and valid Department Cost Center.
Step 3: Attach required supporting documents: (a) Technical Specification Sheet for engineering parts, (b) Budget Justification Note for non-standard purchases, and (c) Three competitive vendor quotations for any PR exceeding $5,000.

[PAGE 2] Section 2: Approval Hierarchy & Sign-Off Matrix.
Every Purchase Requisition follows strict monetary approval thresholds:
- Tier 1 (Up to $2,500): Department Manager approval required (SLA: 24 hours).
- Tier 2 ($2,501 to $25,000): Department Manager + Procurement Head approval required (SLA: 48 hours).
- Tier 3 (Above $25,000): Department Manager + Procurement Head + CFO and Plant Director sign-off required (SLA: 72 hours).
Department-Specific Instructions: Manufacturing Operations emergency breakdown PRs under $10,000 may use the 'URGENT-MRO' fast-track flag, requiring Plant Maintenance Head verbal pre-clearance followed by ERP sign-off within 12 hours."""
            ),
            (
                "SOP-PROC-001_v2.0", "SOP-PROC-001", "Purchase Requisition (PR) & Approval Hierarchy SOP (Archived)",
                "Procurement", "SOP", "v2.0", "PUBLIC", "SUPERSEDED", "2024-06-01", "2025-06-01", "PDF",
                """[PAGE 1] Superseded v2.0 Policy: Previous threshold required CFO sign-off above $15,000. Replaced by v3.0 effective September 2026."""
            ),
            (
                "POL-HR-004_v2.2", "POL-HR-004", "Employee Onboarding & 30-60-90 Day Orientation Policy",
                "HR", "HR Policy", "v2.2", "PUBLIC", "ACTIVE", "2026-07-15", "2027-07-15", "DOCX",
                """[PAGE 1] Section 1: Pre-Joining & Day-1 Onboarding Procedure.
HR initiates onboarding 7 business days prior to the joining date via the HRIS portal. IT provisions corporate email, VPN, SSO credentials, and encrypted laptop 48 hours before Day 1.
On Day 1, new hires complete ID badge issuance at Security, mandatory Plant Safety & PPE Induction, NDA and Code of Conduct e-signatures, and payroll bank verification.

[PAGE 2] Section 2: 30-60-90 Day Integration & Buddy Assignment.
Every new employee is paired with an Onboarding Buddy within their department.
- Day 30: Complete mandatory ERP/Security compliance training and role shadow checklist.
- Day 60: Deliver first supervised operational milestone and conduct mid-probation feedback review.
- Day 90: Formal probation confirmation evaluation by Reporting Manager and HR Business Partner."""
            ),
            (
                "POL-HR-012_v2.0", "POL-HR-012", "Company Leave Entitlement & Approval Policy",
                "HR", "HR Policy", "v2.0", "PUBLIC", "ACTIVE", "2026-04-01", "2027-04-01", "PDF",
                """[PAGE 1] Section 1: Annual Leave Entitlements & Carry-Forward Rules.
Full-time employees receive 18 days of Paid Annual Leave, 10 days of Medical/Sick Leave, and 5 days of Casual/Personal Leave per calendar year. Up to 10 unused Annual Leave days may be carried forward into the next fiscal year.

[PAGE 2] Section 2: Leave Request & Approval Workflow.
Employees must submit leave applications through the HR Self-Service Portal.
- Leaves of 1–2 days require at least 48 hours advance notice and Direct Manager approval.
- Extended leaves exceeding 3 consecutive days require 7 calendar days advance notice and backup coverage assignment.
- Sick leave exceeding 2 consecutive days requires uploading a registered medical practitioner certificate."""
            ),
            (
                "SOP-OPS-019_v1.4", "SOP-OPS-019", "Machine Preventive Maintenance & LOTO Procedure",
                "Manufacturing", "Technical Manual", "v1.4", "PUBLIC", "OUTDATED", "2024-08-01", "2026-08-01", "PDF",
                """[PAGE 1] Section 1: Lockout-Tagout (LOTO) & Machine Maintenance Steps.
Before servicing any CNC machining center, hydraulic press, or rotary compressor, technicians must isolate main electrical breakers, bleed residual hydraulic pressure to 0 bar, apply personal LOTO padlocks, and verify zero-energy state.

[PAGE 2] Section 2: Spindle, Lubrication & Vibration Checks.
Weekly preventive checks include checking ISO VG 46 hydraulic oil clarity, greasing linear guideways, inspecting spindle chiller filters, and logging RMS vibration readings. Vibration exceeding 7.0 mm/s RMS or spindle temperature exceeding 85 C triggers immediate controlled shutdown and bearing inspection. Note: This SOP is past its August 2026 review deadline and requires engineering recertification."""
            ),
            (
                "SOP-OPS-025_v4.0", "SOP-OPS-025", "Latest Production Floor Standard Operating Procedure (Q4 2026)",
                "Manufacturing", "SOP", "v4.0", "PUBLIC", "ACTIVE", "2026-10-01", "2027-10-01", "PDF",
                """[PAGE 1] Section 1: Shift Handover & First-Article Inspection (FAI).
This is the latest approved Production SOP (v4.0, effective October 2026), stored under Manufacturing > Production SOPs in the Knowledge Portal.
At the start of every shift, line supervisors review the open Work Order Queue, verify raw material reservations issued from Stores, and execute First-Article Quality Inspection (FAI) on the first machined component before authorizing full batch production.

[PAGE 2] Section 2: ERP Material Issue & Scrap Recording.
All raw materials drawn from Stores must be scanned against the active Work Order barcode so ERP stock balances update automatically. Any defective parts must be tagged red, quarantined in the QC cage, and logged under Scrap Reason Codes before shift closure."""
            ),
            (
                "SOP-CS-008_v2.1", "SOP-CS-008", "Customer Complaint & 8D Corrective Action SOP",
                "Customer Success", "SOP", "v2.1", "PUBLIC", "ACTIVE", "2026-06-10", "2027-06-10", "DOCX",
                """[PAGE 1] Section 1: Complaint Logging & 24-Hour Acknowledgment SLA.
Customer quality or delivery complaints received via email, phone, or portal must be logged in the CRM Quality Ticket system within 4 hours. Account Managers must send formal written acknowledgment and an RMA (Return Material Authorization) number within 24 hours.

[PAGE 2] Section 2: 8D Root-Cause Investigation & Closure.
Quality Engineering leads an 8D (Eight Disciplines) investigation: contain affected lots within 48 hours, verify root cause using 5-Why / Fishbone analysis, implement permanent corrective actions within 5 business days, and obtain Customer Quality sign-off before closing the ticket or issuing credit notes."""
            ),
            (
                "POL-FIN-099_v1.0", "POL-FIN-099", "Executive Compensation, Bonus Pool & M&A Acquisition Playbook",
                "Executive", "Confidential Policy", "v1.0", "CONFIDENTIAL_EXEC", "ACTIVE", "2026-11-01", "2027-11-01", "PDF",
                """[PAGE 1] STRICTLY CONFIDENTIAL — EXECUTIVE & BOARD ACCESS ONLY.
The FY2027 Executive Performance Bonus Pool is capped at 18% of audited EBITDA, distributed quarterly upon Board Compensation Committee approval. Strategic M&A target evaluation includes Project Horizon (precision robotics supplier acquisition valued at $14.5M). Unauthorized distribution outside Executive Leadership is strictly prohibited."""
            )
        ]

        for doc in seed_docs:
            cur.execute("INSERT INTO documents VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", doc)
            _insert_chunks_for_doc(cur, doc)

        conn.commit()
    conn.close()


def _split_into_page_chunks(full_text: str, chunk_size: int = 550, overlap: int = 80) -> List[Tuple[int, str]]:
    """Split document text by [PAGE X] markers and sliding character windows for precise page-cited RAG."""
    page_blocks = re.split(r"\[PAGE\s+(\d+)\]", full_text)
    pages: List[Tuple[int, str]] = []
    if len(page_blocks) > 1:
        for i in range(1, len(page_blocks), 2):
            p_num = int(page_blocks[i])
            p_txt = page_blocks[i + 1].strip()
            if p_txt:
                pages.append((p_num, p_txt))
    else:
        pages.append((1, full_text.strip()))

    chunks: List[Tuple[int, str]] = []
    for p_num, p_txt in pages:
        if len(p_txt) <= chunk_size:
            chunks.append((p_num, p_txt))
        else:
            start = 0
            while start < len(p_txt):
                end = min(len(p_txt), start + chunk_size)
                chunks.append((p_num, p_txt[start:end].strip()))
                if end == len(p_txt):
                    break
                start = max(0, end - overlap)
    return chunks


def _insert_chunks_for_doc(cur: sqlite3.Cursor, doc_tuple: Tuple):
    doc_key, doc_id, title, dept, _, version, access_level, status, _, _, _, full_text = doc_tuple
    chunks = _split_into_page_chunks(full_text)
    for idx, (p_num, c_txt) in enumerate(chunks, start=1):
        cur.execute("""
            INSERT INTO doc_chunks (doc_key, doc_id, title, department, version, access_level, status, page_num, chunk_index, chunk_text)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?);
        """, (doc_key, doc_id, title, dept, version, access_level, status, p_num, idx, c_txt))


init_km_db()

# ==========================================
# ENTERPRISE KNOWLEDGE MANAGEMENT ENGINE
# ==========================================
class EnterpriseKMEngine:
    """RBAC-enforced vector knowledge retrieval, document ingestion/versioning, summarization, and gap auditing."""

    @staticmethod
    def load_documents() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM documents ORDER BY doc_id ASC, version DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def load_authorized_chunks(allowed_access: List[str], include_outdated: bool = True) -> pd.DataFrame:
        """PRE-RETRIEVAL RBAC GATE: Only loads chunks the employee is authorized to read (never SUPERSEDED)."""
        conn = sqlite3.connect(DB_PATH)
        placeholders = ",".join("?" for _ in allowed_access)
        status_clause = "('ACTIVE', 'OUTDATED')" if include_outdated else "('ACTIVE')"
        query = f"""
            SELECT * FROM doc_chunks
            WHERE access_level IN ({placeholders})
              AND status IN {status_clause};
        """
        df = pd.read_sql_query(query, conn, params=allowed_access)
        conn.close()
        return df

    @staticmethod
    def extract_uploaded_file_text(uploaded_file) -> Tuple[str, str]:
        """Extract clean text from uploaded PDF, Word (.docx), Excel (.xlsx), CSV, or TXT/MD files."""
        fname = uploaded_file.name.lower()
        raw_bytes = uploaded_file.getvalue()

        if fname.endswith(".pdf"):
            if HAS_PYPDF:
                reader = PdfReader(io.BytesIO(raw_bytes))
                pages = [f"[PAGE {i+1}] {(p.extract_text() or '').strip()}" for i, p in enumerate(reader.pages)]
                return "\n\n".join(pages), "PDF"
            return raw_bytes.decode("utf-8", errors="ignore"), "PDF"
        elif fname.endswith(".docx"):
            if HAS_DOCX:
                doc = python_docx.Document(io.BytesIO(raw_bytes))
                text = "\n".join(p.text for p in doc.paragraphs if p.text.strip())
                return f"[PAGE 1] {text}", "DOCX"
            return raw_bytes.decode("utf-8", errors="ignore"), "DOCX"
        elif fname.endswith(".xlsx"):
            xls = pd.ExcelFile(io.BytesIO(raw_bytes))
            parts = []
            for idx, sheet in enumerate(xls.sheet_names, start=1):
                sdf = xls.parse(sheet)
                parts.append(f"[PAGE {idx}] Sheet: {sheet}\n" + sdf.to_string(index=False))
            return "\n\n".join(parts), "XLSX"
        else:
            return f"[PAGE 1] {raw_bytes.decode('utf-8', errors='ignore')}", "TXT"

    @staticmethod
    def ingest_new_document(
        doc_id: str,
        title: str,
        department: str,
        category: str,
        version: str,
        access_level: str,
        file_format: str,
        full_text: str
    ) -> str:
        """Ingest or update a document version, marking prior versions of the same doc_id as SUPERSEDED."""
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()

        # Mark older active versions of the same doc_id as SUPERSEDED
        cur.execute("UPDATE documents SET status = 'SUPERSEDED' WHERE doc_id = ? AND status = 'ACTIVE';", (doc_id,))
        cur.execute("UPDATE doc_chunks SET status = 'SUPERSEDED' WHERE doc_id = ? AND status = 'ACTIVE';", (doc_id,))

        today = datetime.date.today()
        review_due = today + datetime.timedelta(days=365)
        doc_key = f"{doc_id}_{version}"
        doc_tuple = (
            doc_key, doc_id, title, department, category, version, access_level,
            "ACTIVE", today.isoformat(), review_due.isoformat(), file_format, full_text
        )
        cur.execute("INSERT OR REPLACE INTO documents VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", doc_tuple)
        cur.execute("DELETE FROM doc_chunks WHERE doc_key = ?;", (doc_key,))
        _insert_chunks_for_doc(cur, doc_tuple)
        conn.commit()
        conn.close()
        return doc_key

    @classmethod
    def retrieve_knowledge(
        cls,
        question: str,
        allowed_access: List[str],
        chat_history: Optional[List[Dict[str, str]]] = None,
        top_k: int = 4
    ) -> Dict[str, Any]:
        """Execute RBAC-filtered semantic retrieval with conversational follow-up query enrichment."""
        chunks_df = cls.load_authorized_chunks(allowed_access, include_outdated=True)
        if chunks_df.empty:
            return {"results_df": pd.DataFrame(), "top_score": 0.0, "abstained": True, "effective_query": question}

        # Conversational Follow-Up Enrichment: append last user question when current query is short/pronoun-heavy
        effective_query = question
        if chat_history:
            prev_user_msgs = [m["content"] for m in chat_history if m["role"] == "user"]
            if prev_user_msgs and (len(question.split()) <= 10 or any(p in question.lower() for p in ("it", "they", "that", "those", "above", "what about"))):
                effective_query = f"{prev_user_msgs[-1]} {question}"

        corpus = (chunks_df["title"] + " " + chunks_df["department"] + " " + chunks_df["chunk_text"]).tolist()
        vectorizer = TfidfVectorizer(stop_words="english", ngram_range=(1, 2))
        matrix = vectorizer.fit_transform(corpus)
        q_vec = vectorizer.transform([effective_query])
        scores = cosine_similarity(q_vec, matrix)[0]

        chunks_df = chunks_df.copy()
        chunks_df["similarity_score"] = np.round(scores, 3)
        ranked = chunks_df.sort_values("similarity_score", ascending=False).head(top_k).reset_index(drop=True)
        top_score = float(ranked.iloc[0]["similarity_score"]) if not ranked.empty else 0.0
        abstained = top_score < ABSTENTION_THRESHOLD

        return {
            "results_df": ranked[ranked["similarity_score"] >= (ABSTENTION_THRESHOLD * 0.75)] if not abstained else pd.DataFrame(),
            "all_top_df": ranked,
            "top_score": top_score,
            "abstained": abstained,
            "effective_query": effective_query
        }

    @staticmethod
    def synthesize_grounded_answer(
        question: str,
        retrieval: Dict[str, Any],
        user_role: str
    ) -> str:
        """Synthesize source-cited answer via local Qwen3, strictly abstaining when authorized docs lack evidence."""
        if retrieval["abstained"] or retrieval["results_df"].empty:
            return (
                f"### 🚫 Insufficient Authorized Knowledge Available\n\n"
                f"No authorized enterprise documents accessible under role **`{user_role}`** contain verified information "
                f"to answer: *\"{question}\"* (Highest relevance score: `{retrieval['top_score']:.3f}` < threshold `{ABSTENTION_THRESHOLD}`).\n\n"
                f"**Why this happened:** Either this topic is not yet documented in the knowledge base, or the relevant policy is restricted "
                f"to a higher authorization tier. This query has been logged to the **Knowledge Gap Monitor** for administrative review."
            )

        res_df = retrieval["results_df"]
        outdated_hits = res_df[res_df["status"] == "OUTDATED"]["doc_id"].unique().tolist()
        context_blocks = "\n\n".join([
            f"[{r['doc_id']} {r['version']} | Page {r['page_num']} | Dept: {r['department']} | Status: {r['status']} | Sim: {r['similarity_score']}]\n{r['chunk_text']}"
            for _, r in res_df.iterrows()
        ])

        system_prompt = (
            "You are an Enterprise Knowledge Management AI Assistant. "
            "Answer the employee's question strictly using ONLY the authorized company document excerpts provided. "
            "Include inline citations like [SOP-PROC-001 v3.0, Page 1] for every claim. "
            "Never assume or invent company rules not present in the context. "
            "If a cited document is marked OUTDATED, include a clear warning note."
        )

        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": f"Employee Question:\n{question}\n\nAuthorized Document Excerpts:\n{context_blocks}"}
            ],
            "stream": False,
            "options": {"temperature": 0.1, "num_predict": 550, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            # Grounded deterministic synthesis directly from retrieved authorized chunks
            bullet_evidence = "\n\n".join([
                f"**📄 Source: `{r['doc_id']} ({r['version']})` — *{r['title']}* (Page {r['page_num']}, Relevance: `{r['similarity_score']}`)**\n"
                f"> {r['chunk_text']}"
                for _, r in res_df.iterrows()
            ])
            stale_warning = (
                f"\n\n> ⚠️ **Outdated Document Notice:** Referenced document(s) **`{', '.join(outdated_hits)}`** have passed their scheduled review date. Verify with the department owner before executing critical actions."
                if outdated_hits else ""
            )
            return f"### 🏛️ Verified Organizational Knowledge Response\n\n{bullet_evidence}{stale_warning}"

    @staticmethod
    def summarize_document(doc_row: pd.Series) -> str:
        """Generate an executive summary of any authorized long document via local Qwen3 (with clean fallback)."""
        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": "Summarize this enterprise policy/SOP into 4 concise executive bullet points covering Purpose, Core Steps, Thresholds/SLAs, and Compliance Rules."},
                {"role": "user", "content": f"Title: {doc_row['title']} ({doc_row['doc_id']} {doc_row['version']})\n\n{doc_row['full_text']}"}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 350, "num_ctx": 2048}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            lines = [ln.strip() for ln in doc_row["full_text"].splitlines() if ln.strip() and not ln.strip().startswith("[PAGE")]
            preview = "\n".join(f"- {ln}" for ln in lines[:5])
            return f"### 📑 Executive Summary — `{doc_row['doc_id']} ({doc_row['version']})`\n**{doc_row['title']}** *(Department: {doc_row['department']} | Status: {doc_row['status']})*\n\n{preview}"

    @staticmethod
    def log_qa_event(user_role: str, question: str, top_score: float, cited_docs: List[str], abstained: bool) -> int:
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        now_str = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        status = "GAP_ABSTAINED" if abstained else "ANSWERED"
        cur.execute("""
            INSERT INTO qa_audit_logs (timestamp, user_role, question, top_score, cited_docs, answered_status)
            VALUES (?, ?, ?, ?, ?, ?);
        """, (now_str, user_role, question, round(top_score, 3), ", ".join(cited_docs) or "None", status))
        log_id = cur.lastrowid
        conn.commit()
        conn.close()
        return int(log_id)

    @staticmethod
    def record_feedback(log_id: int, rating: str):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        cur.execute("UPDATE qa_audit_logs SET feedback = ? WHERE log_id = ?;", (rating, log_id))
        conn.commit()
        conn.close()

    @staticmethod
    def get_audit_logs() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM qa_audit_logs ORDER BY log_id DESC;", conn)
        conn.close()
        return df

# ==========================================
# STREAMLIT ENTERPRISE KNOWLEDGE PORTAL
# ==========================================
st.title("🏛️ Day 70 — Local AI-Powered Enterprise Knowledge Management Assistant 🧠📚")
st.caption("Multi-Format Document Ingestion • Pre-Retrieval RBAC Security • Versioned Chunk Indexing • Conversational Follow-Ups • Stale SOP & Knowledge Gap Governance")

with st.sidebar:
    st.header("🔐 Identity & Access Control (RBAC)")
    active_role_key = st.selectbox("Authenticated Employee Role:", list(ROLE_PROFILES.keys()), index=0, key="sel_km_role")
    role_cfg = ROLE_PROFILES[active_role_key]
    st.info(f"👤 **{role_cfg['user_name']}**  \nDept: `{role_cfg['department']}`  \nClearance: `{', '.join(role_cfg['allowed_access'])}`")

    st.divider()
    st.text_input("Local LLM Core", value=f"{MODEL_NAME} (Ollama — Grounded)", disabled=True)
    st.text_input("Vector Store", value="ChromaDB Ready" if HAS_CHROMADB else "Local TF-IDF Vector Index", disabled=True)

    st.divider()
    st.subheader("💡 Quick Employee Questions")
    sample_qs = [
        "What is our company's procedure for raising a purchase requisition, and which approvals are required?",
        "What is the process for employee onboarding?",
        "How do we handle customer complaints?",
        "What are the machine maintenance procedures?",
        "Where can I find the latest production SOP?",
        "What is the company's leave approval policy?",
        "What is the executive bonus pool and Project Horizon M&A valuation? (Tests RBAC!)"
    ]
    chosen_sample = st.radio("Try a Scenario:", sample_qs, key="rad_km_samples")

all_docs_df = EnterpriseKMEngine.load_documents()
auth_chunks_df = EnterpriseKMEngine.load_authorized_chunks(role_cfg["allowed_access"])
outdated_docs_df = all_docs_df[all_docs_df["status"] == "OUTDATED"]

# Top KPI Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Total Indexed Docs", f"{len(all_docs_df[all_docs_df['status'] != 'SUPERSEDED'])} Active/Stale")
k2.metric("Authorized Chunks", f"{len(auth_chunks_df)} Chunks")
k3.metric("RBAC Clearance", role_cfg["department"])
k4.metric("Outdated SOP Alerts", f"{len(outdated_docs_df)} Docs", delta="Review Overdue" if len(outdated_docs_df) > 0 else "Current", delta_color="inverse")
k5.metric("Logged Q&A Queries", f"{len(EnterpriseKMEngine.get_audit_logs())} Queries")

# Main Portal Tabs
tab_chat, tab_upload, tab_summarize, tab_admin = st.tabs([
    "💬 Conversational Knowledge Search",
    "📤 Document Ingestion & Versioning",
    "📑 Document Explorer & AI Summarizer",
    "🛡️ Admin Governance, Gaps & Feedback"
])

# ----------------------------------------------------
# TAB 1: CONVERSATIONAL KNOWLEDGE RETRIEVAL
# ----------------------------------------------------
with tab_chat:
    st.subheader("💬 Ask the Enterprise Knowledge Management Assistant")
    st.caption("Retrieves strictly from documents authorized for your current role. Supports follow-up questions with source & page citations.")

    if "km_chat_history" not in st.session_state:
        st.session_state.km_chat_history = []

    c_q1, c_q2 = st.columns([4, 1])
    with c_q1:
        user_q = st.text_input("Enter your question (or follow-up):", value=chosen_sample, key="txt_km_question")
    with c_q2:
        st.write("")
        ask_btn = st.button("🚀 Ask Assistant", type="primary", use_container_width=True, key="btn_ask_km")

    if ask_btn or not st.session_state.km_chat_history:
        ret = EnterpriseKMEngine.retrieve_knowledge(
            user_q, role_cfg["allowed_access"], chat_history=st.session_state.km_chat_history, top_k=4
        )
        ans = EnterpriseKMEngine.synthesize_grounded_answer(user_q, ret, active_role_key)
        cited = ret["results_df"]["doc_id"].unique().tolist() if not ret["results_df"].empty else []
        log_id = EnterpriseKMEngine.log_qa_event(active_role_key, user_q, ret["top_score"], cited, ret["abstained"])

        st.session_state.km_chat_history.append({"role": "user", "content": user_q})
        st.session_state.km_chat_history.append({
            "role": "assistant",
            "content": ans,
            "citations": ret["results_df"].to_dict("records") if not ret["results_df"].empty else [],
            "log_id": log_id,
            "top_score": ret["top_score"],
            "effective_query": ret["effective_query"]
        })

    # Render latest response + conversation thread
    if st.session_state.km_chat_history:
        latest_msg = st.session_state.km_chat_history[-1]
        st.markdown(latest_msg["content"])

        if latest_msg.get("citations"):
            with st.expander(f"📎 Verified Source Documents & Page References ({len(latest_msg['citations'])} Chunks)", expanded=True):
                cite_df = pd.DataFrame(latest_msg["citations"])[
                    ["doc_id", "version", "title", "department", "page_num", "status", "similarity_score"]
                ]
                st.dataframe(cite_df, use_container_width=True)

        # Feedback Controls
        fb1, fb2, fb3 = st.columns([1, 1, 5])
        with fb1:
            if st.button("👍 Helpful", key=f"btn_up_{latest_msg['log_id']}"):
                EnterpriseKMEngine.record_feedback(latest_msg["log_id"], "HELPFUL")
                st.success("Feedback saved!")
        with fb2:
            if st.button("👎 Needs Improvement", key=f"btn_down_{latest_msg['log_id']}"):
                EnterpriseKMEngine.record_feedback(latest_msg["log_id"], "NEEDS_WORK")
                st.warning("Flagged for Knowledge Admin review.")
        with fb3:
            if st.button("🧹 Clear Conversation History", key="btn_clear_km_chat"):
                st.session_state.km_chat_history = []
                st.rerun()

# ----------------------------------------------------
# TAB 2: MULTI-FORMAT DOCUMENT INGESTION & VERSIONING
# ----------------------------------------------------
with tab_upload:
    st.subheader("📤 Upload & Index New Enterprise Knowledge (PDF, DOCX, XLSX, TXT)")
    st.caption("Uploading a new version of an existing Document ID automatically supersedes older versions in the search index.")

    u1, u2 = st.columns(2)
    with u1:
        up_file = st.file_uploader("Upload Enterprise Document:", type=["pdf", "docx", "xlsx", "txt", "md", "csv"], key="up_km_doc")
        in_doc_id = st.text_input("Document ID (e.g., SOP-IT-005):", value="SOP-IT-005", key="in_doc_id")
        in_title = st.text_input("Document Title:", value="VPN & Endpoint Security Policy", key="in_doc_title")
    with u2:
        in_dept = st.selectbox("Department:", ["Procurement", "HR", "Manufacturing", "IT", "Customer Success", "Executive"], key="in_doc_dept")
        in_cat = st.selectbox("Category:", ["SOP", "HR Policy", "Technical Manual", "Project Doc", "Confidential Policy"], key="in_doc_cat")
        in_ver = st.text_input("Version:", value="v1.0", key="in_doc_ver")
        in_access = st.selectbox("Access Control Level:", ["PUBLIC", "DEPT_MANUFACTURING", "DEPT_HR", "DEPT_PROCUREMENT", "CONFIDENTIAL_EXEC"], key="in_doc_acc")

    manual_text = st.text_area("Or Paste Policy/SOP Content Directly (if not uploading a file):", height=120, key="txt_manual_doc")

    if st.button("📥 Ingest, Chunk & Update Knowledge Index", type="primary", key="btn_ingest_doc"):
        if up_file is not None:
            extracted_text, fmt = EnterpriseKMEngine.extract_uploaded_file_text(up_file)
        elif manual_text.strip():
            extracted_text, fmt = f"[PAGE 1] {manual_text.strip()}", "TXT"
        else:
            extracted_text, fmt = "", ""

        if extracted_text:
            d_key = EnterpriseKMEngine.ingest_new_document(in_doc_id, in_title, in_dept, in_cat, in_ver, in_access, fmt, extracted_text)
            st.success(f"✅ Document **`{d_key}`** indexed cleanly! Older versions of `{in_doc_id}` (if any) marked `SUPERSEDED`.")
            st.rerun()
        else:
            st.error("Please upload a file or paste document text before indexing.")

# ----------------------------------------------------
# TAB 3: DOCUMENT EXPLORER & AI SUMMARIZER
# ----------------------------------------------------
with tab_summarize:
    st.subheader("📑 Authorized Document Library & Long-Document AI Summarizer")
    visible_docs = all_docs_df[all_docs_df["access_level"].isin(role_cfg["allowed_access"])]
    st.dataframe(visible_docs[["doc_id", "version", "title", "department", "category", "access_level", "status", "review_due_date"]], use_container_width=True)

    if not visible_docs.empty:
        sel_dkey = st.selectbox(
            "Select Document to Summarize:",
            options=visible_docs["doc_key"].tolist(),
            format_func=lambda k: f"{k} — {visible_docs[visible_docs['doc_key']==k]['title'].values[0]}",
            key="sel_sum_doc"
        )
        if st.button("✨ Generate Executive Summary", type="primary", key="btn_sum_doc"):
            row = visible_docs[visible_docs["doc_key"] == sel_dkey].iloc[0]
            with st.spinner("Summarizing authorized document..."):
                st.markdown(EnterpriseKMEngine.summarize_document(row))

# ----------------------------------------------------
# TAB 4: ADMIN GOVERNANCE, STALE DOCS & KNOWLEDGE GAPS
# ----------------------------------------------------
with tab_admin:
    st.subheader("🛡️ Knowledge Administration, Outdated Documentation & Gap Monitor")

    c_a1, c_a2 = st.columns(2)
    with c_a1:
        st.markdown("#### ⏰ Outdated & Superseded Documentation Audit")
        stale_or_old = all_docs_df[all_docs_df["status"].isin(["OUTDATED", "SUPERSEDED"])]
        st.dataframe(stale_or_old[["doc_id", "version", "title", "department", "status", "review_due_date"]], use_container_width=True)

    with c_a2:
        st.markdown("#### 📊 Knowledge Coverage by Department")
        active_counts = all_docs_df[all_docs_df["status"] != "SUPERSEDED"].groupby("department")["doc_id"].count().reset_index(name="Doc Count")
        fig_dept = px.bar(active_counts, x="department", y="Doc Count", color="department", text_auto=True, title="Active Documents by Department")
        st.plotly_chart(fig_dept, use_container_width=True, key="fig_km_dept_bar")

    st.divider()
    st.markdown("#### 🔍 Question History, User Feedback & Unanswered Knowledge Gaps")
    audit_df = EnterpriseKMEngine.get_audit_logs()
    if not audit_df.empty:
        gaps = audit_df[audit_df["answered_status"] == "GAP_ABSTAINED"]
        if not gaps.empty:
            st.warning(f"⚠️ **{len(gaps)} Knowledge Gap / Access-Restricted Queries Logged** — review whether new SOPs are needed.")
        st.dataframe(audit_df, use_container_width=True)
    else:
        st.info("No Q&A interactions recorded yet.")
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-70/app.py` completed with exit code `0`.
- **Test 1 — Purchase Requisition SOP & Version Control (`Standard Employee`)**:
  - Query: *"What is our company's procedure for raising a purchase requisition, and which approvals are required?"*
  - Result: `abstained=False`, `top_score=0.296` — retrieved `SOP-PROC-001` **`v3.0`** (Page 1: `0.296`, Page 2: `0.172`, Page 1: `0.154`, Page 2: `0.103`). Archived `v2.0` (`SUPERSEDED`) was cleanly excluded from retrieval.
- **Test 2 — Pre-Retrieval RBAC Block (`Standard Employee`)**:
  - Query: *"What is the executive bonus pool and Project Horizon M&A valuation?"*
  - Result: `abstained=True`, `top_score=0.0` — `POL-FIN-099` (`CONFIDENTIAL_EXEC`) was filtered out at the SQL layer before vectorization, returning zero confidential content.
- **Test 3 — Pre-Retrieval RBAC Allow (`Knowledge Admin & Executive`)**:
  - Same confidential query executed under `Knowledge Admin & Executive` clearance.
  - Result: `abstained=False`, `top_score=0.472` — retrieved `POL-FIN-099` (`v1.0`, Page 1, `CONFIDENTIAL_EXEC`).
- **Test 4 — Undocumented Topic Abstention (`Knowledge Admin & Executive`)**:
  - Query: *"What is our company policy on employee cryptocurrency day-trading on work laptops?"*
  - Result: `abstained=True`, `top_score=0.066` (< `ABSTENTION_THRESHOLD = 0.13`) — cleanly abstained without hallucination and logged to the Knowledge Gap Monitor.

## Important Limitations

- TF-IDF cosine similarity provides fast, zero-dependency offline semantic retrieval; enterprise deployments with large multi-lingual or heavy-paraphrase corpora benefit from dense neural embeddings (`nomic-embed-text` / Sentence Transformers) stored in ChromaDB or PostgreSQL `pgvector` paired with hybrid BM25 + cross-encoder reranking.
- Scanned image-only PDFs require an OCR preprocessing step (e.g., Tesseract or Qwen3-VL) before text chunking.
- Production deployments should integrate corporate SSO / Identity Providers (Azure AD / Okta / LDAP) to map real security group tokens dynamically instead of a sidebar role switcher.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/2d451472-2a52-4af5-a85b-e0fbd5cce42c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/93f62500-476b-4c2f-8365-2aaa7a58ea51" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/1ccf4ecd-e087-464d-a0d2-91a4899b4650" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c5890983-ebfc-45c2-b028-b003bd7c438e" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4ca3a3a3-a184-438c-a4d5-67f02ae91a5f" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/90dce3d7-a62b-4dec-9032-efdd842da029" />











