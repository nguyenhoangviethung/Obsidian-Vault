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

| Pattern (EN)                                         | How It Works (Cơ chế)                                                                                                                              | Best Used For (Khi nào dùng)                                                                                                                                                 | Trade-Off (Đánh đổi)                                                                                        |
| :--------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **1. Prompt Chaining** *(Chuỗi nối tiếp)*            | Gọi LLM tuần tự (`Bước 1 → Code Gate → Bước 2 → Bước 3`), có kiểm tra giữa các bước                                                                | Tác vụ tách gọn thành các bước cố định (*Lập dàn ý → Kiểm tra ràng buộc → Viết bài → Dịch*)                                              | Đổi **độ trễ cao hơn** lấy **độ chính xác cao hơn** ở từng bước                                             |
| **2. Routing** *(Định tuyến)*                        | Phân loại đầu vào trước rồi rẽ nhánh sang prompt chuyên biệt, workflow riêng hoặc **cỡ model phù hợp** (Haiku cho câu dễ, Sonnet/Opus cho câu khó) | Đầu vào đa dạng cần xử lý khác nhau (CSKH: hóa đơn vs. kỹ thuật vs. hoàn tiền; tối ưu chi phí theo độ khó)                                                                   | Phụ thuộc độ chính xác bước phân loại; phân loại sai sẽ đi nhầm luồng                                       |
| **3. Parallelization** *(Song song hóa)*             | Chạy nhiều lời gọi LLM cùng lúc:<br>• **Sectioning:** Chia việc độc lập chạy song song<br>• **Voting:** Chạy cùng 1 việc nhiều lần/nhiều góc nhìn  | • *Sectioning:* Chạy kiểm duyệt an toàn song song với sinh câu trả lời; check bảo mật + hiệu năng + style cùng lúc<br>• *Voting:* Kiểm duyệt nội dung/bắt bug độ tin cậy cao | **Giảm mạnh thời gian chờ** (Sectioning) hoặc **tăng độ chắc chắn** (Voting), tốn thêm token chạy đồng thời |
| **4. Orchestrator–Workers** *(Điều phối – Thực thi)* | 1 LLM trung tâm tự chia bài toán phức tạp thành các việc con không cố định sẵn, giao cho các Worker LLM rồi tổng hợp                               | Sửa code trên nhiều file chưa biết trước; nghiên cứu đa nguồn mà số nhánh thay đổi tùy câu hỏi                                                                               | Linh hoạt hơn Parallelization cố định nhưng ít dự đoán hơn chuỗi tĩnh                                       |
| **5. Evaluator–Optimizer** *(Đánh giá – Tối ưu)*     | LLM 1 sinh kết quả, LLM 2 chấm theo tiêu chí rõ ràng (*rubric*) và phản hồi để LLM 1 sửa theo vòng lặp                                             | Dịch văn học, tối ưu SQL/code khó, soạn tài liệu tuân thủ có bộ tiêu chí chấm rõ ràng                                                                                        | Tăng latency & token theo mỗi vòng → **bắt buộc chặn `max_iterations`**                         |

> [!question] Crucial Distinction — Tại sao #4 (Orchestrator–Workers) & #5 (Evaluator–Optimizer) trông rất giống Autonomous Agent?
> **EN:** Both #4 and #5 sit right at the upper boundary of **Workflows**, so they are easy to confuse with **Autonomous Agents**. The exact dividing line is **who controls the outer loop / topology** and whether the LLM **explores an external environment with open-ended tool calls**:
>
> **VI:** Mẫu #4 và #5 nằm sát ranh giới trên cùng của Workflow nên cực dễ nhầm với Autonomous Agent. Ranh giới phân tách chuẩn Anthropic nằm ở **ai cầm vô-lăng bộ khung luồng (Control Flow)**:
>
> | Tiêu chí phân biệt | Composable Workflow (#4 Orchestrator–Workers, #5 Evaluator–Optimizer) | Autonomous Agent (Agent Tự chủ) |
> | :--- | :--- | :--- |
> | **Ai vẽ khung đồ thị (Control Flow)?** | **Code của bạn viết cứng khung chạy từ đầu:**<br>• `#4`: `plan = Orchestrator()` → `for task in plan: Worker(task)` → `Synthesizer()` → **DỪNG**.<br>• `#5`: `while not pass: draft = Gen(); fb = Eval(draft)` → **DỪNG**. | **Chính LLM tự cầm vô-lăng vòng lặp mở:**<br>`while not done: action = LLM(state)` → gọi tool bất kỳ → đọc kết quả môi trường → tự quyết bước tiếp theo hoặc tự dừng. |
> | **Độ mở của hành động** | LLM chỉ điền *nội dung* vào các **ô cố định** đã định trước (chia danh sách việc, hoặc viết ↔ chấm). Không tự ý gọi tool ngoài kịch bản. | LLM tự chọn **tool nào, thứ tự nào, bao nhiêu bước** — có thể quay đầu đổi chiến lược giữa chừng. |
> | **Phản hồi môi trường thật** | Chủ yếu là **LLM trao đổi với LLM** trong khung cố định. | Nhận **grounded feedback từ môi trường thật** (chạy unit test, đọc stack trace, tra DB/log thực) để tự điều chỉnh kế hoạch. |
> | **Hình ảnh dễ nhớ** | **Bếp trưởng chia đơn 1 lượt cho phụ bếp nấu rồi bưng lên** (#4), hoặc **tác giả ↔ biên tập viên sửa tối đa 3 vòng** (#5). | **Thám tử điều tra hiện trường:** đi tới đâu thu manh mối tới đó, tự quyết hướng đi tiếp theo cho tới khi phá án. |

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

| Trap (Bẫy trong đề)                                                                      | Why It Fails (Tại sao sai)                                | Correct Choice (Chọn đúng)                                      |
| :--------------------------------------------------------------------------------------- | :-------------------------------------------------------- | :-------------------------------------------------------------- |
| Chọn **Autonomous Agent** cho **Fixed SOP**                                              | Tốn tiền, chậm, khó kiểm toán khi các bước đã cố định sẵn | Chọn **Workflow** (Chaining / Routing / Parallelization)        |
| Dùng **Prompt Chaining** (nối tiếp) cho các việc độc lập khi SLA thời gian gắt           | Độ trễ bị cộng dồn (`T1 + T2 + T3`)                       | Dùng **Parallelization (Sectioning)** (`max(T1, T2, T3)`)       |
| Dùng **Evaluator–Optimizer** mà không có tiêu chí chấm rõ hoặc không có `max_iterations` | Vòng lặp sửa qua sửa lại vô nghĩa, đốt token              | Đặt rubric rõ ràng + giới hạn vòng lặp                          |
| Dùng **1 model đắt nhất cho mọi query** dù 70% là FAQ dễ                                 | Lãng phí chi phí và chậm                                  | Dùng **Routing** (phân loại để đẩy câu dễ sang model nhanh/rẻ)  |
| Triển khai **Autonomous Agent không có điều kiện dừng**                                  | Nguy cơ lặp vô hạn, đội hóa đơn token                     | Luôn kèm **Bounded Execution** (`max_iterations`, budget, HITL) |

---

## 6. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó (Có bẫy sát đề thật)

### Practice Q1 — Choosing Among Canonical Workflow Patterns
An enterprise publishing platform screens every incoming investor press release through **three independent mandatory checks** before release: (1) brand-voice alignment, (2) factual claim verification against the approved quarterly earnings sheet, and (3) verification that the exact 42-word statutory safe-harbor footer appears verbatim. The current single mega-prompt misses subtle factual errors 18% of the time, while chaining all three checks sequentially averages 5.2 seconds—violating the **3.0-second editorial SLA**.

Which architecture best resolves both accuracy and latency?
- **A.** Implement an **Evaluator–Optimizer** loop where one Claude call evaluates all three checks and a second call refines the draft until passing, strictly bounded at 3 iterations.
- **B.** Deploy an **Orchestrator–Workers** workflow where a lead Claude model dynamically decides which of the three compliance checks to trigger based on each press release's topic and length.
- **C.** Use **Prompt Chaining** with a faster, smaller Claude model tier (Haiku) for all three sequential steps so total end-to-end latency drops below 3.0 seconds while keeping step isolation.
- **D.** Use **Parallelization (Sectioning)** combined with deterministic code: verify the verbatim 42-word footer programmatically in code while running brand-voice alignment and factual claim verification as two concurrent focused Claude calls, then merge deterministically.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Tách 2 việc độc lập (brand voice + factual verification) chạy **song song (Sectioning)** để cắt độ trễ xuống dưới SLA 3.0s mà mỗi prompt vẫn đủ sức tập trung, đồng thời kéo việc kiểm tra đúng từng chữ đoạn footer 42 từ sang **code tất định** (chính xác 100%, tốn 1ms!).
> - **Cú lừa ở A:** Nhìn thấy *"strictly bounded at 3 iterations"* rất đúng chuẩn Evaluator–Optimizer, nhưng vòng lặp nối tiếp càng **phá vỡ nặng SLA 3.0 giây**!
> - **Cú lừa ở B:** Dùng đúng tên pattern *Orchestrator–Workers*, nhưng đề ghi cả 3 kiểm tra đều **BẮT BUỘC (mandatory)** — để LLM tự quyết nên chạy bước nào vừa tốn thêm 1 bước gọi orchestrator vừa có rủi ro bỏ sót bước bắt buộc!
> - **Cú lừa ở C (Bẫy cực tinh vi):** Giữ *Prompt Chaining* và hạ xuống *Haiku* để đạt < 3.0s, nhưng hạ cấp model cho bài toán **kiểm chứng sự thật tinh vi (factual claim verification)** đang sai 18% sẽ làm chất lượng tệ hơn, trong khi 3 việc này hoàn toàn độc lập để chạy song song được!

### Practice Q2 — Justifying an Autonomous Agent & Guardrails *(Choose TWO)*
You are reviewing four enterprise proposals to determine when an **Autonomous Agent** is truly justified over a Workflow and what operational controls must accompany it. Which **two** statements align with CCAR-P best practices? *(Choose TWO.)*
- **A.** An accounts-payable pipeline that parses vendor PDFs, matches PO numbers against SAP, checks 3-way tolerance rules, and queues variances for Finance review justifies an Autonomous Agent because it integrates across multiple enterprise systems.
- **B.** A production incident root-cause investigator that queries logs, inspects unfamiliar microservice repositories, runs read-only diagnostics, and adapts its next hypothesis based on live telemetry findings justifies an Autonomous Agent because the step sequence is unpredictable and yields grounded feedback.
- **C.** Once an Autonomous Agent achieves $\ge$ 95% accuracy on offline evaluations, removing `max_iterations` caps is recommended so the agent can resolve unusually complex production edge cases without premature truncation.
- **D.** Any production Autonomous Agent must enforce bounded execution at the orchestration/code layer—including hard iteration limits, token/cost ceilings, least-privilege tool allow-lists, and deterministic human escalation when limits are reached.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answers / Đáp án đúng: B và D**
> - **Tại sao B & D đúng:** **B** thỏa mãn đủ 2 tiêu chí cốt lõi của Autonomous Agent (*không biết trước đường đi/số bước* + *có phản hồi thật từ môi trường: log/telemetry*). **D** nêu đúng quy tắc **Bounded Execution** thực thi ở lớp code/harness.
> - **Cú lừa ở A (Bẫy "Nhiều hệ thống = Agent"):** Rất nhiều người thấy tích hợp SAP + PDF + 3-way match thì tưởng cần Agent — thực chất thứ tự các bước đã **cố định hoàn toàn (Fixed SOP)** $\rightarrow$ phải là **Deterministic Workflow**, không phải Agent!
> - **Cú lừa ở C:** Bẫy rất thuyết phục (*đạt 95% eval thì bỏ giới hạn để xử lý ca khó*) — **KHÔNG BAO GIỜ** bỏ `max_iterations` trên production vì 1 ca biên bị kẹt sẽ lặp vô hạn và đốt sạch ngân sách token!

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.2 - Designing the End-to-End Architecture]]
- Next: [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
