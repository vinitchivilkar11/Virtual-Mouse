
# Virtual Mouse 🖱️

Control your computer mouse using hand gestures — no physical mouse needed.

Built with Python using computer vision and hand tracking.

---

## What it does

This project lets you control your mouse cursor and perform click actions using only your hand in front of a webcam.

| Gesture | Action |
|---|---|
| Index finger up, thumb close | Move cursor |
| Index finger bent | Left click |
| Middle finger bent | Right click |
| Both fingers bent | Double click |
| Both bent + thumb close | Take screenshot |

---

## Tech stack

- **Python 3**
- **OpenCV** — captures and processes webcam frames
- **MediaPipe** — detects and tracks hand landmarks in real time
- **PyAutoGUI** — controls the mouse and takes screenshots
- **pynput** — handles mouse button press and release

---

## Files

| File | Description |
|---|---|
| `virtual_mouse.py` | Main program — gesture detection and mouse control |
| `utility.py` | Helper functions for angle and distance calculations |

---

## How to run

**1. Install dependencies**
```
pip install opencv-python mediapipe pyautogui pynput numpy
```

**2. Run the program**
```
python virtual_mouse.py
```

**3. Allow webcam access when prompted**

Press **`a`** to quit.

---

## Requirements

- Windows OS
- Python 3.7+
- Webcam

---

## How it works

MediaPipe detects 21 hand landmarks from the webcam feed. The angles between finger joints are calculated using `utility.py` to determine which gesture is being made. Based on the gesture, PyAutoGUI or pynput performs the corresponding mouse action.

---

## Project structure

```
virtual-mouse/
├── virtual_mouse.py
├── utility.py
└── README.md
```