---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-01
exam_weight: 19%
tags:
  - type/note
  - topic/ccar-p
  - domain-3
  - integration
  - rag
  - mcp
  - security
---

# Domain 3: Integration (19%)
*Tích hợp Hệ thống, Bảo mật Công cụ, RAG & Khả năng Quan sát (≈ 12 câu thi — Domain lớn nhất đề)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 3 (19%, ~12 questions)** is the **largest single domain** on the CCAR-P exam. It tests whether you can connect Claude safely and reliably to real enterprise systems: eliminating over-privileged tools and auth gaps, engineering latency–accuracy trade-offs, instrumenting agent observability at scale, building production RAG & retrieval pipelines, choosing between MCP / direct APIs / CLI / A2A, and deciding between progressive vs. full context loading.
>
> **VI:** **Domain 3 (19%, khoảng 12 câu)** là **miền kiến thức chiếm tỷ trọng lớn nhất** toàn bài thi. Đề kiểm tra năng lực đưa Claude từ bản thử nghiệm (PoC) vào hạ tầng doanh nghiệp thực thụ: **khóa chặt quyền công cụ & xác thực/phân quyền (AuthN/AuthZ)**, tối ưu đánh đổi **độ chính xác vs. độ trễ**, thiết kế **observability cho agent ở quy mô lớn**, xây **RAG/Retrieval đúng bản chất bài toán**, chọn đúng giao thức tích hợp (**MCP vs. Direct API vs. CLI vs. A2A**) và nạp ngữ cảnh thông minh (**Progressive vs. Full Context Loading**).

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Domain 3

1. **Least privilege in tooling, zero trust in auth.** *(Quyền công cụ tối thiểu, phân quyền không tin mặc định)*
   - Một agent có tool quá rộng (`run_sql`, `exec_shell`, wildcard `write:*`) hoặc dùng chung một service account quyền admin sẽ trở thành **Confused Deputy** ngay khi gặp Indirect Prompt Injection. Luôn tách tool đọc/ghi, siết schema chặt, truyền danh tính người dùng thật (**On-Behalf-Of / OBO**) và ép phân quyền **ở tầng dữ liệu / trước khi truy xuất (pre-retrieval ACL)**.
2. **Optimize latency by eliminating serial bottlenecks before sacrificing accuracy.** *(Giảm độ trễ bằng tối ưu kiến trúc trước khi đánh đổi độ chính xác)*
   - Trước khi hạ cấp model hay bỏ reranker gây tụt chất lượng, hãy dùng **Parallel Tool Execution**, **Prompt Caching**, **Streaming (SSE)** và cắt giảm output tokens thừa. Luôn nhìn vào **P95/P99 latency** thay vì chỉ nhìn trung bình (P50).
3. **Standard APM cannot see agent failures—trace every step, scrub every secret.** *(APM truyền thống bị mù trước lỗi agent — phải trace từng bước và che PII)*
   - HTTP 200 OK vẫn có thể là một câu trả lời ảo giác, vòng lặp tool tốn tiền, hoặc rớt truy xuất. Dùng **Distributed Tracing (OpenTelemetry)** ghi lại đủ span (LLM, retrieval, tool, guardrail), **scrub PII trước khi đẩy log**, và dùng **Tail-Based Sampling** + xuất telemetry bất đồng bộ để không đội chi phí hay tăng độ trễ người dùng.
4. **Match retrieval & integration patterns to the workload, not the hype.** *(Chọn chiến lược truy xuất và giao thức tích hợp theo bài toán, không theo trào lưu)*
   - **Vector search không thay được SQL** cho phép đếm/tổng hợp hay lọc chính xác; **Hybrid (BM25 + Dense) + Rerank** mới là nền chuẩn cho tìm kiếm doanh nghiệp. Tương tự, **MCP** tỏa sáng ở bài toán tích hợp **N×M** chuẩn hóa; **Direct API** thắng ở tích hợp 1-1 siêu thấp độ trễ; **CLI sandbox** hợp tác vụ dev/repo; **A2A** dành cho ủy quyền liên miền tự trị.
5. **Load only the context the model can attend to—progressively when libraries grow.** *(Nạp đúng ngữ cảnh model thực sự dùng — dùng nạp tuần tự khi kho công cụ/tài liệu phình to)*
   - **Full Context + Prompt Caching** rất mạnh với bộ tài liệu nhỏ/ổn định cần đối chiếu toàn cục. Nhưng khi có hàng chục–hàng trăm tool, SOP hoặc tệp tin, hãy chuyển sang **Progressive Context Loading** (nạp danh mục nhẹ trước, nạp chi tiết đúng lúc cần) để tránh **Lost in the Middle** và giảm chi phí token.

---

## 2. Lesson-by-Lesson Map (3.1 – 3.8) — Bản đồ 8 Bài học

| Lesson  | Topic (EN)                                             | Nội dung trọng tâm (VI)                                                                                                                                                                         |
| :------ | :----------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **3.1** | [[Lesson 3.1 - Spotting Over-Privileged Tool Configs]] | Nguyên lý Least Privilege cho tool/MCP, nhận diện wildcard scope & raw SQL/shell, tách Read/Write, giới hạn bán kính nổ (blast radius), HITL cho tác động phá hủy                               |
| **3.2** | [[Lesson 3.2 - Auth and Authorization Gaps]]           | AuthN vs. AuthZ, lỗi Confused Deputy, truyền danh tính người dùng (OBO / OAuth token exchange), lọc ACL **trước khi truy xuất (pre-retrieval)** trong RAG, cô lập đa khách hàng (multi-tenant)  |
| **3.3** | [[Lesson 3.3 - Accuracy vs Latency Trade-Offs]]        | Giải phẫu độ trễ (TTFT, TPOT, E2E, P95/P99), thực thi tool song song, Streaming vs. E2E, tầng Cache, đánh đổi top-k/reranker/reasoning budget                                                   |
| **3.4** | [[Lesson 3.4 - Observability for Agents at Scale]]     | Distributed Tracing (OTel spans cho LLM/Tool/RAG), chỉ số riêng cho agent, che lọc PII trước khi log, Tail-Based Sampling, xuất telemetry bất đồng bộ                                           |
| **3.5** | [[Lesson 3.5 - RAG Pipelines, Chunking and Indexing]]  | Đường ống Ingestion → Parse → Chunk → Metadata/ACL → Embed → Index; Fixed vs. Structure-Aware vs. Parent-Child vs. Contextual Retrieval; đồng bộ CDC, xóa tài liệu cũ, ghim phiên bản embedding |
| **3.6** | [[Lesson 3.6 - Choosing a Retrieval Strategy]]         | BM25 vs. Dense Vector vs. Hybrid (RRF) vs. Reranking vs. Metadata/SQL vs. GraphRAG vs. Agentic Retrieval; biến đổi truy vấn (Query Rewrite/Decomposition)                                       |
| **3.7** | [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent]]        | So sánh 4 mẫu tích hợp: **MCP** (chuẩn hóa N×M), **Direct API** (1-1 tốc độ cao), **CLI Sandbox** (dev/ops), **Agent-to-Agent (A2A)** (ủy quyền tự trị liên miền)                               |
| **3.8** | [[Lesson 3.8 - Progressive vs Full Context Loading]]   | Khi nào nạp toàn bộ (Full Context + Prompt Caching) vs. nạp dần (Progressive Disclosure / Deferred Tool Loading / Skills) vs. kiến trúc Hybrid                                                  |

```mermaid
flowchart TD
    S["1. Secure Tools & Auth (3.1 – 3.2)<br/>Least Privilege · OBO Identity · Pre-Retrieval ACL"] --> P["2. Engineer Performance & Visibility (3.3 – 3.4)<br/>Parallel Tools · P95 Latency Budget · OTel Tracing · PII Scrub"]
    P --> R["3. Build Knowledge & Retrieval (3.5 – 3.6)<br/>Clean Parsing · Smart Chunking · Hybrid + Rerank · SQL/Graph"]
    R --> I["4. Select Integration & Loading Pattern (3.7 – 3.8)<br/>MCP vs Direct API vs CLI vs A2A · Progressive vs Full Context"]
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 3

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Agent uses a shared admin service account / returns another tenant's records"* | **Confused Deputy & Missing Identity Propagation (3.2)** — đổi sang OAuth OBO / scoped per-user token + ép AuthZ ở tầng API/DB. |
| *"Tool accepts arbitrary SQL / shell commands / `read_write:*` for a reporting bot"* | **Over-Privileged Tool Config (3.1)** — thay bằng tool tham số hóa chỉ đọc (read-only), siết schema/allowlist, tách riêng tool ghi có HITL. |
| *"RAG occasionally leaks confidential HR docs to interns, even with prompt warning"* | **Post-Retrieval / Prompt AuthZ Trap (3.2)** — bắt buộc gắn ACL metadata lúc index và lọc **Pre-Retrieval (query-time)** trước khi đưa vào context Claude! |
| *"Sequential tool calls blow past 4s P95 SLA; accuracy cannot drop"* | **Parallel Tool Fan-out + Prompt Caching + Streaming (3.3)** — song song hóa các lời gọi độc lập trước khi động vào model/reranker. |
| *"Need to debug intermittent loops & hallucinations across 1M requests/day without storing PII or slowing users"* | **Async OTel Distributed Tracing + PII Scrubbing + Tail-Based Sampling (3.4)** — lấy mẫu 100% ca lỗi/chậm, 1–5% ca thường, đẩy log bất đồng bộ. |
| *"Answers miss exact SKU codes / error IDs (`ERR-4092`) or lose table structure in PDFs"* | **Hybrid Search (BM25 + Dense) (3.6) + Structure-Aware Parsing/Chunking (3.5)** — Dense vector đơn thuần rất yếu với mã định danh chính xác và bảng bị vỡ. |
| *"User asks 'How many invoices over $10k were unpaid in Q3?' against RAG"* | **Structured SQL / Deterministic Tool Lookup (3.6)** — KHÔNG dùng vector search cho bài toán đếm, tính tổng hay lọc điều kiện chính xác! |
| *"6 internal AI apps need to connect to 12 enterprise systems (Jira, Slack, CRM...)"* | **MCP (Model Context Protocol) (3.7)** — giải quyết bài toán tích hợp **N×M** bằng giao thức chuẩn, tái sử dụng connector và quản trị tập trung. |
| *"System loads 120 tool schemas and 40 SOPs upfront, causing wrong tool picks & huge token bills"* | **Progressive Context Loading / Deferred Tool Loading (3.8)** — nạp mục lục/mô tả ngắn trước, chỉ tải schema & SOP chi tiết khi tác vụ cần. |

---

## 4. Common Domain 3 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Filtering unauthorized RAG chunks in the System Prompt** *(Dặn Claude không trích dẫn tài liệu không có quyền)* | Tài liệu mật đã lọt vào context window → dễ bị lộ qua prompt injection hoặc tóm tắt gián tiếp | Lọc ACL **trước khi truy xuất (Pre-Retrieval)** tại vector DB / search layer theo danh tính người dùng |
| **2** | **Giving an agent a generic `execute_sql` tool with a prompt saying "only run SELECT"** | Prompt không phải ranh giới bảo mật; chỉ cần injection là có thể chạy truy vấn nhạy cảm hoặc phá dữ liệu | Dùng **parameterized read-only tools** + quyền DB read-only (PoLP) ở tầng máy chủ |
| **3** | **Using SSE Streaming to fix a backend synchronous P95 SLA** | Streaming chỉ giảm **TTFT** (cảm giác nhanh ở UI), **không** giảm tổng thời gian E2E của pipeline chờ trọn kết quả | Song song hóa tool calls, dùng Prompt Caching, rút gọn output hoặc tối ưu bước retrieval |
| **4** | **Logging full raw prompts/responses synchronously for 100% of production traffic** | Vừa tăng độ trễ trực tiếp trên đường dẫn người dùng, vừa rò rỉ PII vào log và đội chi phí lưu trữ khổng lồ | Xuất telemetry **bất đồng bộ (async)** + **PII redaction** trước lưu + **Tail-Based Sampling** |
| **5** | **Upgrading the embedding model for new documents without re-indexing old ones** | Vector từ 2 model embedding khác nhau nằm ở 2 không gian tọa độ không tương thích → kết quả truy xuất hỏng hoàn toàn | Ghim phiên bản embedding; khi nâng cấp phải **re-index toàn bộ** (kiểu blue/green index swap) |
| **6** | **Using Dense Vector RAG for exact aggregations or multi-hop graph queries** | Vector search chỉ lấy top-k đoạn tương đồng ngữ nghĩa → đếm sai, bỏ sót bản ghi hoặc đứt mạch quan hệ đa bước | Route câu hỏi tính toán sang **SQL/Tool** và quan hệ đa bước sang **GraphRAG / Graph DB** |
| **7** | **Wrapping a single ultra-low-latency 1-to-1 microservice in MCP or A2A unnecessarily** | Thêm bước trung gian, độ trễ mạng và độ phức tạp vận hành mà không có lợi ích tái sử dụng N×M | Dùng **Direct API** khi tích hợp 1-1 đơn giản, độ trễ cực gắt; chỉ dùng MCP khi cần chuẩn hóa tái sử dụng nhiều client/server |
| **8** | **Dumping 200k tokens of 80 unrelated playbooks into every turn "because Claude fits it"** | Gây **Lost in the Middle**, loạn chọn công cụ, tăng TTFT và tốn token dù không dùng tới | Dùng **Progressive Context Loading** (index nhẹ → nạp theo nhu cầu), chỉ dùng Full Context khi tập tài liệu gọn, ổn định và cần đối chiếu toàn cục |

---

## 5. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Previous Domain: [[Domain-2 Models, Prompting & Context Engineering]]
- Lessons:
  - [[Lesson 3.1 - Spotting Over-Privileged Tool Configs]]
  - [[Lesson 3.2 - Auth and Authorization Gaps]]
  - [[Lesson 3.3 - Accuracy vs Latency Trade-Offs]]
  - [[Lesson 3.4 - Observability for Agents at Scale]]
  - [[Lesson 3.5 - RAG Pipelines, Chunking and Indexing]]
  - [[Lesson 3.6 - Choosing a Retrieval Strategy]]
  - [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent]]
  - [[Lesson 3.8 - Progressive vs Full Context Loading]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
