# SignVoice

An open-source starter project for an Indian Sign Language (ISL) communication assistant.

> **Honest capability note:** this repository is a functional application scaffold, not a trained ISL translator. It does not claim to recognize signs yet. The webcam page currently provides camera access and a clear model-status placeholder. Connect and validate a real ISL model before enabling sign predictions.

## What is included

- Next.js + TypeScript web app with a dark, accessible interface
- Camera preview and permission handling
- Browser text-to-speech
- Browser speech-to-text where supported
- English, Hindi and Hinglish output selection (UI preference; translation quality is not implied)
- Emergency phrase shortcuts
- FastAPI backend with health and model-status endpoints
- AI-engine integration contract and evaluation checklist
- Basic backend tests, environment examples and project documentation

## Architecture

```text
Browser (Next.js)
  ├── Camera / microphone permissions
  ├── Web Speech APIs (browser-dependent)
  ├── Local UI state
  └── API client ───────────────> FastAPI
                                    ├── /health
                                    └── /v1/model/status

Future model pipeline (not yet connected)
  Video frames -> hand landmarks -> temporal/static model -> calibrated prediction
```

MediaPipe hand landmarks are not an ISL recognition model. A real ISL model, licensed data, signer-independent evaluation and uncertainty rejection are required before claiming translation.

## Requirements

- Node.js 20+
- Python 3.10+
- A modern browser; camera access generally requires HTTPS or localhost

## Run the frontend

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Run the backend

```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Backend docs: http://localhost:8000/docs

## Environment

Frontend `.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

Backend `.env` is optional for this scaffold. See `backend/.env.example`.

## Current feature status

| Feature | Status |
|---|---|
| Camera preview | Implemented |
| Speech synthesis | Implemented (browser voice availability varies) |
| Speech recognition | Implemented where browser supports it |
| Emergency phrase buttons | Implemented as local phrase shortcuts |
| ISL alphabet recognition | Not implemented; requires a validated model |
| ISL vocabulary recognition | Not implemented; requires a validated model |
| Two-way live translation | UI foundation only |
| Offline recognition | Not implemented |
| 3D sign avatar | Not implemented |

## Dataset and licensing

Do not scrape or redistribute datasets/dictionaries without permission. Check each dataset's license, access conditions, consent requirements and permitted use. Keep dataset files and trained model weights out of this repository unless redistribution is explicitly allowed.

## Safety and privacy

- Camera and microphone access should be initiated by the user.
- This scaffold does not upload camera frames or microphone audio to the backend.
- Do not store raw video/audio by default.
- Emergency phrases only display/speak a phrase; they do not call emergency services or contact anyone.
- Do not use this as a substitute for a qualified interpreter in medical, legal or emergency situations.

## Suggested development order

1. Confirm the ISL scope with Deaf/HoH users and an ISL expert.
2. Select a permitted dataset and document its license.
3. Build a baseline recognizer and a signer-independent test split.
4. Calibrate confidence and add an `unknown / please repeat` outcome.
5. Test in realistic lighting, camera angles and signer variation.
6. Only then expose predictions in the live UI.

## License

The original code in this repository is licensed under the MIT License. Third-party datasets, models, fonts and assets retain their own licenses.
