---
type: keynote
topic: ccar-p
status: done
up: "[[Hub - CCAR-P]]"
created: 2026-12-04
aliases:
  - CCAR-P Mindmap
  - Sơ đồ tư duy CCAR-P
  - CCAR-P Decision Trees
tags:
  - type/keynote
  - topic/ccar-p
  - mindmap
  - decision-tree
---

# CCAR-P Master Mindmap & Decision Trees (7 Domains · 1.1 → 7.3)

> [!tip] Cách dùng sơ đồ này để ôn thi nhanh
> - Mỗi Domain gồm **2 phần liền nhau**: **(A) Sơ đồ Quyết định (*Decision Trees*)** để luyện phản xạ chọn đáp án *If → Then*, và **(B) Cây mục lục chi tiết (`1.1` → `7.3`)** gắn sẵn wikilink.
> - Thu gọn (**Fold**) từng Domain hoặc từng nhánh để tự kiểm tra trí nhớ; gặp node nào chưa rõ → bấm trực tiếp vào link `[[Lesson X.Y]]` để tra sâu.

---

## 0. Bản đồ Tổng quan từ Gốc (Overview Map)

```mermaid
flowchart LR
    ROOT["CCAR-P<br/>Claude Certified Architect"]

    ROOT --> D1["D1: Solution Design & Architecture (17%)"]
    ROOT --> D2["D2: Models, Prompting & Context (13%)"]
    ROOT --> D3["D3: Integration (19%)"]
    ROOT --> D4["D4: Evaluation, Testing & Optimization (16%)"]
    ROOT --> D5["D5: Governance, Safety & Risk (14%)"]
    ROOT --> D6["D6: Stakeholders & Lifecycle (14%)"]
    ROOT --> D7["D7: Dev Productivity & Enablement (7%)"]

    D1 --> L1["1.1 Problem→Solution<br/>1.2 End-to-End Arch<br/>1.3 LLM / Workflow / Agent<br/>1.4 Multi-Agent<br/>1.5 Decomposition<br/>1.6 Business Value"]
    D2 --> L2["2.1 Model Selection<br/>2.2 System Prompts & Guardrails<br/>2.3 Zero/Few-Shot & CoT<br/>2.4 Context & Tokens<br/>2.5 Caching, Modules & Skills"]
    D3 --> L3["3.1 Over-Privileged Tools<br/>3.2 AuthN & AuthZ<br/>3.3 Accuracy vs Latency<br/>3.4 Agent Observability<br/>3.5 RAG Ingestion & Chunking<br/>3.6 Retrieval Strategies<br/>3.7 MCP / API-CLI / A2A<br/>3.8 Progressive vs Full Context"]
    D4 --> L4["4.1 Evaluation Metrics<br/>4.2 Eval Datasets & Harness<br/>4.3 A/B Tests & Iteration<br/>4.4 Failure Diagnosis<br/>4.5 Token, Latency & Cost<br/>4.6 Logs & Monitoring"]
    D5 --> L5["5.1 Guardrails & Safety<br/>5.2 LLM Risks & Limits<br/>5.3 Human-in-the-Loop<br/>5.4 Compliance (GDPR/HIPAA/FedRAMP)<br/>5.5 Bias, Fairness & Transparency"]
    D6 --> L6["6.1 Discovery & Requirements<br/>6.2 Presenting Trade-Offs<br/>6.3 Feedback Loops & SLAs<br/>6.4 Docs, ADRs & Runbooks<br/>6.5 Solution Lifecycle & Drift"]
    D7 --> L7["7.1 Team Claude Code Config<br/>7.2 AI Dev Workflows<br/>7.3 Debugging Claude Code Ops"]
```

---

## 1. [[Domain-1 Solution design & architecture|Domain 1 — Solution Design & Architecture (17%)]]

### Decision Tree 1A — Chọn Chủ sở hữu & Kiến trúc (1.1 · 1.3 · 1.4 · 1.5)

```mermaid
flowchart TD
    S["Yêu cầu bài toán<br/>(Lọc Hard Constraints trước — 1.1)"] --> Q0{"Toán chính xác, luật cứng,<br/>AuthZ hay tra cứu DB thuần?"}
    Q0 -->|"Yes"| CODE["KHÔNG dùng LLM<br/>Deterministic Code / DB (1.1 · 1.6)"]
    Q0 -->|"No (cần xử lý ngôn ngữ)"| Q1{"Hành động rủi ro cao,<br/>không thể đảo ngược?"}
    Q1 -->|"Yes"| HITL["Chèn cổng HITL bằng Code<br/>trước bước thực thi (1.1 · 5.3)"]
    HITL --> Q2
    Q1 -->|"No"| Q2{"Quy trình & số bước<br/>đã biết trước (SOP cố định)?"}
    Q2 -->|"Yes"| Q3{"Đủ đơn giản cho<br/>1 lần gọi Claude?"}
    Q3 -->|"Yes"| AUG["Augmented LLM<br/>(Prompt + Retrieval/Tools — 1.3)"]
    Q3 -->|"No"| WF["Composable Workflow (1.3 · 1.5)<br/>• Nối tiếp có gate → Chaining<br/>• Rẽ nhánh/chọn cỡ model → Routing<br/>• Độc lập + SLA gắt → Parallel Sectioning<br/>• Cần chấm/sửa lặp → Evaluator-Optimizer"]
    Q2 -->|"No (open-ended, bước động)"| Q4{"Có Context Bloat, Tool Overload,<br/>cách ly quyền, hay khám phá song song?"}
    Q4 -->|"No"| AG["Single Autonomous Agent<br/>+ Max Steps & Guardrails (1.3)"]
    Q4 -->|"Yes"| MA["Multi-Agent (1.4)<br/>Coordinator-Subagent / Fan-Out-In<br/>+ Structured JSON Contracts"]
```

### Decision Tree 1B — Chọn Execution Mode & Độ bền Hệ thống (1.2)

```mermaid
flowchart TD
    REQ["Cần gọi Claude ở Production (1.2)"] --> Q1{"Xử lý lô offline lớn (10k+ docs),<br/>chấp nhận chờ tới 24h & muốn giảm 50% chi phí?"}
    Q1 -->|"Yes"| BATCH["Message Batch API (1.2)<br/>(Bắt buộc test mẫu nhỏ trước!)"]
    Q1 -->|"No"| Q2{"Traffic tăng đột biến (429),<br/>tác vụ dài, trả kết quả qua webhook/email?"}
    Q2 -->|"Yes"| QUEUE["Async Queue + Workers<br/>+ Backoff & Jitter + Idempotency (1.2)"]
    Q2 -->|"No (Real-time)"| Q3{"User đang chờ trên UI<br/>và cần giảm TTFT?"}
    Q3 -->|"No (Backend / JSON downstream)"| SYNC["Synchronous Non-Streaming<br/>+ Schema Validation (1.2)"]
    Q3 -->|"Yes"| Q4{"Compliance cấm tuyệt đối hiện nội dung<br/>chưa hậu kiểm dù 0.1 giây?"}
    Q4 -->|"Yes"| BUF["Buffer Non-Streaming + Post-Check<br/>rồi mới render UI (1.2 · 5.1)"]
    Q4 -->|"No"| STREAM["Synchronous + Streaming (SSE)<br/>+ Response/Prompt Cache + Circuit Breaker (1.2)"]
```

### Decision Tree 1C — Chọn Tầng Runtime / Build Path Ownership (1.1)

```mermaid
flowchart TD
    R["Ai sở hữu Agent Loop & Runtime? (1.1)"] --> Q1{"Cần nhúng vào ứng dụng/backend riêng?"}
    Q1 -->|"No (Dùng trực tiếp nội bộ)"| CAI["Claude.ai / Claude for Enterprise<br/>(Projects · Skills · Connectors — Zero Code)"]
    Q1 -->|"Yes"| Q2{"Là Workflow cố định / 1-shot HOẶC bắt buộc<br/>Bedrock/Vertex (VPC · EU Residency · FedRAMP)?"}
    Q2 -->|"Yes"| MSG["Messages API (Direct / Bedrock / Vertex)<br/>100% BẠN tự quản loop, state & runtime"]
    Q2 -->|"No (Agent tự chủ đa bước)"| Q3{"Muốn Anthropic lo trọn sandbox,<br/>durable session log & crash recovery (zero infra)?"}
    Q3 -->|"Yes"| MGD["Claude Managed Agents<br/>(Agents · Environments · Sessions · Events)"]
    Q3 -->|"No (Phải tự host trong VPC/container nội bộ)"| SDK["Claude Agent SDK (Python / TS)<br/>Harness có sẵn (hooks · subagents · compaction) chạy trong hạ tầng của bạn"]
```

### Cây mục lục Domain 1 (`1.1` → `1.6`)
- **[[Lesson 1.1 - From Business Problem to Claude Solution|1.1 From Business Problem to Claude Solution]]**
  - 5 quyết định tuần tự: *Step 1 Problem (`WHY`: Baseline · Target · Constraints · Scope) → Step 2 Tasks (One Clear Test) → Step 3 Owners (Claude · Code · Specialized System · HITL) → Step 4 Build Path (Hard Constraints First · Runtime Tiers: Claude.ai / Managed Agents / Agent SDK / Messages API) → Step 5 Falsifiable Success Criteria (Counter-Metrics)*
- **[[Lesson 1.2 - Designing the End-to-End Architecture|1.2 Designing the End-to-End Architecture]]**
  - 4 lớp kiểm soát quanh Claude: *Pre-Processing → Orchestration → Inference → Post-Processing*
  - Execution Modes: *Sync Non-Stream · Sync + Streaming (TTFT) · Async Queue · Message Batch API*
  - Reliability Patterns: *Exponential Backoff + Jitter (chống Thundering Herd) · Response & Prompt Cache · Circuit Breaker · Graceful Degradation · External State & Idempotency*
- **[[Lesson 1.3 - Augmented LLM, Workflow, or Agent|1.3 Augmented LLM, Workflow, or Agent]]**
  - Thang chọn kiến trúc: *Augmented LLM → Deterministic Workflow → Autonomous Agent*
  - 5 Composable Workflows: *Prompt Chaining · Routing · Parallelization (Sectioning/Voting) · Orchestrator–Workers · Evaluator–Optimizer*
- **[[Lesson 1.4 - Multi-Agent Systems and Orchestration|1.4 Multi-Agent Systems and Orchestration]]**
  - 4 lý do dùng: *Context Bloat · Tool Overload · Privilege Isolation · Parallel Exploration*
  - Topologies: *Coordinator–Subagent · Parallel Fan-Out/Fan-In · Explicit Handoff*
  - State Passing: *Structured Contracts · Shared Scratchpad*
  - 4 Failure Modes: *Compounded Latency/Cost · Context Drift · Infinite Ping-Pong · Race Conditions*
- **[[Lesson 1.5 - Decomposing Complex Problems|1.5 Decomposing Complex Problems]]**
  - 4 nguyên tắc: *Single Responsibility · I/O JSON Contracts · Failure Domain Isolation · Stage-Specific Model Sizing* · Bẫy *Over-Decomposition*
- **[[Lesson 1.6 - Tying Solutions to Business Value|1.6 Tying Solutions to Business Value]]**
  - *Tech Metrics → Business KPIs · True TCO · Build vs. Buy vs. No LLM · Phased Rollout (cấm Big-Bang)*

---

## 2. [[Domain-2 Models, Prompting & Context Engineering|Domain 2 — Models, Prompting & Context Engineering (13%)]]

### Decision Tree 2A — Chọn Model Tier & Kỹ thuật Prompting (2.1 · 2.3)

```mermaid
flowchart TD
    T["Tác vụ cần Claude (2.1 · 2.3)"] --> Q1{"Tải hỗn hợp: 70–80% dễ<br/>+ 20–30% khó?"}
    Q1 -->|"Yes"| ROUTE["Model Routing / Cascading (2.1)<br/>Haiku xử lý ca dễ → Sonnet/Opus cho ca khó"]
    Q1 -->|"No"| Q2{"Tác vụ đơn giản (phân loại, trích xuất nhanh)<br/>& SLA latency/cost cực gắt?"}
    Q2 -->|"Yes"| HAIKU["Claude Haiku + Pin Snapshot ID (2.1)"]
    Q2 -->|"No"| Q3{"Lập luận cực phức tạp, mơ hồ,<br/>kiến trúc/pháp lý rủi ro cao?"}
    Q3 -->|"Yes"| OPUS["Claude Opus (hoặc Sonnet + Extended Thinking)<br/>— đo trên Golden Eval trước (2.1)"]
    Q3 -->|"No"| SONNET["Claude Sonnet — Mặc định cân bằng (2.1)"]

    HAIKU & SONNET & OPUS & ROUTE --> P1["Bước 1 Prompt: Explicit Zero-Shot<br/>+ XML Tags + JSON Schema (2.2 · 2.3)"]
    P1 --> PQ1{"Vẫn sai format / lệch edge case?"}
    PQ1 -->|"Yes"| P2["Bước 2: Thêm 3–5 Few-Shot Examples<br/>đa dạng & bao phủ edge case (2.3)"]
    PQ1 -->|"No"| DONE["Đạt chuẩn — Dừng (tiết kiệm token)"]
    P2 --> PQ2{"Vẫn sai logic suy luận đa bước?"}
    PQ2 -->|"Yes"| P3["Bước 3: CoT / Extended Thinking<br/>(có budget_tokens — 2.3)"]
    PQ2 -->|"No"| DONE
```

### Decision Tree 2B — Chiến lược Quản lý Context & Tái sử dụng (2.2 · 2.4 · 2.5)

```mermaid
flowchart TD
    C["Dữ liệu & Lịch sử vào Context (2.4 · 2.5)"] --> Q1{"Kho tài liệu nhỏ & ổn định<br/>(< 50k–100k tokens), cần tổng hợp toàn cục?"}
    Q1 -->|"Yes"| FULL["Full Context Loading + Prompt Caching (2.4 · 2.5)<br/>Xếp Tĩnh → Động: tools → system → docs → user"]
    Q1 -->|"No (hàng nghìn/triệu docs hoặc đổi liên tục)"| RAG["Dùng RAG / Progressive Disclosure (2.4 · 3.8)<br/>(Tránh Lost in the Middle)"]

    FULL & RAG --> Q2{"Hội thoại dài / Agent nhiều lượt<br/>bị phình token & tụt chất lượng?"}
    Q2 -->|"Yes"| Q3{"Tác nhân gây phình chính là gì?"}
    Q3 -->|"Tool JSON rác khổng lồ"| PRUNE["Tool Output Pruning ở Middleware (2.4)"]
    Q3 -->|"Lịch sử hội thoại quá dài"| COMP["Structured Context Compaction<br/>(giữ ràng buộc cứng + K lượt cuối — 2.4)"]
    Q3 -->|"Cần trạng thái bền vững dài hạn"| EXT["Externalized State / Scratchpad (DB — 2.4)"]
    Q2 -->|"No"| SEC["Bọc dữ liệu không tin cậy bằng XML Tags<br/>+ Khóa bảo mật ở Code Guardrails (2.2)"]
```

### Cây mục lục Domain 2 (`2.1` → `2.5`)
- **[[Lesson 2.1 - Choosing a Claude Model by Trade-Off|2.1 Choosing a Claude Model by Trade-Off]]**
  - *Haiku · Sonnet · Opus · Model Routing · Model Cascading · Right-Sizing per Stage · Extended Thinking · Hard-Constraint Filtering & Model Pinning*
- **[[Lesson 2.2 - System Prompts, Templates and Guardrails|2.2 System Prompts, Templates and Guardrails]]**
  - *Production System Prompt Anatomy · XML Trust Boundary Isolation · Prompt Guardrails (mềm) vs. Code Guardrails (cứng)*
- **[[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought|2.3 Zero-Shot, Few-Shot and Chain-of-Thought]]**
  - *Prompting Escalation Ladder (Zero-Shot → Few-Shot → CoT → Extended Thinking) · High-Signal Few-Shot Rules*
- **[[Lesson 2.4 - Context Windows and Token Management|2.4 Context Windows and Token Management]]**
  - *Lost in the Middle · Full Context (+ Cache) vs. RAG · 4 chiến lược chống tràn: Sliding Window · Structured Compaction · Tool Output Pruning · Externalized State*
- **[[Lesson 2.5 - Reuse with Caching, Modules and Skills|2.5 Reuse with Caching, Modules and Skills]]**
  - *Prompt Caching (KV-Cache, Prefix Tĩnh→Động, TTL) · Prompt Modules · Skills & Progressive Disclosure*

---

## 3. [[Domain-3 Integration|Domain 3 — Integration (19%)]]

### Decision Tree 3A — Chọn Mẫu Tích hợp & Bảo mật Tool/Auth (3.1 · 3.2 · 3.7)

```mermaid
flowchart TD
    N["Agent cần tích hợp hệ thống ngoài (3.7)"] --> Q1{"Đầu bên kia là một Agent độc lập khác<br/>(có quy trình riêng, ranh giới tổ chức/bảo mật riêng)?"}
    Q1 -->|"Yes"| A2A["Agent-to-Agent (A2A) — Chiều ngang (3.7)"]
    Q1 -->|"No (Tools / Data — chiều dọc)"| Q2{"Cần chuẩn hóa kết nối nhiều client AI<br/>với nhiều nguồn dữ liệu/tool tái sử dụng?"}
    Q2 -->|"Yes"| MCP["MCP (Model Context Protocol) (3.7)"]
    Q2 -->|"No"| Q3{"Cần thao tác file/build/test/script<br/>trong môi trường dev/coding?"}
    Q3 -->|"Yes"| CLI["CLI trong Sandboxed Shell (3.7)"]
    Q3 -->|"No (1 app, cần hiệu năng/kiểm soát cực chặt)"| API["Direct API Integration (3.7)"]

    A2A & MCP & CLI & API --> SEC["Kiểm tra Ranh giới Bảo mật Bắt buộc (3.1 · 3.2)<br/>• Tách Read vs. Write · Draft-First · Least Privilege<br/>• Chặn Lethal Trifecta & Confused Deputy (OBO JWT)<br/>• KHÔNG để LLM tự điền user_id / secret"]
```

### Decision Tree 3B — Chọn Chiến lược Truy xuất RAG & Nạp Ngữ cảnh (3.5 · 3.6 · 3.8)

```mermaid
flowchart TD
    Q["Truy vấn tìm kiếm / nạp tri thức (3.5 · 3.6 · 3.8)"] --> T1{"Cần tính toán chính xác, đếm/tổng,<br/>hoặc trạng thái live (tồn kho, số dư)?"}
    T1 -->|"Yes"| SQL["Structured SQL / Deterministic API<br/>+ Metadata Filter (3.6)"]
    T1 -->|"No"| T2{"Cần lọc quyền truy cập theo user/tenant?"}
    T2 -->|"Yes"| ACL["BẮT BUỘC Pre-Retrieval ACL Filtering<br/>trước khi tìm kiếm (3.2)"]
    T2 -->|"No"| T3
    ACL --> T3{"Có mã định danh hiếm (SKU, mã lỗi, số điều luật)<br/>lẫn câu hỏi ngữ nghĩa?"}
    T3 -->|"Yes"| HYB["Hybrid Search (BM25 + Dense Vector + RRF)<br/>+ Two-Stage Cross-Encoder Reranker (3.6)"]
    T3 -->|"No"| T4{"Cần suy luận bắc cầu nhiều thực thể<br/>(multi-hop relationships)?"}
    T4 -->|"Yes"| GR["Knowledge Graph / GraphRAG (3.6)"]
    T4 -->|"No"| T5{"Thư viện tool/SOP khổng lồ,<br/>truy vấn đa bước chưa rõ cần tài liệu nào?"}
    T5 -->|"Yes"| PROG["Progressive Disclosure (3 tầng)<br/>hoặc Agentic Retrieval (3.6 · 3.8)"]
    T5 -->|"No"| VEC["Structure-Aware / Contextual Retrieval<br/>+ Dense Vector + Reranker (3.5 · 3.6)"]
```

### Decision Tree 3C — Tối ưu Độ trễ & Scale Telemetry (3.3 · 3.4)

```mermaid
flowchart TD
    L["Hệ thống chậm (vỡ P95 SLA) hoặc Scale lớn (3.3 · 3.4)"] --> S0["Bước 0: Profile điểm nghẽn thật<br/>(TTFT · Retrieval · Tool RTT · Output Tokens)"]
    S0 --> Q1{"Nghẽn ở Prefix dài lặp lại?"}
    Q1 -->|"Yes"| C1["Bật Prompt Caching (0% tụt chất lượng — 3.3)"]
    Q1 -->|"No"| Q2{"Nghẽn do gọi nhiều tool/check nối tiếp?"}
    Q2 -->|"Yes"| C2["Parallel Tool Execution / Sectioning (1.3 · 3.3)"]
    Q2 -->|"No"| Q3{"Nghẽn ở Perceived Latency / Output quá dài?"}
    Q3 -->|"Yes"| C3["SSE Streaming + Rút gọn Output/JSON (3.3 · 4.5)"]
    Q3 -->|"No"| C4["Model Routing / Hạ Effort + Kiểm chứng Golden Eval (3.3)"]

    C1 & C2 & C3 & C4 --> OBS["Observability ở Quy mô Lớn (3.4)<br/>Async Non-Blocking OTel + PII Scrubbing<br/>+ Tail-Based Sampling (100% lỗi/chậm · 1–5% thường)"]
```

### Cây mục lục Domain 3 (`3.1` → `3.8`)
- **[[Lesson 3.1 - Spotting Over-Privileged Tool Configs|3.1 Spotting Over-Privileged Tool Configs]]** — *6 dấu hiệu quá quyền · Lethal Trifecta · Least Privilege · Draft-First · Idempotency*
- **[[Lesson 3.2 - Auth and Authorization Gaps|3.2 Auth and Authorization Gaps]]** — *AuthN vs. AuthZ · Confused Deputy (OBO) · Pre-Retrieval ACL Filtering · Identity/Secret Hygiene*
- **[[Lesson 3.3 - Accuracy vs Latency Trade-Offs|3.3 Accuracy vs Latency Trade-Offs]]** — *4 thành phần độ trễ · Thang tối ưu không tụt chất lượng trước*
- **[[Lesson 3.4 - Observability for Agents at Scale|3.4 Observability for Agents at Scale]]** — *4 trụ cột OTel · Head-Based vs. Tail-Based Sampling · Async Export & PII Scrubbing*
- **[[Lesson 3.5 - RAG Pipelines, Chunking and Indexing|3.5 RAG Pipelines, Chunking and Indexing]]** — *5 kiểu Chunking (Fixed · Recursive · Semantic · Hierarchical · Contextual Retrieval) · Tombstoning (chống Zombie Docs) · Blue/Green Re-Indexing*
- **[[Lesson 3.6 - Choosing a Retrieval Strategy|3.6 Choosing a Retrieval Strategy]]** — *7 chiến lược (BM25 · Dense · Hybrid+RRF · Reranker · SQL · GraphRAG · Agentic) · Query Transformation (Rewriting · Decomposition · HyDE)*
- **[[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent|3.7 MCP, API-CLI or Agent-to-Agent]]** — *MCP (dọc) vs. A2A (ngang) vs. Direct API vs. Sandboxed CLI*
- **[[Lesson 3.8 - Progressive vs Full Context Loading|3.8 Progressive vs Full Context Loading]]** — *Full vs. Progressive (3 tầng) vs. Hybrid Context Loading*

---

## 4. [[Domain-4 Evaluation, Testing & Optimization|Domain 4 — Evaluation, Testing & Optimization (16%)]]

### Decision Tree 4A — Khoanh vùng Nguyên nhân Gốc Lỗi Hệ thống (4.1 · 4.4)

```mermaid
flowchart TD
    F["Phát hiện lỗi trên Eval / Production (4.4)<br/>(Đọc toàn bộ OTel Trace end-to-end)"] --> Q1{"1. Tài liệu nguồn trong Index có sạch,<br/>đủ bảng biểu & còn mới không?"}
    Q1 -->|"No"| F1["Sửa Layer 1: Ingestion & Chunking (3.5 · 4.4)<br/>Layout parser · Incremental sync · Tombstoning"]
    Q1 -->|"Yes"| Q2{"2. Bộ Retrieval có lấy ĐÚNG chunk<br/>chứa đáp án vào Top-K không?"}
    Q2 -->|"No"| F2["Sửa Layer 2: Retrieval (3.6 · 4.4)<br/>Hybrid BM25+Dense · Reranker · Query Rewrite"]
    Q2 -->|"Yes"| Q3{"3. Đáp án CÓ trong context nhưng bị model<br/>bỏ sót hoặc rối sau nhiều lượt?"}
    Q3 -->|"Yes"| F3["Sửa Layer 3: Context & Prompt (2.4 · 4.4)<br/>Giảm nhiễu top-k · XML rõ · Compaction · Pruning"]
    Q3 -->|"No"| Q4{"4. Lỗi nằm ở gọi sai tool, lặp vòng,<br/>hay sai schema tham số?"}
    Q4 -->|"Yes"| F4["Sửa Layer 5: Tool & Orchestration (3.1 · 4.4)<br/>Siết schema · Mô tả tool rõ · Max turns · Code validator"]
    Q4 -->|"No"| F5["Sửa Layer 4: Generation & Reasoning (2.1 · 2.3)<br/>Few-shot · CoT / Extended Thinking · Nâng tier model"]
    F1 & F2 & F3 & F4 & F5 --> LOCK["Khóa hồi quy: Thêm ca lỗi vào Golden Dataset (4.2 · 4.4)"]
```

### Decision Tree 4B — Chọn Grader, Phát hành An toàn & Tối ưu Chi phí (4.1 · 4.2 · 4.3 · 4.5 · 4.6)

```mermaid
flowchart TD
    CH["Thay đổi 1 biến duy nhất<br/>(Prompt HOẶC Model HOẶC Retrieval — 4.3)"] --> G["Chọn Grader Đánh giá (4.1)<br/>• Logic/JSON/Exact → Code Grader (nhanh, rẻ)<br/>• Sắc thái/Chất lượng → LLM-as-a-Judge (CoT + Rubric + Calibrate SME)<br/>• Rủi ro cao/Định chuẩn → Human SME"]
    G --> OFF{"Pass Offline Golden Set<br/>+ Held-Out Test + Safety Floor? (4.2)"}
    OFF -->|"No"| FIX["Chẩn đoán & sửa offline (KHÔNG đẩy production)"]
    OFF -->|"Yes"| Q1{"Hệ thống rủi ro cao / cần đo latency & lỗi<br/>với ZERO rủi ro user?"}
    Q1 -->|"Yes"| SHAD["Shadow Deployment — chạy ngầm 2x cost (4.3)<br/>(KHÔNG dùng để đo CSAT/UX!)"]
    Q1 -->|"No"| CAN
    SHAD --> CAN["Canary Rollout (1%→5%→25%)<br/>hoặc Live A/B Test (Sticky User/Session · Đủ cỡ mẫu — 4.3)"]
    CAN --> Q2{"Primary KPI thắng &<br/>MỌI Guardrail Metric còn nguyên?"}
    Q2 -->|"Yes"| PROM["Promote 100% + Giám sát OTel & Drift (4.6)"]
    Q2 -->|"No"| RB["Instant Rollback qua Versioned Flag (4.3)"]
```

### Cây mục lục Domain 4 (`4.1` → `4.6`)
- **[[Lesson 4.1 - Defining Evaluation Metrics|4.1 Defining Evaluation Metrics]]** — *4 trụ cột · 3-Tier Grader (Code → LLM-as-a-Judge → Human SME) · Chống bias cho Judge*
- **[[Lesson 4.2 - Eval Datasets and Test Harnesses|4.2 Eval Datasets and Test Harnesses]]** — *Golden Dev vs. Held-Out Test (chống overfitting) · Real Logs vs. Synthetic · CI/CD Gates*
- **[[Lesson 4.3 - A-B Tests and Iteration|4.3 A/B Tests and Iteration]]** — *Offline → Shadow → Canary → A/B · 5 kỷ luật (Single Variable · Sticky Bucketing · No Peeking · Guardrails · Fast Rollback)*
- **[[Lesson 4.4 - Diagnosing Claude System Failures|4.4 Diagnosing Claude System Failures]]** — *5 tầng lỗi · Triage Retrieval vs. Generation · Open/Axial Coding & Pareto 80/20*
- **[[Lesson 4.5 - Token, Latency and Cost vs Performance|4.5 Token, Latency and Cost vs Performance]]** — *Output Token Asymmetry · Latency Anatomy (TTFT/TPOT/P95) · Risk-Ordered Optimization*
- **[[Lesson 4.6 - Monitoring with Logs and Observability|4.6 Monitoring with Logs and Observability]]** — *OTel Distributed Trace · Continuous Improvement Flywheel · Drift Alerting · Privacy-Safe Logging*

---

## 5. [[Domain-5 Governance, Safety & Risk|Domain 5 — Governance, Safety & Risk (14%)]]

### Decision Tree 5A — Chọn Guardrail, Fail Policy & Cấp độ HITL (5.1 · 5.2 · 5.3)

```mermaid
flowchart TD
    ACT["Kiểm soát An toàn & Rủi ro Hành động (5.1 · 5.3)"] --> Q1{"Quy tắc tuyệt đối (RBAC, PII, toán học,<br/>schema, chặn lệnh nguy hiểm)?"}
    Q1 -->|"Yes"| CODEG["Deterministic Code / Regex / RBAC Gate (5.1)<br/>(KHÔNG bao giờ chỉ dặn trong Prompt!)"]
    Q1 -->|"No (ngữ nghĩa: độc hại, chính sách, ảo giác)"| MLG["Dedicated ML Classifier (nhanh)<br/>hoặc LLM-as-a-Judge (chuyên sâu) (5.1)"]

    CODEG & MLG --> Q2{"Khi chính dịch vụ Guardrail bị lỗi/timeout:<br/>Hành động có rủi ro bảo mật/pháp lý cao?"}
    Q2 -->|"Yes"| FC["Fail-Closed — Mặc định CHẶN (5.1)"]
    Q2 -->|"No (tác vụ nhẹ, ưu tiên uptime)"| FO["Fail-Open — Cho qua + Ghi log cảnh báo (5.1)"]

    FC & FO --> Q3{"Tác động nghiệp vụ của hành động<br/>(Risk-Tiered Autonomy — 5.3)?"}
    Q3 -->|"Thấp & đảo ngược được"| AUTO["Tự động thực thi + Post-Hoc Audit (5.3)"]
    Q3 -->|"Trung bình / Độ tin cậy thấp"| EXC["Escalation theo ngoại lệ (Confidence/Policy Trigger)"]
    Q3 -->|"Cao & KHÔNG đảo ngược (tiền lớn, y tế, pháp lý)"| HITL["Mandatory Pre-Execution HITL (5.3)<br/>Evidence Package + Chống Rubber-Stamping (Honeypot)"]
```

### Decision Tree 5B — Chọn Kênh Triển khai Tuân thủ Pháp lý (5.4)

```mermaid
flowchart TD
    COMP["Yêu cầu Tuân thủ Doanh nghiệp (5.4)"] --> Q1{"Cơ quan liên bang Mỹ / Quốc phòng /<br/>FedRAMP Moderate hoặc High?"}
    Q1 -->|"Yes"| FED["BẮT BUỘC AWS GovCloud Bedrock hoặc<br/>GCP Assured Workloads (ATO · FIPS 140-2/3 · Zero Egress)"]
    Q1 -->|"No"| Q2{"Dữ liệu y tế Mỹ (PHI) thuộc HIPAA?"}
    Q2 -->|"Yes"| HIP["BAA khép kín MỌI mắt xích (Model + DB + Logging!)<br/>+ Minimum Necessary (Tokenize/Post-Merge) + ZDR + Audit Log"]
    Q2 -->|"No"| Q3{"Dữ liệu cá nhân công dân EU (GDPR)?"}
    Q3 -->|"Yes"| GDPR["EU Regional Endpoint (Bedrock/Vertex EU) + ZDR<br/>+ Lưu PII ở DB/RAG ngoài theo subject_id (Art. 17 — CẤM Fine-tune)<br/>+ HITL cho quyết định tự động (Art. 22) + DPIA"]
    Q3 -->|"No (Doanh nghiệp thương mại chuẩn)"| COM["Anthropic Enterprise API (ZDR) hoặc Bedrock/Vertex VPC<br/>+ PII Scrubbing trước khi lưu Log"]
```

### Cây mục lục Domain 5 (`5.1` → `5.5`)
- **[[Lesson 5.1 - Guardrails and Safety Controls|5.1 Guardrails and Safety Controls]]** — *4 lớp Defense-in-Depth · Code vs. Classifier vs. Judge vs. Prompt · Fail-Closed vs. Fail-Open · Shadow → Canary → Enforce*
- **[[Lesson 5.2 - LLM Risks, Limits and Failure Modes|5.2 LLM Risks, Limits and Failure Modes]]** — *3 mặt trận rủi ro: Epistemic (Hallucination/Sycophancy) · Adversarial (Injection/Exfiltration/Excessive Agency) · Systemic (Drift/Loops/DoS)*
- **[[Lesson 5.3 - Human-in-the-Loop Review|5.3 Human-in-the-Loop Review]]** — *4 cấp tự chủ · Evidence Package · 5 biện pháp chống Rubber-Stamping (Honeypot, Anti-Anchoring, Metrics)*
- **[[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP|5.4 Compliance — GDPR, HIPAA, FedRAMP]]** — *Deployment Boundaries · GDPR (Art. 17/22) · HIPAA (End-to-End BAA + Minimum Necessary) · FedRAMP (ATO/FIPS) · Audit vs. Privacy*
- **[[Lesson 5.5 - Bias, Fairness and Transparency|5.5 Bias, Fairness and Transparency]]** — *Proxy Variable Trap · Disaggregated Evals · Counterfactual Testing · Unfaithful CoT Trap · 3 trụ cột Transparency*

---

## 6. [[Domain-6 Stakeholders & Lifecycle|Domain 6 — Stakeholders & Lifecycle (14%)]]

### Decision Tree 6 — Quản trị SLA, Vận hành Day-2 Drift & Vòng đời Model (6.1 – 6.5)

```mermaid
flowchart TD
    LIFE["Tình huống Stakeholder & Vòng đời Production (6.1 – 6.5)"] --> Q1{"Stakeholder đòi SLA 0% ảo giác<br/>hoặc SLA cao hơn API thượng nguồn?"}
    Q1 -->|"Yes"| SLA["KHÔNG ký SLA bất khả thi! (6.2 · 6.3)<br/>• Ghi giới hạn vào ADR → Calibrated Trust<br/>• Đổi sang SLO đo được + Error Budget<br/>• Phá trần thượng nguồn bằng Graceful Degradation / Multi-Region"]
    Q1 -->|"No"| Q2{"Model cũ sắp ngừng hỗ trợ (Deprecation)<br/>hoặc muốn nâng cấp Model mới?"}
    Q2 -->|"Yes"| MIG["6-Step Model Migration Playbook (6.5)<br/>Inventory Pins → Full Offline Eval → Soi Behavioral Shifts<br/>→ Recalibrate Prompts → Shadow/Canary → Cutover + Rollback Flag"]
    Q2 -->|"No"| Q3{"Hệ thống tụt chất lượng sau Go-Live (Day-2)?"}
    Q3 -->|"Yes"| DRIFT["Xác định loại Drift (6.5) & Kết hợp Implicit+Explicit Feedback (6.3)<br/>• Tài liệu cũ → Data/Knowledge Drift (Re-index)<br/>• User hỏi kiểu mới → Input Drift (Cập nhật Golden Set)<br/>• Sửa prompt/model → Behavioral Drift (Regression Gate)<br/>• KPI hết giá trị → Business Drift (Rà soát hoặc Graceful Sunset)"]
    Q3 -->|"No (Mở rộng / Đóng hệ thống)"| DOC["Cập nhật Bộ 4 tài liệu (6.4): ADR · Blueprint · Deploy Guide · 3AM Runbook<br/>(Nếu khai tử: Notice · Archival · PII Purge · Revoke Keys — 6.5)"]
```

### Cây mục lục Domain 6 (`6.1` → `6.5`)
- **[[Lesson 6.1 - Structured Discovery and Requirements|6.1 Structured Discovery and Requirements]]** — *Hidden Veto Holders (Legal/InfoSec) · RACI · Discovery 5 bước · FR vs. NFR · Chặn Scope Creep*
- **[[Lesson 6.2 - Presenting Decisions and Trade-Offs|6.2 Presenting Decisions and Trade-Offs]]** — *4 ngôn ngữ giao tiếp · Trade-Off Matrix · Calibrated Trust*
- **[[Lesson 6.3 - Feedback Loops, Expectations and SLAs|6.3 Feedback Loops, Expectations and SLAs]]** — *SLI/SLO/SLA & Error Budget · Upstream Dependency Ceiling · Implicit + Explicit Feedback · Automation Bias vs. Algorithm Aversion*
- **[[Lesson 6.4 - Architecture Docs and Deployment Guides|6.4 Architecture Docs and Deployment Guides]]** — *Bộ 4 tài liệu (ADR · Blueprint · Deploy Guide · 3AM AI Runbook) · ORR*
- **[[Lesson 6.5 - Guiding the Solution Lifecycle|6.5 Guiding the Solution Lifecycle]]** — *6-Step Model Migration · 4 dạng Day-2 Drift · Controlled Expansion · Graceful Sunsetting*

---

## 7. [[Domain-7 Developer Productivity & Enablement|Domain 7 — Developer Productivity & Enablement (7%)]]

### Decision Tree 7A — Chọn Công cụ Cấu hình & Mở rộng Claude Code (7.1 · 7.2)

```mermaid
flowchart TD
    CC["Cần chuẩn hóa / mở rộng Claude Code cho Team (7.1 · 7.2)"] --> Q1{"Chính sách bảo mật toàn công ty<br/>CẤM dev tự tắt/ghi đè (OTel, deny, lock mode)?"}
    Q1 -->|"Yes"| MGD["managed-settings.json (OS/MDM Policy — 7.1)"]
    Q1 -->|"No"| Q2{"Quy tắc BẮT BUỘC 100% hoặc tự động chạy<br/>quanh tool (chặn sửa file, auto-lint, quét secret)?"}
    Q2 -->|"Yes"| HOOK["Deterministic Hooks (7.1)<br/>PreToolUse (exit 2 chặn) · PostToolUse (lint nhanh) · Stop (test)"]
    Q2 -->|"No"| Q3{"Cần kết nối tool/dữ liệu ngoài dùng chung<br/>(Jira, GitHub, Sentry)?"}
    Q3 -->|"Yes"| MCP7[".mcp.json trong Git + Env Vars/OAuth<br/>(KHÔNG hardcode secret — 7.1)"]
    Q3 -->|"No"| Q4{"Cần cô lập context khi khám phá/review lớn,<br/>hay chạy song song nhiều branch / CI?"}
    Q4 -->|"Cô lập context / tách quyền"| SUB["Subagents: Read-Only Explorer · Independent Reviewer (7.2)"]
    Q4 -->|"Song song / Tự động hóa CI"| PAR["Git Worktrees (đa nhánh) · Headless CI claude -p<br/>+ Sandbox + --max-turns + --max-budget-usd (7.2)"]
    Q4 -->|"Hướng dẫn mềm / Workflow lặp lại"| DOC7["• Quy ước repo chung → CLAUDE.md gọn (phân tầng subdir)<br/>• Quy trình gõ tay lặp lại → Custom Slash Commands<br/>• Playbook chuyên sâu nạp dần → Skills (7.1 · 7.2)"]
```

### Decision Tree 7B — Triage 5 Tầng Sự cố Vận hành Claude Code (7.3)

```mermaid
flowchart TD
    INC["Sự cố vận hành Claude Code (7.3)<br/>(Chậm · Tụt chất lượng · Lỗi tool · Đốt tiền)"] --> Q1{"1. Lệnh bị chặn đột ngột hoặc<br/>mỗi lần sửa file bị đơ lâu?"}
    Q1 -->|"Yes"| F1["FM2: Hook Failure / Latency (7.3)<br/>Kiểm tra exit code 2 · Giữ PostToolUse siêu nhẹ,<br/>đẩy full test sang Stop / CI"]
    Q1 -->|"No"| Q2{"2. Tool MCP báo lỗi parse JSON,<br/>mất kết nối hay 401/403?"}
    Q2 -->|"Yes"| F2["FM3: MCP Transport & Auth (7.3)<br/>Kiểm tra ô nhiễm stdout ở stdio · Kiểm tra OAuth/Env Var"]
    Q2 -->|"No"| Q3{"3. Context phình to ở turn 1<br/>hoặc lú dần ở turn 20+?"}
    Q3 -->|"Yes"| F3["FM1: Context Bloat (7.3)<br/>Chạy /context · Cắt tool MCP thừa · Tách subdir CLAUDE.md<br/>· Dùng /clear (đổi task), /compact (giữ task), Subagents"]
    Q3 -->|"No"| Q4{"4. Agent/CI lặp vô tận, đốt tiền đột biến?"}
    Q4 -->|"Yes"| F4["FM4: Runaway Tool Loops (7.3)<br/>Preflight check · --max-turns · --max-budget-usd · Fatal exit"]
    Q4 -->|"No"| F5["FM5: Soi OTel Telemetry (7.3)<br/>cache_read vs cache_write · Top cost repos<br/>(Giữ OTel metrics, tắt log payload code/prompt thô!)"]
```

### Cây mục lục Domain 7 (`7.1` → `7.3`)
- **[[Lesson 7.1 - Configuring Claude Code for a Team|7.1 Configuring Claude Code for a Team]]** — *5 tầng `CLAUDE.md` · `managed-settings.json` vs. `Hooks` vs. `CLAUDE.md` · Exit Code 2 · Permission Modes & Sandboxing · `.mcp.json`*
- **[[Lesson 7.2 - Improving Dev Workflows with AI|7.2 Improving Dev Workflows with AI]]** — *Explore → Plan Mode → Implement → Verify · Ma trận Extension Primitives · Subagents · Git Worktrees · Headless CI (`claude -p`)*
- **[[Lesson 7.3 - Debugging Claude Code in Operations|7.3 Debugging Claude Code in Operations]]** — *5 Failure Modes: Context Bloat · Hook Latency · MCP Transport/Auth · Runaway Loops · OTel Telemetry*

---

## Liên kết nhanh
- Hub chính: [[Hub - CCAR-P]]
- Thuật ngữ cốt lõi: [[CCAR-P Glossary - Core Terms]]
- Tổng hợp bẫy thi: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]]
