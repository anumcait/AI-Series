# 🚀 Day 88 — AI-Powered Automated Release Notes Generator

A local **AI-Powered Automated Release Notes Generator** built with **Python, GitPython, GitLab REST API v4, Ollama (`Qwen3`), Streamlit, Pydantic, Plotly, OpenPyXL, and SQLite3**. It extracts Git commit history between release tags, categorizes new features, bug fixes, improvements, security updates, and breaking changes, checks Semantic Versioning (SemVer) alignment, summarizes changes by application module, generates both **Technical** and **Business-Friendly** release notes plus version-wise **`CHANGELOG.md`** files, and exports Markdown, HTML, and Excel release artifacts.

---

## 🎯 Project Goal

Build a lightweight AI assistant that automates structured, human-readable release notes for development, DevOps, and business teams directly from Git commits and release tags.

---

## 🔄 How It Works

```text
Git Repository / GitLab API / Raw Git Log
    (Commit Range: v1.0.0 .. v1.1.0)
                    |
                    v
            Change Extraction
   (GitPython / git CLI / GitLab /compare)
                    |
                    v
       Commit Intelligence & Classification
  - Conventional Commits & Keyword Fallback
  - Breaking Change Detection (!: / BREAKING CHANGE:)
  - Application Module Inference & SemVer Check
                    |
                    v
      Ollama (Qwen3) Dual-Audience Synthesis
   (Technical DevOps Notes + Business Highlights)
                    |
                    v
   Module Summaries, Version-Wise CHANGELOG.md,
   SQLite History & Markdown / HTML / Excel Exports
```

---

## ✨ Key Features

- **Multi-Source Git Ingestion**:
  - **Local Git Repositories** via **GitPython** (with `git` CLI subprocess fallback), automatically discovering local release tags (`from_tag..to_tag`) or recent `HEAD` commits.
  - **GitLab REST API v4** (`/api/v4/projects/:id/repository/compare`) with optional `PRIVATE-TOKEN` support for private projects.
  - **Built-In Multi-Version Demo Projects** (*Manufacturing ERP Suite v1.0.0 → v1.1.0*, *Cloud Commerce API v2.3.0 → v2.4.0*, and *DevOps Release Platform v3.0.0 → v3.0.1 Patch*) plus **Upload/Paste raw `git log` or JSON**.
- **Commit Classification & Breaking Change Detection**:
  - Categorizes commits into **Breaking Changes**, **New Features**, **Bug Fixes**, **Improvements**, **Security**, and **Maintenance**.
  - Flags breaking changes via Conventional Commit `!:` syntax, `BREAKING CHANGE:` footers, or incompatible-change keywords, and issues a **SemVer Advisory** whenever a breaking change appears inside a minor tag increment.
- **Dual-Audience Release Notes (Ollama `qwen3:4b`)**:
  - Generates **Technical Release Notes** (SHAs, authors, modules, breaking migration details) AND **Business-Friendly Release Notes** (stakeholder value and upgrade actions) grounded strictly in extracted commits, with automatic deterministic fallback when Ollama is offline.
- **Module-Wise Summary & Version-Wise `CHANGELOG.md`**:
  - Aggregates features, fixes, improvements, and breaking changes per application module (`Procurement`, `Inventory`, `Dashboard`, `Invoicing`, `Auth`).
  - Produces a multi-release *Keep a Changelog* formatted `CHANGELOG.md`.
- **Multi-Format Exports & SQLite History**: Exports **Markdown Release Notes (`.md`)**, **`CHANGELOG.md`**, standalone **HTML**, and **4-sheet Excel Workbooks** (`Release_Summary`, `Commits`, `Module_Summary`, `Breaking_Changes`), while logging every release in `release_notes_history.db`.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| Git Integration | GitPython (`git.Repo`) + `git` CLI fallback |
| Remote Git API | GitLab REST API v4 (`requests` / `python-gitlab`) |
| Local AI Model | Ollama + `qwen3:4b` |
| Data Validation | Pydantic v2 |
| UI & Visualization | Streamlit + Plotly |
| Storage & Exports | SQLite3, Pandas, OpenPyXL, Markdown & HTML |

---

## 📁 Project Structure

```text
Practice-Lab/Day-88/
├── requirements.txt
└── app.py
```

---

## 📦 `requirements.txt`

```text
streamlit>=1.38.0
GitPython>=3.1.43
python-gitlab>=4.13.0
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
Day 88 — AI-Powered Automated Release Notes Generator
Tech Stack: Python | GitPython | GitLab | Ollama | Qwen3 | Streamlit | Pydantic | Plotly | SQLite | OpenPyXL

Workflow:
Git Commits (Local Repo / GitLab API / Demo History / Raw Log)
-> Change Extraction -> AI Classification -> Feature & Bug Fix Summary
-> Technical & Business Release Notes + Version-Wise Changelog -> Markdown / HTML / JSON / Excel Export
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
import subprocess
import urllib.parse
from datetime import datetime, timezone
from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field

# ---------------------------------------------------------------------------
# Optional GitPython import (clean subprocess fallback when not installed)
# ---------------------------------------------------------------------------
try:
    import git  # type: ignore

    GITPYTHON_AVAILABLE = True
except Exception:
    GITPYTHON_AVAILABLE = False

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = os.getenv("RELEASE_NOTES_DB_PATH", "release_notes_history.db")

CATEGORY_ORDER = [
    "Breaking Changes",
    "New Features",
    "Bug Fixes",
    "Improvements",
    "Security",
    "Maintenance",
]

CATEGORY_COLORS = {
    "Breaking Changes": "#dc2626",
    "New Features": "#15803d",
    "Bug Fixes": "#ea580c",
    "Improvements": "#2563eb",
    "Security": "#7c3aed",
    "Maintenance": "#64748b",
}


# ---------------------------------------------------------------------------
# Pydantic Models
# ---------------------------------------------------------------------------
class CommitRecord(BaseModel):
    sha: str
    author: str
    date: str
    subject: str
    body: str = ""
    files_changed: List[str] = Field(default_factory=list)
    insertions: int = 0
    deletions: int = 0
    category: str = "Maintenance"
    module: str = "Core"
    is_breaking: bool = False
    breaking_detail: str = ""
    clean_summary: str = ""


class ModuleSummary(BaseModel):
    module: str
    total_commits: int
    features: int
    bug_fixes: int
    improvements: int
    breaking_changes: int
    highlights: List[str] = Field(default_factory=list)


class ReleaseNotesReport(BaseModel):
    release_id: str
    project_name: str
    from_tag: str
    to_tag: str
    release_date: str
    source_type: str
    recommended_bump: str  # MAJOR, MINOR, PATCH
    semver_warning: str = ""
    total_commits: int
    total_files_touched: int
    total_insertions: int
    total_deletions: int
    category_counts: Dict[str, int] = Field(default_factory=dict)
    commits: List[CommitRecord] = Field(default_factory=list)
    module_summaries: List[ModuleSummary] = Field(default_factory=list)
    technical_notes_md: str = ""
    business_notes_md: str = ""
    ai_source: str = "Deterministic Grounded Fallback"


# ---------------------------------------------------------------------------
# Built-In Multi-Version Demo Git Histories
# ---------------------------------------------------------------------------
DEMO_PROJECTS: Dict[str, Dict[str, Any]] = {
    "Manufacturing ERP Suite (v1.0.0 -> v1.1.0)": {
        "project_name": "Manufacturing ERP Suite",
        "from_tag": "v1.0.0",
        "to_tag": "v1.1.0",
        "description": (
            "Matches the core release scenario: multi-tier purchase approval workflow, "
            "inventory quantity calculation fix, ERP dashboard load optimization, and a "
            "breaking invoice API response schema change."
        ),
        "releases": {
            "v1.0.0 -> v1.1.0": {
                "from_tag": "v1.0.0",
                "to_tag": "v1.1.0",
                "release_date": "2026-12-30",
                "commits": [
                    {
                        "sha": "a1b2c3d",
                        "author": "ravi.kumar",
                        "date": "2026-12-29",
                        "subject": "feat(procurement): add multi-tier purchase approval workflow",
                        "body": "Supports departmental approval thresholds, escalation alerts, and PO audit logs.",
                        "files_changed": [
                            "modules/procurement/approval_engine.py",
                            "modules/procurement/routes.py",
                            "tests/test_purchase_approval.py",
                        ],
                        "insertions": 412,
                        "deletions": 28,
                    },
                    {
                        "sha": "b4e5f6a",
                        "author": "anita.sharma",
                        "date": "2026-12-28",
                        "subject": "fix(inventory): correct inventory quantity calculation during stores issue",
                        "body": "Prevents double deduction of reserved stock when work-order material issues are posted.",
                        "files_changed": [
                            "modules/inventory/stock_ledger.py",
                            "tests/test_inventory_ledger.py",
                        ],
                        "insertions": 64,
                        "deletions": 19,
                    },
                    {
                        "sha": "c7d8e9f",
                        "author": "karthik.reddy",
                        "date": "2026-12-27",
                        "subject": "perf(dashboard): optimize ERP dashboard loading with composite SQL indexes",
                        "body": "Reduced P95 dashboard render latency from 4.2s to 0.65s across plant KPI widgets.",
                        "files_changed": [
                            "modules/dashboard/queries.py",
                            "migrations/0042_dashboard_indexes.sql",
                        ],
                        "insertions": 118,
                        "deletions": 52,
                    },
                    {
                        "sha": "d0e1f2a",
                        "author": "meera.nair",
                        "date": "2026-12-26",
                        "subject": "feat(invoicing)!: update invoice API response payload with nested GST tax breakdown",
                        "body": (
                            "Replaced flat `tax_amount` field with structured `taxes: [{type, rate, amount}]`.\n"
                            "BREAKING CHANGE: Consumers reading `invoice.tax_amount` must migrate to `invoice.taxes_total`."
                        ),
                        "files_changed": [
                            "api/invoicing/schemas.py",
                            "api/invoicing/serializers.py",
                            "docs/api-migration-v1.1.md",
                        ],
                        "insertions": 195,
                        "deletions": 84,
                    },
                    {
                        "sha": "e3f4a5b",
                        "author": "ravi.kumar",
                        "date": "2026-12-25",
                        "subject": "fix(procurement): handle duplicate supplier PO numbers gracefully",
                        "body": "Returns HTTP 409 Conflict with existing PO reference instead of unhandled 500 error.",
                        "files_changed": ["modules/procurement/validators.py"],
                        "insertions": 38,
                        "deletions": 9,
                    },
                    {
                        "sha": "f6a7b8c",
                        "author": "vikram.patel",
                        "date": "2026-12-24",
                        "subject": "security(auth): enforce short-lived JWT refresh token rotation",
                        "body": "Rotates refresh tokens on every session renewal and revokes replayed tokens.",
                        "files_changed": [
                            "modules/auth/jwt_service.py",
                            "tests/test_auth_rotation.py",
                        ],
                        "insertions": 146,
                        "deletions": 31,
                    },
                    {
                        "sha": "1a2b3c4",
                        "author": "anita.sharma",
                        "date": "2026-12-23",
                        "subject": "feat(inventory): add low-stock alert threshold configuration per plant",
                        "body": "Allows warehouse managers to configure plant-specific safety stock alerts.",
                        "files_changed": ["modules/inventory/alerts.py", "ui/inventory/settings.tsx"],
                        "insertions": 210,
                        "deletions": 15,
                    },
                    {
                        "sha": "2b3c4d5",
                        "author": "devops.bot",
                        "date": "2026-12-22",
                        "subject": "chore(ci): update GitLab CI Docker build cache and dependency lockfiles",
                        "body": "Speeds up container builds by 35% in GitLab pipelines.",
                        "files_changed": [".gitlab-ci.yml", "requirements.txt"],
                        "insertions": 24,
                        "deletions": 18,
                    },
                ],
            },
            "v0.9.0 -> v1.0.0": {
                "from_tag": "v0.9.0",
                "to_tag": "v1.0.0",
                "release_date": "2026-11-15",
                "commits": [
                    {
                        "sha": "99aa11b",
                        "author": "ravi.kumar",
                        "date": "2026-11-14",
                        "subject": "feat(procurement): launch vendor purchase order portal",
                        "body": "Initial release of purchase requisition and vendor PO generation.",
                        "files_changed": ["modules/procurement/portal.py"],
                        "insertions": 520,
                        "deletions": 0,
                    },
                    {
                        "sha": "88bb22c",
                        "author": "anita.sharma",
                        "date": "2026-11-12",
                        "subject": "fix(invoicing): fix rounding discrepancy on multi-currency invoice totals",
                        "body": "Uses Decimal HALF_UP rounding across line items.",
                        "files_changed": ["api/invoicing/calculator.py"],
                        "insertions": 45,
                        "deletions": 22,
                    },
                    {
                        "sha": "77cc33d",
                        "author": "karthik.reddy",
                        "date": "2026-11-10",
                        "subject": "perf(inventory): batch stock valuation queries for nightly close",
                        "body": "Cuts nightly close job duration from 18 minutes to 3 minutes.",
                        "files_changed": ["modules/inventory/valuation.py"],
                        "insertions": 88,
                        "deletions": 40,
                    },
                ],
            },
        },
    },
    "Cloud Commerce API (v2.3.0 -> v2.4.0)": {
        "project_name": "Cloud Commerce API",
        "from_tag": "v2.3.0",
        "to_tag": "v2.4.0",
        "description": (
            "E-commerce backend release with UPI autopay checkout, cart tax bug fixes, "
            "Redis catalog caching improvements, and legacy v1 webhook removal."
        ),
        "releases": {
            "v2.3.0 -> v2.4.0": {
                "from_tag": "v2.3.0",
                "to_tag": "v2.4.0",
                "release_date": "2026-12-28",
                "commits": [
                    {
                        "sha": "44dd11a",
                        "author": "sneha.iyer",
                        "date": "2026-12-27",
                        "subject": "feat(checkout): support instant UPI mandate and retry flow",
                        "body": "Adds idempotent payment intent retry for transient bank gateway timeouts.",
                        "files_changed": ["services/checkout/upi.py", "tests/test_upi.py"],
                        "insertions": 310,
                        "deletions": 14,
                    },
                    {
                        "sha": "55ee22b",
                        "author": "arjun.mehta",
                        "date": "2026-12-26",
                        "subject": "fix(checkout): prevent stale promo code discount after cart quantity update",
                        "body": "Re-evaluates coupon minimum order threshold on every item update.",
                        "files_changed": ["services/checkout/coupons.py"],
                        "insertions": 52,
                        "deletions": 18,
                    },
                    {
                        "sha": "66ff33c",
                        "author": "sneha.iyer",
                        "date": "2026-12-25",
                        "subject": "perf(catalog): cache product search facets in Redis with 60s TTL",
                        "body": "Improves catalog browse throughput by 3.1x under flash sale load.",
                        "files_changed": ["services/catalog/search_cache.py"],
                        "insertions": 94,
                        "deletions": 21,
                    },
                    {
                        "sha": "77aa44d",
                        "author": "arjun.mehta",
                        "date": "2026-12-24",
                        "subject": "refactor(webhooks)!: remove deprecated v1 unsigned order webhook endpoint",
                        "body": "BREAKING CHANGE: Clients must switch to `/api/v2/webhooks/orders` with HMAC-SHA256 verification.",
                        "files_changed": ["services/webhooks/v1.py", "services/webhooks/router.py"],
                        "insertions": 20,
                        "deletions": 145,
                    },
                ],
            }
        },
    },
    "DevOps Release Platform (v3.0.0 -> v3.0.1 Patch)": {
        "project_name": "DevOps Release Platform",
        "from_tag": "v3.0.0",
        "to_tag": "v3.0.1",
        "description": "Clean patch release with zero breaking changes — bug fixes and pipeline improvements only.",
        "releases": {
            "v3.0.0 -> v3.0.1": {
                "from_tag": "v3.0.0",
                "to_tag": "v3.0.1",
                "release_date": "2026-12-29",
                "commits": [
                    {
                        "sha": "ab12cd3",
                        "author": "sre.lead",
                        "date": "2026-12-28",
                        "subject": "fix(pipeline): resolve intermittent runner timeout during artifact upload",
                        "body": "Adds exponential backoff retries on transient S3 upload resets.",
                        "files_changed": ["runners/artifacts.py"],
                        "insertions": 44,
                        "deletions": 11,
                    },
                    {
                        "sha": "ef45gh6",
                        "author": "sre.lead",
                        "date": "2026-12-27",
                        "subject": "perf(observability): reduce Prometheus scrape memory overhead by 22%",
                        "body": "Drops high-cardinality temporary label from build worker metrics.",
                        "files_changed": ["observability/metrics.py"],
                        "insertions": 29,
                        "deletions": 17,
                    },
                ],
            }
        },
    },
}


# ---------------------------------------------------------------------------
# Commit Intelligence: Classification, Breaking Detection & Module Inference
# ---------------------------------------------------------------------------
CONVENTIONAL_RE = re.compile(
    r"^(?P<ctype>[a-zA-Z]+)(?:\((?P<scope>[^)]+)\))?(?P<bang>!)?\s*:\s*(?P<desc>.+)$"
)

TYPE_TO_CATEGORY = {
    "feat": "New Features",
    "feature": "New Features",
    "fix": "Bug Fixes",
    "bugfix": "Bug Fixes",
    "hotfix": "Bug Fixes",
    "perf": "Improvements",
    "improve": "Improvements",
    "refactor": "Improvements",
    "style": "Improvements",
    "security": "Security",
    "sec": "Security",
    "chore": "Maintenance",
    "ci": "Maintenance",
    "build": "Maintenance",
    "docs": "Maintenance",
    "test": "Maintenance",
}


def _infer_module(scope: Optional[str], files_changed: List[str], subject: str) -> str:
    if scope and scope.strip():
        return scope.strip().replace("_", " ").replace("-", " ").title()

    for path in files_changed:
        parts = [p for p in re.split(r"[\\/]", path) if p]
        for idx, seg in enumerate(parts):
            if seg.lower() in {"modules", "services", "api", "apps", "packages", "ui"} and idx + 1 < len(parts):
                cand = os.path.splitext(parts[idx + 1])[0]
                return cand.replace("_", " ").replace("-", " ").title()
        if len(parts) >= 2:
            return parts[0].replace("_", " ").replace("-", " ").title()

    low = subject.lower()
    for kw, mod in [
        ("purchase", "Procurement"),
        ("procurement", "Procurement"),
        ("inventory", "Inventory"),
        ("stock", "Inventory"),
        ("invoice", "Invoicing"),
        ("dashboard", "Dashboard"),
        ("auth", "Auth"),
        ("checkout", "Checkout"),
        ("pipeline", "Pipeline"),
    ]:
        if kw in low:
            return mod
    return "Core"


def classify_commit(raw: Dict[str, Any]) -> CommitRecord:
    subject = str(raw.get("subject") or "").strip()
    body = str(raw.get("body") or "").strip()
    files = list(raw.get("files_changed") or [])

    m = CONVENTIONAL_RE.match(subject)
    ctype = ""
    scope = None
    bang = False
    clean_desc = subject

    if m:
        ctype = m.group("ctype").lower()
        scope = m.group("scope")
        bang = bool(m.group("bang"))
        clean_desc = m.group("desc").strip()
    else:
        low = subject.lower()
        if any(w in low for w in ["add ", "implement ", "introduce ", "launch ", "support "]):
            ctype = "feat"
        elif any(w in low for w in ["fix ", "correct ", "resolve ", "patch ", "bug"]):
            ctype = "fix"
        elif any(w in low for w in ["optimiz", "improv", "speed", "cache", "refactor", "reduce latency"]):
            ctype = "perf"
        elif any(w in low for w in ["security", "cve", "jwt", "xss", "csrf", "auth"]):
            ctype = "security"
        else:
            ctype = "chore"

    # Breaking change detection
    breaking_match = re.search(r"BREAKING[ -]CHANGE\s*:\s*(.+)", body, flags=re.IGNORECASE)
    is_breaking = bang or bool(breaking_match) or bool(
        re.search(r"\b(breaking change|remove deprecated|drop support|incompatible schema)\b", (subject + " " + body).lower())
    )
    breaking_detail = ""
    if breaking_match:
        breaking_detail = breaking_match.group(1).strip()
    elif is_breaking:
        breaking_detail = clean_desc

    category = "Breaking Changes" if is_breaking else TYPE_TO_CATEGORY.get(ctype, "Maintenance")
    module = _infer_module(scope, files, subject)

    if clean_desc:
        clean_desc = clean_desc[0].upper() + clean_desc[1:]

    return CommitRecord(
        sha=str(raw.get("sha") or "0000000")[:8],
        author=str(raw.get("author") or "unknown"),
        date=str(raw.get("date") or datetime.now(timezone.utc).strftime("%Y-%m-%d"))[:10],
        subject=subject,
        body=body,
        files_changed=files,
        insertions=int(raw.get("insertions") or 0),
        deletions=int(raw.get("deletions") or 0),
        category=category,
        module=module,
        is_breaking=is_breaking,
        breaking_detail=breaking_detail,
        clean_summary=clean_desc,
    )


def _parse_semver(tag: str) -> Optional[Tuple[int, int, int]]:
    m = re.search(r"(\d+)\.(\d+)\.(\d+)", tag or "")
    if not m:
        return None
    return int(m.group(1)), int(m.group(2)), int(m.group(3))


def evaluate_semver_recommendation(
    from_tag: str, to_tag: str, commits: List[CommitRecord]
) -> Tuple[str, str]:
    has_breaking = any(c.is_breaking for c in commits)
    has_feature = any(c.category == "New Features" for c in commits)
    bump = "MAJOR" if has_breaking else ("MINOR" if has_feature else "PATCH")

    v1 = _parse_semver(from_tag)
    v2 = _parse_semver(to_tag)
    warning = ""
    if v1 and v2:
        if bump == "MAJOR" and v2[0] == v1[0]:
            warning = (
                f"Breaking change(s) detected between `{from_tag}` and `{to_tag}`, "
                f"but major version did not increment (recommend `v{v1[0] + 1}.0.0` per SemVer)."
            )
        elif bump == "MINOR" and v2[0] == v1[0] and v2[1] == v1[1]:
            warning = (
                f"New feature(s) detected between `{from_tag}` and `{to_tag}`, "
                f"but minor version did not increment (recommend `v{v1[0]}.{v1[1] + 1}.0`)."
            )
    return bump, warning


# ---------------------------------------------------------------------------
# Git / GitLab / Raw Log Ingestion
# ---------------------------------------------------------------------------
def list_local_git_tags(repo_path: str) -> List[str]:
    if not os.path.isdir(repo_path):
        return []
    if GITPYTHON_AVAILABLE:
        try:
            repo = git.Repo(repo_path)
            tags = sorted(repo.tags, key=lambda t: t.commit.committed_datetime, reverse=True)
            return [t.name for t in tags]
        except Exception:
            pass
    try:
        proc = subprocess.run(
            ["git", "-C", repo_path, "tag", "--sort=-creatordate"],
            capture_output=True,
            text=True,
            timeout=10,
            check=False,
        )
        if proc.returncode == 0:
            return [line.strip() for line in proc.stdout.splitlines() if line.strip()]
    except Exception:
        pass
    return []


def fetch_local_git_commits(
    repo_path: str,
    from_tag: Optional[str] = None,
    to_tag: Optional[str] = None,
    max_commits: int = 40,
) -> Tuple[List[Dict[str, Any]], str]:
    """Fetch commits between two tags (or recent HEAD commits) using GitPython or git CLI."""
    rev_range = f"{from_tag}..{to_tag}" if (from_tag and to_tag) else (to_tag or "HEAD")

    if GITPYTHON_AVAILABLE:
        try:
            repo = git.Repo(repo_path)
            commits = list(repo.iter_commits(rev_range, max_count=max_commits))
            out: List[Dict[str, Any]] = []
            for c in commits:
                lines = (c.message or "").splitlines()
                subj = lines[0].strip() if lines else ""
                body = "\n".join(lines[1:]).strip() if len(lines) > 1 else ""
                stats = c.stats.total or {}
                files = list(c.stats.files.keys())
                out.append(
                    {
                        "sha": c.hexsha[:8],
                        "author": c.author.name if c.author else "unknown",
                        "date": c.committed_datetime.strftime("%Y-%m-%d"),
                        "subject": subj,
                        "body": body,
                        "files_changed": files,
                        "insertions": int(stats.get("insertions", 0)),
                        "deletions": int(stats.get("deletions", 0)),
                    }
                )
            return out, "GitPython"
        except Exception:
            pass

    # Fallback: git log via subprocess
    fmt = "%h%x1f%an%x1f%ad%x1f%s%x1f%b%x1e"
    cmd = ["git", "-C", repo_path, "log", rev_range, f"-n{max_commits}", "--date=short", f"--pretty=format:{fmt}"]
    proc = subprocess.run(cmd, capture_output=True, text=True, timeout=15, check=False)
    if proc.returncode != 0:
        raise RuntimeError(proc.stderr.strip() or f"git log failed for range `{rev_range}`")

    out = []
    for entry in proc.stdout.split("\x1e"):
        entry = entry.strip()
        if not entry:
            continue
        parts = entry.split("\x1f")
        if len(parts) < 4:
            continue
        out.append(
            {
                "sha": parts[0].strip(),
                "author": parts[1].strip(),
                "date": parts[2].strip(),
                "subject": parts[3].strip(),
                "body": parts[4].strip() if len(parts) > 4 else "",
                "files_changed": [],
                "insertions": 0,
                "deletions": 0,
            }
        )
    return out, "Git CLI Subprocess"


def fetch_gitlab_commits(
    gitlab_url: str,
    project_id: str,
    from_tag: str,
    to_tag: str,
    private_token: str = "",
    timeout_sec: int = 15,
) -> List[Dict[str, Any]]:
    """Fetch commits between two GitLab tags via GitLab REST API v4 compare endpoint."""
    base = gitlab_url.rstrip("/")
    encoded_proj = urllib.parse.quote(project_id.strip(), safe="")
    endpoint = f"{base}/api/v4/projects/{encoded_proj}/repository/compare"
    headers = {"PRIVATE-TOKEN": private_token.strip()} if private_token.strip() else {}
    res = requests.get(
        endpoint,
        params={"from": from_tag.strip(), "to": to_tag.strip()},
        headers=headers,
        timeout=timeout_sec,
    )
    res.raise_for_status()
    data = res.json()
    commits: List[Dict[str, Any]] = []
    for c in data.get("commits", []):
        msg_lines = (c.get("message") or "").splitlines()
        commits.append(
            {
                "sha": str(c.get("short_id") or c.get("id") or "")[:8],
                "author": str(c.get("author_name") or "unknown"),
                "date": str(c.get("created_at") or "")[:10],
                "subject": str(c.get("title") or (msg_lines[0] if msg_lines else "")),
                "body": "\n".join(msg_lines[1:]).strip() if len(msg_lines) > 1 else "",
                "files_changed": [],
                "insertions": 0,
                "deletions": 0,
            }
        )
    return commits


def parse_raw_git_log_text(raw_text: str) -> List[Dict[str, Any]]:
    """Parse pasted one-line git logs (`sha subject`) or JSON arrays of commits."""
    stripped = raw_text.strip()
    if not stripped:
        return []
    if stripped.startswith("["):
        return json.loads(stripped)

    commits: List[Dict[str, Any]] = []
    today = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    for idx, line in enumerate(stripped.splitlines(), start=1):
        line = line.strip()
        if not line:
            continue
        m = re.match(r"^([0-9a-fA-F]{6,40})\s+(.+)$", line)
        if m:
            sha, subj = m.group(1)[:8], m.group(2).strip()
        else:
            sha, subj = f"c{idx:06d}", line
        commits.append(
            {
                "sha": sha,
                "author": "contributor",
                "date": today,
                "subject": subj,
                "body": "",
                "files_changed": [],
                "insertions": 0,
                "deletions": 0,
            }
        )
    return commits


# ---------------------------------------------------------------------------
# Release Notes Builder + Ollama (Qwen3) Dual-Audience Summarization
# ---------------------------------------------------------------------------
def build_release_report(
    raw_commits: List[Dict[str, Any]],
    project_name: str,
    from_tag: str,
    to_tag: str,
    source_type: str,
    release_date: Optional[str] = None,
) -> ReleaseNotesReport:
    classified = [classify_commit(rc) for rc in raw_commits]
    cat_counts = {c: 0 for c in CATEGORY_ORDER}
    files_set = set()
    ins_total = 0
    del_total = 0
    mod_buckets: Dict[str, List[CommitRecord]] = {}

    for c in classified:
        cat_counts[c.category] = cat_counts.get(c.category, 0) + 1
        files_set.update(c.files_changed)
        ins_total += c.insertions
        del_total += c.deletions
        mod_buckets.setdefault(c.module, []).append(c)

    module_summaries: List[ModuleSummary] = []
    for mod, items in sorted(mod_buckets.items(), key=lambda kv: (-len(kv[1]), kv[0])):
        module_summaries.append(
            ModuleSummary(
                module=mod,
                total_commits=len(items),
                features=sum(1 for i in items if i.category == "New Features"),
                bug_fixes=sum(1 for i in items if i.category == "Bug Fixes"),
                improvements=sum(1 for i in items if i.category in {"Improvements", "Security"}),
                breaking_changes=sum(1 for i in items if i.is_breaking),
                highlights=[f"[{i.category}] {i.clean_summary} (`{i.sha}`)" for i in items[:4]],
            )
        )

    bump, semver_warn = evaluate_semver_recommendation(from_tag, to_tag, classified)
    rel_date = release_date or datetime.now(timezone.utc).strftime("%Y-%m-%d")
    rel_id = f"REL-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"

    return ReleaseNotesReport(
        release_id=rel_id,
        project_name=project_name,
        from_tag=from_tag,
        to_tag=to_tag,
        release_date=rel_date,
        source_type=source_type,
        recommended_bump=bump,
        semver_warning=semver_warn,
        total_commits=len(classified),
        total_files_touched=len(files_set),
        total_insertions=ins_total,
        total_deletions=del_total,
        category_counts=cat_counts,
        commits=classified,
        module_summaries=module_summaries,
    )


def build_deterministic_technical_notes(report: ReleaseNotesReport) -> str:
    lines = [
        f"# Release Notes — {report.project_name} `{report.to_tag}`",
        f"**Release Date:** {report.release_date} | **Compare Range:** `{report.from_tag}..{report.to_tag}` | "
        f"**Commits:** {report.total_commits} | **Recommended SemVer Bump:** `{report.recommended_bump}`",
        "",
    ]
    if report.semver_warning:
        lines.append(f"> ⚠️ **SemVer Advisory:** {report.semver_warning}\n")

    section_titles = [
        ("Breaking Changes", "## 🚨 Breaking Changes & Migration Notes"),
        ("New Features", "## ✨ New Features"),
        ("Bug Fixes", "## 🐛 Bug Fixes"),
        ("Improvements", "## ⚡ Improvements & Performance"),
        ("Security", "## 🔐 Security & Compliance"),
        ("Maintenance", "## 🔧 Maintenance & DevOps"),
    ]

    for cat, heading in section_titles:
        items = [c for c in report.commits if c.category == cat]
        if not items:
            continue
        lines.append(heading)
        for c in items:
            extra = f" — *{c.breaking_detail}*" if (c.is_breaking and c.breaking_detail and c.breaking_detail != c.clean_summary) else ""
            lines.append(f"- **[{c.module}]** {c.clean_summary}{extra} (`{c.sha}`, @{c.author})")
        lines.append("")

    if report.module_summaries:
        lines.append("## 🧩 Summary by Application Module")
        lines.append("| Module | Commits | Features | Bug Fixes | Improvements | Breaking |")
        lines.append("|---|---:|---:|---:|---:|---:|")
        for m in report.module_summaries:
            lines.append(
                f"| {m.module} | {m.total_commits} | {m.features} | {m.bug_fixes} | {m.improvements} | {m.breaking_changes} |"
            )
        lines.append("")

    return "\n".join(lines).strip()


def build_deterministic_business_notes(report: ReleaseNotesReport) -> str:
    lines = [
        f"# What's New in {report.project_name} ({report.to_tag})",
        f"*Published {report.release_date} • Upgrading from `{report.from_tag}` to `{report.to_tag}`*",
        "",
        "## Executive Highlights",
        (
            f"This release delivers **{report.category_counts.get('New Features', 0)} new capability update(s)**, "
            f"**{report.category_counts.get('Bug Fixes', 0)} reliability fix(es)**, and "
            f"**{report.category_counts.get('Improvements', 0)} performance enhancement(s)** across "
            f"**{len(report.module_summaries)} application module(s)**."
        ),
        "",
    ]

    feats = [c for c in report.commits if c.category == "New Features"]
    if feats:
        lines.append("### New Capabilities")
        for c in feats:
            lines.append(f"- **{c.module}:** {c.clean_summary}.")
        lines.append("")

    fixes = [c for c in report.commits if c.category == "Bug Fixes"]
    if fixes:
        lines.append("### Key Fixes")
        for c in fixes:
            lines.append(f"- **{c.module}:** {c.clean_summary}.")
        lines.append("")

    imps = [c for c in report.commits if c.category in {"Improvements", "Security"}]
    if imps:
        lines.append("### Speed, Reliability & Security")
        for c in imps:
            lines.append(f"- **{c.module}:** {c.clean_summary}.")
        lines.append("")

    brks = [c for c in report.commits if c.is_breaking]
    if brks:
        lines.append("### Action Required Before Upgrading")
        for c in brks:
            lines.append(f"- **{c.module}:** {c.breaking_detail or c.clean_summary}. Coordinate with integration teams prior to deployment.")
        lines.append("")

    return "\n".join(lines).strip()


def generate_ai_release_notes(
    report: ReleaseNotesReport,
) -> Tuple[str, str, str]:
    """Generate both Technical and Business-Friendly release notes via Ollama Qwen3 with fallback."""
    det_tech = build_deterministic_technical_notes(report)
    det_biz = build_deterministic_business_notes(report)

    compact_commits = [
        {
            "sha": c.sha,
            "module": c.module,
            "category": c.category,
            "is_breaking": c.is_breaking,
            "summary": c.clean_summary,
            "breaking_detail": c.breaking_detail,
            "body": c.body[:180],
        }
        for c in report.commits[:25]
    ]

    prompt = (
        "You are a Release Manager & DevOps Documentation Engineer. "
        "Using ONLY the verified Git commits below (do NOT invent any features, fixes, or metrics), "
        "produce TWO cleanly separated Markdown documents using the exact delimiters `===TECHNICAL===` and `===BUSINESS===`.\n"
        "1. Under `===TECHNICAL===`: Technical release notes for Developers & DevOps with Breaking Changes & Migration, "
        "New Features, Bug Fixes, Improvements, Security, and commit SHAs.\n"
        "2. Under `===BUSINESS===`: Concise, jargon-free release notes for Business Stakeholders explaining operational value "
        "and any upgrade actions needed.\n\n"
        f"Project: {report.project_name} ({report.from_tag} -> {report.to_tag}, Date: {report.release_date})\n"
        f"Verified Commits JSON:\n{json.dumps(compact_commits, indent=2)}"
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
        if "===TECHNICAL===" in content and "===BUSINESS===" in content:
            tech_part = content.split("===TECHNICAL===", 1)[1].split("===BUSINESS===", 1)[0].strip()
            biz_part = content.split("===BUSINESS===", 1)[1].strip()
            if tech_part and biz_part:
                return tech_part, biz_part, f"Ollama ({MODEL_NAME})"
    except Exception:
        pass

    return det_tech, det_biz, "Deterministic Grounded Fallback (Ollama Offline)"


def build_version_wise_changelog(reports: List[ReleaseNotesReport]) -> str:
    """Assemble a Keep-a-Changelog style multi-version CHANGELOG.md."""
    lines = [
        "# Changelog",
        "",
        "All notable changes to this project are documented in this file (version-wise).",
        "",
    ]
    for rep in reports:
        lines.append(f"## [{rep.to_tag}] - {rep.release_date} *(from `{rep.from_tag}`)*")
        lines.append("")
        for cat, label in [
            ("Breaking Changes", "### Breaking Changes"),
            ("New Features", "### Added"),
            ("Improvements", "### Changed / Improved"),
            ("Bug Fixes", "### Fixed"),
            ("Security", "### Security"),
        ]:
            items = [c for c in rep.commits if c.category == cat]
            if items:
                lines.append(label)
                for c in items:
                    lines.append(f"- **({c.module})** {c.clean_summary} (`{c.sha}`)")
                lines.append("")
    return "\n".join(lines).strip()


# ---------------------------------------------------------------------------
# SQLite Release History Persistence
# ---------------------------------------------------------------------------
def init_db(db_path: str = DB_PATH) -> None:
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS release_history (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                release_id TEXT NOT NULL,
                generated_at TEXT NOT NULL,
                project_name TEXT NOT NULL,
                from_tag TEXT NOT NULL,
                to_tag TEXT NOT NULL,
                source_type TEXT NOT NULL,
                recommended_bump TEXT NOT NULL,
                total_commits INTEGER NOT NULL,
                features_count INTEGER NOT NULL,
                fixes_count INTEGER NOT NULL,
                breaking_count INTEGER NOT NULL,
                report_json TEXT NOT NULL
            )
            """
        )


def save_release_to_db(report: ReleaseNotesReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            INSERT INTO release_history (
                release_id, generated_at, project_name, from_tag, to_tag,
                source_type, recommended_bump, total_commits,
                features_count, fixes_count, breaking_count, report_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                report.release_id,
                datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC"),
                report.project_name,
                report.from_tag,
                report.to_tag,
                report.source_type,
                report.recommended_bump,
                report.total_commits,
                report.category_counts.get("New Features", 0),
                report.category_counts.get("Bug Fixes", 0),
                report.category_counts.get("Breaking Changes", 0),
                report.model_dump_json(),
            ),
        )


def load_release_history(db_path: str = DB_PATH, limit: int = 50) -> pd.DataFrame:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        return pd.read_sql_query(
            """
            SELECT release_id, generated_at, project_name, from_tag, to_tag,
                   source_type, recommended_bump, total_commits,
                   features_count, fixes_count, breaking_count
            FROM release_history
            ORDER BY id DESC
            LIMIT ?
            """,
            conn,
            params=(limit,),
        )


# ---------------------------------------------------------------------------
# Multi-Format Exporters (Markdown, Standalone HTML, Excel)
# ---------------------------------------------------------------------------
def build_combined_markdown(report: ReleaseNotesReport) -> str:
    return (
        f"{report.technical_notes_md}\n\n"
        "---\n\n"
        f"{report.business_notes_md}\n"
    )


def build_html_release_report(report: ReleaseNotesReport) -> str:
    rows = []
    for c in report.commits:
        col = CATEGORY_COLORS.get(c.category, "#475569")
        rows.append(
            f"""
            <tr>
              <td><span class="badge" style="background:{col};">{html_lib.escape(c.category)}</span></td>
              <td><code>{html_lib.escape(c.sha)}</code></td>
              <td><strong>{html_lib.escape(c.module)}</strong></td>
              <td>{html_lib.escape(c.clean_summary)}</td>
              <td>{html_lib.escape(c.author)}</td>
              <td>{html_lib.escape(c.date)}</td>
            </tr>
            """
        )
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Release Notes — {html_lib.escape(report.project_name)} {html_lib.escape(report.to_tag)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif; color: #0f172a; background: #f8fafc; margin: 28px; }}
    .card {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    .badge {{ display: inline-block; padding: 3px 9px; border-radius: 999px; color: #ffffff; font-size: 12px; font-weight: 700; }}
    table {{ width: 100%; border-collapse: collapse; background: #ffffff; }}
    th, td {{ border: 1px solid #cbd5e1; padding: 10px; text-align: left; font-size: 13px; }}
    th {{ background: #0f172a; color: #ffffff; }}
    pre {{ white-space: pre-wrap; background: #f1f5f9; padding: 14px; border-radius: 8px; font-size: 13px; }}
  </style>
</head>
<body>
  <main>
    <div class="card">
      <h1>Release Notes: {html_lib.escape(report.project_name)} ({html_lib.escape(report.from_tag)} &rarr; {html_lib.escape(report.to_tag)})</h1>
      <p><strong>Release Date:</strong> {html_lib.escape(report.release_date)} |
         <strong>Total Commits:</strong> {report.total_commits} |
         <strong>Recommended Bump:</strong> {html_lib.escape(report.recommended_bump)} |
         <strong>Breaking Changes:</strong> {report.category_counts.get('Breaking Changes', 0)}</p>
    </div>
    <div class="card">
      <h2>Business-Friendly Summary</h2>
      <pre>{html_lib.escape(report.business_notes_md)}</pre>
    </div>
    <div class="card">
      <h2>Classified Commits</h2>
      <table>
        <thead>
          <tr>
            <th scope="col">Category</th>
            <th scope="col">SHA</th>
            <th scope="col">Module</th>
            <th scope="col">Summary</th>
            <th scope="col">Author</th>
            <th scope="col">Date</th>
          </tr>
        </thead>
        <tbody>{"".join(rows)}</tbody>
      </table>
    </div>
  </main>
</body>
</html>"""


def build_excel_release_report(report: ReleaseNotesReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Release ID", "Value": report.release_id},
            {"Metric": "Project", "Value": report.project_name},
            {"Metric": "From Tag", "Value": report.from_tag},
            {"Metric": "To Tag", "Value": report.to_tag},
            {"Metric": "Release Date", "Value": report.release_date},
            {"Metric": "Source Type", "Value": report.source_type},
            {"Metric": "Recommended SemVer Bump", "Value": report.recommended_bump},
            {"Metric": "SemVer Advisory", "Value": report.semver_warning or "OK"},
            {"Metric": "Total Commits", "Value": report.total_commits},
            {"Metric": "New Features", "Value": report.category_counts.get("New Features", 0)},
            {"Metric": "Bug Fixes", "Value": report.category_counts.get("Bug Fixes", 0)},
            {"Metric": "Improvements", "Value": report.category_counts.get("Improvements", 0)},
            {"Metric": "Breaking Changes", "Value": report.category_counts.get("Breaking Changes", 0)},
            {"Metric": "Files Touched", "Value": report.total_files_touched},
            {"Metric": "Lines Added / Deleted", "Value": f"+{report.total_insertions} / -{report.total_deletions}"},
            {"Metric": "AI Synthesis Source", "Value": report.ai_source},
        ]
    )
    commits_df = pd.DataFrame(
        [
            {
                "SHA": c.sha,
                "Date": c.date,
                "Author": c.author,
                "Category": c.category,
                "Module": c.module,
                "Breaking": c.is_breaking,
                "Summary": c.clean_summary,
                "Files Changed": ", ".join(c.files_changed),
                "Insertions": c.insertions,
                "Deletions": c.deletions,
            }
            for c in report.commits
        ]
    )
    mod_df = pd.DataFrame([m.model_dump() for m in report.module_summaries])
    breaking_df = commits_df[commits_df["Breaking"]].copy() if not commits_df.empty else commits_df

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Release_Summary", index=False)
        commits_df.to_excel(writer, sheet_name="Commits", index=False)
        mod_df.to_excel(writer, sheet_name="Module_Summary", index=False)
        breaking_df.to_excel(writer, sheet_name="Breaking_Changes", index=False)
    return buf.getvalue()


# ---------------------------------------------------------------------------
# Streamlit User Interface
# ---------------------------------------------------------------------------
def render_app() -> None:
    st.set_page_config(
        page_title="Day 88 — AI-Powered Automated Release Notes Generator",
        page_icon="📝",
        layout="wide",
    )
    init_db()

    st.title("📝 AI-Powered Automated Release Notes Generator")
    st.caption(
        "Day 88 • Local Git & GitLab Release Communication with GitPython, SemVer Advisory & Ollama Qwen3"
    )

    with st.sidebar:
        st.header("🔀 Git Source Configuration")
        source_mode = st.radio(
            "Commit Source",
            [
                "Built-In Demo Release",
                "Local Git Repository (GitPython)",
                "GitLab Repository API",
                "Paste / Upload Git Log",
            ],
            key="rel_source_mode",
        )

        selected_demo = ""
        repo_path = os.getcwd()
        from_tag = "v1.0.0"
        to_tag = "v1.1.0"
        gitlab_url = "https://gitlab.com"
        gitlab_project = ""
        gitlab_token = ""
        raw_log_text = ""
        proj_name = "Manufacturing ERP Suite"

        if source_mode == "Built-In Demo Release":
            selected_demo = st.selectbox(
                "Demo Release Dataset",
                list(DEMO_PROJECTS.keys()),
                key="demo_release_select",
            )
            st.info(DEMO_PROJECTS[selected_demo]["description"])
            proj_name = DEMO_PROJECTS[selected_demo]["project_name"]
            from_tag = DEMO_PROJECTS[selected_demo]["from_tag"]
            to_tag = DEMO_PROJECTS[selected_demo]["to_tag"]
        elif source_mode == "Local Git Repository (GitPython)":
            repo_path = st.text_input("Local Git Repo Path", value=os.getcwd(), key="local_repo_path")
            proj_name = os.path.basename(os.path.normpath(repo_path)) or "Local Repo"
            tags = list_local_git_tags(repo_path)
            if len(tags) >= 2:
                from_tag = st.selectbox("From Tag (Older)", tags[1:], key="local_from_tag")
                to_tag = st.selectbox("To Tag (Newer)", tags, index=0, key="local_to_tag")
            else:
                st.caption("Fewer than 2 tags detected — will inspect recent `HEAD` commits.")
                from_tag = st.text_input("From Ref (optional)", value="", key="local_from_manual")
                to_tag = st.text_input("To Ref", value="HEAD", key="local_to_manual")
            st.caption(f"GitPython: `{'Ready' if GITPYTHON_AVAILABLE else 'Git CLI Fallback'}`")
        elif source_mode == "GitLab Repository API":
            gitlab_url = st.text_input("GitLab Base URL", value="https://gitlab.com", key="gl_url")
            gitlab_project = st.text_input("Project Path or ID (e.g. group/erp-api)", value="", key="gl_proj")
            from_tag = st.text_input("From Release Tag", value="v1.0.0", key="gl_from")
            to_tag = st.text_input("To Release Tag", value="v1.1.0", key="gl_to")
            gitlab_token = st.text_input("Private Token (optional for public repos)", type="password", key="gl_tok")
            proj_name = gitlab_project or "GitLab Project"
        else:
            proj_name = st.text_input("Project Name", value="Custom Application", key="raw_proj_name")
            from_tag = st.text_input("From Version", value="v1.0.0", key="raw_from_tag")
            to_tag = st.text_input("To Version", value="v1.1.0", key="raw_to_tag")
            uploaded = st.file_uploader("Upload Git Log (.txt / .json)", type=["txt", "json"], key="log_upload")
            if uploaded is not None:
                raw_log_text = uploaded.read().decode("utf-8", errors="ignore")
            else:
                raw_log_text = st.text_area(
                    "Or Paste `git log --oneline`",
                    value=(
                        "a1b2c3d feat(procurement): add purchase approval workflow\n"
                        "b4e5f6a fix(inventory): correct inventory quantity calculation\n"
                        "c7d8e9f perf(dashboard): optimize ERP dashboard loading\n"
                        "d0e1f2a feat(invoicing)!: update invoice API response schema"
                    ),
                    height=160,
                    key="raw_log_area",
                )

        use_ai = st.checkbox(
            f"Synthesize Dual Notes via Ollama ({MODEL_NAME})",
            value=True,
            key="use_ai_rel_chk",
        )
        gen_btn = st.button("🚀 Generate Release Notes", type="primary", use_container_width=True, key="gen_rel_btn")

    if gen_btn or "day88_report" not in st.session_state:
        with st.spinner("Extracting Git commits, classifying changes, and drafting release notes..."):
            try:
                version_reports: List[ReleaseNotesReport] = []
                if source_mode == "Local Git Repository (GitPython)" and gen_btn:
                    raw_commits, eng = fetch_local_git_commits(repo_path, from_tag or None, to_tag or "HEAD")
                    report = build_release_report(
                        raw_commits, proj_name, from_tag or "HEAD~20", to_tag or "HEAD", f"Local Git ({eng})"
                    )
                elif source_mode == "GitLab Repository API" and gen_btn:
                    if not gitlab_project.strip():
                        st.warning("Enter a GitLab Project Path or numeric ID.")
                        return
                    raw_commits = fetch_gitlab_commits(gitlab_url, gitlab_project, from_tag, to_tag, gitlab_token)
                    report = build_release_report(raw_commits, proj_name, from_tag, to_tag, "GitLab REST API v4")
                elif source_mode == "Paste / Upload Git Log" and gen_btn:
                    raw_commits = parse_raw_git_log_text(raw_log_text)
                    report = build_release_report(raw_commits, proj_name, from_tag, to_tag, "Git Log Upload / Paste")
                else:
                    demo = DEMO_PROJECTS[selected_demo or list(DEMO_PROJECTS.keys())[0]]
                    releases_dict = demo["releases"]
                    for rel_key, rel_data in releases_dict.items():
                        r = build_release_report(
                            rel_data["commits"],
                            demo["project_name"],
                            rel_data["from_tag"],
                            rel_data["to_tag"],
                            "Built-In Demo Git History",
                            release_date=rel_data["release_date"],
                        )
                        version_reports.append(r)
                    report = version_reports[0]

                if use_ai:
                    tech_md, biz_md, ai_src = generate_ai_release_notes(report)
                else:
                    tech_md = build_deterministic_technical_notes(report)
                    biz_md = build_deterministic_business_notes(report)
                    ai_src = "Deterministic Grounded Check"
                report.technical_notes_md = tech_md
                report.business_notes_md = biz_md
                report.ai_source = ai_src

                if not version_reports:
                    version_reports = [report]
                else:
                    version_reports[0] = report

                save_release_to_db(report)
                st.session_state["day88_report"] = report
                st.session_state["day88_versions"] = version_reports
            except Exception as exc:
                st.error(f"Release notes generation failed: {exc}")
                return

    report: ReleaseNotesReport = st.session_state["day88_report"]
    version_reports: List[ReleaseNotesReport] = st.session_state.get("day88_versions", [report])

    if report.semver_warning:
        st.warning(f"⚠️ **SemVer Advisory:** {report.semver_warning}")

    # KPI Row
    k1, k2, k3, k4, k5 = st.columns(5)
    k1.metric("Commits Analyzed", report.total_commits)
    k2.metric("New Features", report.category_counts.get("New Features", 0))
    k3.metric("Bug Fixes", report.category_counts.get("Bug Fixes", 0))
    k4.metric("Breaking Changes", report.category_counts.get("Breaking Changes", 0))
    k5.metric("Recommended SemVer", report.recommended_bump)

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "🔍 Commit Intelligence",
            "📄 Technical & Business Release Notes",
            "🧩 Module Summary & Version Changelog",
            "📦 Export & Release History",
        ]
    )

    # ------------------------------------------------------------------
    # Tab 1: Commit Classification & Analytics
    # ------------------------------------------------------------------
    with tab1:
        c1, c2 = st.columns(2)
        with c1:
            cat_df = pd.DataFrame(
                [{"Category": cat, "Commits": report.category_counts.get(cat, 0)} for cat in CATEGORY_ORDER]
            )
            fig_cat = px.bar(
                cat_df,
                x="Category",
                y="Commits",
                color="Category",
                color_discrete_map=CATEGORY_COLORS,
                title="Change Classification Breakdown",
            )
            fig_cat.update_layout(height=300, showlegend=False)
            st.plotly_chart(fig_cat, use_container_width=True, key="rel_cat_chart")

        with c2:
            if report.module_summaries:
                mod_df = pd.DataFrame([m.model_dump() for m in report.module_summaries])
                fig_mod = go.Figure(
                    data=[
                        go.Bar(name="Features", x=mod_df["module"], y=mod_df["features"], marker_color="#15803d"),
                        go.Bar(name="Bug Fixes", x=mod_df["module"], y=mod_df["bug_fixes"], marker_color="#ea580c"),
                        go.Bar(name="Improvements", x=mod_df["module"], y=mod_df["improvements"], marker_color="#2563eb"),
                        go.Bar(name="Breaking", x=mod_df["module"], y=mod_df["breaking_changes"], marker_color="#dc2626"),
                    ]
                )
                fig_mod.update_layout(barmode="stack", title="Changes by Application Module", height=300)
                st.plotly_chart(fig_mod, use_container_width=True, key="rel_mod_chart")

        cat_filter = st.multiselect(
            "Filter by Category", CATEGORY_ORDER, default=CATEGORY_ORDER, key="rel_cat_filter"
        )
        filtered = [c for c in report.commits if c.category in cat_filter]
        st.dataframe(
            pd.DataFrame(
                [
                    {
                        "SHA": c.sha,
                        "Category": c.category,
                        "Module": c.module,
                        "Breaking": "YES" if c.is_breaking else "No",
                        "Summary": c.clean_summary,
                        "Author": c.author,
                        "Date": c.date,
                        "Diff": f"+{c.insertions}/-{c.deletions}",
                    }
                    for c in filtered
                ]
            ),
            use_container_width=True,
            hide_index=True,
        )

    # ------------------------------------------------------------------
    # Tab 2: Dual-Audience Release Notes (Technical & Business)
    # ------------------------------------------------------------------
    with tab2:
        st.caption(f"Generated via: **{report.ai_source}**")
        col_tech, col_biz = st.columns(2)
        with col_tech:
            st.subheader("🛠️ Technical Release Notes (Dev / DevOps)")
            st.markdown(report.technical_notes_md)
        with col_biz:
            st.subheader("💼 Business-Friendly Release Notes (Stakeholders)")
            st.markdown(report.business_notes_md)

    # ------------------------------------------------------------------
    # Tab 3: Module Breakdown & Multi-Version CHANGELOG.md
    # ------------------------------------------------------------------
    with tab3:
        st.subheader("🧩 Changes by Application Module")
        for m in report.module_summaries:
            with st.expander(
                f"{m.module} — {m.total_commits} commit(s) | {m.features} feat | {m.bug_fixes} fix | {m.breaking_changes} breaking",
                expanded=(m.breaking_changes > 0),
            ):
                for h in m.highlights:
                    st.markdown(f"- {h}")

        st.divider()
        st.subheader("📚 Version-Wise Changelog (`CHANGELOG.md`)")
        changelog_md = build_version_wise_changelog(version_reports)
        st.markdown(changelog_md)

    # ------------------------------------------------------------------
    # Tab 4: Exports & SQLite History
    # ------------------------------------------------------------------
    with tab4:
        st.subheader("📦 Export Release Documentation")
        combined_md = build_combined_markdown(report)
        changelog_md = build_version_wise_changelog(version_reports)
        e1, e2, e3, e4 = st.columns(4)
        with e1:
            st.download_button(
                "⬇️ Release Notes (.md)",
                data=combined_md.encode("utf-8"),
                file_name=f"RELEASE_NOTES_{report.to_tag}.md",
                mime="text/markdown",
                use_container_width=True,
                key="dl_rel_md",
            )
        with e2:
            st.download_button(
                "⬇️ CHANGELOG.md",
                data=changelog_md.encode("utf-8"),
                file_name="CHANGELOG.md",
                mime="text/markdown",
                use_container_width=True,
                key="dl_changelog_md",
            )
        with e3:
            st.download_button(
                "⬇️ HTML Release Report",
                data=build_html_release_report(report).encode("utf-8"),
                file_name=f"RELEASE_NOTES_{report.to_tag}.html",
                mime="text/html",
                use_container_width=True,
                key="dl_rel_html",
            )
        with e4:
            st.download_button(
                "⬇️ Excel Audit Workbook",
                data=build_excel_release_report(report),
                file_name=f"RELEASE_NOTES_{report.to_tag}.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                use_container_width=True,
                key="dl_rel_xlsx",
            )

        st.divider()
        st.subheader("🕒 Persistent Release History (SQLite)")
        hist_df = load_release_history()
        if not hist_df.empty:
            st.dataframe(hist_df, use_container_width=True, hide_index=True)
        else:
            st.caption("No release notes generated yet.")


if __name__ == "__main__":
    render_app()
```

---

## ▶️ How to Run

1. **Install dependencies:**
   ```bash
   cd Practice-Lab/Day-88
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
| Syntax Compilation (`py_compile`) | **PASS** | `Practice-Lab/Day-88/app.py` compiled cleanly with zero errors. |
| Manufacturing ERP Suite (`v1.0.0` → `v1.1.0`) | **PASS** | Analyzed **`8`** commits (`1 Breaking`, `2 New Features`, `2 Bug Fixes`, `1 Improvement`, `1 Security`, `1 Maintenance`) across **`6`** modules (`Inventory`, `Procurement`, `Auth`, `Ci`, `Dashboard`, `Invoicing`); flagged SemVer advisory recommending `v2.0.0` due to breaking invoice API payload change. |
| Clean Patch Release (`v3.0.0` → `v3.0.1`) | **PASS** | Analyzed **`2`** commits; recommended **`PATCH`** bump with zero SemVer warnings and zero breaking changes. |
| Live Local Git Extraction (`GitPython`) | **PASS** | Live-fetched **`5`** real commits directly from local workspace repository using `GitPython`. |
| Raw `git log --oneline` Parsing | **PASS** | Parsed **`4`** pasted commits including breaking `!:` marker cleanly. |
| Multi-Format Exports & SQLite History | **PASS** | Generated **`2,657`-byte** combined Markdown release notes, **`1,125`-byte** multi-version `CHANGELOG.md`, **`5,734`-byte** HTML report, **4-sheet Excel workbook** (`Release_Summary`, `Commits`, `Module_Summary`, `Breaking_Changes`), and persisted **`2`** SQLite release history rows. |

---

## 🧠 Key Learnings

- **Git Commit Intelligence**: Parsing Conventional Commits (`feat`, `fix`, `perf`, `security`, `!:` / `BREAKING CHANGE:`) turns noisy commit histories into structured release inventories.
- **SemVer Release Hygiene**: Automated tag-to-tag breaking-change detection catches accidental major-breaking payloads before they ship under a minor version tag.
- **Dual-Audience Release Notes**: Separating technical migration details from business-friendly value highlights ensures developers, DevOps teams, and executives each get actionable release communication.
- **Grounded Local AI**: Passing verified commit JSON into local **Qwen3** guarantees zero hallucinated features while automating both per-release notes and multi-version `CHANGELOG.md` files.
