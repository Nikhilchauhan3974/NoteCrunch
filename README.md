# NoteCrunch

> **Compress hours of reading into minutes of mastery.**

![Python](https://img.shields.io/badge/Python-3.10%2B-1B4332?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-1B4332?style=flat-square)
![React](https://img.shields.io/badge/React%20%2F%20Next.js-Frontend-1B4332?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-3F3F46?style=flat-square)

**NoteCrunch** is an exam-aware AI study summarizer that transforms 100+ page PDFs, PowerPoint decks (`.pptx`), Word/Text notes (`.docx`, `.txt`), and YouTube lectures into focused, downloadable revision guides tailored to your target exam.

---

## Overview

Students rarely struggle from a lack of study material—they struggle from **too much of it**. Generic AI summarizers miss what actually appears on exams. NoteCrunch uses a chunked **Map-Reduce pipeline** paired with exam-specific prompting to preserve high-weightage concepts, formulas, and exam traps in a distraction-free, downloadable study guide.

---

## Features

- **Multi-Format Ingestion** — Upload PDFs (100+ pages), `.pptx`, `.docx`, `.txt`, or paste a YouTube lecture URL for automatic transcript extraction.
- **Exam-Targeted Summarization** — Tailor outputs to specific exams (*GATE CS, UPSC Prelims, University Finals, USMLE*) with selectable depths (*Quick Revision Sheet, Detailed Concept Breakdown, Formulas & Key-Terms Only, High-Yield Practice Q&A*).
- **Chunked Map-Reduce Engine** — Splits large documents into overlapping semantic chunks to avoid LLM token limits while maintaining full context.
- **Resilient Multi-Step Flow** — Move freely between `Upload → Configure → Generate & Study → Export` without losing inputs or hitting stale-state errors.
- **One-Click Exports** — Download print-ready **PDF** guides or **Markdown (`.md`)** files for Notion and Obsidian.
- **Editorial Academic UI** — Clean, warm ivory & deep forest green reading interface designed for long study sessions.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React (Vite) / Next.js, Tailwind CSS, Lucide Icons |
| **Backend / API** | Python, FastAPI (`/api/extract`, `/api/summarize`, `/api/export/*`) |
| **Parsers** | `PyMuPDF` / `pypdf`, `python-pptx`, `python-docx`, `youtube-transcript-api` |
| **AI Engine** | Google Gemini API / OpenAI API *(includes mock fallback for local testing)* |
| **Export** | `ReportLab` / `WeasyPrint`, Markdown generator |

---

## Quick Start

### Prerequisites
- **Node.js** 18+
- **Python** 3.10+
- **Git**
- **Gemini or OpenAI API Key** *(optional; built-in fallback mode works out of the box)*

### 1. Clone the repository
```bash
git clone [https://github.com/Nikhilchauhan3974/NoteCrunch.git](https://github.com/Nikhilchauhan3974/NoteCrunch.git)
cd NoteCrunch

2. Start the backend (FastAPI)

cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   # Add your GEMINI_API_KEY or OPENAI_API_KEY

uvicorn main:app --reload --port 8000

3. Start the frontend
In a new terminal:

Bash
cd frontend
npm install
npm run dev
Open http://localhost:3000 (or http://localhost:5173 for Vite) in your browser.

Usage
Upload Source — Drag and drop a .pdf, .pptx, .docx, or .txt file, or paste a YouTube URL. Verify the detected page/slide count and click Next.

Configure Exam — Select your Target Exam, choose a Summary Depth, add optional Focus Topics, and click Crunch Notes.

Study & Refine — Review key concepts, formulas, and exam traps in real time. Go Back anytime to adjust exam settings without re-uploading.

Export — Copy the text directly, or download as PDF or Markdown (.md).

Contributing
Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.
