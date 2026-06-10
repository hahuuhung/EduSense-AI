# 09 — Risk Matrix

## 1. Risk assessment matrix

| ID | Risk | Category | Likelihood | Impact | Score | Owner |
|----|------|----------|------------|--------|-------|-------|
| R01 | LLM hallucination dạy sai | Product | High | High | **Critical** | AI Lead |
| R02 | Live2D license violation | Legal | Medium | High | **High** | Founder |
| R03 | Low conversion free→paid | Business | High | High | **Critical** | Marketing |
| R04 | CAC quá cao (>500k) | Business | Medium | High | **High** | Marketing |
| R05 | OLV v2 rewrite breaks fork | Technical | Medium | Medium | **Medium** | Dev |
| R06 | Voice latency không đạt | Product | Medium | High | **High** | Dev |
| R07 | API cost vượt ARPU | Financial | Medium | High | **High** | Founder |
| R08 | Data breach / PDPA | Legal | Low | Critical | **High** | Dev |
| R09 | Big tech competitor | Market | Medium | High | **High** | Founder |
| R10 | Negative review viral | Reputation | Medium | Medium | **Medium** | Support |
| R11 | Content quality không đủ | Product | Medium | High | **High** | Content |
| R12 | Team burnout (small team) | Ops | High | Medium | **High** | Founder |
| R13 | Payment fraud / chargeback | Financial | Low | Low | **Low** | Ops |
| R14 | Model bias / inappropriate content | Legal | Medium | High | **High** | AI Lead |
| R15 | Dependency on single LLM provider | Technical | Medium | Medium | **Medium** | Dev |

*Score: Critical = act now; High = plan mitigation; Medium = monitor; Low = accept*

---

## 2. Mitigation plans (detailed)

### R01 — Hallucination
| Mitigation | Timeline |
|------------|----------|
| RAG bắt buộc cho factual subjects | Phase 1 |
| Prompt: "Nếu không chắc, nói không chắc" | Phase 0 |
| Golden eval 50 Q&A / subject / week | Phase 1 |
| Hiển thị nguồn trích dẫn từ RAG | Phase 2 |
| Human review badge trên lesson verified | Phase 2 |

### R02 — Live2D license
| Mitigation | Timeline |
|------------|----------|
| Remove all sample models from prod | Phase 0 |
| Budget 10–30M commission custom Live2D | Month 1 |
| Legal review contract artist | Before launch |

### R03 — Low conversion
| Mitigation | Timeline |
|------------|----------|
| Strong free tier hook (3 bài full quality) | Launch |
| Email/onboarding nudge finish lesson 1 | Launch |
| Parent dashboard as Pro upsell | Phase 2 |
| Annual discount | Month 4 |

### R06 — Latency
| Mitigation | Timeline |
|------------|----------|
| `faster_first_response: True` (existing) | Phase 0 |
| Local Ollama default for VI | Phase 0 |
| Sentence segmentation pysbd | Phase 0 |
| Measure P95 each release | Ongoing |
| GPU VPS for cloud users | Phase 2 |

### R07 — API cost
| Mitigation | Timeline |
|------------|----------|
| Free tier: local only | Launch |
| Rate limit voice minutes | Launch |
| Smaller model for quiz grade | Phase 1 |
| Cache common RAG queries | Phase 1 |

### R08 — Data breach
| Mitigation | Timeline |
|------------|----------|
| Encrypt DB at rest (Supabase) | Phase 2 |
| Minimal data collection | Phase 0 |
| Pen test before B2B | Phase 3 |
| Incident response doc | Phase 2 |

### R09 — Big tech competitor
| Mitigation | Timeline |
|------------|----------|
| Niche: VN curriculum + voice VI | Ongoing |
| Community moat | GTM |
| B2B relationships | Month 6+ |
| Speed of iteration | Ongoing |

---

## 3. Contingency triggers

| Trigger | Action |
|---------|--------|
| Conversion < 1% after M6 | Pivot B2B-only or narrow to 1 exam (IOE, IELTS) |
| Churn > 12%/month | User interview sprint; fix top 3 complaints |
| Eval accuracy < 70% | Pause marketing; fix RAG |
| Burn < 3 months runway | Cut paid ads; seek bridge funding |
| Live2D C&D letter | Replace avatar with static 2D / 3D alternative |

---

## 4. Technical debt risks

| Debt | Consequence | Paydown plan |
|------|-------------|--------------|
| Monolith OLV + teaching | Hard to scale | Extract `edusense` package Phase 2 |
| No automated E2E | Regressions | Playwright Phase 2 |
| SQLite local progress | Migration pain | Alembic PG Phase 2 |
| Fork frontend submodule | Merge conflicts | Pin submodule version; document patches |

---

## 5. Operational risks

| Risk | Mitigation |
|------|------------|
| Single founder bus factor | Document everything in `Business/` |
| Support overload | FAQ, chatbot L1, office hours |
| Content outdated (SGK đổi) | Version lessons; annual review |

---

## 6. Risk review cadence

| Meeting | Frequency | Participants |
|---------|-----------|--------------|
| Risk standup | Bi-weekly | Founder + dev |
| Legal review | Quarterly | Founder + lawyer |
| Security audit | Pre B2B launch | Dev + external optional |
| Financial runway | Monthly | Founder |

---

## 7. Issue escalation

```
Severity 1 (outage / data leak) → Fix within 4h, notify users if needed
Severity 2 (wrong lesson content) → Hotfix 24h, disable lesson
Severity 3 (minor UI bug) → Next sprint
```

---

## 8. Insurance & backup

- [ ] Daily DB backup (automated Supabase)
- [ ] Git tag every release
- [ ] Lesson content in Git + S3
- [ ] Runbook: `Business/code/RUNBOOK-INCIDENT.md` (create before launch)
