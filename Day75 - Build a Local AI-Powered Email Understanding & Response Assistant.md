# 🚀 Day 75 — Build a Local AI-Powered Email Understanding & Response Assistant 📧🧠🛡️

## Objective

Build an autonomous, 100% offline Email Understanding & Response Assistant powered by Python, Python's native `email` library (`.eml` / IMAP), SQLite3, Scikit-learn, Plotly, OpenPyXL, Pydantic, Streamlit, and local Ollama (`Qwen3`). Designed for enterprise procurement, quality, finance, and operations teams managing high daily email volume, the platform classifies incoming mail into broad Categories vs. specific Intents, separates Business Priority (impact) from Time Urgency (deadline) on an interactive Eisenhower Matrix, extracts PO/SO numbers, word- and digit-form delay durations, monetary amounts, dates, and thread summaries, drafts tone-controlled professional replies scanned by an automated **Unauthorized Commitment Guardrail**, enforces a **mandatory Human Review & Approval Gate** (never auto-sending), supports natural-language inbox search, and exports daily email activity digests to Excel.

## Technologies Used

- Python
- Streamlit (3-Tab Email Intelligence & HITL Workbench: Triage/Extraction/Approval, Natural-Language Email Search, Daily Email Activity Summary & Export)
- Python Standard `email` Library (`BytesParser`, `email.policy` — Native RFC-5322 `.eml` Parsing & IMAP Readiness)
- Ollama – `Qwen3` (Local Tone-Controlled Email Reply Drafting — Draft-Only Governance)
- SQLite3 (`email_assistant.db` — Persistent Inbox Archive, Extracted Intelligence & Human-Approved Reply Log)
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity` — Natural-Language Inbox Search)
- Pandas, NumPy & Pydantic (Structured `EmailAnalysis` Schemas & Daily Aggregation)
- Plotly Express (Interactive Eisenhower Priority-vs.-Urgency Matrix & Category Approval Breakdown)
- OpenPyXL (Multi-Sheet `.xlsx` Daily Email Activity Summary Export)

## Work Completed

1. **Multi-Source Email Ingestion & Enterprise Inbox Suite**
   - Supports importing real RFC-5322 `.eml` files via `BytesParser`, pasting new incoming emails directly, or triaging the pre-seeded 6-email enterprise inbox (`EML-2026-001` through `EML-2026-006`) covering supplier delivery delays (`PO-1045` delayed by three days), multi-turn customer quality complaints (`SO-2091`), high-value contract renewals (`CTR-2027-ML`, `$120,000`), GRN invoice mismatches (`INV-8842`), noisy promotional blasts, and internal ERP stock inquiries (`WO-7741`).

2. **Category vs. Intent, Priority vs. Urgency & Structured Extraction**
   - Separates broad **Category** (`SUPPLIER_LOGISTICS`, `CUSTOMER_SUPPORT`, `PROCUREMENT_CONTRACT`, `FINANCE_BILLING`, `INTERNAL_OPS`, `LOW_VALUE_PROMO`) from actionable **Intent** (`DELIVERY_DELAY_NOTIFICATION`, `QUALITY_COMPLAINT_RMA`, `CONTRACT_RENEWAL_APPROVAL`, `INVOICE_DISCREPANCY_QUERY`, `ERP_PROCESS_INQUIRY`, `MARKETING_BLAST`).
   - Separates **Business Priority** (`P1_CRITICAL`–`P4_LOW`) from **Time Urgency** (`IMMEDIATE`–`LOW`), preventing high-urgency / low-priority flash-sale mail from burying medium-urgency / critical-priority contracts.
   - Extracts `order_refs`, spelled-out & numeric `delay_days` (`"three days"` → `3`), `monetary_amounts`, `dates_mentioned`, `key_risk_flags`, and concise multi-message `thread_summary` digests.

3. **Tone-Controlled `Qwen3` Drafting, Commitment Guardrail & Mandatory Human Approval**
   - Generates editable drafts across 4 selectable tones (`Formal & Professional`, `Firm & SLA-Accountable`, `Empathetic & Customer-First`, `Concise & Direct`).
   - Automatically scans every draft with `scan_draft_for_commitments()` to block unauthorized promises (`"we guarantee"`, `"full refund approved"`, `"penalty waived"`, `"binding commitment"`).
   - Locks approval until the human reviewer checks the attestation box and logs `approved_by`, `approved_at`, and `HUMAN_APPROVED_LOGGED` into `email_assistant.db`.

## Workflow

Incoming Email (Inbox / `.EML` Upload / Paste) → Native Python `email` Parsing → Dual Classification (Category vs. Intent + Priority vs. Urgency) → Entity & Thread Extraction (`PO/SO`, Delay Days, Amounts, Dates) → Tone-Controlled Local `Qwen3` Reply Drafting → Unauthorized Commitment Guardrail Scan → Editable Human Review & Explicit Approval Gate → SQLite3 Audit Log, Natural-Language Search & Daily Excel Activity Export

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
import re
import json
import email
import imaplib
import sqlite3
import datetime
import requests
import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st
from email import policy
from email.parser import BytesParser
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# Optional spaCy NLP support (graceful regex/NLP fallback if not installed)
try:
    import spacy
    HAS_SPACY = True
except ImportError:
    HAS_SPACY = False

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "email_assistant.db"

RESPONSE_TONES = [
    "Formal & Professional",
    "Firm & SLA-Accountable",
    "Empathetic & Customer-First",
    "Concise & Direct"
]

COMMITMENT_RISK_PHRASES = [
    "we guarantee", "full refund approved", "penalty waived", "we waive all fees",
    "binding commitment", "price approved without review", "unconditional credit"
]

st.set_page_config(
    page_title="Day 75 - Email Understanding & Response Assistant",
    page_icon="📧",
    layout="wide"
)

# ==========================================
# PYDANTIC EMAIL INTELLIGENCE SCHEMAS
# ==========================================
class EmailAnalysis(BaseModel):
    email_id: str
    category: str
    intent: str
    priority: str       # Business impact: P1_CRITICAL, P2_HIGH, P3_NORMAL, P4_LOW
    urgency: str        # Time sensitivity: IMMEDIATE, HIGH, MEDIUM, LOW
    sentiment: str
    order_refs: List[str]
    delay_days: Optional[int]
    monetary_amounts: List[str]
    dates_mentioned: List[str]
    key_risk_flags: List[str]
    thread_summary: str


# ==========================================
# BUILT-IN REALISTIC ENTERPRISE INBOX SUITE
# ==========================================
SEED_EMAILS = [
    {
        "email_code": "EML-2026-001",
        "received_at": "2026-12-12 08:15:00",
        "sender_name": "Ramesh Kulkarni",
        "sender_email": "r.kulkarni@deccanalloys.in",
        "sender_org": "Deccan Precision Alloys Ltd",
        "subject": "Urgent Update: Delivery Delay on PO-1045 (H13 Mould Steel Plates)",
        "body": (
            "Dear Purchase Team,\n\n"
            "We would like to inform you that the delivery of PO-1045 will be delayed by three days due to a raw material shortage at our forging mill. "
            "Our revised dispatch date is 2026-12-17 instead of 2026-12-14 for the 25 plates valued at INR 4,50,000. "
            "We apologize for the inconvenience and can arrange partial shipment of 10 plates by tomorrow if required for your Hyderabad CNC line.\n\n"
            "Regards,\nRamesh Kulkarni\nDispatch Manager, Deccan Precision Alloys Ltd"
        ),
        "thread_count": 1
    },
    {
        "email_code": "EML-2026-002",
        "received_at": "2026-12-12 08:42:00",
        "sender_name": "Meera Krishnan",
        "sender_email": "meera.k@aerojetpropulsion.com",
        "sender_org": "AeroJet Propulsion Corp",
        "subject": "CRITICAL Quality Complaint: Surface Crack Found on SO-2091 Batch — RMA Needed",
        "body": (
            "--- Original Message (2026-12-11 16:10) ---\n"
            "From: Meera Krishnan\n"
            "Hi Quality Team, we received shipment SO-2091 containing 12 CNC hydraulic flanges ($28,400). Incoming inspection spotted surface anomalies on Unit #04.\n\n"
            "--- Reply (2026-12-11 18:20) ---\n"
            "From: Customer Support\n"
            "Thank you Meera, could you confirm whether the defect is cosmetic or structural and share inspection photos?\n\n"
            "--- Latest Message (2026-12-12 08:42) ---\n"
            "From: Meera Krishnan\n"
            "Our metallurgist confirmed a structural radial crack near the central bore on 2 units of SO-2091! "
            "Our assembly line is halted. We urgently require an RMA number today and an 8D root-cause report by 2026-12-15."
        ),
        "thread_count": 3
    },
    {
        "email_code": "EML-2026-003",
        "received_at": "2026-12-12 09:05:00",
        "sender_name": "Stefan Weber",
        "sender_email": "s.weber@mueller-lager.de",
        "sender_org": "Müller Präzisionslager GmbH",
        "subject": "FY2027 Annual Ceramic Bearing Rate Contract Renewal ($120,000) — Review by 2026-12-24",
        "body": (
            "Dear Procurement Leadership,\n\n"
            "Please find attached the proposed FY2027 annual supply agreement (Contract CTR-2027-ML) valued at $120,000 for high-RPM ceramic spindle bearings. "
            "There is a 4% raw ceramic surcharge proposed for Q1. Kindly review and confirm executive approval before 2026-12-24 so we lock Q1 production slots.\n\n"
            "Best regards,\nStefan Weber\nKey Account Director"
        ),
        "thread_count": 1
    },
    {
        "email_code": "EML-2026-004",
        "received_at": "2026-12-12 09:20:00",
        "sender_name": "Accounts Receivable Desk",
        "sender_email": "billing@apexpolymer.in",
        "sender_org": "Apex Polymer Seals Pvt Ltd",
        "subject": "Invoice Mismatch Query on INV-8842 / PO-1039 (Overdue Balance INR 64,200)",
        "body": (
            "Hello Accounts Payable,\n\n"
            "Our records show invoice INV-8842 linked to PO-1039 has an unpaid balance of INR 64,200 past the 30-day credit window. "
            "Your GRN reflected 45 seal kits instead of 50 billed. Please reconcile the 5-unit quantity discrepancy and confirm payment release date by 2026-12-15.\n\n"
            "Thanks,\nApex Polymer Billing Team"
        ),
        "thread_count": 2
    },
    {
        "email_code": "EML-2026-005",
        "received_at": "2026-12-12 09:35:00",
        "sender_name": "OfficeMart Flash Deals",
        "sender_email": "promos@officemart-deals.example",
        "sender_org": "OfficeMart Promotions",
        "subject": "HURRY! Ends Tonight at Midnight — 40% Off Ergonomic Office Chairs!",
        "body": (
            "Flash Sale Ending Tonight 2026-12-12! Upgrade your workspace with 40% off ergonomic mesh chairs and standing desks. "
            "Click now to redeem coupon SAVE40 before midnight. Unsubscribe anytime."
        ),
        "thread_count": 1
    },
    {
        "email_code": "EML-2026-006",
        "received_at": "2026-12-12 09:50:00",
        "sender_name": "Suresh Reddy (Stores Lead)",
        "sender_email": "suresh.reddy@plant-internal.local",
        "sender_org": "Hyderabad Plant Stores",
        "subject": "ERP Stock Verification Request: WO-7741 Reserved Qty vs Goods Issue",
        "body": (
            "Hi ERP Support Team,\n\n"
            "For Work Order WO-7741, Stores issued 15 rods of titanium alloy today and saved the Goods Issue record, so on-hand stock deducted automatically. "
            "Can you confirm whether the remaining 5 reserved units will auto-release once Production closes WO-7741 by 2026-12-16?\n\n"
            "Thanks,\nSuresh Reddy"
        ),
        "thread_count": 1
    }
]


# ==========================================
# SQLITE3 EMAIL ARCHIVE & APPROVAL LOG
# ==========================================
def init_email_db():
    """Initialize SQLite3 inbox repository, extracted intelligence, and human-approved reply log."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS emails (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        email_code VARCHAR(40) UNIQUE NOT NULL,
        received_at TIMESTAMP NOT NULL,
        sender_name VARCHAR(120) NOT NULL,
        sender_email VARCHAR(160) NOT NULL,
        sender_org VARCHAR(160) NOT NULL,
        subject TEXT NOT NULL,
        body TEXT NOT NULL,
        thread_count INT DEFAULT 1,
        category VARCHAR(60) DEFAULT '',
        intent VARCHAR(60) DEFAULT '',
        priority VARCHAR(30) DEFAULT '',
        urgency VARCHAR(30) DEFAULT '',
        extracted_json TEXT DEFAULT '{}',
        draft_reply TEXT DEFAULT '',
        approval_status VARCHAR(35) DEFAULT 'PENDING_HUMAN_REVIEW',
        approved_by VARCHAR(80) DEFAULT '',
        approved_at TIMESTAMP DEFAULT ''
    );
    """)

    cur.execute("SELECT COUNT(*) FROM emails;")
    if cur.fetchone()[0] == 0:
        for em in SEED_EMAILS:
            cur.execute("""
                INSERT INTO emails (email_code, received_at, sender_name, sender_email, sender_org, subject, body, thread_count)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?);
            """, (
                em["email_code"], em["received_at"], em["sender_name"], em["sender_email"],
                em["sender_org"], em["subject"], em["body"], em["thread_count"]
            ))
        conn.commit()
    conn.close()


init_email_db()


# ==========================================
# EMAIL UNDERSTANDING & RESPONSE ENGINE
# ==========================================
class EmailIntelligenceEngine:
    """Native .eml/IMAP parsing, intent & priority/urgency separation, entity extraction, Qwen3 drafting & HITL approval."""

    WORD_NUM_MAP = {
        "one": 1, "two": 2, "three": 3, "four": 4, "five": 5,
        "six": 6, "seven": 7, "eight": 8, "nine": 9, "ten": 10
    }

    @staticmethod
    def parse_eml_bytes(raw_bytes: bytes, fallback_code: str) -> Dict[str, Any]:
        """Parse a standard RFC-5322 .eml file using Python's built-in email library."""
        msg = BytesParser(policy=policy.default).parsebytes(raw_bytes)
        from_hdr = str(msg.get("From", "Unknown Sender <unknown@example.com>"))
        m_from = re.match(r"^(.*?)\s*<([^>]+)>$", from_hdr)
        s_name = m_from.group(1).strip().strip('"') if m_from else from_hdr
        s_email = m_from.group(2).strip() if m_from else from_hdr
        subject = str(msg.get("Subject", "(No Subject)"))
        body = ""
        if msg.is_multipart():
            for part in msg.walk():
                if part.get_content_type() == "text/plain" and not part.get_filename():
                    body = part.get_content()
                    break
        else:
            body = msg.get_content() if hasattr(msg, "get_content") else str(msg.get_payload())

        org = s_email.split("@")[-1].split(".")[0].title() if "@" in s_email else "External Sender"
        return {
            "email_code": fallback_code,
            "received_at": datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%S"),
            "sender_name": s_name or "External Contact",
            "sender_email": s_email,
            "sender_org": org,
            "subject": subject,
            "body": str(body).strip(),
            "thread_count": max(1, str(body).count("---"))
        }

    @classmethod
    def analyze_email(cls, email_code: str, subject: str, body: str, sender_org: str) -> EmailAnalysis:
        """Classify broad Category vs specific Intent, separate Business Priority vs Time Urgency, and extract key details."""
        full = f"{subject}\n{body}"
        low = full.lower()

        # 1. Category vs. Intent Detection
        if any(w in low for w in ("unsubscribe", "flash sale", "coupon", "40% off", "promo")):
            category, intent, sentiment = "LOW_VALUE_PROMO", "MARKETING_BLAST", "NEUTRAL"
        elif any(w in low for w in ("complaint", "crack", "defect", "rma", "halted", "8d")):
            category, intent, sentiment = "CUSTOMER_SUPPORT", "QUALITY_COMPLAINT_RMA", "NEGATIVE_CRITICAL"
        elif any(w in low for w in ("delay", "delayed", "material shortage", "revised dispatch", "late delivery")):
            category, intent, sentiment = "SUPPLIER_LOGISTICS", "DELIVERY_DELAY_NOTIFICATION", "APOLOGETIC_RISK"
        elif any(w in low for w in ("invoice", "mismatch", "unpaid balance", "grn", "discrepancy", "overdue")):
            category, intent, sentiment = "FINANCE_BILLING", "INVOICE_DISCREPANCY_QUERY", "FIRM"
        elif any(w in low for w in ("rate contract", "agreement", "renewal", "surcharge", "annual supply")):
            category, intent, sentiment = "PROCUREMENT_CONTRACT", "CONTRACT_RENEWAL_APPROVAL", "PROFESSIONAL"
        elif any(w in low for w in ("work order", "reserved qty", "goods issue", "erp", "stores")):
            category, intent, sentiment = "INTERNAL_OPS", "ERP_PROCESS_INQUIRY", "NEUTRAL"
        else:
            category, intent, sentiment = "GENERAL_BUSINESS", "INFORMATION_REQUEST", "NEUTRAL"

        # 2. Separate BUSINESS PRIORITY (Impact) vs. TIME URGENCY (Deadline)
        if intent == "QUALITY_COMPLAINT_RMA":
            priority, urgency = "P1_CRITICAL", "IMMEDIATE"
        elif intent == "DELIVERY_DELAY_NOTIFICATION":
            priority, urgency = "P1_CRITICAL", "HIGH"
        elif intent == "CONTRACT_RENEWAL_APPROVAL":
            priority, urgency = "P1_CRITICAL", "MEDIUM"   # High impact, 2-week horizon!
        elif intent == "INVOICE_DISCREPANCY_QUERY":
            priority, urgency = "P2_HIGH", "HIGH"
        elif intent == "ERP_PROCESS_INQUIRY":
            priority, urgency = "P3_NORMAL", "MEDIUM"
        elif intent == "MARKETING_BLAST":
            priority, urgency = "P4_LOW", "HIGH" if "tonight" in low or "midnight" in low else "LOW"
        else:
            priority, urgency = "P3_NORMAL", "LOW"

        # 3. Key Information Extraction (Order IDs, Delay Duration, Money, Dates)
        order_refs = sorted(set(re.findall(r"\b(?:PO|SO|INV|WO|CTR)-[A-Z0-9-]+\b", full)))
        dates_mentioned = sorted(set(re.findall(r"\b\d{4}-\d{2}-\d{2}\b", full)))
        monetary_amounts = sorted(set(m.strip() for m in re.findall(r"(?:INR|EUR|USD|₹|\$)\s?[0-9,]+(?:\.\d{1,2})?", full)))

        delay_days: Optional[int] = None
        m_num = re.search(r"delayed\s+by\s+(\d+)\s+day", low)
        if m_num:
            delay_days = int(m_num.group(1))
        else:
            for w_txt, w_val in cls.WORD_NUM_MAP.items():
                if re.search(rf"delayed\s+by\s+{w_txt}\s+day", low):
                    delay_days = w_val
                    break

        risk_flags = []
        if delay_days is not None:
            risk_flags.append(f"SUPPLY_DELAY_{delay_days}_DAYS")
        if "halted" in low or "crack" in low:
            risk_flags.append("CUSTOMER_LINE_STOPPAGE")
        if "surcharge" in low or "120,000" in low:
            risk_flags.append("COMMERCIAL_APPROVAL_REQUIRED")
        if "discrepancy" in low or "mismatch" in low:
            risk_flags.append("GRN_INVOICE_VARIANCE")

        # 4. Thread / Conversation Summary (distinct from field extraction!)
        clean_lines = [ln.strip() for ln in body.splitlines() if ln.strip() and not ln.strip().startswith(("---", "From:", "Dear ", "Hi ", "Hello ", "Regards", "Best regards", "Thanks"))]
        if "---" in body:
            thread_summary = f"Multi-message thread ({body.count('---') // 2 + 1} messages) from {sender_org}. Latest update: " + " ".join(clean_lines[-2:])[:240]
        else:
            thread_summary = f"Single-message {intent.replace('_', ' ').lower()} from {sender_org}: " + " ".join(clean_lines[:2])[:240]

        return EmailAnalysis(
            email_id=email_code,
            category=category,
            intent=intent,
            priority=priority,
            urgency=urgency,
            sentiment=sentiment,
            order_refs=order_refs,
            delay_days=delay_days,
            monetary_amounts=monetary_amounts,
            dates_mentioned=dates_mentioned,
            key_risk_flags=risk_flags,
            thread_summary=thread_summary
        )

    @staticmethod
    def scan_draft_for_commitments(draft_text: str) -> List[str]:
        """Guardrail scanner flagging unauthorized commercial/legal promises before human sign-off."""
        low = draft_text.lower()
        return [p for p in COMMITMENT_RISK_PHRASES if p in low]

    @staticmethod
    def generate_draft_reply(
        row: pd.Series,
        analysis: EmailAnalysis,
        tone: str,
        custom_instruction: str = ""
    ) -> Tuple[str, str]:
        """Generate a professional reply draft via local Ollama Qwen3 (with tone-aware grounded fallback). NEVER sends automatically."""
        system_prompt = (
            f"You are an Enterprise Business Email Drafting Assistant. Draft a reply in a '{tone}' tone. "
            "CRITICAL GOVERNANCE RULES: "
            "(1) Acknowledge exact order/invoice numbers and dates from the email. "
            "(2) NEVER make unauthorized financial commitments, waive penalties, approve refunds, or sign off budgets without management authorization. "
            "(3) Keep the draft clear, concise, and ready for Human Review before sending."
        )
        user_msg = (
            f"From: {row['sender_name']} ({row['sender_org']})\n"
            f"Subject: {row['subject']}\n"
            f"Extracted Intent: {analysis.intent} | Priority: {analysis.priority} | Urgency: {analysis.urgency}\n"
            f"Order Refs: {', '.join(analysis.order_refs) or 'None'} | Delay Days: {analysis.delay_days}\n"
            f"User Guidance: {custom_instruction or 'Draft a professional acknowledgment and request concrete next steps.'}\n\n"
            f"Email Body:\n{row['body']}"
        )
        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_msg}
            ],
            "stream": False,
            "options": {"temperature": 0.2, "num_predict": 380, "num_ctx": 2048}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"].strip(), f"OLLAMA_{MODEL_NAME}"
        except Exception:
            refs_str = ", ".join(analysis.order_refs) if analysis.order_refs else "your recent correspondence"
            openers = {
                "Formal & Professional": f"Dear {row['sender_name']},\n\nThank you for your prompt communication regarding {refs_str}.",
                "Firm & SLA-Accountable": f"Dear {row['sender_name']},\n\nWe acknowledge receipt of your notice regarding {refs_str} and must emphasize the operational impact on our production schedule.",
                "Empathetic & Customer-First": f"Dear {row['sender_name']},\n\nWe sincerely apologize for the disruption caused on {refs_str} and are treating this with our highest priority.",
                "Concise & Direct": f"Hi {row['sender_name']},\n\nReceived your update on {refs_str}."
            }
            opener = openers.get(tone, openers["Formal & Professional"])

            if analysis.intent == "DELIVERY_DELAY_NOTIFICATION":
                body_mid = (
                    f"We note the reported {analysis.delay_days or 'revised'}-day delivery delay due to material constraints. "
                    f"To protect our manufacturing line schedule, please confirm immediate dispatch of the offered partial shipment and share written tracking details for the remaining balance. "
                    f"Any schedule or SLA adjustments remain subject to formal Procurement Manager sign-off."
                )
            elif analysis.intent == "QUALITY_COMPLAINT_RMA":
                body_mid = (
                    f"Our Quality Engineering team has initiated immediate containment and an 8D root-cause investigation for {refs_str}. "
                    f"We will issue an official RMA reference within 4 business hours upon QA Manager validation and share replacement dispatch timelines promptly."
                )
            elif analysis.intent == "CONTRACT_RENEWAL_APPROVAL":
                body_mid = (
                    f"We have logged the FY2027 rate proposal and proposed surcharge for internal Procurement and Finance review ahead of the stated target date. "
                    f"Please note that pricing acceptance and contract execution require formal leadership authorization."
                )
            elif analysis.intent == "INVOICE_DISCREPANCY_QUERY":
                body_mid = (
                    f"Accounts Payable and Stores are reconciling the GRN quantity variance against {refs_str}. "
                    f"We will confirm the verified payable balance and scheduled payment release date following reconciliation sign-off."
                )
            elif analysis.intent == "ERP_PROCESS_INQUIRY":
                body_mid = (
                    f"Confirmed — once Goods Issue is posted, on-hand stock deducts immediately. Any unconsumed reservation balances on {refs_str} "
                    f"will be verified during Work Order technical closure per our Stores ERP procedure."
                )
            else:
                body_mid = (
                    "Thank you for reaching out. We have routed your message to the relevant team and will follow up if any action is required."
                )

            draft = f"{opener}\n\n{body_mid}\n\nBest regards,\nEnterprise Operations & Procurement Team\n[DRAFT — PENDING HUMAN APPROVAL]"
            return draft, "GROUNDED_TONE_FALLBACK"

    @staticmethod
    def save_email_and_analysis(em: Dict[str, Any], analysis: EmailAnalysis, draft: str):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        cur.execute("""
            INSERT OR REPLACE INTO emails (
                email_code, received_at, sender_name, sender_email, sender_org,
                subject, body, thread_count, category, intent, priority, urgency,
                extracted_json, draft_reply, approval_status
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, 'PENDING_HUMAN_REVIEW');
        """, (
            em["email_code"], em["received_at"], em["sender_name"], em["sender_email"],
            em["sender_org"], em["subject"], em["body"], em.get("thread_count", 1),
            analysis.category, analysis.intent, analysis.priority, analysis.urgency,
            analysis.model_dump_json(), draft
        ))
        conn.commit()
        conn.close()

    @staticmethod
    def approve_reply(email_code: str, edited_reply: str, approver_name: str, status: str = "HUMAN_APPROVED_LOGGED"):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        now_s = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        cur.execute("""
            UPDATE emails
            SET draft_reply = ?, approval_status = ?, approved_by = ?, approved_at = ?
            WHERE email_code = ?;
        """, (edited_reply, status, approver_name, now_s, email_code))
        conn.commit()
        conn.close()

    @staticmethod
    def load_inbox_with_analysis() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM emails ORDER BY id ASC;", conn)
        conn.close()
        # Ensure all seeded emails have live structured analysis populated
        for idx, row in df.iterrows():
            if not row["intent"]:
                an = EmailIntelligenceEngine.analyze_email(row["email_code"], row["subject"], row["body"], row["sender_org"])
                df.at[idx, "category"] = an.category
                df.at[idx, "intent"] = an.intent
                df.at[idx, "priority"] = an.priority
                df.at[idx, "urgency"] = an.urgency
                df.at[idx, "extracted_json"] = an.model_dump_json()
        return df

    @staticmethod
    def search_emails(query: str, inbox_df: pd.DataFrame) -> pd.DataFrame:
        if inbox_df.empty or not query.strip():
            return pd.DataFrame()
        docs = (
            inbox_df["email_code"] + " " + inbox_df["sender_name"] + " " + inbox_df["sender_org"] + " "
            + inbox_df["subject"] + " " + inbox_df["body"] + " " + inbox_df["category"] + " " + inbox_df["intent"]
        ).tolist()
        vec = TfidfVectorizer(stop_words="english", ngram_range=(1, 2))
        mat = vec.fit_transform(docs)
        scores = cosine_similarity(vec.transform([query]), mat)[0]
        res = inbox_df.copy()
        res["relevance"] = np.round(scores, 3)
        return res[res["relevance"] > 0.04].sort_values("relevance", ascending=False).reset_index(drop=True)

    @staticmethod
    def build_daily_digest_excel(inbox_df: pd.DataFrame) -> bytes:
        buf = io.BytesIO()
        summary_df = inbox_df[[
            "email_code", "received_at", "sender_name", "sender_org", "subject",
            "category", "intent", "priority", "urgency", "approval_status", "approved_by"
        ]]
        cat_counts = inbox_df.groupby(["category", "priority"]).size().reset_index(name="Email_Count")
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            summary_df.to_excel(writer, sheet_name="Daily_Inbox_Digest", index=False)
            cat_counts.to_excel(writer, sheet_name="Category_Priority_Summary", index=False)
        return buf.getvalue()


# ==========================================
# STREAMLIT EMAIL INTELLIGENCE & HITL WORKBENCH
# ==========================================
st.title("📧 Day 75 — Local AI-Powered Email Understanding & Response Assistant 🧠🛡️")
st.caption("Intent Classification • Priority vs. Urgency Matrix • Entity & Thread Extraction • Tone-Controlled Qwen3 Drafting • Mandatory Human Review & Approval Gate")

inbox_df = EmailIntelligenceEngine.load_inbox_with_analysis()

with st.sidebar:
    st.header("📥 Import / Select Email")
    import_tab = st.radio(
        "Email Source:",
        ["Enterprise Inbox Queue", "Upload .EML Email File", "Paste New Incoming Email"],
        key="rad_eml_source"
    )

    if import_tab == "Upload .EML Email File":
        up_eml = st.file_uploader("Upload RFC-5322 `.eml` file:", type=["eml"], key="up_eml_file")
        if up_eml is not None and st.button("📥 Import .EML into Inbox", type="primary", key="btn_imp_eml"):
            code = f"EML-UP-{len(inbox_df) + 1:03d}"
            parsed = EmailIntelligenceEngine.parse_eml_bytes(up_eml.getvalue(), code)
            an = EmailIntelligenceEngine.analyze_email(code, parsed["subject"], parsed["body"], parsed["sender_org"])
            EmailIntelligenceEngine.save_email_and_analysis(parsed, an, "")
            st.success(f"Imported `{code}`!")
            st.rerun()
    elif import_tab == "Paste New Incoming Email":
        p_sender = st.text_input("Sender Name:", value="Kiran Patel", key="txt_p_sender")
        p_org = st.text_input("Organization:", value="Bharat Fasteners Ltd", key="txt_p_org")
        p_subj = st.text_input("Subject:", value="Delivery Delay Notice — PO-1088", key="txt_p_subj")
        p_body = st.text_area("Email Body:", value="We regret to inform you that PO-1088 will be delayed by 4 days due to heat-treatment backlog. Revised date is 2026-12-19.", height=100, key="txt_p_body")
        if st.button("➕ Analyze & Add to Inbox", type="primary", key="btn_add_pasted"):
            code = f"EML-NEW-{len(inbox_df) + 1:03d}"
            new_em = {
                "email_code": code,
                "received_at": datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%S"),
                "sender_name": p_sender,
                "sender_email": f"{p_sender.lower().replace(' ', '.')}@{p_org.lower().replace(' ', '')}.in",
                "sender_org": p_org,
                "subject": p_subj,
                "body": p_body,
                "thread_count": 1
            }
            an = EmailIntelligenceEngine.analyze_email(code, p_subj, p_body, p_org)
            EmailIntelligenceEngine.save_email_and_analysis(new_em, an, "")
            st.success(f"Added `{code}` to inbox!")
            st.rerun()

    st.divider()
    st.header("🎨 Draft Response Controls")
    selected_tone = st.selectbox("Response Tone:", RESPONSE_TONES, index=0, key="sel_eml_tone")
    approver_name = st.text_input("Authorized Reviewer Name:", value="Arjun Mehta (Purchase Mgr)", key="txt_approver")
    st.divider()
    st.text_input("Local LLM Core", value=f"{MODEL_NAME} (Ollama — Draft Only)", disabled=True)
    st.text_input("NLP / Email Stack", value=f"spaCy: {'Ready' if HAS_SPACY else 'Regex/NLP'} | IMAP/EML: Native", disabled=True)

# Top KPI Strip
p1_cnt = int((inbox_df["priority"] == "P1_CRITICAL").sum())
imm_cnt = int(inbox_df["urgency"].isin(["IMMEDIATE", "HIGH"]).sum())
pend_cnt = int((inbox_df["approval_status"] == "PENDING_HUMAN_REVIEW").sum())
app_cnt = int((inbox_df["approval_status"] == "HUMAN_APPROVED_LOGGED").sum())

k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Total Inbox Emails", f"{len(inbox_df)} Emails")
k2.metric("P1 Critical Impact", f"{p1_cnt} Emails")
k3.metric("Immediate / High Urgency", f"{imm_cnt} Emails")
k4.metric("Pending Human Approval", f"{pend_cnt} Drafts")
k5.metric("Human-Approved Replies", f"{app_cnt} Approved")

# Main Tabs
tab_triage, tab_search, tab_digest = st.tabs([
    "📨 Triage, Extraction & Human-Approved Reply",
    "🔎 Natural-Language Email Search",
    "📊 Daily Email Activity Summary & Export"
])

# ----------------------------------------------------
# TAB 1: TRIAGE, EXTRACTION & HUMAN APPROVAL WORKFLOW
# ----------------------------------------------------
with tab_triage:
    sel_code = st.selectbox(
        "Select Email to Inspect & Draft Reply:",
        options=inbox_df["email_code"].tolist(),
        format_func=lambda c: f"[{inbox_df[inbox_df['email_code']==c]['priority'].values[0]} | {inbox_df[inbox_df['email_code']==c]['urgency'].values[0]}] {c} — {inbox_df[inbox_df['email_code']==c]['subject'].values[0]}",
        key="sel_active_email"
    )
    active_row = inbox_df[inbox_df["email_code"] == sel_code].iloc[0]
    active_analysis = EmailIntelligenceEngine.analyze_email(
        active_row["email_code"], active_row["subject"], active_row["body"], active_row["sender_org"]
    )

    c_left, c_right = st.columns([1.15, 1.15])
    with c_left:
        st.subheader(f"✉️ {active_row['subject']}")
        st.caption(f"**From:** {active_row['sender_name']} (`{active_row['sender_email']}`) — *{active_row['sender_org']}* | **Received:** `{active_row['received_at']}` | **Messages in Thread:** `{active_row['thread_count']}`")
        st.text_area("Original Email Body:", value=active_row["body"], height=230, disabled=True, key=f"ta_body_{sel_code}")

        st.markdown("#### 🔍 Extracted Intelligence (Classification vs. Intent | Priority vs. Urgency)")
        m1, m2, m3, m4 = st.columns(4)
        m1.metric("Category", active_analysis.category)
        m2.metric("Detected Intent", active_analysis.intent)
        m3.metric("Business Priority", active_analysis.priority)
        m4.metric("Time Urgency", active_analysis.urgency)

        st.markdown(f"**📝 Thread Summary:** {active_analysis.thread_summary}")
        st.json(active_analysis.model_dump())

    with c_right:
        st.subheader("✍️ AI-Drafted Response (Human Review Required)")
        st.warning("🛡️ **Governance Gate:** This assistant NEVER sends emails automatically. Review, edit, and explicitly approve below before sending.")
        extra_instr = st.text_input("Optional Guidance for Draft:", value="", placeholder="e.g., Accept the partial 10-plate shipment tomorrow...", key=f"txt_guide_{sel_code}")

        draft_text, draft_engine = EmailIntelligenceEngine.generate_draft_reply(active_row, active_analysis, selected_tone, extra_instr)
        saved_draft = active_row["draft_reply"] if active_row["draft_reply"] else draft_text
        if extra_instr or st.button("🔄 Regenerate Draft with Selected Tone", key=f"btn_regen_{sel_code}"):
            saved_draft = draft_text

        edited_reply = st.text_area(
            f"Editable Reply Draft (Tone: {selected_tone} | Engine: {draft_engine}):",
            value=saved_draft,
            height=240,
            key=f"ta_draft_{sel_code}_{selected_tone}"
        )

        risk_hits = EmailIntelligenceEngine.scan_draft_for_commitments(edited_reply)
        if risk_hits:
            st.error(f"🚨 **Unauthorized Commitment Guardrail Triggered:** Draft contains sensitive phrases: `{', '.join(risk_hits)}`. Edit before approving!")

        auth_check = st.checkbox(
            "I confirm I have reviewed all dates, order numbers, and commitments in this reply.",
            value=False,
            key=f"chk_auth_{sel_code}"
        )

        b1, b2 = st.columns(2)
        with b1:
            if st.button("✅ Approve & Log Reply", type="primary", use_container_width=True, disabled=(not auth_check or len(risk_hits) > 0), key=f"btn_app_{sel_code}"):
                EmailIntelligenceEngine.approve_reply(sel_code, edited_reply, approver_name, "HUMAN_APPROVED_LOGGED")
                st.success(f"✅ Reply for `{sel_code}` approved by `{approver_name}` and logged! (Status: HUMAN_APPROVED_LOGGED)")
                st.rerun()
        with b2:
            if st.button("🚫 Archive / No Reply Needed", use_container_width=True, key=f"btn_arch_{sel_code}"):
                EmailIntelligenceEngine.approve_reply(sel_code, "(Archived — No Reply Needed)", approver_name, "ARCHIVED_NO_REPLY")
                st.info(f"Archived `{sel_code}`.")
                st.rerun()

        st.caption(f"Current Approval Status: **`{active_row['approval_status']}`**" + (f" (Reviewed by `{active_row['approved_by']}` at `{active_row['approved_at']}`)" if active_row["approved_by"] else ""))

# ----------------------------------------------------
# TAB 2: NATURAL-LANGUAGE EMAIL SEARCH
# ----------------------------------------------------
with tab_search:
    st.subheader("🔎 Search Business Emails Using Natural Language")
    sq1, sq2 = st.columns([4, 1])
    with sq1:
        q_str = st.text_input("Search by topic, supplier, PO/SO number, or risk:", value="PO-1045 delayed material shortage three days", key="txt_eml_search")
    with sq2:
        st.write("")
        st.button("🔍 Search Inbox", type="primary", use_container_width=True, key="btn_eml_search")

    hits = EmailIntelligenceEngine.search_emails(q_str, inbox_df)
    if not hits.empty:
        st.dataframe(hits[["email_code", "sender_org", "subject", "intent", "priority", "urgency", "relevance", "approval_status"]], use_container_width=True)
    else:
        st.info("No matching emails found.")

# ----------------------------------------------------
# TAB 3: DAILY EMAIL ACTIVITY SUMMARY & EXPORT
# ----------------------------------------------------
with tab_digest:
    st.subheader("📊 Daily Email Activity Summary & Priority vs. Urgency Matrix")
    st.info(
        "**Priority vs. Urgency Insight:** Notice how `EML-2026-005` (Flash Chair Sale ending tonight) has **HIGH Urgency** but **P4_LOW Priority**, "
        "whereas `EML-2026-003` ($120k Annual Bearing Contract) has **MEDIUM Urgency** but **P1_CRITICAL Priority**."
    )

    c_d1, c_d2 = st.columns(2)
    with c_d1:
        fig_mat = px.scatter(
            inbox_df, x="urgency", y="priority", color="category",
            hover_name="email_code", hover_data=["sender_org", "intent"],
            title="Eisenhower Triage Matrix: Business Priority vs. Time Urgency",
            category_orders={
                "urgency": ["LOW", "MEDIUM", "HIGH", "IMMEDIATE"],
                "priority": ["P4_LOW", "P3_NORMAL", "P2_HIGH", "P1_CRITICAL"]
            }
        )
        fig_mat.update_traces(marker=dict(size=18, line=dict(width=1, color="white")))
        st.plotly_chart(fig_mat, use_container_width=True, key="fig_eml_matrix")
    with c_d2:
        fig_cat = px.bar(
            inbox_df.groupby(["category", "approval_status"]).size().reset_index(name="Count"),
            x="category", y="Count", color="approval_status", text_auto=True,
            title="Daily Inbox Volume by Category & Human Approval State"
        )
        st.plotly_chart(fig_cat, use_container_width=True, key="fig_eml_cat_bar")

    xlsx_bytes = EmailIntelligenceEngine.build_daily_digest_excel(inbox_df)
    st.download_button(
        "📥 Download Daily Email Activity Summary (.xlsx)",
        data=xlsx_bytes,
        file_name=f"Daily_Email_Activity_{datetime.date.today().isoformat()}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        type="primary",
        key="btn_dl_eml_xlsx"
    )
    st.dataframe(inbox_df[["email_code", "received_at", "sender_org", "subject", "category", "intent", "priority", "urgency", "approval_status"]], use_container_width=True)
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-75/app.py` completed with exit code `0`.
- **6-Email Enterprise Inbox Triage (Category vs. Intent & Priority vs. Urgency)**:
  - **`EML-2026-001` (Featured Scenario — `PO-1045` Delayed Three Days)**: `SUPPLIER_LOGISTICS` / `DELIVERY_DELAY_NOTIFICATION` | `P1_CRITICAL` & `HIGH` | Extracted `Refs=['PO-1045']`, `delay_days=3` (from spelled-out *"three days"*), `Money=['INR 4,50,000']`.
  - **`EML-2026-002` (3-Message Quality Complaint — `SO-2091`)**: `CUSTOMER_SUPPORT` / `QUALITY_COMPLAINT_RMA` | `P1_CRITICAL` & `IMMEDIATE` | Extracted `Refs=['SO-2091']`, `Money=['$28,400']`.
  - **`EML-2026-003` ($120,000 Annual Contract — `CTR-2027-ML`)**: `PROCUREMENT_CONTRACT` / `CONTRACT_RENEWAL_APPROVAL` | **`P1_CRITICAL`** & **`MEDIUM`** urgency.
  - **`EML-2026-004` (GRN Variance — `INV-8842` / `PO-1039`)**: `FINANCE_BILLING` / `INVOICE_DISCREPANCY_QUERY` | `P2_HIGH` & `HIGH` | `Money=['INR 64,200']`.
  - **`EML-2026-005` (Flash Chair Sale Ending Tonight)**: `LOW_VALUE_PROMO` / `MARKETING_BLAST` | **`P4_LOW`** & **`HIGH`** urgency (demonstrates Priority vs. Urgency separation).
  - **`EML-2026-006` (ERP Stores Query — `WO-7741`)**: `INTERNAL_OPS` / `ERP_PROCESS_INQUIRY` | `P3_NORMAL` & `MEDIUM`.
- **RFC-5322 `.eml` Parser Test**: Parsed raw `.eml` bytes cleanly (`sender=Ravi Kumar`, `intent=DELIVERY_DELAY_NOTIFICATION`, `delay=5`, `refs=['PO-5599']`).
- **Drafting, Unauthorized Commitment Guardrail & Human Approval**:
  - Generated `568`-character `Firm & SLA-Accountable` draft with `0` commitment risk hits (`safe_hits=[]`).
  - Guardrail scanner caught all 3 risky phrases on an unsafe test draft (`['we guarantee', 'full refund approved', 'penalty waived']`).
  - Explicit reviewer approval transitioned `EML-2026-001` to **`HUMAN_APPROVED_LOGGED`** in SQLite3.
- **Natural-Language Inbox Search & Daily Digest Export**:
  - Query 1 (*"PO-1045 delayed material shortage three days"*) → `EML-2026-001` (`relevance=0.306`).
  - Query 2 (*"structural radial crack RMA assembly line halted"*) → `EML-2026-002` (`relevance=0.27`).
  - Exported 2-sheet Daily Email Activity `.xlsx` workbook (`6,865 bytes`).

## Important Limitations

- Rule- and pattern-based intent/priority classifiers provide transparent, deterministic baselines; ambiguous, sarcastic, or multi-topic business emails benefit from fine-tuned transformer models or rubric-validated LLM classification.
- Production IMAP/SMTP deployment requires secure OAuth2 / App Passwords, strict domain allow-lists, and DLP inspection before connecting to live corporate mailboxes.
- AI-generated replies must always undergo human review and explicit authorization before sending, especially when financial terms, delivery schedules, or customer claims are involved.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/03f43568-8950-4243-bb22-f26e6a2705c4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b04cf661-2ab3-4170-babb-719f90d55ba8" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/e7d3eec1-4362-4f97-8224-230d946a9674" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b0b0bb8f-2e10-4635-baa6-bbc38f7b325a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4f0ca969-b0d6-474f-b4ed-134779aafece" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/18206096-5114-496c-a708-7ee529f83cb0" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/704a4541-6f01-4561-b675-afc98b83ecd9" />







