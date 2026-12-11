# RAG Evaluation with DeepEval

Retrieval-Augmented Generation (RAG) evaluation pipeline built with **DeepEval**, **ChromaDB**, **LangChain**, **Sentence Transformers**, and **OpenAI**.

## Project Structure

- `src/` — Core RAG pipeline modules
- `evals/` — DeepEval evaluation scripts and test suites
- `goldens/` — Golden datasets for evaluation benchmarking
- `data/` & `resources/` — Source documents and supporting assets
- `export_chroma_chunks.py` — Utility for exporting indexed ChromaDB chunks
- `main.py` — Entry point

## Setup

Requires **Python 3.11+**.

```bash
# Using uv
uv sync

# Or using pip
pip install -r requirements.txt
```

## Running Evaluations

```bash
pytest
```
