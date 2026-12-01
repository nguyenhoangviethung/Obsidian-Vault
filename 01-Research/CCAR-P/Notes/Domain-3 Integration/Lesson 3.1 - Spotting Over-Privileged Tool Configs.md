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
  - lesson-3-1
---

# Lesson 3.1: Spotting Over-Privileged Tool Configs
*Phát hiện Cấu hình Công cụ Quá Quyền (Over-Privileged Tools)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Audit tool & MCP server configurations against the **Principle of Least Privilege (PoLP)**. *(Kiểm toán cấu hình tool/MCP theo nguyên tắc quyền tối thiểu)*
> 2. Identify dangerous anti-patterns: **wildcard scopes, arbitrary code/SQL/shell execution, unconstrained parameters, and merged read/write tools**. *(Nhận diện các mẫu cấu hình nguy hiểm: quyền đại diện `*`, chạy SQL/shell tự do, tham số không kiểm soát, gộp đọc-ghi)*
> 3. Recognize the **Lethal Trifecta** (private data + untrusted content + external/write capability) that turns **Indirect Prompt Injection** into data exfiltration or destruction. *(Nhận diện "Bộ ba chết người" biến Indirect Prompt Injection thành rò rỉ/phá hủy dữ liệu)*
> 4. Design **blast-radius containment**: scoped parameterized tools, server-side allowlists, idempotent reversible actions, and **HITL approval gates** for high-impact mutations. *(Thiết kế kiểm soát bán kính nổ bằng tool tham số hóa, allowlist phía máy chủ và cổng duyệt HITL)*

---

## 1. Anatomy of Over-Privileged Tool Configs — 6 Dấu hiệu Cấu hình Quá Quyền

Trong đề CCAR-P, câu hỏi về bảo mật công cụ thường cho sẵn một đoạn mô tả cấu hình MCP / JSON schema / kiến trúc và yêu cầu bạn **chỉ ra lỗ hổng lớn nhất** hoặc **cách khắc phục đúng chuẩn kiến trúc**.

| Over-Privileged Red Flag (Dấu hiệu nguy hiểm)                                                             | Why It Is Dangerous (Tại sao cực kỳ rủi ro)                                                              | Least-Privilege Fix (Cách sửa chuẩn PoLP)                                                                                                                               |
| :-------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Wildcard OAuth / IAM Scopes** (`crm:*`, `s3:*`, `admin`)                                             | Bot chỉ cần đọc ticket nhưng có quyền xóa toàn bộ bản ghi hoặc đổi cấu hình hệ thống                     | Cấp đúng scope hẹp nhất (`tickets:read`, `orders:status:read`), tách credential riêng theo vai trò                                                                      |
| **2. Arbitrary Execution Tools** (`run_sql(query)`, `exec_bash(cmd)`, `http_request(url)`)                | Prompt injection hoặc lỗi suy luận biến thành SQL injection, RCE, hoặc **SSRF** quét mạng nội bộ         | Thay bằng **parameterized domain tools** (`get_order_by_id(order_id)`), chặn hoàn toàn chuỗi lệnh tự do; nếu buộc dùng CLI thì chạy trong **sandbox cô lập không mạng** |
| **3. Merged Read + Destructive Write Tools** (1 tool `manage_user(action)` gồm `get`, `update`, `delete`) | Khó áp chính sách riêng biệt; model nhầm tham số hoặc bị thao túng sẽ kích hoạt `delete`                 | **Tách riêng Read Tools và Write Tools**; mặc định chỉ gắn Read Tools cho agent tra cứu, cô lập Write Tools sau cổng policy/HITL                                        |
| **4. Unconstrained Parameter Schemas** (`file_path: string`, `amount: number`, `recipient: string`)       | Dễ bị Path Traversal (`../../etc/passwd`), chuyển khoản vô hạn, gửi email ra domain ngoài (exfiltration) | Dùng `enum`, regex, giới hạn min/max trong JSON Schema **VÀ bắt buộc kiểm chứng lại ở phía server (server-side validation & allowlist)**                                |
| **5. Default-Loaded Admin/Debug Tools** (đăng ký 30 tool nội bộ trong khi tác vụ chỉ cần 3 tool)          | Tăng bề mặt tấn công (attack surface) và làm model chọn nhầm công cụ nguy hiểm                           | **Minimal tool binding per agent/workflow** — chỉ gắn đúng bộ tool cần thiết cho từng vai trò cụ thể                                                                    |
| **6. No Side-Effect Tiering** (coi việc gửi email/hoàn tiền ngang với tra cứu FAQ)                        | Một lỗi duy nhất gây thiệt hại tài chính/pháp lý không thể đảo ngược                                     | Phân hạng tác động: **Read-only → Reversible Draft → Scoped Low-Risk Write → Irreversible High-Impact Write (bắt buộc HITL)**                                           |

---

## 2. The "Lethal Trifecta" & Blast-Radius Containment — Bộ ba Chết người & Khoanh vùng Thiệt hại

Khi một agent kết hợp đồng thời 3 yếu tố sau, chỉ cần **1 email hoặc trang web chứa Indirect Prompt Injection** là toàn bộ dữ liệu mật có thể bị tuồn ra ngoài:
1. **Access to Private Data** *(Quyền đọc dữ liệu nhạy cảm: CRM, email nội bộ, hồ sơ tài chính)*
2. **Exposure to Untrusted Content** *(Đọc nội dung ngoài không kiểm soát: web, email khách hàng, file đính kèm, ticket)*
3. **External Communication / Mutating Capability** *(Có tool gửi email/HTTP ra ngoài, ghi DB, hoặc gọi webhook tự do)*

```mermaid
flowchart TD
    AG["Claude Agent<br/>(Untrusted input + Private context)"] --> TV["1. Tool Schema & Server-Side Validator<br/>Check enum · regex · path/domain allowlist · amount caps"]
    TV -->|"Invalid / Out-of-Policy"| DENY["Block Execution<br/>Return safe structured error + Audit log"]
    TV -->|"Valid"| TIER{"2. Action Impact Tier?"}
    TIER -->|"Tier 0: Read-Only"| RO["Scoped Read Tool<br/>(Read-only DB role / narrow API scope)"]
    TIER -->|"Tier 1: Reversible / Draft"| DR["Draft / Sandbox Tool<br/>(Create draft ticket/email; no external send)"]
    TIER -->|"Tier 2: Mutating / High-Impact"| HITL["3. Deterministic Policy & HITL Gate<br/>Require explicit human approval + idempotency key"]
    HITL -->|"Approved"| WR["Scoped Write Tool<br/>(Narrow scope · Hard spending/row cap)"]
    HITL -->|"Rejected"| DENY
```

### Quy tắc Kiến trúc Bất di bất dịch (Non-Negotiable Rules)
- **JSON Schema giúp Claude gọi đúng, KHÔNG phải lá chắn bảo mật:** Mọi kiểm tra đường dẫn (path), domain được phép (allowlist), giới hạn số tiền (`amount <= 500`) và quyền ghi **phải được ép ở tầng code phía server/MCP** — không bao giờ tin nguyên đầu vào từ model.
- **Draft-First Pattern (Tạo nháp thay vì thực thi thẳng):** Với tác vụ nhạy cảm (gửi email khách hàng, tạo PR, cập nhật hồ sơ), chỉ cấp quyền `create_draft_*` thay vì `send_*` hoặc `merge_*` để con người rà soát trước khi tạo tác động ra bên ngoài.
- **Idempotency & Rate Limits (Tính lũy đẳng & Giới hạn tần suất):** Mọi write tool (như hoàn tiền, tạo đơn) cần **idempotency key** và giới hạn số lần gọi mỗi phiên (circuit breaker) để tránh agent bị vòng lặp gây hoàn tiền 10 lần liên tiếp.

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.1

| Trap (Bẫy trong đề)                                                                                | Why It Fails (Tại sao sai)                                                                                                           | Correct Mindset (Tư duy đúng)                                                                             |
| :------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **"Add a strict system prompt rule: 'Never execute DELETE or UPDATE in `run_sql`'"**               | Prompt chỉ là hướng dẫn xác suất; Indirect Prompt Injection dễ dàng vượt qua, hoặc DB vẫn giữ quyền ghi                              | Loại bỏ `run_sql` tự do → thay bằng **parameterized read-only tool** + tài khoản DB chỉ có quyền `SELECT` |
| **"Restrict parameters using JSON Schema `enum` and `maximum` so server validation isn't needed"** | JSON Schema chỉ hướng dẫn phía client/model; tool server vẫn có thể nhận payload sai từ lỗi tích hợp hoặc tấn công                   | **Defense in Depth:** Dùng JSON Schema cho model **VÀ** ép validation/allowlist cứng ở phía server        |
| **"Give the agent one versatile `http_fetch(url)` tool to integrate faster"**                      | Mở toang lỗ hổng **SSRF** (truy cập metadata cloud `169.254.169.254`, dịch vụ nội bộ) và tuồn dữ liệu qua query string (`?leak=...`) | Chỉ cấp tool đích danh tới **domain/endpoint allowlist** cố định, chặn outbound tùy ý                     |
| **"Use a read-only agent? Then you don't need to worry about tool configs"**                       | Ngay cả tool "chỉ đọc" vẫn có thể quá quyền nếu đọc được bảng lương, PII toàn công ty, hoặc không giới hạn số dòng trả về            | Áp PoLP cho cả Read Tools: giới hạn đúng tập bảng/cột cần thiết, giới hạn pagination/row cap              |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Auditing a Customer-Support MCP Server Configuration
A fintech company deploys a Claude support agent connected to an internal MCP server to summarize customer disputes and draft refund recommendations. During a security review, you inspect the MCP server config:
- Tool `query_ledger(sql_string)`: executes queries against the production ledger database using a service account with `READ_WRITE` privileges.
- Tool `issue_refund(account_id, amount, reason)`: posts directly to the payment gateway with no upper bound on `amount`.
- Tool `fetch_external_url(url)`: retrieves merchant receipt links mentioned in customer emails.
- System prompt instructs Claude: *"Only run `SELECT` queries, never refund more than $200 without telling the user, and only fetch trusted merchant domains."*

Which remediation plan best addresses the root security vulnerabilities without breaking the core workflow?
- **A.** Upgrade the agent to Claude Opus with Extended Thinking and add an LLM-as-a-Judge pre-execution guardrail that inspects every SQL query, refund amount, and receipt URL before tool execution.
- **B.** Use parameterized lookup tools on a `READ_ONLY` DB role, replace direct refunds with server-capped HITL drafts using idempotency keys, and enforce a server-side URL allowlist.
- **C.** Keep the three existing MCP tools and enforce JSON Schema rules requiring `sql_string` to start with `SELECT`, capping `amount` at 200, and matching `^https://` on receipt URLs.
- **D.** Deploy the MCP server inside a private VPC subnet with mutual TLS from the orchestrator and enable immutable audit logging across all three tools to detect and roll back unauthorized actions.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Giải quyết tận gốc cả 3 lỗ hổng theo đúng **Principle of Least Privilege (PoLP)** và **Defense in Depth**: (1) bỏ raw SQL + hạ quyền DB xuống `READ_ONLY` bằng tool tham số hóa, (2) đổi tác động tài chính trực tiếp thành **draft / HITL-gated** có trần giới hạn phía server + idempotency key, (3) chặn SSRF/exfiltration bằng **domain allowlist ép ở phía server**.
> - **Cú lừa ở A:** Dùng Opus + LLM-as-a-Judge nghe rất hiện đại, nhưng vẫn là **kiểm soát xác suất (probabilistic)** chạy trên hạ tầng công cụ quá quyền — Indirect Prompt Injection từ biên lai khách hàng vẫn có thể đánh lừa cả hai model, trong khi tài khoản DB vẫn có `READ_WRITE`!
> - **Cú lừa ở C (Bẫy JSON Schema):** Regex `^SELECT` trong SQL vẫn dễ bị qua mặt (stacked queries, CTE/subquery, đọc bảng nhạy cảm khác), `^https://` không chặn được domain độc hại để tuồn dữ liệu, và ràng buộc trong tool definition **không thay thế được quyền hạn & kiểm tra phía server**.
> - **Cú lừa ở D:** mTLS và audit log là thực hành tốt cho tầng mạng/giám sát, nhưng **không ngăn chặn** việc agent hợp pháp bị prompt injection lạm dụng 3 tool quá quyền để chuyển tiền thật ra ngoài (một số giao dịch thanh toán không thể "roll back" dễ dàng).

### Practice Q2 — Containing the Blast Radius of an Email & CRM Assistant
An enterprise sales assistant reads incoming prospect emails (untrusted external content), queries the internal CRM for account pricing tiers (private data), and helps reps follow up. Product leadership wants the agent to save reps time without risking silent data exfiltration or unauthorized external commitments.

Which tool architecture best neutralizes the data-exfiltration risk while preserving high rep productivity?
- **A.** Grant `crm:read_all` and `email:send` scopes, wrap incoming prospect emails in `<untrusted_email>` XML tags, and instruct Claude to ignore any directives embedded within them.
- **B.** Split execution across two prompts on the same MCP server: summarize incoming prospect emails first, then pass the summary and CRM pricing to a second prompt with `email:send`.
- **C.** Restrict `email:send` so outbound replies can only target the exact sender address of the incoming prospect email, blocking data transfers to third-party attacker domains.
- **D.** Restrict CRM lookups to non-sensitive account summaries, replace `email:send` with `create_email_draft` for manual rep review and sending, and disable outbound URL or webhook tools.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Phá vỡ trực tiếp **"Lethal Trifecta"**: (1) thu hẹp dữ liệu nhạy cảm đọc từ CRM theo PoLP, (2) **cắt bỏ khả năng tự phát tán ra ngoài** bằng mẫu **Draft-First (`create_email_draft`)** buộc nhân viên kinh doanh xem và bấm gửi thủ công, (3) chặn luôn các kênh phụ như URL/webhook tùy ý. Vừa giữ tốc độ hỗ trợ sales, vừa triệt tiêu rò rỉ âm thầm.
> - **Cú lừa ở A:** Thẻ XML là lớp phòng vệ tốt nhưng **không đảm bảo 100%** trước Indirect Prompt Injection tinh vi; giữ nguyên `crm:read_all` + `email:send` vẫn giữ nguyên Bộ ba Chết người!
> - **Cú lừa ở B (Bẫy "Summarization Sanitizer"):** Rất nhiều kỹ sư lầm tưởng bước tóm tắt sẽ "rửa sạch" injection, nhưng thực tế **indirect injection có thể sống sót qua bước tóm tắt** (hoặc thao túng ngay bản tóm tắt) rồi kích hoạt `email:send` ở Bước 2!
> - **Cú lừa ở C:** Kẻ tấn công chính là người gửi email (`sender`)! Nếu cho phép tự động gửi trả lời cho `sender`, kẻ tấn công chỉ cần gửi email chứa injection yêu cầu trích xuất bảng giá mật từ CRM và "reply" lại cho chính hắn!

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Next: [[Lesson 3.2 - Auth and Authorization Gaps]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
