# Native Gemini REST Payload Patterns

Base URL: `https://generativelanguage.googleapis.com/v1beta`

## 1. `generateContent` with Strict `responseSchema` + Inline Image

Endpoint: `POST /models/{model}:generateContent?key={GEMINI_API_KEY}`

```json
{
  "contents": [
    {
      "parts": [
        { "text": "Analyze this photo for search indexing." },
        {
          "inline_data": {
            "mime_type": "image/jpeg",
            "data": "<base64-bytes>"
          }
        }
      ]
    }
  ],
  "generationConfig": {
    "responseMimeType": "application/json",
    "temperature": 0.2,
    "responseSchema": {
      "type": "OBJECT",
      "properties": {
        "caption": { "type": "STRING" },
        "tags": { "type": "ARRAY", "items": { "type": "STRING" } },
        "ocrText": { "type": "STRING" },
        "scene": {
          "type": "STRING",
          "enum": ["outdoor", "indoor", "nature", "beach", "city", "portrait", "food", "animal", "document", "screenshot", "event", "travel", "other"]
        },
        "lighting": {
          "type": "STRING",
          "enum": ["daylight", "golden_hour", "night", "indoor", "overcast", "other"]
        },
        "peopleCount": { "type": "INTEGER" },
        "isScreenshot": { "type": "BOOLEAN" }
      },
      "required": ["caption", "tags", "ocrText", "scene", "lighting", "peopleCount", "isScreenshot"]
    }
  }
}
```

## 2. `:batchEmbedContents` (Chunks <= 100)

Endpoint: `POST /models/gemini-embedding-001:batchEmbedContents?key={GEMINI_API_KEY}`

```json
{
  "requests": [
    {
      "model": "models/gemini-embedding-001",
      "content": { "parts": [{ "text": "Golden sunset over sandy beach..." }] },
      "taskType": "RETRIEVAL_DOCUMENT",
      "outputDimensionality": 768
    }
  ]
}
```

Response shape: `{ "embeddings": [{ "values": [/* 768 floats */] }] }`.
If HTTP status is non-2xx or `embeddings.length !== chunk.length`, log a warning and fall back to sequential `:embedContent` per item.

## 3. Single Query Embedding (`:embedContent`)

Endpoint: `POST /models/gemini-embedding-001:embedContent?key={GEMINI_API_KEY}`

```json
{
  "model": "models/gemini-embedding-001",
  "content": { "parts": [{ "text": "sunset at the beach" }] },
  "taskType": "RETRIEVAL_QUERY",
  "outputDimensionality": 768
}
```

## 4. Multi-Photo Visual Q&A (`query` / `assert` / `select`)

Interleave `{ "text": "Photo ID: <id> | Folder: <path> | Date: <iso>" }` and `{ "inline_data": { "mime_type": "...", "data": "..." } }` in `contents[0].parts` after the instruction block, and enforce:

```json
{
  "type": "OBJECT",
  "properties": {
    "summary": { "type": "STRING" },
    "results": {
      "type": "ARRAY",
      "items": {
        "type": "OBJECT",
        "properties": {
          "photo_id": { "type": "STRING" },
          "matches": { "type": "BOOLEAN" },
          "confidence": { "type": "STRING", "enum": ["high", "medium", "low"] },
          "reason": { "type": "STRING" }
        },
        "required": ["photo_id", "matches", "confidence", "reason"]
      }
    }
  },
  "required": ["summary", "results"]
}
```
