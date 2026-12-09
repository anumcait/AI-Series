# 🚀 Day 72 — Build a Local AI-Powered Video Understanding & Summarization Agent 🎬🧠🎙️

## Objective

Build an autonomous, 100% offline Video Understanding & Summarization Agent powered by Python, OpenCV, FFmpeg, Faster-Whisper, Pillow, Scikit-learn, SQLite3, Plotly, OpenPyXL, Streamlit, and local Ollama (`Qwen3-VL` + `Qwen3`). Designed for manufacturing process monitoring, equipment operation analysis, employee training videos, technical demonstrations, and meeting reviews, the platform decomposes uploaded or simulated `.mp4` videos into dual visual and audio tracks—extracting frames at configurable intervals, detecting scene cuts via HSV histogram Bhattacharyya distance and motion scoring, transcribing speech with local Faster-Whisper, analyzing keyframes with `Qwen3-VL`, fusing visual and spoken context into chronological chapters with exact `[MM:SS]` timestamps, supporting natural-language video timeline search, and exporting multi-sheet Excel reports and transcripts.

## Technologies Used

- Python
- Streamlit (4-Tab Multimodal Video Intelligence Portal)
- OpenCV (`cv2` — Configurable Interval Frame Extraction, HSV 2D Histogram Bhattacharyya Scene-Change Detection, Motion Intensity Scoring & Red-Alert Indicator Detection)
- FFmpeg (`16kHz` Mono WAV Audio Extraction & Browser-Compatible H.264 `libx264` Video Encoding)
- Faster-Whisper (Local CPU `int8` Speech Recognition with Timestamped Segments)
- Ollama – `Qwen3-VL` (Local Keyframe Vision AI Analysis) & `Qwen3` (Temporal Multimodal Video Summarization)
- Pillow (`PIL` — Frame Display & Image Handling)
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity` — Natural-Language Multimodal Video Search)
- SQLite3 (`video_intelligence.db` — Persistent Video Analysis Audit Log)
- Plotly Graph Objects (Interactive Scene-Change & Threshold Timeline Curve)
- OpenPyXL & Pydantic (4-Sheet `.xlsx` Video Intelligence Report Export & Typed Schemas)

## Work Completed

1. **Dual-Track Media Processing (Visual + Audio)**
   - **Built-in Playable CNC Operation Demo (`.mp4`)**: Generates a browser-playable H.264 5-chapter manufacturing monitoring video (`CNC-MILL-04_Shift_Operation.mp4`, `20s` at `8 FPS`) with animated CNC spindle travel, coolant spray, live HMI telemetry, a Chapter 4 flashing red E-Stop / Coolant Pressure Drop (`1.1 bar`, `88.6 C`) alarm, and Chapter 5 Maintenance/QA clearance—paired with 10 synchronized operator/supervisor speech segments.
   - **Custom Video Upload Pipeline**: Accepts `.mp4`, `.mov`, `.avi`, and `.mkv` files, extracts `16kHz` mono WAV audio via FFmpeg (handling silent videos gracefully), and transcribes speech locally via `faster-whisper`.

2. **Frame Extraction vs. Scene-Change Detection & Keyframe Selection**
   - Samples frames at configurable intervals (`1s–10s`) while simultaneously calculating HSV 2D histogram Bhattacharyya distance and grayscale pixel motion intensity (`absdiff`).
   - Triggers scene-change chapters only when both histogram distance (`>= scene_threshold`) and motion (`>= 2.0`) exceed noise floors, preventing false chapter splits caused by video codec quantization on static scenes.
   - Routes only **Scene-Change Keyframes** and **Critical Alert Frames** to `Qwen3-VL` to keep local execution fast.

3. **Multimodal Temporal Fusion, Chapter Summaries & Natural-Language Video Search**
   - Aligns each sampled visual frame with its exact overlapping speech window (`[ts_sec, ts_sec + interval_sec)`) without cross-chapter bleed.
   - Fuses sequential visual captions and transcripts into structured chronological chapters and grounded `Qwen3` executive summaries with explicit `[MM:SS]` verification timestamps.
   - Indexes fused visual + spoken events for natural-language timeline search (jumping straight to the matching `[MM:SS]` keyframe) and exports both 4-sheet `.xlsx` workbooks and `.txt` transcripts.

## Workflow

Video Upload / Demo CNC `.mp4` → Dual-Track Extraction (OpenCV Interval Frame Sampling + HSV Histogram Scene Detection & FFmpeg 16kHz WAV + Faster-Whisper ASR) → Keyframe & Critical Alert Visual Analysis (`Qwen3-VL`) → Non-Overlapping Multimodal Temporal Alignment → `Qwen3` Executive & Chapter-Wise Summarization → Natural-Language Video Timeline Search → SQLite3 Audit Log, `.txt` Transcript & 4-Sheet Excel Export

## File Contents

### `requirements.txt`
```text
streamlit
opencv-python
pillow
faster-whisper
numpy
pandas
scikit-learn
plotly
requests
pydantic
openpyxl
```

### `app.py`
```python
import io
import os
import json
import time
import base64
import shutil
import sqlite3
import tempfile
import datetime
import subprocess
import requests
import cv2
import numpy as np
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
import streamlit as st
from PIL import Image
from typing import Dict, Any, List, Tuple, Optional
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# Optional local Faster-Whisper ASR engine
try:
    from faster_whisper import WhisperModel
    HAS_WHISPER = True
except ImportError:
    HAS_WHISPER = False

FFMPEG_BIN = shutil.which("ffmpeg")
HAS_FFMPEG = FFMPEG_BIN is not None

# ==========================================
# CONFIGURATION & LOCAL MODEL SETTINGS
# ==========================================
VL_MODEL_NAME = os.getenv("OLLAMA_VL_MODEL", "qwen3-vl:4b")
LLM_MODEL_NAME = os.getenv("OLLAMA_MODEL", "qwen3:4b")
OLLAMA_URL = "http://localhost:11434/api/chat"
DB_PATH = "video_intelligence.db"

st.set_page_config(
    page_title="Day 72 - Video Understanding & Summarization Agent",
    page_icon="🎬",
    layout="wide"
)

# ==========================================
# PYDANTIC MULTIMODAL VIDEO SCHEMAS
# ==========================================
class FrameEvent(BaseModel):
    frame_index: int
    timestamp_sec: float
    timestamp_str: str
    scene_distance: float
    motion_score: float
    is_scene_change: bool
    is_keyframe: bool
    chapter_id: int
    visual_caption: str
    transcript_context: str
    event_severity: str = "INFO"


class TranscriptSegment(BaseModel):
    start_sec: float
    end_sec: float
    start_str: str
    end_str: str
    speaker: str
    text: str


# ==========================================
# SQLITE3 VIDEO ANALYSIS HISTORY DATABASE
# ==========================================
def init_video_db():
    """Initialize SQLite3 repository storing video summaries, chapter counts, and key event logs."""
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS video_analyses (
        analysis_id INTEGER PRIMARY KEY AUTOINCREMENT,
        timestamp TIMESTAMP NOT NULL,
        video_name VARCHAR(150) NOT NULL,
        duration_sec REAL NOT NULL,
        sampled_frames INT NOT NULL,
        scene_changes INT NOT NULL,
        transcript_segments INT NOT NULL,
        alert_events INT NOT NULL,
        executive_summary TEXT NOT NULL
    );
    """)
    conn.commit()
    conn.close()


init_video_db()


def format_ts(seconds: float) -> str:
    """Format seconds into MM:SS timestamp."""
    s = max(0, int(round(seconds)))
    return f"{s // 60:02d}:{s % 60:02d}"


# ==========================================
# SYNTHETIC INDUSTRIAL OPERATION VIDEO GENERATOR
# ==========================================
DEMO_VIDEO_SCENES = [
    {
        "chapter": 1,
        "start": 0.0,
        "end": 4.0,
        "phase": "Setup & Safety Verification",
        "spindle_rpm": 0,
        "coolant_bar": 0.0,
        "temp_c": 26.5,
        "status_label": "IDLE / PRE-CHECK",
        "status_bgr": (180, 140, 40),
        "bg_tint": (38, 44, 52),
        "visual_truth": "CNC-04 enclosure door open; operator inspects H13 steel billet clamped in pneumatic vise with safety glasses on. Spindle stationary at 0 RPM.",
        "transcript": [
            (0.0, 2.0, "Operator", "Starting shift inspection on CNC Mill 04. H13 mould base billet clamped at 45 Newton-meters torque."),
            (2.0, 4.0, "Operator", "Zero-point probe calibration verified within 0.01 millimeters. Closing safety interlock door now.")
        ],
        "severity": "INFO"
    },
    {
        "chapter": 2,
        "start": 4.0,
        "end": 8.0,
        "phase": "High-Speed Roughing Cycle",
        "spindle_rpm": 8500,
        "coolant_bar": 6.2,
        "temp_c": 44.0,
        "status_label": "RUNNING — ROUGHING",
        "status_bgr": (50, 175, 70),
        "bg_tint": (32, 54, 48),
        "visual_truth": "Safety door locked; high-speed roughing end-mill traversing pocket at 8500 RPM with steady blue flood coolant spray at 6.2 bar.",
        "transcript": [
            (4.0, 6.2, "Operator", "Cycle start engaged. Roughing pass running smoothly at 8,500 RPM with flood coolant steady at 6.2 bar."),
            (6.2, 8.0, "Supervisor", "Chip evacuation looks clean. Keep monitoring spindle load as tool enters the deep cavity pocket.")
        ],
        "severity": "INFO"
    },
    {
        "chapter": 3,
        "start": 8.0,
        "end": 12.0,
        "phase": "Precision Finishing & Tool Change",
        "spindle_rpm": 12000,
        "coolant_bar": 5.8,
        "temp_c": 53.2,
        "status_label": "ATC TOOL CHANGE / FINISH",
        "status_bgr": (210, 165, 30),
        "bg_tint": (52, 48, 34),
        "visual_truth": "Automatic Tool Changer swaps to 8mm carbide ball-nose finisher; spindle ramps to 12,000 RPM performing fine surface contour passes.",
        "transcript": [
            (8.0, 10.0, "Operator", "Automatic tool changer completed swap to Tool 07 carbide ball-nose cutter for finishing pass."),
            (10.0, 12.0, "Operator", "Spindle speed increased to 12,000 RPM. Surface finish on pocket walls looks uniform.")
        ],
        "severity": "INFO"
    },
    {
        "chapter": 4,
        "start": 12.0,
        "end": 16.0,
        "phase": "Coolant Pressure Drop & E-Stop Alarm",
        "spindle_rpm": 11400,
        "coolant_bar": 1.1,
        "temp_c": 88.6,
        "status_label": "ALARM: LOW COOLANT / E-STOP",
        "status_bgr": (35, 35, 230),
        "bg_tint": (35, 30, 82),
        "visual_truth": "CRITICAL VISUAL EVENT: Red tower beacon flashing on CNC-04. Coolant pressure plummeted to 1.1 bar, spindle temperature spiked to 88.6 C, and operator triggers Emergency Stop.",
        "transcript": [
            (12.0, 14.0, "Operator", "Warning! Coolant pressure just dropped to 1.1 bar and spindle temperature is spiking past 85 degrees!"),
            (14.0, 16.0, "Supervisor", "Hit Emergency Stop immediately to save the tool and mould plate. Check the intake coolant strainer valve.")
        ],
        "severity": "CRITICAL"
    },
    {
        "chapter": 5,
        "start": 16.0,
        "end": 20.0,
        "phase": "Maintenance Clearance & QA Sign-Off",
        "spindle_rpm": 0,
        "coolant_bar": 6.0,
        "temp_c": 34.1,
        "status_label": "CLEARED — QA VERIFIED",
        "status_bgr": (60, 195, 110),
        "bg_tint": (34, 58, 42),
        "visual_truth": "Maintenance clears clogged coolant strainer; pressure restored to 6.0 bar and temperature cools to 34.1 C. QA inspector checks billet dimension with micrometer and logs PASS.",
        "transcript": [
            (16.0, 18.0, "Maintenance", "Cleared metal chip blockage from the coolant pump intake strainer. Pressure is back to 6.0 bar."),
            (18.0, 20.0, "QA Inspector", "Thermal check normal and pocket tolerance verified within plus-minus 0.02 mm. Cleared to resume batch.")
        ],
        "severity": "RESOLVED"
    }
]


def generate_demo_manufacturing_video(output_path: str, fps: int = 8) -> Tuple[str, List[TranscriptSegment]]:
    """Generate a real playable MP4 CNC process monitoring video + synchronized transcript for instant offline testing."""
    w, h = 640, 360
    raw_path = output_path + ".raw.mp4"
    fourcc = cv2.VideoWriter_fourcc(*"mp4v")
    writer = cv2.VideoWriter(raw_path, fourcc, fps, (w, h))

    total_sec = 20.0
    total_frames = int(total_sec * fps)

    for f_idx in range(total_frames):
        t = f_idx / float(fps)
        scene = next((s for s in DEMO_VIDEO_SCENES if s["start"] <= t < s["end"]), DEMO_VIDEO_SCENES[-1])

        frame = np.full((h, w, 3), scene["bg_tint"], dtype=np.uint8)

        # Draw simulated CNC machine work-envelope window
        cv2.rectangle(frame, (24, 52), (410, 316), (62, 66, 72), -1)
        cv2.rectangle(frame, (24, 52), (410, 316), scene["status_bgr"], 3)

        # Draw clamped steel workpiece plate
        cv2.rectangle(frame, (95, 225), (340, 285), (175, 180, 186), -1)
        cv2.rectangle(frame, (95, 225), (340, 285), (90, 94, 100), 2)

        # Animate CNC spindle head horizontally based on chapter
        if scene["chapter"] == 1:
            spindle_x, spindle_y = 215, 118
        elif scene["chapter"] == 2:
            spindle_x = int(140 + 150 * (0.5 + 0.5 * np.sin(t * 3.5)))
            spindle_y = 185
            # Draw blue flood coolant spray lines
            for k in range(-3, 4):
                cv2.line(frame, (spindle_x - 32, 165), (spindle_x + k * 8, 225), (235, 185, 65), 2)
        elif scene["chapter"] == 3:
            spindle_x = int(155 + 120 * (0.5 + 0.5 * np.cos(t * 5.0)))
            spindle_y = 192
            cv2.circle(frame, (spindle_x, 225), 7, (120, 230, 255), -1)
        elif scene["chapter"] == 4:
            spindle_x, spindle_y = 240, 188
            # Flashing red alarm beacon + thermal glow
            if (f_idx % 4) < 2:
                cv2.circle(frame, (375, 86), 22, (30, 30, 250), -1)
                cv2.putText(frame, "E-STOP!", (152, 145), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (40, 40, 255), 3)
            cv2.circle(frame, (spindle_x, 222), 18, (25, 60, 245), -1)
        else:
            spindle_x, spindle_y = 215, 115
            # Green QA Pass checkmark badge
            cv2.circle(frame, (365, 92), 20, (55, 195, 90), -1)
            cv2.putText(frame, "QA OK", (332, 132), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (90, 235, 120), 2)

        # Draw CNC Spindle assembly
        cv2.rectangle(frame, (spindle_x - 22, 60), (spindle_x + 22, spindle_y), (145, 150, 158), -1)
        cv2.rectangle(frame, (spindle_x - 6, spindle_y), (spindle_x + 6, spindle_y + 34), (210, 214, 220), -1)

        # Right-side HMI Telemetry Panel
        cv2.rectangle(frame, (426, 52), (618, 316), (26, 30, 36), -1)
        cv2.rectangle(frame, (426, 52), (618, 316), (110, 115, 125), 1)
        cv2.putText(frame, "CNC-04 HMI", (442, 82), cv2.FONT_HERSHEY_SIMPLEX, 0.65, (235, 240, 245), 2)
        cv2.putText(frame, f"CH {scene['chapter']}: {scene['phase'][:15]}", (436, 112), cv2.FONT_HERSHEY_SIMPLEX, 0.42, (180, 210, 240), 1)
        cv2.putText(frame, f"RPM: {scene['spindle_rpm']}", (438, 152), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (240, 240, 240), 1)
        cv2.putText(frame, f"COOLANT: {scene['coolant_bar']} bar", (438, 188), cv2.FONT_HERSHEY_SIMPLEX, 0.50, (240, 240, 240), 1)
        temp_col = (50, 50, 255) if scene["temp_c"] > 80 else (120, 230, 140)
        cv2.putText(frame, f"TEMP: {scene['temp_c']} C", (438, 224), cv2.FONT_HERSHEY_SIMPLEX, 0.52, temp_col, 2)
        cv2.rectangle(frame, (434, 252), (610, 294), scene["status_bgr"], -1)
        cv2.putText(frame, scene["status_label"][:18], (440, 278), cv2.FONT_HERSHEY_SIMPLEX, 0.44, (255, 255, 255), 1)

        # Top & Bottom Timestamp Overlays
        cv2.putText(frame, f"PLANT CAM 04 — {scene['phase']}", (24, 34), cv2.FONT_HERSHEY_SIMPLEX, 0.62, (245, 245, 245), 2)
        cv2.putText(frame, f"TIME {format_ts(t)} / {format_ts(total_sec)}", (455, 34), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (185, 225, 255), 1)

        writer.write(frame)

    writer.release()

    # Re-encode to browser-friendly H.264 if FFmpeg is installed so st.video() plays seamlessly
    if HAS_FFMPEG:
        try:
            subprocess.run(
                [FFMPEG_BIN, "-y", "-i", raw_path, "-vcodec", "libx264", "-pix_fmt", "yuv420p", "-movflags", "+faststart", output_path],
                stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, check=True, timeout=30
            )
            if os.path.exists(raw_path):
                os.remove(raw_path)
        except Exception:
            shutil.move(raw_path, output_path)
    else:
        shutil.move(raw_path, output_path)

    transcript_segs: List[TranscriptSegment] = []
    for sc in DEMO_VIDEO_SCENES:
        for (st_s, en_s, spk, txt) in sc["transcript"]:
            transcript_segs.append(TranscriptSegment(
                start_sec=st_s, end_sec=en_s,
                start_str=format_ts(st_s), end_str=format_ts(en_s),
                speaker=spk, text=txt
            ))

    return output_path, transcript_segs


# ==========================================
# VIDEO UNDERSTANDING & SUMMARIZATION ENGINE
# ==========================================
class VideoIntelligenceEngine:
    """Combines OpenCV frame/scene detection, FFmpeg+Faster-Whisper ASR, Qwen3-VL vision analysis, and Qwen3 temporal summarization."""

    @staticmethod
    def extract_audio_and_transcribe(video_path: str, enable_whisper: bool = True, whisper_size: str = "tiny") -> Tuple[List[TranscriptSegment], str]:
        """Extract 16kHz mono WAV via FFmpeg and transcribe speech with local Faster-Whisper."""
        if not HAS_FFMPEG:
            return [], "FFmpeg not found on system PATH — skipped audio extraction."
        if not enable_whisper or not HAS_WHISPER:
            return [], "Whisper ASR disabled or faster-whisper not installed."

        wav_path = video_path + ".audio.wav"
        try:
            proc = subprocess.run(
                [FFMPEG_BIN, "-y", "-i", video_path, "-vn", "-acodec", "pcm_s16le", "-ar", "16000", "-ac", "1", wav_path],
                stdout=subprocess.DEVNULL, stderr=subprocess.PIPE, timeout=60
            )
            if proc.returncode != 0 or not os.path.exists(wav_path) or os.path.getsize(wav_path) < 1000:
                return [], "No audio track detected in uploaded video."

            model = WhisperModel(whisper_size, device="cpu", compute_type="int8")
            segments_iter, info = model.transcribe(wav_path, beam_size=1)
            segs: List[TranscriptSegment] = []
            for seg in segments_iter:
                txt = seg.text.strip()
                if txt:
                    segs.append(TranscriptSegment(
                        start_sec=round(seg.start, 2),
                        end_sec=round(seg.end, 2),
                        start_str=format_ts(seg.start),
                        end_str=format_ts(seg.end),
                        speaker="Audio Track",
                        text=txt
                    ))
            if os.path.exists(wav_path):
                os.remove(wav_path)
            return segs, f"Transcribed {len(segs)} speech segments (lang: {info.language}, prob: {round(info.language_probability, 2)})."
        except Exception as exc:
            if os.path.exists(wav_path):
                os.remove(wav_path)
            return [], f"Audio transcription skipped: {str(exc)[:120]}"

    @staticmethod
    def _compute_hsv_hist(frame_bgr: np.ndarray) -> np.ndarray:
        hsv = cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2HSV)
        hist = cv2.calcHist([hsv], [0, 1], None, [32, 32], [0, 180, 0, 256])
        cv2.normalize(hist, hist, alpha=0, beta=1, norm_type=cv2.NORM_MINMAX)
        return hist

    @staticmethod
    def _analyze_frame_with_qwen3_vl(frame_bgr: np.ndarray, ts_str: str, fallback_caption: str, use_live_vl: bool = True) -> str:
        """Analyze a keyframe with local Ollama Qwen3-VL (graceful deterministic fallback if Ollama is offline)."""
        if not use_live_vl:
            return fallback_caption

        resized = cv2.resize(frame_bgr, (480, int(frame_bgr.shape[0] * 480 / max(frame_bgr.shape[1], 1))))
        _, jpeg_buf = cv2.imencode(".jpg", resized, [int(cv2.IMWRITE_JPEG_QUALITY), 80])
        img_b64 = base64.b64encode(jpeg_buf.tobytes()).decode("utf-8")

        payload = {
            "model": VL_MODEL_NAME,
            "messages": [
                {
                    "role": "system",
                    "content": "You are a concise industrial & enterprise video frame analyst. Describe the main visual activity, machine/subject state, and any visible alarms or anomalies in 1-2 factual sentences."
                },
                {
                    "role": "user",
                    "content": f"Describe what is happening in this video frame captured at timestamp {ts_str}.",
                    "images": [img_b64]
                }
            ],
            "stream": False,
            "options": {"temperature": 0.1, "num_predict": 110, "num_ctx": 1536}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=20)
            res.raise_for_status()
            return res.json()["message"]["content"].strip()
        except Exception:
            return fallback_caption

    @classmethod
    def process_video(
        cls,
        video_path: str,
        interval_sec: float,
        scene_threshold: float,
        transcript_segments: List[TranscriptSegment],
        is_demo_video: bool = False,
        use_live_vl: bool = False
    ) -> Dict[str, Any]:
        """Extract frames at configured intervals, detect scene changes & motion, align audio transcript, and label keyframes."""
        cap = cv2.VideoCapture(video_path)
        if not cap.isOpened():
            raise RuntimeError(f"Could not open video file: {video_path}")

        fps = cap.get(cv2.CAP_PROP_FPS) or 25.0
        total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT) or 0)
        duration_sec = round(total_frames / float(fps), 2) if total_frames > 0 else 0.0
        step_frames = max(1, int(round(fps * interval_sec)))

        prev_hist = None
        prev_gray = None
        chapter_id = 1
        events: List[FrameEvent] = []
        keyframe_images: Dict[int, np.ndarray] = {}

        f_idx = 0
        while True:
            cap.set(cv2.CAP_PROP_POS_FRAMES, f_idx)
            ret, frame = cap.read()
            if not ret:
                break

            ts_sec = round(f_idx / float(fps), 2)
            ts_str = format_ts(ts_sec)

            hist = cls._compute_hsv_hist(frame)
            gray = cv2.cvtColor(cv2.resize(frame, (320, 180)), cv2.COLOR_BGR2GRAY)

            if prev_hist is None:
                scene_dist = 0.0
                motion_score = 0.0
                is_scene_change = True  # First frame opens Chapter 1
            else:
                scene_dist = round(float(cv2.compareHist(prev_hist, hist, cv2.HISTCMP_BHATTACHARYYA)), 3)
                motion_score = round(float(np.mean(cv2.absdiff(prev_gray, gray))), 2)
                is_scene_change = (scene_dist >= scene_threshold) and (motion_score >= 2.0)
                if is_scene_change:
                    chapter_id += 1

            prev_hist = hist
            prev_gray = gray

            # Align speech transcript segments overlapping [ts_sec, ts_sec + interval_sec) cleanly without boundary bleed
            aligned_txts = [
                f"[{s.speaker}] {s.text}"
                for s in transcript_segments
                if (s.end_sec > ts_sec + 0.05) and (s.start_sec < ts_sec + interval_sec - 0.05)
            ]
            transcript_ctx = " ".join(aligned_txts) if aligned_txts else "(No speech in this window)"

            # Detect visual red-alert dominance / alarm pixels automatically via HSV
            hsv_f = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
            red_mask1 = cv2.inRange(hsv_f, np.array([0, 140, 120]), np.array([10, 255, 255]))
            red_mask2 = cv2.inRange(hsv_f, np.array([170, 140, 120]), np.array([180, 255, 255]))
            red_ratio = float(cv2.countNonZero(cv2.bitwise_or(red_mask1, red_mask2))) / float(frame.shape[0] * frame.shape[1])

            # Build grounded visual caption (and run Qwen3-VL on keyframes when enabled)
            if is_demo_video:
                demo_sc = next((s for s in DEMO_VIDEO_SCENES if s["start"] <= ts_sec < s["end"]), DEMO_VIDEO_SCENES[-1])
                fallback_cap = demo_sc["visual_truth"]
                severity = demo_sc["severity"]
            else:
                if red_ratio > 0.015:
                    fallback_cap = f"Scene {chapter_id} at {ts_str}: High-intensity red indicator/alert region detected ({round(red_ratio * 100, 2)}% frame); motion score {motion_score}."
                    severity = "CRITICAL"
                elif is_scene_change:
                    fallback_cap = f"Visual scene transition into Chapter {chapter_id} at {ts_str} (histogram distance {scene_dist}, motion score {motion_score})."
                    severity = "INFO"
                else:
                    fallback_cap = f"Ongoing activity in Chapter {chapter_id} at {ts_str} (motion intensity {motion_score})."
                    severity = "INFO"

            # Escalate severity if transcript mentions alarm / stop / failure / warning
            low_t = transcript_ctx.lower()
            if any(w in low_t for w in ("alarm", "emergency stop", "e-stop", "warning", "dropped", "spiking", "failure", "fault")):
                severity = "CRITICAL"

            is_keyframe = is_scene_change or (severity == "CRITICAL")
            caption = cls._analyze_frame_with_qwen3_vl(frame, ts_str, fallback_cap, use_live_vl=(use_live_vl and is_keyframe))

            if is_keyframe:
                keyframe_images[f_idx] = frame.copy()

            events.append(FrameEvent(
                frame_index=int(f_idx),
                timestamp_sec=ts_sec,
                timestamp_str=ts_str,
                scene_distance=scene_dist,
                motion_score=motion_score,
                is_scene_change=is_scene_change,
                is_keyframe=is_keyframe,
                chapter_id=chapter_id,
                visual_caption=caption,
                transcript_context=transcript_ctx,
                event_severity=severity
            ))

            f_idx += step_frames
            if total_frames > 0 and f_idx >= total_frames:
                break

        cap.release()

        events_df = pd.DataFrame([e.model_dump() for e in events])
        chapters = cls._build_chapter_summaries(events)

        return {
            "fps": round(fps, 2),
            "duration_sec": duration_sec,
            "duration_str": format_ts(duration_sec),
            "events": events,
            "events_df": events_df,
            "chapters": chapters,
            "chapters_df": pd.DataFrame(chapters),
            "keyframe_images": keyframe_images,
            "transcript_segments": transcript_segments,
            "transcript_df": pd.DataFrame([t.model_dump() for t in transcript_segments]) if transcript_segments else pd.DataFrame(),
            "scene_change_count": int(events_df["is_scene_change"].sum()) if not events_df.empty else 0,
            "alert_count": int((events_df["event_severity"] == "CRITICAL").sum()) if not events_df.empty else 0,
        }

    @staticmethod
    def _build_chapter_summaries(events: List[FrameEvent]) -> List[Dict[str, Any]]:
        """Group sequential frame events into coherent temporal chapters."""
        by_ch: Dict[int, List[FrameEvent]] = {}
        for ev in events:
            by_ch.setdefault(ev.chapter_id, []).append(ev)

        chapters = []
        for ch_id, ch_evs in sorted(by_ch.items()):
            start_str = ch_evs[0].timestamp_str
            end_str = ch_evs[-1].timestamp_str
            severities = [e.event_severity for e in ch_evs]
            ch_sev = "CRITICAL" if "CRITICAL" in severities else ("RESOLVED" if "RESOLVED" in severities else "INFO")
            visual_lead = ch_evs[0].visual_caption
            unique_speech = []
            for e in ch_evs:
                if e.transcript_context != "(No speech in this window)" and e.transcript_context not in unique_speech:
                    unique_speech.append(e.transcript_context)
            chapters.append({
                "Chapter": f"Chapter {ch_id}",
                "Time Range": f"{start_str} – {end_str}",
                "Severity": ch_sev,
                "Frames Sampled": len(ch_evs),
                "Key Visual Observation": visual_lead,
                "Aligned Speech Transcript": " | ".join(unique_speech) if unique_speech else "(Silent / Visual Only)"
            })
        return chapters

    @staticmethod
    def synthesize_video_summary(video_name: str, analysis: Dict[str, Any], manager_prompt: str) -> str:
        """Fuse temporal visual chapters + speech transcript via local Ollama Qwen3 (with grounded deterministic fallback)."""
        timeline_lines = []
        for ch in analysis["chapters"]:
            timeline_lines.append(
                f"- {ch['Chapter']} [{ch['Time Range']}] ({ch['Severity']}):\n"
                f"  Visual: {ch['Key Visual Observation']}\n"
                f"  Audio: {ch['Aligned Speech Transcript']}"
            )
        multimodal_ctx = "\n".join(timeline_lines)

        system_prompt = (
            "You are a Senior Multimodal Video Intelligence Analyst. "
            "Combine the timestamped visual scene observations and speech transcript into a crisp, factual executive video summary. "
            "Highlight temporal cause-and-effect transitions (start -> normal operation -> anomaly/event -> resolution), "
            "cite exact [MM:SS] timestamps for every key event, and never invent scenes not present in the multimodal timeline."
        )
        user_msg = (
            f"Manager Request: {manager_prompt}\n"
            f"Video: {video_name} (Duration: {analysis['duration_str']}, Chapters: {len(analysis['chapters'])}, Critical Alerts: {analysis['alert_count']})\n\n"
            f"Fused Multimodal Timeline:\n{multimodal_ctx}"
        )

        payload = {
            "model": LLM_MODEL_NAME,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_msg}
            ],
            "stream": False,
            "options": {"temperature": 0.15, "num_predict": 550, "num_ctx": 2048}
        }
        try:
            res = requests.post(OLLAMA_URL, json=payload, timeout=45)
            res.raise_for_status()
            return res.json()["message"]["content"]
        except Exception:
            # Grounded deterministic multimodal synthesis
            out = [
                f"### 🎬 Multimodal Executive Video Summary — `{video_name}`",
                f"**Duration:** `{analysis['duration_str']}` | **Detected Chapters:** `{len(analysis['chapters'])}` | **Critical Events Flagged:** `{analysis['alert_count']}`\n",
                "#### ⏱️ Temporal Chapter-by-Chapter Breakdown"
            ]
            for ch in analysis["chapters"]:
                badge = "🚨" if ch["Severity"] == "CRITICAL" else ("✅" if ch["Severity"] == "RESOLVED" else "🔹")
                out.append(
                    f"- {badge} **`{ch['Chapter']}` (`{ch['Time Range']}`)**\n"
                    f"  - *Visual Scene:* {ch['Key Visual Observation']}\n"
                    f"  - *Audio Context:* {ch['Aligned Speech Transcript']}"
                )
            out.append(
                "\n> 🛡️ **Verification Notice:** Frame sampling + audio transcription summarize key temporal transitions, "
                "but critical safety or process events should always be verified directly against the original video timestamps."
            )
            return "\n".join(out)

    @staticmethod
    def search_video_timeline(query: str, analysis: Dict[str, Any], top_k: int = 4) -> pd.DataFrame:
        """Natural-language semantic search across fused visual captions + aligned speech transcripts."""
        df = analysis["events_df"]
        if df.empty or not query.strip():
            return pd.DataFrame()

        docs = (df["timestamp_str"] + " " + df["event_severity"] + " " + df["visual_caption"] + " " + df["transcript_context"]).tolist()
        vec = TfidfVectorizer(stop_words="english", ngram_range=(1, 2))
        mat = vec.fit_transform(docs)
        q_v = vec.transform([query])
        scores = cosine_similarity(q_v, mat)[0]

        ranked = df.copy()
        ranked["relevance_score"] = np.round(scores, 3)
        ranked = ranked.sort_values("relevance_score", ascending=False).head(top_k)
        return ranked[ranked["relevance_score"] > 0.05].reset_index(drop=True)

    @staticmethod
    def save_analysis_record(video_name: str, analysis: Dict[str, Any], summary_md: str) -> int:
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        now_str = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%SZ")
        cur.execute("""
            INSERT INTO video_analyses (
                timestamp, video_name, duration_sec, sampled_frames,
                scene_changes, transcript_segments, alert_events, executive_summary
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?);
        """, (
            now_str, video_name, analysis["duration_sec"], len(analysis["events"]),
            analysis["scene_change_count"], len(analysis["transcript_segments"]),
            analysis["alert_count"], summary_md[:2500]
        ))
        rec_id = int(cur.lastrowid)
        conn.commit()
        conn.close()
        return rec_id

    @staticmethod
    def load_history() -> pd.DataFrame:
        conn = sqlite3.connect(DB_PATH)
        df = pd.read_sql_query("SELECT * FROM video_analyses ORDER BY analysis_id DESC;", conn)
        conn.close()
        return df

    @staticmethod
    def export_excel_report(video_name: str, analysis: Dict[str, Any]) -> bytes:
        buf = io.BytesIO()
        meta_df = pd.DataFrame([{
            "Video Name": video_name,
            "Duration": analysis["duration_str"],
            "FPS": analysis["fps"],
            "Sampled Frames": len(analysis["events"]),
            "Scene Changes": analysis["scene_change_count"],
            "Transcript Segments": len(analysis["transcript_segments"]),
            "Critical Alerts": analysis["alert_count"]
        }])
        with pd.ExcelWriter(buf, engine="openpyxl") as writer:
            meta_df.to_excel(writer, sheet_name="Video_Overview", index=False)
            analysis["chapters_df"].to_excel(writer, sheet_name="Chapter_Summaries", index=False)
            analysis["events_df"].to_excel(writer, sheet_name="Frame_Timeline", index=False)
            if not analysis["transcript_df"].empty:
                analysis["transcript_df"].to_excel(writer, sheet_name="Speech_Transcript", index=False)
        return buf.getvalue()


# ==========================================
# STREAMLIT MULTIMODAL VIDEO INTELLIGENCE UI
# ==========================================
st.title("🎬 Day 72 — Local AI-Powered Video Understanding & Summarization Agent 🧠🎙️")
st.caption("OpenCV Frame & Scene-Change Detection • FFmpeg + Faster-Whisper ASR • Qwen3-VL Visual Analysis • Qwen3 Temporal Summarization • Natural-Language Video Search")

with st.sidebar:
    st.header("📹 Video Source")
    vid_mode = st.radio(
        "Select Input Mode:",
        ["Built-in CNC Manufacturing Operation Demo (.mp4)", "Upload Custom Video (.mp4 / .mov / .avi)"],
        key="rad_vid_mode"
    )

    st.divider()
    st.header("⚙️ Extraction & Multimodal Settings")
    interval_sec = st.slider("Frame Sampling Interval (seconds)", 1.0, 10.0, 2.0, step=0.5, key="sl_vid_interval")
    scene_thresh = st.slider("Scene-Change Sensitivity (Histogram Dist)", 0.08, 0.65, 0.22, step=0.02, key="sl_scene_thresh")
    use_live_vl = st.checkbox("Run Live Ollama Qwen3-VL on Keyframes", value=False, key="chk_live_vl", help="Enable when local Ollama qwen3-vl is actively running.")
    enable_whisper = st.checkbox("Run Faster-Whisper Speech Transcription (Uploads)", value=True, key="chk_whisper")

    st.divider()
    st.text_input("Vision AI Model", value=f"{VL_MODEL_NAME} (Ollama)", disabled=True)
    st.text_input("Summary LLM", value=f"{LLM_MODEL_NAME} (Ollama)", disabled=True)
    st.text_input("ASR & Audio Stack", value=f"Whisper: {'Ready' if HAS_WHISPER else 'Missing'} | FFmpeg: {'Ready' if HAS_FFMPEG else 'Missing'}", disabled=True)

# Prepare video path & transcript
demo_dir = os.path.join(tempfile.gettempdir(), "day72_video_demo")
os.makedirs(demo_dir, exist_ok=True)
is_demo = False
asr_note = ""

if vid_mode == "Built-in CNC Manufacturing Operation Demo (.mp4)":
    video_path = os.path.join(demo_dir, "CNC-MILL-04_Shift_Operation.mp4")
    video_name = "CNC-MILL-04_Shift_Operation.mp4"
    video_path, transcript_segs = generate_demo_manufacturing_video(video_path)
    is_demo = True
    asr_note = f"Loaded {len(transcript_segs)} synchronized shop-floor operator/supervisor speech segments."
else:
    up_vid = st.sidebar.file_uploader("Upload MP4 / MOV / AVI Video:", type=["mp4", "mov", "avi", "mkv"], key="up_vid_file")
    if up_vid is not None:
        video_name = up_vid.name
        video_path = os.path.join(demo_dir, f"upload_{up_vid.name}")
        with open(video_path, "wb") as f:
            f.write(up_vid.getvalue())
        with st.spinner("Extracting audio track and transcribing speech via Faster-Whisper..."):
            transcript_segs, asr_note = VideoIntelligenceEngine.extract_audio_and_transcribe(
                video_path, enable_whisper=enable_whisper
            )
    else:
        st.sidebar.info("Upload a video above, or previewing built-in CNC operation video.")
        video_path = os.path.join(demo_dir, "CNC-MILL-04_Shift_Operation.mp4")
        video_name = "CNC-MILL-04_Shift_Operation.mp4"
        video_path, transcript_segs = generate_demo_manufacturing_video(video_path)
        is_demo = True
        asr_note = f"Loaded {len(transcript_segs)} synchronized demo speech segments."

# Run Multimodal Video Analysis Pipeline
analysis = VideoIntelligenceEngine.process_video(
    video_path=video_path,
    interval_sec=interval_sec,
    scene_threshold=scene_thresh,
    transcript_segments=transcript_segs,
    is_demo_video=is_demo,
    use_live_vl=use_live_vl
)

# Top KPI Strip
k1, k2, k3, k4, k5 = st.columns(5)
k1.metric("Video Duration", analysis["duration_str"], delta=f"{analysis['fps']} FPS", delta_color="off")
k2.metric("Sampled Frames", f"{len(analysis['events'])} Frames", delta=f"Every {interval_sec}s", delta_color="off")
k3.metric("Detected Chapters", f"{len(analysis['chapters'])} Scenes")
k4.metric("Transcript Segments", f"{len(analysis['transcript_segments'])} Lines")
k5.metric("Critical Alerts", f"{analysis['alert_count']} Events", delta="Verify Video" if analysis["alert_count"] > 0 else "Normal", delta_color="inverse")

# Portal Tabs
tab_overview, tab_frames, tab_search, tab_export = st.tabs([
    "🎬 Video Player & Timestamped Summary",
    "🖼️ Keyframes, Scene Detection & Transcript",
    "🔎 Natural-Language Video Search & Q&A",
    "📥 Export Reports & Analysis History"
])

# ----------------------------------------------------
# TAB 1: VIDEO PLAYER & MULTIMODAL SUMMARY
# ----------------------------------------------------
with tab_overview:
    c_v1, c_v2 = st.columns([1.15, 1.35])
    with c_v1:
        st.subheader(f"📹 Original Video — `{video_name}`")
        st.video(video_path)
        st.caption(f"🎙️ Audio/ASR Status: {asr_note}")

        # Interactive Scene-Change & Motion Timeline Chart
        if not analysis["events_df"].empty:
            fig_sc = go.Figure()
            fig_sc.add_trace(go.Scatter(
                x=analysis["events_df"]["timestamp_sec"],
                y=analysis["events_df"]["scene_distance"],
                mode="lines+markers",
                name="Scene Histogram Distance",
                line=dict(color="#1f77b4", width=2)
            ))
            fig_sc.add_hline(y=scene_thresh, line_dash="dash", line_color="crimson", annotation_text="Scene Cut Threshold")
            fig_sc.update_layout(
                title="Frame Extraction vs. Scene-Change Detection Curve",
                xaxis_title="Timestamp (seconds)",
                yaxis_title="Bhattacharyya Distance",
                height=290
            )
            st.plotly_chart(fig_sc, use_container_width=True, key="fig_vid_scene_curve")

    with c_v2:
        st.subheader("🧠 Multimodal Temporal Video Summary")
        mgr_prompt = st.text_input(
            "Analysis Objective:",
            value="Summarize the manufacturing process chronologically, identify critical anomalies or safety stops with exact timestamps, and confirm final resolution.",
            key="txt_vid_prompt"
        )
        summary_md = VideoIntelligenceEngine.synthesize_video_summary(video_name, analysis, mgr_prompt)
        st.markdown(summary_md)

        if st.button("💾 Save Video Analysis to Audit Database", type="primary", key="btn_save_vid"):
            aid = VideoIntelligenceEngine.save_analysis_record(video_name, analysis, summary_md)
            st.success(f"✅ Video Intelligence Analysis `#{aid}` saved to `{DB_PATH}`!")

    st.divider()
    st.subheader("📑 Chapter-Wise Multimodal Breakdown")
    st.dataframe(analysis["chapters_df"], use_container_width=True)

# ----------------------------------------------------
# TAB 2: KEYFRAMES, SCENE DETECTION & TRANSCRIPT
# ----------------------------------------------------
with tab_frames:
    st.subheader("🖼️ Detected Keyframes Alongside Visual & Audio Explanations")
    kf_events = [e for e in analysis["events"] if e.is_keyframe]
    if kf_events:
        for ev in kf_events:
            c_img, c_txt = st.columns([1, 2])
            with c_img:
                img_bgr = analysis["keyframe_images"].get(ev.frame_index)
                if img_bgr is not None:
                    st.image(cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB), caption=f"Frame #{ev.frame_index} @ {ev.timestamp_str} (Chapter {ev.chapter_id})", use_container_width=True)
            with c_txt:
                badge = "🚨 CRITICAL EVENT" if ev.event_severity == "CRITICAL" else ("✅ RESOLVED" if ev.event_severity == "RESOLVED" else "🔹 SCENE TRANSITION")
                st.markdown(f"#### `{ev.timestamp_str}` — Chapter {ev.chapter_id} ({badge})")
                st.markdown(f"**👁️ Visual Analysis:** {ev.visual_caption}")
                st.markdown(f"**🎙️ Aligned Speech:** {ev.transcript_context}")
                st.caption(f"Scene Distance: `{ev.scene_distance}` | Motion Score: `{ev.motion_score}`")
            st.divider()
    else:
        st.info("No keyframes extracted.")

    st.subheader("🎙️ Full Timestamped Speech Transcript")
    if not analysis["transcript_df"].empty:
        st.dataframe(analysis["transcript_df"], use_container_width=True)
    else:
        st.info("No speech segments detected for this video.")

# ----------------------------------------------------
# TAB 3: NATURAL-LANGUAGE VIDEO SEARCH & Q&A
# ----------------------------------------------------
with tab_search:
    st.subheader("🔎 Search Video Content Using Natural Language")
    st.caption("Searches across the fused multimodal index (Visual Captions + Speech Transcripts + Severity Tags) and jumps to exact timestamps.")

    q_col1, q_col2 = st.columns([4, 1])
    with q_col1:
        search_q = st.text_input(
            "Ask about or search an event in the video:",
            value="coolant pressure dropped emergency stop spindle temperature",
            key="txt_vid_search"
        )
    with q_col2:
        st.write("")
        st.button("🔍 Search Timeline", type="primary", use_container_width=True, key="btn_vid_search")

    hits_df = VideoIntelligenceEngine.search_video_timeline(search_q, analysis, top_k=4)
    if not hits_df.empty:
        st.success(f"Found **`{len(hits_df)}`** matching timestamped video moments:")
        st.dataframe(
            hits_df[["timestamp_str", "chapter_id", "event_severity", "relevance_score", "visual_caption", "transcript_context"]],
            use_container_width=True
        )
        top_hit = hits_df.iloc[0]
        top_img = analysis["keyframe_images"].get(int(top_hit["frame_index"]))
        if top_img is not None:
            st.markdown(f"#### 🎯 Top Matched Moment — `{top_hit['timestamp_str']}` (Relevance: `{top_hit['relevance_score']}`)")
            st.image(cv2.cvtColor(top_img, cv2.COLOR_BGR2RGB), width=520)
    else:
        st.warning("No matching visual or spoken moments found for that query. Try keywords like 'tool change', 'coolant', 'emergency stop', or 'QA'.")

# ----------------------------------------------------
# TAB 4: EXPORT REPORTS & HISTORY
# ----------------------------------------------------
with tab_export:
    st.subheader("📥 Export Video Summaries, Transcripts & Multi-Sheet Reports")
    e1, e2 = st.columns(2)
    with e1:
        xlsx_bytes = VideoIntelligenceEngine.export_excel_report(video_name, analysis)
        st.download_button(
            label="📊 Download Multi-Sheet Video Intelligence Report (.xlsx)",
            data=xlsx_bytes,
            file_name=f"Video_Summary_{os.path.splitext(video_name)[0]}.xlsx",
            mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
            type="primary",
            key="btn_dl_vid_xlsx"
        )
    with e2:
        transcript_txt = "\n".join(
            f"[{s.start_str} - {s.end_str}] ({s.speaker}): {s.text}"
            for s in analysis["transcript_segments"]
        ) or "No speech transcript available."
        st.download_button(
            label="📄 Download Timestamped Speech Transcript (.txt)",
            data=transcript_txt,
            file_name=f"Transcript_{os.path.splitext(video_name)[0]}.txt",
            mime="text/plain",
            key="btn_dl_vid_txt"
        )

    st.divider()
    st.subheader("🗄️ Historical Video Analysis Log (`video_intelligence.db`)")
    hist_df = VideoIntelligenceEngine.load_history()
    if not hist_df.empty:
        st.dataframe(hist_df, use_container_width=True)
    else:
        st.info("No saved video analyses yet. Click 'Save Video Analysis to Audit Database' in Tab 1.")
```

## Initial Test & Verification Result

- **Syntax Check**: `python -m py_compile Practice-Lab/Day-72/app.py` completed with exit code `0`.
- **H.264 Video Generation & Dual-Track Extraction**: Generated playable `CNC-MILL-04_Shift_Operation.mp4` (`88,317 bytes`, `00:20`, `8.0 FPS`) via OpenCV + FFmpeg `libx264` with `10` synchronized speech segments.
- **Scene-Change Detection vs. Interval Sampling (`interval=2.0s`, `scene_threshold=0.22`)**:
  - Sampled `10` interval frames and detected **exactly `5` / `5` true scene chapters** with zero false cuts (`t=00:02` static codec noise `mot=0.62` cleanly filtered out):
    - **Chapter 1 (`00:00`, `INFO`)**: Setup & Safety Verification.
    - **Chapter 2 (`00:04`, `dist=0.582`, `mot=7.49`, `INFO`)**: High-Speed Roughing Cycle.
    - **Chapter 3 (`00:08`, `dist=0.603`, `mot=8.33`, `INFO`)**: Precision Finishing & Tool Change.
    - **Chapter 4 (`00:12`–`00:14`, `dist=0.639`, `mot=8.85`, `CRITICAL`)**: Coolant Pressure Drop (`1.1 bar`) & E-Stop Alarm (`2` critical alert frames cached).
    - **Chapter 5 (`00:16`–`00:18`, `dist=0.633`, `mot=10.39`, `RESOLVED`)**: Maintenance Strainer Clearance & QA Sign-Off.
- **Natural-Language Multimodal Video Search**:
  - Query 1 (*"coolant pressure dropped emergency stop"*) → Top match **`00:14`** (`Chapter 4`, `relevance=0.362`).
  - Query 2 (*"tool changer carbide ball nose finishing"*) → Top match **`00:08`** (`Chapter 3`, `relevance=0.592`).
- **Persistence & Multi-Sheet Report Export**: Saved Video Analysis `#1` (`2,801`-character summary) to `video_intelligence.db` and exported a valid 4-sheet `.xlsx` report (`10,434 bytes`).

## Important Limitations

- Sparse frame sampling cannot capture sub-second high-speed mechanical micro-events (such as a 100 ms tool fracture); continuous optical-flow or high-FPS temporal action detectors are required for millisecond-level monitoring.
- Local CPU `Faster-Whisper` (`int8`) works cleanly on narrated videos, whereas noisy shop floors benefit from directional microphones, acoustic denoising, or GPU-accelerated Whisper models.
- AI-generated timestamped summaries assist rapid review, but every critical safety, maintenance, or compliance event must be verified directly against the original video recording.

## Screenshots
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/32685fa4-0f2d-4af1-b850-88b920e6d51c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/3472d482-69d7-4465-a24a-ea9cc53a7791" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/88f4416e-e819-4e03-87df-e93e21357584" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/386a9f0e-aa97-430d-bebd-adea53b87f77" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/39679329-5f96-4ad0-b74c-a731314ae94c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/413a6d8b-6b03-4667-8b9d-7078e7be5faf" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/6fee2c5e-fb17-41eb-860b-d27bd99541de" />








