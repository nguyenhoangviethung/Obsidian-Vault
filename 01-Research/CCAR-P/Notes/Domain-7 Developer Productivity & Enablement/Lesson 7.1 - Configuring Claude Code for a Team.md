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
  - lesson-7-1
---

# Lesson 7.1: Configuring Claude Code for a Team
*Cấu hình Claude Code chuẩn cho Đội nhóm & Doanh nghiệp*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Design a scalable **`CLAUDE.md` memory hierarchy** (Enterprise → User → Project → Subdirectory → Local) that keeps instructions relevant and lean without bloating context. *(Thiết kế phân tầng `CLAUDE.md` gọn nhẹ, đúng phạm vi cho repo lớn)*
> 2. Distinguish **probabilistic guidance (`CLAUDE.md`)** from **deterministic enforcement (Hooks & Managed Settings)** and architect `PreToolUse` / `PostToolUse` gates correctly. *(Phân biệt rõ chỉ dẫn mềm vs. chốt chặn cứng bằng Hooks và Managed Settings)*
> 3. Configure **team-shared `.claude/` settings, `.mcp.json` servers, Permission Modes, and Sandboxing** securely without leaking credentials or creating governance blind spots. *(Cấu hình dùng chung `.claude/`, MCP, quyền và sandbox an toàn cho cả team)*

---

## 1. The `CLAUDE.md` Hierarchy & Configuration Precedence — Phân tầng Cấu hình

Một sai lầm phổ biến khi triển khai Claude Code cho team 20–200 kỹ sư là nhồi toàn bộ quy chuẩn công ty, tài liệu 15 microservice và sở thích cá nhân vào một file `CLAUDE.md` gốc khổng lồ. Kiến trúc chuẩn Anthropic chia cấu hình theo **5 tầng phạm vi rõ rệt**:

```mermaid
flowchart TD
    E["1. Enterprise / Managed Policy (Highest Governance)<br/>System-deployed managed-settings.json & Enterprise CLAUDE.md<br/>IT/Security owns · Developers CANNOT override hard deny rules"] --> P["2. Project Shared (Committed to Git)<br/>./CLAUDE.md · ./.claude/settings.json · ./.mcp.json<br/>Repo architecture · Build/test commands · Shared hooks & MCP"]
    P --> S["3. Subdirectory / Module CLAUDE.md (Lazy / On-Demand)<br/>services/payments/CLAUDE.md · frontend/CLAUDE.md<br/>Loaded ONLY when Claude reads/edits files in that subtree"]
    S --> L["4. Project Local Personal Overrides (Gitignored)<br/>./CLAUDE.local.md · ./.claude/settings.local.json<br/>Personal sandbox URLs · Local debug flags · Private preferences"]
    L --> U["5. User Global (~/.claude/)<br/>~/.claude/CLAUDE.md · ~/.claude/settings.json<br/>Personal coding style across all repositories"]
```

### Bảng phân biệt các tệp cấu hình nhóm (Team Configuration Matrix)

| File / Path                                           |    Commit to Git?     | Owner               | Purpose & Best Practice (Mục đích & Chuẩn thực hành)                                                                                                                                   |
| :---------------------------------------------------- | :-------------------: | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`managed-settings.json`** *(OS policy path)*        |     No *(MDM/IT)*     | SecOps / Platform   | Áp đặt **deny rules** không thể vượt qua (chặn lệnh/đường dẫn nhạy cảm, giới hạn danh sách MCP server, ép bật OTel telemetry, khóa permission mode).                                   |
| **`./CLAUDE.md`** *(hoặc `./.claude/CLAUDE.md`)*      |        **Yes**        | Engineering Team    | Ngắn gọn, có thể kiểm chứng: lệnh build/test/lint chuẩn, sơ đồ kiến trúc cấp cao, quy ước branch/PR. Có thể tách gọn bằng `@import` sang file tài liệu chuyên biệt.                    |
| **`<subdir>/CLAUDE.md`**                              |        **Yes**        | Service/Domain Team | Chỉ chứa quy tắc đặc thù của module đó (vd: `services/billing/CLAUDE.md`). Chỉ nạp vào context khi Claude thực sự làm việc trong thư mục con → **chống Context Bloat** trong monorepo! |
| **`.claude/settings.json`**                           |        **Yes**        | Engineering Team    | Quyền `allow` / `ask` / `deny` dùng chung (vd: cho phép `npm test`, hỏi trước khi `git push`, cấm đọc `.env`), định nghĩa team **Hooks**.                                              |
| **`.claude/settings.local.json` & `CLAUDE.local.md`** | **No** *(gitignored)* | Individual Dev      | Tùy chỉnh cá nhân trong repo (local DB port, test account, sở thích output) mà không làm bẩn lịch sử Git của team.                                                                     |
| **`.mcp.json`**                                       |        **Yes**        | Engineering Team    | Khai báo MCP servers dùng chung (Jira, GitHub, Sentry, staging docs). **Bắt buộc** dùng biến môi trường (`${VAR}`) hoặc OAuth — **tuyệt đối không hardcode secret!**                   |

> [!tip] Lean `CLAUDE.md` Rule — Nguyên tắc Giữ `CLAUDE.md` Gọn & Sắc
> - Chỉ viết những gì Claude **không thể tự suy ra nhanh từ code** (lệnh chạy test đúng flag, quy tắc nghiệp vụ ngầm, bẫy môi trường, ranh giới kiến trúc).
> - Nếu `CLAUDE.md` dài hàng nghìn dòng với tài liệu lỗi thời, nó vừa **đốt token cố định mỗi phiên**, vừa làm loãng sự chú ý (*Lost in the Middle*) khiến Claude bỏ sót đúng quy tắc quan trọng!

---

## 2. `CLAUDE.md` (Probabilistic) vs. Deterministic Hooks — Luật Vàng Cực Hay Ra Thi!

Đây là ranh giới kiến trúc quan trọng bậc nhất của Domain 7 (nối tiếp nguyên lý *"Prompts guide; Code enforces"* từ Domain 2 & 5):

| Criterion (Tiêu chí)                         | `CLAUDE.md` Instructions                                                          | Claude Code **Hooks**                                                                                                                  |
| :------------------------------------------- | :-------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Execution Nature**                         | **Probabilistic (Xác suất)** — đi qua LLM attention                               | **Deterministic (Tất định 100%)** — chạy script/shell ngoài LLM                                                                        |
| **Guarantee under long context / injection** | Có thể bị quên ở turn 20 hoặc bị prompt injection vượt qua                        | **Không thể bị LLM bỏ qua** — chạy ở tầng runtime theo sự kiện vòng đời                                                                |
| **Ideal Use Cases**                          | Quy ước đặt tên, kiến trúc ưu tiên, cách viết commit message, hướng dẫn lệnh test | **Chặn cứng** sửa `.env`/migrations/production IaC, chặn `rm -rf`/`--force`, quét secret, **tự động format/lint** sau mỗi lần sửa file |
| **Cost & Latency**                           | Tiêu tốn input token ở mọi lượt gọi                                               | Không tốn token suy luận; chạy nhanh (≤ vài giây nếu viết đúng phạm vi)                                                                |

### Lifecycle Hook Events & Exit Code Semantics — Các Điểm Chặn Vòng đời

```mermaid
flowchart TD
    U["User Prompt Submitted<br/>(UserPromptSubmit Hook: inject context / validate input)"] --> M["Claude Plans & Proposes Tool Call<br/>(e.g., Bash, Edit, Write, MCP tool)"]
    M --> PRE["PreToolUse Hook (Deterministic Gate)<br/>Receives JSON tool_name + tool_input on stdin"]
    PRE -->|"Exit 0 (Allow)"| EXEC["Execute Tool Call"]
    PRE -->|"Exit 2 (BLOCK + Feedback)"| BLK["Tool Call Blocked!<br/>stderr message fed back to Claude to self-correct"]
    BLK --> M
    EXEC --> POST["PostToolUse Hook (Fast Automated Hygiene)<br/>Run formatter (Prettier/Ruff) or targeted typecheck on edited file"]
    POST --> LOOP{"Task Complete?"}
    LOOP -->|No| M
    LOOP -->|Yes| STOP["Stop Hook (Final Quality Gate)<br/>Run targeted test suite / verify checklist before finishing"]
```

> [!warning] Classic Exam Trap — Hiểu Nhầm Mã Thoát (Exit Code) & Vị trí Hook
> - **`PreToolUse` với exit code `2`**: **Chặn tuyệt đối** lệnh gọi tool trước khi nó chạy và gửi nội dung `stderr` ngược về cho Claude biết lý do bị chặn (ví dụ: *"Direct edits to `migrations/` are forbidden; use `npm run migration:create` instead"*).
> - **`PostToolUse`** chạy *sau* khi file đã bị ghi/lệnh đã chạy — dùng để **format, lint nhanh hoặc audit log**, **KHÔNG** dùng `PostToolUse` làm rào chặn bảo mật (vì lúc đó lệnh phá hoại như `rm -rf` hay `git push --force` đã thực thi xong rồi!).

---

## 3. Team Permissions, Sandboxing & Shared MCP Security

### Permission Modes & Principle of Least Privilege — Chế độ Quyền & Cô lập Sandbox

| Mode / Layer                              | Behavior (Cơ chế)                                                                                                                                             | When Appropriate (Khi nào dùng)                                                                                                                           |
| :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Default (Ask)** + Scoped `allow`/`deny` | Tự động cho phép các lệnh an toàn đã whitelist (`git status`, `pytest`, `Read`), hỏi xác nhận khi sửa file nhạy cảm/chạy shell lạ, chặn cứng danh sách `deny` | **Chuẩn mặc định** cho lập trình viên hàng ngày qua `.claude/settings.json`                                                                               |
| **Plan Mode**                             | Chỉ đọc (*read-only*), không ghi file hay chạy lệnh làm thay đổi trạng thái                                                                                   | Khám phá codebase, lập kế hoạch refactor đa file trước khi duyệt sửa                                                                                      |
| **OS-Level Sandboxing / Container**       | Cô lập filesystem (chỉ được ghi trong workspace) + kiểm soát outbound network (chỉ cho phép domain được duyệt)                                                | Giảm mỏi xác nhận (*approval fatigue*) mà vẫn giữ biên an toàn cứng; bắt buộc cho luồng tự động hóa / CI                                                  |
| **`--dangerously-skip-permissions`**      | Tắt toàn bộ hộp thoại xin quyền                                                                                                                               | **CHỈ** dùng bên trong container/VM cô lập hoàn toàn không có internet tùy ý & không có production credentials — **TUYỆT ĐỐI CẤM** trên máy laptop kỹ sư! |

### Sharing MCP Servers Safely Across a Team (`.mcp.json`)
1. **Version-controlled `.mcp.json` at repo root:** Mọi thành viên clone repo về là có ngay cấu hình MCP thống nhất (GitHub, Jira, Sentry, Staging Read-Only DB).
2. **Zero Hardcoded Secrets:** Dùng biến môi trường nội suy (như `"Authorization": "Bearer ${INTERNAL_API_TOKEN}"`) hoặc **OAuth 2.0 / SSO** trên remote Streamable HTTP MCP server để mỗi lập trình viên kế thừa đúng quyền RBAC cá nhân của họ (*delegated user identity*), tránh dùng chung 1 super-admin service token!
3. **Enterprise Allowlists & Approval:** Với môi trường yêu cầu tuân thủ cao, Security team khóa danh sách MCP server hợp lệ trong `managed-settings.json` để ngăn kỹ sư tự gắn MCP server lạ từ nguồn không tin cậy (chống rủi ro **Tool Poisoning** / exfiltration dữ liệu nguồn).

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Enforcing Unbypassable Security Boundaries Across 120 Engineers
A fintech company is rolling out Claude Code to 120 backend engineers working on a payment platform monorepo. Security and Compliance mandate three **non-negotiable** controls: (1) Claude must never read or modify `.env*` files or `infra/prod-terraform/`, (2) Claude must never execute `git push --force` or `terraform apply`, and (3) individual engineers must not be able to override these restrictions via local settings or by approving prompts manually. During a pilot, putting bold `CRITICAL SECURITY RULES` at the top of the root `CLAUDE.md` still resulted in two accidental attempts to inspect `.env.staging` during long debugging sessions.

Which architecture satisfies all three compliance mandates with deterministic enforcement?
- **A.** Wrap security rules in XML tags inside a mandatory `SKILL.md`, and add a `PostToolUse` hook that reverts unauthorized edits via `git checkout` while sending Slack alerts to Security.
- **B.** Commit `deny` rules and a `PreToolUse` check into repo `.claude/settings.json`, tell engineers not to edit local overrides, and run weekly CI audits scanning commits for violations.
- **C.** Enable `plan` mode globally in `~/.claude/settings.json` on each workstation, require Extended Thinking on every turn, and ask developers to keep `.env*` files outside the Git repo.
- **D.** Deploy IT-managed `managed-settings.json` with non-overridable `deny` rules for the restricted paths and commands, a managed `PreToolUse` hook returning exit code `2`, and container sandboxing.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Đáp ứng đủ cả 3 yêu cầu bắt buộc: (1) **Tất định 100%** nhờ `deny` rules + **`PreToolUse` hook** (chặn *trước khi* đọc/chạy lệnh và trả exit code `2`), và (2) **Không thể bị kỹ sư ghi đè cục bộ** vì được triển khai ở tầng cao nhất là **Enterprise `managed-settings.json`** qua MDM/IT!
> - **Cú lừa ở A:** Bọc XML hay chuyển vào `SKILL.md` vẫn chỉ là chỉ dẫn xác suất cho LLM; tệ hơn, **`PostToolUse` chạy SAU khi lệnh đã thực thi** — đến lúc `git checkout` thì secret trong `.env` đã bị đọc vào context hoặc `terraform apply` đã phá môi trường production rồi!
> - **Cú lừa ở B:** `.claude/settings.json` nằm trong repo nên lập trình viên có thể tự sửa cục bộ hoặc vượt qua bằng nhánh/cấu hình local nếu không có tầng **Enterprise Managed Policy**; kiểm toán CI hàng tuần chỉ phát hiện *sau sự cố* chứ không ngăn chặn được việc đọc secret tại máy local.
> - **Cú lừa ở C:** `~/.claude/settings.json` là file cá nhân do dev toàn quyền sửa đổi; `plan` mode khiến dev không thể dùng Claude sửa code hàng ngày; Extended Thinking vẫn mang tính xác suất và không phải rào chắn bảo mật.

### Practice Q2 — Scaling Team Configuration & MCP Access in a Multi-Service Monorepo
An e-commerce organization maintains a single monorepo containing 9 microservices (`checkout`, `inventory`, `search`, `fraud`, etc.) across 45 engineers. Initially, the platform team placed every service's conventions, build flags, and database rules into the root `CLAUDE.md` (now 7,200 tokens) and committed `.mcp.json` containing a shared admin Jira API token so onboarding would be frictionless. Engineers now complain that Claude frequently applies `inventory` ORM conventions when editing `checkout` code, sessions start with high token overhead, and Security flagged the shared Jira credential in Git.

What is the best configuration redesign for this team?
- **A.** Delete all `CLAUDE.md` files to cut overhead, have engineers paste service rules manually per prompt, and share the Jira admin token in `.claude/settings.local.json` distributed via Slack.
- **B.** Trim root `CLAUDE.md` to repo invariants, split service rules into subdirectory `CLAUDE.md` and `CLAUDE.local.md`, and use per-user OAuth or `${JIRA_API_TOKEN}` in `.mcp.json`.
- **C.** Keep the 7,200-token root `CLAUDE.md` for Prompt Caching, add headings telling Claude to ignore unrelated services, and encrypt the Jira token in `.mcp.json` using a key in `.claude/settings.json`.
- **D.** Split the monorepo into 9 separate Git repositories solely to isolate `CLAUDE.md` files, and replace MCP with a `PreToolUse` hook calling `curl` via a shared service-account token in `~/.claude/`.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Tận dụng đúng thiết kế phân tầng chuẩn của Claude Code: root `CLAUDE.md` gọn gàng chỉ giữ quy chuẩn toàn repo, **subdirectory `CLAUDE.md`** chỉ nạp lười (*on-demand*) đúng khi chạm thư mục service tương ứng (vừa cắt context overhead vừa diệt triệt để xung đột chéo giữa `inventory` và `checkout`), tách tùy biến cá nhân ra `CLAUDE.local.md`, và sửa lỗi bảo mật `.mcp.json` bằng **OAuth theo danh tính người dùng hoặc `${ENV_VAR}`** thay vì hardcode admin token dùng chung!
> - **Cú lừa ở A:** Xóa sạch `CLAUDE.md` buộc dev copy-paste thủ công làm hỏng tính chuẩn hóa team; tệ hơn nữa là gửi **shared admin token** qua Slack vẫn vi phạm nguyên tắc đặc quyền tối thiểu (*least privilege*) và không có dấu vết kiểm toán theo từng user!
> - **Cú lừa ở C (Bẫy kiến trúc rất khéo!):** Prompt Caching chỉ giúp giảm tiền token lặp lại chứ **không giải quyết xung đột chỉ dẫn (instruction conflict)** giữa 9 microservice; hơn nữa mã hóa secret nhưng lại commit luôn khóa giải mã vào `.claude/settings.json` trong cùng repo thì tương đương với để lộ plaintext!
> - **Cú lừa ở D:** Đập bỏ monorepo chia thành 9 repo chỉ để tách `CLAUDE.md` là giải pháp cực kỳ tốn kém và thừa thãi khi subdirectory `CLAUDE.md` giải quyết được ngay; thay MCP bằng `PreToolUse` hook gọi `curl` vừa sai mục đích của Hook vừa tiếp tục dùng shared service-account token kém an toàn.

---

## 5. Related Links
- Parent Domain: [[Domain-7 Developer Productivity & Enablement]]
- Next: [[Lesson 7.2 - Improving Dev Workflows with AI]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
