# JD-Resume Matcher

A tool that compares a resume against a job description, scores the match using semantic similarity (embeddings), and generates a gap-analysis report highlighting missing skills/keywords and suggesting improvements.

## Problem Statement

Job seekers often don't know *why* their resume isn't getting past ATS filters or recruiter screens for a given role. This tool takes a resume and a job description as input, computes a semantic similarity score, identifies skills/requirements mentioned in the JD that are missing or underrepresented in the resume, and produces a structured report with actionable suggestions.

## Architecture

```
Resume (PDF/Text) ---> [Parser] ---> Resume Sections (skills, experience, education)
Job Description ------> [Parser] ---> JD Requirements (skills, qualifications)

Resume Sections + JD Requirements
    |
    v
[Embedding Model] -- embed both sets of text
    |
    v
[Similarity Scoring] -- cosine similarity between resume content and each JD requirement
    |
    v
[Gap Analysis] -- LLM identifies missing/weak areas, suggests rewording or additions
    |
    v
Report: Match Score + Missing Skills + Suggested Bullet Point Rewrites
```

## Tech Stack

- **Parsing**: PyPDF2 / pdfplumber for resume PDF extraction
- **Embeddings**: sentence-transformers (open-source, free)
- **Similarity**: cosine similarity via scikit-learn/numpy
- **Gap Analysis & Suggestions**: Claude API for natural-language report generation
- **Backend**: FastAPI
- **Frontend**: Simple upload form (React or Streamlit) — upload resume + paste JD, get report

## Project Status

🟡 **Planning / Early Development** — architecture defined, no code written yet.

## Setup (Planned)

```bash
git clone <repo-url>
cd jd-resume-matcher
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python src/app.py
```

## Roadmap

- [ ] Resume PDF parser (extract text, identify sections)
- [ ] JD parser (extract required skills/qualifications, possibly via LLM extraction)
- [ ] Embedding-based similarity scoring between resume and JD
- [ ] Gap analysis report generation (missing skills, weak phrasing)
- [ ] Suggested bullet-point rewrites for weak matches
- [ ] Frontend for upload + report display
- [ ] Test against 5-10 real JD/resume pairs (own applications) and validate suggestions make sense

## What I'd Improve With More Time

- Support for tailoring multiple resume versions per JD automatically
- ATS-keyword-density scoring as a separate metric from semantic similarity
- Batch mode: compare one resume against many JDs to find best-fit roles

## License

MIT
