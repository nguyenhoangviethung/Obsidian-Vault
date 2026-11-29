---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-1 Solution design & architecture]]"
created: 2026-11-29
tags:
  - type/note
  - topic/ccar-p
  - domain-1
  - lesson-1-3
---

# Lesson 1.3: Augmented LLM, Workflow, or Agent?
*Chọn Kiến trúc: Augmented LLM, Workflow hay Agent?*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Select the **simplest effective architecture** on Anthropic's complexity ladder (**Augmented LLM $\rightarrow$ Workflow $\rightarrow$ Autonomous Agent**). *(Chọn kiến trúc đơn giản nhất mà hiệu quả theo bậc thang của Anthropic)*
> 2. Identify and choose among the **5 core composable workflow patterns**. *(Nhận diện và chọn đúng 5 mẫu Workflow cốt lõi)*
> 3. Recognize exactly when an **Autonomous Agent** is justified—and what **bounding guardrails** it requires. *(Biết chính xác khi nào mới cần Agent tự chủ và các rào chắn bắt buộc phải có)*

---

## 1. The Architecture Selection Ladder — Bậc thang Chọn Kiến trúc

```mermaid
flowchart TD
    Q0{"Can deterministic code / rules<br/>solve it alone?"} -->|Yes| CODE["0. No LLM (Deterministic Code)"]
    Q0 -->|No| Q1{"Can 1 LLM call (+ RAG/Tools/Memory)<br/>solve it reliably?"}
    Q1 -->|Yes| AUG["1. Augmented LLM<br/>(Lowest latency & cost)"]
    Q1 -->|No| Q2{"Are the steps predictable /<br/>definable in advance?"}
    Q2 -->|Yes| WF["2. Composable Workflow<br/>(Code controls flow; predictable & auditable)"]
    Q2 -->|No| AG["3. Autonomous Agent<br/>(LLM controls tool loop;<br/>MUST have max steps, budget & HITL)"]
```

### Core Distinction — Phân biệt Cốt lõi (Bắt buộc nhớ để thi)
- **Augmented LLM:** Khối cơ bản nhất — **1 lần gọi Claude** được gắn thêm **Retrieval (RAG)**, **Tools** và/hoặc **Memory**. Nhanh nhất, rẻ nhất.
- **Workflow:** Hệ thống mà **Code định sẵn luồng điều phối** (*predefined code paths*) các bước gọi LLM & tool. Dễ dự đoán, dễ test, dễ kiểm toán, ít dao động chi phí/độ trễ.
- **Autonomous Agent:** Hệ thống mà **chính Claude tự quyết định bước tiếp theo và tool cần gọi** trong vòng lặp mở dựa trên phản hồi từ môi trường. Linh hoạt cao nhưng tốn tiền, chậm hơn, khó kiểm soát và khó kiểm toán hơn.

---

## 2. The 5 Composable Workflow Patterns — 5 Mẫu Workflow Chuẩn Anthropic

| Pattern (EN) | How It Works (Cơ chế) | Best Used For (Khi nào dùng) | Trade-Off (Đánh đổi) |
| :--- | :--- | :--- | :--- |
| **1. Prompt Chaining** *(Chuỗi nối tiếp)* | Gọi LLM tuần tự (`Bước 1 → Code Gate → Bước 2 → Bước 3`), có kiểm tra giữa các bước | Tác vụ tách gọn thành các bước cố định (*Lập dàn ý $\rightarrow$ Kiểm tra ràng buộc $\rightarrow$ Viết bài $\rightarrow$ Dịch*) | Đổi **độ trễ cao hơn** lấy **độ chính xác cao hơn** ở từng bước |
| **2. Routing** *(Định tuyến)* | Phân loại đầu vào trước rồi rẽ nhánh sang prompt chuyên biệt, workflow riêng hoặc **cỡ model phù hợp** (Haiku cho câu dễ, Sonnet/Opus cho câu khó) | Đầu vào đa dạng cần xử lý khác nhau (CSKH: hóa đơn vs. kỹ thuật vs. hoàn tiền; tối ưu chi phí theo độ khó) | Phụ thuộc độ chính xác bước phân loại; phân loại sai sẽ đi nhầm luồng |
| **3. Parallelization** *(Song song hóa)* | Chạy nhiều lời gọi LLM cùng lúc:<br>• **Sectioning:** Chia việc độc lập chạy song song<br>• **Voting:** Chạy cùng 1 việc nhiều lần/nhiều góc nhìn | • *Sectioning:* Chạy kiểm duyệt an toàn song song với sinh câu trả lời; check bảo mật + hiệu năng + style cùng lúc<br>• *Voting:* Kiểm duyệt nội dung/bắt bug độ tin cậy cao | **Giảm mạnh thời gian chờ** (Sectioning) hoặc **tăng độ chắc chắn** (Voting), tốn thêm token chạy đồng thời |
| **4. Orchestrator–Workers** *(Điều phối – Thực thi)* | 1 LLM trung tâm tự chia bài toán phức tạp thành các việc con không cố định sẵn, giao cho các Worker LLM rồi tổng hợp | Sửa code trên nhiều file chưa biết trước; nghiên cứu đa nguồn mà số nhánh thay đổi tùy câu hỏi | Linh hoạt hơn Parallelization cố định nhưng ít dự đoán hơn chuỗi tĩnh |
| **5. Evaluator–Optimizer** *(Đánh giá – Tối ưu)* | LLM 1 sinh kết quả, LLM 2 chấm theo tiêu chí rõ ràng (*rubric*) và phản hồi để LLM 1 sửa theo vòng lặp | Dịch văn học, tối ưu SQL/code khó, soạn tài liệu tuân thủ có bộ tiêu chí chấm rõ ràng | Tăng latency & token theo mỗi vòng $\rightarrow$ **bắt buộc chặn `max_iterations`** |

---

## 3. When Is an Autonomous Agent Justified? — Khi nào MỚI dùng Agent Tự chủ?

Chỉ chọn **Autonomous Agent** khi hội đủ **cả 3 điều kiện**:
1. **Không thể biết trước số bước và trình tự gọi tool** (*open-ended problem*).
2. Agent nhận được **phản hồi thật từ môi trường** (*grounded feedback*: kết quả biên dịch, chạy unit test, phản hồi API/DB) để tự sửa sai.
3. Doanh nghiệp chấp nhận độ trễ/chi phí dao động và đã lắp đủ **rào chắn giới hạn**.

> [!important] Mandatory Agent Guardrails — Rào chắn Bắt buộc (Bounded Execution)
> Không bao giờ triển khai Agent không có điểm dừng! Mọi kiến trúc Agent đúng chuẩn CCAR-P đều có:
> - **`max_iterations` / step cap** (giới hạn số vòng) & **timeout**
> - **Token / dollar budget cap** (trần chi phí)
> - **Least-privilege tool allow-list** (chỉ cấp tool tối thiểu, ưu tiên chỉ đọc)
> - **Sandboxing / dry-run** cho hành động chạy code/ghi dữ liệu
> - **HITL escalation** (chuyển cho con người khi kém tự tin, chuẩn bị ghi dữ liệu quan trọng, hoặc chạm trần vòng lặp).

---

## 4. Worked Comparison — So sánh 3 Yêu cầu Cùng 1 Công ty

1. *"Trích xuất số hóa đơn, nhà cung cấp, danh sách hàng từ PDF sang JSON."* $\rightarrow$ **Augmented LLM** (1 lần gọi Structured Output + code kiểm tra).
2. *"Mọi hợp đồng mới phải được phân tích, kiểm tra theo 3 danh mục độc lập (bảo mật, pháp lý, giá) rồi tóm tắt."* $\rightarrow$ **Workflow: Prompt Chaining + Parallelization (Sectioning)** — Fixed SOP, chạy song song 3 bước kiểm tra để giảm độ trễ mà vẫn kiểm soát 100% luồng bằng code.
3. *"Điều tra bug production bí ẩn bằng cách đọc log, tra nhiều file trong repo, viết test tái hiện, sửa đi sửa lại cho đến khi test pass rồi mở PR cho kỹ sư duyệt."* $\rightarrow$ **Autonomous Agent** — không biết trước số bước, có phản hồi thật từ bộ test, có giới hạn vòng lặp + sandbox + kỹ sư duyệt PR (HITL).

---

## 5. Exam Keywords & Traps — Bẫy đề thi Bài 1.3

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Choice (Chọn đúng) |
| :--- | :--- | :--- |
| Chọn **Autonomous Agent** cho **Fixed SOP** | Tốn tiền, chậm, khó kiểm toán khi các bước đã cố định sẵn | Chọn **Workflow** (Chaining / Routing / Parallelization) |
| Dùng **Prompt Chaining** (nối tiếp) cho các việc độc lập khi SLA thời gian gắt | Độ trễ bị cộng dồn (`T1 + T2 + T3`) | Dùng **Parallelization (Sectioning)** (`max(T1, T2, T3)`) |
| Dùng **Evaluator–Optimizer** mà không có tiêu chí chấm rõ hoặc không có `max_iterations` | Vòng lặp sửa qua sửa lại vô nghĩa, đốt token | Đặt rubric rõ ràng + giới hạn vòng lặp |
| Dùng **1 model đắt nhất cho mọi query** dù 70% là FAQ dễ | Lãng phí chi phí và chậm | Dùng **Routing** (phân loại để đẩy câu dễ sang model nhanh/rẻ) |
| Triển khai **Autonomous Agent không có điều kiện dừng** | Nguy cơ lặp vô hạn, đội hóa đơn token | Luôn kèm **Bounded Execution** (`max_iterations`, budget, HITL) |

---

## 6. Mini Practice Scenarios — Luyện tập nhanh

### Practice Q1 — Workflow Pattern Selection
A content platform needs to screen every user-submitted article for **three independent checks** before publishing: (1) brand tone compliance, (2) factual claim verification against an internal knowledge base, and (3) legal disclaimer presence. Currently, all three are stuffed into one giant prompt, causing frequent missed checks; running them sequentially violates the 3-second SLA. What architecture best solves this?
- **A.** Replace the prompt with an autonomous agent that decides which checks to run in any order.
- **B.** Use **Parallelization (Sectioning)**: run three focused, independent Claude checks concurrently (or code for exact disclaimer regex + two parallel Claude calls) and aggregate results deterministically.
- **C.** Use an Evaluator–Optimizer loop that rewrites the article five times sequentially.
- **D.** Increase the context window and add 30 few-shot examples to the single monolithic prompt.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** splits independent checks (**Parallelization / Sectioning**) to keep each prompt focused while running concurrently inside the **3-second SLA** (with deterministic code/regex optionally handling exact disclaimer checks). **A** adds unpredictability to a fixed SOP; **C & D** break the SLA and worsen bloat.
> - **VI:** **B** tách 3 kiểm tra độc lập chạy **song song (Sectioning)** để từng prompt tập trung (chính xác hơn) mà tổng thời gian vẫn nằm trong **SLA 3 giây** (thậm chí phần kiểm tra dòng miễn trừ trách nhiệm dùng regex/code còn chuẩn hơn). **A** biến quy trình cố định thành agent khó kiểm soát; **C & D** phá vỡ SLA 3 giây.

### Practice Q2 — Justifying an Autonomous Agent
Which enterprise use case most legitimately justifies an **Autonomous Agent** rather than a static Workflow?
- **A.** Classifying incoming support tickets into 6 categories and routing them to Zendesk queues.
- **B.** Translating product descriptions from English into French, German, and Japanese every night.
- **C.** Debugging flaky CI build failures across a large microservice monorepo where the root cause could be a dependency change, flaky test, or environment config, verified by running the test suite after each hypothesis.
- **D.** Extracting 5 fixed fields from standardized W-2 tax forms and writing them to a SQL table.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **EN:** **C** is genuinely open-ended (unknown investigative path) and has **grounded environment feedback** (test suite execution). **A** is Routing; **B** is Parallelization/Batch API; **D** is an Augmented LLM + code validation.
> - **VI:** **C** đúng chuẩn Agent vì không biết trước số bước điều tra và có **phản hồi thật** từ việc chạy bộ test. **A** là Routing; **B** là Batch/Parallelization; **D** chỉ cần 1 Augmented LLM + validate bằng code.

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.2 - Designing the End-to-End Architecture]]
- Next: [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
