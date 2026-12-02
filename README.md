# Anti-Proxy Smart Attendance System

An automated, fraud-resistant smart attendance platform.

**Dual-factor verification:** Face Biometrics + GPS Geofence — eliminates proxy attendance.

---

## Quick Start

### Backend (Python FastAPI)

```bash
# 1. Create & activate virtual environment
python -m venv venv
.\venv\Scripts\activate        # Windows
source venv/bin/activate       # Linux/macOS

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run server(localhost-3k only)
cd backend
python run.py

# 4. LAN mode — share with student phones on same Wi-Fi
python run.py --host 0.0.0.0

# API docs available at: http://localhost:8000/docs
```

### Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev        # Development (proxies /api to :8000)
npm run build      # Production build → backend/static/
```

---

## Documentation

| File | Purpose |
|---|---|
| [architecture.md](./architecture.md) | Full system architecture, diagrams, tech stack |
| [tasks/prd-anti-proxy-attendance.md](./tasks/prd-anti-proxy-attendance.md) | Product Requirements Document |
| [tasks/plan-anti-proxy-attendance.md](./tasks/plan-anti-proxy-attendance.md) | Implementation plan & roadmap |

---

## Project Structure

```
ANTI-PROXY/
├── backend/
│   ├── app/
│   │   ├── core/           # face_engine, geo_engine, qr_engine, excel_engine
│   │   ├── routers/        # student, session, attendance, report routes
│   │   ├── main.py         # FastAPI entrypoint
│   │   ├── models.py       # SQLAlchemy DB models
│   │   ├── schemas.py      # Pydantic schemas
│   │   ├── config.py       # Settings & thresholds
│   │   └── database.py     # SQLite connection
│   └── run.py              # Quickstart launcher
│
├── frontend/
│   ├── src/
│   │   ├── pages/          # StudentRegister, StudentAttendance, FacultyDashboard
│   │   ├── components/     # LiveCamera, QRScanner, AttendanceResult, DynamicQRDisplay
│   │   └── utils/          # api.js, opencvHelper.js, geolocationHelper.js
│   └── package.json
│
├── storage/                # Auto-created: photos, snaps, Excel reports
├── tests/                  # pytest: test_geo, test_face, test_excel
├── requirements.txt
└── .gitignore
```

---

## Running Tests

```bash
# From project root (with venv active)
pytest tests/ -v
```

---

## Configuration

Key settings in `backend/app/config.py`:

| Setting | Default | Description |
|---|---|---|
| `FACE_MATCH_THRESHOLD` | `0.50` | Euclidean distance below which faces match |
| `DEFAULT_GEOFENCE_RADIUS_M` | `15.0` | Classroom boundary in metres |
| `QR_TOKEN_MAX_AGE_SECONDS` | `45` | QR code validity window |
| `SECRET_KEY` | `change-me` | HMAC signing key — **change in production** |

Override any setting with environment variables of the same name.
