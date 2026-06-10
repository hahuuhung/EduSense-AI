# 06 — Financial Model

> **Currency:** VND (triệu VND = M VND)  
> **Horizon:** 18 tháng  
> **Scenario:** Bootstrap base case

---

## 1. Giả định chính

| Assumption | Value | Note |
|------------|-------|------|
| Launch paid | Tháng 5 (M5) | Sau 4 tháng dev |
| Free → Paid conversion | 3% → 5% | Tăng dần theo content |
| ARPU blended | 150k/tháng | Mix Student + Pro |
| Churn monthly | 8% → 5% | Cải thiện theo retention |
| B2B deal | 1 deal M10 | 2M/tháng |
| Team Year 1 | 2 FTE avg | Founder + 1 dev |

---

## 2. Chi phí cố định hàng tháng (OPEX)

| Hạng mục | M1–M4 (Dev) | M5–M12 (Launch) | M13–M18 (Scale) |
|----------|-------------|-----------------|-----------------|
| Lương / contractor | 40M | 55M | 70M |
| Cloud + API (LLM) | 2M | 8M | 15M |
| Live2D / design asset | 5M (one-time spread) | 1M | 1M |
| Marketing | 0 | 15M | 25M |
| Legal, accounting | 1M | 2M | 2M |
| Tooling (Sentry, domain) | 1M | 2M | 3M |
| **Tổng OPEX** | **~49M** | **~83M** | **~116M** |

*Bootstrap: founder không lương full M1–M4 → thực tế có thể ~20M/tháng.*

---

## 3. Biến phí (per user)

| Item | Cost / user / month | Note |
|------|---------------------|------|
| LLM API (cloud user) | 15k–40k | ~50 sessions × 2k tokens |
| LLM (local Ollama user) | ~0 | User self-host |
| TTS Edge | ~0 | Free tier |
| Storage / bandwidth | 2k | Negligible at small scale |
| Payment fee (3%) | 4.5k on 150k | Stripe/VNPay |

**Gross margin target:** 65–75% (cloud LLM users), 90%+ (local)

---

## 4. Doanh thu projection (base case)

| Tháng | Free MAU | Paid subs | MRR (triệu VND) | Ghi chú |
|-------|----------|-----------|-----------------|---------|
| M1–M4 | 0 | 0 | 0 | Dev |
| M5 | 200 | 5 | 0.75 | Soft launch |
| M6 | 500 | 20 | 3 | |
| M7 | 800 | 40 | 6 | |
| M8 | 1.200 | 70 | 10.5 | |
| M9 | 1.800 | 100 | 15 | |
| M10 | 2.500 | 140 | 21 | + B2B 2M |
| M11 | 3.200 | 180 | 27 | |
| M12 | 4.000 | 220 | 33 | |
| M15 | 6.000 | 350 | 52.5 | |
| M18 | 8.000 | 500 | 75 | + B2B 4M |

*MRR = paid subs × 150k; B2B cộng thêm riêng từ M10.*

---

## 5. P&L summary (cumulative)

| Metric | M6 | M12 | M18 |
|--------|-----|-----|-----|
| Cumulative revenue | ~4M | ~120M | ~450M |
| Cumulative OPEX | ~200M | ~700M | ~1.200M |
| Net | -196M | -580M | -750M |

**Break-even monthly:** ~M20–M24 với 600+ paid @ 150k và OPEX ~90M (cần tăng conversion hoặc giảm CAC).

### Optimistic scenario (conversion 7%, ARPU 180k)
- Break-even ~M14–M16
- M18 MRR ~120M

### Pessimistic scenario (conversion 1.5%)
- Cần pivot B2B sớm hoặc giảm burn

---

## 6. Unit economics

| Metric | Formula | Target |
|--------|---------|--------|
| **CAC** | Marketing spend / new paid | < 300k |
| **LTV** | ARPU × avg lifetime months | > 900k (6 mo × 150k) |
| **LTV/CAC** | | > 3 |
| **Payback period** | CAC / (ARPU × margin) | < 4 tháng |
| **Monthly churn** | Lost subs / start subs | < 6% |

### CAC estimate launch month
- Marketing 15M / 20 new paid = **750k** — cần tối ưu xuống 300k qua organic/TikTok

---

## 7. Pricing sensitivity

| ARPU | Subs cần cho 50M MRR | Subs cho 100M MRR |
|------|----------------------|-------------------|
| 99k | 505 | 1.010 |
| 150k | 333 | 667 |
| 199k | 251 | 503 |

---

## 8. Funding need

| Scenario | Total burn 18M | External funding |
|----------|----------------|------------------|
| Bootstrap lean | ~600M | 0 (founder sweat) |
| Base | ~750M | 200–400M pre-seed optional M10 |
| Aggressive growth | ~1.2B | 500M–1B seed |

---

## 9. Revenue streams mix (M18 target)

```mermaid
pie title MRR Mix M18 (target)
    "B2C Student" : 45
    "B2C Pro/Family" : 35
    "B2B Classroom" : 15
    "Add-ons" : 5
```

---

## 10. Key financial KPIs dashboard

Track monthly:
- MRR, ARR run-rate
- New paid / Churned / Net new
- CAC by channel
- API cost per active user
- Gross margin %
- Runway (cash / monthly burn)

---

## 11. Cost optimization levers

1. **Default Ollama local** — giảm API cost cho free tier
2. **Edge TTS** — zero TTS cost
3. **Smaller LLM** (Qwen 7B) cho quiz grading
4. **Cache RAG** — frequent queries
5. **Annual plan** — 10 tháng giá, cải thiện cash flow

---

## 12. Excel / spreadsheet structure

Tạo file `Business/spreadsheet/financial-model.csv` với sheets:

1. **Assumptions** — inputs có thể chỉnh
2. **User growth** — MAU, conversion, churn
3. **Revenue** — MRR by tier
4. **OPEX** — line items
5. **P&L** — monthly + cumulative
6. **Unit economics** — CAC, LTV
7. **Scenarios** — base / optimistic / pessimistic

*(Export CSV manual khi có số thực tế từ beta.)*
