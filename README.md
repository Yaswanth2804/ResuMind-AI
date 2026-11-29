# ResuMind AI

ResuMind AI is a local, full-stack tool that compares a PDF resume with a job description. It highlights the strongest matches, identifies skill gaps, and produces a tailored resume PDF to review before applying.

![ResuMind AI demo](demo.gif)

## What it does

- Accepts a PDF resume and pasted job description
- Extracts resume content and role requirements
- Calculates a match score using TF-IDF and semantic similarity
- Shows matching, missing, and recommended skills
- Generates a tailored resume PDF

## Built with

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** FastAPI and Uvicorn
- **Resume analysis:** PyMuPDF, scikit-learn, and sentence-transformers
- **PDF generation:** ReportLab, with optional LaTeX support

## Run locally

### Requirements

- Python 3.10 or later
- Node.js 18 or later

### Start the backend

```bash
cd backend
pip install -r requirements.txt
pip install -r requirements-api.txt
python -m uvicorn api_app:app --reload --port 8000
```

The first analysis downloads the language model used for semantic matching.

### Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3002](http://localhost:3002), upload a resume PDF, paste a job description, and select **Analyze Resume**.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/analyze` | Analyze a resume PDF against a job description |
| `GET` | `/api/download/{job_id}` | Download the generated tailored resume |
| `GET` | `/api/health` | Check backend availability |

Interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

## Notes

ResuMind AI is designed to support resume editing, not to replace your judgment. Always review the generated resume for accuracy before using it.
