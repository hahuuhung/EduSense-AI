# AI Teacher — Bộ kế hoạch thương mại hóa

> **Dự án:** Nền tảng **EduSense AI** — Giáo viên AI + Tư vấn nghề nghiệp + Kết nối việc làm (voice + avatar + vision)  
> **Phiên bản tài liệu:** 1.2.0  
> **Ngày:** 2026-06-09  
> **Trạng thái:** Draft — **bắt đầu từ [Kế hoạch 90 ngày](./12-realistic-execution-plan.md)**

---

## ⭐ Bắt đầu ở đây (thực tế)

| Ưu tiên | Tài liệu | Ai đọc |
|---------|----------|--------|
| **1** | **[12-realistic-execution-plan.md](./12-realistic-execution-plan.md)** | Founder — kế hoạch 90 ngày, 1–2 người, bootstrap |
| **2** | [design/](./design/) | 9 PNG mockup — landing & pitch |
| **3** | [code/SETUP-DEMO.md](./code/SETUP-DEMO.md) | Dev — chạy demo tuần 1 |

*Các doc 01–11 là **tầm nhìn dài hạn**; không build hết cùng lúc.*

---

## Mục lục tài liệu

| # | Tài liệu | Mô tả |
|---|----------|--------|
| 01 | [Product Vision](./01-product-vision.md) | Ý tưởng, định vị, persona, use case, đối tượng người dùng |
| 02 | [Business Plan](./02-business-plan.md) | Mô hình kinh doanh, pricing, cạnh tranh, SWOT |
| 03 | [UX/UI Design](./03-ux-ui-design.md) | User flow, wireframe, design system, màn hình chính |
| — | [Design Mockups](./design/) | **9 PNG** — dashboard, classroom, quiz, career, study group, hero, icon |
| 04 | [Full-Stack Architecture](./04-fullstack-architecture.md) | Kiến trúc FS, API, DB, infra, tích hợp OLV |
| 05 | [Technical Roadmap & Code Plan](./05-technical-roadmap.md) | Lộ trình code, module, milestone, stack |
| 06 | [Financial Model](./06-financial-model.md) | Chi phí, doanh thu, unit economics, break-even |
| 07 | [Legal & Compliance](./07-legal-compliance.md) | License, Live2D, GDPR, an toàn trẻ em |
| 08 | [Go-To-Market](./08-go-to-market.md) | Launch, marketing, kênh bán, KPI |
| 09 | [Risk Matrix](./09-risk-matrix.md) | Rủi ro và kế hoạch giảm thiểu |
| 10 | [Career & Jobs Module](./10-career-and-jobs-module.md) | Tư vấn nghề nghiệp, skill graph, job matching (Phase 3+) |
| 13 | [Learning Session Records](./13-learning-session-records.md) | Log buổi học, phụ huynh theo dõi, analytics chất lượng |
| 14 | [Human ↔ AI Training Loop](./14-human-ai-training-loop.md) | **Mục tiêu cốt lõi:** luyện mỗi ngày, chấm đáp án AI+người, hoàn thiện mastery |
| 15 | [Knowledge Network Algorithm](./15-knowledge-network-algorithm.md) | Kho tri thức user-built, Rank, AI đánh giá, thưởng |
| **—** | **[THUAT-TOAN-MANG-TRI-THUC.md](./THUAT-TOAN-MANG-TRI-THUC.md)** | **📌 File lưu thuật toán Rank (bản chính)** |
| **12** | **[Kế hoạch thực thi 90 ngày](./12-realistic-execution-plan.md)** | **Bootstrap, scope cắt gọn, KPI thực tế** |
| — | [CHANGELOG.md](./CHANGELOG.md) | Nhật ký thay đổi |

## Thư mục mã mẫu & spec

| File | Mô tả |
|------|--------|
| [code/ai_teacher.yaml](./code/ai_teacher.yaml) | Character config giáo viên AI (tiếng Việt) |
| [code/lesson-schema.yaml](./code/lesson-schema.yaml) | Schema bài học / module giảng dạy |
| [code/mcp-lesson-rag-spec.md](./code/mcp-lesson-rag-spec.md) | Spec MCP server RAG tài liệu khóa học |
| [code/job-match-api-draft.yaml](./code/job-match-api-draft.yaml) | OpenAPI Career & Job Match API |
| [code/career_counselor.yaml](./code/career_counselor.yaml) | Character tư vấn nghề Anh Tuấn |
| [code/skill-profile-schema.yaml](./code/skill-profile-schema.yaml) | Skill graph & job schema |

---

## Tóm tắt executive (1 trang)

### Sản phẩm
**EduSense AI** — **hệ thống AI training cho con người**:

1. **Luyện mỗi ngày** — Daily Pack câu hỏi + voice với Cô Linh  
2. **Kiểm tra đáp án** — AI chấm tự động; phụ huynh / bạn học / giáo viên duyệt chéo  
3. **Hoàn thiện** — mastery từng kỹ năng, ôn spaced repetition, kế hoạch ngày mai  
4. *(Mở rộng)* Tư vấn nghề → match việc làm  

### Flywheel
`Daily practice → Check (AI+human) → Mastery → **User KU → Rank → Reward** → Career skills`

*Mạng tri thức & thuật toán Rank: [15-knowledge-network-algorithm.md](./15-knowledge-network-algorithm.md) — Phase KN sau 50+ MAU.*

### Nền tảng kỹ thuật
Fork / layer trên **Open-LLM-VTuber v1.2.x** (FastAPI + WebSocket + modular LLM/ASR/TTS + MCP).

### Thị trường ưu tiên (Phase 1)
- Học sinh THCS/THPT Việt Nam (Toán, Tiếng Anh)
- Người lớn học kỹ năng (Lập trình Python cơ bản)

### Mô hình doanh thu
Freemium học → Subscription → **Career Pro bundle** → **Phí nhà tuyển dụng** (job post / success fee) → B2B trường / trung tâm.

### Timeline thực tế (90 ngày — xem doc 12)

| Phase | Thời gian | Output |
|-------|-----------|--------|
| 0 Demo | Tuần 1–2 | Cô Linh + voice VI + video 3 phút |
| 1 MVP | Tuần 3–8 | **5 bài** Toán 8 + SQLite progress + 10 beta |
| 2 Validate | Tuần 9–12 | Landing + 20 user + gate quyết định Phase 3 |
| 3+ | Sau ngày 90 | Career / nhóm 12 / jobs — **chỉ khi có traction** |

*Tầm nhìn dài hạn (10 bài, RAG, 100 subscriber): [05-technical-roadmap.md](./05-technical-roadmap.md)*

### Điểm khác biệt cốt lõi
1. **Latency thấp** — hội thoại giọng nói tự nhiên (<500ms mục tiêu)
2. **Vision** — sửa bài qua màn hình / camera
3. **Offline-capable** — phù hợp trường học, bảo mật
4. **Avatar** — engagement cao hơn chatbot text

---

## Cách sử dụng bộ tài liệu

1. **Founder / PM:** Đọc **12** → 01 → 02 (skim) → `design/`.
2. **Designer:** 03 + `design/*.png`.
3. **Engineer:** **12** → code/SETUP-DEMO → 05 (dài hạn).
4. **Legal / Ops:** 07 + 09 (khi sắp thu tiền).

---

## Quy ước đặt tên sản phẩm (working title)

| Layer | Tên đề xuất |
|-------|-------------|
| Brand | **EduSense AI** hoặc **Thầy Cô AI** |
| Core engine | `olv-teaching-engine` (Python package) |
| SaaS platform | `edusense-platform` |
| Desktop app | EduSense Desktop (Electron, fork OLV client) |

*Tên thương hiệu cuối cùng cần kiểm tra trademark trước khi launch.*

---

## Liên kết repo hiện tại

- Backend: `src/open_llm_vtuber/`
- Frontend: `frontend/` (submodule Open-LLM-VTuber-Web)
- Character: `characters/`
- Config: `config_templates/conf.default.yaml`
