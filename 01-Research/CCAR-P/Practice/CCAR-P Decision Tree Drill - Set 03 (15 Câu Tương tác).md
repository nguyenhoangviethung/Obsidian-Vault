---
type: practice
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-06
aliases:
  - Decision Tree Drill Set 03
  - Bộ đề tương tác 15 Decision Trees
tags:
  - type/practice
  - topic/ccar-p
  - mock-exam
  - decision-tree
  - interactive
---

# CCAR-P Decision Tree Drill — Set 03 (15 Câu Tương tác · 7 Domains)

> [!info] Hướng dẫn làm bài tương tác trong Obsidian
> - **Cấu trúc:** Đúng **15 câu hỏi tình huống (Exam-Hard Mode)** — mỗi câu tương ứng với **1 trong 15 Decision Trees** trong [[CCAR-P Mindmap - Master Tree]] (12 câu *Single Answer* + 3 câu *Choose TWO*).
> - **Cách tương tác:** Bấm tick trực tiếp vào ô `- [ ]` cạnh đáp án bạn chọn $\rightarrow$ sau đó bấm mở mục **`Đáp án & Đường đi Decision Tree`** để đối chiếu và ghi lại câu sai vào bảng chấm điểm.
> - **Thời gian khuyến nghị:** **25–30 phút** (~1.7 phút/câu, giống tốc độ thi thật).
> - **Mẹo đọc tiếng Anh:** Đọc **câu hỏi cuối trước**, tách `[Bối cảnh]` khỏi `[Sự cố thật]`, và dùng quy tắc tự chèn chữ **`MÀ (that)`** *(xem [[CCAR-P Question Types & Answering Playbook]])*.

### Bảng Tự Chấm Điểm (Tick câu làm đúng)

| Câu | Domain | Đạt? | Câu | Domain | Đạt? | Câu | Domain | Đạt? |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :-: |
| **Q01** | D1 — Architecture | - [ ] | **Q06** | D3 — Integration *(x2)* | - [ ] | **Q11** | D5 — Guardrails/HITL | - [ ] |
| **Q02** | D1 — Execution Mode | - [ ] | **Q07** | D3 — RAG Retrieval | - [ ] | **Q12** | D5 — Compliance | - [ ] |
| **Q03** | D1 — Runtime Path | - [ ] | **Q08** | D3 — Latency & OTel | - [ ] | **Q13** | D6 — SLA & Lifecycle *(x2)* | - [ ] |
| **Q04** | D2 — Model & Prompt | - [ ] | **Q09** | D4 — Failure Triage | - [ ] | **Q14** | D7 — Team Config | - [ ] |
| **Q05** | D2 — Context & Cache | - [ ] | **Q10** | D4 — Rollout & A/B *(x2)* | - [ ] | **Q15** | D7 — Claude Code Ops | - [ ] |

---

## Domain 1 — Solution Design & Architecture (`1A · 1B · 1C`)

### Practice Q01 *(Single Answer)*
A fintech team wants to automate standard merchant dispute refunds. Every case follows the same four steps: classify the dispute email, pull the transaction from PostgreSQL, compute the exact fee reversal, and draft a customer reply—with disputes over `$500` requiring analyst sign-off before payout.

Which architecture best fits these requirements?
- [ ] **A.** Deploy a single autonomous Claude agent with PostgreSQL, calculator, and payout tools, instructing it in the system prompt to request analyst sign-off above `$500`.
- [x] **B.** Build a deterministic workflow using Claude only for email classification and reply drafting, deterministic code for DB lookups and fee math, and a code-enforced HITL gate above `$500`.
- [ ] **C.** Deploy three autonomous subagents (triage, math, and payout) coordinated by an Opus supervisor, setting temperature to `0` to guarantee exact fee calculations across every dispute.
- [ ] **D.** Use a single Augmented LLM call with a detailed system prompt containing the dispute policy, fee formula, and few-shot refund examples so every case completes in one low-latency turn.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: B**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 1A]]:** `Toán & DB thuần` $\rightarrow$ **Code/DB**; `Hành động chuyển tiền > $500` $\rightarrow$ **Cổng HITL bằng Code**; `SOP 4 bước cố định biết trước` $\rightarrow$ **Composable Deterministic Workflow** (chỉ dùng Claude cho phân loại email & soạn trả lời).
> - **Tại sao A sai:** Giao việc quy trình cố định cho Autonomous Agent và chỉ dặn luật `$500` trong System Prompt (xác suất, có thể bị vượt qua).
> - **Tại sao C sai:** Lạm dụng Multi-Agent cho SOP cố định và dính bẫy `temperature = 0` không đảm bảo toán chính xác 100%.
> - **Tại sao D sai:** Nhồi cả tính tiền & tra cứu DB vào 1 lời gọi LLM (vi phạm nguyên tắc phân chủ sở hữu ở [[Lesson 1.1 - From Business Problem to Claude Solution|Lesson 1.1]] & [[Lesson 1.3 - Augmented LLM, Workflow, or Agent|Lesson 1.3]]).

---

### Practice Q02 *(Single Answer)*
A wealth-management portal lets clients chat live with a Claude advisor about portfolio fees (`P95 SLA < 4s`). Legal strictly prohibits displaying any unverified fee percentage to a client, even for a fraction of a second, before it is checked against the fee-schedule database.

Which execution design satisfies both legal and latency requirements?
- [ ] **A.** Stream tokens directly to the client UI via SSE for the lowest TTFT, running an async post-check that retracts and replaces the message if any fee figure mismatches the database.
- [ ] **B.** Route live client questions through the Message Batch API with a 5-minute polling loop so compliance validators can audit fee percentages offline before returning responses.
- [x] **C.** Generate the full response server-side in non-streaming mode with Prompt Caching on the fee manual, validate every fee figure against the database in code, and only render after validation passes.
- [ ] **D.** Buffer client questions inside an async Kafka queue and email validated answers 15 minutes later so rate limits never interrupt the database fee-verification workflow.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: C**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 1B]]:** `Q1 Batch? (No)` $\rightarrow$ `Q2 Async Queue? (No — live chat < 4s)` $\rightarrow$ `Q3 User trên UI? (Yes)` $\rightarrow$ `Q4 Compliance cấm hiện dù 0.1s? (Yes)` $\rightarrow$ **Buffer Non-Streaming + Code Post-Check trước khi render** (kèm Prompt Caching để giữ `P95 < 4s`).
> - **Tại sao A sai:** Streaming thẳng khiến khách **đã kịp nhìn thấy con số sai** trước khi thu hồi (vi phạm ràng buộc cứng *"even for a fraction of a second"*).
> - **Tại sao B & D sai:** Cả Batch API (SLA 24h) lẫn Kafka + email 15 phút đều phá vỡ SLA real-time `< 4s` ([[Lesson 1.2 - Designing the End-to-End Architecture|Lesson 1.2]]).

---

### Practice Q03 *(Single Answer)*
A European bank is building an internal DevOps coding agent that must inspect private repositories and staging databases located strictly inside its own on-premises VPC (no code may execute in external sandboxes). The engineering team wants built-in hooks, subagents, MCP support, and automatic context compaction without coding an agent loop from scratch.

Which Claude build path fits best?
- [ ] **A.** Claude.ai Enterprise with shared Projects and Skills so engineers can paste staging logs manually without running any agent runtime inside the bank's network.
- [ ] **B.** Claude Managed Agents so Anthropic hosts the sandboxed execution environments, durable session logs, and crash recovery outside the bank's VPC.
- [ ] **C.** Raw stateless Messages API calls where the engineering team writes its own custom tool loop, hook dispatcher, subagent manager, and compaction engine from scratch.
- [x] **D.** Claude Agent SDK deployed inside containers in the bank's own VPC, leveraging the built-in agent harness (hooks, subagents, MCP, compaction) while keeping all execution internal.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: D**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 1C]]:** `Q1 Nhúng vào hệ thống riêng? (Yes)` $\rightarrow$ `Q2 Workflow cố định? (No — DevOps Agent đa bước)` $\rightarrow$ `Q3 Để Anthropic host sandbox ngoài VPC? (No — bắt buộc trong VPC nội bộ)` $\rightarrow$ **Claude Agent SDK tự host trong container nội bộ**.
> - **Tại sao A sai:** Bắt dev copy-paste thủ công, không tự động truy cập repo/DB nội bộ.
> - **Tại sao B sai:** Vi phạm ràng buộc cứng *"no code may execute in external sandboxes"*.
> - **Tại sao C sai:** Tự viết lại toàn bộ vòng lặp, hooks, subagents và compaction từ đầu — đi ngược yêu cầu đề bài ([[Lesson 1.1 - From Business Problem to Claude Solution|Lesson 1.1]]).

---

## Domain 2 — Models, Prompting & Context Engineering (`2A · 2B`)

### Practice Q04 *(Single Answer)*
A support-triage pipeline handles 80% straightforward routing queries and 20% ambiguous multi-policy escalations. Zero-shot prompting already achieves strong logic on routine tickets, but frequently invents non-standard JSON key names on three tricky billing edge cases. Leadership wants to fix schema consistency while controlling cost and latency.

Which model and prompting strategy is most appropriate?
- [x] **A.** Use Model Routing to send routine queries to Haiku and complex escalations to Sonnet, adding 3–5 diverse few-shot examples anchored to exact JSON key names for the billing edge cases.
- [ ] **B.** Upgrade 100% of tickets to Claude Opus with Extended Thinking enabled at a high token budget so the flagship model infers internal JSON key conventions without adding prompt examples.
- [ ] **C.** Keep every ticket on Haiku with zero-shot instructions, setting `temperature = 0` and appending bold warnings in the system prompt to forbid inventing any non-standard JSON keys.
- [ ] **D.** Run Chain-of-Thought reasoning by default on every single routine and complex ticket, switching all traffic to Opus during peak hours to eliminate schema naming drift completely.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: A**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 2A]]:** `Q1 Tải hỗn hợp 80% dễ / 20% khó? (Yes)` $\rightarrow$ **Model Routing (Haiku/Sonnet)**; sau `P1 Zero-Shot` bị `PQ1 sai format / lệch 3 ca biên? (Yes)` $\rightarrow$ **`P2` thêm 3–5 Few-Shot Examples** để neo chặt (*anchor*) tên trường JSON, chưa cần bật CoT/Opus gây tốn tiền & chậm.
> - **Tại sao B & D sai:** Lãng phí Opus + Extended Thinking/CoT cho 80% câu hỏi đơn giản mà vẫn không cho model biết quy ước tên key nội bộ!
> - **Tại sao C sai:** Chạy 100% Haiku làm yếu 20% ca phức tạp, còn `temperature = 0` không tự sửa được lỗi lệch quy ước đặt tên key ([[Lesson 2.1 - Choosing a Claude Model by Trade-Off|Lesson 2.1]] & [[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought|Lesson 2.3]]).

---

### Practice Q05 *(Single Answer)*
A legal research assistant analyzes 60,000-token merger filings. Attorneys ask ~12 follow-up questions per filing and require the exact same accuracy as full-document reading, while leadership wants to cut input costs and keep production behavior reproducible across compliance audits.

Which combination of decisions is most appropriate?
- [ ] **A.** Summarize each 60k-token filing into a 3,000-token brief at upload time and point the API to the floating `-latest` Sonnet alias so accuracy automatically improves over time.
- [x] **B.** Place the static tools, system prompt, and 60k-token filing at the front with Prompt Caching breakpoints, keep dynamic user questions at the end, and pin an exact model Snapshot ID.
- [ ] **C.** Split each filing into fixed-size 500-token chunks in a vector database, retrieve `top_k = 5` passages per question, and lower `temperature` to `0` to guarantee zero missed cross-references.
- [ ] **D.** Upgrade every query to Claude Opus with Extended Thinking enabled by default and prepend each request's timestamp to the system prompt to support audit traceability.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: B**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 2B]]:** `Q1 Tài liệu 60k tokens gọn trong context + hỏi lặp 12 lần + giữ nguyên 100% chất lượng? (Yes)` $\rightarrow$ **Full Context + Prompt Caching** xếp đúng thứ tự `Tĩnh → Động` (`tools → system → docs → user`), kèm **Pin Snapshot ID** để tái hiện khi kiểm toán.
> - **Tại sao A sai:** Tóm tắt làm mất chi tiết pháp lý, còn alias `-latest` phá vỡ tính tái hiện (*reproducibility*).
> - **Tại sao C sai:** Fixed-size chunking + `top_k = 5` dễ bỏ sót tham chiếu chéo (*cross-references*) giữa các trang, không đảm bảo `same accuracy`.
> - **Tại sao D sai:** Chèn `timestamp` lên **đầu** system prompt sẽ **phá hủy 100% Prompt Cache** (cache miss mọi lượt!), lại tăng mạnh chi phí vì Opus + Thinking ([[Lesson 2.4 - Context Windows and Token Management|Lesson 2.4]] & [[Lesson 2.5 - Reuse with Caching, Modules and Skills|Lesson 2.5]]).

---

## Domain 3 — Integration (`3A · 3B · 3C`)

### Practice Q06 *(Choose TWO)*
An enterprise plans to connect four different Claude applications (web copilot, Slack bot, internal CLI, and case-review workflow) to live Salesforce CRM and billing databases. A security review flags that early prototypes use a single shared admin service-account token, letting junior support reps query executive compensation records through the assistant.

Which TWO architectural decisions address both standardization and the authorization gap? *(Choose TWO.)*
- [ ] **A.** Package the CRM access logic as a portable Claude Skill so each application executes live SQL queries directly inside its static markdown instructions.
- [ ] **B.** Deploy a dedicated Agent-to-Agent (A2A) mesh between the four apps while keeping the shared admin service account encrypted inside a server-side secret vault.
- [x] **C.** Expose the CRM and billing capabilities through standardized MCP servers with least-privilege, read/write-separated tool definitions shared across all four Claude apps.
- [ ] **D.** Instruct Claude in the system prompt to verify each user's corporate role string before returning any executive compensation fields from the shared CRM connection.
- [x] **E.** Replace the shared admin token with per-user OAuth On-Behalf-Of (OBO) identity propagation so backend tools enforce each caller's own permissions deterministically.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: C và E**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 3A]]:** `Q1 Kết nối Agent↔Agent hay Agent↔Tools/Data? (Tools/Data)` $\rightarrow$ `Q2 Chuẩn hóa dùng chung cho nhiều client AI? (Yes)` $\rightarrow$ **MCP Servers (C)** + **Ranh giới bảo mật chống Confused Deputy:** thay admin key chung bằng **Per-user OAuth OBO (E)**.
> - **Tại sao A sai:** Claude Skill là tri thức thủ tục tĩnh, không dùng để kết nối live DB/CRM.
> - **Tại sao B sai:** A2A là giao tiếp ngang giữa 2 agent độc lập; giữ admin service account chung (dù mã hóa trong vault) vẫn bị lỗ hổng **Confused Deputy**!
> - **Tại sao D sai:** Kiểm tra quyền trong System Prompt mang tính xác suất, dễ bị prompt injection vượt qua ([[Lesson 3.2 - Auth and Authorization Gaps|Lesson 3.2]] & [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent|Lesson 3.7]]).

---

### Practice Q07 *(Single Answer)*
A multi-tenant industrial parts platform serves engineers who ask mixed queries such as *"Why does valve assembly `VX-4420-C` leak under thermal cycling?"* against 400,000 technical manuals. Strict contract rules require that Tenant A's proprietary manuals never influence or enter the context for Tenant B's engineers.

Which retrieval architecture best solves both accuracy and tenant isolation?
- [ ] **A.** Use dense vector search alone with `top_k = 30` across a single global index, then instruct Claude in the system prompt to ignore chunks belonging to other tenants.
- [ ] **B.** Run BM25 keyword search alone on full unchunked manuals, applying a post-generation regex filter to redact any Tenant A part numbers that appear in Tenant B's reply.
- [ ] **C.** Load all manuals for both tenants into Claude's extended context window with Prompt Caching and tag each manual with an XML `<tenant>` attribute for runtime filtering.
- [x] **D.** Enforce deterministic Pre-Retrieval ACL metadata filtering by `tenant_id`, then run Hybrid Search (BM25 + Dense Vector + RRF) followed by a Cross-Encoder Reranker to select top chunks.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: D**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 3B]]:** `T1 Toán/SQL thuần? (No)` $\rightarrow$ `T2 Cần lọc quyền tenant? (Yes)` $\rightarrow$ **Pre-Retrieval ACL Filtering** $\rightarrow$ `T3 Vừa có mã định danh hiếm (VX-4420-C) vừa có câu hỏi ngữ nghĩa? (Yes)` $\rightarrow$ **Hybrid Search (BM25 + Dense + RRF) + Cross-Encoder Reranker**.
> - **Tại sao A sai:** Dense vector thuần yếu ở mã hiếm `VX-4420-C`, và lọc quyền bằng System Prompt là lỗi bảo mật nghiêm trọng.
> - **Tại sao B sai:** BM25 thuần yếu ngữ nghĩa (*thermal cycling*), còn lọc sau khi sinh (post-generation) vẫn để lộ dữ liệu chéo vào context.
> - **Tại sao C sai:** 400.000 tài liệu không thể nhét vào context và không được trộn dữ liệu đa tenant ([[Lesson 3.2 - Auth and Authorization Gaps|Lesson 3.2]] & [[Lesson 3.6 - Choosing a Retrieval Strategy|Lesson 3.6]]).

---

### Practice Q08 *(Single Answer)*
A customer-service agent handling 1 million requests/day currently runs at `P95 = 6.2s` (SLA `< 3.5s`). Profiling shows `3.0s` comes from calling three independent backend tools sequentially and `1.4s` comes from re-processing a static 12,000-token policy prefix on every turn. Operations also needs trace visibility into intermittent tool loops without storing customer PII or exploding observability storage costs.

Which combined optimization and telemetry design is best?
- [x] **A.** Execute the three independent tool calls in parallel, enable Prompt Caching on the static policy prefix, and export PII-scrubbed traces asynchronously via OTel using Tail-Based Sampling.
- [ ] **B.** Switch the agent immediately to Haiku, drop the policy prefix to 1,000 tokens, and synchronously write 100% of raw unredacted traces to disk before returning each user response.
- [ ] **C.** Keep the three tool calls sequential to preserve ordering, disable all distributed tracing to save storage budget, and move the live customer chat onto the Message Batch API.
- [ ] **D.** Use Head-Based Sampling at 1% for all requests including errors, double the RAG `top_k` for faster convergence, and rely on HTTP 200 status codes to monitor agent loop health.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: A**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 3C]]:** Sau `Step 0 Profile` thấy nghẽn ở *prefix lặp* + *3 tool độc lập nối tiếp* $\rightarrow$ ưu tiên tối ưu **0% tụt chất lượng** (`Prompt Caching` + `Parallel Tool Execution`), đồng thời ở quy mô 1M req/ngày dùng **Async Non-Blocking OTel + PII Scrubbing + Tail-Based Sampling** (giữ 100% ca lỗi/lặp, 1–5% ca thường).
> - **Tại sao B sai:** Cắt mù tài liệu + hạ model khi chưa tối ưu miễn phí; ghi log đồng bộ chứa raw PII vừa chậm user vừa vi phạm bảo mật.
> - **Tại sao C sai:** Tắt tracing làm mù vận hành; Batch API vỡ SLA live chat.
> - **Tại sao D sai:** Head-Based Sampling 1% sẽ bỏ lọt 99% ca lỗi/vòng lặp hiếm; `HTTP 200` không phát hiện được vòng lặp hay ảo giác ([[Lesson 3.3 - Accuracy vs Latency Trade-Offs|Lesson 3.3]] & [[Lesson 3.4 - Observability for Agents at Scale|Lesson 3.4]]).

---

## Domain 4 — Evaluation, Testing & Optimization (`4A · 4B`)

### Practice Q09 *(Single Answer)*
After HR uploaded a revised 2026 parental-leave policy PDF to SharePoint, employees report that the Claude RAG assistant still quotes outdated 2024 leave rules. End-to-end OpenTelemetry traces show that the retriever returned only chunks from the 2024 PDF (`doc_id: policy_2024_v1`) and never surfaced the 2026 document, even though the model faithfully summarized the chunks it received.

Where is the root cause, and what is the right fix?
- [ ] **A.** Layer 4 (Generation): upgrade the model to Claude Opus and add five few-shot examples demonstrating how to prioritize 2026 dates over 2024 dates in HR policy responses.
- [ ] **B.** Layer 3 (Context Assembly): lower `temperature` to `0` and add a system prompt instruction commanding Claude to disregard any retrieved passages dated earlier than 2026.
- [ ] **C.** Layer 1 (Ingestion & Indexing): fix incremental document sync and tombstone/remove superseded 2024 vectors, then add this policy-update case to the Golden Dataset regression suite.
- [ ] **D.** Layer 5 (Tool Orchestration): increase RAG `top_k` from 5 to 40 chunks per query so the retriever scans deeper into the vector store until newer HR documents appear.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: C**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 4A]]:** `Q1 Tài liệu trong Index có sạch & mới không? (No — bản 2026 chưa được sync vào index và bản 2024 "xác sống/zombie doc" chưa bị xóa!)` $\rightarrow$ **Sửa Layer 1: Ingestion & Indexing** (*Incremental Sync + Tombstoning*), rồi **Khóa hồi quy vào Golden Dataset**.
> - **Tại sao A & B sai:** Model đã bám rất trung thành (*faithfully summarized*) những gì nó nhận được — đổi sang Opus hay chỉnh `temperature = 0` không thể tự sinh ra file 2026 chưa tồn tại trong index!
> - **Tại sao D sai:** Tăng `top_k = 40` cũng vô ích nếu file 2026 chưa được index, lại gây *Lost in the Middle* ([[Lesson 3.5 - RAG Pipelines, Chunking and Indexing|Lesson 3.5]] & [[Lesson 4.4 - Diagnosing Claude System Failures|Lesson 4.4]]).

---

### Practice Q10 *(Choose TWO)*
A retail bank has validated a new multi-turn Claude support prompt offline (passing Golden Set and Held-Out thresholds). Leadership wants to prove it increases real-world **self-service issue resolution rate** while keeping **P95 latency `< 2.5s`**, preventing mid-conversation style flips, and enabling immediate recovery if guardrails regress.

Which TWO release and experimentation practices should you combine? *(Choose TWO.)*
- [ ] **A.** Run a two-week Shadow Deployment and promote the new prompt once shadow logs show a higher self-service issue resolution rate among live banking customers.
- [ ] **B.** Run a brief Shadow or Canary stage first to verify live P95 latency and operational error rates with bounded blast radius before broad customer exposure.
- [ ] **C.** Route each individual chat turn randomly (`50/50`) between Control and Treatment, stopping the test after 24 hours if Treatment leads by `+3%` across 150 messages.
- [ ] **D.** Run a Live A/B Test using sticky session/user bucketing, a pre-calculated sample size over a full weekly cycle, and automatic rollback if latency or safety guardrails breach.
- [ ] **E.** Bundle a simultaneous switch from Sonnet to Haiku and a new chunking strategy into the same A/B variant so the bank saves time by testing all three upgrades at once.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: B và D**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 4B]]:** Đã pass `Offline Golden + Held-Out` $\rightarrow$ `Shadow / Canary ngắn` để xác thực vận hành & latency thực tế (**B**) $\rightarrow$ `Live A/B Test` với **Sticky User/Session Bucketing** (chống nhảy phong cách giữa phiên) + **Pre-sized Sample (No Peeking)** + **Guardrail-triggered Rollback** (**D**).
> - **Tại sao A sai (Bẫy kinh điển!):** Trong Shadow Mode, khách hàng **không thấy câu trả lời của bản mới** nên không thể đo `self-service resolution rate` từ hành vi user!
> - **Tại sao C sai:** Random theo từng turn gây đổi phong cách giữa cuộc chat, cộng lỗi *Peeking* dừng sớm ở 150 tin nhắn.
> - **Tại sao E sai:** Gộp 3 biến cùng lúc tạo *Confounding variables* ([[Lesson 4.3 - A-B Tests and Iteration|Lesson 4.3]]).

---

## Domain 5 — Governance, Safety & Risk (`5A · 5B`)

### Practice Q11 *(Single Answer)*
A corporate treasury assistant prepares international wire transfers. Transfers over `$5,000` are irreversible and high-risk. The system includes an external sanctions-screening guardrail service that occasionally times out during peak banking hours, and reviewers recently started approving queues too quickly without checking underlying invoices.

Which governance design addresses all three risks?
- [ ] **A.** Enforce Fail-Closed on the sanctions guardrail, require Pre-Execution HITL with a concise evidence package for wires above `$5,000`, and run honeypot seeded-error audits to deter rubber-stamping.
- [ ] **B.** Configure Fail-Open on the sanctions guardrail to protect uptime, let Claude auto-execute wires above `$5,000` at `temperature = 0`, and audit a 2% sample weekly after settlement.
- [ ] **C.** Route 100% of all routine and high-value wire requests to human reviewers without risk tiering so reviewers examine every transaction equally and never miss a sanctions violation.
- [ ] **D.** Move sanctions verification into the Claude system prompt so timeouts never occur, and show reviewers only Claude's final "Recommended: Approve" badge to accelerate queue throughput.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: A**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 5A]]:** `Q1 Quy tắc tuân thủ cứng (sanctions)?` $\rightarrow$ **Code/External Gate** $\rightarrow$ `Q2 Guardrail lỗi có rủi ro pháp lý cao? (Yes)` $\rightarrow$ **Fail-Closed (chặn mặc định)** $\rightarrow$ `Q3 Hành động > $5,000 không đảo ngược?` $\rightarrow$ **Mandatory Pre-Execution HITL + Evidence Package + Honeypot chống Rubber-Stamping**.
> - **Tại sao B sai:** Fail-Open + tự động chuyển tiền lớn + hậu kiểm sau khi tiền đã đi là thảm họa pháp lý.
> - **Tại sao C sai:** Bắt người duyệt 100% mọi giao dịch nhỏ làm quá tải hàng đợi, càng gây duyệt ẩu (*rubber-stamping*).
> - **Tại sao D sai:** Chuyển sanctions vào prompt là phi tất định; chỉ hiện nhãn `"Recommended: Approve"` gây *Anchoring Bias* & *Automation Bias* ([[Lesson 5.1 - Guardrails and Safety Controls|Lesson 5.1]] & [[Lesson 5.3 - Human-in-the-Loop Review|Lesson 5.3]]).

---

### Practice Q12 *(Single Answer)*
A US hospital network deploys a Claude clinical discharge-summary copilot on **Amazon Bedrock** under an executed AWS **BAA** with VPC PrivateLink and KMS encryption. Before launch, InfoSec discovers the team plans to send full patient identifiers (name, DOB, MRN, address) to Bedrock—even though deterministic code can merge them back later—and forward raw unredacted EHR prompts to a third-party tracing SaaS that does **not** sign HIPAA BAAs.

Which revision brings the architecture into full HIPAA compliance?
- [ ] **A.** Keep the third-party tracing SaaS using TLS 1.3 and AES-256 encryption at rest, and instruct Claude in the system prompt never to repeat patient names or MRNs in its summaries.
- [ ] **B.** Switch from Amazon Bedrock to the public commercial Claude API with Zero Data Retention (ZDR), relying on ZDR to waive BAA requirements for both the model and the tracing SaaS.
- [ ] **C.** Disable all application logging, telemetry, and access audit trails across the clinical copilot so zero patient health information can ever leave the primary EHR database.
- [ ] **D.** Tokenize patient identifiers at a server gateway before Bedrock with deterministic post-merge, and replace the non-BAA SaaS with BAA-covered VPC telemetry or zero-PHI metadata audit logs.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: D**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 5B]]:** `Q1 FedRAMP? (No)` $\rightarrow$ `Q2 Dữ liệu y tế Mỹ PHI thuộc HIPAA? (Yes)` $\rightarrow$ **BAA khép kín MỌI mắt xích (Model + DB + Logging!) + Minimum Necessary (Tokenize/Post-Merge) + Giữ Audit Log đã che PHI**.
> - **Tại sao A sai:** TLS/AES-256 **không thay thế được BAA**, và dặn prompt chỉ ảnh hưởng output chứ không xóa PHI thô trong **input prompt** đẩy lên SaaS!
> - **Tại sao B sai:** ZDR **không miễn trừ nghĩa vụ ký BAA** theo luật HIPAA.
> - **Tại sao C sai:** Tắt sạch log kiểm toán trực tiếp vi phạm **HIPAA Security Rule Audit Controls** ([[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP|Lesson 5.4]]).

---

## Domain 6 — Stakeholders & Lifecycle (`Tree 6`)

### Practice Q13 *(Choose TWO)*
An enterprise sponsor demands a contractual SLA guaranteeing **99.99% availability** and **0% hallucinations** for a live legal-research assistant running on a single-region Claude endpoint whose upstream provider SLA is **99.9%**. Meanwhile, Anthropic announces that the pinned Claude model snapshot will be deprecated in 90 days.

Which TWO architectural and lifecycle actions should you take? *(Choose TWO.)*
- [ ] **A.** Decline impossible SLAs in an ADR, propose measurable SLOs with an Error Budget, and add Graceful Degradation or multi-region failover if higher uptime is required.
- [ ] **B.** Sign both the 99.99% availability and 0% hallucination SLAs to close the deal, quietly adding a secondary backup model behind the scenes without documenting residual risks in the ADR.
- [ ] **C.** Switch the production configuration to a floating `-latest` model alias before the 90-day sunset so Anthropic upgrades the assistant automatically without requiring offline regression tests.
- [ ] **D.** Keep the single-region endpoint unchanged because adding exponential backoff with jitter alone raises composite availability from 99.9% to 99.99% during full regional provider outages.
- [ ] **E.** Follow a staged migration playbook: inventory pinned IDs, run offline regression and safety evals, inspect behavioral shifts, recalibrate prompts, and roll out via Shadow/Canary with rollback.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: A và E**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 6]]:**
>   - `Q1 Đòi SLA 0% ảo giác / SLA > trần thượng nguồn 99.9%? (Yes)` $\rightarrow$ **Từ chối SLA bất khả thi trong ADR + SLO/Error Budget + Graceful Degradation / Multi-Region** (**A**).
>   - `Q2 Model sắp Deprecation? (Yes)` $\rightarrow$ **6-Step Model Migration Playbook** (**E**).
> - **Tại sao B sai:** Ký SLA bất khả thi & giấu rủi ro tồn dư là lỗi nặng về quản trị/pháp lý.
> - **Tại sao C sai:** Alias `-latest` gây *silent drift* & breaking changes (như lỗi 400 Prefill khi lên 4.6).
> - **Tại sao D sai:** Backoff không phá được *Upstream Dependency Ceiling* khi cả vùng endpoint thượng nguồn bị sập ([[Lesson 6.3 - Feedback Loops, Expectations and SLAs|Lesson 6.3]] & [[Lesson 6.5 - Guiding the Solution Lifecycle|Lesson 6.5]]).

---

## Domain 7 — Developer Productivity & Enablement (`7A · 7B`)

### Practice Q14 *(Single Answer)*
A 120-engineer organization rolling out Claude Code wants to enforce three standards simultaneously: (1) organization-wide OpenTelemetry metrics and a strict ban on `--dangerously-skip-permissions` that individual developers cannot override, (2) a 100% hard block preventing direct edits to `migrations/` while telling Claude the right CLI command to use instead, and (3) lean repo/module coding conventions without bloating every session's context.

Which configuration combination satisfies all three requirements?
- [ ] **A.** Consolidate all three standards—OTel environment flags, the `migrations/` edit ban, and every microservice build convention—into a single 2,000-line root `CLAUDE.md` file committed to Git.
- [ ] **B.** Configure `.claude/settings.local.json` on each developer laptop for OTel and permission locks, and use a `PostToolUse` hook to revert edits after `migrations/` files have been modified.
- [ ] **C.** Enforce OTel and permission locks via MDM `managed-settings.json`, block `migrations/` with a `PreToolUse` hook returning exit `2` + `stderr`, and split lean `CLAUDE.md` by subdirectory.
- [ ] **D.** Create a custom slash command `/safe-edit` that reminds Claude to check `migrations/` before writing files, and ask developers voluntarily to keep `CLAUDE_CODE_ENABLE_TELEMETRY=1` in their shell profiles.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: C**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 7A]]:** `Q1 Chính sách toàn công ty cấm dev tự tắt (OTel, khóa permission mode)?` $\rightarrow$ **`managed-settings.json` (OS/MDM)**; `Q2 Chặn cứng 100% sửa migrations/ + feedback cho Claude tự sửa?` $\rightarrow$ **`PreToolUse` Hook trả exit code `2` + `stderr`**; `Q4 Quy ước mềm không gây phình context?` $\rightarrow$ **Tách `CLAUDE.md` gọn theo thư mục con**.
> - **Tại sao A sai:** `CLAUDE.md` mang tính xác suất (không khóa được OTel/permission/migrations) và 2.000 dòng gây Context Bloat.
> - **Tại sao B sai:** `settings.local.json` dev tự sửa được; `PostToolUse` chạy *sau* khi file đã bị ghi hỏng!
> - **Tại sao D sai:** Tự nguyện & slash command đều không ép buộc được 100% ([[Lesson 7.1 - Configuring Claude Code for a Team|Lesson 7.1]]).

---

### Practice Q15 *(Single Answer)*
After rolling out Claude Code and a nightly headless autofix CI job (`claude -p`), Ops sees three incidents in their dashboard: (1) developers are disabling local hooks because every single file edit freezes for 60 seconds running the entire integration test suite, (2) a nightly CI job burned `$480` looping repeatedly against an unreachable staging DB, and (3) raw proprietary code snippets are appearing in shared Datadog OpenTelemetry logs.

Which remediation plan fixes all three operational failures properly?
- [ ] **A.** Move the full integration test suite from `PostToolUse` to `PreToolUse`, increase the CI job timeout to 6 hours so retries eventually succeed, and instruct Claude in `CLAUDE.md` not to log proprietary code.
- [ ] **B.** Keep `PostToolUse` to fast single-file linting and move full tests to `Stop`/CI, add a DB preflight check with `--max-turns` and `--max-budget-usd` caps, and disable raw prompt/code payload logging while keeping OTel metrics enabled.
- [ ] **C.** Enable `--dangerously-skip-permissions` on developer laptops and CI runners to eliminate hook stalls, switch the nightly job to Opus for faster convergence, and shut off OpenTelemetry completely in Datadog.
- [ ] **D.** Run `/compact` automatically via a `UserPromptSubmit` hook before turn 1 on every session, remove all hooks from `.claude/settings.json`, and allow the CI job to auto-merge fixes directly into `main`.

> [!success]- Đáp án & Đường đi Decision Tree (Bấm để mở)
> **Đáp án đúng: B**
> - **Đường đi [[CCAR-P Mindmap - Master Tree|Decision Tree 7B]]:** Khớp đúng 3 tầng Failure Modes: `FM2 Hook Latency` $\rightarrow$ giữ `PostToolUse` siêu nhẹ (lint 1 file), đẩy full test sang `Stop`/CI; `FM4 Runaway Tool Loop` $\rightarrow$ DB preflight check + trần cứng `--max-turns` & `--max-budget-usd`; `FM5 OTel Telemetry` $\rightarrow$ **giữ OTel metrics** để giám sát chi phí/cache, chỉ **tắt log payload prompt/code thô**!
> - **Tại sao A sai:** Đẩy full test lên `PreToolUse` vẫn treo 60s mỗi lệnh; tăng timeout lên 6h đốt thêm tiền; `CLAUDE.md` không điều khiển được OTel exporter!
> - **Tại sao C sai:** Cấm `--dangerously-skip-permissions` trên máy dev; tắt sạch OTel làm mù FinOps/vận hành.
> - **Tại sao D sai:** `/compact` trước lượt 1 là vô nghĩa; cấm CI auto-merge thẳng vào `main` ([[Lesson 7.2 - Improving Dev Workflows with AI|Lesson 7.2]] & [[Lesson 7.3 - Debugging Claude Code in Operations|Lesson 7.3]]).

---

## Liên kết nhanh
- Sơ đồ 15 Decision Trees: [[CCAR-P Mindmap - Master Tree]]
- 8 dạng câu hỏi & công thức đọc tiếng Anh: [[CCAR-P Question Types & Answering Playbook]]
- Ghi lại câu sai: [[Mock Exam Mistake Log Template]]
- Hub chính: [[Hub - CCAR-P]]
