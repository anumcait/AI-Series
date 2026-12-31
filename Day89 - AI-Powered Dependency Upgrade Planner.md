# 🚀 Day 89 — AI-Powered Dependency Upgrade Planner

A local **AI-Powered Dependency Upgrade Planner** built with **Python, `packaging`, Ollama (`Qwen3`), Streamlit, Pydantic, Plotly, OpenPyXL, and SQLite3**. It reads `requirements.txt` or `package.json`, compares installed versus proposed versions, reviews release notes for breaking changes (such as `Pydantic v1 → v2`, `SQLAlchemy 1.4 → 2.0`, `Pandas 1.5 → 2.2`, `NumPy 1 → 2`, and `Express 4 → 5`), checks cross-package peer compatibility, recommends a phased upgrade order and testing checklist, generates a grounded migration plan via **Ollama Qwen3**, and exports a ready-to-share **Markdown Migration Plan**.

---

## 🎯 Project Goal

Help developers evaluate upgrade compatibility, migration effort, and verification checklists before changing dependencies in a working production application.

---

## 🔄 How It Works

```text
Dependency File (requirements.txt / package.json)
                       |
                       v
            Current Version Parsing
         (PEP 440 / SemVer via `packaging`)
                       |
                       v
        Available / Proposed Upgrades Diff
          (MAJOR / MINOR / PATCH / CURRENT)
                       |
                       v
   Breaking-Change & Peer Compatibility Checks
  - Release-note breaking signatures
  - 0.x breaking thresholds (e.g. FastAPI 0.100+)
  - Coupled peer rules (FastAPI+Pydantic, Pandas+NumPy, React+React-DOM)
                       |
                       v
    Phased Rollout Waves & Testing Checklist
  (Wave 1 Patches -> Wave 2 Minors -> Wave 3 Majors)
                       |
                       v
   Ollama (Qwen3) AI Migration Plan & Exports
  (MIGRATION_PLAN.md / HTML / JSON / Excel / SQLite)
```

---

## ✨ Key Features

- **Manifest Ingestion (`requirements.txt` & `package.json`)**:
  - Supports 3 built-in demo manifests (*ERP FastAPI Backend*, *Web Portal Frontend*, *Healthy Microservice*), file uploads, and raw paste, plus optional target-version overrides (`pkg==version`) to test partial upgrade scenarios and peer conflicts.
- **Exact Version Comparison (`packaging.version.Version`)**:
  - Classifies every dependency as `MAJOR`, `MINOR`, `PATCH`, `DOWNGRADE`, or `UP_TO_DATE` and flags `MANUAL_REVIEW` for major jumps, breaking `0.x` thresholds, and peer conflicts.
- **Breaking-Change Release-Note Intelligence**:
  - Covers high-impact real-world migrations including **`Pydantic v1 → v2`** (`ConfigDict`, `.model_dump()`, `@field_validator`, `pydantic-settings`), **`SQLAlchemy 1.4 → 2.0`**, **`Pandas 1.5 → 2.2`**, **`NumPy 1.24 → 2.1`**, **`FastAPI 0.99 → 0.115`**, **`React / React-DOM 18 → 19`**, **`Express 4 → 5`**, **`Axios 0.27 → 1.7`**, **`TypeScript 4 → 5`**, and **`ESLint 8 → 9`**.
- **Cross-Package Compatibility Guardrails**:
  - Automatically catches `FASTAPI_PYDANTIC_V2` (`fastapi < 0.100` + `pydantic >= 2.0`), `PANDAS_NUMPY_V2` (`pandas < 2.2.2` + `numpy >= 2.0`), and `REACT_DOM_LOCKSTEP` (`react.major != react-dom.major`).
- **Phased Upgrade Waves & Interactive Testing Checklist**:
  - Sequences upgrades into **Wave 1 (Safe Patches)**, **Wave 2 (Minor Bridges)**, and **Wave 3 (Major / Manual Review)** with per-package verification tasks.
- **Grounded AI Migration Plan & Exports**:
  - Uses local **Ollama (`qwen3:4b`)** (with deterministic offline fallback) to generate a complete Markdown migration plan (`MIGRATION_PLAN.md`), plus standalone **HTML**, **JSON**, **4-sheet Excel** (`Upgrade_Summary`, `Package_Matrix`, `Upgrade_Waves`, `Testing_Checklist`), and persistent **SQLite3** plan history.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| Version & Specifier Parsing | `packaging` (`Version`, `SpecifierSet`) |
| Local AI Model | Ollama + `qwen3:4b` |
| Data Validation | Pydantic v2 |
| UI & Charts | Streamlit + Plotly |
| Storage & Exports | SQLite3, Pandas, OpenPyXL, Markdown & HTML |

---

## 📁 Project Structure

```text
Practice-Lab/Day-89/
├── requirements.txt
└── app.py
```

---

## 📦 `requirements.txt`

```text
streamlit>=1.38.0
packaging>=24.0
pandas>=2.2.0
plotly>=5.24.0
pydantic>=2.9.0
requests>=2.32.0
openpyxl>=3.1.5
```

---

## 💻 `app.py`

```python
"""
Day 89 — AI-Powered Dependency Upgrade Planner
Tech Stack: Python | packaging | Ollama | Qwen3 | Streamlit | Pydantic | Plotly | SQLite | OpenPyXL

Workflow:
Dependency File (requirements.txt / package.json) -> Current Versions -> Available Upgrades
-> Compatibility & Breaking-Change Checks -> Phased Upgrade Order & Testing Checklist
-> AI Migration Plan (Ollama Qwen3) -> Markdown / HTML / JSON / Excel Export
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime, timezone
from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import plotly.express as px
import requests
import streamlit as st
from packaging.specifiers import SpecifierSet
from packaging.version import InvalidVersion, Version
from pydantic import BaseModel, Field

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = os.getenv("UPGRADE_DB_PATH", "upgrade_planner_history.db")

RISK_ORDER = ["MANUAL_REVIEW", "MODERATE_RISK", "LOW_RISK", "UP_TO_DATE"]
RISK_COLORS = {
    "MANUAL_REVIEW": "#dc2626",
    "MODERATE_RISK": "#d97706",
    "LOW_RISK": "#15803d",
    "UP_TO_DATE": "#64748b",
}

# ---------------------------------------------------------------------------
# Curated Real-World Upgrade Intelligence & Release Notes Knowledge Base
# ---------------------------------------------------------------------------
UPGRADE_KB: Dict[str, Dict[str, Any]] = {
    # Python ecosystem
    "pydantic": {
        "ecosystem": "pypi",
        "latest": "2.10.4",
        "major_migrations": {
            (1, 2): {
                "breaking_changes": [
                    "Replaced `class Config:` inner class with `model_config = ConfigDict(...)`.",
                    "Renamed `.dict()`, `.json()`, and `.parse_obj()` to `.model_dump()`, `.model_dump_json()`, and `.model_validate()`.",
                    "Replaced `@validator` / `@root_validator` with `@field_validator` / `@model_validator`.",
                    "Moved `BaseSettings` into standalone `pydantic-settings` package.",
                ],
                "migration_advice": (
                    "Review model configuration and validation code before upgrading. "
                    "Use `bump-pydantic` to automate syntax migration and run the full validation test suite afterward."
                ),
                "test_checks": [
                    "Run all Pydantic schema validation and serialization unit tests.",
                    "Verify FastAPI request/response JSON serialization and OpenAPI schema generation.",
                    "Confirm environment config loading if migrating `BaseSettings` to `pydantic-settings`.",
                ],
            }
        },
        "release_note": "Pydantic v2 introduces Rust-powered `pydantic-core` (5x–50x faster validation) with breaking v1->v2 API changes.",
    },
    "fastapi": {
        "ecosystem": "pypi",
        "latest": "0.115.6",
        "major_migrations": {},
        "minor_breaking_threshold": "0.100.0",
        "minor_breaking_note": (
            "FastAPI >= 0.100.0 adds Pydantic v2 support and updates OpenAPI 3.1.0 schema generation; "
            "review custom response models and `orm_mode` -> `from_attributes`."
        ),
        "release_note": "Adds Pydantic v2 compatibility, lifespan context handlers, and updated Starlette routing.",
    },
    "sqlalchemy": {
        "ecosystem": "pypi",
        "latest": "2.0.36",
        "major_migrations": {
            (1, 2): {
                "breaking_changes": [
                    "Removed legacy `engine.execute()` and autocommit mode; use explicit `with engine.begin() as conn:`.",
                    "Raw SQL strings must be wrapped in `sqlalchemy.text(...)`.",
                    "Legacy `Session.query()` deprecated in favor of `select()` 2.0-style queries.",
                ],
                "migration_advice": (
                    "Enable `SQLALCHEMY_WARN_20=1` on 1.4 first to surface all 2.0 deprecation warnings before switching."
                ),
                "test_checks": [
                    "Verify all database transaction commit/rollback integration tests.",
                    "Audit every raw SQL execution call for `text()` wrapping.",
                    "Test Alembic database migrations against staging DB.",
                ],
            }
        },
        "release_note": "SQLAlchemy 2.0 enforces explicit transaction boundaries, `text()` SQL wrapping, and typed ORM `Mapped[]` syntax.",
    },
    "pandas": {
        "ecosystem": "pypi",
        "latest": "2.2.3",
        "major_migrations": {
            (1, 2): {
                "breaking_changes": [
                    "Removed `DataFrame.append()` (replace with `pd.concat()`).",
                    "Changed `numeric_only` default in aggregations (`mean`, `sum`) to `False`.",
                    "Stricter datetime parsing and Copy-on-Write / PyArrow dtype updates.",
                ],
                "migration_advice": (
                    "Search codebase for `.append(` and mixed-type `.groupby().sum()` calls prior to upgrading."
                ),
                "test_checks": [
                    "Run all ETL and analytics DataFrame transformation tests.",
                    "Verify CSV/Excel date parsing and numeric aggregation outputs match baseline snapshots.",
                ],
            }
        },
        "release_note": "Pandas 2.x adds PyArrow backend support and removes deprecated 1.x methods like `DataFrame.append()`.",
    },
    "numpy": {
        "ecosystem": "pypi",
        "latest": "2.1.3",
        "major_migrations": {
            (1, 2): {
                "breaking_changes": [
                    "C-API ABI break: compiled wheels (pandas, scikit-learn, opencv) must be NumPy 2.x compatible.",
                    "Removed deprecated aliases (`np.float_`, `np.int_`, `np.string_`, `np.NaN`).",
                    "Changed default scalar promotion rules (NEP 50).",
                ],
                "migration_advice": (
                    "Upgrade downstream C-extension packages (`pandas >= 2.2.2`, `scikit-learn >= 1.5`) alongside NumPy 2.x."
                ),
                "test_checks": [
                    "Verify all compiled scientific libraries import without `numpy.dtype size changed` errors.",
                    "Check numerical precision assertions across ML/forecasting tests.",
                ],
            }
        },
        "release_note": "NumPy 2.0 introduces NEP 50 promotion rules and removes long-deprecated aliases and ABI symbols.",
    },
    "requests": {
        "ecosystem": "pypi",
        "latest": "2.32.3",
        "major_migrations": {},
        "release_note": "Security and TLS certificate verification fixes; backward compatible across 2.x.",
    },
    "streamlit": {
        "ecosystem": "pypi",
        "latest": "1.41.1",
        "major_migrations": {},
        "release_note": "Adds `st.fragment`, improved dataframe/chart rendering, and removes legacy `st.experimental_rerun`.",
    },
    "openpyxl": {
        "ecosystem": "pypi",
        "latest": "3.1.5",
        "major_migrations": {},
        "release_note": "Bug fixes for Excel worksheet styling and XML parsing; drop-in patch upgrade.",
    },
    "uvicorn": {
        "ecosystem": "pypi",
        "latest": "0.34.0",
        "major_migrations": {},
        "release_note": "ASGI server stability improvements and Python 3.12+ lifecycle fixes.",
    },
    "pytest": {
        "ecosystem": "pypi",
        "latest": "8.3.4",
        "major_migrations": {
            (7, 8): {
                "breaking_changes": [
                    "Removed legacy `pytest.Instance` and old `nose`-style setup/teardown hooks.",
                ],
                "migration_advice": "Verify custom pytest plugins and fixture teardown hooks.",
                "test_checks": ["Run full CI pytest suite and inspect deprecation warnings."],
            }
        },
        "release_note": "Pytest 8 modernizes collection hooks and improves assertion diffs.",
    },
    # Node.js / npm ecosystem
    "react": {
        "ecosystem": "npm",
        "latest": "19.0.0",
        "major_migrations": {
            (17, 18): {
                "breaking_changes": [
                    "Replaced `ReactDOM.render()` with `createRoot(container).render()`.",
                    "Automatic batching of state updates inside promises and timeouts.",
                    "StrictMode double-invokes `useEffect` in development to detect missing cleanups.",
                ],
                "migration_advice": "Upgrade `react` and `react-dom` together; migrate root mount API and audit effect cleanups.",
                "test_checks": [
                    "Verify application mount/hydration in browser without console warnings.",
                    "Test interactive forms and async state effects under StrictMode.",
                ],
            },
            (18, 19): {
                "breaking_changes": [
                    "Removed `propTypes`, `defaultProps` for function components, and legacy string refs.",
                    "Removed `ReactDOM.render` / `unmountComponentAtNode` completely.",
                ],
                "migration_advice": "Run official `react-19` codemods and upgrade `react-dom` + `@types/react` in lockstep.",
                "test_checks": [
                    "Run TypeScript compilation (`tsc --noEmit`) and Jest/Vitest component suite.",
                    "Perform end-to-end smoke tests on key user flows.",
                ],
            },
        },
        "release_note": "React 18/19 introduces concurrent rendering, Actions, and removes legacy mount/propTypes APIs.",
    },
    "react-dom": {
        "ecosystem": "npm",
        "latest": "19.0.0",
        "major_migrations": {
            (17, 18): {
                "breaking_changes": ["`ReactDOM.render` deprecated in favor of `react-dom/client` `createRoot`."],
                "migration_advice": "Must match `react` major version exactly.",
                "test_checks": ["Confirm root rendering and SSR hydration tests pass."],
            },
            (18, 19): {
                "breaking_changes": ["Removed `ReactDOM.render` and `findDOMNode`."],
                "migration_advice": "Upgrade simultaneously with `react` 19.",
                "test_checks": ["Verify no third-party UI library invokes `findDOMNode`."],
            },
        },
        "release_note": "Companion DOM renderer paired strictly with `react` major version.",
    },
    "express": {
        "ecosystem": "npm",
        "latest": "5.0.1",
        "major_migrations": {
            (4, 5): {
                "breaking_changes": [
                    "Rejected promises in async route handlers now forward automatically to error middleware.",
                    "Removed `app.del()`, `res.send(status)`, and altered wildcard path route matching syntax (`*splat`).",
                ],
                "migration_advice": "Audit route wildcards and custom async error wrappers before moving to Express 5.",
                "test_checks": [
                    "Run API route integration tests including 404 and async error-handler tests.",
                    "Verify path parameter parsing on wildcard routes.",
                ],
            }
        },
        "release_note": "Express 5 brings native async error handling and stricter path-to-regexp routing syntax.",
    },
    "axios": {
        "ecosystem": "npm",
        "latest": "1.7.9",
        "major_migrations": {
            (0, 1): {
                "breaking_changes": [
                    "Switched `headers` object to `AxiosHeaders` class; mutating plain header objects in interceptors may fail.",
                    "Updated URL query serialization for nested arrays/objects.",
                ],
                "migration_advice": "Review Axios request/response interceptors that read or mutate `config.headers`.",
                "test_checks": [
                    "Test auth token injection interceptors and query-string API calls.",
                ],
            }
        },
        "release_note": "Axios 1.x introduces `AxiosHeaders`, automatic FormData serialization, and security fixes.",
    },
    "typescript": {
        "ecosystem": "npm",
        "latest": "5.7.2",
        "major_migrations": {
            (4, 5): {
                "breaking_changes": [
                    "Stricter enum and `moduleResolution` checks; deprecated `out` and `importsNotUsedAsValues` flags.",
                ],
                "migration_advice": "Update `tsconfig.json` compiler options and resolve new type errors incrementally.",
                "test_checks": ["Run `tsc --noEmit` across the entire workspace."],
            }
        },
        "release_note": "TypeScript 5.x delivers faster builds, standard decorators, and stricter type checks.",
    },
    "eslint": {
        "ecosystem": "npm",
        "latest": "9.17.0",
        "major_migrations": {
            (8, 9): {
                "breaking_changes": [
                    "Flat config (`eslint.config.js`) is now the default instead of `.eslintrc.*`.",
                    "Dropped Node.js < 18.18 support and removed legacy formatter plugins.",
                ],
                "migration_advice": "Migrate `.eslintrc` using `@eslint/migrate-config` before upgrading CI lint jobs.",
                "test_checks": ["Run `npm run lint` locally and in CI pipeline."],
            }
        },
        "release_note": "ESLint 9 defaults to flat configuration format (`eslint.config.js`).",
    },
    "lodash": {
        "ecosystem": "npm",
        "latest": "4.17.21",
        "major_migrations": {},
        "release_note": "Security patch release fixing prototype pollution CVEs; drop-in compatible.",
    },
}

# Cross-package compatibility constraints checked across proposed target versions
COMPATIBILITY_RULES: List[Dict[str, Any]] = [
    {
        "id": "FASTAPI_PYDANTIC_V2",
        "pkg_a": "fastapi",
        "pkg_b": "pydantic",
        "check": lambda va, vb: va < Version("0.100.0") and vb >= Version("2.0.0"),
        "message": (
            "`fastapi` < 0.100.0 does NOT support `pydantic` v2. Upgrade `fastapi` to >= 0.100.0 "
            "before or alongside upgrading `pydantic` to v2."
        ),
    },
    {
        "id": "PANDAS_NUMPY_V2",
        "pkg_a": "pandas",
        "pkg_b": "numpy",
        "check": lambda va, vb: va < Version("2.2.2") and vb >= Version("2.0.0"),
        "message": (
            "`pandas` < 2.2.2 is ABI-incompatible with `numpy` >= 2.0.0. Upgrade `pandas` to >= 2.2.2 "
            "together with `numpy` 2.x."
        ),
    },
    {
        "id": "REACT_DOM_LOCKSTEP",
        "pkg_a": "react",
        "pkg_b": "react-dom",
        "check": lambda va, vb: va.major != vb.major,
        "message": (
            "`react` and `react-dom` have mismatched major versions — they must always be upgraded "
            "to the same major version in lockstep."
        ),
    },
]


# ---------------------------------------------------------------------------
# Pydantic Models
# ---------------------------------------------------------------------------
class PackageUpgradeItem(BaseModel):
    package_name: str
    ecosystem: str
    current_version: str
    proposed_version: str
    bump_type: str  # MAJOR, MINOR, PATCH, UP_TO_DATE, DOWNGRADE, UNKNOWN
    risk_level: str  # MANUAL_REVIEW, MODERATE_RISK, LOW_RISK, UP_TO_DATE
    manual_review_required: bool
    upgrade_wave: int  # 0=No-op, 1=Safe Patches, 2=Minor/Prereq, 3=Major/Manual
    effort_estimate: str
    release_note_summary: str
    breaking_changes: List[str] = Field(default_factory=list)
    migration_advice: str = ""
    testing_checks: List[str] = Field(default_factory=list)


class CompatibilityConflict(BaseModel):
    rule_id: str
    packages: List[str]
    severity: str
    detail: str


class UpgradePlanReport(BaseModel):
    plan_id: str
    project_name: str
    source_format: str
    created_at: str
    total_packages: int
    upgradable_count: int
    manual_review_count: int
    conflicts_count: int
    overall_effort: str
    risk_counts: Dict[str, int] = Field(default_factory=dict)
    items: List[PackageUpgradeItem] = Field(default_factory=list)
    conflicts: List[CompatibilityConflict] = Field(default_factory=list)
    upgrade_waves: Dict[str, List[str]] = Field(default_factory=dict)
    testing_checklist: List[str] = Field(default_factory=list)
    ai_migration_plan_md: str = ""
    ai_source: str = "Deterministic Grounded Fallback"


# ---------------------------------------------------------------------------
# Built-In Demo Dependency Manifests
# ---------------------------------------------------------------------------
DEMO_MANIFESTS: Dict[str, Dict[str, str]] = {
    "ERP FastAPI Backend (requirements.txt — Pydantic v1 -> v2 & SQLAlchemy 1.4 -> 2.0)": {
        "project_name": "Manufacturing ERP Backend",
        "format": "requirements.txt",
        "description": (
            "Matches the core Day 89 example: Pydantic v1 -> v2, FastAPI 0.99 -> 0.115, "
            "SQLAlchemy 1.4 -> 2.0, Pandas 1.5 -> 2.2, NumPy 1.24 -> 2.1, plus safe patch updates."
        ),
        "content": """# Manufacturing ERP Backend (Current Versions)
pydantic==1.10.18
fastapi==0.99.1
sqlalchemy==1.4.54
pandas==1.5.3
numpy==1.24.4
requests==2.31.0
openpyxl==3.1.2
uvicorn==0.30.0
streamlit==1.38.0
""",
    },
    "Web Portal Frontend (package.json — React 17/18, Express 4 -> 5, Axios 0.27 -> 1.7)": {
        "project_name": "Customer Order Web Portal",
        "format": "package.json",
        "description": (
            "Node.js package.json planning major upgrades for React, React-DOM, Express 4 -> 5, "
            "Axios 0.27 -> 1.7, TypeScript 4.9 -> 5.7, and ESLint 8 -> 9."
        ),
        "content": json.dumps(
            {
                "name": "customer-order-portal",
                "version": "1.8.0",
                "dependencies": {
                    "react": "^18.2.0",
                    "react-dom": "^18.2.0",
                    "express": "^4.18.2",
                    "axios": "^0.27.2",
                    "lodash": "^4.17.20",
                },
                "devDependencies": {
                    "typescript": "^4.9.5",
                    "eslint": "^8.57.0",
                },
            },
            indent=2,
        ),
    },
    "Healthy Microservice (requirements.txt — Minor & Patch Only)": {
        "project_name": "Inventory Sync Worker",
        "format": "requirements.txt",
        "description": "Already on modern major versions; only low-risk patch/minor upgrades needed.",
        "content": """# Inventory Sync Worker
pydantic==2.10.3
fastapi==0.115.5
requests==2.32.2
openpyxl==3.1.4
uvicorn==0.33.0
""",
    },
}


# ---------------------------------------------------------------------------
# Manifest Parsers (`requirements.txt` & `package.json`)
# ---------------------------------------------------------------------------
def _clean_version_str(raw_spec: str) -> str:
    """Extract clean semantic version token from specifiers like ==1.10.18, ^18.2.0, ~=2.31.0."""
    s = (raw_spec or "").strip()
    m = re.search(r"(\d+(?:\.\d+){1,2}(?:[a-zA-Z0-9.-]*)?)", s)
    return m.group(1) if m else ""


def parse_requirements_txt(text: str) -> List[Dict[str, str]]:
    pkgs: List[Dict[str, str]] = []
    for raw_line in text.splitlines():
        line = raw_line.split("#", 1)[0].strip()
        if not line or line.startswith(("-", "--", "git+", "http://", "https://")):
            continue
        m = re.match(r"^([A-Za-z0-9_.-]+)(?:\[[^\]]+\])?\s*(.*)$", line)
        if not m:
            continue
        name = m.group(1).strip()
        ver = _clean_version_str(m.group(2)) or "0.0.0"
        pkgs.append({"name": name, "current_version": ver, "ecosystem": "pypi"})
    return pkgs


def parse_package_json(text: str) -> List[Dict[str, str]]:
    data = json.loads(text)
    pkgs: List[Dict[str, str]] = []
    seen = set()
    for section in ("dependencies", "devDependencies"):
        deps = data.get(section)
        if not isinstance(deps, dict):
            continue
        for name, spec in deps.items():
            key = name.lower().strip()
            if key in seen:
                continue
            seen.add(key)
            ver = _clean_version_str(str(spec)) or "0.0.0"
            pkgs.append({"name": name, "current_version": ver, "ecosystem": "npm"})
    return pkgs


def lookup_live_latest_version(pkg_name: str, ecosystem: str, timeout_sec: int = 4) -> Optional[str]:
    try:
        if ecosystem == "pypi":
            r = requests.get(f"https://pypi.org/pypi/{pkg_name}/json", timeout=timeout_sec)
            if r.status_code == 200:
                return str(r.json().get("info", {}).get("version") or "").strip() or None
        elif ecosystem == "npm":
            r = requests.get(f"https://registry.npmjs.org/{pkg_name}/latest", timeout=timeout_sec)
            if r.status_code == 200:
                return str(r.json().get("version") or "").strip() or None
    except Exception:
        pass
    return None


# ---------------------------------------------------------------------------
# Version Diffing, Release-Note Breaking Analysis & Compatibility Engine
# ---------------------------------------------------------------------------
def _safe_version(v_str: str) -> Optional[Version]:
    try:
        return Version(v_str.strip())
    except InvalidVersion:
        cleaned = _clean_version_str(v_str)
        try:
            return Version(cleaned) if cleaned else None
        except InvalidVersion:
            return None


def classify_version_bump(cur_str: str, prop_str: str) -> str:
    vc = _safe_version(cur_str)
    vp = _safe_version(prop_str)
    if not vc or not vp:
        return "UNKNOWN"
    if vp == vc:
        return "UP_TO_DATE"
    if vp < vc:
        return "DOWNGRADE"
    if vp.major > vc.major:
        return "MAJOR"
    if vp.minor > vc.minor:
        return "MINOR"
    return "PATCH"


def analyze_package_upgrade(
    pkg_name: str,
    ecosystem: str,
    current_version: str,
    proposed_version: Optional[str] = None,
    allow_live_registry: bool = False,
    custom_release_note: str = "",
) -> PackageUpgradeItem:
    key = pkg_name.lower().strip()
    kb = UPGRADE_KB.get(key, {})

    target_ver = (proposed_version or "").strip()
    if not target_ver:
        if allow_live_registry:
            target_ver = lookup_live_latest_version(pkg_name, ecosystem) or ""
        if not target_ver:
            target_ver = kb.get("latest") or current_version

    bump = classify_version_bump(current_version, target_ver)
    vc = _safe_version(current_version)
    vp = _safe_version(target_ver)

    breaking_changes: List[str] = []
    migration_advice = ""
    test_checks: List[str] = []
    rel_note = custom_release_note.strip() or kb.get(
        "release_note", "Standard dependency release; review upstream changelog before upgrading."
    )

    # Check curated major migration notes (e.g. Pydantic 1 -> 2, SQLAlchemy 1 -> 2, Express 4 -> 5)
    if vc and vp and bump == "MAJOR":
        for (m_from, m_to), mig in kb.get("major_migrations", {}).items():
            if vc.major <= m_from and vp.major >= m_to:
                breaking_changes.extend(mig.get("breaking_changes", []))
                migration_advice = mig.get("migration_advice", migration_advice)
                test_checks.extend(mig.get("test_checks", []))

    # Check 0.x breaking minor threshold (e.g. FastAPI 0.99 -> 0.100+)
    if vc and vp and kb.get("minor_breaking_threshold"):
        thresh = Version(kb["minor_breaking_threshold"])
        if vc < thresh <= vp:
            breaking_changes.append(kb["minor_breaking_note"])

    # Scan custom release notes for breaking keywords
    if custom_release_note and re.search(
        r"\b(breaking|removed|deprecated|incompatible|migration required)\b",
        custom_release_note,
        flags=re.IGNORECASE,
    ):
        breaking_changes.append(f"Custom release note flags breaking impact: {custom_release_note[:160]}")

    # Risk & Wave Assignment
    if bump == "UP_TO_DATE":
        risk = "UP_TO_DATE"
        manual = False
        wave = 0
        effort = "None"
        migration_advice = "Already on target version; no action required."
    elif bump in {"MAJOR", "DOWNGRADE"} or breaking_changes:
        risk = "MANUAL_REVIEW"
        manual = True
        wave = 3
        effort = "High (4–16 hrs)" if len(breaking_changes) >= 2 else "Medium-High (2–6 hrs)"
        if not migration_advice:
            migration_advice = (
                f"Major/breaking upgrade (`{current_version}` -> `{target_ver}`). "
                "Review release notes, update deprecated APIs in an isolated branch, and run full regression tests."
            )
        if not test_checks:
            test_checks = [
                f"Run unit & integration tests covering `{pkg_name}` usage.",
                f"Inspect deprecation/breaking warnings in staging after upgrading `{pkg_name}`.",
            ]
    elif bump == "MINOR":
        risk = "MODERATE_RISK"
        manual = False
        wave = 2
        effort = "Low-Medium (0.5–2 hrs)"
        migration_advice = (
            f"Backward-compatible minor upgrade (`{current_version}` -> `{target_ver}`). "
            "Verify new defaults and run automated test suite."
        )
        test_checks = [f"Run existing test suite to validate `{pkg_name}` minor upgrade behavior."]
    elif bump == "PATCH":
        risk = "LOW_RISK"
        manual = False
        wave = 1
        effort = "Low (< 30 mins)"
        migration_advice = f"Safe bug-fix/security patch (`{current_version}` -> `{target_ver}`). Apply in Wave 1."
        test_checks = [f"Run smoke tests after patching `{pkg_name}`."]
    else:
        risk = "MANUAL_REVIEW"
        manual = True
        wave = 3
        effort = "Needs Verification"
        migration_advice = "Unparsed version format; manually inspect package version and changelog."
        test_checks = [f"Manually verify installed vs. target version for `{pkg_name}`."]

    return PackageUpgradeItem(
        package_name=pkg_name,
        ecosystem=ecosystem,
        current_version=current_version,
        proposed_version=target_ver,
        bump_type=bump,
        risk_level=risk,
        manual_review_required=manual,
        upgrade_wave=wave,
        effort_estimate=effort,
        release_note_summary=rel_note,
        breaking_changes=breaking_changes,
        migration_advice=migration_advice,
        testing_checks=test_checks,
    )


def detect_compatibility_conflicts(items: List[PackageUpgradeItem]) -> List[CompatibilityConflict]:
    ver_map: Dict[str, Version] = {}
    for it in items:
        vp = _safe_version(it.proposed_version)
        if vp:
            ver_map[it.package_name.lower()] = vp

    conflicts: List[CompatibilityConflict] = []
    for rule in COMPATIBILITY_RULES:
        pa, pb = rule["pkg_a"], rule["pkg_b"]
        if pa in ver_map and pb in ver_map:
            if rule["check"](ver_map[pa], ver_map[pb]):
                conflicts.append(
                    CompatibilityConflict(
                        rule_id=rule["id"],
                        packages=[pa, pb],
                        severity="CRITICAL",
                        detail=rule["message"],
                    )
                )
    return conflicts


def build_upgrade_plan(
    raw_packages: List[Dict[str, str]],
    project_name: str,
    source_format: str,
    proposed_overrides: Optional[Dict[str, str]] = None,
    allow_live_registry: bool = False,
    custom_notes_map: Optional[Dict[str, str]] = None,
) -> UpgradePlanReport:
    overrides = {k.lower(): v for k, v in (proposed_overrides or {}).items()}
    notes_map = {k.lower(): v for k, v in (custom_notes_map or {}).items()}

    items: List[PackageUpgradeItem] = []
    for p in raw_packages:
        name = p["name"]
        item = analyze_package_upgrade(
            pkg_name=name,
            ecosystem=p.get("ecosystem", "pypi"),
            current_version=p.get("current_version", "0.0.0"),
            proposed_version=overrides.get(name.lower()),
            allow_live_registry=allow_live_registry,
            custom_release_note=notes_map.get(name.lower(), ""),
        )
        items.append(item)

    conflicts = detect_compatibility_conflicts(items)
    # Escalate any package involved in a compatibility conflict to MANUAL_REVIEW
    conflict_pkgs = {pkg for c in conflicts for pkg in c.packages}
    for it in items:
        if it.package_name.lower() in conflict_pkgs and not it.manual_review_required:
            it.manual_review_required = True
            it.risk_level = "MANUAL_REVIEW"
            it.upgrade_wave = 3

    rank = {r: i for i, r in enumerate(RISK_ORDER)}
    items.sort(key=lambda x: (rank.get(x.risk_level, 99), x.upgrade_wave, x.package_name.lower()))

    risk_counts = {r: 0 for r in RISK_ORDER}
    for it in items:
        risk_counts[it.risk_level] = risk_counts.get(it.risk_level, 0) + 1

    waves = {
        "Wave 1 — Safe Patches (Apply First)": [
            f"{i.package_name} ({i.current_version} -> {i.proposed_version})"
            for i in items
            if i.upgrade_wave == 1
        ],
        "Wave 2 — Minor Upgrades & Bridges (Verify Tests)": [
            f"{i.package_name} ({i.current_version} -> {i.proposed_version})"
            for i in items
            if i.upgrade_wave == 2
        ],
        "Wave 3 — Major / Breaking Migrations (Manual Review & Isolated Branch)": [
            f"{i.package_name} ({i.current_version} -> {i.proposed_version})"
            for i in items
            if i.upgrade_wave == 3
        ],
    }

    checklist: List[str] = [
        "Create a dedicated upgrade branch and snapshot current lockfile + passing test baseline.",
    ]
    for c in conflicts:
        checklist.append(f"[COMPATIBILITY BLOCKER] Resolve `{c.rule_id}`: {c.detail}")
    seen_checks = set(checklist)
    for it in items:
        for chk in it.testing_checks:
            entry = f"[{it.package_name}] {chk}"
            if entry not in seen_checks:
                seen_checks.add(entry)
                checklist.append(entry)
    checklist.append("Run end-to-end regression suite in staging and verify rollback procedure before production deploy.")

    manual_cnt = sum(1 for i in items if i.manual_review_required)
    upgradable_cnt = sum(1 for i in items if i.bump_type != "UP_TO_DATE")
    if manual_cnt >= 3 or conflicts:
        overall_effort = "High (Multi-Sprint Phased Migration)"
    elif manual_cnt >= 1:
        overall_effort = "Medium (Targeted Major Migration)"
    elif upgradable_cnt >= 1:
        overall_effort = "Low (Routine Minor/Patch Maintenance)"
    else:
        overall_effort = "None (All Dependencies Current)"

    plan_id = f"UPG-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"
    return UpgradePlanReport(
        plan_id=plan_id,
        project_name=project_name,
        source_format=source_format,
        created_at=datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC"),
        total_packages=len(items),
        upgradable_count=upgradable_cnt,
        manual_review_count=manual_cnt,
        conflicts_count=len(conflicts),
        overall_effort=overall_effort,
        risk_counts=risk_counts,
        items=items,
        conflicts=conflicts,
        upgrade_waves=waves,
        testing_checklist=checklist,
    )


# ---------------------------------------------------------------------------
# Local Ollama (Qwen3) AI Migration Plan Generator + Grounded Fallback
# ---------------------------------------------------------------------------
def build_deterministic_migration_plan(report: UpgradePlanReport) -> str:
    lines = [
        f"# Dependency Upgrade & Migration Plan — {report.project_name}",
        f"**Plan ID:** `{report.plan_id}` | **Format:** `{report.source_format}` | "
        f"**Overall Effort:** {report.overall_effort} | **Manual Review Needed:** `{report.manual_review_count}`",
        "",
    ]
    if report.conflicts:
        lines.append("## 🚨 Cross-Package Compatibility Conflicts (Resolve First)")
        for c in report.conflicts:
            lines.append(f"- **`{c.rule_id}` ({', '.join(c.packages)}):** {c.detail}")
        lines.append("")

    lines.append("## 🧭 Recommended Phased Upgrade Order")
    for wave_name, pkgs in report.upgrade_waves.items():
        lines.append(f"### {wave_name}")
        if pkgs:
            for p in pkgs:
                lines.append(f"- `{p}`")
        else:
            lines.append("- *No packages in this wave.*")
        lines.append("")

    manual_items = [i for i in report.items if i.manual_review_required]
    if manual_items:
        lines.append("## ⚠️ High-Risk Upgrades Requiring Manual Review")
        for it in manual_items:
            lines.append(f"### `{it.package_name}`: `{it.current_version}` → `{it.proposed_version}` ({it.bump_type})")
            lines.append(f"- **Recommendation:** {it.migration_advice}")
            if it.breaking_changes:
                lines.append("- **Breaking Changes from Release Notes:**")
                for bc in it.breaking_changes:
                    lines.append(f"  - {bc}")
            lines.append("")

    lines.append("## ✅ Pre- & Post-Upgrade Testing Checklist")
    for chk in report.testing_checklist:
        lines.append(f"- [ ] {chk}")

    return "\n".join(lines).strip()


def generate_ai_migration_plan(report: UpgradePlanReport) -> Tuple[str, str]:
    det_plan = build_deterministic_migration_plan(report)
    if report.upgradable_count == 0:
        return det_plan, "Deterministic Grounded Check (All Up-to-Date)"

    payload = {
        "project": report.project_name,
        "overall_effort": report.overall_effort,
        "conflicts": [c.model_dump() for c in report.conflicts],
        "waves": report.upgrade_waves,
        "flagged_upgrades": [
            {
                "package": i.package_name,
                "from": i.current_version,
                "to": i.proposed_version,
                "bump": i.bump_type,
                "breaking_changes": i.breaking_changes,
                "advice": i.migration_advice,
            }
            for i in report.items
            if i.bump_type != "UP_TO_DATE"
        ][:15],
    }

    prompt = (
        "You are a Staff Software & DevOps Engineer planning safe dependency upgrades. "
        "Using ONLY the verified version upgrades, breaking release notes, and compatibility conflicts below "
        "(do NOT invent packages or fake breaking changes), write a clear Markdown migration plan with:\n"
        "1. Executive Upgrade Strategy\n"
        "2. Recommended Wave-by-Wave Upgrade Order (why this order prevents breakage)\n"
        "3. Specific Code Review Actions for each Manual-Review / Major upgrade\n"
        "4. Actionable Testing Checklist (`- [ ] ...`)\n\n"
        f"Verified Upgrade Data JSON:\n{json.dumps(payload, indent=2)}"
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
            timeout=30,
        )
        res.raise_for_status()
        content = res.json().get("message", {}).get("content", "").strip()
        content = re.sub(r"<think>.*?</think>", "", content, flags=re.DOTALL).strip()
        if content:
            return content, f"Ollama ({MODEL_NAME})"
    except Exception:
        pass

    return det_plan, "Deterministic Grounded Fallback (Ollama Offline)"


# ---------------------------------------------------------------------------
# SQLite Upgrade History Persistence
# ---------------------------------------------------------------------------
def init_db(db_path: str = DB_PATH) -> None:
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS upgrade_plans (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                plan_id TEXT NOT NULL,
                created_at TEXT NOT NULL,
                project_name TEXT NOT NULL,
                source_format TEXT NOT NULL,
                total_packages INTEGER NOT NULL,
                upgradable_count INTEGER NOT NULL,
                manual_review_count INTEGER NOT NULL,
                conflicts_count INTEGER NOT NULL,
                overall_effort TEXT NOT NULL,
                report_json TEXT NOT NULL
            )
            """
        )


def save_plan_to_db(report: UpgradePlanReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            INSERT INTO upgrade_plans (
                plan_id, created_at, project_name, source_format,
                total_packages, upgradable_count, manual_review_count,
                conflicts_count, overall_effort, report_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                report.plan_id,
                report.created_at,
                report.project_name,
                report.source_format,
                report.total_packages,
                report.upgradable_count,
                report.manual_review_count,
                report.conflicts_count,
                report.overall_effort,
                report.model_dump_json(),
            ),
        )


def load_plan_history(db_path: str = DB_PATH, limit: int = 50) -> pd.DataFrame:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        return pd.read_sql_query(
            """
            SELECT plan_id, created_at, project_name, source_format,
                   total_packages, upgradable_count, manual_review_count,
                   conflicts_count, overall_effort
            FROM upgrade_plans
            ORDER BY id DESC
            LIMIT ?
            """,
            conn,
            params=(limit,),
        )


# ---------------------------------------------------------------------------
# Multi-Format Exporters (Markdown, Standalone HTML, Excel)
# ---------------------------------------------------------------------------
def build_html_migration_report(report: UpgradePlanReport) -> str:
    rows = []
    for it in report.items:
        col = RISK_COLORS.get(it.risk_level, "#475569")
        bc_html = (
            "<ul>" + "".join(f"<li>{html_lib.escape(b)}</li>" for b in it.breaking_changes) + "</ul>"
            if it.breaking_changes
            else "None known"
        )
        rows.append(
            f"""
            <tr>
              <td><span class="badge" style="background:{col};">{html_lib.escape(it.risk_level)}</span></td>
              <td><strong>{html_lib.escape(it.package_name)}</strong></td>
              <td><code>{html_lib.escape(it.current_version)}</code> &rarr; <code>{html_lib.escape(it.proposed_version)}</code> ({html_lib.escape(it.bump_type)})</td>
              <td>Wave {it.upgrade_wave}</td>
              <td>{html_lib.escape(it.migration_advice)}</td>
              <td>{bc_html}</td>
            </tr>
            """
        )
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Dependency Upgrade Plan — {html_lib.escape(report.project_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif; color: #0f172a; background: #f8fafc; margin: 28px; }}
    .card {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    .badge {{ display: inline-block; padding: 3px 9px; border-radius: 999px; color: #ffffff; font-size: 12px; font-weight: 700; }}
    table {{ width: 100%; border-collapse: collapse; background: #ffffff; }}
    th, td {{ border: 1px solid #cbd5e1; padding: 10px; text-align: left; vertical-align: top; font-size: 13px; }}
    th {{ background: #0f172a; color: #ffffff; }}
    ul {{ margin: 0; padding-left: 18px; }}
  </style>
</head>
<body>
  <main>
    <div class="card">
      <h1>Dependency Upgrade &amp; Migration Plan — {html_lib.escape(report.project_name)}</h1>
      <p><strong>Plan ID:</strong> {html_lib.escape(report.plan_id)} |
         <strong>Overall Effort:</strong> {html_lib.escape(report.overall_effort)} |
         <strong>Upgradable:</strong> {report.upgradable_count}/{report.total_packages} |
         <strong>Manual Review:</strong> {report.manual_review_count} |
         <strong>Conflicts:</strong> {report.conflicts_count}</p>
    </div>
    <div class="card">
      <h2>Package Compatibility Matrix</h2>
      <table>
        <thead>
          <tr>
            <th scope="col">Risk</th>
            <th scope="col">Package</th>
            <th scope="col">Version Change</th>
            <th scope="col">Wave</th>
            <th scope="col">Migration Recommendation</th>
            <th scope="col">Breaking Changes</th>
          </tr>
        </thead>
        <tbody>{"".join(rows)}</tbody>
      </table>
    </div>
  </main>
</body>
</html>"""


def build_excel_migration_report(report: UpgradePlanReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Plan ID", "Value": report.plan_id},
            {"Metric": "Project", "Value": report.project_name},
            {"Metric": "Source Format", "Value": report.source_format},
            {"Metric": "Created At", "Value": report.created_at},
            {"Metric": "Total Packages", "Value": report.total_packages},
            {"Metric": "Upgradable Packages", "Value": report.upgradable_count},
            {"Metric": "Manual Review Required", "Value": report.manual_review_count},
            {"Metric": "Compatibility Conflicts", "Value": report.conflicts_count},
            {"Metric": "Overall Effort", "Value": report.overall_effort},
            {"Metric": "AI Source", "Value": report.ai_source},
        ]
    )
    matrix_df = pd.DataFrame(
        [
            {
                "Package": i.package_name,
                "Ecosystem": i.ecosystem,
                "Current": i.current_version,
                "Proposed": i.proposed_version,
                "Bump": i.bump_type,
                "Risk Level": i.risk_level,
                "Manual Review": i.manual_review_required,
                "Upgrade Wave": i.upgrade_wave,
                "Effort": i.effort_estimate,
                "Breaking Changes": " | ".join(i.breaking_changes),
                "Migration Advice": i.migration_advice,
            }
            for i in report.items
        ]
    )
    waves_rows = [
        {"Upgrade Wave": w, "Package Upgrade": pkg}
        for w, pkgs in report.upgrade_waves.items()
        for pkg in pkgs
    ]
    waves_df = pd.DataFrame(waves_rows, columns=["Upgrade Wave", "Package Upgrade"])
    chk_df = pd.DataFrame(
        [{"Step": idx, "Verification Check": c} for idx, c in enumerate(report.testing_checklist, start=1)]
    )

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Upgrade_Summary", index=False)
        matrix_df.to_excel(writer, sheet_name="Package_Matrix", index=False)
        waves_df.to_excel(writer, sheet_name="Upgrade_Waves", index=False)
        chk_df.to_excel(writer, sheet_name="Testing_Checklist", index=False)
    return buf.getvalue()


# ---------------------------------------------------------------------------
# Streamlit User Interface
# ---------------------------------------------------------------------------
def render_app() -> None:
    st.set_page_config(
        page_title="Day 89 — AI-Powered Dependency Upgrade Planner",
        page_icon="📦",
        layout="wide",
    )
    init_db()

    st.title("📦 AI-Powered Dependency Upgrade Planner")
    st.caption(
        "Day 89 • Upgrade Compatibility, Breaking-Change Review, Phased Rollout Order & Ollama Qwen3 Migration Plans"
    )

    with st.sidebar:
        st.header("⚙️ Dependency Input")
        input_mode = st.radio(
            "Manifest Source",
            ["Built-In Demo Manifest", "Upload requirements.txt / package.json", "Paste Manifest Text"],
            key="upg_input_mode",
        )

        selected_demo = ""
        uploaded = None
        pasted_text = ""
        pasted_format = "requirements.txt"
        proj_name = "Manufacturing ERP Backend"

        if input_mode == "Built-In Demo Manifest":
            selected_demo = st.selectbox(
                "Sample Dependency File",
                list(DEMO_MANIFESTS.keys()),
                key="upg_demo_select",
            )
            st.info(DEMO_MANIFESTS[selected_demo]["description"])
            proj_name = DEMO_MANIFESTS[selected_demo]["project_name"]
        elif input_mode == "Upload requirements.txt / package.json":
            uploaded = st.file_uploader("Upload Manifest", type=["txt", "json"], key="upg_uploader")
            proj_name = st.text_input("Project Name", value="Uploaded Project", key="upg_proj_up")
        else:
            proj_name = st.text_input("Project Name", value="Custom Application", key="upg_proj_paste")
            pasted_format = st.selectbox("Manifest Format", ["requirements.txt", "package.json"], key="upg_fmt_paste")
            pasted_text = st.text_area(
                "Paste Dependency Manifest",
                value=DEMO_MANIFESTS[list(DEMO_MANIFESTS.keys())[0]]["content"],
                height=180,
                key="upg_text_paste",
            )

        overrides_text = st.text_area(
            "Optional Target Version Overrides (one per line: `pkg==version`, e.g. `fastapi==0.99.1` to test a conflict!)",
            value="",
            height=75,
            key="upg_overrides_area",
        )
        allow_live = st.checkbox("Query live PyPI / npm registry for unknown latest versions", value=False, key="upg_live_chk")
        use_ai = st.checkbox(f"Generate AI Migration Plan via Ollama ({MODEL_NAME})", value=True, key="upg_ai_chk")
        run_btn = st.button("🚀 Analyze Upgrades & Build Plan", type="primary", use_container_width=True, key="upg_run_btn")

    if run_btn or "day89_report" not in st.session_state:
        with st.spinner("Comparing versions with `packaging`, checking compatibility rules, and drafting migration plan..."):
            try:
                overrides: Dict[str, str] = {}
                for line in overrides_text.splitlines():
                    if "==" in line:
                        k, v = line.split("==", 1)
                        overrides[k.strip().lower()] = v.strip()

                if input_mode == "Upload requirements.txt / package.json" and uploaded is not None:
                    text = uploaded.read().decode("utf-8", errors="ignore")
                    if uploaded.name.lower().endswith(".json"):
                        raw_pkgs = parse_package_json(text)
                        fmt = "package.json"
                    else:
                        raw_pkgs = parse_requirements_txt(text)
                        fmt = "requirements.txt"
                elif input_mode == "Paste Manifest Text" and run_btn:
                    if pasted_format == "package.json":
                        raw_pkgs = parse_package_json(pasted_text)
                        fmt = "package.json"
                    else:
                        raw_pkgs = parse_requirements_txt(pasted_text)
                        fmt = "requirements.txt"
                else:
                    demo = DEMO_MANIFESTS[selected_demo or list(DEMO_MANIFESTS.keys())[0]]
                    fmt = demo["format"]
                    raw_pkgs = (
                        parse_package_json(demo["content"])
                        if fmt == "package.json"
                        else parse_requirements_txt(demo["content"])
                    )

                report = build_upgrade_plan(
                    raw_packages=raw_pkgs,
                    project_name=proj_name,
                    source_format=fmt,
                    proposed_overrides=overrides,
                    allow_live_registry=allow_live,
                )
                if use_ai:
                    plan_md, ai_src = generate_ai_migration_plan(report)
                else:
                    plan_md, ai_src = build_deterministic_migration_plan(report), "Deterministic Grounded Check"
                report.ai_migration_plan_md = plan_md
                report.ai_source = ai_src
                save_plan_to_db(report)
                st.session_state["day89_report"] = report
            except Exception as exc:
                st.error(f"Upgrade planning failed: {exc}")
                return

    report: UpgradePlanReport = st.session_state["day89_report"]

    if report.conflicts:
        for c in report.conflicts:
            st.error(f"🚨 **Compatibility Conflict (`{c.rule_id}`):** {c.detail}")

    # KPI Row
    k1, k2, k3, k4, k5 = st.columns(5)
    k1.metric("Packages Audited", report.total_packages)
    k2.metric("Available Upgrades", report.upgradable_count)
    k3.metric("Manual Review Needed", report.manual_review_count)
    k4.metric("Peer Conflicts", report.conflicts_count)
    k5.metric("Estimated Effort", report.overall_effort.split(" ")[0])

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "🔍 Version Matrix & Breaking Changes",
            "🧭 Upgrade Order & Testing Checklist",
            "🤖 AI Migration Plan (Markdown)",
            "📦 Exports & Plan History",
        ]
    )

    # ------------------------------------------------------------------
    # Tab 1: Version Comparison Matrix & Release Notes Review
    # ------------------------------------------------------------------
    with tab1:
        c1, c2 = st.columns(2)
        with c1:
            risk_df = pd.DataFrame(
                [{"Risk": r, "Packages": report.risk_counts.get(r, 0)} for r in RISK_ORDER]
            )
            fig_r = px.bar(
                risk_df,
                x="Risk",
                y="Packages",
                color="Risk",
                color_discrete_map=RISK_COLORS,
                title="Upgrade Risk Distribution",
            )
            fig_r.update_layout(height=290, showlegend=False)
            st.plotly_chart(fig_r, use_container_width=True, key="upg_risk_chart")

        with c2:
            bump_counts: Dict[str, int] = {}
            for i in report.items:
                bump_counts[i.bump_type] = bump_counts.get(i.bump_type, 0) + 1
            fig_b = px.pie(
                pd.DataFrame([{"Bump": k, "Count": v} for k, v in bump_counts.items()]),
                names="Bump",
                values="Count",
                hole=0.45,
                title="SemVer Upgrade Breakdown (MAJOR / MINOR / PATCH)",
            )
            fig_b.update_layout(height=290)
            st.plotly_chart(fig_b, use_container_width=True, key="upg_bump_chart")

        st.dataframe(
            pd.DataFrame(
                [
                    {
                        "Risk": i.risk_level,
                        "Package": i.package_name,
                        "Current": i.current_version,
                        "Proposed": i.proposed_version,
                        "Bump": i.bump_type,
                        "Wave": f"Wave {i.upgrade_wave}" if i.upgrade_wave else "Current",
                        "Manual Review": "YES" if i.manual_review_required else "No",
                        "Effort": i.effort_estimate,
                    }
                    for i in report.items
                ]
            ),
            use_container_width=True,
            hide_index=True,
        )

        st.subheader("⚠️ Detailed Breaking-Change & Release-Note Review")
        for it in report.items:
            if it.bump_type == "UP_TO_DATE":
                continue
            with st.expander(
                f"[{it.risk_level}] `{it.package_name}` ({it.current_version} → {it.proposed_version} • {it.bump_type} • Wave {it.upgrade_wave})",
                expanded=it.manual_review_required,
            ):
                st.markdown(f"**Release Notes Summary:** {it.release_note_summary}")
                st.markdown(f"**Recommendation:** {it.migration_advice}")
                if it.breaking_changes:
                    st.markdown("**Breaking Changes to Inspect:**")
                    for bc in it.breaking_changes:
                        st.markdown(f"- {bc}")
                if it.testing_checks:
                    st.markdown("**Package Verification Steps:**")
                    for chk in it.testing_checks:
                        st.markdown(f"- [ ] {chk}")

    # ------------------------------------------------------------------
    # Tab 2: Upgrade Waves & Interactive Testing Checklist
    # ------------------------------------------------------------------
    with tab2:
        st.subheader("🧭 Recommended Phased Upgrade Order")
        for wave_title, pkgs in report.upgrade_waves.items():
            st.markdown(f"#### {wave_title}")
            if pkgs:
                for p in pkgs:
                    st.markdown(f"- `{p}`")
            else:
                st.caption("No packages assigned to this wave.")

        st.divider()
        st.subheader("✅ Interactive Testing & Verification Checklist")
        for idx, chk in enumerate(report.testing_checklist):
            st.checkbox(chk, key=f"upg_chk_{report.plan_id}_{idx}")

    # ------------------------------------------------------------------
    # Tab 3: AI Migration Plan
    # ------------------------------------------------------------------
    with tab3:
        st.caption(f"Generated via: **{report.ai_source}**")
        st.markdown(report.ai_migration_plan_md)

    # ------------------------------------------------------------------
    # Tab 4: Exports & SQLite History
    # ------------------------------------------------------------------
    with tab4:
        st.subheader("📦 Export Migration Plan & Audit Reports")
        e1, e2, e3, e4 = st.columns(4)
        with e1:
            st.download_button(
                "⬇️ Migration Plan (.md)",
                data=report.ai_migration_plan_md.encode("utf-8"),
                file_name=f"MIGRATION_PLAN_{report.plan_id}.md",
                mime="text/markdown",
                use_container_width=True,
                key="dl_upg_md",
            )
        with e2:
            st.download_button(
                "⬇️ HTML Upgrade Report",
                data=build_html_migration_report(report).encode("utf-8"),
                file_name=f"MIGRATION_PLAN_{report.plan_id}.html",
                mime="text/html",
                use_container_width=True,
                key="dl_upg_html",
            )
        with e3:
            st.download_button(
                "⬇️ JSON Plan Payload",
                data=report.model_dump_json(indent=2).encode("utf-8"),
                file_name=f"MIGRATION_PLAN_{report.plan_id}.json",
                mime="application/json",
                use_container_width=True,
                key="dl_upg_json",
            )
        with e4:
            st.download_button(
                "⬇️ Excel Upgrade Workbook",
                data=build_excel_migration_report(report),
                file_name=f"MIGRATION_PLAN_{report.plan_id}.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                use_container_width=True,
                key="dl_upg_xlsx",
            )

        st.divider()
        st.subheader("🕒 Persistent Upgrade Plan History (SQLite)")
        hist_df = load_plan_history()
        if not hist_df.empty:
            st.dataframe(hist_df, use_container_width=True, hide_index=True)
        else:
            st.caption("No upgrade plans saved yet.")


if __name__ == "__main__":
    render_app()
```

---

## ▶️ How to Run

1. **Install dependencies:**
   ```bash
   cd Practice-Lab/Day-89
   pip install -r requirements.txt
   ```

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
| Syntax Compilation (`py_compile`) | **PASS** | `Practice-Lab/Day-89/app.py` compiled cleanly with zero errors. |
| ERP FastAPI Backend (`requirements.txt`) | **PASS** | Audited **`9`** packages (`5 MANUAL_REVIEW`, `3 MODERATE_RISK`, `1 LOW_RISK`), flagged `pydantic` `1.10.18 → 2.10.4` (`MAJOR`, `Wave 3`, `4` breaking changes including `ConfigDict` and `.model_dump()`), assigned `openpyxl` patch to `Wave 1`. |
| Cross-Package Peer Conflict Checks | **PASS** | Caught **`FASTAPI_PYDANTIC_V2`** (`fastapi 0.99.1` + `pydantic 2.10.4`), **`PANDAS_NUMPY_V2`** (`pandas 1.5.3` + `numpy 2.1.3`), and **`REACT_DOM_LOCKSTEP`** (`react 19.0.0` + `react-dom 18.2.0`). |
| Web Portal Frontend (`package.json`) | **PASS** | Audited **`7`** npm packages across `dependencies` and `devDependencies` (`6 MANUAL_REVIEW`, `1 LOW_RISK`). |
| Healthy Microservice (`requirements.txt`) | **PASS** | Audited **`5`** packages (`0 MANUAL_REVIEW`, `0` conflicts, `Low` effort). |
| Multi-Format Exports & SQLite History | **PASS** | Exported **`4,745`-byte** Markdown migration plan, **`7,196`-byte** standalone HTML report, **4-sheet Excel workbook** (`Upgrade_Summary`, `Package_Matrix`, `Upgrade_Waves`, `Testing_Checklist`), and persisted **`2`** SQLite plan rows. |

---

## 🧠 Key Learnings

- **Deterministic Version Math (`packaging`)**: Accurate PEP 440 and SemVer comparison separates safe patches, backward-compatible minors, and high-risk major migrations.
- **0.x Breaking Thresholds & Peer Conflicts**: Catching coupled constraints (`FastAPI < 0.100 + Pydantic v2`, `Pandas < 2.2.2 + NumPy v2`, `React + React-DOM`) prevents broken builds before installing a single package.
- **Phased Wave Rollouts**: Sequencing patches first, minor bridges second, and isolated major migrations last keeps test failures small and reversible.
- **Grounded AI Migration Planning**: Local **Qwen3** synthesizes verified version deltas and release notes into a structured Markdown migration plan and verification checklist without inventing fake breaking changes.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0c776d2a-0124-4f2c-866f-8c1e17349f1a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/394208fd-7547-4620-bd58-e9bdabee4bb1" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7df46081-9d51-4153-82f9-5911d17b13a4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3e57557a-5ac8-4f79-9953-742cd38f47d0" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0a21c4b3-2eb5-486d-8423-d9a2a9931dbd" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/2a5df12c-e070-4e81-812b-31e6deff2948" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/d454d0f4-6c2e-4293-9710-ff2c21294473" />







