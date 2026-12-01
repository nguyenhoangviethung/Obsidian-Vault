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
  - lesson-3-7
---

# Lesson 3.7: MCP, API-CLI or Agent-to-Agent
*Chọn Giao thức Tích hợp: MCP vs. Direct API vs. CLI Sandbox vs. Agent-to-Agent (A2A)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Differentiate the 4 enterprise integration patterns: **MCP (Model Context Protocol), Direct API, CLI/Sandbox, and Agent-to-Agent (A2A)**. *(Phân biệt rõ 4 mẫu tích hợp cốt lõi trong CCAR-P)*
> 2. Identify the **N×M Integration Problem** where **MCP** delivers maximum architectural leverage (reusable connectors, discovery, centralized governance). *(Nhận diện bài toán N×M nơi MCP phát huy sức mạnh tối đa)*
> 3. Know when **Direct API**, **Sandboxed CLI**, or **A2A** strictly beats MCP (ultra-low latency 1-to-1 calls, local repo/dev tooling, autonomous cross-domain delegation). *(Biết chính xác khi nào Direct API, CLI sandbox hoặc A2A thắng MCP)*
> 4. Avoid **protocol dogma** (forcing MCP or A2A onto simple deterministic services, or exposing raw un-sandboxed shell CLIs to business agents). *(Tránh cuồng giao thức — không ép MCP/A2A vào chỗ không cần thiết)*

---

## 1. The 4 Integration Patterns Compared — Ma trận So sánh 4 Mẫu Tích hợp

| Pattern (Mẫu tích hợp)                                  | Core Abstraction (Bản chất)                                                                                                              | Best-Fit Scenarios (Khi nào CHỌN?)                                                                                                                                                                                                                        | Anti-Patterns / Avoid When (Khi nào TRÁNH?)                                                                                                                   |
| :------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. MCP** *(Model Context Protocol)*                   | Giao thức mở chuẩn hóa (`Host → Client → Server`) cung cấp **Tools, Resources, Prompts**                                                 | **Bài toán N×M:** Nhiều ứng dụng/agent AI (Claude Desktop, IDE, web copilot, Slack bot) cùng kết nối tới nhiều hệ thống doanh nghiệp (Jira, CRM, DB, Confluence); cần **tái sử dụng connector, chuẩn hóa schema/discovery và quản trị bảo mật tập trung** | Một ứng dụng duy nhất gọi 1 microservice nội bộ siêu thấp độ trễ (`< 20ms`) hoặc luồng binary/streaming dữ liệu lớn — bọc thêm MCP chỉ tăng độ phức tạp       |
| **2. Direct API** *(REST / gRPC / SDK)*                 | Gọi trực tiếp endpoint dịch vụ thông qua hàm tool viết sẵn trong orchestrator                                                            | **Tích hợp 1-to-1** đơn giản, yêu cầu **độ trễ cực thấp (ultra-low latency)**, kiểm soát chặt payload/retry/circuit-breaker, hoặc service đã có SDK mạnh nội bộ cho duy nhất 1 app                                                                        | Khi 5 đội khác nhau phải tự viết lại 5 bộ wrapper giống hệt nhau cho 10 hệ thống SaaS (bùng nổ bảo trì N×M)                                                   |
| **3. CLI / Sandboxed Shell**                            | Agent chạy lệnh dòng lệnh (`git`, `pytest`, `rg`, `terraform`, scripts) trong **container/VM cô lập**                                    | **Coding / DevOps / Data Engineering agents** làm việc với mã nguồn, tệp tin cục bộ, công cụ build/test có sẵn CLI phong phú và ghép ống (composable)                                                                                                     | Agent nghiệp vụ hướng khách hàng (CRM/thanh toán) hoặc môi trường **không có sandbox cô lập mạng/filesystem** (rủi ro RCE/SSRF cực cao!)                      |
| **4. Agent-to-Agent (A2A)** *(Cross-Domain Delegation)* | Giao tiếp **Agent ↔ Agent** theo hợp đồng tác vụ (task contract/artifact), ẩn hoàn toàn tool nội bộ & trạng thái riêng của agent đối tác | **Ủy quyền tự trị liên miền / liên tổ chức** (VD: Agent Mua sắm nội bộ giao việc cho Agent Kiểm duyệt Pháp lý của phòng Pháp chế hoặc Agent đối tác bên ngoài) nơi mỗi bên sở hữu **quy trình suy luận, dữ liệu riêng và tool bí mật riêng**              | Khi chỉ cần **lấy dữ liệu hoặc thực thi 1 hàm xác định** (dùng MCP/API nhanh, rẻ và ổn định hơn nhiều so với kéo thêm 1 vòng suy luận LLM của agent thứ hai!) |

---

## 2. Integration Pattern Decision Tree — Sơ đồ Quyết định Mẫu Tích hợp

```mermaid
flowchart TD
    NEED["Agent Needs External Capability"] --> Q1{"Does the target own autonomous<br/>multi-step reasoning, private workflow,<br/>or cross-org boundary?"}
    Q1 -->|"Yes"| A2A["Agent-to-Agent (A2A)<br/>Task contract · Typed artifacts ·<br/>Opaque internal tools/memory"]
    Q1 -->|"No (Deterministic data/action)"| Q2{"Is this a Coding / DevOps / Repo<br/>workflow with rich existing CLIs<br/>& strong container sandboxing?"}
    Q2 -->|"Yes"| CLI["Sandboxed CLI Execution<br/>Ephemeral container · No-network/allowlist ·<br/>Read-only mounts or isolated branch"]
    Q2 -->|"No"| Q3{"Will MULTIPLE AI apps/agents<br/>reuse this connector across systems<br/>(N×M problem) or need central governance?"}
    Q3 -->|"Yes"| MCP["MCP Server (Model Context Protocol)<br/>Standardized Tools/Resources/Prompts ·<br/>Central AuthZ/Audit · Build once, reuse N×"]
    Q3 -->|"No (Single 1-to-1 app /<br/>ultra-low latency)"| API["Direct REST / gRPC API Tool<br/>Minimal hops · Lowest latency ·<br/>Simple direct SDK wrapper"]
```

### Nhớ Nhanh Ranh giới **MCP vs. A2A** (Rất hay ra thi!)
- **MCP = Agent ↔ Tools & Data (Chiều dọc / Vertical Integration):** Chuẩn hóa cách một agent kết nối tới **công cụ xác định và nguồn dữ liệu** (DB, Jira, Slack, API). MCP server **không tự suy luận mở** — nó thực thi công cụ/tài nguyên theo hợp đồng.
- **A2A = Agent ↔ Agent (Chiều ngang / Horizontal Collaboration):** Chuẩn hóa cách một agent **giao nhiệm vụ cấp cao** cho một agent chuyên gia độc lập khác (có thể thuộc phòng ban/công ty khác, chạy framework/model khác) mà **không cần (và không được phép) lộ các công cụ nội bộ hay ngữ cảnh mật** của nhau.
- **Thực tế doanh nghiệp thường kết hợp cả hai:** Agent A nói chuyện với Agent B qua **A2A**, còn bên trong mỗi agent lại dùng **MCP** để gọi kho dữ liệu và công cụ riêng của mình!

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.7

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Use A2A so our support agent can look up an order status from the Orders database"** | Biến một tra cứu dữ liệu đơn giản thành giao tiếp giữa 2 LLM → tốn gấp đôi latency/cost và thêm tính bất định không cần thiết | Tra cứu dữ liệu/hàm xác định → dùng **MCP** (nếu dùng chung nhiều app) hoặc **Direct API** (nếu 1-1) |
| **"Build custom per-app REST wrappers across 6 AI apps and 14 enterprise systems"** | Rơi thẳng vào **ác mộng N×M (84 bộ tích hợp)** — trùng lặp auth, lệch schema, không quản trị tập trung được | Chuẩn hóa bằng **MCP Servers** (xây 14 server dùng chung cho cả 6 AI host = N + M!) |
| **"Give our customer-facing billing assistant a Linux bash CLI tool to run `curl` against internal microservices"** | Mở toang lỗ hổng RCE/SSRF và phá vỡ kiểm soát tham số cho tác vụ nghiệp vụ vốn nên là tool có cấu trúc | **CLI chỉ dành cho dev/coding/ops trong sandbox cô lập**; tác vụ billing phải dùng **scoped MCP / Direct API tools** |
| **"Expose all of Legal Agent's internal confidential database MCP tools directly to the Procurement Agent so it can check contracts itself"** | Phá vỡ **ranh giới sở hữu và bảo mật liên miền** (Procurement Agent thấy hết dữ liệu mật của Legal + phải hiểu nghiệp vụ pháp lý phức tạp) | Dùng **Agent-to-Agent (A2A)** — Procurement gửi bản nháp hợp đồng dưới dạng task contract, Legal Agent tự xử lý trong vùng kín và trả về phán quyết/redline có cấu trúc |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Standardizing Enterprise Integrations Across Multiple AI Clients
A large enterprise has four separate teams building Claude-powered apps: an IDE coding assistant, an internal Slack IT bot, a web-based Sales Copilot, and an automated Finance reconciliation workflow. All four apps need governed, read/write access to Jira, Salesforce, Snowflake, and ServiceNow. Currently, each team maintains its own bespoke REST wrappers with inconsistent OAuth handling, duplicated JSON tool schemas, and no central audit layer. Meanwhile, the Finance workflow also calls a dedicated internal fraud-scoring engine that only Finance uses and requires `< 15ms` binary gRPC inference.

Which integration architecture is most appropriate?
- **A.** Wrap all shared systems and the `< 15ms` Finance fraud-scoring gRPC engine behind one monolithic Agent-to-Agent orchestrator so every team delegates to a single autonomous agent.
- **B.** Give every app container a shared CLI shell tool preloaded with `jira-cli`, `sf-cli`, `snowsql`, and `grpcurl` so teams call vendor CLIs directly without building protocol wrappers.
- **C.** Deploy governed MCP servers for the four shared enterprise systems across all apps, while keeping a direct gRPC API integration for the `< 15ms` Finance fraud-scoring engine.
- **D.** Keep custom per-team direct REST wrappers for all four enterprise systems to avoid MCP protocol overhead, and publish a shared internal Wiki documenting schemas and OAuth standards.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Áp dụng đúng nguyên tắc **"Right tool for the job"**: (1) 4 AI app × 4 hệ thống chung (Jira, Salesforce, Snowflake, ServiceNow) là bài toán **N×M kinh điển** cần quản trị Auth/Audit tập trung → **MCP servers** biến `4×4 = 16` bộ wrapper thành `4 + 4` chuẩn hóa! (2) Riêng fraud-scoring engine chỉ phục vụ **1 app duy nhất** với yêu cầu **gRPC `< 15ms`** → giữ **Direct gRPC API** để không chịu thêm độ trễ trung gian vô ích.
> - **Cú lừa ở A:** Ép cả hệ thống gRPC `< 15ms` và 4 kết nối CRUD vào một **monolithic A2A agent** vừa phá nát độ trễ 15ms, vừa tạo điểm nghẽn/bán kính nổ khổng lồ (dùng A2A cho tra cứu dữ liệu xác định là sai bản chất).
> - **Cú lừa ở B:** Mở **CLI shell** cho bot Slack/Sales Copilot kết nối thẳng Snowflake/Salesforce là thảm họa bảo mật (arbitrary command injection, khó ép OBO AuthZ và schema chặt).
> - **Cú lừa ở D:** Wiki tài liệu không thể ngăn lệch schema hay lỗ hổng OAuth lặp lại ở 16 bộ wrapper thủ công — hoàn toàn bỏ qua bài toán quản trị N×M.

### Practice Q2 — Choosing Between Sandboxed CLI and Agent-to-Agent Boundaries *(Choose TWO)*
A global logistics enterprise is building two new Claude capabilities:
1. **Capability 1 (Automated Migration Engineer):** Analyzes 400-file internal Java/Python repositories, runs `git diff`, executes Maven/Pytest suites, and opens draft pull requests for legacy framework upgrades.
2. **Capability 2 (Cross-Company Customs Clearance):** The enterprise's Shipment Orchestrator Agent must coordinate customs-duty rulings and exception filings with an external brokerage partner's autonomous Compliance Agent, which owns proprietary tariff models and private brokerage tools that cannot be exposed outside the partner's network.

Which **TWO** integration patterns best fit Capability 1 and Capability 2 respectively? *(Choose TWO)*
- **A.** For Capability 1, run a Sandboxed CLI in an ephemeral container with isolated filesystem, allowlisted egress, and scoped branch credentials to invoke native dev CLIs.
- **B.** For Capability 1, build 25 separate custom MCP tools mirroring individual `git`, `grep`, `mvn`, and `pytest` flags so the coding agent never invokes a CLI process inside a sandbox.
- **C.** For Capability 2, have the brokerage partner expose its internal tariff databases and filing services as public MCP servers so the orchestrator runs brokerage steps directly.
- **D.** For Capability 2, integrate via Agent-to-Agent using typed task contracts and structured compliance artifacts across the company boundary while keeping partner internals opaque.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A & D**
> - **Tại sao A đúng:** Tác vụ nâng cấp repo, chạy `git`, Maven, `pytest` là đất diễn chuẩn mực của **Sandboxed CLI** (container ngắn hạn cô lập mạng/filesystem + chỉ tạo PR nháp) — tận dụng ngay hệ sinh thái CLI cực kỳ giàu tính năng có sẵn của dev.
> - **Tại sao D đúng:** Phối hợp liên công ty với một hệ thống tự trị có quy trình & công cụ bí mật không được phép lộ ra ngoài là bài toán chuẩn sách giáo khoa của **Agent-to-Agent (A2A)** (giao tiếp qua task contract & artifact có kiểu dữ liệu rõ ràng, đóng gói hoàn toàn nội bộ đối tác).
> - **Cú lừa ở B:** Tự bọc lại 25 MCP tool cho từng cờ `git`/`mvn`/`pytest` vừa cứng nhắc, tốn công bảo trì, vừa mất khả năng kết hợp tự nhiên của các công cụ dev trong sandbox cô lập.
> - **Cú lừa ở C:** Vi phạm trực tiếp ràng buộc đề bài (*"proprietary tariff models and private brokerage tools that cannot be exposed outside the partner's network"*) — đối tác không bao giờ mở thẳng DB/tool nội bộ ra ngoài qua MCP!

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.6 - Choosing a Retrieval Strategy]]
- Next: [[Lesson 3.8 - Progressive vs Full Context Loading]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
