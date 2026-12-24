# EduRisk Analytics Backend API

This is the Lab 08 FastAPI backend for EduRisk Analytics.

## Description

This backend provides basic API endpoints for student records and dashboard summaries.

## Tools

- Python
- FastAPI
- Uvicorn
- Swagger UI

## How to Run

### Prerequisites

- Python 3.10 or newer (tested with Python 3.14)
- `pip`

### Step 1: Open the project folder

```bash
cd EduriskAnalysis-Backend
```

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv
```

### Step 3: Activate the virtual environment

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows (Command Prompt):

```bat
.venv\Scripts\activate
```

Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install the dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Start the development server

```bash
uvicorn main:app --reload
```

The `--reload` flag restarts the server automatically whenever `main.py` changes.
It is intended for development only — for a production run, drop `--reload`:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Step 6: Open the API

- API root: <http://127.0.0.1:8000>
- Swagger UI documentation: <http://127.0.0.1:8000/docs>
- ReDoc documentation: <http://127.0.0.1:8000/redoc>

To stop the server, press `Ctrl + C` in the terminal.

### Quick test with curl

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/students
curl http://127.0.0.1:8000/students/S001
curl "http://127.0.0.1:8000/filter-students?course=Python"
```

## How to Push Changes to GitHub

The Git repository root is the parent `EduriskAnalysis` folder, which contains both
`EduriskAnalysis-Backend` and the frontend project. Run the commands below from the
repository root.

### Step 1: Check what changed

```bash
git status
```

### Step 2: Stage your changes

Stage everything:

```bash
git add .
```

Or stage only this backend folder:

```bash
git add EduriskAnalysis-Backend
```

### Step 3: Commit your changes

```bash
git commit -m "Describe your changes"
```

### Step 4: Sync with the remote branch

```bash
git pull --rebase origin main
```

### Step 5: Push to GitHub

```bash
git push origin main
```

### First-time setup (only once per machine)

If `origin` is not configured yet or the push asks for credentials, set up the
remote and your identity:

```bash
git remote add origin https://github.com/Thunny168T/EduriskAnalysis.git
git config user.name "Your Name"
git config user.email "you@example.com"
```

When prompted for a password, use a GitHub **Personal Access Token** instead of
your account password (GitHub no longer accepts passwords over HTTPS).

## Local API URL

```text
http://127.0.0.1:8000
```

## Swagger Documentation

```text
http://127.0.0.1:8000/docs
```

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API home information |
| GET | `/health` | Health check (confirms the API is running) |
| GET | `/v1/models` | List available models (OpenAI-compatible shape) |
| GET | `/students` | Get all students |
| GET | `/summary` | Get dashboard summary |
| GET | `/students/{student_id}` | Get one student by ID |
| GET | `/courses/{course_name}` | Get students by course |
| GET | `/filter-students` | Filter students using query parameters |

## Example Query URLs

```text
/filter-students?course=Python
/filter-students?risk_level=High%20Risk
/filter-students?course=Web%20App&risk_level=High%20Risk
```

## Course Note

This lab focuses on GET endpoints, routing, JSON responses, path parameters, query parameters, and Swagger UI.

Pydantic schemas, POST requests, database integration, authentication, testing, and ML model serving will be covered in later labs.

## Add This Section

## Lab 10 Update: Database Integration

In Lab 10, this backend was extended with SQLite database integration using SQLAlchemy.

## Database

```text
SQLite database file:
edurisk.db
```

## New Database Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/db/students` | Read all students from database |
| GET | `/db/students/{student_id}` | Read one student from database |
| POST | `/db/students` | Add a new student to database |

## New Student Request Body

```json
{
  "student_id": "S006",
  "student_name": "Srey Neang",
  "course": "Web App",
  "score": 78,
  "attendance": 82,
  "study_hours": 9,
  "risk_level": "Low Risk"
}
```

## Validation Rules

| Field | Type | Rule |
|---|---|---|
| `student_id` | string | required, unique |
| `student_name` | string | required, not empty |
| `course` | string | required, not empty |
| `score` | integer | 0 to 100 |
| `attendance` | integer | 0 to 100 |
| `study_hours` | integer | 0 or greater |
| `risk_level` | string | required |

## Swagger Documentation

```text
http://127.0.0.1:8000/docs
```
