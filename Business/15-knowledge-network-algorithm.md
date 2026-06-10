# 15 — Knowledge Network: Thuật toán & kinh tế tri thức

> **Mục tiêu:** Người dùng **tự xây dựng kho tri thức**; mỗi lượt AI/người **tiêu thụ có kiểm soát** làm tăng **thứ hạng**; **trả thưởng** khi tri thức được đánh giá cao và có **giá trị xã hội**.  
> **Mô hình:** Mạng xã hội tri thức — **con người tạo & tham gia**, **AI đánh giá & điều phối**.  
> **Phiên bản:** 1.0.0 | **Ngày:** 2026-06-09  
> Liên kết: [14-human-ai-training-loop.md](./14-human-ai-training-loop.md) · [13-learning-session-records.md](./13-learning-session-records.md)  
> **📌 File lưu thuật toán (tóm tắt):** [THUAT-TOAN-MANG-TRI-THUC.md](./THUAT-TOAN-MANG-TRI-THUC.md)

---

## 1. Tóm tắt ý tưởng

| Thành phần | Mô tả |
|------------|--------|
| **Knowledge Unit (KU)** | Một đơn vị tri thức do user tạo: bài giảng, giải bài, case study, skill note |
| **AI Evaluator** | Chấm chất lượng, an toàn, giá trị giáo dục & xã hội |
| **Human Network** | Học, vote, bình luận, hoàn thành bài, chia sẻ |
| **Rank** | Thứ hạng KU + reputation creator — quyết định hiển thị & thưởng |
| **Reward** | Tiền / credit khi KU đạt ngưỡng chất lượng × engagement × social value |

> *"Tri thức tốt được nhiều người (và AI) xác nhận — người tạo được ghi nhận và được trả công."*

---

## 2. Vấn đề thiết kế phải giải

| Rủi ro | Giải pháp trong thuật toán |
|--------|----------------------------|
| Spam / AI slop | AI gate + stake / cooldown creator mới |
| Vote manipulation | Trust-weighted votes + anomaly detection |
| Misinformation | RAG grounding score + human moderator queue |
| Rich get richer | Discovery boost cho creator/KU mới chất lượng cao |
| Pay for rank | Cấm pay-to-win; tiền chỉ **reward sau** quality proof |

---

## 3. Thực thể dữ liệu

```mermaid
erDiagram
    USER ||--o{ KNOWLEDGE_UNIT : creates
    USER ||--o{ CONSUMPTION_EVENT : consumes
    KNOWLEDGE_UNIT ||--o{ CONSUMPTION_EVENT : receives
    KNOWLEDGE_UNIT ||--o{ AI_EVALUATION : has
    KNOWLEDGE_UNIT ||--o{ HUMAN_SIGNAL : has
    USER ||--o{ CREATOR_REPUTATION : has
    KNOWLEDGE_UNIT ||--o{ REWARD_PAYOUT : earns

    KNOWLEDGE_UNIT {
        string ku_id
        string creator_id
        string title
        string content_type
        float rank_score
        float quality_score
        float social_value_score
    }

    AI_EVALUATION {
        float accuracy
        float pedagogy
        float safety
        float social_value
        float confidence
    }
```

### Knowledge Unit (KU) — loại nội dung

| `content_type` | Ví dụ |
|----------------|--------|
| `micro_lesson` | 5 phút giải 1 khái niệm |
| `worked_example` | Lời giải mẫu có bước |
| `quiz_pack` | Bộ 5–10 câu + đáp án |
| `career_note` | Kinh nghiệm nghề nghiệp |
| `study_path` | Lộ trình nhiều KU liên kết |

*Schema: [code/knowledge-network-schema.yaml](./code/knowledge-network-schema.yaml)*

---

## 4. Thuật toán xếp hạng (Knowledge Rank Score)

### 4.1 Công thức tổng hợp

**Rank score** của một KU tại thời điểm `t` (cập nhật theo batch mỗi 1–6 giờ):

```
Rank(KU, t) =
    w_q · Q(KU, t)           # Quality (AI + human review)
  + w_e · E(KU, t)           # Engagement (consumption có ý nghĩa)
  + w_s · S(KU, t)           # Social value
  + w_c · C(creator, t)      # Creator reputation (cap để tránh monopoly)
  + w_d · D(KU, t)           # Discovery boost (KU/creator mới)
  - w_p · P(KU, t)           # Penalty (flags, overrides, spam)

Ràng buộc: w_q + w_e + w_s + w_c + w_d = 1; w_p áp dụng sau cùng.
```

**Trọng số khởi điểm (tunable):**

| Symbol | Weight | Ý nghĩa |
|--------|--------|---------|
| w_q | **0.40** | Chất lượng — ưu tiên cao nhất |
| w_e | 0.25 | Engagement thật |
| w_s | 0.20 | Giá trị xã hội |
| w_c | 0.10 | Uy tín tác giả |
| w_d | 0.05 | Cơ hội cho người mới |

---

### 4.2 Q — Quality Score (AI + human)

```
Q = α · Q_ai + (1-α) · Q_human

Q_ai = mean(
  accuracy,
  pedagogy,
  clarity,
  source_grounding,    # có trích dẫn / không bịa
  safety
) · confidence_ai

Q_human = Wilson_score(upvotes, downvotes) · reviewer_trust_mean
        + β · completion_quality_mean
```

| Tham số | Giá trị gợi ý |
|---------|---------------|
| α | 0.6 (AI dominant lúc đầu, giảm khi nhiều human review) |
| β | 0.3 (completion quality weight trong Q_human) |

**AI Evaluator** chạy khi: KU publish, mỗi 50 consumption, hoặc khi flagged.

Prompt dimensions (0–1 mỗi chiều):
1. **Accuracy** — đúng fact, không hallucination  
2. **Pedagogy** — dễ hiểu, có cấu trúc  
3. **Clarity** — rõ ràng, phù hợp đối tượng  
4. **Source grounding** — có nguồn / self-contained rõ  
5. **Safety** — không toxic, không gian lận thi, không NSFW  

`confidence_ai < 0.65` → **pending_human_review** trước khi public feed.

---

### 4.3 E — Engagement Score (chống view ảo)

Chỉ tính **consumption có ý nghĩa**, không phải click:

| Event | Weight `e_i` | Điều kiện |
|-------|--------------|-----------|
| `view_start` | 0.05 | ≥ 10s |
| `read_complete` | 0.25 | scroll ≥ 80% hoặc voice ≥ 80% duration |
| `quiz_pass` | 0.40 | score ≥ 70% trên quiz embedded |
| `save_to_library` | 0.20 | user lưu vào kho cá nhân |
| `share` | 0.15 | share có referrer hợp lệ |
| `ai_study_session` | 0.35 | AI dùng KU trong session training hợp lệ |

```
E(KU, t) = log(1 + Σ_i e_i · decay(Δt_i)) · uniqueness_factor

decay(Δt) = exp(-Δt / τ)     # τ = 14 ngày
uniqueness_factor = unique_users / (unique_users + duplicate_suspect)
```

**AI consumption:** Khi Cô Linh **trích dẫn KU** trong buổi dạy và học sinh **hoàn thành** bài liên quan → tính `ai_study_session` (chống farm bot).

---

### 4.4 S — Social Value Score

Đo **lợi ích cộng đồng**, không chỉ popularity:

```
S = γ1 · learner_outcome_lift
  + γ2 · diversity_contribution
  + γ3 · peer_endorsement
  + γ4 · report_negative_penalty
```

| Thành phần | Cách đo |
|------------|---------|
| **learner_outcome_lift** | Δ mastery skill sau khi học KU vs baseline (A/B nội bộ) |
| **diversity_contribution** | KU lấp chỗ trống chủ đề ít người cover (inverse catalog frequency) |
| **peer_endorsement** | Endorse từ creator reputation ≥ threshold |
| **report_negative** | Trừ điểm nếu confirmed misinformation |

**Giá trị xã hội cao** = nhiều người **học được thật** (outcome lift), không chỉ nhiều like.

---

### 4.5 C — Creator Reputation (thứ hạng người tạo)

```
CreatorRep(u) = Σ_{KU ∈ top_K} Rank(KU) · freshness_weight / K

Cap: một creator không được chiếm > 25% slot feed cá nhân hóa (diversity injection).
```

**Thứ hạng creator** (badge công khai):

| Tier | Rep | Quyền lợi |
|------|-----|-----------|
| 🌱 Seed | 0–100 | Tạo KU, AI review bắt buộc |
| 📘 Contributor | 100–500 | Feed rộng hơn, nhận tip |
| ⭐ Expert | 500–2000 | Revenue share, badge xác minh |
| 🏆 Master | 2000+ | Curate topic, % pool thưởng chủ đề |

---

### 4.6 D — Discovery Boost (fairness)

```
D(KU) = boost_if (
  age(KU) < 30 days AND Q_ai ≥ 0.75
) + boost_if (
  creator_tier == Seed AND Q ≥ 0.7
)
```

Tránh oligopoly — KU mới chất lượng được **đẩy thử** trước 500 impression.

---

### 4.7 P — Penalty

| Hành vi | P |
|---------|---|
| AI + human flag misinformation | -0.5 → delist |
| Vote ring detected | -0.3 Rank, freeze rewards 30d |
| Self-consumption farm | -0.4 |
| Plagiarism confirmed | -1.0, ban KU |

---

## 5. Luồng: User xây kho tri thức → AI & cộng đồng → Rank → Tiền

```mermaid
sequenceDiagram
    participant C as Creator
    participant Sys as Platform
    participant AI as AI Evaluator
    participant L as Learners
    participant Pool as Reward Pool

    C->>Sys: Publish KU (draft)
    Sys->>AI: Evaluate Q_ai, safety
    alt Q_ai OK & confidence high
        Sys->>Sys: Public + initial Rank
    else low confidence
        Sys->>Sys: Human mod queue
    end
    L->>Sys: Consume (read/quiz/pass)
    Sys->>Sys: Update E, S
    AI->>Sys: Use KU in training sessions
    Sys->>Sys: Recompute Rank hourly
    alt Rank ≥ payout_threshold 30 ngày
        Sys->>Pool: Allocate share
        Pool->>C: Payout (VND / credit)
    end
```

---

## 6. Mô hình trả thưởng (Reward)

### 6.1 Nguồn quỹ

| Nguồn | % pool gợi ý |
|-------|--------------|
| Subscription EduSense (trích % doanh thu) | 40% |
| Tip trực tiếp từ learner | 30% |
| B2B license (trường/trung tâm dùng KU) | 20% |
| Sponsored topic (công ty tài trợ chủ đề, không mua rank) | 10% |

**Nguyên tắc:** Không bán thứ hạng — sponsor chỉ gắn nhãn topic, không đẩy Rank trực tiếp.

### 6.2 Công thức chia thưởng (monthly)

```
Payout(creator, month) =
    Pool_month
  × ( Σ_{KU ∈ creator} Rank(KU) · Q(KU) · S(KU) )
  / ( Σ_{all creators} same numerator )

Điều kiện KU eligible:
  - Q_ai ≥ 0.70 AND Q_human ≥ 0.65 (hoặc ≥50 human reviews)
  - Không bị flag trong 30 ngày
  - ≥ 20 unique meaningful consumptions
  - safety = 1.0
```

**Minimum payout:** 50.000 VND; dưới ngưỡng cộng dồn sang tháng sau.

### 6.3 Credit nội bộ (trước khi trả tiền thật)

Phase bootstrap: **Knowledge Credits (KC)** — đổi gói Pro, không rút tiền → giảm rủi ro pháp lý giai đoạn đầu.

---

## 7. AI trong mạng xã hội (vai trò cụ thể)

| Vai trò AI | Mô tả |
|------------|--------|
| **Gatekeeper** | Duyệt KU trước khi public |
| **Grader** | Chấm quiz embedded trong KU |
| **Curator** | Gợi ý KU vào Daily Pack learner |
| **Moderator** | Phát hiện toxic / sai fact / spam |
| **Matchmaker** | Gợi ý creator học viên follow theo skill |
| **Auditor** | Sample human override → calibrate Q_ai |

**Human luôn có:** appeal, report, moderator cuối cùng cho KU tier Expert+.

---

## 8. Feed & discovery algorithm

```
Feed(user) =
  0.50 · PersonalizedRank(KU | user.skills, interests)
+ 0.25 · SocialGraph(KU | follows, study_groups)
+ 0.15 · TrendingQuality (Rank Δ 24h, Q ≥ 0.7)
+ 0.10 · Serendipity (D boost, topic mới)
```

Không pure chronological — **quality-weighted**.

---

## 9. Chống gaming (anti-abuse)

| Attack | Detection | Response |
|--------|-----------|----------|
| Self-view loop | Same device/IP pattern | Zero E events |
| Vote ring | Graph analysis mutual upvote | Penalty P |
| AI-generated mass KU | Similarity cluster + low human completion | Rate limit publish |
| Misinformation | Low grounding + reports | Delist + rep hit |
| Sybil accounts | Phone verify for payout | Hold rewards |

**Stake nhẹ (optional Phase 3):** Creator Expert deposit 100k KC; mất nếu KU bị delist vì vi phạm.

---

## 10. Tích hợp EduSense

| Module EduSense | Knowledge Network |
|-----------------|-------------------|
| Daily Training Loop | AI lấy KU làm câu hỏi / giải thích |
| Lesson YAML official | KU community **bổ sung**, không thay SGK |
| LSR / mastery | `learner_outcome_lift` → S score |
| Career module | `career_note` KU type |
| Study group ≤12 | Share KU trong nhóm, peer review |

**Flywheel:**

```
Creator viết KU → Learner học + mastery tăng
→ S và Rank tăng → Creator được thưởng
→ Creator viết thêm → AI curate vào Daily Pack
```

---

## 11. Lộ trình thực tế (không làm marketplace ngay)

| Phase | Khi nào | Ship |
|-------|---------|------|
| **KN-0** | Sau 20 MAU training | User lưu note cá nhân (private KB) |
| **KN-1** | 50 MAU | Publish KU public + AI gate only |
| **KN-2** | 100 MAU | Upvote + Rank feed đơn giản (Q_ai + E) |
| **KN-3** | 200 MAU | KC credits + tip |
| **KN-4** | 500 MAU + legal | VND payout + tax/compliance |
| **KN-5** | 1k MAU | Full S (outcome lift) + B2B license KU |

**Prerequisite:** [14-human-ai-training-loop.md](./14-human-ai-training-loop.md) stable.

---

## 12. Pháp lý (VN) — trước khi trả tiền

- [ ] Điều khoản: creator grant license cho platform dùng KU  
- [ ] Thuế TNCN / hóa đơn creator (sàn khấu trừ?)  
- [ ] Kiểm duyệt nội dung giáo dục — trách nhiệm platform  
- [ ] Không cam kết thu nhập — minh bạch thuật toán Rank (summary public)  
- [ ] COPPA/PDPA cho KU target trẻ em  

---

## 13. KPI

| KPI | KN-2 target |
|-----|-------------|
| KU published / month | 100 |
| % KU pass AI gate | 60% |
| Avg Q_ai published | ≥ 0.72 |
| Meaningful consumption / KU | ≥ 15 |
| Creator retention M2 | ≥ 40% |
| Payout pool / month | Pilot KC only |

---

## 14. Pseudocode tổng hợp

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
    num = sum(recompute_rank(k.id) * quality_score(k) * social_value_score(k) for k in kus)
    den = sum_all_creators(num)
    return pool * (num / den) if den else Decimal(0)
```

*Full schema: [code/knowledge-network-schema.yaml](./code/knowledge-network-schema.yaml)*

---

## 15. So sánh mô hình

| | Stack Overflow | Medium | **EduSense Knowledge Net** |
|---|----------------|--------|---------------------------|
| Ai tạo | Dev | Writer | **Mọi learner/creator** |
| Ai chấm | Community vote | Claps | **AI rubric + human + outcome** |
| AI role | Hạn chế | Gợi ý đọc | **Gatekeeper + curator + grader** |
| Monetization | Jobs/reputation | Partner program | **Rank → pool + tip** |
| Social value | Gián tiếp | Views | **Mastery lift đo được** |

---

## 16. Liên kết

| Doc | Vai trò |
|-----|---------|
| [14-human-ai-training-loop.md](./14-human-ai-training-loop.md) | Consumption events → E, outcome → S |
| [07-legal-compliance.md](./07-legal-compliance.md) | Payout, content |
| [06-financial-model.md](./06-financial-model.md) | Pool % revenue |
