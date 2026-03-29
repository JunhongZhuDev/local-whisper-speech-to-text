# Local Whisper Speech-to-Text

This is a **fully offline speech-to-text application** using OpenAI’s Whisper model locally with Python.  
You can **upload audio files** (`.wav`, `.mp3`, `.m4a`, `.ogg`) and get a **text transcript**.  
No API key or internet connection is required.

---

## Features

- Transcribe audio files using **OpenAI Whisper** locally
- Supports multiple audio formats
- Save transcripts as `.txt`
- Fully offline, no API quota limits
- Simple frontend for uploading files and viewing transcripts
- Compatible with Windows, Mac, and Linux

---

## Project Structure

```
MVP/
├── main.py # Backend (FastAPI + Whisper)
├── requirements.txt # Python dependencies
├── index.html # Frontend
├── uploads/ # Folder for audio and transcripts (ignored in Git)
└── .gitignore # Ignore unnecessary files
```

---

## Requirements

- Python 3.9 or newer
- pip
- Virtual environment recommended

---

## Installation

### 1. Clone the repository:

```bash
git clone https://github.com/username/local-whisper-speech-to-text.git
cd local-whisper-speech-to-text
```
### 2. Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate    # Linux / Mac
.venv\Scripts\activate       # Windows
```

### 3.Install dependencies:
```bash
pip install -r requirements.txt

Windows Users: Make sure to install the CPU version of PyTorch:

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install git+https://github.com/openai/whisper.git
```

## Run the Backend
```bash
Start the FastAPI server:

uvicorn main:app --reload
API Docs available at: http://127.0.0.1:8000/docs
```

## Run the Frontend

Option 1 — Python HTTP server:
```bash
cd path/to/project
python -m http.server 3000
```
Open in browser:

http://localhost:3000

Option 2 — VS Code Live Server extension (recommended)

## Usage
- Open index.html in your browser
- Click Choose File and select an audio file (.wav, .mp3, .m4a, .ogg)
- Click Upload
Transcript will appear in the browser
- Click Download Transcript to save as .txt
  
## Whisper Model Options

You can change the Whisper model in main.py:

```bash
import whisper
model = whisper.load_model("tiny")   # very fast, low accuracy
model = whisper.load_model("base")   # balanced
model = whisper.load_model("small")  # slower, better accuracy
model = whisper.load_model("medium") # high accuracy
model = whisper.load_model("large")  # very high accuracy, lots of RAM required
```
"tiny" and "base" are recommended for most users on CPU.

## Notes
The uploads/ folder is ignored in Git to avoid storing large audio files
Ensure your audio files are clear for better transcription
This project works fully offline; no OpenAI API key is needed

## Acknowledgements
- OpenAI Whisper
- FastAPI