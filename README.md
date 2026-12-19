<div align="center">
  <img src="./Gaido_logo.jpeg" alt="Gaido Logo" width="120" />
  <h1>Gaido — Privacy-First On-Premise AI Travel Companion</h1>
  <p>An offline-capable, local-LLM + RAG travel planner that predicts crowd density, optimizes trip budgets, and builds structured itineraries across Indian destinations with zero external cloud data export.</p>
</div>

---

## Architecture

```text
React 18 + TypeScript + Zustand (Vite / Tailwind CSS)
  ├── Discover, Trip Parameters & Planner Screens
  ├── Crowd Forecaster, Safety Hub & Threat Intelligence Screens
  └── REST Client (`src/services/api.ts`)
                │  POST /api/plan
                ▼
         FastAPI Backend (`server.py`)
         ├── RAG & Inference Pipeline (`gaido_engine.py`, `ingest.py`)
         │     ├── ChromaDB (Persistent HNSW + all-MiniLM-L6-v2 embeddings)
         │     └── Ollama (Local `llama3` structured JSON generation)
         └── Relational Store (`SQLite3` via `database/schema.sql`)
```

## Key Features
- **100% On-Premise AI Inference:** Runs locally using **Ollama (`llama3`)** and **ChromaDB**—no third-party LLM API keys required and no user travel data leaves the machine.
- **Hybrid Vector + Metadata Filtering:** Combines semantic retrieval (`all-MiniLM-L6-v2` cosine similarity) with strict metadata constraints (destination, month, crowd index, budget benchmarks) across curated datasets (`Goa`, `Jaipur`, `Manali`, `Munnar`, `Varanasi`).
- **Structured Itinerary & Safety Modules:** Dedicated frontend views for trip planning (`PlannerScreen`), crowd forecasting (`CrowdForecasterScreen`), safety guidance (`SafetyHubScreen`), and threat intelligence (`ThreatIntelligenceScreen`).
- **Resilient JSON Parsing:** Strict Pydantic request/response schemas with graceful structured fallbacks if local LLM output is malformed.

## Tech Stack
- **Frontend:** React 18, TypeScript, Vite, Zustand, Tailwind CSS, Lucide React
- **Backend:** Python 3, FastAPI, Pydantic, Uvicorn
- **AI & Data:** Ollama (`llama3`), ChromaDB (`all-MiniLM-L6-v2`), SQLite3

## Project Structure

```text
Gaido/
├── src/                      # React + TypeScript + Zustand frontend
│   ├── screens/              # Planner, Discover, CrowdForecaster, SafetyHub, ThreatIntelligence
│   ├── components/           # Shared UI & navigation components
│   ├── hooks/                # Custom hooks (useTripPlanner)
│   ├── services/             # Backend API client
│   └── store/                # Zustand application state
├── data/                     # Curated destination JSON datasets (Goa, Jaipur, Manali, Munnar, Varanasi)
├── database/                 # SQLite schema, seed scripts & JSON-to-SQL converter
├── ingest.py                 # Indexes ./data/*.json into local ChromaDB
├── gaido_engine.py           # Hybrid RAG retrieval + Ollama prompt engine
├── server.py                 # FastAPI server exposing POST /api/plan
├── test_pipeline.py          # End-to-end ChromaDB + Ollama smoke test
└── requirements.txt          # Python backend dependencies
```

## Getting Started

### Prerequisites
- **Python 3.10+**
- **Node.js 18+**
- **[Ollama](https://ollama.com/)** installed locally with `llama3` pulled (`ollama pull llama3`)

### 1. Backend & Vector Database Setup
```bash
# Install Python dependencies
pip install -r requirements.txt

# (Optional) Seed local SQLite relational database
python database/seed_sqlite.py

# Build the local ChromaDB vector index from ./data/*.json
python ingest.py

# Start the FastAPI server on http://127.0.0.1:8000
uvicorn server:app --reload --port 8000
```

> Configure allowed CORS origins via `GAIDO_CORS_ORIGINS` (defaults to local Vite ports `5173` and `4173`).

### 2. Frontend Setup
```bash
npm install
npm run dev
```

### 3. Verify the RAG Pipeline
```bash
python test_pipeline.py
```

## Example API Request

```bash
curl -X POST http://127.0.0.1:8000/api/plan \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Quiet beach and nature trip with affordable stays",
    "destination": "Goa",
    "max_crowd": 40,
    "budget": 18000
  }'
```

## License
MIT — see [LICENSE](./LICENSE).
