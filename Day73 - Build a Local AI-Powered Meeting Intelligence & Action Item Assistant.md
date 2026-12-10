# 🚀 Day 73 — Build a Local AI-Powered Meeting Intelligence & Action Item Assistant 🎙️📋✅

## Objective

Build an autonomous, 100% offline Meeting Intelligence & Action Item Assistant powered by Python, Faster-Whisper, FFmpeg, Scikit-learn acoustic speaker clustering (with `pyannote.audio` readiness), SQLite3, Plotly, Python-Docx, ReportLab / Pure-Python PDF 1.4, OpenPyXL, Streamlit, and local Ollama (`Qwen3`). Transforming unstructured recorded meetings and project reviews into structured, auditable business intelligence, the system converts audio into speaker-attributed transcripts, segments discussions by agenda topic, extracts formal decisions, action items, explicit owners, deadlines, and unresolved questions **without ever inventing unassigned owners or missing dates**, generates both executive summaries and formal Minutes of Meeting (MoM), supports cross-meeting semantic search, tracks human-validated task completion in SQLite3, and exports reports to **PDF, Word (`.docx`), and Excel (`.xlsx`)**.

## Technologies Used

- Python
- Streamlit (4-Tab Meeting Intelligence Workbench: Summary/Decisions/MoM, Action Validation Tracker, Diarized Transcript & Speaker Analytics, Cross-Meeting Search & Multi-Format Export)
- Faster-Whisper (Local CPU `int8` Speech-to-Text Transcription)
- FFmpeg (`16kHz` Mono WAV Audio Extraction from `.mp3`, `.wav`, `.m4a`, `.mp4`, `.ogg`)
- Scikit-learn (`AgglomerativeClustering` Spectral Acoustic Speaker Diarization Fallback + `TfidfVectorizer` Cross-Meeting Semantic Search) & `pyannote.audio` Readiness Hook
- Ollama – `Qwen3` (Grounded Executive Meeting Summarization)
- SQLite3 (`meeting_intelligence.db` — Persistent Meeting Archive & Follow-Up Action Tracker)
- Python-Docx, ReportLab / Pure-Python PDF 1.4 & OpenPyXL (Multi-Format PDF, Word & Excel Report Generation)
- Pandas, NumPy, Plotly Express & Pydantic (Speaker Participation Analytics & Typed Schemas)

## Work Completed

1. **Multi-Mode Meeting Input (Demo + Real Audio Upload + Pasted Transcript)**
   - **Built-in 45-Minute Project Review Demo (`MTG-2026-Q4-01`)**: Realistic 4-speaker meeting (*Arjun*, *Priya*, *Vikram*, *Ananya*) covering H13 mould steel heat-treatment vendor transition, ERP schema freeze, CNC-04 vibration sensors, customer delivery risk deck, and warehouse barcode scanner spares—explicitly engineered to verify every ownership and deadline edge case.
   - **Real Recording Upload Pipeline**: Extracts `16kHz` mono WAV via FFmpeg, transcribes via `Faster-Whisper`, and assigns speaker IDs via acoustic feature clustering (`RMS energy`, `Zero-Crossing Rate`, `Spectral Centroid`) for human validation.
   - **Pasted Transcript Mode**: Parses `[MM:SS] Speaker: Text` notes cleanly into structured utterances.

2. **Strict Non-Invention Extraction (Decisions vs. Action Items vs. Open Questions)**
   - Separates **Decisions** (`DEC-01..N`), **Action Items** (`ACT-01..N`), and **Unresolved Questions** (`Q-01..N`) with verbatim `[MM:SS]` evidence quotes.
   - Enforces **Zero-Hallucination Ownership & Deadline Rules**:
     - Assigns an owner *only* on explicit direct address (`"Priya, please..."`) or identified first-person commitment (`"I will..."`). Indefinite phrasing (`"someone needs to..."`, `"we still need to..."`) strictly emits **`UNASSIGNED (Needs Validation)`**.
     - Captures a deadline *only* when explicitly spoken; otherwise strictly emits **`NOT_SPECIFIED`**.
     - Flags any task missing an explicit owner or deadline as `NEEDS_VALIDATION` for human PM confirmation in the persistent SQLite3 Action Item Tracker.

3. **Executive Summary vs. Formal MoM, Cross-Meeting Search & 3-Format Export**
   - Produces both a concise grounded **Executive Summary** (`Qwen3` + deterministic fallback) and an auditable **Minutes of Meeting (MoM)** document.
   - Seeds 2 historical meetings (`MTG-2026-NOV-18`, `MTG-2026-DEC-02`) in `meeting_intelligence.db` for immediate **Cross-Meeting Natural-Language Search**.
   - Exports ready-to-share **PDF (`.pdf`)**, **Word (`.docx`)**, and **Multi-Sheet Excel (`.xlsx`)** reports in one click.

## Workflow

Meeting Recording / Transcript → FFmpeg `16kHz` WAV Audio Extraction → Faster-Whisper Speech-to-Text → Speaker Diarization (`SPEAKER_01..N`) & Topic Segmentation → Strict Non-Invention Extraction (Decisions, Action Items with Explicit Owners/Deadlines or `UNASSIGNED`/`NOT_SPECIFIED`, Pending Questions) → Local `Qwen3` Executive Summary & Formal Minutes of Meeting (MoM) → Human Owner/Deadline Validation & Follow-Up Tracker (SQLite3) → Cross-Meeting Semantic Search & PDF / DOCX / XLSX Export

## File Contents

### `requirements.txt`
```text
streamlit
faster-whisper
pandas
numpy
scikit-learn
plotly
requests
pydantic
openpyxl
python-docx
reportlab
```

### `app.py`
```python
import io
import os
import re
import json
import wave
import shutil
import sqlite3
import tempfile
import datetime
import subprocess
import requests
import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.cluster import AgglomerativeClustering

# Optional Speech, Diarization & Document Export Libraries (graceful offline support)
try:
    from faster_whisper import WhisperModel
    HAS_WHISPER = True
except ImportError:
    HAS_WHISPER = False

try:
    from pyannote.audio import Pipeline as PyannotePipeline
    HAS_PYANNOTE = True
except ImportError:
    HAS_PYANNOTE = False

try:
    from docx import Document as DocxDocument
    HAS_DOCX = True
except ImportError:
    HAS_DOCX = False

try:
    from reportlab.lib.pagesizes import letter
    from reportlab.pdfgen import canvas as rl_canvas
    HAS_REPORTLAB = True
except ImportError:
    HAS_REPORTLAB = False

FFMPEG_BIN = shutil.which("ffmpeg")
HAS_FFMPEG = FFMPEG_BIN is not None

# ==========================================
# CONFIGURATION
# ==========================================
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "meeting_intelligence.db"

st.set_page_config(
    page_title="Day 73 - Meeting Intelligence & Action Item Assistant",
    page_icon="🎙️",
    layout="wide"
)

# ==========================================
# PYDANTIC STRUCTURED MEETING SCHEMAS
# ==========================================
class Utterance(BaseModel):
    start_sec: float
    end_sec: float
    timestamp_str: str
    speaker_id: str
    speaker_name: str
    topic: str
    text: str


class DecisionItem(BaseModel):
    decision_id: str
    decision_text: str
    proposed_by: str
    timestamp_str: str
    evidence_quote: str


class ActionItem(BaseModel):
    action_id: str
    task: str
    owner: str  # Explicit name OR "UNASSIGNED (Needs Validation)"
    deadline: str  # Explicit date/day OR "NOT_SPECIFIED"
    priority: str
    validation_status: str  # EXPLICIT_VERIFIED or NEEDS_VALIDATION
    tracking_status: str = "OPEN"
    timestamp_str: str
    evidence_quote: str


class PendingQuestion(BaseModel):
    question_id: str
    question_text: str
    raised_by: str
    timestamp_str: str


def fmt_ts(sec: float) -> str:
    s = max(0, int(round(sec)))
    return f"{s // 60:02d}:{s % 60:02d}"


# ==========================================
# BUILT-IN REALISTIC ENTERPRISE MEETING SCENARIO
# ==========================================
DEMO_MEETING_META = {
    "meeting_code": "MTG-2026-Q4-01",
    "title": "Q4 Mould-Base ERP & CNC Line-2 Expansion Review",
    "date": "2026-12-10",
    "duration_min": 45.0,
    "participants": ["Arjun (Project Manager)", "Priya (Procurement Lead)", "Vikram (Plant Maintenance)", "Ananya (ERP & Quality Lead)"]
}

DEMO_UTTERANCES: List[Dict[str, Any]] = [
    {"start": 0, "end": 180, "sid": "SPEAKER_01", "name": "Arjun", "topic": "Opening & Q4 Milestone Status",
     "text": "Good morning team. Let's review our Q4 Mould-Base ERP rollout and CNC Line-2 readiness. Overall schedule is tracking 88 percent complete, but we have two supplier bottlenecks to resolve today."},
    {"start": 180, "end": 420, "sid": "SPEAKER_02", "name": "Priya", "topic": "Heat-Treatment Vendor & Contract",
     "text": "On H13 mould steel heat-treatment, our legacy supplier missed two consecutive deliveries. Deccan Metallurgy passed our trial hardness test at 52 HRC with a 5-day shorter lead time."},
    {"start": 420, "end": 620, "sid": "SPEAKER_01", "name": "Arjun", "topic": "Heat-Treatment Vendor & Contract",
     "text": "Agreed. We have a formal decision: approved switching H13 steel heat-treatment orders to Deccan Metallurgy effective next batch. Priya, please finalize and sign the Deccan Metallurgy rate contract by Friday, Dec 18."},
    {"start": 620, "end": 880, "sid": "SPEAKER_02", "name": "Priya", "topic": "Heat-Treatment Vendor & Contract",
     "text": "Confirmed, I will finalize the Deccan Metallurgy rate contract by Friday, Dec 18 and upload it into the ERP vendor master."},
    {"start": 880, "end": 1160, "sid": "SPEAKER_04", "name": "Ananya", "topic": "ERP Inventory & Schema Freeze",
     "text": "For ERP go-live stability, we agreed to freeze all ERP database schema changes until Dec 20 so Stores and Production can complete end-to-end Work Order goods-issue testing cleanly."},
    {"start": 1160, "end": 1390, "sid": "SPEAKER_04", "name": "Ananya", "topic": "ERP Inventory & Schema Freeze",
     "text": "I will publish the updated SOP-PROC-001 ERP stock reservation guide by Wednesday, Dec 16 for all shop-floor supervisors."},
    {"start": 1390, "end": 1680, "sid": "SPEAKER_03", "name": "Vikram", "topic": "CNC-04 Reliability & Vibration Sensors",
     "text": "On CNC Mill 04, we saw a coolant intake blockage and elevated spindle vibration last week. Installing continuous triaxial vibration and coolant pressure sensors costs $18,500 across Line 2."},
    {"start": 1680, "end": 1920, "sid": "SPEAKER_01", "name": "Arjun", "topic": "CNC-04 Reliability & Vibration Sensors",
     "text": "Approved the $18,500 budget for CNC-04 and Line-2 spindle vibration sensors. Vikram, please inspect the CNC-04 coolant intake strainer assembly and check spare ceramic bearing lead times with Nippon."},
    {"start": 1920, "end": 2120, "sid": "SPEAKER_03", "name": "Vikram", "topic": "CNC-04 Reliability & Vibration Sensors",
     "text": "Got it, I will inspect the coolant strainer and confirm Nippon spare bearing lead times. One open question: does Finance require CFO sign-off if Q1 sensor retrofits across Plant 2 exceed $25,000?"},
    {"start": 2120, "end": 2360, "sid": "SPEAKER_01", "name": "Arjun", "topic": "Customer Risk Deck & Store Spares",
     "text": "Good catch, let's keep that CFO threshold question open until Finance joins next week. Also, someone needs to update the customer delivery risk slide deck before Monday, Dec 21."},
    {"start": 2360, "end": 2560, "sid": "SPEAKER_04", "name": "Ananya", "topic": "Customer Risk Deck & Store Spares",
     "text": "Also we still need to audit warehouse barcode scanner battery spares before the new shift starts. And another pending question: will Hyderabad Plant Shift 2 adopt automated barcode scanning in January or February?"},
    {"start": 2560, "end": 2700, "sid": "SPEAKER_01", "name": "Arjun", "topic": "Closing & Next Steps",
     "text": "Let's log both open questions and review validated task owners in our Monday standup. Thanks everyone."}
]


# ==========================================
# SQLITE3 MEETING HISTORY & TASK TRACKER DB
# ==========================================
def init_meeting_db():
    """Initialize SQLite3 meeting archive, utterances, decisions, and persistent action-item tracker."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS meetings (
        meeting_id INTEGER PRIMARY KEY AUTOINCREMENT,
        meeting_code VARCHAR(50) UNIQUE NOT NULL,
        title VARCHAR(180) NOT NULL,
        meeting_date DATE NOT NULL,
        duration_min REAL NOT NULL,
        speaker_count INT NOT NULL,
        decision_count INT NOT NULL,
        action_count INT NOT NULL,
        summary_text TEXT NOT NULL,
        transcript_text TEXT NOT NULL
    );
    """)

    cur.execute("""
    CREATE TABLE IF NOT EXISTS action_items (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        meeting_code VARCHAR(50) NOT NULL,
        action_id VARCHAR(20) NOT NULL,
        task TEXT NOT NULL,
        owner VARCHAR(80) NOT NULL,
        deadline VARCHAR(60) NOT NULL,
        priority VARCHAR(20) NOT NULL,
        validation_status VARCHAR(30) NOT NULL,
        tracking_status VARCHAR(25) NOT NULL DEFAULT 'OPEN',
        timestamp_str VARCHAR(15) NOT NULL,
        evidence_quote TEXT NOT NULL
    );
    """)

    # Seed 2 prior historical meetings so cross-meeting search works immediately on launch
    cur.execute("SELECT COUNT(*) FROM meetings;")
    if cur.fetchone()[0] == 0:
        past_meetings = [
            (
                "MTG-2026-NOV-18",
                "Hyderabad Plant Stores Inventory & Goods Issue Sync",
                "2026-11-18",
                35.0,
                3,
                2,
                2,
                "Aligned Stores and Production on real-time Work Order reservation vs. Goods Issue stock deduction rules. Approved automated barcode scanning pilot for Shift 1.",
                "[02:10] Ravi: Once stores issues raw titanium against a Work Order and saves the Goods Issue record, ERP stock subtracts immediately. [14:30] Ananya: Decision approved to start Shift 1 barcode scanning pilot on Dec 1."
            ),
            (
                "MTG-2026-DEC-02",
                "Supplier Quality Audit & Deccan Titanium Delay Escalation",
                "2026-12-02",
                40.0,
                4,
                2,
                2,
                "Reviewed 9-day delivery delay on PO-HYD-801 for aerospace titanium rods. Approved dual-sourcing evaluation and expedited air-freight clause for critical mould-base orders.",
                "[08:45] Priya: Deccan Titanium shipment PO-HYD-801 is delayed by 9 days due to customs clearance. [21:15] Arjun: Decision approved to qualify a secondary backup vendor before Q1."
            )
        ]
        for pm in past_meetings:
            cur.execute("INSERT INTO meetings (meeting_code, title, meeting_date, duration_min, speaker_count, decision_count, action_count, summary_text, transcript_text) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?);", pm)

        seed_actions = [
            ("MTG-2026-NOV-18", "ACT-01", "Configure Work Order Goods Issue barcode scanner templates for Shift 1", "Ananya", "2026-12-01", "HIGH", "EXPLICIT_VERIFIED", "COMPLETED", "15:10", "Ananya will configure Shift 1 barcode templates by Dec 1."),
            ("MTG-2026-DEC-02", "ACT-01", "Issue formal SLA delay notice to Deccan Titanium on PO-HYD-801", "Priya", "2026-12-05", "HIGH", "EXPLICIT_VERIFIED", "COMPLETED", "24:00", "Priya to issue formal SLA delay notice by Dec 5."),
            ("MTG-2026-DEC-02", "ACT-02", "Shortlist two backup titanium rod suppliers for Hyderabad Plant", "Priya", "NOT_SPECIFIED", "MEDIUM", "NEEDS_VALIDATION", "IN_PROGRESS", "29:40", "Priya will shortlist backup titanium suppliers (no due date stated).")
        ]
        for sa in seed_actions:
            cur.execute("INSERT INTO action_items (meeting_code, action_id, task, owner, deadline, priority, validation_status, tracking_status, timestamp_str, evidence_quote) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", sa)
        conn.commit()
    conn.close()


init_meeting_db()


# ==========================================
# MEETING INTELLIGENCE & DIARIZATION ENGINE
# ==========================================
class MeetingIntelligenceEngine:
    """Audio STT (Faster-Whisper), speaker diarization, strict non-inventing extraction, MoM generation, search & exports."""

    @staticmethod
    def transcribe_and_diarize_audio(audio_path: str, n_speakers: int = 3, whisper_size: str = "tiny") -> Tuple[List[Utterance], str]:
        """Convert recording to 16kHz WAV via FFmpeg, transcribe with Faster-Whisper, and run acoustic speaker clustering."""
        if not HAS_FFMPEG:
            return [], "FFmpeg not installed — cannot extract audio."
        if not HAS_WHISPER:
            return [], "faster-whisper not installed."

        wav_path = audio_path + ".16k.wav"
        try:
            proc = subprocess.run(
                [FFMPEG_BIN, "-y", "-i", audio_path, "-vn", "-acodec", "pcm_s16le", "-ar", "16000", "-ac", "1", wav_path],
                stdout=subprocess.DEVNULL, stderr=subprocess.PIPE, timeout=90
            )
            if proc.returncode != 0 or not os.path.exists(wav_path) or os.path.getsize(wav_path) < 1000:
                return [], "Could not decode valid audio stream from uploaded recording."

            model = WhisperModel(whisper_size, device="cpu", compute_type="int8")
            segs_iter, info = model.transcribe(wav_path, beam_size=1)
            raw_segs = [(round(s.start, 2), round(s.end, 2), s.text.strip()) for s in segs_iter if s.text.strip()]
            if not raw_segs:
                return [], "No speech recognized in uploaded audio."

            # Acoustic feature-based Speaker Diarization (spectral centroid + RMS energy + zero-crossing clustering)
            with wave.open(wav_path, "rb") as wf:
                sr = wf.getframerate()
                pcm = np.frombuffer(wf.readframes(wf.getnframes()), dtype=np.int16).astype(np.float32) / 32768.0

            feats = []
            for st_s, en_s, _ in raw_segs:
                chunk = pcm[int(st_s * sr):max(int(en_s * sr), int(st_s * sr) + 160)]
                if len(chunk) < 160:
                    feats.append([0.0, 0.0, 0.0])
                    continue
                rms = float(np.sqrt(np.mean(chunk ** 2)))
                zcr = float(np.mean(np.abs(np.diff(np.sign(chunk)))) / 2.0)
                spec = np.abs(np.fft.rfft(chunk))
                freqs = np.fft.rfftfreq(len(chunk), d=1.0 / sr)
                centroid = float(np.sum(freqs * spec) / max(np.sum(spec), 1e-6)) / 4000.0
                feats.append([rms, zcr, centroid])

            if len(raw_segs) >= max(2, n_speakers):
                k = min(n_speakers, len(raw_segs))
                labels = AgglomerativeClustering(n_clusters=k).fit_predict(np.array(feats))
            else:
                labels = [0] * len(raw_segs)

            utterances: List[Utterance] = []
            for idx, (st_s, en_s, txt) in enumerate(raw_segs):
                sid = f"SPEAKER_{labels[idx] + 1:02d}"
                utterances.append(Utterance(
                    start_sec=st_s,
                    end_sec=en_s,
                    timestamp_str=fmt_ts(st_s),
                    speaker_id=sid,
                    speaker_name=sid,
                    topic=f"Segment {(idx // 3) + 1}",
                    text=txt
                ))

            if os.path.exists(wav_path):
                os.remove(wav_path)
            diar_note = "Pyannote/Acoustic Clustering" if HAS_PYANNOTE else "Acoustic Spectral Clustering (Fallback)"
            return utterances, f"Transcribed {len(utterances)} segments via Faster-Whisper ({info.language}) + {diar_note}."
        except Exception as exc:
            if os.path.exists(wav_path):
                os.remove(wav_path)
            return [], f"Audio processing error: {str(exc)[:140]}"

    @staticmethod
    def parse_pasted_transcript(raw_text: str) -> List[Utterance]:
        """Parse pasted lines like '[05:10] Priya: We will complete...' or 'Priya: ...' into Utterance objects."""
        utterances: List[Utterance] = []
        sec_cursor = 0.0
        for line in raw_text.splitlines():
            ln = line.strip()
            if not ln:
                continue
            m = re.match(r"^(?:\[(\d{1,2}:\d{2})\]\s*)?([A-Za-z0-9_ .-]{2,30}):\s*(.+)$", ln)
            if m:
                ts_raw, spk, txt = m.group(1), m.group(2).strip(), m.group(3).strip()
                if ts_raw:
                    mm, ss = map(int, ts_raw.split(":"))
                    sec_cursor = mm * 60 + ss
                utterances.append(Utterance(
                    start_sec=sec_cursor,
                    end_sec=sec_cursor + 30.0,
                    timestamp_str=fmt_ts(sec_cursor),
                    speaker_id=spk.upper().replace(" ", "_"),
                    speaker_name=spk,
                    topic="Discussion",
                    text=txt
                ))
                sec_cursor += 30.0
            else:
                utterances.append(Utterance(
                    start_sec=sec_cursor,
                    end_sec=sec_cursor + 30.0,
                    timestamp_str=fmt_ts(sec_cursor),
                    speaker_id="SPEAKER_01",
                    speaker_name="Unidentified Speaker",
                    topic="Discussion",
                    text=ln
                ))
                sec_cursor += 30.0
        return utterances

    @staticmethod
    def _extract_explicit_deadline(text: str) -> str:
        """Return explicitly mentioned deadline phrase ONLY — never invents or guesses a date."""
        patterns = [
            r"\b(?:by|before|on|until)\s+((?:Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday),?\s+(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{1,2})\b",
            r"\b(?:by|before|on|until)\s+((?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{1,2}(?:\s+EOD)?)\b",
            r"\b(?:by|before)\s+(Monday|Tuesday|Wednesday|Thursday|Friday|tomorrow|EOD|end of week|next week)\b",
        ]
        for pat in patterns:
            m = re.search(pat, text, flags=re.IGNORECASE)
            if m:
                return m.group(1).strip()
        return "NOT_SPECIFIED"

    @staticmethod
    def _extract_explicit_owner(sentence: str, speaker_name: str, known_names: List[str]) -> str:
        """Return explicitly named task owner ONLY — strictly returns UNASSIGNED when no person is named."""
        low = sentence.lower()
        # Explicit unassigned / indefinite phrasing must NEVER invent an owner
        if any(indef in low for indef in ("someone needs to", "somebody needs to", "we still need to", "someone should", "need someone to")):
            return "UNASSIGNED (Needs Validation)"

        # Direct address: "Priya, please ..." or "Vikram, please ..."
        for name in known_names:
            first = name.split()[0]
            if re.search(rf"\b{re.escape(first)}\s*,\s*(?:please|can you|to|will)\b", sentence, flags=re.IGNORECASE):
                return first
            if re.search(rf"\b{re.escape(first)}\s+(?:will|to|should)\s+", sentence, flags=re.IGNORECASE):
                return first

        # First-person explicit commitment ("I will ...", "I'll ...") -> current identified speaker
        if re.search(r"\b(?:i will|i'll)\s+", low) and speaker_name and not speaker_name.startswith("SPEAKER_") and speaker_name != "Unidentified Speaker":
            return speaker_name.split()[0]

        return "UNASSIGNED (Needs Validation)"

    @classmethod
    def extract_structured_intelligence(cls, utterances: List[Utterance]) -> Dict[str, Any]:
        """Extract decisions, action items (strict non-invention of owners/deadlines), pending questions, and speaker stats."""
        known_names = sorted(set(u.speaker_name for u in utterances if not u.speaker_name.startswith("SPEAKER_")))

        decisions: List[DecisionItem] = []
        actions: List[ActionItem] = []
        questions: List[PendingQuestion] = []
        seen_action_keys = set()

        for u in utterances:
            sentences = [s.strip() for s in re.split(r"(?<=[.!?])\s+", u.text) if s.strip()]
            for sent in sentences:
                low = sent.lower()

                # 1. Decision Extraction
                if any(kw in low for kw in ("formal decision", "approved ", "agreed to ", "decided to ", "decision:")):
                    decisions.append(DecisionItem(
                        decision_id=f"DEC-{len(decisions) + 1:02d}",
                        decision_text=sent,
                        proposed_by=u.speaker_name,
                        timestamp_str=u.timestamp_str,
                        evidence_quote=f"[{u.timestamp_str}] {u.speaker_name}: \"{sent}\""
                    ))

                # 2. Pending / Unresolved Question Extraction
                if sent.endswith("?") or any(kw in low for kw in ("open question:", "pending question:", "unresolved question")):
                    questions.append(PendingQuestion(
                        question_id=f"Q-{len(questions) + 1:02d}",
                        question_text=sent,
                        raised_by=u.speaker_name,
                        timestamp_str=u.timestamp_str
                    ))

                # 3. Action Item Extraction (excluding pure confirmation repeats & pure questions)
                is_action = (
                    not sent.endswith("?")
                    and not low.startswith("confirmed,")
                    and not low.startswith("got it,")
                    and any(kw in low for kw in (
                        "please finalize", "please inspect", "i will publish", "will finalize",
                        "needs to update", "need to audit", "please send", "please prepare",
                        "will prepare", "will follow up", "action item"
                    ))
                )
                if is_action:
                    owner = cls._extract_explicit_owner(sent, u.speaker_name, known_names)
                    deadline = cls._extract_explicit_deadline(sent)
                    dedup_key = re.sub(r"[^a-z0-9]+", "", low)[:35]
                    if dedup_key in seen_action_keys:
                        continue
                    seen_action_keys.add(dedup_key)

                    val_status = (
                        "EXPLICIT_VERIFIED"
                        if (owner != "UNASSIGNED (Needs Validation)" and deadline != "NOT_SPECIFIED")
                        else "NEEDS_VALIDATION"
                    )
                    priority = "HIGH" if any(w in low for w in ("contract", "sop", "coolant", "customer", "critical")) else "MEDIUM"
                    actions.append(ActionItem(
                        action_id=f"ACT-{len(actions) + 1:02d}",
                        task=sent,
                        owner=owner,
                        deadline=deadline,
                        priority=priority,
                        validation_status=val_status,
                        tracking_status="OPEN",
                        timestamp_str=u.timestamp_str,
                        evidence_quote=f"[{u.timestamp_str}] {u.speaker_name}: \"{sent}\""
                    ))

        # Compute speaker participation metrics
        spk_rows = []
        by_spk: Dict[str, Dict[str, Any]] = {}
        for u in utterances:
            entry = by_spk.setdefault(u.speaker_name, {"Speaker": u.speaker_name, "Turns": 0, "Words": 0, "Talk_Sec": 0.0})
            entry["Turns"] += 1
            entry["Words"] += len(u.text.split())
            entry["Talk_Sec"] += max(1.0, u.end_sec - u.start_sec)
        for v in by_spk.values():
            v["Talk_Min"] = round(v["Talk_Sec"] / 60.0, 2)
            spk_rows.append(v)

        topics = []
        for t_name in dict.fromkeys(u.topic for u in utterances):
            t_utts = [u for u in utterances if u.topic == t_name]
            topics.append({
                "Topic": t_name,
                "Time Range": f"{t_utts[0].timestamp_str} – {t_utts[-1].timestamp_str}",
                "Speakers": ", ".join(dict.fromkeys(u.speaker_name for u in t_utts)),
                "Turns": len(t_utts)
            })

        return {
            "utterances": utterances,
            "utterances_df": pd.DataFrame([u.model_dump() for u in utterances]) if utterances else pd.DataFrame(),
            "decisions": decisions,
            "decisions_df": pd.DataFrame([d.model_dump() for d in decisions]) if decisions else pd.DataFrame(),
            "actions": actions,
            "actions_df": pd.DataFrame([a.model_dump() for a in actions]) if actions else pd.DataFrame(),
            "questions": questions,
            "questions_df": pd.DataFrame([q.model_dump() for q in questions]) if questions else pd.DataFrame(),
            "speakers_df": pd.DataFrame(spk_rows),
            "topics_df": pd.DataFrame(topics)
        }

    @staticmethod
    def generate_summary_and_mom(
        meeting_title: str,
        meeting_date: str,
        intel: Dict[str, Any],
        pm_prompt: str
    ) -> Tuple[str, str]:
        """Generate BOTH a concise Executive Summary AND formal Minutes of Meeting (MoM) via Qwen3 (with grounded fallback)."""
        transcript_block = "\n".join(
            f"[{u.timestamp_str}] {u.speaker_name} ({u.topic}): {u.text}"
            for u in intel["utterances"]
        )
        actions_block = "\n".join(
            f"- {a.action_id}: {a.task} | Owner: {a.owner} | Deadline: {a.deadline} | Validation: {a.validation_status}"
            for a in intel["actions"]
        ) or "None extracted."
        decisions_block = "\n".join(
            f"- {d.decision_id} [{d.timestamp_str}]: {d.decision_text}"
            for d in intel["decisions"]
        ) or "None extracted."
        questions_block = "\n".join(
            f"- {q.question_id} [{q.timestamp_str}] ({q.raised_by}): {q.question_text}"
            for q in intel["questions"]
        ) or "None."

        # Formal structured Minutes of Meeting (MoM) — deterministic & audit-grade
        attendees = ", ".join(intel["speakers_df"]["Speaker"].tolist()) if not intel["speakers_df"].empty else "N/A"
        mom_md = (
            f"# MINUTES OF MEETING (MoM)\n\n"
            f"- **Meeting Title:** {meeting_title}\n"
            f"- **Date:** {meeting_date}\n"
            f"- **Identified Speakers:** {attendees}\n\n"
            f"## 1. Key Decisions & Agreements ({len(intel['decisions'])})\n{decisions_block}\n\n"
            f"## 2. Action Items & Ownership Matrix ({len(intel['actions'])})\n{actions_block}\n\n"
            f"## 3. Unresolved / Pending Questions ({len(intel['questions'])})\n{questions_block}\n\n"
            f"## 4. Governance & Validation Notice\n"
            f"All items marked `UNASSIGNED (Needs Validation)` or `NOT_SPECIFIED` were not explicitly assigned an owner or due date during the recording and require Project Manager validation before distribution.\n"
        )

        # Executive Summary via local Ollama Qwen3
        system_prompt = (
            "You are an Enterprise Meeting Intelligence Assistant. "
            "Write a concise executive meeting summary strictly grounded in the provided transcript and verified extractions. "
            "CRITICAL RULE: Never invent a task owner or deadline if marked UNASSIGNED or NOT_SPECIFIED. "
            "Highlight key decisions, explicit owner tasks, items needing validation, and recommended follow-ups."
        )
        user_msg = (
            f"PM Request: {pm_prompt}\n"
            f"Meeting: {meeting_title} ({meeting_date})\n\n"
            f"Verified Decisions:\n{decisions_block}\n\n"
            f"Verified Action Items:\n{actions_block}\n\n"
            f"Open Questions:\n{questions_block}\n\n"
            f"Transcript:\n{transcript_block[:3000]}"
        )
        payload = {
            "model": MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_msg}
            ],
            "stream": False,
            "options": {"temperature": 0.1, "num_predict": 450, "num_ctx": 2048}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            exec_summary = res.json()["message"]["content"]
        except Exception:
            unassigned_n = sum(1 for a in intel["actions"] if "UNASSIGNED" in a.owner)
            nodate_n = sum(1 for a in intel["actions"] if a.deadline == "NOT_SPECIFIED")
            exec_summary = (
                f"### 📋 Executive Meeting Summary — {meeting_title}\n\n"
                f"The team reviewed **{len(intel['topics_df'])} agenda topics** across **{len(intel['speakers_df'])} identified speakers**, "
                f"finalizing **`{len(intel['decisions'])}` formal decisions**, **`{len(intel['actions'])}` action items**, and flagging **`{len(intel['questions'])}` unresolved questions**.\n\n"
                f"**Key Decisions:**\n{decisions_block}\n\n"
                f"**Task Validation Alert:** `{unassigned_n}` action item(s) have **no explicitly named owner** (`UNASSIGNED`) and `{nodate_n}` action item(s) have **no explicit deadline** (`NOT_SPECIFIED`). "
                f"Per strict non-invention governance, these fields were left blank for human PM confirmation rather than guessed.\n\n"
                f"**Recommended Follow-Ups:**\n"
                f"1. Confirm owners & target dates for all `NEEDS_VALIDATION` tasks in the Action Item Tracker.\n"
                f"2. Invite Finance & Plant Ops representatives to close the `{len(intel['questions'])}` open questions at the next weekly sync."
            )

        return exec_summary, mom_md

    @staticmethod
    def save_meeting_to_db(meeting_code: str, title: str, m_date: str, duration_min: float, intel: Dict[str, Any], summary_text: str):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        full_tr = "\n".join(f"[{u.timestamp_str}] {u.speaker_name}: {u.text}" for u in intel["utterances"])
        cur.execute("""
            INSERT OR REPLACE INTO meetings (
                meeting_code, title, meeting_date, duration_min, speaker_count,
                decision_count, action_count, summary_text, transcript_text
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?);
        """, (
            meeting_code, title, m_date, duration_min, len(intel["speakers_df"]),
            len(intel["decisions"]), len(intel["actions"]), summary_text, full_tr
        ))
        cur.execute("DELETE FROM action_items WHERE meeting_code = ?;", (meeting_code,))
        for a in intel["actions"]:
            cur.execute("""
                INSERT INTO action_items (
                    meeting_code, action_id, task, owner, deadline, priority,
                    validation_status, tracking_status, timestamp_str, evidence_quote
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?);
            """, (
                meeting_code, a.action_id, a.task, a.owner, a.deadline, a.priority,
                a.validation_status, a.tracking_status, a.timestamp_str, a.evidence_quote
            ))
        conn.commit()
        conn.close()

    @staticmethod
    def load_all_meetings() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM meetings ORDER BY meeting_date DESC, meeting_id DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def load_all_actions() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM action_items ORDER BY id DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def update_action_item(row_id: int, owner: str, deadline: str, tracking_status: str):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        val_st = "HUMAN_VALIDATED" if (owner.strip() and "UNASSIGNED" not in owner and deadline.strip() and deadline != "NOT_SPECIFIED") else "NEEDS_VALIDATION"
        cur.execute(
            "UPDATE action_items SET owner = ?, deadline = ?, tracking_status = ?, validation_status = ? WHERE id = ?;",
            (owner.strip(), deadline.strip(), tracking_status, val_st, row_id)
        )
        conn.commit()
        conn.close()

    @staticmethod
    def search_past_meetings(query: str) -> pd.DataFrame:
        df = MeetingIntelligenceEngine.load_all_meetings()
        if df.empty or not query.strip():
            return pd.DataFrame()
        docs = (df["meeting_code"] + " " + df["title"] + " " + df["summary_text"] + " " + df["transcript_text"]).tolist()
        vec = TfidfVectorizer(stop_words="english", ngram_range=(1, 2))
        mat = vec.fit_transform(docs)
        scores = cosine_similarity(vec.transform([query]), mat)[0]
        res = df.copy()
        res["relevance"] = np.round(scores, 3)
        return res[res["relevance"] > 0.04].sort_values("relevance", ascending=False).reset_index(drop=True)

    @staticmethod
    def export_excel(meeting_code: str, title: str, intel: Dict[str, Any]) -> bytes:
        buf = io.BytesIO()
        overview = pd.DataFrame([{
            "Meeting Code": meeting_code, "Title": title,
            "Speakers": len(intel["speakers_df"]), "Decisions": len(intel["decisions"]),
            "Action Items": len(intel["actions"]), "Open Questions": len(intel["questions"])
        }])
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            overview.to_excel(writer, sheet_name="Meeting_Overview", index=False)
            if not intel["decisions_df"].empty:
                intel["decisions_df"].to_excel(writer, sheet_name="Decisions", index=False)
            if not intel["actions_df"].empty:
                intel["actions_df"].to_excel(writer, sheet_name="Action_Items", index=False)
            if not intel["questions_df"].empty:
                intel["questions_df"].to_excel(writer, sheet_name="Pending_Questions", index=False)
            if not intel["utterances_df"].empty:
                intel["utterances_df"].to_excel(writer, sheet_name="Transcript", index=False)
        return buf.getvalue()

    @staticmethod
    def export_docx(title: str, m_date: str, exec_summary: str, intel: Dict[str, Any]) -> bytes:
        if not HAS_DOCX:
            return exec_summary.encode("utf-8")
        doc = DocxDocument()
        doc.add_heading(f"Minutes of Meeting: {title}", level=1)
        doc.add_paragraph(f"Date: {m_date} | Speakers: {', '.join(intel['speakers_df']['Speaker'].tolist())}")
        doc.add_heading("Executive Summary", level=2)
        doc.add_paragraph(re.sub(r"[#*`]", "", exec_summary))
        doc.add_heading("Decisions Made", level=2)
        for d in intel["decisions"]:
            doc.add_paragraph(f"[{d.decision_id} @ {d.timestamp_str}] {d.decision_text}", style="List Bullet")
        doc.add_heading("Action Items & Ownership", level=2)
        for a in intel["actions"]:
            doc.add_paragraph(f"[{a.action_id}] {a.task} | Owner: {a.owner} | Deadline: {a.deadline} | Status: {a.validation_status}", style="List Bullet")
        doc.add_heading("Unresolved Questions", level=2)
        for q in intel["questions"]:
            doc.add_paragraph(f"[{q.question_id} @ {q.timestamp_str}] ({q.raised_by}) {q.question_text}", style="List Bullet")
        buf = io.BytesIO()
        doc.save(buf)
        return buf.getvalue()

    @staticmethod
    def export_pdf(title: str, m_date: str, intel: Dict[str, Any]) -> bytes:
        """Generate a clean PDF Minutes of Meeting using ReportLab (or pure-Python PDF 1.4 fallback if ReportLab is missing)."""
        lines = [
            f"MINUTES OF MEETING: {title}",
            f"Date: {m_date}",
            "------------------------------------------------------------",
            "DECISIONS MADE:",
        ]
        for d in intel["decisions"]:
            lines.append(f"- [{d.decision_id} @ {d.timestamp_str}] {d.decision_text[:95]}")
        lines.append("")
        lines.append("ACTION ITEMS (STRICT NON-INVENTION GOVERNANCE):")
        for a in intel["actions"]:
            lines.append(f"- [{a.action_id}] Owner: {a.owner} | Due: {a.deadline} | {a.validation_status}")
            lines.append(f"  Task: {a.task[:92]}")
        lines.append("")
        lines.append("PENDING / UNRESOLVED QUESTIONS:")
        for q in intel["questions"]:
            lines.append(f"- [{q.question_id}] ({q.raised_by}) {q.question_text[:90]}")

        if HAS_REPORTLAB:
            buf = io.BytesIO()
            c = rl_canvas.Canvas(buf, pagesize=letter)
            y = 750
            c.setFont("Helvetica-Bold", 12)
            c.drawString(45, y, lines[0][:85])
            y -= 20
            c.setFont("Helvetica", 9)
            for ln in lines[1:]:
                if y < 55:
                    c.showPage()
                    c.setFont("Helvetica", 9)
                    y = 750
                c.drawString(45, y, ln[:100])
                y -= 14
            c.save()
            return buf.getvalue()

        # Zero-dependency pure-Python valid PDF 1.4 generator fallback
        def _esc(s: str) -> str:
            clean = s.encode("ascii", errors="ignore").decode("ascii")
            return clean.replace("\\", "\\\\").replace("(", "\\(").replace(")", "\\)")

        stream_cmds = ["BT", "/F1 10 Tf", "45 750 Td", "14 TL"]
        for ln in lines[:48]:
            stream_cmds.append(f"({_esc(ln[:96])}) Tj T*")
        stream_cmds.append("ET")
        stream_data = "\n".join(stream_cmds).encode("latin-1")

        objs = [
            b"1 0 obj << /Type /Catalog /Pages 2 0 R >> endobj\n",
            b"2 0 obj << /Type /Pages /Kids [3 0 R] /Count 1 >> endobj\n",
            b"3 0 obj << /Type /Page /Parent 2 0 R /MediaBox [0 0 612 792] /Contents 4 0 R /Resources << /Font << /F1 5 0 R >> >> >> endobj\n",
            f"4 0 obj << /Length {len(stream_data)} >> stream\n".encode("latin-1") + stream_data + b"\nendstream endobj\n",
            b"5 0 obj << /Type /Font /Subtype /Type1 /BaseFont /Helvetica >> endobj\n",
        ]
        pdf = bytearray(b"%PDF-1.4\n")
        offsets = [0]
        for o in objs:
            offsets.append(len(pdf))
            pdf.extend(o)
        xref_pos = len(pdf)
        pdf.extend(f"xref\n0 {len(objs) + 1}\n0000000000 65535 f \n".encode("latin-1"))
        for off in offsets[1:]:
            pdf.extend(f"{off:010d} 00000 n \n".encode("latin-1"))
        pdf.extend(f"trailer << /Size {len(objs) + 1} /Root 1 0 R >>\nstartxref\n{xref_pos}\n%%EOF".encode("latin-1"))
        return bytes(pdf)


# ==========================================
# STREAMLIT MEETING INTELLIGENCE WORKBENCH
# ==========================================
st.title("🎙️ Day 73 — Local AI-Powered Meeting Intelligence & Action Item Assistant 📋✅")
st.caption("Faster-Whisper Speech-to-Text • Speaker Diarization & Label Validation • Decision & Action Extraction (Zero Hallucinated Owners/Deadlines) • MoM Export (PDF / DOCX / XLSX)")

with st.sidebar:
    st.header("🎧 Meeting Input Source")
    input_mode = st.radio(
        "Select Meeting Source:",
        [
            "Built-in 45-Min Project Review Demo",
            "Upload Meeting Audio Recording (.mp3/.wav/.m4a/.mp4)",
            "Paste Diarized Meeting Transcript"
        ],
        key="rad_mtg_source"
    )

    st.divider()
    st.text_input("Local LLM Core", value=f"{MODEL_NAME} (Ollama)", disabled=True)
    st.text_input("STT & Audio Stack", value=f"Whisper: {'Ready' if HAS_WHISPER else 'Missing'} | FFmpeg: {'Ready' if HAS_FFMPEG else 'Missing'}", disabled=True)
    st.text_input("Export Engines", value=f"DOCX: {'Ready' if HAS_DOCX else 'Text'} | PDF: {'ReportLab' if HAS_REPORTLAB else 'Built-in PDF 1.4'} | XLSX: Ready", disabled=True)

status_banner = ""
if input_mode == "Built-in 45-Min Project Review Demo":
    mtg_code = DEMO_MEETING_META["meeting_code"]
    mtg_title = DEMO_MEETING_META["title"]
    mtg_date = DEMO_MEETING_META["date"]
    mtg_dur = DEMO_MEETING_META["duration_min"]
    utterances = [
        Utterance(
            start_sec=float(u["start"]), end_sec=float(u["end"]),
            timestamp_str=fmt_ts(u["start"]), speaker_id=u["sid"],
            speaker_name=u["name"], topic=u["topic"], text=u["text"]
        ) for u in DEMO_UTTERANCES
    ]
    status_banner = "Loaded 45-minute enterprise project review demo with 4 speakers and explicit/unassigned task test cases."
elif input_mode == "Upload Meeting Audio Recording (.mp3/.wav/.m4a/.mp4)":
    up_audio = st.sidebar.file_uploader("Upload Recording:", type=["mp3", "wav", "m4a", "mp4", "ogg"], key="up_mtg_audio")
    n_spk = st.sidebar.slider("Expected Speakers (Diarization):", 1, 6, 3, key="sl_mtg_spk")
    mtg_code = st.sidebar.text_input("Meeting Code:", value="MTG-2026-UPLOAD-01", key="txt_up_mcode")
    mtg_title = st.sidebar.text_input("Meeting Title:", value="Uploaded Project Review Recording", key="txt_up_mtitle")
    mtg_date = datetime.date.today().isoformat()
    mtg_dur = 15.0
    if up_audio is not None:
        tmp_dir = os.path.join(tempfile.gettempdir(), "day73_meeting_audio")
        os.makedirs(tmp_dir, exist_ok=True)
        a_path = os.path.join(tmp_dir, up_audio.name)
        with open(a_path, "wb") as f:
            f.write(up_audio.getvalue())
        with st.spinner("Running FFmpeg extraction, Faster-Whisper STT & Acoustic Speaker Diarization..."):
            utterances, status_banner = MeetingIntelligenceEngine.transcribe_and_diarize_audio(a_path, n_speakers=n_spk)
        if utterances:
            mtg_dur = round(utterances[-1].end_sec / 60.0, 1)
    else:
        st.sidebar.info("Upload an audio recording above, or previewing built-in project review demo.")
        utterances = [
            Utterance(
                start_sec=float(u["start"]), end_sec=float(u["end"]),
                timestamp_str=fmt_ts(u["start"]), speaker_id=u["sid"],
                speaker_name=u["name"], topic=u["topic"], text=u["text"]
            ) for u in DEMO_UTTERANCES
        ]
        status_banner = "Awaiting audio upload — previewing built-in demo meeting."
else:
    mtg_code = st.sidebar.text_input("Meeting Code:", value="MTG-2026-PASTE-01", key="txt_ps_mcode")
    mtg_title = st.sidebar.text_input("Meeting Title:", value="Custom Team Sync Transcript", key="txt_ps_mtitle")
    mtg_date = datetime.date.today().isoformat()
    mtg_dur = 20.0
    default_paste = (
        "[01:00] Arjun: Approved shifting CNC preventive maintenance to Sunday mornings.\n"
        "[02:30] Arjun: Priya, please finalize the coolant vendor quote by Friday, Dec 18.\n"
        "[04:00] Vikram: I will publish the updated spindle checklist.\n"
        "[05:30] Ananya: Someone needs to update the safety audit binder before Monday, Dec 21. Does HR need a copy?"
    )
    pasted_txt = st.sidebar.text_area("Paste Transcript Lines (`[MM:SS] Name: Text`):", value=default_paste, height=180, key="txt_paste_tr")
    utterances = MeetingIntelligenceEngine.parse_pasted_transcript(pasted_txt)
    status_banner = f"Parsed {len(utterances)} speaker utterances from pasted transcript."

# Extract structured meeting intelligence
intel = MeetingIntelligenceEngine.extract_structured_intelligence(utterances)
pm_prompt = "Summarize this meeting and identify decisions, tasks assigned to each team member, explicit deadlines, and unresolved questions."
exec_summary_md, mom_md = MeetingIntelligenceEngine.generate_summary_and_mom(mtg_title, mtg_date, intel, pm_prompt)

# Top KPI Strip
unval_cnt = sum(1 for a in intel["actions"] if a.validation_status == "NEEDS_VALIDATION")
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Identified Speakers", f"{len(intel['speakers_df'])} Speakers")
k2.metric("Decisions Made", f"{len(intel['decisions'])} Decisions")
k3.metric("Action Items", f"{len(intel['actions'])} Tasks")
k4.metric("Needs Owner/Due Check", f"{unval_cnt} Tasks", delta="Validate Manually" if unval_cnt > 0 else "All Explicit", delta_color="inverse")
k5.metric("Open Questions", f"{len(intel['questions'])} Pending")

# Portal Tabs
tab_summary, tab_actions, tab_transcript, tab_search = st.tabs([
    "📋 Summary, Decisions & Minutes (MoM)",
    "✅ Action Items & Ownership Validation Tracker",
    "🗣️ Diarized Transcript & Speaker Analytics",
    "🔎 Search Past Meetings & Multi-Format Export"
])

# ----------------------------------------------------
# TAB 1: SUMMARY, DECISIONS & FORMAL MoM
# ----------------------------------------------------
with tab_summary:
    st.caption(f"ℹ️ {status_banner}")
    c_s1, c_s2 = st.columns([1.3, 1.0])
    with c_s1:
        st.markdown(exec_summary_md)
        if st.button("💾 Save Meeting & Action Items to Database", type="primary", key="btn_save_mtg"):
            MeetingIntelligenceEngine.save_meeting_to_db(mtg_code, mtg_title, mtg_date, mtg_dur, intel, exec_summary_md)
            st.success(f"✅ Saved meeting **`{mtg_code}`** and `{len(intel['actions'])}` action items to `{DB_PATH}`!")
    with c_s2:
        st.subheader("⚖️ Extracted Decisions & Agreements")
        if not intel["decisions_df"].empty:
            st.dataframe(intel["decisions_df"][["decision_id", "timestamp_str", "proposed_by", "decision_text"]], use_container_width=True)
        else:
            st.info("No explicit decisions detected.")

        st.subheader("❓ Unresolved / Pending Questions")
        if not intel["questions_df"].empty:
            st.dataframe(intel["questions_df"], use_container_width=True)
        else:
            st.info("No unresolved questions flagged.")

    with st.expander("📄 View Formal Minutes of Meeting (MoM) Document", expanded=False):
        st.markdown(mom_md)

# ----------------------------------------------------
# TAB 2: ACTION ITEMS & OWNERSHIP VALIDATION TRACKER
# ----------------------------------------------------
with tab_actions:
    st.subheader("✅ Extracted Action Items (Strict Zero-Hallucination Ownership & Deadlines)")
    st.info(
        "**Governance Rule:** When the meeting audio does not explicitly name a task owner or deadline, the assistant strictly outputs "
        "`UNASSIGNED (Needs Validation)` or `NOT_SPECIFIED` instead of guessing—and links the exact verbatim evidence quote."
    )
    if not intel["actions_df"].empty:
        st.dataframe(
            intel["actions_df"][["action_id", "task", "owner", "deadline", "priority", "validation_status", "timestamp_str", "evidence_quote"]],
            use_container_width=True
        )
    else:
        st.info("No action items extracted from current transcript.")

    st.divider()
    st.subheader("📌 Persistent Follow-Up Task Tracker & Human Validation (`meeting_intelligence.db`)")
    db_actions_df = MeetingIntelligenceEngine.load_all_actions()
    if not db_actions_df.empty:
        st.dataframe(db_actions_df[["id", "meeting_code", "action_id", "task", "owner", "deadline", "validation_status", "tracking_status"]], use_container_width=True)
        e1, e2, e3, e4, e5 = st.columns([1, 1.5, 1.5, 1.3, 1.2])
        with e1:
            sel_id = st.selectbox("Task Row ID:", db_actions_df["id"].tolist(), key="sel_act_id")
        cur_row = db_actions_df[db_actions_df["id"] == sel_id].iloc[0]
        with e2:
            new_owner = st.text_input("Validated Owner:", value=str(cur_row["owner"]), key="txt_val_owner")
        with e3:
            new_due = st.text_input("Validated Deadline:", value=str(cur_row["deadline"]), key="txt_val_due")
        with e4:
            new_st = st.selectbox("Follow-Up Status:", ["OPEN", "IN_PROGRESS", "COMPLETED"], index=["OPEN", "IN_PROGRESS", "COMPLETED"].index(cur_row["tracking_status"]) if cur_row["tracking_status"] in ["OPEN", "IN_PROGRESS", "COMPLETED"] else 0, key="sel_val_st")
        with e5:
            st.write("")
            if st.button("✔️ Validate & Update", type="primary", use_container_width=True, key="btn_upd_act"):
                MeetingIntelligenceEngine.update_action_item(int(sel_id), new_owner, new_due, new_st)
                st.success(f"Updated Task #{sel_id}!")
                st.rerun()

# ----------------------------------------------------
# TAB 3: DIARIZED TRANSCRIPT & SPEAKER ANALYTICS
# ----------------------------------------------------
with tab_transcript:
    st.subheader("🗣️ Speaker Diarization Analytics & Conversation Segments")
    c_t1, c_t2 = st.columns(2)
    with c_t1:
        if not intel["speakers_df"].empty:
            fig_spk = px.bar(
                intel["speakers_df"], x="Speaker", y="Words", color="Speaker",
                text_auto=True, title="Speaker Participation (Spoken Word Count)"
            )
            st.plotly_chart(fig_spk, use_container_width=True, key="fig_mtg_spk_bar")
    with c_t2:
        st.markdown("#### 🗂️ Conversation Topic Segmentation")
        if not intel["topics_df"].empty:
            st.dataframe(intel["topics_df"], use_container_width=True)

    st.markdown("#### 📜 Full Speaker-Attributed Timestamped Transcript")
    if not intel["utterances_df"].empty:
        st.dataframe(intel["utterances_df"][["timestamp_str", "speaker_id", "speaker_name", "topic", "text"]], use_container_width=True)

# ----------------------------------------------------
# TAB 4: CROSS-MEETING SEARCH & PDF/DOCX/XLSX EXPORT
# ----------------------------------------------------
with tab_search:
    st.subheader("📥 Export Meeting Minutes (MoM) & Action Tracker")
    ex1, ex2, ex3 = st.columns(3)
    with ex1:
        pdf_bytes = MeetingIntelligenceEngine.export_pdf(mtg_title, mtg_date, intel)
        st.download_button(
            "📕 Export Minutes as PDF (.pdf)", data=pdf_bytes,
            file_name=f"MoM_{mtg_code}.pdf", mime="application/pdf", type="primary", key="btn_dl_pdf"
        )
    with ex2:
        docx_bytes = MeetingIntelligenceEngine.export_docx(mtg_title, mtg_date, exec_summary_md, intel)
        st.download_button(
            "📘 Export Minutes as Word (.docx)", data=docx_bytes,
            file_name=f"MoM_{mtg_code}.docx", mime="application/vnd.openxmlformats-officedocument.wordprocessingml.document", key="btn_dl_docx"
        )
    with ex3:
        xlsx_bytes = MeetingIntelligenceEngine.export_excel(mtg_code, mtg_title, intel)
        st.download_button(
            "📗 Export Action Tracker as Excel (.xlsx)", data=xlsx_bytes,
            file_name=f"Meeting_Report_{mtg_code}.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="btn_dl_xlsx"
        )

    st.divider()
    st.subheader("🔎 Search Across Previous Meeting Discussions")
    sq1, sq2 = st.columns([4, 1])
    with sq1:
        mtg_q = st.text_input("Search past decisions, suppliers, or topics:", value="barcode scanning pilot goods issue stock", key="txt_mtg_search")
    with sq2:
        st.write("")
        st.button("🔍 Search Archive", type="primary", use_container_width=True, key="btn_mtg_search")

    hits = MeetingIntelligenceEngine.search_past_meetings(mtg_q)
    if not hits.empty:
        st.dataframe(hits[["meeting_code", "meeting_date", "title", "relevance", "decision_count", "action_count", "summary_text"]], use_container_width=True)
    else:
        st.info("No matching historical meetings found for that query.")
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-73/app.py` completed with exit code `0`.
- **45-Minute Project Review Extraction (`MTG-2026-Q4-01`)**:
  - **Speakers Identified**: `4` (`Arjun`, `Priya`, `Vikram`, `Ananya`).
  - **Decisions Extracted**: `3` (`DEC-01` Deccan Metallurgy heat-treatment switch, `DEC-02` ERP database schema freeze until Dec 20, `DEC-03` $18,500 budget approved for CNC-04/Line-2 vibration sensors).
  - **Action Items & Strict Non-Invention Verification (`5` Tasks)**:
    - `ACT-01`: Owner = **`Priya`** | Deadline = **`Friday, Dec 18`** | `EXPLICIT_VERIFIED`.
    - `ACT-02`: Owner = **`Ananya`** | Deadline = **`Wednesday, Dec 16`** | `EXPLICIT_VERIFIED`.
    - `ACT-03`: Owner = **`Vikram`** | Deadline = **`NOT_SPECIFIED`** | `NEEDS_VALIDATION` (no deadline fabricated).
    - `ACT-04`: Owner = **`UNASSIGNED (Needs Validation)`** | Deadline = **`Monday, Dec 21`** | `NEEDS_VALIDATION` (no owner fabricated).
    - `ACT-05`: Owner = **`UNASSIGNED (Needs Validation)`** | Deadline = **`NOT_SPECIFIED`** | `NEEDS_VALIDATION` (neither owner nor deadline fabricated).
  - **Unresolved Questions**: `2` (`Q-01` CFO sign-off threshold above $25,000; `Q-02` Hyderabad Plant Shift 2 barcode scanning rollout month).
- **Cross-Meeting Historical Search**:
  - Query 1 (*"barcode scanning pilot goods issue stock"*) → **`MTG-2026-NOV-18`** (`relevance=0.51`).
  - Query 2 (*"Deccan Titanium delay PO-HYD-801"*) → **`MTG-2026-DEC-02`** (`relevance=0.55`).
- **Multi-Format Export Verification**:
  - **PDF (`.pdf`)**: `2,467 bytes` (`%PDF-1.4` header).
  - **Word (`.docx`)**: `38,109 bytes` (valid OpenXML `PK` archive).
  - **Excel (`.xlsx`)**: `10,353 bytes` (valid 5-sheet OpenPyXL workbook).

## Important Limitations

- Lightweight spectral/energy clustering provides offline speaker separation on clean recordings, while overlapping crosstalk in large conference rooms requires neural speaker embeddings (`pyannote.audio` with Hugging Face weights) and manual speaker-name mapping.
- Spoken relative dates (*"next Tuesday"*, *"before audit"*) require calendar anchoring against the meeting date and human PM sign-off before syncing to Jira, ERP, or enterprise task managers.
- Speaker attribution, ownership, and formal Minutes of Meeting (MoM) must always be validated by a human facilitator before official distribution.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a18d9476-3040-49dd-8edf-2a74812ba5a7" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0396258d-67bf-4b22-94e3-2da2161c9be4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/ba3a4368-81ff-4d40-b662-19e839fc5d4f" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4423ca48-fa78-413a-a4e7-4540004d1609" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c1bf6eaf-387d-4b62-a423-4ef607814f79" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/eec2f2ea-ffa5-409f-8d3b-a540ffc79171" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/43fede17-9c59-4549-a4b0-4a3fe6235067" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8cc9e959-ab3f-4214-846e-34d6ea4bb371" />









