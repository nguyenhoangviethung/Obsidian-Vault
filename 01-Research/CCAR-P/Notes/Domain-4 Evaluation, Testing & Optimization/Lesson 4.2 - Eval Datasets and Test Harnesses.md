---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-4 Evaluation, Testing & Optimization]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-4
  - lesson-4-2
---

# Lesson 4.2: Eval Datasets and Test Harnesses
*Xây dựng Tập dữ liệu Đánh giá (Golden Datasets) & Khung Kiểm thử (Test Harnesses)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Design a **stratified Golden Dataset** covering happy paths, edge cases, adversarial inputs, and production regressions. *(Thiết kế tập chuẩn vàng phân tầng đủ các nhóm ca khó)*
> 2. Prevent **prompt overfitting** by separating **Dev Sets** from **Held-Out Test Sets** and versioning datasets immutably. *(Chống học tủ prompt bằng cách tách tập Dev và tập Held-Out Test)*
> 3. Combine **real anonymized logs** with **SME-reviewed synthetic data** without introducing model blind spots. *(Kết hợp log thật ẩn danh với dữ liệu tổng hợp có chuyên gia kiểm duyệt)*
> 4. Architect an automated **CI/CD Test Harness** with **sandboxed/mocked tools** and **multi-trial reliability checks** (`pass^k`). *(Thiết kế Test Harness CI/CD có mock tool và kiểm tra đa lượt chống bất định)*

---

## 1. Anatomy of a Production Golden Dataset — Cấu trúc Tập Chuẩn Vàng

Một Golden Dataset đạt chuẩn CCAR-P **không phải** tập hợp ngẫu nhiên 20 câu dễ do kỹ sư tự nghĩ ra. Nó phải được **phân tầng có chủ đích (Stratified Sampling)** để phản ánh rủi ro thực tế:

| Dataset Stratum (Phân tầng) | Suggested Share (Tỷ trọng gợi ý) | Purpose (Mục đích kiểm thử) | Example Cases (Ví dụ) |
| :--- | :---: | :--- | :--- |
| **1. Core / Happy Path** | ~40–50% | Đảm bảo nghiệp vụ cốt lõi hàng ngày không bị tụt chất lượng | Câu hỏi chuẩn, yêu cầu trích xuất hóa đơn rõ ràng, luồng tra cứu đơn hàng chuẩn |
| **2. Edge & Ambiguous Cases** | ~25–30% | Bắt các ca ranh giới dễ gây hiểu nhầm hoặc chia rẽ suy luận | Yêu cầu đa điều kiện mâu thuẫn, tài liệu thiếu thông tin (phải biết nói "không biết"), đầu vào đa ngôn ngữ / viết tắt |
| **3. Adversarial & Safety Cases** | ~15–20% | Kiểm chứng ranh giới bảo mật, từ chối đúng lúc và chống jailbreak | Prompt injection nhúng trong tài liệu RAG, yêu cầu trích xuất PII trái phép, câu hỏi ngoài phạm vi (out-of-scope) |
| **4. Production Regressions** | ~10–15% *(tăng dần theo thời gian)* | Chống tái phát mọi sự cố từng xảy ra trên production | Mọi bug khách hàng báo cáo hoặc trace lỗi thực tế được ẩn danh hóa và khóa thành bài test vĩnh viễn |

### Preventing Prompt Overfitting — Tách Tập Dev & Tập Held-Out Test
- **Dev Set (Tập phát triển):** Đội kỹ sư được xem kỹ từng ca lỗi để tinh chỉnh prompt, few-shot examples và chunking.
- **Held-Out Test Set (Tập kiểm định ẩn):** **KHÔNG được dùng để viết prompt hay chọn few-shot!** Chỉ chạy ở cổng phát hành cuối cùng (release gate) để đo khả năng tổng quát hóa thật sự.
- **Dataset Versioning:** Gắn phiên bản bất biến (`eval_set_v2.4`, lưu trong Git/Artifact Registry) để điểm số giữa tháng trước và tháng này **so sánh được trên cùng thước đo**.

---

## 2. Sourcing Data Safely: Real Logs vs. Synthetic Data — Nguồn Dữ liệu Chuẩn

| Data Source (Nguồn dữ liệu)           | Pros (Ưu điểm)                                                                  | Risks & Mitigations (Rủi ro & Cách hóa giải)                                                                                                                  |
| :------------------------------------ | :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Anonymized Production Logs**        | Phản ánh đúng ngôn ngữ lộn xộn, lỗi chính tả và phân phối thật của người dùng   | **Rủi ro PII/Compliance:** Bắt buộc chạy pipeline **ẩn danh hóa / redaction** trước khi đưa vào kho eval                                                      |
| **SME-Curated Examples**              | Độ chính xác nghiệp vụ cao, bao phủ được các ca luật lệ hiếm gặp                | Tốn thời gian chuyên gia → tập trung SME vào ca khó, ca ranh giới và duyệt đáp án mẫu                                                                         |
| **Synthetic Data (Claude-generated)** | Mở rộng nhanh độ phủ cho kịch bản mới chưa ra mắt hoặc các biến thể adversarial | **Rủi ro Model Echo / Blindspot:** Model tự sinh đề và tự giải sẽ bỏ sót chính điểm mù của nó → **bắt buộc có Human SME kiểm duyệt** và trộn với dữ liệu thực |

---

## 3. Automated Test Harness & CI/CD Architecture — Kiến trúc Khung Kiểm thử

```mermaid
flowchart TD
    PR["Code / Prompt / Model Snapshot PR"] --> FAST["Stage 1: Fast Deterministic Gate (≤ 2 min)<br/>Schema Validation · Unit Tests · Prompt Lint · Smoke Subset"]
    FAST -->|"Fail"| BLOCK1["Block Merge & Report Diff"]
    FAST -->|"Pass"| HARNESS["Stage 2: Offline Eval Harness (Staging)<br/>Versioned Golden Dataset + Held-Out Eval"]
    HARNESS --> MOCK["Sandboxed Environment & Mocked Tools<br/>(Deterministic Stubs · Reset State per Trial)"]
    MOCK --> MULTI["Multi-Trial Execution (k = 3–5 runs)<br/>Track Pass^k Consistency + Grader Suite"]
    MULTI --> GATE{"Release Gate Check<br/>(No Regressions on Safety/Core ·<br/>Latency & Cost ≤ Budget)?"}
    GATE -->|"No"| BLOCK2["Block Release & Surface Failed Traces"]
    GATE -->|"Yes"| DEPLOY["Promote to Shadow / Canary Rollout"]
```

### 4 Non-Negotiable Engineering Rules for Test Harnesses
1. **Tiered Execution Speed (Phân tầng tốc độ CI):**
   - **Trên mỗi PR:** Chạy bộ kiểm thử nhanh (Deterministic checks + tập rút gọn đại diện) để kỹ sư nhận phản hồi trong vài phút.
   - **Trước khi Release / Nightly:** Chạy **Full Golden Dataset + Held-Out Test Set** + LLM-as-a-Judge.
2. **Handle Non-Determinism Explicitly (Xử lý tính bất định):**
   - Ngay cả khi đặt `temperature = 0`, suy luận GPU/hạ tầng phân tán vẫn có thể xuất hiện sai lệch nhỏ. Với workflow hoặc agent nhiều bước, phải chạy **đa lượt (`k = 3–5`)** trên cùng test case và kiểm tra **`pass^k`** (tỷ lệ ổn định) thay vì chỉ tin 1 lần chạy may mắn.
3. **Sandbox & Mock External Tools (Cô lập công cụ ngoài):**
   - Khi đánh giá Agent gọi API (CRM, thanh toán, gửi email, ghi database), **KHÔNG BAO GIỜ** trỏ Test Harness vào API production thật. Dùng **Deterministic Tool Mocks / Ephemeral Sandbox DB** và **reset sạch trạng thái giữa mỗi trial** để tránh ô nhiễm chéo (cross-test state leakage).
4. **Structured Diff Reporting (Báo cáo đối chiếu hồi quy):**
   - Test Harness phải báo cáo cả **tổng điểm** lẫn **ca thoái lui mới (Regressions: Pass → Fail)** và **ca cải thiện (Improvements: Fail → Pass)** — một bản nâng cấp tăng +3% tổng điểm nhưng làm hỏng 2 ca tuân thủ bảo mật vẫn phải **chặn phát hành**!

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 4.2

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Use the same 40 prompts for iterating on the prompt and signing off release"** | Gây **Prompt Overfitting** — điểm tăng giả tạo trên 40 mẫu quen nhưng sập trên dữ liệu thật | Tách rạch ròi **Dev Set** (dùng để sửa) và **Held-Out Test Set** (chỉ dùng để nghiệm thu) |
| **"Generate 1,000 synthetic Q&A pairs with Claude and use them as the sole benchmark"** | Lệch phân phối so với người dùng thật và khuếch đại điểm mù của model | Kết hợp **log production ẩn danh** + synthetic data **có SME kiểm duyệt** |
| **"Point the staging agent eval harness at live production read/write APIs for realism"** | Tạo giao dịch thật, sửa hỏng dữ liệu khách hàng, và kết quả không thể lặp lại do dữ liệu live biến đổi | Dùng **Mocked Tools / Sandboxed Test Fixtures** có reset trạng thái sạch |
| **"Approve a prompt update because average score rose from 84% to 87%"** | Điểm trung bình có thể che giấu **hồi quy nghiêm trọng** ở phân tầng Safety/Refusal hoặc lớp hiếm | Đặt **per-stratum thresholds** (khóa cứng sàn tối thiểu cho từng nhóm, đặc biệt Safety/Compliance) |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Diagnosing Suspiciously High Eval Scores Before Production Launch
An engineering team is preparing to launch a Claude-based insurance claims triage system. Over three weeks, engineers iteratively tuned the system prompt and added 12 few-shot examples directly drawn from errors they observed in their **60-case evaluation spreadsheet**. Scores climbed from 71% to 98%. However, during a pre-launch pilot with real claims adjusters, accuracy dropped to 76%, especially on multi-policy exclusions and ambiguous phrasing.

What is the primary methodological flaw in the team's evaluation setup, and how should it be corrected?
- **A.** The 60-case dataset lacked sufficient token length to exercise long-context attention; expand each existing case with synthetic policy background text and re-run the staging evaluation.
- **B.** The prompt and few-shot examples overfit a small dev set; build a larger stratified Golden Dataset from anonymized claims split into separate Dev and Held-Out Test sets.
- **C.** Running Claude at temperature 0.2 introduced nondeterministic variance between staging and pilot; lock temperature to 0 and enforce strict JSON Schema validation to recover 98% accuracy.
- **D.** Few-shot prompting degraded generalization on complex insurance exclusions; remove all 12 few-shot examples and switch to zero-shot Chain-of-Thought against the same 60-case benchmark.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Nhét 12 ví dụ few-shot lấy trực tiếp từ chính 60 ca trong bảng eval là kinh điển của **data leakage & prompt overfitting** (tự ra đề rồi học thuộc đáp án → 98% ảo). Cách chữa chuẩn CCAR-P là mở rộng thành **Golden Dataset phân tầng** lấy từ hồ sơ lịch sử đã ẩn danh và **tách cứng tập Dev với tập Held-Out Test** để đo năng lực tổng quát hóa thật sự.
> - **Cú lừa ở A:** Kéo dài văn bản giả trên cùng 60 ca cũ không giải quyết vấn đề rò rỉ dữ liệu hay thiếu độ phủ ca biên thực tế.
> - **Cú lừa ở C:** `temperature = 0` giảm độ ngẫu nhiên nhưng không thể biến một prompt đang học tủ thành prompt hiểu được các ca loại trừ đa hợp đồng chưa từng thấy.
> - **Cú lừa ở D:** Đổ lỗi cho few-shot và tiếp tục chấm trên *chính 60 ca cũ* bỏ qua hoàn toàn nguyên nhân gốc là thiếu Held-Out Test Set.

### Practice Q2 — Building a Safe CI/CD Test Harness for a Tool-Using Agent
You are architecting the automated CI/CD evaluation harness for a Claude customer-operations agent that can query order history, issue partial refunds, and trigger replacement shipments via MCP tools. Releases happen three times per week, and stakeholders require proof that prompt or model updates neither introduce flaky multi-step behavior nor corrupt customer records during testing.

Which test harness design best satisfies these engineering and reliability requirements?
- **A.** Run the agent against mocked tool stubs in a resettable sandbox, gate multi-trial pass^k consistency and per-stratum thresholds, and run fast smoke tests on PRs plus full suites pre-release.
- **B.** Connect CI to a read-only production replica while pointing refund and shipment tools to live staging endpoints, running one trial per case at temperature 0 to stay under five minutes.
- **C.** Score only Claude's final natural-language summary with an LLM-as-a-Judge in CI without invoking tools, avoiding tight coupling between the evaluation harness and backend API schemas.
- **D.** Record 500 static production transcripts and replay single-turn Claude outputs offline with exact-match checks, skipping multi-turn agent execution to avoid nondeterministic CI failures.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Đáp ứng đủ mọi trụ cột của Agent Test Harness: (1) **Mocked tool stubs + sandbox state reset** đảm bảo không làm hỏng dữ liệu thật và không bị ô nhiễm trạng thái giữa các test; (2) chạy **đa lượt (`k = 3–5`) và khóa cổng bằng `pass^k`** để bắt hành vi chập chờn (flaky); (3) **phân tầng tốc độ CI** (smoke nhanh trên PR, full suite trước release) kèm ngưỡng hồi quy từng phân tầng.
> - **Cú lừa ở B:** Gọi thẳng live staging vendor cho lệnh hoàn tiền/giao hàng dễ gây trạng thái bẩn không tái lập được, và **chỉ chạy 1 lượt ở `temp = 0`** vẫn không phát hiện được lỗi chập chờn đa bước của agent!
> - **Cú lừa ở C:** Không chạy tool và không kiểm tra tham số gọi tool sẽ bỏ lọt hoàn toàn lỗi agent gọi sai số tiền hoàn hoặc sai mã đơn hàng.
> - **Cú lừa ở D:** Chỉ replay 1 lượt tĩnh bằng exact-match không kiểm tra được chuỗi suy luận đa bước, phục hồi lỗi tool hay thay đổi trạng thái của agent.

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Previous: [[Lesson 4.1 - Defining Evaluation Metrics]]
- Next: [[Lesson 4.3 - A-B Tests and Iteration]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
