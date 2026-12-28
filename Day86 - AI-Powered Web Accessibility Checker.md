# 🚀 Day 86 — AI-Powered Web Accessibility Checker

A local **AI-Powered Web Accessibility Checker** built with **Python, Playwright, `axe-core`, Ollama (`Qwen3`), Streamlit, Pydantic, Plotly, OpenPyXL, and SQLite3**. It scans live websites, uploaded/pasted HTML, or built-in ERP and e-commerce demo pages against **WCAG 2.1 AA** criteria, computes exact sRGB color contrast ratios, flags accessibility violations by severity and POUR principles, generates grounded AI fix recommendations with ready-to-paste **corrected HTML snippets**, and exports standalone HTML, JSON, and multi-sheet Excel accessibility reports.

---

## 🎯 Project Goal

Help developers identify and fix web accessibility issues—such as missing image alternative text, unlabeled form inputs, low text color contrast, skipped heading levels, empty icon buttons, and keyboard-inaccessible clickable `<div>` elements—before deploying web applications.

---

## 🔄 How It Works

```text
Website URL / Uploaded HTML / Built-In Demo Page
                        |
                        v
                   HTML / DOM Scan
    (Playwright + axe-core OR Built-In WCAG Engine)
                        |
                        v
          Deterministic WCAG 2.1 AA Checks
  (Image Alt | Form Labels | Contrast Math | Headings
   Lang | Title | Landmarks | Buttons | Links | Tables)
                        |
                        v
         Severity & POUR Issue Classification
        (CRITICAL / SERIOUS / MODERATE / MINOR)
                        |
                        v
       Ollama (Qwen3) AI Fix Recommendations
         + Before vs. After Corrected HTML
                        |
                        v
     Accessibility Dashboard, SQLite History
        & HTML / JSON / Excel Audit Reports
```

---

## ✨ Key Features

- **Dual-Engine Auditing**: Supports live website scanning via **Playwright Chromium + `axe-core`** when installed, with a seamless, zero-dependency **Built-In WCAG 2.1 AA DOM & CSS Contrast Engine** fallback for offline HTML snippets, uploaded `.html` files, and live HTTP fallback.
- **12 Core WCAG 2.1 AA Checks**:
  - `image-alt` & `image-alt-filename` (`WCAG 1.1.1`) — detects missing `alt` attributes and raw filename alt text (e.g., `alt="IMG_4029.jpg"`).
  - `label` (`WCAG 1.3.1 / 3.3.2`) — detects `<input>`, `<select>`, and `<textarea>` controls lacking `<label for>`, wrapping `<label>`, or `aria-label`.
  - `color-contrast` (`WCAG 1.4.3`) — computes exact WCAG 2.1 sRGB relative luminance contrast ratios (`< 4.5:1` normal text, `< 3.0:1` large text) across inline styles and `<style>` rules and auto-calculates an accessible foreground hex suggestion.
  - `heading-order`, `empty-heading`, `page-has-heading-one` (`WCAG 1.3.1 / 2.4.6`) — detects skipped heading levels (`<h1>` → `<h3>`), empty headings, and missing `<h1>`.
  - `button-name` (`WCAG 4.1.2`) — flags empty or emoji/icon-only `<button>` elements lacking accessible names.
  - `link-name` & `link-purpose-generic` (`WCAG 2.4.4`) — catches empty links and ambiguous `"click here"` links.
  - `interactive-div-onclick` (`WCAG 2.1.1 / 4.1.2`) — flags keyboard-unreachable `<div onclick>` controls and suggests native `<button type="button">`.
  - `html-has-lang` (`WCAG 3.1.1`), `document-title` (`WCAG 2.4.2`), `landmark-one-main` (`WCAG 1.3.1`), `table-headers` (`WCAG 1.3.1`), and `meta-viewport` (`WCAG 1.4.4`).
- **Before vs. After Demo Presets**: Includes an **Inaccessible ERP Purchase Portal (Before Fix)**, a **WCAG 2.1 AA Compliant ERP Portal (After Fix)** scoring `100.0 / 100`, and an **E-Commerce Checkout Page**.
- **Interactive Contrast Lab & Heading Outline**: Live color picker testing WCAG AA Normal (`4.5:1`), AA Large (`3.0:1`), and automatic accessible color suggestions alongside an indented `h1`–`h6` heading outline tree.
- **Grounded AI Remediation Engineer (Ollama + Qwen3)**: Generates an executive remediation brief and per-violation AI coaching grounded strictly in verified findings (with automatic deterministic fallback if Ollama is offline).
- **Multi-Format Exports & SQLite History**: Downloads standalone HTML reports (with red/green Offending vs. Corrected HTML diffs), JSON audit payloads, and 4-sheet Excel workbooks (`Audit_Summary`, `Violations`, `Contrast_Checks`, `Heading_Outline`), while logging scan trends in `a11y_audit_history.db`.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| Live Browser & A11y Engine | Playwright + `axe-core` (`axe-playwright-python`) |
| Offline Fallback Engine | Built-In WCAG 2.1 AA DOM (`html.parser`) & CSS Contrast Engine |
| Local AI Model | Ollama + `qwen3:4b` |
| Data Validation | Pydantic v2 |
| UI & Visualization | Streamlit + Plotly |
| Storage & Exports | SQLite3, Pandas, OpenPyXL, Standalone HTML & JSON |

---

## 📁 Project Structure

```text
Practice-Lab/Day-86/
├── requirements.txt
└── app.py
```

---

## 📦 `requirements.txt`

```text
streamlit>=1.38.0
playwright>=1.48.0
axe-playwright-python>=0.1.5
beautifulsoup4>=4.12.0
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
Day 86 — AI-Powered Web Accessibility Checker
Tech Stack: Python | Playwright | axe-core | Ollama | Qwen3 | Streamlit | Pydantic | Plotly | SQLite | OpenPyXL

Workflow:
Website URL / HTML -> HTML Scan -> Accessibility Checks (Playwright + axe-core / Built-In WCAG 2.1 AA Engine)
-> Issue Detection -> AI Explanation (Ollama Qwen3) -> Accessibility Report
"""

from __future__ import annotations

import html as html_lib
import io
import json
import os
import re
import sqlite3
from datetime import datetime, timezone
from html.parser import HTMLParser
from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import requests
import streamlit as st
from pydantic import BaseModel, Field

# ---------------------------------------------------------------------------
# Optional Playwright + axe-core imports (graceful fallback if unavailable)
# ---------------------------------------------------------------------------
try:
    from playwright.sync_api import sync_playwright  # type: ignore

    PLAYWRIGHT_AVAILABLE = True
except Exception:
    PLAYWRIGHT_AVAILABLE = False

try:
    from axe_playwright_python.sync_playwright import Axe  # type: ignore

    AXE_PYTHON_AVAILABLE = True
except Exception:
    AXE_PYTHON_AVAILABLE = False

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434/api/chat")
MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
DB_PATH = os.getenv("A11Y_DB_PATH", "a11y_audit_history.db")

SEVERITY_ORDER = ["CRITICAL", "SERIOUS", "MODERATE", "MINOR"]
SEVERITY_WEIGHTS = {"CRITICAL": 14, "SERIOUS": 9, "MODERATE": 5, "MINOR": 2}
SEVERITY_COLORS = {
    "CRITICAL": "#dc2626",
    "SERIOUS": "#ea580c",
    "MODERATE": "#d97706",
    "MINOR": "#2563eb",
}
POUR_PRINCIPLES = ["Perceivable", "Operable", "Understandable", "Robust"]

NAMED_COLORS: Dict[str, str] = {
    "white": "#ffffff",
    "black": "#000000",
    "gray": "#808080",
    "grey": "#808080",
    "lightgray": "#d3d3d3",
    "lightgrey": "#d3d3d3",
    "silver": "#c0c0c0",
    "darkgray": "#a9a9a9",
    "dimgray": "#696969",
    "red": "#ff0000",
    "green": "#008000",
    "blue": "#0000ff",
    "yellow": "#ffff00",
    "orange": "#ffa500",
    "navy": "#000080",
    "teal": "#008080",
    "maroon": "#800000",
    "purple": "#800080",
    "whitesmoke": "#f5f5f5",
    "gainsboro": "#dcdcdc",
}

GENERIC_LINK_TEXTS = {
    "click here",
    "here",
    "read more",
    "more",
    "learn more",
    "link",
    "details",
    "view",
}


# ---------------------------------------------------------------------------
# Pydantic Models
# ---------------------------------------------------------------------------
class A11yViolation(BaseModel):
    violation_id: str
    rule_id: str
    wcag_criterion: str
    wcag_level: str
    pour_principle: str
    severity: str
    element_selector: str
    line_number: int = 0
    offending_html: str
    issue_summary: str
    impact_on_users: str
    fix_recommendation: str
    corrected_html_snippet: str
    measured_value: str = ""


class HeadingNode(BaseModel):
    level: int
    text: str
    line_number: int
    skipped_from: Optional[int] = None


class ContrastSample(BaseModel):
    element_selector: str
    text_preview: str
    fg_hex: str
    bg_hex: str
    contrast_ratio: float
    is_large_text: bool
    threshold: float
    passed: bool
    suggested_fg_hex: str


class A11yScanReport(BaseModel):
    scan_id: str
    target_label: str
    source_type: str
    engine_used: str
    scanned_at: str
    accessibility_score: float
    compliance_status: str
    total_violations: int
    severity_counts: Dict[str, int] = Field(default_factory=dict)
    pour_counts: Dict[str, int] = Field(default_factory=dict)
    elements_audited: int = 0
    images_checked: int = 0
    forms_checked: int = 0
    headings_outline: List[HeadingNode] = Field(default_factory=list)
    contrast_checks: List[ContrastSample] = Field(default_factory=list)
    violations: List[A11yViolation] = Field(default_factory=list)
    ai_summary: str = ""
    ai_source: str = "Deterministic Fallback"
    engine_notes: List[str] = Field(default_factory=list)


# ---------------------------------------------------------------------------
# Built-In Realistic Demo Web Pages
# ---------------------------------------------------------------------------
DEMO_PAGES: Dict[str, Dict[str, str]] = {
    "Inaccessible ERP Purchase Portal (Before Fix)": {
        "label": "demo://erp-purchase-portal-v1.html",
        "description": (
            "Manufacturing ERP Purchase Order approval page containing intentional WCAG 2.1 AA "
            "violations: missing image alt text, unlabeled inputs, low contrast text, skipped headings, "
            "empty icon button, non-semantic clickable div, and missing lang/main landmarks."
        ),
        "html": """<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  <style>
    body { font-family: Arial, sans-serif; background-color: #ffffff; color: #1e293b; margin: 20px; }
    .muted-note { color: #9ca3af; background-color: #ffffff; font-size: 14px; }
    .ghost-badge { color: #cbd5e1; background-color: #f8fafc; font-size: 13px; padding: 4px 8px; }
    .fake-btn { display: inline-block; background-color: #2563eb; color: #ffffff; padding: 8px 14px; cursor: pointer; }
  </style>
</head>
<body>
  <div class="header">
    <h1>Manufacturing ERP — Purchase Order Portal</h1>
    <img src="/assets/cnc-spindle-assembly.png" width="320">
    <img src="/assets/hero_banner.jpg" alt="IMG_4029.jpg" width="240">
  </div>

  <div class="content">
    <h3>Pending Purchase Order Review</h3>
    <p class="muted-note">Last synchronized with Plant-02 stores at 09:15 IST. Verify lead times before release.</p>
    <span class="ghost-badge">Priority: Urgent Replenishment</span>

    <form id="po-search-form">
      <input type="text" id="po-number" placeholder="Enter PO Number (e.g. PO-1045)">
      <select id="plant-select">
        <option value="HYD">Hyderabad Plant</option>
        <option value="CHE">Chennai Plant</option>
      </select>
      <button type="submit" class="icon-btn">🔍</button>
    </form>

    <p>To inspect the vendor quote PDF, <a href="/quotes/PO-1045.pdf">click here</a>.</p>

    <table border="1" cellpadding="6">
      <tr>
        <td>PO-1045</td>
        <td>Precision Spindle Bearing</td>
        <td>40 Nos</td>
        <td style="color: #b0b8c1; background-color: #ffffff;">Pending Approval</td>
      </tr>
    </table>

    <div class="fake-btn" onclick="approvePurchaseOrder('PO-1045')">Approve PO-1045</div>
  </div>
</body>
</html>""",
    },
    "WCAG 2.1 AA Compliant ERP Portal (After Fix)": {
        "label": "demo://erp-purchase-portal-wcag-aa.html",
        "description": (
            "Remediated version of the exact same ERP Purchase Portal meeting WCAG 2.1 AA: "
            "valid lang & title, descriptive alt text, explicit form labels, >= 4.5:1 contrast, "
            "proper h1->h2 hierarchy, semantic <main>, <th> headers, and real <button> controls."
        ),
        "html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Manufacturing ERP — Purchase Order Portal</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #ffffff; color: #0f172a; margin: 20px; }
    .muted-note { color: #475569; background-color: #ffffff; font-size: 14px; }
    .status-badge { color: #1e3a8a; background-color: #dbeafe; font-size: 13px; padding: 4px 8px; }
    .primary-btn { background-color: #1d4ed8; color: #ffffff; padding: 8px 14px; border: none; cursor: pointer; }
  </style>
</head>
<body>
  <header>
    <h1>Manufacturing ERP — Purchase Order Portal</h1>
    <img src="/assets/cnc-spindle-assembly.png" alt="CNC spindle assembly technical preview for PO-1045" width="320">
    <img src="/assets/hero_banner.jpg" alt="" role="presentation" width="240">
  </header>

  <main>
    <h2>Pending Purchase Order Review</h2>
    <p class="muted-note">Last synchronized with Plant-02 stores at 09:15 IST. Verify lead times before release.</p>
    <span class="status-badge">Priority: Urgent Replenishment</span>

    <form id="po-search-form">
      <label for="po-number">Purchase Order Number</label>
      <input type="text" id="po-number" placeholder="e.g. PO-1045">

      <label for="plant-select">Manufacturing Plant</label>
      <select id="plant-select">
        <option value="HYD">Hyderabad Plant</option>
        <option value="CHE">Chennai Plant</option>
      </select>

      <button type="submit" aria-label="Search purchase orders">Search</button>
    </form>

    <p><a href="/quotes/PO-1045.pdf">Inspect Vendor Quote PDF for PO-1045</a></p>

    <table border="1" cellpadding="6">
      <thead>
        <tr>
          <th scope="col">PO Number</th>
          <th scope="col">Item Description</th>
          <th scope="col">Quantity</th>
          <th scope="col">Status</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>PO-1045</td>
          <td>Precision Spindle Bearing</td>
          <td>40 Nos</td>
          <td style="color: #334155; background-color: #ffffff;">Pending Approval</td>
        </tr>
      </tbody>
    </table>

    <button type="button" class="primary-btn" onclick="approvePurchaseOrder('PO-1045')">
      Approve PO-1045
    </button>
  </main>
</body>
</html>""",
    },
    "E-Commerce Checkout Page (Contrast & Form Issues)": {
        "label": "demo://ecommerce-checkout-audit.html",
        "description": (
            "Checkout form with pale error text, unlabeled credit card/shipping inputs, "
            "missing product thumbnail alt descriptions, and non-semantic submit div."
        ),
        "html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Express Checkout</title>
  <style>
    body { background-color: #ffffff; color: #111827; font-family: sans-serif; }
    .promo-hint { color: #a3a3a3; background-color: #ffffff; font-size: 13px; }
    .warn-pill { color: #facc15; background-color: #ffffff; font-size: 14px; }
  </style>
</head>
<body>
  <main>
    <h1>Checkout Summary</h1>
    <h4>Shipping Information</h4>
    <img src="/img/servo-motor.png">
    <p class="promo-hint">Enter corporate GST code to unlock industrial billing discounts.</p>
    <p class="warn-pill">Only 2 units remaining in stock!</p>
    <form>
      <input type="email" id="cust-email" placeholder="Billing Email">
      <input type="text" id="gst-code" placeholder="GSTIN">
      <button type="button"></button>
    </form>
    <div onclick="placeOrder()">Complete Purchase</div>
  </main>
</body>
</html>""",
    },
}


# ---------------------------------------------------------------------------
# WCAG 2.1 Color Contrast Mathematics
# ---------------------------------------------------------------------------
def parse_css_color(color_str: Optional[str]) -> Optional[Tuple[int, int, int]]:
    """Parse #RGB, #RRGGBB, rgb(r,g,b), rgba(r,g,b,a), or standard CSS named color."""
    if not color_str:
        return None
    raw = color_str.strip().lower().rstrip(";").strip()
    if raw in NAMED_COLORS:
        raw = NAMED_COLORS[raw]

    hex_match = re.fullmatch(r"#([0-9a-f]{3}|[0-9a-f]{6})", raw)
    if hex_match:
        h = hex_match.group(1)
        if len(h) == 3:
            h = "".join(ch * 2 for ch in h)
        return int(h[0:2], 16), int(h[2:4], 16), int(h[4:6], 16)

    rgb_match = re.fullmatch(
        r"rgba?\(\s*(\d{1,3})\s*,\s*(\d{1,3})\s*,\s*(\d{1,3})(?:\s*,\s*[\d.]+)?\s*\)",
        raw,
    )
    if rgb_match:
        r, g, b = (min(255, int(rgb_match.group(i))) for i in (1, 2, 3))
        return r, g, b

    return None


def rgb_to_hex(rgb: Tuple[int, int, int]) -> str:
    return f"#{rgb[0]:02x}{rgb[1]:02x}{rgb[2]:02x}"


def relative_luminance(rgb: Tuple[int, int, int]) -> float:
    """Compute W3C WCAG 2.1 relative luminance for an sRGB triplet."""
    channels = []
    for c in rgb:
        srgb = c / 255.0
        if srgb <= 0.03928:
            channels.append(srgb / 12.92)
        else:
            channels.append(((srgb + 0.055) / 1.055) ** 2.4)
    return 0.2126 * channels[0] + 0.7152 * channels[1] + 0.0722 * channels[2]


def calculate_contrast_ratio(
    fg_rgb: Tuple[int, int, int], bg_rgb: Tuple[int, int, int]
) -> float:
    """Compute WCAG 2.1 contrast ratio in range [1.0, 21.0]."""
    l1 = relative_luminance(fg_rgb)
    l2 = relative_luminance(bg_rgb)
    lighter = max(l1, l2)
    darker = min(l1, l2)
    return round((lighter + 0.05) / (darker + 0.05), 2)


def suggest_accessible_foreground(
    fg_rgb: Tuple[int, int, int],
    bg_rgb: Tuple[int, int, int],
    target_ratio: float = 4.5,
) -> str:
    """Darken or lighten foreground color toward black/white until WCAG target ratio is met."""
    bg_lum = relative_luminance(bg_rgb)
    # Decide whether dark text or light text gives higher contrast against bg
    target_rgb = (0, 0, 0) if bg_lum > 0.179 else (255, 255, 255)
    for step in range(1, 26):
        t = step / 25.0
        cand = (
            int(round(fg_rgb[0] + (target_rgb[0] - fg_rgb[0]) * t)),
            int(round(fg_rgb[1] + (target_rgb[1] - fg_rgb[1]) * t)),
            int(round(fg_rgb[2] + (target_rgb[2] - fg_rgb[2]) * t)),
        )
        if calculate_contrast_ratio(cand, bg_rgb) >= target_ratio:
            return rgb_to_hex(cand)
    return rgb_to_hex(target_rgb)


def parse_inline_style(style_str: str) -> Dict[str, str]:
    styles: Dict[str, str] = {}
    for decl in style_str.split(";"):
        if ":" in decl:
            k, v = decl.split(":", 1)
            styles[k.strip().lower()] = v.strip()
    return styles


def parse_style_blocks(html_text: str) -> Dict[str, Dict[str, str]]:
    """Extract simple CSS selector -> property map from <style> blocks."""
    rules: Dict[str, Dict[str, str]] = {}
    for style_body in re.findall(
        r"<style[^>]*>(.*?)</style>", html_text, flags=re.IGNORECASE | re.DOTALL
    ):
        cleaned = re.sub(r"/\*.*?\*/", "", style_body, flags=re.DOTALL)
        for sel_group, body in re.findall(r"([^{]+)\{([^}]*)\}", cleaned):
            decls = parse_inline_style(body)
            for sel in sel_group.split(","):
                s = sel.strip().lower()
                if s:
                    rules.setdefault(s, {}).update(decls)
    return rules


def is_large_font(style_map: Dict[str, str], tag: str) -> bool:
    """WCAG large text: >= 24px (18pt) normal or >= 18.66px (14pt) bold."""
    if tag in {"h1", "h2"}:
        return True
    size_str = style_map.get("font-size", "").lower().strip()
    weight_str = style_map.get("font-weight", "").lower().strip()
    is_bold = weight_str in {"bold", "700", "800", "900"} or tag in {"h3", "strong", "b"}
    px_val: Optional[float] = None
    m_px = re.search(r"([\d.]+)\s*px", size_str)
    m_pt = re.search(r"([\d.]+)\s*pt", size_str)
    if m_px:
        px_val = float(m_px.group(1))
    elif m_pt:
        px_val = float(m_pt.group(1)) * 1.3333
    if px_val is None:
        return False
    return px_val >= 24.0 or (is_bold and px_val >= 18.66)


# ---------------------------------------------------------------------------
# Lightweight DOM Collector (stdlib HTMLParser — zero broken deps)
# ---------------------------------------------------------------------------
class DOMNode:
    def __init__(self, tag: str, attrs: Dict[str, Optional[str]], line: int) -> None:
        self.tag = tag.lower()
        self.attrs = {k.lower(): v for k, v in attrs.items()}
        self.line = line
        self.text_parts: List[str] = []
        self.children: List["DOMNode"] = []
        self.parent: Optional["DOMNode"] = None

    @property
    def text(self) -> str:
        return " ".join(" ".join(self.text_parts).split()).strip()

    @property
    def full_text(self) -> str:
        chunks = list(self.text_parts)
        for ch in self.children:
            if ch.full_text:
                chunks.append(ch.full_text)
        return " ".join(" ".join(chunks).split()).strip()

    def selector(self) -> str:
        sel = self.tag
        if self.attrs.get("id"):
            sel += f"#{self.attrs['id']}"
        elif self.attrs.get("class"):
            first_cls = self.attrs["class"].strip().split()[0]
            sel += f".{first_cls}"
        return sel

    def opening_html(self) -> str:
        attr_bits = []
        for k, v in self.attrs.items():
            if v is None:
                attr_bits.append(k)
            else:
                attr_bits.append(f'{k}="{html_lib.escape(v, quote=True)}"')
        attr_str = (" " + " ".join(attr_bits)) if attr_bits else ""
        if self.tag in {"img", "input", "meta", "br", "hr", "link"}:
            return f"<{self.tag}{attr_str}>"
        inner = self.full_text[:80]
        return f"<{self.tag}{attr_str}>{html_lib.escape(inner)}</{self.tag}>"


VOID_TAGS = {"area", "base", "br", "col", "embed", "hr", "img", "input", "link", "meta", "param", "source", "track", "wbr"}


class A11yDOMParser(HTMLParser):
    def __init__(self) -> None:
        super().__init__(convert_charrefs=True)
        self.root = DOMNode("document", {}, 0)
        self.stack: List[DOMNode] = [self.root]
        self.all_nodes: List[DOMNode] = []

    def handle_starttag(self, tag: str, attrs: List[Tuple[str, Optional[str]]]) -> None:
        line, _ = self.getpos()
        node = DOMNode(tag, dict(attrs), line)
        parent = self.stack[-1]
        node.parent = parent
        parent.children.append(node)
        self.all_nodes.append(node)
        if tag.lower() not in VOID_TAGS:
            self.stack.append(node)

    def handle_startendtag(self, tag: str, attrs: List[Tuple[str, Optional[str]]]) -> None:
        line, _ = self.getpos()
        node = DOMNode(tag, dict(attrs), line)
        parent = self.stack[-1]
        node.parent = parent
        parent.children.append(node)
        self.all_nodes.append(node)

    def handle_endtag(self, tag: str) -> None:
        t = tag.lower()
        for idx in range(len(self.stack) - 1, 0, -1):
            if self.stack[idx].tag == t:
                self.stack = self.stack[:idx]
                break

    def handle_data(self, data: str) -> None:
        if self.stack:
            self.stack[-1].text_parts.append(data)


# ---------------------------------------------------------------------------
# Built-In WCAG 2.1 AA Static DOM + CSS Contrast Engine
# ---------------------------------------------------------------------------
def _resolve_node_styles(
    node: DOMNode, css_rules: Dict[str, Dict[str, str]]
) -> Dict[str, str]:
    merged: Dict[str, str] = {}
    # Inherit body default background/color
    if "body" in css_rules:
        merged.update(css_rules["body"])
    if node.tag in css_rules:
        merged.update(css_rules[node.tag])
    cls_str = node.attrs.get("class") or ""
    for cls in cls_str.split():
        if f".{cls.lower()}" in css_rules:
            merged.update(css_rules[f".{cls.lower()}"])
    if node.attrs.get("id"):
        id_key = f"#{node.attrs['id'].lower()}"
        if id_key in css_rules:
            merged.update(css_rules[id_key])
    if node.attrs.get("style"):
        merged.update(parse_inline_style(node.attrs["style"] or ""))
    return merged


def _has_ancestor_tag(node: DOMNode, tag_name: str) -> bool:
    cur = node.parent
    while cur is not None:
        if cur.tag == tag_name:
            return True
        cur = cur.parent
    return False


def _strip_emoji_and_symbols(text: str) -> str:
    return re.sub(r"[^A-Za-z0-9]+", "", text).strip()


def run_builtin_wcag_audit(
    html_content: str,
    target_label: str,
    source_type: str = "HTML",
    engine_label: str = "Built-In WCAG 2.1 AA DOM + CSS Contrast Engine",
    engine_notes: Optional[List[str]] = None,
) -> A11yScanReport:
    parser = A11yDOMParser()
    parser.feed(html_content)
    nodes = parser.all_nodes
    css_rules = parse_style_blocks(html_content)

    violations: List[A11yViolation] = []
    headings_outline: List[HeadingNode] = []
    contrast_checks: List[ContrastSample] = []
    v_counter = 0

    def add_violation(
        rule_id: str,
        wcag_criterion: str,
        wcag_level: str,
        pour_principle: str,
        severity: str,
        element_selector: str,
        line_number: int,
        offending_html: str,
        issue_summary: str,
        impact_on_users: str,
        fix_recommendation: str,
        corrected_html_snippet: str,
        measured_value: str = "",
    ) -> None:
        nonlocal v_counter
        v_counter += 1
        violations.append(
            A11yViolation(
                violation_id=f"A11Y-{v_counter:03d}",
                rule_id=rule_id,
                wcag_criterion=wcag_criterion,
                wcag_level=wcag_level,
                pour_principle=pour_principle,
                severity=severity,
                element_selector=element_selector,
                line_number=line_number,
                offending_html=offending_html,
                issue_summary=issue_summary,
                impact_on_users=impact_on_users,
                fix_recommendation=fix_recommendation,
                corrected_html_snippet=corrected_html_snippet,
                measured_value=measured_value,
            )
        )

    # 1. Check <html lang="..."> (WCAG 3.1.1)
    html_nodes = [n for n in nodes if n.tag == "html"]
    if html_nodes:
        hnode = html_nodes[0]
        lang_val = (hnode.attrs.get("lang") or "").strip()
        if not lang_val:
            add_violation(
                rule_id="html-has-lang",
                wcag_criterion="3.1.1 Language of Page",
                wcag_level="A",
                pour_principle="Understandable",
                severity="SERIOUS",
                element_selector="html",
                line_number=hnode.line,
                offending_html="<html>",
                issue_summary="The <html> element is missing a valid lang attribute.",
                impact_on_users="Screen readers cannot automatically select the right pronunciation voice profile.",
                fix_recommendation='Add a valid BCP 47 language code such as lang="en" to the root <html> element.',
                corrected_html_snippet='<html lang="en">',
                measured_value="lang attribute missing",
            )

    # 2. Check <title> (WCAG 2.4.2)
    title_nodes = [n for n in nodes if n.tag == "title"]
    if not title_nodes or not title_nodes[0].full_text:
        head_line = next((n.line for n in nodes if n.tag == "head"), 1)
        add_violation(
            rule_id="document-title",
            wcag_criterion="2.4.2 Page Titled",
            wcag_level="A",
            pour_principle="Operable",
            severity="SERIOUS",
            element_selector="head > title",
            line_number=head_line,
            offending_html="<head> <!-- missing <title> --> </head>",
            issue_summary="Document is missing a descriptive <title> element.",
            impact_on_users="Screen reader users and tab-switchers cannot identify the purpose of the page.",
            fix_recommendation="Add a concise, unique <title> inside <head> describing the page purpose.",
            corrected_html_snippet="<title>Manufacturing ERP — Purchase Order Portal</title>",
            measured_value="No <title> found",
        )

    # 3. Check <meta name="viewport"> zoom lockout (WCAG 1.4.4)
    for n in nodes:
        if n.tag == "meta" and (n.attrs.get("name") or "").lower() == "viewport":
            content = (n.attrs.get("content") or "").lower()
            if "user-scalable=no" in content or re.search(r"maximum-scale\s*=\s*1(\.0)?\b", content):
                add_violation(
                    rule_id="meta-viewport",
                    wcag_criterion="1.4.4 Resize Text",
                    wcag_level="AA",
                    pour_principle="Perceivable",
                    severity="SERIOUS",
                    element_selector='meta[name="viewport"]',
                    line_number=n.line,
                    offending_html=n.opening_html(),
                    issue_summary="Viewport meta tag disables pinch-to-zoom text scaling.",
                    impact_on_users="Low-vision mobile users cannot zoom up to 200% to read small text.",
                    fix_recommendation="Remove user-scalable=no and maximum-scale=1 from the viewport meta tag.",
                    corrected_html_snippet='<meta name="viewport" content="width=device-width, initial-scale=1">',
                    measured_value=content,
                )

    # 4. Check <main> landmark (WCAG 1.3.1)
    has_main = any(
        n.tag == "main" or (n.attrs.get("role") or "").lower() == "main"
        for n in nodes
    )
    if not has_main:
        body_line = next((n.line for n in nodes if n.tag == "body"), 1)
        add_violation(
            rule_id="landmark-one-main",
            wcag_criterion="1.3.1 Info and Relationships",
            wcag_level="A",
            pour_principle="Perceivable",
            severity="MODERATE",
            element_selector="body",
            line_number=body_line,
            offending_html='<div class="content">...</div>',
            issue_summary="Page does not contain a <main> landmark region.",
            impact_on_users="Keyboard and assistive-technology users cannot jump directly past navigation to main content.",
            fix_recommendation="Wrap the primary page content inside a semantic <main> element.",
            corrected_html_snippet="<main>\n  <!-- Primary page content -->\n</main>",
            measured_value="0 <main> landmarks",
        )

    # 5. Check Images (WCAG 1.1.1)
    images_checked = 0
    for n in nodes:
        if n.tag != "img":
            continue
        images_checked += 1
        src = n.attrs.get("src") or "image.png"
        has_alt = "alt" in n.attrs
        alt_val = (n.attrs.get("alt") or "").strip()
        role_val = (n.attrs.get("role") or "").lower()
        aria_hidden = (n.attrs.get("aria-hidden") or "").lower() == "true"

        if not has_alt and not aria_hidden and role_val not in {"presentation", "none"}:
            suggested_desc = (
                os.path.splitext(os.path.basename(src))[0]
                .replace("-", " ")
                .replace("_", " ")
                .strip()
                .title()
                or "Informative visual diagram"
            )
            add_violation(
                rule_id="image-alt",
                wcag_criterion="1.1.1 Non-text Content",
                wcag_level="A",
                pour_principle="Perceivable",
                severity="CRITICAL",
                element_selector=f'img[src="{src}"]',
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary=f'Image "{src}" has no alternative text (missing alt attribute).',
                impact_on_users="Screen readers either skip the image or read the raw file path aloud, leaving blind users without context.",
                fix_recommendation="Add a concise, descriptive alt attribute explaining the image's meaning (or alt=\"\" if purely decorative).",
                corrected_html_snippet=f'<img src="{html_lib.escape(src, quote=True)}" alt="{html_lib.escape(suggested_desc, quote=True)}">',
                measured_value="alt attribute absent",
            )
        elif has_alt and re.search(r"\.(png|jpe?g|gif|webp|svg)$", alt_val, flags=re.IGNORECASE):
            add_violation(
                rule_id="image-alt-filename",
                wcag_criterion="1.1.1 Non-text Content",
                wcag_level="A",
                pour_principle="Perceivable",
                severity="MODERATE",
                element_selector=f'img[src="{src}"]',
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary=f'Image alt text "{alt_val}" is a raw filename rather than a human description.',
                impact_on_users="Screen reader users hear meaningless camera or file names instead of meaningful content.",
                fix_recommendation='Replace filename alt text with a meaningful description, or use alt="" role="presentation" if decorative.',
                corrected_html_snippet=f'<img src="{html_lib.escape(src, quote=True)}" alt="" role="presentation">',
                measured_value=f'alt="{alt_val}"',
            )

    # 6. Check Form Labels (WCAG 1.3.1 / 3.3.2 / 4.1.2)
    label_fors = {
        (n.attrs.get("for") or "").strip()
        for n in nodes
        if n.tag == "label" and (n.attrs.get("for") or "").strip()
    }
    forms_checked = 0
    for n in nodes:
        if n.tag not in {"input", "select", "textarea"}:
            continue
        input_type = (n.attrs.get("type") or "text").lower()
        if n.tag == "input" and input_type in {"hidden", "submit", "button", "reset", "image"}:
            continue
        forms_checked += 1
        elem_id = (n.attrs.get("id") or "").strip()
        aria_label = (n.attrs.get("aria-label") or "").strip()
        aria_labelledby = (n.attrs.get("aria-labelledby") or "").strip()
        wrapped_in_label = _has_ancestor_tag(n, "label")
        has_explicit_label = bool(elem_id and elem_id in label_fors)

        if not (has_explicit_label or wrapped_in_label or aria_label or aria_labelledby):
            placeholder = (n.attrs.get("placeholder") or elem_id or f"{n.tag} field").strip()
            clean_id = elem_id or f"field-{forms_checked}"
            readable_label = (
                re.sub(r"[-_]+", " ", clean_id).title()
                if elem_id
                else placeholder
            )
            add_violation(
                rule_id="label",
                wcag_criterion="1.3.1 Info and Relationships / 3.3.2 Labels",
                wcag_level="A",
                pour_principle="Understandable",
                severity="CRITICAL",
                element_selector=n.selector(),
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary=f"Form control <{n.tag}> ({n.selector()}) has no programmatic <label> or aria-label.",
                impact_on_users="Screen reader users hear only 'edit text' without knowing what data to type; placeholders vanish on focus.",
                fix_recommendation=f'Associate a visible <label for="{clean_id}"> element with the form control.',
                corrected_html_snippet=(
                    f'<label for="{html_lib.escape(clean_id, quote=True)}">{html_lib.escape(readable_label)}</label>\n'
                    f"{n.opening_html()}"
                ),
                measured_value="No <label for> / aria-label",
            )

    # 7. Check Headings Hierarchy (WCAG 1.3.1 / 2.4.6)
    heading_nodes = [n for n in nodes if re.fullmatch(r"h[1-6]", n.tag)]
    prev_level: Optional[int] = None
    h1_count = 0
    for hn in heading_nodes:
        lvl = int(hn.tag[1])
        txt = hn.full_text
        if lvl == 1:
            h1_count += 1
        skipped_from: Optional[int] = None
        if prev_level is not None and lvl > prev_level + 1:
            skipped_from = prev_level
            expected_tag = f"h{prev_level + 1}"
            add_violation(
                rule_id="heading-order",
                wcag_criterion="1.3.1 Info and Relationships / 2.4.6 Headings",
                wcag_level="AA",
                pour_principle="Operable",
                severity="MODERATE",
                element_selector=hn.selector(),
                line_number=hn.line,
                offending_html=hn.opening_html(),
                issue_summary=f"Heading level skipped from <h{prev_level}> directly to <h{lvl}> (missing <{expected_tag}>).",
                impact_on_users="Screen reader users who navigate by heading outline lose the logical section hierarchy.",
                fix_recommendation=f"Change <h{lvl}> to <{expected_tag}> to preserve sequential heading nesting (use CSS for visual font size).",
                corrected_html_snippet=f"<{expected_tag}>{html_lib.escape(txt or 'Section Heading')}</{expected_tag}>",
                measured_value=f"h{prev_level} -> h{lvl}",
            )
        if not txt:
            add_violation(
                rule_id="empty-heading",
                wcag_criterion="2.4.6 Headings and Labels",
                wcag_level="AA",
                pour_principle="Operable",
                severity="MODERATE",
                element_selector=hn.selector(),
                line_number=hn.line,
                offending_html=hn.opening_html(),
                issue_summary=f"Heading element <h{lvl}> contains no visible text.",
                impact_on_users="Screen readers announce an empty heading landmark, confusing page navigation.",
                fix_recommendation="Add descriptive heading text or remove the empty heading element.",
                corrected_html_snippet=f"<h{lvl}>Section Title</h{lvl}>",
                measured_value="Empty heading",
            )
        headings_outline.append(
            HeadingNode(level=lvl, text=txt or "(empty)", line_number=hn.line, skipped_from=skipped_from)
        )
        prev_level = lvl

    if h1_count == 0:
        add_violation(
            rule_id="page-has-heading-one",
            wcag_criterion="1.3.1 Info and Relationships",
            wcag_level="A",
            pour_principle="Operable",
            severity="MODERATE",
            element_selector="body",
            line_number=1,
            offending_html="<body> <!-- missing <h1> --> </body>",
            issue_summary="Page is missing a primary <h1> heading.",
            impact_on_users="Assistive technologies cannot identify the primary topic of the page.",
            fix_recommendation="Add a single descriptive <h1> heading at the top of the main page content.",
            corrected_html_snippet="<h1>Page Primary Heading</h1>",
            measured_value="0 <h1> elements",
        )

    # 8. Check Empty / Icon-Only Buttons (WCAG 4.1.2)
    for n in nodes:
        if n.tag != "button":
            continue
        aria_label = (n.attrs.get("aria-label") or "").strip()
        aria_labelledby = (n.attrs.get("aria-labelledby") or "").strip()
        title_attr = (n.attrs.get("title") or "").strip()
        visible_alnum = _strip_emoji_and_symbols(n.full_text)
        if not (visible_alnum or aria_label or aria_labelledby or title_attr):
            add_violation(
                rule_id="button-name",
                wcag_criterion="4.1.2 Name, Role, Value",
                wcag_level="A",
                pour_principle="Robust",
                severity="CRITICAL",
                element_selector=n.selector(),
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary="Button lacks an accessible text label (empty or icon/emoji only).",
                impact_on_users="Screen readers announce only 'button' without telling users what action clicking it triggers.",
                fix_recommendation="Provide visible text inside the <button> or add a descriptive aria-label attribute.",
                corrected_html_snippet='<button type="submit" aria-label="Search purchase orders">Search</button>',
                measured_value=f'text="{n.full_text}"',
            )

    # 9. Check Links (WCAG 2.4.4)
    for n in nodes:
        if n.tag != "a":
            continue
        txt = n.full_text.strip()
        aria_label = (n.attrs.get("aria-label") or "").strip()
        href = n.attrs.get("href") or "#"
        effective_name = (aria_label or txt).strip()
        if not effective_name:
            add_violation(
                rule_id="link-name",
                wcag_criterion="2.4.4 Link Purpose (In Context)",
                wcag_level="A",
                pour_principle="Operable",
                severity="CRITICAL",
                element_selector=n.selector(),
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary="Anchor <a> element has no discernible link text.",
                impact_on_users="Screen reader users hear 'link' with no destination description.",
                fix_recommendation="Add descriptive link text explaining where the link navigates.",
                corrected_html_snippet=f'<a href="{html_lib.escape(href, quote=True)}">Open Document Details</a>',
                measured_value="Empty link text",
            )
        elif effective_name.lower() in GENERIC_LINK_TEXTS:
            add_violation(
                rule_id="link-purpose-generic",
                wcag_criterion="2.4.4 Link Purpose (In Context)",
                wcag_level="A",
                pour_principle="Operable",
                severity="SERIOUS",
                element_selector=n.selector(),
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary=f'Link text "{effective_name}" is ambiguous out of context.',
                impact_on_users="Screen reader users scanning the links list hear 'click here' without knowing the destination.",
                fix_recommendation="Replace generic link text with a specific description of the target resource.",
                corrected_html_snippet=f'<a href="{html_lib.escape(href, quote=True)}">Inspect Vendor Quote PDF for PO-1045</a>',
                measured_value=f'text="{effective_name}"',
            )

    # 10. Check Non-Semantic Clickable <div> / <span> (WCAG 2.1.1 / 4.1.2)
    for n in nodes:
        if n.tag in {"div", "span"} and "onclick" in n.attrs:
            role_val = (n.attrs.get("role") or "").lower()
            tabindex = n.attrs.get("tabindex")
            if role_val != "button" or tabindex is None:
                onclick_val = n.attrs.get("onclick") or ""
                btn_label = n.full_text or "Perform Action"
                add_violation(
                    rule_id="interactive-div-onclick",
                    wcag_criterion="2.1.1 Keyboard / 4.1.2 Name, Role, Value",
                    wcag_level="A",
                    pour_principle="Operable",
                    severity="CRITICAL",
                    element_selector=n.selector(),
                    line_number=n.line,
                    offending_html=n.opening_html(),
                    issue_summary=f"Clickable <{n.tag} onclick> is not keyboard-focusable or exposed as a semantic button.",
                    impact_on_users="Keyboard-only and switch-device users cannot Tab to or press Enter/Space to activate this action.",
                    fix_recommendation=f"Replace <{n.tag} onclick> with a native <button type=\"button\"> element so keyboard focus and Enter/Space activation work automatically.",
                    corrected_html_snippet=(
                        f'<button type="button" onclick="{html_lib.escape(onclick_val, quote=True)}">'
                        f"{html_lib.escape(btn_label)}</button>"
                    ),
                    measured_value="Missing native <button> / tabindex",
                )

    # 11. Check Data Tables for <th> headers (WCAG 1.3.1)
    for n in nodes:
        if n.tag != "table":
            continue
        descendants: List[DOMNode] = []
        queue = list(n.children)
        while queue:
            cur = queue.pop(0)
            descendants.append(cur)
            queue.extend(cur.children)
        has_th = any(d.tag == "th" for d in descendants)
        has_td = any(d.tag == "td" for d in descendants)
        if has_td and not has_th:
            add_violation(
                rule_id="table-headers",
                wcag_criterion="1.3.1 Info and Relationships",
                wcag_level="A",
                pour_principle="Perceivable",
                severity="MODERATE",
                element_selector=n.selector(),
                line_number=n.line,
                offending_html="<table><tr><td>...</td></tr></table>",
                issue_summary="Data <table> is missing <th> column header cells.",
                impact_on_users="Screen readers cannot announce which column each data cell belongs to when navigating table rows.",
                fix_recommendation='Add a <thead> row with <th scope="col"> headers for every column.',
                corrected_html_snippet=(
                    '<thead><tr><th scope="col">PO Number</th><th scope="col">Item</th>'
                    '<th scope="col">Qty</th><th scope="col">Status</th></tr></thead>'
                ),
                measured_value="0 <th> elements",
            )

    # 12. Check Color Contrast (WCAG 1.4.3 AA)
    text_tags = {"p", "span", "a", "td", "th", "li", "button", "label", "h1", "h2", "h3", "h4", "h5", "h6", "div"}
    body_style = css_rules.get("body", {})
    default_bg = parse_css_color(body_style.get("background-color")) or (255, 255, 255)
    default_fg = parse_css_color(body_style.get("color")) or (17, 24, 39)

    for n in nodes:
        if n.tag not in text_tags:
            continue
        own_text = n.text
        if not own_text:
            continue
        # Only audit nodes that carry an explicit style/class color rule (avoids false noise on neutral containers)
        has_explicit_style = bool(n.attrs.get("style")) or any(
            f".{c.lower()}" in css_rules for c in (n.attrs.get("class") or "").split()
        )
        if not has_explicit_style:
            continue
        resolved = _resolve_node_styles(n, css_rules)
        fg_rgb = parse_css_color(resolved.get("color")) or default_fg
        bg_rgb = parse_css_color(resolved.get("background-color")) or default_bg
        ratio = calculate_contrast_ratio(fg_rgb, bg_rgb)
        large = is_large_font(resolved, n.tag)
        threshold = 3.0 if large else 4.5
        passed = ratio >= threshold
        suggested_fg = (
            rgb_to_hex(fg_rgb)
            if passed
            else suggest_accessible_foreground(fg_rgb, bg_rgb, threshold)
        )
        sample = ContrastSample(
            element_selector=n.selector(),
            text_preview=own_text[:55],
            fg_hex=rgb_to_hex(fg_rgb),
            bg_hex=rgb_to_hex(bg_rgb),
            contrast_ratio=ratio,
            is_large_text=large,
            threshold=threshold,
            passed=passed,
            suggested_fg_hex=suggested_fg,
        )
        contrast_checks.append(sample)

        if not passed:
            sev = "CRITICAL" if ratio < 2.0 else "SERIOUS"
            add_violation(
                rule_id="color-contrast",
                wcag_criterion="1.4.3 Contrast (Minimum)",
                wcag_level="AA",
                pour_principle="Perceivable",
                severity=sev,
                element_selector=n.selector(),
                line_number=n.line,
                offending_html=n.opening_html(),
                issue_summary=(
                    f"Low text contrast ratio {ratio:.2f}:1 ({sample.fg_hex} on {sample.bg_hex}); "
                    f"WCAG AA requires >= {threshold:.1f}:1."
                ),
                impact_on_users="Low-vision users, older readers, and users in bright plant lighting struggle to read faded text.",
                fix_recommendation=(
                    f"Change foreground color from {sample.fg_hex} to {suggested_fg} (or darker) "
                    f"against {sample.bg_hex} to achieve >= {threshold:.1f}:1 WCAG AA contrast."
                ),
                corrected_html_snippet=(
                    f'<{n.tag} style="color: {suggested_fg}; background-color: {sample.bg_hex};">'
                    f"{html_lib.escape(own_text[:70])}</{n.tag}>"
                ),
                measured_value=f"{ratio:.2f}:1 (req >= {threshold:.1f}:1)",
            )

    return _finalize_report(
        target_label=target_label,
        source_type=source_type,
        engine_used=engine_label,
        violations=violations,
        elements_audited=len(nodes),
        images_checked=images_checked,
        forms_checked=forms_checked,
        headings_outline=headings_outline,
        contrast_checks=contrast_checks,
        engine_notes=engine_notes or [],
    )


def _finalize_report(
    target_label: str,
    source_type: str,
    engine_used: str,
    violations: List[A11yViolation],
    elements_audited: int,
    images_checked: int,
    forms_checked: int,
    headings_outline: List[HeadingNode],
    contrast_checks: List[ContrastSample],
    engine_notes: List[str],
) -> A11yScanReport:
    # Sort violations by severity order
    rank = {s: i for i, s in enumerate(SEVERITY_ORDER)}
    violations.sort(key=lambda v: (rank.get(v.severity, 99), v.line_number, v.rule_id))

    sev_counts = {s: 0 for s in SEVERITY_ORDER}
    pour_counts = {p: 0 for p in POUR_PRINCIPLES}
    penalty = 0
    for v in violations:
        sev_counts[v.severity] = sev_counts.get(v.severity, 0) + 1
        pour_counts[v.pour_principle] = pour_counts.get(v.pour_principle, 0) + 1
        penalty += SEVERITY_WEIGHTS.get(v.severity, 3)

    score = max(0.0, round(100.0 - penalty, 1))
    if sev_counts["CRITICAL"] == 0 and sev_counts["SERIOUS"] == 0 and score >= 90.0:
        status = "WCAG 2.1 AA PASS"
    elif sev_counts["CRITICAL"] == 0 and score >= 65.0:
        status = "NEEDS REMEDIATION"
    else:
        status = "NON-COMPLIANT"

    scan_id = f"A11Y-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"
    return A11yScanReport(
        scan_id=scan_id,
        target_label=target_label,
        source_type=source_type,
        engine_used=engine_used,
        scanned_at=datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC"),
        accessibility_score=score,
        compliance_status=status,
        total_violations=len(violations),
        severity_counts=sev_counts,
        pour_counts=pour_counts,
        elements_audited=elements_audited,
        images_checked=images_checked,
        forms_checked=forms_checked,
        headings_outline=headings_outline,
        contrast_checks=contrast_checks,
        violations=violations,
        engine_notes=engine_notes,
    )


# ---------------------------------------------------------------------------
# Live URL Scanner (Playwright + axe-core with graceful HTTP fallback)
# ---------------------------------------------------------------------------
def _map_axe_impact(impact: Optional[str]) -> str:
    m = {"critical": "CRITICAL", "serious": "SERIOUS", "moderate": "MODERATE", "minor": "MINOR"}
    return m.get((impact or "moderate").lower(), "MODERATE")


def _infer_pour_from_axe_tags(tags: List[str], rule_id: str) -> str:
    joined = " ".join(tags).lower() + " " + rule_id.lower()
    if any(k in joined for k in ["contrast", "alt", "image", "table", "landmark", "wcag11", "wcag14"]):
        return "Perceivable"
    if any(k in joined for k in ["keyboard", "focus", "heading", "link", "title", "wcag21", "wcag24"]):
        return "Operable"
    if any(k in joined for k in ["lang", "label", "wcag31", "wcag33"]):
        return "Understandable"
    return "Robust"


def scan_live_url(url: str, timeout_sec: int = 15) -> A11yScanReport:
    """
    Scan a live website URL using Playwright + axe-core when available.
    Falls back cleanly to HTTP GET + Built-In WCAG 2.1 AA DOM/CSS Analyzer when
    Playwright browsers or axe-playwright-python are not installed locally.
    """
    clean_url = url.strip()
    if not re.match(r"^https?://", clean_url, flags=re.IGNORECASE):
        clean_url = "https://" + clean_url

    notes: List[str] = []

    if PLAYWRIGHT_AVAILABLE and AXE_PYTHON_AVAILABLE:
        try:
            with sync_playwright() as p:
                browser = p.chromium.launch(headless=True)
                page = browser.new_page()
                page.goto(clean_url, wait_until="networkidle", timeout=timeout_sec * 1000)
                rendered_html = page.content()
                axe_runner = Axe()
                axe_results = axe_runner.run(page)
                browser.close()

            # Start from static analysis metadata (headings + contrast samples)
            static_base = run_builtin_wcag_audit(
                rendered_html,
                target_label=clean_url,
                source_type="Live URL",
                engine_label="Playwright Chromium + axe-core",
            )
            axe_violations: List[A11yViolation] = []
            raw_v = axe_results.response.get("violations", []) if hasattr(axe_results, "response") else []
            for idx, v in enumerate(raw_v, start=1):
                nodes_list = v.get("nodes") or [{}]
                first_node = nodes_list[0]
                selector = ", ".join(first_node.get("target") or ["document"])
                snippet = first_node.get("html") or ""
                tags = v.get("tags") or []
                wcag_tag = next((t for t in tags if t.startswith("wcag")), "WCAG 2.1 AA")
                axe_violations.append(
                    A11yViolation(
                        violation_id=f"AXE-{idx:03d}",
                        rule_id=v.get("id", "axe-rule"),
                        wcag_criterion=wcag_tag.upper(),
                        wcag_level="AA" if "aa" in wcag_tag.lower() else "A",
                        pour_principle=_infer_pour_from_axe_tags(tags, v.get("id", "")),
                        severity=_map_axe_impact(v.get("impact")),
                        element_selector=selector,
                        line_number=0,
                        offending_html=snippet[:240],
                        issue_summary=v.get("help", "Accessibility violation detected by axe-core."),
                        impact_on_users=v.get("description", "Impacts assistive technology users."),
                        fix_recommendation=first_node.get("failureSummary") or v.get("help", "Apply WCAG remediation."),
                        corrected_html_snippet=f"<!-- Review {v.get('helpUrl', 'WCAG docs')} and remediate {selector} -->",
                        measured_value=f"{len(nodes_list)} node(s) affected",
                    )
                )
            notes.append("Executed live headless Chromium rendering via Playwright + axe-core.")
            return _finalize_report(
                target_label=clean_url,
                source_type="Live URL",
                engine_used="Playwright Chromium + axe-core",
                violations=axe_violations,
                elements_audited=static_base.elements_audited,
                images_checked=static_base.images_checked,
                forms_checked=static_base.forms_checked,
                headings_outline=static_base.headings_outline,
                contrast_checks=static_base.contrast_checks,
                engine_notes=notes,
            )
        except Exception as exc:
            notes.append(f"Playwright + axe-core unavailable for live browser launch ({exc}); fell back to HTTP HTML scan.")
    else:
        notes.append(
            "Playwright/axe-playwright-python browser runtime not installed in this environment; "
            "used HTTP HTML fetch + Built-In WCAG 2.1 AA Engine."
        )

    resp = requests.get(
        clean_url,
        timeout=timeout_sec,
        headers={"User-Agent": "Day86-A11y-Checker/1.0"},
    )
    resp.raise_for_status()
    return run_builtin_wcag_audit(
        resp.text,
        target_label=clean_url,
        source_type="Live URL",
        engine_label="HTTP Fetch + Built-In WCAG 2.1 AA Engine",
        engine_notes=notes,
    )


# ---------------------------------------------------------------------------
# Local Ollama (Qwen3) AI Remediation Engineer + Deterministic Fallback
# ---------------------------------------------------------------------------
def build_deterministic_ai_brief(report: A11yScanReport) -> str:
    if report.total_violations == 0:
        return (
            f"### Accessibility Audit Verdict: {report.compliance_status} ({report.accessibility_score}/100)\n\n"
            f"No automated WCAG 2.1 AA violations were detected on **{report.target_label}** across "
            f"{report.elements_audited} DOM elements, {report.images_checked} image(s), and "
            f"{report.forms_checked} form control(s).\n\n"
            "**Recommended Manual Verification (Cannot Be Fully Automated):**\n"
            "1. Test full keyboard `Tab` / `Shift+Tab` focus order and visible focus rings.\n"
            "2. Verify screen reader announcements using NVDA or VoiceOver.\n"
            "3. Confirm image `alt` descriptions accurately reflect business context."
        )

    crit = report.severity_counts.get("CRITICAL", 0)
    ser = report.severity_counts.get("SERIOUS", 0)
    mod = report.severity_counts.get("MODERATE", 0)
    top_fixes = "\n".join(
        f"{i}. **[{v.severity}] `{v.rule_id}` ({v.wcag_criterion})** on `{v.element_selector}` — "
        f"{v.fix_recommendation}"
        for i, v in enumerate(report.violations[:6], start=1)
    )
    return (
        f"### Accessibility Engineering Brief — {report.target_label}\n\n"
        f"- **Score:** `{report.accessibility_score}/100` (**{report.compliance_status}**)\n"
        f"- **Findings:** `{report.total_violations}` total (`{crit}` Critical, `{ser}` Serious, `{mod}` Moderate)\n"
        f"- **Primary Risk:** Screen reader users, keyboard-only operators, and low-vision users face immediate "
        f"task blockers on forms, images, interactive controls, or low-contrast labels.\n\n"
        f"#### Prioritized Developer Remediation Plan\n{top_fixes}\n\n"
        "**Next Step:** Apply the corrected HTML snippets shown below, then re-run this scanner to verify a "
        "`100/100` WCAG 2.1 AA score before deployment."
    )


def generate_ai_remediation_brief(report: A11yScanReport) -> Tuple[str, str]:
    """Call local Ollama (qwen3:4b) grounded strictly in verified violations, with fallback."""
    if report.total_violations == 0:
        return build_deterministic_ai_brief(report), "Deterministic Grounded Check (0 Violations)"

    compact_findings = [
        {
            "id": v.violation_id,
            "rule": v.rule_id,
            "wcag": v.wcag_criterion,
            "severity": v.severity,
            "selector": v.element_selector,
            "issue": v.issue_summary,
            "offending_html": v.offending_html,
            "suggested_fix": v.fix_recommendation,
        }
        for v in report.violations[:10]
    ]

    prompt = (
        "You are a Principal Web Accessibility (WCAG 2.1 AA) Engineer. "
        "Explain the verified accessibility violations below in clear, practical developer terms. "
        "Do NOT invent issues that are not in the JSON payload. "
        "Provide: (1) Executive Risk Summary, (2) Top Priority Fixes grouped by impact on real users, "
        "and (3) A concise pre-deployment verification checklist.\n\n"
        f"Target: {report.target_label}\n"
        f"Score: {report.accessibility_score}/100 ({report.compliance_status})\n"
        f"Verified Violations JSON:\n{json.dumps(compact_findings, indent=2)}"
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

    return build_deterministic_ai_brief(report), "Deterministic Grounded Fallback (Ollama Offline)"


def generate_single_violation_ai_coach(violation: A11yViolation) -> Tuple[str, str]:
    """Generate focused AI explanation + corrected HTML/ARIA snippet for a single violation."""
    prompt = (
        "You are a WCAG 2.1 AA specialist. Explain this single accessibility violation in 3 concise bullets "
        "(Why It Breaks Users, How to Fix It, Corrected HTML) without inventing extra attributes.\n\n"
        f"Rule: {violation.rule_id} ({violation.wcag_criterion})\n"
        f"Severity: {violation.severity}\n"
        f"Issue: {violation.issue_summary}\n"
        f"Offending HTML: {violation.offending_html}\n"
        f"Baseline Corrected Snippet: {violation.corrected_html_snippet}"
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

    fallback = (
        f"- **Why It Breaks Users:** {violation.impact_on_users}\n"
        f"- **How to Fix It:** {violation.fix_recommendation}\n"
        f"- **Corrected HTML:**\n```html\n{violation.corrected_html_snippet}\n```"
    )
    return fallback, "Deterministic Grounded Fallback"


# ---------------------------------------------------------------------------
# SQLite Audit History Persistence
# ---------------------------------------------------------------------------
def init_db(db_path: str = DB_PATH) -> None:
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS a11y_scans (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                scan_id TEXT NOT NULL,
                target_label TEXT NOT NULL,
                source_type TEXT NOT NULL,
                engine_used TEXT NOT NULL,
                scanned_at TEXT NOT NULL,
                score REAL NOT NULL,
                compliance_status TEXT NOT NULL,
                total_violations INTEGER NOT NULL,
                critical_count INTEGER NOT NULL,
                serious_count INTEGER NOT NULL,
                moderate_count INTEGER NOT NULL,
                minor_count INTEGER NOT NULL,
                report_json TEXT NOT NULL
            )
            """
        )


def save_scan_to_db(report: A11yScanReport, db_path: str = DB_PATH) -> None:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            INSERT INTO a11y_scans (
                scan_id, target_label, source_type, engine_used, scanned_at,
                score, compliance_status, total_violations,
                critical_count, serious_count, moderate_count, minor_count, report_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                report.scan_id,
                report.target_label,
                report.source_type,
                report.engine_used,
                report.scanned_at,
                report.accessibility_score,
                report.compliance_status,
                report.total_violations,
                report.severity_counts.get("CRITICAL", 0),
                report.severity_counts.get("SERIOUS", 0),
                report.severity_counts.get("MODERATE", 0),
                report.severity_counts.get("MINOR", 0),
                report.model_dump_json(),
            ),
        )


def load_scan_history(db_path: str = DB_PATH, limit: int = 50) -> pd.DataFrame:
    init_db(db_path)
    with sqlite3.connect(db_path) as conn:
        return pd.read_sql_query(
            """
            SELECT scan_id, scanned_at, target_label, source_type, engine_used,
                   score, compliance_status, total_violations,
                   critical_count, serious_count, moderate_count, minor_count
            FROM a11y_scans
            ORDER BY id DESC
            LIMIT ?
            """,
            conn,
            params=(limit,),
        )


# ---------------------------------------------------------------------------
# Report Exporters (HTML, JSON, Multi-Sheet Excel)
# ---------------------------------------------------------------------------
def build_html_report(report: A11yScanReport) -> str:
    badge_color = (
        "#15803d"
        if report.compliance_status == "WCAG 2.1 AA PASS"
        else "#d97706"
        if report.compliance_status == "NEEDS REMEDIATION"
        else "#dc2626"
    )
    rows_html = []
    for v in report.violations:
        sev_col = SEVERITY_COLORS.get(v.severity, "#475569")
        rows_html.append(
            f"""
            <tr>
              <td><span class="badge" style="background:{sev_col};">{html_lib.escape(v.severity)}</span></td>
              <td><strong>{html_lib.escape(v.rule_id)}</strong><br><small>{html_lib.escape(v.wcag_criterion)} (Level {html_lib.escape(v.wcag_level)})</small></td>
              <td><code>{html_lib.escape(v.element_selector)}</code></td>
              <td>{html_lib.escape(v.issue_summary)}<br><small style="color:#475569;">Impact: {html_lib.escape(v.impact_on_users)}</small></td>
              <td><pre class="code bad">{html_lib.escape(v.offending_html)}</pre></td>
              <td><pre class="code good">{html_lib.escape(v.corrected_html_snippet)}</pre></td>
            </tr>
            """
        )
    table_body = (
        "\n".join(rows_html)
        if rows_html
        else '<tr><td colspan="6" style="text-align:center;color:#15803d;font-weight:bold;">No automated WCAG 2.1 AA violations detected!</td></tr>'
    )
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Accessibility Audit Report — {html_lib.escape(report.target_label)}</title>
  <style>
    body {{ font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif; color: #0f172a; background: #f8fafc; margin: 28px; }}
    .card {{ background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 20px; }}
    .badge {{ display: inline-block; padding: 3px 9px; border-radius: 999px; color: #ffffff; font-size: 12px; font-weight: 700; }}
    table {{ width: 100%; border-collapse: collapse; background: #ffffff; }}
    th, td {{ border: 1px solid #cbd5e1; padding: 10px; text-align: left; vertical-align: top; font-size: 13px; }}
    th {{ background: #0f172a; color: #ffffff; }}
    pre.code {{ white-space: pre-wrap; word-break: break-word; padding: 8px; border-radius: 6px; font-size: 12px; margin: 0; }}
    pre.bad {{ background: #fef2f2; color: #991b1b; border: 1px solid #fecaca; }}
    pre.good {{ background: #f0fdf4; color: #166534; border: 1px solid #bbf7d0; }}
  </style>
</head>
<body>
  <main>
    <div class="card">
      <h1>WCAG 2.1 AA Web Accessibility Audit Report</h1>
      <p><strong>Target:</strong> {html_lib.escape(report.target_label)} |
         <strong>Scan ID:</strong> {html_lib.escape(report.scan_id)} |
         <strong>Engine:</strong> {html_lib.escape(report.engine_used)} |
         <strong>Timestamp:</strong> {html_lib.escape(report.scanned_at)}</p>
      <p><strong>Accessibility Score:</strong> {report.accessibility_score}/100 &nbsp;
         <span class="badge" style="background:{badge_color};">{html_lib.escape(report.compliance_status)}</span> &nbsp;
         <strong>Total Violations:</strong> {report.total_violations}</p>
    </div>

    <div class="card">
      <h2>Detected Accessibility Violations &amp; Corrected HTML Snippets</h2>
      <table>
        <thead>
          <tr>
            <th scope="col">Severity</th>
            <th scope="col">Rule &amp; WCAG</th>
            <th scope="col">Selector</th>
            <th scope="col">Issue &amp; User Impact</th>
            <th scope="col">Offending HTML</th>
            <th scope="col">Corrected HTML</th>
          </tr>
        </thead>
        <tbody>
          {table_body}
        </tbody>
      </table>
    </div>
  </main>
</body>
</html>"""


def build_excel_report(report: A11yScanReport) -> bytes:
    buf = io.BytesIO()
    summary_df = pd.DataFrame(
        [
            {"Metric": "Scan ID", "Value": report.scan_id},
            {"Metric": "Target", "Value": report.target_label},
            {"Metric": "Source Type", "Value": report.source_type},
            {"Metric": "Engine Used", "Value": report.engine_used},
            {"Metric": "Scanned At", "Value": report.scanned_at},
            {"Metric": "Accessibility Score", "Value": report.accessibility_score},
            {"Metric": "Compliance Status", "Value": report.compliance_status},
            {"Metric": "Total Violations", "Value": report.total_violations},
            {"Metric": "Critical", "Value": report.severity_counts.get("CRITICAL", 0)},
            {"Metric": "Serious", "Value": report.severity_counts.get("SERIOUS", 0)},
            {"Metric": "Moderate", "Value": report.severity_counts.get("MODERATE", 0)},
            {"Metric": "Minor", "Value": report.severity_counts.get("MINOR", 0)},
            {"Metric": "DOM Elements Audited", "Value": report.elements_audited},
            {"Metric": "AI Brief Source", "Value": report.ai_source},
        ]
    )
    violations_df = (
        pd.DataFrame([v.model_dump() for v in report.violations])
        if report.violations
        else pd.DataFrame(columns=list(A11yViolation.model_fields.keys()))
    )
    contrast_df = (
        pd.DataFrame([c.model_dump() for c in report.contrast_checks])
        if report.contrast_checks
        else pd.DataFrame(columns=list(ContrastSample.model_fields.keys()))
    )
    headings_df = (
        pd.DataFrame([h.model_dump() for h in report.headings_outline])
        if report.headings_outline
        else pd.DataFrame(columns=list(HeadingNode.model_fields.keys()))
    )

    with pd.ExcelWriter(buf, engine="openpyxl") as writer:
        summary_df.to_excel(writer, sheet_name="Audit_Summary", index=False)
        violations_df.to_excel(writer, sheet_name="Violations", index=False)
        contrast_df.to_excel(writer, sheet_name="Contrast_Checks", index=False)
        headings_df.to_excel(writer, sheet_name="Heading_Outline", index=False)
    return buf.getvalue()


# ---------------------------------------------------------------------------
# Streamlit User Interface
# ---------------------------------------------------------------------------
def render_app() -> None:
    st.set_page_config(
        page_title="Day 86 — AI-Powered Web Accessibility Checker",
        page_icon="♿",
        layout="wide",
    )
    init_db()

    st.title("♿ AI-Powered Web Accessibility Checker")
    st.caption(
        "Day 86 • Local WCAG 2.1 AA Auditing with Playwright + axe-core (with Built-In DOM/CSS Contrast Engine) "
        "& Ollama Qwen3 Fix Recommendations"
    )

    with st.sidebar:
        st.header("🔍 Scan Configuration")
        scan_mode = st.radio(
            "Input Source",
            ["Built-In Demo Page", "Live Website URL (Playwright + axe-core)", "Paste / Upload HTML"],
            key="scan_mode_radio",
        )

        selected_demo = ""
        target_url = ""
        raw_html = ""
        html_label = "pasted-snippet.html"

        if scan_mode == "Built-In Demo Page":
            selected_demo = st.selectbox(
                "Choose Sample Page",
                list(DEMO_PAGES.keys()),
                key="demo_page_select",
            )
            st.info(DEMO_PAGES[selected_demo]["description"])
            raw_html = DEMO_PAGES[selected_demo]["html"]
            html_label = DEMO_PAGES[selected_demo]["label"]
        elif scan_mode == "Live Website URL (Playwright + axe-core)":
            target_url = st.text_input(
                "Website URL",
                value="https://example.com",
                key="target_url_input",
            )
            st.caption(
                f"Playwright: `{'Ready' if PLAYWRIGHT_AVAILABLE else 'Fallback'}` | "
                f"axe-core: `{'Ready' if AXE_PYTHON_AVAILABLE else 'Fallback'}`"
            )
        else:
            uploaded = st.file_uploader("Upload .html file", type=["html", "htm"], key="html_uploader")
            if uploaded is not None:
                raw_html = uploaded.read().decode("utf-8", errors="ignore")
                html_label = uploaded.name
            else:
                raw_html = st.text_area(
                    "Or Paste HTML Markup",
                    value=DEMO_PAGES["Inaccessible ERP Purchase Portal (Before Fix)"]["html"],
                    height=200,
                    key="raw_html_area",
                )

        use_ai = st.checkbox(
            f"Generate AI Fix Brief via Ollama ({MODEL_NAME})",
            value=True,
            key="use_ai_checkbox",
        )
        run_clicked = st.button("🚀 Run Accessibility Audit", type="primary", use_container_width=True, key="run_audit_btn")

        st.divider()
        st.markdown("**WCAG 2.1 AA Coverage:**")
        st.markdown(
            "- `1.1.1` Missing / filename `alt` text\n"
            "- `1.3.1` / `3.3.2` Missing form `<label>`\n"
            "- `1.4.3` Color contrast (`>= 4.5:1`)\n"
            "- `2.4.6` Heading hierarchy (`h1`–`h6`)\n"
            "- `2.1.1` / `4.1.2` Clickable `<div>`, empty buttons\n"
            "- `3.1.1` / `2.4.2` `<html lang>` & `<title>`"
        )

    if run_clicked or "day86_report" not in st.session_state:
        with st.spinner("Scanning DOM, computing WCAG 2.1 contrast ratios, and preparing remediation guidance..."):
            try:
                if scan_mode == "Live Website URL (Playwright + axe-core)" and run_clicked:
                    report = scan_live_url(target_url)
                    preview_html = ""
                else:
                    report = run_builtin_wcag_audit(
                        raw_html,
                        target_label=html_label,
                        source_type="Demo Page" if scan_mode == "Built-In Demo Page" else "HTML Input",
                    )
                    preview_html = raw_html

                if use_ai:
                    brief, src = generate_ai_remediation_brief(report)
                else:
                    brief, src = build_deterministic_ai_brief(report), "Deterministic Grounded Check"
                report.ai_summary = brief
                report.ai_source = src
                save_scan_to_db(report)
                st.session_state["day86_report"] = report
                st.session_state["day86_html"] = preview_html
            except Exception as exc:
                st.error(f"Accessibility scan failed: {exc}")
                return

    report: A11yScanReport = st.session_state["day86_report"]
    preview_html: str = st.session_state.get("day86_html", "")

    if report.engine_notes:
        for note in report.engine_notes:
            st.info(note)

    # Top KPI Strip
    k1, k2, k3, k4, k5 = st.columns(5)
    k1.metric("Accessibility Score", f"{report.accessibility_score} / 100")
    k2.metric("WCAG 2.1 AA Status", report.compliance_status)
    k3.metric("Total Violations", report.total_violations)
    k4.metric("Critical / Serious", f"{report.severity_counts.get('CRITICAL', 0)} / {report.severity_counts.get('SERIOUS', 0)}")
    k5.metric("DOM Elements Checked", report.elements_audited)

    tab1, tab2, tab3, tab4 = st.tabs(
        [
            "📋 Violations & HTML Fixes",
            "🎨 Contrast Lab & Heading Outline",
            "🤖 AI Remediation Engineer",
            "📦 Export & Audit History",
        ]
    )

    # ------------------------------------------------------------------
    # Tab 1: Violations & Corrected HTML Snippets
    # ------------------------------------------------------------------
    with tab1:
        c_left, c_right = st.columns(2)
        with c_left:
            sev_df = pd.DataFrame(
                [{"Severity": s, "Count": report.severity_counts.get(s, 0)} for s in SEVERITY_ORDER]
            )
            fig_sev = px.bar(
                sev_df,
                x="Severity",
                y="Count",
                color="Severity",
                color_discrete_map=SEVERITY_COLORS,
                title="Violations by Severity",
            )
            fig_sev.update_layout(height=300, showlegend=False)
            st.plotly_chart(fig_sev, use_container_width=True, key="sev_bar_chart")

        with c_right:
            pour_df = pd.DataFrame(
                [{"Principle": p, "Violations": report.pour_counts.get(p, 0)} for p in POUR_PRINCIPLES]
            )
            fig_pour = go.Figure(
                data=[
                    go.Bar(
                        x=pour_df["Principle"],
                        y=pour_df["Violations"],
                        marker_color=["#0ea5e9", "#8b5cf6", "#10b981", "#f59e0b"],
                    )
                ]
            )
            fig_pour.update_layout(title="WCAG POUR Principle Breakdown", height=300)
            st.plotly_chart(fig_pour, use_container_width=True, key="pour_bar_chart")

        if not report.violations:
            st.success(
                "🎉 Zero automated WCAG 2.1 AA violations found! This page passes all automated checks."
            )
        else:
            sev_filter = st.multiselect(
                "Filter by Severity",
                SEVERITY_ORDER,
                default=SEVERITY_ORDER,
                key="sev_filter_multi",
            )
            filtered = [v for v in report.violations if v.severity in sev_filter]
            st.subheader(f"Detected Issues ({len(filtered)})")

            summary_rows = [
                {
                    "ID": v.violation_id,
                    "Severity": v.severity,
                    "Rule": v.rule_id,
                    "WCAG": f"{v.wcag_criterion} ({v.wcag_level})",
                    "Principle": v.pour_principle,
                    "Selector": v.element_selector,
                    "Line": v.line_number,
                    "Issue": v.issue_summary,
                }
                for v in filtered
            ]
            st.dataframe(pd.DataFrame(summary_rows), use_container_width=True, hide_index=True)

            st.markdown("### 🔧 Developer Fix Cards (Before vs. After HTML)")
            for v in filtered:
                with st.expander(
                    f"[{v.severity}] {v.violation_id} • {v.rule_id} ({v.wcag_criterion}) — `{v.element_selector}`",
                    expanded=(v.severity == "CRITICAL"),
                ):
                    st.markdown(f"**Issue:** {v.issue_summary}")
                    st.markdown(f"**User Impact:** {v.impact_on_users}")
                    st.markdown(f"**Fix Recommendation:** {v.fix_recommendation}")
                    b_col, a_col = st.columns(2)
                    with b_col:
                        st.markdown("❌ **Offending HTML**")
                        st.code(v.offending_html, language="html")
                    with a_col:
                        st.markdown("✅ **Corrected HTML Snippet**")
                        st.code(v.corrected_html_snippet, language="html")

                    if st.button(
                        f"Ask Qwen3 Coach about {v.violation_id}",
                        key=f"coach_btn_{v.violation_id}",
                    ):
                        coach_text, coach_src = generate_single_violation_ai_coach(v)
                        st.info(f"**AI Coach ({coach_src}):**\n\n{coach_text}")

    # ------------------------------------------------------------------
    # Tab 2: Live Contrast Lab & Heading Outline
    # ------------------------------------------------------------------
    with tab2:
        st.subheader("🎨 Interactive WCAG 2.1 Color Contrast Checker")
        p1, p2, p3 = st.columns([1, 1, 2])
        with p1:
            fg_pick = st.color_picker("Foreground (Text) Color", "#9ca3af", key="fg_picker")
        with p2:
            bg_pick = st.color_picker("Background Color", "#ffffff", key="bg_picker")
        fg_rgb = parse_css_color(fg_pick) or (156, 163, 175)
        bg_rgb = parse_css_color(bg_pick) or (255, 255, 255)
        live_ratio = calculate_contrast_ratio(fg_rgb, bg_rgb)
        suggested_hex = suggest_accessible_foreground(fg_rgb, bg_rgb, 4.5)
        with p3:
            st.markdown(
                f"""
                <div style="background:{bg_pick}; color:{fg_pick}; padding:16px; border-radius:8px; border:1px solid #cbd5e1;">
                  <div style="font-size:16px; font-weight:600;">Sample ERP Portal Label (Normal Text — 16px)</div>
                  <div style="font-size:24px; font-weight:700; margin-top:6px;">Large Heading Sample (24px)</div>
                </div>
                """,
                unsafe_allow_html=True,
            )

        m1, m2, m3, m4 = st.columns(4)
        m1.metric("Contrast Ratio", f"{live_ratio:.2f} : 1")
        m2.metric("WCAG AA Normal (>= 4.5:1)", "PASS" if live_ratio >= 4.5 else "FAIL")
        m3.metric("WCAG AA Large (>= 3.0:1)", "PASS" if live_ratio >= 3.0 else "FAIL")
        m4.metric("Suggested AA Color", suggested_hex)

        st.divider()
        col_con, col_head = st.columns(2)
        with col_con:
            st.subheader("Scanned Page Color Contrast Checks")
            if report.contrast_checks:
                st.dataframe(
                    pd.DataFrame([c.model_dump() for c in report.contrast_checks]),
                    use_container_width=True,
                    hide_index=True,
                )
            else:
                st.caption("No explicit CSS color rules detected on text nodes.")

        with col_head:
            st.subheader("Document Heading Outline (h1–h6)")
            if report.headings_outline:
                for h in report.headings_outline:
                    indent = "&nbsp;" * ((h.level - 1) * 6)
                    warn = (
                        f" ⚠️ *(Skipped from `h{h.skipped_from}`)*"
                        if h.skipped_from is not None
                        else ""
                    )
                    st.markdown(
                        f"{indent}**`<h{h.level}>`** {html_lib.escape(h.text)} *(line {h.line_number})*{warn}",
                        unsafe_allow_html=True,
                    )
            else:
                st.warning("No heading elements (`h1`–`h6`) found in document.")

    # ------------------------------------------------------------------
    # Tab 3: AI Remediation Engineer & Preview
    # ------------------------------------------------------------------
    with tab3:
        st.subheader(f"🤖 AI Accessibility Remediation Brief ({report.ai_source})")
        st.markdown(report.ai_summary)

        if preview_html:
            st.divider()
            st.subheader("📄 Scanned HTML Source")
            st.code(preview_html, language="html")

    # ------------------------------------------------------------------
    # Tab 4: Exports & SQLite History
    # ------------------------------------------------------------------
    with tab4:
        st.subheader("📦 Export Accessibility Reports")
        e1, e2, e3 = st.columns(3)
        html_bytes = build_html_report(report).encode("utf-8")
        json_bytes = report.model_dump_json(indent=2).encode("utf-8")
        xlsx_bytes = build_excel_report(report)

        with e1:
            st.download_button(
                "⬇️ Download HTML Report",
                data=html_bytes,
                file_name=f"{report.scan_id}_accessibility_report.html",
                mime="text/html",
                use_container_width=True,
                key="dl_html_btn",
            )
        with e2:
            st.download_button(
                "⬇️ Download JSON Payload",
                data=json_bytes,
                file_name=f"{report.scan_id}_accessibility_report.json",
                mime="application/json",
                use_container_width=True,
                key="dl_json_btn",
            )
        with e3:
            st.download_button(
                "⬇️ Download Excel Workbook",
                data=xlsx_bytes,
                file_name=f"{report.scan_id}_accessibility_report.xlsx",
                mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                use_container_width=True,
                key="dl_xlsx_btn",
            )

        st.divider()
        st.subheader("🕒 Persistent Audit History (SQLite)")
        hist_df = load_scan_history()
        if not hist_df.empty:
            st.dataframe(hist_df, use_container_width=True, hide_index=True)
            if len(hist_df) > 1:
                fig_trend = px.line(
                    hist_df.iloc[::-1],
                    x="scanned_at",
                    y="score",
                    markers=True,
                    title="Accessibility Score Trend Over Scans",
                )
                fig_trend.update_layout(height=280, yaxis_range=[0, 105])
                st.plotly_chart(fig_trend, use_container_width=True, key="trend_line_chart")
        else:
            st.caption("No historical scans recorded yet.")


if __name__ == "__main__":
    render_app()
```

---

## ▶️ How to Run

1. **Install dependencies:**
   ```bash
   cd Practice-Lab/Day-86
   pip install -r requirements.txt
   ```
   *(Optional, for live headless Chromium + `axe-core` URL scanning:)*
   ```bash
   playwright install chromium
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
| Syntax Compilation (`py_compile`) | **PASS** | `Practice-Lab/Day-86/app.py` compiled cleanly with zero errors. |
| WCAG 2.1 Contrast Mathematics | **PASS** | `#9ca3af` on `#ffffff` = **`2.54:1`** (`FAIL`), `#000000` on `#ffffff` = **`21.0:1`** (`PASS`), auto-suggested AA color `#70757e` = **`4.63:1`** (`>= 4.5:1`). |
| Inaccessible ERP Purchase Portal (Before Fix) | **PASS** | Score **`0.0 / 100`** (`NON-COMPLIANT`), **`16`** violations (`6 CRITICAL`, `6 SERIOUS`, `4 MODERATE`), POUR (`Perceivable: 8, Operable: 4, Understandable: 3, Robust: 1`); flagged `image-alt`, `image-alt-filename`, `label` (x2), `color-contrast` (x3), `heading-order`, `html-has-lang`, `document-title`, `button-name`, `link-purpose-generic`, `interactive-div-onclick`, `landmark-one-main`, `table-headers`, `meta-viewport`, each with a corrected HTML snippet. |
| WCAG 2.1 AA Compliant ERP Portal (After Fix) | **PASS** | Score **`100.0 / 100`** (`WCAG 2.1 AA PASS`), **`0`** violations, all **`4`** explicit CSS contrast checks passed. |
| E-Commerce Checkout Page Audit | **PASS** | Score **`2.0 / 100`** (`NON-COMPLIANT`), **`8`** violations (`image-alt`, `color-contrast` x2, `label` x2, `button-name`, `interactive-div-onclick`, `heading-order`). |
| Multi-Format Exports & SQLite History | **PASS** | Generated **`15,761`-byte** standalone HTML report, **`19`-key** JSON payload, **4-sheet Excel workbook** (`Audit_Summary`, `Violations`, `Contrast_Checks`, `Heading_Outline`), and persisted **`2`** scan history rows in SQLite. |

---

## 🧠 Key Learnings

- **Deterministic Auditing + AI Explanation**: Accessibility rule checks and sRGB contrast math must run deterministically so zero violations are missed or hallucinated; Qwen3 then translates those verified findings into developer-friendly remediation guidance.
- **POUR & WCAG 2.1 AA**: Grouping violations into **Perceivable, Operable, Understandable, and Robust** helps frontend teams prioritize real user blockers (screen readers, keyboard-only navigation, low vision).
- **Semantic HTML First**: Using native `<button>`, `<label for>`, `<main>`, `<th scope="col">`, and sequential `<h1>`→`<h2>` headings eliminates most accessibility bugs without complex ARIA workarounds.
- **Automated vs. Manual Testing**: Automated scanners catch structural and mathematical defects quickly before deployment, but manual keyboard `Tab` testing and screen reader checks remain essential for full accessibility sign-off.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/87a2dd86-a7e9-4a93-85a1-bea7a277178d" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/d8ddf73f-5219-465a-978e-2b39307d9911" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4612af98-84ad-47c2-8824-b0478eb45b66" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c07fe271-d21b-4c84-bd4f-5035982e8029" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/70e1324e-88d0-4a9f-b2b2-e3c65ddc0776" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/79d13274-be0a-42ae-964c-8e72212f3115" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a2c85610-0a00-4e6a-b372-2190f94b19fd" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/bac164a9-d80c-4760-a066-2ece6d09d429" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7ead19c2-49f0-4923-8ed6-db61571ef06e" />









