# TrueSign

**TrueSign** is a real-time bidirectional sign language translation application that bridges sign language, text, speech, and 3D sign animation. It combines browser-based MediaPipe Holistic landmark tracking, a TensorFlow/Keras attention-based sequence model served over FastAPI WebSockets, and an interactive Three.js 3D hand avatar.

---

## Features

- **Sign-to-Text (Real-Time Camera Translation)**
  - Captures webcam video in the browser using `@mediapipe/holistic` and draws live hand and upper-body pose overlays.
  - Extracts a **153-feature holistic vector** per frame:
    - **Left Hand**: 21 landmarks × 3 coordinates (wrist-normalized) = `63` features
    - **Right Hand**: 21 landmarks × 3 coordinates (wrist-normalized) = `63` features
    - **Pose Anchors**: shoulders & hips (indices `11, 12, 23, 24`) × 3 coordinates = `12` features
    - **Face Anchors**: eyes, nose, and mouth edges (indices `1, 152, 10, 33, 263`) × 3 coordinates = `15` features
  - Streams landmark sequences over a WebSocket (`/ws/predict`) to the Python AI gateway with client- and server-side motion filtering.
  - Includes an **Auto-Read** toggle powered by the browser Web Speech API (`window.speechSynthesis`) to speak detected signs aloud.

- **Text-to-Sign (3D Kinematic Hand Puppet)**
  - Interactive 3D hand rig (`hand25.glb`) rendered via `@react-three/fiber` and `@react-three/drei` with orbit, pan, and zoom controls.
  - Matches typed words or phrases (case- and underscore-insensitive, e.g., `good night` or `goodnight` → `GOOD_NIGHT`) and plays synchronized `_Left` and `_Right` skeletal animations.
  - Includes a **Vocalize** button for text-to-speech playback.

- **Mobile & LAN Ready (Local HTTPS)**
  - Configured with `@vitejs/plugin-basic-ssl` and a Vite WebSocket proxy so mobile browsers on the same Wi-Fi network can access the camera over HTTPS (`wss://.../ws/predict` → `ws://127.0.0.1:8000`).

---

## Architecture

```text
┌─────────────────────────────┐         WebSocket (/ws/predict)         ┌──────────────────────────────┐
│   React + Vite Frontend     │ ──────────────────────────────────────► │   FastAPI Medium Gateway     │
│   (frontend_redesign/)      │   153-dim holistic landmarks / frame    │   (truesign-backend/)        │
│                             │                                         │                              │
│ • MediaPipe Holistic        │ ◄────────────────────────────────────── │ • 60-frame sliding buffer    │
│ • Three.js / R3F 3D Puppet  │         JSON: {"word": "<LABEL>"}       │ • Keras + ScaledDotProduct   │
│ • Web Speech API (TTS)      │                                         │   Attention model            │
└─────────────────────────────┘                                         │ • Confidence & smoothing     │
                                                                        └──────────────────────────────┘
```

### Inference Pipeline (`truesign-backend/medium_gateway.py`)
1. Buffers incoming 153-feature frames into a 60-frame sliding window (`SEQ_LEN = 60`).
2. Skips static frames below `FRAME_SKIP_THRESHOLD` (`0.01`) and resets the buffer after `2.0s` of inactivity (`IDLE_RESET_TIME`).
3. Runs inference using `ai_model/truesign_words.keras` (with custom `ScaledDotProductAttention` layer).
4. Applies a confidence gate (`CONF_THRESHOLD = 0.60`) and temporal smoothing (`3` consistent predictions out of the last `5`) before emitting the predicted label.

---

## Supported Vocabulary (25 Signs)

Both the recognition model (`ai_model/labels_seq.npy`) and the 3D avatar (`hand25.glb` / `anim_list.txt`) support 25 sign classes:

| Greetings & Responses | Expressions & States | Questions & Common Phrases |
| :--- | :--- | :--- |
| `HELLO` | `I_AM_FINE` | `WHAT` |
| `HI` | `I_AM_HAPPY` | `WHEN` |
| `GOOD_MORNING` | `I_AM_SAD` | `WHICH` |
| `GOOD_NIGHT` | `I_AM_SICK` | `WHO` |
| `WELCOME` | `I_HAVE_DOUBT` | `WHY` |
| `THANK_YOU` | `CLAP` | `DO_YOU_EAT` |
| `PLEASE` | `YES` | `MY_NAME_IS` |
| `SORRY` | `NO` | `MY_HOME_ADDRESS_IS` |

---

## Project Structure

```text
final/
├── ai_model/
│   ├── truesign_words.keras     # Trained Keras sequence model (with ScaledDotProductAttention)
│   ├── truesign_words.tflite    # TFLite export of the sign recognition model
│   └── labels_seq.npy           # 25 class labels mapped to model outputs
├── frontend_redesign/           # Active React + Vite + Three.js + MediaPipe frontend
│   ├── public/
│   │   └── hand25.glb           # 3D rigged hand model with 50 Left/Right sign animations
│   ├── src/
│   │   ├── App.jsx              # App shell (Landing, Dashboard, Scanner, Puppet views)
│   │   └── pages/
│   │       ├── SignToText.jsx   # Real-time MediaPipe Holistic sign recognition
│   │       └── TextToSign.jsx   # 3D animated puppet & speech synthesis
│   └── vite.config.js           # HTTPS dev server & /ws proxy to port 8000
├── truesign-backend/
│   ├── medium_gateway.py        # FastAPI WebSocket server & TensorFlow inference loop
│   ├── run_backend.py           # Uvicorn entry point (0.0.0.0:8000)
│   └── requirements.txt         # Backend Python dependencies
├── glb/
│   └── hand25.glb               # Source 3D model asset
├── anim_list.txt                # Index of all 50 Left/Right animations in hand25.glb
├── RUN_INSTRUCTIONS.md          # Quick-start guide (desktop & mobile LAN)
├── start_backend.bat            # Windows launcher for the backend server
└── start_frontend.bat           # Windows launcher for the Vite frontend
```

---

## Tech Stack

- **Frontend**: React 19, Vite 7, `@vitejs/plugin-basic-ssl`, `@mediapipe/holistic`, `@mediapipe/camera_utils`, `@mediapipe/drawing_utils`, Three.js, `@react-three/fiber`, `@react-three/drei`, Web Speech API
- **Backend**: Python, FastAPI, Uvicorn, WebSockets, NumPy, TensorFlow / Keras, Pydantic

---

## Getting Started

### Prerequisites
- **Python 3.10+** (with TensorFlow installed in your environment)
- **Node.js 18+** and **npm**
- A webcam (for Sign-to-Text)

### 1. Backend Setup

Navigate to `truesign-backend/`, install dependencies (including `tensorflow`, which is required by `medium_gateway.py`), and start the server:

```powershell
cd truesign-backend
pip install -r requirements.txt
pip install tensorflow
$env:PYTHONIOENCODING = "utf-8"
python run_backend.py
```

The FastAPI WebSocket server will start on `http://0.0.0.0:8000` (WebSocket endpoint: `ws://127.0.0.1:8000/ws/predict`).

### 2. Frontend Setup

In a separate terminal, install npm packages and start the Vite dev server:

```powershell
cd frontend_redesign
npm install
npm run dev
```

Open the local URL printed by Vite (typically `https://localhost:5173/`). Because Vite uses a self-signed certificate via `@vitejs/plugin-basic-ssl` to enable camera permissions over LAN, accept the browser's security prompt (**Advanced → Proceed**) on first visit.

### Windows Batch Launchers (Optional)

`start_backend.bat` and `start_frontend.bat` are included in the root directory for one-click startup on Windows. If you clone or move the repository, update the directory and Python virtual environment paths inside `start_backend.bat` to match your local setup.

---

## Usage

1. Click **Initialize Core** on the landing screen to open the directive selector.
2. **Sign to Text (`Scanner`)**: Grant camera permissions, perform any of the 25 supported signs in front of the camera, and optionally enable **AUTO-READ** to hear detected words spoken aloud.
3. **Text to Sign (`Puppet`)**: Enter a supported word or phrase (e.g., `Hello`, `Thank you`, `Good morning`), click **Animate** (or press `Enter`) to watch the 3D hand perform the sign, or click **Vocalize** to hear it spoken.
