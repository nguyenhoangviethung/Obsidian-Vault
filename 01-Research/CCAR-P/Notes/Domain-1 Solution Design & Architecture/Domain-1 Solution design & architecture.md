---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-11-26
exam_weight: 17%
tags:
  - type/note
  - topic/ccar-p
  - domain-1
  - solution-design
  - architecture
---

# Domain 1: Solution Design & Architecture (17%)
*Thiết kế Giải pháp & Kiến trúc Hệ thống*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 1 (17%)** is the second-largest domain on the CCAR-P exam. It tests whether you can translate an ambiguous business request into a **defensible, minimal, testable, and business-aligned** architecture—without over-engineering with agents or ignoring hard enterprise constraints.
>
> **VI:** **Domain 1 (17%)** là domain lớn thứ 2 trong đề thi CCAR-P. Phần này kiểm tra khả năng chuyển một yêu cầu nghiệp vụ mơ hồ thành một kiến trúc **có cơ sở bảo vệ, tối giản, kiểm thử được và gắn với giá trị kinh doanh** — không "lạm dụng agent" và không bỏ qua các ràng buộc cứng của doanh nghiệp.

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Kiến trúc sư

Internalize these **5 mental models** before memorizing any individual pattern (*Nắm chắc 5 tư duy này trước khi học thuộc từng pattern rời rạc*):

1. **Treat every request as a *hypothesis*, not a spec.** *(Coi mọi yêu cầu ban đầu là giả thuyết, không phải bản đặc tả kỹ thuật)*
   - Khi stakeholder nói *"Build an AI agent for X"*, đừng vội tin "agent" là giải pháp. Luôn lùi lại làm rõ **Business Problem, Baseline (hiện tại), Target (mục tiêu), Hard Constraints (ràng buộc cứng) và Scope (phạm vi)**.
2. **Start simple; escalate complexity only when earned.** *(Bắt đầu từ đơn giản nhất; chỉ nâng độ phức tạp khi có lý do thuyết phục)*
   - Tuân thủ nghiêm bậc thang kiến trúc: **No LLM (code/rules)** $\rightarrow$ **Single Augmented LLM** $\rightarrow$ **Structured Workflow** $\rightarrow$ **Single Autonomous Agent** $\rightarrow$ **Multi-Agent System**.
   - Mỗi bậc đi lên là sự đánh đổi **predictability (độ dự đoán), latency (độ trễ), cost (chi phí), debuggability (dễ sửa lỗi)** để lấy **flexibility (độ linh hoạt)**.
3. **Assign every task to its rightful owner.** *(Giao đúng việc cho đúng chủ sở hữu)*
   - Không bao giờ ép Claude làm việc mà **Deterministic Code**, **Specialized System** (SQL DB, regex, rules engine, ML model chuyên biệt), hoặc **Human (HITL)** làm tốt hơn.
   - **Claude** sở hữu: *ambiguity (sự mơ hồ), unstructured language (ngôn ngữ phi cấu trúc), synthesis (tổng hợp), contextual judgment (đánh giá theo ngữ cảnh)* — **KHÔNG** sở hữu toán học chính xác, phân quyền RBAC hay phê duyệt không thể đảo ngược.
4. **Hard constraints veto soft preferences.** *(Ràng buộc cứng luôn phủ quyết mong muốn mềm)*
   - Luôn lọc bằng **non-negotiable constraints** trước (data residency, compliance/auditability, latency SLA, 0% sai số tính toán, trần ngân sách) rồi mới tối ưu các yếu tố mềm.
5. **Make every decision testable and falsifiable.** *(Mọi quyết định phải kiểm thử được và có thể chứng minh là trượt)*
   - Mỗi task phải có **one clear test** (*1 bài test rõ ràng*).
   - Tiêu chí thành công (**SMART**) phải **falsifiable** (*có thể fail nếu không đạt*) và đối chiếu trực tiếp với **Baseline** ở Bước 1.

---

## 2. Lesson-by-Lesson Map (1.1 – 1.6) — Bản đồ 6 Bài học

| Lesson | Topic (EN) | Nội dung trọng tâm (VI) |
| :--- | :--- | :--- |
| **1.1** | [[Lesson 1.1 - From Business Problem to Claude Solution]] | Quy trình 5 quyết định (`Problem → Tasks → Owners → Build Path → Success`), ma trận 4 Owner, tiêu chí SMART falsifiable |
| **1.2** | [[Lesson 1.2 - Designing the End-to-End Architecture]] | 4 lớp bao quanh Claude, Sync/Streaming vs. Async/Batch API, xử lý `HTTP 429` (Backoff+Jitter), Caching, Circuit Breaker & Graceful Degradation |
| **1.3** | [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]] | Bậc thang chọn kiến trúc, **5 Workflow Patterns chuẩn Anthropic** (Chaining, Routing, Parallelization, Orchestrator-Workers, Evaluator-Optimizer), điều kiện dùng Agent & Bounded Execution |
| **1.4** | [[Lesson 1.4 - Multi-Agent Systems and Orchestration]] | 4 dấu hiệu mới thật sự cần Multi-Agent (Context Bloat, Tool Overload, tách quyền, chạy song song), các mô hình Coordinator/Fan-out và 4 lỗi kinh điển |
| **1.5** | [[Lesson 1.5 - Decomposing Complex Problems]] | Phá bỏ "Mega-Prompt", tách Deterministic vs. Probabilistic, Input/Output Contract (JSON), cô lập lỗi (*Failure Domain Isolation*) và tránh chia quá vụn (*Over-Decomposition*) |
| **1.6** | [[Lesson 1.6 - Tying Solutions to Business Value]] | Dịch chỉ số kỹ thuật sang Business KPI, tính đủ **TCO (5 khoản)**, Build vs. Buy vs. Không dùng LLM, lộ trình rollout an toàn (`Offline Eval → Shadow Mode → Pilot HITL → Scale`) |

```mermaid
flowchart LR
    A["Vague Ask<br/>('Build an AI agent')"] --> B["1. PROBLEM (WHY)<br/>Now · Target · Limits · Scope"]
    B --> C["2. TASKS (WHAT)<br/>Split into units<br/>(one test each)"]
    C --> D["3. OWNERS (WHAT)<br/>Claude · Code ·<br/>Specialized System · Person"]
    D --> E["4. BUILD PATH (HOW)<br/>Apply hard constraints first"]
    E --> F["5. SUCCESS (PROOF)<br/>Falsifiable SMART metrics"]
    F -. "Metrics tie back to Step 1 baseline" .-> B
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi

When reading a CCAR-P Domain 1 scenario, immediately highlight these English trigger phrases (*Gạch chân ngay các cụm tiếng Anh này khi đọc đề*):

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Stakeholder asks to build an AI agent..."* | **Vague ask / Hypothesis trap** — Quay lại làm rõ Problem Statement (`baseline, target, constraints, scope`), chưa chọn agent vội. |
| *"Predictable / repeatable / well-defined SOP / fixed steps"* | **Workflow (Prompt Chaining / Routing)** — Quy trình cố định $\rightarrow$ **KHÔNG** dùng Autonomous Agent. |
| *"Open-ended / unknown number of steps / dynamic exploration"* | **Autonomous Agent** — Bắt buộc kèm **Bounded Execution** (`max_iterations`, budget, allow-list, HITL). |
| *"Exact / 100% deterministic / zero tolerance / regulatory / calculation / RBAC"* | **Deterministic Code / Specialized System** — Tuyệt đối không giao cho Prompt/Claude tự xử lý. |
| *"Irreversible action / high-stakes decision / legal or financial approval"* | **Human-in-the-Loop (HITL)** — Bắt buộc có cổng người duyệt trước khi thực thi. |
| *"Strict latency SLA (e.g., < 2s) / real-time interactive"* | Tránh chuỗi nối tiếp dài & multi-agent loop; dùng **Routing, Parallelization, Caching, Streaming**. |
| *"50,000 documents / overnight / non-real-time / cost-sensitive"* | Tinh chỉnh prompt trên **tập mẫu nhỏ trước**, sau đó chạy **Message Batch API**. |
| *"30+ tools / degraded tool selection / bloated context"* | **Decompose / Routing / Subagent isolation** — Thu gọn số tool (4–6 tool) và cô lập ngữ cảnh. |
| *"Improve user experience / make it smarter / high quality"* | **Unfalsifiable metric trap** — Đổi sang tiêu chí **SMART** gắn với **Baseline**. |
| *"Accuracy must remain unchanged while cutting cost"* | **Response Cache / Prompt Caching / Architecture optimization** — KHÔNG hạ cấp model hay cắt bớt context quan trọng. |

---

## 4. Common Domain 1 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Agent-First Bias** *(Cái gì cũng dùng Multi-Agent tự chủ)* | Tăng độ trễ, chi phí, khó debug cho quy trình cố định | Chọn **pattern đơn giản nhất** đạt yêu cầu (`Code → Augmented LLM → Workflow → Agent → Multi-Agent`) |
| **2** | **Treating a Solution Ask as a Spec** *(Coi lời yêu cầu là spec)* | Lao vào chọn framework/model khi chưa rõ bài toán & baseline | Quy về **Baseline + Target + Hard Constraints + Scope** trước |
| **3** | **Soft-Constraint Optimization First** *(Tối ưu giá/tốc độ làm vỡ ràng buộc cứng)* | Vi phạm Data Residency, Compliance, SLA hoặc độ chính xác | **Hard Constraints luôn phủ quyết yếu tố mềm** |
| **4** | **Prompting Away Deterministic Rules** *(Nhồi bảo mật/toán học vào System Prompt)* | LLM mang tính xác suất, vẫn có thể sai/bị prompt injection | Thực thi toán, RBAC, PII, schema validation bằng **Code/DB lớp ngoài** |
| **5** | **Unfalsifiable Success Criteria** *(Tiêu chí mơ hồ không đo được)* | Không thể chứng minh hệ thống đạt hay trượt | Viết tiêu chí **SMART falsifiable** neo trực tiếp vào **Baseline** |
| **6** | **Monolithic "Mega-Prompt"** *(Nhồi 5–6 việc vào 1 prompt)* | Loãng chú ý, không cô lập được lỗi khi chất lượng tụt | **Decompose** thành các bước có JSON contract & test độc lập |
| **7** | **Unbounded Autonomous Loops** *(Agent không giới hạn vòng lặp)* | Nguy cơ lặp vô hạn, cháy tiền token | Luôn có **`max_iterations`, trần budget, timeout và đường thoát HITL** |
| **8** | **Big-Bang Automation** *(Đẩy 100% traffic tự động ngay ngày đầu)* | Rủi ro sự cố diện rộng trên production | Đi qua **Offline Eval $\rightarrow$ Shadow Mode $\rightarrow$ Pilot HITL $\rightarrow$ Scale** |

---

## 5. Self-Check Checklist — Tự kiểm tra trước khi sang Domain 2

- [ ] Biến được 1 yêu cầu mơ hồ thành đủ **5 quyết định** (`Problem → Tasks → Owners → Build Path → Falsifiable SMART Success Criteria`).
- [ ] Giải thích rõ khi nào dùng **Workflow** thắng **Autonomous Agent** (và ngược lại) dựa trên *predictability, latency, cost, auditability*.
- [ ] Phân biệt rạch ròi nhiệm vụ của **Claude vs. Code vs. Specialized System vs. Person**.
- [ ] Đọc lướt 1 tình huống là gạch chân ngay được **Hard Constraint** để loại 2–3 đáp án nhiễu.
- [ ] Nêu được **4 lỗi kinh điển của Multi-Agent** và **5 khoản cấu thành TCO**.

---

## 6. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 1.1 - From Business Problem to Claude Solution]]
  - [[Lesson 1.2 - Designing the End-to-End Architecture]]
  - [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
  - [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
  - [[Lesson 1.5 - Decomposing Complex Problems]]
  - [[Lesson 1.6 - Tying Solutions to Business Value]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
