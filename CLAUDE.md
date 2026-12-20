# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Server Commands

**Start both servers (always start both, don't ask which one):**
```bash
# Backend (FastAPI)
cd backend && source .venv/bin/activate && uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Frontend (Next.js)
cd frontend && npm run dev
```

**Stop servers:**
- Use `KillShell` tool with the background task ID, or
- `lsof -ti:8000 | xargs kill -9` (backend)
- `lsof -ti:3000 | xargs kill -9` (frontend)

**URLs after startup:**
- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- API Docs: http://localhost:8000/docs

## Build & Test Commands

### Backend
```bash
cd backend && source .venv/bin/activate

# Run all tests
pytest -v

# Run specific test file
pytest tests/test_api_transcribe.py -v

# Run tests matching pattern
pytest -k "test_upload" -v

# Run with coverage
pytest --cov=.
```

### Frontend
```bash
cd frontend

npm run dev      # Development server
npm run build    # Production build
npm run lint     # ESLint
```

### Database
```bash
./clean_db.sh failed   # Delete failed transcriptions
./clean_db.sh all      # Delete all transcriptions
rm ~/.transcribeflow/transcribeflow.db  # Reset database
```

## Architecture Overview

TranscribeFlow is a local AI-powered meeting transcription app with speaker diarization and AI insights, optimized for Apple Silicon.

### Backend (FastAPI + Python 3.12)
- **api/**: REST endpoints (transcribe, postprocess, insights, settings, engines)
- **engines/**: ASR implementations with registry pattern (mlx_whisper, elevenlabs, deepgram, assemblyai, yandex)
- **workers/**: Async queue processor for background transcription + diarization
- **services/**: Business logic (postprocessing_service, insight_service, template_service, llm_providers/)
- **models/**: SQLAlchemy models (transcription.py, llm_operation.py)

### Frontend (Next.js 14 + TypeScript)
- **app/**: Pages (upload/queue, settings, transcription/[id] viewer)
- **components/**: React components (FileUpload, SpeakerEditor, TranscriptPanel, PostProcessingControls, InsightsPanel, MindmapViewer)
- **i18n/**: react-intl with EN/RU translations in messages/{en,ru}/

### Processing Pipeline
1. **Upload** → Queue transcription
2. **ASR** → MLX Whisper (local) or cloud providers
3. **Diarization** → Pyannote Audio 3.1 identifies speakers
4. **Level 1 (optional)** → LLM cleanup: fix ASR errors, identify speakers by name
5. **Level 2 (optional)** → AI insights: extract action items, decisions, blockers + mindmap

### Key Patterns
- **Engine Registry**: Factory pattern in `engines/registry.py` for ASR engine selection
- **Service Layer**: Clean separation of business logic from API routes
- **LLM Provider Abstraction**: Strategy pattern in `llm_providers/` (Gemini, OpenRouter)
- **Async Queue**: Background processing with `workers/queue_processor.py`

### Configuration
Settings priority: `~/.transcribeflow/config.json` > ENV vars > `.env` > defaults

### Data Storage
- Database: `~/.transcribeflow/transcribeflow.db` (SQLite)
- Transcriptions: `~/Transcriptions/transcribed/{date_folder}/`

## API Structure

- `POST /api/transcribe/upload` - Upload audio
- `GET /api/transcribe/queue` - List transcriptions
- `GET /api/transcribe/{id}/transcript` - Get transcript
- `PATCH /api/transcribe/{id}/speakers` - Update speaker names
- `POST /api/postprocess/transcriptions/{id}` - Run LLM cleanup
- `POST /api/insights/transcriptions/{id}` - Generate AI insights
## Синхронизация CLAUDE.md и AGENTS.md

- `CLAUDE.md` и `AGENTS.md` в одной папке должны быть одинаковыми по содержимому.
- Если меняется `CLAUDE.md`, в той же сессии или в том же коммите нужно сразу внести те же изменения в `AGENTS.md`.
- Если меняется `AGENTS.md`, в той же сессии или в том же коммите нужно сразу внести те же изменения в `CLAUDE.md`.
- Нельзя завершать задачу, оставляя `CLAUDE.md` и `AGENTS.md` в этой папке разными.
