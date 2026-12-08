# 🚀 Day 71 — Build a Local AI-Powered Manufacturing Visual Defect Detection Agent 🏭🔍👁️

## Objective

Build an autonomous, 100% offline Manufacturing Visual Defect Detection Agent powered by Python, OpenCV, Pillow, PyTorch, optional Ultralytics YOLO integration, SQLite3, Plotly, OpenPyXL, Streamlit, and local Ollama (`Qwen3-VL`). Designed for precision manufacturing quality control (mould bases, machined steel plates, CNC bolt flanges, and bearing housings), the system detects, classifies, and localizes visible surface defects—scratches, stress cracks, dents, rust/corrosion, missing features, and machining chatter—generates both bounding-box and pixel-level segmentation annotations, compares inspected parts against Golden Master reference images, applies configurable quality severity and disposition rules (`PASS` / `HOLD_MRB` / `REJECT`), produces grounded multimodal Qwen3-VL root-cause quality reports, and logs Human QC Inspector sign-offs with confidence-vs-accuracy calibration auditing.

## Technologies Used

- Python
- Streamlit (4-Tab Smart Manufacturing Visual QC Workbench)
- OpenCV (`cv2` — Image Preprocessing, Golden-Master Subtraction, HSV Oxidation Segmentation, Morphological Cleaning, Contour Localization & Pixel-Level Segmentation Masks)
- Pillow (`PIL` — Multi-Format Uploaded Image Decoding)
- Ollama – `Qwen3-VL` (Local Multimodal Vision-Language AI for Visual Quality Root-Cause Analysis & Containment Recommendations)
- PyTorch & Ultralytics YOLO Readiness Hook (Extensible Deep-Learning Detector Integration)
- SQLite3 (`visual_qc_inspections.db` — Persistent Inspection Audit History & Human QC Sign-Off Log)
- Pandas, NumPy & Pydantic (Structured Defect Telemetry & Configurable Quality Rules)
- Plotly Express (Bounding Box vs. Pixel Segmentation Charts, Defect Distribution & Calibration Analytics)
- OpenPyXL (Multi-Sheet `.xlsx` Quality Inspection Report Export)

## Work Completed

1. **Realistic CNC / Mould Base Inspection Scenarios & Multi-Format Upload**
   - Built an OpenCV brushed-metal industrial part generator paired with exact defect-free **Golden Master Reference Images** for 4 realistic shop-floor inspection cases:
     - `MOULD-PLATE-H13-01`: H13 Hardened Injection Mould Base Plate (diagonal scratch + rust/corrosion patch + cavity impact dent).
     - `CNC-FLANGE-SS316-02`: SS316 Precision 6-Bolt CNC Hydraulic Flange (missing M10 bolt bore + jagged branching radial stress crack).
     - `GEAR-HOUSING-AL6061-03`: AL6061-T6 CNC Bearing & Gear Housing Face (end-mill chatter pitting cluster + surface scratch).
     - `PASS-REF-PLATE-04`: H13 Certified Golden-Control Plate (zero defects — verifies zero false rejects).
   - Supports uploading custom PNG/JPG/BMP shop-floor component photos with or without a Golden Master Reference image.

2. **Multi-Cue OpenCV Localization, Pixel-Level Segmentation & Physics-Grounded Classification**
   - Supports both **Golden-Master Reference Comparison** (`absdiff` + HSV oxidation) and **Single-Image Local Residual** inspection (`CLAHE` + Gaussian background residual + HSV oxidation).
   - Computes both rectangular **Bounding Boxes** (`[x1, y1, x2, y2]`, `bbox_area_px`) and **Pixel-Level Segmentation Masks** (`pixel_mask_area_px`, `mask_to_bbox_ratio`) alongside rotation-invariant aspect ratio (`cv2.minAreaRect`) and convex hull solidity to classify `CRACK`, `MISSING_FEATURE`, `RUST_CORROSION`, `DENT`, `SCRATCH`, and `MACHINING_DEFECT`.

3. **Configurable Quality Tolerance Rules, Multimodal `Qwen3-VL` Reporting & Human QC Sign-Off**
   - Separates defect detection from configurable quality disposition rules (`PASS`, `HOLD_MRB`, `REJECT`), including area-based severity upgrades (e.g., long scratches upgraded from `MINOR` to `MAJOR`).
   - Encodes annotated inspection images as Base64 JPEG and submits them with verified CV telemetry to local Ollama `Qwen3-VL` (with a structured deterministic engineering fallback when Ollama is offline).
   - Enforces **Human-in-the-Loop QC Sign-Off** (`CONFIRMED_ACCURATE`, `FALSE_POSITIVE_OVERRIDE_PASS`, `ESCALATE_ENGINEERING_MRB`) to audit real **Human-Verified Accuracy vs. Model Confidence** and export multi-sheet OpenPyXL quality reports.

## Workflow

Manufacturing Component Image (+ Optional Golden Master Reference) → Image Upload / Scenario Selection → Preprocessing & Alignment → OpenCV Multi-Cue Defect Detection (Reference Diff / Local Residual + HSV Oxidation) → Morphological Cleaning → Localization (Bounding Boxes) & Pixel-Level Segmentation Masks → Physics-Grounded Defect Classification → Configurable Severity & Disposition Rules (`PASS` / `HOLD_MRB` / `REJECT`) → Local `Qwen3-VL` Multimodal Root-Cause Explanation → Annotated Inspection Image & Multi-Sheet Excel Quality Report → Human QC Inspector Verification & SQLite3 Audit Log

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
torch
```

### `app.py`
```python
import io
import os
import json
import base64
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

# Optional YOLO (Ultralytics) deep-learning detector hook for custom-trained plant weights
try:
    from ultralytics import YOLO
    HAS_YOLO = True
except ImportError:
    HAS_YOLO = False

# ==========================================
# CONFIGURATION & DEFECT TAXONOMY
# ==========================================
VL_MODEL_NAME = os.getenv("OLLAMA_VL_MODEL", "qwen3-vl:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "visual_qc_inspections.db"

DEFECT_COLORS_BGR = {
    "CRACK": (36, 28, 237),             # Crimson Red
    "MISSING_FEATURE": (204, 50, 153),  # Magenta / Purple
    "RUST_CORROSION": (0, 115, 230),    # Rust Orange
    "DENT": (235, 130, 30),             # Cobalt Blue
    "SCRATCH": (0, 195, 255),           # Amber Yellow
    "MACHINING_DEFECT": (180, 180, 0),  # Teal Cyan
}

DEFECT_SEVERITY_BASE = {
    "CRACK": "CRITICAL",
    "MISSING_FEATURE": "CRITICAL",
    "RUST_CORROSION": "MAJOR",
    "DENT": "MAJOR",
    "MACHINING_DEFECT": "MAJOR",
    "SCRATCH": "MINOR",
}

st.set_page_config(
    page_title="Day 71 - Manufacturing Visual Defect Detection Agent",
    page_icon="🏭",
    layout="wide"
)

# ==========================================
# PYDANTIC QUALITY INSPECTION SCHEMAS
# ==========================================
class DefectItem(BaseModel):
    defect_id: str
    defect_type: str
    severity: str
    confidence: float
    x1: int
    y1: int
    x2: int
    y2: int
    bbox_area_px: int
    pixel_mask_area_px: int
    mask_to_bbox_ratio: float
    aspect_ratio: float
    solidity: float
    surface_pct: float


class QualityRuleConfig(BaseModel):
    min_defect_area_px: int = 120
    diff_threshold: int = 26
    major_area_threshold_px: int = 900
    max_allowed_minor: int = 1
    min_confidence: float = 0.55


# ==========================================
# INSPECTION HISTORY DATABASE (SQLite3)
# ==========================================
def init_qc_db():
    """Initialize SQLite3 inspection log storing CV findings, Qwen3-VL summary, and human QC sign-off."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS inspections (
        inspection_id INTEGER PRIMARY KEY AUTOINCREMENT,
        timestamp TIMESTAMP NOT NULL,
        part_code VARCHAR(80) NOT NULL,
        batch_id VARCHAR(50) NOT NULL,
        inspection_mode VARCHAR(40) NOT NULL,
        defect_count INT NOT NULL,
        critical_count INT NOT NULL,
        major_count INT NOT NULL,
        minor_count INT NOT NULL,
        total_defect_px INT NOT NULL,
        defect_surface_pct REAL NOT NULL,
        avg_confidence REAL NOT NULL,
        ai_disposition VARCHAR(20) NOT NULL,
        defect_types TEXT NOT NULL,
        human_qc_status VARCHAR(30) DEFAULT 'PENDING_REVIEW',
        human_qc_notes TEXT DEFAULT '',
        defects_json TEXT NOT NULL
    );
    """)
    conn.commit()
    conn.close()


init_qc_db()

# ==========================================
# SYNTHETIC INDUSTRIAL PART & GOLDEN-MASTER GENERATOR
# ==========================================
def _create_brushed_steel_plate(width: int = 640, height: int = 480, seed: int = 42, metal_tone: int = 182) -> np.ndarray:
    """Generate a realistic brushed CNC-machined steel/aluminum plate with subtle directional grain and chamfered border."""
    rng = np.random.default_rng(seed)
    base = np.full((height, width), metal_tone, dtype=np.float32)

    # Subtle horizontal brushed CNC milling lines
    row_streaks = rng.normal(0, 3.2, size=(height, 1)).astype(np.float32)
    fine_grain = rng.normal(0, 2.2, size=(height, width)).astype(np.float32)
    plate = np.clip(base + row_streaks + fine_grain, 0, 255).astype(np.uint8)
    img = cv2.cvtColor(plate, cv2.COLOR_GRAY2BGR)

    # Subtle steel blue-gray metallic tint
    img[:, :, 0] = np.clip(img[:, :, 0].astype(np.int16) + 5, 0, 255).astype(np.uint8)
    img[:, :, 2] = np.clip(img[:, :, 2].astype(np.int16) - 3, 0, 255).astype(np.uint8)

    # Machined outer chamfer frame
    cv2.rectangle(img, (18, 18), (width - 18, height - 18), (115, 118, 122), 3)
    cv2.rectangle(img, (24, 24), (width - 24, height - 24), (210, 212, 215), 1)

    # Four standard precision corner guide-pin counterbores
    for (cx, cy) in [(62, 62), (width - 62, 62), (62, height - 62), (width - 62, height - 62)]:
        cv2.circle(img, (cx, cy), 22, (128, 130, 134), -1)
        cv2.circle(img, (cx, cy), 14, (58, 60, 64), -1)
        cv2.circle(img, (cx, cy), 22, (205, 208, 212), 2)

    return img


def generate_industrial_scenario(scenario_key: str) -> Tuple[np.ndarray, np.ndarray, Dict[str, str]]:
    """Return (golden_master_bgr, inspected_part_bgr, metadata) for realistic shop-floor inspection demos."""
    if scenario_key == "MOULD-PLATE-H13-01":
        golden = _create_brushed_steel_plate(seed=101, metal_tone=184)
        # Central mould cavity pocket
        cv2.rectangle(golden, (185, 135), (455, 345), (156, 159, 164), -1)
        cv2.rectangle(golden, (185, 135), (455, 345), (105, 108, 112), 2)
        inspected = golden.copy()

        # 1. Surface Scratch (diagonal linear score across upper-right face)
        cv2.line(inspected, (340, 62), (515, 152), (55, 58, 62), 3)
        cv2.line(inspected, (342, 65), (517, 155), (235, 238, 242), 1)

        # 2. Rust & Corrosion Patch (oxidized reddish-brown cluster lower-left)
        rng = np.random.default_rng(77)
        rust_center = (148, 348)
        for _ in range(95):
            dx = int(rng.normal(0, 18))
            dy = int(rng.normal(0, 14))
            r = int(rng.integers(3, 10))
            col = (int(rng.integers(18, 42)), int(rng.integers(68, 108)), int(rng.integers(148, 198)))
            cv2.circle(inspected, (rust_center[0] + dx, rust_center[1] + dy), r, col, -1)

        # 3. Impact Dent (circular depressed shadow inside mould pocket)
        dent_mask = np.zeros((480, 640), dtype=np.float32)
        cv2.circle(dent_mask, (320, 248), 24, 1.0, -1)
        dent_mask = cv2.GaussianBlur(dent_mask, (21, 21), 7)
        for ch in range(3):
            inspected[:, :, ch] = np.clip(inspected[:, :, ch] - dent_mask * 72, 0, 255).astype(np.uint8)

        meta = {
            "part_code": "MOULD-PLATE-H13-01",
            "part_name": "H13 Hardened Injection Mould Base Plate",
            "batch_id": "BATCH-2026-M412",
            "material": "H13 Tool Steel (52 HRC)",
            "expected_notes": "Contains diagonal surface scratch, coolant-induced rust patch, and cavity impact dent."
        }
        return golden, inspected, meta

    elif scenario_key == "CNC-FLANGE-SS316-02":
        golden = _create_brushed_steel_plate(seed=202, metal_tone=188)
        # Circular precision bolt-circle flange with 6 drilled M10 bolt holes
        cx, cy = 320, 240
        cv2.circle(golden, (cx, cy), 145, (142, 145, 150), 3)
        cv2.circle(golden, (cx, cy), 54, (62, 64, 68), -1)
        cv2.circle(golden, (cx, cy), 54, (212, 214, 218), 2)

        bolt_positions = []
        for k in range(6):
            ang = np.deg2rad(k * 60)
            bx = int(cx + 102 * np.cos(ang))
            by = int(cy + 102 * np.sin(ang))
            bolt_positions.append((bx, by))
            cv2.circle(golden, (bx, by), 16, (44, 46, 50), -1)
            cv2.circle(golden, (bx, by), 16, (210, 212, 215), 2)

        inspected = golden.copy()

        # 1. Missing Component / Un-Drilled Bolt Bore (index 0 at 3 o'clock filled with raw steel)
        mx, my = bolt_positions[0]
        cv2.circle(inspected, (mx, my), 19, (186, 189, 193), -1)

        # 2. Structural Stress Crack (jagged dark fracture propagating from central bore)
        crack_pts = np.array([
            [266, 232], [238, 224], [214, 236], [186, 222], [158, 235], [132, 226]
        ], dtype=np.int32)
        cv2.polylines(inspected, [crack_pts], False, (15, 16, 18), 5)
        branch_pts = np.array([[214, 236], [198, 258], [182, 272]], dtype=np.int32)
        cv2.polylines(inspected, [branch_pts], False, (18, 20, 22), 4)

        meta = {
            "part_code": "CNC-FLANGE-SS316-02",
            "part_name": "SS316 Precision 6-Bolt CNC Hydraulic Flange",
            "batch_id": "BATCH-2026-F809",
            "material": "Stainless Steel 316L",
            "expected_notes": "Missing 3-o'clock M10 bolt bore and jagged radial stress crack from central shaft bore."
        }
        return golden, inspected, meta

    elif scenario_key == "GEAR-HOUSING-AL6061-03":
        golden = _create_brushed_steel_plate(seed=303, metal_tone=194)
        cv2.rectangle(golden, (130, 110), (510, 370), (168, 171, 176), 2)
        inspected = golden.copy()

        # 1. Machining Chatter / Pitting Cluster (irregular multi-pit milling marks)
        rng = np.random.default_rng(505)
        for i in range(18):
            px = 210 + (i % 6) * 18 + int(rng.integers(-3, 4))
            py = 185 + (i // 6) * 16 + int(rng.integers(-3, 4))
            cv2.ellipse(inspected, (px, py), (9, 5), 25, 0, 360, (78, 80, 84), -1)

        # 2. Long Surface Scratch along lower edge
        cv2.line(inspected, (165, 342), (445, 336), (68, 70, 74), 3)

        meta = {
            "part_code": "GEAR-HOUSING-AL6061-03",
            "part_name": "AL6061-T6 CNC Bearing & Gear Housing Face",
            "batch_id": "BATCH-2026-A219",
            "material": "Aluminum 6061-T6",
            "expected_notes": "Tool chatter pitting cluster from worn end-mill plus horizontal handling scratch."
        }
        return golden, inspected, meta

    else:  # PASS-REF-PLATE-04 (Clean Zero-Defect Control)
        golden = _create_brushed_steel_plate(seed=404, metal_tone=185)
        cv2.rectangle(golden, (190, 140), (450, 340), (160, 163, 167), -1)
        cv2.rectangle(golden, (190, 140), (450, 340), (112, 115, 120), 2)
        # Tiny realistic sensor/lighting noise (< threshold) — zero actual defects
        rng = np.random.default_rng(999)
        sensor_noise = rng.normal(0, 1.5, size=golden.shape)
        inspected = np.clip(golden.astype(np.float32) + sensor_noise, 0, 255).astype(np.uint8)

        meta = {
            "part_code": "PASS-REF-PLATE-04",
            "part_name": "H13 Certified Golden-Control Plate (Zero Defects)",
            "batch_id": "BATCH-2026-Q001",
            "material": "H13 Tool Steel",
            "expected_notes": "Defect-free reference control part verifying zero false rejects."
        }
        return golden, inspected, meta


# ==========================================
# COMPUTER VISION & MULTIMODAL QC ENGINE
# ==========================================
class VisualDefectInspectionEngine:
    """OpenCV defect detection, pixel segmentation, rule-based severity grading, and Qwen3-VL analysis."""

    @staticmethod
    def preprocess_image(img_bgr: np.ndarray, max_width: int = 800) -> np.ndarray:
        """Resize oversized photos while preserving aspect ratio for consistent CV inference."""
        h, w = img_bgr.shape[:2]
        if w > max_width:
            scale = max_width / float(w)
            img_bgr = cv2.resize(img_bgr, (int(w * scale), int(h * scale)), interpolation=cv2.INTER_AREA)
        return img_bgr

    @staticmethod
    def _compute_rust_mask(img_bgr: np.ndarray) -> np.ndarray:
        """Detect oxidized reddish-orange/brown rust pixels in HSV + RGB channel space."""
        hsv = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2HSV)
        lower_rust = np.array([3, 55, 35], dtype=np.uint8)
        upper_rust = np.array([25, 255, 225], dtype=np.uint8)
        hsv_mask = cv2.inRange(hsv, lower_rust, upper_rust)
        # Require Red channel noticeably stronger than Blue channel to exclude neutral metal
        b, g, r = cv2.split(img_bgr)
        warm_mask = ((r.astype(np.int16) - b.astype(np.int16)) >= 32).astype(np.uint8) * 255
        return cv2.bitwise_and(hsv_mask, warm_mask)

    @classmethod
    def inspect_component(
        cls,
        inspected_bgr: np.ndarray,
        rules: QualityRuleConfig,
        reference_bgr: Optional[np.ndarray] = None
    ) -> Dict[str, Any]:
        """Run CV preprocessing, localization (bounding boxes), pixel segmentation, classification, and severity grading."""
        insp = cls.preprocess_image(inspected_bgr.copy())
        h, w = insp.shape[:2]
        total_surface_px = h * w

        insp_gray = cv2.cvtColor(insp, cv2.COLOR_BGR2GRAY)
        insp_blur = cv2.GaussianBlur(insp_gray, (5, 5), 0)
        rust_mask_full = cls._compute_rust_mask(insp)

        ref_gray_aligned = None
        if reference_bgr is not None:
            ref_resized = cv2.resize(reference_bgr, (w, h), interpolation=cv2.INTER_AREA)
            ref_gray_aligned = cv2.cvtColor(ref_resized, cv2.COLOR_BGR2GRAY)
            ref_blur = cv2.GaussianBlur(ref_gray_aligned, (5, 5), 0)
            diff_map = cv2.absdiff(ref_blur, insp_blur)
            _, binary_diff = cv2.threshold(diff_map, rules.diff_threshold, 255, cv2.THRESH_BINARY)
            combined_mask = cv2.bitwise_or(binary_diff, rust_mask_full)
            mode_label = "Golden-Master Reference Comparison + HSV Oxidation"
        else:
            # Single-image reference-free mode: CLAHE + local surface background residual + morphological hat filters
            clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
            norm_gray = clahe.apply(insp_gray)
            local_bg = cv2.GaussianBlur(norm_gray, (41, 41), 0)
            diff_map = cv2.absdiff(norm_gray, local_bg)
            _, binary_diff = cv2.threshold(diff_map, max(rules.diff_threshold + 12, 36), 255, cv2.THRESH_BINARY)
            combined_mask = cv2.bitwise_or(binary_diff, rust_mask_full)
            # Exclude outer 28px border chamfer artifacts in single-image mode
            border_mask = np.zeros_like(combined_mask)
            border_mask[28:h - 28, 28:w - 28] = 255
            combined_mask = cv2.bitwise_and(combined_mask, border_mask)
            mode_label = "Single-Image Local Residual + Morphological + HSV"

        # Clean micro-noise and connect broken edges of scratches/cracks/chatter clusters
        kernel_close = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (11, 11))
        kernel_open = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3))
        seg_mask = cv2.morphologyEx(combined_mask, cv2.MORPH_CLOSE, kernel_close)
        seg_mask = cv2.morphologyEx(seg_mask, cv2.MORPH_OPEN, kernel_open)

        contours, _ = cv2.findContours(seg_mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

        defects: List[DefectItem] = []
        annotated_bbox = insp.copy()
        annotated_seg = insp.copy()
        seg_overlay = insp.copy()

        defect_idx = 0
        for cnt in contours:
            pixel_area = int(cv2.contourArea(cnt))
            if pixel_area < rules.min_defect_area_px:
                continue

            x, y, bw, bh = cv2.boundingRect(cnt)
            bbox_area = max(bw * bh, 1)
            mask_to_bbox = round(pixel_area / float(bbox_area), 3)

            # Rotation-invariant aspect ratio via minAreaRect (accurately measures diagonal scratches/cracks)
            (_, _), (rw, rh), _ = cv2.minAreaRect(cnt)
            aspect_ratio = round(max(rw, rh) / max(min(rw, rh), 1.0), 2)

            hull_area = max(cv2.contourArea(cv2.convexHull(cnt)), 1.0)
            solidity = round(pixel_area / float(hull_area), 3)

            # Contour-level pixel mask statistics
            c_mask = np.zeros((h, w), dtype=np.uint8)
            cv2.drawContours(c_mask, [cnt], -1, 255, -1)

            rust_overlap = cv2.countNonZero(cv2.bitwise_and(rust_mask_full, c_mask))
            rust_fraction = rust_overlap / max(pixel_area, 1.0)

            mean_insp_val = float(cv2.mean(insp_gray, mask=c_mask)[0])
            mean_diff_val = float(cv2.mean(diff_map, mask=c_mask)[0])
            mean_ref_val = float(cv2.mean(ref_gray_aligned, mask=c_mask)[0]) if ref_gray_aligned is not None else mean_insp_val + mean_diff_val
            brightness_delta = mean_insp_val - mean_ref_val  # Positive = dark reference feature is now bright metal (missing bore/bolt)

            # Physics-grounded multi-cue defect classification
            if rust_fraction >= 0.30:
                d_type = "RUST_CORROSION"
                conf = min(0.98, 0.72 + 0.26 * rust_fraction)
            elif ref_gray_aligned is not None and brightness_delta > 45 and solidity >= 0.75 and aspect_ratio < 2.2:
                d_type = "MISSING_FEATURE"
                conf = min(0.98, 0.78 + min(0.20, brightness_delta / 250.0))
            elif (aspect_ratio >= 2.0 and solidity < 0.60 and mean_insp_val < 135) or (aspect_ratio >= 2.8 and solidity < 0.68 and mean_insp_val < 135):
                d_type = "CRACK"
                conf = min(0.96, 0.74 + min(0.22, mean_diff_val / 160.0))
            elif aspect_ratio >= 3.0:
                d_type = "SCRATCH"
                conf = min(0.96, 0.72 + min(0.24, aspect_ratio / 25.0))
            elif solidity >= 0.80 and aspect_ratio < 2.0 and mean_diff_val >= 20:
                d_type = "DENT"
                conf = min(0.95, 0.70 + min(0.24, mean_diff_val / 140.0))
            else:
                d_type = "MACHINING_DEFECT"
                conf = min(0.94, 0.68 + min(0.24, mean_diff_val / 150.0))

            conf = round(float(conf), 3)
            if conf < rules.min_confidence:
                continue

            # Assign severity via configurable quality rules
            severity = DEFECT_SEVERITY_BASE[d_type]
            if severity == "MINOR" and pixel_area >= rules.major_area_threshold_px:
                severity = "MAJOR"

            defect_idx += 1
            d_id = f"DEF-{defect_idx:02d}"
            surface_pct = round((pixel_area / float(total_surface_px)) * 100.0, 3)

            defects.append(DefectItem(
                defect_id=d_id,
                defect_type=d_type,
                severity=severity,
                confidence=conf,
                x1=int(x), y1=int(y), x2=int(x + bw), y2=int(y + bh),
                bbox_area_px=int(bbox_area),
                pixel_mask_area_px=int(pixel_area),
                mask_to_bbox_ratio=float(mask_to_bbox),
                aspect_ratio=float(aspect_ratio),
                solidity=float(solidity),
                surface_pct=float(surface_pct)
            ))

            color = DEFECT_COLORS_BGR.get(d_type, (0, 255, 255))
            # Draw Bounding Box Annotation
            cv2.rectangle(annotated_bbox, (x, y), (x + bw, y + bh), color, 2)
            label = f"{d_id}: {d_type} ({int(conf * 100)}%)"
            (tw, th), _ = cv2.getTextSize(label, cv2.FONT_HERSHEY_SIMPLEX, 0.48, 1)
            ly = max(y - 6, th + 6)
            cv2.rectangle(annotated_bbox, (x, ly - th - 5), (x + tw + 6, ly + 3), color, -1)
            cv2.putText(annotated_bbox, label, (x + 3, ly - 2), cv2.FONT_HERSHEY_SIMPLEX, 0.48, (255, 255, 255), 1, cv2.LINE_AA)

            # Draw Pixel-Level Segmentation Mask Overlay
            cv2.drawContours(seg_overlay, [cnt], -1, color, -1)
            cv2.drawContours(annotated_seg, [cnt], -1, color, 2)

        annotated_seg = cv2.addWeighted(seg_overlay, 0.45, annotated_seg, 0.55, 0)
        heatmap_bgr = cv2.applyColorMap(cv2.normalize(diff_map, None, 0, 255, cv2.NORM_MINMAX), cv2.COLORMAP_INFERNO)

        # Overall Part Quality Disposition Rule Engine
        crit_n = sum(1 for d in defects if d.severity == "CRITICAL")
        maj_n = sum(1 for d in defects if d.severity == "MAJOR")
        min_n = sum(1 for d in defects if d.severity == "MINOR")

        if crit_n > 0 or maj_n >= 2:
            disposition = "REJECT"
        elif maj_n == 1 or min_n > rules.max_allowed_minor:
            disposition = "HOLD_MRB"
        else:
            disposition = "PASS"

        total_def_px = sum(d.pixel_mask_area_px for d in defects)
        total_def_pct = round((total_def_px / float(total_surface_px)) * 100.0, 3)
        avg_conf = round(float(np.mean([d.confidence for d in defects])), 3) if defects else 1.0

        return {
            "mode_label": mode_label,
            "defects": defects,
            "defects_df": pd.DataFrame([d.model_dump() for d in defects]) if defects else pd.DataFrame(),
            "disposition": disposition,
            "critical_count": crit_n,
            "major_count": maj_n,
            "minor_count": min_n,
            "total_defect_px": total_def_px,
            "defect_surface_pct": total_def_pct,
            "avg_confidence": avg_conf,
            "inspected_bgr": insp,
            "annotated_bbox_bgr": annotated_bbox,
            "annotated_seg_bgr": annotated_seg,
            "diff_heatmap_bgr": heatmap_bgr,
            "seg_mask_binary": seg_mask,
        }

    @staticmethod
    def analyze_with_qwen3_vl(
        annotated_bgr: np.ndarray,
        inspection_result: Dict[str, Any],
        part_meta: Dict[str, str],
        engineer_prompt: str
    ) -> str:
        """Send annotated inspection image + deterministic CV findings to local Ollama Qwen3-VL (with grounded fallback)."""
        _, jpeg_buf = cv2.imencode(".jpg", annotated_bgr, [int(cv2.IMWRITE_JPEG_QUALITY), 85])
        img_b64 = base64.b64encode(jpeg_buf.tobytes()).decode("utf-8")

        defects: List[DefectItem] = inspection_result["defects"]
        cv_summary = json.dumps([d.model_dump() for d in defects], indent=2) if defects else "No visible defects detected."

        system_prompt = (
            "You are a Senior Manufacturing Quality Control & Vision AI Engineer. "
            "Review the annotated inspection image alongside the verified OpenCV defect measurements. "
            "Provide: (1) Visual Defect Summary referencing exact Defect IDs, (2) Likely Manufacturing Root Cause for each defect "
            "(e.g., CNC tool wear, coolant oxidation, handling impact, G-code/drilling omission), "
            "(3) Recommended Containment & Corrective Action, and (4) explicit reminder that final disposition requires Human QC Inspector approval. "
            "Never invent defects that are not present in the image or CV log."
        )

        user_msg = (
            f"Engineer Question: {engineer_prompt}\n"
            f"Component: {part_meta['part_code']} — {part_meta['part_name']} ({part_meta.get('material', 'Machined Metal')})\n"
            f"AI Rule Disposition: {inspection_result['disposition']} "
            f"(Critical: {inspection_result['critical_count']}, Major: {inspection_result['major_count']}, Minor: {inspection_result['minor_count']})\n"
            f"Verified CV Defect Telemetry:\n{cv_summary}"
        )

        payload = {
            "model": VL_MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_msg, "images": [img_b64]}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 500, "num_ctx": 2048}
        }

        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            # Grounded deterministic engineering inspection analysis when Ollama Qwen3-VL is offline
            if not defects:
                return (
                    f"### ✅ Visual Quality Assessment — `{part_meta['part_code']}` (`PASS`)\n\n"
                    f"- **Surface Inspection Result:** Zero surface scratches, cracks, dents, oxidation, or missing features exceeded quality tolerances "
                    f"(`0 px²` defective area, `{inspection_result['defect_surface_pct']}%` of part face).\n"
                    f"- **Recommended Action:** Release batch **`{part_meta['batch_id']}`** to next downstream operation pending Human Quality Inspector sign-off."
                )

            root_cause_map = {
                "CRACK": "Excessive quenching/thermal stress or high cutting-force shock; risk of catastrophic failure in service.",
                "MISSING_FEATURE": "Skipped CNC toolpath operation, broken drill bit without tool-breakage sensor trigger, or assembly omission.",
                "RUST_CORROSION": "Spent/contaminated water-soluble coolant or delayed anti-corrosion oil coating after machining.",
                "DENT": "Fixture clamping over-torque or part-to-part impact during bin handling/transit.",
                "SCRATCH": "Chip drag under workholding jaws, burred transfer rails, or unpadded stacking.",
                "MACHINING_DEFECT": "Dull/chipped CNC end-mill, spindle vibration chatter, or incorrect feed/speed parameters."
            }

            lines = [
                f"### 🔬 Multimodal Visual QC Report — `{part_meta['part_code']}` (AI Disposition: **`{inspection_result['disposition']}`**)",
                f"**Detection Pipeline:** `{inspection_result['mode_label']}` | **Total Defective Area:** `{inspection_result['total_defect_px']} px²` (`{inspection_result['defect_surface_pct']}%` of surface)\n"
            ]
            for d in defects:
                rc = root_cause_map.get(d.defect_type, "Inspect machining setup and material handling workflow.")
                lines.append(
                    f"- **`{d.defect_id}` — `{d.defect_type}` (`{d.severity}` | Conf: `{int(d.confidence * 100)}%`)**\n"
                    f"  - *Location:* Box `[{d.x1}, {d.y1}, {d.x2}, {d.y2}]` | *BBox Area:* `{d.bbox_area_px} px²` vs. *Exact Pixel Mask Area:* `{d.pixel_mask_area_px} px²` (Fill Ratio `{d.mask_to_bbox_ratio}`)\n"
                    f"  - *Probable Root Cause:* {rc}"
                )
            lines.append(
                "\n> 🛡️ **Quality Governance Notice:** Automated Vision AI and Qwen3-VL provide decision support only. "
                "Quarantine flagged components and obtain certified **Human Quality Engineer approval** before final Scrap/MRB/Rework execution."
            )
            return "\n".join(lines)

    @staticmethod
    def save_inspection_record(part_meta: Dict[str, str], res: Dict[str, Any]) -> int:
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        now_str = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        d_types = ", ".join(sorted(set(d.defect_type for d in res["defects"]))) if res["defects"] else "NONE"
        d_json = json.dumps([d.model_dump() for d in res["defects"]])
        cur.execute("""
            INSERT INTO inspections (
                timestamp, part_code, batch_id, inspection_mode, defect_count,
                critical_count, major_count, minor_count, total_defect_px,
                defect_surface_pct, avg_confidence, ai_disposition, defect_types, defects_json
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);
        """, (
            now_str, part_meta["part_code"], part_meta["batch_id"], res["mode_label"],
            len(res["defects"]), res["critical_count"], res["major_count"], res["minor_count"],
            res["total_defect_px"], res["defect_surface_pct"], res["avg_confidence"],
            res["disposition"], d_types, d_json
        ))
        insp_id = int(cur.lastrowid)
        conn.commit()
        conn.close()
        return insp_id

    @staticmethod
    def update_human_qc_signoff(inspection_id: int, status: str, notes: str):
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        cur.execute(
            "UPDATE inspections SET human_qc_status = ?, human_qc_notes = ? WHERE inspection_id = ?;",
            (status, notes, inspection_id)
        )
        conn.commit()
        conn.close()

    @staticmethod
    def load_inspection_history() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM inspections ORDER BY inspection_id DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def build_excel_qc_report(part_meta: Dict[str, str], res: Dict[str, Any], history_df: pd.DataFrame) -> bytes:
        buf = io.BytesIO()
        summary_df = pd.DataFrame([{
            "Part Code": part_meta["part_code"],
            "Part Name": part_meta["part_name"],
            "Batch ID": part_meta["batch_id"],
            "Inspection Mode": res["mode_label"],
            "AI Disposition": res["disposition"],
            "Total Defects": len(res["defects"]),
            "Critical": res["critical_count"],
            "Major": res["major_count"],
            "Minor": res["minor_count"],
            "Total Defect Area (px2)": res["total_defect_px"],
            "Defect Surface (%)": res["defect_surface_pct"],
            "Avg Model Confidence": res["avg_confidence"]
        }])
        defects_df = res["defects_df"] if not res["defects_df"].empty else pd.DataFrame([{"Status": "No defects detected"}])
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            summary_df.to_excel(writer, sheet_name="Inspection_Summary", index=False)
            defects_df.to_excel(writer, sheet_name="Localized_Defects", index=False)
            if not history_df.empty:
                history_df.drop(columns=["defects_json"], errors="ignore").to_excel(writer, sheet_name="QC_History_Log", index=False)
        return buf.getvalue()


# ==========================================
# STREAMLIT SMART MANUFACTURING QC WORKBENCH
# ==========================================
st.title("🏭 Day 71 — Local AI-Powered Manufacturing Visual Defect Detection Agent 🔍👁️")
st.caption("OpenCV Localization & Pixel Segmentation • Golden-Master Reference Comparison • Configurable Quality Rules • Local Qwen3-VL Multimodal Analysis • Human QC Sign-Off")

with st.sidebar:
    st.header("📸 Component Image Source")
    source_mode = st.radio(
        "Inspection Input Mode:",
        ["Built-in CNC / Mould Base Scenarios", "Upload Shop-Floor Component Image"],
        key="rad_qc_source"
    )

    ref_bgr: Optional[np.ndarray] = None
    if source_mode == "Built-in CNC / Mould Base Scenarios":
        scenario_map = {
            "MOULD-PLATE-H13-01": "H13 Mould Base Plate (Scratch + Rust + Dent)",
            "CNC-FLANGE-SS316-02": "SS316 CNC Bolt Flange (Missing Bore + Crack)",
            "GEAR-HOUSING-AL6061-03": "AL6061 Gear Housing (Chatter Pits + Scratch)",
            "PASS-REF-PLATE-04": "H13 Control Plate (Zero Defects — PASS)"
        }
        chosen_scenario = st.selectbox(
            "Select Manufactured Part:",
            list(scenario_map.keys()),
            format_func=lambda k: f"{k} — {scenario_map[k]}",
            key="sel_qc_scenario"
        )
        use_golden_ref = st.checkbox("Compare Against Golden Master Reference", value=True, key="chk_use_golden")
        golden_bgr, inspected_bgr, part_meta = generate_industrial_scenario(chosen_scenario)
        ref_bgr = golden_bgr if use_golden_ref else None
    else:
        up_insp = st.file_uploader("Upload Component Image (PNG/JPG):", type=["png", "jpg", "jpeg", "bmp"], key="up_qc_insp")
        up_ref = st.file_uploader("Optional Golden Master Reference Image:", type=["png", "jpg", "jpeg", "bmp"], key="up_qc_ref")
        custom_part_code = st.text_input("Part Number:", value="CNC-CUSTOM-001", key="txt_custom_part")
        custom_batch = st.text_input("Batch / Lot ID:", value="LOT-2026-901", key="txt_custom_batch")

        if up_insp is not None:
            pil_insp = Image.open(up_insp).convert("RGB")
            inspected_bgr = cv2.cvtColor(np.array(pil_insp), cv2.COLOR_RGB2BGR)
            if up_ref is not None:
                pil_ref = Image.open(up_ref).convert("RGB")
                ref_bgr = cv2.cvtColor(np.array(pil_ref), cv2.COLOR_RGB2BGR)
            part_meta = {
                "part_code": custom_part_code,
                "part_name": up_insp.name,
                "batch_id": custom_batch,
                "material": "Uploaded Component",
                "expected_notes": "Custom user-uploaded manufacturing inspection image."
            }
        else:
            st.info("Upload an image above, or previewing default H13 Mould Base Plate.")
            golden_bgr, inspected_bgr, part_meta = generate_industrial_scenario("MOULD-PLATE-H13-01")
            ref_bgr = golden_bgr

    st.divider()
    st.header("⚙️ Quality Tolerance Rules")
    min_area = st.slider("Min Defect Area (px²)", 50, 600, 120, step=10, key="sl_min_area")
    diff_thresh = st.slider("Difference Sensitivity Threshold", 12, 60, 26, step=2, key="sl_diff_thresh")
    major_area = st.slider("Scratch Upgrade to MAJOR (px²)", 300, 2500, 900, step=100, key="sl_maj_area")
    min_conf = st.slider("Min Detection Confidence", 0.30, 0.95, 0.55, step=0.05, key="sl_min_conf")

    st.divider()
    st.text_input("Vision-Language AI", value=f"{VL_MODEL_NAME} (Ollama)", disabled=True)
    st.text_input("YOLO Deep Detector", value="Ultralytics Ready" if HAS_YOLO else "OpenCV Multi-Cue Engine Active", disabled=True)

rules_cfg = QualityRuleConfig(
    min_defect_area_px=min_area,
    diff_threshold=diff_thresh,
    major_area_threshold_px=major_area,
    min_confidence=min_conf
)

# Run Computer Vision Inspection Engine
insp_result = VisualDefectInspectionEngine.inspect_component(inspected_bgr, rules_cfg, reference_bgr=ref_bgr)

# Top KPI Strip
k1, k2, k3, k4, k5 = st.columns(5)
disp_icon = {"PASS": "✅ PASS", "HOLD_MRB": "⚠️ HOLD (MRB)", "REJECT": "🚨 REJECT"}[insp_result["disposition"]]
k1.metric("AI Quality Disposition", disp_icon)
k2.metric("Defects Localized", f"{len(insp_result['defects'])} Defects")
k3.metric("Critical / Major / Minor", f"{insp_result['critical_count']} / {insp_result['major_count']} / {insp_result['minor_count']}")
k4.metric("Segmented Defect Area", f"{insp_result['total_defect_px']} px²", delta=f"{insp_result['defect_surface_pct']}% of face", delta_color="off")
k5.metric("Avg Model Confidence", f"{int(insp_result['avg_confidence'] * 100)}%")

# Main Portal Tabs
tab_inspect, tab_seg, tab_analytics, tab_history = st.tabs([
    "🔍 Visual Defect Inspection & Qwen3-VL",
    "📐 Golden Reference & Pixel Segmentation Lab",
    "📊 QC Analytics & Confidence vs. Accuracy",
    "🗄️ Inspection History & Quality Report"
])

# ----------------------------------------------------
# TAB 1: VISUAL DEFECT INSPECTION & MULTIMODAL AI
# ----------------------------------------------------
with tab_inspect:
    st.subheader(f"🔍 Inspecting `{part_meta['part_code']}` — {part_meta['part_name']}")
    st.caption(f"Batch: `{part_meta['batch_id']}` | Pipeline: `{insp_result['mode_label']}` | Note: {part_meta['expected_notes']}")

    overlay_view = st.radio(
        "Annotation Overlay Mode:",
        ["Object Detection (Bounding Boxes)", "Pixel-Level Segmentation Mask", "Difference Heatmap"],
        horizontal=True,
        key="rad_overlay_mode"
    )

    col_orig, col_ann = st.columns(2)
    with col_orig:
        st.markdown("#### 📷 Original Uploaded Component Image")
        st.image(cv2.cvtColor(insp_result["inspected_bgr"], cv2.COLOR_BGR2RGB), use_container_width=True)
    with col_ann:
        st.markdown(f"#### 🎯 Annotated Inspection Output ({overlay_view})")
        if overlay_view == "Object Detection (Bounding Boxes)":
            show_bgr = insp_result["annotated_bbox_bgr"]
        elif overlay_view == "Pixel-Level Segmentation Mask":
            show_bgr = insp_result["annotated_seg_bgr"]
        else:
            show_bgr = insp_result["diff_heatmap_bgr"]
        st.image(cv2.cvtColor(show_bgr, cv2.COLOR_BGR2RGB), use_container_width=True)

    st.markdown("#### 📋 Localized Defect Table (Bounding Box Area vs. Pixel-Level Segmented Area)")
    if not insp_result["defects_df"].empty:
        st.dataframe(insp_result["defects_df"], use_container_width=True)
    else:
        st.success("✅ Zero surface defects detected above configured tolerance thresholds.")

    st.divider()
    st.markdown("#### 🧠 Vision-Language AI Quality Engineering Analysis (`Qwen3-VL`)")
    eng_q = st.text_input(
        "Quality Engineer Inspection Prompt:",
        value="Inspect this component, identify visible surface defects, explain likely machining root causes, and recommend containment steps.",
        key="txt_vl_prompt"
    )
    vl_report = VisualDefectInspectionEngine.analyze_with_qwen3_vl(
        insp_result["annotated_bbox_bgr"], insp_result, part_meta, eng_q
    )
    st.markdown(vl_report)

    st.divider()
    st.markdown("#### 🛡️ Human-in-the-Loop Quality Inspector Verification & Audit Logging")
    h1, h2, h3 = st.columns([2, 2, 1])
    with h1:
        qc_decision = st.selectbox(
            "Human QC Verification Status:",
            ["CONFIRMED_ACCURATE", "FALSE_POSITIVE_OVERRIDE_PASS", "ESCALATE_ENGINEERING_MRB"],
            key="sel_human_qc"
        )
    with h2:
        qc_notes = st.text_input("Inspector Remarks:", value="Verified visually under shop-floor lighting.", key="txt_human_notes")
    with h3:
        st.write("")
        if st.button("💾 Save & Sign Off Inspection", type="primary", use_container_width=True, key="btn_save_qc"):
            new_id = VisualDefectInspectionEngine.save_inspection_record(part_meta, insp_result)
            VisualDefectInspectionEngine.update_human_qc_signoff(new_id, qc_decision, qc_notes)
            st.success(f"✅ Inspection `#{new_id}` saved with Human QC status **`{qc_decision}`**!")

# ----------------------------------------------------
# TAB 2: GOLDEN MASTER COMPARISON & SEGMENTATION LAB
# ----------------------------------------------------
with tab_seg:
    st.subheader("📐 Golden-Master Reference Comparison & Bounding Box vs. Pixel Segmentation")
    st.info(
        "**Key Computer Vision Insight:** A diagonal scratch occupies a large rectangular **Bounding Box** (`x1, y1, x2, y2`), "
        "whereas **Pixel-Level Segmentation** measures the *exact* damaged steel pixels (`pixel_mask_area_px`). "
        "Comparing `mask_to_bbox_ratio` prevents false scrap rejections on thin superficial scratches."
    )

    p1, p2, p3 = st.columns(3)
    with p1:
        st.markdown("**1. Golden Master Reference**")
        if ref_bgr is not None:
            st.image(cv2.cvtColor(cv2.resize(ref_bgr, (insp_result["inspected_bgr"].shape[1], insp_result["inspected_bgr"].shape[0])), cv2.COLOR_BGR2RGB), use_container_width=True)
        else:
            st.warning("Single-Image Mode active (no Golden Reference supplied). Enable Reference comparison in sidebar to compare side-by-side.")
    with p2:
        st.markdown("**2. Pixel-Level Segmentation Overlay**")
        st.image(cv2.cvtColor(insp_result["annotated_seg_bgr"], cv2.COLOR_BGR2RGB), use_container_width=True)
    with p3:
        st.markdown("**3. Residual Difference Heatmap**")
        st.image(cv2.cvtColor(insp_result["diff_heatmap_bgr"], cv2.COLOR_BGR2RGB), use_container_width=True)

    if not insp_result["defects_df"].empty:
        comp_df = insp_result["defects_df"][["defect_id", "defect_type", "bbox_area_px", "pixel_mask_area_px"]].melt(
            id_vars=["defect_id", "defect_type"], var_name="Measurement Method", value_name="Area (px²)"
        )
        fig_area = px.bar(
            comp_df, x="defect_id", y="Area (px²)", color="Measurement Method", barmode="group",
            title="Bounding Box Area vs. Exact Pixel-Segmented Area per Defect", text_auto=True
        )
        st.plotly_chart(fig_area, use_container_width=True, key="fig_bbox_vs_seg")

# ----------------------------------------------------
# TAB 3: QC ANALYTICS & CONFIDENCE VS ACCURACY
# ----------------------------------------------------
with tab_analytics:
    st.subheader("📊 Plant Quality Inspection Analytics & Confidence vs. Accuracy Governance")
    hist_df = VisualDefectInspectionEngine.load_inspection_history()

    if not insp_result["defects_df"].empty:
        c_an1, c_an2 = st.columns(2)
        with c_an1:
            fig_dtype = px.bar(
                insp_result["defects_df"].groupby(["defect_type", "severity"]).size().reset_index(name="Count"),
                x="defect_type", y="Count", color="severity", text_auto=True,
                title="Current Component Defects by Category & Severity"
            )
            st.plotly_chart(fig_dtype, use_container_width=True, key="fig_cur_defects")
        with c_an2:
            fig_conf = px.scatter(
                insp_result["defects_df"], x="pixel_mask_area_px", y="confidence",
                color="defect_type", size="bbox_area_px", hover_name="defect_id",
                title="Defect Size (px²) vs. Model Confidence Score"
            )
            st.plotly_chart(fig_conf, use_container_width=True, key="fig_conf_scatter")

    if not hist_df.empty:
        st.divider()
        verified_df = hist_df[hist_df["human_qc_status"] != "PENDING_REVIEW"]
        if not verified_df.empty:
            accurate_n = int((verified_df["human_qc_status"] == "CONFIRMED_ACCURATE").sum())
            false_pos_n = int((verified_df["human_qc_status"] == "FALSE_POSITIVE_OVERRIDE_PASS").sum())
            real_acc = round((accurate_n / len(verified_df)) * 100.0, 1)
            mean_conf = round(float(verified_df["avg_confidence"].mean()) * 100.0, 1)
            m1, m2, m3 = st.columns(3)
            m1.metric("Avg Model Confidence", f"{mean_conf}%")
            m2.metric("Human-Verified Accuracy", f"{real_acc}%", delta=f"{round(real_acc - mean_conf, 1)}% calibration gap")
            m3.metric("False Reject Overrides", f"{false_pos_n} Parts")
        fig_disp = px.pie(hist_df, names="ai_disposition", title="Historical Inspection Disposition Distribution")
        st.plotly_chart(fig_disp, use_container_width=True, key="fig_hist_disp")
    else:
        st.info("Save at least one signed-off inspection in Tab 1 to populate historical Accuracy vs. Confidence calibration metrics.")

# ----------------------------------------------------
# TAB 4: INSPECTION HISTORY & EXCEL QUALITY REPORT
# ----------------------------------------------------
with tab_history:
    st.subheader("🗄️ Quality Inspection History & Exportable Inspection Certificate")
    hist_df = VisualDefectInspectionEngine.load_inspection_history()
    excel_bytes = VisualDefectInspectionEngine.build_excel_qc_report(part_meta, insp_result, hist_df)

    st.download_button(
        label="📥 Download Multi-Sheet Quality Inspection Report (.xlsx)",
        data=excel_bytes,
        file_name=f"QC_Inspection_{part_meta['part_code']}.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        type="primary",
        key="btn_dl_qc_xlsx"
    )

    if not hist_df.empty:
        st.dataframe(hist_df.drop(columns=["defects_json"], errors="ignore"), use_container_width=True)
    else:
        st.info("No historical inspections logged yet. Click 'Save & Sign Off Inspection' in Tab 1 to record an audit entry.")
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-71/app.py` completed with exit code `0`.
- **Test 1 — `MOULD-PLATE-H13-01` (H13 Hardened Injection Mould Base Plate)**:
  - Disposition: **`REJECT`** | Defects Localized: **`3`** | Total Segmented Area: `6,952 px²` (`2.263%` of surface).
  - `DEF-01`: `RUST_CORROSION` (`MAJOR`, `conf=0.962`, `bbox=6,816 px²`, `mask=4,104 px²`, `ratio=0.602`).
  - `DEF-02`: `DENT` (`MAJOR`, `conf=0.940`, `bbox=2,601 px²`, `mask=1,946 px²`, `ratio=0.748`).
  - `DEF-03`: `SCRATCH` (`MAJOR`, `conf=0.960`, `bbox=17,100 px²`, **`mask=902 px²`**, `ratio=0.053` — demonstrating a 19× gap between axis-aligned Bounding Box area and exact Pixel-Segmented area).
- **Test 2 — `CNC-FLANGE-SS316-02` (SS316 Precision 6-Bolt CNC Hydraulic Flange)**:
  - Disposition: **`REJECT`** | Defects Localized: **`2`** | Total Segmented Area: `2,038 px²` (`0.663%` of surface).
  - `DEF-01`: `MISSING_FEATURE` (`CRITICAL`, `conf=0.980`, `bbox=961 px²`, `mask=670 px²`).
  - `DEF-02`: `CRACK` (`CRITICAL`, `conf=0.960`, `bbox=8,236 px²`, `mask=1,368 px²`, `solidity=0.294`).
- **Test 3 — `GEAR-HOUSING-AL6061-03` (AL6061-T6 CNC Bearing & Gear Housing Face)**:
  - Disposition: **`REJECT`** | Defects Localized: **`2`** | Total Segmented Area: `5,978 px²` (`1.946%` of surface).
  - `DEF-01`: `SCRATCH` (`MAJOR`, `conf=0.960`, `bbox=3,705 px²`, `mask=1,695 px²`).
  - `DEF-02`: `MACHINING_DEFECT` (`MAJOR`, `conf=0.920`, `bbox=5,564 px²`, `mask=4,283 px²`).
- **Test 4 — `PASS-REF-PLATE-04` (H13 Certified Golden-Control Plate)**:
  - Disposition: **`PASS`** | Defects Localized: **`0`** (`0 px²` / `0.0%` — zero false rejects).
- **Audit Persistence & Excel Export**: Saved inspection record `#1` with Human QC sign-off to `visual_qc_inspections.db` and generated a valid 3-sheet `.xlsx` QC report (`7,060 bytes`).

## Important Limitations

- Golden-Master reference comparison assumes fixed camera framing, scale, and diffuse industrial lighting; handheld shop-floor photos with rotation or perspective shift require homography / ORB feature alignment prior to pixel subtraction.
- Classical OpenCV morphological/HSV cues excel under controlled inspection fixtures, whereas variable shop-floor backgrounds, glossy reflections, and complex cast geometries require a supervised deep-learning detector (`YOLOv8` / `YOLOv11-Seg`) trained on properly labelled component images.
- `Qwen3-VL` assists quality engineers with root-cause descriptions and structured reports, but must never replace a validated inspection model or certified human quality approval on production parts.

### Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/ff04b6ef-097b-4b6d-bfc5-62a1ca385a4a" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f6a29c4c-5f52-4c43-8f72-aad67d496a63" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b352e422-c51b-4816-84ab-41cc4e9781e2" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/4d472c5a-c7cd-45aa-b92b-3084e1536610" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b8f2a87a-6a2b-4a62-bc4f-09c390c755fb" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/535be264-aa5e-4d33-aedd-88e8d348df5f" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/90fc708c-d3eb-41a8-9ae9-c9707a8f2dd7" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/2af2d487-ba3b-41e7-9aab-a31ef5beafc3" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b607e30c-03d0-4058-88ac-736af4aeaaab" />










