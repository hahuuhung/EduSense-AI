# 05 — Technical Roadmap & Code Plan

> **Lưu ý:** Lộ trình **dài hạn** (6–12 tháng). Bootstrap 1–2 người → đọc **[12-realistic-execution-plan.md](./12-realistic-execution-plan.md)** trước.

## 1. Overview phases

| Phase | Timeline | Goal | Team |
|-------|----------|------|------|
| **0 — Foundation** | Week 1–2 | Demo teacher character + VI voice | 1 dev |
| **1 — Teaching MVP** | Week 3–10 | RAG + 10 lessons + local progress | 1–2 dev |
| **2 — Platform Beta** | Week 11–18 | Auth, billing, cloud sync | 2 dev |
| **3 — Launch** | Week 19–24 | 3 subjects, marketing build | 2–3 dev |
| **4 — B2B** | Month 7–12 | Multi-tenant, on-prem | 3–4 dev |

---

## 2. Phase 0 — Foundation (Week 1–2)

### Deliverables
- [ ] `characters/ai_teacher.yaml` — persona Cô Linh
- [ ] `conf.yaml` user config — TTS vi-VN, ASR, Ollama model
- [ ] `prompts/utils/teacher_pedagogy_prompt.txt`
- [ ] Demo script 5 phút (Toán: phương trình bậc 1)
- [ ] Record demo video

### Tasks

| ID | Task | File / Location | Est. |
|----|------|-----------------|------|
| P0-1 | Copy config template → `conf.yaml` | root | 1h |
| P0-2 | Create teacher character YAML | `characters/ai_teacher.yaml` | 2h |
| P0-3 | Add pedagogy tool prompt | `prompts/utils/` | 2h |
| P0-4 | Wire prompt in conf | `conf.yaml` tool_prompts | 1h |
| P0-5 | Test Edge TTS Vietnamese | `tts_config` | 2h |
| P0-6 | Test ASR Vietnamese (sherpa) | `asr_config` | 4h |
| P0-7 | Vision test — screenshot bài toán | manual UI | 2h |
| P0-8 | Document setup | `Business/code/SETUP-DEMO.md` | 2h |

### Acceptance criteria
- Voice loop VI hoạt động latency < 1.5s (local Ollama)
- AI tuân thủ Socratic (không đọc đáp án ngay) trong 3/3 test scenarios
- Live2D avatar phản hồi expression

---

## 3. Phase 1 — Teaching MVP (Week 3–10)

### 3.1 Module structure (proposed package)

```
src/edusense/
├── __init__.py
├── lesson/
│   ├── loader.py          # Load YAML lessons
│   ├── schema.py          # Pydantic models
│   └── runner.py          # Step orchestration
├── progress/
│   ├── store.py           # SQLite adapter
│   └── models.py
├── rag/
│   ├── ingest.py          # PDF → chunks
│   ├── index.py           # Chroma embed
│   └── query.py           # Search API
├── quiz/
│   ├── grader.py          # Grade MCQ / numeric / text fuzzy
│   └── models.py
└── api/
    ├── routes.py          # FastAPI /api/v1/teaching
    └── deps.py
```

### 3.2 Sprint breakdown

#### Sprint 1 (Week 3–4): Lesson system
| Task | Description |
|------|-------------|
| P1-1 | Pydantic schema for lesson YAML |
| P1-2 | `LessonLoader` read from `content/lessons/` |
| P1-3 | 3 sample lessons Toán 8 |
| P1-4 | Inject lesson context vào persona prompt |
| P1-5 | WebSocket handler `lesson_start` (optional stub) |

#### Sprint 2 (Week 5–6): RAG
| Task | Description |
|------|-------------|
| P1-6 | Ingest script PDF sách giáo khoa / tài liệu tự soạn |
| P1-7 | ChromaDB local index |
| P1-8 | MCP server `lesson-rag` v1 |
| P1-9 | Register MCP in conf + test query |
| P1-10 | Eval set 20 câu hỏi — accuracy ≥ 80% grounded |

#### Sprint 3 (Week 7–8): Quiz + Progress
| Task | Description |
|------|-------------|
| P1-11 | Quiz step type in lesson runner |
| P1-12 | MCP `quiz-engine` grade_answer |
| P1-13 | SQLite progress store |
| P1-14 | API GET/PATCH progress |
| P1-15 | 10 lessons Toán 8 complete |

#### Sprint 4 (Week 9–10): Polish MVP
| Task | Description |
|------|-------------|
| P1-16 | Frontend: lesson list minimal (fork web) |
| P1-17 | Lesson picker → load character + lesson_id |
| P1-18 | End-to-end test script |
| P1-19 | Beta với 5 users nội bộ |
| P1-20 | Fix feedback + doc |

### Acceptance criteria Phase 1
- 10 bài Toán 8 playable end-to-end
- Progress persist qua restart
- RAG trả lời đúng curriculum ≥ 80% eval set
- 5 beta users hoàn thành ≥ 3 bài

---

## 4. Phase 2 — Platform Beta (Week 11–18)

| Sprint | Focus | Key deliverables |
|--------|-------|------------------|
| S5 | Auth | Supabase, JWT middleware, user signup |
| S6 | Cloud progress | PostgreSQL migrate from SQLite |
| S7 | Billing | Stripe checkout, plan limits (voice minutes) |
| S8 | Dashboard | React dashboard home + progress charts |
| S9 | Parent link | Family plan, child accounts |
| S10 | Hardening | Rate limit, moderation, Sentry |

---

## 5. Phase 3 — Launch (Week 19–24)

- Python beginner course (12 lessons)
- English THCS grammar (15 lessons)
- Landing page + VNPay
- Product Hunt / Facebook launch
- 100 paid subscribers target

---

## 6. Code conventions (align OLV rules)

```python
# Type hints — Python 3.10+
def load_lesson(lesson_id: str) -> LessonModel: ...

# Docstrings — Google style, English
# Logging — loguru
# Format — uv run ruff format && uv run ruff check
# Async — FastAPI routes async; no blocking in WS handler
```

---

## 7. New dependencies (planned)

| Package | Purpose | Phase |
|---------|---------|-------|
| `chromadb` | Vector store | 1 |
| `sentence-transformers` or `fastembed` | Local embeddings | 1 |
| `pypdf` | PDF ingest | 1 |
| `supabase` | Auth client | 2 |
| `stripe` | Billing | 2 |
| `sqlalchemy[asyncio]` | PostgreSQL ORM | 2 |
| `alembic` | Migrations | 2 |

Add via: `uv add <package>` + update `requirements.txt`

---

## 8. WebSocket protocol extension (spec)

### Client → Server

```json
{
  "type": "lesson_start",
  "lesson_id": "math_grade8_linear_eq_01",
  "resume": true
}
```

```json
{
  "type": "quiz_submit",
  "lesson_id": "math_grade8_linear_eq_01",
  "question_id": "q2",
  "answer": "x = 3"
}
```

### Server → Client

```json
{
  "type": "lesson_state",
  "lesson_id": "math_grade8_linear_eq_01",
  "current_step": 2,
  "total_steps": 5,
  "step_type": "quiz"
}
```

```json
{
  "type": "quiz_result",
  "correct": true,
  "feedback": "Chính xác! Em giải đúng rồi.",
  "score": 1.0
}
```

---

## 9. Prompt engineering plan

| Prompt file | Purpose |
|-------------|---------|
| `teacher_pedagogy_prompt.txt` | Rules: Socratic, scaffold, no direct answers |
| `lesson_context_prompt.txt` | Inject current step objectives |
| `rag_citation_prompt.txt` | Cite source when using RAG chunks |
| `quiz_feedback_prompt.txt` | Generate feedback after grade |
| `vision_homework_prompt.txt` | Analyze screenshot — highlight errors |

### Eval pipeline
- 50 golden Q&A pairs per subject
- Run weekly against model changes
- Track: accuracy, hallucination rate, avg tokens

---

## 10. Testing strategy

| Level | Tool | Coverage target |
|-------|------|-----------------|
| Unit | pytest | lesson loader, grader, RAG chunker |
| Integration | pytest + httpx | Teaching API routes |
| E2E | Playwright | Login → start lesson → quiz |
| Voice manual | checklist | 10 scenarios / release |
| Load | locust (optional) | 50 concurrent WS Phase 3 |

---

## 11. Git branching strategy

```
main          ← production releases
develop       ← integration
feature/*     ← P1-1-lesson-schema, etc.
release/*     ← release candidates
hotfix/*      ← production fixes
```

---

## 12. Milestone checklist

### M0 — Demo ready
- [ ] ai_teacher.yaml committed
- [ ] Demo video uploaded
- [ ] SETUP-DEMO.md verified on Windows

### M1 — Teaching MVP
- [ ] edusense package skeleton
- [ ] 10 lessons YAML
- [ ] MCP lesson-rag working
- [ ] SQLite progress

### M2 — Beta
- [ ] Auth live
- [ ] Stripe test mode
- [ ] 20 external beta users

### M3 — Launch
- [ ] Production deploy
- [ ] 3 subjects
- [ ] Monitoring active

---

## 13. File map — where code lives (Phase 1)

| Artifact | Path |
|----------|------|
| Business docs | `Business/` |
| Teacher character | `characters/ai_teacher.yaml` |
| Lessons content | `content/lessons/` (new) |
| RAG index | `content/rag_index/` (new) |
| Teaching engine | `src/edusense/` (new) |
| MCP servers | `mcp_servers/lesson_rag/` (new) |
| Pedagogy prompts | `prompts/utils/teacher_*.txt` (new) |

*Chi tiết sample: thư mục `Business/code/`.*
