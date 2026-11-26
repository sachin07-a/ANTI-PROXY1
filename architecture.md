# Anti-Proxy Smart Attendance System — Full Architecture

> **Project:** Anti-Proxy AI-Driven Smart Attendance System
> **Stack:** React 18 + OpenCV.js (Frontend) · Python FastAPI (Backend) · SQLite · openpyxl

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [High-Level Architecture Diagram](#2-high-level-architecture-diagram)
3. [Complete Tech Stack](#3-complete-tech-stack)
4. [Module Breakdown](#4-module-breakdown)
5. [End-to-End Data Flow](#5-end-to-end-data-flow)
6. [Registration Flow](#6-registration-flow)
7. [Attendance Verification Flow](#7-attendance-verification-flow)
8. [Dynamic QR Anti-Cheat Flow](#8-dynamic-qr-anti-cheat-flow)
9. [Database Schema](#9-database-schema)
10. [API Endpoints](#10-api-endpoints)
11. [Excel Report Engine](#11-excel-report-engine)
12. [Project Directory Structure](#12-project-directory-structure)
13. [Deployment Architecture](#13-deployment-architecture)

---

## 1. System Overview

The **Anti-Proxy Smart Attendance System** solves two critical problems in academic institutions:

| Problem | Solution |
|---|---|
| Manual roll-call wastes 20–25 minutes of class | Parallel digital check-in finishes in under 2 minutes |
| Students sign attendance for absent friends (proxy) | Dual-factor verification: **Face Biometrics + GPS Geofence** |
| Paper records are lost, damaged, or mis-transcribed | Auto-generated, formatted Excel `.xlsx` reports |

### How It Works in One Line
> A student **scans a rotating classroom QR**, takes a **live selfie**, shares their **live GPS location** — the system verifies face identity and physical proximity, then logs the result to a database and Excel sheet automatically.

---

## 2. High-Level Architecture Diagram

```mermaid
flowchart TD
    subgraph Student["📱 Student — Mobile Browser"]
        QR["QR Code Scanner\nhtml5-qrcode"]
        GPS["GPS Capture\nNavigator Geolocation API"]
        CAM["Live Selfie Capture\nreact-webcam + OpenCV.js"]
        LIVENESS["Liveness Check\nOpenCV.js — Blink / Face Detect"]
    end

    subgraph Faculty["🖥️ Faculty — Laptop / Tablet"]
        SESSION["Start Class Session\nSelect Subject + Classroom"]
        QRGEN["Dynamic QR Display\nAuto-refreshes every 15 seconds"]
        MONITOR["Live Attendance Monitor\nReal-time student check-in list"]
        EXPORT["Download Excel Report\nOne-click .xlsx download"]
    end

    subgraph API["⚙️ Python FastAPI Backend"]
        TOKENCHECK["QR Token Validator\nHMAC-SHA256 expiry check"]
        GEOCHECK["Geofence Engine\nHaversine Distance Formula"]
        FACECHECK["Biometric Engine\nface_recognition — 128D Embedding"]
        DECISION["Attendance Orchestrator\nPresent / Rejected / Flagged"]
    end

    subgraph Storage["🗄️ Persistence Layer"]
        DB[("SQLite Database\nStudents · Sessions · Records")]
        EXCEL["Excel Engine\nopenpyxl — .xlsx Workbooks"]
        PHOTOS["File Storage\nReference Photos & Audit Snaps"]
    end

    QR -->|"Session Token"| TOKENCHECK
    GPS -->|"lat, lng, accuracy"| GEOCHECK
    CAM --> LIVENESS
    LIVENESS -->|"Validated live image"| FACECHECK

    SESSION --> QRGEN
    QRGEN -->|"Rotating signed QR"| QR

    TOKENCHECK --> DECISION
    GEOCHECK --> DECISION
    FACECHECK --> DECISION

    DECISION -->|"Write record"| DB
    DECISION -->|"Append row"| EXCEL
    DECISION -->|"Save audit snap"| PHOTOS

    DB -->|"Live data"| MONITOR
    EXCEL -->|"Download link"| EXPORT
```

---

## 3. Complete Tech Stack

### 3.1 Frontend — React Application

| Technology | Version | Role |
|---|---|---|
| **React 18** | `^18.3.0` | Core UI framework — component-based student & faculty pages |
| **Vite** | `^5.0.0` | Build tool & dev server — fast HMR (Hot Module Replacement) |
| **TailwindCSS** | `^3.4.0` | Utility-first CSS — mobile-first responsive design |
| **react-webcam** | `^7.2.0` | WebRTC camera stream component — front/rear camera access |
| **OpenCV.js** | `4.9.0` | WebAssembly build of OpenCV — client-side face detection & liveness |
| **html5-qrcode** | `^2.3.8` | In-browser QR code scanner using device camera |
| **axios** | `^1.6.0` | HTTP client — sends API requests to FastAPI backend |
| **react-router-dom** | `^6.22.0` | Client-side routing — student, faculty, admin pages |
| **react-hot-toast** | `^2.4.1` | Toast notifications — attendance result feedback |

### 3.2 Backend — Python FastAPI

| Technology | Version | Role |
|---|---|---|
| **FastAPI** | `>=0.110.0` | Asynchronous REST API framework — auto-generates OpenAPI/Swagger docs |
| **Uvicorn** | `>=0.28.0` | ASGI production-grade server |
| **Pydantic v2** | `>=2.6.0` | Request/Response validation & data parsing |
| **python-multipart** | `>=0.0.9` | Multipart form parsing — file (selfie image) uploads |

### 3.3 Biometric & Computer Vision

| Technology | Version | Role |
|---|---|---|
| **`face_recognition`** | `>=1.3.0` | dlib-powered 128-dimensional face embedding extraction & matching |
| **`opencv-python-headless`** | `>=4.9.0` | Image preprocessing: decode, crop, resize, CLAHE lighting normalization |
| **`numpy`** | `>=1.26.0` | High-speed vector math for embedding distance computation |
| **`Pillow`** | `>=10.2.0` | Image loading, format conversion (JPEG/PNG/WebP) |

### 3.4 Geolocation & Spatial Engine

| Technology | Version | Role |
|---|---|---|
| **Custom Haversine Engine** | Built-in | Computes great-circle geodesic distance in meters between two GPS coordinates |
| **`geopy`** | `>=2.4.1` | Supplementary distance utilities & coordinate parsing |
| **HTML5 Geolocation API** | Browser native | Captures `latitude`, `longitude`, `accuracy` on student's device |

### 3.5 Security & QR Tokens

| Technology | Version | Role |
|---|---|---|
| **`itsdangerous`** | `>=2.1.2` | Signs rotating QR session tokens with HMAC-SHA256 + timestamp |
| **`qrcode[pil]`** | `>=7.4.2` | Generates QR code PNG images served to teacher's screen |
| **HTTPS / CORS** | FastAPI built-in | Enforces secure cross-origin communication between React and FastAPI |

### 3.6 Data & Reporting

| Technology | Version | Role |
|---|---|---|
| **SQLAlchemy** | `>=2.0.28` | Python ORM — maps Python class models to SQL tables |
| **SQLite** | Python built-in | Embedded zero-config relational database (upgradeable to PostgreSQL) |
| **`openpyxl`** | `>=3.1.2` | Creates, writes, and formats `.xlsx` Excel workbooks with cell styling |
| **`pandas`** | `>=2.2.0` | Bulk data manipulation — computes attendance percentages for summary sheets |

---

## 4. Module Breakdown

### Frontend Modules (React)

```
frontend/src/
├── pages/
│   ├── StudentRegister.jsx     # One-time biometric registration form
│   ├── StudentAttendance.jsx   # QR scan + selfie + GPS submission
│   ├── FacultyDashboard.jsx    # Live session monitor & QR projector
│   └── AdminPanel.jsx          # Student management & Excel downloads
│
├── components/
│   ├── LiveCamera.jsx          # react-webcam + OpenCV.js face detection
│   ├── QRScanner.jsx           # html5-qrcode camera-based QR reader
│   ├── LivenessCheck.jsx       # OpenCV.js blink / eye-aspect-ratio check
│   ├── GPSCapture.jsx          # navigator.geolocation wrapper component
│   ├── AttendanceResult.jsx    # Present ✅ / Rejected ❌ result card
│   └── DynamicQRDisplay.jsx    # Auto-refreshing QR image for teacher screen
│
└── utils/
    ├── opencvHelper.js         # OpenCV.js initialization + face detection logic
    ├── api.js                  # All axios calls to FastAPI (centralized)
    └── geolocationHelper.js    # Promise wrapper for Geolocation API
```

### Backend Modules (Python FastAPI)

```
backend/app/
├── main.py                 # FastAPI app init, CORS config, router registration
├── config.py               # Environment settings (thresholds, secret keys, paths)
├── database.py             # SQLAlchemy engine + SQLite session factory
├── models.py               # ORM table definitions (Student, Session, Record)
├── schemas.py              # Pydantic request/response models
│
├── core/
│   ├── face_engine.py      # Embedding extraction + Euclidean distance match
│   ├── geo_engine.py       # Haversine distance + geofence boundary check
│   ├── qr_engine.py        # Token signing, expiry validation, QR PNG generation
│   └── excel_engine.py     # openpyxl workbook builder + row appender
│
└── routers/
    ├── student_routes.py       # POST /register, GET /students
    ├── session_routes.py       # POST /sessions/start, GET /sessions/{id}/qr
    ├── attendance_routes.py    # POST /attendance/verify (main dual-gate check)
    └── report_routes.py        # GET /reports/excel, GET /reports/summary
```

---

## 5. End-to-End Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor Student as 📱 Student Phone
    participant React as React App
    participant OpenCV as OpenCV.js (Browser)
    participant FastAPI as Python FastAPI
    participant FaceAI as face_recognition Engine
    participant Haversine as Geo Engine
    participant DB as SQLite DB
    participant Excel as Excel Engine (.xlsx)

    Note over Student,Excel: ─── REGISTRATION (One-Time) ───
    Student->>React: Fills Name, USN, Roll No
    React->>OpenCV: Opens front camera stream
    OpenCV-->>React: Detects face in frame → captures frame
    React->>FastAPI: POST /api/students/register (photo + details)
    FastAPI->>FaceAI: Extract 128D embedding vector from photo
    FaceAI-->>FastAPI: Float[128] embedding array
    FastAPI->>DB: Save student record + serialized embedding

    Note over Student,Excel: ─── ATTENDANCE (Every Class) ───
    Student->>React: Opens attendance page
    React->>OpenCV: Activates camera for QR scanning
    Student->>React: Points phone at classroom QR code
    React-->>React: html5-qrcode decodes session token
    React->>OpenCV: Switches to front camera for selfie
    OpenCV-->>React: Liveness check passes (blink detected)
    React-->>React: Captures live selfie frame
    React->>FastAPI: navigator.geolocation → captures GPS coords
    React->>FastAPI: POST /api/attendance/verify\n{ token, usn, lat, lng, selfie }

    FastAPI->>FastAPI: Validate QR token (HMAC + expiry check)
    FastAPI->>Haversine: compute_distance(student_lat, student_lng,\n classroom_lat, classroom_lng)
    Haversine-->>FastAPI: distance = 8.42 meters

    FastAPI->>DB: Fetch registered embedding for USN
    FastAPI->>FaceAI: compare(live_embedding, registered_embedding)
    FaceAI-->>FastAPI: euclidean_distance = 0.38 → MATCH (94.2%)

    alt Both gates pass
        FastAPI->>DB: Write record — status: PRESENT
        FastAPI->>Excel: Append formatted row to .xlsx
        FastAPI-->>React: { status: "PRESENT", distance: 8.42, confidence: 94.2% }
        React-->>Student: ✅ Attendance Marked Successfully
    else Geo gate fails (distance > 15m)
        FastAPI->>DB: Write record — status: REJECTED_GEO
        FastAPI-->>React: { status: "REJECTED_GEO", distance: 142.7 }
        React-->>Student: ❌ You are not inside the classroom
    else Face gate fails (distance > 0.60)
        FastAPI->>DB: Write record — status: REJECTED_FACE
        FastAPI-->>React: { status: "REJECTED_FACE", confidence: 31.0% }
        React-->>Student: ❌ Face does not match — Proxy Attempt Flagged
    end
```

---

## 6. Registration Flow

```mermaid
flowchart LR
    A([Student opens\nRegister page]) --> B[Fills Name, USN,\nRoll No, Dept, Section]
    B --> C[Front camera activates\nvia react-webcam]
    C --> D{OpenCV.js:\nFace Detected?}
    D -- No --> E[Show warning:\nPosition face in frame]
    E --> C
    D -- Yes --> F[Capture high-quality\nreference photo]
    F --> G[POST /api/students/register\nMultipart — photo + profile data]
    G --> H[FastAPI extracts\n128D face embedding\nvia face_recognition]
    H --> I[Store embedding as\nJSON in SQLite DB]
    I --> J([✅ Registration Complete\nStudent profile active])
```

---

## 7. Attendance Verification Flow

```mermaid
flowchart TD
    START([Student opens\nAttendance Page]) --> QR_SCAN

    QR_SCAN["📷 QR Scanner Active\nhtml5-qrcode reads classroom QR"]
    QR_SCAN --> TOKEN_OK{Token\nvalid & not expired?}
    TOKEN_OK -- No --> ERR_TOKEN([❌ QR Expired\nAsk teacher for updated QR])
    TOKEN_OK -- Yes --> GPS_STEP

    GPS_STEP["📍 Capture GPS\nnavigator.geolocation\nwith enableHighAccuracy: true"]
    GPS_STEP --> GPS_OK{GPS accuracy\n< 50 metres?}
    GPS_OK -- No --> ERR_GPS([⚠️ Enable GPS / Move outdoors])
    GPS_OK -- Yes --> CAM_STEP

    CAM_STEP["📸 Front Camera Opens\nreact-webcam stream"]
    CAM_STEP --> LIVENESS{OpenCV.js:\nFace detected\n& liveness OK?}
    LIVENESS -- No --> ERR_LIVE([⚠️ No face detected\nor static image blocked])
    LIVENESS -- Yes --> SUBMIT

    SUBMIT["POST /api/attendance/verify\n{ token, usn, lat, lng, accuracy, selfie }"]

    SUBMIT --> GATE1{Gate 1\nGeofence Check\nHaversine distance ≤ 15m?}
    GATE1 -- Fail --> REJECT_GEO([❌ REJECTED_GEO\nStudent too far from class])
    GATE1 -- Pass --> GATE2

    GATE2{Gate 2\nFace Match\nEuclidean distance ≤ 0.50?}
    GATE2 -- Fail --> REJECT_FACE([❌ REJECTED_FACE\nProxy Attempt Flagged])
    GATE2 -- Pass --> MARK_PRESENT

    MARK_PRESENT["✅ Record: PRESENT\nWrite to SQLite + Excel"]
    MARK_PRESENT --> DONE([Student Marked Present\nTimestamp + Distance logged])
```

---

## 8. Dynamic QR Anti-Cheat Flow

A major vulnerability in QR-based attendance is students forwarding QR screenshots over WhatsApp to absent friends.

**Solution: Rotating Time-Bound HMAC Tokens**

```mermaid
sequenceDiagram
    actor Teacher as 🖥️ Teacher Laptop
    participant Server as FastAPI QR Endpoint
    actor AbsentStudent as 📱 Absent Friend (Off-campus)
    actor PresentStudent as 📱 Present Student (In Class)

    Teacher->>Server: GET /api/sessions/{id}/dynamic-qr
    Server-->>Teacher: QR Code (token signed at T=0, valid 20 seconds)
    Note over Teacher: Projector displays QR on screen

    PresentStudent->>PresentStudent: Scans QR at T=5s → submits → ✅ ACCEPTED
    PresentStudent->>AbsentStudent: Screenshots QR and sends via WhatsApp at T=12s

    Note over Server: Token rotates at T=20s
    Server-->>Teacher: New QR Code (new signed token T=20)

    AbsentStudent->>Server: Tries to submit at T=35s with old token
    Server-->>AbsentStudent: ❌ REJECTED — Token expired (15 seconds ago)
```

**Token Signing Logic (Python):**
```python
# qr_engine.py
from itsdangerous import TimestampSigner
import qrcode, io

signer = TimestampSigner(SECRET_KEY)

def generate_session_token(session_id: str) -> str:
    return signer.sign(session_id).decode()

def validate_token(token: str, max_age: int = 45) -> str:
    return signer.unsign(token, max_age=max_age).decode()  # Raises if expired
```

---

## 9. Database Schema

```mermaid
erDiagram
    STUDENT ||--o{ ATTENDANCE_RECORD : "submits"
    CLASSROOM ||--o{ CLASS_SESSION : "hosts"
    CLASS_SESSION ||--o{ ATTENDANCE_RECORD : "contains"

    STUDENT {
        string usn PK "e.g. 1RV21CS001"
        string roll_number "e.g. CS042"
        string full_name
        string email
        string department "e.g. Computer Science"
        string section "e.g. A"
        text face_embedding "JSON — 128 float values"
        string photo_path "Path to reference photo"
        datetime registered_at
        boolean is_active
    }

    CLASSROOM {
        string room_id PK "e.g. LH-301"
        string room_name "Lecture Hall 301"
        float latitude "12.97160"
        float longitude "77.59460"
        float allowed_radius_meters "Default: 15.0"
        string building "Main Block"
    }

    CLASS_SESSION {
        string session_id PK "UUID4"
        string room_id FK
        string subject_code "e.g. CS501"
        string subject_name "Data Structures"
        string faculty_name
        datetime started_at
        datetime expires_at
        boolean is_active
    }

    ATTENDANCE_RECORD {
        int id PK "Auto Increment"
        string session_id FK
        string usn FK
        datetime entry_timestamp "Exact check-in time"
        float student_lat
        float student_lng
        float gps_accuracy "Device accuracy in metres"
        float calculated_distance "Haversine result in metres"
        float face_similarity_score "Match confidence 0–100%"
        string status "PRESENT | REJECTED_GEO | REJECTED_FACE"
        string audit_notes "Diagnostic reason on rejection"
    }
```

---

## 10. API Endpoints

### Student Endpoints
| Method | URL | Description |
|---|---|---|
| `POST` | `/api/students/register` | Register student with photo + academic details |
| `GET` | `/api/students/{usn}` | Get student profile by USN |
| `GET` | `/api/students` | List all registered students (admin) |

### Faculty / Session Endpoints
| Method | URL | Description |
|---|---|---|
| `POST` | `/api/classrooms` | Register classroom with GPS coordinates and radius |
| `POST` | `/api/sessions/start` | Start a new attendance session for a class |
| `GET` | `/api/sessions/{id}/dynamic-qr` | Get current rotating QR code (PNG) |
| `GET` | `/api/sessions/{id}/status` | Live attendance roster for the session |
| `POST` | `/api/sessions/{id}/close` | End session and finalize Excel report |

### Attendance Endpoint
| Method | URL | Description |
|---|---|---|
| `POST` | `/api/attendance/verify` | Main dual-gate verification: token + GPS + face |

### Reports Endpoint
| Method | URL | Description |
|---|---|---|
| `GET` | `/api/reports/{session_id}/excel` | Download session `.xlsx` report |
| `GET` | `/api/reports/subject/{code}/summary` | Attendance % summary for a subject |

### Sample Verification Request & Response
```json
// POST /api/attendance/verify
// Request (multipart/form-data)
{
  "session_id": "a3f2c1d9-...",
  "token": "1RV21CS001.signed_token_here",
  "usn": "1RV21CS001",
  "latitude": 12.97163,
  "longitude": 77.59462,
  "accuracy": 8.5,
  "selfie": "<image file>"
}

// Response (200 OK — PRESENT)
{
  "status": "PRESENT",
  "usn": "1RV21CS001",
  "student_name": "Ravi Kumar",
  "calculated_distance_m": 3.84,
  "face_confidence_pct": 94.2,
  "entry_timestamp": "2026-11-26T09:35:12",
  "message": "Attendance marked successfully"
}

// Response (200 OK — REJECTED)
{
  "status": "REJECTED_GEO",
  "calculated_distance_m": 142.7,
  "allowed_radius_m": 15.0,
  "message": "You are 142.7 m from the classroom. Must be within 15 m."
}
```

---

## 11. Excel Report Engine

Each class session generates one Excel workbook:
`storage/excel_reports/<subject_code>_<date>.xlsx`

### Tab 1 — Session Live Log

| Column | Example Value |
|---|---|
| Log ID | 001 |
| Date | 2026-11-26 |
| Time of Entry | 09:35:12 |
| USN | 1RV21CS001 |
| Roll No | CS042 |
| Student Name | Ravi Kumar |
| Student Lat | 12.97163 |
| Student Lng | 77.59462 |
| Classroom Lat | 12.97160 |
| Classroom Lng | 77.59460 |
| Distance (m) | 3.84 |
| Face Confidence % | 94.2% |
| Status | ✅ PRESENT |
| Audit Notes | — |

**Row Colors:**
- 🟢 `#E2EFDA` — Present
- 🔴 `#FCE4D6` — Rejected (Face or Geo)
- 🟡 `#FFF2CC` — Borderline (flagged for review)

### Tab 2 — Master Attendance Summary

| Column | Formula |
|---|---|
| Total Classes Held | Static count per session |
| Classes Attended | `=COUNTIF('Log'!D:D, A2)` |
| Attendance % | `=(E2/D2)*100` |
| Eligibility | `=IF(F2>=75,"Eligible","Detained")` |

---

## 12. Project Directory Structure

```
c:\Users\108pi\Downloads\ANTI-PROXY\
│
├── frontend/                            ← React 18 + Vite App
│   ├── public/
│   │   └── opencv.js                   ← OpenCV.js WASM binary
│   ├── src/
│   │   ├── pages/
│   │   │   ├── StudentRegister.jsx
│   │   │   ├── StudentAttendance.jsx
│   │   │   ├── FacultyDashboard.jsx
│   │   │   └── AdminPanel.jsx
│   │   ├── components/
│   │   │   ├── LiveCamera.jsx          ← react-webcam + OpenCV.js
│   │   │   ├── QRScanner.jsx           ← html5-qrcode
│   │   │   ├── LivenessCheck.jsx       ← Blink detection
│   │   │   ├── GPSCapture.jsx          ← Geolocation API
│   │   │   ├── AttendanceResult.jsx    ← Status card UI
│   │   │   └── DynamicQRDisplay.jsx    ← Auto-refresh QR for teacher
│   │   ├── utils/
│   │   │   ├── opencvHelper.js         ← OpenCV init + face detect
│   │   │   ├── api.js                  ← axios API calls (centralized)
│   │   │   └── geolocationHelper.js    ← Geolocation promise wrapper
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/                             ← Python FastAPI
│   ├── app/
│   │   ├── main.py                     ← App entrypoint + CORS
│   │   ├── config.py                   ← Thresholds, secret keys
│   │   ├── database.py                 ← SQLAlchemy + SQLite
│   │   ├── models.py                   ← DB ORM models
│   │   ├── schemas.py                  ← Pydantic schemas
│   │   ├── core/
│   │   │   ├── face_engine.py          ← Biometric matching
│   │   │   ├── geo_engine.py           ← Haversine distance
│   │   │   ├── qr_engine.py            ← HMAC token + QR gen
│   │   │   └── excel_engine.py         ← openpyxl workbooks
│   │   └── routers/
│   │       ├── student_routes.py
│   │       ├── session_routes.py
│   │       ├── attendance_routes.py
│   │       └── report_routes.py
│   ├── requirements.txt
│   └── run.py
│
├── storage/                             ← Local Data
│   ├── reference_faces/                ← Registration photos
│   ├── attendance_snaps/               ← Audit snapshots
│   └── excel_reports/                  ← Generated .xlsx files
│
├── tasks/
│   ├── prd-anti-proxy-attendance.md    ← Product Requirements
│   └── plan-anti-proxy-attendance.md   ← Implementation Plan
│
├── architecture.md                      ← This file
├── requirements.txt
└── README.md
```

---

## 13. Deployment Architecture

### Local / College LAN Deployment (Recommended for MVP)
```
College Campus LAN (Wi-Fi)
        │
        ├── Teacher Laptop (port 8000)
        │     └── Python FastAPI (Uvicorn)
        │           └── Serves React build as static files
        │
        └── Student Smartphones
              └── Connect to same Wi-Fi
                    └── Open http://<teacher-laptop-ip>:8000
```

### Production Cloud Deployment (Optional)
```
                    ┌─────────────────┐
   Students ───────►│  Nginx (Proxy)  │◄─── Faculty
                    └────────┬────────┘
                             │
                 ┌───────────┴───────────┐
                 ▼                       ▼
        ┌──────────────┐       ┌──────────────────┐
        │ React Static │       │  FastAPI (Uvicorn)│
        │ (CDN / S3)   │       │  Port 8000        │
        └──────────────┘       └────────┬─────────┘
                                        │
                               ┌────────▼─────────┐
                               │   SQLite / PgSQL  │
                               │   + File Storage  │
                               └──────────────────┘
```

---

> [!TIP]
> **Start with Local LAN deployment.** A single `uvicorn app.main:app --host 0.0.0.0 --port 8000` command on the teacher's laptop makes the entire system accessible to every student on the campus Wi-Fi — no cloud servers, no cost, no internet dependency.

> [!IMPORTANT]
> **Indoor GPS Note:** Smartphone GPS inside concrete buildings typically drifts 8–20 metres. Configure the geofence radius per classroom (e.g. 15m for indoor halls, 5m for open labs). The system stores the actual measured distance in every Excel record for audit purposes.
