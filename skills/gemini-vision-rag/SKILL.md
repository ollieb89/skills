---
name: gemini-vision-rag
description: >-
  Use when building, optimizing, or debugging native Google Gemini REST vision indexing,
  multi-image visual Q&A/assertions, task-typed retrieval embeddings, or hybrid vector + lexical
  Reciprocal Rank Fusion (RRF) search in Node.js or Python services.
---

# Gemini Vision & Hybrid RAG Reference

Direct Google Gemini REST (`https://generativelanguage.googleapis.com/v1beta`) patterns for high-throughput multimodal indexing, structured visual inspection, and hybrid retrieval—without third-party CLI wrappers or proxies.

## Model Selection

| Workload | Recommended Model | Why |
|---|---|---|
| High-throughput photo/document indexing | `gemini-3.5-flash-lite` | Lowest cost and highest throughput for bounded concurrent batches |
| Multi-image visual Q&A, assertions, selection | `gemini-3.8-flash` (or `GEMINI_QA_MODEL`) | Stronger visual reasoning across 1–10 images in a single call |
| Complex multi-step reasoning / deep analysis | `gemini-4-argon` | Flagship reasoning when latency/cost budget allows |
| Semantic retrieval embeddings | `gemini-embedding-001` | Supports `outputDimensionality: 768` and asymmetric `taskType` |

## Core Patterns

### 1. Strict Structured Vision Extraction
Always pair `generationConfig.responseMimeType = "application/json"` with an explicit `generationConfig.responseSchema` (types, enums, `required` array) and normalize parsed output defensively so unexpected values or malformed JSON degrade safely.

For personal photo/media search, extract:
- `caption` (1–2 concise sentences)
- `tags` (8–15 lowercase 1–2 word keywords)
- `ocrText` (visible signs, labels, receipts, headings; `""` if none)
- `scene` & `lighting` (fixed enums with `'other'` fallback)
- `peopleCount` (integer `>= 0`) and `isScreenshot` (boolean)

### 2. Multi-Image Visual Query / Assert / Select
Instead of making N separate calls to inspect shortlisted images, send 1–10 labeled thumbnails in a single `generateContent` call:
- Prefix each `inline_data` block with a short text label (`Photo ID: <id> | Folder: ... | Date: ...`).
- Use explicit mode instructions:
  - `query`: answer a question across all attached images
  - `assert`: verify a true/false condition independently per image
  - `select`: return only images matching the criteria
- Enforce a strict JSON `responseSchema`: `{ summary, results: [{ photo_id, matches, confidence, reason }] }`.

### 3. Asymmetric Task-Typed Batch Embeddings
- At **index time**: call `:batchEmbedContents` (chunks of `<= 100` requests) with `taskType: "RETRIEVAL_DOCUMENT"` and `outputDimensionality: 768`. Fall back to per-item `:embedContent` if a batch call fails.
- At **search time**: call `:embedContent` with `taskType: "RETRIEVAL_QUERY"`.
- Build rich embedding text combining `caption`, `tags`, `ocrText`, `scene`, `lighting`, folder path, and date.

### 4. Hybrid Retrieval with Reciprocal Rank Fusion (RRF)
Combine semantic vector search and weighted lexical search rather than raw score addition:
1. **Semantic list:** cosine similarity (e.g., Firestore `findNearest` with widened `K = 50..150`), filtering out weak noise (`cosine < 0.25` with no lexical hit).
2. **Lexical list:** weight exact tag hits (`2.0`) > OCR text hits (`1.5`) > general caption/filename hits (`1.0`).
3. **Fuse (`k = 60`):** `rrfScore = (semRank ? 1 / (60 + semRank) : 0) + (lexRank ? 1 / (60 + lexRank) : 0)`, tie-breaking by recency.

### 5. Bounded Concurrency
Never process thumbnails or vision calls sequentially in a loop. Use a bounded worker pool (typically 4–8 concurrent workers) with per-item error isolation so one failed fetch or API error never aborts the batch, then commit embeddings and database writes in batches.

## Detailed Payloads
See [gemini-rest-patterns.md](./references/gemini-rest-patterns.md) for exact REST request/response templates and defensive fallback patterns.
