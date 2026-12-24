# 🚀 Day 85 — AI-Powered API Contract Change Detector

**Phase:** AI Engineering · API Compatibility Testing · DevOps Contract Governance  
**Project Folder:** `Practice-Lab/Day-85/`  
**Tech Stack:** Python, FastAPI, OpenAPI (JSON & YAML), PyYAML, Ollama (`Qwen3`), Streamlit, Pydantic, Pandas, Plotly, OpenPyXL, SQLite3

---

## 🎯 Project Overview

When a backend API evolves—such as migrating `customer_id` from a `string` to an `integer`, promoting an optional field (`tax_id`) to required, adding a required request field (`warehouse_code`), or removing a legacy endpoint—existing web portals, mobile apps, and ERP integrations can break immediately after deployment.

This project builds a consumer-aware **AI-Powered API Contract Change Detector** that compares two versions of an **OpenAPI JSON or YAML** specification, recursively dereferences `#/components/schemas/...` `$ref` models, flags breaking vs. non-breaking changes, maps every breaking hit to affected **downstream API consumer applications**, generates **plain-English explanations and suggested backward-compatible fixes** via local **Ollama (`qwen3:4b`)** (with a deterministic fallback), exposes a **FastAPI (`POST /api/v1/compatibility/check`)** CI/CD gate, and exports **HTML, JSON, Markdown, and 3-sheet Excel** compatibility reports.

---

## 🏗️ End-to-End Architecture

```text
    Old OpenAPI Spec (JSON/YAML)     +     New OpenAPI Spec (JSON/YAML)
                 \                                      /
                  +------------------+-----------------+
                                     |
                                     v
                  OpenAPI Parser + Recursive $ref Resolver
                                     |
                                     v
             Contract Change Detection & Classification Engine
        (Endpoints · Methods · Parameters · Required Fields · Data Types)
                                     |
                                     v
            Downstream Consumer Registry & Blast-Radius Mapper
        (Web Portal · Mobile App · ERP Billing · Legacy CRM Sync)
                                     |
                                     v
         Local Ollama (Qwen3) Plain-English Impact & Suggested Fixes
                                     |
                                     v
     Streamlit Dashboard · FastAPI CI/CD Gate · HTML / JSON / MD / Excel Reports
```

---

## 🔍 Core Day 85 Example (Verified Live)

Comparing **Customer & Sales Order ERP API `v1.0.0` → `v1.2.0`** (`15` changes: `11` Breaking, `4` Non-Breaking → **`BLOCK_RELEASE`**):

- **`customer_id` (`string` → `integer`)** flagged as **`BREAKING` (`CRITICAL`)** across **5 API surfaces**:
  1. `GET /api/v1/customers/{customer_id}` (path parameter)
  2. `GET /api/v1/customers/{customer_id}` (`CustomerProfile` response)
  3. `POST /api/v1/customers` (`CustomerProfile` response)
  4. `POST /api/v1/orders` (request body & `OrderResponse` response)
  5. `GET /api/v1/orders/{order_id}` (`OrderResponse` response)

### Downstream Consumer Impact Matrix

| Downstream Consumer Application | Release Status | Breaking Hits | Impacted Endpoints |
|---|---|---:|---|
| `Customer Web Portal (React/TS)` | 🔴 `BLOCKED` | `8` | `/api/v1/customers/{customer_id}`, `/api/v1/orders`, `/api/v1/orders/{order_id}` |
| `Warehouse Mobile App (Android/Kotlin)` | 🔴 `BLOCKED` | `6` | `/api/v1/orders`, `/api/v1/orders/{order_id}` |
| `ERP Billing & Invoicing Service (Java)` | 🔴 `BLOCKED` | `8` | `/api/v1/customers`, `/api/v1/customers/{customer_id}`, `/api/v1/orders` |
| `Legacy CRM Notes Sync (Python)` | 🔴 `BLOCKED` | `1` | `/api/v1/customers/{customer_id}/legacy-notes` |

---

## ✨ Key Features Implemented

1. **OpenAPI JSON & YAML Ingestion**: Upload old & new `.json`/`.yaml`/`.yml` files, paste specs directly, or inspect the built-in Customer & Sales Order ERP demo (`v1.0.0 → v1.2.0`).
2. **Recursive `$ref` Schema Resolution**: Dereferences shared `#/components/schemas/...` DTOs (`CustomerProfile`, `OrderResponse`) so type changes propagate across every referencing endpoint.
3. **Full Breaking-Change Detection**: Detects added/removed endpoints, HTTP methods, path/query parameters, required-field tightening (`tax_id: optional → required`, new required `warehouse_code`), response field removals (`legacy_discount_flag`), and data-type mutations (`customer_id: string → integer`).
4. **Consumer Blast-Radius Mapping**: Maps every contract change directly to subscribed client applications and renders a `BLOCKED` / `REVIEW` / `SAFE` Consumer Impact Matrix.
5. **Plain-English AI Explanations & Suggested Fixes**: Uses local **Ollama (`qwen3:4b`)** (with grounded deterministic fallback) to explain *why* consumers break and suggest safe fixes (dual fields, server defaults, `/api/v2/` versioning).
6. **FastAPI CI/CD Compatibility Endpoint**: Exposes `GET /health` and `POST /api/v1/compatibility/check` (`uvicorn app:fastapi_app --port 8000`) for automated pre-deployment checks.
7. **Multi-Format Exports & SQLite History**: Downloads standalone **HTML**, **JSON**, **Markdown (`.md`)**, and 3-sheet **Excel** compatibility reports and logs run history in SQLite3.

---

## 📁 Project Files

### 1. `Practice-Lab/Day-85/requirements.txt`

```text
streamlit>=1.38.0
fastapi>=0.111.0
uvicorn>=0.30.0
pyyaml>=6.0.1
pydantic>=2.7.0
pandas>=2.2.0
plotly>=5.22.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-85/app.py`

```python
"""
Day 85 — AI-Powered API Contract Change Detector (Consumer-Aware Compatibility)
Compares two OpenAPI (JSON or YAML) specifications, resolves $ref schemas,
detects added/removed/modified endpoints, required fields, and data-type
mutations (such as customer_id: string -> integer), maps each breaking change
to affected downstream API consumers, generates plain-English explanations &
suggested backward-compatible fixes via local Ollama (Qwen3) + grounded
fallback, exposes a FastAPI CI/CD endpoint (`uvicorn app:fastapi_app`), and
exports HTML, JSON, Markdown, and Excel API compatibility reports.
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime
from typing import Any, Dict, List, Optional, Set, Tuple

import pandas as pd
import plotly.express as px
import requests
import streamlit as st
import yaml
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "api_compat_history.db"
HTTP_METHODS = {"get", "post", "put", "patch", "delete", "options", "head"}

DEFAULT_CONSUMER_REGISTRY: Dict[str, List[str]] = {
    "Customer Web Portal (React/TS)": [
        "/api/v1/customers/{customer_id}",
        "/api/v1/orders",
        "/api/v1/orders/{order_id}",
    ],
    "Warehouse Mobile App (Android/Kotlin)": [
        "/api/v1/orders",
        "/api/v1/orders/{order_id}",
    ],
    "ERP Billing & Invoicing Service (Java)": [
        "/api/v1/customers",
        "/api/v1/customers/{customer_id}",
        "/api/v1/orders",
    ],
    "Legacy CRM Notes Sync (Python)": [
        "/api/v1/customers/{customer_id}/legacy-notes",
    ],
}


# ==============================================================================
# Pydantic Models
# ==============================================================================
class APIChange(BaseModel):
    change_id: str
    classification: str  # BREAKING, POTENTIAL_BREAKING, NON_BREAKING
    severity: str  # CRITICAL, HIGH, MEDIUM, INFO
    category: str  # Endpoint, Method, Parameter, Request Field, Response Field, Data Type
    endpoint: str
    method: str
    field_path: str
    old_spec_value: str
    new_spec_value: str
    affected_consumers: List[str] = Field(default_factory=list)
    plain_english_impact: str
    suggested_fix: str


class ConsumerImpactRow(BaseModel):
    consumer_name: str
    status: str  # BLOCKED, REVIEW, SAFE
    breaking_hits: int
    warning_hits: int
    impacted_endpoints: List[str] = Field(default_factory=list)
    required_actions: List[str] = Field(default_factory=list)


class CompatibilityReport(BaseModel):
    api_name: str
    checked_at: str
    old_version: str
    new_version: str
    release_status: str  # BLOCK_RELEASE, CAUTION_REVIEW, COMPATIBLE
    compatibility_score_pct: float
    breaking_count: int
    potential_breaking_count: int
    non_breaking_count: int
    total_changes: int
    changes: List[APIChange] = Field(default_factory=list)
    consumer_impacts: List[ConsumerImpactRow] = Field(default_factory=list)
    ai_explanation: str = ""
    ai_engine: str = ""


class CompatibilityCheckPayload(BaseModel):
    old_spec: str
    new_spec: str
    use_ollama: bool = False


# ==============================================================================
# Built-In OpenAPI 3.0 Demo Specifications (featuring customer_id: string -> integer)
# ==============================================================================
DEMO_OPENAPI_V1_YAML = """openapi: 3.0.3
info:
  title: Customer & Sales Order ERP API
  version: "1.0.0"
  description: Production API serving Web Portal, Warehouse Mobile, Billing, and CRM integrations.
paths:
  /api/v1/customers:
    post:
      summary: Create customer profile
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [customer_name, email]
              properties:
                customer_name:
                  type: string
                email:
                  type: string
                tax_id:
                  type: string
      responses:
        "201":
          description: Customer created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/CustomerProfile"
  /api/v1/customers/{customer_id}:
    get:
      summary: Fetch customer by ID
      parameters:
        - name: customer_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Customer profile
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/CustomerProfile"
  /api/v1/customers/{customer_id}/legacy-notes:
    delete:
      summary: Purge legacy CRM notes
      parameters:
        - name: customer_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "204":
          description: Deleted
  /api/v1/orders:
    post:
      summary: Submit new sales order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [customer_id, item_code, quantity]
              properties:
                customer_id:
                  type: string
                item_code:
                  type: string
                quantity:
                  type: integer
      responses:
        "201":
          description: Order created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/OrderResponse"
  /api/v1/orders/{order_id}:
    get:
      summary: Get sales order details
      parameters:
        - name: order_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Order details
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/OrderResponse"
components:
  schemas:
    CustomerProfile:
      type: object
      required: [customer_id, customer_name]
      properties:
        customer_id:
          type: string
        customer_name:
          type: string
        tier:
          type: string
    OrderResponse:
      type: object
      required: [order_id, customer_id, total_amount]
      properties:
        order_id:
          type: string
        customer_id:
          type: string
        total_amount:
          type: number
        legacy_discount_flag:
          type: boolean
"""

DEMO_OPENAPI_V2_YAML = """openapi: 3.0.3
info:
  title: Customer & Sales Order ERP API
  version: "1.2.0"
  description: Candidate release migrating customer_id to integer and adding order tracking.
paths:
  /api/v1/customers:
    post:
      summary: Create customer profile
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [customer_name, email, tax_id]
              properties:
                customer_name:
                  type: string
                email:
                  type: string
                tax_id:
                  type: string
      responses:
        "201":
          description: Customer created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/CustomerProfile"
  /api/v1/customers/{customer_id}:
    get:
      summary: Fetch customer by ID
      parameters:
        - name: customer_id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: Customer profile
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/CustomerProfile"
  /api/v1/orders:
    post:
      summary: Submit new sales order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [customer_id, item_code, quantity, warehouse_code]
              properties:
                customer_id:
                  type: integer
                item_code:
                  type: string
                quantity:
                  type: integer
                warehouse_code:
                  type: string
                delivery_instructions:
                  type: string
      responses:
        "201":
          description: Order created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/OrderResponse"
  /api/v1/orders/{order_id}:
    get:
      summary: Get sales order details
      parameters:
        - name: order_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Order details
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/OrderResponse"
  /api/v1/orders/{order_id}/tracking:
    get:
      summary: Get live shipment tracking
      parameters:
        - name: order_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Tracking status
          content:
            application/json:
              schema:
                type: object
                properties:
                  order_id:
                    type: string
                  tracking_status:
                    type: string
components:
  schemas:
    CustomerProfile:
      type: object
      required: [customer_id, customer_name]
      properties:
        customer_id:
          type: integer
        customer_name:
          type: string
        tier:
          type: string
    OrderResponse:
      type: object
      required: [order_id, customer_id, total_amount]
      properties:
        order_id:
          type: string
        customer_id:
          type: integer
        total_amount:
          type: number
        estimated_dispatch_date:
          type: string
"""


# ==============================================================================
# SQLite3 Audit History
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS compatibility_checks (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            checked_at TEXT NOT NULL,
            api_name TEXT NOT NULL,
            old_version TEXT NOT NULL,
            new_version TEXT NOT NULL,
            release_status TEXT NOT NULL,
            compatibility_score_pct REAL NOT NULL,
            breaking_count INTEGER NOT NULL,
            potential_breaking_count INTEGER NOT NULL,
            non_breaking_count INTEGER NOT NULL,
            blocked_consumers INTEGER NOT NULL,
            ai_engine TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_check_history(report: CompatibilityReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    blocked_cnt = sum(1 for c in report.consumer_impacts if c.status == "BLOCKED")
    cur.execute(
        """
        INSERT INTO compatibility_checks (
            checked_at, api_name, old_version, new_version, release_status,
            compatibility_score_pct, breaking_count, potential_breaking_count,
            non_breaking_count, blocked_consumers, ai_engine
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            report.checked_at,
            report.api_name,
            report.old_version,
            report.new_version,
            report.release_status,
            report.compatibility_score_pct,
            report.breaking_count,
            report.potential_breaking_count,
            report.non_breaking_count,
            blocked_cnt,
            report.ai_engine,
        ),
    )
    conn.commit()
    conn.close()


def fetch_check_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM compatibility_checks ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# OpenAPI Parser & Recursive $ref Dereferencer
# ==============================================================================
def parse_openapi(spec_text: str) -> Dict[str, Any]:
    raw = (spec_text or "").strip()
    if not raw:
        raise ValueError("OpenAPI specification cannot be empty.")
    try:
        parsed = json.loads(raw)
    except json.JSONDecodeError:
        try:
            parsed = yaml.safe_load(raw)
        except yaml.YAMLError as exc:
            raise ValueError(f"Invalid JSON/YAML specification: {exc}") from exc
    if not isinstance(parsed, dict) or "paths" not in parsed:
        raise ValueError("Valid OpenAPI spec must be a JSON/YAML object containing top-level 'paths'.")
    return parsed


def dereference(node: Any, root: Dict[str, Any], seen: Optional[Set[str]] = None) -> Any:
    if seen is None:
        seen = set()
    if isinstance(node, list):
        return [dereference(x, root, set(seen)) for x in node]
    if not isinstance(node, dict):
        return node
    if "$ref" in node and isinstance(node["$ref"], str) and node["$ref"].startswith("#/"):
        ref_key = node["$ref"]
        if ref_key in seen:
            return {"type": "object"}
        cur: Any = root
        for part in ref_key[2:].split("/"):
            cur = cur.get(part, {}) if isinstance(cur, dict) else {}
        merged = dict(cur) if isinstance(cur, dict) else {}
        for k, v in node.items():
            if k != "$ref":
                merged[k] = v
        return dereference(merged, root, seen | {ref_key})
    return {k: dereference(v, root, set(seen)) for k, v in node.items()}


def _consumers_for_endpoint(endpoint: str, registry: Dict[str, List[str]]) -> List[str]:
    return [name for name, eps in registry.items() if endpoint in eps]


# ==============================================================================
# Core Consumer-Aware API Compatibility Analyzer
# ==============================================================================
def _extract_json_schema(obj: Optional[Dict[str, Any]], root: Dict[str, Any]) -> Optional[Dict[str, Any]]:
    if not isinstance(obj, dict):
        return None
    content = obj.get("content") or {}
    media = content.get("application/json") or next(iter(content.values()), None)
    if not isinstance(media, dict) or "schema" not in media:
        return None
    resolved = dereference(media["schema"], root)
    return resolved if isinstance(resolved, dict) else None


def analyze_api_compatibility(
    old_spec: Dict[str, Any],
    new_spec: Dict[str, Any],
    consumer_registry: Optional[Dict[str, List[str]]] = None,
    use_ollama: bool = False,
) -> CompatibilityReport:
    registry = consumer_registry or DEFAULT_CONSUMER_REGISTRY
    changes: List[APIChange] = []

    def record_change(
        classification: str,
        severity: str,
        category: str,
        endpoint: str,
        method: str,
        field_path: str,
        old_val: str,
        new_val: str,
        impact: str,
        fix: str,
    ) -> None:
        changes.append(
            APIChange(
                change_id=f"API-{len(changes) + 1:03d}",
                classification=classification,
                severity=severity,
                category=category,
                endpoint=endpoint,
                method=method,
                field_path=field_path,
                old_spec_value=old_val,
                new_spec_value=new_val,
                affected_consumers=_consumers_for_endpoint(endpoint, registry),
                plain_english_impact=impact,
                suggested_fix=fix,
            )
        )

    def compare_schemas(
        old_s: Optional[Dict[str, Any]],
        new_s: Optional[Dict[str, Any]],
        endpoint: str,
        method: str,
        direction: str,
        prefix: str = "",
    ) -> None:
        if not old_s or not new_s:
            return
        old_t = old_s.get("type", "object" if "properties" in old_s else "any")
        new_t = new_s.get("type", "object" if "properties" in new_s else "any")
        if old_t != new_t:
            record_change(
                classification="BREAKING",
                severity="CRITICAL",
                category="Data Type",
                endpoint=endpoint,
                method=method,
                field_path=f"{direction}:{prefix or '$root'}",
                old_val=str(old_t),
                new_val=str(new_t),
                impact=(
                    f"Field '{prefix or '$root'}' ({direction}) changed type from '{old_t}' to '{new_t}'. "
                    "Existing apps sending/parsing the previous type will encounter serialization or validation errors."
                ),
                fix=f"Keep '{prefix or '$root'}' as '{old_t}' on v1 and add a new typed field (e.g., '{prefix}_num') or release under /api/v2/.",
            )

        old_props = old_s.get("properties") or {}
        new_props = new_s.get("properties") or {}
        old_req = set(old_s.get("required") or [])
        new_req = set(new_s.get("required") or [])

        for field in sorted(set(old_props.keys()) - set(new_props.keys())):
            fp = f"{prefix}.{field}" if prefix else field
            if direction == "response":
                record_change(
                    "BREAKING", "CRITICAL", "Response Field", endpoint, method, f"response:{fp}",
                    str(old_props[field].get("type", "any")), "(removed)",
                    f"Response field '{fp}' was deleted; frontends or integrations reading '{fp}' may fail or render empty UI.",
                    f"Keep returning '{fp}' as deprecated until all consumers confirm removal.",
                )
            else:
                record_change(
                    "POTENTIAL_BREAKING", "MEDIUM", "Request Field", endpoint, method, f"request:{fp}",
                    str(old_props[field].get("type", "any")), "(removed)",
                    f"Request field '{fp}' was removed; strict servers rejecting unknown properties will break older clients.",
                    "Ignore unknown legacy properties in server DTO validation during transition.",
                )

        for field in sorted(set(new_props.keys()) - set(old_props.keys())):
            fp = f"{prefix}.{field}" if prefix else field
            is_req = field in new_req
            if direction == "request" and is_req:
                record_change(
                    "BREAKING", "CRITICAL", "Request Field", endpoint, method, f"request:{fp}",
                    "(absent)", f"{new_props[field].get('type', 'any')} (required)",
                    f"New REQUIRED request field '{fp}' added; existing callers not sending '{field}' will receive HTTP 400/422.",
                    f"Make '{fp}' optional with a safe server-side default value on v1.",
                )
            else:
                record_change(
                    "NON_BREAKING", "INFO", "Request Field" if direction == "request" else "Response Field",
                    endpoint, method, f"{direction}:{fp}",
                    "(absent)", f"{new_props[field].get('type', 'any')} ({'required' if is_req else 'optional'})",
                    f"Additive {'optional ' if not is_req else ''}{direction} field '{fp}' added safely.",
                    "Document new field in changelog; no mandatory update for existing callers.",
                )

        for field in sorted(set(old_props.keys()) & set(new_props.keys())):
            fp = f"{prefix}.{field}" if prefix else field
            if direction == "request" and (field not in old_req) and (field in new_req):
                record_change(
                    "BREAKING", "HIGH", "Request Field", endpoint, method, f"request:{fp}",
                    "optional", "required",
                    f"Request field '{fp}' changed from optional to required; callers omitting '{field}' will fail validation.",
                    f"Provide a default fallback for '{fp}' on v1 until all consumers send it.",
                )
            compare_schemas(old_props[field], new_props[field], endpoint, method, direction, fp)

    old_paths = old_spec.get("paths") or {}
    new_paths = new_spec.get("paths") or {}

    for ep in sorted(set(old_paths.keys()) - set(new_paths.keys())):
        methods = ", ".join(m.upper() for m in old_paths[ep] if m.lower() in HTTP_METHODS)
        record_change(
            "BREAKING", "CRITICAL", "Endpoint", ep, methods or "ALL", ep,
            f"Active ({methods})", "(removed)",
            f"Endpoint '{ep}' was removed; any consumer calling it will immediately fail with HTTP 404.",
            "Keep endpoint online with Deprecation & Sunset headers until traffic reaches zero.",
        )

    for ep in sorted(set(new_paths.keys()) - set(old_paths.keys())):
        methods = ", ".join(m.upper() for m in new_paths[ep] if m.lower() in HTTP_METHODS)
        record_change(
            "NON_BREAKING", "INFO", "Endpoint", ep, methods or "ALL", ep,
            "(absent)", f"Added ({methods})",
            f"New endpoint '{ep}' added; backward-compatible for all existing consumers.",
            "Announce new endpoint in release notes.",
        )

    for ep in sorted(set(old_paths.keys()) & set(new_paths.keys())):
        o_item, n_item = old_paths[ep] or {}, new_paths[ep] or {}
        o_methods = {m.lower() for m in o_item if m.lower() in HTTP_METHODS}
        n_methods = {m.lower() for m in n_item if m.lower() in HTTP_METHODS}

        for m in sorted(o_methods - n_methods):
            record_change(
                "BREAKING", "CRITICAL", "Method", ep, m.upper(), f"{m.upper()} {ep}",
                m.upper(), "(removed)",
                f"HTTP {m.upper()} removed from '{ep}'; callers will receive HTTP 405.",
                f"Restore {m.upper()} as deprecated before sunsetting.",
            )
        for m in sorted(n_methods - o_methods):
            record_change(
                "NON_BREAKING", "INFO", "Method", ep, m.upper(), f"{m.upper()} {ep}",
                "(absent)", m.upper(),
                f"HTTP {m.upper()} added on '{ep}' (backward-compatible).",
                "No client change needed.",
            )

        for m in sorted(o_methods & n_methods):
            o_op, n_op = o_item[m] or {}, n_item[m] or {}
            mu = m.upper()

            o_params = {(p.get("name"), p.get("in")): dereference(p, old_spec) for p in (o_op.get("parameters") or []) if isinstance(p, dict)}
            n_params = {(p.get("name"), p.get("in")): dereference(p, new_spec) for p in (n_op.get("parameters") or []) if isinstance(p, dict)}

            for pk in sorted(set(n_params.keys()) - set(o_params.keys())):
                pname, pin = pk
                req = bool(n_params[pk].get("required", False))
                record_change(
                    "POTENTIAL_BREAKING" if req else "NON_BREAKING",
                    "HIGH" if req else "INFO",
                    "Parameter", ep, mu, f"param:{pin}:{pname}", "(absent)",
                    f"{'required' if req else 'optional'} {(n_params[pk].get('schema') or {}).get('type', 'string')}",
                    f"New {'REQUIRED' if req else 'optional'} {pin} parameter '{pname}' added.",
                    f"Make '{pname}' optional with a server default." if req else "No action required.",
                )

            for pk in sorted(set(o_params.keys()) & set(n_params.keys())):
                pname, pin = pk
                ot = (o_params[pk].get("schema") or {}).get("type", "string")
                nt = (n_params[pk].get("schema") or {}).get("type", "string")
                if ot != nt:
                    record_change(
                        "BREAKING", "CRITICAL", "Data Type", ep, mu, f"param:{pin}:{pname}",
                        str(ot), str(nt),
                        f"Parameter '{pname}' ({pin}) changed type from '{ot}' to '{nt}', breaking clients passing non-{nt} IDs (e.g. 'CUST-1001').",
                        f"Support both '{ot}' and '{nt}' formats via adapter parsing or version the route as /api/v2/.",
                    )
                if not o_params[pk].get("required") and n_params[pk].get("required"):
                    record_change(
                        "BREAKING", "HIGH", "Parameter", ep, mu, f"param:{pin}:{pname}",
                        "optional", "required",
                        f"Parameter '{pname}' ({pin}) became required.",
                        f"Provide a default value for '{pname}' on v1.",
                    )

            compare_schemas(_extract_json_schema(o_op.get("requestBody"), old_spec), _extract_json_schema(n_op.get("requestBody"), new_spec), ep, mu, "request")
            o_resps, n_resps = o_op.get("responses") or {}, n_op.get("responses") or {}
            for code in sorted(set(o_resps.keys()) & set(n_resps.keys())):
                compare_schemas(_extract_json_schema(o_resps[code], old_spec), _extract_json_schema(n_resps[code], new_spec), ep, mu, "response")

    # Compute per-consumer blast radius matrix
    consumer_rows: List[ConsumerImpactRow] = []
    for cname, eps in registry.items():
        ep_set = set(eps)
        rel_changes = [c for c in changes if c.endpoint in ep_set]
        b_hits = sum(1 for c in rel_changes if c.classification == "BREAKING")
        w_hits = sum(1 for c in rel_changes if c.classification == "POTENTIAL_BREAKING")
        imp_eps = sorted({c.endpoint for c in rel_changes if c.classification != "NON_BREAKING"})
        actions = list(dict.fromkeys(f"{c.field_path}: {c.suggested_fix}" for c in rel_changes if c.classification != "NON_BREAKING"))[:4]
        status = "BLOCKED" if b_hits > 0 else ("REVIEW" if w_hits > 0 else "SAFE")
        consumer_rows.append(
            ConsumerImpactRow(
                consumer_name=cname,
                status=status,
                breaking_hits=b_hits,
                warning_hits=w_hits,
                impacted_endpoints=imp_eps,
                required_actions=actions or ["No breaking changes on subscribed endpoints."],
            )
        )

    b_cnt = sum(1 for c in changes if c.classification == "BREAKING")
    p_cnt = sum(1 for c in changes if c.classification == "POTENTIAL_BREAKING")
    nb_cnt = sum(1 for c in changes if c.classification == "NON_BREAKING")

    release_status = "BLOCK_RELEASE" if b_cnt > 0 else ("CAUTION_REVIEW" if p_cnt > 0 else "COMPATIBLE")
    compat_score = round(max(0.0, 100.0 - b_cnt * 12.0 - p_cnt * 5.0), 1)

    o_info, n_info = old_spec.get("info") or {}, new_spec.get("info") or {}
    report = CompatibilityReport(
        api_name=str(n_info.get("title") or o_info.get("title") or "API Service"),
        checked_at=datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        old_version=str(o_info.get("version", "1.0.0")),
        new_version=str(n_info.get("version", "2.0.0")),
        release_status=release_status,
        compatibility_score_pct=compat_score,
        breaking_count=b_cnt,
        potential_breaking_count=p_cnt,
        non_breaking_count=nb_cnt,
        total_changes=len(changes),
        changes=changes,
        consumer_impacts=consumer_rows,
    )
    ai_txt, ai_eng = generate_plain_english_explanation(report, use_ollama=use_ollama)
    report.ai_explanation = ai_txt
    report.ai_engine = ai_eng
    return report


# ==============================================================================
# Plain-English AI Explanation & Suggested Fixes (Ollama Qwen3 + Fallback)
# ==============================================================================
def generate_plain_english_explanation(report: CompatibilityReport, use_ollama: bool = False) -> Tuple[str, str]:
    change_list = "\n".join(
        f"- [{c.classification}] {c.method} {c.endpoint} :: {c.field_path} ({c.old_spec_value} -> {c.new_spec_value}) | Consumers: {', '.join(c.affected_consumers) or 'Unmapped'}"
        for c in report.changes
    )
    if use_ollama:
        prompt = (
            "You are a Staff API Architect explaining OpenAPI compatibility findings in plain English.\n"
            f"API: {report.api_name} ({report.old_version} -> {report.new_version}) | Verdict: {report.release_status}\n"
            f"VERIFIED CHANGES:\n{change_list or 'None'}\n\n"
            "Write a concise 3-part plain-English report:\n"
            "1. Release Verdict & Compatibility Risk\n"
            "2. Which API Consumers Will Break & Why\n"
            "3. Concrete Backward-Compatible Fixes Before Deployment\n"
            "Cite ONLY verified changes and consumers listed above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Be clear, concise, and grounded strictly in the verified API diff."},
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

    blocked = [c for c in report.consumer_impacts if c.status == "BLOCKED"]
    lines = [
        f"### 1. Release Verdict — `{report.release_status}` (Compatibility Score: `{report.compatibility_score_pct}%`)",
        f"- **Spec Transition:** `{report.api_name}` (`v{report.old_version}` → `v{report.new_version}`)",
        f"- **Summary:** Detected **{report.breaking_count} Breaking**, **{report.potential_breaking_count} Potential Breaking**, and **{report.non_breaking_count} Non-Breaking** changes across **{len(blocked)} blocked API consumers**.",
        "",
        "### 2. Affected API Consumers & Plain-English Risk",
    ]
    if blocked:
        for row in blocked:
            lines.append(f"- **`{row.consumer_name}` (`BLOCKED` — {row.breaking_hits} breaking hits):** Impacted endpoints `{', '.join(row.impacted_endpoints)}`.")
    else:
        lines.append("- All registered API consumers remain backward-compatible with this release.")

    lines.append("\n### 3. Suggested Backward-Compatible Fixes")
    seen_fixes: List[str] = []
    for c in report.changes:
        if c.classification != "NON_BREAKING" and c.suggested_fix not in seen_fixes:
            seen_fixes.append(c.suggested_fix)
    if seen_fixes:
        for idx, fx in enumerate(seen_fixes[:5], start=1):
            lines.append(f"{idx}. {fx}")
    else:
        lines.append("1. Safe to deploy; publish updated OpenAPI docs to developer portal.")

    return "\n".join(lines), "Deterministic Plain-English Compatibility Engine (Ollama offline/disabled)"


# ==============================================================================
# Export Formatters (HTML, JSON, Markdown, Excel)
# ==============================================================================
def build_json_report(report: CompatibilityReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_markdown_report(report: CompatibilityReport) -> str:
    lines = [
        f"# API Compatibility Report — {report.api_name}",
        f"- **Version:** `{report.old_version}` → `{report.new_version}` | **Status:** `{report.release_status}` | **Score:** `{report.compatibility_score_pct}%`",
        f"- **Counts:** `{report.breaking_count}` Breaking · `{report.potential_breaking_count}` Potential Breaking · `{report.non_breaking_count}` Non-Breaking",
        "",
        "## Consumer Impact Matrix",
        "| Consumer | Status | Breaking Hits | Impacted Endpoints |",
        "|---|---|---:|---|",
    ]
    for ci in report.consumer_impacts:
        lines.append(f"| {ci.consumer_name} | `{ci.status}` | {ci.breaking_hits} | {', '.join(ci.impacted_endpoints) or 'None'} |")
    lines.extend(["", "## Detected API Changes", "| ID | Classification | Endpoint | Field | Diff | Suggested Fix |", "|---|---|---|---|---|---|"])
    for c in report.changes:
        lines.append(f"| {c.change_id} | `{c.classification}` | `{c.method} {c.endpoint}` | `{c.field_path}` | `{c.old_spec_value} -> {c.new_spec_value}` | {c.suggested_fix} |")
    lines.extend(["", "## Plain-English Explanation", report.ai_explanation])
    return "\n".join(lines) + "\n"


def build_html_report(report: CompatibilityReport) -> str:
    badge = {"BREAKING": "#dc2626", "POTENTIAL_BREAKING": "#d97706", "NON_BREAKING": "#16a34a"}
    rows = "".join(
        f"<tr><td><code>{html_lib.escape(c.change_id)}</code></td>"
        f"<td><span style='background:{badge.get(c.classification, '#475569')};color:#fff;padding:2px 8px;border-radius:4px;font-size:12px;font-weight:600'>{html_lib.escape(c.classification)}</span></td>"
        f"<td><code>{html_lib.escape(c.method)} {html_lib.escape(c.endpoint)}</code></td>"
        f"<td><code>{html_lib.escape(c.field_path)}</code></td>"
        f"<td><code>{html_lib.escape(c.old_spec_value)}</code> &rarr; <code>{html_lib.escape(c.new_spec_value)}</code></td>"
        f"<td>{html_lib.escape(', '.join(c.affected_consumers) or 'None')}</td>"
        f"<td>{html_lib.escape(c.plain_english_impact)}<br/><small style='color:#0f766e'><strong>Fix:</strong> {html_lib.escape(c.suggested_fix)}</small></td></tr>"
        for c in report.changes
    )
    cons_rows = "".join(
        f"<tr><td><strong>{html_lib.escape(ci.consumer_name)}</strong></td><td><strong>{html_lib.escape(ci.status)}</strong></td>"
        f"<td>{ci.breaking_hits}</td><td>{html_lib.escape(', '.join(ci.impacted_endpoints) or 'None')}</td></tr>"
        for ci in report.consumer_impacts
    )
    ai_html = html_lib.escape(report.ai_explanation).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>API Compatibility Report — {html_lib.escape(report.api_name)}</title>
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
    <h1 style="margin:0 0 6px;">API Compatibility &amp; Consumer Impact Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.api_name)}</strong> &middot; <code>v{html_lib.escape(report.old_version)}</code> &rarr; <code>v{html_lib.escape(report.new_version)}</code> &middot;
      Verdict: <strong>{html_lib.escape(report.release_status)}</strong> &middot; Score: <strong>{report.compatibility_score_pct}%</strong>
    </p>
  </div>
  <div class="card"><h2>Downstream Consumer Impact Matrix</h2><table><thead><tr><th>Consumer Application</th><th>Status</th><th>Breaking Hits</th><th>Impacted Endpoints</th></tr></thead><tbody>{cons_rows}</tbody></table></div>
  <div class="card"><h2>Contract Changes &amp; Suggested Fixes</h2><table><thead><tr><th>ID</th><th>Classification</th><th>Endpoint</th><th>Field</th><th>Diff</th><th>Affected Consumers</th><th>Impact &amp; Fix</th></tr></thead><tbody>{rows}</tbody></table></div>
  <div class="card"><h2>Plain-English Engineering Explanation</h2><div style="line-height:1.6;">{ai_html}</div></div>
</body>
</html>"""


def build_excel_report(report: CompatibilityReport) -> bytes:
    buf = io.BytesIO()
    sum_df = pd.DataFrame(
        [
            {"Metric": "API Name", "Value": report.api_name},
            {"Metric": "Version Transition", "Value": f"{report.old_version} -> {report.new_version}"},
            {"Metric": "Release Status", "Value": report.release_status},
            {"Metric": "Compatibility Score (%)", "Value": report.compatibility_score_pct},
            {"Metric": "Breaking Changes", "Value": report.breaking_count},
            {"Metric": "Potential Breaking Changes", "Value": report.potential_breaking_count},
            {"Metric": "Non-Breaking Changes", "Value": report.non_breaking_count},
            {"Metric": "AI Explanation Engine", "Value": report.ai_engine},
        ]
    )
    chg_df = pd.DataFrame([c.model_dump() for c in report.changes])
    cons_df = pd.DataFrame([c.model_dump() for c in report.consumer_impacts])
    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        sum_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        cons_df.to_excel(writer, sheet_name="Consumer_Impact", index=False)
        chg_df.to_excel(writer, sheet_name="API_Changes", index=False)
    return buf.getvalue()


# ==============================================================================
# FastAPI CI/CD Compatibility Gate (`uvicorn app:fastapi_app --port 8000`)
# ==============================================================================
def create_fastapi_app() -> FastAPI:
    api = FastAPI(title="Day 85 — API Contract Compatibility Service", version="1.0.0")

    @api.get("/health")
    def health() -> Dict[str, Any]:
        return {"status": "ok", "ollama_model": MODEL_NAME}

    @api.post("/api/v1/compatibility/check", response_model=CompatibilityReport)
    def check_compatibility(payload: CompatibilityCheckPayload) -> CompatibilityReport:
        try:
            old_s = parse_openapi(payload.old_spec)
            new_s = parse_openapi(payload.new_spec)
        except ValueError as exc:
            raise HTTPException(status_code=400, detail=str(exc)) from exc
        rep = analyze_api_compatibility(old_s, new_s, use_ollama=payload.use_ollama)
        save_check_history(rep)
        return rep

    return api


fastapi_app = create_fastapi_app()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 85 — AI-Powered API Contract Change Detector",
        page_icon="🛡️",
        layout="wide",
    )
    init_db()

    st.title("🛡️ AI-Powered API Contract Change Detector")
    st.caption(
        "Day 85 · Compare OpenAPI JSON/YAML versions, catch breaking data-type changes (`customer_id: string → integer`) "
        "and required-field shifts, map downstream consumer impact, and generate plain-English fixes with Ollama Qwen3."
    )

    with st.sidebar:
        st.header("⚙️ Compatibility Controls")
        mode = st.radio(
            "OpenAPI Input Mode",
            ["Built-In Customer & Order ERP Demo (v1.0.0 → v1.2.0)", "Upload Old & New OpenAPI (JSON/YAML)", "Paste OpenAPI Specs"],
            key="api85_mode",
        )
        use_ollama = st.toggle(
            f"Generate Explanation with Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 when available; falls back to the grounded Plain-English Compatibility Engine if offline.",
            key="api85_ollama",
        )
        st.info("FastAPI CI/CD Gate:\n`uvicorn app:fastapi_app --port 8000`")

    old_text, new_text = DEMO_OPENAPI_V1_YAML, DEMO_OPENAPI_V2_YAML
    if mode.startswith("Upload"):
        u1, u2 = st.columns(2)
        with u1:
            fo = st.file_uploader("Upload OLD OpenAPI Spec", type=["json", "yaml", "yml"], key="old85_up")
        with u2:
            fn = st.file_uploader("Upload NEW OpenAPI Spec", type=["json", "yaml", "yml"], key="new85_up")
        if fo and fn:
            old_text = fo.getvalue().decode("utf-8", errors="replace")
            new_text = fn.getvalue().decode("utf-8", errors="replace")
        else:
            st.warning("Upload both OLD and NEW OpenAPI files (using built-in demo until both are uploaded).")
    elif mode.startswith("Paste"):
        p1, p2 = st.columns(2)
        with p1:
            old_text = st.text_area("OLD OpenAPI Spec (JSON/YAML)", value=old_text, height=260, key="old85_paste")
        with p2:
            new_text = st.text_area("NEW OpenAPI Spec (JSON/YAML)", value=new_text, height=260, key="new85_paste")

    if "compat_report" not in st.session_state:
        st.session_state["compat_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📥 1. OpenAPI Specs & Run",
            "🚨 2. Breaking Changes & Consumers",
            "🤖 3. Plain-English AI Fixes",
            "📦 4. Compatibility Reports & History",
        ]
    )

    with tab1:
        if st.button("🚀 Check API Compatibility & Consumer Impact", type="primary", key="run85_btn"):
            try:
                old_s = parse_openapi(old_text)
                new_s = parse_openapi(new_text)
                rep = analyze_api_compatibility(old_s, new_s, use_ollama=use_ollama)
                save_check_history(rep)
                st.session_state["compat_report"] = rep
                if rep.release_status == "COMPATIBLE":
                    st.success("COMPATIBLE — Zero breaking changes detected!")
                else:
                    st.error(f"{rep.release_status} — {rep.breaking_count} breaking change(s) impacting downstream consumers!")
            except ValueError as exc:
                st.error(f"OpenAPI Parse Error: {exc}")

        c1, c2 = st.columns(2)
        with c1:
            st.subheader("OLD OpenAPI Specification")
            st.code(old_text, language="yaml")
        with c2:
            st.subheader("NEW OpenAPI Specification")
            st.code(new_text, language="yaml")

    with tab2:
        rep: Optional[CompatibilityReport] = st.session_state["compat_report"]
        if rep is None:
            st.info("Click **Check API Compatibility & Consumer Impact** in Tab 1 first.")
        else:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("🚦 Release Gate", rep.release_status)
            k2.metric("Compatibility Score", f"{rep.compatibility_score_pct}%")
            k3.metric("🔴 Breaking", rep.breaking_count)
            k4.metric("🟠 Potential Breaking", rep.potential_breaking_count)
            k5.metric("🟢 Non-Breaking", rep.non_breaking_count)

            st.subheader("👥 Downstream Consumer Blast Radius")
            cons_df = pd.DataFrame([c.model_dump() for c in rep.consumer_impacts])
            st.dataframe(cons_df[["consumer_name", "status", "breaking_hits", "warning_hits", "impacted_endpoints"]], use_container_width=True)

            st.subheader("🔍 Detected Endpoint, Required-Field & Data-Type Changes")
            chg_df = pd.DataFrame([c.model_dump() for c in rep.changes])
            st.dataframe(
                chg_df[["change_id", "classification", "severity", "category", "method", "endpoint", "field_path", "old_spec_value", "new_spec_value", "affected_consumers", "suggested_fix"]],
                use_container_width=True,
                height=340,
            )

            fig = px.bar(
                cons_df,
                x="consumer_name",
                y="breaking_hits",
                color="status",
                color_discrete_map={"BLOCKED": "#dc2626", "REVIEW": "#d97706", "SAFE": "#16a34a"},
                title="Breaking Contract Hits by Downstream Consumer Application",
            )
            fig.update_layout(height=340)
            st.plotly_chart(fig, use_container_width=True, key="chart_consumer_blast")

    with tab3:
        rep = st.session_state["compat_report"]
        if rep is None:
            st.info("Run compatibility check in Tab 1 first.")
        else:
            st.subheader("🤖 Plain-English Impact Explanation & Suggested Fixes")
            st.caption(f"Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_explanation)

    with tab4:
        rep = st.session_state["compat_report"]
        if rep is None:
            st.info("Run compatibility check in Tab 1 to export reports.")
        else:
            html_rep = build_html_report(rep)
            json_rep = build_json_report(rep)
            md_rep = build_markdown_report(rep)
            xlsx_rep = build_excel_report(rep)

            st.subheader("📦 Export API Compatibility Reports")
            b1, b2, b3, b4 = st.columns(4)
            b1.download_button("⬇️ HTML Report (.html)", data=html_rep.encode("utf-8"), file_name="api_compatibility_report.html", mime="text/html", key="dl85_html")
            b2.download_button("⬇️ JSON Report (.json)", data=json_rep.encode("utf-8"), file_name="api_compatibility_report.json", mime="application/json", key="dl85_json")
            b3.download_button("⬇️ Markdown (.md)", data=md_rep.encode("utf-8"), file_name="api_compatibility_report.md", mime="text/markdown", key="dl85_md")
            b4.download_button("⬇️ Excel (.xlsx)", data=xlsx_rep, file_name="api_compatibility_report.xlsx", mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", key="dl85_xlsx")

        st.divider()
        st.subheader("🗂️ Compatibility Check History (SQLite)")
        hist = fetch_check_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No compatibility checks logged yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an end-to-end verification suite covering YAML & JSON OpenAPI specs, consumer blast-radius mapping, FastAPI `TestClient`, and multi-format exports:

| Verification Check | Verified Result |
|---|---|
| **Spec Comparison (`v1.0.0 → v1.2.0`)** | `15` total changes (`11` Breaking · `0` Potential Breaking · `4` Non-Breaking) → **`BLOCK_RELEASE`** |
| `customer_id: string → integer` Detection | Flagged `BREAKING` (`CRITICAL`) across path param, request body, and `$ref` response schemas (`CustomerProfile`, `OrderResponse`) |
| Required-Field & Endpoint Catches | `tax_id: optional → required`, added required `warehouse_code`, removed `/legacy-notes`, removed `legacy_discount_flag`, added non-breaking `/tracking` & optional fields |
| Consumer Impact Matrix | `Customer Web Portal` (`BLOCKED`, `8` hits) · `Warehouse Mobile App` (`BLOCKED`, `6` hits) · `ERP Billing Service` (`BLOCKED`, `8` hits) · `Legacy CRM Sync` (`BLOCKED`, `1` hit) |
| FastAPI CI/CD Service | `GET /health` → `200 OK`; `POST /api/v1/compatibility/check` → `200 OK` |
| Exports Verified | HTML (`15,140` bytes), JSON (`16,094` bytes), Markdown (`5,497` bytes), 3-sheet Excel (`9,052` bytes: `Executive_Summary`, `Consumer_Impact`, `API_Changes`) |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c5fd98c4-461c-45e5-9a37-09af97db97dc" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/16d7af71-2c43-443d-ae88-26ecbc2501fc" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7f3f5d6a-ce7d-4a1f-b050-da4977bc600e" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7b6561f1-0c17-42de-9142-da4c9d9e7b03" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3e6eb8b7-63db-486b-8ca3-d2bb3f2cc03c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/775723db-2547-4554-9213-a209e8e76b7a" />

