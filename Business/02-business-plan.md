# 02 — Business Plan

## 1. Tóm tắt điều hành

| Hạng mục | Nội dung |
|----------|----------|
| **Sản phẩm** | AI Teacher — gia sư voice + avatar trên nền Open-LLM-VTuber |
| **Thị trường** | EdTech Việt Nam — gia sư & học thêm (~$2B+, tăng trưởng 15%/năm) |
| **Khách hàng** | B2C: học sinh THCS–THPT, người lớn; B2B: trung tâm, trường tư |
| **Doanh thu** | Subscription + B2B license + content marketplace (future) |
| **Giai đoạn** | Pre-seed / bootstrap — MVP 6 tháng, break-even mục tiêu tháng 18 |

---

## 2. Phân tích thị trường

### 2.1 TAM / SAM / SOM (Việt Nam)

| Level | Mô tả | Ước tính |
|-------|--------|----------|
| **TAM** | Học sinh THCS+THPT + người học kỹ năng online | ~15M người |
| **SAM** | Có smartphone/PC, sẵn sàng trả phí app học | ~3M người |
| **SOM** (Year 1) | Early adopters, urban, 12–22 tuổi + phụ huynh | 10.000–50.000 user |
| **SOM paid** (Year 1) | Conversion 2–5% | 200–2.500 subscriber |

### 2.2 Xu hướng
- AI tutor được Bộ GD&ĐT và phụ huynh quan tâm post-ChatGPT
- Giá gia sư tăng; thiếu giáo viên chất lượng vùng ngoại thành
- Gen Z quen voice assistant, VTuber, game — avatar teacher có lợi thế engagement

### 2.3 Phân khúc ưu tiên (beachhead)

**Primary:** Toán + Tiếng Anh, lớp 6–9, Hà Nội / TP.HCM / Đà Nẵng  
**Secondary:** Python beginner, 22–35 tuổi  
**B2B pilot:** Trung tâm Anh ngữ 50–200 học viên

---

## 3. Mô hình kinh doanh (Business Model Canvas)

| Block | Nội dung |
|-------|----------|
| **Value Proposition** | Gia sư AI 24/7, voice + sửa bài màn hình, rẻ hơn gia sư 5–10x |
| **Customer Segments** | Học sinh, phụ huynh, self-learner, trung tâm |
| **Channels** | Web app, desktop, TikTok/YouTube demo, Facebook group, trường học |
| **Customer Relationships** | Self-serve + community Zalo/Discord + B2B account manager |
| **Revenue Streams** | Subscription, B2B seat license, setup fee, future: marketplace bài giảng |
| **Key Resources** | OLV codebase, LLM/RAG, content lesson, brand, team |
| **Key Activities** | Product dev, content authoring, marketing, support |
| **Key Partners** | LLM providers, Live2D studio, trung tâm pilot, influencer giáo dục |
| **Cost Structure** | Cloud/API, content, marketing, 2–4 FTE dev, legal |

---

## 4. Pricing strategy

### 4.1 B2C Tiers

| Tier | Giá (VN) | Giới hạn | Tính năng |
|------|----------|----------|-----------|
| **Free** | 0 | 30 phút voice/ngày, 1 môn demo | 3 bài free, local only |
| **Student** | 99.000đ/tháng | 2 giờ voice/ngày | 1 môn full, progress, RAG |
| **Pro** | 199.000đ/tháng | Unlimited local voice | 3 môn, vision sửa bài, export báo cáo |
| **Family** | 299.000đ/tháng | 3 profile | Pro × 3, dashboard phụ huynh |

*Giá tham khảo thấp hơn 1 buổi gia sư (~200k) để dễ convert.*

### 4.2 B2B

| Tier | Giá | Gồm |
|------|-----|-----|
| **Classroom** | 2.000.000đ/tháng | 30 seat, 1 môn custom, báo cáo lớp |
| **School** | 8.000.000đ/tháng | 150 seat, on-prem option, SLA email |
| **Enterprise** | Báo giá | Unlimited, SSO, audit log, custom avatar |

### 4.3 Add-ons (future)
- Voice clone giáo viên thật: +500k setup
- Pack đề thi chuyên sâu: 49k/pack
- Chứng chỉ hoàn thành khóa: 99k

---

## 5. Go-to-market summary

*(Chi tiết: [08-go-to-market.md](./08-go-to-market.md))*

| Phase | Kênh | Mục tiêu |
|-------|------|----------|
| Pre-launch | TikTok/Reels demo "AI sửa bài Toán" | 5k waitlist |
| Launch | Product Hunt VN, group phụ huynh FB | 500 signup tuần 1 |
| Growth | KOL giáo dục, affiliate 20% tháng đầu | 100 paid/tháng 3 |
| B2B | Direct sales 10 trung tâm | 1 pilot ký HĐ |

---

## 6. SWOT

| **Strengths** | **Weaknesses** |
|---------------|----------------|
| Codebase OLV mature, offline, MCP extensible | Chưa có auth/billing; memory tạm gỡ |
| Voice interrupt, vision — hiếm ở EdTech VN | Phụ thuộc LLM quality/cost |
| MIT license — commercial friendly (trừ Live2D sample) | Team nhỏ, brand mới |

| **Opportunities** | **Threats** |
|-------------------|-------------|
| EdTech VN tăng trưởng; thiếu gia sư | OpenAI/Google vào EdTech |
| B2G sau này (sách giáo khoa số) | Quy định AI giáo dục chưa rõ |
| White-label trung tâm | Hallucination → mất niềm tin |

---

## 7. Cấu trúc tổ chức (Year 1)

| Vai trò | FTE | Trách nhiệm |
|---------|-----|-------------|
| Founder / PM | 1 | Vision, BD, content direction |
| Full-stack dev | 1–2 | Platform, OLV fork, MCP |
| AI/ML engineer | 0.5–1 | RAG, prompt, eval |
| Content / giáo viên | 1 | Lesson YAML, QA nội dung |
| Design (part-time) | 0.25 | UI teaching mode |
| Marketing (part-time) | 0.25 | Social, community |

**Tổng:** 3–5 người equivalent (bootstrap có thể 2 người + contractor)

---

## 8. Lộ trình kinh doanh 18 tháng

```mermaid
gantt
    title Business Milestones
    dateFormat YYYY-MM
    section Product
    Phase 0 Demo           :2026-06, 1M
    MVP RAG + Lessons      :2026-07, 2M
    Beta Auth Billing      :2026-09, 2M
    Public Launch          :2026-11, 1M
    section Revenue
    First paid user        :milestone, 2026-10, 0d
    100 subscribers        :milestone, 2027-03, 0d
    First B2B contract     :milestone, 2027-06, 0d
    section Content
    Toán 8 complete        :2026-08, 2M
    Python + English       :2026-11, 3M
```

---

## 9. Funding strategy

### Bootstrap (ưu tiên)
- Chi phí thấp: founder dev + Ollama local + Edge TTS free tier
- Revenue từ tháng 4–6 post-launch
- Mục tiêu: profitable trước khi gọi vốn

### Pre-seed (optional, Month 12)
- Raise: $100k–300k từ angel EdTech VN
- Use: marketing, content team, cloud GPU
- Valuation target: dựa trên MRR × 15–25 (SaaS edtech)

---

## 10. Exit / long-term options

1. **Independent SaaS** — MRR 500M+ VND/tháng
2. **Acquisition** — bởi FPT Education, VNG, hoặc nền tảng LMS
3. **B2G** — hợp tác Bộ GD&ĐT / sách giáo khoa số
4. **Open core** — teaching engine OSS, cloud premium

---

## 11. Checklist launch kinh doanh

- [ ] Đăng ký hộ kinh doanh / công ty (VN)
- [ ] Tài khoản Stripe / VNPay / MoMo business
- [ ] Terms of Service + Privacy Policy (trẻ em < 16)
- [ ] Thay Live2D sample bằng asset licensed
- [ ] Landing page + waitlist
- [ ] Demo video 60s
- [ ] Zalo OA / Discord community
- [ ] Chính sách hoàn tiền 7 ngày
