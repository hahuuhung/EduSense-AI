# 14 — Human ↔ AI Training Loop (Hệ thống AI training cho con người)

> **Mục tiêu sản phẩm (North Star):**  
> *Mỗi ngày, con người luyện tập có kiểm soát; AI và người cùng **kiểm tra đáp án**, **đánh giá**, và **hoàn thiện** lộ trình — không chỉ chat một lần rồi quên.*

> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> Liên kết: [13-learning-session-records.md](./13-learning-session-records.md) · [code/lesson-schema.yaml](./code/lesson-schema.yaml)

---

## 1. Tuyên bố tầm nhìn (cập nhật)

**EduSense AI** = **Hệ thống AI training cho con người**:

| Thành phần | Vai trò |
|------------|---------|
| **Con người (học viên)** | Trả lời, làm bài, tự đánh giá, hỏi sâu |
| **AI (Cô Linh / Anh Tuấn)** | Dạy, chấm, gợi ý Socratic, lập kế hoạch ngày mai |
| **Con người (phụ huynh / bạn học / giáo viên)** | Kiểm tra chéo, xác nhận tiến bộ, override chấm AI khi cần |

> *"Train mỗi ngày — check mỗi đáp án — hoàn thiện mỗi tuần."*

---

## 2. Vòng lặp hàng ngày (Daily Training Loop)

```mermaid
flowchart TB
    subgraph Morning["🌅 Đầu ngày"]
        Plan[Kế hoạch ngày<br/>AI đề xuất]
    end

    subgraph Loop["🔁 Trong ngày (lặp)"]
        Learn[Học / ôn<br/>voice + avatar]
        Answer[Trả lời<br/>voice / text / ảnh]
        AICheck[AI chấm & feedback]
        HumanCheck[Người kiểm tra<br/>optional]
        Refine[Sửa & thử lại]
    end

    subgraph Evening["🌙 Cuối ngày"]
        DailyEval[Đánh giá ngày]
        Mastery[Cập nhật mastery]
        NextPlan[Kế hoạch ngày mai]
    end

    Plan --> Learn
    Learn --> Answer
    Answer --> AICheck
    AICheck --> Refine
    AICheck --> HumanCheck
    HumanCheck --> Refine
    Refine --> Answer
    AICheck --> DailyEval
    DailyEval --> Mastery
    Mastery --> NextPlan
```

### 5 bước cốt lõi

| # | Bước | Ai làm | Output |
|---|------|--------|--------|
| 1 | **Assign** | AI | 3–10 câu/bài theo điểm yếu hôm qua |
| 2 | **Answer** | Học viên | Đáp án (text, voice, MCQ, ảnh bài) |
| 3 | **Check** | AI (+ người nếu có) | Đúng/sai, partial, rubric score |
| 4 | **Feedback** | AI voice | Giải thích; không đọc đáp án ngay nếu đang luyện |
| 5 | **Refine** | Hệ thống | Cập nhật mastery + lịch ôn mai |

---

## 3. Kiểm tra đáp án — AI + con người

### 3.1 AI chấm (tự động)

| Loại đáp án | Cách chấm | Độ tin cậy |
|-------------|-----------|------------|
| MCQ | So khóa | 100% |
| Số / phương trình | Symbolic + tolerance | Cao |
| Text ngắn | Exact / fuzzy | Trung bình |
| Tự luận / giải thích | LLM + rubric + RAG | Trung bình — cần human spot-check |
| Ảnh bài làm | Vision + LLM | Trung bình |
| Voice (nói đáp án) | ASR → chấm như text | Phụ thuộc ASR |

**Nguyên tắc:** AI luôn lưu `confidence` + `reasoning` + `rubric_breakdown` — phụ huynh/giáo viên có thể sửa.

### 3.2 Con người kiểm tra (human-in-the-loop)

| Vai trò | Hành động | Khi nào |
|---------|-----------|---------|
| **Học viên tự check** | So đáp án sau khi AI gợi ý | Sau 2 lần sai |
| **Phụ huynh** | Xác nhận / sửa điểm AI trên dashboard | Family tier |
| **Bạn trong nhóm ≤12** | Peer review (không cho đáp án trực tiếp) | Study group |
| **Giáo viên / admin** | Override + gắn nhận xét | B2B trường |

```mermaid
sequenceDiagram
    participant S as Học viên
    participant AI as AI Teacher
    participant G as Grader Engine
    participant P as Phụ huynh

    S->>AI: Nộp đáp án (voice/ảnh/text)
    AI->>G: grade(answer, rubric, lesson_context)
    G->>AI: score=0.6, confidence=0.85, feedback
    AI->>S: Voice feedback + gợi ý sửa
    alt confidence < 0.7 hoặc phụ huynh bật review
        AI->>P: Pending review queue
        P->>G: confirm hoặc override score
        G->>S: Cập nhật điểm chính thức
    end
```

### 3.3 Trạng thái một đáp án

```
submitted → ai_graded → [human_review?] → finalized → in_mastery_model
```

---

## 4. Đánh giá mỗi ngày (Daily Evaluation)

### 4.1 Cuối buổi / cuối ngày — AI tổng kết

**Daily Digest** (voice + text cho phụ huynh):

| Mục | Ví dụ |
|-----|--------|
| Số câu đã làm | 12 |
| Tỷ lệ đúng lần đầu | 67% |
| Điểm mạnh | "Chuyển vế nhanh" |
| Cần ôn mai | "Kiểm tra nghiệm bằng thế" |
| Thời gian học | 28 phút |
| Streak | 5 ngày |

### 4.2 Mastery model (hoàn thiện dần)

Mỗi **kỹ năng nhỏ** (skill atom) có trạng thái:

| Level | Ý nghĩa | Điều kiện |
|-------|---------|-----------|
| 0 — Chưa gặp | — | — |
| 1 — Đã học | Nghe giảng xong | Hoàn thành step explain |
| 2 — Đang luyện | Làm được có gợi ý | ≥1 đúng có hint |
| 3 — Thành thạo | Đúng liên tiếp | 3/3 đúng không hint trong 7 ngày |
| 4 — Vận dụng | Bài mixed / thực tế | Daily mixed quiz ≥80% |

**Spaced repetition:** Kỹ năng level 3 → ôn lại sau 3, 7, 14, 30 ngày (algorithm SM-2 lite).

---

## 5. Kiến trúc hệ thống

```mermaid
flowchart TB
    subgraph OLV["Open-LLM-VTuber"]
        Voice[Voice ASR/TTS]
        Vision[Vision]
        Avatar[Avatar]
    end

    subgraph Engine["Training Engine"]
        Assign[Daily Assigner]
        Grader[Answer Grader]
        Rubric[Rubric + Answer Key]
        Mastery[Mastery Tracker]
        Digest[Daily Digest Generator]
        HumanQ[Human Review Queue]
    end

    subgraph Data["Data"]
        Lessons[Lessons YAML]
        Attempts[(answer_attempts)]
        Skills[(skill_mastery)]
        LSR[(learning_sessions)]
    end

    OLV --> Engine
    Lessons --> Assign
    Assign --> OLV
    OLV --> Grader
    Rubric --> Grader
    Grader --> Attempts
    Grader --> HumanQ
    Attempts --> Mastery
    Mastery --> Assign
    Attempts --> LSR
    Mastery --> Digest
    Digest --> OLV
```

---

## 6. Data model — đáp án & chấm điểm

*Chi tiết: [code/daily-training-schema.yaml](./code/daily-training-schema.yaml)*

```yaml
answer_attempt:
  id: att_20260609_001
  user_id: local_minh
  question_id: q_linear_eq_02
  skill_ids: [linear_equation_solve]
  submitted_at: "2026-06-09T20:15:00+07:00"
  answer:
    modality: voice          # text | voice | image | mcq
    raw: "x bằng 3"
    normalized: "x=3"
  grading:
    status: finalized        # submitted | ai_graded | pending_human | finalized
    correct: true
    score: 1.0               # 0.0 - 1.0 partial credit
    ai_confidence: 0.92
    ai_feedback: "Em giải đúng, nhớ ghi đơn vị nếu là bài toán có lời."
    rubric:
      method_correct: 1.0
      calculation: 1.0
      presentation: 0.8
    human_review:
      required: false
      reviewer_role: null
      override_score: null
  session_id: "2026-06-09_20-00-00_abc"
```

---

## 7. Loại câu hỏi hàng ngày (Daily Pack)

Mỗi ngày AI tạo **Daily Pack** 5–15 phút + optional deep session:

| Block | Số câu | Mục đích |
|-------|--------|----------|
| **Warm-up** | 2 | Ôn hôm qua (spaced rep) |
| **Focus** | 3 | Điểm yếu hiện tại |
| **New** | 1–2 | Bước mới trong lesson |
| **Challenge** | 1 | Khó hơn (optional) |

AI đọc câu bằng voice → học viên trả lời bằng voice → chấm ngay → Cô Linh giải thích.

---

## 8. UX — màn hình chính

### 8.1 Hôm nay (Daily Training Home)

```
┌─────────────────────────────────────────────────────────┐
│  🔥 Streak 5    Hôm nay: 6/8 câu    Mastery Toán 8: 62% │
├─────────────────────────────────────────────────────────┤
│  📋 GÓI LUYỆN HÔM NAY (còn 2 câu)                       │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Câu 5: Giải 2x - 8 = 0     [🎤 Trả lời]         │   │
│  └─────────────────────────────────────────────────┘   │
│  ✅ Câu 1–4 đã chấm · AI 3 đúng · 1 cần xem lại        │
│                                                          │
│  [ 🎙 Học sâu với Cô Linh ]   [ 📊 Xem đánh giá ngày ]  │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Sau khi chấm

```
┌─────────────────────────────────────┐
│  Kết quả câu 4                      │
│  ⚠️ Gần đúng — 0.7/1.0              │
│  AI: Em đổi vế đúng nhưng tính sai  │
│  [ 🔊 Nghe giải thích ] [ ✏️ Làm lại ]│
│  [ 👨‍👩‍👧 Gửi phụ huynh duyệt ]         │
└─────────────────────────────────────┘
```

Mockup tham chiếu: `design/edusense-dashboard.png`, `design/edusense-quiz-modal.png`

---

## 9. Cải thiện chất lượng AI training (meta-loop)

Hệ thống **tự hoàn thiện** qua dữ liệu tập trung:

| Signal | Hành động hệ thống |
|--------|---------------------|
| AI chấm sai (human override) | Log vào `grading_corrections` → fine-tune rubric / prompt |
| Câu hỏi fail rate > 70% | Flag content team sửa lesson |
| Học viên luôn cần hint ở skill X | Giảm difficulty hoặc thêm bài phụ |
| Daily pack quá dài → dropout | Giảm số câu mặc định |

**Human + AI cùng kiểm tra** = gold standard để calibrate AI grader theo thời gian.

---

## 10. Lộ trình thực tế (gắn kế hoạch 90 ngày)

| Phase | Tuần | Ship | Mô tả |
|-------|------|------|--------|
| **A** | 3–5 | Lesson + quiz MCQ/numeric trong YAML | AI chấm deterministic |
| **B** | 6–7 | `answer_attempts` SQLite + LSR | Lưu mỗi lần nộp |
| **C** | 7–8 | Daily Pack thủ công (5 câu cố định/bài) | Chưa adaptive |
| **D** | 9–10 | Daily Digest text (tổng kết ngày) | Voice tóm tắt optional |
| **E** | 11–12 | Mastery level 1–3 + warm-up ôn hôm qua | SM-2 lite |
| **F** | 13+ | LLM chấm tự luận + human review queue | Phụ huynh confirm |
| **G** | 16+ | Peer check trong study group ≤12 | |

**MVP tối thiểu (training loop):** Phase A + B + C = *luyện mỗi ngày, AI chấm, lưu log*.

---

## 11. Grader Engine (spec kỹ thuật)

```python
# Conceptual API — src/edusense/grader/ (future)
def grade_attempt(
    question: Question,
    answer: Answer,
    *,
    allow_partial: bool = True,
    use_llm_for_explain: bool = True,
) -> GradeResult:
    """
    1. Route by answer_type (mcq | numeric | equation | text | image)
    2. Deterministic graders first; LLM only for open-ended
    3. Return score, confidence, feedback_vi, rubric_breakdown
    """
```

| answer_type | Grader |
|-------------|--------|
| `mcq` | Key match |
| `numeric` | float compare + tolerance |
| `equation` | sympy normalize (optional dep) |
| `text_short` | normalize + fuzzy |
| `text_essay` | LLM + rubric JSON |
| `image_work` | Vision LLM + rubric |

**confidence < 0.75** → `pending_human` nếu user bật parental review.

---

## 12. KPI hệ thống training

| KPI | Target (beta) |
|-----|---------------|
| Daily active learners (làm ≥1 câu) | 40% MAU |
| Avg questions / user / day | ≥ 4 |
| AI grade accuracy vs human sample | ≥ 90% (MCQ/numeric) |
| Human override rate | < 10% |
| Mastery level up / user / week | ≥ 1 skill |
| D7 retention (daily loop) | ≥ 35% |

---

## 13. Khác biệt so với app học thông thường

| App quiz / video | EduSense Training Loop |
|------------------|------------------------|
| Chấm xong hết | **Luyện → sửa → luyện lại** cùng ngày |
| Chỉ AI hoặc chỉ người | **AI + human** kiểm tra chéo |
| Không voice | **Voice-first** hàng ngày |
| Không avatar | **Cô Linh** nhắc streak, động viên |
| Quên sau 1 tuần | **Spaced repetition** + daily digest |

---

## 14. Liên kết tài liệu

| Doc | Vai trò |
|-----|---------|
| [01-product-vision.md](./01-product-vision.md) | Tầm nhìn tổng |
| [13-learning-session-records.md](./13-learning-session-records.md) | Log buổi học, phụ huynh |
| [10-career-and-jobs-module.md](./10-career-and-jobs-module.md) | Skill graph → nghề nghiệp |
| [12-realistic-execution-plan.md](./12-realistic-execution-plan.md) | Timeline bootstrap |
| [code/daily-training-schema.yaml](./code/daily-training-schema.yaml) | Schema đáp án & daily pack |
