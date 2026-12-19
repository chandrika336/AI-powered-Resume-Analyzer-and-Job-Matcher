# Resume Analyzer & Job Matcher

Upload a PDF resume, paste a job description, and get:

- an **ATS-style compatibility score (0-100)** with a breakdown (skills 40%, keyword overlap 25%, experience 20%, education 15%)
- **matched and missing skills**, with gaps ranked high / medium / low priority
- **course and portfolio-project recommendations** that close those gaps
- **technical and behavioral interview questions** tailored to the job and your gaps
- a **history** of every analysis, stored in PostgreSQL

| Layer | Tech |
|---|---|
| Frontend | React 18 (Vite), Tailwind CSS 4, Axios |
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, python-multipart |
| PDF | PyMuPDF (fitz), optional OCR fallback for scanned PDFs |
| AI | Google Gemini via `google-genai` (`gemini-2.5-flash` by default), structured JSON output |
| Database | PostgreSQL 16, SQLAlchemy 2.0, psycopg2-binary (tables auto-created on startup) |

## How scoring works

Gemini does the language understanding (parse the resume, extract the job's requirements, write recommendations). **The score itself is computed in plain Python**, so it is explainable and repeatable:

| Component | Weight | How |
|---|---|---|
| Skills match | 40% | required skills count 1.0, preferred 0.5; aliases are normalised (`js` = JavaScript, `k8s` = Kubernetes) |
| Keyword overlap | 25% | share of the job's ATS keywords found in the resume text |
| Experience | 20% | resume years / minimum years requested (capped at 100%) |
| Education | 15% | highest degree level on the resume vs the level requested |

If `GEMINI_API_KEY` is empty, or a Gemini call fails, every step falls back to a deterministic offline engine. Each report includes `engine` (`gemini`, `hybrid` or `fallback`) and `warnings`, so you know which path ran.

## Project layout

```
resume-analyzer-matcher/
├── docker-compose.yml          PostgreSQL 16 for local dev (optional)
├── .env.example                optional overrides for docker-compose
├── .vscode/                    tasks.json, launch.json, extensions.json
├── samples/                    sample_resume.txt / .pdf and sample_jd.txt
├── backend/
│   ├── requirements.txt  requirements-dev.txt  pytest.ini  .env.example
│   ├── app/
│   │   ├── main.py             app, CORS, startup, health, error handler
│   │   ├── config.py           settings from env / .env
│   │   ├── database.py         engine, session, create_all
│   │   ├── models.py           Resume, Analysis
│   │   ├── schemas.py          Gemini schemas + REST schemas
│   │   ├── routers/analysis.py endpoints
│   │   └── services/
│   │       ├── pdf_parser.py   validation, extraction, OCR fallback, cleanup
│   │       └── ai_matcher.py   Gemini calls, fallback engine, scoring
│   ├── scripts/make_sample_pdf.py
│   └── tests/test_smoke.py
└── frontend/
    ├── package.json  vite.config.js  index.html  .env.example
    └── src/  App.jsx  main.jsx  index.css  api/client.js  components/*
```

## Prerequisites

Python 3.11+, Node.js 18+, PostgreSQL (via Docker **or** Homebrew), and optionally a [Gemini API key](https://aistudio.google.com/apikey).

## Run it in VS Code

Unzip, then **File > Open Folder...** and open `resume-analyzer-matcher`. Use **Terminal > New Terminal** for the commands below.

### 1. Start PostgreSQL (choose one)

**Option A: Docker**

```bash
docker compose up -d
docker compose ps        # STATUS should become "healthy"
```

**Option B: Homebrew on macOS (no Docker)**

```bash
brew install postgresql@16
brew services start postgresql@16
echo 'export PATH="/opt/homebrew/opt/postgresql@16/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

psql postgres -c "CREATE USER resume_user WITH PASSWORD 'resume_pass';"
psql postgres -c "CREATE DATABASE resume_analyzer OWNER resume_user;"
```

On an Intel Mac, use `/usr/local` instead of `/opt/homebrew`.

**Option C: any existing PostgreSQL**

```sql
CREATE USER resume_user WITH PASSWORD 'resume_pass';
CREATE DATABASE resume_analyzer OWNER resume_user;
```

Check the connection:

```bash
psql "postgresql://resume_user:resume_pass@localhost:5432/resume_analyzer" -c "SELECT 1;"
```

### 2. Backend

macOS / Linux:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env              # then edit .env and add GEMINI_API_KEY
python -m uvicorn app.main:app --reload --port 8000
```

Windows (PowerShell):

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
Copy-Item .env.example .env       # then edit .env and add GEMINI_API_KEY
python -m uvicorn app.main:app --reload --port 8000
```

In VS Code, pick the interpreter with **Cmd/Ctrl+Shift+P > Python: Select Interpreter > backend/.venv**. API docs are at <http://localhost:8000/docs>.

Tables are created automatically on startup. Without a key, the app still works using the offline engine.

### 3. Frontend (second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. Upload `samples/sample_resume.pdf`, click **Use sample** in the job form, then choose **Analyze match**.

### VS Code shortcuts

**Terminal > Run Task...** offers: *DB: start PostgreSQL*, *Backend: create venv and install*, *Backend: run API*, *Frontend: install*, *Frontend: dev server*, and *Run API + UI*. **Run and Debug > FastAPI: debug backend** starts the API under the debugger.

## Configuration (`backend/.env`)

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg2://resume_user:resume_pass@localhost:5432/resume_analyzer` | must match your database |
| `GEMINI_API_KEY` | *(empty)* | empty = offline fallback engine |
| `GEMINI_MODEL` | `gemini-2.5-flash` | any Gemini model that supports JSON schema output |
| `GEMINI_TIMEOUT_SECONDS` | `60` | per request |
| `MAX_UPLOAD_MB` | `5` | hard cap enforced while streaming (HTTP 413) |
| `MAX_PDF_PAGES` | `15` | HTTP 422 above this |
| `MAX_TEXT_CHARS` | `30000` | resume text sent to the AI is truncated here |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | comma-separated |

Frontend (`frontend/.env`, optional): `VITE_API_URL` (default `http://localhost:8000/api`) and `VITE_MAX_UPLOAD_MB`.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | DB status and active AI engine |
| POST | `/api/resumes` | upload PDF (multipart field `file`), returns parsed resume |
| GET | `/api/resumes`, `/api/resumes/{id}` | list / fetch resumes |
| DELETE | `/api/resumes/{id}` | delete a resume and its analyses |
| POST | `/api/analyses` | `{resume_id, job_description, job_title?}` returns the full report |
| GET | `/api/analyses`, `/api/analyses/{id}` | history / one report |
| DELETE | `/api/analyses/{id}` | delete a report |

Status codes: `201` created, `204` deleted, `400` empty file, `404` not found, `413` file too large, `415` not a PDF, `422` validation error or unreadable / scanned / password-protected / too-long PDF, `503` database unavailable.

## Smoke test with curl

Run from the project root while the backend is running.

```bash
# 1. health
curl -s http://localhost:8000/api/health

# 2. upload the sample resume (note the "id" in the response)
curl -s -F "file=@samples/sample_resume.pdf;type=application/pdf" http://localhost:8000/api/resumes

# 3. analyze it against the sample job description (replace 1 with your resume id)
python3 - <<'PY' > /tmp/payload.json
import json
print(json.dumps({"resume_id": 1, "job_description": open("samples/sample_jd.txt").read()}))
PY
curl -s -X POST http://localhost:8000/api/analyses \
  -H "Content-Type: application/json" -d @/tmp/payload.json

# 4. history and one report
curl -s http://localhost:8000/api/analyses
curl -s http://localhost:8000/api/analyses/1

# 5. error handling: a text file is rejected with 415
curl -s -w "\nHTTP %{http_code}\n" -F "file=@samples/sample_jd.txt;type=text/plain" http://localhost:8000/api/resumes
```

On Windows PowerShell, use `curl.exe` instead of `curl`, `python` instead of `python3`, and a path like `payload.json` instead of `/tmp/payload.json`.

With the offline engine and the samples below, expect a score around 55-65. FastAPI, Docker, AWS, CI/CD and Microservices show up as high-priority gaps; Kubernetes, Redis, Kafka and Terraform as low priority.

## Automated tests

```bash
cd backend && python -m pytest -q
```

The tests use SQLite and the offline engine, so they need neither PostgreSQL nor an API key.

## Sample fixtures

The same files live in `samples/`. `sample_resume.pdf` is generated from the text by `backend/scripts/make_sample_pdf.py`. All content is synthetic.

### Sample resume (`samples/sample_resume.txt`)

```text
Alex Morgan
alex.morgan@example.com | +1 555 010 4477 | Austin, TX

SUMMARY
Software engineer with 5 years of experience building Python web services and React dashboards for analytics products. Comfortable owning features from schema design to release.

SKILLS
Languages: Python, JavaScript, SQL
Frameworks: Flask, Django, React
Data and Tools: PostgreSQL, MySQL, Git, GitHub, Pytest, Linux, REST APIs, Agile

EXPERIENCE
Software Engineer - BrightLabs Inc. (Jan 2023 - Present)
- Built REST APIs in Flask and PostgreSQL serving 40k daily requests
- Cut report generation time by 55% by rewriting slow SQL queries and adding indexes
- Wrote Pytest suites that raised coverage from 48% to 86%
- Mentored two junior developers in an Agile team

Junior Developer - Nova Systems (Jul 2021 - Dec 2022)
- Developed Django admin tools and React dashboards used by 120 support staff
- Automated nightly data imports with Python scripts and MySQL

EDUCATION
B.S. in Computer Science, University of Texas at Austin (2017 - 2021)

CERTIFICATIONS
PCEP - Certified Entry-Level Python Programmer
```

### Sample job description (`samples/sample_jd.txt`)

```text
Backend Software Engineer (Python)

About the role
We are looking for a Backend Software Engineer to build and scale the APIs behind our analytics platform.

Requirements
- 3+ years of professional experience building backend services
- Strong Python and FastAPI experience
- Solid knowledge of PostgreSQL and SQL, including schema design and query optimization
- Experience designing REST APIs and microservices
- Hands-on with Docker and CI/CD pipelines
- Experience deploying on AWS
- Bachelor's degree in Computer Science or equivalent
- Strong communication skills and ability to work in an Agile team

Nice to have
- Kubernetes
- Redis or Kafka
- Terraform
```

## Scanned PDFs and OCR

Text-based PDFs are read directly. If a PDF has almost no extractable text, the parser tries OCR through PyMuPDF, which needs the [Tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html) binary on your PATH (on macOS: `brew install tesseract`). Without it, the API returns `422` explaining that the PDF looks scanned.

## Troubleshooting

- **`zsh: command not found: docker`**: Docker isn't installed. Use PostgreSQL Option B (Homebrew) above, or run `brew install --cask docker`.
- **Backend exits with "Could not connect to the database"**: make sure PostgreSQL is running (`brew services list` or `docker compose ps`), port 5432 is free, and `DATABASE_URL` is correct.
- **Browser shows "Cannot reach the API"**: the backend must run on port 8000. If you changed it, set `VITE_API_URL` in `frontend/.env`.
- **CORS errors**: the frontend must be served from an origin listed in `CORS_ORIGINS`. Vite is pinned to port 5173.
- **Warnings say Gemini failed**: check the key and model name. The report still works through the offline engine, and details are in the backend log.
- **`psycopg2` install fails**: upgrade pip with `python -m pip install -U pip` so the binary wheel is used.

## Notes

- Resume text is sent to Gemini when a key is configured. Avoid real personal data unless you are comfortable with that.
- Tables are created with `create_all()` for local development. For production schema changes, add Alembic migrations.
