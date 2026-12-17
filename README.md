# ResumeMatch — Smart Resume Matcher

ResumeMatch is a web application for analyzing resumes, identifying skills, comparing resume content with job descriptions, and discovering relevant job opportunities from configured public job sources.

🌐 **Live demo:** https://resume-match-tau.vercel.app/

> Resume scoring and matching are heuristic guidance only. They do not guarantee ATS compatibility, interviews, or employment.

## Features

- PDF and DOCX resume text extraction
- OCR fallback for scanned PDF pages (requires Tesseract OCR)
- Resume section and technical-skill detection
- Resume quality feedback and improvement suggestions
- Job-description matching and skill-gap insights
- Role-based job search through configured public job boards
- Supabase email/password and Google authentication flows in the frontend

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Python, FastAPI, Pydantic |
| Authentication | Supabase Auth |
| Document processing | PyMuPDF, python-docx, Pillow, pytesseract |
| Job discovery | requests, configured Greenhouse / Lever public job boards |

## Repository structure

```text
ResumeMatch/
├── backend/
│   ├── main.py
│   ├── job_search.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── .env.example
│   └── package.json
├── .gitignore
└── README.md
```

## Requirements

- Node.js and npm compatible with the Vite version in `frontend/package.json`
- Python 3.10+ (use a version supported by the installed dependencies)
- A Supabase project for authentication
- Tesseract OCR installed if scanned-PDF OCR is required

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/taaha2627/ResumeMatch.git
cd ResumeMatch
```

### 2. Start the backend

**Windows PowerShell**

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

**macOS / Linux**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API should be available at `http://127.0.0.1:8000`; interactive documentation is at `http://127.0.0.1:8000/docs`.

For scanned PDF OCR, install Tesseract for your operating system and set `TESSERACT_CMD` to its executable path if it is not automatically discoverable.

### 3. Configure and start the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Copy `.env.example` to `.env` and provide your Supabase project values:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
VITE_API_URL=http://127.0.0.1:8000
```

Then run:

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### 4. Supabase configuration

Enable the authentication providers you intend to use and configure the local development URL, callback URLs, and production redirect URLs in Supabase.

**Security note:** Frontend authentication alone does not protect backend endpoints. Validate Supabase access tokens on the server and enforce authorization before exposing protected data or operations.

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | API information |
| GET | `/health` | Health check |
| POST | `/analyze` | Analyze an uploaded resume |
| POST | `/match-jobs` | Resume / job matching |
| POST | `/match-job` | Compare resume content with a job description |
| GET | `/jobs/roles` | List supported job roles |
| GET | `/jobs/search` | Search configured job sources |

Run the backend and visit `/docs` for the exact request and response schemas.

## Environment variables

| Variable | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key |
| `VITE_API_URL` | FastAPI base URL |
| `TESSERACT_CMD` | Optional Tesseract executable path |

Never commit `.env` files, private keys, service-role keys, passwords, access tokens, or uploaded resumes. Keep local secrets out of source control and document variable names only in `.env.example`.

## Known limitations and next steps

- Add and verify server-side token validation and endpoint authorization.
- Job results depend on configured public boards and their availability.
- Add automated tests for parsing, scoring, authentication, and API failures.
- Add screenshots and a product walkthrough.
- Configure production CORS and deployment environment variables.

## Development commands

From `frontend/`:

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

## License

No license has been selected yet. Add a license if you intend to define permissions for reuse and contributions.
