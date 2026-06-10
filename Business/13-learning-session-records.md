# 13 — Learning Session Records (LSR)

> **Mục tiêu:** Lưu **log buổi học** (và tùy chọn video/audio) để **nâng cao chất lượng giáo dục** và **phụ huynh theo dõi** con.  
> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> **Trạng thái:** Spec — triển khai theo [12-realistic-execution-plan.md](./12-realistic-execution-plan.md) Phase 1 tuần 6–8

---

## 1. Trả lời nhanh

| Câu hỏi | Trả lời |
|---------|--------|
| Có thể lưu log buổi học? | **Có** — OLV đã lưu transcript text; mở rộng thêm event + metadata |
| Có thể lưu video cả buổi? | **Có** — quay phía client (browser) hoặc ghép audio + snapshot; cần consent & storage |
| Phụ huynh theo dõi? | **Có** — dashboard đọc session summary (không cần xem full video ngay) |
| Cải thiện chất lượng AI? | **Có** — aggregate log → điểm yếu, prompt/RAG tuning, lesson fix |

---

## 2. Hiện trạng Open-LLM-VTuber

| Có sẵn | File / module | Giới hạn |
|--------|---------------|----------|
| Transcript human + AI | `chat_history/{conf_uid}/*.json` | Chỉ **text**, local máy server |
| Timestamp từng tin | `store_message()` | Không gắn lesson/quiz |
| Metadata buổi chat | `update_metadate()` | Chưa dùng cho EduSense |
| Audio TTS | `cache/` tạm | **Xóa sau phát** — không replay |
| Video buổi học | — | **Chưa có** |
| Tài khoản phụ huynh | — | **Chưa có** |

```json
// Ví dụ chat_history hiện tại (rút gọn)
[
  { "role": "metadata", "timestamp": "2026-06-09T20:00:00" },
  { "role": "human", "timestamp": "...", "content": "Em chưa hiểu bước 2" },
  { "role": "ai", "timestamp": "...", "content": "Cô gợi ý em..." }
]
```

---

## 3. Kiến trúc LSR (Learning Session Record)

```mermaid
flowchart TB
    subgraph Session["Buổi học realtime"]
        Voice[Voice ASR/TTS]
        Chat[Transcript]
        Quiz[Quiz events]
        Vision[Ảnh màn hình / camera]
        VidOpt[Video optional - client]
    end

    subgraph LSR["Learning Session Record"]
        Meta[Session metadata]
        Events[Event timeline JSON]
        Transcript[Transcript log]
        Artifacts[Audio clips / snapshots / video]
    end

    subgraph Use["Sử dụng"]
        Parent[Dashboard phụ huynh]
        Quality[Analytics chất lượng]
        Teacher[Admin / content team]
    end

    Session --> LSR
    LSR --> Use
```

### Ba lớp ghi (triển khai dần)

| Lớp | Nội dung | Phase | Dung lượng/buổi |
|-----|----------|-------|-----------------|
| **L1 — Log** | Transcript + event (quiz, step, hint, duration) | 1B (tuần 6–8) | ~50–200 KB |
| **L2 — Media nhẹ** | Clip audio AI + 3–5 snapshot màn hình | 2+ | ~5–20 MB |
| **L3 — Video full** | WebM screen+camera (opt-in) | 3+ | ~50–200 MB |

**Khuyến nghị bootstrap:** Ship **L1 trước** — đủ cho phụ huynh 80% nhu cầu, chi phí ~0.

---

## 4. Schema Session (mở rộng metadata)

Một buổi học = 1 `history_uid` (OLV) + metadata EduSense:

```yaml
# Gắn vào chat_history metadata qua update_metadate()
session_type: learning
lesson_id: math_grade8_linear_eq_01
lesson_title: "Phương trình bậc nhất"
subject_id: math_grade8
student_display_name: "Minh"        # optional local
started_at: "2026-06-09T20:00:00+07:00"
ended_at: "2026-06-09T20:22:00+07:00"
duration_sec: 1320
steps_completed: 3
steps_total: 5
quiz_scores:
  - question_id: q1
    correct: true
    score: 1.0
    at: "2026-06-09T20:15:00+07:00"
engagement:
  human_turns: 12
  ai_turns: 14
  hints_used: 2
recording:
  mode: log_only          # log_only | audio | snapshots | video
  consent: true
  retention_days: 90
parent_visible: true
```

### Event timeline (file riêng hoặc nhánh trong JSON)

```json
{
  "session_id": "2026-06-09_20-00-00_abc123",
  "events": [
    { "t": 0, "type": "lesson_start", "lesson_id": "math_grade8_linear_eq_01" },
    { "t": 45, "type": "step_enter", "step_id": "step_define" },
    { "t": 320, "type": "quiz_submit", "question_id": "q1", "correct": true },
    { "t": 450, "type": "hint_request", "step_id": "step_practice1" },
    { "t": 780, "type": "screen_capture", "artifact_id": "snap_001.png" },
    { "t": 1320, "type": "lesson_end", "status": "partial" }
  ]
}
```

*Sample file: [code/learning-session-schema.yaml](./code/learning-session-schema.yaml)*

---

## 5. Video — cách làm thực tế

### Option A — Client-side (khuyến nghị Phase 3)

- Frontend `MediaRecorder` ghi tab màn hình + mic (user consent popup)
- Upload chunk lên S3 / Supabase Storage sau buổi học
- Server chỉ lưu URL + metadata

**Ưu:** Không tốn CPU server  
**Nhược:** Cần fork frontend; privacy rõ ràng

### Option B — Snapshot timeline (khuyến nghị Phase 2)

- Mỗi khi share màn hình / nộp bài → lưu 1 frame JPEG
- Ghép thành “storyboard buổi học” cho phụ huynh (không cần video liên tục)

**Ưu:** Nhẹ, đủ thấy con làm gì  
**Nhược:** Không có voice sync trên ảnh (voice vẫn ở transcript)

### Option C — Server composite (Phase 4+)

- Ghép TTS wav + transcript + slides → video recap tự động (FFmpeg)
- “Tóm tắt 2 phút buổi học” cho phụ huynh bận

---

## 6. Dashboard phụ huynh (đọc từ LSR)

| Widget | Nguồn dữ liệu | Phase |
|--------|---------------|-------|
| Tuần này: X buổi, Y phút | `duration_sec` aggregate | 1B |
| Bài đang học / % hoàn thành | lesson metadata | 1 |
| Điểm quiz theo tuần | `quiz_scores` | 1B |
| Điểm yếu (“hay hỏi gợi ý bước X”) | event `hint_request` | 2 |
| Xem transcript buổi gần nhất | chat_history | 1B |
| Xem snapshot / video | artifacts URL | 2–3 |

Mockup UI: `design/edusense-parent-dashboard.png`

### Báo cáo PDF (export)

```
EduSense — Báo cáo tuần cho Nguyễn Minh
• 4 buổi | 2h 10m | Toán 8
• Quiz trung bình: 78% (+8%)
• Bài: Phương trình, Phân số
• Gợi ý ôn: Đổi vế phương trình
[Link xem chi tiết buổi 09/06]
```

---

## 7. Nâng cao chất lượng giáo dục (analytics nội bộ)

| Metric | Cách đo | Hành động |
|--------|---------|-----------|
| **Drop-off step** | Nhiều session dừng ở `step_id` X | Sửa lesson YAML / prompt |
| **Hint rate cao** | `hint_request` / buổi | Thêm ví dụ, video ngắn |
| **Quiz fail pattern** | Sai cùng `question_id` | Sửa câu hỏi hoặc prerequisite |
| **Session quá ngắn** | `< 5 phút` | Onboarding kém / UX bug |
| **AI hallucination report** | Phụ huynh flag + manual review | RAG / prompt fix |
| **Latency P95** | Log `asr_ms`, `llm_ms`, `tts_ms` | Model / infra |

**Quy tắc privacy analytics:** Chỉ aggregate ẩn danh; review transcript có PII cần policy nội bộ.

---

## 8. Luồng kỹ thuật (Phase 1B — bootstrap)

```mermaid
sequenceDiagram
    participant S as Student
    participant OLV as OLV Backend
    participant CH as chat_history JSON
    participant DB as SQLite sessions

    S->>OLV: Bắt đầu bài (lesson_start)
    OLV->>CH: update_metadate lesson_id, started_at
    loop Buổi học
        S->>OLV: voice / text
        OLV->>CH: store_message human/ai
        OLV->>DB: append event
    end
    S->>OLV: Kết thúc / thoát
    OLV->>CH: update_metadate ended_at, quiz_scores
    OLV->>DB: finalize session summary
```

### SQLite bổ sung (local MVP)

```sql
CREATE TABLE learning_sessions (
    session_id TEXT PRIMARY KEY,
    history_uid TEXT NOT NULL,
    conf_uid TEXT NOT NULL,
    lesson_id TEXT,
    started_at TEXT,
    ended_at TEXT,
    duration_sec INTEGER,
    steps_completed INTEGER,
    quiz_avg REAL,
    events_json TEXT,
    recording_mode TEXT DEFAULT 'log_only'
);

CREATE TABLE session_artifacts (
    id TEXT PRIMARY KEY,
    session_id TEXT REFERENCES learning_sessions(session_id),
    type TEXT,  -- snapshot | audio | video
    path TEXT,
    created_at TEXT
);
```

---

## 9. Quyền riêng tư & pháp lý (bắt buộc)

| Yêu cầu | Implementation |
|---------|------------------|
| Consent ghi hình / ghi âm | Checkbox trước buổi học; mặc định **log text only** |
| Trẻ < 16 | Phụ huynh tạo tài khoản, link con, bật `parent_visible` |
| PDPA VN | Mục đích rõ: giáo dục; không bán data |
| Retention | Auto-xóa artifact sau 90 ngày (configurable) |
| Quyền xóa | Parent/student `delete session` → xóa JSON + files |
| Video camera con | Opt-in riêng; khuyến nghị chỉ screen share bài tập |

Chi tiết: [07-legal-compliance.md](./07-legal-compliance.md) — bổ sung §13 khi triển khai LSR.

---

## 10. Lộ trình triển khai (thực tế)

| Phase | Tuần | Ship | Không ship |
|-------|------|------|------------|
| **1B** | 6–8 | Metadata lesson + events SQLite + transcript list cho admin | Video |
| **2P** | 9–12 | Trang HTML đơn giản “parent report” đọc SQLite local | Cloud |
| **3P** | 13–16 | Auth parent-child + snapshot khi share screen | Full video |
| **4P** | 17+ | MediaRecorder upload + recap video FFmpeg | ML pipeline |

*Gắn vào [12-realistic-execution-plan.md](./12-realistic-execution-plan.md) Phase 1 tuần 6–8.*

---

## 11. Hook vào code OLV (gợi ý patch)

| Điểm | Việc làm |
|------|----------|
| `conversation_handler.py` | Khi `lesson_start` → `update_metadate` |
| `store_message` sau mỗi turn | Optional `append_session_event` |
| `single_conversation.py` finally | Set `ended_at`, tính `duration_sec` |
| `tts_manager.py` | Flag `persist_tts_for_session` → copy wav vào `data/sessions/{id}/` |
| Frontend (future) | Nút “Phụ huynh có thể xem buổi này” |

---

## 12. KPI

| Metric | Target Phase 1B |
|--------|-----------------|
| % buổi có log đầy đủ (start + end) | ≥ 95% |
| Phụ huynh mở báo cáo tuần | ≥ 30% family tier |
| Thời gian load báo cáo | < 2s local |
| Session storage / user / tháng | < 50 MB (log + snapshots) |

---

## 13. Liên kết

| Tài liệu | Nội dung |
|----------|----------|
| [code/learning-session-schema.yaml](./code/learning-session-schema.yaml) | Schema đầy đủ |
| [03-ux-ui-design.md](./03-ux-ui-design.md) §4.5 | Parent dashboard |
| [chat_history_manager.py](../src/open_llm_vtuber/chat_history_manager.py) | Transcript hiện tại |
