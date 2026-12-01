# Resume/CV Analyzer

A web app that compares PDF resumes against a job description.

## Live demo

Live deployment: [ai-resume-cv-analyzer.vercel.app](https://ai-resume-cv-analyzer.vercel.app/)

![Walkthrough of the upload form and the provider settings panel](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Resume and job description input | Provider and model settings |
| :---: | :---: |
| ![Resume upload area, job description field, and Start Analysis button](docs/media/screenshot-desktop.png) | ![Expanded settings panel with provider, model ID, and API key fields](docs/media/screenshot-interactive.png) |

## Features

- Extracts text from PDF files with `pdf-parse`.
- Shows multiple resumes side by side.
- Counts keyword matches and flags terms from the job description that a resume is missing.
- Stateless: users supply their own API key for each session.

## Workflow

```mermaid
graph TD
    A[Upload Resumes PDF] --> B(Extract Text with pdf-parse)
    B --> C(Keyword & Gap Analysis Engine)
    C --> D{Evaluate vs Job Description}
    D --> E[Identify Missing Skills & Density]
    E --> F[Render Comparison Dashboard]
```

## Directory structure

```text
/
├── app/               # Next.js App Router
├── components/        # Upload Forms, Dashboard, Comparison UI
├── lib/               # Parsing Utilities & Analysis Engine
├── public/            # Static Assets
└── package.json       # Dependencies & Scripts
```

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js 16 (App Router, Turbopack) |
| Animation | Framer Motion |
| Styling | Tailwind CSS 4 |
| PDF parsing | `pdf-parse` |

## Getting started

```bash
git clone https://github.com/GaneshArwan/AIResumeCVAnalyzer.git
cd AIResumeCVAnalyzer
npm install --legacy-peer-deps
npm run dev
```

## Security

- API keys are sent in the request body and are not stored in a database.
- Base URLs are validated to reduce SSRF risk.
- External responses are validated against Zod schemas.

## License

MIT License © 2026 GaneshArwan
