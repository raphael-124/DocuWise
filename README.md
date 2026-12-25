# DocuWise 

An AI-powered academic assistant that transforms your PDF documents into an interactive, gamified learning experience. Built with **FastAPI**, **React**, and **LangChain**.

---

## Features (Optimized!)

- ** Ultra-Fast Analysis**: Powered by **PyMuPDF** (10x faster extraction) and **Parallel Async Embedding**.
- ** Resilience**: Automatic fallback between Gemini versions and Local Local Embeddings (HuggingFace) if API limits are hit.
- ** Dynamic UI**: Premium dark mode design with "DocuWise" branding and real-time progress tracking.
- ** Q&A Chat**: Ask questions about your document with context-aware answers.
- ** AI Flashcards & Quizzes**: Automatically generate study materials from your text.

---

## Tech Stack

### Backend
- **Framework**: FastAPI (Python 3.9+)
- **Extraction**: PyMuPDF (fitz) - *Lightning fast*
- **Embeddings**: Google Gemini / HuggingFace (Local Fallback)
- **Vector Database**: FAISS

### Frontend
- **Framework**: React + Vite + TypeScript
- **Icons**: Lucide React
- **Animations**: Custom CSS Keyframes

---

## Architecture

```mermaid
flowchart LR
  U[User / Browser] --> F[React + Vite Frontend<br/>localhost:5173]
  F -->|PDF upload / questions| B[FastAPI Backend<br/>localhost:8000]
  B -->|extract + embed| AI[Google Gemini / HuggingFace Embeddings]
  B -->|similarity search| V[FAISS Vector Store]
  B -->|generate| L[LLM: flashcards, quizzes, Q&A]
```

## How to Run

### Prerequisites
- Python 3.9+ and Node.js 18+
- A Google Gemini API key (or use the local HuggingFace fallback)

### 1. Manual Start

#### Backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export GOOGLE_API_KEY="your-gemini-api-key"   # optional if using local fallback
export FRONTEND_URL="http://localhost:5173"   # optional, defaults to localhost:5173
python -m uvicorn main:app --reload
```
*Runs on [http://localhost:8000](http://localhost:8000), interactive docs at `/docs`.*

#### Frontend
```bash
cd frontend
cp .env.example .env               # VITE_API_URL=http://127.0.0.1:8000
npm install
npm run dev
```
*Runs on [http://localhost:5173](http://localhost:5173).*

---

## Design & Speed
The application is now optimized for **extreme speed**. Most document analysis happens in parallel, and already-analyzed files will load **instantly** without reprocessing.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get started. Feel free to open an issue for bugs, ideas, or questions.

## Support

If you find this project useful, consider giving it a ⭐ on GitHub — it helps others discover it.
