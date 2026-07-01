# Memory-Centric RAG Architecture

This document compares the architecture of Search-centric RAG and Memory-centric RAG at a technical level.

## Architecture Comparison

### Search-Centric RAG (Traditional)

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Documents │───▶│ Chunking │───▶│ Embedding│───▶│  Vector  │
│  (static) │    │          │    │          │    │ Database │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                       │
                                                       │ (offline, batch)
                                                       ▼
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  User    │───▶│  Query   │───▶│  Vector  │───▶│   Rerank │
│ Question │    │ Embedding│    │  Search  │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                       │
                                                       ▼
┌──────────┐    ┌──────────┐
│  Answer  │◀───│   LLM    │◀─── Context Assembly
└──────────┘    │Generation│    (chunks concatenated)
                └──────────┘
```

**Key characteristics:**
- Indexing is a separate, offline pipeline
- Document changes require re-indexing
- Query embedding is a distinct step from retrieval
- Heavy infrastructure: vector DB + embedding service + reranker

### Memory-Centric RAG

```
┌──────────┐
│  Editor  │◀──────────────────────────────────┐
│ (live    │                                    │
│  content)│──── writes ────┐                   │
└──────────┘                │                   │
                            ▼                   │
┌──────────┐    ┌──────────┐    ┌──────────┐   │
│  User    │───▶│  Multi-  │───▶│ Sentence │   │
│ Question │    │Dimension │    │  Level   │   │
│          │    │ Scoring  │    │Retrieval │   │
└──────────┘    └──────────┘    └──────────┘   │
                     │               │          │
                     ▼               ▼          │
              ┌──────────┐    ┌──────────┐      │
              │ Keyword  │    │ Context  │      │
              │ Coverage │    │ Scoring  │      │
              └──────────┘    └──────────┘      │
                     │               │          │
                     └───────┬───────┘          │
                             ▼                  │
                    ┌──────────────┐            │
                    │  Deduplicate │            │
                    │  & Compress  │            │
                    └──────────────┘            │
                             │                  │
                             ▼                  │
                    ┌──────────────┐    ┌───────┴──────┐
                    │   Stateless  │───▶│    Editor    │
                    │   Backend    │    │  (receives   │
                    │  (transient) │    │   answer)    │
                    └──────────────┘    └──────────────┘
                             │
                             ▼
                    ┌──────────────┐
                    │     LLM      │
                    │  Generation  │
                    └──────────────┘
```

**Key characteristics:**
- No separate indexing pipeline — retrieval shares live editor data
- Content changes reflected in the next query
- Multi-dimensional scoring replaces pure vector similarity
- Sentence-level precision with deduplication
- Stateless backend — no storage, no logging, no training data
- Minimal context transmission

## Tradeoffs

| Dimension | Search-centric | Memory-centric |
|-----------|---------------|----------------|
| **Setup complexity** | High (multiple services) | Low (single backend) |
| **Data freshness** | Batch (hours to days) | Real-time |
| **Cost model** | Linear with data volume | Linear with query volume |
| **Best document scale** | Millions | Hundreds of thousands |
| **Multimodal support** | Via pipeline plugins | Requires server-side integration |
| **Infrastructure** | Vector DB + embedding + reranker | Single stateless backend |
| **Privacy model** | Documents must be embedded and stored | Documents never leave device |

## When to Use Which

### Use Search-Centric RAG When:
- Documents number in the millions
- Content is relatively static (policies, manuals, archives)
- You have infrastructure engineering capacity
- You need fine-grained access control at the document level
- Latency budget allows for multi-stage retrieval

### Use Memory-Centric RAG When:
- Content changes frequently (notes, drafts, living documents)
- Users edit and query simultaneously
- Privacy requires documents to stay local
- You want zero configuration for end users
- Document scale is in the thousands to hundreds of thousands

## Deployment Patterns

### Personal / Browser-Based

The retrieval engine runs alongside the editor in the browser. Only compressed matching fragments are transmitted transiently to a stateless backend for LLM generation.

### Enterprise / Offline

The same architecture is packaged as a single-component backend deployable within the enterprise network. The browser editor points to the internal endpoint. Full multimodal capabilities can be integrated server-side.
