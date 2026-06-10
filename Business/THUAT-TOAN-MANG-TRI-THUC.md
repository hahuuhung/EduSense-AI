# Thuật toán Mạng Tri thức EduSense

> **File lưu chính** — Knowledge Rank, AI đánh giá, thưởng creator  
> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> **Dự án:** EduSense AI / Open-LLM-VTuber  
> **Schema:** [code/knowledge-network-schema.yaml](./code/knowledge-network-schema.yaml)  
> **Bản mở rộng:** [15-knowledge-network-algorithm.md](./15-knowledge-network-algorithm.md)

---

## Mục tiêu

Người dùng **tự xây kho tri thức (Knowledge Unit — KU)**. **AI và con người** tiêu thụ có kiểm soát → **thứ hạng (Rank) tăng** → **trả thưởng** khi tri thức chất lượng cao và có **giá trị xã hội**.

**Mô hình:** Mạng xã hội — human tạo & tham gia, **AI đánh giá & điều phối**.

---

## 1. Công thức Rank ( lõi thuật toán )

Cập nhật mỗi **1–6 giờ** (batch):

```
Rank(KU, t) =
    0.40 · Q(KU, t)     # Chất lượng (AI + người)
  + 0.25 · E(KU, t)     # Engagement thật
  + 0.20 · S(KU, t)     # Giá trị xã hội
  + 0.10 · C(creator)   # Uy tín tác giả
  + 0.05 · D(KU, t)     # Discovery (cơ hội người mới)
  − P(KU, t)            # Phạt (spam, sai fact, farm)

Rank ∈ [0, 1]   (chuẩn hóa sau khi trừ penalty)
```

| Ký hiệu | Trọng số | Ý nghĩa |
|---------|----------|---------|
| **Q** | 40% | Chất lượng nội dung |
| **E** | 25% | Người/AI học thật |
| **S** | 20% | Lợi ích cộng đồng |
| **C** | 10% | Reputation creator |
| **D** | 5% | Boost KU/creator mới |
| **P** | trừ | Gian lận, vi phạm |

---

## 2. Q — Quality Score (AI + human)

```
Q = α · Q_ai + (1 − α) · Q_human

α = 0.6   (giảm dần khi có nhiều human review)

Q_ai = mean(accuracy, pedagogy, clarity, source_grounding, safety) × confidence_ai

Q_human = Wilson_score(upvotes, downvotes) × reviewer_trust
        + 0.3 × completion_quality_mean
```

### AI chấm 5 chiều (0–1)

| Chiều | Mô tả |
|-------|--------|
| accuracy | Đúng fact, không bịa |
| pedagogy | Có cấu trúc, dễ học |
| clarity | Rõ ràng, đúng đối tượng |
| source_grounding | Có nguồn / tự chứa logic |
| safety | An toàn, không toxic/NSFW/gian lận thi |

**Luật publish:** `confidence_ai ≥ 0.65` → public; ngược lại → **pending_human_review**.

**AI chạy lại khi:** publish, mỗi 50 lượt tiêu thụ, hoặc bị report.

---

## 3. E — Engagement Score (chống view ảo)

Chỉ tính hành vi **có ý nghĩa**:

| Event | Trọng số | Điều kiện |
|-------|----------|-----------|
| view_start | 0.05 | ≥ 10 giây |
| read_complete | 0.25 | scroll ≥ 80% hoặc nghe voice ≥ 80% |
| quiz_pass | 0.40 | điểm quiz ≥ 70% |
| save_to_library | 0.20 | lưu vào kho cá nhân |
| share | 0.15 | share hợp lệ |
| ai_study_session | 0.35 | AI dùng KU dạy + học sinh hoàn thành bài |

```
E = log(1 + Σ e_i · exp(−Δt_i / τ)) × uniqueness_factor

τ = 14 ngày
uniqueness_factor = unique_users / (unique_users + duplicate_suspect)
```

**AI vào xem / dùng KU:** event `ai_study_session` chỉ tính khi session training **hợp lệ** (học sinh hoàn thành quiz/bài liên quan).

---

## 4. S — Social Value Score

```
S = γ1 · learner_outcome_lift      # mastery tăng sau học KU
  + γ2 · diversity_contribution    # chủ đề thiếu người viết
  + γ3 · peer_endorsement          # expert endorse
  − γ4 · report_penalty            # báo cáo sai fact xác nhận
```

**Giá trị xã hội cao** = nhiều người **học được thật**, không chỉ nhiều like.

---

## 5. C — Creator Reputation

```
CreatorRep(u) = Σ Rank(KU_top_K) · freshness_weight / K
```

| Tier | Rep | Quyền |
|------|-----|--------|
| Seed | 0–100 | Tạo KU, AI duyệt bắt buộc |
| Contributor | 100–500 | Tip, feed rộng |
| Expert | 500–2000 | Revenue share |
| Master | 2000+ | Curate chủ đề |

**Cap feed:** 1 creator ≤ **25%** slot feed cá nhân (tránh monopoly).

---

## 6. D — Discovery Boost

```
D = +boost nếu (KU < 30 ngày AND Q_ai ≥ 0.75)
  + +boost nếu (creator tier Seed AND Q ≥ 0.7)
```

KU mới chất lượng được thử **500 impression** trước khi quyết định Rank ổn định.

---

## 7. P — Penalty

| Vi phạm | P |
|---------|---|
| Misinformation (AI + human confirm) | −0.5 → delist |
| Vote ring | −0.3, freeze reward 30 ngày |
| Self-consumption farm | −0.4 |
| Plagiarism | −1.0, ban KU |

---

## 8. Công thức trả thưởng (monthly)

```
Payout(creator, tháng) =
    Pool_tháng
  × Σ(Rank · Q · S) của KU eligible của creator
  / Σ(Rank · Q · S) toàn platform
```

### KU eligible (được tính tiền)

- `Q_ai ≥ 0.70` và (`Q_human ≥ 0.65` hoặc ≥ 50 reviews)
- `safety = 1.0`
- ≥ **20** unique meaningful consumptions
- Không flag trong 30 ngày

**Minimum payout:** 50.000 VND (dưới ngưỡng cộng dồn tháng sau).

### Nguồn quỹ Pool

| Nguồn | % |
|-------|---|
| Subscription EduSense | 40% |
| Tip learner | 30% |
| B2B license KU | 20% |
| Sponsored topic (không mua rank) | 10% |

**Bootstrap:** trả **Knowledge Credits (KC)** trước; **VND** sau 500 MAU + legal.

**Nguyên tắc:** **Không pay-to-win** — không bán Rank.

---

## 9. Feed algorithm

```
Feed(user) =
  0.50 · PersonalizedRank(KU | skills, interests)
+ 0.25 · SocialGraph(follows, study_groups)
+ 0.15 · TrendingQuality(ΔRank 24h, Q ≥ 0.7)
+ 0.10 · Serendipity(D boost)
```

---

## 10. Vai trò AI trong mạng

| Vai trò | Nhiệm vụ |
|---------|----------|
| Gatekeeper | Duyệt KU trước public |
| Grader | Chấm quiz trong KU |
| Curator | Đưa KU vào Daily Pack |
| Moderator | Phát hiện spam / sai fact |
| Matchmaker | Gợi ý creator / KU |
| Auditor | Calibrate AI từ human override |

Human: report, appeal, mod cuối cho tier Expert+.

---

## 11. Pseudocode (Python)

```python
def recompute_rank(ku_id: str, now: datetime) -> float:
    ku = load_ku(ku_id)
    q = quality_score(ku, alpha=0.6)
    e = engagement_score(ku, tau_days=14)
    s = social_value_score(ku)
    c = creator_reputation(ku.creator_id, cap_contribution=0.25)
    d = discovery_boost(ku)
    p = penalty_score(ku)
    raw = 0.40 * q + 0.25 * e + 0.20 * s + 0.10 * c + 0.05 * d
    return max(0.0, raw - p)


def monthly_payout(creator_id: str, pool: Decimal) -> Decimal:
    kus = eligible_kus(creator_id, min_q=0.70, min_consumptions=20)
    num = sum(
        recompute_rank(k.id) * quality_score(k) * social_value_score(k)
        for k in kus
    )
    den = sum_all_creators(num)
    return pool * (num / den) if den else Decimal(0)
```

---

## 12. Luồng vận hành

```
Creator publish KU
    → AI evaluate (Q_ai, safety)
    → Public hoặc human queue
    → Learner / AI consume (events E)
    → Cập nhật S (mastery lift)
    → Recompute Rank (hourly)
    → Eligible → Payout cuối tháng
```

---

## 13. Chống gaming

| Tấn công | Phản ứng |
|----------|----------|
| Tự view | Zero E |
| Vote ring | Graph detect → P |
| Mass AI slop | Similarity cluster → rate limit |
| Sybil | Verify phone trước payout |

---

## 14. Lộ trình triển khai

| Phase | MAU | Ship |
|-------|-----|------|
| KN-0 | 20 | Kho tri thức cá nhân |
| KN-1 | 50 | Publish + AI gate |
| KN-2 | 100 | Upvote + Rank |
| KN-3 | 200 | KC + tip |
| KN-4 | 500 | VND payout |

**Điều kiện trước:** Daily Training Loop ổn định ([14-human-ai-training-loop.md](./14-human-ai-training-loop.md)).

---

## 15. Tham số mặc định (config)

```yaml
ranking_config:
  weights: { w_q: 0.40, w_e: 0.25, w_s: 0.20, w_c: 0.10, w_d: 0.05 }
  quality:
    alpha_ai_vs_human: 0.6
    min_confidence_publish: 0.65
  engagement:
    decay_tau_days: 14
  payout:
    min_q: 0.70
    min_unique_consumptions: 20
    min_payout_vnd: 50000
    creator_feed_cap: 0.25
```

---

*Tài liệu này là bản lưu thuật toán chính thức trong thư mục `Business/`.*
