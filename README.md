# JARVIS

A personal AI assistant inspired by Iron Man's JARVIS. It combines voice interaction, natural-language chat (TensorFlow), and system automation with a React HUD-style web interface.

## Features

- **Voice assistant** — Text-to-speech via `pyttsx3` (Windows SAPI5) and optional speech recognition
- **Conversational AI** — Intent classification with a trained Keras model and responses from `json/intents.json`
- **System control** — CPU and battery monitoring, volume control, open/close apps (Calculator, Notepad)
- **Web & social** — Open Facebook, YouTube, Discord, WhatsApp, or Google
- **Schedule** — University timetable by day of the week
- **HUD dashboard** — React frontend with live CPU/battery gauges, world map, radar dial, and command log

## Architecture

```
┌─────────────────────┐     HTTP /api      ┌─────────────────────┐
│  React frontend     │ ◄──────────────► │  Flask API          │
│  (Vite + Tailwind)  │                    │  server.py          │
└─────────────────────┘                    └──────────┬──────────┘
                                                      │ imports
                                                      ▼
                                           ┌─────────────────────┐
                                           │  Core logic         │
                                           │  main.py            │
                                           │  (voice, NLU, OS)   │
                                           └─────────────────────┘
```

| Component | Role |
|-----------|------|
| `main.py` | Core assistant: speech, commands, TensorFlow model, OS actions |
| `server.py` | Flask REST API exposing the same logic to the web UI |
| `frontend/` | React HUD interface (port 5173) |
| `model/` | Pre-trained `chat_models.h5`, tokenizer, and label encoder |
| `json/intents.json` | Training data and chat responses |
| `model_train.py` | Script to retrain the intent classification model |

## Requirements

- **Python 3.8+** (TensorFlow compatible version)
- **Node.js 18+** (for the frontend)
- **Windows** recommended — TTS uses SAPI5; some commands use Windows paths (`calc.exe`, `notepad.exe`)
- **Microphone** (optional, for voice input in CLI mode)

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd JARVIS
```

### 2. Python backend

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

> **Note:** `PyAudio` may require a pre-built wheel on Windows. If installation fails, download a wheel matching your Python version from [Christoph Gohlke's site](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio) or use `pip install pipwin && pipwin install pyaudio`.

### 3. Frontend

```bash
cd frontend
npm install
cd ..
```

## Usage

### Web interface (recommended)

Start the API server and the frontend in two terminals:

```bash
# Terminal 1 — backend
python server.py
```

```bash
# Terminal 2 — frontend
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The Vite dev server proxies `/api` requests to Flask on port 5000.

### CLI mode

Run the assistant directly in the terminal:

```bash
python main.py
```

By default, commands are typed at the prompt. Uncomment the `command()` call in `main.py` to use the microphone instead of keyboard input.

## Example commands

| Command | Action |
|---------|--------|
| `hello` / `hi` / `how are you` | Chat response (NLU model) |
| `schedule` / `university time table` | Daily course schedule |
| `system condition` / `condition of the system` | CPU and battery status |
| `open calculator` / `open notepad` | Launch Windows apps |
| `close calculator` / `close notepad` | Close apps |
| `volume up` / `volume down` / `volume mute` | System volume |
| `open facebook` / `youtube` / `discord` / `whatsapp` | Open social sites |
| `open google` | Open Google in browser |
| `exit` | Quit the assistant |

## API endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/status` | CPU, battery, power status |
| `POST` | `/api/command` | Execute a command (`{"query": "hello", "speak": true}`) |
| `GET` | `/api/welcome` | Play the welcome greeting |

## Retraining the model

To update intents or responses, edit `json/intents.json`, then run:

```bash
python model_train.py
```

This regenerates `model/chat_models.h5`, `model/tokenizer.pkl`, and `model/label_encoder.pkl`.

## Project structure

```
JARVIS/
├── main.py              # Core assistant logic
├── server.py            # Flask API for the web UI
├── model_train.py       # NLU model training script
├── requirements.txt     # Python dependencies
├── json/
│   └── intents.json     # Intents, patterns, and responses
├── model/
│   ├── chat_models.h5
│   ├── tokenizer.pkl
│   └── label_encoder.pkl
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── api/jarvisApi.js
    │   └── components/  # HUD UI components
    └── package.json
```

## License

This project is for educational and personal use.
