# NoteRich — Reference Implementation of Memory-Centric RAG

[NoteRich](https://noterich.com/app/) is a browser-based note-taking app that demonstrates Memory-centric RAG in production.

## How It Embodies the Principles

### 1. No Pre-Built Indexes

NoteRich stores notes in the browser's IndexedDB. The retrieval engine operates directly on the live document store — there is no separate indexing pipeline. When you edit a note, the next RAG query immediately reflects the changes.

### 2. Minimal Context Transmission

When you ask a question, NoteRich does not upload your full notes. Instead, it extracts the most relevant sentences across your knowledge base, deduplicates them, compresses them, and transmits only those fragments to a stateless backend. The fragments are processed and immediately discarded — the backend stores nothing, logs nothing, and trains on nothing.

### 3. Multi-Dimensional Scoring

Rather than relying solely on semantic similarity (vector search), NoteRich evaluates content usefulness from multiple angles: keyword coverage, document-level importance, and sentence-level precision. The goal is to find the *most useful* context, not just the *most similar*.

### 4. Editing as Memory Update

When you edit a note — whether it's content you wrote or AI-generated content you're revising — the changes immediately enter the retrieval scope. The next query sees the updated content. There are no rebuild cycles, no batch processing windows, no stale indexes.

## Architecture at a Glance

```
Browser (IndexedDB)                    Stateless Backend
┌─────────────────────┐               ┌──────────────────┐
│  Editor + Notes     │               │                  │
│         │           │               │  Receive query   │
│         ▼           │   compressed  │  + fragments     │
│  Multi-Dimension    │── fragments ─▶│       │          │
│  Retrieval Engine   │               │       ▼          │
│         │           │               │  LLM Generation  │
│         ▼           │◀── answer ───│       │          │
│  Display Answer     │               │  Purge context   │
│  (with citations)   │               │  (no storage)    │
└─────────────────────┘               └──────────────────┘
```

## Key Numbers

- **Monthly hosting cost**: ~$410 (single GPU server)
- **RAG concurrency**: 10 concurrent queries
- **OCR concurrency**: 10 concurrent tasks
- **Cost model**: Free tier for most features. Pro is $39.90 for a 1-year license (no auto-renewal).

## Try It

Open [noterich.com/app](https://noterich.com/app/) — no sign-up, no installation, no configuration. Import documents, write notes, and start asking questions in 30 seconds.

## Related

- [Memory-Centric RAG Home](../README.md)
- [Architecture Deep Dive](../docs/architecture.md)
