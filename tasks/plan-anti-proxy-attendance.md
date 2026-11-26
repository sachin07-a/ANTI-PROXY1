# Technical Architecture & Implementation Plan: Anti-Proxy Attendance System

- **Project:** Anti-Proxy AI-Driven Smart Attendance System
- **File:** `tasks/plan-anti-proxy-attendance.md`
- **Language/Stack:** Python 3.10+ (FastAPI / OpenCV / face_recognition / openpyxl / SQLite)
- **Frontend:** Responsive Mobile-First HTML5 / TailwindCSS / Vanilla ES6 (Camera & Geolocation APIs)

---

## 1. System Architecture Overview

The Anti-Proxy Attendance System utilizes a distributed, multi-factor verification architecture:

```mermaid
flowchart TD
    subgraph Classroom ["Classroom (Physical Presence)"]
        TeacherScreen["Teacher Projector / Laptop Screen\n(Dynamic Rotating QR Code)"]
        StudentDevice["Student Smartphone\n(Mobile Browser Client)"]
    end

    subgraph VerificationGates ["Verification Gates (Dual-Factor)"]
        GPSCapture["Gate 1: Client GPS Capture\n(HTML5 Geolocation API)"]
        FaceCapture["Gate 2: Live Selfie Capture\n(Hardware Camera + Liveness)"]
    end

    subgraph BackendEngine ["Python Backend (FastAPI Core)"]
        QRValidator["QR Token & Expiry Decryption\n(HMAC-SHA256 / JWT)"]
        HaversineEngine["Spatial Distance Engine\n(Haversine Geodesic Math)"]
        FaceEngine["Biometric Facial Engine\n(128D Embedding Match)"]
        AttendanceOrchestrator["Attendance Decision Logic\n(Present vs. Absent vs. Proxy Flag)"]
    end

    subgraph PersistenceLayer ["Data & Storage Layer"]
        DB[(SQLite / PostgreSQL\nRelational Master)]
        ExcelEngine["Excel Engine (openpyxl)\nAuto-Formatted .xlsx Workbooks"]
    end

    TeacherScreen -->|Scanned by| StudentDevice
    StudentDevice --> GPSCapture
    StudentDevice --> FaceCapture
    GPSCapture -->|Send (Lat, Lng, Accuracy)| BackendEngine
    FaceCapture -->|Send Base64 / Multipart Image| BackendEngine
    BackendEngine --> QRValidator
    QRValidator --> HaversineEngine
    QRValidator --> FaceEngine
    HaversineEngine --> AttendanceOrchestrator
    FaceEngine --> AttendanceOrchestrator
    AttendanceOrchestrator --> DB
    AttendanceOrchestrator --> ExcelEngine
```

---

## 2. Technology Stack & Key Integrations

| Subsystem | Selected Technology | Purpose & Rationale |
|---|---|---|
| **Web Framework & API** | **FastAPI (Python 3.10+)** | Asynchronous, high-throughput, auto-generates OpenAPI docs, native Pydantic validation, lightweight footprint. |
| **ASGI Server** | **Uvicorn** | Fast, production-ready ASGI server supporting local LAN hosting and WebSocket/SSE streaming. |
| **Facial Recognition** | **`face_recognition` (dlib)** / **`deepface`** | State-of-the-art 99.38% LFW benchmark accuracy. Computes 128-dimensional vector representations of facial features. Fast Euclidean distance comparison. |
| **Computer Vision & Liveness** | **OpenCV (`opencv-python-headless`)** | Image decoding, normalization, face cropping, lighting equalization (CLAHE), and Eye-Aspect-Ratio (EAR) blink detection. |
| **Geodesic Distance** | **Custom Haversine Engine / `geopy`** | Great-circle distance calculations between spherical coordinates in meters. |
| **Excel Spreadsheet Processing** | **`openpyxl` & `pandas`** | Native `.xlsx` manipulation with cell formatting, color conditional styling (green/red), auto-column sizing, and Excel formulas. |
| **Database ORM** | **SQLAlchemy + SQLite** | Serverless, zero-configuration embedded relational database with foreign key support and fast indexing. |
| **Security & Tokens** | **`itsdangerous` / `PyJWT`** | Cryptographically signed, time-decaying session tokens for dynamic QR codes. |
| **Client Frontend** | **HTML5 + Tailwind CSS (CDN) + `html5-qrcode`** | Zero-install progressive web application that runs directly inside Chrome/Safari on any Android or iPhone. |

---

## 3. Core Technical Integrations Explained

### 3.1 Biometric Facial Verification Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant Browser as Phone Web Client
    participant API as FastAPI Backend
    participant FaceAI as Face Recognition Engine
    participant DB as SQLite Database

    Note over Student,DB: 1. Initial One-Time Registration
    Student->>Browser: Enters Name, USN, Roll No & snaps Reference Photo
    Browser->>API: POST /api/students/register (Multipart Form)
    API->>FaceAI: Detect face & extract 128D embedding vector
    FaceAI-->>API: Embedding Float Array [0.12, -0.45, ... 128 floats]
    API->>DB: Store Student record + Serialized Embedding JSON

    Note over Student,DB: 2. Attendance Verification Flow
    Student->>Browser: Scans QR code inside class
    Browser->>Student: Prompts live front-camera selfie
    Student->>Browser: Takes live photo
    Browser->>API: POST /api/attendance/verify (Live Photo, Token, Lat, Lng)
    API->>DB: Fetch registered reference embedding for USN
    API->>FaceAI: Extract live embedding & compute Euclidean distance
    alt Distance <= 0.50 (Match)
        FaceAI-->>API: Match Confirmed (Similarity: 94.2%)
    else Distance > 0.50 (Mismatch)
        FaceAI-->>API: Proxy Detected / Face Mismatch (Similarity: 38.1%)
    end
```

#### Facial Distance Metric:
The Euclidean distance $D$ between two 128-dimensional facial vectors $u$ and $v$ is given by:
$$D(u, v) = \sqrt{\sum_{i=1}^{128} (u_i - v_i)^2}$$
- **Threshold Rule:**
  - $D \le 0.50$: Same Person (High confidence).
  - $0.50 < D \le 0.60$: Borderline match (Accept with flag).
  - $D > 0.60$: Reject as Impersonator / Proxy.

---

### 3.2 Geofencing & Distance Calculation (Haversine Formula)

The Haversine formula calculates the distance between two points on the Earth's surface (approximated as a sphere with mean radius $R = 6,371,000$ meters) using latitude and longitude in radians:

$$\Delta\phi = \phi_2 - \phi_1 \quad (\text{difference in latitude in radians})$$
$$\Delta\lambda = \lambda_2 - \lambda_1 \quad (\text{difference in longitude in radians})$$
$$a = \sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right)$$
$$c = 2 \cdot \arctan2\left(\sqrt{a}, \sqrt{1-a}\right)$$
$$d = R \cdot c$$

```python
import math

def calculate_haversine_distance(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
    """
    Computes geodesic distance between two points on Earth in meters.
    """
    R = 6371000.0  # Earth radius in meters
    phi1, phi2 = math.radians(lat1), math.radians(lat2)
    delta_phi = math.radians(lat2 - lat1)
    delta_lambda = math.radians(lon2 - lon1)

    a = math.sin(delta_phi / 2.0)**2 + \
        math.cos(phi1) * math.cos(phi2) * math.sin(delta_lambda / 2.0)**2
    c = 2.0 * math.atan2(math.sqrt(a), math.sqrt(1.0 - a))

    return round(R * c, 2)
```

#### Classroom Radius Policy:
- **Configurable Radius Parameter:** `allowed_radius_meters` (Default: $15.0\text{ m}$ for classrooms; adjustable down to $5.0\text{ m}$).
- **GPS Accuracy Discount:** If the phone's browser reports horizontal accuracy $\pm \epsilon$, the effective distance is evaluated as:
  $$\text{effective\_distance} = \max(0.0, d - \epsilon/2)$$
  This prevents valid students from being penalized due to normal indoor GPS fluctuations.

---

### 3.3 Dynamic QR Code & Anti-Sharing Strategy

A major vulnerability in QR attendance systems is students photographing a static QR and sharing it via messaging apps.
To solve this:
1. **Time-Limited Rotating Token (TOTP):** The teacher's screen requests `/api/sessions/{session_id}/live-qr`.
2. The server signs a payload containing:
   $$\text{Token} = \text{Sign}\Big(\{ \text{session\_id}, \text{timestamp}, \text{nonce} \}, \text{SECRET\_KEY}\Big)$$
3. The QR image on the screen updates automatically every **15 to 20 seconds**.
4. The backend rejects any scan whose token timestamp is older than 45 seconds (allowing scanning latency but blocking forwarded images).

---

### 3.4 Excel Spreadsheet Engine (`openpyxl`)

The Excel module automatically maintains structured, professional workbooks.
Each course generates a workbook: `attendance_records/<course_code>_attendance.xlsx`.

#### Workbook Structure:
1. **Tab 1: "Live Session Log"**
   - Columns: `Log ID`, `Session Date`, `Time of Entry`, `USN`, `Roll No`, `Student Name`, `Student Lat`, `Student Lng`, `Classroom Lat`, `Classroom Lng`, `Distance (m)`, `Face Confidence (%)`, `Verification Status`, `Proxy Reason`.
   - Visual Styling:
     - Header: Navy blue background `#1F4E79`, white bold text.
     - Row highlighting: `#E2EFDA` (Light Green) for `Present`, `#FCE4D6` (Light Red) for `Proxy / Mismatch`.
2. **Tab 2: "Master Attendance Summary"**
   - Columns: `USN`, `Roll No`, `Student Name`, `Total Classes Held`, `Classes Attended`, `Attendance %`, `Eligibility Status (>=75%)`.
   - Built-in Excel Formula: `=COUNTIF('Live Session Log'!D:D, A2)` and `=(E2/D2)*100`.

---

## 4. Database Schema Design (SQLite / SQLAlchemy)

```mermaid
erDiagram
    STUDENT ||--o{ ATTENDANCE_RECORD : logs
    CLASSROOM ||--o{ CLASS_SESSION : hosts
    CLASS_SESSION ||--o{ ATTENDANCE_RECORD : records

    STUDENT {
        string usn PK "Unique Student ID (e.g. 1RV21CS001)"
        string roll_number "Roll Number (e.g. CS042)"
        string full_name "Full Name"
        string email "Student Email"
        string department "Branch / Dept"
        string section "Class Section"
        text face_embedding "JSON serialized 128D float vector"
        string photo_path "Local storage path of reference selfie"
        datetime registered_at "Registration Timestamp"
    }

    CLASSROOM {
        string room_id PK "e.g. LH-301"
        string room_name "Lecture Hall 301"
        float latitude "Classroom Center Latitude"
        float longitude "Classroom Center Longitude"
        float allowed_radius_meters "Default 15.0m"
    }

    CLASS_SESSION {
        string session_id PK "UUID"
        string room_id FK "References CLASSROOM"
        string subject_code "e.g. CS501"
        string faculty_name "Prof. Name"
        datetime started_at "Session Start"
        datetime expires_at "Session End"
        boolean is_active "Session State"
    }

    ATTENDANCE_RECORD {
        integer id PK "Auto Increment"
        string session_id FK "References CLASS_SESSION"
        string usn FK "References STUDENT"
        datetime entry_timestamp "Exact Check-in Time"
        float student_lat "Submitted Latitude"
        float student_lng "Submitted Longitude"
        float gps_accuracy "Device Accuracy (m)"
        float calculated_distance "Distance in meters"
        float face_similarity_score "Confidence %"
        string status "PRESENT | REJECTED_GEO | REJECTED_FACE"
        string audit_notes "Diagnostic details"
    }
```

---

## 5. API Endpoint Specifications (FastAPI)

### 5.1 Student Management & Registration
- `POST /api/students/register`
  - Accepts: Multipart Form (name, roll_no, usn, department, section, live_photo file).
  - Action: Validates face presence, extracts 128D vector, writes student record to DB.
  - Returns: `{ "success": true, "usn": "...", "message": "Registered successfully" }`

- `GET /api/students/{usn}`
  - Returns student public profile and registration status.

### 5.2 Classroom & Session Management
- `POST /api/classrooms`
  - Creates or updates classroom GPS coordinates and allowed radius.

- `POST /api/sessions/start`
  - Body: `{ "room_id": "LH-301", "subject_code": "CS501", "duration_minutes": 15 }`
  - Returns: `{ "session_id": "...", "active_until": "..." }`

- `GET /api/sessions/{session_id}/dynamic-qr`
  - Returns dynamic rotating SVG / Base64 PNG QR code embedding a signed HMAC timestamp token.

- `POST /api/sessions/{session_id}/close`
  - Manually ends attendance window and triggers final Excel generation.

### 5.3 Attendance Verification & Submission
- `POST /api/attendance/verify`
  - Accepts: Multipart Form:
    - `session_id`: UUID
    - `token`: Signed QR payload
    - `usn`: Student USN
    - `latitude`: Float
    - `longitude`: Float
    - `accuracy`: Float
    - `live_photo`: Image file / Base64
  - Multi-gate Validation:
    1. Validates QR token validity & session active state.
    2. Calculates distance to classroom via Haversine. Check $d \le \text{radius}$.
    3. Compares live photo to reference embedding. Check distance $\le 0.50$.
    4. If both pass $\to$ Record `PRESENT`. Else record corresponding `REJECTED_*`.
    5. Appends record to SQLite and synchronizes with `.xlsx`.
  - Returns: Detailed verification result with calculated distance, confidence %, and status.

### 5.4 Reporting & Export
- `GET /api/reports/{session_id}/excel`
  - Direct download of generated `.xlsx` workbook.
- `GET /api/reports/subject/{subject_code}/summary`
  - Real-time aggregated statistics (total classes, student percentages).

---

## 6. Project Directory Structure

```plaintext
c:\Users\108pi\Downloads\ANTI-PROXY\
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI application entrypoint & middleware
│   ├── config.py                # Environment configs (Thresholds, Secret Keys, Paths)
│   ├── database.py              # SQLite connection, engine & SessionLocal
│   ├── models.py                # SQLAlchemy DB models (Student, Session, Record)
│   ├── schemas.py               # Pydantic request/response schemas
│   │
│   ├── core/                    # Core algorithms and verification engines
│   │   ├── __init__.py
│   │   ├── face_engine.py       # Biometric embedding & Euclidean distance matching
│   │   ├── geo_engine.py        # Haversine distance & geofence boundary checks
│   │   ├── qr_engine.py         # Dynamic token signing and QR generation
│   │   └── excel_engine.py      # openpyxl workbook creation, formatting, and sync
│   │
│   ├── routers/                 # Modular API route controllers
│   │   ├── __init__.py
│   │   ├── student_routes.py    # Student registration & lookup
│   │   ├── session_routes.py    # Faculty session creation & live QR
│   │   ├── attendance_routes.py # Check-in validation & processing
│   │   └── report_routes.py     # Excel export & statistics
│   │
│   ├── static/                  # Client-side web assets
│   │   ├── css/
│   │   │   └── styles.css       # Tailwind utility / custom styles
│   │   └── js/
│   │       ├── student_app.js   # Camera handling, QR scan, GPS extraction
│   │       ├── faculty_app.js   # Live session monitor & dynamic QR refresh
│   │       └── html5-qrcode.min.js
│   │
│   └── templates/               # Jinja2 / HTML templates
│       ├── base.html            # Responsive mobile layout shell
│       ├── register.html        # Student one-time registration screen
│       ├── attendance.html      # Student QR scan + selfie capture flow
│       ├── faculty.html         # Teacher dashboard & projector QR screen
│       └── reports.html         # Attendance records & Excel download
│
├── storage/                     # Local data directories
│   ├── reference_faces/         # Stored registration photos (encrypted/hashed)
│   ├── attendance_snaps/        # Audit snapshots of verification attempts
│   └── excel_reports/           # Generated .xlsx attendance workbooks
│
├── tests/                       # Automated test suite
│   ├── test_geo.py              # Unit tests for Haversine calculations
│   ├── test_face.py             # Face verification & threshold tests
│   └── test_excel.py            # Excel creation and format verification
│
├── tasks/                       # Project specifications & plans
│   ├── prd-anti-proxy-attendance.md
│   └── plan-anti-proxy-attendance.md
│
├── requirements.txt             # Python dependencies
├── README.md                    # Setup, running, and testing guide
└── run.py                       # Quickstart runner script
```

---

## 7. Phased Implementation Roadmap

### Phase 1: Foundation & Data Layer (Day 1)
- [ ] Initialize Python virtual environment and configure `requirements.txt`.
- [ ] Create SQLite database models (`Student`, `Classroom`, `ClassSession`, `AttendanceRecord`) via SQLAlchemy.
- [ ] Implement Haversine distance engine with comprehensive unit tests for varying GPS coordinates.
- [ ] Build Excel synchronization utility using `openpyxl` with custom styling and formula generation.

### Phase 2: Biometric & Vision Engine (Day 2)
- [ ] Implement `face_engine.py` using `face_recognition` / `OpenCV`.
- [ ] Create feature vector serialization/deserialization for database persistence.
- [ ] Write face distance comparison functions with strict threshold gating ($D \le 0.50$).
- [ ] Add basic liveness check (preventing static photo uploads via camera stream constraints).

### Phase 3: Session & Dynamic QR System (Day 3)
- [ ] Implement cryptographic HMAC token generator with 20-second validity windows.
- [ ] Build faculty session creator (setting classroom coordinates and allowable radius).
- [ ] Develop dynamic QR generation endpoint serving live rotating SVG/PNG images.

### Phase 4: Mobile Web Client & Hardware Access (Day 4)
- [ ] Build mobile-responsive student portal (`register.html` and `attendance.html`).
- [ ] Integrate HTML5 Geolocation API with high accuracy (`navigator.geolocation.getCurrentPosition`).
- [ ] Integrate client-side QR scanning library (`html5-qrcode`).
- [ ] Implement WebRTC front-camera selfie capture canvas (`navigator.mediaDevices.getUserMedia`).

### Phase 5: Multi-Gate Orchestration & Excel Sync (Day 5)
- [ ] Connect student submission to `/api/attendance/verify`.
- [ ] Orchestrate concurrent validation: QR Token $\to$ Haversine Geofence $\to$ Face Matching.
- [ ] Record result in SQLite and append row to session Excel sheet.
- [ ] Build live faculty monitor updating student check-ins in real time.

### Phase 6: Edge Cases, Testing & Hardening (Day 6)
- [ ] Test edge cases:
  - Student inside classroom vs. student in cafeteria (100m away).
  - Registered photo vs. proxy friend photo (impersonation test).
  - Offline/low-accuracy GPS handling.
  - Excel concurrency lock protection during rapid class submissions.
- [ ] Add one-click export button for teachers to download completed `.xlsx` files.

---

## 8. Verification & Test Plan

| Test ID | Test Scenario | Input Data | Expected Result |
|---|---|---|---|
| **VT-GEO-01** | Student exactly at classroom center | Student: $(12.97160, 77.59460)$, Class: $(12.97160, 77.59460)$ | Distance $= 0.0\text{ m} \le 15\text{ m}$; Geofence passes. |
| **VT-GEO-02** | Student in nearby corridor (6m away) | Student: $(12.97165, 77.59460)$, Class: $(12.97160, 77.59460)$ | Distance $\approx 5.56\text{ m} \le 15\text{ m}$; Geofence passes. |
| **VT-GEO-03** | Student in hostel / outside building | Student: $(12.97250, 77.59460)$, Class: $(12.97160, 77.59460)$ | Distance $\approx 100.1\text{ m} > 15\text{ m}$; Rejected with status `REJECTED_GEO`. |
| **VT-BIO-01** | Legitimate student live selfie | Live photo of registered student | Euclidean distance $\le 0.45$; Face verification passes. |
| **VT-BIO-02** | Friend proxy attempt | Live photo of classmate attempting to proxy | Euclidean distance $\ge 0.65$; Rejected with status `REJECTED_FACE`. |
| **VT-QR-01** | Expired / forwarded QR screenshot | Token generated 3 minutes prior | Server rejects token as expired. |
| **VT-XLS-01** | Concurrent Excel generation | 50 simultaneous check-ins | Excel file updates without file corruption or race conditions. |
