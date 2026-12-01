# RESCUEMIND AI — Real-Time Emergency Intelligence & Instant Response

RESCUEMIND AI is an agentic AI-powered disaster assessment and emergency response decision-support platform supporting urban flooding, earthquakes, cyclones, and custom disaster missions.

> **Decision Support Notice:** All AI detections, damage classifications, risk prioritizations, rescue routes, and resource allocations are decision support for trained emergency personnel, not autonomous real-world dispatch.

---

## Architecture Overview

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS v4, Recharts, React-Leaflet (with optional Google Maps JavaScript API + Traffic Layer), Lucide Icons, PWA (`manifest.webmanifest`, `sw.js`, IndexedDB offline store).
- **Backend:** Python 3.12, FastAPI, Pydantic, SQLAlchemy (SQLite default / PostgreSQL-compatible), OpenCV (`opencv-python-headless`), ReportLab PDF generation, WebSockets (`/ws`), optional `google-genai` and optional `ultralytics` YOLO.
- **Five Specialized AI Agents:**
  1. **Agent 1 — Vision Intelligence:** Satellite/UAV imagery & drone video frame analysis, YOLO (when weights configured) or OpenCV HOG/contour + HSV flood segmentation, before/after change diff, annotated image/video outputs.
  2. **Agent 2 — Damage Assessment:** Classifies building, road, infrastructure, and flood damage (`No visible damage`, `Minor damage`, `Major damage`, `Destroyed`, `Uncertain`) using Gemini visual reasoning when configured or deterministic visual heuristics, strictly separating observed evidence from AI interpretation.
  3. **Agent 3 — Geointelligence:** Pinhole camera + UAV GNSS + gimbal orientation (roll/pitch/yaw) ground-plane projection, distance to nearby facilities, GeoJSON/CSV generation, and 10-metre Mean Positional Error (MPE) verification against Ground Control Points (GCPs).
  4. **Agent 4 — Risk Prioritization:** Transparent weighted risk score (`HIGH`/`MEDIUM`/`LOW`), contributing factors, confidence, and recommended operator verification actions.
  5. **Agent 5 — Rescue Planning:** Blocked/flooded road avoidance, nearby hospital & shelter discovery, Route A/B/C ranking, and explainable emergency response plan.

---

## Setup & Running Locally

### 1. Environment Configuration
Copy `.env.example` to `.env` in the project root (and optionally `frontend/.env` for `VITE_GOOGLE_MAPS_BROWSER_KEY`):

```bash
cp .env.example .env
```

Set:
- `GEMINI_API_KEY=` (optional; enables cloud Gemini multimodal visual reasoning & text fallback)
- `GOOGLE_MAPS_API_KEY=` (optional; enables Google Routes API on backend)
- `VITE_GOOGLE_MAPS_BROWSER_KEY=` (optional; HTTP-referrer restricted browser key for Google Maps JS + Traffic Layer)
- `YOLO_WEIGHTS_PATH=` (optional; path to `.pt` weights if `ultralytics` is installed)

### 2. Run Backend (FastAPI)

```powershell
cd backend
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 0.0.0.0 --port 8000 --reload
```
*(Run from the repository root so `backend.app.main:app` resolves cleanly.)*

### 3. Run Frontend (React + Vite)

```powershell
cd frontend
npm.cmd run dev
```

Open `http://localhost:5173`, click **Run Flood Demo** in the top bar to initialize the synthetic Chennai Urban Flooding Demonstration Mission, or create a custom mission.

### 4. Run Automated Tests

```powershell
# Backend pytest suite
.\backend\.venv\Scripts\python.exe -m pytest backend\tests -v

# Frontend tests & production build
cd frontend
npm.cmd test
npm.cmd run build
```
