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
  - domain-5
  - governance
  - safety
  - risk
---

# Domain 5: Governance, Safety & Risk (14%)
*Quản trị, An toàn & Quản lý Rủi ro AI (≈ 9 câu thi)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 5 (14%, ~9 questions)** tests your ability as a Claude Solutions Architect to design **defensible, compliant, trustworthy** enterprise AI systems—enforcing multi-layered guardrails outside the model, anticipating probabilistic LLM failure modes, placing Human-in-the-Loop (HITL) controls at high-blast-radius checkpoints, meeting regulatory frameworks (GDPR, HIPAA, FedRAMP), and ensuring measurable fairness and transparency.
>
> **VI:** **Domain 5 (14%, khoảng 9 câu)** kiểm tra tư duy **kiến trúc phòng thủ và tuân thủ chuẩn doanh nghiệp**: không bao giờ phó mặc an toàn cho một câu nhắc trong System Prompt, biết cách **cô lập rủi ro xác suất bằng kiểm soát tất định**, thiết kế **HITL theo tầng rủi ro** thay vì duyệt tay dàn trải, đáp ứng **GDPR / HIPAA / FedRAMP bằng ranh giới kiến trúc thực thụ**, và kiểm chứng công bằng – minh bạch bằng số liệu phân tách theo nhóm.

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Domain 5

1. **Enforce hard boundaries outside the model; fail closed on high risk.** *(Ép ranh giới cứng ngoài model; lỗi là chặn khi rủi ro cao)*
   - Prompt chỉ là lớp định hướng xác suất (*soft control*). Mọi yêu cầu bắt buộc về bảo mật, PII/PHI, phân quyền RBAC và hành động thay đổi trạng thái phải có **Code/Infra Guardrails** (Input → Model → Tool → Output) theo nguyên tắc **Defense-in-Depth**, và áp dụng **Fail-Closed** khi bộ lọc an toàn gặp sự cố ở luồng rủi ro cao.
2. **Design for probabilistic failure, not ideal behavior.** *(Thiết kế sẵn cho kịch bản model sai, không giả định hoàn hảo)*
   - LLM luôn tồn tại giới hạn cố hữu: **ảo giác (hallucination)**, **nịnh hót (sycophancy)**, **quá tự tin (miscalibration)**, **Indirect Prompt Injection** qua dữ liệu RAG/tool, và **Excessive Agency** khi trao quyền gọi tool quá rộng. Kiến trúc đúng là **giảm bán kính thiệt hại (blast radius)** và tách toán học/chính sách cứng ra khỏi LLM.
3. **Place HITL at irreversible checkpoints — never create a rubber-stamping queue.** *(Đặt con người ở điểm không thể đảo ngược — tránh bẫy duyệt tay hình thức)*
   - Bắt con người duyệt 100% output của AI sẽ gây **quá tải cảnh báo (alert fatigue)** và **duyệt ẩu (rubber-stamping)**, khiến độ an toàn còn tệ hơn tự động hóa có kiểm soát! Hãy phân tầng HITL theo **mức rủi ro, tính đảo ngược (reversibility) và độ tin cậy**, đồng thời nạp lại các ca con người sửa vào **Golden Dataset**.
4. **Compliance is an architectural boundary, not a legal footnote.** *(Tuân thủ là ranh giới hạ tầng, không phải điều khoản ghi cho có)*
   - **HIPAA** đòi hỏi **BAA** trên *toàn bộ chuỗi dịch vụ* chạm PHI + **Zero Data Retention (ZDR)** + tối thiểu hóa/ẩn danh dữ liệu; **GDPR** đòi hỏi **Data Residency**, xóa dữ liệu ngoài trọng số model (*externalized store cho Right to Erasure*) và giám sát người với quyết định tự động; **FedRAMP** đòi hỏi ranh giới đám mây được cấp phép chính thức (VD: GovCloud/Assured Workloads), không thể dùng endpoint thương mại thông thường.
5. **Measure fairness by subgroup and prove transparency with grounded evidence.** *(Đo công bằng theo từng nhóm con và minh bạch bằng bằng chứng kiểm chứng được)*
   - Chỉ xóa trường nhạy cảm (*giới tính, chủng tộc*) sẽ dính **bẫy biến đại diện (proxy variables)** như mã bưu chính hay tên trường. Đánh giá công bằng phải **phân tách theo nhóm (disaggregated evaluation)**; minh bạch phải công khai AI đang tương tác và xuất **trích dẫn/tiêu chí xác minh được** — tuyệt đối không coi nguyên văn Chain-of-Thought là lời giải thích pháp lý đáng tin cậy.

---

## 2. Lesson-by-Lesson Map (5.1 – 5.5) — Bản đồ 5 Bài học

| Lesson | Topic (EN) | Nội dung trọng tâm (VI) |
| :--- | :--- | :--- |
| **5.1** | [[Lesson 5.1 - Guardrails and Safety Controls]] | Defense-in-Depth 4 lớp (Input / Model / Tool / Output), Deterministic vs. Classifier vs. LLM-Judge guardrails, Fail-Closed vs. Fail-Open, triển khai Shadow Mode → Enforce |
| **5.2** | [[Lesson 5.2 - LLM Risks, Limits and Failure Modes]] | Phân loại rủi ro LLM (Hallucination, Sycophancy, Miscalibration, Indirect Prompt Injection, Data Exfiltration, Excessive Agency), giới hạn tính toán tất định, cách cô lập kiến trúc |
| **5.3** | [[Lesson 5.3 - Human-in-the-Loop Review]] | Phân tầng tự chủ & đặt cổng HITL theo blast radius/reversibility, chống Automation Bias & Rubber-Stamping, thiết kế giao diện duyệt kèm bằng chứng, vòng phản hồi vào Golden Dataset |
| **5.4** | [[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP]] | Ranh giới triển khai (Commercial API + ZDR vs. Bedrock/Vertex VPC/GovCloud), ma trận GDPR (Erasure, Residency, Art. 22) – HIPAA (BAA, Minimum Necessary, Audit) – FedRAMP (ATO, FIPS, Boundary), bài toán Logging vs. Privacy |
| **5.5** | [[Lesson 5.5 - Bias, Fairness and Transparency]] | Các nguồn thiên lệch, bẫy Proxy Variables (Fairness Through Unawareness), Disaggregated Eval & Counterfactual Testing, AI Disclosure, Model/System Cards, bẫy Unfaithful CoT |

```mermaid
flowchart TD
    IN["1. Input & Safety Controls (5.1)<br/>PII/PHI Scrubbing · Injection Gate · Fail-Closed Policy"] --> RISK["2. Risk & Failure Containment (5.2)<br/>XML Isolation · Least-Privilege Tools · Grounding"]
    RISK --> HITL["3. Risk-Tiered HITL Gate (5.3)<br/>Auto (Low Risk) vs. Conditional vs. Mandatory Human Approval"]
    HITL --> COMP["4. Regulatory Boundary (5.4)<br/>GDPR · HIPAA (BAA/ZDR) · FedRAMP · Scrubbed Audit Logs"]
    COMP --> FAIR["5. Fairness & Transparency Loop (5.5)<br/>Subgroup Evals · Grounded Citations · AI Disclosure · Feedback"]
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 5

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Safety classifier timed out on a clinical/financial workflow"* | **Fail-Closed (Default-Deny)** — chặn hoặc chuyển duyệt người, tuyệt đối không để lọt output chưa kiểm tra. |
| *"High false-positive rate blocking legitimate enterprise queries after enabling guardrails"* | **Shadow Mode (Log-Only) Rollout & Threshold Calibration** — đo FPR/FNR trước khi chuyển sang chế độ chặn cứng. |
| *"Hidden instructions inside a retrieved PDF / vendor email triggered an unauthorized API call"* | **Indirect Prompt Injection + Excessive Agency** — tách dữ liệu bằng XML + thu hẹp quyền tool (Least Privilege) + Deterministic Backend Gate/HITL. |
| *"Users blindly click Approve on 98% of AI-drafted outputs; errors still reach production"* | **Rubber-Stamping & Automation Bias** — bỏ duyệt 100% dàn trải; chuyển sang **Risk-Tiered / Exception-Based HITL** + kiểm toán chèn lỗi mẫu (seeded error audits). |
| *"Healthcare app sends patient notes to Claude; third-party observability SaaS logs full prompts"* | **HIPAA BAA Chain Violation & Minimum Necessary** — mọi dịch vụ chạm PHI (kể cả logging/observability) phải có BAA; phải ẩn danh/lọc PHI trước khi gửi và ghi log. |
| *"EU user invokes Right to Erasure; customer data was fine-tuned into model weights"* | **GDPR Art. 17 Architectural Violation** — không nhúng dữ liệu cá nhân vào trọng số model; giữ ở **RAG/DB bên ngoài** có mã tài liệu để xóa triệt để. |
| *"Federal agency requires FedRAMP High for a Claude workload"* | **Authorized Sovereign Cloud Boundary** — triển khai qua nền tảng đạt chứng nhận FedRAMP (VD: AWS Bedrock GovCloud / Vertex Assured Workloads), KHÔNG dùng API thương mại trực tiếp. |
| *"Overall screening accuracy is 95%, yet one demographic group faces 3x higher rejection"* | **Disaggregated Subgroup Evaluation & Proxy Leakage** — xóa cột giới tính/chủng tộc là chưa đủ; phải đo chỉ số công bằng theo nhóm con và kiểm tra biến đại diện. |
| *"Show raw Chain-of-Thought to customers as a legally auditable explanation"* | **Unfaithful CoT Trap** — CoT có thể hợp lý hóa hậu nghiệm (*post-hoc*) và rò rỉ prompt; hãy cung cấp **trích dẫn nguồn + bảng tiêu chí (rubric)** xác minh được. |

---

## 4. Common Domain 5 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Prompt-only safety rules (`"NEVER output PII or call delete_db"`)** | Rào chắn mềm mang tính xác suất, dễ bị jailbreak hoặc Indirect Prompt Injection vượt mặt | Áp dụng **Defense-in-Depth**: PII gateway trước API + Least-Privilege tool backend + Output guardrail |
| **2** | **Using an Opus LLM-as-a-Judge synchronously on every user turn for basic PII/regex checks** | Đội độ trễ (latency) và chi phí không cần thiết; vẫn mang tính xác suất cho lỗi có thể bắt tất định | Dùng **Deterministic Regex/NLP/Classifier nhẹ** cho PII & schema; chỉ dùng LLM judge ở luồng bất đồng bộ hoặc ca ngữ nghĩa tinh vi |
| **3** | **Requiring 100% human review on every AI output "for maximum safety"** | Tạo nút cổ chai vận hành và kích hoạt **rubber-stamping**, làm người duyệt mất cảnh giác với ca nguy hiểm thực sự | Phân tầng **Risk-Tiered HITL** (tự động hóa ca thấp có hậu kiểm mẫu; tập trung người vào ca rủi ro cao/không thể đảo ngược) |
| **4** | **Assuming Zero Data Retention (ZDR) + TLS automatically makes commercial API HIPAA/FedRAMP compliant** | ZDR chỉ xử lý khía cạnh lưu trữ; **HIPAA** bắt buộc có **BAA** trên cả chuỗi và **FedRAMP** bắt buộc ranh giới hạ tầng được cấp ATO | Xác minh đầy đủ pháp lý + hạ tầng: **BAA + VPC/PrivateLink + KMS/CMEK** (HIPAA) hoặc **GovCloud/FedRAMP-authorized endpoint** |
| **5** | **Removing protected attributes (`age`, `gender`, `race`) and declaring the model "unbiased"** | Bỏ qua **Proxy Variables** (ZIP code, văn phong, trường học) khiến thiên lệch vẫn tồn tại ngầm | Thực hiện **Disaggregated Subgroup Evals** + **Counterfactual Testing** + rubric chấm điểm khách quan |
| **6** | **Storing full unredacted prompts/responses in observability logs for "compliance auditing"** | Tự biến hệ thống log thành mỏ rò rỉ PII/PHI và không thể đáp ứng GDPR Right to Erasure | **Ẩn danh/token hóa PII trước khi log**, mã hóa tách kho lưu trữ có TTL, và giới hạn RBAC cho truy vết |

---

## 5. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 5.1 - Guardrails and Safety Controls]]
  - [[Lesson 5.2 - LLM Risks, Limits and Failure Modes]]
  - [[Lesson 5.3 - Human-in-the-Loop Review]]
  - [[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP]]
  - [[Lesson 5.5 - Bias, Fairness and Transparency]]
- Previous Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Next Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
