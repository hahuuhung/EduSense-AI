# 10 — Career Counseling & Job Connection Module

> **Mở rộng từ:** AI Teacher (EduSense) → nền tảng **Học → Định hướng → Việc làm**  
> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> **Trạng thái:** Extension spec — triển khai sau Teaching MVP (Phase 2+)

---

## 1. Tầm nhìn mở rộng

### Flywheel sản phẩm

```mermaid
flowchart LR
    Learn[Học kỹ năng<br/>AI Teacher] --> Profile[Hồ sơ năng lực<br/>Skill Graph]
    Profile --> Counsel[Tư vấn nghề<br/>Career AI]
    Counsel --> Prepare[Chuẩn bị việc làm<br/>CV, phỏng vấn]
    Prepare --> Match[Kết nối việc làm<br/>Job Match]
    Match --> Learn
```

> *"Không chỉ dạy em Toán — mà giúp em biết mình giỏi gì, cần học gì, và tìm được việc phù hợp."*

### Định vị mới (mở rộng, không thay thế)

| Trước | Sau (mở rộng) |
|-------|----------------|
| Gia sư AI K-12 + kỹ năng | **Nền tảng phát triển nghề nghiệp AI** — từ học sinh đến người đi làm |
| Chỉ subscription học | Subscription + **revenue tuyển dụng** + upskill B2B |

### Thông điệp

- ✅ "Từ lớp 9 đến đi làm — một mentor AI đồng hành suốt hành trình"
- ✅ "Tư vấn nghề bằng voice — như career coach thật, 24/7"
- ✅ "Học Python xong → match job intern phù hợp ngay trên app"

---

## 2. Vấn đề & cơ hội

| Pain point | Mô tả | Segment |
|------------|--------|---------|
| Không biết chọn ngành | HS THCS/THPT stress hướng nghiệp | 14–18 tuổi |
| Career coach đắt | 500k–2M/buổi tư vấn nghề | SV, người mới đi làm |
| CV yếu / phỏng vấn kém | Thiếu feedback cá nhân | 20–30 tuổi |
| Job board spam | TopCV/VietnamWorks — apply loạn, không match | Job seeker |
| Nhà tuyển dụng lọc kém | Nhiều hồ sơ không đúng skill | SME, startup |
| Khoảng cách học–việc | Xong khóa học không biết đi đâu | Upskiller |

### Cơ hội Việt Nam
- ~1,5M SV tốt nghiệp/năm; thất nghiệp trẻ ~7–8%
- Luật Việc làm 2013 + Nghị định về dịch vụ việc làm — cần tuân thủ khi làm sàn
- Gen Z tin AI nhưng thiếu công cụ **voice + avatar** cho coaching cảm xúc

---

## 3. Phạm vi module

### 3.1 Career Counseling (Tư vấn nghề)

| Feature | Mô tả | Voice/Avatar |
|---------|--------|--------------|
| **Khám phá bản thân** | Holland RIASEC, MBTI lite, strengths quiz | AI đọc câu hỏi, thảo luận kết quả |
| **Định hướng ngành** | Gợi ý ngành/nghề theo sở thích + năng lực + thị trường VN | Roadmap visual |
| **Lộ trình học–nghề** | "Muốn làm Data Analyst → học gì, bao lâu" | Link sang lesson AI Teacher |
| **Review CV/Portfolio** | Upload PDF/LinkedIn — feedback từng mục | Vision + voice |
| **Mock interview** | Phỏng vấn mô phỏng theo JD | AI recruiter avatar, chấm điểm |
| **Kỹ năng mềm** | Giao tiếp, thuyết trình, đàm phán lương | Role-play voice |
| **Chuyển nghề** | Người 28–40 muốn pivot | Plan 6–12 tháng |

### 3.2 Job Connection (Kết nối việc làm)

| Feature | Mô tả |
|---------|--------|
| **Skill-based matching** | Match JD ↔ skill graph từ bài học + assessment |
| **Job feed cá nhân hóa** | Top 10 việc phù hợp, giải thích "vì sao match" |
| **1-click apply** | CV đã tối ưu trên platform + cover letter AI draft |
| **Employer portal** | SME đăng tin, lọc ứng viên có skill verified |
| **Verified skills badge** | Hoàn thành khóa + quiz ≥80% → badge trên hồ sơ |
| **Intern / fresher lane** | Kênh riêng HS/SV — thực tập, part-time |
| **Referral program** | User giới thiệu → thưởng khi onboard |

### 3.3 Out of scope (Phase 1 career module)
- Cam kết 100% có việc
- Thu phí ứng viên trái luật
- Headhunt C-level
- Lao động nước ngoài / visa

---

## 4. Personas mới

### Persona E — Huy (17 tuổi, lớp 11)
- **Pain:** Bố mẹ bảo học Y, bản thân thích IT
- **Need:** Tư vấn định hướng, so sánh ngành, lộ trình đại học
- **Monetization:** Phụ huynh trả gói Career 149k/tháng

### Persona F — Linh (23 tuổi, SV năm cuối)
- **Pain:** 50 đơn apply, 0 phỏng vấn
- **Need:** Sửa CV, mock interview, job match thực tế
- **Monetization:** Pro Career 199k hoặc success fee employer-side

### Persona G — HR chị Mai (startup 40 người)
- **Pain:** Tốn 2 tuần lọc fresher Python
- **Need:** Ứng viên có skill verified, video intro AI-scored
- **Monetization:** 3–5M/tin tuyển hoặc % lương tháng đầu

---

## 5. User journeys

### Journey 1: HS định hướng ngành (THPT)

```mermaid
sequenceDiagram
    participant S as Học sinh
    participant AI as Career Counselor AI
    participant R as RAG Ngành nghề VN

    S->>AI: "Em không biết nên học gì"
    AI->>S: Khảo sát voice 15 phút (sở thích, môn giỏi)
    AI->>R: Tra cứu ngành hot VN + mức lương
    AI->>S: Top 3 ngành + lộ trình THPT→ĐH
    S->>AI: "Em thích IT hơn Y"
    AI->>S: Roadmap + gợi ý khóa Python trên app
```

### Journey 2: Fresher → việc làm

```mermaid
sequenceDiagram
    participant U as User
    participant AI as Career AI
    participant J as Job Engine
    participant E as Employer

    U->>AI: Upload CV + mock interview
    AI->>U: Score 6.5/10 + feedback voice
    U->>AI: Hoàn thiện skill graph
    J->>U: 8 jobs matched (85%+ fit)
    U->>J: 1-click apply job #2
    J->>E: Hồ sơ + skill badges + interview score
    E->>U: Mời phỏng vấn
```

---

## 6. Kiến trúc kỹ thuật (mở rộng FS)

```mermaid
flowchart TB
    subgraph OLV["Open-LLM-VTuber Core"]
        Voice[Voice + Avatar]
        MCP[MCP Tools]
    end

    subgraph Teaching["Teaching Engine (existing)"]
        Lesson[Lessons + Quiz]
        SkillFromLearn[Skill extraction from courses]
    end

    subgraph Career["Career Engine (NEW)"]
        Assess[Assessments RIASEC/MBTI lite]
        CounselPrompt[Career counselor persona]
        CVParser[CV/Portfolio parser]
        MockIV[Mock interview scorer]
        Roadmap[Career roadmap generator]
    end

    subgraph Jobs["Job Engine (NEW)"]
        Ingest[Job ingest API/scraper partner]
        Match[Matching algorithm]
        Apply[Application pipeline]
        Employer[Employer portal]
    end

    subgraph Data["Data"]
        SkillGraph[(Skill Graph / User Profile)]
        JobsDB[(Jobs + Applications)]
        MarketRAG[(Labor market RAG VN)]
    end

    OLV --> Career
    Teaching --> SkillGraph
    Career --> SkillGraph
    Career --> MarketRAG
    Jobs --> SkillGraph
    Jobs --> JobsDB
    MCP --> Career
    MCP --> Jobs
```

### MCP servers mới

| Server | Tools | Phase |
|--------|-------|-------|
| `career-rag` | `search_occupations`, `get_salary_range`, `get_education_path` | 2 |
| `assessment-engine` | `start_assessment`, `submit_answer`, `get_results` | 2 |
| `cv-analyzer` | `parse_cv`, `score_cv`, `suggest_improvements` | 2 |
| `mock-interview` | `start_session`, `score_response`, `get_feedback` | 3 |
| `job-match` | `get_matches`, `explain_match`, `apply_job` | 3 |

*Sample character: [code/career_counselor.yaml](./code/career_counselor.yaml)*

---

## 7. Skill Graph (data model cốt lõi)

Cầu nối giữa **học**, **tư vấn**, và **việc làm**:

```yaml
# user_skill_profile (conceptual)
user_id: uuid
skills:
  - id: python_basics
    level: 0.75          # 0-1 from lessons + quiz
    verified: true       # completed course + exam ≥80%
    source: lesson_python_101
  - id: communication
    level: 0.6
    verified: false
    source: mock_interview_2026-06-01

career_interests:
  riasec: { I: 0.8, A: 0.3, S: 0.5, ... }
  target_roles: ["junior_data_analyst", "backend_intern"]

preferences:
  location: ["HCM", "Remote"]
  salary_min_vnd: 8000000
  job_type: ["intern", "fulltime"]
```

### Matching score (draft formula)

```
match_score =
  0.45 × skill_overlap(user, jd) +
  0.20 × interest_alignment(user, role) +
  0.15 × location_salary_fit +
  0.10 × education_experience_fit +
  0.10 × verified_badges_bonus
```

---

## 8. UX — Màn hình mới

### 8.1 Career Hub (tab mới trên app)

```
┌─────────────────────────────────────────────────────────────┐
│  Career Hub          [Hồ sơ năng lực 72%]    [Avatar ▼]     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ 🧭 Khám phá │  │ 📄 CV của tôi│  │ 💼 Việc làm │         │
│  │  bản thân   │  │  Score: 7/10 │  │  12 match   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                              │
│  GỢI Ý HÔM NAY                                              │
│  • Mock interview: Junior Developer (15 phút)               │
│  • Hoàn thành assessment RIASEC còn dở                      │
│                                                              │
│  VIỆC PHÙ HỢP NHẤT                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ⭐ 92% match — Intern Python @ Startup X             │   │
│  │ Skills: Python ✓ SQL ○ — [Xem] [Apply]             │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Mock interview (voice classroom mode)

- Avatar chuyển persona **HR Manager** (formal attire Live2D)
- AI đọc câu hỏi JD → user trả lời voice
- Chấm: clarity, STAR structure, keyword match
- Báo cáo PDF + gợi ý cải thiện

### 8.3 Employer portal (web riêng)

- Đăng tin + skill requirements (taxonomy chuẩn)
- Pipeline: Applied → AI screened → Interview → Hired
- Trả phí theo tin hoặc success fee

---

## 9. Mô hình kinh doanh (bổ sung)

### 9.1 Gói Career (B2C)

| Tier | Giá | Gồm |
|------|-----|-----|
| **Career Lite** | +49k/tháng (add-on) | Assessment + roadmap 1 lần/tháng |
| **Career Pro** | 249k/tháng (bundle Learn+Career) | Unlimited counseling, CV review, 5 mock IV/tháng |
| **Job Ready** | 499k one-time | Intensive 4 tuần: CV + 10 mock IV + priority match |

### 9.2 Doanh thu phía nhà tuyển dụng (B2B)

| Model | Giá | Ghi chú |
|-------|-----|---------|
| Job post | 1,5–3M/tin/30 ngày | SME package |
| Sponsored listing | +2M | Top feed |
| Success fee | 10–15% lương tháng đầu | Intern/fresher lane |
| Skill verified pipeline | 5M/tháng | API access + 20 CV screened |

*Tuân thủ Nghị định 23/2014/NĐ-CP (sửa đổi) về dịch vụ việc làm — không thu phí ứng viên.*

### 9.3 Flywheel doanh thu

```
Free học demo → Skill graph → Career upsell → Apply job
                                    ↑
Employer trả phí đăng tin ← Match chất lượng cao
```

---

## 10. Nội dung & RAG (Labor Market VN)

### Nguồn dữ liệu index
- Báo cáo thị trường lao động (Bộ LĐ-TB&XH)
- Bảng mã nghề Việt Nam (VNONLINE / ISCO mapping)
- Mức lương tham khảo (TopCV, VietnamWorks reports — licensed)
- Curriculum các trường ĐH VN (public)
- Lesson completion data nội bộ (skill verification)

### Không index
- Tin đồn lương không nguồn
- Tư vấn "chắc chắn pass" đại học

---

## 11. Lộ trình triển khai

| Phase | Timeline | Deliverable |
|-------|----------|-------------|
| **2A** | Month 4–5 | Career counselor character + RIASEC quiz voice |
| **2B** | Month 5–6 | CV upload + vision feedback |
| **2C** | Month 6–7 | Skill graph v1 từ lesson progress |
| **3A** | Month 7–9 | Mock interview voice |
| **3B** | Month 9–11 | Job ingest 500 tin (partner API) + match v1 |
| **3C** | Month 11–12 | Employer portal beta + 10 công ty pilot |
| **4** | Year 2 | MOU trường ĐH/CĐ + career fair virtual |

**Prerequisite:** Teaching MVP stable (Phase 1 xong).

---

## 12. Pháp lý (Việt Nam)

| Yêu cầu | Hành động |
|----------|-----------|
| Dịch vụ việc làm | Đăng ký kinh doanh đủ ngành; báo cáo Bộ LĐ-TB&XH nếu đủ điều kiện sàn |
| **Không** thu phí người tìm việc | Chỉ employer-paid |
| Bảo vệ dữ liệu CV | PDPA Decree 13/2023, consent rõ ràng |
| Tư vấn hướng nghiệp HS | Disclaimer: tham khảo, không thay cờ vấn trường |
| AI disclaimer | Không cam kết kết quả tuyển dụng |

Chi tiết: bổ sung [07-legal-compliance.md](./07-legal-compliance.md) §13 khi triển khai.

---

## 13. KPI module Career & Jobs

| Metric | M6 (Career beta) | M12 |
|--------|------------------|-----|
| Users hoàn thành assessment | 500 | 5.000 |
| CV reviewed | 200 | 2.000 |
| Mock interviews | 100 | 1.500 |
| Job matches clicked | — | 10.000 |
| Apply → interview rate | — | ≥ 8% |
| Employer partners | 5 pilot | 50 |
| Revenue job-side (MRR) | — | 30M VND |

---

## 14. Rủi ro riêng module

| Rủi ro | Mitigation |
|--------|------------|
| Chicken-egg job board | Seed jobs từ partner; intern lane trước |
| Tư vấn nghề sai | RAG + disclaimer + human coach premium tier |
| Discrimination in matching | Audit algorithm; không filter tuổi/giới tính trái luật |
| Scrape job trái ToS | API partnership TopCV/VietnamWorks/ITviec |

---

## 15. Liên kết tài liệu

| Doc | Liên quan |
|-----|-----------|
| [01-product-vision.md](./01-product-vision.md) | Persona C (An) → mở rộng career |
| [04-fullstack-architecture.md](./04-fullstack-architecture.md) | Thêm Career + Job engine |
| [05-technical-roadmap.md](./05-technical-roadmap.md) | Phase 2A–3C |
| [code/career_counselor.yaml](./code/career_counselor.yaml) | Character config |
| [code/skill-profile-schema.yaml](./code/skill-profile-schema.yaml) | Data schema |
| [code/job-match-api-draft.yaml](./code/job-match-api-draft.yaml) | API draft |
