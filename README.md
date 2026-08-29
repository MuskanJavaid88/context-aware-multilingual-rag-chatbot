# Pro Context-Aware Multilingual RAG Chatbot

Professional starter project for a context-aware FAQ / knowledge chatbot.

### Features
- Multilingual semantic retrieval using Sentence Transformers
- TF-IDF + cosine similarity baseline
- NLTK preprocessing
- Conversation memory / follow-up question handling
- Hybrid retrieval (semantic + lexical)
- RAG answer generation with an OpenAI-compatible API
- Grounded answers with source snippets
- Retrieval-only fallback when no API is configured
- Knowledge base in JSON, easy to replace with your own FAQ data
- Streamlit UI
- Upload TXT/MD/PDF files from the UI and index them into the session
- Confidence / retrieval diagnostics
- Safe instruction to avoid inventing knowledge-base facts

## Run locally

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
streamlit run app/app.py
```

The first run downloads the multilingual embedding model.

## Optional: professional generative RAG

Copy `.env.example` to `.env` and set:

```text
OPENAI_API_KEY=your_key
OPENAI_MODEL=your_model
OPENAI_BASE_URL=
```

The code uses an OpenAI-compatible API, so compatible providers can be used by setting `OPENAI_BASE_URL`.

Never commit `.env`.

## Customize the knowledge base

Edit `data/knowledge.json`.

For larger projects, use the UI's document upload or replace the loader with a vector database such as FAISS, Chroma, Qdrant, Pinecone, or pgvector.

## Important limitation

No chatbot can truthfully answer literally every possible question without a general-purpose language model and access to appropriate knowledge. This project is designed to answer questions covered by its knowledge base and, when an LLM is configured, produce fluent multilingual RAG responses grounded in retrieved context. It refuses to invent missing knowledge.

## GitHub

Upload the extracted project files to a repository. Do not upload `.env`.
