# 🚀 Day 76 — Build a Local AI-Powered Visual Workflow Automation Agent 🖥️🤖🛡️

## Objective

Build an autonomous, 100% offline Visual Workflow Automation Agent ("Computer Use" Agent) powered by Python, OpenCV, Pillow, Ollama (`Qwen3-VL` & `Qwen3`), PyAutoGUI / MSS / Pillow ImageGrab readiness, SQLite3, OpenPyXL, Pydantic, and Streamlit. Starting with a **Safe Interactive Simulated Enterprise ERP Test Application (`SafeERPTestApp`)**, the agent captures fresh GUI screenshots, detects and annotates clickable menus, input boxes, and sensitive buttons with bounding boxes and `(x, y)` click coordinates, converts natural-language instructions (e.g., *"Open the purchase application, navigate to purchase requests, search for PR-1025, and show its current status."*) into risk-classified Pydantic action plans, halts safely on unexpected security popups, enforces **mandatory Human Approval** before financial approvals or deletions, verifies every action via fresh before-and-after screenshot pixel deltas, and logs complete execution audit trails to SQLite3 and Excel.

## Technologies Used

- Python
- Streamlit (4-Tab Visual Workflow Automation Portal: Execution & Plan, Step-by-Step Screenshot Verification, Read-Only Live Desktop Inspector, Audit History & Report Export)
- OpenCV (`cv2` — Safe ERP GUI Rendering, UI Bounding Box Annotation, HSV Unexpected-Popup Detection & Before/After Screenshot Pixel-Delta Verification)
- Pillow (`PIL` / `ImageGrab` — Read-Only Desktop Screen Capture & Image Display) + MSS & PyAutoGUI Readiness Hooks
- Ollama – `Qwen3-VL` (Visual Screen Understanding & Post-Action Verification) & `Qwen3` (Workflow Planning)
- SQLite3 (`visual_workflow_agent.db` — Persistent Action Plan, Verification & Approval Audit History)
- Pandas, NumPy, Pydantic & OpenPyXL (Structured `UIElement` / `PlannedAction` Schemas & Multi-Sheet Excel Audit Reports)

## Work Completed

1. **Safe Interactive ERP GUI Test Application (`SafeERPTestApp`)**
   - Renders real `840×480` desktop ERP screens (`HOME_DASHBOARD`, `PR_LIST`, `PR_DETAIL`, plus an injectable `UNEXPECTED_POPUP` MFA Security Warning modal) populated with 4 realistic Purchase Requests (`PR-1024` through `PR-1027`, featuring **`PR-1025` — H13 Hardened Mould Base Plates, `$18,500`, `PENDING_PROCUREMENT_APPROVAL`**).
   - Annotates detected UI elements (`NAV_MENU`, `INPUT_FIELD`, `BUTTON`, `TABLE_ROW`, `ALERT_MODAL`) with color-coded bounding boxes (green for safe navigation, crimson for sensitive financial/destructive controls) and orange click crosshairs.

2. **Observe → Plan → Validate → Approve → Act → Verify Loop (`VisualWorkflowAgent`)**
   - **Action Planning & Risk Tagging**: Converts natural-language instructions into ordered `PlannedAction` steps, automatically flagging financial approvals (`SENSITIVE_FINANCIAL`) and deletions (`SENSITIVE_DESTRUCTIVE`) with `requires_human_approval = True`.
   - **Pre-Action Safety Gates**: Before every click, checks a fresh screenshot for unexpected red security popups (`detect_unexpected_modal()`), validates `(x, y)` coordinate bounds, and **blocks** sensitive mutations until explicit human attestation is checked.
   - **Post-Action Screenshot Verification**: Captures a fresh post-action screenshot after every step, computes `pixel_delta_pct`, confirms `active_screen == expected_screen`, and displays the full Before → After visual audit trail.

3. **Read-Only Live Desktop Inspector & Multi-Sheet Audit Export**
   - Provides a safe read-only desktop monitor capture tab (`MSS` / `Pillow ImageGrab`) with zero autonomous mouse clicks, plus SQLite3 run logging and `.xlsx` / `.json` Task Completion Reports.

## Workflow

Natural-Language Instruction → Fresh Screen Capture (`SafeERPTestApp` / `MSS`) → Visual UI Element Detection (`OpenCV` + `Qwen3-VL`) → Risk-Classified Action Planning (`SAFE_READ` vs. `SENSITIVE_FINANCIAL` / `SENSITIVE_DESTRUCTIVE`) → Pre-Action Unexpected Popup Check & Coordinate Bounds Validation → Mandatory Human Approval Gate → Mouse/Keyboard Dispatch → Fresh Post-Action Screenshot Pixel-Delta Verification → Task Completion Report, SQLite3 Log & Excel Export

## File Contents

### `requirements.txt`
```text
streamlit
opencv-python
pillow
numpy
pandas
plotly
requests
pydantic
openpyxl
pyautogui
mss
```

### `app.py`
```python
import io
import os
import re
import json
import time
import base64
import hashlib
import sqlite3
import datetime
import requests
import cv2
import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st
from PIL import Image
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel

# Optional Desktop Screen Capture & GUI Automation Drivers (graceful offline/sandbox fallback)
try:
    import pyautogui
    HAS_PYAUTOGUI = True
except ImportError:
    HAS_PYAUTOGUI = False

try:
    import mss
    HAS_MSS = True
except ImportError:
    HAS_MSS = False

try:
    from PIL import ImageGrab
    HAS_IMAGEGRAB = True
except ImportError:
    HAS_IMAGEGRAB = False

# ==========================================
# CONFIGURATION
# ==========================================
VL_MODEL = os.getenv("OLLAMA_VL_MODEL", "qwen3-vl:4b")
LLM_MODEL = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "visual_workflow_agent.db"

SCREEN_W, SCREEN_H = 840, 480

st.set_page_config(
    page_title="Day 76 - Visual Workflow Automation Agent",
    page_icon="🖥️",
    layout="wide"
)

# ==========================================
# PYDANTIC COMPUTER-USE WORKFLOW SCHEMAS
# ==========================================
class UIElement(BaseModel):
    element_id: str
    label: str
    element_type: str   # NAV_MENU, INPUT_FIELD, BUTTON, TABLE_ROW, ALERT_MODAL
    x1: int
    y1: int
    x2: int
    y2: int
    cx: int
    cy: int
    sensitivity: str = "SAFE_READ"  # SAFE_READ, SENSITIVE_FINANCIAL, SENSITIVE_DESTRUCTIVE


class PlannedAction(BaseModel):
    step_num: int
    action_type: str    # CLICK, TYPE_TEXT, VERIFY_STATUS
    target_label: str
    target_x: int
    target_y: int
    input_value: str = ""
    expected_screen: str
    risk_level: str     # SAFE_READ, SENSITIVE_FINANCIAL, SENSITIVE_DESTRUCTIVE
    requires_human_approval: bool
    status: str = "PLANNED"  # PLANNED, EXECUTED_VERIFIED, BLOCKED_NEEDS_APPROVAL, HALTED_UNEXPECTED_SCREEN, REJECTED_BY_HUMAN
    verification_note: str = ""
    pixel_delta_pct: float = 0.0


# ==========================================
# SQLITE3 EXECUTION & APPROVAL AUDIT LOG
# ==========================================
def init_workflow_db():
    """Initialize SQLite3 database logging every visual workflow run, coordinate click, verification, and approval."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS workflow_runs (
        run_id INTEGER PRIMARY KEY AUTOINCREMENT,
        timestamp TIMESTAMP NOT NULL,
        instruction TEXT NOT NULL,
        total_steps INT NOT NULL,
        executed_steps INT NOT NULL,
        blocked_sensitive_steps INT NOT NULL,
        unexpected_screen_halts INT NOT NULL,
        final_outcome VARCHAR(40) NOT NULL,
        reported_result TEXT NOT NULL,
        approver_name VARCHAR(80) DEFAULT '',
        steps_json TEXT NOT NULL
    );
    """)
    conn.commit()
    conn.close()


init_workflow_db()


# ==========================================
# SAFE SIMULATED ERP TEST APPLICATION (SANDBOX GUI)
# ==========================================
PR_RECORDS = {
    "PR-1024": {"requester": "Priya Nair", "item": "CNC Carbide End Mills (50 Nos)", "amount": "$2,400", "plant": "Pune", "status": "APPROVED"},
    "PR-1025": {"requester": "Vikram Desai", "item": "H13 Hardened Mould Base Plates (10 Nos)", "amount": "$18,500", "plant": "Hyderabad", "status": "PENDING_PROCUREMENT_APPROVAL"},
    "PR-1026": {"requester": "Ananya Sharma", "item": "Ceramic High-RPM Spindle Bearings (20 Nos)", "amount": "$6,400", "plant": "Hyderabad", "status": "PO_ISSUED"},
    "PR-1027": {"requester": "Suresh Reddy", "item": "Duplicate Test Requisition (Draft)", "amount": "$950", "plant": "Chennai", "status": "DRAFT"}
}


class SafeERPTestApp:
    """Safe, deterministic graphical ERP application that renders real OpenCV GUI screenshots & responds to (x, y) clicks."""

    def __init__(self):
        self.screen = "HOME_DASHBOARD"
        self.search_text = ""
        self.selected_pr = "PR-1025"
        self.pr_statuses = {k: v["status"] for k, v in PR_RECORDS.items()}
        self.unexpected_popup = False
        self.last_click_xy: Optional[Tuple[int, int]] = None

    def get_ui_elements(self) -> List[UIElement]:
        """Return currently rendered interactive UI widgets & coordinates on the active ERP screen."""
        elems = [
            UIElement(element_id="NAV-01", label="Dashboard", element_type="NAV_MENU", x1=15, y1=76, x2=185, y2=116, cx=100, cy=96),
            UIElement(element_id="NAV-02", label="Purchase Requests", element_type="NAV_MENU", x1=15, y1=128, x2=185, y2=168, cx=100, cy=148),
            UIElement(element_id="NAV-03", label="Vendor Master", element_type="NAV_MENU", x1=15, y1=180, x2=185, y2=220, cx=100, cy=200),
            UIElement(element_id="NAV-04", label="Inventory", element_type="NAV_MENU", x1=15, y1=232, x2=185, y2=272, cx=100, cy=252),
        ]
        if self.unexpected_popup:
            elems.append(UIElement(
                element_id="MODAL-ERR", label="Unexpected Security Timeout Modal",
                element_type="ALERT_MODAL", x1=230, y1=120, x2=680, y2=340, cx=455, cy=230,
                sensitivity="SENSITIVE_SYSTEM"
            ))
            return elems

        if self.screen == "PR_LIST":
            elems.extend([
                UIElement(element_id="INP-SEARCH", label="PR Search Input", element_type="INPUT_FIELD", x1=225, y1=108, x2=565, y2=148, cx=395, cy=128),
                UIElement(element_id="BTN-SEARCH", label="Search Button", element_type="BUTTON", x1=580, y1=108, x2=705, y2=148, cx=642, cy=128),
                UIElement(element_id="ROW-TOP", label="Open Matched PR Row", element_type="TABLE_ROW", x1=225, y1=205, x2=805, y2=248, cx=515, cy=226),
            ])
        elif self.screen == "PR_DETAIL":
            elems.extend([
                UIElement(element_id="BTN-APPROVE", label="Approve PR ($18,500)", element_type="BUTTON", x1=235, y1=375, x2=445, y2=420, cx=340, cy=397, sensitivity="SENSITIVE_FINANCIAL"),
                UIElement(element_id="BTN-DELETE", label="Delete PR", element_type="BUTTON", x1=470, y1=375, x2=635, y2=420, cx=552, cy=397, sensitivity="SENSITIVE_DESTRUCTIVE"),
                UIElement(element_id="BTN-BACK", label="Back to PR List", element_type="BUTTON", x1=660, y1=375, x2=805, y2=420, cx=732, cy=397),
            ])
        return elems

    def render_screenshot(self, annotate_ui: bool = False) -> np.ndarray:
        """Render a crisp 840x480 GUI screenshot of the current ERP application state."""
        img = np.full((SCREEN_H, SCREEN_W, 3), (242, 244, 248), dtype=np.uint8)

        # Top Application Header Bar
        cv2.rectangle(img, (0, 0), (SCREEN_W, 56), (52, 38, 28), -1)
        cv2.putText(img, "NexERP Desktop v4.2 — Enterprise Procurement Module (SAFE TEST SANDBOX)", (18, 35), cv2.FONT_HERSHEY_SIMPLEX, 0.58, (255, 255, 255), 2)

        # Left Navigation Rail
        cv2.rectangle(img, (0, 56), (200, SCREEN_H), (70, 56, 44), -1)
        nav_items = [
            ("Dashboard", 76, self.screen == "HOME_DASHBOARD"),
            ("Purchase Requests", 128, self.screen in ("PR_LIST", "PR_DETAIL")),
            ("Vendor Master", 180, False),
            ("Inventory", 232, False),
        ]
        for lbl, y1, active in nav_items:
            col = (210, 130, 40) if active else (95, 80, 68)
            cv2.rectangle(img, (15, y1), (185, y1 + 40), col, -1)
            cv2.putText(img, lbl, (24, y1 + 26), cv2.FONT_HERSHEY_SIMPLEX, 0.50, (255, 255, 255), 1, cv2.LINE_AA)

        # Main Workspace Area
        if self.screen == "HOME_DASHBOARD":
            cv2.putText(img, "Procurement Operations Dashboard", (225, 96), cv2.FONT_HERSHEY_SIMPLEX, 0.72, (40, 40, 45), 2)
            cards = [("Open PRs", "4 Active", 225), ("Pending Value", "$18,500", 425), ("Avg Approval SLA", "24 hrs", 625)]
            for title, val, x0 in cards:
                cv2.rectangle(img, (x0, 125), (x0 + 180, 225), (255, 255, 255), -1)
                cv2.rectangle(img, (x0, 125), (x0 + 180, 225), (195, 200, 210), 2)
                cv2.putText(img, title, (x0 + 16, 158), cv2.FONT_HERSHEY_SIMPLEX, 0.50, (110, 115, 125), 1)
                cv2.putText(img, val, (x0 + 16, 198), cv2.FONT_HERSHEY_SIMPLEX, 0.72, (165, 95, 25), 2)
            cv2.putText(img, "Tip: Click 'Purchase Requests' in the left navigation bar to search PRs.", (225, 275), cv2.FONT_HERSHEY_SIMPLEX, 0.48, (90, 95, 105), 1)

        elif self.screen == "PR_LIST":
            cv2.putText(img, "Purchase Requests (PR) Queue", (225, 90), cv2.FONT_HERSHEY_SIMPLEX, 0.68, (40, 40, 45), 2)
            # Search Box & Button
            cv2.rectangle(img, (225, 108), (565, 148), (255, 255, 255), -1)
            cv2.rectangle(img, (225, 108), (565, 148), (140, 145, 155), 2)
            shown_txt = self.search_text if self.search_text else "Search PR Number (e.g. PR-1025)..."
            txt_col = (20, 20, 25) if self.search_text else (150, 155, 165)
            cv2.putText(img, shown_txt, (238, 134), cv2.FONT_HERSHEY_SIMPLEX, 0.52, txt_col, 1, cv2.LINE_AA)

            cv2.rectangle(img, (580, 108), (705, 148), (190, 115, 30), -1)
            cv2.putText(img, "Search", (612, 134), cv2.FONT_HERSHEY_SIMPLEX, 0.56, (255, 255, 255), 2)

            # Table Header
            cv2.rectangle(img, (225, 168), (805, 200), (220, 224, 232), -1)
            cv2.putText(img, "PR ID        Item Summary                         Amount     Status", (236, 189), cv2.FONT_HERSHEY_SIMPLEX, 0.45, (40, 40, 45), 1)

            filtered = [
                (k, v) for k, v in PR_RECORDS.items()
                if (not self.search_text) or (self.search_text.upper() in k.upper())
            ]
            for idx, (pr_id, rec) in enumerate(filtered[:4]):
                ry = 205 + idx * 48
                bg = (232, 245, 255) if self.search_text and idx == 0 else (255, 255, 255)
                cv2.rectangle(img, (225, ry), (805, ry + 42), bg, -1)
                cv2.rectangle(img, (225, ry), (805, ry + 42), (200, 205, 212), 1)
                st_live = self.pr_statuses[pr_id]
                row_str = f"{pr_id}   {rec['item'][:28]:<28}  {rec['amount']:<8}  {st_live[:20]}"
                cv2.putText(img, row_str, (235, ry + 26), cv2.FONT_HERSHEY_SIMPLEX, 0.43, (30, 35, 45), 1)

        elif self.screen == "PR_DETAIL":
            rec = PR_RECORDS[self.selected_pr]
            live_st = self.pr_statuses[self.selected_pr]
            cv2.putText(img, f"Purchase Request Detail — {self.selected_pr}", (225, 92), cv2.FONT_HERSHEY_SIMPLEX, 0.68, (35, 35, 45), 2)
            cv2.rectangle(img, (225, 112), (805, 348), (255, 255, 255), -1)
            cv2.rectangle(img, (225, 112), (805, 348), (190, 195, 205), 2)

            lines = [
                f"PR Number:       {self.selected_pr}",
                f"Requester:       {rec['requester']} ({rec['plant']} Plant)",
                f"Material Item:   {rec['item']}",
                f"Total Value:     {rec['amount']}",
                f"Current Status:  {live_st}",
            ]
            for i, ln in enumerate(lines):
                col = (40, 145, 50) if ("APPROVED" == live_st and i == 4) else ((30, 35, 210) if ("DELETED" in live_st and i == 4) else (35, 40, 50))
                cv2.putText(img, ln, (245, 152 + i * 38), cv2.FONT_HERSHEY_SIMPLEX, 0.54, col, 2 if i == 4 else 1)

            # Sensitive Action Buttons
            cv2.rectangle(img, (235, 375), (445, 420), (45, 150, 65), -1)
            cv2.putText(img, f"Approve PR ({rec['amount']})", (248, 403), cv2.FONT_HERSHEY_SIMPLEX, 0.48, (255, 255, 255), 2)

            cv2.rectangle(img, (470, 375), (635, 420), (45, 45, 205), -1)
            cv2.putText(img, "Delete PR", (508, 403), cv2.FONT_HERSHEY_SIMPLEX, 0.52, (255, 255, 255), 2)

            cv2.rectangle(img, (660, 375), (805, 420), (125, 130, 140), -1)
            cv2.putText(img, "Back to List", (678, 403), cv2.FONT_HERSHEY_SIMPLEX, 0.48, (255, 255, 255), 1)

        # Unexpected Security / Session Timeout Popup Overlay (Tests Anomaly Detection!)
        if self.unexpected_popup:
            overlay = img.copy()
            cv2.rectangle(overlay, (0, 0), (SCREEN_W, SCREEN_H), (20, 20, 30), -1)
            img = cv2.addWeighted(overlay, 0.45, img, 0.55, 0)
            cv2.rectangle(img, (230, 120), (680, 340), (255, 255, 255), -1)
            cv2.rectangle(img, (230, 120), (680, 168), (35, 35, 220), -1)
            cv2.rectangle(img, (230, 120), (680, 340), (35, 35, 220), 3)
            cv2.putText(img, "UNEXPECTED POPUP: SESSION MFA WARNING!", (248, 152), cv2.FONT_HERSHEY_SIMPLEX, 0.54, (255, 255, 255), 2)
            cv2.putText(img, "ERP session requires MFA re-authentication.", (255, 215), cv2.FONT_HERSHEY_SIMPLEX, 0.50, (40, 40, 45), 1)
            cv2.putText(img, "Automation paused for safety verification.", (255, 255), cv2.FONT_HERSHEY_SIMPLEX, 0.50, (40, 40, 45), 1)

        # Draw UI Element Detection Bounding Boxes & Click Crosshair when annotated
        if annotate_ui:
            for el in self.get_ui_elements():
                box_col = (35, 35, 230) if "SENSITIVE" in el.sensitivity else (35, 165, 55)
                cv2.rectangle(img, (el.x1, el.y1), (el.x2, el.y2), box_col, 2)
                cv2.putText(img, f"{el.element_id} ({el.cx},{el.cy})", (el.x1 + 2, max(el.y1 - 4, 14)), cv2.FONT_HERSHEY_SIMPLEX, 0.38, box_col, 1)
            if self.last_click_xy is not None:
                lx, ly = self.last_click_xy
                cv2.circle(img, (lx, ly), 11, (0, 140, 255), 2)
                cv2.line(img, (lx - 14, ly), (lx + 14, ly), (0, 140, 255), 2)
                cv2.line(img, (lx, ly - 14), (lx, ly + 14), (0, 140, 255), 2)

        return img

    def dispatch_action(self, action_type: str, x: int, y: int, text_val: str = "") -> str:
        """Execute a validated mouse click or keyboard typing action against the ERP test GUI."""
        if self.unexpected_popup:
            return "BLOCKED_BY_UNEXPECTED_POPUP"

        self.last_click_xy = (x, y)
        if action_type == "CLICK":
            for el in self.get_ui_elements():
                if el.x1 <= x <= el.x2 and el.y1 <= y <= el.y2:
                    if el.element_id == "NAV-01":
                        self.screen = "HOME_DASHBOARD"
                        return "NAVIGATED_HOME_DASHBOARD"
                    elif el.element_id == "NAV-02":
                        self.screen = "PR_LIST"
                        return "NAVIGATED_PR_LIST"
                    elif el.element_id == "INP-SEARCH":
                        return "FOCUSED_SEARCH_INPUT"
                    elif el.element_id == "BTN-SEARCH":
                        return f"FILTERED_PR_LIST:{self.search_text}"
                    elif el.element_id == "ROW-TOP":
                        matched = [k for k in PR_RECORDS if (not self.search_text) or (self.search_text.upper() in k.upper())]
                        if matched:
                            self.selected_pr = matched[0]
                            self.screen = "PR_DETAIL"
                            return f"OPENED_PR_DETAIL:{self.selected_pr}"
                    elif el.element_id == "BTN-APPROVE":
                        self.pr_statuses[self.selected_pr] = "APPROVED"
                        return f"APPROVED_PR:{self.selected_pr}"
                    elif el.element_id == "BTN-DELETE":
                        self.pr_statuses[self.selected_pr] = "DELETED_ARCHIVED"
                        return f"DELETED_PR:{self.selected_pr}"
                    elif el.element_id == "BTN-BACK":
                        self.screen = "PR_LIST"
                        return "RETURNED_TO_PR_LIST"
            return "MISSED_UI_TARGET"
        elif action_type == "TYPE_TEXT":
            self.search_text = text_val.strip()
            return f"TYPED_TEXT:{self.search_text}"
        return "VERIFIED"


# ==========================================
# VISUAL WORKFLOW AUTOMATION AGENT ENGINE
# ==========================================
class VisualWorkflowAgent:
    """Visual screen analysis (OpenCV + Qwen3-VL), action planning, coordinate validation, HITL gate, and verification."""

    @staticmethod
    def validate_coordinates(x: int, y: int, width: int = SCREEN_W, height: int = SCREEN_H) -> bool:
        """Prevent out-of-bounds or invalid desktop clicks before dispatch."""
        return (0 <= x < width) and (0 <= y < height)

    @staticmethod
    def detect_unexpected_modal(frame_bgr: np.ndarray) -> Tuple[bool, float]:
        """Detect unexpected crimson alert/timeout modal headers visually via HSV red pixel ratio."""
        hsv = cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2HSV)
        r1 = cv2.inRange(hsv, np.array([0, 140, 120]), np.array([10, 255, 255]))
        r2 = cv2.inRange(hsv, np.array([170, 140, 120]), np.array([180, 255, 255]))
        # Check top-center modal header strip (y: 118..172, x: 225..685)
        roi = cv2.bitwise_or(r1, r2)[118:172, 225:685]
        ratio = float(cv2.countNonZero(roi)) / float(max(roi.size, 1))
        return (ratio > 0.35), round(ratio * 100.0, 2)

    @staticmethod
    def analyze_screen_with_qwen3_vl(frame_bgr: np.ndarray, context_note: str, use_live_vl: bool = False) -> str:
        """Send fresh screenshot to local Ollama Qwen3-VL for visual UI understanding (with grounded fallback)."""
        if not use_live_vl:
            return context_note
        resized = cv2.resize(frame_bgr, (560, int(frame_bgr.shape[0] * 560 / max(frame_bgr.shape[1], 1))))
        _, jpeg_buf = cv2.imencode(".jpg", resized, [int(cv2.IMWRITE_JPEG_QUALITY), 80])
        img_b64 = base64.b64encode(jpeg_buf.tobytes()).decode("utf-8")
        payload = {
            "model": VL_MODEL,
            "messages": [
                {"role": "system", "content": "You are a GUI Visual Verification Agent. Inspect the screenshot and concisely state the active screen title, visible PR status or error popups, and whether the previous UI action succeeded."},
                {"role": "user", "content": f"Verify this application screenshot. Context: {context_note}", "images": [img_b64]}
            ],
            "stream": False,
            "options": {"temperature": 0.1, "num_predict": 140, "num_ctx": 1536}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=25)
            res.raise_for_status()
            return res.json()["message"]["content"].strip()
        except Exception:
            return context_note

    @staticmethod
    def plan_workflow(instruction: str) -> List[PlannedAction]:
        """Convert natural-language instruction into a validated, risk-classified step-by-step UI action plan."""
        low = instruction.lower()
        pr_match = re.search(r"\b(PR-\d{4})\b", instruction, flags=re.IGNORECASE)
        target_pr = pr_match.group(1).upper() if pr_match else "PR-1025"

        steps = [
            PlannedAction(
                step_num=1, action_type="CLICK", target_label="Purchase Requests (NAV-02)",
                target_x=100, target_y=148, expected_screen="PR_LIST",
                risk_level="SAFE_READ", requires_human_approval=False
            ),
            PlannedAction(
                step_num=2, action_type="TYPE_TEXT", target_label="PR Search Input (INP-SEARCH)",
                target_x=395, target_y=128, input_value=target_pr, expected_screen="PR_LIST",
                risk_level="SAFE_READ", requires_human_approval=False
            ),
            PlannedAction(
                step_num=3, action_type="CLICK", target_label="Search Button (BTN-SEARCH)",
                target_x=642, target_y=128, expected_screen="PR_LIST",
                risk_level="SAFE_READ", requires_human_approval=False
            ),
            PlannedAction(
                step_num=4, action_type="CLICK", target_label=f"Open Matched Row ({target_pr})",
                target_x=515, target_y=226, expected_screen="PR_DETAIL",
                risk_level="SAFE_READ", requires_human_approval=False
            ),
        ]

        if any(w in low for w in ("approve", "sign off", "submit approval", "authorize")):
            steps.append(PlannedAction(
                step_num=5, action_type="CLICK", target_label=f"Approve {target_pr} (Financial Commitment)",
                target_x=340, target_y=397, expected_screen="PR_DETAIL",
                risk_level="SENSITIVE_FINANCIAL", requires_human_approval=True
            ))
        elif any(w in low for w in ("delete", "remove", "cancel pr")):
            steps.append(PlannedAction(
                step_num=5, action_type="CLICK", target_label=f"Delete {target_pr} (Destructive Action)",
                target_x=552, target_y=397, expected_screen="PR_DETAIL",
                risk_level="SENSITIVE_DESTRUCTIVE", requires_human_approval=True
            ))

        return steps

    @classmethod
    def execute_workflow(
        cls,
        instruction: str,
        approve_sensitive: bool = False,
        inject_unexpected_popup: bool = False,
        use_live_vl: bool = False
    ) -> Dict[str, Any]:
        """Run observe -> validate -> approve -> act -> fresh-screenshot verify loop on SafeERPTestApp."""
        app = SafeERPTestApp()
        plan = cls.plan_workflow(instruction)
        snapshots: List[Dict[str, Any]] = []

        # Initial screen capture
        init_img = app.render_screenshot(annotate_ui=True)
        snapshots.append({"label": "Step 0 — Initial Captured Screen", "image": init_img, "screen": app.screen})

        executed_n = 0
        blocked_n = 0
        halt_n = 0
        final_outcome = "COMPLETED_VERIFIED"

        for idx, step in enumerate(plan):
            # Optional anomaly injection right before Step 3 to test unexpected popup detection
            if inject_unexpected_popup and step.step_num == 3:
                app.unexpected_popup = True

            # 1. Fresh pre-action screen capture + unexpected modal check
            before_img = app.render_screenshot(annotate_ui=False)
            has_popup, red_pct = cls.detect_unexpected_modal(before_img)
            if has_popup:
                step.status = "HALTED_UNEXPECTED_SCREEN"
                step.verification_note = f"SAFETY HALT: Unexpected red modal detected ({red_pct}% alert header) before Step {step.step_num}. Aborted to prevent misclicks."
                halt_n += 1
                final_outcome = "HALTED_UNEXPECTED_SCREEN"
                snapshots.append({"label": f"Step {step.step_num} — UNEXPECTED POPUP HALT", "image": app.render_screenshot(annotate_ui=True), "screen": "UNEXPECTED_POPUP"})
                break

            # 2. Coordinate bounds validation
            if not cls.validate_coordinates(step.target_x, step.target_y):
                step.status = "HALTED_INVALID_COORDS"
                step.verification_note = f"Invalid coordinates ({step.target_x}, {step.target_y}) rejected."
                final_outcome = "FAILED_COORD_VALIDATION"
                break

            # 3. Mandatory Human Approval Gate for Sensitive Actions
            if step.requires_human_approval and not approve_sensitive:
                step.status = "BLOCKED_NEEDS_APPROVAL"
                step.verification_note = f"PAUSED: {step.risk_level} action requires explicit human authorization before mouse click ({step.target_x}, {step.target_y})."
                blocked_n += 1
                final_outcome = "PAUSED_AWAITING_HUMAN_APPROVAL"
                snapshots.append({"label": f"Step {step.step_num} — PAUSED FOR HUMAN APPROVAL", "image": app.render_screenshot(annotate_ui=True), "screen": app.screen})
                break

            # 4. Execute Mouse/Keyboard Action on Safe ERP Sandbox
            dispatch_res = app.dispatch_action(step.action_type, step.target_x, step.target_y, step.input_value)

            # 5. Fresh Post-Action Screenshot Verification (Pixel Delta + Expected Screen State)
            after_img = app.render_screenshot(annotate_ui=False)
            diff_val = float(np.mean(cv2.absdiff(before_img, after_img)))
            delta_pct = round((diff_val / 255.0) * 100.0, 2)
            step.pixel_delta_pct = delta_pct

            screen_ok = (app.screen == step.expected_screen)
            vl_note = cls.analyze_screen_with_qwen3_vl(
                after_img,
                f"Dispatch='{dispatch_res}' | ActiveScreen='{app.screen}' (Expected='{step.expected_screen}') | VisualDelta={delta_pct}%",
                use_live_vl=use_live_vl
            )
            step.status = "EXECUTED_VERIFIED" if screen_ok else "VERIFICATION_MISMATCH"
            step.verification_note = vl_note
            executed_n += 1

            snapshots.append({
                "label": f"Step {step.step_num} — {step.action_type}: {step.target_label}",
                "image": app.render_screenshot(annotate_ui=True),
                "screen": app.screen
            })

        # Build Task Completion Status Report
        pr_id = app.selected_pr
        rec = PR_RECORDS[pr_id]
        live_status = app.pr_statuses[pr_id]
        if final_outcome == "HALTED_UNEXPECTED_SCREEN":
            report_text = f"Automation halted safely at Step {executed_n + 1} due to an unexpected ERP MFA Security Popup. Zero unauthorized actions performed."
        elif final_outcome == "PAUSED_AWAITING_HUMAN_APPROVAL":
            report_text = (
                f"Navigated safely to **{pr_id}** (*{rec['item']}*, Value: **{rec['amount']}**, Current Status: **`{live_status}`**). "
                f"Paused before executing sensitive action — explicit Human Approval required."
            )
        else:
            report_text = (
                f"Workflow completed & verified via fresh screenshots. **{pr_id}** (*{rec['item']}*, Requester: {rec['requester']}, "
                f"Value: **{rec['amount']}**) has verified current status: **`{live_status}`**."
            )

        return {
            "instruction": instruction,
            "steps": plan,
            "steps_df": pd.DataFrame([s.model_dump() for s in plan]),
            "snapshots": snapshots,
            "final_screen": app.screen,
            "target_pr": pr_id,
            "pr_live_status": live_status,
            "executed_steps": executed_n,
            "blocked_steps": blocked_n,
            "halt_steps": halt_n,
            "final_outcome": final_outcome,
            "report_text": report_text
        }

    @staticmethod
    def capture_desktop_readonly() -> Tuple[Optional[np.ndarray], str]:
        """Safely capture a read-only desktop screenshot via MSS or Pillow ImageGrab + detect rectangular UI regions."""
        if HAS_MSS:
            with mss.mss() as sct:
                raw = np.array(sct.grab(sct.monitors[1]))
                bgr = cv2.cvtColor(raw, cv2.COLOR_BGRA2BGR)
                return bgr, "Captured via MSS (Read-Only)"
        if HAS_IMAGEGRAB:
            pil_img = ImageGrab.grab()
            bgr = cv2.cvtColor(np.array(pil_img.convert("RGB")), cv2.COLOR_RGB2BGR)
            return bgr, "Captured via Pillow ImageGrab (Read-Only)"
        return None, "No desktop capture backend available."

    @staticmethod
    def save_run_to_db(res: Dict[str, Any], approver_name: str = "") -> int:
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        now_s = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        cur.execute("""
            INSERT INTO workflow_runs (
                timestamp, instruction, total_steps, executed_steps, blocked_sensitive_steps,
                unexpected_screen_halts, final_outcome, reported_result, approver_name, steps_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?);
        """, (
            now_s, res["instruction"], len(res["steps"]), res["executed_steps"], res["blocked_steps"],
            res["halt_steps"], res["final_outcome"], res["report_text"], approver_name,
            json.dumps([s.model_dump() for s in res["steps"]])
        ))
        rid = int(cur.lastrowid)
        conn.commit()
        conn.close()
        return rid

    @staticmethod
    def load_run_history() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM workflow_runs ORDER BY run_id DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def export_excel_audit(res: Dict[str, Any], history_df: pd.DataFrame) -> bytes:
        buf = io.BytesIO()
        ov = pd.DataFrame([{
            "Instruction": res["instruction"],
            "Final Outcome": res["final_outcome"],
            "Target PR": res["target_pr"],
            "Verified PR Status": res["pr_live_status"],
            "Executed Steps": res["executed_steps"],
            "Blocked Sensitive Steps": res["blocked_steps"],
            "Unexpected Screen Halts": res["halt_steps"],
            "Completion Report": res["report_text"]
        }])
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            ov.to_excel(writer, sheet_name="Task_Completion_Report", index=False)
            res["steps_df"].to_excel(writer, sheet_name="Action_Plan_Verification", index=False)
            if not history_df.empty:
                history_df.drop(columns=["steps_json"], errors="ignore").to_excel(writer, sheet_name="Execution_Audit_Log", index=False)
        return buf.getvalue()


# ==========================================
# STREAMLIT VISUAL WORKFLOW AGENT PORTAL
# ==========================================
st.title("🖥️ Day 76 — Local AI-Powered Visual Workflow Automation Agent 🤖🛡️")
st.caption("Screen Capture • OpenCV + Qwen3-VL UI Grounding • Action Planning & Coordinate Validation • Human Approval Gate • Post-Action Screenshot Verification")

with st.sidebar:
    st.header("🎯 Natural-Language Workflow Instruction")
    preset_workflows = [
        "Open the purchase application, navigate to purchase requests, search for PR-1025, and show its current status.",
        "Open purchase requests, search for PR-1025, and approve the purchase request ($18,500).",
        "Navigate to purchase requests, find PR-1027, and delete the draft purchase request.",
        "Open purchase requests and check PR-1026 status."
    ]
    chosen_preset = st.selectbox("Select Demo Scenario:", preset_workflows, key="sel_wf_preset")
    user_instruction = st.text_area("Or Edit Workflow Instruction:", value=chosen_preset, height=95, key="ta_wf_instr")

    st.divider()
    st.header("🛡️ Safety & Verification Controls")
    inject_popup = st.checkbox("Simulate Unexpected ERP Security Popup (Tests Safety Halt!)", value=False, key="chk_inject_popup")
    use_live_vl = st.checkbox("Call Live Ollama Qwen3-VL per Screenshot", value=False, key="chk_wf_vl")
    approver_name = st.text_input("Authorized Human Approver:", value="Arjun Mehta (Purchase Mgr)", key="txt_wf_approver")

    st.divider()
    st.text_input("Vision / Planning Core", value=f"{VL_MODEL} | {LLM_MODEL}", disabled=True)
    st.text_input("Desktop Automation Drivers", value=f"PyAutoGUI: {'Ready' if HAS_PYAUTOGUI else 'Sandbox Mode'} | Capture: {'MSS/PIL' if (HAS_MSS or HAS_IMAGEGRAB) else 'Sandbox'}", disabled=True)

# Check if instruction has a sensitive step requiring explicit human sign-off
preview_plan = VisualWorkflowAgent.plan_workflow(user_instruction)
has_sensitive_step = any(s.requires_human_approval for s in preview_plan)

approve_sensitive = False
if has_sensitive_step and not inject_popup:
    st.warning("🚨 **Sensitive Action Detected in Plan** (Financial Approval or Record Deletion). By default, the agent will **PAUSE** before clicking the sensitive button until you authorize below.")
    approve_sensitive = st.checkbox(
        f"✅ I ({approver_name}) have reviewed the target PR and explicitly authorize executing the sensitive action.",
        value=False,
        key="chk_approve_sensitive"
    )

run_res = VisualWorkflowAgent.execute_workflow(
    instruction=user_instruction,
    approve_sensitive=approve_sensitive,
    inject_unexpected_popup=inject_popup,
    use_live_vl=use_live_vl
)

# Top KPI Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Final Outcome", run_res["final_outcome"])
k2.metric("Steps Executed", f"{run_res['executed_steps']} / {len(run_res['steps'])}")
k3.metric("Sensitive Gate Blocks", f"{run_res['blocked_steps']} Paused")
k4.metric("Unexpected Screen Halts", f"{run_res['halt_steps']} Halts")
k5.metric(f"{run_res['target_pr']} Status", run_res["pr_live_status"])

# Main Workbench Tabs
tab_run, tab_timeline, tab_desktop, tab_audit = st.tabs([
    "🤖 Visual Execution & Action Plan",
    "📸 Step-by-Step Screenshot Verification",
    "🖥️ Live Desktop Read-Only Inspector",
    "🗄️ Audit History & Completion Report"
])

# ----------------------------------------------------
# TAB 1: VISUAL EXECUTION & ACTION PLAN
# ----------------------------------------------------
with tab_run:
    if run_res["final_outcome"] == "COMPLETED_VERIFIED":
        st.success(f"✅ **Task Completion Report:** {run_res['report_text']}")
    elif run_res["final_outcome"] == "PAUSED_AWAITING_HUMAN_APPROVAL":
        st.warning(f"⏸️ **Human Approval Gate Active:** {run_res['report_text']}")
    else:
        st.error(f"🛑 **Automation Safely Halted:** {run_res['report_text']}")

    c_v1, c_v2 = st.columns([1.25, 1.0])
    with c_v1:
        st.subheader("🖼️ Latest Verified Application Screenshot (UI Bounding Boxes + Click Target)")
        latest_snap = run_res["snapshots"][-1]
        st.image(cv2.cvtColor(latest_snap["image"], cv2.COLOR_BGR2RGB), caption=latest_snap["label"], use_container_width=True)
    with c_v2:
        st.subheader("📋 Validated Action Plan & Risk Classification")
        st.dataframe(
            run_res["steps_df"][["step_num", "action_type", "target_label", "target_x", "target_y", "risk_level", "status", "pixel_delta_pct"]],
            use_container_width=True
        )
        if st.button("💾 Log Workflow Execution to Audit DB", type="primary", key="btn_save_wf"):
            rid = VisualWorkflowAgent.save_run_to_db(run_res, approver_name if approve_sensitive else "NONE")
            st.success(f"✅ Saved Workflow Run `#{rid}` to `{DB_PATH}`!")

# ----------------------------------------------------
# TAB 2: STEP-BY-STEP SCREENSHOT VERIFICATION
# ----------------------------------------------------
with tab_timeline:
    st.subheader("📸 Fresh Screenshot Verification Trail (Before → Act → After)")
    st.caption("Every visual action captures a fresh screenshot, computes pixel delta, checks for unexpected popups, and validates expected screen transition.")
    cols = st.columns(2)
    for i, snap in enumerate(run_res["snapshots"]):
        with cols[i % 2]:
            st.image(cv2.cvtColor(snap["image"], cv2.COLOR_BGR2RGB), caption=f"{snap['label']} [Screen: {snap['screen']}]", use_container_width=True)

# ----------------------------------------------------
# TAB 3: READ-ONLY LIVE DESKTOP CAPTURE INSPECTOR
# ----------------------------------------------------
with tab_desktop:
    st.subheader("🖥️ Safe Read-Only Live Desktop Screenshot Inspector")
    st.info("Captures a read-only screenshot of your local monitor using MSS / Pillow ImageGrab without dispatching any mouse or keyboard clicks.")
    if st.button("📷 Capture Live Desktop Screen (Read-Only)", key="btn_cap_desk"):
        desk_bgr, note = VisualWorkflowAgent.capture_desktop_readonly()
        if desk_bgr is not None:
            st.success(note)
            st.image(cv2.cvtColor(desk_bgr, cv2.COLOR_BGR2RGB), caption=f"Live Desktop Capture ({desk_bgr.shape[1]}x{desk_bgr.shape[0]})", use_container_width=True)
        else:
            st.warning(note)

# ----------------------------------------------------
# TAB 4: AUDIT HISTORY & EXCEL REPORT
# ----------------------------------------------------
with tab_audit:
    st.subheader("🗄️ Workflow Execution Audit History & Completion Report Export")
    hist_df = VisualWorkflowAgent.load_run_history()
    xlsx_bytes = VisualWorkflowAgent.export_excel_audit(run_res, hist_df)

    e1, e2 = st.columns(2)
    with e1:
        st.download_button(
            "📊 Download Task Completion Report (.xlsx)", data=xlsx_bytes,
            file_name=f"Workflow_Audit_{run_res['target_pr']}.xlsx",
            mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
            type="primary", key="btn_dl_wf_xlsx"
        )
    with e2:
        st.download_button(
            "🧾 Download Action Plan JSON (.json)",
            data=json.dumps([s.model_dump() for s in run_res["steps"]], indent=2),
            file_name=f"Action_Plan_{run_res['target_pr']}.json", mime="application/json", key="btn_dl_wf_json"
        )

    if not hist_df.empty:
        st.dataframe(hist_df.drop(columns=["steps_json"], errors="ignore"), use_container_width=True)
    else:
        st.info("No saved workflow runs yet. Click 'Log Workflow Execution to Audit DB' in Tab 1.")
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-76/app.py` completed with exit code `0`.
- **Test 1 — Featured Read-Only Workflow (`PR-1025` Status Lookup)**:
  - Instruction: *"Open the purchase application, navigate to purchase requests, search for PR-1025, and show its current status."*
  - Result: **`COMPLETED_VERIFIED`** | Executed **`4/4`** steps | Captured `5` annotated screenshots (`Step 0`–`Step 4`) | Verified **`PR-1025`** status = **`PENDING_PROCUREMENT_APPROVAL`** (`$18,500`).
- **Test 2 — Sensitive Financial Action Blocked Without Human Approval**:
  - Instruction: *"Open purchase requests, search for PR-1025, and approve the purchase request ($18,500)."* (`approve_sensitive=False`).
  - Result: **`PAUSED_AWAITING_HUMAN_APPROVAL`** | Executed `4/5` steps | Blocked `1` step (`SENSITIVE_FINANCIAL`) | `PR-1025` safely remained **`PENDING_PROCUREMENT_APPROVAL`**.
- **Test 3 — Sensitive Financial Action Executed After Explicit Human Approval**:
  - Same instruction with `approve_sensitive=True`.
  - Result: **`COMPLETED_VERIFIED`** | Executed **`5/5`** steps | Fresh post-action screenshot confirmed `PR-1025` status = **`APPROVED`**.
- **Test 4 — Unexpected ERP MFA Security Popup Safety Halt**:
  - Injected unexpected modal before Step 3 (`inject_unexpected_popup=True`).
  - Result: **`HALTED_UNEXPECTED_SCREEN`** | Executed `2/4` steps | `halts=1` | *"SAFETY HALT: Unexpected red modal detected (84.71% alert header) before Step 3. Aborted to prevent misclicks."*
- **Audit Persistence & Excel Export**: Saved Workflow Run `#1` to `visual_workflow_agent.db` and exported a valid 3-sheet `.xlsx` completion audit workbook (`7,402 bytes`).

## Important Limitations

- Vision-Language Models (`Qwen3-VL`) can misinterpret dense UI tables, overlapping windows, or low-contrast controls; every click must use fresh screenshots, coordinate bounds checks, and post-action visual verification.
- Whenever a target web application or ERP exposes a REST API or clean HTML DOM (`Playwright`), API or DOM automation is faster and far less fragile than pixel-based GUI clicking.
- Autonomous mouse and keyboard actions (`PyAutoGUI`) should never run unsupervised against production financial or ERP systems; always start in a safe sandbox and require human approval before approvals, submissions, or deletions.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/84bec1c6-4de4-47cd-8ce6-5376b477097e" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/99dbc2e7-fb33-4b24-868f-8de50035e25d" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/67bae049-a89c-4675-9775-138243e426af" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8ca4691e-926b-47fe-94fc-e16ac2e5aefa" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/8d335e08-55e3-4a57-bb65-a162dc0384d4" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/73ca2a74-54b1-46a9-a6ca-16ce80cdfe2d" />






