---
type: concept
topic: ccar-p
status: active
up: "[[Hub - CCAR-P]]"
created: 2026-11-26
aliases:
  - CCAR-P Glossary
  - Bảng thuật ngữ CCAR-P
tags:
  - type/concept
  - topic/ccar-p
  - glossary
  - terminology
---

# CCAR-P Glossary — Specialized Architecture & Exam Terms
*Từ điển Thuật ngữ Chuyên ngành CCAR-P (Song ngữ Anh – Việt — Đủ 7 Domain)*

> [!tip] How to Use This Glossary — Cách tra cứu nhanh
> Bấm `Ctrl+F` (hoặc mở **Outline** bên phải) để tìm nhanh mọi thuật ngữ xuất hiện trong tài liệu học và đề thi thử **CCAR-P (Claude Certified Architect – Professional)**.
> Cột 1 giữ **từ khóa tiếng Anh chuẩn đề thi**, cột 2 giải thích **nôm na dễ hiểu**, cột 3 chỉ rõ **tín hiệu chọn đáp án / bẫy cần né**.

## Quick Navigation — Mục lục 7 Domain
1. [[#1. Domain 1 — Solution Design & Architecture (17%)]]
2. [[#2. Domain 2 — Models, Prompting & Context Engineering (13%)]]
3. [[#3. Domain 3 — Integration (19%)]]
4. [[#4. Domain 4 — Evaluation, Testing & Optimization (16%)]]
5. [[#5. Domain 5 — Governance, Safety & Risk Management (14%)]]
6. [[#6. Domain 6 — Stakeholder Communication & Lifecycle Management (14%)]]
7. [[#7. Domain 7 — Developer Productivity & Operational Enablement (7%)]]

---

## 1. Domain 1 — Solution Design & Architecture (17%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Baseline ("Now")** | Quantitative measurement of current performance *before* Claude *(Mốc đo hiệu năng hiện tại trước khi dùng AI — VD: 14 phút/ticket, 8% lỗi)*. | Không có Baseline thì không chứng minh được hiệu quả ở Bước 5. |
| **Hard Constraints vs. Soft Preferences** | **Hard:** Non-negotiable rules (SLA, compliance, VPC, 0% math error). **Soft:** Optimizable goals (cheaper cost, nicer UX) *(Ràng buộc cứng vs. Mong muốn mềm)*. | **Luật vàng:** Hard Constraints **luôn phủ quyết** Soft Preferences. |
| **Scope (In-Scope / Out-of-Scope)** | Explicit boundary of what the system handles vs. escalates/rejects *(Ranh giới rõ hệ thống làm gì và KHÔNG làm gì)*. | Các ca Out-of-Scope (gian lận, tranh chấp thẻ) phải đẩy thẳng cho người. |
| **Fixed SOP** *(Standard Operating Procedure)* | Step-by-step checklist whose exact sequence is known and repeatable *(Quy trình chuẩn có thứ tự bước cố định)*. | Thấy **Fixed SOP** $\rightarrow$ chọn **Workflow (Code điều phối)**, **KHÔNG** chọn Autonomous Agent. |
| **Deterministic vs. Probabilistic** | **Deterministic:** Same input = 100% same output (Code, SQL, regex, RBAC, math). **Probabilistic:** Statistical output that can vary/err (LLMs) *(Tất định vs. Xác suất)*. | **Bẫy kinh điển:** Không bao giờ dùng Prompt/LLM để đảm bảo toán học, phân quyền hay tuân thủ cứng. |
| **Falsifiable & SMART Criteria** | Metrics that **can objectively fail** a test (**S**pecific, **M**easurable, **A**chievable, **R**elevant, **T**ime-bound) *(Tiêu chí đo được, có thể chứng minh Đạt hay Trượt)*. | Loại ngay các câu mơ hồ kiểu *"Improve user experience"*. |
| **SLA / SLO** | **SLA:** Formal contractual performance promise (*P95 < 2s, 99.9% uptime*). **SLO:** Tighter internal engineering target *(Cam kết dịch vụ & Mục tiêu nội bộ)*. | SLA chặt (`< 2s`) loại ngay chuỗi gọi tuần tự dài hoặc multi-agent loop. |
| **Latency / TTFT / P95** | **Latency:** Total response time. **TTFT:** Time-to-First-Token (*thời gian ra chữ đầu*). **P95:** Time under which 95% of requests finish *(phản ánh độ chậm đuôi)*. | Streaming cải thiện **TTFT**, nhưng phải cẩn thận nếu compliance bắt hậu kiểm trước khi hiện chữ. |
| **Message Batch API** | Asynchronous bulk API for thousands of non-real-time items at lower cost & higher throughput *(Xử lý lô offline giá rẻ)*. | **Cấm dùng** cho chat real-time; **luôn test prompt trên tập mẫu nhỏ trước** khi gửi lô lớn. |
| **Exponential Backoff with Jitter** | Progressive retry wait (`1s → 2s → 4s`) + random delay (**Jitter**) on `HTTP 429/529` *(Lùi thời gian thử lại + độ trễ ngẫu nhiên)*. | Ngăn hiệu ứng **Thundering Herd**; loại ngay đáp án *"retry mỗi 50ms"*. |
| **Circuit Breaker & Graceful Degradation** | Temporarily halting calls to a failing API and falling back safely to cached FAQs / search / humans *(Ngắt mạch & Hạ cấp êm)*. | Không treo app và không tự ý đổi sang model local chưa căn chỉnh lúc quá tải. |
| **Augmented LLM** | Single Claude call enhanced with Retrieval (RAG), Tools, or Memory *(Khối cơ bản nhất, 1 bước)*. | Luôn thử trước Workflow và Agent nếu 1 call giải quyết tốt. |
| **Composable Workflow Patterns (5 Core)** | **Prompt Chaining** *(nối tiếp có gate)* · **Routing** *(phân loại rẽ nhánh/chọn cỡ model)* · **Parallelization** (*Sectioning* giảm trễ / *Voting* tăng độ tin cậy) · **Orchestrator–Workers** *(chia việc động)* · **Evaluator–Optimizer** *(sinh & chấm lặp)*. | **Sectioning** thắng **Chaining** khi các việc độc lập và SLA thời gian gắt. |
| **Autonomous Agent & Bounded Execution** | LLM dynamically picks tools & loops; **Bounded Execution** enforces `max_iterations`, timeout, budget cap, minimal tool allow-list & HITL *(Agent tự chủ bắt buộc có điểm dừng)*. | Chỉ dùng khi không biết trước số bước + có phản hồi thật từ môi trường (chạy test/API). |
| **Coordinator–Subagent & Fan-Out / Fan-In** | Hierarchical lead agent delegating bounded tasks (**Coordinator**) or dispatching parallel workers then merging (**Fan-Out/Fan-In**) *(Mô hình đa agent)*. | Giữ các worker chạy song song ở chế độ **read-only** để tránh ghi đè dữ liệu. |
| **Context Bloat vs. Context Drift** | **Bloat:** One agent flooded with raw tool logs / 30+ tools. **Drift ("Telephone Game"):** Constraints lost across agent handoffs *(Phình ngữ cảnh vs. Trôi ngữ cảnh)*. | Khắc phục Bloat bằng tách subagent; khắc phục Drift bằng truyền ràng buộc bất biến dạng cấu trúc. |
| **Input/Output Contract & Failure Domain Isolation** | Strict JSON schema validated in code between stages so logs immediately show *which* stage broke *(Hợp đồng JSON & Cô lập miền lỗi)*. | Phá bỏ "Mega-Prompt", nhưng tránh **Over-Decomposition** (chia 7–10 call nối tiếp làm vỡ SLA). |
| **TCO** *(Total Cost of Ownership)* | Full lifecycle cost: API tokens + infra + data/RAG pipelines + eval maintenance + HITL labor + governance *(Tổng chi phí sở hữu)*. | **Bẫy:** Không bao giờ chỉ so sánh tiền token API để tính ROI. |
| **Shadow Mode (Dark Launch)** | Running Claude silently on live traffic alongside humans without showing users, proving accuracy vs. baseline with zero risk *(Chạy ngầm đối chiếu)*. | Bước đệm chuẩn giữa Offline Eval và Pilot HITL; tránh **Big-Bang Rollout**. |

---

## 2. Domain 2 — Models, Prompting & Context Engineering (13%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Model Tiering (Haiku / Sonnet / Opus)** | Matching task difficulty to model capability/speed/cost: **Haiku** (fast/cheap triage), **Sonnet** (balanced workhorse), **Opus** (deep complex reasoning) *(Phân tầng cỡ model)*. | Dùng **Routing** để đẩy câu dễ sang Haiku, câu khó sang Sonnet/Opus; **KHÔNG** hạ cấp toàn bộ nếu đề cấm giảm độ chính xác. |
| **Model Cascading vs. Model Routing** | **Routing:** 1-step dispatch directly to the right model tier. **Cascading:** Try cheaper model first, escalate to stronger model only if confidence/validation fails *(Định tuyến 1 bước vs. Leo thang nhiều bậc)*. | **Bẫy SLA:** Cascading cộng dồn độ trễ trên ca leo thang $\rightarrow$ tránh dùng nếu P95 latency SLA cực gắt! |
| **Prompt Caching (Prefix Ordering & Cache-Busting)** | Caching large **static prefixes** (Tools → System → Static Docs → Few-Shot → `cache_control`) to cut input cost (~90%) & TTFT *(Lưu đệm tiền tố tĩnh theo khớp chính xác)*. | Lựa chọn số 1 khi cần **giảm chi phí mà giữ 100% độ chính xác**. Đặt `timestamp`/`session_id` ở dòng 1 sẽ phá cache (hit = 0%)! |
| **Prompt Modules & Skills (Progressive Disclosure)** | **Modules:** Versioned reusable prompt blocks in Git. **Skills (`SKILL.md`):** On-demand domain playbooks loading only lightweight metadata upfront, full instructions only when matched *(Mô-đun hóa & Kỹ năng nạp dần 3 tầng)*. | Giải quyết bài toán 30+ playbook phòng ban gây **Context Bloat** và **Instruction Conflict**. |
| **Tool Output Pruning & Sliding Window** | **Pruning:** Stripping noisy JSON fields from tool responses before adding to history. **Sliding Window:** Keeping only last `N` turns *(Cắt rác kết quả tool vs. Cửa sổ trượt)*. | **Bẫy Sliding Window:** Cắt lượt cũ dễ làm mất ràng buộc cứng user nói ở lượt 1 $\rightarrow$ ưu tiên **Structured Context Compaction**! |
| **Context Window & Context Degradation** | Max tokens Claude can process; accuracy drops when flooded with irrelevant noise (**"Lost in the Middle"**) *(Cửa sổ ngữ cảnh & Suy giảm tập trung)*. | Không phải cứ nhồi hết vào 200k+ token là tốt — cần lọc nhiễu, nén ngữ cảnh hoặc RAG đúng trọng tâm. |
| **Context Compaction / Scratchpad** | Periodically summarizing old turns or offloading large state to external notes/files to keep active context crisp *(Nén lịch sử & Sổ nháp ngoài)*. | Chìa khóa cho tác vụ dài nhiều lượt / agent chạy lâu mà không bị tràn hoặc loãng context. |
| **Extended Thinking / Reasoning Budget** | Allocating dedicated internal reasoning tokens before final output for hard math, code, or multi-constraint synthesis *(Ngân sách suy luận sâu)*. | Tăng độ chính xác cho bài toán khó nhưng tăng độ trễ & chi phí $\rightarrow$ chỉ bật khi thực sự cần. |
| **Structured Outputs (Strict JSON Schema)** | Enforcing guaranteed schema-conformant JSON responses from Claude *(Đầu ra JSON đúng cấu trúc chặt)*. | Luôn dùng khi output được code/hệ thống bước sau parse tự động, kết hợp validate lại bằng code. |
| **XML Tags** *(Anthropic Convention)* | Wrapping distinct prompt parts in tags like `<instructions>`, `<context>`, `<examples>`, `<user_input>` *(Dùng thẻ XML tách bạch các phần prompt)*. | Giúp Claude phân biệt rõ chỉ dẫn hệ thống với dữ liệu bên ngoài (hỗ trợ giảm nhầm lẫn và chống prompt injection). |
| **Few-Shot Prompting** | Including 2–5 representative input/output examples (especially **edge/borderline cases**) inside the prompt *(Đưa ví dụ mẫu trong prompt)*. | Rất hiệu quả để chuẩn hóa định dạng và xử lý các ca ranh giới khó mô tả bằng lời. |
| **System Prompt vs. User Prompt** | **System:** Persistent role, rules, tone, schemas. **User:** Dynamic per-request input/data *(Chỉ dẫn nền vs. Đầu vào từng lượt)*. | Đặt phần tĩnh vào System Prompt/đầu tin nhắn để tối ưu tỷ lệ hit của **Prompt Caching**. |
| **Temperature / Top-P** | Controls output randomness (`0` = most deterministic/consistent; higher = more creative) *(Độ ngẫu nhiên sinh chữ)*. | **Bẫy kinh điển:** `temperature = 0` tăng tính nhất quán nhưng **KHÔNG loại bỏ được ảo giác (hallucination)** hay đảm bảo đúng 100%. |
| **Token Budget & Cost Profiling** | Measuring exact breakdown of input, cached, tool-output, and output tokens before optimizing *(Đo lường phân bổ chi phí token)*. | Luôn **profile xem phần nào tốn tiền nhất** (static prefix vs. retrieval chunks vs. model tier) trước khi sửa. |

---

## 3. Domain 3 — Integration (19% — Largest Domain)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **MCP** *(Model Context Protocol)* | Open standard ("USB-C for AI") connecting Claude clients/hosts to external tools, data sources, and prompts consistently *(Giao thức chuẩn hóa kết nối AI với hệ thống ngoài)*. | Chọn MCP khi cần **bề mặt tool chuẩn hóa, tái sử dụng & quản trị chung** qua nhiều client/hệ thống; dùng API trực tiếp nếu chỉ tích hợp 1 kết nối đơn giản cố định. |
| **MCP Architecture (Host / Client / Server)** | **Host:** App running Claude (IDE, chat app). **Client:** Protocol connector inside Host. **Server:** Lightweight service exposing Tools/Resources/Prompts *(3 thành phần MCP)*. | Hiểu rõ ranh giới bảo mật nằm ở **MCP Server / Gateway**, không tin tưởng phía prompt. |
| **MCP Primitives (Tools / Resources / Prompts)** | **Tools:** Model-controlled actions/functions. **Resources:** App-controlled read-only data/context. **Prompts:** User-controlled reusable templates *(3 khối cơ bản MCP)*. | Phân biệt ai điều khiển: *Model gọi Tool*, *App nạp Resource*, *User chọn Prompt*. |
| **MCP Transports (`stdio` vs. Streamable HTTP)** | **`stdio`:** Local process communication (dev machine). **Streamable HTTP (SSE):** Remote networked enterprise servers with TLS & Auth *(Kênh truyền MCP)*. | Hệ thống enterprise nhiều user bắt buộc dùng remote transport có **TLS + AuthN/AuthZ**, không dùng `stdio` local. |
| **Tool Schema Design & Tool Overload** | Clear names, unambiguous descriptions, strict parameter types, concise tool responses; keeping tool count small (avoiding 30+ overlapping tools) *(Thiết kế mô tả tool gọn sạch)*. | Mô tả tool mơ hồ hoặc quá nhiều tool trùng lặp là nguyên nhân hàng đầu khiến Agent gọi nhầm tool. |
| **RAG** *(Retrieval-Augmented Generation)* | Fetching relevant external documents at query time and grounding Claude's response in them *(Truy xuất tri thức bổ sung trước khi sinh câu trả lời)*. | Luôn chọn RAG thay vì Fine-tuning cho **dữ liệu thay đổi thường xuyên, cần trích dẫn nguồn và bảo mật theo quyền**. |
| **Chunking Strategy** | How documents are split for indexing (fixed-size, semantic, document-structure/hierarchical, overlap) *(Chiến lược cắt nhỏ tài liệu)*. | Cắt quá nhỏ mất ngữ cảnh; cắt quá lớn loãng độ liên quan và tốn token. |
| **Hybrid Search (Vector + BM25)** | Combining **semantic vector search** (meaning) with **keyword search (BM25)** (exact SKUs, error codes, IDs, legal terms) *(Tìm kiếm lai ngữ nghĩa + từ khóa chính xác)*. | Nếu user hay tìm theo mã sản phẩm, số điều luật, mã lỗi $\rightarrow$ **Vector thuần sẽ trượt**, phải dùng **Hybrid Search**. |
| **Reranking** | Second-stage cross-encoder/reranker scoring top-K retrieved chunks to put the truly most relevant ones at the top *(Xếp hạng lại kết quả truy xuất)*. | Cải thiện mạnh độ chính xác RAG và giảm rác token đưa vào Claude. |
| **Permission-Aware RAG (ACL Filtering)** | Filtering vector/keyword search results by the **requesting user's permissions (ACL/RBAC)** *before* passing chunks to Claude *(RAG tôn trọng phân quyền)*. | **Bẫy bảo mật lớn:** Không bao giờ nạp tài liệu mật vào context rồi dặn Claude *"chỉ trả lời phần user được xem"*. |
| **AuthN vs. AuthZ** | **AuthN** (*Authentication*): Verify *who* you are (OIDC/SAML/JWT). **AuthZ** (*Authorization*): Verify *what* you are allowed to do (RBAC/ABAC) *(Xác thực vs. Phân quyền)*. | Phải truyền danh tính user xuống lớp tích hợp/MCP để thực thi đúng quyền (**Least Privilege**). |
| **RBAC & Least Privilege** | Role-based access + granting the bare minimum permissions needed (e.g., read-only DB role for research tools) *(Phân quyền vai trò & Đặc quyền tối thiểu)*. | Kiểm soát quyền nằm ở code/API/DB, tuyệt đối không nằm trong prompt. |
| **Secret Store / Vault** | Managed encrypted storage for API keys and credentials (AWS Secrets Manager, HashiCorp Vault) with rotation *(Kho lưu bí mật)*. | Cấm hardcode API key trong code, repo Git hoặc nhúng vào prompt/log. |
| **Idempotency & Optimistic Locking** | **Idempotency:** Retrying the same request produces the same side effect once (no double refund). **Optimistic Locking:** Prevents concurrent overwrite races *(Tính lũy đẳng & Khóa chống ghi đè)*. | Bắt buộc cho tool có hành động ghi/thanh toán khi kết hợp với cơ chế retry. |
| **Observability (Traces / Spans / Telemetry)** | End-to-end visibility across every retrieval, tool call, prompt version, token count, latency, and error (e.g., OpenTelemetry) *(Khả năng quan sát toàn chuỗi)*. | Cần thiết để debug production, theo dõi chi phí và phát hiện suy giảm chất lượng. |
| **First-Party API vs. AWS Bedrock / Google Vertex AI** | Hosting Claude directly via Anthropic API vs. inside your cloud provider's VPC/IAM/billing/compliance boundary *(Chọn kênh triển khai API)*. | Khi đề có **Hard Constraint** về *VPC peering, AWS/GCP IAM, PrivateLink, regional data residency* $\rightarrow$ chọn **Bedrock / Vertex AI**. |

---

## 4. Domain 4 — Evaluation, Testing & Optimization (16%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Golden Dataset (Golden Eval Set)** | Curated, versioned set of representative + edge-case inputs with verified reference answers/rubrics *(Bộ dữ liệu test chuẩn vàng)*. | Nền tảng bắt buộc trước khi sửa prompt/model; không bao giờ đánh giá bằng *"thử tay 3 câu trên Console"*. |
| **CI/CD Eval Pipeline** | Automated evaluation running on every prompt, tool, RAG, or model change to block regressions before deploy *(Pipeline đánh giá tự động trước khi phát hành)*. | Chuẩn enterprise để chứng minh bản mới tốt hơn **Baseline** mà không gây lỗi hồi quy. |
| **Regression Testing** | Re-running historical test cases after changes to verify previously working behaviors didn't break *(Kiểm thử hồi quy)*. | Bắt buộc mỗi khi nâng cấp phiên bản model hoặc chỉnh sửa prompt/few-shot. |
| **Programmatic Assertions (Code Graders)** | Fast, 100% deterministic checks (JSON schema valid, unit tests pass, regex/citation IDs exist, exact numbers match DB) *(Bộ chấm bằng code)*. | Ưu tiên dùng **Code Grader trước** cho mọi tiêu chí khách quan vì nhanh, rẻ và chính xác 100%. |
| **LLM-as-a-Judge & Rubric** | Using a calibrated LLM with an explicit scoring rubric (and human calibration) to grade subjective qualities like tone or completeness *(Dùng LLM chấm theo thang tiêu chí)*. | Kết hợp với Code Grader; cần **đối chiếu hiệu chuẩn với chuyên gia người** để tránh bias (như thiên vị câu trả lời dài). |
| **Precision, Recall & F1 Score** | **Precision:** Of items flagged positive, how many are truly positive *(ít báo giả)*. **Recall:** Of all true positives, how many did we catch *(ít bỏ sót)* *(Độ chính xác vs. Độ phủ)*. | Ca bảo mật/gian lận/y tế (sợ bỏ sót) ưu tiên **Recall cao**; ca tự động chặn khách hàng (sợ chặn nhầm) ưu tiên **Precision cao**. |
| **Retrieval Failure vs. Generation Failure** | Isolating whether a wrong RAG answer happened because the **retriever missed the right chunk** or because **Claude ignored/misread the retrieved chunk** *(Tách lỗi truy xuất vs. lỗi sinh chữ)*. | **Quy tắc vàng CCAR-P:** Luôn **chẩn đoán tách biến** trước khi đổi model hay sửa prompt! (Nếu retriever không tìm thấy tài liệu đúng, nâng cấp lên Opus cũng vô ích). |
| **Faithfulness / Groundedness** | Whether every claim in Claude's output is directly supported by the provided source context *(Độ trung thực bám sát nguồn)*. | Thước đo chống ảo giác quan trọng nhất cho RAG và tóm tắt tài liệu doanh nghiệp. |
| **A/B Testing & Canary Rollout** | Splitting live traffic safely (e.g., 5–10% canary) to compare candidate vs. baseline on real metrics before 100% rollout *(Thử nghiệm chia tải / Phát hành từng phần)*. | Không đẩy 100% traffic bản mới ngay lập tức mà thiếu theo dõi và rollback. |
| **Semantic Cache vs. Exact Cache** | **Exact:** Hits only on identical queries. **Semantic:** Hits on meaning-equivalent queries using embedding similarity *(Cache khớp tuyệt đối vs. Cache ngữ nghĩa)*. | Lưu ý rủi ro cache nhầm giữa các user có **quyền truy cập (RBAC)** khác nhau $\rightarrow$ cache key phải gắn phạm vi quyền! |

---

## 5. Domain 5 — Governance, Safety & Risk Management (14%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Deterministic Guardrails** | Code/middleware enforcement *outside* the LLM (input filters, PII scrubbing, schema/fact checks, output classifiers, tool gates) *(Hàng rào kiểm soát tất định lớp ngoài)*. | **Quy tắc bất di bất dịch:** Bảo mật, tuân thủ pháp lý và phân quyền **PHẢI đặt ở lớp code/hạ tầng ngoài model**, không bao giờ chỉ dựa vào System Prompt. |
| **HITL** *(Human-in-the-Loop)* | Mandatory human approval checkpoint before irreversible or high-stakes actions execute *(Con người phê duyệt trước khi thực thi)*. | Bắt buộc cho chuyển tiền lớn, quyết định y tế/pháp lý, gửi cam kết chính thức với khách. |
| **PII & NER Redaction / Tokenization** | Detecting sensitive personal data via **Named Entity Recognition (NER)** / rules and masking/tokenizing it at a secure gateway *before* leaving VPC *(Lọc/mã hóa dữ liệu cá nhân)*. | Đáp án chuẩn khi compliance cấm PII rời khỏi VPC doanh nghiệp. |
| **Prompt Injection (Direct & Indirect)** | **Direct:** User explicitly tries to override instructions. **Indirect:** Malicious hidden instructions embedded inside retrieved docs, webpages, or emails *(Tấn công chèn lệnh trực tiếp & gián tiếp)*. | Giảm thiểu bằng: tách dữ liệu không tin cậy (XML tags), **Least-Privilege tools**, code-level policy gates, và HITL cho thao tác ghi. |
| **Commercial Data Privacy & ZDR** | Anthropic commercial API terms guarantee **API data is NOT used to train models**; **ZDR (Zero Data Retention)** ensures zero server-side log retention for regulated workloads *(Cam kết không train trên dữ liệu API & Không lưu giữ dữ liệu)*. | Hay xuất hiện cùng kiểm soát hạ tầng trong câu hỏi chọn 2 đáp án cho ngành Tài chính / Y tế. |
| **Immutable Audit Log & SIEM** | Append-only, tamper-evident logs of prompts, tool calls, decisions, and approvals forwarded to enterprise **SIEM** (Splunk, Datadog) *(Nhật ký kiểm toán bất biến)*. | Yêu cầu bắt buộc ở ngành quản lý chặt (tài chính, y tế, chính phủ) để truy vết trách nhiệm. |
| **Compliance Frameworks (GDPR / HIPAA / SOC 2 / FedRAMP)** | **GDPR:** EU privacy & data residency. **HIPAA:** US healthcare PHI (+ BAA required). **SOC 2:** Security controls. **FedRAMP:** US government cloud *(Khung pháp lý tuân thủ)*. | Là **Hard Constraints** quyết định việc dùng VPC/Bedrock/Vertex, ZDR, BAA và khu vực xử lý dữ liệu. |
| **Red-Teaming** | Deliberate adversarial testing to expose jailbreaks, prompt injections, bias, and unsafe edge cases before launch *(Kiểm thử tấn công giả lập)*. | Thực hiện định kỳ trước khi go-live và sau các thay đổi kiến trúc lớn. |
| **Blast Radius** | Maximum potential business, financial, or security damage if an AI component fails or is compromised *(Phạm vi ảnh hưởng sự cố)*. | Luôn thu hẹp Blast Radius bằng: quyền tối thiểu, sandbox, giới hạn ngân sách, Shadow Mode và HITL. |

---

## 6. Domain 6 — Stakeholder Communication & Lifecycle Management (14%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Discovery & Expectation Alignment** | Translating AI capabilities, probabilistic limits, latency/cost trade-offs, and data flows transparently to non-technical sponsors *(Thống nhất kỳ vọng minh bạch)* . | **Bẫy:** Không bao giờ giấu đường đi dữ liệu bên ngoài hay hứa hẹn độ chính xác 100% với pháp chế/lãnh đạo. |
| **Error Budget** | Acceptable margin of error/downtime derived from SLOs (e.g., 99.5% SLO = 0.5% error budget) *(Ngân sách lỗi cho phép)*. | Giúp lãnh đạo và kỹ sư ra quyết định khách quan khi nào cần dừng tính năng mới để tập trung sửa độ ổn định. |
| **Change Management & Versioning** | Version-controlling prompts, system instructions, tool schemas, RAG indices, and model IDs with formal review & rollback plans *(Quản lý thay đổi & phiên bản hóa)*. | Coi prompt & cấu hình AI như **production code** (Git, PR review, CI eval, rollback). |
| **Model Deprecation & Migration** | Planning for scheduled model retirements by pinning explicit model IDs and running full regression evals before switching to newer models *(Chuyển đổi khi model cũ ngừng hỗ trợ)*. | Không dùng alias trôi nổi thiếu kiểm soát trên production quan trọng; luôn chạy golden set khi nâng cấp model. |
| **Drift Monitoring (Data / Behavior Drift)** | Ongoing production monitoring to detect when incoming user queries, knowledge docs, or output quality shift after go-live *(Giám sát trôi dữ liệu & hành vi)*. | **Bẫy:** Go-live **KHÔNG phải điểm kết thúc** — phải có lịch đánh giá lại định kỳ và cảnh báo tự động. |
| **Production Ownership & Runbooks** | Clear named owners for on-call incidents, eval updates, cost spikes, and documented step-by-step recovery procedures *(Chủ sở hữu vận hành & Sổ tay xử lý sự cố)*. | Đảm bảo hệ thống có người chịu trách nhiệm rõ ràng khi bước sang giai đoạn vận hành dài hạn. |
| **Post-Mortem (Blameless)** | Structured root-cause analysis after an incident leading to permanent architectural fixes and new golden regression test cases *(Mổ xẻ sự cố để cải tiến)*. | Mọi lỗi production thực tế nên được biến thành **test case mới trong Golden Dataset**. |

---

## 7. Domain 7 — Developer Productivity & Operational Enablement (7%)

| Term (EN) | Meaning — Hiểu nôm na (EN & VI) | CCAR-P Exam Signal / Trap — Tín hiệu thi & Bẫy |
| :--- | :--- | :--- |
| **Claude Code** | Anthropic's agentic coding CLI/environment capable of reading repositories, running commands, editing files, and invoking MCP servers *(Công cụ coding agentic của Anthropic)*. | Hiểu cách chuẩn hóa cấu hình cho cả team thay vì mỗi dev dùng một kiểu tự phát. |
| **`CLAUDE.md` Hierarchy** | Markdown instruction files scoped at enterprise/user/repo/subdirectory levels storing coding standards, build commands, and architecture conventions *(Bộ nhớ quy ước dự án phân cấp)*. | Giữ `CLAUDE.md` ngắn gọn, cụ thể, có tính hành động; tránh nhồi tài liệu dài gây phình context. |
| **Hooks (Pre/Post Tool Gates)** | Deterministic shell/script hooks triggered automatically before/after Claude Code tool actions (e.g., auto-linting, blocking edits to protected files, running tests) *(Cổng kiểm soát tất định trong quy trình dev)*. | **Phân biệt cực quan trọng:** Quy tắc *khuyến nghị* đặt trong `CLAUDE.md`; quy tắc *bắt buộc 100% không được vi phạm* đặt trong **Hooks**! |
| **Plan Mode** | Read-only exploration & planning phase where Claude analyzes the codebase and proposes a plan for human review before modifying files *(Chế độ lập kế hoạch trước khi sửa code)*. | Giảm sai sót trên thay đổi lớn/nhiều file và giữ con người kiểm soát kiến trúc. |
| **Custom Slash Commands & Skills** | Reusable, team-shared Markdown workflows and domain playbooks checked into Git to standardize repetitive engineering tasks *(Lệnh & kỹ năng tái sử dụng cho cả team)*. | Cách nhân rộng năng suất đồng đều cho toàn bộ tổ chức kỹ thuật (*Operational Enablement*). |
| **Subagents (Dev Workflows)** | Spawning isolated helper agents (e.g., read-only codebase researcher, test runner, security reviewer) so the main coding context stays clean *(Tách ngữ cảnh nghiên cứu/kiểm thử trong quá trình dev)*. | Giải quyết **Context Bloat** khi làm việc trên codebase lớn. |
| **Sandboxing & Permission Modes** | Restricting filesystem, network, and shell command execution scopes for coding agents *(Cô lập môi trường chạy lệnh)*. | Áp dụng **Least Privilege** ngay cả trong môi trường developer productivity. |

---

## Related Links — Liên kết liên quan
- Hub chủ đề: [[Hub - CCAR-P]]
- Domain 1: [[Domain-1 Solution design & architecture]]
- Bẫy đề thi tổng hợp: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]]
- Luyện đề: [[CCAR-P Sample Questions - Set 01]] | [[CCAR-P Mock Exam - Full Mini-Test (Set 02 - 14 Câu theo 7 Domain)]]
