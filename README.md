## Live Demo
🌐 https://code-mind-nu.vercel.app

## Run Locally
Requirements: Python 3.11, Node.js, Git, Gemini API key

### Backend
```bash
cd backend
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
# .env mein GEMINI_API_KEY daalo
uvicorn app.main:app --reload --port 8000
```

### Frontend (naya terminal)
```bash
cd frontend
npm install
echo VITE_API_URL=http://localhost:8000> .env
npm run dev
```

Browser mein http://localhost:5173 kholo.
