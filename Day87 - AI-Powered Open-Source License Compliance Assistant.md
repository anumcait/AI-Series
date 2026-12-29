# 🚀 Day 87 — AI-Powered Open-Source License Compliance Assistant

A local **AI-Powered Open-Source License Compliance Assistant** built with **Python, Ollama (`Qwen3`), Anchore Syft (with native dependency parsers), SPDX 2.3, Streamlit, Pydantic, Plotly, OpenPyXL, and SQLite3**. It scans software dependency manifests (`requirements.txt`, `package-lock.json`, SPDX JSON SBOMs, or local Python environments), normalizes licenses into canonical SPDX identifiers, flags copyleft and missing-license policy conflicts, explains licensing obligations via local **Qwen3**, recommends vetted alternative packages for review, and exports **SPDX 2.3 JSON SBOMs** alongside HTML, JSON, and multi-sheet Excel compliance reports.

---

## 🎯 Project Goal

Build a lightweight DevSecOps compliance assistant that helps development and DevOps teams identify open-source dependency licenses, enforce company licensing policies, and review replacement packages before software release.

---

## 🔄 How It Works

```text
Dependency File / Environment
(requirements.txt | package-lock.json | SPDX JSON | Local Python Env)
                         |
                         v
                    Package Scan
      (Syft CLI SBOM OR Native Manifest Parsers)
                         |
                         v
         License Identification & SPDX Normalizer
   (Manifest Metadata -> Curated SPDX KB -> importlib / PyPI)
                         |
                         v
                Company Policy Check
   (Commercial Proprietary | SaaS | Internal | Permissive-Only)
                         |
                         v
       Ollama (Qwen3) Risk Analysis & Alternatives
                         |
                         v
    Compliance Dashboard, SQLite History, SPDX 2.3 SBOM
             & HTML / JSON / Excel Reports
```

---

## ✨ Key Features

- **Multi-Format Dependency Ingestion**:
  - Upload or test `requirements.txt` (Python), `package-lock.json` (npm v1/v2/v3), or **SPDX 2.3 JSON SBOMs** (including output from **Anchore Syft**).
  - Live **Local Python Environment Scan** (`importlib.metadata`) to audit installed packages directly.
  - Built-in **Syft CLI** detection hook (`syft <dir> -o spdx-json`) with zero-dependency native fallback.
- **Canonical SPDX Normalization & Compound Expression Evaluator**:
  - Maps raw strings (`"GNU General Public License v3 (GPLv3)"`, `"Apache Software License"`, etc.) into canonical SPDX IDs (`GPL-3.0-only`, `Apache-2.0`, `MIT`, `AGPL-3.0-only`, `LGPL-2.1-only`, `MPL-2.0`, `SSPL-1.0`, `UNKNOWN`).
  - Correctly resolves dual-licensed `OR` expressions (most permissive option) vs. combined `AND` expressions (strictest obligation governs).
- **Missing & Unknown License Detection**: Flags dependencies lacking verifiable license declarations as `UNKNOWN` (`BLOCK_RELEASE` copyright risk).
- **4 Configurable Company Policy Profiles**:
  - *Commercial Proprietary Software (Strict)*
  - *SaaS / Cloud Web Service* (differentiates `GPL` review vs. `AGPL` network-copyleft block)
  - *Internal Enterprise Tooling*
  - *Permissive-Only Open Source Project*
- **Grounded AI Risk Analysis & Alternative Suggestions**:
  - Local **Ollama (`qwen3:4b`)** generates an executive DevSecOps compliance brief and per-package risk coaching grounded strictly in verified findings (with automatic deterministic fallback offline).
  - Suggests vetted permissive alternatives for review (e.g., `mysqlclient` → `PyMySQL`, `PyMuPDF` → `pypdf` / `pdfplumber`, `chardet` → `charset-normalizer`, `itext-js` → `pdf-lib`, `node-gpl-mailer` → `nodemailer`).
- **Audit-Ready Exports & SQLite History**: Exports **SPDX 2.3 JSON SBOMs**, standalone **HTML Compliance Reports**, **Compliance JSON**, and **4-sheet Excel Workbooks** (`Compliance_Summary`, `Package_Inventory`, `Flagged_Risks`, `Alternatives`), while recording scan history in `license_compliance_history.db`.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| Local AI Model | Ollama + `qwen3:4b` |
| SBOM & Standards | Anchore Syft CLI (optional) + SPDX 2.3 JSON |
| Dependency Parsers | Native `requirements.txt`, `package-lock.json`, SPDX JSON & `importlib.metadata` |
| Data Validation | Pydantic v2 |
| UI & Charts | Streamlit + Plotly |
| Persistence & Reporting | SQLite3, Pandas, OpenPyXL, Standalone HTML & JSON |

---

## 📁 Project Structure

```text
Practice-Lab/Day-87/
├── requirements.txt
└── app.py
```

---

## 📦 `requirements.txt`

```text
streamlit>=1.38.0
pandas>=2.2.0
plotly>=5.24.0
pydantic>=2.9.0
requests>=2.32.0
openpyxl>=3.1.5
packaging>=24.0
```

---

## 💻 `app.py`

```python
"""
Day 87 — AI-Powered Open-Source License Compliance Assistant
Tech Stack: Python | Ollama | Qwen3 | Syft | SPDX | Streamlit | Pydantic | Plotly | SQLite | OpenPyXL

Workflow:
Dependency File (requirements.txt / package-lock.json / SPDX SBOM / Local Python Env)
-> Package Scan (Syft CLI or Native Parsers) -> License Identification (SPDX Normalization)
-> Policy Check -> AI Explanation (Ollama Qwen3) & Alternative Review -> Compliance Report
"""

from __future__ import annotations

import html as html_lib
import importlib.metadata
import io
import json
import os
import re
import shutil
import sqlite3
import subprocess
from datetime import datetime, timezone
from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = os.getenv("LICENSE_DB_PATH", "license_compliance_history.db")
SYFT_BIN = shutil.which("syft")

STATUS_ORDER = ["BLOCK", "REVIEW", "APPROVED"]
STATUS_COLORS = {
    "BLOCK": "#dc2626",
    "REVIEW": "#d97706",
    "APPROVED": "#15803d",
}
CATEGORY_COLORS = {
    "Permissive": "#15803d",
    "Weak Copyleft": "#d97706",
    "Strong Copyleft": "#ea580c",
    "Network Copyleft": "#dc2626",
    "Source-Available / Proprietary": "#7c3aed",
    "Unknown / Missing": "#475569",
}

# ---------------------------------------------------------------------------
# SPDX License Taxonomy & Obligations Knowledge Base
# ---------------------------------------------------------------------------
SPDX_CATALOG: Dict[str, Dict[str, str]] = {
    "MIT": {
        "name": "MIT License",
        "category": "Permissive",
        "obligation": "Retain copyright and license notice in distributed copies.",
        "osi_approved": "Yes",
    },
    "MIT-0": {
        "name": "MIT No Attribution",
        "category": "Permissive",
        "obligation": "No attribution required; unrestricted commercial use.",
        "osi_approved": "Yes",
    },
    "Apache-2.0": {
        "name": "Apache License 2.0",
        "category": "Permissive",
        "obligation": "Preserve NOTICE/license files and document modifications; includes explicit patent grant.",
        "osi_approved": "Yes",
    },
    "BSD-3-Clause": {
        "name": "BSD 3-Clause License",
        "category": "Permissive",
        "obligation": "Retain copyright notice and do not use contributor names for endorsement.",
        "osi_approved": "Yes",
    },
    "BSD-2-Clause": {
        "name": "BSD 2-Clause License",
        "category": "Permissive",
        "obligation": "Retain copyright notice and disclaimer in source/binary distributions.",
        "osi_approved": "Yes",
    },
    "ISC": {
        "name": "ISC License",
        "category": "Permissive",
        "obligation": "Retain copyright and permission notice.",
        "osi_approved": "Yes",
    },
    "PSF-2.0": {
        "name": "Python Software Foundation License 2.0",
        "category": "Permissive",
        "obligation": "Retain copyright notice and note changes if redistributing modified code.",
        "osi_approved": "Yes",
    },
    "MPL-2.0": {
        "name": "Mozilla Public License 2.0",
        "category": "Weak Copyleft",
        "obligation": "File-level copyleft: modifications to MPL-licensed files must be disclosed under MPL-2.0.",
        "osi_approved": "Yes",
    },
    "LGPL-2.1-only": {
        "name": "GNU Lesser General Public License v2.1",
        "category": "Weak Copyleft",
        "obligation": "Allow relinking of the LGPL library and provide library source code on distribution.",
        "osi_approved": "Yes",
    },
    "LGPL-3.0-only": {
        "name": "GNU Lesser General Public License v3.0",
        "category": "Weak Copyleft",
        "obligation": "Dynamic linking / relinking compliance and library source availability on distribution.",
        "osi_approved": "Yes",
    },
    "GPL-2.0-only": {
        "name": "GNU General Public License v2.0",
        "category": "Strong Copyleft",
        "obligation": "Distributing combined/derivative software may require releasing full application source under GPL-2.0.",
        "osi_approved": "Yes",
    },
    "GPL-3.0-only": {
        "name": "GNU General Public License v3.0",
        "category": "Strong Copyleft",
        "obligation": "Strong copyleft + anti-tivoization + patent grant; distributed derivative works must be GPL-3.0.",
        "osi_approved": "Yes",
    },
    "AGPL-3.0-only": {
        "name": "GNU Affero General Public License v3.0",
        "category": "Network Copyleft",
        "obligation": "Even SaaS/network interaction over a server triggers full source-code disclosure under AGPL-3.0.",
        "osi_approved": "Yes",
    },
    "SSPL-1.0": {
        "name": "Server Side Public License v1.0",
        "category": "Source-Available / Proprietary",
        "obligation": "Non-OSI license requiring full service management stack disclosure if offered as a service.",
        "osi_approved": "No",
    },
    "BUSL-1.1": {
        "name": "Business Source License 1.1",
        "category": "Source-Available / Proprietary",
        "obligation": "Source-available license restricting competing production/commercial use until change date.",
        "osi_approved": "No",
    },
    "UNLICENSED": {
        "name": "Proprietary / Unlicensed",
        "category": "Source-Available / Proprietary",
        "obligation": "All rights reserved; commercial reuse prohibited without explicit written license.",
        "osi_approved": "No",
    },
    "UNKNOWN": {
        "name": "Missing or Unidentified License",
        "category": "Unknown / Missing",
        "obligation": "No verifiable SPDX license declared; default copyright law prohibits redistribution without permission.",
        "osi_approved": "No",
    },
}

# ---------------------------------------------------------------------------
# Company License Compliance Policy Profiles
# ---------------------------------------------------------------------------
POLICY_PROFILES: Dict[str, Dict[str, Any]] = {
    "Commercial Proprietary Software (Strict)": {
        "description": (
            "Distributing closed-source commercial software to customers. "
            "Blocks Strong Copyleft (GPL), Network Copyleft (AGPL), Source-Available, and Unknown licenses; "
            "flags Weak Copyleft (LGPL/MPL) for legal/architecture review."
        ),
        "rules": {
            "Permissive": "APPROVED",
            "Weak Copyleft": "REVIEW",
            "Strong Copyleft": "BLOCK",
            "Network Copyleft": "BLOCK",
            "Source-Available / Proprietary": "BLOCK",
            "Unknown / Missing": "BLOCK",
        },
    },
    "SaaS / Cloud Web Service": {
        "description": (
            "Hosted backend/web service where software is not shipped as customer binaries. "
            "Blocks AGPL (network copyleft), SSPL/BUSL, and Unknown licenses; flags GPL/LGPL for review."
        ),
        "rules": {
            "Permissive": "APPROVED",
            "Weak Copyleft": "APPROVED",
            "Strong Copyleft": "REVIEW",
            "Network Copyleft": "BLOCK",
            "Source-Available / Proprietary": "BLOCK",
            "Unknown / Missing": "BLOCK",
        },
    },
    "Internal Enterprise Tooling": {
        "description": (
            "Strictly internal ERP/DevOps utilities with zero external distribution. "
            "Allows Permissive & Weak Copyleft; reviews GPL/AGPL to ensure no external release; blocks Unknown licenses."
        ),
        "rules": {
            "Permissive": "APPROVED",
            "Weak Copyleft": "APPROVED",
            "Strong Copyleft": "REVIEW",
            "Network Copyleft": "REVIEW",
            "Source-Available / Proprietary": "REVIEW",
            "Unknown / Missing": "BLOCK",
        },
    },
    "Permissive-Only Open Source Project": {
        "description": (
            "MIT/Apache-2.0 open-source library policy requiring strictly permissive dependencies only."
        ),
        "rules": {
            "Permissive": "APPROVED",
            "Weak Copyleft": "BLOCK",
            "Strong Copyleft": "BLOCK",
            "Network Copyleft": "BLOCK",
            "Source-Available / Proprietary": "BLOCK",
            "Unknown / Missing": "BLOCK",
        },
    },
}

# ---------------------------------------------------------------------------
# Curated Package License & Alternative Suggestions Registry
# ---------------------------------------------------------------------------
PACKAGE_KNOWLEDGE_BASE: Dict[str, Dict[str, str]] = {
    # Python ecosystem
    "fastapi": {"spdx": "MIT", "ecosystem": "pypi"},
    "pydantic": {"spdx": "MIT", "ecosystem": "pypi"},
    "uvicorn": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "requests": {"spdx": "Apache-2.0", "ecosystem": "pypi"},
    "streamlit": {"spdx": "Apache-2.0", "ecosystem": "pypi"},
    "pandas": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "numpy": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "plotly": {"spdx": "MIT", "ecosystem": "pypi"},
    "scikit-learn": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "sqlalchemy": {"spdx": "MIT", "ecosystem": "pypi"},
    "openpyxl": {"spdx": "MIT", "ecosystem": "pypi"},
    "pypdf": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "pdfplumber": {"spdx": "MIT", "ecosystem": "pypi"},
    "python-docx": {"spdx": "MIT", "ecosystem": "pypi"},
    "pymysql": {"spdx": "MIT", "ecosystem": "pypi"},
    "charset-normalizer": {"spdx": "MIT", "ecosystem": "pypi"},
    "cryptography": {"spdx": "Apache-2.0 OR BSD-3-Clause", "ecosystem": "pypi"},
    "pytest": {"spdx": "MIT", "ecosystem": "pypi"},
    "packaging": {"spdx": "Apache-2.0 OR BSD-2-Clause", "ecosystem": "pypi"},
    "chardet": {"spdx": "LGPL-2.1-only", "ecosystem": "pypi"},
    "psycopg2-binary": {"spdx": "LGPL-3.0-only", "ecosystem": "pypi"},
    "pyside6": {"spdx": "LGPL-3.0-only", "ecosystem": "pypi"},
    "certifi": {"spdx": "MPL-2.0", "ecosystem": "pypi"},
    "mysqlclient": {"spdx": "GPL-2.0-only", "ecosystem": "pypi"},
    "pyqt5": {"spdx": "GPL-3.0-only", "ecosystem": "pypi"},
    "pygobject": {"spdx": "LGPL-2.1-only", "ecosystem": "pypi"},
    "pymupdf": {"spdx": "AGPL-3.0-only", "ecosystem": "pypi"},
    "reportlab": {"spdx": "BSD-3-Clause", "ecosystem": "pypi"},
    "gpl-erp-scheduler": {"spdx": "GPL-3.0-only", "ecosystem": "pypi"},
    "custom-erp-utils": {"spdx": "UNKNOWN", "ecosystem": "pypi"},
    "internal-legacy-parser": {"spdx": "UNKNOWN", "ecosystem": "pypi"},
    # Node / npm ecosystem
    "express": {"spdx": "MIT", "ecosystem": "npm"},
    "react": {"spdx": "MIT", "ecosystem": "npm"},
    "react-dom": {"spdx": "MIT", "ecosystem": "npm"},
    "axios": {"spdx": "MIT", "ecosystem": "npm"},
    "lodash": {"spdx": "MIT", "ecosystem": "npm"},
    "zod": {"spdx": "MIT", "ecosystem": "npm"},
    "typescript": {"spdx": "Apache-2.0", "ecosystem": "npm"},
    "dayjs": {"spdx": "MIT", "ecosystem": "npm"},
    "pdf-lib": {"spdx": "MIT", "ecosystem": "npm"},
    "nodemailer": {"spdx": "MIT-0", "ecosystem": "npm"},
    "mozilla-pdf-viewer": {"spdx": "Apache-2.0", "ecosystem": "npm"},
    "sharp": {"spdx": "Apache-2.0", "ecosystem": "npm"},
    "itext-js": {"spdx": "AGPL-3.0-only", "ecosystem": "npm"},
    "node-gpl-mailer": {"spdx": "GPL-3.0-only", "ecosystem": "npm"},
    "mongodb-community-driver": {"spdx": "SSPL-1.0", "ecosystem": "npm"},
    "legacy-barcode-sdk": {"spdx": "UNKNOWN", "ecosystem": "npm"},
}

ALTERNATIVE_SUGGESTIONS: Dict[str, List[Dict[str, str]]] = {
    "mysqlclient": [
        {"package": "PyMySQL", "spdx": "MIT", "notes": "Pure-Python MySQL driver with permissive MIT license."},
        {"package": "aiomysql", "spdx": "MIT", "notes": "Async Python MySQL driver built on PyMySQL."},
    ],
    "pymupdf": [
        {"package": "pypdf", "spdx": "BSD-3-Clause", "notes": "Permissive BSD PDF text/page parser with no AGPL trigger."},
        {"package": "pdfplumber", "spdx": "MIT", "notes": "MIT-licensed table and layout PDF extractor."},
    ],
    "pyqt5": [
        {"package": "PySide6", "spdx": "LGPL-3.0-only", "notes": "Official Qt for Python bindings under weaker LGPL-3.0."},
        {"package": "Streamlit / NiceGUI", "spdx": "Apache-2.0 / MIT", "notes": "Web UI alternative with permissive licensing."},
    ],
    "chardet": [
        {"package": "charset-normalizer", "spdx": "MIT", "notes": "Drop-in MIT-licensed encoding detector used by requests."},
    ],
    "psycopg2-binary": [
        {"package": "pg8000", "spdx": "BSD-3-Clause", "notes": "Pure-Python PostgreSQL driver under BSD-3-Clause."},
        {"package": "asyncpg", "spdx": "Apache-2.0", "notes": "High-performance async PostgreSQL driver under Apache-2.0."},
    ],
    "gpl-erp-scheduler": [
        {"package": "APScheduler", "spdx": "MIT", "notes": "Permissive MIT-licensed Python job scheduler."},
    ],
    "itext-js": [
        {"package": "pdf-lib", "spdx": "MIT", "notes": "Permissive MIT PDF generation and manipulation library for Node.js."},
        {"package": "pdfkit", "spdx": "MIT", "notes": "MIT-licensed Node.js PDF generator."},
    ],
    "node-gpl-mailer": [
        {"package": "nodemailer", "spdx": "MIT-0", "notes": "Widely adopted Node.js email library under MIT-0."},
    ],
    "mongodb-community-driver": [
        {"package": "pg (node-postgres)", "spdx": "MIT", "notes": "PostgreSQL + JSONB alternative under permissive MIT license."},
    ],
}


# ---------------------------------------------------------------------------
# Pydantic Data Models
# ---------------------------------------------------------------------------
class PackageFinding(BaseModel):
    package_name: str
    version: str
    ecosystem: str
    raw_license: str
    spdx_id: str
    license_category: str
    policy_status: str  # APPROVED, REVIEW, BLOCK
    risk_score: int  # 0 to 100
    obligation_summary: str
    identification_source: str
    alternatives: List[Dict[str, str]] = Field(default_factory=list)


class ComplianceReport(BaseModel):
    scan_id: str
    source_name: str
    source_format: str
    scanner_engine: str
    policy_name: str
    scanned_at: str
    compliance_score: float
    release_gate: str  # RELEASE_APPROVED, LEGAL_REVIEW_REQUIRED, BLOCK_RELEASE
    total_packages: int
    status_counts: Dict[str, int] = Field(default_factory=dict)
    category_counts: Dict[str, int] = Field(default_factory=dict)
    unknown_count: int = 0
    packages: List[PackageFinding] = Field(default_factory=list)
    ai_analysis: str = ""
    ai_source: str = "Deterministic Fallback"
    engine_notes: List[str] = Field(default_factory=list)


# ---------------------------------------------------------------------------
# Built-In Demo Dependency Manifests
# ---------------------------------------------------------------------------
DEMO_MANIFESTS: Dict[str, Dict[str, str]] = {
    "ERP Backend — requirements.txt (Mixed Risks)": {
        "filename": "requirements.txt",
        "format": "requirements.txt",
        "description": (
            "Manufacturing ERP Python backend mixing permissive libraries (FastAPI, Pandas) with "
            "GPL-2.0 (mysqlclient), AGPL-3.0 (PyMuPDF), GPL-3.0 (PyQt5), LGPL-2.1 (chardet), "
            "and an undeclared internal package (custom-erp-utils)."
        ),
        "content": """# Manufacturing ERP Backend Dependencies
fastapi==0.115.6
pydantic==2.9.2
requests==2.32.3
pandas==2.2.3
sqlalchemy==2.0.36
openpyxl==3.1.5
chardet==5.2.0
psycopg2-binary==2.9.9
mysqlclient==2.2.4
PyMuPDF==1.24.10
PyQt5==5.15.11
custom-erp-utils==0.4.1
""",
    },
    "Web Storefront — package-lock.json (npm v3 Audit)": {
        "filename": "package-lock.json",
        "format": "package-lock.json",
        "description": (
            "Node.js npm v3 lockfile containing MIT packages alongside AGPL-3.0 (itext-js), "
            "GPL-3.0 (node-gpl-mailer), SSPL-1.0 (mongodb-community-driver), and a package "
            "missing its license metadata (legacy-barcode-sdk)."
        ),
        "content": json.dumps(
            {
                "name": "erp-customer-storefront",
                "version": "2.4.0",
                "lockfileVersion": 3,
                "packages": {
                    "": {"name": "erp-customer-storefront", "version": "2.4.0", "license": "UNLICENSED"},
                    "node_modules/express": {"version": "4.21.1", "license": "MIT"},
                    "node_modules/react": {"version": "18.3.1", "license": "MIT"},
                    "node_modules/axios": {"version": "1.7.7", "license": "MIT"},
                    "node_modules/zod": {"version": "3.23.8", "license": "MIT"},
                    "node_modules/mozilla-pdf-viewer": {"version": "4.5.136", "license": "Apache-2.0"},
                    "node_modules/itext-js": {"version": "1.8.0", "license": "AGPL-3.0-only"},
                    "node_modules/node-gpl-mailer": {"version": "2.1.3", "license": "GPL-3.0-only"},
                    "node_modules/mongodb-community-driver": {"version": "6.9.0", "license": "SSPL-1.0"},
                    "node_modules/legacy-barcode-sdk": {"version": "0.9.2"},
                },
            },
            indent=2,
        ),
    },
    "Clean Permissive Microservice — requirements.txt (Compliant)": {
        "filename": "requirements-clean.txt",
        "format": "requirements.txt",
        "description": (
            "Remediated Python microservice where GPL/AGPL/LGPL dependencies were replaced with "
            "permissive MIT/Apache-2.0/BSD-3-Clause equivalents — passes all company policies at 100/100."
        ),
        "content": """# Clean Permissive ERP Microservice
fastapi==0.115.6
pydantic==2.9.2
uvicorn==0.32.0
requests==2.32.3
PyMySQL==1.1.1
pypdf==5.1.0
charset-normalizer==3.4.0
openpyxl==3.1.5
""",
    },
}


# ---------------------------------------------------------------------------
# SPDX Normalization & Expression Evaluator
# ---------------------------------------------------------------------------
def _normalize_single_token(raw: str) -> str:
    s = raw.strip().strip("()").strip()
    if not s or s.upper() in {"NONE", "UNKNOWN", "N/A", "NOASSERTION", "NULL"}:
        return "UNKNOWN"
    low = s.lower()

    # Exact SPDX key match (case-insensitive)
    for spdx_key in SPDX_CATALOG:
        if low == spdx_key.lower():
            return spdx_key

    # Common aliases & PyPI Trove classifier patterns
    if "agpl" in low or "affero" in low:
        return "AGPL-3.0-only"
    if "lgpl" in low or "lesser general public" in low:
        return "LGPL-3.0-only" if "3" in low else "LGPL-2.1-only"
    if "gpl" in low or "general public license" in low:
        return "GPL-2.0-only" if "2" in low and "3" not in low else "GPL-3.0-only"
    if "sspl" in low or "server side public" in low:
        return "SSPL-1.0"
    if "busl" in low or "business source" in low:
        return "BUSL-1.1"
    if "mpl" in low or "mozilla public" in low:
        return "MPL-2.0"
    if "apache" in low:
        return "Apache-2.0"
    if "mit-0" in low or "no attribution" in low:
        return "MIT-0"
    if "mit" in low:
        return "MIT"
    if "bsd" in low:
        return "BSD-2-Clause" if "2" in low else "BSD-3-Clause"
    if "isc" in low:
        return "ISC"
    if "psf" in low or "python software foundation" in low:
        return "PSF-2.0"
    if "unlicensed" in low or "proprietary" in low or "commercial" in low:
        return "UNLICENSED"
    return "UNKNOWN"


CATEGORY_STRICTNESS = {
    "Permissive": 1,
    "Weak Copyleft": 2,
    "Strong Copyleft": 3,
    "Network Copyleft": 4,
    "Source-Available / Proprietary": 5,
    "Unknown / Missing": 6,
}


def normalize_spdx_expression(raw_license: str) -> Tuple[str, str, str]:
    """
    Normalize a raw license string or compound SPDX expression (OR / AND).
    Returns (canonical_spdx, effective_category, obligation_summary).
    - For `A OR B` (dual license), the most permissive option can be elected.
    - For `A AND B` (combined obligations), the strictest obligation governs.
    """
    cleaned = (raw_license or "").strip()
    if not cleaned:
        meta = SPDX_CATALOG["UNKNOWN"]
        return "UNKNOWN", meta["category"], meta["obligation"]

    if " OR " in cleaned:
        parts = [_normalize_single_token(p) for p in cleaned.split(" OR ")]
        best = min(
            parts,
            key=lambda p: CATEGORY_STRICTNESS.get(
                SPDX_CATALOG.get(p, SPDX_CATALOG["UNKNOWN"])["category"], 99
            ),
        )
        meta = SPDX_CATALOG.get(best, SPDX_CATALOG["UNKNOWN"])
        return (
            " OR ".join(parts),
            meta["category"],
            f"Dual-licensed ({' OR '.join(parts)}): organization may elect {best}. {meta['obligation']}",
        )

    if " AND " in cleaned:
        parts = [_normalize_single_token(p) for p in cleaned.split(" AND ")]
        strictest = max(
            parts,
            key=lambda p: CATEGORY_STRICTNESS.get(
                SPDX_CATALOG.get(p, SPDX_CATALOG["UNKNOWN"])["category"], 99
            ),
        )
        meta = SPDX_CATALOG.get(strictest, SPDX_CATALOG["UNKNOWN"])
        return (
            " AND ".join(parts),
            meta["category"],
            f"Multi-licensed ({' AND '.join(parts)}): strictest term ({strictest}) governs. {meta['obligation']}",
        )

    spdx_id = _normalize_single_token(cleaned)
    meta = SPDX_CATALOG.get(spdx_id, SPDX_CATALOG["UNKNOWN"])
    return spdx_id, meta["category"], meta["obligation"]


# ---------------------------------------------------------------------------
# License Lookup Helpers (Local importlib.metadata + Curated KB + Optional PyPI)
# ---------------------------------------------------------------------------
def _lookup_local_python_license(pkg_name: str) -> Optional[str]:
    try:
        dist = importlib.metadata.distribution(pkg_name)
    except importlib.metadata.PackageNotFoundError:
        return None
    meta = dist.metadata
    lic_expr = meta.get("License-Expression")
    if lic_expr and lic_expr.strip():
        return lic_expr.strip()
    lic = meta.get("License")
    if lic and lic.strip() and len(lic.strip()) < 120 and lic.strip().upper() != "UNKNOWN":
        return lic.strip()
    for clf in meta.get_all("Classifier") or []:
        if clf.startswith("License ::"):
            return clf.split("::")[-1].strip()
    return None


def _lookup_pypi_license(pkg_name: str, timeout_sec: int = 4) -> Optional[str]:
    try:
        r = requests.get(f"https://pypi.org/pypi/{pkg_name}/json", timeout=timeout_sec)
        if r.status_code != 200:
            return None
        info = r.json().get("info", {})
        if info.get("license_expression"):
            return str(info["license_expression"]).strip()
        if info.get("license") and len(str(info["license"])) < 120:
            return str(info["license"]).strip()
        for clf in info.get("classifiers") or []:
            if clf.startswith("License ::"):
                return clf.split("::")[-1].strip()
    except Exception:
        pass
    return None


def identify_package_license(
    pkg_name: str,
    ecosystem: str,
    declared_license: Optional[str] = None,
    allow_online_pypi: bool = False,
) -> Tuple[str, str]:
    """Return (raw_license_string, identification_source)."""
    if declared_license and declared_license.strip() and declared_license.strip().upper() not in {"NONE", "NOASSERTION"}:
        return declared_license.strip(), "Manifest / SBOM Metadata"

    key = pkg_name.lower().strip()
    if key in PACKAGE_KNOWLEDGE_BASE:
        return PACKAGE_KNOWLEDGE_BASE[key]["spdx"], "SPDX Curated Registry"

    if ecosystem == "pypi":
        local_lic = _lookup_local_python_license(pkg_name)
        if local_lic:
            return local_lic, "Local Python Metadata (importlib)"
        if allow_online_pypi:
            pypi_lic = _lookup_pypi_license(pkg_name)
            if pypi_lic:
                return pypi_lic, "Live PyPI Metadata"

    return "", "Missing / Unidentified"


# ---------------------------------------------------------------------------
# Dependency Parsers (requirements.txt, package-lock.json, SPDX JSON, Local Env, Syft)
# ---------------------------------------------------------------------------
def parse_requirements_txt(text: str) -> List[Dict[str, str]]:
    pkgs: List[Dict[str, str]] = []
    for raw_line in text.splitlines():
        line = raw_line.split("#", 1)[0].strip()
        if not line or line.startswith(("-", "--", "git+", "http://", "https://")):
            continue
        m = re.match(r"^([A-Za-z0-9_.-]+)(?:\[[^\]]+\])?\s*([=<>!~]=?.*)?$", line)
        if not m:
            continue
        name = m.group(1).strip()
        ver = (m.group(2) or "unpinned").strip()
        pkgs.append({"name": name, "version": ver, "ecosystem": "pypi", "declared_license": ""})
    return pkgs


def parse_package_lock_json(text: str) -> List[Dict[str, str]]:
    data = json.loads(text)
    pkgs: List[Dict[str, str]] = []
    seen = set()

    # npm lockfile v2 / v3 ("packages")
    if isinstance(data.get("packages"), dict):
        for path_key, info in data["packages"].items():
            if not path_key or not isinstance(info, dict):
                continue  # skip root project ""
            name = info.get("name") or path_key.split("node_modules/")[-1]
            ver = str(info.get("version") or "unknown")
            lic = info.get("license") or ""
            if isinstance(lic, dict):
                lic = lic.get("type") or ""
            sig = (name.lower(), ver)
            if sig in seen:
                continue
            seen.add(sig)
            pkgs.append(
                {
                    "name": name,
                    "version": ver,
                    "ecosystem": "npm",
                    "declared_license": str(lic),
                }
            )

    # npm lockfile v1 fallback ("dependencies")
    elif isinstance(data.get("dependencies"), dict):
        for name, info in data["dependencies"].items():
            if not isinstance(info, dict):
                continue
            ver = str(info.get("version") or "unknown")
            lic = str(info.get("license") or "")
            pkgs.append({"name": name, "version": ver, "ecosystem": "npm", "declared_license": lic})

    return pkgs


def parse_spdx_json(text: str) -> List[Dict[str, str]]:
    """Parse SPDX 2.3 JSON SBOM (including output produced by Anchore Syft)."""
    data = json.loads(text)
    pkgs: List[Dict[str, str]] = []
    for item in data.get("packages", []):
        if not isinstance(item, dict):
            continue
        name = str(item.get("name") or "").strip()
        if not name:
            continue
        ver = str(item.get("versionInfo") or "unknown")
        lic = item.get("licenseConcluded") or item.get("licenseDeclared") or ""
        if str(lic).upper() in {"NOASSERTION", "NONE"}:
            lic = ""
        eco = "sbom"
        for ref in item.get("externalRefs") or []:
            loc = str(ref.get("referenceLocator") or "")
            if loc.startswith("pkg:pypi/"):
                eco = "pypi"
            elif loc.startswith("pkg:npm/"):
                eco = "npm"
        pkgs.append({"name": name, "version": ver, "ecosystem": eco, "declared_license": str(lic)})
    return pkgs


def scan_local_python_env(max_packages: int = 40) -> List[Dict[str, str]]:
    """Inspect actually installed packages in the current Python environment."""
    pkgs: List[Dict[str, str]] = []
    seen = set()
    for dist in sorted(
        importlib.metadata.distributions(),
        key=lambda d: (d.metadata.get("Name") or "").lower(),
    ):
        name = (dist.metadata.get("Name") or "").strip()
        if not name or name.lower() in seen:
            continue
        seen.add(name.lower())
        lic = _lookup_local_python_license(name) or ""
        pkgs.append(
            {
                "name": name,
                "version": dist.version or "unknown",
                "ecosystem": "pypi",
                "declared_license": lic,
            }
        )
        if len(pkgs) >= max_packages:
            break
    return pkgs


def run_syft_sbom_scan(target_dir: str) -> Tuple[Optional[str], str]:
    """Run Anchore Syft CLI (`syft <dir> -o spdx-json`) if installed on PATH."""
    if not SYFT_BIN:
        return None, "Syft CLI not found on PATH; using Native Dependency Parser + SPDX Normalizer."
    try:
        proc = subprocess.run(
            [SYFT_BIN, target_dir, "-o", "spdx-json"],
            capture_output=True,
            text=True,
            timeout=45,
            check=False,
        )
        if proc.returncode == 0 and proc.stdout.strip():
            return proc.stdout, f"Executed Syft SBOM scan via `{SYFT_BIN}`."
        return None, f"Syft exited with code {proc.returncode}; fell back to native parser."
    except Exception as exc:
        return None, f"Syft invocation failed ({exc}); fell back to native parser."


# ---------------------------------------------------------------------------
# Compliance Evaluation Engine
# ---------------------------------------------------------------------------
def _suggest_alternatives(pkg_name: str, category: str, status: str) -> List[Dict[str, str]]:
    if status == "APPROVED":
        return []
    key = pkg_name.lower().strip()
    if key in ALTERNATIVE_SUGGESTIONS:
        return ALTERNATIVE_SUGGESTIONS[key]
    if category == "Unknown / Missing":
        return [
            {
                "package": "Manual Upstream License Audit",
                "spdx": "VERIFY",
                "notes": "Inspect repository LICENSE/COPYING file or replace with an OSI-approved permissive library.",
            }
        ]
    return [
        {
            "package": "Permissive Ecosystem Alternative",
            "spdx": "MIT / Apache-2.0 / BSD-3-Clause",
            "notes": f"Review OSI permissive replacements for `{pkg_name}` or obtain written commercial dual-license approval.",
        }
    ]


def evaluate_compliance(
    raw_packages: List[Dict[str, str]],
    source_name: str,
    source_format: str,
    policy_name: str,
    scanner_engine: str = "Native Parser + SPDX Policy Engine",
    allow_online_pypi: bool = False,
    engine_notes: Optional[List[str]] = None,
) -> ComplianceReport:
    policy = POLICY_PROFILES.get(policy_name, POLICY_PROFILES["Commercial Proprietary Software (Strict)"])
    rules = policy["rules"]

    findings: List[PackageFinding] = []
    status_counts = {s: 0 for s in STATUS_ORDER}
    category_counts: Dict[str, int] = {}
    unknown_count = 0
    penalty = 0

    for item in raw_packages:
        name = item["name"]
        version = item.get("version", "unknown")
        eco = item.get("ecosystem", "pypi")
        declared = item.get("declared_license", "")

        raw_lic, id_source = identify_package_license(
            name, eco, declared_license=declared, allow_online_pypi=allow_online_pypi
        )
        spdx_id, category, obligation = normalize_spdx_expression(raw_lic)
        verdict = rules.get(category, "REVIEW")

        if spdx_id == "UNKNOWN" or category == "Unknown / Missing":
            unknown_count += 1

        if verdict == "BLOCK":
            risk_score = 90 if category in {"Network Copyleft", "Unknown / Missing"} else 80
            penalty += 22
        elif verdict == "REVIEW":
            risk_score = 45
            penalty += 9
        else:
            risk_score = 5

        status_counts[verdict] = status_counts.get(verdict, 0) + 1
        category_counts[category] = category_counts.get(category, 0) + 1

        findings.append(
            PackageFinding(
                package_name=name,
                version=version,
                ecosystem=eco,
                raw_license=raw_lic or "(missing)",
                spdx_id=spdx_id,
                license_category=category,
                policy_status=verdict,
                risk_score=risk_score,
                obligation_summary=obligation,
                identification_source=id_source,
                alternatives=_suggest_alternatives(name, category, verdict),
            )
        )

    rank = {s: i for i, s in enumerate(STATUS_ORDER)}
    findings.sort(key=lambda f: (rank.get(f.policy_status, 99), -f.risk_score, f.package_name.lower()))

    score = max(0.0, round(100.0 - penalty, 1)) if findings else 100.0
    if status_counts["BLOCK"] > 0:
        gate = "BLOCK_RELEASE"
    elif status_counts["REVIEW"] > 0:
        gate = "LEGAL_REVIEW_REQUIRED"
    else:
        gate = "RELEASE_APPROVED"

    scan_id = f"LIC-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"
    return ComplianceReport(
        scan_id=scan_id,
        source_name=source_name,
        source_format=source_format,
        scanner_engine=scanner_engine,
        policy_name=policy_name,
        scanned_at=datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC"),
        compliance_score=score,
        release_gate=gate,
        total_packages=len(findings),
        status_counts=status_counts,
        category_counts=category_counts,
        unknown_count=unknown_count,
        packages=findings,
        engine_notes=engine_notes or [],
    )


# ---------------------------------------------------------------------------
# Local Ollama (Qwen3) AI Compliance Analyst + Deterministic Fallback
# ---------------------------------------------------------------------------
def build_deterministic_compliance_brief(report: ComplianceReport) -> str:
    flagged = [p for p in report.packages if p.policy_status != "APPROVED"]
    if not flagged:
        return (
            f"### Open-Source License Compliance Brief — {report.source_name}\n\n"
            f"- **Release Gate:** `{report.release_gate}` | **Compliance Score:** `{report.compliance_score}/100`\n"
            f"- **Policy Applied:** `{report.policy_name}`\n"
            f"- **Summary:** All **{report.total_packages}** scanned dependencies use policy-approved "
            f"licenses with zero missing or conflicting SPDX declarations.\n\n"
            "**Pre-Release Hygiene Checklist:**\n"
            "1. Bundle a generated `THIRD_PARTY_NOTICES.txt` / SPDX SBOM alongside release artifacts.\n"
            "2. Re-run this compliance check automatically in CI whenever `requirements.txt` or `package-lock.json` changes."
        )

    lines = []
    for idx, p in enumerate(flagged[:8], start=1):
        alt_text = (
            ", ".join(f"`{a['package']}` ({a['spdx']})" for a in p.alternatives)
            if p.alternatives
            else "Manual legal review"
        )
        lines.append(
            f"{idx}. **[{p.policy_status}] `{p.package_name}` (`{p.version}`)** — SPDX `{p.spdx_id}` "
            f"(*{p.license_category}*): {p.obligation_summary} **Review alternatives:** {alt_text}."
        )
    return (
        f"### Open-Source License Compliance Brief — {report.source_name}\n\n"
        f"- **Release Gate:** `{report.release_gate}` | **Compliance Score:** `{report.compliance_score}/100`\n"
        f"- **Policy Applied:** `{report.policy_name}`\n"
        f"- **Summary:** `{report.status_counts.get('BLOCK', 0)}` blocked, "
        f"`{report.status_counts.get('REVIEW', 0)}` flagged for review, and "
        f"`{report.unknown_count}` missing/unknown license(s) out of `{report.total_packages}` packages.\n\n"
        f"#### Flagged Licensing Risks & Recommended Alternatives\n" + "\n".join(lines) + "\n\n"
        "> *DevSecOps Notice: Automated license analysis accelerates pre-release triage and does not constitute formal legal advice. "
        "Confirm final disposition with legal/compliance counsel before external release.*"
    )


def generate_ai_compliance_analysis(report: ComplianceReport) -> Tuple[str, str]:
    flagged = [p for p in report.packages if p.policy_status != "APPROVED"]
    if not flagged:
        return build_deterministic_compliance_brief(report), "Deterministic Grounded Check (0 Conflicts)"

    payload = [
        {
            "package": p.package_name,
            "version": p.version,
            "spdx": p.spdx_id,
            "category": p.license_category,
            "policy_status": p.policy_status,
            "obligation": p.obligation_summary,
            "suggested_alternatives": p.alternatives,
        }
        for p in flagged[:10]
    ]

    prompt = (
        "You are a Principal DevSecOps & Open-Source License Compliance Engineer. "
        "Analyze ONLY the verified dependency findings in the JSON below against the stated company policy. "
        "Do NOT invent packages or licenses. Provide: "
        "(1) Executive Release Verdict, (2) Plain-English explanation of each license risk (distribution/SaaS obligations), "
        "(3) Recommended alternative packages to review, and (4) A one-line note that final sign-off requires legal counsel.\n\n"
        f"Manifest: {report.source_name}\n"
        f"Policy: {report.policy_name}\n"
        f"Release Gate: {report.release_gate} (Score: {report.compliance_score}/100)\n"
        f"Verified Flagged Dependencies JSON:\n{json.dumps(payload, indent=2)}"
    )

    try:
        res = requests.post(
            OLLAMA_URL,
            json={
                "model": MODEL_NAME,
                "messages": [{"role": "user", "content": prompt}],
                "stream": False,
                "options": {"temperature": 0.2},
            },
            timeout=25,
        )
        res.raise_for_status()
        content = res.json().get("message", {}).get("content", "").strip()
        content = re.sub(r"<think>.*?</think>", "", content, flags=re.DOTALL).strip()
        if content:
            return content, f"Ollama ({MODEL_NAME})"
    except Exception:
        pass

    return build_deterministic_compliance_brief(report), "Deterministic Grounded Fallback (Ollama Offline)"


def generate_single_package_ai_review(pkg: PackageFinding, policy_name: str) -> Tuple[str, str]:
    prompt = (
        "Explain the open-source licensing risk for this single software dependency in 3 short bullets "
        "(License Risk, Impact Under Company Policy, Suggested Alternative to Review). Do not invent facts.\n\n"
        f"Company Policy: {policy_name}\n"
        f"Package: {pkg.package_name} ({pkg.version})\n"
        f"SPDX License: {pkg.spdx_id} ({pkg.license_category})\n"
        f"Policy Verdict: {pkg.policy_status}\n"
        f"Obligation: {pkg.obligation_summary}\n"
        f"Known Alternatives: {json.dumps(pkg.alternatives)}"
    )
    try:
        res = requests.post(
            OLLAMA_URL,
            json={
                "model": MODEL_NAME,
                "messages": [{"role": "user", "content": prompt}],
                "stream": False,
                "options": {"temperature": 0.15},
            },
            timeout=20,
        )
        res.raise_for_status()
        content = res.json().get("message", {}).get("content", "").strip()
        content = re.sub(r"<think>.*?</think>", "", content, flags=re.DOTALL).strip()
        if content:
            return content, f"Ollama ({MODEL_NAME})"
    except Exception:
        pass

    alt_str = (
        "; ".join(f"{a['package']} ({a['spdx']}) — {a['notes']}" for a in pkg.alternatives)
        if pkg.alternatives
        else "No replacement required."
    )
    fallback = (
        f"- **License Risk (`{pkg.spdx_id}` / {pkg.license_category}):** {pkg.obligation_summary}\n"
        f"- **Policy Impact (`{policy_name}`):** Flagged as **`{pkg.policy_status}`** (risk score `{pkg.risk_score}/100`). "
        "Review intended distribution or SaaS exposure before releasing the application.\n"
        f"- **Alternatives for Review:** {alt_str}"
    )
    return fallback, "Deterministic Grounded Fallback"


# ---------------------------------------------------------------------------
# SQLite Audit History Persistence
# ---------------------------------------------------------------------------
def init_db(db_path: str = DB_PATH) -> None:
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS license_audits (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                scan_id TEXT NOT NULL,
                scanned_at TEXT NOT NULL,
                source_name TEXT NOT NULL,
                source_format TEXT NOT NULL,
                policy_name TEXT NOT NULL,
                compliance_score REAL NOT NULL,
                release_gate TEXT NOT NULL,
                total_packages INTEGER NOT NULL,
                blocked_count INTEGER NOT NULL,
                review_count INTEGER NOT NULL,
                approved_count INTEGER NOT NULL,
                unknown_count INTEGER NOT NULL,
                report_json TEXT NOT NULL
            )
            """
        )


def save_audit_to_db(report: ComplianceReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            INSERT INTO license_audits (
                scan_id, scanned_at, source_name, source_format, policy_name,
                compliance_score, release_gate, total_packages,
                blocked_count, review_count, approved_count, unknown_count, report_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                report.scan_id,
                report.scanned_at,
                report.source_name,
                report.source_format,
                report.policy_name,
                report.compliance_score,
                report.release_gate,
                report.total_packages,
                report.status_counts.get("BLOCK", 0),
                report.status_counts.get("REVIEW", 0),
                report.status_counts.get("APPROVED", 0),
                report.unknown_count,
                report.model_dump_json(),
            ),
        )


def load_audit_history(db_path: str = DB_PATH, limit: int = 50) -> pd.DataFrame:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        return pd.read_sql_query(
            """
            SELECT scan_id, scanned_at, source_name, source_format, policy_name,
                   compliance_score, release_gate, total_packages,
                   blocked_count, review_count, approved_count, unknown_count
            FROM license_audits
            ORDER BY id DESC
            LIMIT ?
            """,
            conn,
            params=(limit,),
        )


# ---------------------------------------------------------------------------
# Report Exporters (SPDX 2.3 JSON SBOM, Standalone HTML, JSON, Excel)
# ---------------------------------------------------------------------------
def build_spdx_sbom_json(report: ComplianceReport) -> str:
    """Export an SPDX 2.3 compliant JSON SBOM document."""
    spdx_doc = {
        "spdxVersion": "SPDX-2.3",
        "dataLicense": "CC0-1.0",
        "SPDXID": "SPDXRef-DOCUMENT",
        "name": f"license-compliance-{report.source_name}",
        "documentNamespace": f"https://local.ai-series.dev/spdx/{report.scan_id}",
        "creationInfo": {
            "created": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
            "creators": [f"Tool: Day87-License-Compliance-Assistant ({report.scanner_engine})"],
        },
        "packages": [
            {
                "name": p.package_name,
                "SPDXID": f"SPDXRef-Package-{idx}",
                "versionInfo": p.version,
                "downloadLocation": "NOASSERTION",
                "filesAnalyzed": False,
                "licenseConcluded": "NOASSERTION" if p.spdx_id == "UNKNOWN" else p.spdx_id,
                "licenseDeclared": "NOASSERTION" if p.spdx_id == "UNKNOWN" else p.spdx_id,
                "externalRefs": [
                    {
                        "referenceCategory": "PACKAGE-MANAGER",
                        "referenceType": "purl",
                        "referenceLocator": f"pkg:{p.ecosystem}/{p.package_name}@{p.version}",
                    }
                ],
                "comment": f"Policy Status: {p.policy_status} ({p.license_category})",
            }
            for idx, p in enumerate(report.packages, start=1)
        ],
    }
    return json.dumps(spdx_doc, indent=2)


def build_html_compliance_report(report: ComplianceReport) -> str:
    gate_color = (
        "#15803d"
        if report.release_gate == "RELEASE_APPROVED"
        else "#d97706"
        if report.release_gate == "LEGAL_REVIEW_REQUIRED"
        else "#dc2626"
    )
    rows = []
    for p in report.packages:
        col = STATUS_COLORS.get(p.policy_status, "#475569")
        alt_html = (
            "<br>".join(
                f"<strong>{html_lib.escape(a['package'])}</strong> ({html_lib.escape(a['spdx'])})"
                for a in p.alternatives
            )
            if p.alternatives
            else "—"
        )
        rows.append(
            f"""
            <tr>
              <td><span class="badge" style="background:{col};">{html_lib.escape(p.policy_status)}</span></td>
              <td><strong>{html_lib.escape(p.package_name)}</strong><br><small>{html_lib.escape(p.version)} • {html_lib.escape(p.ecosystem)}</small></td>
              <td><code>{html_lib.escape(p.spdx_id)}</code><br><small>{html_lib.escape(p.license_category)}</small></td>
              <td>{html_lib.escape(p.obligation_summary)}</td>
              <td>{alt_html}</td>
            </tr>
            """
        )
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Open-Source License Compliance Report — {html_lib.escape(report.source_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif; color: #0f172a; background: #f8fafc; margin: 28px; }}
    .card {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    .badge {{ display: inline-block; padding: 3px 9px; border-radius: 999px; color: #ffffff; font-size: 12px; font-weight: 700; }}
    table {{ width: 100%; border-collapse: collapse; background: #ffffff; }}
    th, td {{ border: 1px solid #cbd5e1; padding: 10px; text-align: left; vertical-align: top; font-size: 13px; }}
    th {{ background: #0f172a; color: #ffffff; }}
  </style>
</head>
<body>
  <main>
    <div class="card">
      <h1>Open-Source License Compliance Report</h1>
      <p><strong>Manifest:</strong> {html_lib.escape(report.source_name)} ({html_lib.escape(report.source_format)}) |
         <strong>Policy:</strong> {html_lib.escape(report.policy_name)} |
         <strong>Scan ID:</strong> {html_lib.escape(report.scan_id)}</p>
      <p><strong>Compliance Score:</strong> {report.compliance_score}/100 &nbsp;
         <span class="badge" style="background:{gate_color};">{html_lib.escape(report.release_gate)}</span> &nbsp;
         <strong>Total Packages:</strong> {report.total_packages} |
         <strong>Blocked:</strong> {report.status_counts.get('BLOCK', 0)} |
         <strong>Unknown:</strong> {report.unknown_count}</p>
    </div>
    <div class="card">
      <h2>Dependency License Ledger &amp; Policy Findings</h2>
      <table>
        <thead>
          <tr>
            <th scope="col">Verdict</th>
            <th scope="col">Package</th>
            <th scope="col">SPDX &amp; Category</th>
            <th scope="col">Obligations &amp; Risk</th>
            <th scope="col">Alternatives for Review</th>
          </tr>
        </thead>
        <tbody>
          {"".join(rows)}
        </tbody>
      </table>
    </div>
  </main>
</body>
</html>"""


def build_excel_compliance_report(report: ComplianceReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Scan ID", "Value": report.scan_id},
            {"Metric": "Source Manifest", "Value": report.source_name},
            {"Metric": "Source Format", "Value": report.source_format},
            {"Metric": "Scanner Engine", "Value": report.scanner_engine},
            {"Metric": "Company Policy", "Value": report.policy_name},
            {"Metric": "Scanned At", "Value": report.scanned_at},
            {"Metric": "Compliance Score", "Value": report.compliance_score},
            {"Metric": "Release Gate", "Value": report.release_gate},
            {"Metric": "Total Packages", "Value": report.total_packages},
            {"Metric": "Blocked", "Value": report.status_counts.get("BLOCK", 0)},
            {"Metric": "Review Required", "Value": report.status_counts.get("REVIEW", 0)},
            {"Metric": "Approved", "Value": report.status_counts.get("APPROVED", 0)},
            {"Metric": "Unknown / Missing Licenses", "Value": report.unknown_count},
            {"Metric": "AI Brief Source", "Value": report.ai_source},
        ]
    )
    inv_df = pd.DataFrame(
        [
            {
                "Package": p.package_name,
                "Version": p.version,
                "Ecosystem": p.ecosystem,
                "Raw License": p.raw_license,
                "SPDX ID": p.spdx_id,
                "Category": p.license_category,
                "Policy Status": p.policy_status,
                "Risk Score": p.risk_score,
                "Identification Source": p.identification_source,
                "Obligation Summary": p.obligation_summary,
            }
            for p in report.packages
        ]
    )
    flagged_df = inv_df[inv_df["Policy Status"] != "APPROVED"].copy()
    alt_rows = []
    for p in report.packages:
        for alt in p.alternatives:
            alt_rows.append(
                {
                    "Flagged Package": p.package_name,
                    "Current SPDX": p.spdx_id,
                    "Policy Status": p.policy_status,
                    "Suggested Alternative": alt["package"],
                    "Alternative SPDX": alt["spdx"],
                    "Review Notes": alt["notes"],
                }
            )
    alt_df = pd.DataFrame(
        alt_rows,
        columns=[
            "Flagged Package",
            "Current SPDX",
            "Policy Status",
            "Suggested Alternative",
            "Alternative SPDX",
            "Review Notes",
        ],
    )

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Compliance_Summary", index=False)
        inv_df.to_excel(writer, sheet_name="Package_Inventory", index=False)
        flagged_df.to_excel(writer, sheet_name="Flagged_Risks", index=False)
        alt_df.to_excel(writer, sheet_name="Alternatives", index=False)
    return buf.getvalue()


# ---------------------------------------------------------------------------
# Streamlit User Interface
# ---------------------------------------------------------------------------
def render_app() -> None:
    st.set_page_config(
        page_title="Day 87 — AI-Powered Open-Source License Compliance Assistant",
        page_icon="⚖️",
        layout="wide",
    )
    init_db()

    st.title("⚖️ AI-Powered Open-Source License Compliance Assistant")
    st.caption(
        "Day 87 • Local DevSecOps Dependency Governance with SPDX, Syft SBOM Support & Ollama Qwen3 Risk Analysis"
    )

    with st.sidebar:
        st.header("📦 Scan & Policy Setup")
        input_mode = st.radio(
            "Dependency Input",
            [
                "Built-In Demo Manifest",
                "Upload requirements.txt / package-lock.json / SPDX JSON",
                "Scan Local Python Environment",
            ],
            key="lic_input_mode",
        )

        policy_name = st.selectbox(
            "Company License Policy",
            list(POLICY_PROFILES.keys()),
            key="policy_select",
        )
        st.info(POLICY_PROFILES[policy_name]["description"])

        selected_demo = ""
        uploaded_file = None
        max_local = 30
        if input_mode == "Built-In Demo Manifest":
            selected_demo = st.selectbox(
                "Sample Dependency File",
                list(DEMO_MANIFESTS.keys()),
                key="demo_manifest_select",
            )
            st.caption(DEMO_MANIFESTS[selected_demo]["description"])
        elif input_mode == "Upload requirements.txt / package-lock.json / SPDX JSON":
            uploaded_file = st.file_uploader(
                "Upload Manifest or SBOM",
                type=["txt", "json"],
                key="manifest_uploader",
            )
        else:
            max_local = st.slider("Max Installed Packages to Audit", 10, 100, 30, key="max_local_slider")

        allow_pypi = st.checkbox(
            "Query live PyPI API for unrecognized Python packages",
            value=False,
            key="allow_pypi_chk",
        )
        use_ai = st.checkbox(
            f"Generate AI Risk Analysis via Ollama ({MODEL_NAME})",
            value=True,
            key="use_ai_lic_chk",
        )
        st.caption(f"Syft CLI: `{'Detected (' + SYFT_BIN + ')' if SYFT_BIN else 'Not on PATH (Native SPDX Engine Active)'}`")
        run_btn = st.button("🚀 Run License Compliance Scan", type="primary", use_container_width=True, key="run_lic_btn")

    if run_btn or "day87_report" not in st.session_state:
        with st.spinner("Scanning packages, normalizing SPDX licenses, and evaluating policy obligations..."):
            try:
                notes: List[str] = []
                if input_mode == "Scan Local Python Environment" and run_btn:
                    raw_pkgs = scan_local_python_env(max_packages=max_local)
                    src_name = "local-python-env"
                    src_fmt = "importlib.metadata"
                    engine = "Local Python Environment Introspection + SPDX Engine"
                elif input_mode == "Upload requirements.txt / package-lock.json / SPDX JSON" and uploaded_file is not None:
                    text = uploaded_file.read().decode("utf-8", errors="ignore")
                    src_name = uploaded_file.name
                    if src_name.lower().endswith(".json"):
                        parsed_json = json.loads(text)
                        if "spdxVersion" in parsed_json:
                            raw_pkgs = parse_spdx_json(text)
                            src_fmt = "SPDX 2.3 JSON SBOM"
                            engine = "Syft / SPDX SBOM Parser + Policy Engine"
                        else:
                            raw_pkgs = parse_package_lock_json(text)
                            src_fmt = "package-lock.json"
                            engine = "npm Lockfile Parser + SPDX Policy Engine"
                    else:
                        raw_pkgs = parse_requirements_txt(text)
                        src_fmt = "requirements.txt"
                        engine = "Python Requirements Parser + SPDX Policy Engine"
                else:
                    demo = DEMO_MANIFESTS[selected_demo or list(DEMO_MANIFESTS.keys())[0]]
                    src_name = demo["filename"]
                    src_fmt = demo["format"]
                    if src_fmt == "package-lock.json":
                        raw_pkgs = parse_package_lock_json(demo["content"])
                        engine = "npm Lockfile Parser + SPDX Policy Engine"
                    else:
                        raw_pkgs = parse_requirements_txt(demo["content"])
                        engine = "Python Requirements Parser + SPDX Policy Engine"

                report = evaluate_compliance(
                    raw_packages=raw_pkgs,
                    source_name=src_name,
                    source_format=src_fmt,
                    policy_name=policy_name,
                    scanner_engine=engine,
                    allow_online_pypi=allow_pypi,
                    engine_notes=notes,
                )
                if use_ai:
                    analysis, ai_src = generate_ai_compliance_analysis(report)
                else:
                    analysis, ai_src = build_deterministic_compliance_brief(report), "Deterministic Grounded Check"
                report.ai_analysis = analysis
                report.ai_source = ai_src
                save_audit_to_db(report)
                st.session_state["day87_report"] = report
            except Exception as exc:
                st.error(f"License compliance scan failed: {exc}")
                return

    report: ComplianceReport = st.session_state["day87_report"]

    # KPI Row
    k1, k2, k3, k4, k5 = st.columns(5)
    k1.metric("Compliance Score", f"{report.compliance_score} / 100")
    k2.metric("Release Gate", report.release_gate)
    k3.metric("Packages Scanned", report.total_packages)
    k4.metric("Blocked / Review", f"{report.status_counts.get('BLOCK', 0)} / {report.status_counts.get('REVIEW', 0)}")
    k5.metric("Unknown / Missing", report.unknown_count)

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📋 License Inventory & Risks",
            "🛡️ Policy Matrix & SPDX Lab",
            "🤖 AI DevSecOps Risk Brief",
            "📦 SBOM, Exports & History",
        ]
    )

    # ------------------------------------------------------------------
    # Tab 1: License Inventory & Flagged Risks
    # ------------------------------------------------------------------
    with tab1:
        c1, c2 = st.columns(2)
        with c1:
            st_df = pd.DataFrame(
                [{"Status": s, "Packages": report.status_counts.get(s, 0)} for s in STATUS_ORDER]
            )
            fig_st = px.bar(
                st_df,
                x="Status",
                y="Packages",
                color="Status",
                color_discrete_map=STATUS_COLORS,
                title="Policy Gate Verdicts",
            )
            fig_st.update_layout(height=300, showlegend=False)
            st.plotly_chart(fig_st, use_container_width=True, key="policy_status_chart")

        with c2:
            cat_df = pd.DataFrame(
                [{"Category": k, "Packages": v} for k, v in report.category_counts.items()]
            )
            fig_cat = px.pie(
                cat_df,
                names="Category",
                values="Packages",
                color="Category",
                color_discrete_map=CATEGORY_COLORS,
                hole=0.45,
                title="SPDX License Category Distribution",
            )
            fig_cat.update_layout(height=300)
            st.plotly_chart(fig_cat, use_container_width=True, key="category_pie_chart")

        status_filter = st.multiselect(
            "Filter by Policy Verdict",
            STATUS_ORDER,
            default=STATUS_ORDER,
            key="status_filter_multi",
        )
        filtered = [p for p in report.packages if p.policy_status in status_filter]
        inv_table = pd.DataFrame(
            [
                {
                    "Verdict": p.policy_status,
                    "Package": p.package_name,
                    "Version": p.version,
                    "Ecosystem": p.ecosystem,
                    "SPDX ID": p.spdx_id,
                    "Category": p.license_category,
                    "Risk Score": p.risk_score,
                    "Source": p.identification_source,
                }
                for p in filtered
            ]
        )
        st.dataframe(inv_table, use_container_width=True, hide_index=True)

        flagged = [p for p in filtered if p.policy_status != "APPROVED"]
        if not flagged:
            st.success("🎉 Zero policy conflicts or missing licenses in the selected filter!")
        else:
            st.subheader(f"⚠️ Flagged Dependencies & Alternatives ({len(flagged)})")
            for p in flagged:
                with st.expander(
                    f"[{p.policy_status}] {p.package_name} ({p.version}) — `{p.spdx_id}` ({p.license_category})",
                    expanded=(p.policy_status == "BLOCK"),
                ):
                    st.markdown(f"**Obligation & Risk:** {p.obligation_summary}")
                    st.markdown(f"**Detected Raw License:** `{p.raw_license}` *(via {p.identification_source})*")
                    if p.alternatives:
                        st.markdown("**Suggested Alternatives for Review:**")
                        for alt in p.alternatives:
                            st.markdown(f"- **`{alt['package']}`** (`{alt['spdx']}`) — {alt['notes']}")
                    if st.button(
                        f"Ask Qwen3 Compliance Coach about {p.package_name}",
                        key=f"coach_pkg_{p.package_name}_{p.version}",
                    ):
                        txt, src = generate_single_package_ai_review(p, report.policy_name)
                        st.info(f"**AI Analysis ({src}):**\n\n{txt}")

    # ------------------------------------------------------------------
    # Tab 2: Company Policy Matrix & SPDX Compound Expression Tester
    # ------------------------------------------------------------------
    with tab2:
        st.subheader("🛡️ Active Company Policy Rule Matrix")
        matrix_rows = []
        for pname, pinfo in POLICY_PROFILES.items():
            row = {"Policy Profile": pname}
            row.update(pinfo["rules"])
            matrix_rows.append(row)
        st.dataframe(pd.DataFrame(matrix_rows), use_container_width=True, hide_index=True)

        st.divider()
        st.subheader("🧪 Interactive SPDX Expression Evaluator")
        expr_in = st.text_input(
            "Test any license string or compound SPDX expression (e.g., `MIT OR GPL-3.0-only`, `Apache-2.0 AND LGPL-2.1-only`, `GNU General Public License v3`)",
            value="Apache-2.0 OR GPL-3.0-only",
            key="spdx_expr_input",
        )
        norm_spdx, norm_cat, norm_obl = normalize_spdx_expression(expr_in)
        active_verdict = POLICY_PROFILES[report.policy_name]["rules"].get(norm_cat, "REVIEW")
        e1, e2, e3 = st.columns(3)
        e1.metric("Normalized SPDX", norm_spdx)
        e2.metric("Effective Category", norm_cat)
        e3.metric(f"Verdict ({report.policy_name[:18]}...)", active_verdict)
        st.info(norm_obl)

    # ------------------------------------------------------------------
    # Tab 3: AI DevSecOps Risk Brief
    # ------------------------------------------------------------------
    with tab3:
        st.subheader(f"🤖 AI Open-Source Compliance Analysis ({report.ai_source})")
        st.markdown(report.ai_analysis)

    # ------------------------------------------------------------------
    # Tab 4: Exports (SPDX SBOM, HTML, JSON, Excel) & SQLite History
    # ------------------------------------------------------------------
    with tab4:
        st.subheader("📦 Export Compliance Reports & SPDX SBOM")
        d1, d2, d3, d4 = st.columns(4)
        with d1:
            st.download_button(
                "⬇️ HTML Compliance Report",
                data=build_html_compliance_report(report).encode("utf-8"),
                file_name=f"{report.scan_id}_license_report.html",
                mime="text/html",
                use_container_width=True,
                key="dl_lic_html",
            )
        with d2:
            st.download_button(
                "⬇️ SPDX 2.3 JSON SBOM",
                data=build_spdx_sbom_json(report).encode("utf-8"),
                file_name=f"{report.scan_id}_sbom.spdx.json",
                mime="application/json",
                use_container_width=True,
                key="dl_lic_spdx",
            )
        with d3:
            st.download_button(
                "⬇️ Compliance JSON",
                data=report.model_dump_json(indent=2).encode("utf-8"),
                file_name=f"{report.scan_id}_compliance.json",
                mime="application/json",
                use_container_width=True,
                key="dl_lic_json",
            )
        with d4:
            st.download_button(
                "⬇️ Excel Audit Workbook",
                data=build_excel_compliance_report(report),
                file_name=f"{report.scan_id}_license_audit.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                use_container_width=True,
                key="dl_lic_xlsx",
            )

        st.divider()
        st.subheader("🕒 Persistent Audit History (SQLite)")
        hist_df = load_audit_history()
        if not hist_df.empty:
            st.dataframe(hist_df, use_container_width=True, hide_index=True)
            if len(hist_df) > 1:
                fig_t = px.line(
                    hist_df.iloc[::-1],
                    x="scanned_at",
                    y="compliance_score",
                    markers=True,
                    title="Compliance Score History",
                )
                fig_t.update_layout(height=280, yaxis_range=[0, 105])
                st.plotly_chart(fig_t, use_container_width=True, key="lic_trend_chart")
        else:
            st.caption("No historical scans recorded yet.")


if __name__ == "__main__":
    render_app()
```

---

## ▶️ How to Run

1. **Install dependencies:**
   ```bash
   cd Practice-Lab/Day-87
   pip install -r requirements.txt
   ```
   *(Optional, to generate SPDX SBOMs directly via Anchore Syft CLI: install `syft` and upload its `syft . -o spdx-json > sbom.spdx.json` file.)*

2. **Ensure Ollama & Qwen3 are running locally (optional — graceful deterministic fallback works offline):**
   ```bash
   ollama pull qwen3:4b
   ollama serve
   ```

3. **Launch the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

---

## ✅ Verified End-to-End Test Results

| Test Case | Result | Verified Details |
|---|---|---|
| Syntax Compilation (`py_compile`) | **PASS** | `Practice-Lab/Day-87/app.py` compiled cleanly with zero errors. |
| SPDX Expression Normalization | **PASS** | `MIT OR GPL-3.0-only` → **`Permissive`** (dual-license election), `MIT AND GPL-3.0-only` → **`Strong Copyleft`** (strictest governs), `"GNU General Public License v3 (GPLv3)"` → **`GPL-3.0-only`**, empty → **`UNKNOWN`**. |
| ERP Backend (`requirements.txt` — Commercial Strict) | **PASS** | Score **`0.0 / 100`** (`BLOCK_RELEASE`), **`12`** packages (`4 BLOCK`: `mysqlclient`, `PyMuPDF`, `PyQt5`, `custom-erp-utils`; `2 REVIEW`: `chardet`, `psycopg2-binary`; `6 APPROVED`; `1 UNKNOWN`), suggested `PyMySQL` (`MIT`) alternative for `mysqlclient`. |
| ERP Backend (`requirements.txt` — SaaS Policy) | **PASS** | Score **`38.0 / 100`** (`BLOCK_RELEASE`), `2 BLOCK` (`PyMuPDF` `AGPL-3.0-only` + `custom-erp-utils` `UNKNOWN`), `2 REVIEW` (`mysqlclient`, `PyQt5`), `8 APPROVED`. |
| Web Storefront (`package-lock.json` — npm v3) | **PASS** | Score **`12.0 / 100`** (`BLOCK_RELEASE`), **`9`** packages (`4 BLOCK`: `itext-js`, `node-gpl-mailer`, `mongodb-community-driver`, `legacy-barcode-sdk`; `5 APPROVED`; `1 UNKNOWN`). |
| Clean Permissive Microservice (`requirements.txt`) | **PASS** | Score **`100.0 / 100`** (`RELEASE_APPROVED`), **`8 / 8`** packages `APPROVED` (`0 BLOCK`, `0 REVIEW`, `0 UNKNOWN`). |
| SPDX 2.3 Round-Trip, Local Env & Exports | **PASS** | Round-tripped **`12`** packages through SPDX 2.3 JSON (`6,565` bytes), audited **`10`** live local Python packages via `importlib.metadata`, exported **`7,376`-byte** HTML report + **4-sheet Excel workbook** (`Compliance_Summary`, `Package_Inventory`, `Flagged_Risks`, `Alternatives`), and persisted **`2`** SQLite audit rows. |

---

## 🧠 Key Learnings

- **SPDX Normalization & Compound Expressions**: Consistent SPDX identifiers eliminate ambiguity between raw license strings and distinguish dual-licensed `OR` clauses from multi-obligation `AND` clauses.
- **Deployment-Context Governance**: A `GPL` dependency behaves differently under closed-source customer distribution (`BLOCK`) versus a hosted internal tool (`REVIEW`), whereas `AGPL-3.0-only` triggers source disclosure even over network/SaaS usage.
- **Missing License = Copyright Risk**: Packages with `UNKNOWN` or missing licenses should always block release until an upstream `LICENSE` file is verified.
- **Deterministic Gates + Grounded AI**: Automated SPDX policy engines make release gates repeatable in CI/CD, while local **Qwen3** translates license obligations into developer-friendly guidance and replacement reviews (with legal counsel holding final sign-off).

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/5c0c2834-616a-42a5-aa62-8faf8b04262e" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/74d02407-bc82-4500-bed9-4c4824812d65" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/5fdf08b0-0dc3-4bc3-9cf3-872383edb5a2" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/850d1849-e9a6-49c5-a92c-4d728c173135" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/07c65112-bd3b-4aed-a390-61abb80e078a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7793784c-b034-4636-9692-d764566e8fef" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c0ce7558-11d0-47b9-ae7c-f4d024244a97" />









