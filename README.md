# CvLet — AI-Powered Human Resources Platform

> **Live:** [cvlet.com](https://cvlet.com)

CvLet is a full-stack HR platform that automates CV evaluation using a multi-stage AI pipeline. Recruiters post job listings, candidates apply with their CVs, and the system scores each application objectively — without human bias.

---

## What It Does

- Recruiters define job criteria and post listings
- Candidates upload their CVs (PDF)
- The AI pipeline evaluates each application automatically
- Recruiters receive a structured decision report per candidate

---

## AI Evaluation Pipeline

The core of CvLet is a 4-stage hybrid AI pipeline built with Anthropic's Claude API:

```
Stage 1 (P1) — CV Extraction
  Parses the uploaded PDF and extracts structured candidate data
  (experience, skills, education, certifications)

Stage 2 (P2) — Job Criteria Extraction
  Extracts weighted evaluation criteria from the job description
  (only runs once per listing — result cached for all applicants)

Stage 3 (P3) — Weighted Scoring with Chain-of-Thought
  Scores the candidate against each criterion with reasoning
  Uses Claude Sonnet for complex judgment tasks
  Uses Claude Haiku for high-speed, lower-cost subtasks

Stage 4 (P4) — Decision Report
  Produces a final structured report: scores, strengths, gaps, hire/no-hire recommendation
```

**Token optimization:** P1 and P2 results are precomputed and cached. Each new application only triggers P3 + P4, minimizing API cost per candidate.

**Bias masking:** Candidate name and educational institution are hidden during P3 scoring to reduce unconscious bias in evaluation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python · FastAPI · Async SQLAlchemy |
| Database | PostgreSQL |
| File Storage | Supabase |
| AI | Anthropic Claude API (Sonnet + Haiku) |
| Auth | JWT (HS256) |
| Email | SMTP · Hostinger |
| External APIs | YouTube Data API v3 (certificate verification) |
| Scheduler | APScheduler (automated job closing) |
| Deployment | Linux Server |

---

## Key Features

- **4-stage AI pipeline** with token-optimized hybrid model usage
- **Bias masking** — name and institution hidden during scoring
- **PDF parsing** — automatic CV text extraction
- **Certificate verification** via YouTube Data API
- **Automated scheduler** — closes expired job listings without manual intervention
- **Role-based access** — recruiter, candidate, and admin roles
- **Company management** — multi-company support with separate listing spaces
- **Email notifications** — application status updates

---


---

## Note on Source Code

This repository serves as a public showcase of the project.  
The source code is kept in a private repository.

---

*Developed by [Rukiye Sedef Keskin](https://github.com/rusedef)*
