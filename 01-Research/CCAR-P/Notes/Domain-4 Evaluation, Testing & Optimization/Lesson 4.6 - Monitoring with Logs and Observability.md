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
  - lesson-4-6
---

# Lesson 4.6: Monitoring with Logs and Observability
*Giám sát Hệ thống với Logs, Traces & Observability*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Explain why traditional APM (`200 OK`, CPU, latency) misses **Silent Semantic Degradation** in Claude applications. *(Hiểu tại sao APM truyền thống mù trước suy giảm chất lượng ngữ nghĩa âm thầm)*
> 2. Design **structured distributed traces (Traces & Spans)** with immutable version tags (`model_snapshot_id`, `prompt_version`, `index_version`). *(Thiết kế Distributed Tracing có gắn phiên bản bất biến cho mọi tầng)*
> 3. Detect **production drift and anomalies** using **sampled async online evals** and leading operational indicators without blocking live traffic. *(Phát hiện drift và bất thường bằng đánh giá mẫu bất đồng bộ ngoài luồng chính)*
> 4. Enforce **privacy-safe observability** (PII redaction before persistence, RBAC, retention TTL) and close the **Production → Golden Dataset flywheel**. *(Bảo vệ PII trong log và khép kín vòng lặp đưa lỗi production về Golden Dataset)*

---

## 1. Why Standard APM Is Blind to LLM Failures — Tại sao APM Truyền thống Chưa Đủ?

Trong phần mềm truyền thống, `HTTP 200 OK` + độ trễ `1.1s` có nghĩa là hệ thống đang khỏe mạnh. Trong hệ thống Claude production, một request vẫn có thể trả về **`200 OK` trong 1.1 giây** trong khi:
- Đang bịa số liệu chính sách vì RAG vừa nạp nhầm tài liệu hỏng (**Corpus Drift**);
- Đang từ chối 35% câu hỏi hợp lệ sau một bản cập nhật prompt mới (**Over-Refusal Spike**);
- Tỷ lệ Prompt Cache Hit đột ngột rớt từ **92% → 0%** làm hóa đơn token tăng gấp 4 lần (**Silent Cost Anomaly**);
- Một agent đang lặp ngầm 9 bước tool trước khi trả về câu trả lời chung chung (**Runaway Agent Loop**).

Đây gọi là **Silent Semantic Degradation** — chỉ có thể phát hiện bằng **AI-Native Observability** gồm 3 trụ cột: **Structured Logs**, **Domain/Cost/Quality Metrics**, và **Distributed Traces**.

### Anatomy of an LLM Distributed Trace (OpenTelemetry Standard)
Mỗi yêu cầu người dùng gắn 1 **`trace_id`** duy nhất, phân rã thành các **Spans** nối tiếp/song song:
1. **Ingress & Guardrail Span:** Input PII redaction latency, prompt-injection classifier verdict.
2. **Retrieval & Rerank Spans:** Query rewritten text, retrieved `doc_ids`, top-k similarity scores, `index_version`.
3. **LLM Inference Spans:** `model_snapshot_id`, `prompt_version`, `input_tokens`, `output_tokens`, `cache_creation_tokens`, `cache_read_tokens`, `TTFT`, `TPOT`, `stop_reason` (`end_turn` vs. `max_tokens` vs. `tool_use`).
4. **Tool Execution Spans:** Tool name, redacted args, HTTP status/error code, retry count, tool latency.
5. **Post-Processing & Feedback Spans:** Schema validation pass/fail, output guardrail verdict, implicit/explicit user feedback (thumbs down, copy, regenerate, human handoff).

---

## 2. Production Observability & Continuous Improvement Flywheel — Vòng lặp Giám sát & Cải tiến

```mermaid
flowchart TD
    LIVE["Live Production Traffic<br/>(User Requests → Claude App)"] --> REDACT["Privacy Layer (Pre-Persistence)<br/>PII/PHI Redaction · Tokenization · Version Tagging"]
    REDACT --> TELEM["Structured Telemetry Store<br/>(Traces · Spans · Token/Cost Metrics · Stop Reasons)"]
    TELEM --> OPS["Real-Time Operational Alerts<br/>• P95 Latency / 429 / 5xx Spikes<br/>• Cache-Hit Drop (e.g. 90% → 0%)<br/>• Runaway Agent Step / Token Spike"]
    TELEM --> ASYNC["Sampled Async Online Evaluation<br/>(Out-of-Band · Zero User Latency Impact)<br/>5–10% Stratified Sample + 100% Thumbs-Down/Escalations"]
    ASYNC --> DRIFT{"Semantic Quality Drift or<br/>Refusal / Faithfulness Drop?"}
    DRIFT -->|"Yes"| TRIAGE["Root-Cause Triage via Trace Correlation<br/>(Group by prompt_version · model_id · index_version)"]
    TRIAGE --> FLY["Curate Anonymized Failed Traces<br/>→ Add to Golden Dataset Regression Suite"]
    FLY -->|"Re-Test in CI & Redeploy"| LIVE
```

---

## 3. Production Alerting & Drift Detection Matrix — Ma trận Cảnh báo & Phát hiện Drift

| Signal Category (Nhóm tín hiệu) | Concrete Leading Indicators (Chỉ báo sớm cụ thể)                                                                                                              | What It Usually Reveals (Thường phơi bày lỗi gì)                                                                                     |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Operational & Reliability**   | P95/P99 Latency, `429 Rate Limit` / `529 Overloaded`, `stop_reason = max_tokens` spike, Schema Validation Failure Rate                                        | Vỡ SLA, hết hạn mức TPM/RPM, output bị cắt cụt giữa chừng, cấu trúc JSON hỏng                                                        |
| **Token & Cost Anomalies**      | **Cache Hit Rate drop**, Tokens/Session spike, Average Agent Steps/Request jump                                                                               | Biến động lọt lên đầu System Prompt (cache-busting!), vòng lặp tool retry ngầm, tool trả JSON phình to                               |
| **Quality & Semantic Drift**    | **Sampled Async LLM-as-a-Judge** (Faithfulness / Helpfulness), **Refusal Rate** tăng/giảm đột biến, User Thumbs-Down / Regenerate / **Human Escalation Rate** | **Input/Data Drift** (chủ đề mùa vụ mới), **Corpus Drift** (tài liệu RAG cũ/hỏng), **Prompt/Tool Drift** (API nguồn đổi schema ngầm) |
| **Safety & Security**           | Prompt Injection detector triggers, Output PII-filter hits, Unauthorized Tool-Call blocks                                                                     | Tấn công thăm dò có chủ đích, cấu hình RBAC/filter bị hở                                                                             |

> [!caution] Critical Architecture Rule: Online Eval Must Be Asynchronous & Sampled!
> **KHÔNG BAO GIỜ** chặn luồng trả lời trực tiếp của người dùng để chờ Claude Opus LLM-as-a-Judge chấm điểm 100% lưu lượng (trừ lớp guardrail bảo mật/code siêu nhẹ vài mili-giây). Hãy đẩy trace vào hàng đợi **bất đồng bộ (async)** để chấm trên **mẫu trích phân tầng (VD: 5–10% traffic thường + 100% ca có thumbs-down / leo thang nhân viên)**.

---

## 4. Privacy-Safe Logging & Governance — Ghi Log An toàn & Tuân thủ

Ghi log để gỡ lỗi AI là **con dao hai lưỡi** trong môi trường doanh nghiệp (HIPAA, GDPR, PCI-DSS, SOC 2):
1. **Redact Before Persistence (Che/Ẩn danh TRƯỚC khi lưu):** Chạy bộ nhận diện và che PII/PHI/API secrets (email, SSN, số thẻ, hồ sơ bệnh án) **trước khi** payload chạm vào hệ thống log/observability bên thứ ba (Datadog, Langfuse, Splunk, CloudWatch).
2. **Least-Privilege Access (RBAC on Traces):** Chỉ nhóm được ủy quyền mới xem được nội dung prompt/response đã ẩn danh; tách biệt quyền xem metric tổng hợp với quyền xem nội dung hội thoại.
3. **Retention TTL & Right-to-Erasure:** Đặt thời hạn tự động xóa log (VD: 30–90 ngày) và hỗ trợ xóa theo yêu cầu người dùng (`user_id` mapping tách biệt).
4. **Immutable Version Correlation:** Mọi trace bắt buộc lưu đủ 4 khóa phiên bản: `model_snapshot_id`, `prompt_version`, `retrieval_index_version`, `app_release_sha` — nếu thiếu, bạn không thể biết đợt suy giảm chất lượng bắt đầu sau lần deploy nào!

---

## 5. Exam Keywords & Traps — Bẫy đề thi Bài 4.6

| Trap (Bẫy trong đề)                                                                                         | Why It Fails (Tại sao sai)                                                                   | Correct Mindset (Tư duy đúng)                                                                                                         |
| :---------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| **"Rely on HTTP 200 status codes, CPU usage, and P95 latency alerts to monitor AI health"**                 | Bỏ lọt hoàn toàn **Silent Semantic Degradation** (ảo giác, từ chối sai, RAG trả tài liệu cũ) | Bổ sung **Sampled Async Online Evals**, theo dõi `stop_reason`, refusal rate, schema errors & user escalation rate                    |
| **"Insert a synchronous Opus LLM-as-a-Judge before returning every answer to catch drift in real time"**    | Cộng thêm 2–4 giây độ trễ, tăng gấp đôi chi phí và tạo thêm điểm lỗi trên đường live         | Chạy LLM-as-a-Judge **bất đồng bộ (out-of-band)** trên mẫu trích + tín hiệu hành vi; chỉ dùng guardrail nhanh/code trên đường đồng bộ |
| **"Log complete raw user prompts and retrieved medical/financial records to a shared debugging dashboard"** | Vi phạm nghiêm trọng **GDPR / HIPAA / PCI-DSS**, rò rỉ dữ liệu nhạy cảm vào kho log          | **PII/PHI Redaction trước khi ghi log** + phân quyền RBAC + TTL tự hủy                                                                |
| **"Wait for quarterly manual reviews to update the Golden Dataset"**                                        | Lỗi production tái diễn nhiều tháng và drift bị bỏ qua quá lâu                               | Khép kín **Observability → Golden Dataset Flywheel** liên tục từ các trace lỗi & escalation                                           |

---

## 6. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Detecting Silent Semantic Degradation Without Breaking Latency SLAs
A telecom provider operates a Claude Sonnet billing-support assistant handling 250,000 queries per day under a strict **2.2-second P95 latency SLA**. Over ten days, standard APM dashboards remain green (`99.98% HTTP 200`, P95 latency `1.6s`), yet call-center supervisors suddenly report that **human agent escalations jumped by 38%** because customers say the bot quotes outdated roaming tariffs. Post-incident review shows a silent ingestion job stalled two weeks ago, leaving stale tariff chunks in the vector index.

Which observability architecture would have detected this degradation rapidly **without violating the 2.2-second latency SLA**?
- **A.** Insert a synchronous Claude Opus fact-checking judge directly in the live request path to verify 100% of responses against live billing APIs before returning answers to customers.
- **B.** Tighten existing infrastructure APM alerting rules to page on-call engineers immediately whenever HTTP 5xx error rates exceed 0.1% or end-to-end P95 API latency climbs above 1.8 seconds.
- **C.** Disable automated RAG index refreshes and require billing support analysts to manually review 500 live chat transcripts every Friday afternoon to verify whether roaming tariffs stay current.
- **D.** Trace index_version and doc_ids via OpenTelemetry, alert on escalation and index-staleness spikes, run async sampled online evals on escalations, and add failures to the Golden Dataset.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Giải quyết triệt để **Silent Semantic Degradation** mà giữ nguyên SLA 2.2s: (1) gắn khóa phiên bản `index_version` + `doc_ids` trong **Distributed Trace** giúp khoanh vùng ngay thủ phạm là index cũ; (2) cảnh báo sớm trên **chỉ báo dẫn dắt** (tỷ lệ escalation tăng, độ trễ tươi mới của index); (3) chạy **Sampled Async Online Evaluation** hoàn toàn ngoài luồng live (0ms cộng thêm cho khách hàng!) và đưa trace lỗi về **Golden Dataset**.
> - **Cú lừa ở A:** Chèn Opus đồng bộ trên 100% của 250,000 request/ngày sẽ phá vỡ ngay lập tức SLA 2.2 giây và làm nổ ngân sách inference!
> - **Cú lừa ở B:** APM vẫn xanh (`99.98% 200 OK`, `1.6s`) trong suốt 10 ngày xảy ra sự cố — siết ngưỡng 5xx/latency không bao giờ bắt được lỗi dữ liệu cũ/ảo giác ngữ nghĩa!
> - **Cú lừa ở C:** Đợi chiều thứ Sáu mới đọc tay 500 bản ghi chậm hàng tuần so với tốc độ ảnh hưởng 250,000 khách hàng/ngày và bỏ qua hoàn toàn cảnh báo tự động về độ tươi của index.

### Practice Q2 — Building Privacy-Safe Observability & Cost-Anomaly Alerting in Healthcare
A healthcare technology company runs a multi-step Claude patient-intake agent subject to **HIPAA**. Last week, an unannounced deployment accidentally inserted a dynamic `request_timestamp` at line 1 of the system prompt and introduced a bug where a scheduling tool occasionally returned empty errors—causing Prompt Cache hit rate to plummet from **91% to 0%** and average agent steps per session to double from 2.4 to 5.1. Engineers say they could not debug the spike quickly because compliance blocked them from logging raw patient conversations.

Which observability design resolves both the **rapid root-cause debugging gap** and **HIPAA compliance**?
- **A.** Redact PHI pre-persistence into RBAC/TTL-governed OpenTelemetry traces with prompt_version, cache_read_tokens, and step_count metadata, plus alerts on cache drops and step spikes.
- **B.** Store full unredacted patient prompts and clinical intake payloads in a dedicated encrypted S3 bucket accessible to the entire engineering organization for 365 days for instant replay.
- **C.** Strip all telemetry except daily Anthropic billing totals and HTTP status codes so zero clinical text enters observability tools, using weekly invoice reviews to catch cost spikes.
- **D.** Move logging into Claude's system prompt by instructing the model to self-redact patient names and output a structured debug summary block inside every patient-facing response.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Cân bằng hoàn hảo giữa khả năng gỡ lỗi siêu nhanh và tuân thủ **HIPAA**: (1) **che/token hóa PHI trước khi lưu log** + RBAC + TTL bảo vệ tuyệt đối dữ liệu bệnh nhân; (2) metadata kỹ thuật không chứa PHI (`prompt_version`, `cache_read_tokens`, `step_count`, mã lỗi tool) kết hợp **cảnh báo bất thường cache-hit & step-count** sẽ báo động chỉ trong vài phút sau khi deploy lỗi!
> - **Cú lừa ở B:** Mã hóa ở tầng lưu trữ (S3 encryption) **không thay thế** cho nguyên tắc tối thiểu hóa PHI & RBAC — cho toàn bộ đội kỹ sư truy cập nguyên văn bệnh án trong 365 ngày là vi phạm nghiêm trọng nguyên tắc *Minimum Necessary* của HIPAA.
> - **Cú lừa ở C:** Chỉ nhìn hóa đơn cuối tuần sẽ làm lỗ tiền kéo dài cả tuần mà vẫn mù hoàn toàn không biết nguyên nhân do mất cache hay do vòng lặp tool.
> - **Cú lừa ở D:** Dựa vào lời nhắc trong prompt để AI tự ẩn danh PHI vừa **không đảm bảo 100% (xác suất)**, vừa làm rò rỉ thông tin debug ra giao diện bệnh nhân!

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Previous: [[Lesson 4.5 - Token, Latency and Cost vs Performance]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
