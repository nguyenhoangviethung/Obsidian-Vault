---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-1 Solution design & architecture]]"
created: 2026-11-26
tags:
  - type/note
  - topic/ccar-p
  - domain-1
  - lesson-1-1
---

# Lesson 1.1: From Business Problem to Claude Solution
*Từ Bài toán Nghiệp vụ đến Giải pháp Claude*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Write a **problem statement** with **baseline, target, constraints, and scope**. *(Viết bài toán đầy đủ: hiện tại, mục tiêu, ràng buộc và phạm vi)*
> 2. Split a "solution" into **tasks** and decide who owns each: **Claude, code, a specialized system, or a person**. *(Tách giải pháp thành từng task và giao đúng 1 trong 4 chủ sở hữu)*
> 3. Pick a **build path** by applying **hard constraints first**. *(Chọn hướng xây dựng bằng cách áp dụng ràng buộc cứng trước)*
> 4. Write **success criteria that can actually fail**. *(Viết tiêu chí thành công có thể kiểm chứng là đạt hay trượt)*

---

## 1. The Core Method: 5 Decisions in Strict Order — Quy trình 5 Quyết định Tuần tự

**EN:** Never treat a stakeholder's request (e.g., *"Build an AI agent"*) as a technical spec. Treat it as a **hypothesis**, then walk through **5 sequential decisions**—each decision narrows the next.

**VI:** Đừng bao giờ coi yêu cầu từ sếp/khách hàng (VD: *"Làm con AI agent"*) là bản đặc tả kỹ thuật. Hãy coi nó là một **giả thuyết**, rồi đi qua **đúng 5 bước theo thứ tự** — mỗi bước thu hẹp phạm vi cho bước kế tiếp:

| Step | Stage (Giai đoạn) | Core Question (Câu hỏi cốt lõi) | Key Elements (Thành phần bắt buộc) |
| :-: | :--- | :--- | :--- |
| **1** | **Problem** *(WHY)* | Thực chất ta đang giải vấn đề gì và trong giới hạn nào? | **Now (Baseline)** · **Target** · **Limits (Hard/Soft Constraints)** · **Scope (In/Out)** |
| **2** | **Tasks** *(WHAT)* | Giải pháp gồm những việc nhỏ nào? | Chia nhỏ đến khi mỗi task có **1 bài test độc lập rõ ràng** (*one clear test*) |
| **3** | **Owners** *(WHAT)* | Ai làm việc đó đáng tin cậy nhất? | **Claude** · **Code** · **Specialized System** · **Person (HITL)** |
| **4** | **Build Path** *(HOW)* | Hướng triển khai nào sống sót qua các giới hạn cứng? | Lọc bằng **Hard Constraints trước** (compliance, SLA, data residency, budget) |
| **5** | **Success** *(PROOF)* | Làm sao chứng minh khách quan là thành công hay thất bại? | Tiêu chí **Falsifiable SMART** gắn ngược về **Baseline** ở Bước 1 |

### Task Ownership Matrix — Ma trận 4 Chủ sở hữu (Bước 3)

| Owner                  | Best Suited For (Nên giao)                                                                                                                                                                 | Never Use For (Tuyệt đối KHÔNG giao)                                                                                          |
| :--------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Claude**             | Unstructured text, summarization, nuanced classification, drafting, synthesis *(Văn bản phi cấu trúc, tóm tắt, phân loại sắc thái, soạn thảo, tổng hợp)*                                   | Exact math, auth/RBAC, strict PII redaction, deterministic state rules *(Tính toán chính xác, phân quyền, xóa PII tuyệt đối)* |
| **Deterministic Code** | JSON/schema validation, math/dates, routing rules, retries, rate limiting, PII masking, audit logging, guardrails *(Kiểm tra schema, toán học, logic ngày tháng, retry, che PII, ghi log)* | Messy natural language, open-ended ambiguity *(Ngôn ngữ tự nhiên lộn xộn, mơ hồ)*                                             |
| **Specialized System** | SQL DB, search engines, ERP/CRM APIs, fraud/OCR/tabular ML *(Tra cứu DB gốc, hệ thống nghiệp vụ, model ML chuyên dụng)*                                                                    | General conversational reasoning *(Lập luận hội thoại tổng quát)*                                                             |
| **Person (HITL)**      | High-stakes irreversible actions: payouts, legal/medical sign-off, exceptions *(Hành động rủi ro cao không đảo ngược được: duyệt tiền lớn, pháp lý/y tế)*                                  | High-volume repetitive triage *(Phân loại lặp đi lặp lại số lượng lớn)*                                                       |

---

## 2. Worked End-to-End Example — Ví dụ Thực chiến Xuyên suốt

> **Vague Stakeholder Ask (*Yêu cầu mơ hồ*):**
> *"Our customer support team is overwhelmed. Build an AI agent to automatically handle customer refund requests."*
> *(Đội CSKH đang quá tải. Xây cho anh con AI agent tự động xử lý yêu cầu hoàn tiền cho khách.)*

### Step 1 — Reframe into a Problem Statement (`WHY`)
- **Baseline (Now / Hiện tại):** 1,200 refund tickets/week; Average Handling Time (**AHT**) = **14 minutes/ticket**; policy-error rate = **8%**.
- **Target (Mục tiêu):** Cut AHT to **$\le$ 5 minutes/ticket**, policy-error rate **$\le$ 2%** within 90 days.
- **Hard Constraints (Ràng buộc cứng):**
  - Refunds $> \$200$ require manager approval (*hoàn tiền > $200 phải có quản lý duyệt*).
  - **0% math error** on refund/tax calculation (*tính tiền sai 0%*).
  - PII protection + immutable audit log (*bảo vệ PII + nhật ký kiểm toán*).
  - Draft reply latency **$< 5$ seconds (P95)**.
- **Scope (Phạm vi):**
  - *In-Scope:* Standard domestic orders within 30-day return window (*đơn nội địa trong hạn 30 ngày*).
  - *Out-of-Scope:* Fraud disputes, chargebacks, international customs (*gian lận, tranh chấp thẻ, hải quan* $\rightarrow$ đẩy thẳng cho chuyên viên).

### Step 2 & Step 3 — Split into Testable Tasks & Assign Owners (`WHAT`)

| # | Discrete Task (Công việc nhỏ) | One Clear Test (1 cách test) | Best Owner | Why? (Tại sao?) |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Classify ticket intent & detect out-of-scope (fraud) *(Phân loại email & bắt ca gian lận)* | Precision/Recall $\ge$ 95% on 200 labeled tickets | **Claude** | Ngôn ngữ email khách viết tự do, nhiều cảm xúc |
| 2 | Fetch order details, purchase date & price *(Tra cứu đơn hàng)* | Returns exact DB record for order ID | **Specialized System** *(Order DB / ERP)* | Dữ liệu chuẩn (source of truth) nằm trong DB |
| 3 | Check `today - purchase_date <= 30 days` & compute exact refund + tax *(Kiểm hạn & tính tiền)* | 100% pass on unit tests | **Deterministic Code** | Toán học & ngày tháng bắt buộc chính xác 100% |
| 4 | Draft empathetic reply explaining decision *(Viết email trả lời khách)* | Rubric score $\ge$ 4.5/5, no policy contradiction | **Claude** | Thế mạnh viết lách & chỉnh giọng điệu |
| 5 | Approve refund if amount $> \$200$ *(Duyệt hoàn tiền > $200)* | Manager sign-off logged before payout fires | **Person (HITL)** | Tác động tài chính lớn, không thu hồi được |
| 6 | Trigger payout API & write audit trail *(Bắn tiền & ghi log)* | Payout matches code calculation; log written | **Code / Payment System** | Thao tác chuyển tiền thật phải do code kiểm soát |

> [!warning] Key Insight — Điểm ăn tiền của Bài 1.1
> **EN:** The stakeholder asked for an *"AI agent"*, yet decomposing the problem proved **only 2 of 6 tasks belong to Claude**—and the system is a **Fixed SOP Deterministic Workflow + HITL**, NOT an autonomous agent!
>
> **VI:** Sếp đòi làm *"AI agent"*, nhưng sau khi phân tích, **chỉ 2/6 việc cần Claude**, còn cả hệ thống thực ra là **Workflow cố định + HITL** chứ **KHÔNG** phải Autonomous Agent!

### Step 4 — Build Path (`HOW`: Hard Constraints First)

**Nguyên tắc "Phễu loại trừ 2 vòng" (*2-Round Elimination Funnel*):**
- **Build Path** là tổ hợp quyết định kỹ thuật để xây hệ thống: *Hạ tầng* (Direct API vs. Bedrock/Vertex), *Kiến trúc* (Prompt đơn vs. Workflow vs. RAG vs. Agent), *Chế độ gọi* (Sync+Streaming vs. Batch), và *Lớp kiểm soát* (Prompt vs. Code Guardrails/HITL).
- **Vòng 1 — Lọc bằng Hard Constraints trước:** Lấy từng ràng buộc cứng từ Step 1 làm bộ lọc. Phương án nào vi phạm **dù chỉ 1 điều kiện** $\rightarrow$ **loại ngay**, bất kể rẻ hơn hay "xịn" hơn.
- **Vòng 2 — Tối ưu Soft Preferences sau:** Trong các phương án *sống sót*, mới cân nhắc chi phí, độ dễ bảo trì $\rightarrow$ chọn phương án **đơn giản nhất đạt yêu cầu**.

| Hard Constraint *(từ Step 1)*            | Phương án bị LOẠI *(và lý do chết)*                                                                                       | Build Path SỐNG SÓT *(được chọn)*                                                                                 |
| :--------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------- |
| **`0% math error`** *(tính tiền sai 0%)* | ~~Để Claude tự cộng trừ giá/thuế trong prompt~~ *(LLM mang tính xác suất, luôn có rủi ro tính sai)*                       | Chuyển toàn bộ logic hạn 30 ngày & tính tiền sang **Deterministic Code** (có unit test 100%).                     |
| **`> $200` cần quản lý duyệt**           | ~~Autonomous Agent tự gọi Payment API~~; ~~chỉ dặn trong System Prompt~~ *(có thể bị model bỏ qua hoặc prompt injection)* | Đặt **cổng HITL cứng bằng Code** chặn trước Payment API (`if amount > 200: require manager_approval`).            |
| **`P95 latency < 5s`** *(SLA tốc độ)*    | ~~Multi-agent loop nhiều vòng~~ *(trễ cộng dồn 10–20s)*; ~~Batch API~~ *(bất đồng bộ, không real-time)*                   | Luồng cố định gọn nhẹ: 1 bước phân loại nhẹ + 1 bước soạn thảo bật **Prompt Caching** trên tài liệu chính sách.   |
| **`PII protection + Audit log`**         | ~~Gửi raw PII ra ngoài không kiểm soát~~; ~~không lưu vết phê duyệt~~                                                     | **Code Gateway** che/mask PII trước khi gọi API + ghi **Immutable Audit Log** cho mọi lần tính tiền & duyệt HITL. |

> **Chốt Build Path cuối cùng:** *Fixed Deterministic Workflow + Code Guardrails/HITL/PII Gateway + 2 lời gọi Claude gọn nhẹ có Prompt Caching* (không phải Autonomous Agent).

### Step 5 — Falsifiable Success Criteria (`PROOF`)

**Thế nào là "Falsifiable" *(Có thể chứng minh là trượt)*?**
- Tiêu chí phải sắc bén đến mức sau khi chạy thử (*pilot*), nhìn số liệu chốt được ngay **ĐẠT (Go)** hay **TRƯỢT (No-Go)** — không thể diễn giải mơ hồ (như *"trải nghiệm tốt hơn"*, *"khách hàng hài lòng"*).
- **Công thức 4 thành phần bắt buộc:** `Metric (Chỉ số)` + `Baseline (Mốc gốc Step 1)` + `Threshold (Ngưỡng Đạt/Trượt)` + `Scope & Timeframe (Phạm vi & Thời gian đo)`.
- **Tư duy đối trọng (*Counter-Metrics*):** Không bao giờ chỉ đo 1 chỉ số tốc độ (dễ bị "lách luật" trả lời siêu nhanh nhưng sai chính sách); phải khóa chéo bằng **3 nhóm tiêu chí**:

|   #   | Tiêu chí cụ thể *(Worked Example)*                                                                        | Vai trò (*Metric Type*)                                      | Ý nghĩa & Điểm bẫy thi CCAR-P                                                                                                                                                                                             |
| :---: | :-------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1** | Reduce AHT on **in-scope tickets** from **14 min (baseline)** to **$\le$ 5 min** over a **30-day pilot**. | **Primary Business Metric** *(Giá trị kinh doanh)*           | Chứng minh giải quyết đúng bài toán quá tải; chỉ đo trên *in-scope* (vì ca ngoài phạm vi đẩy cho người).                                                                                                                  |
| **2** | Reduce policy-error rate from **8% (baseline)** to **$\le$ 2%**, with **0%** payout math discrepancies.   | **Quality & Safety Guardrail** *(Khóa chất lượng & an toàn)* | Ngăn hệ thống chạy nhanh bằng cách trả lời sai chính sách; xác minh lại Hard Constraint `0% math error` từ Step 1.                                                                                                        |
| **3** | Achieve **$\ge$ 95% recall** routing out-of-scope fraud/chargeback tickets to humans.                     | **Scope / Escalation Guardrail** *(Khóa ranh giới phạm vi)*  | **Tại sao dùng *Recall* thay vì *Precision*?** Với gian lận, **bỏ sót (False Negative)** làm mất tiền thật nghiêm trọng hơn báo nhầm sang người (False Positive) $\rightarrow$ ưu tiên Recall cao để không lọt ca rủi ro. |
|       |                                                                                                           |                                                              |                                                                                                                                                                                                                           |

> [!tip] Exam Rule — Kiểm tra nhanh Step 5 trong đề thi
> Loại ngay các đáp án: **(1)** Mơ hồ không có số (*"better UX"*), **(2)** Thiếu Baseline so sánh, **(3)** Chỉ đo lựa chọn công nghệ thay vì kết quả nghiệp vụ (*"use flagship model / multi-agent"*), hoặc **(4)** Chỉ có chỉ số tốc độ mà thiếu guardrail chất lượng/an toàn.

---

## 3. Mini Practice Scenarios — Luyện tập nhanh (Đề tiếng Anh chuẩn thi + Giải thích song ngữ)

### Practice Q1 — Ownership Split
A legal ops team wants Claude to review incoming vendor NDAs: extract non-standard clauses, check whether the vendor exists on the company's sanctions blocklist, calculate total contract liability across 15 line items, and flag high-risk exceptions for General Counsel review.

Which task ownership split follows CCAR-P best practices?
- **A.** Let Claude handle all four tasks in a single prompt with strict instructions to double-check arithmetic and blocklist names.
- **B.** Use Claude to extract non-standard clauses; use a specialized sanctions DB/code lookup for blocklist checks; use deterministic code to sum liability across line items; route flagged high-risk exceptions to a human (General Counsel).
- **C.** Deploy four autonomous Claude agents—one per task—communicating in an open-ended loop until all four agree.
- **D.** Build a custom fine-tuned Claude model trained on past NDAs so it memorizes the sanctions blocklist and addition rules.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** assigns each task to its rightful owner (Claude for unstructured legal text; specialized DB/code for exact blocklist; deterministic code for arithmetic; human HITL for legal risk). **A & D** misuse probabilistic LLMs for deterministic checks (and fine-tuning goes stale). **C** over-engineers a fixed SOP.
> - **VI:** **B** chia đúng chủ: Claude trích xuất điều khoản văn bản; DB/Code tra cứu danh sách cấm vận chính xác 100%; Code cộng tổng 15 khoản tiền; Con người (General Counsel) duyệt rủi ro pháp lý cao. **A & D** sai vì dùng LLM xác suất cho việc tất định; **C** lạm dụng multi-agent cho quy trình cố định.

### Practice Q2 — Falsifiable Success Criteria
An enterprise sponsor asks to *"deploy Claude to make internal HR policy Q&A much better for employees."* Which success criterion is properly designed for Step 5?
- **A.** "Employees report feeling generally positive about the new AI assistant after launch."
- **B.** "Claude answers HR policy questions accurately and helpfully."
- **C.** "Reduce HR helpdesk repeat policy tickets from 450/month (baseline) to $\le$ 225/month within 60 days while maintaining $\ge$ 97% citation-verified factual accuracy on a 300-question HR golden set."
- **D.** "Ensure the system uses the newest flagship Claude model with an autonomous multi-agent architecture."

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **EN:** **C** is **SMART**, **falsifiable**, and tied directly to the **Step 1 baseline** (450 tickets/month) plus a quality guardrail ($\ge$ 97% factual accuracy). **A & B** are vague; **D** measures tech choices, not business outcomes.
> - **VI:** **C** đạt chuẩn **SMART**, **có thể fail** khi đo thực tế, bám sát **Baseline** (450 ticket/tháng) và có rào chất lượng ($\ge$ 97% chính xác có trích dẫn). **A & B** mơ hồ; **D** chỉ nói về công nghệ chứ không phải kết quả kinh doanh.

---

## 4. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Next: [[Lesson 1.2 - Designing the End-to-End Architecture]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
