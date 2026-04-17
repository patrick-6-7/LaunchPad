# Multi-RAG System Interface

## CAUTION: 
```
Before Running Day5 Read And Execute Day 2, 3 & 4 ReadMe And Code For Better Understanding.

This Project Will Only Run On Linux Ubuntu Distribution.
If You Really Want To Run This On Windows Go Ahed.
Difficulties You Will Face:
1. .venv setup is differrent from linux .venv setup.
2. Download WSL(windows sub-system for linux) For Running Docker.
3. Download Pytesseract Model Locally For OCR Extraction, Linux Alread Has This.
```

## FIX: I Will Soon Docorize This Project Enabling It To Run On Windows 
This Streamlit application integrates three RAG systems:

## Features

### 1. 📄 Ask (Text RAG) - Day 2
- **Flow**: User question → Hybrid Retriever → Groq LLM → Answer
- Uses hybrid search (dense embeddings + BM25)
- Generates contextual answers using Groq LLM
- Sources are cited in the response

### 2. 🖼️ Ask Image - Day 3
- **Flow**: User question → CLIP Embeddings → Image Search → Display Images
- Text-to-image search using CLIP embeddings
- Displays retrieved images with metadata
- Shows source PDF and page numbers

### 3. 🗄️ Ask SQL - Day 4
- **Flow**: User question → SQL Generator → Validator → Executor → Results + Summary
- Natural language to SQL conversion
- Automatic query validation and correction
- Displays results and AI-generated summary

## Setup

1. **Activate virtual environment**:
   ```bash
   - install python -version 3.12.3
   - py -3.12 -m venv .venv
   - (for linux) source /home/prateek/Prateek/LaunchPad/week7/.venv/bin/activate
   - (for windows) .\.venv\Scripts\Activate.ps1
   ```

2. **Install dependencies** (if not already installed):
   ```bash
   python -m pip install -r requirements.txt
   ```

3. **Ensure .env files**:
   ```
   env in Day2 folder:
      GROQ_API_KEY="api_key"
      GROQ_MODEL=llama-3.3-70b-versatile
      qdranturl=http://localhost:6333

   env in Day3 folder:
      qdranturl=http://localhost:6344

   env in Day4 folder:
      PG_DATABASE=week7Day4
      PG_USER=prateek
      PG_PASSWORD=prateek
      PG_HOST=localhost
      PG_PORT=5432

      GROQ_API_KEY=gsk_1tq0sj4
      GROQ_MODEL=llama-3.3-70b-versatile
   ```
4. **Ensure services are running**:
   ```bash
   # Start Qdrant (for Day2 and Day3)
   cd ../Day2
   docker compose up -d
   
   # Start PostgreSQL (for Day4)
   cd ../Day4
   docker compose up -d
   ```

5. **Run the Streamlit app**:
   ```bash
   python -m streamlit run Day5/deployment/app.py
   ```

## Usage

1. Open the app in your browser (usually http://localhost:8501)
2. Select a mode from the sidebar:
   - **Ask**: For document Q&A
   - **Ask Image**: For image search
   - **Ask SQL**: For database queries
3. Enter your question and click the action button
4. View results in the main panel

## Environment Variables

Make sure the following `.env` files exist:
- `Day2/.env` - Groq API credentials
- `Day4/.env` - PostgreSQL and Groq credentials