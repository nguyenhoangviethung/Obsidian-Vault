---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-01
exam_weight: 14%
tags:
  - type/note
  - topic/ccar-p
  - domain-6
  - stakeholders
  - lifecycle
---

# Domain 6: Stakeholders & Lifecycle (14%)
*Quản trị Bên liên quan & Vòng đời Giải pháp (≈ 9 câu thi)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 6 (14%, ~9 questions)** tests whether you can lead the **human, contractual, operational, and long-term lifecycle** dimensions of enterprise Claude deployments—running structured discovery with all veto holders, defending architectural trade-offs across diverse audiences, setting realistic SLAs/SLOs and closed-loop feedback pipelines, shipping durable documentation/ADRs/runbooks, and guiding systems safely through Day-2 drift, model migrations, and eventual retirement.
>
> **VI:** **Domain 6 (14%, khoảng 9 câu)** kiểm tra bản lĩnh của một **Enterprise Architect thực thụ** ngoài phần code: dẫn dắt buổi khám phá yêu cầu có cấu trúc (không bỏ sót nhóm có quyền phủ quyết như Pháp chế/Bảo mật), trình bày đánh đổi kiến trúc đúng ngôn ngữ từng nhóm lãnh đạo, thiết lập **SLI/SLO/SLA** phù hợp bản chất xác suất của LLM, xây vòng phản hồi nuôi **Golden Dataset**, viết tài liệu vận hành (**ADR, Runbook, Deployment Guide**) và điều phối toàn bộ **vòng đời Day-2** (nâng cấp model, xử lý drift, mở rộng và khai tử an toàn).

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Domain 6

1. **Discovery before design — invite veto holders on Day 1.** *(Khám phá trước khi thiết kế — mời đủ người có quyền phủ quyết ngay từ ngày đầu)*
   - Dự án AI doanh nghiệp hiếm khi chết vì thiếu công nghệ; chúng chết ở phút 89 vì bỏ quên **InfoSec, Legal/Compliance, Data Owners, hoặc IT Ops/SRE** trong giai đoạn Discovery. Luôn dùng **RACI**, bóng sát quy trình thực (*workflow shadowing*), đo **Baseline** và chốt rõ **Out-of-Scope (Non-Goals)**.
2. **Tailor the trade-off narrative; never hide probabilistic limits.** *(Nói đúng ngôn ngữ từng đối tượng; không bao giờ che giấu giới hạn xác suất)*
   - CFO quan tâm **TCO/ROI/Time-to-Value**; Pháp chế quan tâm **blast radius & auditability**; SRE quan tâm **P95 latency & fallback**. Luôn trình bày **2–3 phương án** kèm ma trận đánh đổi minh bạch và xây dựng **niềm tin hiệu chuẩn (calibrated trust)** thay vì hứa hẹn "chính xác 100%".
3. **Contract on operational reliability; govern AI quality with SLOs & feedback loops.** *(Ký SLA cho độ tin cậy vận hành; quản trị chất lượng AI bằng SLO & vòng phản hồi)*
   - **SLA** phải nới lỏng hơn **SLO** nội bộ (có vùng đệm) và tính tới phụ thuộc API thượng nguồn. Tuyệt đối **không ký SLA hứa 100% không ảo giác**. Gắn phản hồi người dùng có phân loại lỗi trực tiếp vào **Golden Dataset** để cải thiện có kiểm chứng.
4. **Documentation is an operational control, not a post-launch chore.** *(Tài liệu là công cụ kiểm soát vận hành, không phải việc làm cho có sau khi ra mắt)*
   - **ADR** ghi lại *tại sao* ta chọn phương án đó (chống mất trí nhớ tổ chức); **Deployment Guide & ORR** đảm bảo bàn giao sạch cho SRE; **Runbook** giúp trực sự cố lúc 3 giờ sáng xử lý ngay `HTTP 429/529`, đột biến chi phí, hay rò rỉ dữ liệu bằng kill switch & rollback.
5. **Day-2 lifecycle is where enterprise AI succeeds or rots.** *(Vòng đời Day-2 mới quyết định hệ thống sống khỏe hay lụi tàn)*
   - Không bao giờ âm thầm đổi phiên bản model trên production khi nhà cung cấp báo deprecation; luôn **pin model ID**, chạy lại toàn bộ **Golden Dataset + Safety Eval**, phát hiện sớm **Data/Input/Behavioral/Value Drift**, mở rộng có kiểm soát và **khai tử (sunset)** dứt khoát khi TCO không còn hợp lý.

---

## 2. Lesson-by-Lesson Map (6.1 – 6.5) — Bản đồ 5 Bài học

| Lesson  | Topic (EN)                                               | Nội dung trọng tâm (VI)                                                                                                                                                               |
| :------ | :------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **6.1** | [[Lesson 6.1 - Structured Discovery and Requirements]]   | Bản đồ Stakeholder & RACI (nhóm có quyền phủ quyết), Discovery có cấu trúc (As-Is shadowing, FR vs. NFR), hóa giải yêu cầu xung đột, chốt Out-of-Scope & Sign-off                     |
| **6.2** | [[Lesson 6.2 - Presenting Decisions and Trade-Offs]]     | Giao tiếp theo 4 nhóm đối tượng (Exec/Legal/Eng/Users), Ma trận đánh đổi 2–3 phương án, giải thích bản chất xác suất & Calibrated Trust, xử lý phản biện bằng bằng chứng              |
| **6.3** | [[Lesson 6.3 - Feedback Loops, Expectations and SLAs]]   | Phân biệt **SLI → SLO → SLA & Error Budget**, bẫy SLA cho AI (không hứa 100% accuracy, tính upstream dependency), vòng phản hồi khép kín nuôi Golden Dataset, chống Automation Bias   |
| **6.4** | [[Lesson 6.4 - Architecture Docs and Deployment Guides]] | **ADR** (Context → Decision → Alternatives → Consequences), sơ đồ Trust Boundary, **Deployment Guide** (pin model ID, secrets, rollback), **Incident Runbook** & **ORR** bàn giao SRE |
| **6.5** | [[Lesson 6.5 - Guiding the Solution Lifecycle]]          | Quản trị nâng cấp & **Model Deprecation** (eval lại trước khi chuyển), 4 loại **Drift**, mở rộng đa phòng ban an toàn, và quy trình **Graceful Sunsetting / Decommissioning**         |

```mermaid
flowchart TD
    L1["6.1 Structured Discovery & Requirements<br/>Stakeholder Map · RACI · Baseline · FR/NFR · Out-of-Scope"] --> L2["6.2 Presenting Decisions & Trade-Offs<br/>Audience Framing · Options Matrix · Calibrated Trust"]
    L2 --> L3["6.3 Feedback Loops, Expectations & SLAs<br/>SLI/SLO/SLA · Error Budget · Closed-Loop Golden Set"]
    L3 --> L4["6.4 Architecture Docs & Deployment Guides<br/>ADRs · Trust Boundaries · Pinned Releases · Runbooks · ORR"]
    L4 --> L5["6.5 Guiding the Solution Lifecycle<br/>Drift Detection · Safe Model Migration · Expansion · Sunsetting"]
    L5 -. "New requirements, drift, or next-phase scope" .-> L1
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 6

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Legal / Security blocked the launch two days before go-live"* | **Missing Veto Holders in Discovery (6.1)** — Thiếu stakeholder mapping/RACI ngay từ đầu; phải đưa Legal/InfoSec vào từ Discovery. |
| *"Stakeholders keep adding features mid-build / vague success criteria"* | **Scope Creep & Missing Non-Goals (6.1)** — Cần chốt tài liệu yêu cầu có **Explicit Out-of-Scope**, baseline và tiêu chí nghiệm thu được ký duyệt. |
| *"CFO wants lowest cost, Legal wants zero risk, Ops wants < 2s latency"* | **Multi-Audience Trade-Off Matrix (6.2)** — Trình bày 2–3 phương án kèm số liệu định lượng theo từng góc nhìn + khuyến nghị cân bằng rõ ràng. |
| *"Executive demands a 100% accuracy guarantee before approving budget"* | **Probabilistic Reality & Calibrated Trust (6.2 / 6.3)** — KHÔNG hứa 100% từ LLM; đề xuất kiểm soát rủi ro bằng code tất định + HITL phân tầng + ngưỡng đo thực nghiệm. |
| *"Draft a customer SLA for a Claude-powered SaaS feature"* | **Operational SLA > Quality SLO Buffer (6.3)** — SLA phải nới hơn SLO nội bộ, có phương án fallback cho lỗi API thượng nguồn, không gắn phạt vào 100% độ chính xác ngữ nghĩa. |
| *"Users click thumbs-down, but engineers don't know what to fix"* | **Broken Feedback Loop (6.3)** — Kết hợp tín hiệu ẩn (edit rate, escalation) + taxonomy lý do lỗi có cấu trúc → đẩy ca lỗi vào **Golden Dataset** trước khi sửa prompt. |
| *"New engineers ask why we chose Workflow over Agent 9 months ago"* | **Missing ADRs (6.4)** — Ghi nhận **Architecture Decision Records** có version trên Git (Context, Decision, Rejected Alternatives, Revisit Triggers). |
| *"SRE team refuses to take on-call ownership of the Claude service"* | **Missing ORR & AI Incident Runbooks (6.4)** — Cần Deployment Guide (pinned model IDs), Runbook xử lý `429/529`, đột biến chi phí, kill switch & quy trình rollback rõ ràng. |
| *"Anthropic announces deprecation of your pinned Claude model in 90 days"* | **Controlled Model Migration (6.5)** — Chạy lại toàn bộ **Golden Dataset + Safety Eval** trên model mới, kiểm tra lệch hành vi/format, hiệu chỉnh prompt rồi mới Shadow → Canary. |
| *"Accuracy slowly dropped over 6 months with zero code changes"* | **Data / Input Drift (6.5)** — Kiểm tra tài liệu RAG lỗi thời hoặc phân bố câu hỏi người dùng đã đổi; cập nhật Golden Dataset & pipeline làm mới dữ liệu. |
| *"Legacy AI tool has negative ROI and 5% adoption after 12 months"* | **Intentional Sunsetting / Decommissioning (6.5)** — Thông báo chuyển đổi, lưu trữ audit log đúng hạn pháp lý, thu hồi API key/IAM và xóa sạch kho vector/PII. |

---

## 4. Common Domain 6 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Building a PoC first, inviting Legal/InfoSec before prod** *(Làm xong rồi mới xin duyệt Pháp chế/Bảo mật)* | Vi phạm ràng buộc cứng (residency, PII, audit) → phải đập đi xây lại ở phút chót | Mời đủ **veto holders** ngay vòng Discovery (RACI) để khóa Hard Constraints sớm |
| **2** | **Presenting only one "perfect" architecture to executives** *(Chỉ đưa 1 phương án, giấu nhược điểm)* | Lãnh đạo mất niềm tin khi sự cố đầu tiên xảy ra; không thấy cơ sở đánh đổi | Trình bày **2–3 phương án** (gồm cả baseline/buy), nêu rõ trade-offs & residual risk |
| **3** | **Setting external SLA equal to internal SLO (or promising 100% LLM accuracy)** | Không còn vùng đệm (error budget); chỉ 1 sự cố nhỏ từ upstream API là vi phạm hợp đồng | **SLA bảo thủ hơn SLO**; cam kết tính khả dụng/fallback/latency, không cam kết 0% ảo giác |
| **4** | **Prompt-tweaking directly from a handful of noisy thumbs-down clicks** *(Sửa prompt cảm tính theo vài phản hồi lẻ)* | Gây hồi quy (regression) ở các ca đang chạy đúng; không phân biệt được lỗi RAG hay lỗi prompt | Phân loại lỗi (taxonomy) → thêm vào **Golden Dataset** → xác định root cause → chạy eval hồi quy |
| **5** | **Using floating "latest" model aliases in production** *(Để model tự nhảy bản mới)* | Bản mới đổi format/tone/tool-calling âm thầm làm vỡ downstream parser & eval | Luôn **pin exact model version ID**; nâng cấp qua quy trình eval + Shadow/Canary có kiểm soát |
| **6** | **Treating Confluence slides as sufficient SRE handoff** *(Chỉ gửi slide kiến trúc khi bàn giao vận hành)* | Đội trực 3 giờ sáng không có bước xử lý `429/529`, kill switch, hay lệnh rollback | Bàn giao qua **ORR** gồm Docs-as-Code: **ADR + Trust Boundary + Deployment Guide + AI Runbook** |
| **7** | **Leaving deprecated AI tools running or deleting logs abruptly** *(Bỏ mặc hoặc xóa sạch cả log kiểm toán khi tắt hệ thống)* | Rò rỉ credential/PII từ hệ thống "zombie" hoặc vi phạm quy định lưu trữ hồ sơ pháp lý | Thực thi **Sunsetting Checklist**: thông báo, lưu trữ audit log theo luật, thu hồi IAM/key, hủy vector index |

---

## 5. Self-Check Checklist — Tự kiểm tra trước khi sang Domain 7

- [ ] Liệt kê đủ các **veto holders** cần có mặt trong vòng Discovery và phân biệt rạch ròi **FR vs. NFR vs. Explicit Non-Goals**.
- [ ] Biết cách "dịch" cùng một quyết định kiến trúc sang 4 ngôn ngữ: **Executive/CFO, Legal/InfoSec, Engineering/SRE, End Users**.
- [ ] Giải thích chính xác mối quan hệ **SLI → SLO → SLA → Error Budget** và tại sao không bao giờ ký SLA 100% accuracy cho LLM.
- [ ] Vẽ được quy trình khép kín biến tín hiệu người dùng thật (implicit + explicit) thành bài test mới trong **Golden Dataset**.
- [ ] Phân biệt mục đích của **ADR vs. Deployment Guide vs. Incident Runbook vs. ORR**.
- [ ] Trình bày đủ các bước **Model Deprecation Migration**, 4 loại **Drift** và quy trình **Graceful Sunsetting**.

---

## 6. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 6.1 - Structured Discovery and Requirements]]
  - [[Lesson 6.2 - Presenting Decisions and Trade-Offs]]
  - [[Lesson 6.3 - Feedback Loops, Expectations and SLAs]]
  - [[Lesson 6.4 - Architecture Docs and Deployment Guides]]
  - [[Lesson 6.5 - Guiding the Solution Lifecycle]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
