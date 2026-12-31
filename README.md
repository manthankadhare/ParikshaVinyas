<div align="center">

# ParikshaVinyas (परीक्षाविन्यास)
### Smart Examination Hall & Seat Allocation Management System

> *Plan Smart. Allocate Fairly. Examine Seamlessly.*

[![Live Demo](https://img.shields.io/badge/Live_Demo-pariksha--vinyas.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://pariksha-vinyas.vercel.app)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Tests](https://img.shields.io/badge/Automated_Tests-46_Passing-059669?style=for-the-badge&logo=pytest&logoColor=white)](tests/)

**Institution:** UPL University of Sustainable Technology (SRICT) &bull; **Subject:** Software Testing & Quality Assurance (CO2405)

</div>

---

## Table of Contents

- [Live Demo & Credentials](#live-demo--credentials)
- [Overview & STQA Scope](#overview--stqa-scope)
- [Key Functional Modules](#key-functional-modules)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Local Setup & Run](#local-setup--run)
- [Automated Testing](#automated-testing)
- [STQA Test Case Summary](#stqa-test-case-summary)
- [Verified Defect Fixes](#verified-defect-fixes)
- [Documentation](#documentation)
- [Author](#author)

---

## Live Demo & Credentials

**Production URL:** [https://pariksha-vinyas.vercel.app](https://pariksha-vinyas.vercel.app)

The app is pre-seeded with realistic demonstration accounts so evaluators can explore every role immediately:

| Role | Username / Enrollment | Password | Access Rights |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | `Admin@2026` | Full system administration & STQA hub |
| **Invigilator** | `invig_sharma` *(or `invig_patil`, `invig_deshmukh`)* | `Invig@2026` | Assigned hall duty roster & attendance sheets |
| **Student** | `EN2026101` *(up to `EN2026160`)* | `Student@6101` | Personal exam schedule, seat & admit pass |

> Student password format: `Student@<Last4DigitsOfEnrollment>`
>
> **Serverless Note:** On Vercel (`VERCEL=1`), SQLite initializes and auto-seeds in `/tmp/parikshavinyas.db` on cold start. For persistent multi-session storage across serverless instances, configure `DATABASE_URL` with a managed PostgreSQL database in Vercel Environment Variables.

---

## Overview & STQA Scope

**ParikshaVinyas** is a full-stack academic examination management platform built to automate exam scheduling, hall inventory management, capacity planning, and intelligent seat allocation.

Engineered specifically for a **Software Testing and Quality Assurance (STQA)** mini project, the system demonstrates:

- Modular, testable Flask Blueprint architecture with strict Role-Based Access Control (RBAC).
- **Boundary Value Analysis (BVA)** for hall capacities, dimensions, and academic semester limits.
- **Equivalence Partitioning (EP)** and **Decision Table Testing** for scheduling and input validation.
- Deterministic & combinatorial allocation algorithms (Sequential, Reproducible Random with seed, Mixed Course/Division interleaving).
- Atomic database transactions with rollback protection against partial allocation states.
- **46 automated tests** using **Pytest** and **Playwright** (unit, integration, defect regression, and end-to-end browser flows).
- An integrated **STQA Quality Engineering Workspace** with test case management, defect tracking, and AI-assisted test case synthesis.

---

## Key Functional Modules

1. **Executive Operations Dashboard** — Real-time metrics for usable hall capacity, candidate counts, scheduled exams, and Chart.js visualizations.
2. **Student Candidate Directory** — CRUD management, search, multi-criteria filtering, profile dossiers, and CSV bulk import with per-row error reporting.
3. **Examination Hall & Grid Engine** — Dynamic row × column configuration, gross capacity calculation, blocked/damaged desk management, and net usable capacity tracking.
4. **Academic Curriculum & Exam Scheduling** — Course/subject management, temporal overlap collision detection, and automatic candidate eligibility linking.
5. **Intelligent Seat Allocation Engine**
   - *Sequential:* Ordered by enrollment number across available desks.
   - *Mixed Course / Division:* Checkerboard interleaving to minimize malpractice.
   - *Randomized (Seeded):* Deterministic shuffle for reproducible QA verification.
   - *Atomic Transactions:* Full rollback on capacity shortage — zero orphaned records.
6. **Manual Allocation & Seat Swapping** — Reassignment overrides, bidirectional seat exchange without unique-key collision, and audit logs.
7. **Official ReportLab PDF Reports** — Branded seating charts, hall door-posting attendance sheets, and candidate admit slips.
8. **Role-Based Portals** — Dedicated dashboards and route guards for Admin, Invigilator, and Student roles.
9. **STQA Testing Hub & AI Workspace** — Preloaded manual test matrix, defect lifecycle tracker (`Severity`, `Priority`, `Status`), and AI test synthesizer.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.12, Flask 3.0.3, Flask-Login, Flask-WTF (CSRF), Flask-Migrate |
| **Database & ORM** | SQLAlchemy, SQLite (local/serverless) & PostgreSQL-ready via `DATABASE_URL` |
| **PDF Generation** | ReportLab 4.2.5 |
| **Frontend** | HTML5, CSS3, Bootstrap 5.3, JavaScript (ES6+), Jinja2, Chart.js, Lucide Icons |
| **Automated Testing** | Pytest 8.3.3, Playwright 1.48.0 (Chromium E2E) |
| **Deployment** | Vercel (Python 3.12 Serverless WSGI via `wsgi.py`) |

---

## Architecture

```
                        ┌─────────────────────────┐
                        │      Administrator      │
                        └────────────┬────────────┘
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
┌─────────────────┐        ┌───────────────────┐       ┌───────────────────┐
│  Student Mgmt   │        │    Hall & Grid    │       │  Exam Scheduling  │
│   CRUD & CSV    │        │  Capacity & Desk  │       │ Timetable & Slot  │
└────────┬────────┘        └─────────┬─────────┘       └─────────┬─────────┘
         │                           │                           │
         └───────────────────────────┼───────────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │  Seat Allocation Engine │
                        │ • Sequential (Roll No)  │
                        │ • Mixed Course (Grid)   │
                        │ • Randomized (Seeded)   │
                        └────────────┬────────────┘
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
┌─────────────────┐        ┌───────────────────┐       ┌───────────────────┐
│   Visual Grid   │        │  Reports & PDFs   │       │   Student Pass    │
│   Color Desks   │        │  Hall Charts/CSV  │       │   Personal Slip   │
└─────────────────┘        └───────────────────┘       └───────────────────┘
```

---

## Project Structure

```text
ParikshaVinyas/
├── app/
│   ├── forms/              # WTForms validation classes
│   ├── models/             # SQLAlchemy models (User, Student, Hall, Exam, QA, Audit)
│   ├── routes/             # 12 modular Flask Blueprints (RBAC-protected)
│   ├── services/           # Allocation engine, ReportLab PDFs, AI QA & audit services
│   ├── static/             # Custom CSS design system & JS seating grid
│   ├── templates/          # Jinja2 Bootstrap 5 templates
│   └── utils/              # Role & authorization decorators
├── docs/
│   ├── database_schema.md
│   ├── manual_test_cases.csv
│   ├── manual_test_cases.md
│   └── STQA_Project_Report.md
├── scripts/
│   ├── seed_database.py    # Preloads demo accounts, halls, students & exams
│   ├── reset_database.py   # Clean DB reset utility
│   ├── seed_qa_defects.py
│   ├── verify_system_live.py
│   └── live_browser_qa_audit.py
├── tests/
│   ├── unit/               # Model, allocation engine & 12 defect regression tests
│   ├── integration/        # Auth, RBAC, routes & PDF generation tests
│   └── automation/         # 20 Playwright E2E browser scenarios
├── config.py               # Local, Vercel & TestConfig definitions
├── run.py                  # Local development entrypoint
├── wsgi.py                 # Vercel production WSGI entrypoint
├── vercel.json             # Vercel serverless function config
├── .python-version         # Pinned Python 3.12 runtime
├── requirements.txt        # Production runtime dependencies
├── requirements-dev.txt    # Dev & testing dependencies (pytest, playwright)
└── pytest.ini
```

---

## Local Setup & Run

### 1. Clone & Create Virtual Environment
```powershell
git clone https://github.com/manthankadhare/ParikshaVinyas.git
cd ParikshaVinyas
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2. Install Dependencies
```powershell
# Production runtime dependencies
pip install -r requirements.txt

# Optional: Install testing dependencies (Pytest & Playwright)
pip install -r requirements-dev.txt
playwright install chromium
```

### 3. Seed Database
```powershell
python scripts\seed_database.py
```
*(Reset anytime using `python scripts\reset_database.py`)*

### 4. Start the Application
```powershell
python run.py
```
Open **`http://127.0.0.1:5000`** in your browser.

---

## Automated Testing

The repository includes **46 automated Pytest tests** across unit, integration, regression, and Playwright E2E layers:

```powershell
# Unit, integration & defect regression suite (26 tests)
pytest tests\unit tests\integration -v

# Playwright E2E browser automation suite (20 tests)
pytest tests\automation\test_e2e_scenarios.py -v

# Run full suite (46 tests)
pytest -v
```

*(E2E screenshots are saved automatically to `test_reports/screenshots/`, which is git-ignored.)*

---

## STQA Test Case Summary

Full matrices are documented in [`docs/manual_test_cases.md`](docs/manual_test_cases.md) (42 cases including defect regressions) and [`docs/manual_test_cases.csv`](docs/manual_test_cases.csv) (30 core manual test cases).

| Technique / Category | Total Cases | Passed | Failed |
| :--- | :---: | :---: | :---: |
| Boundary Value Analysis (BVA) | 6 | 6 | 0 |
| Equivalence Partitioning (EP) | 8 | 8 | 0 |
| Decision Table Testing | 3 | 3 | 0 |
| State Transition Testing | 4 | 4 | 0 |
| Security & Role-Based Access (RBAC) | 4 | 4 | 0 |
| Data Integrity & Unique Constraints | 5 | 5 | 0 |
| Defect Regression Test Cases | 12 | 12 | 0 |
| **Total (post-remediation)** | **42** | **42** | **0** |

---

## Verified Defect Fixes

All tracked defects in the STQA Defect Hub (`/admin/qa/defects`) are resolved and guarded by regression tests in [`tests/unit/test_qa_defect_regressions.py`](tests/unit/test_qa_defect_regressions.py):

| Bug ID | Severity / Priority | Summary | Fix Implemented |
| :--- | :---: | :--- | :--- |
| `BUG_ALLOC_001` | Critical / P1 | Partial allocation commit on capacity overflow | Pre-allocation seat count validation & atomic rollback |
| `BUG_SCHED_002` | High / P2 | Timetable collision for same-semester exams | Temporal interval overlap SQL validation |
| `BUG_GRID_003` | Medium / P2 | Desk blocking permitted on occupied seat | Active allocation occupancy guard before blocking |
| `BUG_SCHED_004` | High / P1 | Exam edit timetable collision bypass | Exclusion overlap query on `exam.py` edit route |
| `BUG_DATA_005` | High / P2 | CSV batch import crash on duplicate rows | In-batch tracking sets & per-row error logging |
| `BUG_HALL_006` | High / P2 | Hall resize truncating active seat allocations | Active seat bounds validation before resizing |
| `BUG_ACAD_007` | Medium / P2 | Course delete FK crash with linked exams | Referential dependency guard before delete |
| `BUG_ALLOC_008` | Critical / P1 | Data loss on force re-allocation overflow | Capacity pre-check prior to deleting old seats |
| `BUG_ALLOC_009` | High / P2 | Manual allocation WTForms choice error on POST | Prioritize `request.form.get('examination_id')` |
| `BUG_SEC_010` | High / P1 | IDOR bypass on invigilator hall roster | Enforce `InvigilatorAssignment` ownership check |
| `BUG_SEC_011` | Medium / P2 | Open redirect vulnerability (CWE-601) on login | `urllib.parse.urlsplit` local-path sanitization |
| `BUG_DASH_012` | Low / P3 | Dashboard usable capacity skewed by inactive halls | Filter capacity aggregation strictly to active halls |
| `BUG_SEC_013` | Medium / P3 | Missing defensive HTTP security headers | `@app.after_request` headers (`X-Frame-Options`, `nosniff`, `Referrer-Policy`) |
| `BUG_STUD_014` | Medium / P2 | Student profile edit duplicate email crash | Pre-commit email uniqueness check |
| `BUG_HALL_015` | Low / P3 | Seat blocking blocked by cancelled/completed exams | Filter checks to active examination statuses only |

---

## Documentation

- [STQA Project Report (`docs/STQA_Project_Report.md`)](docs/STQA_Project_Report.md)
- [Database Schema (`docs/database_schema.md`)](docs/database_schema.md)
- [Manual Test Cases (`docs/manual_test_cases.md`)](docs/manual_test_cases.md)
- [Manual Test Cases CSV (`docs/manual_test_cases.csv`)](docs/manual_test_cases.csv)

---

## Author

**Manthan Kadhare**  
B.E. Computer Engineering &bull; UPL University of Sustainable Technology  
[GitHub](https://github.com/manthankadhare) &bull; [LinkedIn](https://www.linkedin.com/in/manthankadhare/) &bull; `manthankadhare@gmail.com`

---

<div align="center">
<sub>All Rights Reserved &copy; 2026 ParikshaVinyas &bull; Built for Academic Excellence in Software Testing & Quality Assurance</sub>
</div>
