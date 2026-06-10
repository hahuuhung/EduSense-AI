# 12 — Kế hoạch thực thi thực tế (90 ngày)

> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> **Giả định:** 1–2 người (founder dev), bootstrap, **không vốn**, làm cuối tuần/tối (~15–20h/tuần)  
> **Mục tiêu 90 ngày:** Demo chạy được → 20 beta user → quyết định có trả phí hay không

---

## 1. Nguyên tắc “thực tế”

| ❌ Tránh (kế hoạch cũ quá lớn) | ✅ Làm thay vào đó |
|-------------------------------|---------------------|
| 3 môn + RAG + billing + job board cùng lúc | **1 môn**, **1 persona**, local-first |
| Team 4 người từ tháng 1 | Founder + 1 cộng sự part-time (optional) |
| 100 subscriber tháng 6 | **20 beta**, **5 trả thử** (100k) |
| Microservice riêng | Patch trực tiếp OLV + folder `content/` |
| Live2D commercial ngay | Illustration / model free tạm → commission sau |
| Employer portal | Chỉ sau khi có 50+ MAU |

**North star 90 ngày:** *Một học sinh lớp 8 **mỗi ngày** làm Daily Pack ≥4 câu, AI chấm + feedback voice, quay lại ngày hôm sau.*

*Vòng lặp chi tiết: [14-human-ai-training-loop.md](./14-human-ai-training-loop.md)*

---

## 2. Phạm vi sản phẩm theo giai đoạn (cắt scope)

```mermaid
flowchart LR
    P0[Phase 0<br/>2 tuần] --> P1[Phase 1<br/>6 tuần]
    P1 --> P2[Phase 2<br/>4 tuần]
    P2 --> Gate{20 beta<br/>dùng 2+ buổi?}
    Gate -->|Có| P3[Phase 3<br/>Career lite]
    Gate -->|Không| Fix[Fix retention<br/>trước khi build thêm]
    P3 --> P4[Phase 4+<br/>Nhóm 12 + Jobs]
```

| Phase | Tuần | Ship gì | Không ship |
|-------|------|---------|------------|
| **0** | 1–2 | Character + conf VI + demo video 3 phút | RAG, auth, billing |
| **1** | 3–8 | 5 bài + **Daily Pack + AI chấm** + SQLite attempts + session log | RAG, adaptive AI |
| **2** | 9–12 | Landing + waitlist + thu thập feedback + sửa prompt | Stripe, cloud |
| **3** | 13+ (nếu gate pass) | Career: RIASEC quiz text + Anh Tuấn | Job match, employer |
| **4** | Tháng 5+ | Study group text ≤12 | Auto matching ML |
| **KN** | 50+ MAU | Knowledge Network: user KU + AI rank + KC rewards | VND payout trước legal |

*Thuật toán Rank & thưởng: [15-knowledge-network-algorithm.md](./15-knowledge-network-algorithm.md)*

---

## 3. Lịch 90 ngày chi tiết

### Tuần 1–2 — Phase 0: “Chạy được trên máy mình”

| Ngày | Việc | Done khi |
|------|------|----------|
| 1 | `uv sync`, copy `conf.yaml`, đọc SETUP-DEMO | Server start OK |
| 2 | Copy `ai_teacher.yaml` → `characters/` | Switch character OK |
| 3 | Copy `teacher_pedagogy_prompt.txt` → `prompts/utils/` | Prompt load OK |
| 4 | Cấu hình Edge TTS `vi-VN-HoaiMyNeural` | Nghe được tiếng Việt |
| 5 | Test ASR (sherpa hoặc whisper) | Nói → text OK |
| 6–7 | Script demo 5 phút + quay màn hình | File video MP4 |
| 8–10 | Gửi 5 người xem demo, ghi feedback | 5 note feedback |
| 11–14 | Sửa prompt theo feedback | 3/3 scenario Socratic pass |

**Chi phí tuần 1–2:** ~0 VND (Ollama local, Edge TTS free)

---

### Tuần 3–8 — Phase 1: “5 bài học thật”

| Tuần | Deliverable | Giờ ước tính |
|------|-------------|--------------|
| 3 | Pydantic load `lesson-schema.yaml`, folder `content/lessons/` | 8h |
| 4 | Viết 2 bài Toán 8 (intro + phương trình) | 10h |
| 5 | SQLite `local_progress` (1 file, không package lớn) | 6h |
| 6 | Inject lesson vào prompt + **LSR log** (metadata + events SQLite) — [doc 13](./13-learning-session-records.md) | 8h |
| 7 | Thêm 3 bài nữa (tổng 5) + quiz MCQ trong YAML | 12h |
| 8 | Trang parent report HTML (đọc SQLite) + 10 beta feedback | 6h |

**Acceptance Phase 1:**
- [ ] 5/10 beta mở app lần 2
- [ ] 3/10 hoàn thành ≥1 bài
- [ ] Không crash trong buổi học 20 phút

**Cố ý không làm:** RAG PDF, MCP mới, fork frontend React.

---

### Tuần 9–12 — Phase 2: “Landing & học từ user”

| Tuần | Deliverable |
|------|-------------|
| 9 | Landing 1 trang (HTML/CSS hoặc Carrd/Notion public) + ảnh từ `Business/design/` |
| 10 | Form waitlist (Google Form / Tally) + embed video demo |
| 11 | Sửa top 3 complaint từ beta (latency, ASR sai, AI dài dòng) |
| 12 | **Gate review:** có ≥20 người dùng thử và ≥8 người buổi 2? |

**Nếu gate FAIL:** Dừng build feature mới 4 tuần — chỉ fix retention và prompt.

**Nếu gate PASS:** Mở Phase 3 (Career lite) hoặc thu **100k/tháng** thử với 5 user (chuyển khoản thủ công, không Stripe).

---

### Sau ngày 90 — Phase 3+ (chỉ khi có traction)

| Thứ tự | Feature | Điều kiện bắt đầu |
|--------|---------|-------------------|
| 1 | Career: assessment RIASEC (form web, không voice) | ≥20 MAU |
| 2 | Anh Tuấn character + tư vấn text/voice | ≥10 user hỏi nghề nghiệp |
| 3 | Study group chat text, max 12, **ghép tay** bởi admin | ≥30 MAU |
| 4 | RAG 1 PDF SGK Toán 8 | Có người soạn nội dung |
| 5 | Auth Supabase + progress cloud | ≥50 MAU |
| 6 | Job match | ≥100 MAU + 1 đối tác HR |

---

## 4. Công việc theo vai trò (1 người)

Giả sử **chỉ bạn**, ưu tiên theo thứ tự:

1. **Dev (60%)** — OLV config, lesson YAML, SQLite, bugfix  
2. **Content (25%)** — Soạn 5 bài, câu quiz, script demo  
3. **User research (10%)** — Beta, form, gọi 15 phút/user  
4. **Marketing (5%)** — 1 post/tuần TikTok/FB + landing  

*Không tuyển designer trước khi có 20 MAU — dùng mockup trong `Business/design/`.*

---

## 5. Ngân sách thực tế (90 ngày)

| Hạng mục | Chi phí | Bắt buộc? |
|----------|---------|-----------|
| Domain `.vn` / `.com` | ~300k/năm | Nên có tuần 9 |
| Landing Carrd Pro | ~500k/năm hoặc 0 (HTML tự host) | Không |
| GPU cloud (nếu không có GPU) | 1–2M/tháng RunPod | Chỉ nếu máy yếu |
| Live2D commission | 10–30M | **Sau** có trả phí |
| Quảng cáo FB | 0 tuần 1–12 | Chỉ organic |
| **Tổng tối thiểu** | **~300k–3M** | |

**Doanh thu mục tiêu ngày 90:** 500k–1M (5 × 100k thử) — không phụ thuộc doanh thu để sống.

---

## 6. KPI thực tế (không ảo)

| Metric | Ngày 30 | Ngày 60 | Ngày 90 |
|--------|---------|---------|---------|
| Demo video views | 200 | 1.000 | 3.000 |
| Beta signup | 5 | 15 | 25 |
| Hoàn thành ≥1 bài | 2 | 8 | 15 |
| D7 retention | — | 30% | 40% |
| Trả thử 100k | 0 | 0–2 | 5 |
| Chi phí API/tháng | 0 | 0 | <500k |

---

## 7. Rủi ro thực tế & cách xử lý

| Rủi ro | Xác suất | Hành động |
|--------|----------|-----------|
| ASR tiếng Việt kém | Cao | Fallback gõ text; thử model khác |
| Máy user yếu chạy Ollama | Cao | Hướng dẫn cloud API optional |
| Không ai dùng lại buổi 2 | Cao | Phỏng vấn 5 user; rút gọn buổi ≤15 phút |
| Scope creep (career, jobs, group) | Rất cao | **Chỉ 1 môn** đến ngày 60 |
| OLV v2 rewrite | Trung bình | Pin version v1.2.x; không fork sâu |

---

## 8. Cấu trúc file repo (tối giản)

```
Open-LLM-VTuber-main/
├── Business/              ← Kế hoạch + hình minh họa
│   ├── design/            ← Tất cả PNG mockup
│   └── code/              ← YAML mẫu, prompt
├── characters/
│   ├── ai_teacher.yaml    ← Copy từ Business/code
│   └── career_counselor.yaml  (Phase 3)
├── content/
│   └── lessons/math_grade8/   ← 5 file YAML
├── prompts/utils/
│   └── teacher_pedagogy_prompt.txt
├── data/
│   └── progress.db        ← SQLite (gitignore)
└── conf.yaml              ← Config user (gitignore)
```

**Không tạo** `src/edusense/` package cho đến khi Phase 1 gate pass — logic lesson load có thể 1 file `scripts/lesson_loader.py` trước.

---

## 9. Checklist hàng tuần (dán treo tường)

```
[ ] Ship 1 thứ user thấy được (bài mới / fix / video)
[ ] Nói chuyện ≥1 beta user
[ ] Không build feature ngoài phase hiện tại
[ ] Commit + ghi 3 dòng changelog trong Business/CHANGELOG.md
```

---

## 10. Quyết định sản phẩm (đã chốt cho 90 ngày đầu)

| Quyết định | Lựa chọn |
|------------|----------|
| Beachhead | Toán 8, HS Việt Nam |
| Persona | Cô Linh only |
| Platform | Web OLV có sẵn (không fork frontend) |
| LLM | Ollama `qwen2.5:7b` hoặc `14b` nếu GPU đủ |
| Monetization trước ngày 90 | Chuyển khoản thủ công, không Stripe |
| Career / Jobs / Study group | **Sau** ngày 90, có gate |
| Hình ảnh marketing | `Business/design/*.png` |

---

## 11. Liên kết tài liệu

| Doc | Dùng khi nào |
|-----|--------------|
| [code/SETUP-DEMO.md](./code/SETUP-DEMO.md) | Tuần 1 |
| [05-technical-roadmap.md](./05-technical-roadmap.md) | Tham khảo dài hạn (sau 90 ngày) |
| [10-career-and-jobs-module.md](./10-career-and-jobs-module.md) | Phase 3+ |
| [design/](./design/) | Landing, pitch, UI ref |

---

## 12. Bước tiếp theo **hôm nay** (30 phút)

1. [ ] `uv sync` + `uv run run_server.py`  
2. [ ] Copy `Business/code/ai_teacher.yaml` → `characters/`  
3. [ ] Copy pedagogy prompt → `prompts/utils/`  
4. [ ] Test 1 câu: "Dạy em phương trình bậc nhất"  
5. [ ] Ghi kết quả vào `Business/CHANGELOG.md`
