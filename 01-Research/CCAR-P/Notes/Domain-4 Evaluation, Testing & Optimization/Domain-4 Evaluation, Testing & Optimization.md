---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-01
exam_weight: 16%
tags:
  - type/note
  - topic/ccar-p
  - domain-4
  - evaluation
  - observability
---

# Domain 4: Evaluation, Testing & Optimization (16%)
*Đánh giá, Kiểm thử & Tối ưu hóa Hệ thống Claude (≈ 10 câu thi)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 4 (16%, ~10 questions)** is the third-largest domain in CCAR-P and the backbone of production engineering discipline. It tests whether you can **prove** a Claude system works before launch, **diagnose** why it fails in multi-layer architectures (retrieval vs. context vs. generation vs. tools), **optimize** latency/token cost without silently breaking accuracy, and **monitor** live behavior for semantic drift.
>
> **VI:** **Domain 4 (16%, khoảng 10 câu)** là xương sống kỹ thuật vận hành production. Đề thi KHÔNG hỏi bạn "thử chat thấy ổn là đẩy lên", mà kiểm tra tư duy **Eval-Driven Development**: thiết kế thang đo đúng bản chất bài toán, xây **Golden Dataset & CI/CD Test Harness**, thử nghiệm A/B có kiểm soát, **khoanh vùng đúng tầng lỗi** trước khi sửa prompt, tối ưu chi phí/độ trễ có đo kiểm và vận hành **Observability** để bắt lỗi suy giảm chất lượng âm thầm.

---

## 1. Core Architect Mindset — 6 Tư duy Cốt lõi của Domain 4

1. **No measurement, no change — eliminate "vibe-check" engineering.** *(Không có số đo thì không thay đổi — dẹp bỏ kiểm thử cảm tính)*
   - Mọi thay đổi về model snapshot, system prompt, chunking hay tool schema đều phải đi qua **Golden Dataset** ngoại tuyến trước khi chạm vào lưu lượng người dùng thật.
2. **Match the grader to the property being evaluated.** *(Chọn bộ chấm điểm khớp với tính chất cần đo)*
   - Ưu tiên **Code-based / Deterministic Graders** cho mọi thứ kiểm chứng được bằng luật cứng (JSON schema, regex, ID trích dẫn, gọi đúng tool); dùng **LLM-as-a-Judge** (có rubric rõ ràng và hiệu chỉnh với chuyên gia người thật) cho sắc thái ngữ nghĩa; dùng **Human SME** làm chuẩn vàng cho ca rủi ro cao.
3. **Isolate the failure layer before touching the prompt.** *(Khoanh vùng đúng tầng lỗi trước khi sửa prompt)*
   - Trong hệ thống RAG hay Agent, phần lớn lỗi "Claude trả lời sai" thực chất xuất phát từ **tầng Ingestion, Retrieval (không tìm ra tài liệu), Context tràn/nhiễu, hoặc Tool Schema mơ hồ** — sửa prompt hoặc nâng cấp lên Opus sẽ không bao giờ chữa được lỗi truy xuất!
4. **Change one variable at a time & defend against overfitting.** *(Chỉ đổi 1 biến mỗi lần & chống học tủ tập eval)*
   - Muốn biết hiệu quả thật sự đến từ đâu, không bao giờ đổi đồng thời model + prompt + chunking. Luôn giữ **Held-Out Test Set** tách biệt với tập Dev để tránh "tối ưu quá khớp" trên vài chục câu mẫu quen mặt.
5. **Profile token & latency bottlenecks before cutting model quality.** *(Đo nút thắt token & độ trễ trước khi hạ cấp model)*
   - Luôn khai thác các đòn bẩy **không rủi ro chất lượng** trước (**Prompt Caching, Streaming, Parallel Tool Calls, Output Conciseness, Batch API cho tác vụ bất đồng bộ**), sau đó mới xét đến **Model Routing** có kiểm chứng eval.
6. **HTTP 200 OK does not mean AI quality is healthy.** *(HTTP 200 OK không có nghĩa chất lượng AI đang ổn)*
   - Hệ thống LLM có thể trả về `200 OK` trong 1 giây nhưng lại ảo giác hàng loạt hoặc từ chối nhầm khách hàng (**Silent Semantic Degradation**). Cần kết hợp **Structured Distributed Tracing**, **PII-safe Logging**, **Sampled Online Evals** và đưa lỗi production quay ngược về **Golden Dataset** thành bài test hồi quy vĩnh viễn.

---

## 2. Lesson-by-Lesson Map (4.1 – 4.6) — Bản đồ 6 Bài học

| Lesson | Topic (EN) | Nội dung trọng tâm (VI) |
| :--- | :--- | :--- |
| **4.1** | [[Lesson 4.1 - Defining Evaluation Metrics]] | 4 trụ cột metric (Quality, Faithfulness, Efficiency, Safety), hệ phân cấp 3 tầng Grader (Code → LLM-as-a-Judge → Human), bẫy thiên kiến Judge & hiệu chỉnh Cohen's Kappa, `pass@k` vs. `pass^k` |
| **4.2** | [[Lesson 4.2 - Eval Datasets and Test Harnesses]] | Cấu trúc phân tầng Golden Dataset (Happy / Edge / Adversarial / Prod Regressions), tách Dev vs. Held-Out Test, synthetic data có kiểm duyệt, CI/CD Eval Harness, sandbox & mock tools cho Agent |
| **4.3** | [[Lesson 4.3 - A-B Tests and Iteration]] | Luồng Offline Eval → Shadow Mode → Canary → Live A/B, cô lập từng biến, sticky user/session bucketing, statistical power, primary vs. guardrail metrics |
| **4.4** | [[Lesson 4.4 - Diagnosing Claude System Failures]] | Phân rã 5 tầng lỗi (Ingestion → Retrieval → Context → Generation → Tool/Orchestration), quy trình khoanh vùng nguyên nhân gốc từ trace, Error Taxonomy & ưu tiên Pareto |
| **4.5** | [[Lesson 4.5 - Token, Latency and Cost vs Performance]] | Kinh tế token (Output ≈ 5× Input, Cache Read -90%, Batch -50%), giải phẫu độ trễ (TTFT, TPOT, P95/P99), thang đòn bẩy tối ưu an toàn trước — rủi ro sau, bẫy Streaming & Semantic Cache |
| **4.6** | [[Lesson 4.6 - Monitoring with Logs and Observability]] | OpenTelemetry Distributed Traces & Spans cho LLM, phát hiện Silent Degradation & Drift, sampled online eval bất đồng bộ, cảnh báo vòng lặp agent / tụt cache hit, bảo mật PII trong log |

```mermaid
flowchart TD
    M["4.1 Define Evaluation Metrics<br/>Quality · Faithfulness · Latency · Cost · Safety"] --> D["4.2 Build Golden Dataset & CI/CD Harness<br/>Stratified Cases · Held-Out Set · Mocked Tools"]
    D --> AB["4.3 Controlled Iteration & A/B Tests<br/>Offline Gate → Shadow → Canary → Live A/B"]
    AB --> DIAG["4.4 Diagnose System Failures<br/>Isolate Retrieval vs. Context vs. Generation vs. Tools"]
    DIAG --> OPT["4.5 Optimize Token, Latency & Cost<br/>Profile First · Caching · Parallelism · Routing"]
    OPT --> OBS["4.6 Production Logs & Observability<br/>Traces · PII Redaction · Drift & Online Eval"]
    OBS -->|"Convert Prod Failures into<br/>Permanent Regression Cases"| D
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 4

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Scores high on 30 dev prompts, but fails badly after launch"* | **Prompt Overfitting / Missing Held-Out Test Set** — cần tách riêng tập Dev và tập Held-Out Test phân tầng. |
| *"LLM-as-a-Judge consistently prefers longer answers / Option A"* | **Verbosity Bias & Position Bias** — sửa bằng rubric tiêu chí rõ ràng, đảo vị trí cặp A/B (position swapping) và hiệu chỉnh với Human SME. |
| *"Agent passes 1 test run in staging, but fails randomly in production"* | **Non-Determinism & Single-Trial Blindspot** — chạy đa lượt (`k = 3–5`) và đo **`pass^k`** (nhất quán mọi lượt) thay vì chỉ `pass@1`. |
| *"Team upgraded model, rewrote prompt, and changed chunk size at once; accuracy dropped"* | **Confounded Experiment** — tách từng biến độc lập, quay về baseline và kiểm chứng từng thay đổi riêng trên Golden Dataset. |
| *"RAG answers are fluent and well-formatted, yet factually wrong on SKU codes"* | **Retrieval Failure vs. Generation Failure** — kiểm tra trace xem tài liệu chứa mã SKU có nằm trong top-k hay không trước khi sửa prompt; bổ sung Hybrid Search (BM25 + Vector). |
| *"Backend sync API times out at 8s; team proposes enabling SSE Streaming"* | **Streaming Misconception Trap** — Streaming chỉ giảm **perceived TTFT** cho UI người dùng, KHÔNG rút ngắn tổng thời gian E2E để trả payload JSON đồng bộ! |
| *"Latency P50 is 1.1s, but users complain the system feels slow and unpredictable"* | **Tail Latency Blindspot (P95 / P99)** — kiểm tra P95/P99, vòng lặp retry ẩn, tool gọi tuần tự hoặc các ca escalation kéo dài đuôi phân phối. |
| *"API returns 200 OK with low latency, yet customer escalations doubled this week"* | **Silent Semantic Degradation / Drift** — thiết lập **Sampled Async Online Evaluation** + gắn nhãn `prompt_version` / `index_version` trong trace. |
| *"Support engineers want full raw prompts logged to Splunk for fast debugging"* | **PII / Sensitive Data Leakage in Logs** — bắt buộc **PII Redaction / Masking** trước khi ghi log, áp dụng RBAC và TTL lưu trữ. |

---

## 4. Common Domain 4 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Using BLEU / ROUGE or exact string match for open-ended RAG answers** | Không đo được độ trung thực ngữ nghĩa (một câu bịa số vẫn có thể có ROUGE cao) | Dùng **Rubric-based LLM-as-a-Judge** (đã hiệu chỉnh với người) + kiểm tra citation bằng code |
| **2** | **Running synchronous Opus LLM-as-a-Judge in the live request path** | Cộng thêm 2–4 giây độ trễ và đội chi phí gấp đôi trên mọi request | Chạy Online LLM-as-a-Judge **bất đồng bộ trên mẫu trích (sampled async)** ngoài đường xử lý chính |
| **3** | **Rewriting system prompts or upgrading to Opus to fix a RAG retrieval bug** | Model giỏi đến mấy cũng không thể bịa ra tài liệu không có trong context | Luôn kiểm tra **Retrieval Recall@k** trong trace trước; sửa chunking / hybrid search / reranking |
| **4** | **Testing agent changes directly against live production tools/APIs** | Gây tác dụng phụ thật (ghi sai DB, gửi email nhầm, trừ tiền) và không tái lập được trạng thái | Dùng **Sandboxed / Mocked Tool Harness** với trạng thái khởi tạo sạch giữa các lần chạy |
| **5** | **Randomizing A/B traffic per-request in a multi-turn chat app** | Người dùng nhảy qua nhảy lại giữa variant A và B trong cùng hội thoại → hỏng UX & nhiễu số liệu | Dùng **User-level hoặc Session-level Sticky Bucketing** |
| **6** | **Enabling Semantic Caching globally across multi-tenant / personalized queries** | Nguy cơ **rò rỉ dữ liệu giữa các tenant** hoặc trả kết quả cũ cho dữ liệu biến động theo thời gian | Chỉ cache dữ liệu công khai / bất biến hoặc **khóa chặt cache key theo `tenant_id` + quyền RBAC + TTL** |
| **7** | **Using only synthetic LLM-generated data as the sole Golden Dataset** | Tạo vòng lặp tự củng cố điểm mù của chính model (*synthetic echo / distribution mismatch*) | Lấy nòng cốt từ **log production thực tế (đã ẩn danh)** + dữ liệu tổng hợp **bắt buộc có Human SME duyệt** |

---

## 5. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 4.1 - Defining Evaluation Metrics]]
  - [[Lesson 4.2 - Eval Datasets and Test Harnesses]]
  - [[Lesson 4.3 - A-B Tests and Iteration]]
  - [[Lesson 4.4 - Diagnosing Claude System Failures]]
  - [[Lesson 4.5 - Token, Latency and Cost vs Performance]]
  - [[Lesson 4.6 - Monitoring with Logs and Observability]]
- Previous Domain: [[Domain-3 Integration]]
- Next Domain: [[Domain-5 Governance, Safety & Risk Management]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
