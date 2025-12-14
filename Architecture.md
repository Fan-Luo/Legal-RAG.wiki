# System Architecture

This page describes the overall architecture of **Legal-RAG** and the rationale behind its modular design.

> **Figure:** High-level system architecture of Legal-RAG, illustrating the separation
> between offline build, index artifacts, online ingestion, and online serving
> (RAG + routing).


<div align="center">
  <img src="https://raw.githubusercontent.com/Fan-Luo/Legal-RAG/main/docs/architecture.png" alt="Legal-RAG Architecture" width="800"/>
</div>


## High-level Overview

Legal-RAG is organized into four clearly separated layers:

1. **Offline Build**
2. **Index Artifacts**
3. **Online Ingestion**
4. **Online Serving (RAG + Routing)**

Each layer has a single responsibility and well-defined inputs/outputs.

 

## 1. Offline Build

**Purpose:**  
Prepare structured legal data and immutable indexes.

**Key steps:**
- Parse statutory text into article-level chunks
- Normalize and clean text
- Build dense and sparse indexes
- Construct a lightweight law structure graph

**Outputs:**
- `processed/*.jsonl` (LawChunk records)
- FAISS index + metadata
- BM25 index
- `law_graph`

Offline build artifacts are treated as **read-only models** at runtime.

 

## 2. Index Artifacts

Artifacts are immutable data structures consumed during retrieval:

- **FAISS index**
  - Dense vector retrieval
  - Backed by embedding models
- **BM25 index**
  - Sparse lexical retrieval
  - Improves precision and recall for legal text
- **law_graph**
  - Encodes structural relationships (chapter / section / article)
  - Used for routing and contextual reasoning

Artifacts do not depend on each other at runtime.

 

## 3. Online Ingestion

**Purpose:**  
Support incremental ingestion of user-provided documents (e.g. PDFs).

**Flow:**
1. User uploads a PDF
2. Text is parsed and chunked
3. Chunks are written to JSONL
4. Background jobs update:
   - FAISS (incremental add)
   - BM25 (rebuild)

This design avoids full reindexing and keeps ingestion isolated from serving.

 

## 4. Online Serving (RAG + Routing)

**Core components:**
- **FastAPI**: API boundary
- **RagPipeline**: orchestrates retrieval and generation
- **Router**: decides retrieval / graph-assisted paths
- **HybridRetriever**: FAISS + BM25 fusion
- **LLMClient**: local or API-based generation

 

## Design Principles

- Retrieval is explicit and inspectable 
- Graph reasoning is additive, not mandatory
- Architecture is SaaS-compatible, but not SaaS-coupled

 

## Notes

This architecture prioritizes **clarity and correctness** over maximum throughput or feature density. It is intended as a reference design rather than a product blueprint.
