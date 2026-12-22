# Course code: RAG, The Complete 20-Chapter Field Guide

Runnable Python for the video course built from this field guide. One folder per chapter:

| Folder | Chapter | What's inside |
|---|---|---|
| [ch01](ch01) | RAG Fundamentals | What retrieval-augmented generation is, why it exists, the RAG flow and its four building blocks, common pitfalls, and a tiny RAG pipeline in plain Python with citations. |
| [ch02](ch02) | RAG Architecture | The two cooperating pipelines of a RAG system, offline indexing and online answering, its six components, the governance and observability layers, common pitfalls, and a two-pipeline demo in plain Python with access control and citation checks. |
| [ch03](ch03) | RAG Workflow: Step by Step | The six stages of the online RAG request lifecycle: receive, rewrite, retrieve, filter and re-rank, build context, generate and validate. Includes trace IDs, a no-result path, common pitfalls, and a fully logged workflow in plain Python. |
| [ch04](ch04) | Data Sources & Ingestion | How a RAG system collects content from documents, web pages, databases, and APIs; preprocessing and metadata; provenance and lineage; incremental ingestion with checksums; common pitfalls; and a four-source ingestion pipeline in plain Python. |
| [ch05](ch05) | Document Chunking | What chunking is and why it matters for retrieval; fixed-size, recursive, semantic, and hierarchical strategies; overlap and chunk metadata; common pitfalls; and a comparison of fixed-size and structure-aware chunking in plain Python with parent-child retrieval. |
| [ch06](ch06) | Embedding Models | What embeddings are and why they enable semantic retrieval; document and query embeddings; dimensions, normalization, domain fit, versioning, and re-embedding; common pitfalls; and a toy embedding model in plain Python that matches paraphrases and refuses to mix model versions. |
| [ch07](ch07) | Vector Databases | What a vector database does in a RAG system: upserts with stable IDs, nearest-neighbor search, metadata filters, updates and deletes, index design and operations, with a tiny in-memory vector store in plain Python. |
| [ch08](ch08) | Similarity Search | How similarity search ranks candidates: cosine similarity, dot product and Euclidean distance, top-k, thresholds and diversification, with a plain Python demo that shows three metrics giving three different rankings. |
| [ch09](ch09) | Retrieval Techniques | Dense, sparse and hybrid retrieval, plus multi-query, metadata-aware and parent retrieval, with a plain Python demo of BM25 keyword search, a meaning-based stand-in for embeddings, and Reciprocal Rank Fusion. |
| [ch10](ch10) | Re-ranking | Two-stage retrieval: a fast first stage for recall and a careful re-ranker for precision. Cross-encoders, candidate depth, score fusion, diversity, context selection and failure diagnosis, with a plain Python demo. |
| [ch11](ch11) | Prompt Engineering for RAG | How to design a RAG prompt: trusted instructions, evidence boundaries, stable citation IDs, grounding and conflict rules, abstaining, and output format, with a plain Python demo that builds a versioned prompt and validates citations. |
| [ch12](ch12) | Advanced RAG Techniques | Query decomposition, query expansion, hypothetical-document retrieval, contextual chunking, context compression and adaptive retrieval, when to use each, and a plain-Python pipeline that plans, compresses and checks coverage. |
| [ch13](ch13) | Agentic RAG | How an agent extends RAG with planning, tool selection, state, control and orchestration, why autonomy must be bounded, and a plain-Python agent with allowed tools, a step budget, revised searches and cited synthesis. |
| [ch14](ch14) | Graph RAG & Knowledge Graphs | How knowledge graphs represent entities and relationships, entity resolution, graph construction with provenance, multi-hop graph retrieval combined with text evidence, and a plain-Python outage impact analysis. |
| [ch15](ch15) | RAG with Python Orchestration | How a Python orchestration layer connects loaders, splitters, embeddings, vector stores, retrievers and generation chains behind small interfaces, why to keep frameworks at the edges, and a modular, tested RAG app in plain Python. |
| [ch16](ch16) | Production RAG System Design | What separates a prototype from a production RAG service: service boundaries, scalability, reliability, security, versioning and deployment, plus a plain-Python demo of versioned index rollout, permission-aware caching, retries with backoff, graceful degradation and latency percentiles. |
| [ch17](ch17) | Evaluation Metrics & Tools | How to evaluate a RAG system: retrieval metrics such as Precision@k, Recall@k, MRR and nDCG, answer metrics such as faithfulness and correctness, golden sets, human review, and a small evaluation harness in plain Python. |
| [ch18](ch18) | Challenges & Optimization | Where RAG systems fail, how to trace a failure to its stage, a failure taxonomy for retrieval, hallucination, latency, cost, staleness and security, and a small Python demo of diagnosis, one-variable experiments and permission-aware caching. |
| [ch19](ch19) | Interview Questions & Best Practices | How to discuss RAG design in interviews and design reviews: a six-step answer structure, model answers to six common questions, a worked scenario about missing policy codes, and a Python benchmark of dense, lexical and hybrid retrieval. |
| [ch20](ch20) | Complete Summary & Key Takeaways | The whole course in one lesson: RAG as a governed knowledge pipeline plus a controlled retrieval-and-generation service, the six themes of the twenty chapters, a six-step implementation roadmap, a safe first release, and a compact end-to-end pipeline in plain Python. |

Every file uses the Python standard library only and runs offline with no API key:

```bash
python course_code/ch01/ch01_rag_fundamentals_demo.py
```

Where a chapter calls a language model, the demo uses a small stand-in function and marks the spot where a real model call goes.
