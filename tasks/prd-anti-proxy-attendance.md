# Product Requirements Document (PRD): Anti-Proxy Smart Attendance System

- **Project Name:** Anti-Proxy AI-Driven Smart Attendance System
- **Document Version:** 1.0.0
- **Status:** Draft / Approved for Planning
- **Author:** Senior Architect & Product Engineering
- **Target Platform:** Cross-Platform Mobile Web App (Student) + Desktop/Tablet Dashboard (Faculty/Admin) + Python Backend

---

## 1. Introduction / Overview

### 1.1 Problem Statement
In educational institutions, manual roll-call attendance using pen and paper suffers from severe operational inefficiencies:
1. **Instructional Time Wastage:** Taking manual attendance consumes 15–25 minutes of a typical 50–60 minute lecture period (~30–40% lost teaching time).
2. **Proxy Attendance / Buddy Punching:** Students routinely sign attendance registers or respond on behalf of absent peers, compromising academic integrity and official records.
3. **Data Loss & Administrative Overhead:** Paper sheets are susceptible to physical damage, transcription errors, and manual computation burdens when compiling monthly or semester attendance percentages for university audits.

### 1.2 Proposed Solution
The **Anti-Proxy Smart Attendance System** is an automated, fraud-resistant verification system built with Python. 

Students register once with their verified identity (Name, Roll Number, USN) and a high-resolution reference photo. During class, the student enters the room, scans a secure classroom-specific QR code on their smartphone, captures an immediate live selfie with anti-spoofing liveness checks, and transmits their real-time device GPS coordinates. 

The system validates two critical gates:
1. **Biometric Facial Verification:** Compares the live face capture against the registered reference embedding using deep facial recognition.
2. **Spatial Geofencing:** Computes the geodesic distance between the student's live location and the classroom's coordinates using the Haversine formula, ensuring the student is physically inside the designated perimeter (configurable radius, e.g., 5–15 meters).

Once verified, the record is immediately logged into a relational database and synchronized into structured Excel spreadsheets (`.xlsx`) tracking timestamps, coordinates, distance delta, match confidence, and attendance status.

---

## 2. Goals & Objectives

- **Eliminate Proxy Attendance:** Guarantee with $\ge 98\%$ confidence that the student physically marked present is the genuine student inside the classroom.
- **Save Instructional Time:** Reduce attendance capture time per student to under 10 seconds, and total classroom overhead from 25 minutes to $\le 2$ minutes.
- **Automated Data Processing:** Maintain an auto-updating Excel workbook containing per-session logs, student summaries, distance calculations, and attendance percentage metrics.
- **Zero Expensive Hardware:** Run on standard student smartphones (via modern mobile browser) and teacher laptops/tablets, requiring no dedicated biometric fingerprint scanners or proprietary RFID terminals.

---

## 3. User Personas

| Persona | Role | Primary Pain Point | System Interaction |
|---|---|---|---|
| **Student** | Attends lectures, marks attendance | Wants quick, frictionless check-in without waiting in lines | Scans classroom QR, takes live selfie, submits location. |
| **Faculty / Teacher** | Conducts lectures | Loses lecture time taking attendance; burdened by proxy issues | Starts session, displays dynamic QR code, views real-time attendance dashboard, exports Excel reports. |
| **Department Admin** | Manages courses, students, compliance | Needs reliable attendance analytics for semester exams and accreditation | Manages student registrations, audits flagged proxy attempts, downloads compiled attendance sheets. |

---

## 4. User Stories

### US-001: Student One-Time Biometric & Academic Registration
**Description:** As a student, I want to register my profile (Name, Roll Number, USN, Department, Section) and take a clear reference live photo so that the system can verify my identity in future classes.

**Acceptance Criteria:**
- [ ] Registration form validates unique USN and Roll Number.
- [ ] Web camera interface captures reference image and runs quality checks (single face detected, adequate lighting, neutral expression).
- [ ] 128D/512D facial feature vector (embedding) is extracted and stored securely in the database along with encrypted profile data.
- [ ] Form rejects multi-face captures or images without a clear human face.
- [ ] Profile created successfully with status `Active`.
- [ ] Verify responsive registration UI across mobile and desktop browsers.

### US-002: Faculty Class Session Initialization & QR Generation
**Description:** As a teacher, I want to select my subject, section, and classroom and generate an attendance session QR code so that students currently inside the classroom can scan and mark attendance.

**Acceptance Criteria:**
- [ ] Teacher selects Course/Subject, Classroom location, and active time window (e.g., 10 minutes).
- [ ] System generates a signed session token embedded within a high-contrast QR code.
- [ ] Session stores classroom reference coordinates (Latitude, Longitude) and allowable radius (default 15m, configurable).
- [ ] QR code can be displayed full-screen on classroom projector or teacher tablet.
- [ ] Expired sessions reject any subsequent submission attempts.

### US-003: QR Code Scanning & Client Geolocation Acquisition
**Description:** As a student, I want to scan the classroom QR code using my phone's camera and automatically transmit my device's live coordinates so that my presence within the classroom can be validated.

**Acceptance Criteria:**
- [ ] In-browser QR scanner detects valid session token instantly via device camera.
- [ ] Client requests HTML5 Geolocation API with `enableHighAccuracy: true`.
- [ ] System captures latitude, longitude, and geolocation accuracy metric (in meters).
- [ ] If GPS permission is denied or accuracy is too low (>50m drift), an actionable alert instructs the student to enable location services.

### US-004: Live Anti-Spoofing Selfie Capture
**Description:** As a student, I want to take a live selfie inside the attendance portal so that the system can verify I am physically present and not using a prerecorded photo.

**Acceptance Criteria:**
- [ ] Mobile web camera interface opens directly facing front camera (`facingMode: "user"`).
- [ ] File upload from gallery/storage is disabled; only real-time video snapshot is permitted.
- [ ] Lightweight client-side / server-side liveness check (e.g. eye-blink detection, head movement challenge, or OpenCV eye aspect ratio).
- [ ] Image frame is compressed and streamed securely over HTTPS to backend verification endpoint.

### US-005: Biometric Face Matching & Identity Verification
**Description:** As the attendance system backend, I want to compare the live attendance selfie against the registered student reference photo to ensure accurate identity matching.

**Acceptance Criteria:**
- [ ] Backend detects face bounding box and extracts live face embedding vector.
- [ ] Computes Euclidean / Cosine distance against registered reference embedding for the claimed USN.
- [ ] Verification passes if similarity confidence $\ge$ configurable threshold (e.g. distance $\le 0.50$ on dlib / FaceNet scale).
- [ ] If face does not match, flag attempt as `Proxy Attempt - Face Mismatch` and log incident with timestamp.

### US-006: Geofence Distance Calculation & Validation
**Description:** As the attendance system backend, I want to calculate the exact geodesic distance between the student's GPS coordinate and the classroom coordinate to ensure physical proximity.

**Acceptance Criteria:**
- [ ] Computes great-circle distance using standard Haversine formula in Python.
- [ ] Compares calculated distance $D$ against allowable geofence radius $R$ (e.g., $R = 10\text{m} - 15\text{m}$, with fallback tolerance for indoor GPS jitter).
- [ ] If $D \le R$, spatial verification passes.
- [ ] If $D > R$, mark status as `Rejected - Out of Geofence Range` and record computed distance (e.g., "Student was 142m away").

### US-007: Attendance Logging & Real-Time Excel Sheet Sync
**Description:** As a teacher and administrator, I want verified attendance records to be automatically written and formatted in an Excel workbook (`.xlsx`) so that reports are instantly ready for institutional audits.

**Acceptance Criteria:**
- [ ] Each session writes an attendance entry with:
  - Timestamp (YYYY-MM-DD HH:MM:SS)
  - USN & Roll Number
  - Student Name
  - Session / Subject Name
  - Student Latitude & Longitude
  - Classroom Latitude & Longitude
  - Computed Distance (meters, rounded to 2 decimals)
  - Face Match Confidence Score (%)
  - Status (`Present`, `Absent`, `Rejected - Geo`, `Rejected - Face`)
- [ ] Uses Python (`openpyxl` / `pandas`) to append records safely without corrupting concurrent writes.
- [ ] Generates a summary tab calculating total classes held, attended, and percentage per student.
- [ ] Color-codes statuses (Green for Present, Red for Absent, Yellow for Flagged).

### US-008: Real-Time Faculty Attendance Monitoring Dashboard
**Description:** As a teacher, I want to see a live updating roster of students marking attendance during the active session so I can immediately view attendance counts.

**Acceptance Criteria:**
- [ ] Teacher dashboard lists enrolled students with live status indicators.
- [ ] Live counter increments in real-time as students submit valid attendance.
- [ ] Flagged or rejected attempts appear in an audit review drawer with captured photo and reason.
- [ ] Teacher has one-click action to close session and download the generated Excel report.

---

## 5. Functional Requirements (FR)

| ID | Requirement Statement |
|---|---|
| **FR-1** | The system must provide a web-based student registration module storing Name, USN, Roll Number, Department, Section, and facial reference biometric embeddings. |
| **FR-2** | Reference photos must be stored as normalized, encrypted facial feature vectors (embeddings) rather than raw plaintext biometrics. |
| **FR-3** | The system must allow faculty to register and calibrate classroom coordinates (Latitude, Longitude, Altitude, Geofence Radius in meters). |
| **FR-4** | The faculty session generator must produce signed QR codes containing session ID, room ID, timestamp, and a cryptographic HMAC-SHA256 signature to prevent tampering. |
| **FR-5** | The student client must access the device's rear camera for QR scanning and front camera for live selfie capture via HTML5 `MediaDevices`. |
| **FR-6** | The client must capture precise GPS coordinates using the HTML5 Geolocation API with high-accuracy mode enabled. |
| **FR-7** | The system must calculate distance using the Haversine formula: $$d = 2r \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)}\right)$$ |
| **FR-8** | Geofence verification must evaluate whether the distance $d \le \text{Threshold}$ (default 10m–15m, adjustable down to 4m–5m in outdoor/open-air setups). |
| **FR-9** | Facial verification must compare the live selfie against the registered student embedding using dlib / OpenCV / DeepFace distance metrics. |
| **FR-10** | Liveness verification must detect static photo spoofing (e.g., photo of a photo on another smartphone screen) via blink detection, texture analysis, or multi-frame micro-movement checks. |
| **FR-11** | The system must prevent duplicate submissions: a student USN can only submit attendance once per class session ID. |
| **FR-12** | The backend must record all successful and failed attendance attempts in a SQLite/PostgreSQL relational database. |
| **FR-13** | The system must generate and maintain an automated Excel workbook (`attendance_<subject>_<date>.xlsx`) using `openpyxl`. |
| **FR-14** | The Excel report must include timestamp, USN, student name, student GPS coordinates, classroom coordinates, distance delta (meters), face similarity percentage, and final status. |
| **FR-15** | The faculty dashboard must provide one-click download of the updated Excel workbook and CSV export. |

---

## 6. Non-Goals (Out of Scope for Initial Release)

- **Native App Store Distribution:** Not building native Swift (iOS) or Kotlin (Android) apps initially; a responsive Progressive Web App (PWA) delivers 100% device compatibility with zero installation overhead.
- **Hardware Beacon / BLE Triangulation:** Dedicated Bluetooth low-energy hardware beacons or RFID door gates will not be built in v1.0.
- **University Fee / Grade Portal Integration:** Integration with external legacy ERP grading databases is out of scope; output will be standardized Excel/CSV files compatible with any university import tool.
- **Automated Grade Penalty Calculations:** System records and highlights attendance percentages; automated punitive grading triggers are left to faculty policy.

---

## 7. Technical Considerations & Practical Realities

### 7.1 Real-World Indoor GPS Physics & Calibration
> [!IMPORTANT]
> **Indoor GPS Limitation & Recommended Threshold:**
> Standard smartphone GPS satellite signals degrade when passing through multi-story concrete academic buildings. While consumer GPS provides 3–5 meter accuracy outdoors under clear skies, indoor accuracy is typically **8 to 20 meters**.
> - Enforcing a strict 4–5 meter threshold indoors without calibration may cause false rejections of legitimate students seated in corners.
> - **Recommendation:** Make the geofence radius **dynamically configurable per classroom** (e.g., 5m for open-air labs, 15m for large lecture halls). Provide an optional secondary check (Campus Wi-Fi SSID / BSSID validation or dynamic rolling QR).

### 7.2 Anti-Cheat & Anti-Proxy Security Strategy
1. **Dynamic Rolling QR Codes:** To prevent a student in class from photographing the QR code and texting it to absent friends, the faculty projector displays a QR code that automatically rotates every 15–20 seconds using a time-based one-time token (TOTP / cryptographic timestamp).
2. **Device Hardware Camera Enforcement:** Client browser requests direct hardware camera stream; image file upload dialog is disabled to prevent uploading saved photos.
3. **Liveness Detection:** Checks for eye-blinks or active camera challenge (e.g. "turn head slightly left" or smile detection) before accepting the capture.

---

## 8. Success Metrics

- **Attendance Time Reduction:** Attendance completion for a class of 60 students drops from 20 minutes to $\le 2$ minutes in parallel.
- **Proxy Elimination:** Proxy attendance rate drops to $0\%$ verified cases under combined face + geofence gates.
- **Verification Accuracy:** False Acceptance Rate (FAR) $\le 0.1\%$; False Rejection Rate (FRR) $\le 2.0\%$ under normal classroom lighting.
- **Export Reliability:** $100\%$ valid, corruption-free Excel spreadsheets generated automatically after every lecture session.

---

## 9. Open Questions & Faculty Decisions

1. **Classroom Location Setting:** Will faculty calibrate classroom coordinates once per room from an admin map, or capture their current laptop/phone GPS at the start of class? *(Recommended: Pre-configured classroom master list with fine-tuning).*
2. **Wi-Fi SSID Matching:** Should campus Wi-Fi verification be added as an optional fallback if GPS accuracy degrades inside basement lecture halls? *(Recommended: Yes, capture connected network details where available).*
3. **Late Attendance Window:** How long should a session QR remain active? (e.g., first 10 minutes of class, or manual closure by faculty).
