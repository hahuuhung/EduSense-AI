# 07 — Legal & Compliance

## 1. License matrix

| Component | License | Commercial use | Action required |
|-----------|---------|----------------|-----------------|
| Open-LLM-VTuber core | MIT | ✅ Allowed | Keep copyright notice in distributions |
| Live2D sample models (mao_pro, shizuku) | Live2D Free Material | ⚠️ Limited | **Remove** from commercial product; commission custom model |
| Custom Live2D (commissioned) | Contract with artist/studio | ✅ Per contract | Work-for-hire agreement |
| Edge TTS | Microsoft ToS | ✅ Personal/commercial | Follow Microsoft terms |
| Ollama models | Per model license (e.g. Apache, Llama) | Check each model | Document in app |
| ChromaDB | Apache 2.0 | ✅ | Attribution |
| User-uploaded homework images | User content | — | Terms: user grants license to process |

---

## 2. Live2D commercial checklist

- [ ] Không ship sample models trong installer thương mại
- [ ] Commission model mới hoặc mua license Cubism Pro
- [ ] Enterprise customer: verify Live2D Free Material §2.1.3.2 if promotion use
- [ ] Credit Live2D only if required by custom contract
- [ ] Read: [LICENSE-Live2D.md](../LICENSE-Live2D.md) in repo root

---

## 3. Terms of Service — key clauses (draft outline)

### 3.1 Service description
- AI tutoring platform; not a replacement for licensed educators
- AI may make errors; users should verify critical information

### 3.2 Eligibility
- Age 13+ alone; age < 16 requires parent consent (VN context: align with Decree 13/2023 PDPA)

### 3.3 Acceptable use
- No cheating in formal exams if prohibited by institution
- No harmful, illegal, or adult content requests
- No reverse engineering service to bypass paywall

### 3.4 AI disclaimer
> "Nội dung do AI tạo có thể không chính xác. Sản phẩm không cam kết điểm số thi cử."

### 3.5 Subscription & refund
- Auto-renew; cancel anytime
- Refund 7 ngày first purchase (VN consumer protection goodwill)

### 3.6 Limitation of liability
- Cap liability at fees paid in last 12 months
- No liability for academic outcomes

### 3.7 Intellectual property
- Platform IP belongs to company
- User retains homework content; grants processing license

---

## 4. Privacy policy — key points

| Data type | Collected | Purpose | Retention |
|-----------|-----------|---------|-----------|
| Email, name | Signup | Account | Until delete |
| Voice audio | Session | ASR | Not stored / 24h max |
| Chat transcript | Session | Learning | User-controlled delete |
| Screen captures | Optional | Vision tutoring | Not stored unless user saves |
| Progress scores | App | Analytics | Account lifetime |
| Payment | Stripe | Billing | PCI via Stripe |

### PDPA Vietnam (Decree 13/2023)
- [ ] Privacy policy tiếng Việt
- [ ] Consent checkbox at signup
- [ ] Data export / delete request flow
- [ ] Local representative if required

### Children
- Parent email verification for < 16
- No behavioral advertising to children
- Content filter enabled by default

---

## 5. Content moderation

| Layer | Implementation |
|-------|----------------|
| Input filter | Block explicit keywords |
| LLM system prompt | Refuse off-topic harmful requests |
| Output filter | OpenAI Moderation API or local classifier |
| Report button | User report → manual review queue |
| B2B | School admin can disable web search MCP |

---

## 6. Education regulations (Vietnam)

| Area | Status | Recommendation |
|------|--------|----------------|
| Private tutoring | Generally allowed | Position as "learning support tool" |
| Curriculum alignment | Optional | Label "bổ trợ SGK", not "official" |
| MOET approval | Not required for private app | Monitor policy changes |
| Exam integrity | Ethical | "Exam mode" disable hints during test windows |

Consult local lawyer before B2G deals.

---

## 7. Business registration (Vietnam)

| Step | Description |
|------|-------------|
| Entity | Công ty TNHH 1–2 thành viên (tech / education consulting) |
| Tax | MST, e-invoice |
| Payment | Merchant account VNPay / MoMo Business |
| Trademark | Đăng ký nhãn hiệu "EduSense AI" / tên chọn tại Cục SHTT |

---

## 8. Third-party API compliance

| Provider | Requirement |
|----------|-------------|
| OpenAI | API data usage policy; no training opt-out Business tier |
| Google Gemini | Similar ToS |
| Azure Speech | Regional data residency option |
| Stripe | PCI DSS delegated |
| Supabase | DPA available |

---

## 9. Open source compliance (fork OLV)

When distributing modified OLV:
- Include MIT license text
- State changes made (if distributing binary)
- Do not use "Open-LLM-VTuber" brand as your product name without permission
- Contribute bugfixes upstream when possible (goodwill)

---

## 10. Insurance & contracts (B2B)

| Item | When |
|------|------|
| SLA template | B2B Classroom tier |
| DPA (Data Processing Agreement) | School customers |
| Professional indemnity | Optional Year 2 |
| Content license from authors | Hired teachers writing lessons |

---

## 11. Compliance checklist pre-launch

- [ ] ToS + Privacy Policy published (VI + EN)
- [ ] Live2D samples removed from production build
- [ ] Parent consent flow for minors
- [ ] AI disclaimer visible in classroom UI
- [ ] Data delete endpoint working
- [ ] API keys in env only
- [ ] Cookie banner if using analytics (EU users optional)

---

## 12. Risk register (legal)

| Risk | Severity | Mitigation |
|------|----------|------------|
| AI wrong answer causes exam failure | Medium | Disclaimer + cite sources |
| Child data breach | High | Encrypt at rest, minimal collection |
| Live2D license violation | High | Custom assets only |
| Trademark conflict | Medium | Search before brand finalize |
| GPL contamination in dependencies | Low | Audit with pip-licenses |

Run: `uv run pip-licenses --format=markdown > Business/code/DEPENDENCY-LICENSES.md` before launch.
