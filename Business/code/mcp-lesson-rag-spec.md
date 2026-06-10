# MCP Server Spec: lesson-rag

## Overview

MCP server cung cấp tra cứu tài liệu khóa học (RAG) và lấy nội dung bước bài học cho AI Teacher.

**Package name:** `mcp-server-lesson-rag`  
**Transport:** stdio (MCP CLI) — tương thích OLV `mcp_enabled_servers`  
**Phase:** 1 (Teaching MVP)

---

## Tools

### 1. `search_curriculum`

Tìm đoạn tài liệu liên quan câu hỏi học sinh.

**Input schema:**
```json
{
  "type": "object",
  "properties": {
    "query": { "type": "string", "description": "Câu hỏi hoặc chủ đề" },
    "subject_id": { "type": "string", "description": "e.g. math_grade8" },
    "lesson_id": { "type": "string", "description": "Optional filter" },
    "top_k": { "type": "integer", "default": 5 }
  },
  "required": ["query", "subject_id"]
}
```

**Output:**
```json
{
  "chunks": [
    {
      "text": "...",
      "source": "sgk_toan8.pdf",
      "page": 45,
      "score": 0.89
    }
  ]
}
```

### 2. `get_lesson_step`

Lấy metadata bước hiện tại trong lesson YAML.

**Input:**
```json
{
  "lesson_id": "math_grade8_linear_eq_01",
  "step_id": "step_practice1"
}
```

**Output:**
```json
{
  "step_type": "practice",
  "title": "Em thử",
  "prompt": "Giải phương trình: 3x + 9 = 0...",
  "hints": ["..."],
  "expected_answer": "x = -3"
}
```

### 3. `list_lessons`

Liệt kê bài trong môn.

**Input:** `{ "subject_id": "math_grade8" }`  
**Output:** `{ "lessons": [{ "id", "title", "difficulty", "estimated_minutes" }] }`

---

## Implementation sketch (Python)

```python
# mcp_servers/lesson_rag/server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
import chromadb

app = Server("lesson-rag")
collection = chromadb.PersistentClient(path="content/rag_index").get_or_create_collection("curriculum")


@app.tool()
async def search_curriculum(query: str, subject_id: str, lesson_id: str | None = None, top_k: int = 5):
    """Search curriculum documents by semantic similarity."""
    where = {"subject_id": subject_id}
    if lesson_id:
        where["lesson_id"] = lesson_id
    results = collection.query(query_texts=[query], n_results=top_k, where=where)
    # format and return chunks
    ...


async def main():
    async with stdio_server() as (read, write):
        await app.run(read, write, app.create_initialization_options())


if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

---

## OLV configuration

```yaml
# conf.yaml — agent_settings.basic_memory_agent
use_mcpp: true
mcp_enabled_servers:
  - time
  - lesson-rag
```

Register in MCP config (see OLV docs for `mcp_servers` JSON path).

---

## Ingest pipeline

```bash
# Business/code/scripts/ingest_rag.sh (future)
uv run python -m edusense.rag.ingest \
  --input content/sources/sgk_toan8.pdf \
  --subject-id math_grade8 \
  --chunk-size 512 \
  --overlap 64
```

**Embedding model options:**
- Local: `BAAI/bge-m3` via fastembed
- Cloud: `text-embedding-3-small` (OpenAI)

---

## Eval criteria

| Metric | Target |
|--------|--------|
| Recall@5 on 20 test queries | ≥ 85% |
| Answer grounded in top chunk (human eval) | ≥ 80% |
| P95 query latency | < 500ms local |

---

## Security

- Chỉ index tài liệu đã review (`reviewed: true` in metadata)
- Không index user homework uploads
- Filter `subject_id` mandatory — no cross-subject leak
