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
