# AI PDF Chatbot — Setup Guide

Upload PDFs and ask questions about them using local AI (Ollama) + Supabase for vector storage.

---

## Prerequisites

Make sure these are installed:

- **Node.js** v18+ → [nodejs.org](https://nodejs.org/)
- **Yarn** → `npm install -g yarn`
- **Ollama** → [ollama.com](https://ollama.com/)
- **Python 3.11+** → [python.org](https://python.org/) (needed for LangGraph CLI)
- **LangGraph CLI** → `pip install langgraph-cli`

---

## 1. Clone & Install

```bash
git clone <your-repo-url>
cd ai-pdf-chatbot

# Install all dependencies
yarn install
cd backend && yarn install && cd ..
cd frontend && yarn install && cd ..
```

---

## 2. Pull Ollama Models

```bash
ollama pull llama3:8b           # Chat model (~4.7 GB)
ollama pull nomic-embed-text    # Embedding model (~274 MB)
```

Verify:

```bash
ollama list
```

Make sure Ollama is running (`ollama serve` if it's not).

---

## 3. Set Up Supabase

### Create a project

1. Go to [supabase.com](https://supabase.com/) → sign up → **New Project**
2. Note down your **Project URL** and **anon/service_role key** from **Settings → API**

### Run the database setup

Go to **SQL Editor** in your Supabase dashboard and run:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(768) NOT NULL
);

CREATE INDEX documents_embedding_idx
ON documents
USING hnsw (embedding vector_cosine_ops);

ANALYZE documents;

CREATE OR REPLACE FUNCTION match_documents (
  query_embedding VECTOR(768),
  match_count INT DEFAULT 5,
  filter JSONB DEFAULT '{}'
)
RETURNS TABLE (
  id BIGINT,
  content TEXT,
  metadata JSONB,
  similarity FLOAT
)
LANGUAGE plpgsql
SET search_path = public
AS $$
BEGIN
  RETURN QUERY
  SELECT
    documents.id,
    documents.content,
    documents.metadata,
    1 - (documents.embedding <=> query_embedding) AS similarity
  FROM public.documents
  WHERE documents.metadata @> filter
  ORDER BY documents.embedding <=> query_embedding
  LIMIT match_count;
END;
$$;

ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow read access"
ON documents FOR SELECT USING (true);

CREATE POLICY "Allow insert access"
ON documents FOR INSERT WITH CHECK (true);
```

---

## 4. Environment Variables

### Backend — `backend/.env`

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

### Frontend — `frontend/.env`

```env
NEXT_PUBLIC_LANGGRAPH_API_URL=http://localhost:2024
# LANGCHAIN_API_KEY=          ← leave commented out for local dev
LANGGRAPH_INGESTION_ASSISTANT_ID=ingestion_graph
LANGGRAPH_RETRIEVAL_ASSISTANT_ID=retrieval_graph
LANGCHAIN_TRACING_V2=false
LANGCHAIN_PROJECT="pdf-chatbot"
```

---

## 5. Run the App

Open **two terminals**:

### Terminal 1 — Backend (LangGraph server)

```bash
cd backend
yarn langgraph:dev
```

Wait for:

```
info:    ▪ Server running at ::1:2024
```

### Terminal 2 — Frontend (Next.js)

```bash
cd frontend
yarn dev
```

Wait for:

```
✓ Ready on http://localhost:3000
```

---

## 6. Use It

1. Open **http://localhost:3000**
2. Upload a PDF
3. Wait for ingestion to complete (check Terminal 1 for errors)
4. Ask questions about your PDF

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `LANGCHAIN_API_KEY is not set` | Leave `LANGCHAIN_API_KEY` commented out in `frontend/.env` |
| `OPENAI_API_KEY is missing` | Check `frontend/constants/graphConfigs.ts` — `queryModel` should be `'ollama/llama3:8b'` |
| `expected 1536 dimensions, not 768` | Re-run the SQL from Step 3 |
| `Could not find function match_documents` | Re-run the SQL from Step 3 |
| `Connection refused :2024` | Backend not running — run `yarn langgraph:dev` in `backend/` |
| `Connection refused :11434` | Ollama not running — run `ollama serve` |
| Chat doesn't use PDF content | Check Supabase → Table Editor → `documents` table has rows |