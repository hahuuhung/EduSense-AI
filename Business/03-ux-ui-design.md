# 03 — UX/UI Design Specification

## 1. Design principles

| Principle | Mô tả | Áp dụng |
|-----------|--------|---------|
| **Focus on learning** | UI không cạnh tranh attention với avatar | Avatar góc phải, nội dung học trung tâm |
| **Voice-first** | Mic luôn accessible | FAB mic, push-to-talk, VAD auto |
| **Progress visible** | Học sinh thấy tiến bộ | Progress bar, streak, điểm quiz |
| **Safe & calm** | Màu dịu, không gamification quá mức | Palette xanh/teal, tránh neon |
| **Accessible** | WCAG 2.1 AA | Contrast, keyboard, caption TTS text |

---

## 2. Design system (draft)

### 2.1 Color palette

| Token | Hex | Usage |
|-------|-----|--------|
| `primary-500` | `#2563EB` | CTA, link, active lesson |
| `primary-100` | `#DBEAFE` | Background highlight |
| `success-500` | `#10B981` | Quiz đúng, hoàn thành bài |
| `warning-500` | `#F59E0B` | Gợi ý, cần ôn lại |
| `error-500` | `#EF4444` | Sai, lỗi (dùng nhẹ) |
| `neutral-900` | `#111827` | Text chính |
| `neutral-100` | `#F3F4F6` | Background app |
| `surface-card` | `#FFFFFF` | Card bài học |

### 2.2 Typography

| Role | Font | Size |
|------|------|------|
| Heading H1 | Inter / Be Vietnam Pro | 28px / 700 |
| Heading H2 | Inter / Be Vietnam Pro | 22px / 600 |
| Body | Inter / Be Vietnam Pro | 16px / 400 |
| Caption | Inter | 14px / 400 |
| Code | JetBrains Mono | 14px |

### 2.3 Spacing & radius
- Base unit: 4px
- Card radius: 12px
- Button radius: 8px
- Avatar container: 16px radius

---

## 3. Information architecture

```mermaid
flowchart TB
    Home[Trang chủ / Dashboard]
    Home --> Catalog[Danh mục môn học]
    Home --> Continue[Tiếp tục học]
    Home --> Profile[Hồ sơ & Tiến độ]
    Catalog --> Subject[Chi tiết môn]
    Subject --> Lesson[Chi tiết bài]
    Lesson --> Classroom[Phòng học Voice]
    Classroom --> Quiz[Quiz inline]
    Classroom --> Vision[Chia sẻ màn hình]
    Profile --> Parent[Dashboard phụ huynh - Pro]
    Profile --> Settings[Cài đặt]
```

---

## 4. Màn hình chính (Wireframe mô tả)

### 4.1 Dashboard (Home)

```
┌─────────────────────────────────────────────────────────────┐
│  [Logo EduSense]     🔥 Streak 5    [Avatar user ▼]         │
├─────────────────────────────────────────────────────────────┤
│  Xin chào, Minh! 👋                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ▶ TIẾP TỤC: Phân số - Bài 3          ████░░ 60%    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  MÔN HỌC CỦA BẠN                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │ 📐 Toán 8│ │ 🇬🇧 Anh 8 │ │ 🐍 Python│                    │
│  │ 12 bài   │ │ 8 bài    │ │ 5 bài    │                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
│                                                              │
│  GỢI Ý HÔM NAY: Ôn phương trình bậc 1 (15 phút)            │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Lesson detail

```
┌─────────────────────────────────────────────────────────────┐
│  ← Toán 8    Bài 5: Phương trình bậc nhất một ẩn           │
├─────────────────────────────────────────────────────────────┤
│  Mục tiêu: • Giải pt bậc 1  • Vẽ đồ thị                     │
│  Thời lượng: ~25 phút    Độ khó: ★★☆                        │
│                                                              │
│  [ 🎙 Bắt đầu học với Cô Linh ]    [ 📖 Xem tóm tắt ]      │
│                                                              │
│  Tiến độ bài: ●●●○○ (3/5 bước)                              │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 Classroom (core — fork OLV UI)

```
┌──────────────────────────────────────────────────────────────┐
│ Bài 5 • Bước 3/5: Luyện tập          [ ⏸ ] [ ⚙ ] [ ✕ ]    │
├────────────────────────────┬─────────────────────────────────┤
│                            │                                 │
│   LEARNING PANEL (60%)     │   AVATAR PANEL (40%)            │
│                            │                                 │
│   [Transcript chat]        │   ┌─────────────────┐          │
│   Cô Linh: Em thử giải...  │   │   Live2D        │          │
│   Bạn: ạ em chưa hiểu...   │   │   Teacher       │          │
│                            │   └─────────────────┘          │
│   ┌─────────────────────┐  │   🔊 Đang nói...                │
│   │ Whiteboard (future) │  │                                 │
│   │  x + 2 = 5          │  │   [ 😊 ] [ 🤔 ] expressions    │
│   └─────────────────────┘  │                                 │
│                            │                                 │
│   [Quiz card popup]        │                                 │
├────────────────────────────┴─────────────────────────────────┤
│  [🎤 Giữ để nói]  [📷 Màn hình]  [⌨ Chat]  [💡 Gợi ý]       │
└──────────────────────────────────────────────────────────────┘
```

### 4.4 Quiz inline modal

```
┌─────────────────────────────────────┐
│  Câu hỏi 2/5                    ✕  │
│  Giải phương trình: 2x - 6 = 0     │
│                                     │
│  ○ x = 2    ○ x = 3                │
│  ○ x = -3   ○ x = 6                │
│                                     │
│  [ Kiểm tra ]     hoặc nói đáp án 🎤│
└─────────────────────────────────────┘
```

### 4.5 Parent dashboard (Pro/Family)

```
┌─────────────────────────────────────────────────────────────┐
│  Tiến độ con: Nguyễn Minh                                    │
│  Tuần này: 4 buổi • 2.5 giờ • Toán +8% điểm quiz           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Biểu đồ điểm quiz theo tuần (line chart)            │   │
│  └─────────────────────────────────────────────────────┘   │
│  Điểm yếu: Phân số, đổi đơn vị                             │
│  [ Xuất PDF báo cáo ]                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. User flows

### Flow A: First-time user

```mermaid
sequenceDiagram
    participant U as User
    participant App as Web App
    participant OLV as OLV Backend

    U->>App: Mở landing → Sign up
    App->>U: Onboarding: tuổi, mục tiêu, trình độ
    U->>App: Chọn môn Toán 8
    App->>OLV: Load ai_teacher character
    U->>App: Bắt đầu bài 1
    App->>OLV: WebSocket voice session
    OLV->>U: Cô Linh chào + placement mini-quiz
    U->>App: Hoàn thành → lưu progress
```

### Flow B: Vision — sửa bài

```mermaid
sequenceDiagram
    participant U as Student
    participant FE as Frontend
    participant BE as Backend
    participant LLM as Vision LLM

    U->>FE: Share screen / upload ảnh bài
    FE->>BE: images[] + context lesson
    BE->>LLM: Multimodal prompt + pedagogy rules
    LLM->>BE: Feedback từng bước
    BE->>FE: TTS stream + transcript
    FE->>U: Avatar nói + highlight lỗi (future)
```

---

## 6. Component library (React — fork frontend)

| Component | Mô tả | Priority |
|-----------|--------|----------|
| `LessonCard` | Card môn/bài trên dashboard | P0 |
| `ProgressRing` | % hoàn thành bài | P0 |
| `ClassroomLayout` | Split panel chat + avatar | P0 |
| `VoiceControlBar` | Mic, screen share, hint | P0 |
| `QuizModal` | MCQ + voice answer | P1 |
| `TranscriptPanel` | Chat với filter role | P0 |
| `StreakBadge` | Gamification nhẹ | P2 |
| `ParentReportChart` | Recharts line/bar | P2 |
| `WhiteboardCanvas` | Fabric.js / Excalidraw embed | P3 |

---

## 7. Responsive breakpoints

| Breakpoint | Layout |
|------------|--------|
| Desktop ≥1280px | Classroom 60/40 split |
| Tablet 768–1279px | Avatar floating bottom-right |
| Mobile <768px | Avatar mini; ưu tiên voice + transcript (Phase 2+) |

*MVP ưu tiên Desktop + Web (microphone + screen share cần HTTPS).*

---

## 8. Microcopy & tone (tiếng Việt)

| Context | Ví dụ |
|---------|--------|
| Welcome | "Chào em! Hôm nay mình học gì nhé?" |
| Encouragement | "Gần đúng rồi! Thử xem bước này..." |
| Quiz correct | "Chính xác! Em nắm vững phần này." |
| Quiz wrong | "Chưa đúng — không sao, mình cùng xem lại." |
| Error | "Kết nối gián đoạn. Thử bật mic lại nhé." |

---

## 9. Accessibility checklist

- [ ] Transcript luôn hiển thị khi AI nói (caption)
- [ ] Keyboard: Space = push-to-talk
- [ ] Focus trap trong Quiz modal
- [ ] Alt text avatar / icons
- [ ] Giảm animation Live2D (prefers-reduced-motion)
- [ ] Font scale 100%–125%

---

## 10. Design deliverables checklist

| Deliverable | Tool | Owner | Due |
|-------------|------|-------|-----|
| Figma design system | Figma | Designer | Week 2 |
| Classroom hi-fi mockup | Figma | Designer | Week 3 |
| Interactive prototype | Figma | Designer | Week 4 |
| Icon set (subjects) | Figma / SVG | Designer | Week 3 |
| Marketing landing | Figma → Web | Founder | Week 2 |

---

## 11. Brand assets (working)

| Asset | Spec |
|-------|------|
| Logo | Wordmark + icon owl/book |
| App icon | 512×512, rounded |
| OG image | 1200×630 demo classroom |
| Avatar teacher | Live2D custom — giáo viên nữ/trung tính, chuyên nghiệp |

*Không dùng Live2D sample models (shizuku, mao_pro) cho sản phẩm thương mại.*

### 11.1 Minh họa UI (AI mockups)

Bộ hình minh họa theo wireframe §4 — xem thư mục **[design/](./design/)**:

| Mockup | File |
|--------|------|
| Dashboard học sinh | `design/edusense-dashboard.png` |
| Chi tiết bài học | `design/edusense-lesson-detail.png` |
| Phòng học Voice | `design/edusense-classroom.png` |
| Quiz modal | `design/edusense-quiz-modal.png` |
| Dashboard phụ huynh | `design/edusense-parent-dashboard.png` |
| Career Hub | `design/edusense-career-hub.png` |
| Nhóm học chat ≤12 | `design/edusense-study-group.png` |
| Hero marketing | `design/edusense-hero-banner.png` |
| App icon | `design/edusense-app-icon.png` |

*Catalog đầy đủ: [design/README.md](./design/README.md)*
