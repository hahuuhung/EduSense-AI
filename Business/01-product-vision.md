# 01 — Product Vision: Hệ thống AI Training cho con người

## 1. Tuyên bố tầm nhìn

Xây dựng **hệ thống AI training cho con người** — mỗi ngày luyện tập, **AI và người cùng kiểm tra đáp án**, đánh giá tiến bộ và **hoàn thiện** lộ trình học (không chỉ chat một lần rồi quên).

Nền tảng voice + avatar (Open-LLM-VTuber) với **Daily Training Loop**: học → trả lời → chấm (AI + human) → sửa → mastery → kế hoạch ngày mai.

> *"Train mỗi ngày — check mỗi đáp án — hoàn thiện mỗi tuần."*

**Chi tiết vòng lặp:** [14-human-ai-training-loop.md](./14-human-ai-training-loop.md)

---

## 2. Vấn đề (Problem Statement)

| Pain point | Mô tả | Ai chịu |
|------------|--------|---------|
| Thiếu gia sư 1-1 | Chi phí 200k–500k/buổi, khó book lịch | Phụ huynh THCS/THPT |
| Chatbot text nhàm | Không giữ attention, khó hỏi đáp sâu | Học sinh Gen Z |
| Video khóa học một chiều | Không sửa bài realtime, không adaptive | Self-learner |
| App học tiếng Anh đắt | Duolingo/ELSA tốt nhưng thiếu "thầy" ảo | Người lớn |
| Trung tâm thiếu nhân sự | Tăng ca tốn kém, chất lượng không đồng đều | Trung tâm, trường tư |

---

## 3. Giải pháp (Solution)

**AI Teacher** = Open-LLM-VTuber core + **Teaching Engine** layer:

```
Học sinh nói / gõ / share màn hình
        ↓
   ASR + Vision + Context
        ↓
   LLM + RAG (sách giáo khoa / lesson plan)
        ↓
   Pedagogy prompt (Socratic, scaffold, quiz)
        ↓
   TTS + Live2D avatar + whiteboard (future)
```

---

## 4. Định vị sản phẩm

### Không nói
- ❌ "Dạy mọi thứ trên đời"
- ❌ "Thay thế hoàn toàn giáo viên con người"

### Nói
- ✅ "Gia sư AI 1-1 — Toán & Tiếng Anh lớp 6–12"
- ✅ "Luyện nói và sửa bài với thầy cô ảo 24/7"
- ✅ "Học lập trình có mentor nhìn code của bạn"

### Positioning statement

> **Cho** học sinh và phụ huynh Việt Nam **cần** hỗ trợ học ngoài giờ, **AI Teacher** là **nền tảng gia sư voice + avatar** **giúp** học sinh hiểu bài qua hỏi đáp tự nhiên và sửa bài trên màn hình — **khác với** chatbot text và video khóa học **ở chỗ** tương tác realtime và cá nhân hóa theo trình độ.

---

## 5. Personas

### Persona A — Minh (14 tuổi, lớp 8)
- **Mục tiêu:** Cải thiện Toán, thi vào 10
- **Hành vi:** Dùng TikTok, thích game, ngại hỏi thầy trên lớp
- **Needs:** Giải thích kiên nhẫn, không bị chê, luyện đề
- **Willingness to pay:** Phụ huynh trả ~99k–199k/tháng

### Persona B — Chị Lan (38 tuổi, phụ huynh)
- **Mục tiêu:** Con học thêm hiệu quả, kiểm soát nội dung
- **Needs:** Báo cáo tiến độ, an toàn, không nội dung xấu
- **Kênh:** Facebook group phụ huynh, Zalo

### Persona C — An (25 tuổi, đi làm)
- **Mục tiêu:** Học Python để đổi nghề
- **Needs:** Code review, giải thích lỗi, lộ trình 8 tuần
- **Willingness to pay:** 149k–299k/tháng

### Persona D — Thầy Hùng (trung tâm Anh ngữ)
- **Mục tiêu:** Giảm tải gia sư, tăng doanh thu
- **Needs:** White-label, multi-seat, báo cáo lớp
- **Willingness to pay:** 2–5 triệu/tháng (B2B)

---

## 6. Use cases chi tiết

### UC-01: Học bài mới (Explain mode)
1. Học sinh chọn môn + bài (vd. "Phân số lớp 5")
2. AI giới thiệu mục tiêu bài học
3. Giải thích từng khái niệm + ví dụ Việt Nam
4. Mini-quiz sau mỗi section
5. Tổng kết + gợi ý bài luyện tiếp

### UC-02: Sửa bài (Vision mode)
1. Học sinh share màn hình / chụp ảnh bài làm
2. AI nhận diện lỗi, gợi ý từng bước (không đưa đáp án ngay)
3. Học sinh sửa và gửi lại
4. AI chấm và lưu điểm

### UC-03: Ôn thi (Drill mode)
1. Chọn đề / chương
2. AI đọc câu hỏi (TTS), học sinh trả lời bằng giọng
3. Timer + điểm + phân tích điểm yếu

### UC-04: Luyện nói tiếng Anh (Speak mode)
1. Role-play theo chủ đề IELTS Speaking Part 1
2. AI sửa phát âm / ngữ pháp (ASR + LLM feedback)
3. Band score ước lượng

### UC-05: Mentor lập trình (Code mode)
1. Học sinh paste code / share IDE
2. AI review, giải thích bug, đề xuất refactor
3. Bài tập tiếp theo theo lesson plan

---

## 7. Phạm vi sản phẩm (Scope)

### MVP (Phase 1) — IN
- 1 giáo viên avatar (Live2D custom hoặc licensed)
- Voice VI + EN (Edge TTS / local TTS)
- Persona prompt pedagogical
- RAG trên 1 bộ tài liệu (Toán lớp 8 HOẶC Python basics)
- 10 lesson YAML
- Progress lưu local (JSON / SQLite)
- Chat history persistence (có sẵn OLV)

### MVP — OUT
- Billing / subscription
- Multi-user cloud
- Parent dashboard
- Mobile native app
- Whiteboard canvas

### V2 — IN
- Auth (Supabase / Firebase)
- Stripe / VNPay
- Cloud sync progress
- 3 môn, 50+ bài
- Quiz engine + analytics

### V3 — IN
- B2B multi-tenant
- On-premise Docker
- LMS integration (Moodle API)
- Custom avatar per school

---

## 8. Nguyên tắc sư phạm (Pedagogy Principles)

Mọi prompt và lesson design **bắt buộc** tuân theo:

1. **Scaffolding** — từ dễ đến khó
2. **Socratic method** — hỏi gợi mở, không đọc đáp án
3. **Formative assessment** — kiểm tra hiểu sau mỗi chunk
4. **Growth mindset** — khen effort, sửa lỗi nhẹ nhàng
5. **Source grounding** — ưu tiên RAG; nếu không chắc, nói rõ
6. **Age-appropriate** — filter nội dung theo độ tuổi

---

## 9. KPI sản phẩm (Product Metrics)

| Metric | MVP target | Launch target |
|--------|------------|---------------|
| Session length trung bình | ≥ 15 phút | ≥ 20 phút |
| Lesson completion rate | ≥ 40% | ≥ 55% |
| Quiz accuracy improvement | +10% sau 5 buổi | +15% |
| D7 retention | ≥ 25% | ≥ 35% |
| NPS | ≥ 30 | ≥ 45 |
| Voice latency P95 | < 800ms | < 500ms |

---

## 10. Lộ trình môn học (Content Roadmap)

| Quarter | Môn | Số bài | Đối tượng |
|---------|-----|--------|-----------|
| Q1 | Toán 8 (Đại số cơ bản) | 15 | THCS |
| Q1 | Python cơ bản | 12 | Người lớn |
| Q2 | Tiếng Anh THCS (Grammar) | 20 | THCS |
| Q2 | Toán 9 (Hình học) | 15 | THCS |
| Q3 | IELTS Speaking | 10 | THPT / NL |
| Q3 | Vật lý 10 | 12 | THPT |

---

## 11. Đối thủ & differentiation

| Đối thủ | Điểm mạnh | Điểm yếu | Chúng ta khác ở đâu |
|---------|-----------|----------|---------------------|
| ChatGPT / Gemini | Thông minh, đa năng | Text-first, không avatar giáo viên | Voice + avatar + lesson structure |
| Duolingo | Gamification | Không 1-1 sâu | Hội thoại tự do + sửa bài |
| ELSA Speak | Phát âm | Một kỹ năng | Đa môn + vision |
| Khan Academy | Nội dung chuẩn | Video one-way | Interactive voice |
| Gia sư thật | Chất lượng cao | Đắt, lịch hẹn | 24/7, rẻ hơn 10x |

---

## 12. Success criteria (12 tháng)

- [ ] 1.000 MAU (Monthly Active Users)
- [ ] 100 subscriber trả phí
- [ ] 3 môn hoàn chỉnh (≥ 30 bài/môn)
- [ ] 1 hợp đồng B2B pilot (trung tạm hoặc trường)
- [ ] App/demo video ≥ 50k views tổng
- [ ] Unit economics: LTV/CAC > 3

---

## 13. Mở rộng: Career & Jobs (Phase 2+)

Nền tảng mở rộng từ **dạy học** sang **tư vấn nghề nghiệp** và **kết nối việc làm** — tạo flywheel Learn → Counsel → Work.

| Module | Ví dụ |
|--------|--------|
| Tư vấn nghề | RIASEC, định hướng ngành THPT, roadmap chuyển nghề |
| Chuẩn bị việc làm | Review CV (vision), mock interview voice |
| Job match | Skill graph từ khóa học → match JD, 1-click apply |
| Employer | SME đăng tin, nhận ứng viên verified skills |

**Chi tiết đầy đủ:** [10-career-and-jobs-module.md](./10-career-and-jobs-module.md)
