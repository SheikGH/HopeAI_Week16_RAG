# RAG with Embeddings and Vector Databases

Hands-on RAG indexing and retrieval notebook for Hope AI Week 16.

The notebook loads the *Attention Is All You Need* paper (`attention.pdf`), splits it into overlapping chunks, embeds those chunks with Google Gemini, and retrieves relevant passages with two vector stores: **Chroma** and **FAISS**.

## Pipeline

```text
attention.pdf
    → PyPDFLoader
    → RecursiveCharacterTextSplitter (chunk_size=1000, chunk_overlap=200)
    → GoogleGenerativeAIEmbeddings (models/gemini-embedding-001)
    → Chroma / FAISS
    → similarity_search(query)
```

## What the notebook does

`RAGVectorEmbeddings.ipynb` walks through these steps:

1. **Import libraries** — `GoogleGenerativeAIEmbeddings` and `google.generativeai`.
2. **Configure the API key** — load `GOOGLE_API_KEY` from `.env` or the environment.
3. **Ingest** — `PyPDFLoader` reads `attention.pdf`.
4. **Chunk** — `RecursiveCharacterTextSplitter` with `chunk_size=1000` and `chunk_overlap=200`.
5. **Embed and store in Chroma** — `Chroma.from_documents(...)`.
6. **Query Chroma** — similarity search, for example: *Who are the authors of attention is all you need?*
7. **Embed and store in FAISS** — `FAISS.from_documents(...)` on the first 15 chunks.
8. **Query FAISS** — same question, to compare retrieval from a second vector store.

## Files

| File | Purpose |
| --- | --- |
| `RAGVectorEmbeddings.ipynb` | Main notebook |
| `attention.pdf` | Source document used for ingestion |
| `requiredLibrary.txt` | Python packages used in this project |
| `Required versions.docx` | Course notes on Python and package versions |
| `.env.example` | Template for the Gemini API key |
| `README.md` | This file |

## Prerequisites

- Python 3.10 or later (course notes use 3.10.15)
- Jupyter Notebook or VS Code / Cursor with the Jupyter extension
- A [Google Gemini API key](https://aistudio.google.com/apikey)
- Internet access for the Gemini embedding API

Course notes list these versions:

| Package | Version |
| --- | --- |
| Python | 3.10.15 |
| jupyter notebook | 7.2.2 |
| numpy | 1.26.4 |
| scikit-learn | 1.5.1 |
| pandas | 2.2.2 |
| chromadb | 0.5.1 |
| faiss-cpu | 1.8.0.post1 |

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
```

Create your local environment file.

Windows:

```bash
copy .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Then edit `.env` and set:

```text
GOOGLE_API_KEY=your_google_gemini_api_key_here
```

## Run

Start Jupyter and open the notebook:

```bash
jupyter notebook RAGVectorEmbeddings.ipynb
```

Run the cells from top to bottom. Keep `attention.pdf` in this same folder so `PyPDFLoader` can find it.

You can also open the notebook in VS Code or Cursor and select a Python 3.10+ kernel.

## Sample query

```python
query = "Who are the authors of attention is all you need?"
retrieved_results = db.similarity_search(query)
print(retrieved_results[0].page_content)
```

The first retrieved chunk should include the paper title and author list, including names such as Ashish Vaswani, Noam Shazeer, and Niki Parmar.

The FAISS cells use the same query against `db1`, which is built from `documents[:15]`.

## Libraries used in the notebook

| Library | Role |
| --- | --- |
| `langchain-community` | `PyPDFLoader`, Chroma, and FAISS wrappers |
| `langchain-text-splitters` | `RecursiveCharacterTextSplitter` |
| `langchain-google-genai` | `GoogleGenerativeAIEmbeddings` |
| `google-generativeai` | Gemini API configuration |
| `chromadb` | In-memory / local Chroma vector store |
| `faiss-cpu` | FAISS similarity search |
| `pypdf` | PDF parsing backend |
| `python-dotenv` | Load `GOOGLE_API_KEY` from `.env` |
| `jupyter` | Run the notebook |

The full package list is in `requiredLibrary.txt`.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| `Set GOOGLE_API_KEY in a .env file or environment variable.` | `.env` exists in this folder and contains a valid Gemini key |
| `FileNotFoundError` for `attention.pdf` | Notebook kernel working directory is this project folder |
| Embedding or quota errors | Gemini API key, billing, and model name `models/gemini-embedding-001` |
| Import errors | Virtual environment is activated and `pip install -r requiredLibrary.txt` completed |

## Security

Load `GOOGLE_API_KEY` from `.env` or the environment. Keep `.env` out of Git. `.gitignore` already excludes `.env` files.
