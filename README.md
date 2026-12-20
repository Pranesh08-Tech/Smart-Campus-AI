# Smart Campus AI — PS1 + PS7 starter MVP

This is a local-first prototype combining:
- PS1: request routing, in-memory cache, resource monitoring, offline fallback.
- PS7: local knowledge records, retrieval, local open-weight answering model, source citations.

## Requirements
- Python 3.10+
- Node.js 18+
- Ollama (optional for local model generation; fallback works without it)

## Run backend (Windows PowerShell)
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```
Backend: http://127.0.0.1:8000
API docs: http://127.0.0.1:8000/docs

## Run local model (optional)
Install Ollama, then:
```powershell
ollama pull qwen2.5:1.5b
ollama run qwen2.5:1.5b
```
The backend calls Ollama locally. If it is unavailable, the app returns retrieved database content as an offline fallback. No cloud API is used.

## Run frontend
Open a second terminal:
```powershell
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Important limitations
- Included records are demonstration data, not real college records.
- Retrieval is a simple keyword baseline, not the final embedding/vector retrieval required for PS7.
- Resource monitoring currently reports local RAM and CPU. Bandwidth simulation and a richer routing policy should be added for full PS1 compliance.
- Add authentication, authorization, input validation, benchmark evaluation, and verified source data before using real student information.
- The starter is a working development baseline, not a completed hackathon submission.
