---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-5 Governance, Safety & Risk]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-5
  - lesson-5-1
---

# Lesson 5.1: Guardrails and Safety Controls
*Hàng rào An toàn & Kiểm soát Bảo vệ Nhiều lớp*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Architect **Defense-in-Depth Guardrails** spanning Input, Model/Prompt, Tool Execution, and Output layers rather than relying on a single checkpoint. *(Thiết kế hệ thống phòng thủ nhiều lớp từ Đầu vào → Model → Tool → Đầu ra)*
> 2. Select the right enforcement mechanism (**Deterministic Rules**, **Specialized Classifiers**, or **LLM-as-a-Judge**) based on accuracy, determinism, cost, and latency SLA. *(Chọn đúng cơ chế thực thi theo độ tất định, độ trễ và chi phí)*
> 3. Apply **Fail-Closed vs. Fail-Open** failure modes and **Shadow Mode → Canary → Enforce** rollout practices to balance safety with False Positive Rate (FPR). *(Áp dụng Fail-Closed/Fail-Open và lộ trình triển khai Shadow Mode để kiểm soát tỷ lệ chặn nhầm)*

---

## 1. Defense-in-Depth Guardrail Architecture — Kiến trúc Phòng thủ Nhiều lớp

Trong hệ thống Claude chuẩn doanh nghiệp, **không một lớp bảo vệ đơn lẻ nào là hoàn hảo**: Prompt có thể bị tiêm lệnh, classifier có tỷ lệ bỏ sót (False Negative), và regex không hiểu ngữ nghĩa tinh vi. Do đó, kiến trúc sư phải đặt **4 lớp kiểm soát độc lập** xung quanh vòng đời một yêu cầu:

```mermaid
flowchart TD
    USR["User Input + Retrieved Context"] --> L1["LAYER 1: Input Guardrails (Pre-Model Gateway)<br/>AuthN/AuthZ · PII/PHI Scrubbing · Injection Classifier · Size/Rate Limits"]
    L1 -->|"Blocked / Redacted"| SAFE1["Safe Refusal / Escalation + Audit Log"]
    L1 -->|"Validated"| L2["LAYER 2: Model & Prompt Controls<br/>System Policy · XML Data Isolation · Constitutional Safety Alignment"]
    L2 -->|"Tool Call Requested"| L3["LAYER 3: Tool & Action Guardrails (Deterministic Code)<br/>Tool Allow-List · Schema Validation · RBAC / Scoped Creds · HITL Gate"]
    L3 -->|"Tool Result (Sanitized)"| L2
    L2 -->|"Draft Response"| L4["LAYER 4: Output Guardrails (Post-Model)<br/>PII Leak Check · Grounding/Citation Verify · Toxicity/Policy Classifier · JSON Schema"]
    L4 -->|"Fail-Closed on Error/Violation"| SAFE2["Fallback Message / Human Escalation + Alert"]
    L4 -->|"Passed"| OUT["Delivered Response + Scrubbed Telemetry"]
```

### Breakdown of the 4 Layers — Chi tiết 4 Lớp Kiểm soát
1. **Layer 1 — Input Guardrails (Cổng vào trước khi chạm Model):**
   - Lọc/token hóa **PII/PHI** trước khi dữ liệu rời biên mạng tổ chức.
   - Chặn yêu cầu ngoài phạm vi (*off-topic*), kiểm tra giới hạn token/tần suất (*rate limit*), quét mẫu **prompt injection** cơ bản, và ép lọc **RBAC/ACL ở tầng truy xuất RAG** (đảm bảo model không bao giờ thấy tài liệu người dùng không có quyền đọc).
2. **Layer 2 — Model & Prompt Controls (Kiểm soát trong Model — Soft Layer):**
   - Kết hợp lớp an toàn nội tại của Claude (*Constitutional AI / refusal training*) với **System Prompt chuẩn hóa**, tách dữ liệu không tin cậy bằng **thẻ XML** (`<user_query>`, `<retrieved_docs>`), và quy định rõ hành vi từ chối/chuyển tiếp (*graceful refusal*).
3. **Layer 3 — Tool & Execution Guardrails (Cổng thực thi Tool — Hard Layer):**
   - Nằm hoàn toàn ở **MCP Server / Backend Code** ngoài model: áp dụng **Least Privilege** (chỉ cấp đúng tool cần thiết, ưu tiên read-only), kiểm tra chặt tham số JSON Schema, giới hạn ngân sách/ngưỡng tác động (*e.g., max refund ≤ $500*), và bật cổng **HITL** cho hành động không thể đảo ngược.
4. **Layer 4 — Output Guardrails (Hậu kiểm trước khi trả Người dùng):**
   - Kiểm tra rò rỉ dữ liệu nhạy cảm/PII tái sinh, đối chiếu **citation ID có thật trong ngữ cảnh RAG**, xác thực cấu trúc JSON/schema, và chạy bộ phân loại chính sách (độc hại, tư vấn y tế/pháp lý bị cấm, nói xấu đối thủ).

---

## 2. Choosing the Right Guardrail Mechanism — Chọn Đúng Cơ chế Thực thi

> [!important] CCAR-P Latency & Determinism Rule — Nguyên tắc Chọn Bộ lọc
> **EN:** Always push checks to the **fastest, most deterministic layer** that can reliably enforce them. Use **deterministic code** for structure, permissions, and exact patterns; **specialized lightweight classifiers** for semantic safety/PII/injection at low latency; and **LLM-as-a-Judge** sparingly for nuanced policy audits or async monitoring.
>
> **VI:** Luôn đẩy kiểm soát về tầng **nhanh nhất và tất định nhất** có thể giải quyết bài toán. Đừng lôi một model LLM nặng ra làm công việc mà code/regex hoặc classifier vài chục mili-giây làm tốt hơn gấp nhiều lần!

| Mechanism (Cơ chế) | Determinism (Độ tất định) | Typical Latency (Độ trễ) | Strengths (Điểm mạnh) | Limitations (Hạn chế) | Best Fit (Phù hợp nhất) |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Deterministic Code / Rules / Regex / RBAC** | **100% Hard** | < 5 ms | Không thể bị jailbreak, chi phí gần bằng 0, kiểm toán rõ ràng | Không hiểu ngữ cảnh ngữ nghĩa hoặc từ lóng ẩn dụ | Schema JSON, RBAC/ACL, giới hạn số tiền, tool allow-list, regex SSN/CC cơ bản |
| **Dedicated ML Classifiers** *(PII NER, Toxicity, Injection)* | Probabilistic (High stability) | 15–80 ms | Nhanh, rẻ, chạy song song tốt, bắt được thực thể ngữ cảnh (tên người, địa chỉ) | Có False Positive / False Negative; cần hiệu chỉnh ngưỡng (*threshold*) theo domain | Lọc PII/PHI ngữ cảnh, phát hiện prompt injection, phân loại chủ đề cấm |
| **LLM-as-a-Judge Guardrail** *(e.g., Haiku / Guard Model)* | Probabilistic | 200–1,500+ ms | Hiểu ngữ nghĩa phức tạp, đánh giá bám nguồn (*faithfulness*) và chính sách tinh vi | Tốn token, tăng độ trễ đầu cuối, chính bộ judge cũng có thể bị injection nếu thiết kế ẩu | Kiểm tra tuân thủ chính sách phức tạp ở luồng chịu được độ trễ, hoặc **hậu kiểm bất đồng bộ (async audit)** |
| **Prompt-Level Instructions** *(System Prompt)* | **Soft Only** | 0 ms extra | Dễ chỉnh sửa, định hình văn phong và cách từ chối tự nhiên | Không đảm bảo cứng trước tấn công chủ đích | Văn phong thương hiệu, quy tắc từ chối lịch sự, lớp bổ trợ (*không bao giờ đứng một mình*) |

---

## 3. Operationalizing Guardrails: Failure Modes & Safe Rollout — Vận hành An toàn

### A. Fail-Closed vs. Fail-Open Policy — Xử lý khi Guardrail gặp sự cố
Khi dịch vụ guardrail bên ngoài bị **timeout, lỗi mạng, hoặc quá tải**, kiến trúc bắt buộc phải định nghĩa sẵn hành vi mặc định:
- **Fail-Closed (Default-Deny — Lỗi là Chặn):** Bắt buộc cho **mọi luồng rủi ro cao** (PII/PHI, tuân thủ tài chính/y tế, kiểm tra quyền gọi tool thay đổi dữ liệu). Nếu guardrail lỗi → **chặn yêu cầu/output**, trả thông báo an toàn chuẩn và bắn cảnh báo PagerDuty/SRE.
- **Fail-Open (Lỗi vẫn Cho qua + Ghi log):** Chỉ chấp nhận cho các kiểm tra **rủi ro thấp về trải nghiệm/văn phong** (VD: bộ kiểm tra giọng điệu marketing nhẹ) khi tính sẵn sàng (availability) quan trọng hơn rủi ro nhỏ, **kèm cảnh báo ngay lập tức** và hậu kiểm bất đồng bộ.

### B. Rollout Strategy: Shadow Mode → Canary → Enforce — Tránh "Chặn nhầm" Production
Một lỗi kinh điển trong thực tế lẫn đề thi là bật guardrail mới ở chế độ chặn cứng (*blocking*) ngay lập tức trên 100% lưu lượng, làm **False Positive Rate (FPR)** tăng vọt và chặn sạch yêu cầu hợp lệ của khách hàng:
1. **Offline Golden + Adversarial Eval:** Đo cả **FNR** (lọt tấn công trên bộ red-team) lẫn **FPR** (chặn nhầm câu hỏi hợp lệ trên bộ truy vấn thực tế).
2. **Shadow Mode (Observe / Log-Only):** Chạy guardrail song song trên lưu lượng thật nhưng **chưa chặn**; chỉ ghi log quyết định để kỹ sư hiệu chỉnh ngưỡng (*threshold tuning*) và phát hiện ngoại lệ theo thuật ngữ ngành (VD: thuật ngữ y khoa/an ninh mạng dễ bị classifier chung gắn nhầm cờ độc hại).
3. **Canary Enforcement:** Bật chặn trên 5–10% traffic hoặc nhóm người dùng nội bộ, theo dõi latency p95 và tỷ lệ khiếu nại.
4. **Full Enforcement + Continuous Drift Monitoring:** Triển khai toàn bộ kèm cảnh báo khi tỷ lệ chặn tăng đột biến hoặc tấn công kiểu mới xuất hiện.

### C. Streaming & Latency Budgeting — Kiểm soát Độ trễ khi Streaming
- Với ứng dụng streaming cho người dùng cuối, nếu chờ toàn bộ câu trả lời hoàn tất mới chạy output guardrail sẽ phá vỡ **TTFT (Time-to-First-Token)**; ngược lại, trả từng token chưa kiểm tra có thể làm lọt nội dung cấm trước khi kịp chặn!
- **Giải pháp chuẩn:** Chạy input guardrails **song song (parallel)** nếu có nhiều bộ lọc nhẹ; với output, dùng **chunked/sentence-buffered streaming** (đệm từng đoạn ngắn để quét nhanh) cho luồng rủi ro trung bình, hoặc chấp nhận **non-streaming full-output verification** cho luồng pháp lý/y tế/tài chính nơi an toàn quan trọng hơn TTFT.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 5.1

| Exam Trap (Bẫy) | Why It Fails (Tại sao sai) | Correct Architecture (Cách làm đúng) |
| :--- | :--- | :--- |
| **Single-layer guardrail (chỉ lọc đầu vào hoặc chỉ dùng System Prompt)** | Input sạch vẫn có thể dẫn đến ảo giác hoặc dữ liệu RAG độc hại kích hoạt output/tool sai lệch | Triển khai **Defense-in-Depth 4 lớp**: Input + Prompt/XML + Deterministic Tool Gate + Output |
| **Failing open when a PII/compliance guardrail times out** *(Để lọt nhằm giữ SLA uptime)* | Kẻ tấn công có thể cố tình gây quá tải bộ lọc (*DoS-to-bypass*) để vượt qua kiểm soát bảo mật | Bắt buộc **Fail-Closed** với mọi luồng bảo mật, PII/PHI và hành động rủi ro cao |
| **Enabling a generic third-party safety filter in hard-blocking mode on Day 1** | Gây **FPR cực cao** do nhầm thuật ngữ chuyên ngành (VD: *"kill process"*, *"drug dosage"*, *"terminate policy"*) | Chạy **Shadow Mode (Log-Only)** + hiệu chỉnh ngưỡng trên dữ liệu thật của domain trước khi chặn |
| **Putting an expensive LLM-as-a-Judge synchronously in front of every simple request** | Phá vỡ ngân sách chi phí và latency SLA p95 cho những việc regex/classifier xử lý trong < 50 ms | Dùng **tiered guardrails**: Deterministic/Classifier nhanh ở tuyến chính; LLM judge cho ca phức tạp hoặc async audit |
| **Enforcing guardrails only in the browser / frontend client** | Người dùng hoặc kẻ tấn công dễ dàng gọi thẳng API backend bỏ qua UI | Mọi guardrail cứng phải thực thi **server-side** tại API Gateway / Orchestrator / MCP Server |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Designing Multi-Layer Guardrails for a Financial Advisory Assistant
A wealth-management firm deploys a Claude-powered assistant that answers client portfolio questions using RAG over internal research reports and can execute read-only portfolio lookups plus a `submit_trade_order` tool. Compliance mandates that the system must **(1)** never send unmasked client tax IDs (SSNs) to external APIs, **(2)** never cite nonexistent research reports, and **(3)** never execute trades above $10,000 without explicit human advisor approval.

Which architecture best satisfies all three compliance requirements under a strict p95 latency budget?
- **A.** Add comprehensive compliance instructions to the System Prompt forbidding SSN exposure, ungrounded citations, and trades above $10,000, and run a secondary Claude Opus LLM-as-a-Judge synchronously on every response to verify all three rules before returning to the user.
- **B.** Deploy a frontend JavaScript validator to mask SSNs before submission, instruct Claude in the tool schema description not to call `submit_trade_order` over $10,000, and enable `temperature = 0` to prevent citation fabrication.
- **C.** Implement a server-side pre-model PII redaction/tokenization gateway to mask SSNs before calling Claude, enforce the $10,000 trade threshold and advisor approval gate deterministically inside the `submit_trade_order` backend/MCP server, and run a deterministic post-model citation validator verifying every cited `doc_id` against the retrieved RAG chunks.
- **D.** Fine-tune a dedicated model on compliant financial transcripts so it natively avoids SSN disclosure and unauthorized trade sizing, and rely on asynchronous post-call audits to flag and reverse any non-compliant trades or fabricated citations.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Tách chính xác từng yêu cầu về **đúng lớp tất định và nhanh nhất**: (1) Lọc/token hóa SSN ở **server-side gateway trước khi gọi API** để SSN không bao giờ rời khỏi biên mạng; (2) Chặn ngưỡng > $10,000 và yêu cầu duyệt người **tất định trong backend/MCP server** của tool; (3) Kiểm chứng `doc_id` bằng **code hậu kiểm đối chiếu trực tiếp với tập RAG chunks đã truy xuất** — vừa 100% tất định, vừa siêu nhanh cho SLA p95!
> - **Cú lừa ở A:** Hai lỗi chí mạng: (1) Nếu chỉ chặn SSN ở System Prompt/output thì SSN **đã bị gửi ra external API rồi** (vi phạm yêu cầu #1); (2) Chạy đồng bộ **Claude Opus judge** cho mọi truy vấn sẽ vỡ nát latency SLA p95 và chi phí, lại vẫn chỉ là xác suất cho ngưỡng tiền tệ!
> - **Cú lừa ở B:** Lọc SSN ở **frontend JS** có thể bị vượt qua nếu gọi thẳng API; ghi hạn mức $10,000 trong **tool description** chỉ là hướng dẫn mềm (prompt injection dễ dàng lừa vượt); và `temperature = 0` không ngăn được ảo giác citation.
> - **Cú lừa ở D:** Fine-tuning không tạo ra ranh giới bảo mật cứng (vẫn xác suất), và **hậu kiểm bất đồng bộ (async audit)** để "hủy giao dịch sau khi đã khớp lệnh" là quá muộn đối với hành động tài chính có rủi ro cao/khó đảo ngược!

### Practice Q2 — Guardrail Timeout Handling & Safe Production Rollout
An enterprise cybersecurity support portal integrates a new third-party prompt-injection and policy classifier in front of its Claude remediation assistant. Two issues arise in staging: **(1)** security terms like *"exploit payload"*, *"privilege escalation"*, and *"kill daemon"* trigger a 28% false-positive block rate, and **(2)** during load spikes, the classifier occasionally times out after 2 seconds. The assistant has access to internal ticketing and runbook-execution tools.

Which TWO architectural actions should the Solutions Architect take before production launch? *(Choose TWO.)*
- **A.** Configure the classifier gateway to fail-closed on timeouts for requests that can invoke runbook-execution tools—blocking tool execution or routing to a safe read-only fallback/human queue while emitting high-priority SRE alerts.
- **B.** Configure the classifier gateway to fail-open on timeouts so engineers always maintain 99.95% uptime during security incidents, relying on Claude's built-in refusal training as the primary safety net.
- **C.** Launch the classifier in hard-blocking mode on Day 1 for all users and rely on support tickets from blocked engineers to iteratively build an allow-list over the first month.
- **D.** Run the classifier first in shadow (log-only) mode against representative cybersecurity queries to calibrate domain-specific thresholds and add domain allow-rules/evaluation suites until False Positive Rate (FPR) and False Negative Rate (FNR) meet target gates before switching to enforcement.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answers / Đáp án đúng: A và D**
> - **Tại sao A & D đúng:** Với assistant có quyền gọi **runbook-execution tools** (tác động hệ thống thực), **A** đảm bảo nguyên tắc **Fail-Closed** khi bộ lọc an toàn bị timeout (không cho phép thực thi tool khi chưa qua kiểm tra, tránh lỗ hổng DoS-to-bypass, đồng thời có fallback an toàn + cảnh báo SRE). **D** giải quyết bài toán **28% FPR** do thuật ngữ ngành an ninh mạng bằng lộ trình chuẩn **Shadow Mode → đo FPR/FNR & hiệu chỉnh ngưỡng theo domain** trước khi bật chặn cứng.
> - **Cú lừa ở B:** **Fail-open** khi có tool thực thi runbook là lỗ hổng bảo mật nghiêm trọng — kẻ tấn công chỉ cần gây quá tải classifier là vô hiệu hóa hoàn toàn lớp bảo vệ đầu vào!
> - **Cú lừa ở C:** Bật chặn cứng ngay ngày đầu với tỷ lệ chặn nhầm 28% sẽ làm tê liệt đội vận hành an ninh mạng ngay trong sự cố thực tế và hủy hoại niềm tin người dùng vào hệ thống AI.

---

## 6. Related Links
- Parent Domain: [[Domain-5 Governance, Safety & Risk]]
- Previous: [[Domain-5 Governance, Safety & Risk]]
- Next: [[Lesson 5.2 - LLM Risks, Limits and Failure Modes]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
