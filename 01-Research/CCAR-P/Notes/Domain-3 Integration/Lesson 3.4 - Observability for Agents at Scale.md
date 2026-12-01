---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-3 Integration]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-3
  - lesson-3-4
---

# Lesson 3.4: Observability for Agents at Scale
*Thiết kế Khả năng Quan sát (Observability) cho Agent ở Quy mô Lớn*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Explain why traditional web APM (HTTP 200, CPU, memory) misses **silent agent failures** (hallucinations, retrieval misses, tool retry storms, prompt regressions). *(Giải thích vì sao APM web truyền thống bị mù trước lỗi ngầm của agent)*
> 2. Design **OpenTelemetry (OTel) Distributed Tracing** across multi-step agent trajectories (LLM, Retrieval, Tool/MCP, Guardrail, and Subagent spans). *(Thiết kế distributed tracing bằng OTel cho toàn bộ chuỗi bước đi của agent)*
> 3. Track the right **Agent SLIs/Metrics** (task completion, tool error rate, step/loop count, tokens/cost per task, cache hit rate, online faithfulness). *(Chọn đúng các chỉ số đo lường cốt lõi cho agent)*
> 4. Scale observability safely using **async non-blocking export, PII redaction before ingestion, and Tail-Based Sampling**. *(Mở rộng observability an toàn bằng xuất log bất đồng bộ, che PII trước lưu trữ và lấy mẫu theo đuôi Tail-Based Sampling)*

---

## 1. Why Standard Web APM Fails for Agents — Tại sao APM Truyền thống Không Đủ?

Trong microservice truyền thống, một lỗi thường biểu hiện bằng **HTTP 500** hoặc crash tiến trình. Ngược lại, trong hệ thống Agent:
- Mọi request có thể trả về **HTTP 200 OK**, nhưng:
  - Agent bị **ảo giác số liệu** do retrieval trả về tài liệu cũ (silent quality failure).
  - Agent rơi vào **vòng lặp gọi tool thất bại 8 lần** trước khi bỏ cuộc → đốt gấp 10 lần token và đội P99 latency lên 25s.
  - Một thay đổi nhỏ ở prompt hoặc MCP schema làm **Prompt Cache hit rate rớt từ 88% xuống 0%** → hóa đơn API tăng vọt gấp 5 lần qua đêm.

### 4 Trụ cột Observability Chuẩn Production (The 4 Pillars)

| Pillar (Trụ cột)                               | What to Capture (Cần ghi lại gì?)                                                                                                                                                                                                                                         | Why It Matters (Giá trị thực chiến)                                                                                            |
| :--------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------- |
| **1. Distributed Traces** *(OTel GenAI Spans)* | `trace_id` thống nhất xuyên suốt các span con: `orchestrator` → `retrieval` (query, doc_ids, scores) → `llm_call` (model snapshot ID, prompt_version, input/output/cached tokens, TTFT, stop_reason) → `tool_call` (tool name, latency, status, error code) → `guardrail` | Tái hiện chính xác **toàn bộ quỹ đạo (trajectory)** để biết lỗi nằm ở Retrieval, Prompt, Tool hay Guardrail                    |
| **2. Structured Audit Logs**                   | Correlation ID, `tenant_id`, quyết định phê duyệt/từ chối (HITL / policy), phiên bản model & prompt — **ĐÃ SCRUB PII/SECRETS**                                                                                                                                            | Phục vụ kiểm toán tuân thủ (SOC2, HIPAA, GDPR) và điều tra sự cố bảo mật mà **không làm rò rỉ dữ liệu khách hàng vào kho log** |
| **3. Agent Metrics & Cost SLIs**               | **Quality:** Task completion, escalation/refusal rate, online eval faithfulness. **Reliability:** Tool error/retry rate, step-count P95, loop/max-step hit rate. **Efficiency:** Cost & tokens per completed task, Prompt Cache hit ratio, TTFT & P95 E2E                 | Cảnh báo sớm suy giảm chất lượng, bùng nổ chi phí hoặc hỏng cache trước khi khách hàng khiếu nại                               |
| **4. Online Eval & Feedback Loops**            | Kết nối trace production với **async LLM-as-a-Judge** (chạy trên mẫu) + tín hiệu người dùng (thumbs down, edits, reopen ticket) → tự động trích xuất ca lỗi vào **Golden Dataset**                                                                                        | Biến dữ liệu sự cố thực tế thành bộ test hồi quy để sửa lỗi tận gốc                                                            |

---

## 2. Scaling Telemetry Without Breaking Latency, Cost, or Privacy — Kiến trúc Telemetry Quy mô Lớn

```mermaid
flowchart TD
    AG["Agent Runtime<br/>(LLM · RAG · MCP · Guardrails)"] -->|"Non-blocking Async Buffer<br/>(Zero added user latency)"| COL["OpenTelemetry Collector"]
    COL --> SCRUB["1. PII & Secret Redaction Pipeline<br/>Mask SSN · cards · emails · tokens BEFORE storage"]
    SCRUB --> SAMP{"2. Tail-Based Sampler<br/>(Evaluate full trace at completion)"}
    SAMP -->|"100% Capture:<br/>Errors · High Latency (>SLA) ·<br/>Max-Step Loops · Guardrail Blocks ·<br/>Negative Feedback"| STORE["Trace & Audit Store<br/>(Hot debug + Compliance retention)"]
    SAMP -->|"1–5% Baseline Sample:<br/>Normal Healthy Traces"| STORE
    SCRUB -->|"100% Aggregated Counters"| MET["Metrics & Cost Dashboards<br/>(P95 Latency · Cache Hit % · $/Task · Tool Errors)"]
    STORE --> EVAL["Async Online Eval & Alerting<br/>(Drift detection · Feed failures → Golden Dataset)"]
```

### Head-Based vs. Tail-Based Sampling (Rất hay hỏi trong đề Scale!)
- **Head-Based Sampling** *(Lấy mẫu ngẫu nhiên 5% ngay lúc request bắt đầu)*: Rẻ và đơn giản, **NHƯNG sẽ vứt bỏ 95% các ca lỗi hiếm, vòng lặp tool, hoặc P99 latency spike!**
- **Tail-Based Sampling** *(Đợi trace kết thúc rồi mới quyết định giữ hay bỏ)*:
  - Giữ **100%** các trace có lỗi tool, vượt ngưỡng P95 latency, chạm giới hạn số bước (`max_steps`), bị guardrail chặn, hoặc có phản hồi tiêu cực.
  - Chỉ giữ **1–5%** các trace bình thường (healthy) làm mốc so sánh nền (baseline).
  - Kết hợp **100% aggregated metrics** (nhẹ, rẻ) để biểu đồ P95, tỷ lệ lỗi và chi phí token luôn chính xác tuyệt đối!

### 3 Quy tắc Sống còn Khi Thiết kế Telemetry
1. **Async / Non-Blocking Export:** Không bao giờ để lời gọi đẩy trace sang hệ thống observability chặn đường trả lời chính (critical path) của người dùng; dùng hàng đợi bất đồng bộ kèm drop-on-overload nếu backend log gặp sự cố.
2. **PII Redaction BEFORE Ingestion:** Không lưu raw prompt/response chứa thông tin y tế (PHI), thẻ thanh toán (PCI) hay token bí mật vào SaaS tracing bên thứ 3. Phải chạy bộ lọc/mã hóa PII **trước khi dữ liệu rời khỏi vùng tin cậy (VPC/collector)**.
3. **Version Tagging on Every Trace:** Mọi trace bắt buộc gắn **`model_snapshot_id`**, **`prompt_version`**, **`index_version`**, và **`tool_schema_version`** — nếu không, bạn không thể đối chiếu xem đợt sụt giảm chất lượng bắt đầu từ bản deploy nào!

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.4

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Enable 100% synchronous full-payload tracing to a third-party SaaS observability tool"** | Vướng cả 3 lỗi chí mạng: (1) tăng độ trễ đường sync, (2) vỡ ngân sách lưu trữ ở quy mô triệu request/ngày, (3) **tuồn PII/PHI thô ra bên thứ 3**! | Xuất **bất đồng bộ (async)** + **PII redaction trước ingestion** + **Tail-Based Sampling** |
| **"Use 2% Head-Based Sampling across all traces to cut observability costs by 98%"** | Vứt mất 98% các lỗi hiếm, tool loop và sự cố bảo mật mà đội vận hành cần điều tra nhất | Dùng **Tail-Based Sampling** (100% anomalies/errors + 1–5% healthy baseline) + 100% metrics tổng hợp |
| **"Monitor HTTP 5xx rate and Claude API latency; that's sufficient for agent health"** | Bỏ lọt hoàn toàn silent hallucinations, retrieval drift, prompt-cache busting và vòng lặp tool trả HTTP 200 | Theo dõi **end-to-end distributed spans** + agent SLIs (step count, tool retries, cache hit rate, online eval scores) |
| **"Log only the final user prompt and final Claude answer to save storage"** | Khi đáp án sai, không thể biết lỗi do **RAG không tìm thấy chunk**, **tool trả lỗi ẩn**, hay **Claude suy luận sai**! | Ghi nhận **mỗi bước trung gian thành một OTel span riêng** kèm ID tài liệu truy xuất và phiên bản prompt/model |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Diagnosing Silent Cost Spikes & Intermittent Agent Loops at Scale
A healthcare insurance assistant handles 800,000 queries/day using Claude Sonnet with RAG and 6 internal MCP tools. Standard APM dashboards show **99.98% HTTP 200 success**, yet monthly Claude API costs doubled in two weeks and support escalations rose 18%. Engineering currently logs only final HTTP status codes and average API latency, and uses 1% head-based sampling on raw application logs. Strict HIPAA rules prohibit storing unredacted patient PHI in external logging platforms.

Which observability architecture best enables rapid root-cause diagnosis while complying with HIPAA and controlling telemetry cost?
- **A.** Increase raw payload logging from 1% to 100% synchronously on the orchestrator and stream full prompts, tool payloads, and responses over TLS to an external SaaS tracing vendor.
- **B.** Switch to 10% uniform head-based sampling inside the VPC and record only the final user question and final Claude response to shrink storage volume within the network boundary.
- **C.** Run a synchronous Claude Opus LLM-as-a-Judge call after every user turn to score faithfulness and detect agent loops, writing only numeric scores to Prometheus so zero PHI is saved.
- **D.** Export version-tagged OpenTelemetry step spans asynchronously via an in-VPC PHI-redacting collector, compute 100% aggregated cost and loop metrics, and apply tail-based sampling.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Bao trọn 5 tiêu chuẩn vàng của observability quy mô lớn: (1) **OTel spans chi tiết từng bước** + gắn version tag để tách bạch lỗi retrieval vs. tool loop vs. cache bust, (2) **async export** không làm chậm user, (3) **in-VPC PII/PHI redaction trước khi lưu** (đạt chuẩn HIPAA), (4) **100% metrics tổng hợp** bắt ngay cost spike & cache hit drop, (5) **Tail-Based Sampling** giữ trọn 100% các ca loop/chậm/lỗi mà vẫn tiết kiệm chi phí lưu trữ!
> - **Cú lừa ở A:** Vừa vi phạm nghiêm trọng **HIPAA** (đẩy PHI thô ra ngoài dù có TLS — mã hóa đường truyền không giải quyết việc lưu PHI thô ở bên thứ 3!), vừa làm chậm người dùng vì ghi **đồng bộ (synchronously)** và vỡ chi phí lưu trữ 100% payload.
> - **Cú lừa ở B:** Head-based 10% vẫn vứt bỏ 90% ca bất thường hiếm gặp, và **chỉ log đầu vào/đầu ra cuối cùng** khiến đội ngũ mù tịt về bước trung gian nào (tool loop? cache miss? RAG miss?) gây tăng gấp đôi chi phí!
> - **Cú lừa ở C:** Gọi **Claude Opus đồng bộ** sau mọi lượt của 800,000 request/ngày vừa phá nát latency SLA vừa khiến hóa đơn API tăng gấp nhiều lần hơn nữa!

### Practice Q2 — Choosing High-Signal Telemetry & Alerting Rules *(Choose TWO)*
After rolling out a new prompt template and an updated MCP tool server for an enterprise IT helpdesk agent, ticket resolution quality drops sharply and P95 token consumption spikes 3× within two hours—even though error rates remain under 0.5%.

Which **TWO** observability practices would most directly help the on-call team detect and isolate this regression within minutes? *(Choose TWO)*
- **A.** Tag traces and metrics with prompt version, model snapshot ID, and tool schema version, alerting on version-sliced cache hit ratio, tool calls, and P95 tokens per task.
- **B.** Alert strictly on HTTP 5xx error rates and orchestrator pod CPU or memory utilization across cluster nodes to prevent on-call alert fatigue from non-deterministic LLM swings.
- **C.** Emit structured tool-call spans capturing tool names, retries, sanitized outputs, and stop reasons, linked by shared trace IDs to async online evaluation scores.
- **D.** Disable distributed trace correlation between the orchestrator and downstream MCP servers so each service tracks isolated P50 latency metrics without header propagation overhead.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A & C**
> - **Tại sao A đúng:** Gắn nhãn **version (`prompt_version`, `model_snapshot_id`, `tool_schema_version`)** + cảnh báo theo **cache hit ratio, số tool call/task và P95 tokens/task** giúp chỉ mặt đặt tên ngay trong vài phút rằng bản deploy mới vừa làm vỡ Prompt Caching hoặc kích hoạt vòng lặp tool!
> - **Tại sao C đúng:** Ghi span từng lần gọi tool (kèm retry, validation failure, `stop_reason`) nối chung `trace_id` với điểm online eval giúp thấy ngay sự sụt giảm chất lượng có nguyên nhân từ schema tool mới làm agent thử lại liên tục hay cắt cụt `max_tokens`.
> - **Cú lừa ở B:** Đề đã nêu rõ tỷ lệ lỗi HTTP vẫn `< 0.5%`! Chỉ dựa vào HTTP 5xx và CPU/RAM sẽ hoàn toàn **mù trước suy thoái chất lượng và tăng chi phí 3×**.
> - **Cú lừa ở D:** Bỏ `trace_id` correlation giữa orchestrator và MCP server sẽ chặt đứt dấu vết phân tán — không thể lần từ phiên agent tốn token sang lỗi tiềm ẩn bên trong MCP server (và P50 lại che giấu hoàn toàn P95 spike!).

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.3 - Accuracy vs Latency Trade-Offs]]
- Next: [[Lesson 3.5 - RAG Pipelines, Chunking and Indexing]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
