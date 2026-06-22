# AI Job Applier

A local MVP for an AI job applier workflow: paste a resume and job description, get an ATS-style match score, generate tailored resume notes and a cover letter, maintain an application tracker, and export an autofill profile.

## Features

- ATS keyword overlap and missing-keyword analysis
- Tailored resume summary and bullet guidance
- Cover letter generation
- Application tracker with status updates
- Reusable autofill profile export
- Local persistence through browser storage
- Roadmap for backend, scraping, and Playwright form-filler phases

## Run Locally

```bash
npm install
npm run dev
```

Then open the local URL printed by Vite.

## Production Build

```bash
npm run build
```

## Next Backend Steps

1. Add FastAPI endpoints for resume parsing, ATS analysis, and document generation.
2. Add Claude/OpenAI API calls behind server-side keys.
3. Store users, resumes, and application history in Supabase.
4. Add Playwright adapters for Greenhouse, Lever, and LinkedIn Easy Apply.
5. Require user confirmation before submitting any job application.
