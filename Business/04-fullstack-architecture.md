# 04 — Full-Stack Architecture (FS)

## 1. Tổng quan kiến trúc

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Web[Web App - React]
        Desktop[Desktop - Electron]
        MobileWeb[Mobile Web - Phase 2]
    end

    subgraph Gateway["API Gateway"]
        NGINX[Nginx / Caddy TLS]
    end

    subgraph Core["Core Services"]
        OLV[Open-LLM-VTuber Server<br/>FastAPI + WebSocket]
        TEACH[Teaching Engine Service<br/>Python FastAPI]
        AUTH[Auth Service<br/>Supabase Auth]
    end

    subgraph AI["AI Layer"]
        LLM[LLM Provider<br/>Ollama / OpenAI / Gemini]
        ASR[ASR<br/>Sherpa / FunASR]
        TTS[TTS<br/>Edge / Azure]
        RAG[RAG Pipeline<br/>Chroma + Embeddings]
    end

    subgraph MCP["MCP Servers"]
        MCP_TIME[time]
        MCP_SEARCH[ddg-search]
        MCP_LESSON[lesson-rag]
        MCP_QUIZ[quiz-engine]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL<br/>users, progress, billing)]
        REDIS[(Redis<br/>session, cache)]
        S3[(Object Storage<br/>docs, exports)]
        LOCAL[(SQLite local<br/>offline MVP)]
    end

    Web --> NGINX
    Desktop --> NGINX
    NGINX --> OLV
    NGINX --> TEACH
    NGINX --> AUTH
    OLV --> LLM
    OLV --> ASR
    OLV --> TTS
    OLV --> MCP
    TEACH --> RAG
    TEACH --> PG
    MCP_LESSON --> RAG
    AUTH --> PG
    OLV --> LOCAL
```

---

## 2. Phân tách repository

| Repo | Mô tả | Base |
|------|--------|------|
| `open-llm-vtuber` (hiện tại) | Voice + avatar core | Upstream OLV fork |
| `edusense-teaching-engine` | Lesson, quiz, progress, RAG API | Python package mới |
| `edusense-web` | Dashboard + classroom UI | Fork Open-LLM-VTuber-Web |
| `edusense-mcp-servers` | lesson-rag, quiz-engine | Python MCP |
| `edusense-infra` | Docker compose, Terraform | DevOps |

**Chiến lược Phase 0–1:** Monorepo trong `Business/code/` + patch OLV; tách repo khi MVP stable.

---

## 3. Open-LLM-VTuber integration points

### 3.1 Files cần extend (không fork toàn bộ)

| File OLV | Extension |
|----------|-----------|
| `characters/*.yaml` | Teacher personas |
| `prompts/utils/` | `teacher_pedagogy_prompt.txt` |
| `src/open_llm_vtuber/mcpp/server_registry.py` | Register lesson-rag, quiz |
| `src/open_llm_vtuber/websocket_handler.py` | Message type `LESSON_START`, `QUIZ_SUBMIT` |
| `config_templates/conf.default.yaml` | Default teacher MCP servers |

### 3.2 WebSocket message types (new)

```typescript
// Draft — extend OLV protocol
type TeachingMessage =
  | { type: 'lesson_start'; lesson_id: string }
  | { type: 'lesson_step_complete'; step_id: string }
  | { type: 'quiz_submit'; question_id: string; answer: string }
  | { type: 'progress_sync'; payload: ProgressSnapshot }
  | { type: 'hint_request'; step_id: string };
```

---

## 4. Teaching Engine Service API

Base URL: `/api/v1/teaching`

| Method | Path | Mô tả |
|--------|------|--------|
| GET | `/subjects` | Danh sách môn |
| GET | `/subjects/{id}/lessons` | Bài trong môn |
| GET | `/lessons/{id}` | Chi tiết lesson YAML → JSON |
| POST | `/sessions` | Tạo session học |
| PATCH | `/sessions/{id}/progress` | Cập nhật bước |
| POST | `/sessions/{id}/quiz` | Nộp quiz, trả score |
| GET | `/users/{id}/progress` | Tổng tiến độ |
| POST | `/rag/query` | Tra cứu tài liệu (internal) |

*OpenAPI draft: [code/api-endpoints-draft.yaml](./code/api-endpoints-draft.yaml)*

---

## 5. Database schema (PostgreSQL)

```sql
-- Core entities (Phase 2+)

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,
    display_name TEXT,
    role TEXT CHECK (role IN ('student', 'parent', 'teacher', 'admin')),
    birth_year INT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE subjects (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    locale TEXT DEFAULT 'vi',
    grade INT,
    sort_order INT
);

CREATE TABLE lessons (
    id TEXT PRIMARY KEY,
    subject_id TEXT REFERENCES subjects(id),
    title TEXT NOT NULL,
    difficulty INT CHECK (difficulty BETWEEN 1 AND 5),
    estimated_minutes INT,
    content_path TEXT,  -- S3 or local YAML path
    version INT DEFAULT 1
);

CREATE TABLE lesson_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    lesson_id TEXT REFERENCES lessons(id),
    current_step INT DEFAULT 0,
    status TEXT CHECK (status IN ('not_started', 'in_progress', 'completed')),
    quiz_scores JSONB DEFAULT '[]',
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    UNIQUE (user_id, lesson_id)
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    plan TEXT NOT NULL,
    status TEXT NOT NULL,
    stripe_customer_id TEXT,
    current_period_end TIMESTAMPTZ
);

CREATE TABLE rag_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id TEXT REFERENCES subjects(id),
    filename TEXT,
    chunk_count INT,
    embedding_model TEXT,
    uploaded_at TIMESTAMPTZ DEFAULT NOW()
);
```

### MVP local (SQLite)

```sql
CREATE TABLE local_progress (
    lesson_id TEXT PRIMARY KEY,
    current_step INT,
    quiz_scores TEXT,  -- JSON string
    updated_at TEXT
);
```

---

## 6. RAG pipeline

```mermaid
flowchart LR
    PDF[PDF / DOCX / MD] --> Ingest[Ingest script]
    Ingest --> Chunk[Chunk 512 tokens overlap 64]
    Chunk --> Embed[Embedding bge-m3 / text-embedding-3-small]
    Embed --> Chroma[(ChromaDB)]
    Query[User question] --> EmbedQ[Embed query]
    EmbedQ --> Search[Top-k similarity]
    Search --> Rerank[Optional rerank]
    Rerank --> Prompt[Inject vào LLM context]
    Prompt --> LLM[LLM response]
```

**Config:**
- `chunk_size`: 512
- `top_k`: 5
- `min_score`: 0.7
- Metadata: `subject_id`, `lesson_id`, `page`, `source`

---

## 7. MCP servers architecture

| Server | Tools | Input | Output |
|--------|-------|-------|--------|
| `lesson-rag` | `search_curriculum`, `get_lesson_step` | query, lesson_id | text chunks, step JSON |
| `quiz-engine` | `get_question`, `grade_answer` | lesson_id, answer | score, feedback |
| `progress-store` | `save_progress`, `get_progress` | user_id, lesson_id | status JSON |
| `time` | (built-in OLV) | — | — |
| `ddg-search` | (built-in OLV) | — | web results (filtered) |

*Spec chi tiết: [code/mcp-lesson-rag-spec.md](./code/mcp-lesson-rag-spec.md)*

---

## 8. Authentication & authorization

### Phase 1 (MVP local)
- Không auth — single user, progress SQLite local

### Phase 2 (Beta)
- **Supabase Auth:** email magic link + Google OAuth
- JWT → FastAPI dependency verify
- Row Level Security trên PostgreSQL

### Roles
| Role | Permissions |
|------|-------------|
| `student` | Học, nộp quiz, xem progress bản thân |
| `parent` | Xem progress con (linked accounts) |
| `teacher` | Xem lớp, assign lesson (B2B) |
| `admin` | CMS lesson, analytics |

---

## 9. Deployment topology

### Development
```yaml
# docker-compose.dev.yml (draft)
services:
  olv:
    build: .
    ports: ["12393:12393"]
    volumes: ["./characters:/app/characters"]
  chroma:
    image: chromadb/chroma
    ports: ["8000:8000"]
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: edusense
```

### Production (Phase 2)
| Component | Hosting |
|-----------|---------|
| Web static | Cloudflare Pages / Vercel |
| OLV + Teaching API | VPS GPU hoặc Railway / Fly.io |
| PostgreSQL | Supabase / Neon |
| Redis | Upstash |
| Chroma | Self-host cùng VPS hoặc Qdrant Cloud |
| LLM | Ollama on-prem (B2B) / OpenAI API (B2C) |

### HTTPS (bắt buộc cho mic remote)
```
Caddy / Nginx → TLS Let's Encrypt → reverse_proxy localhost:12393
```

---

## 10. Security

| Area | Measure |
|------|---------|
| API | Rate limit 100 req/min/IP |
| WebSocket | Token auth Phase 2+ |
| RAG | Chỉ index tài liệu đã review |
| LLM output | Content filter (OpenAI moderation / local) |
| Children | COPPA-like: phụ huynh consent < 16 |
| Secrets | `.env`, không commit API keys |
| B2B | Optional on-prem — data không ra ngoài |

---

## 11. Observability

| Tool | Purpose |
|------|---------|
| Loguru (existing) | App logs |
| Sentry | Error tracking Phase 2 |
| PostHog / Plausible | Product analytics |
| Prometheus + Grafana | Latency ASR/TTS/LLM (optional) |

**Key metrics:**
- `voice_latency_ms` (P50, P95)
- `lesson_completion_rate`
- `quiz_score_avg`
- `rag_hit_rate`

---

## 12. Tech stack summary

| Layer | Technology |
|-------|------------|
| Backend core | Python 3.10+, FastAPI, Uvicorn, WebSocket |
| Package mgr | uv |
| Frontend | React, TypeScript (OLV-Web fork) |
| Desktop | Electron (existing OLV client path) |
| DB | SQLite → PostgreSQL |
| Vector | ChromaDB → Qdrant (scale) |
| Auth | Supabase Auth |
| Billing | Stripe + VNPay wrapper |
| CI | GitHub Actions (existing Ruff, CodeQL) |
| IaC | Docker Compose → Terraform (later) |

---

## 13. Integration với hệ thống ngoài (future)

| System | Protocol | Use case |
|--------|----------|----------|
| Moodle | LTI 1.3 | Trường học |
| Google Classroom | OAuth API | Assign bài |
| Zalo ZNS | Webhook | Nhắc học phụ huynh |
| YouTube | Embed only | Video bổ trợ trong lesson step |
