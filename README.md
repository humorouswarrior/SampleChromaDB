# SampleChromaDB

A minimal, readable example of **semantic search with a vector database**: the retrieval step behind
retrieval-augmented generation (RAG) and agentic assistants. It's the building block that later grew into the
retrieval layer of my [Cred Support Agent](https://github.com/humorouswarrior/Cred-Support-Agent).

## What it shows

1. **Embedding** six short support-policy documents with `sentence-transformers` (`all-MiniLM-L6-v2`).
2. **Storing** them, with metadata, in a persistent **ChromaDB** collection (`upsert`, so re-runs don't duplicate).
3. **Querying by meaning, not keywords**: "I want to return my shoes and get my money back" finds the returns and
   refunds policies even though it shares almost no words with them.
4. Fetching the top *n* results with their distances and metadata.

## Run it

```bash
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python SampleVectorDB.py
```

The first run downloads the embedding model (about 90 MB). The collection is saved in `./chroma_db`.

## Where to go next

- Filter results by metadata (`where={"category": "shipping"}`).
- Chunk longer documents before embedding them.
- Pass the retrieved passages to a language model and ask it to answer *only* from them, with citations.
