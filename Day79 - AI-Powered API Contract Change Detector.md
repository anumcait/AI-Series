# 🚀 Day 79 — AI-Powered API Contract Change Detector

**Phase:** AI Engineering · API Governance · Automated Contract Validation  
**Project Folder:** `Practice-Lab/Day-79/`  
**Tech Stack:** Python, OpenAPI / Swagger (JSON & YAML), PyYAML, DeepDiff (with Native Structural Tree Diff fallback), FastAPI, Ollama (`Qwen3`), Streamlit, Pydantic, Plotly, OpenPyXL, SQLite3

---

## 🎯 Project Overview

When a backend team updates an API—renaming or removing a response field, changing a parameter from optional to required, narrowing an enum, or deleting an endpoint—frontends, mobile apps, and downstream microservices can break silently in production.

This project builds an **AI-Powered API Contract Change Detector** that compares two versions of an OpenAPI/Swagger specification (JSON or YAML) *before deployment*. It recursively dereferences `#/components/schemas/...` `$ref` pointers, compares endpoints, HTTP methods, parameters, request bodies, response schemas, status codes, and enum constraints, classifies **Breaking vs. Potentially Breaking vs. Non-Breaking** changes, flags **Semantic Versioning mismatches** with an automated CI/CD deployment gate (`BLOCK_DEPLOY` / `REVIEW_REQUIRED` / `SAFE_TO_DEPLOY`), explains consumer failure scenarios and backward-compatible migration strategies via local **Ollama (`qwen3:4b`)** (with a grounded deterministic engineer fallback), exposes an optional **FastAPI (`POST /api/v1/compare`)** CI/CD service, and generates standalone **HTML, JSON, and Excel** comparison reports.

---

## 🏗️ End-to-End Architecture

```text
    Old API Specification                    New API Specification
     (OpenAPI JSON / YAML)                    (OpenAPI JSON / YAML)
               \                                       /
                +------------------+------------------+
                                   |
                                   v
                   JSON / YAML Parser + $ref Resolver
                  (Recursive Component Dereferencing)
                                   |
          +------------------------+------------------------+
          |                                                 |
          v                                                 v
  Semantic API Contract Diff Engine               Structural Diff Engine
  - Endpoints & HTTP Methods                     (DeepDiff / Native Tree Diff)
  - Parameters (Required / Type / Enum)                     |
  - Request Body Schemas (Recursive)                        |
  - Response Schemas & Status Codes                         |
          |                                                 |
          v                                                 |
  Compatibility Classifier & SemVer Gate                    |
  (BREAKING / POTENTIALLY_BREAKING / NON_BREAKING)          |
          |                                                 |
          +------------------------+------------------------+
                                   |
                                   v
                Local Ollama (Qwen3) AI Explanation
          (Consumer Failure Scenarios + Migration Playbook)
                                   |
                                   v
        Streamlit Dashboard · FastAPI CI/CD Endpoint · HTML / JSON / Excel Reports
```

---

## 🧠 Compatibility Rules Matrix (Request vs. Response Asymmetry)

| Contract Change | Classification | CI/CD Impact | Why It Matters |
|---|---|---|---|
| New endpoint or HTTP method added | `NON_BREAKING` | Safe | Existing callers do not depend on the new path. |
| Existing endpoint or HTTP method removed | `BREAKING` | Block Deploy | Callers immediately receive `HTTP 404` or `HTTP 405`. |
| New required parameter added (no default) | `POTENTIALLY_BREAKING` | Review / Block | Existing callers omitting it receive `HTTP 400/422`. |
| Optional query param or optional response field added | `NON_BREAKING` | Safe | Tolerant JSON clients safely ignore extra optional fields. |
| Optional parameter/request field changed to required | `BREAKING` | Block Deploy | Clients omitting the formerly optional field break immediately. |
| Request field type narrowed (`number` → `integer`) or enum value removed | `BREAKING` | Block Deploy | Previously valid client payloads fail validation. |
| Response field removed or type changed (`number` → `string`) | `BREAKING` | Block Deploy | Frontend parsers, charts, and typed SDKs break on deserialization. |
| Response enum value added (`ON_HOLD` added to `status`) | `POTENTIALLY_BREAKING` | Review | Strict client switch/enum deserializers can crash on unknown variants. |
| Endpoint marked `deprecated: true` | `NON_BREAKING` | Safe (Warning) | Signals planned sunset without breaking live traffic today. |

---

## ✨ Key Features Implemented

1. **JSON & YAML OpenAPI Ingestion + Built-In ERP Release Demo**: Upload old & new `.json`/`.yaml`/`.yml` files, paste specs directly, or inspect the built-in Manufacturing ERP Procurement & Inventory API (`v1.0.0` → `v1.1.0`) containing `21` realistic contract changes.
2. **Recursive `$ref` Schema Dereferencing**: Automatically resolves `#/components/schemas/...` pointers with cycle protection so shared model mutations (e.g., `PurchaseOrder` used by both `GET` and `POST`) are detected on every affected endpoint.
3. **Full Contract Surface Diffing**: Audits endpoints, HTTP methods, deprecations, query/path/header parameters, request bodies, response schemas per status code, requiredness transitions, data types, and asymmetric request/response enums.
4. **SemVer Mismatch & CI/CD Deployment Gate**: Automatically detects when a minor version bump (`1.0.0` → `1.1.0`) hides breaking changes, recommending a `MAJOR` bump and setting `deployment_gate = BLOCK_DEPLOY`.
5. **Dual Structural + Semantic Inspection**: Combines human-actionable contract classifications with `DeepDiff` (or the built-in DeepDiff-compatible structural tree diff when `deepdiff` is not installed).
6. **Grounded AI Impact & Migration Guide**: Uses local **Ollama (`qwen3:4b`)** (or deterministic grounded engineer fallback) strictly to explain verified diffs and propose Expand-and-Contract migration steps—never inventing phantom changes.
7. **Standalone HTML, JSON & Excel Reports + FastAPI CI/CD Service**: Exports badge-styled HTML reports (with live Streamlit preview), machine-readable JSON diffs, 2-sheet Excel workbooks, SQLite audit history, and an executable FastAPI service (`POST /api/v1/compare`).

---

## 📁 Project Files

### 1. `Practice-Lab/Day-79/requirements.txt`

```text
streamlit>=1.38.0
pyyaml>=6.0.1
deepdiff>=7.0.0
fastapi>=0.111.0
uvicorn>=0.30.0
pydantic>=2.7.0
pandas>=2.2.0
plotly>=5.22.0
requests>=2.31.0
openpyxl>=3.1.2
```

### 2. `Practice-Lab/Day-79/app.py`

```python
"""
Day 79 — AI-Powered API Contract Change Detector
Compares two OpenAPI / Swagger specifications (JSON or YAML), resolves $ref
components, detects added/removed/modified endpoints, HTTP methods, parameters,
request bodies, and response schemas, classifies Breaking vs. Potentially
Breaking vs. Non-Breaking changes, explains migration impact with local Ollama
(Qwen3) + grounded fallback, exports HTML/JSON/Excel reports, and exposes an
optional FastAPI endpoint (`uvicorn app:fastapi_app --reload`) for CI/CD gates.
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

try:
    from deepdiff import DeepDiff  # type: ignore

    DEEPDIFF_AVAILABLE = True
except ImportError:
    DeepDiff = None
    DEEPDIFF_AVAILABLE = False

# ==============================================================================
# Configuration
# ==============================================================================
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = "api_contract_audit.db"

HTTP_METHODS = {"get", "post", "put", "patch", "delete", "options", "head", "trace"}

# ==============================================================================
# Pydantic Models
# ==============================================================================
class ContractChange(BaseModel):
    change_id: str
    category: str  # Endpoint, Method, Parameter, Request Schema, Response Schema, Status Code, Deprecation
    endpoint: str
    method: str
    location: str
    field_path: str
    change_type: str
    classification: str  # BREAKING, POTENTIALLY_BREAKING, NON_BREAKING
    severity: str  # CRITICAL, HIGH, MEDIUM, LOW, INFO
    old_value: str = ""
    new_value: str = ""
    impact_summary: str
    migration_advice: str


class ComparisonReport(BaseModel):
    old_title: str
    old_version: str
    new_title: str
    new_version: str
    recommended_semver_bump: str  # MAJOR, MINOR, PATCH
    deployment_gate: str  # BLOCK_DEPLOY, REVIEW_REQUIRED, SAFE_TO_DEPLOY
    breaking_count: int
    potentially_breaking_count: int
    non_breaking_count: int
    total_changes: int
    changes: List[ContractChange] = Field(default_factory=list)
    structural_diff_summary: Dict[str, Any] = Field(default_factory=dict)
    ai_explanation: str = ""
    ai_engine: str = ""


class FastAPICompareRequest(BaseModel):
    old_spec_text: str
    new_spec_text: str
    use_ollama: bool = False


# ==============================================================================
# Built-In Realistic Manufacturing ERP OpenAPI 3.0 Demo Specifications (v1 -> v2)
# ==============================================================================
ERP_OPENAPI_V1_YAML = """openapi: 3.0.3
info:
  title: Manufacturing ERP Procurement & Inventory API
  version: "1.0.0"
  description: Core ERP APIs consumed by the Plant Portal frontend and Warehouse Mobile App.
paths:
  /api/v1/purchase-orders:
    get:
      summary: List purchase orders
      parameters:
        - name: status
          in: query
          required: false
          schema:
            type: string
            enum: [DRAFT, APPROVED, RELEASED, CLOSED]
        - name: limit
          in: query
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: List of purchase orders
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PurchaseOrder"
    post:
      summary: Create purchase order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreatePORequest"
      responses:
        "201":
          description: Purchase order created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PurchaseOrder"
  /api/v1/purchase-orders/{po_id}/cancel:
    delete:
      summary: Cancel an open purchase order
      parameters:
        - name: po_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "204":
          description: Cancelled
  /api/v1/inventory/{item_code}:
    get:
      summary: Fetch item stock balance
      parameters:
        - name: item_code
          in: path
          required: true
          schema:
            type: string
        - name: warehouse_id
          in: query
          required: false
          schema:
            type: string
      responses:
        "200":
          description: Stock balance
          content:
            application/json:
              schema:
                type: object
                required: [item_code, on_hand_qty, reserved_qty]
                properties:
                  item_code:
                    type: string
                  on_hand_qty:
                    type: number
                  reserved_qty:
                    type: number
  /api/v1/suppliers/{supplier_id}:
    get:
      summary: Get supplier profile
      parameters:
        - name: supplier_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Supplier details
          content:
            application/json:
              schema:
                type: object
                properties:
                  supplier_id:
                    type: string
                  name:
                    type: string
    put:
      summary: Replace supplier profile
      parameters:
        - name: supplier_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Updated supplier
components:
  schemas:
    CreatePORequest:
      type: object
      required: [supplier_id, item_code, quantity]
      properties:
        supplier_id:
          type: string
        item_code:
          type: string
        quantity:
          type: number
        priority:
          type: string
          enum: [NORMAL, HIGH, URGENT]
        notes:
          type: string
    PurchaseOrder:
      type: object
      required: [po_number, supplier_id, total_amount, status]
      properties:
        po_number:
          type: string
        supplier_id:
          type: string
        total_amount:
          type: number
        status:
          type: string
          enum: [DRAFT, APPROVED, RELEASED, CLOSED]
        legacy_erp_ref:
          type: string
"""

ERP_OPENAPI_V2_YAML = """openapi: 3.0.3
info:
  title: Manufacturing ERP Procurement & Inventory API
  version: "1.1.0"
  description: Updated ERP API release with plant scoping, stockout risk endpoint, and schema cleanup.
paths:
  /api/v1/purchase-orders:
    get:
      summary: List purchase orders
      parameters:
        - name: status
          in: query
          required: false
          schema:
            type: string
            enum: [DRAFT, APPROVED, RELEASED, CLOSED]
        - name: plant_code
          in: query
          required: true
          schema:
            type: string
        - name: vendor_name
          in: query
          required: false
          schema:
            type: string
      responses:
        "200":
          description: List of purchase orders
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PurchaseOrder"
    post:
      summary: Create purchase order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreatePORequest"
      responses:
        "201":
          description: Purchase order created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PurchaseOrder"
  /api/v1/inventory/{item_code}:
    get:
      summary: Fetch item stock balance
      deprecated: true
      parameters:
        - name: item_code
          in: path
          required: true
          schema:
            type: string
        - name: warehouse_id
          in: query
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: Stock balance
          content:
            application/json:
              schema:
                type: object
                required: [item_code, on_hand_qty, reserved_qty]
                properties:
                  item_code:
                    type: string
                  on_hand_qty:
                    type: number
                  reserved_qty:
                    type: number
                  available_qty:
                    type: number
  /api/v1/inventory/stockout-risk:
    get:
      summary: Predict 30-day stockout risk
      responses:
        "200":
          description: Stockout risk items
          content:
            application/json:
              schema:
                type: object
                properties:
                  item_code:
                    type: string
                  days_of_cover:
                    type: number
  /api/v1/suppliers/{supplier_id}:
    get:
      summary: Get supplier profile
      parameters:
        - name: supplier_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Supplier details
          content:
            application/json:
              schema:
                type: object
                properties:
                  supplier_id:
                    type: string
                  name:
                    type: string
components:
  schemas:
    CreatePORequest:
      type: object
      required: [supplier_id, item_code, quantity, cost_center_code]
      properties:
        supplier_id:
          type: string
        item_code:
          type: string
        quantity:
          type: integer
        cost_center_code:
          type: string
        priority:
          type: string
          enum: [NORMAL, HIGH]
        notes:
          type: string
    PurchaseOrder:
      type: object
      required: [po_number, supplier_id, total_amount, status]
      properties:
        po_number:
          type: string
        supplier_id:
          type: string
        total_amount:
          type: string
        status:
          type: string
          enum: [DRAFT, APPROVED, RELEASED, CLOSED, ON_HOLD]
        approval_stage:
          type: string
"""


# ==============================================================================
# Database Persistence (SQLite3 Comparison Audit History)
# ==============================================================================
def init_db(db_path: str = DB_PATH) -> None:
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE IF NOT EXISTS contract_comparisons (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            compared_at TEXT NOT NULL,
            api_title TEXT NOT NULL,
            old_version TEXT NOT NULL,
            new_version TEXT NOT NULL,
            recommended_semver TEXT NOT NULL,
            deployment_gate TEXT NOT NULL,
            breaking_count INTEGER NOT NULL,
            potentially_breaking_count INTEGER NOT NULL,
            non_breaking_count INTEGER NOT NULL,
            total_changes INTEGER NOT NULL,
            ai_engine TEXT NOT NULL
        )
        """
    )
    conn.commit()
    conn.close()


def save_comparison_audit(report: ComparisonReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO contract_comparisons (
            compared_at, api_title, old_version, new_version,
            recommended_semver, deployment_gate, breaking_count,
            potentially_breaking_count, non_breaking_count, total_changes, ai_engine
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            report.new_title or report.old_title,
            report.old_version,
            report.new_version,
            report.recommended_semver_bump,
            report.deployment_gate,
            report.breaking_count,
            report.potentially_breaking_count,
            report.non_breaking_count,
            report.total_changes,
            report.ai_engine,
        ),
    )
    conn.commit()
    conn.close()


def fetch_comparison_history(db_path: str = DB_PATH) -> pd.DataFrame:
    init_db(db_path)
    conn = sqlite3.connect(db_path)
    df = pd.read_sql_query("SELECT * FROM contract_comparisons ORDER BY id DESC LIMIT 50", conn)
    conn.close()
    return df


# ==============================================================================
# OpenAPI Parser & $ref Resolver
# ==============================================================================
def parse_openapi_text(raw_text: str) -> Dict[str, Any]:
    """Parse JSON or YAML OpenAPI/Swagger specification into a Python dict."""
    text = (raw_text or "").strip()
    if not text:
        raise ValueError("Specification text is empty.")

    try:
        spec = json.loads(text)
    except json.JSONDecodeError:
        try:
            spec = yaml.safe_load(text)
        except yaml.YAMLError as exc:
            raise ValueError(f"Invalid JSON/YAML syntax: {exc}") from exc

    if not isinstance(spec, dict):
        raise ValueError("OpenAPI specification root must be a JSON/YAML object.")
    if "paths" not in spec:
        raise ValueError("Specification is missing required top-level 'paths' object.")
    return spec


def resolve_ref(ref_str: str, root_spec: Dict[str, Any]) -> Dict[str, Any]:
    """Resolve an internal JSON pointer such as '#/components/schemas/PurchaseOrder'."""
    if not isinstance(ref_str, str) or not ref_str.startswith("#/"):
        return {}
    node: Any = root_spec
    for part in ref_str[2:].split("/"):
        key = part.replace("~1", "/").replace("~0", "~")
        if isinstance(node, dict) and key in node:
            node = node[key]
        else:
            return {}
    return node if isinstance(node, dict) else {}


def dereference_node(
    node: Any,
    root_spec: Dict[str, Any],
    visited: Optional[Set[str]] = None,
) -> Any:
    """Recursively dereference local $ref pointers with cycle protection."""
    if visited is None:
        visited = set()
    if isinstance(node, list):
        return [dereference_node(item, root_spec, set(visited)) for item in node]
    if not isinstance(node, dict):
        return node

    if "$ref" in node and isinstance(node["$ref"], str):
        ref_key = node["$ref"]
        if ref_key in visited:
            return {"type": "object", "_circular_ref": ref_key}
        target = resolve_ref(ref_key, root_spec)
        merged = dict(target)
        for k, v in node.items():
            if k != "$ref":
                merged[k] = v
        return dereference_node(merged, root_spec, visited | {ref_key})

    return {k: dereference_node(v, root_spec, set(visited)) for k, v in node.items()}


def extract_endpoint_inventory(spec: Dict[str, Any]) -> pd.DataFrame:
    """Return a clean summary table of endpoints, methods, params, and deprecated flags."""
    rows = []
    paths = spec.get("paths") or {}
    for path, path_item in sorted(paths.items()):
        if not isinstance(path_item, dict):
            continue
        for method, op in sorted(path_item.items()):
            if method.lower() not in HTTP_METHODS or not isinstance(op, dict):
                continue
            params = op.get("parameters") or []
            req_params = [p.get("name", "") for p in params if isinstance(p, dict) and p.get("required")]
            rows.append(
                {
                    "Endpoint": path,
                    "Method": method.upper(),
                    "Summary": op.get("summary", ""),
                    "Param Count": len(params),
                    "Required Params": ", ".join(req_params) if req_params else "—",
                    "Has Request Body": "Yes" if op.get("requestBody") else "No",
                    "Status Codes": ", ".join(sorted((op.get("responses") or {}).keys())),
                    "Deprecated": "Yes" if op.get("deprecated") else "No",
                }
            )
    return pd.DataFrame(rows)


# ==============================================================================
# Structural Tree Diff (DeepDiff Integration + Native Deterministic Fallback)
# ==============================================================================
def compute_structural_diff(old_spec: Dict[str, Any], new_spec: Dict[str, Any]) -> Dict[str, Any]:
    """Run DeepDiff when installed, else use a built-in recursive structural path diff."""
    if DEEPDIFF_AVAILABLE and DeepDiff is not None:
        dd = DeepDiff(old_spec, new_spec, ignore_order=True)
        raw = json.loads(dd.to_json())
        return {
            "engine": "DeepDiff",
            "keys_changed": list(raw.keys()),
            "details": raw,
        }

    added: List[str] = []
    removed: List[str] = []
    modified: List[Dict[str, Any]] = []

    def _walk(a: Any, b: Any, path: str) -> None:
        if type(a) is not type(b):
            modified.append({"path": path, "old": repr(a), "new": repr(b)})
            return
        if isinstance(a, dict):
            a_keys, b_keys = set(a.keys()), set(b.keys())
            for k in sorted(a_keys - b_keys):
                removed.append(f"{path}.{k}")
            for k in sorted(b_keys - a_keys):
                added.append(f"{path}.{k}")
            for k in sorted(a_keys & b_keys):
                _walk(a[k], b[k], f"{path}.{k}")
        elif isinstance(a, list):
            if a != b:
                modified.append({"path": path, "old": a, "new": b})
        elif a != b:
            modified.append({"path": path, "old": a, "new": b})

    _walk(old_spec, new_spec, "root")
    return {
        "engine": "Native Structural Tree Diff (DeepDiff compatible)",
        "added_paths_count": len(added),
        "removed_paths_count": len(removed),
        "modified_paths_count": len(modified),
        "added_paths": added[:40],
        "removed_paths": removed[:40],
        "modified_paths": modified[:40],
    }


# ==============================================================================
# Core Semantic API Contract Comparison Engine
# ==============================================================================
def _get_json_schema(content_container: Optional[Dict[str, Any]], root_spec: Dict[str, Any]) -> Optional[Dict[str, Any]]:
    if not isinstance(content_container, dict):
        return None
    content = content_container.get("content") or {}
    if not isinstance(content, dict):
        return None
    media = content.get("application/json") or next(iter(content.values()), None)
    if not isinstance(media, dict) or "schema" not in media:
        return None
    resolved = dereference_node(media["schema"], root_spec)
    return resolved if isinstance(resolved, dict) else None


def _compare_schema_objects(
    old_schema: Optional[Dict[str, Any]],
    new_schema: Optional[Dict[str, Any]],
    endpoint: str,
    method: str,
    direction: str,  # "request" or "response"
    location_label: str,
    prefix: str,
    add_change_fn: Any,
) -> None:
    """Recursively compare JSON Schema objects for request vs. response contracts."""
    if not old_schema and not new_schema:
        return
    if old_schema and not new_schema:
        cls = "BREAKING" if direction == "response" else "POTENTIALLY_BREAKING"
        add_change_fn(
            category="Response Schema" if direction == "response" else "Request Schema",
            endpoint=endpoint,
            method=method,
            location=location_label,
            field_path=prefix or "$root",
            change_type=f"{direction}_schema_removed",
            classification=cls,
            severity="CRITICAL" if cls == "BREAKING" else "MEDIUM",
            old_value=str(old_schema.get("type", "object")),
            new_value="(removed)",
            impact_summary=f"Entire {direction} schema was removed at {location_label}.",
            migration_advice="Keep schema backward-compatible or bump major API version.",
        )
        return
    if not old_schema and new_schema:
        cls = "POTENTIALLY_BREAKING" if direction == "request" else "NON_BREAKING"
        add_change_fn(
            category="Response Schema" if direction == "response" else "Request Schema",
            endpoint=endpoint,
            method=method,
            location=location_label,
            field_path=prefix or "$root",
            change_type=f"{direction}_schema_added",
            classification=cls,
            severity="MEDIUM" if cls == "POTENTIALLY_BREAKING" else "INFO",
            old_value="(none)",
            new_value=str(new_schema.get("type", "object")),
            impact_summary=f"New {direction} schema added at {location_label}.",
            migration_advice="Make new request bodies optional with safe defaults if existing clients omit them.",
        )
        return

    assert old_schema is not None and new_schema is not None
    old_type = old_schema.get("type", "object" if "properties" in old_schema else "any")
    new_type = new_schema.get("type", "object" if "properties" in new_schema else "any")
    cat = "Response Schema" if direction == "response" else "Request Schema"

    # Type change check
    if old_type != new_type:
        # Narrowing number -> integer on request is breaking; widening integer -> number on request is non-breaking
        if direction == "request" and old_type == "integer" and new_type == "number":
            cls, sev = "NON_BREAKING", "INFO"
            impact = f"Request field '{prefix or '$root'}' widened from integer to number (backward-compatible)."
            advice = "No client change required."
        else:
            cls, sev = "BREAKING", "CRITICAL"
            impact = (
                f"{direction.title()} field '{prefix or '$root'}' changed type from '{old_type}' to '{new_type}', "
                "which breaks client serializers/parsers and strict type checks."
            )
            advice = (
                f"Introduce a new versioned field instead of mutating '{prefix or '$root'}' type in place, "
                "or release under a new major API version (/api/v2)."
            )
        add_change_fn(
            category=cat,
            endpoint=endpoint,
            method=method,
            location=location_label,
            field_path=prefix or "$root",
            change_type=f"{direction}_field_type_changed",
            classification=cls,
            severity=sev,
            old_value=str(old_type),
            new_value=str(new_type),
            impact_summary=impact,
            migration_advice=advice,
        )

    # Enum comparison (asymmetric for request vs. response!)
    old_enum = old_schema.get("enum")
    new_enum = new_schema.get("enum")
    if isinstance(old_enum, list) or isinstance(new_enum, list):
        old_set = set(map(str, old_enum or []))
        new_set = set(map(str, new_enum or []))
        removed_vals = sorted(old_set - new_set)
        added_vals = sorted(new_set - old_set)

        if removed_vals:
            cls = "BREAKING" if direction == "request" else "NON_BREAKING"
            add_change_fn(
                category=cat,
                endpoint=endpoint,
                method=method,
                location=location_label,
                field_path=prefix or "$root",
                change_type=f"{direction}_enum_values_removed",
                classification=cls,
                severity="HIGH" if cls == "BREAKING" else "LOW",
                old_value=", ".join(sorted(old_set)),
                new_value=", ".join(sorted(new_set)),
                impact_summary=(
                    f"Allowed enum values {removed_vals} were removed from {direction} field '{prefix}'. "
                    + ("Existing clients sending those values will receive 400/422 validation errors." if direction == "request" else "Response consumers see fewer variants.")
                ),
                migration_advice="Deprecate removed enum values and map them server-side during a transition window.",
            )
        if added_vals:
            cls = "NON_BREAKING" if direction == "request" else "POTENTIALLY_BREAKING"
            add_change_fn(
                category=cat,
                endpoint=endpoint,
                method=method,
                location=location_label,
                field_path=prefix or "$root",
                change_type=f"{direction}_enum_values_added",
                classification=cls,
                severity="MEDIUM" if cls == "POTENTIALLY_BREAKING" else "INFO",
                old_value=", ".join(sorted(old_set)),
                new_value=", ".join(sorted(new_set)),
                impact_summary=(
                    f"New enum values {added_vals} were added to {direction} field '{prefix}'. "
                    + (
                        "Generated SDKs or frontend switch statements with strict enum parsing may crash on unknown values."
                        if direction == "response"
                        else "Backward-compatible expansion of accepted request values."
                    )
                ),
                migration_advice="Ensure clients implement fallback/default enum handling before emitting new response enum values.",
            )

    # Array items recursion
    if old_type == "array" and new_type == "array":
        _compare_schema_objects(
            old_schema.get("items"),
            new_schema.get("items"),
            endpoint,
            method,
            direction,
            location_label,
            f"{prefix}[]" if prefix else "[]",
            add_change_fn,
        )

    # Object properties recursion
    old_props = old_schema.get("properties") or {}
    new_props = new_schema.get("properties") or {}
    old_req = set(old_schema.get("required") or [])
    new_req = set(new_schema.get("required") or [])

    if isinstance(old_props, dict) and isinstance(new_props, dict):
        # Removed fields
        for field in sorted(set(old_props.keys()) - set(new_props.keys())):
            fpath = f"{prefix}.{field}" if prefix else field
            if direction == "response":
                cls, sev = "BREAKING", "CRITICAL"
                impact = f"Response field '{fpath}' was removed; frontends or downstream services reading it will fail or display missing data."
                advice = f"Restore '{fpath}' as deprecated until all consumers migrate, or move removal to a new major API version."
            else:
                cls, sev = "POTENTIALLY_BREAKING", "MEDIUM"
                impact = f"Request field '{fpath}' was removed; strict servers rejecting unknown properties will fail existing clients."
                advice = "Configure backend deserializers to ignore unknown legacy request fields during deprecation."
            add_change_fn(
                category=cat,
                endpoint=endpoint,
                method=method,
                location=location_label,
                field_path=fpath,
                change_type=f"{direction}_field_removed",
                classification=cls,
                severity=sev,
                old_value=str(old_props[field].get("type", "object")),
                new_value="(removed)",
                impact_summary=impact,
                migration_advice=advice,
            )

        # Added fields
        for field in sorted(set(new_props.keys()) - set(old_props.keys())):
            fpath = f"{prefix}.{field}" if prefix else field
            is_req = field in new_req
            if direction == "request" and is_req:
                cls, sev = "BREAKING", "CRITICAL"
                impact = f"New REQUIRED request field '{fpath}' added; existing callers not sending '{field}' will receive HTTP 400/422."
                advice = f"Make '{fpath}' optional with a safe server-side default value, or introduce a v2 endpoint."
            elif direction == "request":
                cls, sev = "NON_BREAKING", "INFO"
                impact = f"New optional request field '{fpath}' added (backward-compatible)."
                advice = "Document optional field for clients opting into new behavior."
            else:
                cls, sev = "NON_BREAKING", "INFO"
                impact = f"New {'required' if is_req else 'optional'} response field '{fpath}' added (usually non-breaking for tolerant JSON parsers)."
                advice = "Verify downstream consumers ignore unknown response properties."
            add_change_fn(
                category=cat,
                endpoint=endpoint,
                method=method,
                location=location_label,
                field_path=fpath,
                change_type=f"{direction}_field_added",
                classification=cls,
                severity=sev,
                old_value="(absent)",
                new_value=f"{new_props[field].get('type', 'object')} ({'required' if is_req else 'optional'})",
                impact_summary=impact,
                migration_advice=advice,
            )

        # Shared fields: requiredness changes + nested recursion
        for field in sorted(set(old_props.keys()) & set(new_props.keys())):
            fpath = f"{prefix}.{field}" if prefix else field
            was_req = field in old_req
            now_req = field in new_req
            if not was_req and now_req and direction == "request":
                add_change_fn(
                    category=cat,
                    endpoint=endpoint,
                    method=method,
                    location=location_label,
                    field_path=fpath,
                    change_type="request_field_made_required",
                    classification="BREAKING",
                    severity="HIGH",
                    old_value="optional",
                    new_value="required",
                    impact_summary=f"Request field '{fpath}' changed from optional to required; callers omitting it will break.",
                    migration_advice="Supply a server-side default value instead of enforcing hard required validation on v1.",
                )
            elif was_req and not now_req and direction == "response":
                add_change_fn(
                    category=cat,
                    endpoint=endpoint,
                    method=method,
                    location=location_label,
                    field_path=fpath,
                    change_type="response_field_made_optional",
                    classification="POTENTIALLY_BREAKING",
                    severity="MEDIUM",
                    old_value="required",
                    new_value="optional",
                    impact_summary=f"Response field '{fpath}' is no longer guaranteed present; clients assuming non-null may throw null-reference errors.",
                    migration_advice="Keep populating the field or coordinate null-safe client updates first.",
                )

            _compare_schema_objects(
                old_props[field],
                new_props[field],
                endpoint,
                method,
                direction,
                location_label,
                fpath,
                add_change_fn,
            )


def compare_openapi_specs(
    old_spec: Dict[str, Any],
    new_spec: Dict[str, Any],
    use_ollama: bool = False,
) -> ComparisonReport:
    """Compare two OpenAPI specs and return a complete validated ComparisonReport."""
    changes: List[ContractChange] = []

    def add_change(**kwargs: Any) -> None:
        cid = f"CHG-{len(changes) + 1:03d}"
        changes.append(ContractChange(change_id=cid, **kwargs))

    old_paths = old_spec.get("paths") or {}
    new_paths = new_spec.get("paths") or {}

    # 1. Endpoint-level additions & removals
    for path in sorted(set(old_paths.keys()) - set(new_paths.keys())):
        old_methods = [m.upper() for m in old_paths[path].keys() if m.lower() in HTTP_METHODS]
        add_change(
            category="Endpoint",
            endpoint=path,
            method=", ".join(old_methods) or "ALL",
            location="path",
            field_path=path,
            change_type="endpoint_removed",
            classification="BREAKING",
            severity="CRITICAL",
            old_value=f"Active ({', '.join(old_methods)})",
            new_value="(removed)",
            impact_summary=f"Existing endpoint '{path}' was removed; all clients calling it will receive HTTP 404.",
            migration_advice="Mark the endpoint 'deprecated: true' with Sunset headers and keep routing active until traffic drops to zero.",
        )

    for path in sorted(set(new_paths.keys()) - set(old_paths.keys())):
        new_methods = [m.upper() for m in new_paths[path].keys() if m.lower() in HTTP_METHODS]
        add_change(
            category="Endpoint",
            endpoint=path,
            method=", ".join(new_methods) or "ALL",
            location="path",
            field_path=path,
            change_type="endpoint_added",
            classification="NON_BREAKING",
            severity="INFO",
            old_value="(absent)",
            new_value=f"Added ({', '.join(new_methods)})",
            impact_summary=f"New endpoint '{path}' added; existing API consumers are unaffected.",
            migration_advice="Publish changelog notes and SDK updates for teams adopting the new capability.",
        )

    # 2. Shared endpoints: HTTP methods, deprecation, parameters, request bodies, responses
    for path in sorted(set(old_paths.keys()) & set(new_paths.keys())):
        old_item = old_paths[path] or {}
        new_item = new_paths[path] or {}
        old_methods = {m.lower() for m in old_item.keys() if m.lower() in HTTP_METHODS}
        new_methods = {m.lower() for m in new_item.keys() if m.lower() in HTTP_METHODS}

        for m in sorted(old_methods - new_methods):
            add_change(
                category="Method",
                endpoint=path,
                method=m.upper(),
                location="operation",
                field_path=f"{m.upper()} {path}",
                change_type="method_removed",
                classification="BREAKING",
                severity="CRITICAL",
                old_value=m.upper(),
                new_value="(removed)",
                impact_summary=f"HTTP method {m.upper()} removed from '{path}'; callers will receive HTTP 405 Method Not Allowed.",
                migration_advice=f"Retain {m.upper()} handler as deprecated or move clients to replacement endpoint before removal.",
            )

        for m in sorted(new_methods - old_methods):
            add_change(
                category="Method",
                endpoint=path,
                method=m.upper(),
                location="operation",
                field_path=f"{m.upper()} {path}",
                change_type="method_added",
                classification="NON_BREAKING",
                severity="INFO",
                old_value="(absent)",
                new_value=m.upper(),
                impact_summary=f"New HTTP method {m.upper()} added on '{path}' (backward-compatible).",
                migration_advice="No action needed for existing callers.",
            )

        for m in sorted(old_methods & new_methods):
            old_op = old_item[m] or {}
            new_op = new_item[m] or {}
            m_upper = m.upper()

            # Deprecation check
            if not old_op.get("deprecated") and new_op.get("deprecated"):
                add_change(
                    category="Deprecation",
                    endpoint=path,
                    method=m_upper,
                    location="operation",
                    field_path="deprecated",
                    change_type="endpoint_deprecated",
                    classification="NON_BREAKING",
                    severity="LOW",
                    old_value="active",
                    new_value="deprecated=true",
                    impact_summary=f"{m_upper} {path} is now marked deprecated (non-breaking today, scheduled for future removal).",
                    migration_advice="Communicate sunset date and target replacement endpoint to consumer teams.",
                )

            # Parameters comparison
            old_params = {
                (p.get("name"), p.get("in")): dereference_node(p, old_spec)
                for p in (old_item.get("parameters") or []) + (old_op.get("parameters") or [])
                if isinstance(p, dict)
            }
            new_params = {
                (p.get("name"), p.get("in")): dereference_node(p, new_spec)
                for p in (new_item.get("parameters") or []) + (new_op.get("parameters") or [])
                if isinstance(p, dict)
            }

            for key in sorted(set(old_params.keys()) - set(new_params.keys())):
                pname, pin = key
                add_change(
                    category="Parameter",
                    endpoint=path,
                    method=m_upper,
                    location=f"param:{pin}",
                    field_path=str(pname),
                    change_type="parameter_removed",
                    classification="POTENTIALLY_BREAKING",
                    severity="MEDIUM",
                    old_value=f"{pname} ({pin})",
                    new_value="(removed)",
                    impact_summary=f"Parameter '{pname}' ({pin}) was removed; clients relying on it for filtering/pagination may get unexpected results.",
                    migration_advice="Keep accepting the parameter safely or log deprecation warnings before removing behavior.",
                )

            for key in sorted(set(new_params.keys()) - set(old_params.keys())):
                pname, pin = key
                pobj = new_params[key]
                is_req = bool(pobj.get("required", False))
                has_default = "default" in (pobj.get("schema") or {})
                if is_req and not has_default:
                    cls, sev = "POTENTIALLY_BREAKING", "HIGH"
                    impact = f"New REQUIRED parameter '{pname}' ({pin}) added without a default; existing callers omitting it will fail with HTTP 400/422."
                    advice = f"Make '{pname}' optional with a server-side default value, or introduce a versioned endpoint."
                else:
                    cls, sev = "NON_BREAKING", "INFO"
                    impact = f"New optional parameter '{pname}' ({pin}) added (backward-compatible)."
                    advice = "No action required for existing callers."
                add_change(
                    category="Parameter",
                    endpoint=path,
                    method=m_upper,
                    location=f"param:{pin}",
                    field_path=str(pname),
                    change_type="parameter_added",
                    classification=cls,
                    severity=sev,
                    old_value="(absent)",
                    new_value=f"{'required' if is_req else 'optional'} {(pobj.get('schema') or {}).get('type', 'string')}",
                    impact_summary=impact,
                    migration_advice=advice,
                )

            for key in sorted(set(old_params.keys()) & set(new_params.keys())):
                pname, pin = key
                op_old, op_new = old_params[key], new_params[key]
                was_req, now_req = bool(op_old.get("required", False)), bool(op_new.get("required", False))
                if not was_req and now_req:
                    add_change(
                        category="Parameter",
                        endpoint=path,
                        method=m_upper,
                        location=f"param:{pin}",
                        field_path=str(pname),
                        change_type="parameter_made_required",
                        classification="BREAKING",
                        severity="CRITICAL",
                        old_value="optional",
                        new_value="required",
                        impact_summary=f"Parameter '{pname}' ({pin}) became required; clients not supplying it will break.",
                        migration_advice=f"Keep '{pname}' optional with a default fallback on v1.",
                    )
                old_ptype = (op_old.get("schema") or {}).get("type", "string")
                new_ptype = (op_new.get("schema") or {}).get("type", "string")
                if old_ptype != new_ptype:
                    add_change(
                        category="Parameter",
                        endpoint=path,
                        method=m_upper,
                        location=f"param:{pin}",
                        field_path=str(pname),
                        change_type="parameter_type_changed",
                        classification="BREAKING",
                        severity="CRITICAL",
                        old_value=str(old_ptype),
                        new_value=str(new_ptype),
                        impact_summary=f"Parameter '{pname}' ({pin}) changed type from '{old_ptype}' to '{new_ptype}', breaking existing request serialization.",
                        migration_advice=f"Accept both '{old_ptype}' and '{new_ptype}' formats during migration or add a new parameter name.",
                    )

            # Request Body Schema comparison
            old_rb = _get_json_schema(old_op.get("requestBody"), old_spec)
            new_rb = _get_json_schema(new_op.get("requestBody"), new_spec)
            _compare_schema_objects(
                old_rb,
                new_rb,
                path,
                m_upper,
                "request",
                "requestBody:application/json",
                "",
                add_change,
            )

            # Responses comparison
            old_resps = old_op.get("responses") or {}
            new_resps = new_op.get("responses") or {}
            for code in sorted(set(old_resps.keys()) - set(new_resps.keys())):
                is_success = str(code).startswith("2")
                add_change(
                    category="Status Code",
                    endpoint=path,
                    method=m_upper,
                    location=f"response:{code}",
                    field_path=f"HTTP {code}",
                    change_type="status_code_removed",
                    classification="BREAKING" if is_success else "POTENTIALLY_BREAKING",
                    severity="CRITICAL" if is_success else "MEDIUM",
                    old_value=f"HTTP {code}",
                    new_value="(removed)",
                    impact_summary=f"Response status code HTTP {code} was removed from {m_upper} {path}.",
                    migration_advice="Preserve documented success response codes for existing client handlers.",
                )

            for code in sorted(set(old_resps.keys()) & set(new_resps.keys())):
                old_rschema = _get_json_schema(old_resps[code], old_spec)
                new_rschema = _get_json_schema(new_resps[code], new_spec)
                _compare_schema_objects(
                    old_rschema,
                    new_rschema,
                    path,
                    m_upper,
                    "response",
                    f"response:{code}",
                    "",
                    add_change,
                )

    breaking_cnt = sum(1 for c in changes if c.classification == "BREAKING")
    pot_breaking_cnt = sum(1 for c in changes if c.classification == "POTENTIALLY_BREAKING")
    non_breaking_cnt = sum(1 for c in changes if c.classification == "NON_BREAKING")

    if breaking_cnt > 0:
        semver_bump = "MAJOR"
        gate = "BLOCK_DEPLOY"
    elif pot_breaking_cnt > 0:
        semver_bump = "MAJOR (or MINOR w/ Consumer Sign-Off)"
        gate = "REVIEW_REQUIRED"
    elif non_breaking_cnt > 0:
        semver_bump = "MINOR"
        gate = "SAFE_TO_DEPLOY"
    else:
        semver_bump = "PATCH"
        gate = "SAFE_TO_DEPLOY"

    old_info = old_spec.get("info") or {}
    new_info = new_spec.get("info") or {}
    struct_diff = compute_structural_diff(old_spec, new_spec)

    report = ComparisonReport(
        old_title=str(old_info.get("title", "Old API")),
        old_version=str(old_info.get("version", "0.0.0")),
        new_title=str(new_info.get("title", "New API")),
        new_version=str(new_info.get("version", "0.0.0")),
        recommended_semver_bump=semver_bump,
        deployment_gate=gate,
        breaking_count=breaking_cnt,
        potentially_breaking_count=pot_breaking_cnt,
        non_breaking_count=non_breaking_cnt,
        total_changes=len(changes),
        changes=changes,
        structural_diff_summary=struct_diff,
    )

    ai_text, ai_engine = generate_ai_explanation(report, use_ollama=use_ollama)
    report.ai_explanation = ai_text
    report.ai_engine = ai_engine
    return report


# ==============================================================================
# AI Explanation Engine (Local Ollama Qwen3 + Grounded Deterministic Fallback)
# ==============================================================================
def generate_ai_explanation(report: ComparisonReport, use_ollama: bool = False) -> Tuple[str, str]:
    """Explain verified API contract changes and recommend backward-compatible migrations."""
    change_bullets = "\n".join(
        f"- [{c.classification}] {c.method} {c.endpoint} ({c.location} :: {c.field_path}): "
        f"{c.change_type} | {c.old_value} -> {c.new_value}"
        for c in report.changes
    )

    if use_ollama:
        prompt = (
            "You are a Staff API Platform Engineer reviewing an OpenAPI contract diff before production release.\n"
            f"API: {report.new_title} ({report.old_version} -> {report.new_version})\n"
            f"Counts: {report.breaking_count} Breaking, {report.potentially_breaking_count} Potentially Breaking, "
            f"{report.non_breaking_count} Non-Breaking.\n"
            f"Recommended SemVer Bump: {report.recommended_semver_bump} | Gate: {report.deployment_gate}\n\n"
            f"VERIFIED DETECTED CHANGES:\n{change_bullets or 'None'}\n\n"
            "Explain ONLY the verified changes above in concise markdown with 3 sections:\n"
            "1. Executive Release Verdict (mention if declared version bump mismatches breaking changes)\n"
            "2. Consumer Failure Scenarios (frontend/mobile/microservice breakages)\n"
            "3. Actionable Backward-Compatible Migration Plan\n"
            "Do NOT invent any endpoints or fields not listed above."
        )
        try:
            resp = requests.post(
                OLLAMA_URL,
                json={
                    "model": MODEL_NAME,
                    "messages": [
                        {"role": "system", "content": "Be crisp, accurate, and grounded strictly in the provided diff."},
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

    # Grounded deterministic engineering explanation fallback
    breaking = [c for c in report.changes if c.classification == "BREAKING"]
    potential = [c for c in report.changes if c.classification == "POTENTIALLY_BREAKING"]
    safe = [c for c in report.changes if c.classification == "NON_BREAKING"]

    semver_warning = ""
    if breaking and report.old_version.split(".")[0] == report.new_version.split(".")[0]:
        semver_warning = (
            f"\n> **SemVer Mismatch Alert:** Declared version bumped `{report.old_version}` → `{report.new_version}` "
            f"(same major version), but **{len(breaking)} breaking contract changes** were detected. "
            "Increment the MAJOR version (e.g., `2.0.0`) or remediate all breaking changes before deployment.\n"
        )

    lines = [
        f"### 1. Executive Release Verdict — `{report.deployment_gate}`",
        f"- **API:** `{report.new_title}` (`v{report.old_version}` → `v{report.new_version}`)",
        f"- **Detected Diff:** **{len(breaking)} Breaking**, **{len(potential)} Potentially Breaking**, and **{len(safe)} Non-Breaking** changes.",
        f"- **Recommended SemVer Bump:** `{report.recommended_semver_bump}`",
        semver_warning,
        "### 2. High-Risk Consumer Failure Scenarios",
    ]
    if breaking or potential:
        for c in (breaking + potential)[:8]:
            lines.append(f"- **`{c.classification}`** `{c.method} {c.endpoint}` (`{c.field_path}`): {c.impact_summary}")
    else:
        lines.append("- No breaking or potentially breaking contract regressions detected.")

    lines.append("\n### 3. Backward-Compatible Migration Playbook")
    if breaking or potential:
        lines.append("1. **Expand-and-Contract Pattern:** Keep removed response fields (`legacy_erp_ref`, deprecated endpoints) populated alongside new fields for at least one release cycle.")
        lines.append("2. **Safe Server-Side Defaults:** For newly added required query/body fields, assign safe defaults on v1 so existing clients do not immediately fail with `400/422`.")
        lines.append("3. **Coordinated Major Versioning:** If type mutations or endpoint removals are mandatory, expose them under `/api/v2/...` while routing `/api/v1/...` traffic cleanly with `Deprecation` and `Sunset` HTTP headers.")
        lines.append("4. **CI/CD Contract Gate:** Fail pull requests automatically when `deployment_gate == BLOCK_DEPLOY` unless an explicit major-version release flag is approved.")
    else:
        lines.append("- All detected changes are additive and backward-compatible. Safe to deploy and publish updated API docs.")

    return "\n".join(lines), "Deterministic Grounded Engineer Engine (Ollama offline/disabled)"


# ==============================================================================
# Export Formatters (HTML, JSON, Excel)
# ==============================================================================
def build_json_report(report: ComparisonReport) -> str:
    return json.dumps(report.model_dump(), indent=2)


def build_html_report(report: ComparisonReport) -> str:
    """Build a standalone styled HTML API Contract Change Report for CI/CD & PR reviews."""
    badge_colors = {
        "BREAKING": "#dc2626",
        "POTENTIALLY_BREAKING": "#d97706",
        "NON_BREAKING": "#16a34a",
    }
    gate_color = {
        "BLOCK_DEPLOY": "#dc2626",
        "REVIEW_REQUIRED": "#d97706",
        "SAFE_TO_DEPLOY": "#16a34a",
    }.get(report.deployment_gate, "#2563eb")

    rows_html = []
    for c in report.changes:
        bg = badge_colors.get(c.classification, "#475569")
        rows_html.append(
            f"<tr>"
            f"<td><code>{html_lib.escape(c.change_id)}</code></td>"
            f"<td><span style='background:{bg};color:#fff;padding:3px 8px;border-radius:4px;font-size:12px;font-weight:600'>{html_lib.escape(c.classification)}</span></td>"
            f"<td><code>{html_lib.escape(c.method)} {html_lib.escape(c.endpoint)}</code></td>"
            f"<td>{html_lib.escape(c.category)}<br/><small style='color:#64748b'>{html_lib.escape(c.location)}</small></td>"
            f"<td><code>{html_lib.escape(c.field_path)}</code></td>"
            f"<td><code>{html_lib.escape(c.old_value)}</code> &rarr; <code>{html_lib.escape(c.new_value)}</code></td>"
            f"<td>{html_lib.escape(c.impact_summary)}<br/><small style='color:#0f766e'><strong>Fix:</strong> {html_lib.escape(c.migration_advice)}</small></td>"
            f"</tr>"
        )

    explanation_pre = html_lib.escape(report.ai_explanation).replace("\n", "<br/>")
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>API Contract Change Report — {html_lib.escape(report.new_title)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; margin: 28px; color: #0f172a; background: #f8fafc; }}
    .card {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    .kpis {{ display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; margin-bottom: 20px; }}
    .kpi {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 8px; padding: 14px; text-align: center; }}
    .kpi h3 {{ margin: 0; font-size: 24px; }}
    .kpi p {{ margin: 4px 0 0; font-size: 12px; color: #64748b; }}
    table {{ width: 100%; border-collapse: collapse; font-size: 13px; background: #ffffff; }}
    th, td {{ border: 1px solid #e2e8f0; padding: 10px; text-align: left; vertical-align: top; }}
    th {{ background: #f1f5f9; }}
    code {{ background: #f1f5f9; padding: 2px 5px; border-radius: 4px; font-size: 12px; }}
  </style>
</head>
<body>
  <div class="card">
    <h1 style="margin:0 0 6px;">API Contract Change Report</h1>
    <p style="margin:0;color:#475569;">
      <strong>{html_lib.escape(report.new_title)}</strong> &middot;
      Version <code>{html_lib.escape(report.old_version)}</code> &rarr; <code>{html_lib.escape(report.new_version)}</code> &middot;
      Recommended SemVer: <strong>{html_lib.escape(report.recommended_semver_bump)}</strong> &middot;
      CI/CD Gate: <span style="background:{gate_color};color:#fff;padding:3px 10px;border-radius:4px;font-weight:700;">{html_lib.escape(report.deployment_gate)}</span>
    </p>
  </div>
  <div class="kpis">
    <div class="kpi"><h3 style="color:#dc2626">{report.breaking_count}</h3><p>Breaking Changes</p></div>
    <div class="kpi"><h3 style="color:#d97706">{report.potentially_breaking_count}</h3><p>Potentially Breaking</p></div>
    <div class="kpi"><h3 style="color:#16a34a">{report.non_breaking_count}</h3><p>Non-Breaking</p></div>
    <div class="kpi"><h3>{report.total_changes}</h3><p>Total Changes</p></div>
    <div class="kpi"><h3>{html_lib.escape(report.recommended_semver_bump.split()[0])}</h3><p>SemVer Bump</p></div>
  </div>
  <div class="card">
    <h2 style="margin-top:0;">Detected Contract Changes</h2>
    <table>
      <thead>
        <tr>
          <th>ID</th><th>Classification</th><th>Endpoint</th><th>Category</th><th>Field / Path</th><th>Diff</th><th>Consumer Impact &amp; Migration</th>
        </tr>
      </thead>
      <tbody>
        {''.join(rows_html) if rows_html else '<tr><td colspan="7">No contract changes detected.</td></tr>'}
      </tbody>
    </table>
  </div>
  <div class="card">
    <h2 style="margin-top:0;">AI Engineering Impact &amp; Migration Explanation</h2>
    <p style="font-size:12px;color:#64748b;">Engine: {html_lib.escape(report.ai_engine)}</p>
    <div style="line-height:1.6;font-size:14px;">{explanation_pre}</div>
  </div>
</body>
</html>"""


def build_excel_report(report: ComparisonReport) -> bytes:
    """Export a multi-sheet Excel API Contract Diff Workbook."""
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "API Title", "Value": report.new_title},
            {"Metric": "Old Version", "Value": report.old_version},
            {"Metric": "New Version", "Value": report.new_version},
            {"Metric": "Recommended SemVer Bump", "Value": report.recommended_semver_bump},
            {"Metric": "CI/CD Deployment Gate", "Value": report.deployment_gate},
            {"Metric": "Breaking Changes", "Value": report.breaking_count},
            {"Metric": "Potentially Breaking Changes", "Value": report.potentially_breaking_count},
            {"Metric": "Non-Breaking Changes", "Value": report.non_breaking_count},
            {"Metric": "Total Contract Changes", "Value": report.total_changes},
            {"Metric": "Structural Diff Engine", "Value": report.structural_diff_summary.get("engine", "")},
            {"Metric": "AI Explanation Engine", "Value": report.ai_engine},
        ]
    )
    changes_df = pd.DataFrame([c.model_dump() for c in report.changes])
    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Executive_Summary", index=False)
        changes_df.to_excel(writer, sheet_name="Contract_Changes", index=False)
    return buf.getvalue()


# ==============================================================================
# Optional FastAPI Integration (Run via: uvicorn app:fastapi_app --reload)
# ==============================================================================
def create_fastapi_app() -> FastAPI:
    api = FastAPI(title="Day 79 — API Contract Change Detector Service", version="1.0.0")

    @api.get("/health")
    def health() -> Dict[str, Any]:
        return {"status": "ok", "deepdiff_installed": DEEPDIFF_AVAILABLE, "ollama_model": MODEL_NAME}

    @api.post("/api/v1/compare", response_model=ComparisonReport)
    def compare_endpoint(payload: FastAPICompareRequest) -> ComparisonReport:
        try:
            old_spec = parse_openapi_text(payload.old_spec_text)
            new_spec = parse_openapi_text(payload.new_spec_text)
        except ValueError as exc:
            raise HTTPException(status_code=400, detail=str(exc)) from exc
        report = compare_openapi_specs(old_spec, new_spec, use_ollama=payload.use_ollama)
        save_comparison_audit(report)
        return report

    return api


fastapi_app = create_fastapi_app()


# ==============================================================================
# Streamlit User Interface
# ==============================================================================
def render_app() -> None:
    st.set_page_config(
        page_title="Day 79 — AI-Powered API Contract Change Detector",
        page_icon="🔍",
        layout="wide",
    )
    init_db()

    st.title("🔍 AI-Powered API Contract Change Detector")
    st.caption(
        "Day 79 · Compare OpenAPI JSON/YAML versions before deployment, detect breaking endpoint, parameter, "
        "request & response schema changes, explain consumer impact with Ollama Qwen3, and export HTML/JSON reports."
    )

    with st.sidebar:
        st.header("⚙️ Comparison Controls")
        input_mode = st.radio(
            "Specification Input Mode",
            [
                "Built-In Manufacturing ERP Demo (v1.0.0 → v1.1.0)",
                "Upload Old & New OpenAPI Files (JSON / YAML)",
                "Paste / Edit OpenAPI Specs Directly",
            ],
            key="input_mode_radio",
        )
        use_ollama = st.toggle(
            f"Explain Diff with Local Ollama ({MODEL_NAME})",
            value=False,
            help="Calls local Ollama Qwen3 for engineering impact explanation; automatically uses deterministic grounded engine if offline.",
            key="use_ollama_toggle",
        )
        st.info(
            f"Structural Engine: **{'DeepDiff Installed' if DEEPDIFF_AVAILABLE else 'Native Tree Diff (DeepDiff compatible)'}**\n\n"
            "FastAPI CI/CD Service: `uvicorn app:fastapi_app --port 8000`"
        )

    old_text = ERP_OPENAPI_V1_YAML
    new_text = ERP_OPENAPI_V2_YAML

    if input_mode.startswith("Upload"):
        col_u1, col_u2 = st.columns(2)
        with col_u1:
            f_old = st.file_uploader("Upload OLD OpenAPI Spec (JSON/YAML)", type=["json", "yaml", "yml"], key="old_spec_up")
        with col_u2:
            f_new = st.file_uploader("Upload NEW OpenAPI Spec (JSON/YAML)", type=["json", "yaml", "yml"], key="new_spec_up")
        if f_old and f_new:
            old_text = f_old.getvalue().decode("utf-8", errors="replace")
            new_text = f_new.getvalue().decode("utf-8", errors="replace")
        else:
            st.warning("Upload both OLD and NEW OpenAPI files (using built-in demo preview until both are uploaded).")
    elif input_mode.startswith("Paste"):
        col_p1, col_p2 = st.columns(2)
        with col_p1:
            old_text = st.text_area("OLD OpenAPI Spec (JSON or YAML)", value=ERP_OPENAPI_V1_YAML, height=280, key="old_paste_area")
        with col_p2:
            new_text = st.text_area("NEW OpenAPI Spec (JSON or YAML)", value=ERP_OPENAPI_V2_YAML, height=280, key="new_paste_area")

    if "contract_report" not in st.session_state:
        st.session_state["contract_report"] = None

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📄 1. Specs & Endpoint Inventory",
            "🚨 2. Contract Diff & Breaking Analysis",
            "🤖 3. AI Impact & Structural Diff",
            "📦 4. HTML / JSON Reports & Audit",
        ]
    )

    # ------------------------------------------------------------------
    # TAB 1: Specs & Endpoint Inventory
    # ------------------------------------------------------------------
    with tab1:
        try:
            old_spec_preview = parse_openapi_text(old_text)
            new_spec_preview = parse_openapi_text(new_text)
        except ValueError as exc:
            st.error(f"Specification Parse Error: {exc}")
            st.stop()

        if st.button("🚀 Compare API Contracts Now", type="primary", key="run_compare_btn"):
            with st.spinner("Resolving $ref schemas, comparing contracts, and generating impact analysis..."):
                rep = compare_openapi_specs(old_spec_preview, new_spec_preview, use_ollama=use_ollama)
                save_comparison_audit(rep)
                st.session_state["contract_report"] = rep
            st.success(f"Comparison complete! Gate: **{rep.deployment_gate}** | Total Changes: **{rep.total_changes}**")

        c_old, c_new = st.columns(2)
        with c_old:
            st.subheader(f"OLD Spec — v{(old_spec_preview.get('info') or {}).get('version', '?')}")
            st.dataframe(extract_endpoint_inventory(old_spec_preview), use_container_width=True)
        with c_new:
            st.subheader(f"NEW Spec — v{(new_spec_preview.get('info') or {}).get('version', '?')}")
            st.dataframe(extract_endpoint_inventory(new_spec_preview), use_container_width=True)

    # ------------------------------------------------------------------
    # TAB 2: Contract Diff & Breaking Analysis
    # ------------------------------------------------------------------
    with tab2:
        rep: Optional[ComparisonReport] = st.session_state["contract_report"]
        if rep is None:
            st.info("Click **Compare API Contracts Now** in Tab 1 to run contract change detection.")
        else:
            k1, k2, k3, k4, k5 = st.columns(5)
            k1.metric("🔴 Breaking", rep.breaking_count)
            k2.metric("🟠 Potentially Breaking", rep.potentially_breaking_count)
            k3.metric("🟢 Non-Breaking", rep.non_breaking_count)
            k4.metric("📦 SemVer Bump", rep.recommended_semver_bump.split()[0])
            k5.metric("🚦 CI/CD Gate", rep.deployment_gate)

            changes_df = pd.DataFrame([c.model_dump() for c in rep.changes])
            if not changes_df.empty:
                filter_cls = st.multiselect(
                    "Filter by Classification",
                    options=["BREAKING", "POTENTIALLY_BREAKING", "NON_BREAKING"],
                    default=["BREAKING", "POTENTIALLY_BREAKING", "NON_BREAKING"],
                    key="filter_cls_multi",
                )
                filtered_df = changes_df[changes_df["classification"].isin(filter_cls)]

                st.dataframe(
                    filtered_df[
                        [
                            "change_id",
                            "classification",
                            "severity",
                            "category",
                            "method",
                            "endpoint",
                            "field_path",
                            "old_value",
                            "new_value",
                            "impact_summary",
                            "migration_advice",
                        ]
                    ],
                    use_container_width=True,
                    height=380,
                )

                ch1, ch2 = st.columns(2)
                with ch1:
                    cls_counts = changes_df["classification"].value_counts().reset_index()
                    cls_counts.columns = ["Classification", "Count"]
                    fig_cls = px.bar(
                        cls_counts,
                        x="Classification",
                        y="Count",
                        color="Classification",
                        color_discrete_map={
                            "BREAKING": "#dc2626",
                            "POTENTIALLY_BREAKING": "#d97706",
                            "NON_BREAKING": "#16a34a",
                        },
                        title="Changes by Compatibility Classification",
                    )
                    fig_cls.update_layout(height=340)
                    st.plotly_chart(fig_cls, use_container_width=True, key="chart_cls_counts")

                with ch2:
                    cat_counts = changes_df.groupby(["category", "classification"]).size().reset_index(name="Count")
                    fig_cat = px.bar(
                        cat_counts,
                        x="category",
                        y="Count",
                        color="classification",
                        color_discrete_map={
                            "BREAKING": "#dc2626",
                            "POTENTIALLY_BREAKING": "#d97706",
                            "NON_BREAKING": "#16a34a",
                        },
                        barmode="stack",
                        title="Changes by OpenAPI Contract Surface",
                    )
                    fig_cat.update_layout(height=340)
                    st.plotly_chart(fig_cat, use_container_width=True, key="chart_cat_counts")
            else:
                st.success("Zero contract differences detected between the two OpenAPI specs.")

    # ------------------------------------------------------------------
    # TAB 3: AI Engineering Explanation & Structural Diff
    # ------------------------------------------------------------------
    with tab3:
        rep = st.session_state["contract_report"]
        if rep is None:
            st.info("Run a comparison in Tab 1 first.")
        else:
            st.subheader("🤖 AI Engineering Impact & Backward-Compatible Migration Guide")
            st.caption(f"Explanation Engine: **{rep.ai_engine}**")
            st.markdown(rep.ai_explanation)

            st.divider()
            st.subheader("🧬 Raw Structural Diff Tree (DeepDiff / Path Comparison)")
            st.json(rep.structural_diff_summary)

    # ------------------------------------------------------------------
    # TAB 4: Export HTML / JSON / Excel Reports & Audit History
    # ------------------------------------------------------------------
    with tab4:
        rep = st.session_state["contract_report"]
        if rep is None:
            st.info("Run a comparison in Tab 1 to generate downloadable HTML, JSON, and Excel reports.")
        else:
            html_report = build_html_report(rep)
            json_report = build_json_report(rep)
            xlsx_bytes = build_excel_report(rep)

            st.subheader("📦 Download Contract Change Reports")
            b1, b2, b3 = st.columns(3)
            b1.download_button(
                "⬇️ Download HTML Report (.html)",
                data=html_report.encode("utf-8"),
                file_name="api_contract_change_report.html",
                mime="text/html",
                key="dl_html_report",
            )
            b2.download_button(
                "⬇️ Download JSON Report (.json)",
                data=json_report.encode("utf-8"),
                file_name="api_contract_change_report.json",
                mime="application/json",
                key="dl_json_report",
            )
            b3.download_button(
                "⬇️ Download Excel Workbook (.xlsx)",
                data=xlsx_bytes,
                file_name="api_contract_change_report.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                key="dl_xlsx_report",
            )

            with st.expander("Preview Standalone HTML Report"):
                st.components.v1.html(html_report, height=520, scrolling=True)

            with st.expander("CI/CD FastAPI Automation Snippet"):
                st.code(
                    "uvicorn app:fastapi_app --host 0.0.0.0 --port 8000\n"
                    "# POST /api/v1/compare with {\"old_spec_text\": ..., \"new_spec_text\": ...}\n"
                    "# Fail CI build when response['deployment_gate'] == 'BLOCK_DEPLOY'",
                    language="bash",
                )

        st.divider()
        st.subheader("🗂️ Comparison Audit History (SQLite)")
        hist = fetch_comparison_history()
        if not hist.empty:
            st.dataframe(hist, use_container_width=True)
        else:
            st.caption("No comparison runs recorded yet.")


if __name__ == "__main__":
    render_app()
```

---

## ✅ Verified End-to-End Test Results

Tested via `python -m py_compile` and an automated verification suite against both YAML and JSON OpenAPI specs plus FastAPI `TestClient`:

| Verification Metric | Verified Result |
|---|---|
| Compared Specs | `Manufacturing ERP Procurement & Inventory API` (`1.0.0` → `1.1.0`) |
| Total Contract Changes Detected | `21` (`11` Breaking · `4` Potentially Breaking · `6` Non-Breaking) |
| SemVer & CI/CD Gate Verdict | `MAJOR` bump required · `BLOCK_DEPLOY` (caught `1.0.0 → 1.1.0` SemVer mismatch!) |
| Sample Breaking Catches | Removed `DELETE /api/v1/purchase-orders/{po_id}/cancel`; removed `PUT /api/v1/suppliers/{supplier_id}`; `warehouse_id` made required & changed `string → integer`; added required `cost_center_code` request field; narrowed `quantity` `number → integer`; removed `URGENT` request enum; removed `legacy_erp_ref` & mutated `total_amount` `number → string` on `$ref` `PurchaseOrder` |
| Sample Potentially Breaking Catches | Added required query param `plant_code`; removed query param `limit`; added `ON_HOLD` to response `status` enum |
| Sample Non-Breaking Catches | Added `GET /api/v1/inventory/stockout-risk`; added optional query param `vendor_name`; added optional response fields `approval_stage` and `available_qty`; marked `GET /api/v1/inventory/{item_code}` `deprecated: true` |
| Structural Tree Diff | `5` added paths, `3` removed paths, `9` modified paths |
| Report Exports Verified | Standalone HTML (`20,677` bytes), JSON (`22,168` bytes), 2-sheet Excel (`9,033` bytes) |
| FastAPI CI/CD Service | `GET /health` → `200 OK`; `POST /api/v1/compare` → `200 OK` returning full `ComparisonReport` |

---

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/82ce0512-f25f-49f3-a0bf-e1b09a0169f4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/d384b8af-5f2c-4c1e-8960-4bbfc70430a9" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/1b454116-7513-41ce-ac78-d4b9bfdb27f6" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a22b419a-a7c4-4ad4-ac05-78201e5051c7" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8427d5f4-200a-4cca-8fa7-86a26aae7d1e" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c64c5dd8-a7ad-41f5-9e10-1c48b0866233" />






