# 📚 AskMyPDF — RAG Chatbot

A simple **Retrieval-Augmented Generation (RAG)** chatbot that answers questions about your PDFs and shows the exact passages it used as evidence. Built for **Codegnan Open Saturday, Episode 06**.

## ✨ Features

- Upload one or more text-based PDFs and chat with them
- **Hybrid search**: vector similarity (ChromaDB + `all-MiniLM-L6-v2`) combined with BM25 keyword search, merged using Reciprocal Rank Fusion
- Short PDFs (about 15 pages or fewer) are sent whole, so summaries work
- Numbered citations like `[1]`, with a **Retrieved evidence** panel to verify them
- Adjustable **Top-K** slider for long documents
- Works with **Groq** (free) or **Google Gemini**
- Nine step-by-step demo scripts that teach RAG from scratch

## 🧱 How it works

```
PDF → extract text → chunk (800 chars, 120 overlap) → embed → ChromaDB (vectors)
                                                    └→ BM25 keyword index
Question → vector search + keyword search → RRF fusion → Top-K passages → LLM → answer with citations
```

## 📁 Project structure

| File | Purpose |
|---|---|
| `app.py` | Streamlit chat interface |
| `rag.py` | Core RAG logic: parsing, chunking, embeddings, hybrid retrieval, LLM calls |
| `demo.py` | Nine teaching demos (`python demo.py 1` … `9`) |
| `sample.pdf` | Sample college-rules PDF for testing |
| `requirements.txt` | Python dependencies |
| `.env.example` | Template for API keys |

## 🚀 Getting started

**Requirements:** Python 3.11 and a free API key from [Groq](https://console.groq.com) or [Google AI Studio](https://aistudio.google.com).

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/RAG-Chatbot-Open-Saturday.git
cd RAG-Chatbot-Open-Saturday
```

### 2. Create a virtual environment and install dependencies

**Windows (PowerShell)**
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### 3. Add your API key

Open `.env` and set one of the following (Groq is used if both are set):

```env
GROQ_API_KEY=your_groq_key
GROQ_MODEL=openai/gpt-oss-120b
# or
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=gemini-2.5-flash
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

The first run downloads the embedding model weights, so allow a few minutes and an internet connection.

### 4. Run the app

**Windows**
```powershell
.\.venv\Scripts\python -m streamlit run app.py
```

**macOS / Linux**
```bash
streamlit run app.py
```

Then upload `sample.pdf` in the sidebar, click **Build knowledge base**, and try:

| Question | Expected answer |
|---|---|
| What attendance is required? | 75% |
| How many books can I borrow? | Three |
| What is the college bus fee? | Not in the document |

## 🧪 Demo scripts

Each demo is independent. Run with `python demo.py <step>` (use `.\.venv\Scripts\python` on Windows).

| Step | What it shows | Needs API key |
|---|---|---|
| 1 | Plain LLM call | ✅ |
| 2 | PDF text extraction | ❌ |
| 3 | Chunking | ❌ |
| 4 | Creating an embedding | ❌ |
| 5 | Similarity scores | ❌ |
| 6 | Ranked similarity | ❌ |
| 7 | Building the vector store | ❌ |
| 8 | Retrieval | ❌ |
| 9 | Full RAG answer | ✅ |

Optional flags: `--pdf your.pdf` and `--question "your question"`.

## ⚠️ Limitations

- Retrieved passages and questions are **sent to the LLM provider**. Use only public or synthetic PDFs.
- Scanned PDFs are not supported (no OCR).
- Chat history is **not** sent as context, so ask standalone questions.
- Long PDFs use Top-K retrieval, so ask specific questions; whole-book summaries are not supported.
- The vector store is temporary and rebuilt each session.
- Citations are model-generated, so verify them against the displayed evidence.
- Groq's free tier allows roughly 8,000 tokens per minute per key.
- No authentication or production-grade security.

## 🛠️ Tech stack

Streamlit · ChromaDB · sentence-transformers · pypdf · LangChain text splitters · Groq / Google Gemini

## 🙌 Acknowledgements

Created for the Codegnan Open Saturday series, Episode 06.
