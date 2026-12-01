---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-7 Developer Productivity & Enablement]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-7
  - lesson-7-3
---

# Lesson 7.3: Debugging Claude Code in Operations
*Chẩn đoán & Xử lý Sự cố Vận hành Claude Code cấp Doanh nghiệp*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Triage the **5 core operational failure modes** of Claude Code in production teams: **Context Bloat**, **Hook Failures/Latency**, **MCP Transport & Auth Errors**, **Runaway Tool Loops**, and **Token/Cost Anomalies**. *(Khoanh vùng nhanh 5 nhóm lỗi vận hành cốt lõi của Claude Code)*
> 2. Apply concrete diagnostic tools (`/context`, `/cost`, `/mcp`, `claude --debug`, standalone hook stdin testing) to isolate root causes rapidly without guessing. *(Sử dụng đúng công cụ chẩn đoán để cô lập nguyên nhân gốc)*
> 3. Instrument fleet-wide **OpenTelemetry (OTel) telemetry** to monitor token/cache efficiency, latency, hook blocks, and spend per team while protecting sensitive code/PII. *(Giám sát toàn đội ngũ bằng OpenTelemetry mà vẫn bảo mật dữ liệu)*

---

## 1. Operational Triage Flowchart — Lưu đồ Khoanh vùng Sự cố 5 Tầng

Khi một đội kỹ sư báo cáo *"Claude Code hôm nay chạy chậm, hay quên quy tắc, lỗi kết nối công cụ hoặc đốt tiền API bất thường"*, **KHÔNG** nâng cấp model hay sửa prompt cảm tính — hãy cô lập đúng tầng sự cố theo lưu đồ sau:

```mermaid
flowchart TD
    INC["Operational Symptom Reported<br/>(Degraded quality · Slow edits · Tool error · Cost spike)"] --> Q1{"1. Are edits blocked or<br/>lagging right after tool calls?"}
    Q1 -->|Yes| H["Triage HOOKS<br/>Run claude --debug · Check exit codes (2 vs non-zero)<br/>Test script with mock JSON stdin · Measure hook duration"]
    Q1 -->|No| Q2{"2. Are external tools missing,<br/>disconnecting, or returning 401/JSON errors?"}
    Q2 -->|Yes| M["Triage MCP SERVERS<br/>Run /mcp & claude mcp list · Separate Transport vs Auth vs Schema<br/>Check stdio stdout pollution · Verify env vars & OAuth token"]
    Q2 -->|No| Q3{"3. Is Claude forgetting rules,<br/>slow TTFT, or starting with huge token count?"}
    Q3 -->|Yes| C["Triage CONTEXT BLOAT<br/>Run /context & /cost · Audit CLAUDE.md + MCP tool schema tokens<br/>Use /clear, /compact, Subagents, or prune unused MCP tools"]
    Q3 -->|No| Q4{"4. Is an agent repeating the same<br/>failing command or burning budget?"}
    Q4 -->|Yes| L["Triage RUNAWAY LOOP<br/>Inspect env/infra failure vs code bug · Enforce --max-turns & budget cap<br/>Improve structured tool errors · Add human escalation gate"]
    Q4 -->|No| T["Triage TELEMETRY & CACHE RATIO<br/>Inspect OTel metrics: cache_read vs cache_write ratio<br/>Identify noisy repos, top cost drivers & permission friction"]
```

---

## 2. Deep-Dive into the 5 Operational Failure Modes — Phân tích 5 Nhóm Lỗi Kinh điển

### Failure Mode 1: Context Bloat & Tool Schema Overhead *(Phình Ngữ cảnh)*
- **Triệu chứng:** Phiên mới mở chưa hỏi gì đã mất 30,000–60,000 token; sau 15–20 lượt gọi Claude quên quy tắc trong `CLAUDE.md`, sửa sai đường dẫn file, TTFT chậm dần và chi phí tăng vọt.
- **Nguyên nhân gốc hay bị bỏ sót nhất:**
  1. **MCP Tool Schema Bloat:** Cắm 8–12 MCP server với 70+ tool definitions nạp sẵn vào mọi phiên → riêng phần mô tả JSON schema của tool đã ngốn hàng chục nghìn token!
  2. **Monolithic `CLAUDE.md` & Unpruned Tool Outputs:** `CLAUDE.md` dài hàng nghìn dòng + lệnh test/build in ra 5,000 dòng log rác thẳng vào context.
  3. **Reusing one session across unrelated tickets:** Không dọn phiên khi chuyển từ sửa bug A sang làm feature B.
- **Cách xử lý chuẩn:**
  - Chạy **`/context`** để soi chính xác từng phần chiếm bao nhiêu % context (system prompt, `CLAUDE.md`, MCP tools, hội thoại).
  - Bấm **`/clear`** khi đổi sang tác vụ mới hoàn toàn; dùng **`/compact`** *(có chỉ định trọng tâm cần giữ)* khi tác vụ dài cần nén lịch sử.
  - Rút gọn MCP servers theo phạm vi từng project (`.mcp.json`), dùng **deferred tool loading / Tool Search** khi hệ sinh thái có quá nhiều tool, tách quy tắc vào **subdirectory `CLAUDE.md` / Skills**, và đẩy khám phá đọc nhiều file sang **Subagents**.

### Failure Mode 2: Hook Failures & Latency Bottlenecks *(Lỗi & Nghẽn Cổ chai Hooks)*
- **Triệu chứng:** Claude báo lỗi bí ẩn mỗi lần sửa file, tự lặp lại thao tác sửa vì bị hook chặn sai, hoặc mỗi lần `Edit` mất 45–90 giây khiến lập trình viên bực bội tắt luôn cấu hình team.
- **Nguyên nhân gốc & Cách sửa:**
  - **Exit code & JSON parsing bug:** Hook nhận dữ liệu JSON qua `stdin` (`tool_name`, `tool_input`). Script không thoát chuỗi (unquoted path có khoảng trắng), thiếu `jq`/Python trên máy macOS vs. Linux, hoặc trả sai exit code (nhớ: **exit `2`** trên `PreToolUse` mới chủ động block & trả `stderr` cho Claude; lỗi crash bất ngờ trả exit `1` chỉ là lỗi script!).
  - **Heavy commands in `PostToolUse`:** Chạy cả bộ integration test 2 phút trên mỗi lần `Edit` sẽ giết chết trải nghiệm dev → **Chỉ chạy formatter + linter/typecheck siêu nhanh (≤ 2–5 giây) trên đúng file vừa sửa** ở `PostToolUse`; đẩy full test suite sang `Stop` hook hoặc CI!
  - **Kỹ thuật debug:** Chạy `claude --debug` để xem trace thực thi hook và **test độc lập script hook** bằng cách pipe mẫu JSON vào `stdin` (`echo '{"tool_input":{"file_path":"..."}}' | ./hooks/check.sh`).

### Failure Mode 3: MCP Transport, Schema & Auth Errors *(Lỗi Giao thức & Xác thực MCP)*
- **Triệu chứng:** Server MCP hiển thị *disconnected*, tool biến mất, lỗi parse JSON-RPC ngẫu nhiên, hoặc liên tục báo `401 Unauthorized` / `403 Forbidden`.
- **Ma trận cô lập 3 tầng lỗi MCP (Rất hay ra thi!):**

| Layer (Tầng lỗi) | Typical Symptom (Triệu chứng) | Root Cause & Fix (Nguyên nhân gốc & Cách sửa) |
| :--- | :--- | :--- |
| **Transport (`stdio` / HTTP)** | JSON parse error ngẫu nhiên trên local MCP; connection reset trên remote MCP | **Bẫy kinh điển:** Local `stdio` MCP server in `console.log()` / `print()` debug ra **`stdout`** làm hỏng luồng JSON-RPC! → **Mọi log server phải ghi ra `stderr`!** Với remote Streamable HTTP/SSE: kiểm tra corporate proxy, TLS cert nội bộ, firewall/timeout. |
| **Auth / Environment** | `401`/`403`, hoạt động trên terminal thường nhưng lỗi trong IDE/CI | Biến môi trường `${TOKEN}` chưa được nạp trong non-login shell, OAuth token hết hạn chưa refresh, hoặc user thiếu scope RBAC phía backend (Jira/GitHub). |
| **Tool Schema / Naming** | Server connected bình thường nhưng Claude gọi sai tool hoặc truyền sai tham số | Mô tả tool mơ hồ, tên tool trùng lặp giữa 2 MCP server, schema thiếu enum/constraint rõ ràng → viết lại description sắc nét & giới hạn tập tool. |

- **Lệnh kiểm tra nhanh:** `/mcp` trong phiên, `claude mcp list`, kiểm tra log `stderr` của server, và xác nhận cấu hình đúng tầng (`.mcp.json` vs. enterprise allowlist).

### Failure Mode 4: Runaway Tool Loops & Non-Converging Agents *(Vòng lặp Tool Vô tận)*
- **Triệu chứng:** Trong phiên tự trị hoặc CI headless (`claude -p`), Claude gọi đi gọi lại cùng một lệnh test/build thất bại 20–50 lần, sửa qua sửa lại cùng 1 dòng code và đốt hàng triệu token.
- **Nguyên nhân gốc:**
  1. **Environmental/Infra failure disguised as code bug:** Ví dụ database container trong CI bị crash hoặc thiếu secret → sửa code 100 lần test vẫn fail!
  2. **Noisy/unhelpful error output:** Tool chỉ trả `"Error: exit 1"` không có nguyên nhân cụ thể khiến model đoán mù.
  3. **Missing hard stops:** Không cấu hình `--max-turns`, `--max-budget-usd`, hoặc timeout cho từng lệnh.
- **Cách xử lý chuẩn:**
  - Đặt cứng **`--max-turns`** và **`--max-budget-usd`** cho mọi job tự động (`claude -p`).
  - Thiết kế **structured, actionable error messages** phân biệt rõ *retryable code error* vs. *fatal environment/permission error* (gặp fatal error thì dừng ngay và báo cáo cho người!).
  - Kết hợp kiểm tra tiền điều kiện hạ tầng (*preflight healthcheck*) trước khi gọi Claude trong CI, và dùng **circuit breaker** khi cùng 1 lệnh thất bại liên tiếp quá `N` lần.

### Failure Mode 5: Token, Cost & Operational Telemetry *(Giám sát OTel cấp Tổ chức)*
Để vận hành Claude Code cho 50–500 lập trình viên mà không "mù chi phí", kiến trúc sư bật **OpenTelemetry (`CLAUDE_CODE_ENABLE_TELEMETRY=1`)** đẩy metrics/events về hệ thống giám sát nội bộ (Datadog, Grafana/Prometheus, Honeycomb) kết hợp Usage API:
- **Chỉ số vàng cần theo dõi:**
  1. **Cache Read vs. Cache Write Ratio:** Nếu `cache_write` cao vọt mà `cache_read` thấp → kiểm tra lỗi phá prefix cache (ví dụ hook `UserPromptSubmit` hoặc script động chèn timestamp/biến đổi liên tục lên đầu system context, hoặc phiên bị reset quá thường xuyên vượt TTL 5 phút).
  2. **Tokens & Cost per Session / Repo / Team:** Phát hiện sớm repo có `CLAUDE.md` hoặc `.mcp.json` bị phình bất thường (chi phí khởi điểm cao gấp 5x trung bình).
  3. **Hook Block Rate & Tool Rejection Rate:** Nếu 1 `PreToolUse` hook bị kích hoạt liên tục hàng trăm lần/ngày → hoặc prompt/hướng dẫn team chưa rõ, hoặc hook viết bị **false positive** gây cản trở công việc!
  4. **Privacy-by-Design Telemetry:** Mặc định cấu hình telemetry chỉ thu thập **metadata vận hành** (token counts, latency, model, tool name, exit status, cost) — **KHÔNG ghi nội dung prompt thô, mã nguồn độc quyền hay secret** vào hệ thống log chung trừ khi được phê duyệt tuân thủ nghiêm ngặt.

---

## 3. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Diagnosing Intermittent MCP Failures & Slow Startup Across a Dev Team
A platform team built a custom Node.js local `stdio` MCP server to query internal service runbooks and deployed a shared `.mcp.json` that also enables 6 other MCP servers (totaling 74 tools across Jira, Confluence, GitHub, Datadog, Sentry, and Kubernetes). After rollout, engineers report two simultaneous issues: (1) the custom runbook MCP server works intermittently and frequently crashes with `Invalid JSON-RPC message` errors right after a developer added debug logging to trace slow queries, and (2) every new Claude Code session consumes ~48,000 input tokens on turn 1 before the engineer even reads a source file, causing sluggish responses and frequent wrong-tool selection.

What are the two root causes and the exact operational fixes?
- **A.** (1) The custom `stdio` MCP server is writing debug logs to `stdout`, corrupting the JSON-RPC framing—redirect all server logs to `stderr`; and (2) loading 74 eager MCP tool schemas globally causes severe tool-schema context bloat—inspect with `/context`, scope `.mcp.json` per repository to only required servers, and use deferred tool loading / Tool Search so unused tool schemas are not injected upfront.
- **B.** (1) Node.js `stdio` MCP servers do not support concurrent requests and must be rewritten in Go using WebSockets; and (2) 48,000 initial tokens are caused by Git history indexing inside `.claude/`, which should be fixed by running `/compact` automatically via a `UserPromptSubmit` hook before turn 1.
- **C.** (1) The `Invalid JSON-RPC message` error indicates expired OAuth refresh tokens on the local `stdio` transport—switch authentication to a shared static bearer token in `.mcp.json`; and (2) upgrade all developers from Sonnet to a 1M-context window tier so 48,000 tokens represent a smaller percentage of the window.
- **D.** (1) The custom MCP server is exceeding Claude Code's 5-second `PreToolUse` timeout—disable hooks globally in `managed-settings.json`; and (2) enable Prompt Caching on the 74 MCP tools so initial token consumption drops to zero and tool-selection confusion is resolved.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Trúng phóc cả hai nguyên nhân gốc kinh điển trong vận hành Claude Code: (1) MCP qua `stdio` dùng chính kênh **`stdout`** để truyền khung thông điệp JSON-RPC, nên chỉ cần thêm `console.log()` debug ra `stdout` là làm vỡ parse JSON-RPC ngay lập tức — phải đẩy toàn bộ log ra **`stderr`**! (2) Nạp sẵn 74 định nghĩa tool MCP chiếm ngay ~48,000 token từ lượt đầu gây **Context Bloat** và **nhầm lẫn chọn tool** — kiểm chứng bằng `/context`, cắt gọn MCP theo đúng từng repo và bật nạp tool lười (deferred loading / Tool Search).
> - **Cú lừa ở B:** Node.js chạy `stdio` MCP hoàn toàn bình thường (không cần viết lại bằng Go/WebSocket); 48k token ở turn 1 đến từ định nghĩa tool MCP chứ không phải Git history, và chạy `/compact` trước turn 1 là vô nghĩa vì chưa có lịch sử hội thoại để nén!
> - **Cú lừa ở C:** Lỗi `Invalid JSON-RPC message` ngay sau khi thêm debug logging là lỗi **hỏng khung giao thức (transport)**, không phải lỗi OAuth `401`; dùng shared static token trong `.mcp.json` vi phạm bảo mật; mở rộng lên cửa sổ 1M token **không sửa được lỗi chọn nhầm tool** hay chậm TTFT do 74 schema trùng lặp.
> - **Cú lừa ở D:** Không liên quan tới `PreToolUse` timeout (và tắt hooks trong `managed-settings.json` phá hủy kiểm soát bảo mật); Prompt Caching giúp giảm *giá tiền* token lặp lại nhưng **không giảm số lượng token chiếm chỗ (48k)** và **không giảm nhầm lẫn chọn tool** giữa 74 schema!

### Practice Q2 — Taming a Runaway CI Agent Loop, Hook Lag & Cost Spike
After enabling Claude Code across engineering and adding a nightly CI autofix job (`claude -p`), the FinOps and DevEx teams observe three operational alerts in their OpenTelemetry dashboard: (1) local engineers disabled their local git/Claude hooks because every single file edit stalled for ~75 seconds; (2) the nightly CI job spent $620 in a single night repeatedly retrying a failing integration test that could not connect to an expired staging database certificate; and (3) security reviewers noticed raw proprietary source code snippets appearing in the shared Datadog telemetry logs.

Which remediation plan resolves all three operational failures?
- **A.** Remove all hooks permanently to restore local speed, switch the nightly CI job from Sonnet to Haiku so each retry costs 80% less, and restrict Datadog dashboard access to senior engineers only while keeping full prompt/code logging enabled.
- **B.** Move the full integration test suite from `PostToolUse` to `PreToolUse` so tests run before edits, increase the CI runner timeout to 4 hours so the agent has time to diagnose the certificate issue, and add a `CLAUDE.md` rule instructing Claude not to emit source code into telemetry.
- **C.** Enable `--dangerously-skip-permissions` on both developer laptops and CI runners to eliminate hook overhead, cache the staging database responses in `.claude/settings.json`, and disable OpenTelemetry completely so no metrics or code can leak to Datadog.
- **D.** Refactor `PostToolUse` hooks to run only fast targeted formatting/linting (≤ a few seconds on the modified file) while moving full test suites to `Stop` hooks or CI; harden the headless CI job with a preflight DB healthcheck, `--max-turns` / `--max-budget-usd` hard caps, and structured fatal-error exits; and configure OpenTelemetry to emit operational metrics/events only (tokens, cache ratios, latency, exit codes) with prompt/code payload logging disabled.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Xử lý triệt để cả 3 điểm lỗi bằng đúng chuẩn vận hành: (1) **Tối ưu độ trễ Hook** bằng cách giữ `PostToolUse` siêu nhẹ trên đúng file vừa sửa và dời full test suite sang `Stop`/CI để dev không tắt hook; (2) **Chặn Runaway Loop** trong CI bằng preflight healthcheck (tách lỗi chứng chỉ hạ tầng khỏi lỗi code), giới hạn cứng `--max-turns` + `--max-budget-usd`, và thoát sớm khi gặp lỗi fatal; (3) **Telemetry an toàn** — giữ OTel để theo dõi chi phí/cache/độ trễ nhưng tắt log payload prompt/code thô để bảo vệ mã nguồn độc quyền!
> - **Cú lừa ở A:** Xóa hết hooks làm mất chốt chặn chất lượng/bảo mật; đổi sang Haiku chỉ làm vòng lặp vô tận cháy tiền *chậm hơn một chút* chứ không dừng vòng lặp khi lỗi là do chứng chỉ DB hết hạn; chỉ giới hạn quyền xem Datadog vẫn để rò rỉ mã nguồn vào hệ thống log chung.
> - **Cú lừa ở B:** Đẩy full test suite sang `PreToolUse` vẫn gây treo 75 giây trước *mọi* thao tác (thậm chí tệ hơn vì test chạy trước cả khi sửa xong!); tăng timeout lên 4 tiếng chỉ làm đốt nhiều tiền hơn; `CLAUDE.md` không thể điều khiển cấu hình ghi log của OTel exporter ở tầng runtime!
> - **Cú lừa ở C:** `--dangerously-skip-permissions` trên máy dev vi phạm bảo mật nghiêm trọng (và không sửa được `PostToolUse` chậm); tắt sạch OpenTelemetry khiến tổ chức rơi vào trạng thái mù vận hành/FinOps thay vì cấu hình telemetry không ghi payload nhạy cảm.

---

## 4. Related Links
- Parent Domain: [[Domain-7 Developer Productivity & Enablement]]
- Previous: [[Lesson 7.2 - Improving Dev Workflows with AI]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
