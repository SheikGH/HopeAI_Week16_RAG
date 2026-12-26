# Week 16 — RAG, Embeddings, and Vector Databases

Hope AI coursework for Week 16. This week covers Retrieval-Augmented Generation (RAG) fundamentals: PDF ingestion, text chunking, Google Gemini embeddings, and similarity search with vector databases.

## Projects

| Folder | Description |
| --- | --- |
| [Week16-RAG-Embedding-Vectordb](./Week16-RAG-Embedding-Vectordb/) | Jupyter notebook that loads *Attention Is All You Need*, chunks the PDF, embeds the chunks with Gemini, and retrieves passages with Chroma and FAISS |

Project documentation:

- [Week16-RAG-Embedding-Vectordb/README.md](./Week16-RAG-Embedding-Vectordb/README.md)

## Repository layout

```text
Week16_RAG/
├── README.md
├── .gitignore
└── Week16-RAG-Embedding-Vectordb/
    ├── README.md
    ├── RAGVectorEmbeddings.ipynb
    ├── attention.pdf
    ├── requiredLibrary.txt
    ├── Required versions.docx
    └── .env.example
```

## What you will learn

1. Load a PDF into LangChain documents
2. Split text into overlapping chunks
3. Create embeddings with Google Gemini (`models/gemini-embedding-001`)
4. Store and query vectors in Chroma
5. Repeat retrieval with FAISS on a subset of chunks

## Quick start

1. Open the project README and follow the setup steps.
2. Create a `.env` file from `.env.example` and set `GOOGLE_API_KEY`.
3. Install the libraries listed in `requiredLibrary.txt`.
4. Run `RAGVectorEmbeddings.ipynb` from top to bottom.

Detailed install, run, and sample-query instructions are in the project README.

## Requirements

- Python 3.10 or later (course notes use 3.10.15)
- Jupyter Notebook or VS Code / Cursor with the Jupyter extension
- A Google Gemini API key

Course version notes are in [Week16-RAG-Embedding-Vectordb/Required versions.docx](./Week16-RAG-Embedding-Vectordb/Required%20versions.docx).

## Notes

- Keep API keys out of notebooks and Git history. Use a local `.env` file.
- `.env`, virtual environments, and Jupyter checkpoint folders are ignored by Git.
- `attention.pdf` must stay in the same folder as the notebook so the PDF loader can find it.
