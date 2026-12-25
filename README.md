# Week 16 — RAG, Embeddings, and Vector Databases

Hope AI coursework for Week 16. This week covers Retrieval-Augmented Generation (RAG) fundamentals: document ingestion, chunking, embeddings, and similarity search with vector databases.

## Projects

| Folder | Description |
| --- | --- |
| [Week16-RAG-Embedding-Vectordb](./Week16-RAG-Embedding-Vectordb/) | Notebook walkthrough of PDF ingestion, text chunking, Google Gemini embeddings, and retrieval with Chroma and FAISS |

See the project README for setup, notebook flow, and run steps:

- [Week16-RAG-Embedding-Vectordb/README.md](./Week16-RAG-Embedding-Vectordb/README.md)

## Repository layout

```text
Week16_RAG/
├── README.md
└── Week16-RAG-Embedding-Vectordb/
    ├── README.md
    ├── RAGVectorEmbeddings.ipynb
    ├── attention.pdf
    ├── requiredLibrary.txt
    ├── Required versions.docx
    └── .env.example
```

## Quick start

1. Open the project folder and follow its README.
2. Create a `.env` file from `.env.example` and set `GOOGLE_API_KEY`.
3. Install the libraries in `requiredLibrary.txt`.
4. Run `RAGVectorEmbeddings.ipynb`.

## Notes

- Keep API keys out of notebooks and Git history. Use environment variables.
- Jupyter checkpoint folders are ignored by Git.
