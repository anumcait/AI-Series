# 🚀 Day 82 — AI-Powered Log Intelligence & Root Cause Analyzer

**Phase:** AI Engineering · AIOps · Cloud / DevOps Incident Troubleshooting  
**Project Folder:** `Practice-Lab/Day-82/`  
**Tech Stack:** Python, Ollama (`Qwen3`), Regex, Pandas, NumPy, Streamlit, Plotly, Pydantic, OpenPyXL, SQLite3

---

## 🎯 Project Overview

During a production outage, engineers must sift through heterogeneous Linux kernel syslogs, Docker container crash events, PostgreSQL/Oracle database warnings, and FastAPI application timeouts—often under severe time pressure.

This project builds a lightweight **AIOps Log Intelligence & Root Cause Analyzer** that ingests multi-source logs (`.log`, `.txt`, `.out`, `.json`, plus two built-in production incident scenarios), parses and normalizes severities across Linux/Docker/Database/App streams, masks volatile tokens (`<IP>`, `<REQ_ID>`, `<PID>`, `<METRIC>`) via **Regex** to cluster repeated error templates, detects **anomalous per-minute error bursts** and **rare critical events**, correlates cross-service failure cascades within a configurable **timestamp window**, generates **evidence-backed Root Cause Analysis (RCA)** hypotheses and copy-ready CLI troubleshooting playbooks using local **Ollama (`qwen3:4b`)** (with a grounded SRE fallback), and exports **HTML, JSON, and 4-sheet Excel** incident reports.

---

## 🏗️ End-to-End Architecture

```text
    Linux Syslog / Docker / Database / Application / JSON Log Files
                                   |
                                   v
         Multi-Format Regex & JSON Parser + Severity Normalizer
                                   |
                                   v
      Dynamic Token Masking (<IP>, <REQ_ID>, <PID>, <METRIC>, <NUM>)
                                   |
          +------------------------+------------------------+
          |                        |                        |
          v                        v                        v
  Repeated Error           Per-Minute Burst &        Timestamp Window
  Pattern Clustering      Rare Critical Anomalies   Cross-Service Correlation
          |                        |                        |
          +------------------------+------------------------+
                                   |
                                   v
          Evidence-Backed RCA Engine + Local Ollama (Qwen3)
         (Hypotheses · Supporting Log Lines · CLI Playbooks)
                                   |
                                   v
     Streamlit AIOps Dashboard · Plotly Timeline · HTML / JSON / Excel Reports
```

---

## 🔍 Concrete AIOps Cascade Example (Verified Live)

When analyzing **Incident 1** (34 lines across `postgres-db`, `erp-api`, `linux-syslog`, and `docker-engine`), the analyzer automatically uncovers the exact `211`-second cascading outage:

```text
09:12:04  postgres-db   [WARNING] Long-running ShareLock query on stock_ledger (pid=9812)
09:12:18  erp-api       [WARNING] SQLAlchemy connection pool utilization 85% -> 95%
09:13:02  erp-api       [ERROR]   6x Database connection timeout (QueuePool exhausted)
09:13:14  postgres-db   [ERROR]   3x FATAL: sorry, too many clients already
09:13:55  erp-api       [WARNING] Retry queue depth > 500 tasks (memory 1890MB/2048MB)
09:14:11  linux-syslog  [CRITICAL] kernel: Out of memory: Killed process 4812 (python)
09:14:12  docker-engine [CRITICAL] Container erp-worker-02 died (exit code 137, OOMKilled=true)
```

Instead of only alerting on noisy `HTTP 503` errors, the RCA engine links the initial database lock + connection pool saturation (`RCA-01`, `98.0%` confidence) to the secondary container OOM crash loop (`RCA-02`, `84.0%` confidence) and database disk pressure (`RCA-03`, `67.5%` confidence), complete with copy-ready `pg_stat_activity`, `docker inspect`, `dmesg -T`, and `df -h` commands.

---

## ✨ Key Features Implemented

1. **Multi-Format Log Ingestion**: Supports multi-file upload (`.log`, `.txt`, `.out`, `.json`), pasted raw logs, and two built-in production incident bundles (ERP DB Pool + Docker OOM Cascade; Nginx 502 + Expired TLS Certificate).
2. **Regex & JSON Parser with Severity Inference**: Parses bracketed app logs, plain timestamped logs, Linux syslogs (`Dec 21 09:14:11 host kernel: ...`), and JSON logs while classifying `LINUX`, `DOCKER`, `DATABASE`, and `APPLICATION` sources.
3. **Dynamic Template Clustering**: Replaces IPs, request IDs, PIDs, UUIDs, metrics, and numbers to group repeated errors (`6x Database connection timeout...`) with first-seen/last-seen windows and affected services.
4. **Anomaly Burst & Rare Critical Detection**: Computes per-minute error z-scores to flag abnormal spikes and separately highlights rare `CRITICAL` events (`OOMKilled`, `exit code 137`) so catastrophic low-frequency signals are never missed.
5. **Cross-Service Timestamp Correlation**: Slides a configurable window (`15–300s`, default `60s`) to reconstruct end-to-end failure chains and trigger events across services.
6. **Evidence-Backed RCA & Ollama (`Qwen3`) Synthesis**: Pairs deterministic signature evidence (exact timestamps + verbatim log lines + copy-ready SRE commands) with local Ollama `Qwen3` executive incident summaries.
7. **Interactive Plotly Timeline, Exports & SQLite Audit**: Displays per-minute severity timelines, exports standalone **HTML**, **JSON**, and 4-sheet **Excel** incident workbooks, and stores incident history in SQLite3.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-82/requirements.txt`

```text
streamlit>=1.38.0
pandas>=2.2.0
numpy>=1.26.0
plotly>=5.22.0
pydantic>=2.7.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-82/app.py`

```python
"""
Day 82 — AI-Powered Log Intelligence & Root Cause Analyzer
Parses Linux syslog, Docker engine, database, and application logs via regex
and JSON parsers, extracts warnings/errors/critical events, normalizes & groups
repeated error templates, detects anomalous error bursts and rare critical
signatures, correlates cross-service failures by timestamp window, generates
evidence-backed Root Cause Analysis (RCA) and troubleshooting playbooks with
local Ollama (Qwen3) + deterministic SRE fallback, and exports HTML/JSON/Excel
incident reports.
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
DB_PATH = "log_incidents.db"

SEVERITY_ORDER = {"CRITICAL": 4, "ERROR": 3, "WARNING": 2, "INFO": 1, "DEBUG": 0}


# ==============================================================================
# Pydantic Models
# ==============================================================================
class LogEvent(BaseModel):
    line_no: int
    timestamp: str
    epoch_sec: float
    source_type: str  # LINUX, DOCKER, DATABASE, APPLICATION
    service: str
    level: str  # CRITICAL, ERROR, WARNING, INFO, DEBUG
    message: str
    template: str


class ErrorPatternGroup(BaseModel):
    pattern_id: str
    severity: str
    template: str
    occurrences: int
    services: List[str] = Field(default_factory=list)
    first_seen: str
    last_seen: str
    sample_message: str


class AnomalyWindow(BaseModel):
    minute_bucket: str
    error_and_critical_count: int
    z_score: float
    anomaly_type: str  # ERROR_BURST or RARE_CRITICAL
    details: str


class CorrelatedEventCluster(BaseModel):
    cluster_id: str
    start_time: str
    end_time: str
    duration_sec: float
    services_involved: List[str] = Field(default_factory=list)
    event_count: int
    trigger_event: str
    cascade_summary: str


class RootCauseHypothesis(BaseModel):
    hypothesis_id: str
    issue_title: str
    confidence_pct: float
    severity: str
    possible_root_cause: str
    affected_services: List[str] = Field(default_factory=list)
    supporting_evidence: List[str] = Field(default_factory=list)
    troubleshooting_steps: List[str] = Field(default_factory=list)


class IncidentReport(BaseModel):
    incident_name: str
    analyzed_at: str
    total_lines: int
    critical_count: int
    error_count: int
    warning_count: int
    info_count: int
    unique_error_patterns: int
    anomaly_burst_count: int
    correlated_clusters_count: int
    overall_severity: str  # SEV-1 CRITICAL, SEV-2 HIGH, SEV-3 MEDIUM, SEV-4 LOW
    events: List[LogEvent] = Field(default_factory=list)
    error_patterns: List[ErrorPatternGroup] = Field(default_factory=list)
    anomalies: List[AnomalyWindow] = Field(default_factory=list)
    correlated_clusters: List[CorrelatedEventCluster] = Field(default_factory=list)
    root_causes: List[RootCauseHypothesis] = Field(default_factory=list)
    ai_rca_summary: str = ""
    ai_engine: str = ""


# ==============================================================================
# Built-In Realistic Production Incident Log Bundles
# ==============================================================================
SAMPLE_INCIDENT_LOGS: Dict[str, str] = {
    "Incident 1 — ERP DB Connection Pool Exhaustion + Docker OOM Cascade (40 lines)": """2026-12-21 09:10:02 [INFO] [erp-api] Service started successfully on port 8000 (workers=4, db_pool_max=20)
2026-12-21 09:10:15 [INFO] [postgres-db] checkpoint complete: wrote 42 buffers (0.3%); 0 WAL file(s) added
2026-12-21 09:10:34 [INFO] [erp-api] GET /api/v1/purchase-orders 200 OK latency=44ms req_id=req-1001
2026-12-21 09:11:05 [INFO] [erp-api] POST /api/v1/inventory/issue 200 OK latency=58ms req_id=req-1002
2026-12-21 09:11:28 [INFO] [docker-engine] healthcheck passed for container erp-api-01 (cpu=18%, mem=420MB/2048MB)
2026-12-21 09:12:04 [WARNING] [postgres-db] long-running query detected (duration=14200ms) holding ShareLock on table stock_ledger pid=9812
2026-12-21 09:12:18 [WARNING] [erp-api] SQLAlchemy connection pool utilization at 85% (17/20 active connections)
2026-12-21 09:12:35 [WARNING] [erp-api] SQLAlchemy connection pool utilization at 95% (19/20 active connections)
2026-12-21 09:12:49 [WARNING] [postgres-db] active connections reached 96/100 (max_connections=100) from host 10.0.14.22
2026-12-21 09:13:02 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1044
2026-12-21 09:13:08 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1045
2026-12-21 09:13:14 [ERROR] [postgres-db] FATAL: sorry, too many clients already (client_ip=10.0.14.22)
2026-12-21 09:13:19 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1046
2026-12-21 09:13:26 [ERROR] [erp-api] HTTP 503 Service Unavailable on GET /api/v1/purchase-orders req_id=req-1047
2026-12-21 09:13:33 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1048
2026-12-21 09:13:41 [ERROR] [postgres-db] FATAL: sorry, too many clients already (client_ip=10.0.14.25)
2026-12-21 09:13:49 [ERROR] [erp-api] HTTP 503 Service Unavailable on POST /api/v1/inventory/issue req_id=req-1049
2026-12-21 09:13:55 [WARNING] [erp-api] Request retry queue depth exceeded 500 pending tasks (memory=1890MB/2048MB)
2026-12-21 09:14:04 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1050
2026-12-21 09:14:11 [CRITICAL] [linux-syslog] prod-node-01 kernel: Out of memory: Killed process 4812 (python) total-vm:4192000kB, anon-rss:2041000kB
2026-12-21 09:14:12 [CRITICAL] [docker-engine] Container erp-worker-02 died unexpectedly (exit code 137, OOMKilled=true)
2026-12-21 09:14:18 [ERROR] [docker-engine] Restarting container erp-worker-02 (restart_count=1, backoff=10s)
2026-12-21 09:14:25 [ERROR] [erp-api] Circuit breaker OPEN for downstream database service after 10 consecutive timeouts
2026-12-21 09:14:32 [ERROR] [erp-api] HTTP 503 Service Unavailable on GET /api/v1/purchase-orders req_id=req-1053
2026-12-21 09:14:44 [CRITICAL] [docker-engine] Container erp-worker-02 died unexpectedly (exit code 137, OOMKilled=true)
2026-12-21 09:14:51 [ERROR] [docker-engine] Restarting container erp-worker-02 (restart_count=2, backoff=30s)
2026-12-21 09:15:08 [WARNING] [linux-syslog] prod-node-01 systemd: High disk usage warning on /var/lib/postgresql (94% full)
2026-12-21 09:15:22 [ERROR] [postgres-db] FATAL: sorry, too many clients already (client_ip=10.0.14.22)
2026-12-21 09:15:35 [ERROR] [erp-api] Database connection timeout after 30000ms: QueuePool limit of size 20 overflow 10 reached req_id=req-1061
2026-12-21 09:16:10 [INFO] [postgres-db] DBA terminated blocking query pid=9812; active connections dropped to 28/100
2026-12-21 09:16:40 [INFO] [erp-api] Circuit breaker HALF-OPEN probing database connectivity
2026-12-21 09:17:02 [INFO] [erp-api] Database health probe succeeded; circuit breaker CLOSED
2026-12-21 09:17:25 [INFO] [docker-engine] Container erp-worker-02 healthy (mem=512MB/2048MB)
2026-12-21 09:18:10 [INFO] [erp-api] GET /api/v1/purchase-orders 200 OK latency=49ms req_id=req-1090""",
    "Incident 2 — Nginx Upstream 502 & Expired TLS Certificate (18 lines)": """2026-12-21 11:00:05 [INFO] [nginx-gateway] Worker processes initialized (4 workers)
2026-12-21 11:01:12 [INFO] [auth-service] Token validation latency=12ms req_id=req-2001
2026-12-21 11:02:01 [WARNING] [nginx-gateway] TLS certificate /etc/ssl/erp-prod.crt expired at 2026-12-21T11:00:00Z
2026-12-21 11:02:14 [ERROR] [nginx-gateway] SSL_do_handshake() failed: certificate has expired while SSL handshaking to upstream 10.0.22.18:8443
2026-12-21 11:02:19 [ERROR] [nginx-gateway] upstream prematurely closed connection while reading response header from upstream 10.0.22.18:8443
2026-12-21 11:02:23 [ERROR] [nginx-gateway] HTTP 502 Bad Gateway returned to client 192.168.10.45 for /api/v1/auth/login
2026-12-21 11:02:28 [ERROR] [nginx-gateway] SSL_do_handshake() failed: certificate has expired while SSL handshaking to upstream 10.0.22.18:8443
2026-12-21 11:02:34 [ERROR] [nginx-gateway] HTTP 502 Bad Gateway returned to client 192.168.10.91 for /api/v1/auth/login
2026-12-21 11:02:41 [CRITICAL] [auth-service] Upstream TLS handshake failure rate exceeded 95% across all ingress pods
2026-12-21 11:02:55 [ERROR] [nginx-gateway] SSL_do_handshake() failed: certificate has expired while SSL handshaking to upstream 10.0.22.18:8443
2026-12-21 11:03:05 [ERROR] [nginx-gateway] HTTP 502 Bad Gateway returned to client 192.168.10.12 for /api/v1/orders
2026-12-21 11:04:10 [INFO] [nginx-gateway] Reloaded renewed TLS certificate /etc/ssl/erp-prod.crt (valid until 2027-03-21)
2026-12-21 11:04:22 [INFO] [nginx-gateway] GET /api/v1/auth/login 200 OK latency=18ms req_id=req-2050""",
}


# ==============================================================================
# SQLite3 Incident Audit Persistence
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS incident_analyses (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            analyzed_at TEXT NOT NULL,
            incident_name TEXT NOT NULL,
            overall_severity TEXT NOT NULL,
            total_lines INTEGER NOT NULL,
            critical_count INTEGER NOT NULL,
            error_count INTEGER NOT NULL,
            warning_count INTEGER NOT NULL,
            unique_error_patterns INTEGER NOT NULL,
            anomaly_burst_count INTEGER NOT NULL,
            primary_root_cause TEXT NOT NULL,
            ai_engine TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_incident_audit(report: IncidentReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    top_rc = report.root_causes[0].issue_title if report.root_causes else "No critical root cause detected"
    cur.execute(
        """
        INSERT INTO incident_analyses (
            analyzed_at, incident_name, overall_severity, total_lines,
            critical_count, error_count, warning_count, unique_error_patterns,
            anomaly_burst_count, primary_root_cause, ai_engine
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            report.analyzed_at,
            report.incident_name,
            report.overall_severity,
            report.total_lines,
            report.critical_count,
            report.error_count,
            report.warning_count,
            report.unique_error_patterns,
            report.anomaly_burst_count,
            top_rc,
            report.ai_engine,
        ),
    )
    conn.commit()
    conn.close()


def fetch_incident_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM incident_analyses ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# Stage 1: Multi-Format Regex & JSON Log Parser + Template Normalizer
# ==============================================================================
def infer_source_type(service: str, message: str) -> str:
    combined = f"{service} {message}".lower()
    if any(k in combined for k in ("docker", "container", "oomkilled", "exit code 137", "kubelet")):
        return "DOCKER"
    if any(k in combined for k in ("postgres", "oracle", "mysql", "ora-", "wal", "sql", "too many clients", "sharelock")):
        return "DATABASE"
    if any(k in combined for k in ("kernel:", "systemd", "syslog", "disk usage", "prod-node", "/var/lib")):
        return "LINUX"
    return "APPLICATION"


def normalize_level(raw_level: str, message: str) -> str:
    lv = (raw_level or "").upper().strip()
    if lv in ("CRITICAL", "FATAL", "EMERG", "ALERT", "CRIT"):
        return "CRITICAL"
    if lv in ("ERROR", "ERR", "SEVERE"):
        return "ERROR"
    if lv in ("WARNING", "WARN"):
        return "WARNING"
    if lv in ("DEBUG", "TRACE"):
        return "DEBUG"
    if lv == "INFO":
        return "INFO"
    # Infer from message keywords if level was omitted (e.g., raw Linux syslog)
    msg_l = message.lower()
    if any(k in msg_l for k in ("out of memory", "oomkilled", "fatal:", "panic", "segfault", "exit code 137")):
        return "CRITICAL"
    if any(k in msg_l for k in ("error", "exception", "timeout", "failed", "502 ", "503 ", "500 ")):
        return "ERROR"
    if any(k in msg_l for k in ("warn", "high disk", "slow query", "deprecated", "expired")):
        return "WARNING"
    return "INFO"


def normalize_log_template(message: str) -> str:
    """Replace dynamic tokens (IPs, req IDs, PIDs, numbers, hex) so repeated errors cluster cleanly."""
    t = message.strip()
    t = re.sub(r"\b\d{1,3}(?:\.\d{1,3}){3}(?::\d+)?\b", "<IP>", t)
    t = re.sub(r"\breq[_-]?id=[A-Za-z0-9_-]+\b", "req_id=<REQ_ID>", t, flags=re.IGNORECASE)
    t = re.sub(r"\bpid[=:\s]+\d+\b", "pid=<PID>", t, flags=re.IGNORECASE)
    t = re.sub(r"\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b", "<UUID>", t, flags=re.IGNORECASE)
    t = re.sub(r"\b0x[0-9a-f]+\b", "<HEX>", t, flags=re.IGNORECASE)
    t = re.sub(r"\b\d+(?:\.\d+)?(?:ms|s|MB|GB|kB|%)\b", "<METRIC>", t)
    t = re.sub(r"\b\d+\b", "<NUM>", t)
    t = re.sub(r"\s+", " ", t).strip()
    return t


def parse_timestamp_str(ts_raw: str) -> Tuple[str, float]:
    """Parse ISO-8601, standard YYYY-MM-DD HH:MM:SS, or Syslog Mon DD HH:MM:SS timestamps."""
    ts = ts_raw.strip().replace("T", " ").replace("Z", "")
    ts = re.sub(r"[,\.]\d+$", "", ts)
    for fmt in ("%Y-%m-%d %H:%M:%S", "%Y/%m/%d %H:%M:%S"):
        try:
            dt = datetime.strptime(ts, fmt)
            return dt.strftime("%Y-%m-%d %H:%M:%S"), dt.timestamp()
        except ValueError:
            pass
    # Syslog format: "Dec 21 09:14:11"
    try:
        dt = datetime.strptime(f"{datetime.now().year} {ts}", "%Y %b %d %H:%M:%S")
        return dt.strftime("%Y-%m-%d %H:%M:%S"), dt.timestamp()
    except ValueError:
        now = datetime.now()
        return now.strftime("%Y-%m-%d %H:%M:%S"), now.timestamp()


def parse_log_text(raw_logs: str) -> List[LogEvent]:
    """Parse raw Linux, Docker, JSON, and Application log lines into typed LogEvent objects."""
    events: List[LogEvent] = []
    # Pattern A: 2026-12-21 09:13:02 [ERROR] [erp-api] message
    pat_bracket = re.compile(
        r"^(\d{4}-\d{2}-\d{2}[T\s]\d{2}:\d{2}:\d{2}(?:[.,]\d+)?Z?)\s+\[([A-Za-z]+)\]\s+\[([^\]]+)\]\s*(.+)$"
    )
    # Pattern B: 2026-12-21 09:13:02 ERROR erp-api: message
    pat_plain = re.compile(
        r"^(\d{4}-\d{2}-\d{2}[T\s]\d{2}:\d{2}:\d{2}(?:[.,]\d+)?Z?)\s+(CRITICAL|FATAL|ERROR|WARN(?:ING)?|INFO|DEBUG)\s+([A-Za-z0-9_.-]+)[:\s]+(.+)$",
        re.IGNORECASE,
    )
    # Pattern C: Syslog: Dec 21 09:14:11 hostname service[pid]: message
    pat_syslog = re.compile(
        r"^([A-Z][a-z]{2}\s+\d{1,2}\s+\d{2}:\d{2}:\d{2})\s+([A-Za-z0-9_.-]+)\s+([A-Za-z0-9_./-]+)(?:\[\d+\])?:\s*(.+)$"
    )

    last_ts_str = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    last_epoch = datetime.now().timestamp()

    for line_no, raw_line in enumerate(raw_logs.splitlines(), start=1):
        line = raw_line.strip()
        if not line:
            continue

        ts_str, epoch = last_ts_str, last_epoch
        level = "INFO"
        service = "unknown-service"
        message = line

        if line.startswith("{") and line.endswith("}"):
            try:
                obj = json.loads(line)
                if isinstance(obj, dict):
                    ts_str, epoch = parse_timestamp_str(str(obj.get("timestamp") or obj.get("time") or last_ts_str))
                    service = str(obj.get("service") or obj.get("logger") or obj.get("container") or "json-app")
                    message = str(obj.get("message") or obj.get("msg") or line)
                    level = normalize_level(str(obj.get("level") or obj.get("severity") or ""), message)
                else:
                    level = normalize_level("", line)
            except json.JSONDecodeError:
                level = normalize_level("", line)
        else:
            m_b = pat_bracket.match(line)
            m_p = pat_plain.match(line)
            m_s = pat_syslog.match(line)
            if m_b:
                ts_str, epoch = parse_timestamp_str(m_b.group(1))
                service = m_b.group(3).strip()
                message = m_b.group(4).strip()
                level = normalize_level(m_b.group(2), message)
            elif m_p:
                ts_str, epoch = parse_timestamp_str(m_p.group(1))
                service = m_p.group(3).strip()
                message = m_p.group(4).strip()
                level = normalize_level(m_p.group(2), message)
            elif m_s:
                ts_str, epoch = parse_timestamp_str(m_s.group(1))
                service = f"{m_s.group(2)}:{m_s.group(3)}"
                message = m_s.group(4).strip()
                level = normalize_level("", message)
            else:
                level = normalize_level("", line)

        last_ts_str, last_epoch = ts_str, epoch
        src_type = infer_source_type(service, message)
        events.append(
            LogEvent(
                line_no=line_no,
                timestamp=ts_str,
                epoch_sec=epoch,
                source_type=src_type,
                service=service,
                level=level,
                message=message,
                template=normalize_log_template(message),
            )
        )

    events.sort(key=lambda e: (e.epoch_sec, e.line_no))
    return events


# ==============================================================================
# Stage 2: Repeated Error Grouping, Anomaly Detection & Timestamp Correlation
# ==============================================================================
def group_error_patterns(events: List[LogEvent]) -> List[ErrorPatternGroup]:
    """Cluster repeated WARNING, ERROR, and CRITICAL messages by normalized template."""
    buckets: Dict[Tuple[str, str], List[LogEvent]] = {}
    for ev in events:
        if ev.level in ("CRITICAL", "ERROR", "WARNING"):
            buckets.setdefault((ev.level, ev.template), []).append(ev)

    groups: List[ErrorPatternGroup] = []
    for idx, ((lvl, tmpl), items) in enumerate(
        sorted(buckets.items(), key=lambda kv: (-SEVERITY_ORDER[kv[0][0]], -len(kv[1]), kv[0][1])),
        start=1,
    ):
        services = sorted({i.service for i in items})
        groups.append(
            ErrorPatternGroup(
                pattern_id=f"PAT-{idx:02d}",
                severity=lvl,
                template=tmpl,
                occurrences=len(items),
                services=services,
                first_seen=items[0].timestamp,
                last_seen=items[-1].timestamp,
                sample_message=items[0].message,
            )
        )
    return groups


def detect_log_anomalies(events: List[LogEvent]) -> List[AnomalyWindow]:
    """Detect unusual per-minute error bursts (z-score) and rare critical signatures."""
    if not events:
        return []

    anomalies: List[AnomalyWindow] = []
    minute_counts: Dict[str, int] = {}
    for ev in events:
        minute_key = ev.timestamp[:16]  # YYYY-MM-DD HH:MM
        minute_counts.setdefault(minute_key, 0)
        if ev.level in ("CRITICAL", "ERROR"):
            minute_counts[minute_key] += 1

    counts_arr = np.array(list(minute_counts.values()), dtype=float)
    mean_c = float(np.mean(counts_arr)) if len(counts_arr) else 0.0
    std_c = float(np.std(counts_arr)) if len(counts_arr) else 0.0

    for m_key, cnt in sorted(minute_counts.items()):
        z = (cnt - mean_c) / std_c if std_c > 0 else (2.0 if cnt >= 3 else 0.0)
        if cnt >= 3 and (z >= 0.8 or cnt >= max(3, mean_c * 2.0)):
            anomalies.append(
                AnomalyWindow(
                    minute_bucket=m_key,
                    error_and_critical_count=cnt,
                    z_score=round(z, 2),
                    anomaly_type="ERROR_BURST",
                    details=f"Abnormal error burst: {cnt} ERROR/CRITICAL events in minute {m_key} (baseline avg={mean_c:.1f}/min, z={z:.2f}).",
                )
            )

    # Also detect rare CRITICAL signatures (occurrences <= 2)
    crit_by_tmpl: Dict[str, List[LogEvent]] = {}
    for ev in events:
        if ev.level == "CRITICAL":
            crit_by_tmpl.setdefault(ev.template, []).append(ev)
    for tmpl, items in crit_by_tmpl.items():
        if len(items) <= 2:
            anomalies.append(
                AnomalyWindow(
                    minute_bucket=items[0].timestamp[:16],
                    error_and_critical_count=len(items),
                    z_score=3.0,
                    anomaly_type="RARE_CRITICAL",
                    details=f"Rare CRITICAL event ({len(items)}x) on {items[0].service}: {items[0].message[:140]}",
                )
            )
    return anomalies


def correlate_events_by_timestamp(
    events: List[LogEvent],
    window_seconds: int = 60,
) -> List[CorrelatedEventCluster]:
    """Group temporally adjacent WARNING/ERROR/CRITICAL events across services into incident chains."""
    alert_events = [e for e in events if e.level in ("CRITICAL", "ERROR", "WARNING")]
    if not alert_events:
        return []

    raw_clusters: List[List[LogEvent]] = [[alert_events[0]]]
    for ev in alert_events[1:]:
        if ev.epoch_sec - raw_clusters[-1][-1].epoch_sec <= window_seconds:
            raw_clusters[-1].append(ev)
        else:
            raw_clusters.append([ev])

    clusters: List[CorrelatedEventCluster] = []
    for idx, grp in enumerate(raw_clusters, start=1):
        if len(grp) < 2:
            continue
        services = list(dict.fromkeys(e.service for e in grp))
        dur = round(grp[-1].epoch_sec - grp[0].epoch_sec, 1)
        trigger = f"[{grp[0].timestamp}] [{grp[0].service}] ({grp[0].level}) {grp[0].message}"
        chain_steps = []
        seen_pairs = set()
        for e in grp:
            key = (e.service, e.level)
            if key not in seen_pairs:
                seen_pairs.add(key)
                chain_steps.append(f"{e.service} ({e.level})")
        clusters.append(
            CorrelatedEventCluster(
                cluster_id=f"CORR-{idx:02d}",
                start_time=grp[0].timestamp,
                end_time=grp[-1].timestamp,
                duration_sec=dur,
                services_involved=services,
                event_count=len(grp),
                trigger_event=trigger,
                cascade_summary=" → ".join(chain_steps),
            )
        )
    return clusters


# ==============================================================================
# Stage 3: Evidence-Grounded Root Cause Engine + Local Ollama Qwen3 RCA
# ==============================================================================
RCA_RULES: List[Dict[str, Any]] = [
    {
        "issue_title": "Database Connection Pool Exhaustion & Connection Timeout",
        "severity": "CRITICAL",
        "keywords": ["connection timeout", "queuepool", "too many clients", "connection pool", "sharelock", "database connection"],
        "root_cause": (
            "Database connection pool exhaustion triggered by long-running locking queries and saturation of PostgreSQL "
            "`max_connections`, causing upstream application requests to time out and return HTTP 503."
        ),
        "steps": [
            "Inspect active & blocked DB sessions: `SELECT pid, state, wait_event, query FROM pg_stat_activity WHERE state != 'idle';`",
            "Check lock contention chains (`pg_locks`) and terminate runaway blocking queries if authorized.",
            "Audit SQLAlchemy / application connection pool limits (`pool_size`, `max_overflow`, `pool_timeout`) vs. PostgreSQL `max_connections` and deploy PgBouncer.",
            "Verify database network connectivity, slow-query indexes (`EXPLAIN ANALYZE`), and circuit-breaker thresholds.",
        ],
    },
    {
        "issue_title": "Container Out-of-Memory (OOMKiller / Exit Code 137) Crash Loop",
        "severity": "CRITICAL",
        "keywords": ["out of memory", "oomkilled", "exit code 137", "killed process", "retry queue depth"],
        "root_cause": (
            "Worker container memory consumption exceeded its cgroup limit (2048MB) while buffering queued/retrying tasks during the upstream outage, "
            "triggering Linux Kernel OOMKiller and Docker exit code 137 restart loops."
        ),
        "steps": [
            "Verify OOM event & container memory limits: `docker inspect <container> --format '{{.State.OOMKilled}} {{.HostConfig.Memory}}'`",
            "Inspect kernel OOM logs: `dmesg -T | grep -i -E 'oom|killed process'`",
            "Enforce bounded retry queues / backpressure so failing DB requests do not accumulate unbounded payloads in RAM.",
            "Profile worker memory usage and right-size container memory requests/limits before restarting.",
        ],
    },
    {
        "issue_title": "TLS Certificate Expiration & Upstream 502 Bad Gateway",
        "severity": "CRITICAL",
        "keywords": ["certificate has expired", "ssl_do_handshake", "tls certificate", "502 bad gateway"],
        "root_cause": (
            "An expired TLS certificate on the upstream/ingress service caused SSL handshake failures, forcing Nginx to return HTTP 502 Bad Gateway to clients."
        ),
        "steps": [
            "Check certificate expiration immediately: `openssl x509 -in /etc/ssl/erp-prod.crt -noout -dates`",
            "Renew and deploy the valid certificate (e.g., cert-manager / Let's Encrypt / ACM) and reload Nginx cleanly (`nginx -t && systemctl reload nginx`).",
            "Configure automated certificate expiry alerts at 30, 14, and 7 days prior to expiration.",
        ],
    },
    {
        "issue_title": "Storage / Disk Capacity Saturation on Database Host",
        "severity": "HIGH",
        "keywords": ["high disk usage", "no space left", "94% full", "/var/lib/postgresql"],
        "root_cause": (
            "Database data/WAL partition approached capacity saturation (>90%), risking WAL write stalls and abrupt database crashes."
        ),
        "steps": [
            "Inspect disk and inode usage: `df -h /var/lib/postgresql && du -sh /var/lib/postgresql/*`",
            "Verify WAL archiving backlog (`pg_stat_archiver`), old log rotation, and autovacuum bloat.",
            "Expand EBS/storage volume online and set Prometheus/CloudWatch disk alerts at 75% and 85%.",
        ],
    },
]


def extract_evidence_backed_root_causes(events: List[LogEvent]) -> List[RootCauseHypothesis]:
    """Identify evidence-backed root causes strictly from parsed WARNING/ERROR/CRITICAL events."""
    alert_events = [e for e in events if e.level in ("CRITICAL", "ERROR", "WARNING")]
    hypotheses: List[RootCauseHypothesis] = []

    for rule in RCA_RULES:
        matched: List[LogEvent] = []
        for ev in alert_events:
            msg_l = ev.message.lower()
            if any(kw in msg_l for kw in rule["keywords"]):
                matched.append(ev)
        if not matched:
            continue

        services = sorted({m.service for m in matched})
        evidence = [f"[{m.timestamp}] [{m.service}] ({m.level}) {m.message}" for m in matched[:5]]
        conf = min(98.0, round(62.0 + len(matched) * 5.5, 1))
        hypotheses.append(
            RootCauseHypothesis(
                hypothesis_id=f"RCA-{len(hypotheses) + 1:02d}",
                issue_title=rule["issue_title"],
                confidence_pct=conf,
                severity=rule["severity"],
                possible_root_cause=rule["root_cause"],
                affected_services=services,
                supporting_evidence=evidence,
                troubleshooting_steps=rule["steps"],
            )
        )

    hypotheses.sort(key=lambda h: (-SEVERITY_ORDER.get(h.severity, 1), -h.confidence_pct))
    return hypotheses


def generate_ai_rca_summary(
    report: IncidentReport,
    use_ollama: bool = False,
) -> Tuple[str, str]:
    """Use local Ollama Qwen3 (or deterministic SRE fallback) strictly grounded in parsed log evidence."""
    pat_bullets = "\n".join(
        f"- [{p.severity}] ({p.occurrences}x) {p.template} | Services: {', '.join(p.services)} ({p.first_seen} -> {p.last_seen})"
        for p in report.error_patterns[:8]
    )
    rc_bullets = "\n".join(
        f"- {rc.issue_title} (Confidence {rc.confidence_pct}%): {rc.possible_root_cause}"
        for rc in report.root_causes
    )

    if use_ollama:
        prompt = (
            "You are a Principal Site Reliability Engineer (SRE) performing a production Root Cause Analysis (RCA).\n"
            f"Incident: {report.incident_name} | Severity: {report.overall_severity}\n"
            f"Counts: {report.critical_count} CRITICAL, {report.error_count} ERROR, {report.warning_count} WARNING across {report.total_lines} lines.\n\n"
            f"VERIFIED REPEATED ERROR PATTERNS:\n{pat_bullets or 'None'}\n\n"
            f"VERIFIED EVIDENCE-BACKED HYPOTHESES:\n{rc_bullets or 'None'}\n\n"
            "Write a concise, evidence-grounded incident summary with 3 sections:\n"
            "1. Primary Root Cause & Failure Cascade\n"
            "2. Immediate Containment Actions\n"
            "3. Long-Term Prevention Measures\n"
            "Reference ONLY events, services, and errors present in the verified evidence above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Be factual, concise, and grounded strictly in the provided log evidence."},
                        {"role": "user", "content": prompt},
                    ],
                    "stream": False,
                    "options": {"temperature": 0.2},
                },
                timeout=25,
            )
            resp.raise_for_status()
            text = resp.json().get("message", {}).get("content", "").strip()
            text = re.sub(r"<think>.*?</think>", "", text, flags=re.DOTALL).strip()
            if text:
                return text, f"Ollama ({MODEL_NAME})"
        except Exception:
            pass

    # Deterministic evidence-grounded SRE summary
    lines = [
        f"### 1. Executive Incident Verdict — `{report.overall_severity}`",
        f"- **Log Scope:** Analyzed `{report.total_lines}` lines → **{report.critical_count} CRITICAL**, **{report.error_count} ERROR**, **{report.warning_count} WARNING**, grouped into **{report.unique_error_patterns}** unique issue templates.",
        f"- **Anomaly Windows:** Detected **{report.anomaly_burst_count}** anomalous burst / rare critical signals and **{report.correlated_clusters_count}** correlated cross-service event chains.",
        "",
        "### 2. Evidence-Backed Root Cause Chain",
    ]
    if report.root_causes:
        for rc in report.root_causes:
            lines.append(
                f"- **{rc.issue_title}** (`{rc.confidence_pct}%` confidence, services: {', '.join(f'`{s}`' for s in rc.affected_services)}): {rc.possible_root_cause}"
            )
    else:
        lines.append("- No critical failure signatures detected in the uploaded logs.")

    lines.append("\n### 3. Immediate Remediation & Prevention Checklist")
    if report.root_causes:
        for step in report.root_causes[0].troubleshooting_steps:
            lines.append(f"1. {step}")
    else:
        lines.append("1. Continue baseline monitoring; no immediate incident remediation required.")

    return "\n".join(lines), "Deterministic Grounded SRE Engine (Ollama offline/disabled)"


def run_log_intelligence_pipeline(
    raw_logs: str,
    incident_name: str = "Production Incident Analysis",
    correlation_window_sec: int = 60,
    use_ollama: bool = False,
) -> IncidentReport:
    events = parse_log_text(raw_logs)
    patterns = group_error_patterns(events)
    anomalies = detect_log_anomalies(events)
    clusters = correlate_events_by_timestamp(events, window_seconds=correlation_window_sec)
    root_causes = extract_evidence_backed_root_causes(events)

    crit_cnt = sum(1 for e in events if e.level == "CRITICAL")
    err_cnt = sum(1 for e in events if e.level == "ERROR")
    warn_cnt = sum(1 for e in events if e.level == "WARNING")
    info_cnt = sum(1 for e in events if e.level in ("INFO", "DEBUG"))

    if crit_cnt > 0:
        sev = "SEV-1 CRITICAL"
    elif err_cnt >= 5:
        sev = "SEV-2 HIGH"
    elif err_cnt > 0 or warn_cnt >= 3:
        sev = "SEV-3 MEDIUM"
    else:
        sev = "SEV-4 LOW"

    report = IncidentReport(
        incident_name=incident_name,
        analyzed_at=datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        total_lines=len(events),
        critical_count=crit_cnt,
        error_count=err_cnt,
        warning_count=warn_cnt,
        info_count=info_cnt,
        unique_error_patterns=len(patterns),
        anomaly_burst_count=len(anomalies),
        correlated_clusters_count=len(clusters),
        overall_severity=sev,
        events=events,
        error_patterns=patterns,
        anomalies=anomalies,
        correlated_clusters=clusters,
        root_causes=root_causes,
    )
    ai_txt, ai_eng = generate_ai_rca_summary(report, use_ollama=use_ollama)
    report.ai_rca_summary = ai_txt
    report.ai_engine = ai_eng
    return report


# ==============================================================================
# Export Formatters (HTML, JSON, Excel)
# ==============================================================================
def build_json_incident_report(report: IncidentReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_html_incident_report(report: IncidentReport) -> str:
    pat_rows = "".join(
        f"<tr><td><code>{html_lib.escape(p.pattern_id)}</code></td><td><strong>{html_lib.escape(p.severity)}</strong></td>"
        f"<td>{p.occurrences}</td><td>{html_lib.escape(', '.join(p.services))}</td>"
        f"<td><code>{html_lib.escape(p.template)}</code></td><td>{html_lib.escape(p.first_seen)} → {html_lib.escape(p.last_seen)}</td></tr>"
        for p in report.error_patterns
    )
    rc_blocks = "".join(
        f"<div style='border-left:4px solid #dc2626;padding-left:14px;margin-bottom:16px;'>"
        f"<h3 style='margin:0 0 4px;'>{html_lib.escape(rc.hypothesis_id)}: {html_lib.escape(rc.issue_title)} ({rc.confidence_pct}% confidence)</h3>"
        f"<p style='margin:4px 0;'><strong>Root Cause:</strong> {html_lib.escape(rc.possible_root_cause)}</p>"
        f"<p style='margin:4px 0;'><strong>Supporting Evidence:</strong></p><ul>"
        + "".join(f"<li><code>{html_lib.escape(ev)}</code></li>" for ev in rc.supporting_evidence)
        + "</ul><p style='margin:4px 0;'><strong>Troubleshooting Steps:</strong></p><ol>"
        + "".join(f"<li>{html_lib.escape(st_step)}</li>" for st_step in rc.troubleshooting_steps)
        + "</ol></div>"
        for rc in report.root_causes
    )
    ai_html = html_lib.escape(report.ai_rca_summary).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Incident RCA Report — {html_lib.escape(report.incident_name)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    table {{ width: 100%; border-collapse: collapse; font-size: 13px; }}
    th, td {{ border: 1px solid #e2e8f0; padding: 8px 10px; text-align: left; vertical-align: top; }}
    th {{ background: #f1f5f9; }}
    code {{ background: #f1f5f9; padding: 2px 5px; border-radius: 4px; font-size: 12px; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">AIOps Incident &amp; Root Cause Analysis Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.incident_name)}</strong> &middot; Severity: <strong style="color:#dc2626">{html_lib.escape(report.overall_severity)}</strong> &middot;
      Lines: <strong>{report.total_lines}</strong> &middot; Critical: <strong>{report.critical_count}</strong> &middot;
      Errors: <strong>{report.error_count}</strong> &middot; Warnings: <strong>{report.warning_count}</strong>
    </p>
  </div>
  <div class="card"><h2>Root Cause Hypotheses &amp; Playbooks</h2>{rc_blocks or '<p>No critical root causes detected.</p>'}</div>
  <div class="card"><h2>Grouped Repeated Error Patterns</h2><table><thead><tr><th>ID</th><th>Severity</th><th>Count</th><th>Services</th><th>Normalized Template</th><th>Time Window</th></tr></thead><tbody>{pat_rows}</tbody></table></div>
  <div class="card"><h2>AI Incident Summary</h2><div style="line-height:1.6;">{ai_html}</div></div>
</body>
</html>"""


def build_excel_incident_report(report: IncidentReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Incident Name", "Value": report.incident_name},
            {"Metric": "Analyzed At", "Value": report.analyzed_at},
            {"Metric": "Overall Severity", "Value": report.overall_severity},
            {"Metric": "Total Log Lines", "Value": report.total_lines},
            {"Metric": "CRITICAL Events", "Value": report.critical_count},
            {"Metric": "ERROR Events", "Value": report.error_count},
            {"Metric": "WARNING Events", "Value": report.warning_count},
            {"Metric": "Unique Error Patterns", "Value": report.unique_error_patterns},
            {"Metric": "Anomaly Bursts Detected", "Value": report.anomaly_burst_count},
            {"Metric": "Correlated Incident Chains", "Value": report.correlated_clusters_count},
            {"Metric": "AI Explanation Engine", "Value": report.ai_engine},
        ]
    )
    pat_df = pd.DataFrame(
        [
            {
                "Pattern_ID": p.pattern_id,
                "Severity": p.severity,
                "Occurrences": p.occurrences,
                "Services": ", ".join(p.services),
                "Template": p.template,
                "First_Seen": p.first_seen,
                "Last_Seen": p.last_seen,
            }
            for p in report.error_patterns
        ]
    )
    rc_df = pd.DataFrame(
        [
            {
                "RCA_ID": rc.hypothesis_id,
                "Issue": rc.issue_title,
                "Severity": rc.severity,
                "Confidence_%": rc.confidence_pct,
                "Services": ", ".join(rc.affected_services),
                "Root_Cause": rc.possible_root_cause,
                "Troubleshooting_Steps": " | ".join(rc.troubleshooting_steps),
            }
            for rc in report.root_causes
        ]
    )
    ev_df = pd.DataFrame([e.model_dump() for e in report.events])

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        rc_df.to_excel(writer, sheet_name="Root_Causes", index=False)
        pat_df.to_excel(writer, sheet_name="Error_Patterns", index=False)
        ev_df.to_excel(writer, sheet_name="Parsed_Log_Events", index=False)
    return buf.getvalue()


# ==============================================================================
# Streamlit AIOps Dashboard UI
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 82 — AI-Powered Log Intelligence & Root Cause Analyzer",
        page_icon="🚨",
        layout="wide",
    )
    init_db()

    st.title("🚨 AI-Powered Log Intelligence & Root Cause Analyzer")
    st.caption(
        "Day 82 · Lightweight AIOps platform for Linux, Docker, database, and application logs — "
        "groups repeated errors, detects anomalous bursts, correlates timestamps, and generates evidence-backed RCA."
    )

    with st.sidebar:
        st.header("⚙️ AIOps Investigation Controls")
        source_mode = st.radio(
            "Log Input Source",
            ["Built-In Production Incident Logs", "Upload Log Files (.log / .txt / .json)", "Paste Raw Logs"],
            key="log_source_mode",
        )
        sample_choice = st.selectbox("Sample Incident Scenario", list(SAMPLE_INCIDENT_LOGS.keys()), key="sample_choice_sel")
        corr_window = st.slider("Timestamp Correlation Window (seconds)", min_value=15, max_value=300, value=60, step=15, key="corr_window_slider")
        use_ollama = st.toggle(
            f"Generate RCA Narrative with Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 when available; falls back cleanly to the grounded SRE engine if offline.",
            key="use_ollama_toggle",
        )

    raw_logs = SAMPLE_INCIDENT_LOGS[sample_choice]
    incident_name = sample_choice

    if source_mode.startswith("Upload"):
        files = st.file_uploader("Upload Linux, Docker, or App Log Files", type=["log", "txt", "out", "json"], accept_multiple_files=True, key="log_uploader")
        if files:
            raw_logs = "\n".join(f.getvalue().decode("utf-8", errors="replace") for f in files)
            incident_name = ", ".join(f.name for f in files)
        else:
            st.warning("Upload one or more log files (showing selected built-in incident until files are uploaded).")
    elif source_mode.startswith("Paste"):
        raw_logs = st.text_area("Paste Raw Logs", value=raw_logs, height=240, key="raw_logs_paste")
        incident_name = "Custom Pasted Incident Logs"

    if "incident_report" not in st.session_state:
        st.session_state["incident_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📥 1. Ingest & Severity Triage",
            "📈 2. Patterns & Anomaly Timeline",
            "🔎 3. Correlation & Root Cause Analysis",
            "📦 4. Incident Reports & Audit",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: Ingest & Triage
    # ------------------------------------------------------------------
    with tab1:
        with st.expander("Inspect Raw Log Stream", expanded=False):
            st.code(raw_logs, language="text")

        if st.button("🚀 Analyze Logs & Run Root Cause Analysis", type="primary", key="run_rca_btn"):
            with st.spinner("Parsing logs, clustering error patterns, detecting anomalies, and correlating incident timelines..."):
                rep = run_log_intelligence_pipeline(
                    raw_logs=raw_logs,
                    incident_name=incident_name,
                    correlation_window_sec=corr_window,
                    use_ollama=use_ollama,
                )
                save_incident_audit(rep)
                st.session_state["incident_report"] = rep
            st.success(f"Analysis complete! Severity: **{rep.overall_severity}** | Root Causes Identified: **{len(rep.root_causes)}**")

        rep: Optional[IncidentReport] = st.session_state["incident_report"]
        if rep is not None:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("🚨 Severity", rep.overall_severity)
            k2.metric("🔴 CRITICAL", rep.critical_count)
            k3.metric("🟠 ERROR", rep.error_count)
            k4.metric("🟡 WARNING", rep.warning_count)
            k5.metric("⚡ Anomaly Bursts", rep.anomaly_burst_count)

            ev_df = pd.DataFrame([e.model_dump() for e in rep.events])
            lvl_filter = st.multiselect(
                "Filter Log Levels",
                options=["CRITICAL", "ERROR", "WARNING", "INFO", "DEBUG"],
                default=["CRITICAL", "ERROR", "WARNING", "INFO"],
                key="lvl_filter_multi",
            )
            st.dataframe(
                ev_df[ev_df["level"].isin(lvl_filter)][["line_no", "timestamp", "source_type", "service", "level", "message"]],
                use_container_width=True,
                height=360,
            )

    # ------------------------------------------------------------------
    # TAB 2: Patterns & Anomaly Timeline
    # ------------------------------------------------------------------
    with tab2:
        rep = st.session_state["incident_report"]
        if rep is None:
            st.info("Click **Analyze Logs & Run Root Cause Analysis** in Tab 1 first.")
        else:
            ev_df = pd.DataFrame([e.model_dump() for e in rep.events])
            ev_df["minute"] = ev_df["timestamp"].str.slice(0, 16)
            tl_df = ev_df.groupby(["minute", "level"]).size().reset_index(name="count")
            fig_tl = px.bar(
                tl_df,
                x="minute",
                y="count",
                color="level",
                barmode="stack",
                color_discrete_map={
                    "CRITICAL": "#991b1b",
                    "ERROR": "#dc2626",
                    "WARNING": "#d97706",
                    "INFO": "#2563eb",
                    "DEBUG": "#64748b",
                },
                title="Incident Log Volume & Error Burst Timeline (Per Minute)",
            )
            fig_tl.update_layout(height=360)
            st.plotly_chart(fig_tl, use_container_width=True, key="chart_log_timeline")

            st.subheader("🔁 Grouped Repeated Error & Warning Patterns")
            if rep.error_patterns:
                pat_df = pd.DataFrame(
                    [
                        {
                            "ID": p.pattern_id,
                            "Severity": p.severity,
                            "Count": p.occurrences,
                            "Services": ", ".join(p.services),
                            "Normalized Error Template": p.template,
                            "First Seen": p.first_seen,
                            "Last Seen": p.last_seen,
                        }
                        for p in rep.error_patterns
                    ]
                )
                st.dataframe(pat_df, use_container_width=True)
            else:
                st.success("No repeated warning or error patterns found.")

            st.subheader("⚡ Detected Unusual Log Patterns & Bursts")
            if rep.anomalies:
                st.dataframe(pd.DataFrame([a.model_dump() for a in rep.anomalies]), use_container_width=True)
            else:
                st.info("No anomalous error bursts detected.")

    # ------------------------------------------------------------------
    # TAB 3: Timestamp Correlation & Root Cause Analysis
    # ------------------------------------------------------------------
    with tab3:
        rep = st.session_state["incident_report"]
        if rep is None:
            st.info("Run log analysis in Tab 1 to view correlated timelines and Root Cause Hypotheses.")
        else:
            st.subheader("🤖 AI Incident Summary")
            st.caption(f"Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_rca_summary)

            st.divider()
            st.subheader("🎯 Evidence-Backed Root Cause Hypotheses & Troubleshooting Playbooks")
            if rep.root_causes:
                for rc in rep.root_causes:
                    with st.expander(f"{rc.hypothesis_id} — {rc.issue_title} ({rc.confidence_pct}% confidence · {rc.severity})", expanded=True):
                        st.markdown(f"**Possible Root Cause:** {rc.possible_root_cause}")
                        st.markdown(f"**Affected Services:** {', '.join(f'`{s}`' for s in rc.affected_services)}")
                        st.markdown("**Supporting Log Evidence:**")
                        for ev_line in rc.supporting_evidence:
                            st.code(ev_line, language="text")
                        st.markdown("**Recommended Troubleshooting Steps:**")
                        for i, step in enumerate(rc.troubleshooting_steps, start=1):
                            st.markdown(f"{i}. {step}")
            else:
                st.success("No critical incident root causes detected.")

            st.divider()
            st.subheader("⏱️ Timestamp-Correlated Cross-Service Failure Chains")
            if rep.correlated_clusters:
                st.dataframe(pd.DataFrame([c.model_dump() for c in rep.correlated_clusters]), use_container_width=True)
            else:
                st.info("No multi-event correlated clusters within the configured window.")

    # ------------------------------------------------------------------
    # TAB 4: Export Reports & Incident Audit History
    # ------------------------------------------------------------------
    with tab4:
        rep = st.session_state["incident_report"]
        if rep is None:
            st.info("Analyze logs in Tab 1 to download HTML, JSON, and Excel incident reports.")
        else:
            html_rep = build_html_incident_report(rep)
            json_rep = build_json_incident_report(rep)
            xlsx_rep = build_excel_incident_report(rep)

            st.subheader("📦 Export Incident Analysis Reports")
            c1, c2, c3 = st.columns(3)
            c1.download_button("⬇️ Download HTML RCA Report (.html)", data=html_rep.encode("utf-8"), file_name="incident_rca_report.html", mime="text/html", key="dl_rca_html")
            c2.download_button("⬇️ Download JSON Incident Data (.json)", data=json_rep.encode("utf-8"), file_name="incident_rca_report.json", mime="application/json", key="dl_rca_json")
            c3.download_button("⬇️ Download Excel Workbook (.xlsx)", data=xlsx_rep, file_name="incident_rca_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl_rca_xlsx")

        st.divider()
        st.subheader("🗂️ Incident Analysis History (SQLite)")
        hist = fetch_incident_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No incidents logged yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite covering both production incident bundles, raw Syslog + JSON parsing, and multi-format exports:

| Verification Check | Verified Result |
|---|---|
| **Incident 1 (ERP DB Pool + Docker OOM Cascade)** | `SEV-1 CRITICAL` · `34` lines (`3` CRITICAL · `15` ERROR · `6` WARNING · `10` INFO) · `13` unique templates · `4` anomalies |
| Repeated Error Template Grouping | `6x` `Database connection timeout after <METRIC>: QueuePool limit of size <NUM> overflow <NUM> reached req_id=<REQ_ID>` · `3x` `FATAL: sorry, too many clients already (client_ip=<IP>)` · `2x` Docker OOMKilled exit code 137 |
| Timestamp Correlation (`CORR-01`) | `211.0s` (`09:12:04 -> 09:15:35`), `24` linked events: `postgres-db (WARNING) → erp-api (WARNING/ERROR) → postgres-db (ERROR) → linux-syslog (CRITICAL) → docker-engine (CRITICAL/ERROR) → linux-syslog (WARNING)` |
| Root Cause Hypotheses Extracted | `RCA-01`: Database Connection Pool Exhaustion (`98.0%`, `5` evidence lines) · `RCA-02`: Container OOMKiller Crash Loop (`84.0%`, `4` evidence lines) · `RCA-03`: Disk Capacity Saturation (`67.5%`, `1` evidence line) |
| **Incident 2 (Nginx 502 + Expired TLS)** | `RCA-01`: TLS Certificate Expiration & Upstream 502 Bad Gateway (`98.0%`) |
| Multi-Format Parser (Syslog + JSON) | Raw Linux syslog (`CRITICAL`/`LINUX`) + structured JSON log (`ERROR`/`erp-api`) parsed cleanly (`PASS`) |
| Exports & SQLite History Verified | HTML (`11,638` bytes), JSON (`27,933` bytes), 4-sheet Excel (`12,231` bytes: `Executive_Summary`, `Root_Causes`, `Error_Patterns`, `Parsed_Log_Events`), SQLite history (`2` logged runs) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/25cff89a-697f-49e4-b75a-4003a1777724" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/1c6b0588-17b3-4dbe-a7da-757bc1125156" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/48ea891b-e3de-4bd7-bff6-a3f040499c31" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f9e23b67-c5d6-41fb-80bf-1441d705d6c7" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/07f353d4-1906-4e55-ba4a-1e4687e6b41c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f6314644-b28a-48b5-96ee-c6755b323a2b" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c0a612b6-a732-4b92-aa08-e4ec8de649ad" />







