# AI-Based Hand Gesture Recognition System - Complete Code

## Files Included
- `.gitignore`
- `FYP_Proposal.md`
- `README.md`
- `air_draw.py`
- `air_mouse.py`
- `app.py`
- `index.html`
- `launch_desktop_app.bat`
- `main.py`
- `models/hand_landmarker.task`
- `requirements.txt`
- `run_air_draw.bat`
- `run_air_mouse.bat`
- `run_app.bat`
- `script.js`
- `src/__init__.py`
- `src/air_draw_engine.py`
- `src/air_mouse_engine.py`
- `src/config.py`
- `src/desktop_session.py`
- `src/finger_counter.py`
- `src/gesture_recognizer.py`
- `src/hand_detector.py`
- `src/media_controller.py`
- `src/object_3d_engine.py`
- `src/ui_overlay.py`
- `styles.css`
- `tests/test_air_draw.py`
- `tests/test_air_mouse.py`
- `tests/test_desktop_session.py`
- `tests/test_gesture_logic.py`
- `tests/test_object_3d.py`

---

## `.gitignore`

```text
__pycache__/
*.py[cod]
*$py.class
.venv/
venv/
env/
.DS_Store
Thumbs.db
```

## `FYP_Proposal.md`

````markdown
# Final Year Project (FYP) Proposal

## AI-Based Hand Gesture Recognition System

| Field | Details |
| :--- | :--- |
| **Project Title** | AI-Based Hand Gesture Recognition System |
| **Domain** | Computer Vision, Human-Computer Interaction (HCI), Artificial Intelligence |
| **Tools & Technologies** | Python, OpenCV, MediaPipe Tasks (`HandLandmarker`), NumPy, Windows `ctypes` |
| **Student Name(s)** | *[Your Name / Group Members]* |
| **Roll Number(s)** | *[Your Roll Number(s)]* |
| **Supervisor** | *[Supervisor Name]* |
| **Department / University** | *[Department Name, University Name]* |

---

## 1. Abstract / Executive Summary

Human-Computer Interaction (HCI) is moving toward natural, touchless interfaces that eliminate the dependency on physical input devices such as keyboards, mice, and remote controls. This project presents an **AI-Based Hand Gesture Recognition System** built in Python using **OpenCV**, **MediaPipe Tasks (`HandLandmarker`)**, and **NumPy**.

The system captures real-time video from a standard webcam, detects up to two hands using MediaPipe's 21-landmark 3D hand tracking model in `VIDEO` running mode, counts extended fingers accurately from **1 to 10**, classifies common hand gestures using geometric distance and joint-angle analysis with multi-frame stability filtering, and translates specific gestures into native OS media controls (**Volume Up**, **Volume Down**, **Play/Pause**, and **Mute/Unmute**). The application runs smoothly on a standard CPU without requiring dedicated GPU hardware.

---

## 2. Problem Statement

Conventional media and computer interaction requires direct physical contact with peripherals (keyboard, mouse, or touch screen). In scenarios such as presentations, smart classrooms, assistive environments for individuals with mobility constraints, sterile workplaces, or hands-busy situations, physical interaction is inconvenient or impractical.

Existing camera-based gesture prototypes often suffer from:
1. Dependency on outdated or deprecated APIs (such as legacy `mediapipe.solutions`).
2. Sensitivity to hand rotation or single-frame landmark jitter, causing accidental command triggers.
3. Single-hand limitation (unable to count beyond 5 fingers).
4. Heavy external libraries or dedicated GPU requirements.

This project addresses these gaps with a lightweight, modular, real-time computer vision system using the modern **MediaPipe Tasks API** and robust temporal/geometric filtering.

---

## 3. Objectives

### Primary Objectives
1. **Real-Time Hand Detection:** Implement two-hand detection and 21-landmark tracking using the modern MediaPipe Tasks `HandLandmarker` (`VIDEO` mode).
2. **Two-Hand Finger Counting (1–10):** Accurately count raised fingers across one or two hands using orientation-aware Euclidean distance ratios and interior joint angles.
3. **Basic Hand Gesture Recognition:** Classify standard static hand gestures (`OPEN_PALM`, `FIST`, `THUMBS_UP`, `THUMBS_DOWN`, `PEACE`, `POINT`, `THREE`, `FOUR`, `OK`, `PINCH`, `ROCK`, and `CALL_ME`) with multi-frame stability filtering.
4. **Touchless Media Control:** Map stable gestures to system-level media actions (**Volume Up**, **Volume Down**, **Play/Pause**, **Mute/Unmute**) with cooldown and edge-trigger debouncing.
5. **Interactive Visual HUD:** Display live FPS, per-hand and total finger counts, recognized gesture state, and media control feedback in an OpenCV overlay.

### Optional Phase-2 Objectives (Future Scope)
- Continuous pinch-based volume/brightness slider control.
- Custom ML classifier training (e.g., KNN/SVM/MLP on normalized landmarks) with confusion matrix evaluation.

---

## 4. Scope of the Project

### In Scope
- Live webcam video processing using OpenCV (`1280x720` default resolution, optional selfie mirroring).
- Two-hand detection (`num_hands=2`) using `hand_landmarker.task`.
- Finger counting from `0` to `10`.
- Rule-based geometric gesture recognition with temporal smoothing (`5` consecutive frames by default).
- Native Windows media key dispatch using `ctypes` (`user32.keybd_event`) with toggle (`M`) and landmark visibility (`L`) controls.
- Automated unit and integration tests using synthetic landmarks and blank-frame pipeline checks.

### Out of Scope (Current Version)
- Dynamic multi-frame sign language sentence translation.
- Multi-camera 3D depth-sensor hardware (e.g., Kinect / RealSense).
- Cross-OS native media key injection outside Windows (non-Windows platforms safely no-op).

---

## 5. Methodology & System Architecture

### 5.1 Processing Pipeline

```text
Webcam Frame (OpenCV BGR)
        │
        ▼
Pre-processing (Optional Mirror Flip + BGR→RGB)
        │
        ▼
MediaPipe Tasks HandLandmarker (VIDEO mode, up to 2 hands × 21 landmarks)
        │
        ├──► Finger Counter (0–10 via wrist/MCP ratios & joint angles)
        │
        ├──► Gesture Recognizer (Geometric rules + 5-frame stability filter)
        │           │
        │           ▼
        │    Media Controller (Cooldown + Edge-trigger → Win32 Virtual Keys)
        │
        ▼
OpenCV HUD Overlay (Landmarks, Bounding Boxes, Finger Count, Gesture & Media Status)
```

### 5.2 Module Architecture

| Module | Responsibility |
| :--- | :--- |
| `main.py` | Application entrypoint, webcam loop, FPS calculation, keyboard shortcuts (`M`, `L`, `Q`/`ESC`). |
| `src/config.py` | Centralized constants: landmark indices, camera dimensions, confidence thresholds, timing, and gesture-to-media map. |
| `src/hand_detector.py` | Wrapper around `mediapipe.tasks.python.vision.HandLandmarker` (`VIDEO` mode) + automatic model download and landmark rendering. |
| `src/finger_counter.py` | Computes interior joint angles and wrist/knuckle distance ratios to count `0–10` fingers across 1–2 hands. |
| `src/gesture_recognizer.py` | Classifies hand poses (including `OK`/`PINCH` proximity checks and thumb orientation) and filters transient flicker. |
| `src/media_controller.py` | Maps stable gestures to Windows media virtual keys (`VK_VOLUME_UP`, `VK_VOLUME_DOWN`, `VK_VOLUME_MUTE`, `VK_MEDIA_PLAY_PAUSE`). |
| `src/ui_overlay.py` | Renders translucent telemetry HUD, hand bounding boxes, and bottom control legend. |
| `tests/test_gesture_logic.py` | Unit and integration test suite validating finger counting (`0–10`), gesture classification, stability, cooldowns, and detector integration. |

### 5.3 Gesture-to-Media Control Mapping

| Recognized Gesture | System Action | Trigger Behavior |
| :--- | :--- | :--- |
| `THUMBS_UP` | Volume Up | Repeatable every `0.25s` while held |
| `THUMBS_DOWN` | Volume Down | Repeatable every `0.25s` while held |
| `PEACE` | Play / Pause | Edge-triggered once per gesture hold (`1.2s` cooldown) |
| `FIST` | Mute / Unmute | Edge-triggered once per gesture hold (`1.2s` cooldown) |

---

## 6. Software & Hardware Requirements

### Software Requirements
- **Operating System:** Windows 10 / 11 (for native media key control)
- **Language:** Python 3.10+ (developed and verified on Python 3.14)
- **Libraries:**
  - `opencv-python` (webcam capture & HUD rendering)
  - `mediapipe` (MediaPipe Tasks `HandLandmarker` & drawing utilities)
  - `numpy` (vector math, Euclidean distances, joint angle calculations)
- **Pre-trained Model:** MediaPipe `hand_landmarker.task` (float16)

### Hardware Requirements
- **Processor:** Standard multi-core CPU (Intel i3/i5 or AMD Ryzen 3/5 and above)
- **RAM:** Minimum 4 GB (8 GB recommended)
- **Camera:** Built-in laptop webcam or external USB HD webcam (`720p`)

---

## 7. Testing & Evaluation Plan

1. **Automated Unit & Integration Tests (`tests/test_gesture_logic.py`):**
   - Single-hand finger counting (`0–5`) and two-hand counting (`1–10`).
   - Classification of `FIST`, `OPEN_PALM`, `POINT`, `PEACE`, `THUMBS_UP`, `THUMBS_DOWN`, `ROCK`, `OK`, and `PINCH`.
   - Temporal stability filter verification (`stability_frames` streak reset on gesture switch).
   - Media controller cooldown enforcement and edge-trigger latching (`PLAY_PAUSE`, `MUTE`) plus enable/disable toggle.
   - `HandDetector` + HUD rendering integration smoke test.
2. **Real-World Evaluation (Live Camera Testing):**
   - Measure live FPS under normal indoor lighting.
   - Evaluate false-trigger rate during transitions between gestures.
   - Verify responsiveness of system volume, mute, and media playback across common players (browser video, VLC, Spotify, Windows Media Player).

---

## 8. Proposed Project Timeline

| Phase | Duration | Activities |
| :--- | :--- | :--- |
| **Phase 1: Requirement & Literature Study** | Week 1–2 | Research HCI gesture techniques, MediaPipe Tasks architecture, and define gesture set. |
| **Phase 2: Environment & Hand Detection** | Week 3–4 | Set up modular Python workspace, integrate `HandLandmarker` (`VIDEO` mode), and render landmarks. |
| **Phase 3: Finger Counting & Gesture Engine** | Week 5–7 | Implement `1–10` finger counting, geometric gesture rules, and temporal stability filtering. |
| **Phase 4: Media Control & UI Integration** | Week 8–9 | Build Win32 `ctypes` media controller with cooldown/latching and OpenCV HUD overlay. |
| **Phase 5: Testing & Optimization** | Week 10–11 | Write automated unit/integration tests and tune thresholds under varied lighting/distances. |
| **Phase 6: Documentation & Final Defense** | Week 12 | Finalize FYP report, presentation slides, and live system demonstration. |

---

## 9. Expected Outcomes & Applications

- **Touchless Media & Presentation Control:** Control audio and video playback from across a room without touching a keyboard or mouse.
- **Assistive Technology:** Enables hands-free interaction for users with limited fine motor mobility.
- **Smart Classrooms & Kiosks:** Hygienic, contactless interaction in public or educational environments.
- **Extensible AI Foundation:** Modular architecture ready for custom ML gesture classification, virtual mouse control, or sign-language expansion.

---

## 10. References

1. Google AI Edge — *MediaPipe Hand Landmarker Task Guide*: https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker
2. OpenCV Documentation — *OpenCV-Python Tutorials*: https://docs.opencv.org/
3. NumPy Documentation — *Numerical Computing in Python*: https://numpy.org/doc/
````

## `README.md`

````markdown
# AI-Based Hand Gesture Recognition System

An FYP computer vision application built with **Python**, **OpenCV**, **MediaPipe Tasks** (`HandLandmarker`), and **NumPy**.

## Features

1. **Hand Detection (MediaPipe Tasks)**: Real-time detection and tracking of up to 2 hands (21 landmarks per hand) using `mediapipe.tasks.python.vision.HandLandmarker` in `VIDEO` mode (no deprecated `mp.solutions` API).
2. **Finger Counting (1 to 10)**: Geometry-based finger state detection across both hands using joint distances and interior angles.
3. **Basic Hand Gesture Recognition**: Recognizes `OPEN_PALM`, `FIST`, `THUMBS_UP`, `THUMBS_DOWN`, `PEACE`, `POINT`, `THREE`, `FOUR`, `OK`, `PINCH`, `ROCK`, and `CALL_ME`, with multi-frame stability filtering.
4. **Media Control via Hand Gestures**: Controls Windows system audio and media playback using native virtual key events (`ctypes` Win32 `keybd_event`) with debouncing and cooldowns.

## Folder Structure

```text
FYP123/
├── main.py                  # Webcam pipeline & interactive loop
├── requirements.txt         # Minimal dependencies (opencv-python, mediapipe, numpy)
├── README.md                # Project documentation
├── models/
│   └── hand_landmarker.task # MediaPipe Tasks hand landmarker model
├── src/
│   ├── __init__.py
│   ├── config.py            # Constants, landmark indices, timing, gesture mappings
│   ├── hand_detector.py     # MediaPipe Tasks HandLandmarker wrapper & landmark drawing
│   ├── finger_counter.py    # 0-10 finger counting across 1-2 hands
│   ├── gesture_recognizer.py# Rule-based gesture classifier & stability filter
│   ├── media_controller.py  # Windows media/volume controller with cooldowns
│   └── ui_overlay.py        # OpenCV HUD & per-hand annotations
└── tests/
    └── test_gesture_logic.py# Unit tests for detection, counting, gestures & media control
```

## Gesture-to-Media Mapping

| Gesture | Media Action | Behavior |
| --- | --- | --- |
| `THUMBS_UP` | Volume Up | Repeats every `0.25s` while held |
| `THUMBS_DOWN` | Volume Down | Repeats every `0.25s` while held |
| `PEACE` | Play / Pause | Edge-triggered once per gesture hold (`1.2s` cooldown) |
| `FIST` | Mute / Unmute | Edge-triggered once per gesture hold (`1.2s` cooldown) |

## Running the Project

```bash
python main.py
```

Optional flags:

- `--camera 1`: Use a different webcam index
- `--no-media`: Disable OS media control on startup
- `--no-mirror`: Disable horizontal selfie mirroring

Keyboard shortcuts inside the app window:

- `M`: Toggle media control ON/OFF
- `L`: Toggle hand landmark drawing ON/OFF
- `Q` or `ESC`: Quit

## Running Tests

```bash
python -m unittest discover -s tests -v
```
````

## `air_draw.py`

```python
"""Live webcam Air Draw application for FYP.

- 1 Finger (Index up) = DRAW
- 2 Fingers up          = BLUE color
- 3 Fingers up          = RED color
- All 5 Fingers open    = CLEAR board
- Fist / Thumb up       = STOP drawing
"""

from __future__ import annotations

import argparse
import sys
import time

import cv2
import numpy as np

from src.air_draw_engine import (
    COLOR_OPTIONS_BGR,
    MODE_CLEAR,
    MODE_DRAW,
    MODE_STOP,
    AirDrawEngine,
    AirDrawState,
)
from src.config import CAMERA_INDEX, FRAME_HEIGHT, FRAME_WIDTH
from src.hand_detector import HandDetector
from src.ui_overlay import draw_rounded_rect

WINDOW_NAME = "Air Draw - Hand Gesture Drawing"
PANEL_WIDTH = 640
PANEL_HEIGHT = 480
HEADER_HEIGHT = 96
FOOTER_HEIGHT = 42
DIVIDER_WIDTH = 4

MODE_COLORS = {
    MODE_DRAW: (129, 230, 80),   # Emerald Green
    MODE_CLEAR: (60, 190, 255),  # Amber-Orange
    MODE_STOP: (105, 115, 255),  # Coral-Red
}
COLOR_HEADER_BG = (13, 19, 43)
COLOR_DIVIDER = (52, 68, 115)
COLOR_WHITE = (241, 245, 249)
COLOR_MUTED = (148, 163, 184)


def parse_args() -> argparse.Namespace:
    """Parse optional camera and board arguments."""
    parser = argparse.ArgumentParser(description=WINDOW_NAME)
    parser.add_argument("--camera", type=int, default=CAMERA_INDEX, help="Webcam index")
    parser.add_argument("--width", type=int, default=FRAME_WIDTH, help="Capture width")
    parser.add_argument("--height", type=int, default=FRAME_HEIGHT, help="Capture height")
    parser.add_argument(
        "--mirror",
        action="store_true",
        help="Flip camera horizontally (use if moving hand right moves cursor left)",
    )
    parser.add_argument(
        "--whiteboard",
        action="store_true",
        help="Start with a white drawing board instead of blackboard",
    )
    return parser.parse_args()


def _draw_panel_badge(
    frame: np.ndarray,
    title: str,
    accent: tuple[int, int, int] = (248, 189, 56),
    dark_bg: bool = True,
) -> None:
    """Draw a rounded glass corner pill labeling the panel."""
    bg = (14, 20, 42) if dark_bg else (232, 238, 248)
    fg = COLOR_WHITE if dark_bg else (20, 28, 46)
    (tw, _), _ = cv2.getTextSize(title, cv2.FONT_HERSHEY_SIMPLEX, 0.56, 2)
    draw_rounded_rect(
        frame,
        (14, 14),
        (36 + tw, 46),
        color=bg,
        radius=10,
        alpha=0.82,
        border_color=accent,
        border_thickness=1,
    )
    cv2.putText(
        frame,
        title,
        (25, 36),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.56,
        fg,
        2,
        cv2.LINE_AA,
    )


def render_air_draw_frame(
    camera_frame: np.ndarray,
    engine: AirDrawEngine,
    state: AirDrawState,
    fps: float,
) -> np.ndarray:
    """Compose top big-text mode header, side-by-side camera + drawing board, and footer."""
    cam_panel = cv2.resize(camera_frame, (PANEL_WIDTH, PANEL_HEIGHT))
    board_panel = engine.canvas.copy()
    if board_panel.shape[:2] != (PANEL_HEIGHT, PANEL_WIDTH):
        board_panel = cv2.resize(board_panel, (PANEL_WIDTH, PANEL_HEIGHT))

    mode_color = MODE_COLORS.get(state.mode, COLOR_MUTED)

    # Draw live dual-ring fingertip pointer on both panels (not saved onto canvas).
    if state.cursor_norm is not None:
        nx, ny = state.cursor_norm
        cam_pt = (
            int(np.clip(round(nx * (PANEL_WIDTH - 1)), 0, PANEL_WIDTH - 1)),
            int(np.clip(round(ny * (PANEL_HEIGHT - 1)), 0, PANEL_HEIGHT - 1)),
        )
        board_pt = state.cursor_board or cam_pt

        if state.mode == MODE_DRAW:
            cv2.circle(cam_panel, cam_pt, 18, mode_color, 1, cv2.LINE_AA)
            cv2.circle(cam_panel, cam_pt, 12, mode_color, 2, cv2.LINE_AA)
            cv2.circle(cam_panel, cam_pt, 7, state.color_bgr, -1, cv2.LINE_AA)
            cv2.circle(board_panel, board_pt, 15, mode_color, 2, cv2.LINE_AA)
            cv2.circle(board_panel, board_pt, 8, state.color_bgr, -1, cv2.LINE_AA)
        else:
            cv2.circle(cam_panel, cam_pt, 12, mode_color, 2, cv2.LINE_AA)
            cv2.circle(cam_panel, cam_pt, 4, COLOR_WHITE, -1, cv2.LINE_AA)
            cv2.circle(board_panel, board_pt, 11, state.color_bgr, 2, cv2.LINE_AA)

    _draw_panel_badge(cam_panel, "LIVE CAMERA", accent=(248, 189, 56), dark_bg=True)
    _draw_panel_badge(board_panel, "DRAWING BOARD", accent=mode_color, dark_bg=engine.blackboard)

    total_w = PANEL_WIDTH * 2 + DIVIDER_WIDTH
    total_h = HEADER_HEIGHT + PANEL_HEIGHT + FOOTER_HEIGHT
    composite = np.empty((total_h, total_w, 3), dtype=np.uint8)
    composite[:] = COLOR_HEADER_BG

    # Top header center pill + BIG mode text: DRAW / CLEAR / STOP
    draw_rounded_rect(
        composite,
        (total_w // 2 - 170, 10),
        (total_w // 2 + 170, HEADER_HEIGHT - 12),
        color=(20, 29, 61),
        radius=14,
        alpha=1.0,
        border_color=mode_color,
        border_thickness=1,
    )
    mode_text = state.mode
    font = cv2.FONT_HERSHEY_DUPLEX
    font_scale = 1.85
    thickness = 3
    (tw, _), _ = cv2.getTextSize(mode_text, font, font_scale, thickness)
    cv2.putText(
        composite,
        mode_text,
        ((total_w - tw) // 2, 73),
        font,
        font_scale,
        mode_color,
        thickness,
        cv2.LINE_AA,
    )

    # Colored accent line under header
    cv2.rectangle(composite, (0, HEADER_HEIGHT - 4), (total_w, HEADER_HEIGHT), mode_color, -1)

    # Left: Hand status pill + active 3-color palette circles
    hand_label = "HAND TRACKED" if state.hand_detected else "NO HAND"
    hand_accent = (129, 230, 80) if state.hand_detected else (105, 115, 245)
    draw_rounded_rect(
        composite,
        (18, 14),
        (182, 44),
        color=(20, 29, 61),
        radius=10,
        alpha=1.0,
        border_color=hand_accent,
        border_thickness=1,
    )
    cv2.circle(composite, (34, 29), 5, hand_accent, -1, cv2.LINE_AA)
    cv2.putText(
        composite,
        hand_label,
        (46, 34),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.5,
        COLOR_WHITE,
        1,
        cv2.LINE_AA,
    )

    # Palette swatches (WHITE / BLUE / RED) with active ring
    cv2.putText(
        composite,
        "BRUSH:",
        (20, 74),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.5,
        COLOR_MUTED,
        1,
        cv2.LINE_AA,
    )
    for idx, cname in enumerate(("WHITE", "BLUE", "RED")):
        cx = 104 + idx * 38
        cy = 68
        swatch_bgr = (25, 30, 38) if (cname == "WHITE" and not engine.blackboard) else COLOR_OPTIONS_BGR[cname]
        if state.color_name == cname:
            cv2.circle(composite, (cx, cy), 14, (248, 189, 56), 2, cv2.LINE_AA)
        cv2.circle(composite, (cx, cy), 10, swatch_bgr, -1, cv2.LINE_AA)
        cv2.circle(composite, (cx, cy), 10, (140, 155, 190), 1, cv2.LINE_AA)

    cv2.putText(
        composite,
        state.color_name,
        (214, 74),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.54,
        COLOR_WHITE,
        2,
        cv2.LINE_AA,
    )

    draw_rounded_rect(
        composite,
        (total_w - 148, 24),
        (total_w - 20, 60),
        color=(20, 29, 61),
        radius=10,
        alpha=1.0,
        border_color=(248, 189, 56),
        border_thickness=1,
    )
    cv2.putText(
        composite,
        f"{fps:4.1f} FPS",
        (total_w - 134, 48),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.62,
        (248, 189, 56),
        2,
        cv2.LINE_AA,
    )
    cv2.putText(
        composite,
        "CURRENT MODE",
        ((total_w - 130) // 2, 28),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.48,
        COLOR_MUTED,
        1,
        cv2.LINE_AA,
    )

    # Place side-by-side panels and vertical divider
    y0 = HEADER_HEIGHT
    y1 = y0 + PANEL_HEIGHT
    composite[y0:y1, 0:PANEL_WIDTH] = cam_panel
    composite[y0:y1, PANEL_WIDTH : PANEL_WIDTH + DIVIDER_WIDTH] = COLOR_DIVIDER
    composite[y0:y1, PANEL_WIDTH + DIVIDER_WIDTH : total_w] = board_panel

    # Bottom legend bar
    legend = (
        "1 Finger: DRAW  |  2 Fingers: BLUE  |  3 Fingers: RED  |  "
        "5 Fingers: CLEAR  |  Fist/Thumb: STOP  |  M: Flip  |  Q: Quit"
    )
    (lw, _), _ = cv2.getTextSize(legend, cv2.FONT_HERSHEY_SIMPLEX, 0.50, 1)
    cv2.putText(
        composite,
        legend,
        (max(12, (total_w - lw) // 2), total_h - 14),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.50,
        COLOR_WHITE,
        1,
        cv2.LINE_AA,
    )

    return composite


def main() -> int:
    """Run the live webcam Air Draw demo."""
    args = parse_args()
    mirror = bool(args.mirror)

    cap = cv2.VideoCapture(args.camera)
    if not cap.isOpened():
        print(f"Error: Could not open webcam at index {args.camera}.", file=sys.stderr)
        return 1

    cap.set(cv2.CAP_PROP_FRAME_WIDTH, args.width)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, args.height)

    engine = AirDrawEngine(
        board_width=PANEL_WIDTH,
        board_height=PANEL_HEIGHT,
        blackboard=not args.whiteboard,
    )
    prev_time = time.monotonic()
    fps = 0.0
    window_initialized = False

    cv2.namedWindow(WINDOW_NAME, cv2.WINDOW_NORMAL)

    try:
        with HandDetector(num_hands=1) as detector:
            while True:
                ok, frame = cap.read()
                if not ok or frame is None:
                    print("Warning: Failed to read frame from webcam.", file=sys.stderr)
                    break

                if mirror:
                    frame = cv2.flip(frame, 1)

                now = time.monotonic()
                dt = now - prev_time
                prev_time = now
                if dt > 0:
                    instant_fps = 1.0 / dt
                    fps = instant_fps if fps == 0.0 else (0.85 * fps + 0.15 * instant_fps)

                hands = detector.detect(frame, int(now * 1000))
                state = engine.update(hands, now, frame.shape[:2])
                annotated = detector.draw_hands(frame, hands)
                output = render_air_draw_frame(annotated, engine, state, fps)

                cv2.imshow(WINDOW_NAME, output)
                if not window_initialized:
                    cv2.resizeWindow(WINDOW_NAME, output.shape[1], output.shape[0])
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 1)
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 0)
                    window_initialized = True

                key = cv2.waitKey(1) & 0xFF
                if key in (ord("q"), ord("Q"), 27):  # Q or ESC
                    break
                if cv2.getWindowProperty(WINDOW_NAME, cv2.WND_PROP_VISIBLE) < 1:
                    break
                if key in (ord("c"), ord("C")):
                    engine.clear_board()
                elif key in (ord("b"), ord("B")):
                    engine.toggle_board_theme()
                elif key in (ord("m"), ord("M")):
                    mirror = not mirror
    finally:
        cap.release()
        cv2.destroyAllWindows()

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## `air_mouse.py`

```python
"""Live webcam Air Mouse application for FYP using MediaPipe, OpenCV, and PyAutoGUI.

- Only Index Finger up   = MOVE
- Index + Middle         = CLICK (Left Click)
- Index + Middle + Ring  = RIGHT CLICK
- All 5 Fingers open     = PAUSE
"""

from __future__ import annotations

import argparse
import sys
import time

import cv2
import numpy as np

from src.air_mouse_engine import (
    MODE_CLICK,
    MODE_MOVE,
    MODE_PAUSE,
    MODE_RIGHT_CLICK,
    AirMouseEngine,
    AirMouseState,
)
from src.config import CAMERA_INDEX, FRAME_HEIGHT, FRAME_WIDTH
from src.hand_detector import HandDetector
from src.ui_overlay import draw_corner_brackets, draw_rounded_rect

WINDOW_NAME = "Air Mouse - Hand Gesture Control"
VIEW_WIDTH = 800
VIEW_HEIGHT = 480
HEADER_HEIGHT = 92
FOOTER_HEIGHT = 40

MODE_COLORS = {
    MODE_MOVE: (129, 230, 80),         # Emerald Green
    MODE_CLICK: (248, 189, 56),        # Cyan-Blue
    MODE_RIGHT_CLICK: (60, 175, 255),  # Amber-Orange
    MODE_PAUSE: (105, 115, 255),       # Coral-Red
}
COLOR_HEADER_BG = (13, 19, 43)
COLOR_BOX = (99, 102, 241)
COLOR_WHITE = (241, 245, 249)
COLOR_MUTED = (148, 163, 184)


def parse_args() -> argparse.Namespace:
    """Parse optional camera and mirror arguments."""
    parser = argparse.ArgumentParser(description=WINDOW_NAME)
    parser.add_argument("--camera", type=int, default=CAMERA_INDEX, help="Webcam index")
    parser.add_argument("--width", type=int, default=FRAME_WIDTH, help="Capture width")
    parser.add_argument("--height", type=int, default=FRAME_HEIGHT, help="Capture height")
    parser.add_argument(
        "--mirror",
        action="store_true",
        help="Flip camera horizontally (use if moving hand right moves cursor left)",
    )
    return parser.parse_args()


def render_air_mouse_frame(
    camera_frame: np.ndarray,
    engine: AirMouseEngine,
    state: AirMouseState,
    fps: float,
    flash_text: str | None = None,
) -> np.ndarray:
    """Render top big-text mode header, live camera with AR touchpad zone, and footer."""
    cam_view = cv2.resize(camera_frame, (VIEW_WIDTH, VIEW_HEIGHT))
    mode_color = MODE_COLORS.get(state.mode, COLOR_MUTED)

    # Active touchpad zone with subtle translucent frame and AR corner brackets.
    x_min, y_min, x_max, y_max = engine.active_margin
    bx1, by1 = int(x_min * VIEW_WIDTH), int(y_min * VIEW_HEIGHT)
    bx2, by2 = int(x_max * VIEW_WIDTH), int(y_max * VIEW_HEIGHT)
    cv2.rectangle(cam_view, (bx1, by1), (bx2, by2), COLOR_BOX, 1, cv2.LINE_AA)
    draw_corner_brackets(cam_view, (bx1, by1), (bx2, by2), mode_color, length=24, thickness=2)
    draw_rounded_rect(
        cam_view,
        (bx1 + 10, by1 + 10),
        (bx1 + 178, by1 + 36),
        color=(13, 19, 43),
        radius=8,
        alpha=0.75,
        border_color=COLOR_BOX,
        border_thickness=1,
    )
    cv2.putText(
        cam_view,
        "ACTIVE TOUCHPAD",
        (bx1 + 20, by1 + 28),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.46,
        (220, 230, 248),
        1,
        cv2.LINE_AA,
    )

    # Multi-ring glowing pointer marker + click ripple on live camera.
    if state.pointer_norm is not None:
        px = int(np.clip(round(state.pointer_norm[0] * (VIEW_WIDTH - 1)), 0, VIEW_WIDTH - 1))
        py = int(np.clip(round(state.pointer_norm[1] * (VIEW_HEIGHT - 1)), 0, VIEW_HEIGHT - 1))
        if flash_text:
            cv2.circle(cam_view, (px, py), 24, mode_color, 2, cv2.LINE_AA)
        cv2.circle(cam_view, (px, py), 16, COLOR_WHITE, 1, cv2.LINE_AA)
        cv2.circle(cam_view, (px, py), 10, mode_color, -1, cv2.LINE_AA)
        cv2.circle(cam_view, (px, py), 4, COLOR_WHITE, -1, cv2.LINE_AA)

    # Rounded pill click flash toast when a click fires.
    if flash_text:
        draw_rounded_rect(
            cam_view,
            (VIEW_WIDTH // 2 - 132, VIEW_HEIGHT - 66),
            (VIEW_WIDTH // 2 + 132, VIEW_HEIGHT - 20),
            color=(13, 19, 43),
            radius=12,
            alpha=0.88,
            border_color=mode_color,
            border_thickness=2,
        )
        (fw, _), _ = cv2.getTextSize(flash_text, cv2.FONT_HERSHEY_SIMPLEX, 0.7, 2)
        cv2.putText(
            cam_view,
            flash_text,
            (VIEW_WIDTH // 2 - fw // 2, VIEW_HEIGHT - 36),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.7,
            mode_color,
            2,
            cv2.LINE_AA,
        )

    total_h = HEADER_HEIGHT + VIEW_HEIGHT + FOOTER_HEIGHT
    composite = np.empty((total_h, VIEW_WIDTH, 3), dtype=np.uint8)
    composite[:] = COLOR_HEADER_BG

    # Center mode pill + bold status text
    draw_rounded_rect(
        composite,
        (VIEW_WIDTH // 2 - 175, 10),
        (VIEW_WIDTH // 2 + 175, HEADER_HEIGHT - 12),
        color=(20, 29, 61),
        radius=14,
        alpha=1.0,
        border_color=mode_color,
        border_thickness=1,
    )
    mode_text = state.mode
    font = cv2.FONT_HERSHEY_DUPLEX
    font_scale = 1.65 if len(mode_text) <= 6 else 1.3
    thickness = 3
    (tw, _), _ = cv2.getTextSize(mode_text, font, font_scale, thickness)
    cv2.putText(
        composite,
        mode_text,
        ((VIEW_WIDTH - tw) // 2, 70),
        font,
        font_scale,
        mode_color,
        thickness,
        cv2.LINE_AA,
    )
    cv2.rectangle(composite, (0, HEADER_HEIGHT - 4), (VIEW_WIDTH, HEADER_HEIGHT), mode_color, -1)

    cv2.putText(
        composite,
        "CURRENT MODE",
        ((VIEW_WIDTH - 120) // 2, 28),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.46,
        COLOR_MUTED,
        1,
        cv2.LINE_AA,
    )

    hand_text = "HAND OK" if state.hand_detected else "NO HAND"
    hand_accent = (129, 230, 80) if state.hand_detected else (105, 115, 245)
    draw_rounded_rect(
        composite,
        (16, 26),
        (146, 62),
        color=(20, 29, 61),
        radius=10,
        alpha=1.0,
        border_color=hand_accent,
        border_thickness=1,
    )
    cv2.circle(composite, (32, 44), 5, hand_accent, -1, cv2.LINE_AA)
    cv2.putText(
        composite,
        hand_text,
        (44, 50),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.54,
        COLOR_WHITE,
        1,
        cv2.LINE_AA,
    )

    draw_rounded_rect(
        composite,
        (VIEW_WIDTH - 142, 26),
        (VIEW_WIDTH - 16, 62),
        color=(20, 29, 61),
        radius=10,
        alpha=1.0,
        border_color=(248, 189, 56),
        border_thickness=1,
    )
    cv2.putText(
        composite,
        f"{fps:4.1f} FPS",
        (VIEW_WIDTH - 129, 50),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.58,
        (248, 189, 56),
        2,
        cv2.LINE_AA,
    )

    composite[HEADER_HEIGHT : HEADER_HEIGHT + VIEW_HEIGHT, :] = cam_view

    legend = "Index: MOVE  |  2 Fingers: CLICK  |  3 Fingers: RIGHT CLICK  |  5 Fingers: PAUSE  |  M: Flip  |  Q: Quit"
    (lw, _), _ = cv2.getTextSize(legend, cv2.FONT_HERSHEY_SIMPLEX, 0.44, 1)
    cv2.putText(
        composite,
        legend,
        (max(10, (VIEW_WIDTH - lw) // 2), total_h - 14),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.44,
        COLOR_WHITE,
        1,
        cv2.LINE_AA,
    )

    return composite


def main() -> int:
    """Run the live webcam Air Mouse demo."""
    args = parse_args()
    mirror = bool(args.mirror)

    cap = cv2.VideoCapture(args.camera)
    if not cap.isOpened():
        print(f"Error: Could not open webcam at index {args.camera}.", file=sys.stderr)
        return 1

    cap.set(cv2.CAP_PROP_FRAME_WIDTH, args.width)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, args.height)

    engine = AirMouseEngine()
    prev_time = time.monotonic()
    fps = 0.0
    flash_text: str | None = None
    flash_until = 0.0
    window_initialized = False

    cv2.namedWindow(WINDOW_NAME, cv2.WINDOW_NORMAL)

    try:
        with HandDetector(num_hands=1) as detector:
            while True:
                ok, frame = cap.read()
                if not ok or frame is None:
                    print("Warning: Failed to read frame from webcam.", file=sys.stderr)
                    break

                if mirror:
                    frame = cv2.flip(frame, 1)

                now = time.monotonic()
                dt = now - prev_time
                prev_time = now
                if dt > 0:
                    instant_fps = 1.0 / dt
                    fps = instant_fps if fps == 0.0 else (0.85 * fps + 0.15 * instant_fps)

                hands = detector.detect(frame, int(now * 1000))
                state = engine.update(hands, now)

                if state.action_fired == "LEFT_CLICK":
                    flash_text = "LEFT CLICKED!"
                    flash_until = now + 0.55
                elif state.action_fired == "RIGHT_CLICK":
                    flash_text = "RIGHT CLICKED!"
                    flash_until = now + 0.55
                elif now > flash_until:
                    flash_text = None

                annotated = detector.draw_hands(frame, hands)
                output = render_air_mouse_frame(annotated, engine, state, fps, flash_text)

                cv2.imshow(WINDOW_NAME, output)
                if not window_initialized:
                    cv2.resizeWindow(WINDOW_NAME, output.shape[1], output.shape[0])
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 1)
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 0)
                    window_initialized = True

                key = cv2.waitKey(1) & 0xFF
                if key in (ord("q"), ord("Q"), 27):  # Q or ESC
                    break
                if cv2.getWindowProperty(WINDOW_NAME, cv2.WND_PROP_VISIBLE) < 1:
                    break
                if key in (ord("m"), ord("M")):
                    mirror = not mirror
    finally:
        cap.release()
        cv2.destroyAllWindows()

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## `app.py`

```python
"""Hand Gesture Control Studio — Unified Desktop Application for FYP."""

from __future__ import annotations

import argparse
import ctypes
import sys
import threading
import time
import tkinter as tk
from tkinter import ttk

import cv2
import numpy as np
from PIL import Image, ImageDraw, ImageTk

from src.config import CAMERA_INDEX, FRAME_HEIGHT, FRAME_WIDTH
from src.desktop_session import (
    MODE_3D_OBJECT,
    MODE_AIR_DRAW,
    MODE_AIR_MOUSE,
    MODE_DISPLAY_NAMES,
    MODE_FINGER_COUNTING,
    MODE_GUIDES,
    VALID_MODES,
    DesktopSession,
    SessionSnapshot,
)

APP_TITLE = "Hand Gesture Control Studio — AI-Based HCI System"

# Palette matching the project's dark navy / indigo / cyan theme
BG_ROOT = "#060919"
BG_PANEL = "#0D132B"
BG_CARD = "#141D3D"
BG_CARD_ACTIVE = "#1D2A59"
BG_VIEWPORT = "#090E22"
BORDER_SUBTLE = "#24315C"
ACCENT_INDIGO = "#6366F1"
ACCENT_CYAN = "#38BDF8"
ACCENT_PURPLE = "#8B5CF6"
TEXT_MAIN = "#F1F5F9"
TEXT_MUTED = "#94A3B8"
STATUS_GREEN = "#10B981"
STATUS_AMBER = "#F59E0B"
STATUS_RED = "#EF4444"
STATUS_BLUE = "#38BDF8"

TONE_COLORS = {
    "green": STATUS_GREEN,
    "blue": STATUS_BLUE,
    "amber": STATUS_AMBER,
    "red": STATUS_RED,
    "neutral": TEXT_MUTED,
}

MODE_CARDS = (
    (MODE_FINGER_COUNTING, "01", "Finger Counting & Media", "0-10 fingers + OS volume/media"),
    (MODE_AIR_DRAW, "02", "Air Draw", "Touchless drawing whiteboard"),
    (MODE_AIR_MOUSE, "03", "Air Mouse", "Cursor movement & clicks"),
    (MODE_3D_OBJECT, "04", "3D Object Control", "AR hologram rotate, zoom & pan"),
)


def _render_standby_banner(mode_title: str, guide_text: str) -> Image.Image:
    """Create a sleek dark-glass standby graphic when the webcam is stopped."""
    w, h = 880, 520
    img = Image.new("RGB", (w, h), (9, 14, 34))
    draw = ImageDraw.Draw(img)

    # Subtle background grid
    for gx in range(0, w, 40):
        draw.line([(gx, 0), (gx, h)], fill=(17, 25, 56), width=1)
    for gy in range(0, h, 40):
        draw.line([(0, gy), (w, gy)], fill=(17, 25, 56), width=1)

    # Center glass card
    cx, cy = w // 2, h // 2
    card_box = [cx - 300, cy - 165, cx + 300, cy + 165]
    draw.rounded_rectangle(card_box, radius=22, fill=(16, 23, 50), outline=(56, 82, 160), width=2)

    # Concentric glowing reticle icon
    draw.ellipse([cx - 46, cy - 126, cx + 46, cy - 34], outline=(56, 189, 248), width=2)
    draw.ellipse([cx - 32, cy - 112, cx + 32, cy - 48], fill=(24, 38, 82), outline=(139, 92, 246), width=2)
    # Minimal stylized play / camera lens triangle
    draw.polygon([(cx - 8, cy - 92), (cx - 8, cy - 68), (cx + 14, cy - 80)], fill=(56, 189, 248))

    # Crisp typography using PIL default font fallback-safe sizing
    title_txt = f"READY: {mode_title.upper()}"
    sub_txt = "Click 'Start Camera' on the left panel to begin live AI hand tracking"
    draw.text((cx, cy - 8), title_txt, fill=(241, 245, 249), anchor="mm")
    draw.text((cx, cy + 26), sub_txt, fill=(148, 163, 184), anchor="mm")

    # Divider and quick gesture summary
    draw.line([(cx - 220, cy + 62), (cx + 220, cy + 62)], fill=(36, 49, 92), width=1)
    short_guide = guide_text if len(guide_text) <= 84 else guide_text[:81] + "..."
    draw.text((cx, cy + 92), short_guide, fill=(56, 189, 248), anchor="mm")
    draw.text((cx, cy + 128), "Powered by Python  •  MediaPipe HandLandmarker  •  OpenCV", fill=(100, 116, 139), anchor="mm")
    return img


def _enable_windows_dpi_awareness() -> None:
    if sys.platform != "win32":
        return
    try:
        ctypes.windll.shcore.SetProcessDpiAwareness(1)
    except Exception:
        pass


def _fit_size(src_w: int, src_h: int, max_w: int, max_h: int) -> tuple[int, int]:
    if src_w <= 0 or src_h <= 0 or max_w <= 10 or max_h <= 10:
        return max(1, max_w), max(1, max_h)
    scale = min(max_w / src_w, max_h / src_h)
    return max(1, int(src_w * scale)), max(1, int(src_h * scale))


class GestureStudioApp:
    """Modern desktop GUI wrapping Finger Counting, Air Draw, and Air Mouse."""

    def __init__(
        self,
        root: tk.Tk,
        camera_index: int = CAMERA_INDEX,
        initial_mode: str = MODE_FINGER_COUNTING,
    ) -> None:
        self.root = root
        self.root.title(APP_TITLE)
        self.root.geometry("1280x780")
        self.root.minsize(980, 640)
        self.root.configure(bg=BG_ROOT)

        self._session_lock = threading.Lock()
        self._snapshot_lock = threading.Lock()
        self._session = DesktopSession(initial_mode=initial_mode, mirror=True, show_landmarks=True)

        self._camera_running = False
        self._stop_event = threading.Event()
        self._worker_thread: threading.Thread | None = None
        self._latest_snapshot: SessionSnapshot | None = None
        self._camera_error: str | None = None
        self._photo_ref: ImageTk.PhotoImage | None = None

        self._camera_var = tk.IntVar(value=camera_index)
        self._mirror_var = tk.BooleanVar(value=True)
        self._landmarks_var = tk.BooleanVar(value=True)
        self._media_var = tk.BooleanVar(value=True)
        self._auto_spin_var = tk.BooleanVar(value=True)

        self._mode_buttons: dict[
            str, tuple[tk.Frame, tk.Frame, tk.Label, tk.Label, tk.Frame, tk.Frame, tk.Label]
        ] = {}
        self._active_mode = initial_mode
        self._color_buttons: dict[str, tk.Button] = {}
        self._standby_photo_ref: ImageTk.PhotoImage | None = None

        self._configure_ttk_style()
        self._build_ui()
        self._select_mode(initial_mode)
        self.root.protocol("WM_DELETE_WINDOW", self._on_close)
        self._poll_updates()

    def _configure_ttk_style(self) -> None:
        style = ttk.Style(self.root)
        try:
            style.theme_use("clam")
        except tk.TclError:
            pass
        style.configure(
            "Studio.TCombobox",
            fieldbackground=BG_CARD,
            background=BG_CARD,
            foreground=TEXT_MAIN,
            arrowcolor=ACCENT_CYAN,
            bordercolor=BORDER_SUBTLE,
            lightcolor=BORDER_SUBTLE,
            darkcolor=BORDER_SUBTLE,
        )
        style.map(
            "Studio.TCombobox",
            fieldbackground=[("readonly", BG_CARD)],
            foreground=[("readonly", TEXT_MAIN)],
        )

    def _build_ui(self) -> None:
        self._build_header()

        body = tk.Frame(self.root, bg=BG_ROOT)
        body.pack(fill=tk.BOTH, expand=True, padx=16, pady=(0, 14))

        self._build_sidebar(body)
        self._build_workspace(body)

    def _build_header(self) -> None:
        header = tk.Frame(self.root, bg=BG_PANEL, height=68, highlightthickness=1, highlightbackground=BORDER_SUBTLE)
        header.pack(fill=tk.X, padx=16, pady=(12, 12))
        header.pack_propagate(False)

        left = tk.Frame(header, bg=BG_PANEL)
        left.pack(side=tk.LEFT, padx=18, pady=10)

        dot = tk.Canvas(left, width=22, height=22, bg=BG_PANEL, highlightthickness=0)
        dot.create_oval(2, 2, 20, 20, outline=ACCENT_INDIGO, width=2)
        dot.create_oval(6, 6, 16, 16, fill=ACCENT_CYAN, outline="")
        dot.pack(side=tk.LEFT, padx=(0, 12))

        title_wrap = tk.Frame(left, bg=BG_PANEL)
        title_wrap.pack(side=tk.LEFT)
        tk.Label(
            title_wrap,
            text="Hand Gesture Control Studio",
            font=("Segoe UI", 14, "bold"),
            fg=TEXT_MAIN,
            bg=BG_PANEL,
        ).pack(anchor="w")
        tk.Label(
            title_wrap,
            text="Final Year Project  •  Real-Time AI Vision & Touchless HCI",
            font=("Segoe UI", 9),
            fg=TEXT_MUTED,
            bg=BG_PANEL,
        ).pack(anchor="w")

        right = tk.Frame(header, bg=BG_PANEL)
        right.pack(side=tk.RIGHT, padx=18)

        self._fps_badge = tk.Label(
            right,
            text="0.0 FPS",
            font=("Segoe UI", 10, "bold"),
            fg=ACCENT_CYAN,
            bg=BG_CARD,
            padx=14,
            pady=6,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        self._fps_badge.pack(side=tk.RIGHT, padx=(10, 0))

        self._cam_status_badge = tk.Label(
            right,
            text="● CAMERA STOPPED",
            font=("Segoe UI", 10, "bold"),
            fg=TEXT_MUTED,
            bg=BG_CARD,
            padx=14,
            pady=6,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        self._cam_status_badge.pack(side=tk.RIGHT)

    def _build_sidebar(self, parent: tk.Frame) -> None:
        sidebar = tk.Frame(
            parent,
            bg=BG_PANEL,
            width=292,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        sidebar.pack(side=tk.LEFT, fill=tk.Y, padx=(0, 14))
        sidebar.pack_propagate(False)

        # Modes section
        tk.Label(
            sidebar,
            text="GESTURE MODES",
            font=("Segoe UI", 9, "bold"),
            fg=ACCENT_CYAN,
            bg=BG_PANEL,
        ).pack(anchor="w", padx=16, pady=(16, 8))

        for mode_key, num_tag, title, subtitle in MODE_CARDS:
            card = tk.Frame(
                sidebar,
                bg=BG_CARD,
                cursor="hand2",
                highlightthickness=1,
                highlightbackground=BORDER_SUBTLE,
            )
            card.pack(fill=tk.X, padx=14, pady=4)

            accent_bar = tk.Frame(card, bg=BORDER_SUBTLE, width=4)
            accent_bar.pack(side=tk.LEFT, fill=tk.Y)

            inner = tk.Frame(card, bg=BG_CARD)
            inner.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=10, pady=8)

            top_row = tk.Frame(inner, bg=BG_CARD)
            top_row.pack(fill=tk.X)

            lbl_num = tk.Label(
                top_row,
                text=num_tag,
                font=("Segoe UI", 8, "bold"),
                fg=ACCENT_CYAN,
                bg=BG_PANEL,
                padx=6,
                pady=1,
            )
            lbl_num.pack(side=tk.RIGHT)

            lbl_title = tk.Label(
                top_row,
                text=title,
                font=("Segoe UI", 10, "bold"),
                fg=TEXT_MAIN,
                bg=BG_CARD,
                anchor="w",
            )
            lbl_title.pack(side=tk.LEFT, fill=tk.X, expand=True)

            lbl_sub = tk.Label(
                inner,
                text=subtitle,
                font=("Segoe UI", 8),
                fg=TEXT_MUTED,
                bg=BG_CARD,
                anchor="w",
            )
            lbl_sub.pack(fill=tk.X, pady=(2, 0))

            for widget in (card, accent_bar, inner, top_row, lbl_num, lbl_title, lbl_sub):
                widget.bind("<Button-1>", lambda _e, m=mode_key: self._select_mode(m))

            self._mode_buttons[mode_key] = (card, accent_bar, lbl_title, lbl_sub, inner, top_row, lbl_num)

        # Camera Controls
        tk.Label(
            sidebar,
            text="CAMERA & SETTINGS",
            font=("Segoe UI", 9, "bold"),
            fg=ACCENT_CYAN,
            bg=BG_PANEL,
        ).pack(anchor="w", padx=16, pady=(16, 8))

        self._toggle_cam_btn = tk.Button(
            sidebar,
            text="▶  Start Camera",
            font=("Segoe UI", 11, "bold"),
            fg="#FFFFFF",
            bg=ACCENT_INDIGO,
            activebackground=ACCENT_PURPLE,
            activeforeground="#FFFFFF",
            relief=tk.FLAT,
            cursor="hand2",
            pady=9,
            command=self._toggle_camera,
        )
        self._toggle_cam_btn.pack(fill=tk.X, padx=14, pady=(0, 10))

        cam_row = tk.Frame(sidebar, bg=BG_PANEL)
        cam_row.pack(fill=tk.X, padx=16, pady=(0, 6))
        tk.Label(
            cam_row,
            text="Camera Index:",
            font=("Segoe UI", 9),
            fg=TEXT_MUTED,
            bg=BG_PANEL,
        ).pack(side=tk.LEFT)
        cam_combo = ttk.Combobox(
            cam_row,
            textvariable=self._camera_var,
            values=[0, 1, 2],
            state="readonly",
            width=5,
            style="Studio.TCombobox",
        )
        cam_combo.pack(side=tk.RIGHT)

        self._add_checkbox(sidebar, "Mirror Camera (Selfie)", self._mirror_var, self._on_mirror_toggle)
        self._add_checkbox(sidebar, "Show Hand Landmarks", self._landmarks_var, self._on_landmarks_toggle)

        # Contextual mode tools container
        tk.Frame(sidebar, bg=BORDER_SUBTLE, height=1).pack(fill=tk.X, padx=14, pady=12)

        tk.Label(
            sidebar,
            text="MODE CONTROLS",
            font=("Segoe UI", 9, "bold"),
            fg=ACCENT_CYAN,
            bg=BG_PANEL,
        ).pack(anchor="w", padx=16, pady=(0, 6))

        self._tools_frame = tk.Frame(sidebar, bg=BG_PANEL)
        self._tools_frame.pack(fill=tk.BOTH, expand=True, padx=14, pady=(0, 12))

    def _add_checkbox(
        self,
        parent: tk.Frame,
        text: str,
        variable: tk.BooleanVar,
        command: Any,
    ) -> tk.Checkbutton:
        cb = tk.Checkbutton(
            parent,
            text=text,
            variable=variable,
            command=command,
            font=("Segoe UI", 9),
            fg=TEXT_MAIN,
            bg=BG_PANEL,
            selectcolor=BG_CARD,
            activebackground=BG_PANEL,
            activeforeground=TEXT_MAIN,
            anchor="w",
            cursor="hand2",
        )
        cb.pack(fill=tk.X, padx=14, pady=2)
        return cb

    def _build_workspace(self, parent: tk.Frame) -> None:
        workspace = tk.Frame(parent, bg=BG_ROOT)
        workspace.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

        # Top telemetry strip (4 cards)
        stats_row = tk.Frame(workspace, bg=BG_ROOT)
        stats_row.pack(fill=tk.X, pady=(0, 12))
        for col in range(4):
            stats_row.columnconfigure(col, weight=1, uniform="stat")

        self._stat_mode = self._make_stat_card(stats_row, 0, "ACTIVE MODE", "Finger Counting", ACCENT_INDIGO)
        self._stat_primary = self._make_stat_card(stats_row, 1, "LIVE STATE", "Waiting...", ACCENT_CYAN)
        self._stat_secondary = self._make_stat_card(stats_row, 2, "DETAIL", "No hand detected", ACCENT_PURPLE)
        self._stat_tertiary = self._make_stat_card(stats_row, 3, "SYSTEM", "Ready", STATUS_GREEN)

        # Main video viewport
        viewport_wrap = tk.Frame(
            workspace,
            bg=BG_VIEWPORT,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        viewport_wrap.pack(fill=tk.BOTH, expand=True)

        self._video_label = tk.Label(
            viewport_wrap,
            bg=BG_VIEWPORT,
            fg=TEXT_MUTED,
            font=("Segoe UI", 12),
            text="Camera is stopped.\n\nSelect a mode on the left and click 'Start Camera' to begin.",
            justify=tk.CENTER,
        )
        self._video_label.pack(fill=tk.BOTH, expand=True, padx=6, pady=6)

        # Bottom gesture cheat-sheet bar
        guide_bar = tk.Frame(
            workspace,
            bg=BG_PANEL,
            height=42,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        guide_bar.pack(fill=tk.X, pady=(12, 0))
        guide_bar.pack_propagate(False)

        self._guide_label = tk.Label(
            guide_bar,
            text="",
            font=("Segoe UI", 9),
            fg=TEXT_MAIN,
            bg=BG_PANEL,
        )
        self._guide_label.pack(expand=True, padx=12)

    def _make_stat_card(
        self,
        parent: tk.Frame,
        column: int,
        label: str,
        initial_value: str,
        accent: str = ACCENT_INDIGO,
    ) -> tk.Label:
        padx = (0, 8) if column < 3 else (0, 0)
        outer = tk.Frame(
            parent,
            bg=BG_CARD,
            highlightthickness=1,
            highlightbackground=BORDER_SUBTLE,
        )
        outer.grid(row=0, column=column, sticky="nsew", padx=padx)

        tk.Frame(outer, bg=accent, height=3).pack(fill=tk.X)

        card = tk.Frame(outer, bg=BG_CARD, padx=14, pady=9)
        card.pack(fill=tk.BOTH, expand=True)

        tk.Label(
            card,
            text=label,
            font=("Segoe UI", 8, "bold"),
            fg=TEXT_MUTED,
            bg=BG_CARD,
            anchor="w",
        ).pack(fill=tk.X)

        val_lbl = tk.Label(
            card,
            text=initial_value,
            font=("Segoe UI", 11, "bold"),
            fg=TEXT_MAIN,
            bg=BG_CARD,
            anchor="w",
        )
        val_lbl.pack(fill=tk.X, pady=(3, 0))
        return val_lbl

    def _rebuild_mode_tools(self, mode: str) -> None:
        for child in self._tools_frame.winfo_children():
            child.destroy()
        self._color_buttons.clear()

        if mode == MODE_FINGER_COUNTING:
            self._add_checkbox(
                self._tools_frame,
                "Enable OS Media Control",
                self._media_var,
                self._on_media_toggle,
            )
            info = tk.Label(
                self._tools_frame,
                text=(
                    "Media Gestures:\n"
                    "• Thumbs Up → Volume Up\n"
                    "• Thumbs Down → Volume Down\n"
                    "• Peace → Play / Pause\n"
                    "• Fist → Mute / Unmute"
                ),
                font=("Segoe UI", 9),
                fg=TEXT_MUTED,
                bg=BG_CARD,
                justify=tk.LEFT,
                anchor="nw",
                padx=12,
                pady=10,
            )
            info.pack(fill=tk.X, pady=(8, 0))

        elif mode == MODE_AIR_DRAW:
            tk.Label(
                self._tools_frame,
                text="Brush Color:",
                font=("Segoe UI", 9),
                fg=TEXT_MUTED,
                bg=BG_PANEL,
            ).pack(anchor="w", pady=(2, 6))

            color_row = tk.Frame(self._tools_frame, bg=BG_PANEL)
            color_row.pack(fill=tk.X, pady=(0, 10))
            for col_idx, (cname, hex_bg, hex_fg) in enumerate(
                (("WHITE", "#E2E8F0", "#0F172A"), ("BLUE", "#38BDF8", "#0F172A"), ("RED", "#EF4444", "#FFFFFF"))
            ):
                btn = tk.Button(
                    color_row,
                    text=cname.title(),
                    font=("Segoe UI", 9, "bold"),
                    bg=hex_bg,
                    fg=hex_fg,
                    relief=tk.FLAT,
                    cursor="hand2",
                    pady=5,
                    command=lambda c=cname: self._on_set_draw_color(c),
                )
                btn.grid(row=0, column=col_idx, sticky="ew", padx=(0 if col_idx == 0 else 4, 0))
                color_row.columnconfigure(col_idx, weight=1)
                self._color_buttons[cname] = btn

            self._make_tool_button("Clear Drawing Board", self._on_clear_board, bg="#B45309")
            self._make_tool_button("Switch Black / White Board", self._on_toggle_board_theme, bg=BG_CARD)
            self._make_tool_button("Save Drawing (.png)", self._on_save_drawing, bg="#0F766E")

            self._draw_save_note = tk.Label(
                self._tools_frame,
                text="",
                font=("Segoe UI", 8),
                fg=STATUS_GREEN,
                bg=BG_PANEL,
                wraplength=245,
                justify=tk.LEFT,
            )
            self._draw_save_note.pack(anchor="w", pady=(6, 0))

        elif mode == MODE_AIR_MOUSE:
            self._make_tool_button("Reset Cursor Smoothing", self._on_reset_mouse, bg=BG_CARD)
            tip = tk.Label(
                self._tools_frame,
                text=(
                    "Tip: Keep your hand inside the center box.\n\n"
                    "You can minimize or move this window aside while "
                    "using Air Mouse to click anywhere on Windows."
                ),
                font=("Segoe UI", 9),
                fg=TEXT_MUTED,
                bg=BG_CARD,
                justify=tk.LEFT,
                wraplength=235,
                padx=12,
                pady=10,
            )
            tip.pack(fill=tk.X, pady=(10, 0))

        elif mode == MODE_3D_OBJECT:
            tk.Label(
                self._tools_frame,
                text="3D Hologram Shape:",
                font=("Segoe UI", 9),
                fg=TEXT_MUTED,
                bg=BG_PANEL,
            ).pack(anchor="w", pady=(2, 6))

            shape_row = tk.Frame(self._tools_frame, bg=BG_PANEL)
            shape_row.pack(fill=tk.X, pady=(0, 8))
            for col_idx, sname in enumerate(("CUBE", "PYRAMID", "DIAMOND")):
                btn = tk.Button(
                    shape_row,
                    text=sname.title(),
                    font=("Segoe UI", 9, "bold"),
                    bg=BG_CARD,
                    fg=TEXT_MAIN,
                    activebackground=ACCENT_INDIGO,
                    activeforeground="#FFFFFF",
                    relief=tk.FLAT,
                    cursor="hand2",
                    pady=5,
                    command=lambda s=sname: self._on_set_3d_shape(s),
                )
                btn.grid(row=0, column=col_idx, sticky="ew", padx=(0 if col_idx == 0 else 4, 0))
                shape_row.columnconfigure(col_idx, weight=1)

            self._add_checkbox(
                self._tools_frame,
                "Auto-Spin When Idle",
                self._auto_spin_var,
                self._on_auto_spin_toggle,
            )
            self._make_tool_button("Reset 3D Position & Zoom", self._on_reset_3d, bg=BG_CARD)

    def _make_tool_button(self, text: str, command: Any, bg: str) -> tk.Button:
        btn = tk.Button(
            self._tools_frame,
            text=text,
            font=("Segoe UI", 9, "bold"),
            fg=TEXT_MAIN,
            bg=bg,
            activebackground=ACCENT_INDIGO,
            activeforeground="#FFFFFF",
            relief=tk.FLAT,
            cursor="hand2",
            pady=7,
            command=command,
        )
        btn.pack(fill=tk.X, pady=4)
        return btn

    def _highlight_draw_color(self, active_color: str) -> None:
        for cname, btn in self._color_buttons.items():
            if cname == active_color:
                btn.configure(relief=tk.SOLID, bd=2, text=f"✓ {cname.title()}")
            else:
                btn.configure(relief=tk.FLAT, bd=0, text=cname.title())

    def _show_standby_view(self, mode: str) -> None:
        if self._camera_running:
            return
        try:
            pil_img = _render_standby_banner(MODE_DISPLAY_NAMES[mode], MODE_GUIDES[mode])
            photo = ImageTk.PhotoImage(image=pil_img)
            self._standby_photo_ref = photo
            self._video_label.configure(image=photo, text="")
        except Exception:
            self._video_label.configure(
                image="",
                text="Camera is stopped.\n\nSelect a mode on the left and click 'Start Camera' to begin.",
            )

    def _select_mode(self, mode: str) -> None:
        if mode not in VALID_MODES:
            return
        self._active_mode = mode
        with self._session_lock:
            self._session.set_mode(mode)
            draw_color = self._session.draw_color

        for key, (card, accent_bar, lbl_t, lbl_s, inner, top_row, lbl_num) in self._mode_buttons.items():
            active = key == mode
            card_bg = BG_CARD_ACTIVE if active else BG_CARD
            border = ACCENT_CYAN if active else BORDER_SUBTLE
            card.configure(bg=card_bg, highlightbackground=border, highlightthickness=1)
            accent_bar.configure(bg=ACCENT_CYAN if active else BORDER_SUBTLE)
            inner.configure(bg=card_bg)
            top_row.configure(bg=card_bg)
            lbl_num.configure(bg=ACCENT_INDIGO if active else BG_PANEL, fg="#FFFFFF" if active else ACCENT_CYAN)
            lbl_t.configure(bg=card_bg, fg=ACCENT_CYAN if active else TEXT_MAIN)
            lbl_s.configure(bg=card_bg)

        self._stat_mode.configure(text=MODE_DISPLAY_NAMES[mode])
        self._guide_label.configure(text=MODE_GUIDES[mode])
        self._rebuild_mode_tools(mode)
        if mode == MODE_AIR_DRAW:
            self._highlight_draw_color(draw_color)
        self._show_standby_view(mode)

    def _on_mirror_toggle(self) -> None:
        with self._session_lock:
            self._session.set_mirror(self._mirror_var.get())

    def _on_landmarks_toggle(self) -> None:
        with self._session_lock:
            self._session.set_show_landmarks(self._landmarks_var.get())

    def _on_media_toggle(self) -> None:
        with self._session_lock:
            self._session.set_media_enabled(self._media_var.get())

    def _on_set_draw_color(self, color_name: str) -> None:
        with self._session_lock:
            self._session.set_draw_color(color_name)
        self._highlight_draw_color(color_name)

    def _on_clear_board(self) -> None:
        with self._session_lock:
            self._session.clear_draw_board()

    def _on_toggle_board_theme(self) -> None:
        with self._session_lock:
            self._session.toggle_draw_theme()

    def _on_save_drawing(self) -> None:
        with self._session_lock:
            saved_path = self._session.save_drawing()
        if hasattr(self, "_draw_save_note"):
            self._draw_save_note.configure(text=f"Saved: {saved_path}")

    def _on_reset_mouse(self) -> None:
        with self._session_lock:
            self._session.reset_air_mouse()

    def _on_set_3d_shape(self, shape_name: str) -> None:
        with self._session_lock:
            self._session.set_3d_shape(shape_name)

    def _on_auto_spin_toggle(self) -> None:
        with self._session_lock:
            self._session.set_3d_auto_spin(self._auto_spin_var.get())

    def _on_reset_3d(self) -> None:
        with self._session_lock:
            self._session.reset_3d_object()

    def _toggle_camera(self) -> None:
        if self._camera_running:
            self._stop_camera()
        else:
            self._start_camera()

    def _start_camera(self) -> None:
        if self._camera_running:
            return
        self._stop_event.clear()
        with self._snapshot_lock:
            self._latest_snapshot = None
            self._camera_error = None

        self._camera_running = True
        self._toggle_cam_btn.configure(text="■  Stop Camera", bg=STATUS_RED)
        self._cam_status_badge.configure(text="● CAMERA STARTING...", fg=STATUS_AMBER)

        cam_idx = int(self._camera_var.get())
        self._worker_thread = threading.Thread(
            target=self._camera_worker,
            args=(cam_idx,),
            daemon=True,
        )
        self._worker_thread.start()

    def _stop_camera(self) -> None:
        self._stop_event.set()
        if self._worker_thread is not None and self._worker_thread.is_alive():
            self._worker_thread.join(timeout=1.5)
        self._worker_thread = None
        self._camera_running = False
        self._photo_ref = None

        self._toggle_cam_btn.configure(text="▶  Start Camera", bg=ACCENT_INDIGO)
        self._cam_status_badge.configure(text="● CAMERA STOPPED", fg=TEXT_MUTED)
        self._fps_badge.configure(text="0.0 FPS")
        self._show_standby_view(self._active_mode)

    def _camera_worker(self, cam_index: int) -> None:
        cap = cv2.VideoCapture(cam_index)
        if not cap.isOpened():
            with self._snapshot_lock:
                self._camera_error = f"Could not open webcam at index {cam_index}."
            return

        cap.set(cv2.CAP_PROP_FRAME_WIDTH, FRAME_WIDTH)
        cap.set(cv2.CAP_PROP_FRAME_HEIGHT, FRAME_HEIGHT)

        try:
            with self._session_lock:
                self._session.ensure_detector()

            while not self._stop_event.is_set():
                ok, frame = cap.read()
                if not ok or frame is None:
                    with self._snapshot_lock:
                        self._camera_error = "Failed to read video frame from webcam."
                    break

                now = time.monotonic()
                with self._session_lock:
                    snapshot = self._session.process_frame(frame, now=now)

                with self._snapshot_lock:
                    self._latest_snapshot = snapshot
        except Exception as exc:
            with self._snapshot_lock:
                self._camera_error = f"Processing error: {exc}"
        finally:
            cap.release()

    def _poll_updates(self) -> None:
        if self._camera_running:
            snapshot: SessionSnapshot | None = None
            err: str | None = None
            with self._snapshot_lock:
                snapshot = self._latest_snapshot
                self._latest_snapshot = None
                err = self._camera_error
                self._camera_error = None

            if err is not None:
                self._stop_camera()
                self._video_label.configure(text=f"Camera Error:\n{err}")
            elif snapshot is not None:
                self._render_snapshot(snapshot)

        self.root.after(20, self._poll_updates)

    def _render_snapshot(self, snap: SessionSnapshot) -> None:
        self._cam_status_badge.configure(text="● CAMERA LIVE", fg=STATUS_GREEN)
        self._fps_badge.configure(text=f"{snap.fps:4.1f} FPS")

        tone_color = TONE_COLORS.get(snap.status_tone, TEXT_MAIN)
        self._stat_mode.configure(text=snap.mode_title)
        self._stat_primary.configure(text=snap.primary_metric, fg=tone_color)
        self._stat_secondary.configure(text=snap.secondary_metric)
        self._stat_tertiary.configure(text=snap.tertiary_metric)
        if snap.mode == MODE_AIR_DRAW and self._color_buttons:
            self._highlight_draw_color(snap.draw_color)

        # Fit frame inside viewport while preserving aspect ratio
        avail_w = max(320, self._video_label.winfo_width())
        avail_h = max(240, self._video_label.winfo_height())
        src_h, src_w = snap.frame_bgr.shape[:2]
        target_w, target_h = _fit_size(src_w, src_h, avail_w, avail_h)

        rgb = cv2.cvtColor(snap.frame_bgr, cv2.COLOR_BGR2RGB)
        pil_img = Image.fromarray(rgb)
        if (target_w, target_h) != (src_w, src_h):
            pil_img = pil_img.resize((target_w, target_h), Image.Resampling.BILINEAR)

        photo = ImageTk.PhotoImage(image=pil_img)
        self._photo_ref = photo
        self._video_label.configure(image=photo, text="")

    def _on_close(self) -> None:
        self._stop_camera()
        with self._session_lock:
            self._session.close()
        self.root.destroy()


def parse_args() -> argparse.Namespace:
    """Parse optional startup camera index and initial mode."""
    parser = argparse.ArgumentParser(description=APP_TITLE)
    parser.add_argument("--camera", type=int, default=CAMERA_INDEX, help="Webcam index")
    parser.add_argument(
        "--mode",
        choices=VALID_MODES,
        default=MODE_FINGER_COUNTING,
        help="Initial gesture mode",
    )
    return parser.parse_args()


def main() -> int:
    """Launch the Hand Gesture Control Studio desktop application."""
    _enable_windows_dpi_awareness()
    args = parse_args()
    root = tk.Tk()
    GestureStudioApp(root, camera_index=args.camera, initial_mode=args.mode)
    root.mainloop()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hand Gesture Control System - Apne Haath Se Computer Chalao</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div class="bg-orb bg-orb-1" aria-hidden="true"></div>
  <div class="bg-orb bg-orb-2" aria-hidden="true"></div>

  <header class="navbar">
    <div class="container nav-inner">
      <a href="#top" class="brand">
        <span class="brand-dot"></span>
        <span>Hand Gesture Control</span>
      </a>
      <nav class="nav-links" aria-label="Primary Navigation">
        <a href="#features">Features</a>
        <a href="#how-it-works">How It Works</a>
        <a href="#team">Team</a>
      </nav>
    </div>
  </header>

  <main id="top">
    <!-- Hero Section -->
    <section class="hero">
      <div class="container hero-content">
        <span class="pill-badge">Final Year Project &bull; Computer Vision &amp; HCI</span>
        <h1 class="hero-title">
          Hand Gesture Control System -
          <span class="gradient-text">Apne Haath Se Computer Chalao</span>
        </h1>
        <p class="hero-subtitle">
          Control your computer naturally using just a webcam and hand gestures &mdash; no extra
          hardware, no login, no database. Real-time AI hand tracking powered by Python, MediaPipe,
          and OpenCV.
        </p>
        <div class="hero-actions">
          <button
            type="button"
            class="btn btn-primary try-demo-btn"
            data-title="Hand Gesture Control Studio"
            data-bat="launch_desktop_app.bat"
            data-py="python app.py"
            data-controls="All 3 Modes in One Studio: Finger Counting & Media | Air Draw | Air Mouse"
          >
            Launch Desktop Studio
          </button>
          <a href="#features" class="btn btn-ghost">Explore 3 Features</a>
          <a href="#how-it-works" class="btn btn-ghost">How It Works</a>
        </div>

        <!-- Interactive Gesture Showcase Preview -->
        <div class="hero-preview" aria-label="Interactive Gesture Preview">
          <div class="preview-topbar">
            <div class="preview-dots" aria-hidden="true">
              <span></span><span></span><span></span>
            </div>
            <div class="preview-tabs" role="tablist" aria-label="Preview Modes">
              <button type="button" class="preview-tab is-active" data-preview="counting">Finger Counting</button>
              <button type="button" class="preview-tab" data-preview="draw">Air Draw</button>
              <button type="button" class="preview-tab" data-preview="mouse">Air Mouse</button>
              <button type="button" class="preview-tab" data-preview="object3d">3D Object</button>
            </div>
            <span class="preview-badge" id="previewBadge">21 LANDMARKS • LIVE</span>
          </div>
          <div class="preview-body">
            <div class="preview-hand-stage">
              <svg class="hand-svg" viewBox="0 0 220 220" fill="none" aria-hidden="true">
                <rect x="20" y="18" width="180" height="184" rx="16" stroke="rgba(56,189,248,0.28)" stroke-dasharray="5 5" />
                <!-- Hand skeleton connections -->
                <path d="M110 178 L110 138 M110 138 L78 118 L60 95 M110 138 L92 98 L88 52 M110 138 L112 92 L112 42 M110 138 L132 98 L136 52 M110 138 L150 110 L160 72" stroke="url(#handGrad)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
                <defs>
                  <linearGradient id="handGrad" x1="60" y1="42" x2="160" y2="178" gradientUnits="userSpaceOnUse">
                    <stop offset="0%" stop-color="#38bdf8" />
                    <stop offset="55%" stop-color="#6366f1" />
                    <stop offset="100%" stop-color="#a855f7" />
                  </linearGradient>
                </defs>
                <!-- Key landmark nodes -->
                <circle class="lm-node" cx="110" cy="178" r="5" />
                <circle class="lm-node" cx="110" cy="138" r="5" />
                <circle class="lm-node" cx="78" cy="118" r="4" />
                <circle class="lm-node lm-tip" cx="60" cy="95" r="5.5" />
                <circle class="lm-node" cx="92" cy="98" r="4" />
                <circle class="lm-node lm-tip" cx="88" cy="52" r="5.5" />
                <circle class="lm-node" cx="112" cy="92" r="4" />
                <circle class="lm-node lm-tip" cx="112" cy="42" r="5.5" />
                <circle class="lm-node" cx="132" cy="98" r="4" />
                <circle class="lm-node lm-tip" cx="136" cy="52" r="5.5" />
                <circle class="lm-node" cx="150" cy="110" r="4" />
                <circle class="lm-node lm-tip" cx="160" cy="72" r="5.5" />
              </svg>
            </div>
            <div class="preview-info">
              <span class="preview-kicker" id="previewKicker">MODE 01 • MEDIA &amp; COUNTING</span>
              <h3 id="previewTitle">0–10 Finger Counting &amp; OS Media Control</h3>
              <p id="previewDesc">
                Detects up to 2 hands using Euclidean joint distances &amp; interior angles, with 5-frame temporal stability filtering.
              </p>
              <div class="preview-pills" id="previewPills">
                <span>Thumbs Up → Vol+</span>
                <span>Thumbs Down → Vol-</span>
                <span>Peace → Play/Pause</span>
                <span>Fist → Mute</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3 Feature Cards -->
    <section id="features" class="section">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Live Demos</span>
          <h2>3 Interactive Gesture Features</h2>
          <p>Click <strong>Try Demo</strong> on any card to see which launcher file to run.</p>
        </div>

        <div class="cards-grid">
          <!-- Card 1: Air Draw -->
          <article class="feature-card">
            <div class="card-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                <path d="M4 20h4l10.5-10.5a2.1 2.1 0 0 0-3-3L5 17v3z" stroke-linecap="round" stroke-linejoin="round" />
                <path d="M13.5 6.5l4 4" stroke-linecap="round" />
              </svg>
            </div>
            <div class="card-number">01</div>
            <h3>Air Draw</h3>
            <p class="card-tagline">Hawa me likho</p>
            <p class="card-desc">
              Draw smooth lines in the air on a side-by-side board, switch colors with fingers, and
              clear anytime.
            </p>
            <ul class="gesture-hints">
              <li>1 Finger &rarr; Draw</li>
              <li>2: Blue &bull; 3: Red &bull; 5: Clear</li>
            </ul>
            <button
              type="button"
              class="btn btn-card try-demo-btn"
              data-title="Air Draw"
              data-bat="run_air_draw.bat"
              data-py="python air_draw.py"
              data-controls="1 Finger = DRAW | 2 = BLUE | 3 = RED | 5 = CLEAR | Fist/Thumb = STOP | Q = Quit"
            >
              Try Demo
            </button>
          </article>

          <!-- Card 2: Air Mouse -->
          <article class="feature-card">
            <div class="card-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                <path d="M5 3l14 7-6 2.5L10.5 19 5 3z" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </div>
            <div class="card-number">02</div>
            <h3>Air Mouse</h3>
            <p class="card-tagline">Haath se mouse chalao</p>
            <p class="card-desc">
              Move your computer cursor smoothly using your index finger and perform left or right
              clicks touchlessly.
            </p>
            <ul class="gesture-hints">
              <li>1 Finger &rarr; Move</li>
              <li>2: Left Click &bull; 3: Right Click</li>
            </ul>
            <button
              type="button"
              class="btn btn-card try-demo-btn"
              data-title="Air Mouse"
              data-bat="run_air_mouse.bat"
              data-py="python air_mouse.py"
              data-controls="1 Finger = MOVE | 2 Fingers = LEFT CLICK | 3 Fingers = RIGHT CLICK | 5 Fingers = PAUSE | Q = Quit"
            >
              Try Demo
            </button>
          </article>

          <!-- Card 3: Finger Counting -->
          <article class="feature-card">
            <div class="card-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                <path
                  d="M7 12V6.5a1.2 1.2 0 1 1 2.4 0V11m0-5.5V4.8a1.2 1.2 0 1 1 2.4 0V11m0-4.5a1.2 1.2 0 1 1 2.4 0V11.5m0-3.2a1.2 1.2 0 1 1 2.4 0V15a5 5 0 0 1-5 5H10a5 5 0 0 1-4.6-3.1L4.2 14a1.2 1.2 0 0 1 2.1-1.1L7 14"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </div>
            <div class="card-number">03</div>
            <h3>Finger Counting</h3>
            <p class="card-tagline">Ungliyan gino</p>
            <p class="card-desc">
              Detect up to 2 hands in real time, accurately count 0 to 10 fingers, and recognize
              basic control gestures.
            </p>
            <ul class="gesture-hints">
              <li>1&ndash;10 Fingers Count</li>
              <li>Media &amp; Gesture HUD</li>
            </ul>
            <button
              type="button"
              class="btn btn-card try-demo-btn"
              data-title="Finger Counting"
              data-bat="run_app.bat"
              data-py="python main.py"
              data-controls="Show 1 or 2 hands to count 0-10 fingers | M = Media Toggle | L = Landmarks | Q = Quit"
            >
              Try Demo
            </button>
          </article>
        </div>
      </div>
    </section>

    <!-- How It Works Section -->
    <section id="how-it-works" class="section section-alt">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Architecture</span>
          <h2>How It Works</h2>
          <p>Simple 4-step real-time computer vision pipeline running locally on CPU.</p>
        </div>

        <div class="pipeline">
          <div class="pipeline-step">
            <div class="step-badge">1</div>
            <h3>Camera</h3>
            <p>Webcam captures live video frames via OpenCV.</p>
          </div>

          <div class="pipeline-arrow" aria-hidden="true">&rarr;</div>

          <div class="pipeline-step">
            <div class="step-badge">2</div>
            <h3>MediaPipe</h3>
            <p>HandLandmarker detects 21 3D hand keypoints in real time.</p>
          </div>

          <div class="pipeline-arrow" aria-hidden="true">&rarr;</div>

          <div class="pipeline-step">
            <div class="step-badge">3</div>
            <h3>Python</h3>
            <p>NumPy &amp; gesture logic classify gestures, fingers, and motion.</p>
          </div>

          <div class="pipeline-arrow" aria-hidden="true">&rarr;</div>

          <div class="pipeline-step">
            <div class="step-badge">4</div>
            <h3>Computer</h3>
            <p>Controls screen overlays, canvas drawing, and OS mouse actions.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Team / Made By Section -->
    <section id="team" class="section">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">About</span>
          <h2>Team / Made By</h2>
          <p>Final Year Project (FYP) &mdash; Built with Python, MediaPipe, OpenCV, NumPy &amp; PyAutoGUI.</p>
        </div>

        <div class="team-grid">
          <div class="team-card">
            <div class="avatar">HG</div>
            <h3>FYP Project Team</h3>
            <p class="team-role">Computer Vision &amp; HCI Developers</p>
            <p class="team-meta">Department of Computer Science / Software Engineering</p>
          </div>

          <div class="team-card">
            <div class="avatar avatar-alt">AI</div>
            <h3>Project Supervision</h3>
            <p class="team-role">Final Year Project (FYP)</p>
            <p class="team-meta">Touchless Human-Computer Interaction System</p>
          </div>

          <div class="team-card">
            <div class="avatar avatar-tech">&lt;/&gt;</div>
            <h3>Core Tech Stack</h3>
            <p class="team-role">100% Local &amp; Offline Ready</p>
            <p class="team-meta">Python &bull; MediaPipe Tasks &bull; OpenCV &bull; PyAutoGUI</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <p>Hand Gesture Control System &bull; Apne Haath Se Computer Chalao</p>
      <p class="footer-note">FYP Demo Suite &mdash; Simple, Fast, Touchless</p>
    </div>
  </footer>

  <!-- Try Demo Modal -->
  <div id="demoModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modalTitle" hidden>
    <div class="modal-card">
      <button type="button" id="closeModalBtn" class="modal-close" aria-label="Close popup">&times;</button>
      <span class="section-tag">Launch Demo</span>
      <h3 id="modalTitle">Feature Demo</h3>
      <p class="modal-desc">
        Double-click this <strong>.bat</strong> file in your <code>FYP123</code> project folder to
        start the live webcam demo:
      </p>

      <div class="bat-box">
        <span id="modalBatName" class="bat-filename">run_air_draw.bat</span>
        <button type="button" id="copyBatBtn" class="btn btn-primary btn-sm">Copy Name</button>
      </div>

      <div class="py-box">
        <span class="py-label">Or run in terminal:</span>
        <code id="modalPyCmd">python air_draw.py</code>
      </div>

      <div class="controls-box">
        <span class="controls-label">Gesture Controls:</span>
        <p id="modalControls"></p>
      </div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

## `launch_desktop_app.bat`

```bat
@echo off
cd /d "%~dp0"
python app.py
if errorlevel 1 pause
```

## `main.py`

```python
"""Main entrypoint for the AI-Based Hand Gesture Recognition System."""

from __future__ import annotations

import argparse
import sys
import time

import cv2

from src.config import (
    CAMERA_INDEX,
    FRAME_HEIGHT,
    FRAME_WIDTH,
    MIRROR_FRAME,
)
from src.finger_counter import count_fingers
from src.gesture_recognizer import GestureRecognizer
from src.hand_detector import HandDetector
from src.media_controller import MediaController
from src.ui_overlay import draw_hand_annotations, render_hud

WINDOW_NAME = "AI-Based Hand Gesture Recognition System"


def parse_args() -> argparse.Namespace:
    """Parse command-line options for camera and media control behavior."""
    parser = argparse.ArgumentParser(description=WINDOW_NAME)
    parser.add_argument("--camera", type=int, default=CAMERA_INDEX, help="Webcam index")
    parser.add_argument("--width", type=int, default=FRAME_WIDTH, help="Capture width")
    parser.add_argument("--height", type=int, default=FRAME_HEIGHT, help="Capture height")
    parser.add_argument(
        "--no-mirror",
        action="store_true",
        help="Disable horizontal selfie mirroring",
    )
    parser.add_argument(
        "--no-media",
        action="store_true",
        help="Start with OS media control disabled",
    )
    return parser.parse_args()


def main() -> int:
    """Run real-time hand detection, finger counting, gesture recognition, and media control."""
    args = parse_args()
    mirror = MIRROR_FRAME and not args.no_mirror

    cap = cv2.VideoCapture(args.camera)
    if not cap.isOpened():
        print(f"Error: Could not open webcam at index {args.camera}.", file=sys.stderr)
        return 1

    cap.set(cv2.CAP_PROP_FRAME_WIDTH, args.width)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, args.height)

    recognizer = GestureRecognizer()
    media_controller = MediaController(enabled=not args.no_media)
    show_landmarks = True

    prev_time = time.monotonic()
    fps = 0.0
    window_initialized = False

    cv2.namedWindow(WINDOW_NAME, cv2.WINDOW_NORMAL)

    try:
        with HandDetector() as detector:
            while True:
                ok, frame = cap.read()
                if not ok or frame is None:
                    print("Warning: Failed to read frame from webcam.", file=sys.stderr)
                    break

                if mirror:
                    frame = cv2.flip(frame, 1)

                now = time.monotonic()
                dt = now - prev_time
                prev_time = now
                if dt > 0:
                    instant_fps = 1.0 / dt
                    fps = instant_fps if fps == 0.0 else (0.85 * fps + 0.15 * instant_fps)

                timestamp_ms = int(now * 1000)
                hands = detector.detect(frame, timestamp_ms)
                finger_result = count_fingers(hands)
                gesture_result = recognizer.recognize(hands, finger_result)
                media_controller.process_gesture(gesture_result.stable_gesture)

                display_frame = (
                    detector.draw_hands(frame, hands) if show_landmarks else frame.copy()
                )
                draw_hand_annotations(display_frame, hands, finger_result, gesture_result)
                render_hud(
                    display_frame,
                    fps=fps,
                    finger_result=finger_result,
                    gesture_result=gesture_result,
                    media_enabled=media_controller.enabled,
                    last_media_event=media_controller.last_event,
                    show_landmarks=show_landmarks,
                )

                cv2.imshow(WINDOW_NAME, display_frame)
                if not window_initialized:
                    cv2.resizeWindow(
                        WINDOW_NAME,
                        display_frame.shape[1],
                        display_frame.shape[0],
                    )
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 1)
                    cv2.setWindowProperty(WINDOW_NAME, cv2.WND_PROP_TOPMOST, 0)
                    window_initialized = True

                key = cv2.waitKey(1) & 0xFF
                if key in (ord("q"), 27):  # 'q' or ESC
                    break
                if cv2.getWindowProperty(WINDOW_NAME, cv2.WND_PROP_VISIBLE) < 1:
                    break
                if key == ord("m"):
                    media_controller.toggle_enabled()
                elif key == ord("l"):
                    show_landmarks = not show_landmarks
    finally:
        cap.release()
        cv2.destroyAllWindows()

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## `models/hand_landmarker.task`

*(Binary MediaPipe model file: 7,819,105 bytes — included in `FYP123_code.zip`, omitted from text view.)*

## `requirements.txt`

```text
opencv-python>=4.10.0
mediapipe>=0.10.14
numpy>=1.26.0
pillow>=10.0.0
pyautogui>=0.9.54
```

## `run_air_draw.bat`

```bat
@echo off
cd /d "%~dp0"
python air_draw.py
if errorlevel 1 pause
```

## `run_air_mouse.bat`

```bat
@echo off
cd /d "%~dp0"
python air_mouse.py
if errorlevel 1 pause
```

## `run_app.bat`

```bat
@echo off
cd /d "%~dp0"
python main.py
if errorlevel 1 pause
```

## `script.js`

```javascript
(() => {
  const modal = document.getElementById("demoModal");
  const modalTitle = document.getElementById("modalTitle");
  const modalBatName = document.getElementById("modalBatName");
  const modalPyCmd = document.getElementById("modalPyCmd");
  const modalControls = document.getElementById("modalControls");
  const closeModalBtn = document.getElementById("closeModalBtn");
  const copyBatBtn = document.getElementById("copyBatBtn");
  const demoButtons = document.querySelectorAll(".try-demo-btn");

  if (!modal || !modalTitle || !modalBatName || !modalPyCmd || !modalControls) {
    return;
  }

  let currentBat = "";

  const openModal = (btn) => {
    const title = btn.getAttribute("data-title") || "Demo";
    const bat = btn.getAttribute("data-bat") || "";
    const py = btn.getAttribute("data-py") || "";
    const controls = btn.getAttribute("data-controls") || "";

    currentBat = bat;
    modalTitle.textContent = `${title} Demo`;
    modalBatName.textContent = bat;
    modalPyCmd.textContent = py;
    modalControls.textContent = controls;
    if (copyBatBtn) {
      copyBatBtn.textContent = "Copy Name";
    }
    modal.hidden = false;
  };

  const closeModal = () => {
    modal.hidden = true;
  };

  demoButtons.forEach((btn) => {
    btn.addEventListener("click", () => openModal(btn));
  });

  if (closeModalBtn) {
    closeModalBtn.addEventListener("click", closeModal);
  }

  modal.addEventListener("click", (event) => {
    if (event.target === modal) {
      closeModal();
    }
  });

  document.addEventListener("keydown", (event) => {
    if (event.key === "Escape" && !modal.hidden) {
      closeModal();
    }
  });

  if (copyBatBtn) {
    copyBatBtn.addEventListener("click", async () => {
      if (!currentBat) {
        return;
      }
      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          await navigator.clipboard.writeText(currentBat);
        } else {
          const temp = document.createElement("textarea");
          temp.value = currentBat;
          temp.setAttribute("readonly", "");
          temp.style.position = "absolute";
          temp.style.left = "-9999px";
          document.body.appendChild(temp);
          temp.select();
          document.execCommand("copy");
          document.body.removeChild(temp);
        }
        copyBatBtn.textContent = "Copied!";
        setTimeout(() => {
          copyBatBtn.textContent = "Copy Name";
        }, 1600);
      } catch {
        copyBatBtn.textContent = currentBat;
      }
    });
  }

  // Interactive Hero Preview Tabs
  const previewData = {
    counting: {
      kicker: "MODE 01 • MEDIA & COUNTING",
      title: "0–10 Finger Counting & OS Media Control",
      desc: "Detects up to 2 hands using Euclidean joint distances & interior angles, with 5-frame temporal stability filtering.",
      badge: "21 LANDMARKS • LIVE",
      pills: ["Thumbs Up → Vol+", "Thumbs Down → Vol-", "Peace → Play/Pause", "Fist → Mute"],
    },
    draw: {
      kicker: "MODE 02 • AIR DRAW",
      title: "Touchless Air Canvas with Quadratic Bezier Curves",
      desc: "Adaptive EMA smoothing removes hand jitter while Quadratic Bezier interpolation draws crisp strokes in real time.",
      badge: "WHITE • BLUE • RED",
      pills: ["1 Finger → Draw", "2 Fingers → Blue", "3 Fingers → Red", "5 Fingers → Clear"],
    },
    mouse: {
      kicker: "MODE 03 • AIR MOUSE",
      title: "Touchless Cursor Control & Debounced Clicks",
      desc: "Maps an active touchpad zone to your screen with a 3px anti-jitter deadzone and multi-frame click debouncing.",
      badge: "OS CURSOR • READY",
      pills: ["1 Finger → Move", "2 Fingers → Left Click", "3 Fingers → Right Click", "5 Fingers → Pause"],
    },
    object3d: {
      kicker: "MODE 04 • AR 3D HOLOGRAM",
      title: "3D Object Control (Rotate, Pinch-Zoom & Pan)",
      desc: "Uses 3D rotation matrices and perspective projection to control an AR Cube, Pyramid, or Diamond directly over your webcam.",
      badge: "3D PROJECTION • LIVE",
      pills: ["1 Finger → Rotate", "Thumb+Index → Zoom", "2 Fingers → Move", "3 Fingers → Next Shape"],
    },
  };

  const tabs = document.querySelectorAll(".preview-tab");
  const pKicker = document.getElementById("previewKicker");
  const pTitle = document.getElementById("previewTitle");
  const pDesc = document.getElementById("previewDesc");
  const pBadge = document.getElementById("previewBadge");
  const pPills = document.getElementById("previewPills");

  tabs.forEach((tab) => {
    tab.addEventListener("click", () => {
      const key = tab.getAttribute("data-preview");
      const info = key ? previewData[key] : null;
      if (!info || !pKicker || !pTitle || !pDesc || !pBadge || !pPills) {
        return;
      }
      tabs.forEach((t) => t.classList.remove("is-active"));
      tab.classList.add("is-active");
      pKicker.textContent = info.kicker;
      pTitle.textContent = info.title;
      pDesc.textContent = info.desc;
      pBadge.textContent = info.badge;
      pPills.innerHTML = "";
      info.pills.forEach((text) => {
        const span = document.createElement("span");
        span.textContent = text;
        pPills.appendChild(span);
      });
    });
  });

  // Subtle Scroll Reveal
  const revealTargets = document.querySelectorAll(".feature-card, .pipeline-step, .team-card");
  if ("IntersectionObserver" in window && revealTargets.length > 0) {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.12 }
    );
    revealTargets.forEach((el) => {
      el.classList.add("reveal-item");
      observer.observe(el);
    });
  }
})();
```

## `src/__init__.py`

```python
"""AI-Based Hand Gesture Recognition System package."""
```

## `src/air_draw_engine.py`

```python
"""Air Draw state machine, smooth curve drawing, color selection, and canvas engine."""

from __future__ import annotations

from dataclasses import dataclass

import cv2
import numpy as np

from src.config import INDEX_TIP
from src.finger_counter import count_hand_fingers
from src.hand_detector import DetectedHand

MODE_DRAW = "DRAW"
MODE_CLEAR = "CLEAR"
MODE_STOP = "STOP"

COLOR_OPTIONS_BGR: dict[str, tuple[int, int, int]] = {
    "WHITE": (245, 245, 245),
    "BLUE": (255, 140, 40),
    "RED": (60, 60, 255),
}


@dataclass(frozen=True)
class AirDrawState:
    """Per-frame state produced by AirDrawEngine."""

    mode: str  # "DRAW", "CLEAR", or "STOP"
    color_name: str  # "WHITE", "BLUE", or "RED"
    color_bgr: tuple[int, int, int]
    hand_detected: bool
    cursor_norm: tuple[float, float] | None
    cursor_board: tuple[int, int] | None
    cursor_cam: tuple[int, int] | None
    just_cleared: bool


def classify_air_draw_action(
    fingers_up: tuple[bool, bool, bool, bool, bool],
) -> tuple[str, str | None]:
    """Map 5-finger state (Thumb, Index, Middle, Ring, Pinky) to (mode, color_name).

    - Index up (thumb folded or relaxed): DRAW
    - All 5 fingers open: CLEAR
    - 2 fingers up (Index + Middle): STOP + switch color to BLUE
    - 3 fingers up (Index + Middle + Ring, or Thumb + Index + Middle): STOP + switch color to RED
    - Fist / Thumb up / other poses: STOP
    """
    if fingers_up == (True, True, True, True, True):
        return MODE_CLEAR, None
    if fingers_up in (
        (False, True, False, False, False),
        (True, True, False, False, False),
    ):
        return MODE_DRAW, None
    if fingers_up == (False, True, True, False, False):
        return MODE_STOP, "BLUE"
    if fingers_up in (
        (False, True, True, True, False),
        (True, True, True, False, False),
    ):
        return MODE_STOP, "RED"
    return MODE_STOP, None


def classify_air_draw_mode(
    fingers_up: tuple[bool, bool, bool, bool, bool],
) -> str:
    """Return the Air Draw mode ('DRAW', 'CLEAR', or 'STOP') for a 5-finger pose."""
    mode, _ = classify_air_draw_action(fingers_up)
    return mode


class AirDrawEngine:
    """Manages Air Draw gesture modes, smooth fingertip curves, colors, and canvas."""

    def __init__(
        self,
        board_width: int = 640,
        board_height: int = 480,
        min_alpha: float = 0.28,
        max_alpha: float = 0.62,
        clear_hold_frames: int = 4,
        color_hold_frames: int = 2,
        clear_cooldown_sec: float = 0.85,
        brush_thickness: int = 12,
        min_point_distance_px: float = 2.0,
        blackboard: bool = True,
    ) -> None:
        self.board_width = board_width
        self.board_height = board_height
        self._min_alpha = min_alpha
        self._max_alpha = max_alpha
        self._clear_hold_frames = max(1, clear_hold_frames)
        self._color_hold_frames = max(1, color_hold_frames)
        self._clear_cooldown_sec = clear_cooldown_sec
        self._brush_thickness = brush_thickness
        self._min_point_distance_px = min_point_distance_px
        self.blackboard = blackboard

        self._color_name = "WHITE" if blackboard else "BLUE"
        self._canvas = self._new_canvas()
        self._prev_board_pt: tuple[int, int] | None = None
        self._prev_mid_pt: tuple[float, float] | None = None
        self._smoothed_norm: tuple[float, float] | None = None
        self._clear_streak = 0
        self._clear_cooldown_until = -1.0
        self._color_candidate: str | None = None
        self._color_streak = 0

    def _new_canvas(self) -> np.ndarray:
        bg = (18, 22, 28) if self.blackboard else (248, 250, 252)
        canvas = np.empty((self.board_height, self.board_width, 3), dtype=np.uint8)
        canvas[:] = bg
        return canvas

    @property
    def color_name(self) -> str:
        """Currently selected brush color name."""
        return self._color_name

    @property
    def ink_color(self) -> tuple[int, int, int]:
        """Current BGR brush color."""
        if self._color_name == "WHITE" and not self.blackboard:
            return (25, 30, 38)
        return COLOR_OPTIONS_BGR[self._color_name]

    @property
    def canvas(self) -> np.ndarray:
        """Persistent drawing canvas (BGR)."""
        return self._canvas

    def set_color(self, color_name: str) -> None:
        """Explicitly set the active brush color ('WHITE', 'BLUE', or 'RED')."""
        if color_name in COLOR_OPTIONS_BGR:
            self._color_name = color_name

    def clear_board(self) -> None:
        """Reset the drawing canvas and lift the pen."""
        self._canvas = self._new_canvas()
        self._reset_stroke()

    def toggle_board_theme(self) -> None:
        """Switch between blackboard and whiteboard while clearing cleanly."""
        self.blackboard = not self.blackboard
        if self._color_name == "WHITE" and not self.blackboard:
            self._color_name = "BLUE"
        self.clear_board()

    def _reset_stroke(self) -> None:
        self._prev_board_pt = None
        self._prev_mid_pt = None

    def _draw_smooth_segment(self, board_pt: tuple[int, int]) -> None:
        """Draw a smooth quadratic Bezier curve segment onto the canvas."""
        if self._prev_board_pt is None:
            cv2.circle(
                self._canvas,
                board_pt,
                max(3, self._brush_thickness // 2),
                self.ink_color,
                -1,
                cv2.LINE_AA,
            )
            self._prev_board_pt = board_pt
            self._prev_mid_pt = (float(board_pt[0]), float(board_pt[1]))
            return

        dx = board_pt[0] - self._prev_board_pt[0]
        dy = board_pt[1] - self._prev_board_pt[1]
        if (dx * dx + dy * dy) ** 0.5 < self._min_point_distance_px:
            return

        p0 = self._prev_mid_pt or (float(self._prev_board_pt[0]), float(self._prev_board_pt[1]))
        p1 = (float(self._prev_board_pt[0]), float(self._prev_board_pt[1]))
        p2 = ((p1[0] + board_pt[0]) * 0.5, (p1[1] + board_pt[1]) * 0.5)

        t = np.linspace(0.0, 1.0, 10, dtype=np.float32)[:, None]
        pts = ((1.0 - t) ** 2) * np.array(p0) + 2.0 * (1.0 - t) * t * np.array(p1) + (t ** 2) * np.array(p2)
        poly = np.round(pts).astype(np.int32).reshape(-1, 1, 2)
        cv2.polylines(
            self._canvas,
            [poly],
            isClosed=False,
            color=self.ink_color,
            thickness=self._brush_thickness,
            lineType=cv2.LINE_AA,
        )

        self._prev_board_pt = board_pt
        self._prev_mid_pt = p2

    def update(
        self,
        hands: list[DetectedHand],
        timestamp_sec: float,
        cam_shape: tuple[int, int] | None = None,
    ) -> AirDrawState:
        """Update drawing mode, active color, and canvas from the detected hand."""
        if not hands:
            self._reset_stroke()
            self._smoothed_norm = None
            self._clear_streak = 0
            self._color_candidate = None
            self._color_streak = 0
            return AirDrawState(
                mode=MODE_STOP,
                color_name=self._color_name,
                color_bgr=self.ink_color,
                hand_detected=False,
                cursor_norm=None,
                cursor_board=None,
                cursor_cam=None,
                just_cleared=False,
            )

        primary_hand = max(hands, key=lambda h: h.score)
        fingers_up = count_hand_fingers(primary_hand.pixel_landmarks)
        raw_mode, color_request = classify_air_draw_action(fingers_up)

        tip_norm_x = float(np.clip(primary_hand.landmarks[INDEX_TIP, 0], 0.0, 1.0))
        tip_norm_y = float(np.clip(primary_hand.landmarks[INDEX_TIP, 1], 0.0, 1.0))

        if self._smoothed_norm is None:
            sx, sy = tip_norm_x, tip_norm_y
        else:
            dist = float(np.hypot(tip_norm_x - self._smoothed_norm[0], tip_norm_y - self._smoothed_norm[1]))
            alpha = float(np.clip(self._min_alpha + dist * 4.5, self._min_alpha, self._max_alpha))
            sx = alpha * tip_norm_x + (1.0 - alpha) * self._smoothed_norm[0]
            sy = alpha * tip_norm_y + (1.0 - alpha) * self._smoothed_norm[1]
        self._smoothed_norm = (sx, sy)

        bx = int(np.clip(round(sx * (self.board_width - 1)), 0, self.board_width - 1))
        by = int(np.clip(round(sy * (self.board_height - 1)), 0, self.board_height - 1))
        board_pt = (bx, by)

        if cam_shape is not None:
            ch, cw = cam_shape
            cx = int(np.clip(round(sx * max(0, cw - 1)), 0, max(0, cw - 1)))
            cy = int(np.clip(round(sy * max(0, ch - 1)), 0, max(0, ch - 1)))
            cam_pt = (cx, cy)
        else:
            cam_pt = (
                int(primary_hand.pixel_landmarks[INDEX_TIP, 0]),
                int(primary_hand.pixel_landmarks[INDEX_TIP, 1]),
            )

        # Handle 2-finger (BLUE) / 3-finger (RED) color switching with short hold filter.
        if color_request is not None:
            if color_request == self._color_candidate:
                self._color_streak += 1
            else:
                self._color_candidate = color_request
                self._color_streak = 1
            if self._color_streak >= self._color_hold_frames:
                self._color_name = color_request
        else:
            self._color_candidate = None
            self._color_streak = 0

        just_cleared = False
        if raw_mode == MODE_CLEAR:
            self._reset_stroke()
            self._clear_streak += 1
            mode = MODE_CLEAR
            if (
                self._clear_streak >= self._clear_hold_frames
                and timestamp_sec >= self._clear_cooldown_until
            ):
                self.clear_board()
                self._clear_cooldown_until = timestamp_sec + self._clear_cooldown_sec
                just_cleared = True
        elif raw_mode == MODE_DRAW:
            self._clear_streak = 0
            mode = MODE_DRAW
            self._draw_smooth_segment(board_pt)
        else:
            self._clear_streak = 0
            self._reset_stroke()
            mode = MODE_STOP

        return AirDrawState(
            mode=mode,
            color_name=self._color_name,
            color_bgr=self.ink_color,
            hand_detected=True,
            cursor_norm=(sx, sy),
            cursor_board=board_pt,
            cursor_cam=cam_pt,
            just_cleared=just_cleared,
        )
```

## `src/air_mouse_engine.py`

```python
"""Air Mouse gesture mapping, adaptive cursor smoothing, and click debouncing."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Protocol

import numpy as np

from src.config import INDEX_TIP
from src.finger_counter import count_hand_fingers
from src.hand_detector import DetectedHand

MODE_MOVE = "MOVE"
MODE_CLICK = "CLICK"
MODE_RIGHT_CLICK = "RIGHT CLICK"
MODE_PAUSE = "PAUSE"


class MouseBackend(Protocol):
    """Abstraction over OS mouse control for production PyAutoGUI and test doubles."""

    def screen_size(self) -> tuple[int, int]:
        ...

    def move_to(self, x: int, y: int) -> None:
        ...

    def left_click(self) -> None:
        ...

    def right_click(self) -> None:
        ...


class PyAutoGuiMouseBackend:
    """PyAutoGUI-backed OS mouse controller."""

    def __init__(self) -> None:
        import pyautogui

        pyautogui.PAUSE = 0
        pyautogui.FAILSAFE = True
        self._pyautogui = pyautogui

    def screen_size(self) -> tuple[int, int]:
        size = self._pyautogui.size()
        return int(size[0]), int(size[1])

    def move_to(self, x: int, y: int) -> None:
        try:
            self._pyautogui.moveTo(x, y, _pause=False)
        except self._pyautogui.FailSafeException:
            pass

    def left_click(self) -> None:
        try:
            self._pyautogui.click(_pause=False)
        except self._pyautogui.FailSafeException:
            pass

    def right_click(self) -> None:
        try:
            self._pyautogui.rightClick(_pause=False)
        except self._pyautogui.FailSafeException:
            pass


@dataclass(frozen=True)
class AirMouseState:
    """Per-frame state produced by AirMouseEngine."""

    mode: str  # "MOVE", "CLICK", "RIGHT CLICK", or "PAUSE"
    hand_detected: bool
    pointer_norm: tuple[float, float] | None
    screen_pos: tuple[int, int] | None
    action_fired: str | None  # "LEFT_CLICK" or "RIGHT_CLICK" on the frame it fires


def classify_air_mouse_mode(
    fingers_up: tuple[bool, bool, bool, bool, bool],
) -> str:
    """Map 5-finger boolean state (Thumb, Index, Middle, Ring, Pinky) to Air Mouse mode.

    - Only Index up (thumb folded or relaxed): MOVE
    - Index + Middle: CLICK (left click)
    - Index + Middle + Ring (or Thumb + Index + Middle): RIGHT CLICK
    - All 5 fingers open / Fist / other poses: PAUSE
    """
    if fingers_up == (True, True, True, True, True):
        return MODE_PAUSE
    if fingers_up in (
        (False, True, False, False, False),
        (True, True, False, False, False),
    ):
        return MODE_MOVE
    if fingers_up == (False, True, True, False, False):
        return MODE_CLICK
    if fingers_up in (
        (False, True, True, True, False),
        (True, True, True, False, False),
    ):
        return MODE_RIGHT_CLICK
    return MODE_PAUSE


class AirMouseEngine:
    """Converts hand landmarks into smooth cursor motion and debounced clicks."""

    def __init__(
        self,
        mouse: MouseBackend | None = None,
        active_margin: tuple[float, float, float, float] = (0.14, 0.14, 0.86, 0.82),
        min_alpha: float = 0.18,
        max_alpha: float = 0.56,
        deadzone_px: float = 3.0,
        click_hold_frames: int = 3,
        click_cooldown_sec: float = 0.55,
    ) -> None:
        self._mouse: MouseBackend = mouse if mouse is not None else PyAutoGuiMouseBackend()
        self._screen_w, self._screen_h = self._mouse.screen_size()
        self.active_margin = active_margin  # (x_min, y_min, x_max, y_max) in normalized coords
        self._min_alpha = min_alpha
        self._max_alpha = max_alpha
        self._deadzone_px = deadzone_px
        self._click_hold_frames = max(1, click_hold_frames)
        self._click_cooldown_sec = click_cooldown_sec

        self._smoothed_norm: tuple[float, float] | None = None
        self._last_screen_pos: tuple[int, int] | None = None

        self._click_candidate: str | None = None
        self._click_streak = 0
        self._click_latched = False
        self._click_cooldown_until = -1.0

    def reset_tracking(self) -> None:
        """Reset smoothing and click state when hand leaves view."""
        self._smoothed_norm = None
        self._click_candidate = None
        self._click_streak = 0
        self._click_latched = False

    def _map_to_screen(self, norm_x: float, norm_y: float) -> tuple[int, int]:
        x_min, y_min, x_max, y_max = self.active_margin
        ux = float(np.clip((norm_x - x_min) / max(1e-6, x_max - x_min), 0.0, 1.0))
        uy = float(np.clip((norm_y - y_min) / max(1e-6, y_max - y_min), 0.0, 1.0))

        # Keep 2px inside screen corners to avoid unintended PyAutoGUI corner failsafe.
        max_x = max(2, self._screen_w - 3)
        max_y = max(2, self._screen_h - 3)
        sx = int(np.clip(round(ux * max_x), 2, max_x))
        sy = int(np.clip(round(uy * max_y), 2, max_y))
        return sx, sy

    def update(
        self,
        hands: list[DetectedHand],
        timestamp_sec: float,
    ) -> AirMouseState:
        """Process detected hand landmarks and perform smooth cursor / click actions."""
        if not hands:
            self.reset_tracking()
            return AirMouseState(
                mode=MODE_PAUSE,
                hand_detected=False,
                pointer_norm=None,
                screen_pos=self._last_screen_pos,
                action_fired=None,
            )

        primary_hand = max(hands, key=lambda h: h.score)
        fingers_up = count_hand_fingers(primary_hand.pixel_landmarks)
        mode = classify_air_mouse_mode(fingers_up)

        raw_x = float(np.clip(primary_hand.landmarks[INDEX_TIP, 0], 0.0, 1.0))
        raw_y = float(np.clip(primary_hand.landmarks[INDEX_TIP, 1], 0.0, 1.0))

        if mode == MODE_MOVE:
            # Reset click latch whenever returning to MOVE so next click pose can fire.
            self._click_candidate = None
            self._click_streak = 0
            self._click_latched = False

            if self._smoothed_norm is None:
                sx, sy = raw_x, raw_y
            else:
                dist = float(np.hypot(raw_x - self._smoothed_norm[0], raw_y - self._smoothed_norm[1]))
                alpha = float(np.clip(self._min_alpha + dist * 4.5, self._min_alpha, self._max_alpha))
                sx = alpha * raw_x + (1.0 - alpha) * self._smoothed_norm[0]
                sy = alpha * raw_y + (1.0 - alpha) * self._smoothed_norm[1]
            self._smoothed_norm = (sx, sy)

            target_x, target_y = self._map_to_screen(sx, sy)
            if self._last_screen_pos is None:
                self._last_screen_pos = (target_x, target_y)
                self._mouse.move_to(target_x, target_y)
            else:
                dx = target_x - self._last_screen_pos[0]
                dy = target_y - self._last_screen_pos[1]
                if (dx * dx + dy * dy) ** 0.5 >= self._deadzone_px:
                    self._last_screen_pos = (target_x, target_y)
                    self._mouse.move_to(target_x, target_y)

            return AirMouseState(
                mode=MODE_MOVE,
                hand_detected=True,
                pointer_norm=(sx, sy),
                screen_pos=self._last_screen_pos,
                action_fired=None,
            )

        if mode in (MODE_CLICK, MODE_RIGHT_CLICK):
            if mode == self._click_candidate:
                self._click_streak += 1
            else:
                self._click_candidate = mode
                self._click_streak = 1
                self._click_latched = False

            action_fired: str | None = None
            if (
                not self._click_latched
                and self._click_streak >= self._click_hold_frames
                and timestamp_sec >= self._click_cooldown_until
            ):
                if mode == MODE_CLICK:
                    self._mouse.left_click()
                    action_fired = "LEFT_CLICK"
                else:
                    self._mouse.right_click()
                    action_fired = "RIGHT_CLICK"
                self._click_latched = True
                self._click_cooldown_until = timestamp_sec + self._click_cooldown_sec

            return AirMouseState(
                mode=mode,
                hand_detected=True,
                pointer_norm=(raw_x, raw_y),
                screen_pos=self._last_screen_pos,
                action_fired=action_fired,
            )

        # PAUSE mode: reset smoothing anchor and click latch so resuming MOVE doesn't jump.
        self._smoothed_norm = None
        self._click_candidate = None
        self._click_streak = 0
        self._click_latched = False
        return AirMouseState(
            mode=MODE_PAUSE,
            hand_detected=True,
            pointer_norm=(raw_x, raw_y),
            screen_pos=self._last_screen_pos,
            action_fired=None,
        )
```

## `src/config.py`

```python
"""Configuration constants for the AI-Based Hand Gesture Recognition System."""

from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
MODELS_DIR = BASE_DIR / "models"
MODEL_PATH = MODELS_DIR / "hand_landmarker.task"
MODEL_URL = (
    "https://storage.googleapis.com/mediapipe-models/"
    "hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task"
)

# Camera configuration
CAMERA_INDEX = 0
FRAME_WIDTH = 1280
FRAME_HEIGHT = 720
MIRROR_FRAME = True

# MediaPipe Tasks HandLandmarker configuration
MAX_NUM_HANDS = 2
MIN_HAND_DETECTION_CONFIDENCE = 0.6
MIN_HAND_PRESENCE_CONFIDENCE = 0.6
MIN_TRACKING_CONFIDENCE = 0.5

# MediaPipe 21 hand landmark indices
WRIST = 0
THUMB_CMC = 1
THUMB_MCP = 2
THUMB_IP = 3
THUMB_TIP = 4
INDEX_MCP = 5
INDEX_PIP = 6
INDEX_DIP = 7
INDEX_TIP = 8
MIDDLE_MCP = 9
MIDDLE_PIP = 10
MIDDLE_DIP = 11
MIDDLE_TIP = 12
RING_MCP = 13
RING_PIP = 14
RING_DIP = 15
RING_TIP = 16
PINKY_MCP = 17
PINKY_PIP = 18
PINKY_DIP = 19
PINKY_TIP = 20

FINGER_NAMES = ("Thumb", "Index", "Middle", "Ring", "Pinky")

# Gesture recognition & media control timing
GESTURE_STABILITY_FRAMES = 5
VOLUME_COOLDOWN_SEC = 0.25
TOGGLE_COOLDOWN_SEC = 1.2

# Mapping from recognized gesture labels to media control actions
GESTURE_MEDIA_ACTIONS = {
    "THUMBS_UP": "VOLUME_UP",
    "THUMBS_DOWN": "VOLUME_DOWN",
    "PEACE": "PLAY_PAUSE",
    "FIST": "MUTE",
}
```

## `src/desktop_session.py`

```python
"""Unified frame-processing session supporting all FYP gesture modes."""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
import time
from typing import Any

import cv2
import numpy as np

from air_draw import render_air_draw_frame
from air_mouse import render_air_mouse_frame
from src.air_draw_engine import MODE_STOP as DRAW_MODE_STOP
from src.air_draw_engine import AirDrawEngine
from src.air_mouse_engine import MODE_PAUSE as MOUSE_MODE_PAUSE
from src.air_mouse_engine import AirMouseEngine, MouseBackend
from src.finger_counter import count_fingers
from src.gesture_recognizer import GestureRecognizer
from src.hand_detector import DetectedHand, HandDetector
from src.media_controller import MediaController
from src.object_3d_engine import (
    MODE_LOCK as OBJECT_3D_LOCK,
    Object3DEngine,
    render_3d_object_frame,
)
from src.ui_overlay import draw_hand_annotations

MODE_FINGER_COUNTING = "finger_counting"
MODE_AIR_DRAW = "air_draw"
MODE_AIR_MOUSE = "air_mouse"
MODE_3D_OBJECT = "object_3d"

VALID_MODES = (MODE_FINGER_COUNTING, MODE_AIR_DRAW, MODE_AIR_MOUSE, MODE_3D_OBJECT)

MODE_DISPLAY_NAMES = {
    MODE_FINGER_COUNTING: "Finger Counting & Media",
    MODE_AIR_DRAW: "Air Draw",
    MODE_AIR_MOUSE: "Air Mouse",
    MODE_3D_OBJECT: "3D Object Control",
}

MODE_GUIDES = {
    MODE_FINGER_COUNTING: (
        "Show 1-2 hands (0-10 fingers)  |  Thumbs Up: Vol+  |  "
        "Thumbs Down: Vol-  |  Peace: Play/Pause  |  Fist: Mute"
    ),
    MODE_AIR_DRAW: (
        "1 Finger: Draw  |  2 Fingers: Blue  |  3 Fingers: Red  |  "
        "5 Fingers: Clear Board  |  Fist / Thumb: Stop"
    ),
    MODE_AIR_MOUSE: (
        "1 Finger: Move Cursor  |  2 Fingers: Left Click  |  "
        "3 Fingers: Right Click  |  5 Fingers: Pause"
    ),
    MODE_3D_OBJECT: (
        "1 Finger: Rotate  |  Thumb+Index: Zoom  |  2 Fingers: Move  |  "
        "3 Fingers: Next Shape  |  5 Fingers: Reset  |  Fist: Lock"
    ),
}


@dataclass(frozen=True)
class SessionSnapshot:
    """Processed frame and telemetry snapshot for UI rendering."""

    frame_bgr: np.ndarray
    mode: str
    mode_title: str
    primary_metric: str
    secondary_metric: str
    tertiary_metric: str
    hands_detected: int
    fps: float
    status_tone: str  # "green", "blue", "amber", "red", "neutral"
    draw_color: str
    draw_blackboard: bool
    media_enabled: bool


class DesktopSession:
    """Orchestrates Finger Counting, Air Draw, and Air Mouse over a shared hand detector."""

    def __init__(
        self,
        initial_mode: str = MODE_FINGER_COUNTING,
        mirror: bool = True,
        show_landmarks: bool = True,
        media_enabled: bool = True,
        mouse_backend: MouseBackend | None = None,
        detector: Any | None = None,
    ) -> None:
        if initial_mode not in VALID_MODES:
            raise ValueError(f"Unsupported mode: {initial_mode}")

        self.mode = initial_mode
        self.mirror = mirror
        self.show_landmarks = show_landmarks

        self._owns_detector = detector is None
        self._detector = detector
        self._recognizer = GestureRecognizer()
        self._media_controller = MediaController(enabled=media_enabled)
        self._air_draw = AirDrawEngine(board_width=640, board_height=480, blackboard=True)
        self._air_mouse = AirMouseEngine(mouse=mouse_backend)
        self._object_3d = Object3DEngine()

        self._prev_time: float | None = None
        self._fps: float = 0.0
        self._mouse_flash_text: str | None = None
        self._mouse_flash_until: float = 0.0

    def ensure_detector(self) -> Any:
        """Lazily initialize the shared MediaPipe HandDetector."""
        if self._detector is None:
            self._detector = HandDetector(num_hands=2)
        return self._detector

    def close(self) -> None:
        """Release detector resources if owned by this session."""
        if self._owns_detector and self._detector is not None:
            self._detector.close()
            self._detector = None

    def set_mode(self, mode: str) -> None:
        """Switch active application mode and reset transient gesture state."""
        if mode not in VALID_MODES:
            raise ValueError(f"Unsupported mode: {mode}")
        if mode == self.mode:
            return
        self.mode = mode
        self._recognizer.reset()
        self._air_mouse.reset_tracking()
        self._mouse_flash_text = None

    def set_mirror(self, enabled: bool) -> None:
        """Enable or disable horizontal frame mirroring."""
        self.mirror = bool(enabled)

    def set_show_landmarks(self, enabled: bool) -> None:
        """Enable or disable hand skeleton landmark rendering."""
        self.show_landmarks = bool(enabled)

    def set_media_enabled(self, enabled: bool) -> None:
        """Enable or disable OS media key control in Finger Counting mode."""
        if self._media_controller.enabled != bool(enabled):
            self._media_controller.toggle_enabled()

    @property
    def media_enabled(self) -> bool:
        """Whether OS media control is currently active."""
        return self._media_controller.enabled

    @property
    def draw_color(self) -> str:
        """Current Air Draw brush color name."""
        return self._air_draw.color_name

    @property
    def draw_blackboard(self) -> bool:
        """Whether Air Draw is using blackboard theme."""
        return self._air_draw.blackboard

    def set_draw_color(self, color_name: str) -> None:
        """Explicitly set Air Draw brush color."""
        self._air_draw.set_color(color_name)

    def clear_draw_board(self) -> None:
        """Clear the Air Draw canvas."""
        self._air_draw.clear_board()

    def toggle_draw_theme(self) -> bool:
        """Toggle Air Draw blackboard/whiteboard theme and return new blackboard flag."""
        self._air_draw.toggle_board_theme()
        return self._air_draw.blackboard

    def reset_air_mouse(self) -> None:
        """Reset Air Mouse smoothing and click latch state."""
        self._air_mouse.reset_tracking()
        self._mouse_flash_text = None

    def set_3d_shape(self, shape_name: str) -> None:
        """Select active 3D hologram shape ('CUBE', 'PYRAMID', or 'DIAMOND')."""
        self._object_3d.set_shape(shape_name)

    def reset_3d_object(self) -> None:
        """Reset 3D object orientation, scale, and center."""
        self._object_3d.reset_transform()

    def set_3d_auto_spin(self, enabled: bool) -> None:
        """Enable or disable idle auto-spin for 3D Object Control mode."""
        self._object_3d.auto_spin = bool(enabled)

    def save_drawing(self, output_dir: Path | str = "drawings") -> Path:
        """Save the current Air Draw canvas to a timestamped PNG file."""
        target_dir = Path(output_dir)
        target_dir.mkdir(parents=True, exist_ok=True)
        filename = f"air_draw_{time.strftime('%Y%m%d_%H%M%S')}.png"
        out_path = target_dir / filename
        cv2.imwrite(str(out_path), self._air_draw.canvas)
        return out_path

    def _update_fps(self, now: float) -> float:
        if self._prev_time is not None:
            dt = now - self._prev_time
            if dt > 0:
                instant_fps = 1.0 / dt
                self._fps = instant_fps if self._fps == 0.0 else (0.85 * self._fps + 0.15 * instant_fps)
        self._prev_time = now
        return self._fps

    def _draw_landmarks_if_enabled(
        self,
        frame_bgr: np.ndarray,
        hands: list[DetectedHand],
    ) -> np.ndarray:
        if not self.show_landmarks or not hands:
            return frame_bgr.copy()
        detector = self.ensure_detector()
        return detector.draw_hands(frame_bgr, hands)

    def process_frame(
        self,
        frame_bgr: np.ndarray,
        now: float | None = None,
    ) -> SessionSnapshot:
        """Process one webcam BGR frame according to the currently selected mode."""
        timestamp = time.monotonic() if now is None else now
        fps = self._update_fps(timestamp)

        working_frame = cv2.flip(frame_bgr, 1) if self.mirror else frame_bgr
        detector = self.ensure_detector()
        hands: list[DetectedHand] = detector.detect(working_frame, int(timestamp * 1000))

        if self.mode == MODE_AIR_DRAW:
            single_hand = hands[:1]
            state = self._air_draw.update(single_hand, timestamp, working_frame.shape[:2])
            annotated = self._draw_landmarks_if_enabled(working_frame, single_hand)
            rendered = render_air_draw_frame(annotated, self._air_draw, state, fps)

            tone_map = {"DRAW": "green", "CLEAR": "amber", DRAW_MODE_STOP: "red"}
            return SessionSnapshot(
                frame_bgr=rendered,
                mode=self.mode,
                mode_title=MODE_DISPLAY_NAMES[self.mode],
                primary_metric=f"Mode: {state.mode}",
                secondary_metric=f"Brush: {state.color_name}",
                tertiary_metric="Board: Blackboard" if self._air_draw.blackboard else "Board: Whiteboard",
                hands_detected=len(single_hand),
                fps=fps,
                status_tone=tone_map.get(state.mode, "neutral"),
                draw_color=self._air_draw.color_name,
                draw_blackboard=self._air_draw.blackboard,
                media_enabled=self._media_controller.enabled,
            )

        if self.mode == MODE_AIR_MOUSE:
            single_hand = hands[:1]
            state = self._air_mouse.update(single_hand, timestamp)
            if state.action_fired == "LEFT_CLICK":
                self._mouse_flash_text = "LEFT CLICKED!"
                self._mouse_flash_until = timestamp + 0.55
            elif state.action_fired == "RIGHT_CLICK":
                self._mouse_flash_text = "RIGHT CLICKED!"
                self._mouse_flash_until = timestamp + 0.55
            elif timestamp > self._mouse_flash_until:
                self._mouse_flash_text = None

            annotated = self._draw_landmarks_if_enabled(working_frame, single_hand)
            rendered = render_air_mouse_frame(
                annotated,
                self._air_mouse,
                state,
                fps,
                self._mouse_flash_text,
            )

            tone_map = {
                "MOVE": "green",
                "CLICK": "blue",
                "RIGHT CLICK": "amber",
                MOUSE_MODE_PAUSE: "red",
            }
            pos_label = (
                f"Cursor: {state.screen_pos[0]}, {state.screen_pos[1]}"
                if state.screen_pos is not None
                else "Cursor: Standby"
            )
            action_label = self._mouse_flash_text or pos_label
            return SessionSnapshot(
                frame_bgr=rendered,
                mode=self.mode,
                mode_title=MODE_DISPLAY_NAMES[self.mode],
                primary_metric=f"Mode: {state.mode}",
                secondary_metric=action_label,
                tertiary_metric="Hand Tracked" if state.hand_detected else "Show Hand",
                hands_detected=len(single_hand),
                fps=fps,
                status_tone=tone_map.get(state.mode, "neutral"),
                draw_color=self._air_draw.color_name,
                draw_blackboard=self._air_draw.blackboard,
                media_enabled=self._media_controller.enabled,
            )

        if self.mode == MODE_3D_OBJECT:
            single_hand = hands[:1]
            state = self._object_3d.update(single_hand, timestamp)
            annotated = self._draw_landmarks_if_enabled(working_frame, single_hand)
            rendered = render_3d_object_frame(annotated, self._object_3d, state, fps)

            tone_map = {
                "ROTATE": "green",
                "ZOOM": "blue",
                "MOVE": "blue",
                "SHAPE": "amber",
                "RESET": "amber",
                OBJECT_3D_LOCK: "red",
            }
            return SessionSnapshot(
                frame_bgr=rendered,
                mode=self.mode,
                mode_title=MODE_DISPLAY_NAMES[self.mode],
                primary_metric=f"Mode: {state.mode}",
                secondary_metric=f"Shape: {state.shape_name} ({state.scale:.2f}x)",
                tertiary_metric=f"Yaw {state.yaw_deg:.0f}°  Pitch {state.pitch_deg:.0f}°",
                hands_detected=len(single_hand),
                fps=fps,
                status_tone=tone_map.get(state.mode, "neutral"),
                draw_color=self._air_draw.color_name,
                draw_blackboard=self._air_draw.blackboard,
                media_enabled=self._media_controller.enabled,
            )

        # Default: Finger Counting & Media Control
        finger_result = count_fingers(hands)
        gesture_result = self._recognizer.recognize(hands, finger_result)
        self._media_controller.process_gesture(gesture_result.stable_gesture)

        rendered = self._draw_landmarks_if_enabled(working_frame, hands)
        draw_hand_annotations(rendered, hands, finger_result, gesture_result)

        stable_suffix = " [STABLE]" if gesture_result.stable_gesture else ""
        media_state = "Media: ON" if self._media_controller.enabled else "Media: OFF"
        if self._media_controller.last_event is not None:
            media_label = f"{media_state} ({self._media_controller.last_event.action})"
        else:
            media_label = media_state

        return SessionSnapshot(
            frame_bgr=rendered,
            mode=self.mode,
            mode_title=MODE_DISPLAY_NAMES[self.mode],
            primary_metric=f"Fingers: {finger_result.total_fingers} / 10",
            secondary_metric=f"Gesture: {gesture_result.gesture}{stable_suffix}",
            tertiary_metric=media_label,
            hands_detected=len(hands),
            fps=fps,
            status_tone="green" if gesture_result.stable_gesture else ("blue" if hands else "neutral"),
            draw_color=self._air_draw.color_name,
            draw_blackboard=self._air_draw.blackboard,
            media_enabled=self._media_controller.enabled,
        )
```

## `src/finger_counter.py`

```python
"""Geometry-based finger counting (0-10 across 1 or 2 hands)."""

from __future__ import annotations

from dataclasses import dataclass

import numpy as np

from src.config import (
    FINGER_NAMES,
    INDEX_MCP,
    INDEX_PIP,
    INDEX_TIP,
    MIDDLE_MCP,
    MIDDLE_PIP,
    MIDDLE_TIP,
    PINKY_MCP,
    PINKY_PIP,
    PINKY_TIP,
    RING_MCP,
    RING_PIP,
    RING_TIP,
    THUMB_CMC,
    THUMB_IP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.hand_detector import DetectedHand

_NON_THUMB_JOINTS = (
    (INDEX_MCP, INDEX_PIP, INDEX_TIP),
    (MIDDLE_MCP, MIDDLE_PIP, MIDDLE_TIP),
    (RING_MCP, RING_PIP, RING_TIP),
    (PINKY_MCP, PINKY_PIP, PINKY_TIP),
)


@dataclass(frozen=True)
class HandFingerState:
    """Finger extension state for one detected hand."""

    handedness: str
    fingers_up: tuple[bool, bool, bool, bool, bool]  # Thumb, Index, Middle, Ring, Pinky
    count: int

    @property
    def active_finger_names(self) -> list[str]:
        """Return names of fingers currently extended."""
        return [name for name, is_up in zip(FINGER_NAMES, self.fingers_up) if is_up]


@dataclass(frozen=True)
class FingerCountResult:
    """Combined finger count result across all detected hands (0 to 10)."""

    total_fingers: int
    per_hand: list[HandFingerState]


def joint_angle_degrees(a: np.ndarray, b: np.ndarray, c: np.ndarray) -> float:
    """Compute interior angle (in degrees) at vertex b formed by points a-b-c."""
    ba = a - b
    bc = c - b
    norm_ba = float(np.linalg.norm(ba))
    norm_bc = float(np.linalg.norm(bc))
    if norm_ba < 1e-6 or norm_bc < 1e-6:
        return 0.0
    cos_angle = float(np.clip(np.dot(ba, bc) / (norm_ba * norm_bc), -1.0, 1.0))
    return float(np.degrees(np.arccos(cos_angle)))


def _distance(p1: np.ndarray, p2: np.ndarray) -> float:
    return float(np.linalg.norm(p1 - p2))


def count_hand_fingers(points: np.ndarray) -> tuple[bool, bool, bool, bool, bool]:
    """Determine which of the 5 fingers are extended from 21 2D/3D hand points.

    Args:
        points: Array of shape (21, 2) or (21, 3) in isotropic coordinates
            (e.g., pixel coordinates).
    """
    pts = np.asarray(points, dtype=np.float32)[:, :2]
    if pts.shape != (21, 2):
        raise ValueError(f"Expected landmarks of shape (21, 2+), got {points.shape}")

    palm_size = _distance(pts[WRIST], pts[MIDDLE_MCP])
    if palm_size < 1e-6:
        return (False, False, False, False, False)

    # Thumb extension: check straightness and separation from palm/index knuckle.
    thumb_far_from_pinky = (
        _distance(pts[PINKY_MCP], pts[THUMB_TIP])
        > _distance(pts[PINKY_MCP], pts[THUMB_IP]) * 1.06
    )
    thumb_away_from_index = _distance(pts[INDEX_MCP], pts[THUMB_TIP]) > palm_size * 0.45
    thumb_mcp_angle = joint_angle_degrees(pts[THUMB_CMC], pts[THUMB_MCP], pts[THUMB_IP])
    thumb_ip_angle = joint_angle_degrees(pts[THUMB_MCP], pts[THUMB_IP], pts[THUMB_TIP])
    thumb_up = (
        thumb_far_from_pinky
        and thumb_away_from_index
        and thumb_mcp_angle >= 130.0
        and thumb_ip_angle >= 140.0
    )

    states = [thumb_up]

    # Index, Middle, Ring, Pinky: distance from wrist & MCP + PIP straightness.
    for mcp, pip, tip in _NON_THUMB_JOINTS:
        farther_from_wrist = (
            _distance(pts[WRIST], pts[tip]) > _distance(pts[WRIST], pts[pip]) * 1.12
        )
        farther_from_mcp = (
            _distance(pts[mcp], pts[tip]) > _distance(pts[mcp], pts[pip]) * 1.08
        )
        pip_angle = joint_angle_degrees(pts[mcp], pts[pip], pts[tip])
        states.append(farther_from_wrist and farther_from_mcp and pip_angle >= 130.0)

    return (states[0], states[1], states[2], states[3], states[4])


def count_fingers(hands: list[DetectedHand]) -> FingerCountResult:
    """Count extended fingers across up to two detected hands (clamped 0-10)."""
    per_hand: list[HandFingerState] = []
    total = 0

    for hand in hands:
        fingers_up = count_hand_fingers(hand.pixel_landmarks)
        hand_count = sum(1 for flag in fingers_up if flag)
        total += hand_count
        per_hand.append(
            HandFingerState(
                handedness=hand.handedness,
                fingers_up=fingers_up,
                count=hand_count,
            )
        )

    return FingerCountResult(total_fingers=min(total, 10), per_hand=per_hand)
```

## `src/gesture_recognizer.py`

```python
"""Rule-based hand gesture classification and temporal stability filtering."""

from __future__ import annotations

from dataclasses import dataclass

import numpy as np

from src.config import (
    GESTURE_STABILITY_FRAMES,
    INDEX_MCP,
    INDEX_TIP,
    MIDDLE_MCP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.finger_counter import FingerCountResult, HandFingerState, count_hand_fingers
from src.hand_detector import DetectedHand


@dataclass(frozen=True)
class GestureResult:
    """Recognized gesture for a frame along with stability status."""

    gesture: str
    stable_gesture: str | None
    hand_count: int
    per_hand_gestures: list[tuple[str, str]]  # (handedness, gesture)


def classify_hand_gesture(
    points: np.ndarray,
    fingers_up: tuple[bool, bool, bool, bool, bool] | None = None,
) -> str:
    """Classify a single hand's landmarks into a named basic gesture."""
    pts = np.asarray(points, dtype=np.float32)[:, :2]
    if pts.shape != (21, 2):
        raise ValueError(f"Expected landmarks of shape (21, 2+), got {points.shape}")

    if fingers_up is None:
        fingers_up = count_hand_fingers(pts)

    thumb, index, middle, ring, pinky = fingers_up
    palm_size = float(np.linalg.norm(pts[WRIST] - pts[MIDDLE_MCP]))

    # Check thumb-index pinch contact first (for OK and PINCH gestures).
    if palm_size > 1e-6:
        pinch_dist = float(np.linalg.norm(pts[THUMB_TIP] - pts[INDEX_TIP]))
        index_reach = float(np.linalg.norm(pts[INDEX_MCP] - pts[INDEX_TIP]))
        if pinch_dist < palm_size * 0.36:
            if middle and ring and pinky:
                return "OK"
            if not middle and not ring and not pinky and index_reach > palm_size * 0.45:
                return "PINCH"

    # Thumbs Up / Thumbs Down: only thumb extended, vertical orientation clear.
    if fingers_up == (True, False, False, False, False):
        dy = float(pts[THUMB_TIP][1] - pts[THUMB_MCP][1])
        dx = abs(float(pts[THUMB_TIP][0] - pts[THUMB_MCP][0]))
        if abs(dy) > dx * 0.65:
            return "THUMBS_UP" if dy < 0 else "THUMBS_DOWN"
        return "THUMB_OUT"

    pattern_map = {
        (False, False, False, False, False): "FIST",
        (True, True, True, True, True): "OPEN_PALM",
        (False, True, False, False, False): "POINT",
        (False, True, True, False, False): "PEACE",
        (False, True, True, True, False): "THREE",
        (True, True, True, False, False): "THREE",
        (False, True, True, True, True): "FOUR",
        (False, True, False, False, True): "ROCK",
        (True, True, False, False, True): "ROCK",
        (True, False, False, False, True): "CALL_ME",
    }
    if fingers_up in pattern_map:
        return pattern_map[fingers_up]

    return f"CUSTOM_{sum(fingers_up)}"


class GestureRecognizer:
    """Recognizes hand gestures and filters transient single-frame flicker."""

    def __init__(self, stability_frames: int = GESTURE_STABILITY_FRAMES) -> None:
        self._stability_frames = max(1, stability_frames)
        self._current_candidate: str | None = None
        self._streak = 0

    def reset(self) -> None:
        """Clear temporal gesture smoothing state."""
        self._current_candidate = None
        self._streak = 0

    def recognize(
        self,
        hands: list[DetectedHand],
        finger_result: FingerCountResult | None = None,
    ) -> GestureResult:
        """Recognize gestures for all detected hands and determine primary stable gesture."""
        if not hands:
            self.reset()
            return GestureResult(
                gesture="NONE",
                stable_gesture=None,
                hand_count=0,
                per_hand_gestures=[],
            )

        per_hand_states: list[HandFingerState] = (
            finger_result.per_hand if finger_result is not None else []
        )
        per_hand_gestures: list[tuple[str, str]] = []

        for idx, hand in enumerate(hands):
            fingers_up = (
                per_hand_states[idx].fingers_up
                if idx < len(per_hand_states)
                else None
            )
            gesture_name = classify_hand_gesture(hand.pixel_landmarks, fingers_up)
            per_hand_gestures.append((hand.handedness, gesture_name))

        primary_gesture = per_hand_gestures[0][1]

        if primary_gesture == self._current_candidate:
            self._streak += 1
        else:
            self._current_candidate = primary_gesture
            self._streak = 1

        stable_gesture = (
            primary_gesture if self._streak >= self._stability_frames else None
        )

        return GestureResult(
            gesture=primary_gesture,
            stable_gesture=stable_gesture,
            hand_count=len(hands),
            per_hand_gestures=per_hand_gestures,
        )
```

## `src/hand_detector.py`

```python
"""MediaPipe Tasks HandLandmarker wrapper for real-time hand detection."""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from typing import Any
import urllib.request

import cv2
import mediapipe as mp
from mediapipe.tasks.python.core.base_options import BaseOptions
from mediapipe.tasks.python import vision
import numpy as np

from src.config import (
    MAX_NUM_HANDS,
    MIN_HAND_DETECTION_CONFIDENCE,
    MIN_HAND_PRESENCE_CONFIDENCE,
    MIN_TRACKING_CONFIDENCE,
    MODEL_PATH,
    MODEL_URL,
)


@dataclass(frozen=True)
class DetectedHand:
    """Structured representation of a single detected hand."""

    landmarks: np.ndarray  # shape (21, 3), normalized [x, y, z]
    pixel_landmarks: np.ndarray  # shape (21, 2), integer pixel [x, y]
    handedness: str  # "Left" or "Right"
    score: float
    raw_landmarks: list[Any]


def ensure_model(model_path: Path = MODEL_PATH, model_url: str = MODEL_URL) -> Path:
    """Download the MediaPipe hand_landmarker.task model if not already present."""
    if model_path.exists() and model_path.stat().st_size > 0:
        return model_path

    model_path.parent.mkdir(parents=True, exist_ok=True)
    urllib.request.urlretrieve(model_url, str(model_path))
    return model_path


class HandDetector:
    """Detects hands and 21 3D landmarks using MediaPipe Tasks HandLandmarker."""

    def __init__(
        self,
        model_path: Path = MODEL_PATH,
        num_hands: int = MAX_NUM_HANDS,
        min_detection_confidence: float = MIN_HAND_DETECTION_CONFIDENCE,
        min_presence_confidence: float = MIN_HAND_PRESENCE_CONFIDENCE,
        min_tracking_confidence: float = MIN_TRACKING_CONFIDENCE,
    ) -> None:
        resolved_model = ensure_model(model_path)
        options = vision.HandLandmarkerOptions(
            base_options=BaseOptions(model_asset_path=str(resolved_model)),
            running_mode=vision.RunningMode.VIDEO,
            num_hands=num_hands,
            min_hand_detection_confidence=min_detection_confidence,
            min_hand_presence_confidence=min_presence_confidence,
            min_tracking_confidence=min_tracking_confidence,
        )
        self._landmarker = vision.HandLandmarker.create_from_options(options)
        self._last_timestamp_ms = -1

    def detect(self, frame_bgr: np.ndarray, timestamp_ms: int) -> list[DetectedHand]:
        """Run hand landmark detection on a BGR OpenCV frame."""
        if timestamp_ms <= self._last_timestamp_ms:
            timestamp_ms = self._last_timestamp_ms + 1
        self._last_timestamp_ms = timestamp_ms

        height, width = frame_bgr.shape[:2]
        frame_rgb = np.ascontiguousarray(cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2RGB))
        mp_image = mp.Image(image_format=mp.ImageFormat.SRGB, data=frame_rgb)
        result = self._landmarker.detect_for_video(mp_image, timestamp_ms)

        detected_hands: list[DetectedHand] = []
        for idx, hand_lms in enumerate(result.hand_landmarks):
            coords = np.array([[lm.x, lm.y, lm.z] for lm in hand_lms], dtype=np.float32)
            pixel_coords = np.column_stack(
                [
                    np.clip((coords[:, 0] * width).astype(np.int32), 0, max(0, width - 1)),
                    np.clip((coords[:, 1] * height).astype(np.int32), 0, max(0, height - 1)),
                ]
            )

            handedness = "Unknown"
            score = 0.0
            if idx < len(result.handedness) and result.handedness[idx]:
                category = result.handedness[idx][0]
                handedness = category.category_name or "Unknown"
                score = float(category.score)

            detected_hands.append(
                DetectedHand(
                    landmarks=coords,
                    pixel_landmarks=pixel_coords,
                    handedness=handedness,
                    score=score,
                    raw_landmarks=hand_lms,
                )
            )

        return detected_hands

    @staticmethod
    def draw_hands(frame_bgr: np.ndarray, hands: list[DetectedHand]) -> np.ndarray:
        """Draw MediaPipe hand landmarks and connections onto a BGR frame."""
        if not hands:
            return frame_bgr

        frame_rgb = np.ascontiguousarray(cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2RGB))
        landmark_style = vision.drawing_styles.get_default_hand_landmarks_style()
        connection_style = vision.drawing_styles.get_default_hand_connections_style()

        for hand in hands:
            vision.drawing_utils.draw_landmarks(
                frame_rgb,
                hand.raw_landmarks,
                vision.HandLandmarksConnections.HAND_CONNECTIONS,
                landmark_style,
                connection_style,
            )

        return cv2.cvtColor(frame_rgb, cv2.COLOR_RGB2BGR)

    def close(self) -> None:
        """Release underlying MediaPipe Task resources."""
        if self._landmarker is not None:
            self._landmarker.close()
            self._landmarker = None

    def __enter__(self) -> HandDetector:
        return self

    def __exit__(self, exc_type: Any, exc_val: Any, exc_tb: Any) -> None:
        self.close()
```

## `src/media_controller.py`

```python
"""System media and volume controller driven by recognized hand gestures."""

from __future__ import annotations

import ctypes
from dataclasses import dataclass
import sys
import time
from typing import Callable

from src.config import (
    GESTURE_MEDIA_ACTIONS,
    TOGGLE_COOLDOWN_SEC,
    VOLUME_COOLDOWN_SEC,
)

# Windows Virtual-Key codes for system media & volume keys
VK_VOLUME_MUTE = 0xAD
VK_VOLUME_DOWN = 0xAE
VK_VOLUME_UP = 0xAF
VK_MEDIA_PLAY_PAUSE = 0xB3

_KEYEVENTF_EXTENDEDKEY = 0x0001
_KEYEVENTF_KEYUP = 0x0002

_ACTION_TO_VK = {
    "VOLUME_UP": VK_VOLUME_UP,
    "VOLUME_DOWN": VK_VOLUME_DOWN,
    "MUTE": VK_VOLUME_MUTE,
    "PLAY_PAUSE": VK_MEDIA_PLAY_PAUSE,
}

_TOGGLE_ACTIONS = {"MUTE", "PLAY_PAUSE"}


@dataclass(frozen=True)
class MediaActionEvent:
    """Represents a dispatched media control command."""

    action: str
    gesture: str
    timestamp: float


def send_windows_media_key(action: str) -> bool:
    """Trigger a Windows system media/volume key press via user32.keybd_event."""
    if sys.platform != "win32":
        return False

    vk_code = _ACTION_TO_VK.get(action)
    if vk_code is None:
        return False

    user32 = ctypes.windll.user32
    user32.keybd_event(vk_code, 0, _KEYEVENTF_EXTENDEDKEY, 0)
    user32.keybd_event(vk_code, 0, _KEYEVENTF_EXTENDEDKEY | _KEYEVENTF_KEYUP, 0)
    return True


class MediaController:
    """Maps stable hand gestures to media actions with cooldown and edge-triggering."""

    def __init__(
        self,
        enabled: bool = True,
        volume_cooldown: float = VOLUME_COOLDOWN_SEC,
        toggle_cooldown: float = TOGGLE_COOLDOWN_SEC,
        action_sender: Callable[[str], bool] | None = None,
        clock: Callable[[], float] | None = None,
    ) -> None:
        self.enabled = enabled
        self._volume_cooldown = volume_cooldown
        self._toggle_cooldown = toggle_cooldown
        self._sender = action_sender or send_windows_media_key
        self._clock = clock or time.monotonic

        self._last_action_times: dict[str, float] = {}
        self._latched_toggle_gesture: str | None = None
        self.last_event: MediaActionEvent | None = None

    def toggle_enabled(self) -> bool:
        """Enable or disable media control execution."""
        self.enabled = not self.enabled
        self._latched_toggle_gesture = None
        return self.enabled

    def process_gesture(self, stable_gesture: str | None) -> MediaActionEvent | None:
        """Execute a media action if the gesture is mapped and cooldown allows."""
        if not stable_gesture or stable_gesture == "NONE":
            self._latched_toggle_gesture = None
            return None

        if stable_gesture != self._latched_toggle_gesture:
            self._latched_toggle_gesture = None

        if not self.enabled:
            return None

        action = GESTURE_MEDIA_ACTIONS.get(stable_gesture)
        if action is None:
            return None

        now = self._clock()
        is_toggle = action in _TOGGLE_ACTIONS

        if is_toggle and self._latched_toggle_gesture == stable_gesture:
            return None

        cooldown = self._toggle_cooldown if is_toggle else self._volume_cooldown
        last_time = self._last_action_times.get(action, -1e9)
        if (now - last_time) < cooldown:
            return None

        dispatched = self._sender(action)
        if not dispatched:
            return None

        self._last_action_times[action] = now
        if is_toggle:
            self._latched_toggle_gesture = stable_gesture

        event = MediaActionEvent(action=action, gesture=stable_gesture, timestamp=now)
        self.last_event = event
        return event
```

## `src/object_3d_engine.py`

```python
"""AR 3D Object Control engine: 3D rotation matrices, perspective projection, and OpenCV HUD."""

from __future__ import annotations

from dataclasses import dataclass

import cv2
import numpy as np

from src.config import INDEX_TIP, MIDDLE_MCP, THUMB_TIP, WRIST
from src.finger_counter import count_hand_fingers
from src.hand_detector import DetectedHand
from src.ui_overlay import draw_rounded_rect

MODE_ROTATE = "ROTATE"
MODE_ZOOM = "ZOOM"
MODE_MOVE = "MOVE"
MODE_LOCK = "LOCK"
MODE_RESET = "RESET"
MODE_SHAPE = "SHAPE"

SHAPES_3D = ("CUBE", "PYRAMID", "DIAMOND")

_MODE_COLORS_BGR = {
    MODE_ROTATE: (129, 230, 80),   # Emerald
    MODE_ZOOM: (248, 189, 56),     # Cyan
    MODE_MOVE: (246, 130, 165),    # Lavender/Purple
    MODE_SHAPE: (60, 190, 255),    # Amber
    MODE_RESET: (60, 190, 255),    # Amber
    MODE_LOCK: (105, 115, 255),    # Coral-Red
}

_SHAPE_COLORS_BGR = {
    "CUBE": (248, 189, 56),      # Cyan
    "PYRAMID": (250, 139, 167),  # Purple
    "DIAMOND": (129, 230, 80),   # Emerald
}


def _build_shape_geometry(shape_name: str) -> tuple[np.ndarray, list[tuple[int, int]], list[tuple[int, ...]]]:
    """Return (vertices Nx3, edges, faces) centered at the origin."""
    if shape_name == "PYRAMID":
        verts = np.array(
            [
                [0.0, -1.15, 0.0],    # 0: apex (negative Y = up in image coords)
                [-1.0, 0.85, -1.0],   # 1: base FL
                [1.0, 0.85, -1.0],    # 2: base FR
                [1.0, 0.85, 1.0],     # 3: base BR
                [-1.0, 0.85, 1.0],    # 4: base BL
            ],
            dtype=np.float32,
        )
        edges = [
            (0, 1), (0, 2), (0, 3), (0, 4),
            (1, 2), (2, 3), (3, 4), (4, 1),
        ]
        faces = [
            (0, 1, 2), (0, 2, 3), (0, 3, 4), (0, 4, 1),
            (1, 2, 3, 4),
        ]
        return verts, edges, faces

    if shape_name == "DIAMOND":
        verts = np.array(
            [
                [0.0, -1.3, 0.0],   # 0: top
                [0.0, 1.3, 0.0],    # 1: bottom
                [-1.05, 0.0, 0.0],  # 2: left
                [1.05, 0.0, 0.0],   # 3: right
                [0.0, 0.0, -1.05],  # 4: front
                [0.0, 0.0, 1.05],   # 5: back
            ],
            dtype=np.float32,
        )
        edges = [
            (0, 2), (0, 3), (0, 4), (0, 5),
            (1, 2), (1, 3), (1, 4), (1, 5),
            (2, 4), (4, 3), (3, 5), (5, 2),
        ]
        faces = [
            (0, 2, 4), (0, 4, 3), (0, 3, 5), (0, 5, 2),
            (1, 4, 2), (1, 3, 4), (1, 5, 3), (1, 2, 5),
        ]
        return verts, edges, faces

    # Default: CUBE
    verts = np.array(
        [
            [-1.0, -1.0, -1.0],
            [1.0, -1.0, -1.0],
            [1.0, 1.0, -1.0],
            [-1.0, 1.0, -1.0],
            [-1.0, -1.0, 1.0],
            [1.0, -1.0, 1.0],
            [1.0, 1.0, 1.0],
            [-1.0, 1.0, 1.0],
        ],
        dtype=np.float32,
    )
    edges = [
        (0, 1), (1, 2), (2, 3), (3, 0),
        (4, 5), (5, 6), (6, 7), (7, 4),
        (0, 4), (1, 5), (2, 6), (3, 7),
    ]
    faces = [
        (0, 1, 2, 3),
        (4, 5, 6, 7),
        (0, 1, 5, 4),
        (2, 3, 7, 6),
        (0, 3, 7, 4),
        (1, 2, 6, 5),
    ]
    return verts, edges, faces


def classify_3d_mode(
    fingers_up: tuple[bool, bool, bool, bool, bool],
    pinch_ratio: float | None = None,
) -> str:
    """Map 5-finger boolean state (Thumb, Index, Middle, Ring, Pinky) to 3D control mode.

    - 5 fingers open: RESET
    - 3 fingers up (Index + Middle + Ring, or Thumb + Index + Middle): SHAPE
    - 2 fingers up (Index + Middle): MOVE
    - Thumb + Index up (or close thumb-index pinch): ZOOM
    - Only Index up: ROTATE
    - Fist / other poses: LOCK
    """
    if fingers_up == (True, True, True, True, True):
        return MODE_RESET
    if fingers_up in (
        (False, True, True, True, False),
        (True, True, True, False, False),
    ):
        return MODE_SHAPE
    if fingers_up == (False, True, True, False, False):
        return MODE_MOVE
    if fingers_up == (True, True, False, False, False):
        return MODE_ZOOM
    if fingers_up == (False, True, False, False, False):
        if pinch_ratio is not None and pinch_ratio < 0.38:
            return MODE_ZOOM
        return MODE_ROTATE
    return MODE_LOCK


@dataclass(frozen=True)
class Object3DState:
    """Per-frame state produced by Object3DEngine."""

    mode: str
    shape_name: str
    yaw_deg: float
    pitch_deg: float
    scale: float
    center_norm: tuple[float, float]
    hand_detected: bool
    pointer_norm: tuple[float, float] | None
    pinch_norm: tuple[tuple[float, float], tuple[float, float]] | None
    just_reset: bool
    shape_changed: bool


class Object3DEngine:
    """Transforms and renders a 3D hologram object controlled by hand gestures."""

    def __init__(
        self,
        initial_shape: str = "CUBE",
        auto_spin: bool = True,
        min_scale: float = 0.55,
        max_scale: float = 2.35,
    ) -> None:
        self._shape_idx = SHAPES_3D.index(initial_shape) if initial_shape in SHAPES_3D else 0
        self.auto_spin = auto_spin
        self._min_scale = min_scale
        self._max_scale = max_scale

        self.yaw_deg: float = 28.0
        self.pitch_deg: float = -18.0
        self.roll_deg: float = 0.0
        self.scale: float = 1.05
        self.center_norm: tuple[float, float] = (0.5, 0.52)

        self._prev_pointer: tuple[float, float] | None = None
        self._smoothed_pointer: tuple[float, float] | None = None
        self._smoothed_pinch: float | None = None
        self._last_mode: str = MODE_LOCK
        self._last_time: float | None = None

        self._reset_streak = 0
        self._reset_cooldown_until = -1.0
        self._shape_streak = 0
        self._shape_cooldown_until = -1.0

    @property
    def shape_name(self) -> str:
        """Currently active 3D shape name."""
        return SHAPES_3D[self._shape_idx]

    def set_shape(self, shape_name: str) -> None:
        """Select a 3D shape explicitly ('CUBE', 'PYRAMID', or 'DIAMOND')."""
        if shape_name in SHAPES_3D:
            self._shape_idx = SHAPES_3D.index(shape_name)

    def next_shape(self) -> str:
        """Advance to the next 3D shape."""
        self._shape_idx = (self._shape_idx + 1) % len(SHAPES_3D)
        return self.shape_name

    def reset_transform(self) -> None:
        """Reset 3D object orientation, zoom scale, and screen position."""
        self.yaw_deg = 28.0
        self.pitch_deg = -18.0
        self.roll_deg = 0.0
        self.scale = 1.05
        self.center_norm = (0.5, 0.52)
        self._prev_pointer = None
        self._smoothed_pointer = None
        self._smoothed_pinch = None

    def update(self, hands: list[DetectedHand], timestamp_sec: float) -> Object3DState:
        """Update 3D orientation, scale, and position from detected hand landmarks."""
        dt = 0.033 if self._last_time is None else max(0.0, min(0.2, timestamp_sec - self._last_time))
        self._last_time = timestamp_sec

        if not hands:
            self._prev_pointer = None
            self._smoothed_pointer = None
            self._smoothed_pinch = None
            self._reset_streak = 0
            self._shape_streak = 0
            self._last_mode = MODE_LOCK
            if self.auto_spin:
                self.yaw_deg = (self.yaw_deg + 24.0 * dt) % 360.0
            return Object3DState(
                mode=MODE_LOCK,
                shape_name=self.shape_name,
                yaw_deg=self.yaw_deg,
                pitch_deg=self.pitch_deg,
                scale=self.scale,
                center_norm=self.center_norm,
                hand_detected=False,
                pointer_norm=None,
                pinch_norm=None,
                just_reset=False,
                shape_changed=False,
            )

        primary_hand = max(hands, key=lambda h: h.score)
        fingers_up = count_hand_fingers(primary_hand.pixel_landmarks)

        pts_px = primary_hand.pixel_landmarks[:, :2].astype(np.float32)
        palm_size = float(np.linalg.norm(pts_px[WRIST] - pts_px[MIDDLE_MCP]))
        pinch_dist_px = float(np.linalg.norm(pts_px[THUMB_TIP] - pts_px[INDEX_TIP]))
        pinch_ratio = (pinch_dist_px / palm_size) if palm_size > 1e-6 else None

        mode = classify_3d_mode(fingers_up, pinch_ratio=pinch_ratio)

        raw_x = float(np.clip(primary_hand.landmarks[INDEX_TIP, 0], 0.0, 1.0))
        raw_y = float(np.clip(primary_hand.landmarks[INDEX_TIP, 1], 0.0, 1.0))
        if self._smoothed_pointer is None:
            sx, sy = raw_x, raw_y
        else:
            dist = float(np.hypot(raw_x - self._smoothed_pointer[0], raw_y - self._smoothed_pointer[1]))
            alpha = float(np.clip(0.22 + dist * 4.0, 0.22, 0.62))
            sx = alpha * raw_x + (1.0 - alpha) * self._smoothed_pointer[0]
            sy = alpha * raw_y + (1.0 - alpha) * self._smoothed_pointer[1]
        self._smoothed_pointer = (sx, sy)

        thumb_norm = (
            float(np.clip(primary_hand.landmarks[THUMB_TIP, 0], 0.0, 1.0)),
            float(np.clip(primary_hand.landmarks[THUMB_TIP, 1], 0.0, 1.0)),
        )
        index_norm = (
            float(np.clip(primary_hand.landmarks[INDEX_TIP, 0], 0.0, 1.0)),
            float(np.clip(primary_hand.landmarks[INDEX_TIP, 1], 0.0, 1.0)),
        )

        just_reset = False
        shape_changed = False

        if mode == MODE_RESET:
            self._reset_streak += 1
            self._shape_streak = 0
            if self._reset_streak >= 4 and timestamp_sec >= self._reset_cooldown_until:
                self.reset_transform()
                self._reset_cooldown_until = timestamp_sec + 0.9
                just_reset = True
        elif mode == MODE_SHAPE:
            self._shape_streak += 1
            self._reset_streak = 0
            if self._shape_streak >= 3 and timestamp_sec >= self._shape_cooldown_until:
                self.next_shape()
                self._shape_cooldown_until = timestamp_sec + 0.9
                shape_changed = True
        else:
            self._reset_streak = 0
            self._shape_streak = 0

        if mode == MODE_ROTATE:
            if self._last_mode == MODE_ROTATE and self._prev_pointer is not None:
                dx = sx - self._prev_pointer[0]
                dy = sy - self._prev_pointer[1]
                self.yaw_deg = (self.yaw_deg + dx * 320.0) % 360.0
                self.pitch_deg = float(np.clip(self.pitch_deg - dy * 260.0, -85.0, 85.0))
            self._prev_pointer = (sx, sy)
        elif mode == MODE_MOVE:
            if self._last_mode == MODE_MOVE and self._prev_pointer is not None:
                dx = sx - self._prev_pointer[0]
                dy = sy - self._prev_pointer[1]
                cx = float(np.clip(self.center_norm[0] + dx, 0.16, 0.84))
                cy = float(np.clip(self.center_norm[1] + dy, 0.18, 0.82))
                self.center_norm = (cx, cy)
            self._prev_pointer = (sx, sy)
        elif mode == MODE_ZOOM and pinch_ratio is not None:
            self._prev_pointer = None
            target_scale = float(
                np.clip(
                    self._min_scale + (pinch_ratio - 0.22) * (self._max_scale - self._min_scale) / 1.15,
                    self._min_scale,
                    self._max_scale,
                )
            )
            if self._smoothed_pinch is None:
                self._smoothed_pinch = target_scale
            else:
                self._smoothed_pinch = 0.35 * target_scale + 0.65 * self._smoothed_pinch
            self.scale = self._smoothed_pinch
        else:
            self._prev_pointer = None
            if mode == MODE_LOCK and self.auto_spin:
                self.yaw_deg = (self.yaw_deg + 16.0 * dt) % 360.0

        self._last_mode = mode

        return Object3DState(
            mode=mode,
            shape_name=self.shape_name,
            yaw_deg=self.yaw_deg,
            pitch_deg=self.pitch_deg,
            scale=self.scale,
            center_norm=self.center_norm,
            hand_detected=True,
            pointer_norm=(sx, sy),
            pinch_norm=(thumb_norm, index_norm) if mode == MODE_ZOOM else None,
            just_reset=just_reset,
            shape_changed=shape_changed,
        )

    def project_points(
        self,
        points_3d: np.ndarray,
        frame_w: int,
        frame_h: int,
    ) -> tuple[np.ndarray, np.ndarray]:
        """Rotate 3D points by current yaw/pitch and project onto 2D image coordinates."""
        yaw = np.radians(self.yaw_deg)
        pitch = np.radians(self.pitch_deg)

        ry = np.array(
            [
                [np.cos(yaw), 0.0, np.sin(yaw)],
                [0.0, 1.0, 0.0],
                [-np.sin(yaw), 0.0, np.cos(yaw)],
            ],
            dtype=np.float32,
        )
        rx = np.array(
            [
                [1.0, 0.0, 0.0],
                [0.0, np.cos(pitch), -np.sin(pitch)],
                [0.0, np.sin(pitch), np.cos(pitch)],
            ],
            dtype=np.float32,
        )

        rotated = (points_3d @ ry.T) @ rx.T
        rotated_scaled = rotated * self.scale

        cam_dist = 4.6
        focal = min(frame_w, frame_h) * 0.42
        z_depth = np.maximum(0.6, rotated_scaled[:, 2] + cam_dist)

        cx = self.center_norm[0] * frame_w
        cy = self.center_norm[1] * frame_h

        u = (focal * rotated_scaled[:, 0]) / z_depth + cx
        v = (focal * rotated_scaled[:, 1]) / z_depth + cy
        pts_2d = np.column_stack([np.round(u), np.round(v)]).astype(np.int32)
        return pts_2d, rotated_scaled[:, 2]


def render_3d_object_frame(
    frame_bgr: np.ndarray,
    engine: Object3DEngine,
    state: Object3DState,
    fps: float,
) -> np.ndarray:
    """Render the AR 3D hologram, axis gizmo, pinch meter, and HUD onto a BGR frame."""
    canvas = frame_bgr.copy()
    h, w = canvas.shape[:2]

    verts, edges, faces = _build_shape_geometry(state.shape_name)
    pts_2d, depths = engine.project_points(verts, w, h)

    base_color = _SHAPE_COLORS_BGR.get(state.shape_name, (248, 189, 56))
    mode_color = _MODE_COLORS_BGR.get(state.mode, (248, 189, 56))

    # Painter's algorithm: draw back-to-front translucent faces
    face_overlay = canvas.copy()
    face_order = sorted(
        faces,
        key=lambda f: float(np.mean([depths[idx] for idx in f])),
        reverse=True,
    )
    for face in face_order:
        poly = pts_2d[list(face)].reshape(-1, 1, 2)
        avg_z = float(np.mean([depths[idx] for idx in face]))
        shade = float(np.clip(1.0 - (avg_z + 1.5) * 0.18, 0.42, 1.0))
        fill_col = tuple(int(c * shade) for c in base_color)
        cv2.fillPoly(face_overlay, [poly], fill_col, cv2.LINE_AA)
    cv2.addWeighted(face_overlay, 0.28, canvas, 0.72, 0.0, canvas)

    # Wireframe neon edges (outer soft glow + crisp core)
    for i, j in edges:
        p1 = tuple(int(v) for v in pts_2d[i])
        p2 = tuple(int(v) for v in pts_2d[j])
        cv2.line(canvas, p1, p2, base_color, 4, cv2.LINE_AA)
        cv2.line(canvas, p1, p2, (245, 250, 255), 1, cv2.LINE_AA)

    # Vertex nodes
    for pt in pts_2d:
        center = (int(pt[0]), int(pt[1]))
        cv2.circle(canvas, center, 5, base_color, -1, cv2.LINE_AA)
        cv2.circle(canvas, center, 6, (255, 255, 255), 1, cv2.LINE_AA)

    # Pinch zoom line visual
    if state.pinch_norm is not None:
        p1 = (int(state.pinch_norm[0][0] * (w - 1)), int(state.pinch_norm[0][1] * (h - 1)))
        p2 = (int(state.pinch_norm[1][0] * (w - 1)), int(state.pinch_norm[1][1] * (h - 1)))
        cv2.line(canvas, p1, p2, mode_color, 2, cv2.LINE_AA)
        cv2.circle(canvas, p1, 7, mode_color, -1, cv2.LINE_AA)
        cv2.circle(canvas, p2, 7, mode_color, -1, cv2.LINE_AA)
        mid = ((p1[0] + p2[0]) // 2, (p1[1] + p2[1]) // 2 - 12)
        cv2.putText(
            canvas,
            f"{state.scale:.2f}x",
            mid,
            cv2.FONT_HERSHEY_SIMPLEX,
            0.56,
            (255, 255, 255),
            2,
            cv2.LINE_AA,
        )
    elif state.pointer_norm is not None:
        px = int(state.pointer_norm[0] * (w - 1))
        py = int(state.pointer_norm[1] * (h - 1))
        cv2.circle(canvas, (px, py), 10, mode_color, 2, cv2.LINE_AA)
        cv2.circle(canvas, (px, py), 4, (255, 255, 255), -1, cv2.LINE_AA)

    # Top-left HUD glass card
    draw_rounded_rect(
        canvas,
        (16, 16),
        (360, 146),
        color=(13, 19, 43),
        radius=14,
        alpha=0.78,
        border_color=mode_color,
        border_thickness=1,
    )
    cv2.putText(
        canvas,
        f"3D HOLOGRAM  |  {state.shape_name}",
        (30, 42),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.56,
        (248, 189, 56),
        2,
        cv2.LINE_AA,
    )
    cv2.putText(
        canvas,
        f"Mode: {state.mode}",
        (30, 74),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.72,
        mode_color,
        2,
        cv2.LINE_AA,
    )
    cv2.putText(
        canvas,
        f"Yaw: {state.yaw_deg:5.1f}  Pitch: {state.pitch_deg:5.1f}  Zoom: {state.scale:.2f}x",
        (30, 104),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.46,
        (225, 232, 245),
        1,
        cv2.LINE_AA,
    )
    cv2.putText(
        canvas,
        f"FPS: {fps:4.1f}   |   {'HAND TRACKED' if state.hand_detected else 'SHOW HAND'}",
        (30, 130),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.46,
        (170, 188, 212),
        1,
        cv2.LINE_AA,
    )

    # Bottom controls legend
    draw_rounded_rect(
        canvas,
        (16, h - 50),
        (w - 16, h - 14),
        color=(13, 19, 43),
        radius=12,
        alpha=0.78,
        border_color=(99, 102, 241),
        border_thickness=1,
    )
    legend = "1 Finger: Rotate  |  Thumb+Index: Zoom  |  2 Fingers: Move  |  3 Fingers: Next Shape  |  5 Fingers: Reset  |  Fist: Lock"
    cv2.putText(
        canvas,
        legend,
        (28, h - 27),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.44,
        (235, 240, 250),
        1,
        cv2.LINE_AA,
    )

    return canvas
```

## `src/ui_overlay.py`

```python
"""OpenCV HUD overlay rendering for finger counts, gestures, and media status."""

from __future__ import annotations

import time

import cv2
import numpy as np

from src.finger_counter import FingerCountResult
from src.gesture_recognizer import GestureResult
from src.hand_detector import DetectedHand
from src.media_controller import MediaActionEvent


def _draw_translucent_rect(
    frame: np.ndarray,
    top_left: tuple[int, int],
    bottom_right: tuple[int, int],
    color: tuple[int, int, int] = (20, 24, 30),
    alpha: float = 0.72,
) -> None:
    x1, y1 = max(0, top_left[0]), max(0, top_left[1])
    x2, y2 = min(frame.shape[1], bottom_right[0]), min(frame.shape[0], bottom_right[1])
    if x2 <= x1 or y2 <= y1:
        return
    overlay = frame[y1:y2, x1:x2].copy()
    cv2.rectangle(overlay, (0, 0), (x2 - x1, y2 - y1), color, -1)
    cv2.addWeighted(overlay, alpha, frame[y1:y2, x1:x2], 1.0 - alpha, 0, frame[y1:y2, x1:x2])


def _fill_rounded_mask(
    mask: np.ndarray,
    w: int,
    h: int,
    radius: int,
) -> None:
    r = max(0, min(radius, w // 2, h // 2))
    if r == 0:
        mask[:] = 255
        return
    cv2.rectangle(mask, (r, 0), (w - r, h), 255, -1)
    cv2.rectangle(mask, (0, r), (w, h - r), 255, -1)
    for cx, cy in ((r, r), (w - r - 1, r), (r, h - r - 1), (w - r - 1, h - r - 1)):
        cv2.circle(mask, (cx, cy), r, 255, -1, cv2.LINE_AA)


def draw_rounded_rect(
    frame: np.ndarray,
    top_left: tuple[int, int],
    bottom_right: tuple[int, int],
    color: tuple[int, int, int] = (18, 24, 42),
    radius: int = 12,
    alpha: float | None = 0.78,
    border_color: tuple[int, int, int] | None = None,
    border_thickness: int = 1,
) -> None:
    """Draw a clean rounded rectangle with optional translucency and anti-aliased border."""
    fh, fw = frame.shape[:2]
    x1, y1 = max(0, top_left[0]), max(0, top_left[1])
    x2, y2 = min(fw, bottom_right[0]), min(fh, bottom_right[1])
    w, h = x2 - x1, y2 - y1
    if w <= 2 or h <= 2:
        return

    r = max(0, min(radius, w // 2, h // 2))
    roi = frame[y1:y2, x1:x2]
    mask = np.zeros((h, w), dtype=np.uint8)
    _fill_rounded_mask(mask, w, h, r)
    inside = mask > 0

    if alpha is None or alpha >= 1.0:
        roi[inside] = color
    else:
        blended = roi[inside].astype(np.float32) * (1.0 - alpha) + np.array(color, dtype=np.float32) * alpha
        roi[inside] = np.clip(blended, 0, 255).astype(np.uint8)

    if border_color is not None and border_thickness > 0:
        if r == 0:
            cv2.rectangle(roi, (0, 0), (w - 1, h - 1), border_color, border_thickness, cv2.LINE_AA)
        else:
            t = border_thickness
            cv2.line(roi, (r, 0), (w - r - 1, 0), border_color, t, cv2.LINE_AA)
            cv2.line(roi, (r, h - 1), (w - r - 1, h - 1), border_color, t, cv2.LINE_AA)
            cv2.line(roi, (0, r), (0, h - r - 1), border_color, t, cv2.LINE_AA)
            cv2.line(roi, (w - 1, r), (w - 1, h - r - 1), border_color, t, cv2.LINE_AA)
            cv2.ellipse(roi, (r, r), (r, r), 180, 0, 90, border_color, t, cv2.LINE_AA)
            cv2.ellipse(roi, (w - r - 1, r), (r, r), 270, 0, 90, border_color, t, cv2.LINE_AA)
            cv2.ellipse(roi, (r, h - r - 1), (r, r), 90, 0, 90, border_color, t, cv2.LINE_AA)
            cv2.ellipse(roi, (w - r - 1, h - r - 1), (r, r), 0, 0, 90, border_color, t, cv2.LINE_AA)


def draw_corner_brackets(
    frame: np.ndarray,
    top_left: tuple[int, int],
    bottom_right: tuple[int, int],
    color: tuple[int, int, int],
    length: int = 18,
    thickness: int = 2,
) -> None:
    """Draw futuristic AR-style corner brackets around a bounding box."""
    x1, y1 = top_left
    x2, y2 = bottom_right
    seg = max(4, min(length, (x2 - x1) // 3, (y2 - y1) // 3))
    # Top-left
    cv2.line(frame, (x1, y1), (x1 + seg, y1), color, thickness, cv2.LINE_AA)
    cv2.line(frame, (x1, y1), (x1, y1 + seg), color, thickness, cv2.LINE_AA)
    # Top-right
    cv2.line(frame, (x2, y1), (x2 - seg, y1), color, thickness, cv2.LINE_AA)
    cv2.line(frame, (x2, y1), (x2, y1 + seg), color, thickness, cv2.LINE_AA)
    # Bottom-left
    cv2.line(frame, (x1, y2), (x1 + seg, y2), color, thickness, cv2.LINE_AA)
    cv2.line(frame, (x1, y2), (x1, y2 - seg), color, thickness, cv2.LINE_AA)
    # Bottom-right
    cv2.line(frame, (x2, y2), (x2 - seg, y2), color, thickness, cv2.LINE_AA)
    cv2.line(frame, (x2, y2), (x2, y2 - seg), color, thickness, cv2.LINE_AA)


def draw_hand_annotations(
    frame: np.ndarray,
    hands: list[DetectedHand],
    finger_result: FingerCountResult,
    gesture_result: GestureResult,
) -> None:
    """Draw AR corner brackets and a crisp pill badge above each detected hand."""
    for idx, hand in enumerate(hands):
        xs = hand.pixel_landmarks[:, 0]
        ys = hand.pixel_landmarks[:, 1]
        pad = 20
        x1 = max(0, int(xs.min()) - pad)
        y1 = max(0, int(ys.min()) - pad)
        x2 = min(frame.shape[1] - 1, int(xs.max()) + pad)
        y2 = min(frame.shape[0] - 1, int(ys.max()) + pad)

        hand_count = (
            finger_result.per_hand[idx].count
            if idx < len(finger_result.per_hand)
            else 0
        )
        hand_gesture = (
            gesture_result.per_hand_gestures[idx][1]
            if idx < len(gesture_result.per_hand_gestures)
            else "NONE"
        )
        is_stable = bool(gesture_result.stable_gesture)
        accent = (129, 230, 80) if is_stable else (248, 189, 56)  # Emerald / Cyan (BGR)

        draw_corner_brackets(frame, (x1, y1), (x2, y2), accent, length=20, thickness=2)

        label = f"{hand.handedness}: {hand_count} | {hand_gesture}"
        (tw, th), _ = cv2.getTextSize(label, cv2.FONT_HERSHEY_SIMPLEX, 0.56, 2)
        badge_h = th + 14
        badge_y2 = max(badge_h + 2, y1 - 6)
        badge_y1 = badge_y2 - badge_h
        badge_x2 = min(frame.shape[1] - 4, x1 + tw + 20)
        draw_rounded_rect(
            frame,
            (x1, badge_y1),
            (badge_x2, badge_y2),
            color=(14, 20, 38),
            radius=9,
            alpha=0.82,
            border_color=accent,
            border_thickness=1,
        )
        cv2.putText(
            frame,
            label,
            (x1 + 10, badge_y2 - 7),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.56,
            (240, 246, 255),
            2,
            cv2.LINE_AA,
        )


def render_hud(
    frame: np.ndarray,
    fps: float,
    finger_result: FingerCountResult,
    gesture_result: GestureResult,
    media_enabled: bool,
    last_media_event: MediaActionEvent | None,
    show_landmarks: bool,
) -> np.ndarray:
    """Render modern glassmorphic status panel and controls bar onto the OpenCV BGR frame."""
    h, w = frame.shape[:2]

    # Top-left translucent glass telemetry card
    card_accent = (129, 230, 80) if gesture_result.stable_gesture else (248, 189, 56)
    draw_rounded_rect(
        frame,
        (16, 16),
        (442, 236),
        color=(13, 19, 43),
        radius=16,
        alpha=0.78,
        border_color=(99, 102, 241),
        border_thickness=1,
    )
    cv2.putText(
        frame,
        "AI HAND GESTURE STUDIO",
        (32, 42),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.56,
        (248, 189, 56),
        2,
        cv2.LINE_AA,
    )
    fps_text = f"{fps:4.1f} FPS"
    draw_rounded_rect(
        frame,
        (344, 24),
        (430, 48),
        color=(22, 30, 62),
        radius=8,
        alpha=0.9,
        border_color=(248, 189, 56),
        border_thickness=1,
    )
    cv2.putText(
        frame,
        fps_text,
        (352, 41),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.46,
        (241, 245, 249),
        1,
        cv2.LINE_AA,
    )

    # Finger count (0 - 10) + 10-dot meter
    cv2.putText(
        frame,
        f"Fingers: {finger_result.total_fingers} / 10",
        (32, 82),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.95,
        (129, 230, 80),
        2,
        cv2.LINE_AA,
    )
    for i in range(10):
        cx = 38 + i * 20
        cy = 99
        active_dot = i < finger_result.total_fingers
        dot_color = (129, 230, 80) if active_dot else (65, 78, 110)
        cv2.circle(frame, (cx, cy), 5 if active_dot else 4, dot_color, -1, cv2.LINE_AA)

    per_hand_text = (
        " | ".join(f"{hf.handedness}: {hf.count}" for hf in finger_result.per_hand)
        if finger_result.per_hand
        else "Show 1 or 2 hands to camera"
    )
    cv2.putText(
        frame,
        per_hand_text,
        (32, 126),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.5,
        (190, 204, 224),
        1,
        cv2.LINE_AA,
    )

    # Recognized gesture + stability pill
    stable_tag = "STABLE" if gesture_result.stable_gesture else "TRACKING"
    cv2.putText(
        frame,
        f"Gesture: {gesture_result.gesture}",
        (32, 158),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.64,
        card_accent,
        2,
        cv2.LINE_AA,
    )
    draw_rounded_rect(
        frame,
        (338, 138),
        (430, 162),
        color=(22, 34, 52) if gesture_result.stable_gesture else (24, 28, 48),
        radius=8,
        alpha=0.9,
        border_color=card_accent,
        border_thickness=1,
    )
    cv2.putText(
        frame,
        stable_tag,
        (348 if gesture_result.stable_gesture else 344, 154),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.44,
        card_accent,
        1,
        cv2.LINE_AA,
    )

    # Media control status
    media_status = "ON" if media_enabled else "OFF"
    media_color = (129, 230, 80) if media_enabled else (105, 115, 245)
    cv2.putText(
        frame,
        f"Media Control: {media_status}",
        (32, 190),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.55,
        media_color,
        2,
        cv2.LINE_AA,
    )

    if last_media_event is not None:
        age = max(0.0, time.monotonic() - last_media_event.timestamp)
        action_text = f"Last Action: {last_media_event.action} ({age:.1f}s ago)"
    else:
        action_text = "Last Action: Ready"
    cv2.putText(
        frame,
        action_text,
        (32, 218),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.48,
        (210, 220, 235),
        1,
        cv2.LINE_AA,
    )

    # Bottom bar with gesture mappings and keyboard shortcuts
    draw_rounded_rect(
        frame,
        (16, h - 70),
        (w - 16, h - 14),
        color=(13, 19, 43),
        radius=14,
        alpha=0.80,
        border_color=(99, 102, 241),
        border_thickness=1,
    )
    cv2.putText(
        frame,
        "Media Map -> ThumbsUp: Vol+  |  ThumbsDown: Vol-  |  Peace: Play/Pause  |  Fist: Mute",
        (30, h - 46),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.52,
        (235, 240, 250),
        1,
        cv2.LINE_AA,
    )
    lm_status = "ON" if show_landmarks else "OFF"
    cv2.putText(
        frame,
        f"Shortcuts -> [M] Media ({media_status})   [L] Landmarks ({lm_status})   [Q / ESC] Quit",
        (30, h - 24),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.48,
        (248, 189, 56),
        1,
        cv2.LINE_AA,
    )

    return frame
```

## `styles.css`

```css
:root {
  --bg-deep: #060919;
  --bg-navy: #0b1128;
  --bg-card: rgba(17, 24, 52, 0.72);
  --bg-card-hover: rgba(24, 33, 70, 0.9);
  --border-subtle: rgba(139, 92, 246, 0.24);
  --border-glow: rgba(167, 139, 250, 0.58);
  --text-main: #f1f5f9;
  --text-muted: #94a3b8;
  --accent-purple: #8b5cf6;
  --accent-indigo: #6366f1;
  --accent-blue: #38bdf8;
  --gradient-brand: linear-gradient(135deg, #38bdf8 0%, #6366f1 48%, #a855f7 100%);
  --shadow-card: 0 18px 45px rgba(3, 6, 20, 0.55);
  --radius-lg: 20px;
  --radius-md: 12px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background: radial-gradient(circle at top center, #17153b 0%, var(--bg-navy) 45%, var(--bg-deep) 100%);
  color: var(--text-main);
  line-height: 1.6;
  min-height: 100vh;
  overflow-x: hidden;
  position: relative;
}

.bg-orb {
  position: fixed;
  border-radius: 50%;
  filter: blur(110px);
  opacity: 0.35;
  pointer-events: none;
  z-index: 0;
  animation: orbFloat 14s ease-in-out infinite alternate;
}

.bg-orb-1 {
  width: 440px;
  height: 440px;
  background: #6d28d9;
  top: -140px;
  left: -120px;
}

.bg-orb-2 {
  width: 420px;
  height: 420px;
  background: #1d4ed8;
  bottom: 5%;
  right: -140px;
  animation-delay: -6s;
}

@keyframes orbFloat {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(26px, 22px) scale(1.06); }
}

.container {
  width: min(1140px, 92%);
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

/* Navbar */
.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(6, 9, 25, 0.78);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(139, 92, 246, 0.16);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 0;
  gap: 16px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--text-main);
  text-decoration: none;
  font-weight: 700;
  font-size: 1.05rem;
  letter-spacing: -0.01em;
}

.brand-dot {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--gradient-brand);
  box-shadow: 0 0 14px rgba(139, 92, 246, 0.9);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-links a {
  color: var(--text-muted);
  text-decoration: none;
  font-size: 0.94rem;
  font-weight: 500;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: var(--text-main);
}

/* Hero */
.hero {
  padding: 84px 0 64px;
  text-align: center;
}

.hero-content {
  max-width: 860px;
}

.pill-badge {
  display: inline-block;
  padding: 7px 16px;
  border-radius: 999px;
  background: rgba(99, 102, 241, 0.14);
  border: 1px solid rgba(139, 92, 246, 0.36);
  color: #c4b5fd;
  font-size: 0.84rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  margin-bottom: 22px;
}

.hero-title {
  font-size: clamp(2rem, 4.4vw, 3.35rem);
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -0.03em;
  margin-bottom: 20px;
}

.gradient-text {
  display: block;
  margin-top: 8px;
  background: var(--gradient-brand);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero-subtitle {
  font-size: clamp(1rem, 1.8vw, 1.15rem);
  color: var(--text-muted);
  max-width: 680px;
  margin: 0 auto 32px;
}

.hero-actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 14px;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: var(--radius-md);
  font-family: inherit;
  font-weight: 700;
  font-size: 0.95rem;
  padding: 12px 22px;
  cursor: pointer;
  text-decoration: none;
  transition: transform 0.18s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn:active {
  transform: translateY(1px);
}

.btn-primary {
  background: var(--gradient-brand);
  color: #ffffff;
  box-shadow: 0 10px 26px rgba(99, 102, 241, 0.38);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 32px rgba(139, 92, 246, 0.5);
}

.btn-ghost {
  background: rgba(15, 23, 42, 0.72);
  color: var(--text-main);
  border: 1px solid var(--border-subtle);
}

.btn-ghost:hover {
  border-color: var(--border-glow);
  transform: translateY(-2px);
}

.btn-sm {
  padding: 8px 14px;
  font-size: 0.85rem;
}

/* Sections */
.section {
  padding: 64px 0;
}

.section-alt {
  background: rgba(11, 16, 38, 0.55);
  border-top: 1px solid rgba(139, 92, 246, 0.12);
  border-bottom: 1px solid rgba(139, 92, 246, 0.12);
}

.section-header {
  text-align: center;
  max-width: 640px;
  margin: 0 auto 42px;
}

.section-tag {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--accent-blue);
  margin-bottom: 8px;
}

.section-header h2 {
  font-size: clamp(1.65rem, 3vw, 2.25rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  margin-bottom: 10px;
}

.section-header p {
  color: var(--text-muted);
}

/* Feature Cards */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
}

.feature-card {
  position: relative;
  display: flex;
  flex-direction: column;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  padding: 26px 22px 22px;
  box-shadow: var(--shadow-card);
  backdrop-filter: blur(14px);
  transition: transform 0.22s ease, border-color 0.22s ease, background 0.22s ease;
}

.feature-card:hover {
  transform: translateY(-6px);
  border-color: var(--border-glow);
  background: var(--bg-card-hover);
}

.card-icon {
  width: 48px;
  height: 48px;
  border-radius: 14px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, rgba(56, 189, 248, 0.18), rgba(139, 92, 246, 0.28));
  border: 1px solid rgba(167, 139, 250, 0.3);
  color: #c4b5fd;
  margin-bottom: 18px;
}

.card-icon svg {
  width: 24px;
  height: 24px;
}

.card-number {
  position: absolute;
  top: 22px;
  right: 22px;
  font-size: 0.85rem;
  font-weight: 800;
  color: rgba(148, 163, 184, 0.42);
}

.feature-card h3 {
  font-size: 1.24rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.card-tagline {
  font-size: 0.92rem;
  font-weight: 600;
  color: #a78bfa;
  margin-bottom: 12px;
}

.card-desc {
  font-size: 0.92rem;
  color: var(--text-muted);
  margin-bottom: 16px;
  flex-grow: 1;
}

.gesture-hints {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 20px;
  padding: 10px 12px;
  border-radius: var(--radius-md);
  background: rgba(6, 9, 25, 0.55);
  border: 1px solid rgba(99, 102, 241, 0.18);
  font-size: 0.82rem;
  color: #cbd5e1;
}

.btn-card {
  width: 100%;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.95), rgba(139, 92, 246, 0.95));
  color: #ffffff;
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.28);
}

.btn-card:hover {
  background: var(--gradient-brand);
  box-shadow: 0 10px 24px rgba(139, 92, 246, 0.45);
}

/* How It Works Pipeline */
.pipeline {
  display: flex;
  align-items: stretch;
  justify-content: space-between;
  gap: 14px;
}

.pipeline-step {
  flex: 1;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  padding: 24px 20px;
  text-align: center;
  box-shadow: var(--shadow-card);
}

.step-badge {
  width: 38px;
  height: 38px;
  margin: 0 auto 14px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 800;
  color: #ffffff;
  background: var(--gradient-brand);
  box-shadow: 0 6px 18px rgba(99, 102, 241, 0.45);
}

.pipeline-step h3 {
  font-size: 1.1rem;
  margin-bottom: 6px;
}

.pipeline-step p {
  font-size: 0.88rem;
  color: var(--text-muted);
}

.pipeline-arrow {
  display: grid;
  place-items: center;
  font-size: 1.6rem;
  font-weight: 700;
  color: #a78bfa;
  padding: 0 2px;
}

/* Team / Made By */
.team-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
}

.team-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  padding: 28px 22px;
  text-align: center;
  box-shadow: var(--shadow-card);
}

.avatar {
  width: 60px;
  height: 60px;
  margin: 0 auto 14px;
  border-radius: 18px;
  display: grid;
  place-items: center;
  font-weight: 800;
  font-size: 1.15rem;
  color: #ffffff;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
}

.avatar-alt {
  background: linear-gradient(135deg, #7c3aed, #db2777);
}

.avatar-tech {
  background: linear-gradient(135deg, #0284c7, #6366f1);
}

.team-card h3 {
  font-size: 1.12rem;
  margin-bottom: 4px;
}

.team-role {
  color: #a78bfa;
  font-weight: 600;
  font-size: 0.92rem;
  margin-bottom: 6px;
}

.team-meta {
  color: var(--text-muted);
  font-size: 0.86rem;
}

/* Footer */
.footer {
  border-top: 1px solid rgba(139, 92, 246, 0.16);
  padding: 26px 0;
  background: rgba(5, 7, 18, 0.85);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 0.88rem;
  color: var(--text-muted);
}

.footer-note {
  color: #a78bfa;
}

/* Modal */
.modal-backdrop[hidden] {
  display: none;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgba(4, 7, 18, 0.78);
  backdrop-filter: blur(8px);
  display: grid;
  place-items: center;
  padding: 20px;
}

.modal-card {
  position: relative;
  width: min(490px, 100%);
  background: #0f1633;
  border: 1px solid var(--border-glow);
  border-radius: var(--radius-lg);
  padding: 28px 24px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
}

.modal-close {
  position: absolute;
  top: 14px;
  right: 16px;
  background: transparent;
  border: none;
  color: var(--text-muted);
  font-size: 1.7rem;
  line-height: 1;
  cursor: pointer;
}

.modal-close:hover {
  color: var(--text-main);
}

.modal-card h3 {
  font-size: 1.4rem;
  margin-bottom: 8px;
}

.modal-desc {
  color: var(--text-muted);
  font-size: 0.94rem;
  margin-bottom: 16px;
}

.bat-box {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  background: rgba(6, 9, 25, 0.85);
  border: 1px solid rgba(56, 189, 248, 0.42);
  margin-bottom: 14px;
}

.bat-filename {
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 1.05rem;
  font-weight: 700;
  color: #38bdf8;
}

.py-box,
.controls-box {
  padding: 10px 14px;
  border-radius: var(--radius-md);
  background: rgba(15, 23, 42, 0.65);
  border: 1px solid rgba(139, 92, 246, 0.22);
  font-size: 0.88rem;
  margin-bottom: 12px;
}

.py-label,
.controls-label {
  display: block;
  color: var(--text-muted);
  font-size: 0.8rem;
  margin-bottom: 3px;
}

.py-box code {
  color: #c4b5fd;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}

.controls-box p {
  color: var(--text-main);
}

/* Interactive Hero Preview */
.hero-preview {
  margin: 42px auto 0;
  max-width: 820px;
  text-align: left;
  background: rgba(13, 19, 43, 0.82);
  border: 1px solid rgba(99, 102, 241, 0.34);
  border-radius: var(--radius-lg);
  box-shadow: 0 24px 60px rgba(3, 6, 20, 0.7), 0 0 0 1px rgba(56, 189, 248, 0.1) inset;
  backdrop-filter: blur(16px);
  overflow: hidden;
}

.preview-topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  padding: 12px 18px;
  background: rgba(8, 12, 30, 0.9);
  border-bottom: 1px solid rgba(99, 102, 241, 0.22);
}

.preview-dots {
  display: flex;
  gap: 7px;
}

.preview-dots span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(148, 163, 184, 0.4);
}

.preview-dots span:nth-child(1) { background: #ef4444; }
.preview-dots span:nth-child(2) { background: #f59e0b; }
.preview-dots span:nth-child(3) { background: #10b981; }

.preview-tabs {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.preview-tab {
  border: 1px solid transparent;
  background: transparent;
  color: var(--text-muted);
  font-family: inherit;
  font-size: 0.82rem;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 999px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.preview-tab:hover {
  color: var(--text-main);
  background: rgba(99, 102, 241, 0.14);
}

.preview-tab.is-active {
  color: #ffffff;
  background: rgba(99, 102, 241, 0.32);
  border-color: rgba(56, 189, 248, 0.55);
}

.preview-badge {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: #10b981;
  background: rgba(16, 185, 129, 0.12);
  border: 1px solid rgba(16, 185, 129, 0.35);
  padding: 4px 10px;
  border-radius: 999px;
}

.preview-body {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 24px;
  align-items: center;
  padding: 22px 24px;
}

.preview-hand-stage {
  display: grid;
  place-items: center;
  background: radial-gradient(circle, rgba(56, 189, 248, 0.1) 0%, rgba(6, 9, 25, 0.65) 75%);
  border: 1px solid rgba(99, 102, 241, 0.24);
  border-radius: 16px;
  padding: 8px;
}

.hand-svg {
  width: 185px;
  height: 185px;
}

.lm-node {
  fill: #e2e8f0;
  stroke: #6366f1;
  stroke-width: 1.5;
}

.lm-tip {
  fill: #38bdf8;
  stroke: #ffffff;
  animation: tipPulse 2.2s ease-in-out infinite;
}

@keyframes tipPulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.55; }
}

.preview-kicker {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: var(--accent-blue);
  margin-bottom: 6px;
}

.preview-info h3 {
  font-size: 1.28rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.preview-info p {
  font-size: 0.92rem;
  color: var(--text-muted);
  margin-bottom: 14px;
}

.preview-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.preview-pills span {
  font-size: 0.78rem;
  font-weight: 600;
  color: #e2e8f0;
  background: rgba(20, 29, 61, 0.95);
  border: 1px solid rgba(139, 92, 246, 0.35);
  padding: 5px 10px;
  border-radius: 8px;
}

/* Scroll Reveal */
.reveal-item {
  opacity: 0;
  transform: translateY(18px);
  transition: opacity 0.55s ease, transform 0.55s ease;
}

.reveal-item.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Responsive */
@media (max-width: 1024px) {
  .cards-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 780px) {
  .preview-body {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .preview-pills {
    justify-content: center;
  }

  .pipeline {
    flex-direction: column;
  }

  .pipeline-arrow {
    transform: rotate(90deg);
    padding: 4px 0;
  }

  .team-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 560px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }

  .nav-links {
    gap: 14px;
    font-size: 0.86rem;
  }

  .hero {
    padding: 58px 0 44px;
  }
}
```

## `tests/test_air_draw.py`

```python
"""Unit tests for Air Draw mode classification, color switching, smoothing, and UI."""

from __future__ import annotations

import unittest

import numpy as np

from air_draw import (
    DIVIDER_WIDTH,
    FOOTER_HEIGHT,
    HEADER_HEIGHT,
    PANEL_HEIGHT,
    PANEL_WIDTH,
    render_air_draw_frame,
)
from src.air_draw_engine import (
    COLOR_OPTIONS_BGR,
    MODE_CLEAR,
    MODE_DRAW,
    MODE_STOP,
    AirDrawEngine,
    classify_air_draw_action,
    classify_air_draw_mode,
)
from src.config import (
    INDEX_DIP,
    INDEX_MCP,
    INDEX_PIP,
    INDEX_TIP,
    MIDDLE_DIP,
    MIDDLE_MCP,
    MIDDLE_PIP,
    MIDDLE_TIP,
    PINKY_DIP,
    PINKY_MCP,
    PINKY_PIP,
    PINKY_TIP,
    RING_DIP,
    RING_MCP,
    RING_PIP,
    RING_TIP,
    THUMB_CMC,
    THUMB_IP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.hand_detector import DetectedHand


def make_pose_hand(
    thumb: bool = False,
    index: bool = False,
    middle: bool = False,
    ring: bool = False,
    pinky: bool = False,
    shift_x: float = 0.0,
    shift_y: float = 0.0,
    width: int = 1280,
    height: int = 720,
) -> DetectedHand:
    """Create a synthetic DetectedHand with configurable finger extension and offset."""
    pts = np.zeros((21, 2), dtype=np.float32)

    pts[WRIST] = [300, 420]
    pts[THUMB_CMC] = [260, 395]
    pts[THUMB_MCP] = [235, 360]
    pts[INDEX_MCP] = [265, 300]
    pts[MIDDLE_MCP] = [300, 290]
    pts[RING_MCP] = [335, 300]
    pts[PINKY_MCP] = [368, 315]

    if thumb:
        pts[THUMB_IP] = [205, 330]
        pts[THUMB_TIP] = [175, 300]
    else:
        pts[THUMB_IP] = [265, 345]
        pts[THUMB_TIP] = [295, 340]

    finger_specs = (
        (index, INDEX_MCP, INDEX_PIP, INDEX_DIP, INDEX_TIP, 265),
        (middle, MIDDLE_MCP, MIDDLE_PIP, MIDDLE_DIP, MIDDLE_TIP, 300),
        (ring, RING_MCP, RING_PIP, RING_DIP, RING_TIP, 335),
        (pinky, PINKY_MCP, PINKY_PIP, PINKY_DIP, PINKY_TIP, 368),
    )
    for is_up, mcp, pip, dip, tip, x in finger_specs:
        base_y = pts[mcp][1]
        if is_up:
            pts[pip] = [x, base_y - 45]
            pts[dip] = [x, base_y - 80]
            pts[tip] = [x, base_y - 115]
        else:
            pts[pip] = [x, base_y - 25]
            pts[dip] = [x, base_y + 10]
            pts[tip] = [x, base_y + 35]

    pts[:, 0] += shift_x * width
    pts[:, 1] += shift_y * height

    norm_landmarks = np.zeros((21, 3), dtype=np.float32)
    norm_landmarks[:, 0] = pts[:, 0] / width
    norm_landmarks[:, 1] = pts[:, 1] / height

    return DetectedHand(
        landmarks=norm_landmarks,
        pixel_landmarks=pts.astype(np.int32),
        handedness="Right",
        score=0.95,
        raw_landmarks=[],
    )


class TestAirDraw(unittest.TestCase):
    """Verify Air Draw modes, color switching, smoothing, right-direction mapping, and UI."""

    def test_classify_air_draw_mode_and_colors(self) -> None:
        self.assertEqual(classify_air_draw_mode((False, True, False, False, False)), MODE_DRAW)
        self.assertEqual(classify_air_draw_mode((True, True, False, False, False)), MODE_DRAW)
        self.assertEqual(classify_air_draw_mode((True, True, True, True, True)), MODE_CLEAR)
        self.assertEqual(classify_air_draw_mode((False, False, False, False, False)), MODE_STOP)
        self.assertEqual(classify_air_draw_mode((True, False, False, False, False)), MODE_STOP)

        self.assertEqual(
            classify_air_draw_action((False, True, True, False, False)),
            (MODE_STOP, "BLUE"),
        )
        self.assertEqual(
            classify_air_draw_action((False, True, True, True, False)),
            (MODE_STOP, "RED"),
        )
        self.assertEqual(
            classify_air_draw_action((True, True, True, False, False)),
            (MODE_STOP, "RED"),
        )

    def test_color_switching_and_drawing_moves_right(self) -> None:
        engine = AirDrawEngine(color_hold_frames=2, brush_thickness=12)

        # 2 fingers up -> switches color to BLUE
        two_fingers = make_pose_hand(index=True, middle=True)
        engine.update([two_fingers], timestamp_sec=1.00)
        state_blue = engine.update([two_fingers], timestamp_sec=1.03)
        self.assertEqual(state_blue.mode, MODE_STOP)
        self.assertEqual(state_blue.color_name, "BLUE")

        # Draw moving hand right -> cursor_board x increases and BLUE pixels appear
        xs = []
        for i in range(5):
            hand = make_pose_hand(index=True, shift_x=0.05 * i)
            st = engine.update([hand], timestamp_sec=1.10 + i * 0.03)
            self.assertEqual(st.mode, MODE_DRAW)
            self.assertIsNotNone(st.cursor_board)
            xs.append(st.cursor_board[0])

        self.assertGreater(xs[-1], xs[0])
        blue_bgr = np.array(COLOR_OPTIONS_BGR["BLUE"], dtype=np.uint8)
        self.assertTrue(np.any(np.all(engine.canvas == blue_bgr, axis=-1)))

        # 3 fingers up -> switches color to RED
        three_fingers = make_pose_hand(index=True, middle=True, ring=True)
        engine.update([three_fingers], timestamp_sec=1.30)
        state_red = engine.update([three_fingers], timestamp_sec=1.33)
        self.assertEqual(state_red.mode, MODE_STOP)
        self.assertEqual(state_red.color_name, "RED")

        # Draw with RED
        for i in range(4):
            hand = make_pose_hand(index=True, shift_x=0.25 + 0.04 * i, shift_y=0.10)
            engine.update([hand], timestamp_sec=1.40 + i * 0.03)
        red_bgr = np.array(COLOR_OPTIONS_BGR["RED"], dtype=np.uint8)
        self.assertTrue(np.any(np.all(engine.canvas == red_bgr, axis=-1)))

    def test_clear_and_stop_workflow(self) -> None:
        engine = AirDrawEngine(clear_hold_frames=3, clear_cooldown_sec=0.5)
        empty_canvas = engine.canvas.copy()

        for i in range(4):
            hand = make_pose_hand(index=True, shift_x=0.05 * i)
            engine.update([hand], timestamp_sec=1.0 + i * 0.03)
        self.assertFalse(np.array_equal(engine.canvas, empty_canvas))
        snapshot = engine.canvas.copy()

        # Fist and Thumb up -> STOP without modifying board
        self.assertEqual(engine.update([make_pose_hand()], timestamp_sec=1.2).mode, MODE_STOP)
        self.assertEqual(
            engine.update([make_pose_hand(thumb=True)], timestamp_sec=1.23).mode, MODE_STOP
        )
        self.assertTrue(np.array_equal(engine.canvas, snapshot))

        # 5 fingers open -> CLEAR
        open_hand = make_pose_hand(thumb=True, index=True, middle=True, ring=True, pinky=True)
        engine.update([open_hand], timestamp_sec=1.30)
        engine.update([open_hand], timestamp_sec=1.33)
        s3 = engine.update([open_hand], timestamp_sec=1.36)
        self.assertEqual(s3.mode, MODE_CLEAR)
        self.assertTrue(s3.just_cleared)
        self.assertTrue(np.array_equal(engine.canvas, empty_canvas))

    def test_no_hand_resets_to_stop(self) -> None:
        engine = AirDrawEngine()
        state = engine.update([], timestamp_sec=1.0)
        self.assertEqual(state.mode, MODE_STOP)
        self.assertFalse(state.hand_detected)
        self.assertIsNone(state.cursor_norm)

    def test_render_air_draw_frame_side_by_side_shape(self) -> None:
        engine = AirDrawEngine(board_width=PANEL_WIDTH, board_height=PANEL_HEIGHT)
        cam_frame = np.zeros((720, 1280, 3), dtype=np.uint8)
        for hand in (
            make_pose_hand(index=True),
            make_pose_hand(index=True, middle=True),
            make_pose_hand(thumb=True, index=True, middle=True, ring=True, pinky=True),
            make_pose_hand(),
        ):
            state = engine.update([hand], timestamp_sec=1.0, cam_shape=(720, 1280))
            out = render_air_draw_frame(cam_frame, engine, state, fps=30.0)
            self.assertEqual(
                out.shape,
                (HEADER_HEIGHT + PANEL_HEIGHT + FOOTER_HEIGHT, PANEL_WIDTH * 2 + DIVIDER_WIDTH, 3),
            )


if __name__ == "__main__":
    unittest.main()
```

## `tests/test_air_mouse.py`

```python
"""Unit tests for Air Mouse mode classification, smoothing, click debouncing, and UI."""

from __future__ import annotations

import unittest

import numpy as np

from air_mouse import (
    FOOTER_HEIGHT,
    HEADER_HEIGHT,
    VIEW_HEIGHT,
    VIEW_WIDTH,
    render_air_mouse_frame,
)
from src.air_mouse_engine import (
    MODE_CLICK,
    MODE_MOVE,
    MODE_PAUSE,
    MODE_RIGHT_CLICK,
    AirMouseEngine,
    classify_air_mouse_mode,
)
from src.config import (
    INDEX_DIP,
    INDEX_MCP,
    INDEX_PIP,
    INDEX_TIP,
    MIDDLE_DIP,
    MIDDLE_MCP,
    MIDDLE_PIP,
    MIDDLE_TIP,
    PINKY_DIP,
    PINKY_MCP,
    PINKY_PIP,
    PINKY_TIP,
    RING_DIP,
    RING_MCP,
    RING_PIP,
    RING_TIP,
    THUMB_CMC,
    THUMB_IP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.hand_detector import DetectedHand


class FakeMouseBackend:
    """In-memory mouse backend for deterministic unit testing."""

    def __init__(self, width: int = 1920, height: int = 1080) -> None:
        self._size = (width, height)
        self.moves: list[tuple[int, int]] = []
        self.left_clicks = 0
        self.right_clicks = 0

    def screen_size(self) -> tuple[int, int]:
        return self._size

    def move_to(self, x: int, y: int) -> None:
        self.moves.append((x, y))

    def left_click(self) -> None:
        self.left_clicks += 1

    def right_click(self) -> None:
        self.right_clicks += 1


def make_pose_hand(
    thumb: bool = False,
    index: bool = False,
    middle: bool = False,
    ring: bool = False,
    pinky: bool = False,
    shift_x: float = 0.0,
    shift_y: float = 0.0,
    width: int = 1280,
    height: int = 720,
) -> DetectedHand:
    """Create a synthetic DetectedHand with configurable finger extension and offset."""
    pts = np.zeros((21, 2), dtype=np.float32)

    pts[WRIST] = [300, 420]
    pts[THUMB_CMC] = [260, 395]
    pts[THUMB_MCP] = [235, 360]
    pts[INDEX_MCP] = [265, 300]
    pts[MIDDLE_MCP] = [300, 290]
    pts[RING_MCP] = [335, 300]
    pts[PINKY_MCP] = [368, 315]

    if thumb:
        pts[THUMB_IP] = [205, 330]
        pts[THUMB_TIP] = [175, 300]
    else:
        pts[THUMB_IP] = [265, 345]
        pts[THUMB_TIP] = [295, 340]

    finger_specs = (
        (index, INDEX_MCP, INDEX_PIP, INDEX_DIP, INDEX_TIP, 265),
        (middle, MIDDLE_MCP, MIDDLE_PIP, MIDDLE_DIP, MIDDLE_TIP, 300),
        (ring, RING_MCP, RING_PIP, RING_DIP, RING_TIP, 335),
        (pinky, PINKY_MCP, PINKY_PIP, PINKY_DIP, PINKY_TIP, 368),
    )
    for is_up, mcp, pip, dip, tip, x in finger_specs:
        base_y = pts[mcp][1]
        if is_up:
            pts[pip] = [x, base_y - 45]
            pts[dip] = [x, base_y - 80]
            pts[tip] = [x, base_y - 115]
        else:
            pts[pip] = [x, base_y - 25]
            pts[dip] = [x, base_y + 10]
            pts[tip] = [x, base_y + 35]

    pts[:, 0] += shift_x * width
    pts[:, 1] += shift_y * height

    norm_landmarks = np.zeros((21, 3), dtype=np.float32)
    norm_landmarks[:, 0] = pts[:, 0] / width
    norm_landmarks[:, 1] = pts[:, 1] / height

    return DetectedHand(
        landmarks=norm_landmarks,
        pixel_landmarks=pts.astype(np.int32),
        handedness="Right",
        score=0.95,
        raw_landmarks=[],
    )


class TestAirMouse(unittest.TestCase):
    """Verify Air Mouse gestures, smooth motion, clicks, pause, and UI rendering."""

    def test_classify_air_mouse_mode(self) -> None:
        self.assertEqual(classify_air_mouse_mode((False, True, False, False, False)), MODE_MOVE)
        self.assertEqual(classify_air_mouse_mode((True, True, False, False, False)), MODE_MOVE)
        self.assertEqual(classify_air_mouse_mode((False, True, True, False, False)), MODE_CLICK)
        self.assertEqual(
            classify_air_mouse_mode((False, True, True, True, False)),
            MODE_RIGHT_CLICK,
        )
        self.assertEqual(
            classify_air_mouse_mode((True, True, True, False, False)),
            MODE_RIGHT_CLICK,
        )
        self.assertEqual(classify_air_mouse_mode((True, True, True, True, True)), MODE_PAUSE)
        self.assertEqual(classify_air_mouse_mode((False, False, False, False, False)), MODE_PAUSE)

    def test_smooth_movement_and_deadzone(self) -> None:
        mouse = FakeMouseBackend(1920, 1080)
        engine = AirMouseEngine(mouse=mouse, deadzone_px=4.0)

        # Move finger steadily to the right
        for i in range(6):
            st = engine.update([make_pose_hand(index=True, shift_x=0.06 * i)], timestamp_sec=1.0 + i * 0.03)
            self.assertEqual(st.mode, MODE_MOVE)

        self.assertGreaterEqual(len(mouse.moves), 3)
        self.assertGreater(mouse.moves[-1][0], mouse.moves[0][0])

        # Let EMA settle at shift_x=0.30, then verify tiny micro-jitter (< deadzone) is ignored
        for k in range(15):
            engine.update([make_pose_hand(index=True, shift_x=0.30)], timestamp_sec=1.20 + k * 0.03)
        prev_count = len(mouse.moves)
        engine.update([make_pose_hand(index=True, shift_x=0.3002)], timestamp_sec=1.70)
        self.assertEqual(len(mouse.moves), prev_count)

    def test_left_and_right_clicks_are_debounced(self) -> None:
        mouse = FakeMouseBackend()
        engine = AirMouseEngine(mouse=mouse, click_hold_frames=2, click_cooldown_sec=0.5)

        # Hold Index + Middle -> fires exactly 1 Left Click
        two = make_pose_hand(index=True, middle=True)
        s1 = engine.update([two], timestamp_sec=1.00)
        s2 = engine.update([two], timestamp_sec=1.03)
        s3 = engine.update([two], timestamp_sec=1.06)
        self.assertIsNone(s1.action_fired)
        self.assertEqual(s2.action_fired, "LEFT_CLICK")
        self.assertIsNone(s3.action_fired)
        self.assertEqual(mouse.left_clicks, 1)

        # Release back to MOVE, then hold 3 fingers after cooldown -> fires 1 Right Click
        engine.update([make_pose_hand(index=True)], timestamp_sec=1.20)
        three = make_pose_hand(index=True, middle=True, ring=True)
        engine.update([three], timestamp_sec=1.60)
        r2 = engine.update([three], timestamp_sec=1.63)
        r3 = engine.update([three], timestamp_sec=1.66)
        self.assertEqual(r2.mode, MODE_RIGHT_CLICK)
        self.assertEqual(r2.action_fired, "RIGHT_CLICK")
        self.assertIsNone(r3.action_fired)
        self.assertEqual(mouse.right_clicks, 1)

    def test_pause_on_five_fingers_and_no_hand(self) -> None:
        mouse = FakeMouseBackend()
        engine = AirMouseEngine(mouse=mouse)

        engine.update([make_pose_hand(index=True, shift_x=0.1)], timestamp_sec=1.0)
        moves_before = len(mouse.moves)

        open_hand = make_pose_hand(thumb=True, index=True, middle=True, ring=True, pinky=True, shift_x=0.4)
        st_pause = engine.update([open_hand], timestamp_sec=1.05)
        self.assertEqual(st_pause.mode, MODE_PAUSE)
        self.assertEqual(len(mouse.moves), moves_before)

        st_none = engine.update([], timestamp_sec=1.10)
        self.assertEqual(st_none.mode, MODE_PAUSE)
        self.assertFalse(st_none.hand_detected)

    def test_render_air_mouse_frame_shape(self) -> None:
        mouse = FakeMouseBackend()
        engine = AirMouseEngine(mouse=mouse)
        cam_frame = np.zeros((720, 1280, 3), dtype=np.uint8)
        for hand, flash in (
            (make_pose_hand(index=True), None),
            (make_pose_hand(index=True, middle=True), "LEFT CLICKED!"),
            (make_pose_hand(index=True, middle=True, ring=True), "RIGHT CLICKED!"),
            (make_pose_hand(thumb=True, index=True, middle=True, ring=True, pinky=True), None),
        ):
            state = engine.update([hand], timestamp_sec=1.0)
            out = render_air_mouse_frame(cam_frame, engine, state, fps=30.0, flash_text=flash)
            self.assertEqual(out.shape, (HEADER_HEIGHT + VIEW_HEIGHT + FOOTER_HEIGHT, VIEW_WIDTH, 3))


if __name__ == "__main__":
    unittest.main()
```

## `tests/test_desktop_session.py`

```python
"""Unit and smoke tests for DesktopSession and GestureStudioApp."""

from __future__ import annotations

from pathlib import Path
import tempfile
import tkinter as tk
import unittest

import numpy as np

from app import GestureStudioApp, _fit_size
from src.config import (
    INDEX_DIP,
    INDEX_MCP,
    INDEX_PIP,
    INDEX_TIP,
    MIDDLE_DIP,
    MIDDLE_MCP,
    MIDDLE_PIP,
    MIDDLE_TIP,
    PINKY_DIP,
    PINKY_MCP,
    PINKY_PIP,
    PINKY_TIP,
    RING_DIP,
    RING_MCP,
    RING_PIP,
    RING_TIP,
    THUMB_CMC,
    THUMB_IP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.desktop_session import (
    MODE_3D_OBJECT,
    MODE_AIR_DRAW,
    MODE_AIR_MOUSE,
    MODE_FINGER_COUNTING,
    DesktopSession,
)
from src.hand_detector import DetectedHand


class _FakeMouse:
    def __init__(self) -> None:
        self.moves: list[tuple[int, int]] = []
        self.left_clicks = 0
        self.right_clicks = 0

    def screen_size(self) -> tuple[int, int]:
        return (1920, 1080)

    def move_to(self, x: int, y: int) -> None:
        self.moves.append((x, y))

    def left_click(self) -> None:
        self.left_clicks += 1

    def right_click(self) -> None:
        self.right_clicks += 1


class _FakeDetector:
    def __init__(self, hands: list[DetectedHand] | None = None) -> None:
        self.hands = hands or []
        self.closed = False

    def detect(self, frame_bgr: np.ndarray, timestamp_ms: int) -> list[DetectedHand]:
        return list(self.hands)

    def draw_hands(self, frame_bgr: np.ndarray, hands: list[DetectedHand]) -> np.ndarray:
        return frame_bgr.copy()

    def close(self) -> None:
        self.closed = True


def _make_hand(index: bool = True, middle: bool = False) -> DetectedHand:
    coords = np.zeros((21, 3), dtype=np.float32)
    coords[WRIST] = [0.50, 0.82, 0.0]
    coords[THUMB_CMC] = [0.44, 0.76, 0.0]
    coords[THUMB_MCP] = [0.40, 0.68, 0.0]
    coords[THUMB_IP] = [0.44, 0.66, 0.0]
    coords[THUMB_TIP] = [0.48, 0.66, 0.0]

    specs = (
        (INDEX_MCP, INDEX_PIP, INDEX_DIP, INDEX_TIP, 0.45, index),
        (MIDDLE_MCP, MIDDLE_PIP, MIDDLE_DIP, MIDDLE_TIP, 0.50, middle),
        (RING_MCP, RING_PIP, RING_DIP, RING_TIP, 0.55, False),
        (PINKY_MCP, PINKY_PIP, PINKY_DIP, PINKY_TIP, 0.60, False),
    )
    for mcp, pip, dip, tip, x, is_up in specs:
        coords[mcp] = [x, 0.56, 0.0]
        if is_up:
            coords[pip] = [x, 0.43, 0.0]
            coords[dip] = [x, 0.34, 0.0]
            coords[tip] = [x, 0.25, 0.0]
        else:
            coords[pip] = [x, 0.52, 0.0]
            coords[dip] = [x, 0.61, 0.0]
            coords[tip] = [x, 0.66, 0.0]

    px = np.column_stack(
        [(coords[:, 0] * 1280).astype(np.int32), (coords[:, 1] * 720).astype(np.int32)]
    )
    return DetectedHand(
        landmarks=coords,
        pixel_landmarks=px,
        handedness="Right",
        score=0.98,
        raw_landmarks=[],
    )


class TestDesktopSession(unittest.TestCase):
    """Verify unified session mode switching, frame rendering, and UI helpers."""

    def test_all_modes_process_frames_and_switch_cleanly(self) -> None:
        fake_det = _FakeDetector([_make_hand(index=True, middle=False)])
        fake_mouse = _FakeMouse()
        session = DesktopSession(
            initial_mode=MODE_FINGER_COUNTING,
            mirror=False,
            media_enabled=False,
            mouse_backend=fake_mouse,
            detector=fake_det,
        )
        frame = np.zeros((480, 640, 3), dtype=np.uint8)

        snap_fc = session.process_frame(frame, now=1.0)
        self.assertEqual(snap_fc.mode, MODE_FINGER_COUNTING)
        self.assertIn("1 / 10", snap_fc.primary_metric)
        self.assertEqual(snap_fc.frame_bgr.shape, (480, 640, 3))

        session.set_mode(MODE_AIR_DRAW)
        session.set_draw_color("RED")
        snap_draw = session.process_frame(frame, now=1.1)
        self.assertEqual(snap_draw.mode, MODE_AIR_DRAW)
        self.assertEqual(snap_draw.draw_color, "RED")
        self.assertIn("DRAW", snap_draw.primary_metric)
        self.assertEqual(snap_draw.frame_bgr.shape[2], 3)

        with tempfile.TemporaryDirectory() as tmp_dir:
            saved = session.save_drawing(tmp_dir)
            self.assertTrue(Path(saved).exists())

        session.set_mode(MODE_AIR_MOUSE)
        snap_mouse = session.process_frame(frame, now=1.2)
        self.assertEqual(snap_mouse.mode, MODE_AIR_MOUSE)
        self.assertIn("MOVE", snap_mouse.primary_metric)
        self.assertEqual(len(fake_mouse.moves), 1)

        session.set_mode(MODE_3D_OBJECT)
        session.set_3d_shape("DIAMOND")
        snap_3d = session.process_frame(frame, now=1.3)
        self.assertEqual(snap_3d.mode, MODE_3D_OBJECT)
        self.assertIn("DIAMOND", snap_3d.secondary_metric)
        self.assertEqual(snap_3d.frame_bgr.shape, (480, 640, 3))

    def test_invalid_mode_raises_value_error(self) -> None:
        session = DesktopSession(detector=_FakeDetector())
        with self.assertRaises(ValueError):
            session.set_mode("unknown_mode")

    def test_fit_size_preserves_aspect_ratio(self) -> None:
        w, h = _fit_size(1280, 720, 640, 480)
        self.assertEqual((w, h), (640, 360))

    def test_tkinter_app_initializes_and_switches_modes(self) -> None:
        try:
            root = tk.Tk()
        except tk.TclError as exc:
            self.skipTest(f"Tk display unavailable: {exc}")
            return

        root.withdraw()
        app = GestureStudioApp(root, camera_index=0, initial_mode=MODE_FINGER_COUNTING)
        app._select_mode(MODE_AIR_DRAW)
        app._select_mode(MODE_AIR_MOUSE)
        app._select_mode(MODE_3D_OBJECT)
        app._on_close()
```

## `tests/test_gesture_logic.py`

```python
"""Unit and integration tests for the AI-Based Hand Gesture Recognition System."""

from __future__ import annotations

import unittest

import numpy as np

from src.config import (
    INDEX_DIP,
    INDEX_MCP,
    INDEX_PIP,
    INDEX_TIP,
    MIDDLE_DIP,
    MIDDLE_MCP,
    MIDDLE_PIP,
    MIDDLE_TIP,
    PINKY_DIP,
    PINKY_MCP,
    PINKY_PIP,
    PINKY_TIP,
    RING_DIP,
    RING_MCP,
    RING_PIP,
    RING_TIP,
    THUMB_CMC,
    THUMB_IP,
    THUMB_MCP,
    THUMB_TIP,
    WRIST,
)
from src.finger_counter import count_fingers, count_hand_fingers
from src.gesture_recognizer import GestureRecognizer, classify_hand_gesture
from src.hand_detector import DetectedHand, HandDetector
from src.media_controller import MediaController
from src.ui_overlay import draw_hand_annotations, render_hud


def make_synthetic_hand_points(
    thumb: bool = False,
    index: bool = False,
    middle: bool = False,
    ring: bool = False,
    pinky: bool = False,
    thumb_direction: str = "side",
) -> np.ndarray:
    """Create plausible 2D pixel landmarks (21, 2) for a hand pose."""
    pts = np.zeros((21, 2), dtype=np.float32)

    # Palm anchor landmarks (wrist at bottom, knuckles above)
    pts[WRIST] = [300, 420]
    pts[THUMB_CMC] = [260, 395]
    pts[THUMB_MCP] = [235, 360]
    pts[INDEX_MCP] = [265, 300]
    pts[MIDDLE_MCP] = [300, 290]
    pts[RING_MCP] = [335, 300]
    pts[PINKY_MCP] = [368, 315]

    # Thumb pose
    if thumb:
        if thumb_direction == "up":
            pts[THUMB_CMC] = [270, 380]
            pts[THUMB_MCP] = [265, 330]
            pts[THUMB_IP] = [265, 285]
            pts[THUMB_TIP] = [265, 240]
        elif thumb_direction == "down":
            pts[THUMB_CMC] = [270, 360]
            pts[THUMB_MCP] = [265, 410]
            pts[THUMB_IP] = [265, 455]
            pts[THUMB_TIP] = [265, 500]
        else:
            pts[THUMB_IP] = [205, 330]
            pts[THUMB_TIP] = [175, 300]
    else:
        # Folded across palm
        pts[THUMB_IP] = [265, 345]
        pts[THUMB_TIP] = [295, 340]

    finger_specs = (
        (index, INDEX_MCP, INDEX_PIP, INDEX_DIP, INDEX_TIP, 265),
        (middle, MIDDLE_MCP, MIDDLE_PIP, MIDDLE_DIP, MIDDLE_TIP, 300),
        (ring, RING_MCP, RING_PIP, RING_DIP, RING_TIP, 335),
        (pinky, PINKY_MCP, PINKY_PIP, PINKY_DIP, PINKY_TIP, 368),
    )

    for is_up, mcp, pip, dip, tip, x in finger_specs:
        base_y = pts[mcp][1]
        if is_up:
            pts[pip] = [x, base_y - 45]
            pts[dip] = [x, base_y - 80]
            pts[tip] = [x, base_y - 115]
        else:
            # Curled back toward wrist
            pts[pip] = [x, base_y - 25]
            pts[dip] = [x, base_y + 10]
            pts[tip] = [x, base_y + 35]

    return pts


def make_detected_hand(
    points: np.ndarray, handedness: str = "Right"
) -> DetectedHand:
    """Wrap 2D pixel landmarks into a DetectedHand object."""
    norm = np.zeros((21, 3), dtype=np.float32)
    norm[:, :2] = points / np.array([1280.0, 720.0], dtype=np.float32)
    return DetectedHand(
        landmarks=norm,
        pixel_landmarks=points.astype(np.int32),
        handedness=handedness,
        score=0.98,
        raw_landmarks=[],
    )


class TestFingerCounting(unittest.TestCase):
    def test_single_hand_counts_0_to_5(self) -> None:
        combos = [
            (0, (False, False, False, False, False)),
            (1, (False, True, False, False, False)),
            (2, (False, True, True, False, False)),
            (3, (False, True, True, True, False)),
            (4, (False, True, True, True, True)),
            (5, (True, True, True, True, True)),
        ]
        for expected_count, flags in combos:
            pts = make_synthetic_hand_points(*flags)
            result = count_hand_fingers(pts)
            self.assertEqual(result, flags, msg=f"Failed for expected {expected_count}")

    def test_two_hands_count_1_to_10(self) -> None:
        for total in range(1, 11):
            left_count = min(5, total)
            right_count = total - left_count
            left_flags = tuple(i < left_count for i in range(5))
            right_flags = tuple(i < right_count for i in range(5))

            hands = [make_detected_hand(make_synthetic_hand_points(*left_flags), "Left")]
            if right_count > 0:
                hands.append(
                    make_detected_hand(make_synthetic_hand_points(*right_flags), "Right")
                )

            result = count_fingers(hands)
            self.assertEqual(result.total_fingers, total)


class TestGestureRecognition(unittest.TestCase):
    def test_basic_gestures(self) -> None:
        self.assertEqual(
            classify_hand_gesture(make_synthetic_hand_points()),
            "FIST",
        )
        self.assertEqual(
            classify_hand_gesture(
                make_synthetic_hand_points(True, True, True, True, True)
            ),
            "OPEN_PALM",
        )
        self.assertEqual(
            classify_hand_gesture(make_synthetic_hand_points(index=True)),
            "POINT",
        )
        self.assertEqual(
            classify_hand_gesture(make_synthetic_hand_points(index=True, middle=True)),
            "PEACE",
        )
        self.assertEqual(
            classify_hand_gesture(
                make_synthetic_hand_points(thumb=True, thumb_direction="up")
            ),
            "THUMBS_UP",
        )
        self.assertEqual(
            classify_hand_gesture(
                make_synthetic_hand_points(thumb=True, thumb_direction="down")
            ),
            "THUMBS_DOWN",
        )
        self.assertEqual(
            classify_hand_gesture(make_synthetic_hand_points(index=True, pinky=True)),
            "ROCK",
        )

    def test_ok_and_pinch_gestures(self) -> None:
        ok_pts = make_synthetic_hand_points(middle=True, ring=True, pinky=True)
        # Touch thumb tip and index tip above index MCP
        ok_pts[THUMB_TIP] = [255, 255]
        ok_pts[INDEX_TIP] = [260, 258]
        self.assertEqual(classify_hand_gesture(ok_pts), "OK")

        pinch_pts = make_synthetic_hand_points()
        pinch_pts[THUMB_TIP] = [255, 220]
        pinch_pts[INDEX_TIP] = [260, 222]
        self.assertEqual(classify_hand_gesture(pinch_pts), "PINCH")

    def test_stability_filter(self) -> None:
        recognizer = GestureRecognizer(stability_frames=3)
        peace_hand = [
            make_detected_hand(make_synthetic_hand_points(index=True, middle=True))
        ]
        fist_hand = [make_detected_hand(make_synthetic_hand_points())]

        self.assertIsNone(recognizer.recognize(peace_hand).stable_gesture)
        self.assertIsNone(recognizer.recognize(peace_hand).stable_gesture)
        self.assertEqual(recognizer.recognize(peace_hand).stable_gesture, "PEACE")

        # Switching gesture resets streak
        self.assertIsNone(recognizer.recognize(fist_hand).stable_gesture)


class TestMediaController(unittest.TestCase):
    def test_volume_and_toggle_controls(self) -> None:
        now = [0.0]
        sent: list[str] = []

        def fake_sender(action: str) -> bool:
            sent.append(action)
            return True

        controller = MediaController(
            enabled=True,
            volume_cooldown=0.25,
            toggle_cooldown=1.0,
            action_sender=fake_sender,
            clock=lambda: now[0],
        )

        # Volume up repeats only after cooldown
        self.assertIsNotNone(controller.process_gesture("THUMBS_UP"))
        self.assertIsNone(controller.process_gesture("THUMBS_UP"))
        now[0] = 0.3
        self.assertIsNotNone(controller.process_gesture("THUMBS_UP"))

        # Play/pause is edge-triggered while held
        now[0] = 1.0
        self.assertIsNotNone(controller.process_gesture("PEACE"))
        now[0] = 3.0
        self.assertIsNone(controller.process_gesture("PEACE"))  # still held
        controller.process_gesture("OPEN_PALM")  # release
        now[0] = 3.1
        self.assertIsNotNone(controller.process_gesture("PEACE"))

        # Mute via FIST
        now[0] = 5.0
        self.assertIsNotNone(controller.process_gesture("FIST"))

        self.assertEqual(
            sent,
            ["VOLUME_UP", "VOLUME_UP", "PLAY_PAUSE", "PLAY_PAUSE", "MUTE"],
        )

    def test_disable_toggle(self) -> None:
        sent: list[str] = []
        controller = MediaController(
            enabled=True,
            action_sender=lambda a: sent.append(a) or True,
        )
        controller.toggle_enabled()
        self.assertFalse(controller.enabled)
        self.assertIsNone(controller.process_gesture("THUMBS_DOWN"))
        self.assertEqual(sent, [])


class TestMediaPipeTasksIntegration(unittest.TestCase):
    def test_detector_and_hud_render_on_blank_frame(self) -> None:
        frame = np.zeros((720, 1280, 3), dtype=np.uint8)
        with HandDetector() as detector:
            hands = detector.detect(frame, timestamp_ms=0)
            self.assertEqual(hands, [])

            finger_result = count_fingers(hands)
            recognizer = GestureRecognizer()
            gesture_result = recognizer.recognize(hands, finger_result)

            rendered = detector.draw_hands(frame, hands)
            draw_hand_annotations(rendered, hands, finger_result, gesture_result)
            render_hud(
                rendered,
                fps=30.0,
                finger_result=finger_result,
                gesture_result=gesture_result,
                media_enabled=True,
                last_media_event=None,
                show_landmarks=True,
            )
            self.assertEqual(rendered.shape, frame.shape)


if __name__ == "__main__":
    unittest.main()
```

## `tests/test_object_3d.py`

```python
"""Unit tests for AR 3D Object Control engine, projection, and rendering."""

from __future__ import annotations

import unittest

import numpy as np

from src.object_3d_engine import (
    MODE_LOCK,
    MODE_MOVE,
    MODE_RESET,
    MODE_ROTATE,
    MODE_SHAPE,
    MODE_ZOOM,
    Object3DEngine,
    classify_3d_mode,
    render_3d_object_frame,
)
from tests.test_air_draw import make_pose_hand


class TestObject3D(unittest.TestCase):
    """Verify 3D gesture mode classification, rotation, zoom, pan, shape cycling, and HUD."""

    def test_classify_3d_mode(self) -> None:
        self.assertEqual(classify_3d_mode((False, True, False, False, False)), MODE_ROTATE)
        self.assertEqual(classify_3d_mode((False, True, False, False, False), pinch_ratio=0.30), MODE_ZOOM)
        self.assertEqual(classify_3d_mode((True, True, False, False, False)), MODE_ZOOM)
        self.assertEqual(classify_3d_mode((False, True, True, False, False)), MODE_MOVE)
        self.assertEqual(classify_3d_mode((False, True, True, True, False)), MODE_SHAPE)
        self.assertEqual(classify_3d_mode((True, True, True, True, True)), MODE_RESET)
        self.assertEqual(classify_3d_mode((False, False, False, False, False)), MODE_LOCK)

    def test_rotate_move_zoom_shape_and_reset(self) -> None:
        engine = Object3DEngine(initial_shape="CUBE", auto_spin=False)
        initial_yaw = engine.yaw_deg

        # 1 finger moving right -> increases yaw
        for i in range(4):
            st = engine.update([make_pose_hand(index=True, shift_x=0.06 * i)], timestamp_sec=1.0 + i * 0.03)
            self.assertEqual(st.mode, MODE_ROTATE)
        self.assertNotAlmostEqual(engine.yaw_deg, initial_yaw, places=1)

        # 2 fingers moving right -> pans center_norm[0]
        cx_before = engine.center_norm[0]
        for i in range(4):
            st_move = engine.update(
                [make_pose_hand(index=True, middle=True, shift_x=0.05 * i)],
                timestamp_sec=1.2 + i * 0.03,
            )
            self.assertEqual(st_move.mode, MODE_MOVE)
        self.assertGreater(engine.center_norm[0], cx_before)

        # Thumb + Index -> ZOOM updates scale
        st_zoom = engine.update([make_pose_hand(thumb=True, index=True)], timestamp_sec=1.4)
        self.assertEqual(st_zoom.mode, MODE_ZOOM)
        self.assertIsNotNone(st_zoom.pinch_norm)

        # 3 fingers held 3 frames -> switches shape to PYRAMID
        three = make_pose_hand(index=True, middle=True, ring=True)
        for i in range(3):
            st_shape = engine.update([three], timestamp_sec=1.5 + i * 0.03)
        self.assertTrue(st_shape.shape_changed)
        self.assertEqual(engine.shape_name, "PYRAMID")

        # 5 fingers held 4 frames -> resets transform
        five = make_pose_hand(thumb=True, index=True, middle=True, ring=True, pinky=True)
        for i in range(4):
            st_reset = engine.update([five], timestamp_sec=2.0 + i * 0.03)
        self.assertTrue(st_reset.just_reset)
        self.assertAlmostEqual(engine.yaw_deg, 28.0, places=3)

    def test_render_3d_object_frame_preserves_shape(self) -> None:
        engine = Object3DEngine()
        frame = np.zeros((480, 640, 3), dtype=np.uint8)
        for shape in ("CUBE", "PYRAMID", "DIAMOND"):
            engine.set_shape(shape)
            st = engine.update([make_pose_hand(index=True)], timestamp_sec=1.0)
            out = render_3d_object_frame(frame, engine, st, fps=30.0)
            self.assertEqual(out.shape, (480, 640, 3))


if __name__ == "__main__":
    unittest.main()
```

