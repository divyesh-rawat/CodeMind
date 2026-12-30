# CodeMind: AI-Powered Codebase Memory System

GitHub repo ya ZIP upload karo aur code ke baare mein sawal poochho.
Jawab file references ke saath milta hai.

## Features
- GitHub URL aur ZIP ingestion
- Code chunking (Python: AST; JS, Java, Go: brace matching)
- Hybrid search (vector + BM25)
- Gemini se jawab, source citations ke saath
- Project memory notes

## Tech Stack
FastAPI, React, ChromaDB, Sentence Transformers (all-MiniLM-L6-v2),
Gemini API, SQLite

## Run locally
Backend:
    cd backend
    pip install -r requirements.txt
    # .env.example ko .env mein copy karke GEMINI_API_KEY daalo
    uvicorn app.main:app --reload

Frontend:
    cd frontend
    npm install
    npm run dev

## Author
Divyeshsinh Ravat: https://github.com/divyesh-rawat
