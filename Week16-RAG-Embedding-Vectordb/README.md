# RAG with Embeddings and Vector Databases

This project is a hands-on RAG retrieval notebook. It loads the *Attention Is All You Need* paper, splits it into chunks, embeds those chunks with Google Gemini, and retrieves relevant passages with Chroma and FAISS.

## What the notebook does

`RAGVectorEmbeddings.ipynb` walks through a basic RAG indexing and retrieval pipeline:

1. **Configure the API key** from the `GOOGLE_API_KEY` environment variable.
2. **Ingest** `attention.pdf` with LangChain `PyPDFLoader`.
3. **Chunk** the documents with `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`).
4. **Embed and store** chunks in **Chroma** using `GoogleGenerativeAIEmbeddings` (`models/gemini-embedding-001`).
5. **Query** Chroma with similarity search, for example: *Who are the authors of attention is all you need?*
6. **Repeat retrieval with FAISS** on a subset of chunks to compare vector stores.

## Files

| File | Purpose |
| --- | --- |
| `RAGVectorEmbeddings.ipynb` | Main notebook |
| `attention.pdf` | Source document used for ingestion |
| `requiredLibrary.txt` | Python packages used in this week |
| `Required versions.docx` | Course notes on required package versions |
| `.env.example` | Template for the Gemini API key |

## Prerequisites

- Python 3.10 or later
- Jupyter Notebook or VS Code / Cursor with the Jupyter extension
- A Google Gemini API key

## Setup

From this folder:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requiredLibrary.txt
pip install langchain-google-genai google-generativeai langchain-text-splitters jupyter
```

Create your local environment file:

```bash
copy .env.example .env
```

Then edit `.env` and set:

```text
GOOGLE_API_KEY=your_google_gemini_api_key_here
```

On macOS / Linux use `cp .env.example .env`.

## Run

```bash
jupyter notebook RAGVectorEmbeddings.ipynb
```

Run the cells from top to bottom. Keep `attention.pdf` in this same folder so `PyPDFLoader` can find it.

## Sample query

```python
query = "Who are the authors of attention is all you need?"
retrieved_results = db.similarity_search(query)
print(retrieved_results[0].page_content)
```

The first retrieved chunk should include the paper title and author list.

## Security

Do not hard-code API keys in the notebook. Load `GOOGLE_API_KEY` from `.env` or the environment, and keep `.env` out of Git.
