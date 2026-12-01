---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-01
exam_weight: 7%
tags:
  - type/note
  - topic/ccar-p
  - domain-7
  - claude-code
  - developer-productivity
---

# Domain 7: Developer Productivity & Enablement (7%)
*Nâng cao Năng suất Lập trình viên & Vận hành Claude Code cấp Đội nhóm (≈ 4–5 câu thi)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 7 (7%, ~4–5 questions)** evaluates how an Enterprise Architect rolls out, governs, optimizes, and troubleshoots **Claude Code** across engineering teams—turning ad-hoc personal AI usage into standardized, secure, observable developer workflows using `CLAUDE.md` hierarchies, deterministic Hooks, shared `.claude/` & MCP configs, Plan Mode, Skills, Subagents, and operational telemetry.
>
> **VI:** Dù chỉ chiếm **7% (~4–5 câu)**, **Domain 7** là vùng "ăn điểm chắc" nếu bạn nắm vững kiến trúc **Claude Code cấp doanh nghiệp**: cách cấu hình chuẩn cho cả team qua hệ thống phân tầng `CLAUDE.md` và `.claude/`, phân biệt rõ **chỉ dẫn mềm (`CLAUDE.md`) vs. chốt chặn cứng (`Hooks`)**, thiết kế quy trình **Plan Mode + Slash Commands + Skills + Subagents**, và kỹ năng **chẩn đoán sự cố vận hành** (phình context, lỗi Hook, lỗi giao thức/auth của MCP, vòng lặp tool không hồi kết, và giám sát chi phí/telemetry).

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Domain 7

1. **`CLAUDE.md` guides conventions; Hooks & Managed Settings enforce hard boundaries.** *(CLAUDE.md định hướng quy ước; Hooks & Managed Settings mới khóa chặt biên bảo mật)*
   - Mọi quy tắc viết trong `CLAUDE.md` đều mang tính **xác suất (probabilistic)** — model có thể quên khi phiên làm việc dài hoặc bị prompt injection. Mọi rào chắn cứng (chặn sửa `.env`/production Terraform, chặn `git push --force`, tự động chạy formatter/linter, khóa danh sách MCP được phép) **bắt buộc** dùng **Hooks (`PreToolUse` / `PostToolUse`)** và **Enterprise Managed Settings (`managed-settings.json`)**.
2. **Layer configuration by scope—never dump an entire wiki into root `CLAUDE.md`.** *(Phân tầng cấu hình theo phạm vi — đừng đổ cả kho wiki vào file CLAUDE.md gốc)*
   - Tách rạch ròi: **Enterprise Managed Policy** (IT áp đặt, dev không ghi đè được) → **Project Shared** (`.claude/settings.json`, `./CLAUDE.md`, `.mcp.json` commit vào Git) → **Subdirectory `CLAUDE.md`** (nạp lười khi chạm đúng thư mục con) → **Personal/Local** (`~/.claude/`, `CLAUDE.local.md`, `.claude/settings.local.json` trong `.gitignore`).
3. **Plan before mutating, verify deterministically, isolate noisy work.** *(Lập kế hoạch trước khi sửa code, kiểm chứng bằng công cụ tất định, cô lập tác vụ ồn ào)*
   - Luồng vàng cho thay đổi đa file: **Explore (Read-Only / Subagent) → Plan Mode (Human Review) → Implement → Verify (Tests / Typecheck / Linter)**. Đẩy tác vụ tìm kiếm log/codebase ồn ào sang **Subagent** có cửa sổ ngữ cảnh riêng để giữ phiên chính luôn sạch.
4. **Pick the right reuse primitive—don't mix up Commands, Skills, Hooks, and MCP.** *(Chọn đúng công cụ tái sử dụng — không nhầm lẫn giữa Slash Commands, Skills, Hooks và MCP)*
   - **Slash Commands** = quy trình lặp lại do *người dùng chủ động gọi* (`/review-pr`); **Skills (`SKILL.md`)** = playbook chuyên sâu nạp dần (*Progressive Disclosure*) khi tác vụ khớp; **Hooks** = vòng đời tự động chạy bằng script tất định; **MCP** = kết nối hệ thống/dữ liệu ngoài (Jira, GitHub, Sentry, DB).
5. **Debug operations with telemetry and isolation, not guesswork.** *(Sửa lỗi vận hành bằng telemetry và cô lập tầng lỗi, không đoán mò)*
   - Khi Claude Code chậm, tốn tiền bất thường, lỗi MCP hay lặp vô hạn: kiểm tra tuần tự 5 tầng — **Context/Tool Schema Bloat**, **Hook Exit Codes & Latency**, **MCP Transport (`stdio` stdout pollution) vs. Auth**, **Loop/Turn Caps (`--max-turns`)**, và **OpenTelemetry (OTel) Metrics**.

---

## 2. Lesson-by-Lesson Map (7.1 – 7.3) — Bản đồ 3 Bài học

| Lesson | Topic (EN) | Nội dung trọng tâm (VI) |
| :--- | :--- | :--- |
| **7.1** | [[Lesson 7.1 - Configuring Claude Code for a Team]] | Hệ phân tầng `CLAUDE.md` (Enterprise → User → Project → Subdir), `CLAUDE.md` vs. Deterministic Hooks (`PreToolUse`/`PostToolUse`), `.claude/settings.json` vs. `managed-settings.json`, `.mcp.json` an toàn (biến môi trường), Permission Modes & Sandboxing |
| **7.2** | [[Lesson 7.2 - Improving Dev Workflows with AI]] | Plan Mode & vòng lặp kiểm chứng TDD, Custom Slash Commands vs. Skills (Progressive Disclosure), Subagents cô lập ngữ cảnh & quyền read-only, Git Worktrees song song, Headless CI/CD (`claude -p`) có giới hạn an toàn |
| **7.3** | [[Lesson 7.3 - Debugging Claude Code in Operations]] | Chẩn đoán 5 nhóm lỗi vận hành: Context Bloat & phình MCP schema, Hook failure/latency, MCP transport (`stdio` stdout) & auth, Runaway tool loops (`--max-turns`/budget caps), và OpenTelemetry (OTel) giám sát token/cache/chi phí |

```mermaid
flowchart TD
    L1["7.1 Configuring Claude Code for a Team<br/>CLAUDE.md Hierarchy · Managed Settings · Hooks · Team MCP · Sandboxing"] --> L2["7.2 Improving Dev Workflows with AI<br/>Plan Mode · Slash Commands · Skills · Subagents · Worktrees · Headless CI"]
    L2 --> L3["7.3 Debugging Claude Code in Operations<br/>Context Bloat · Hook Triage · MCP Transport/Auth · Runaway Loops · OTel Telemetry"]
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 7

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"Must guarantee Claude NEVER edits production migrations / `.env` / runs `git push --force`"* | **Deterministic `PreToolUse` Hook** (trả exit code `2` để chặn) + **Managed `deny` permissions** — KHÔNG chỉ ghi cấm trong `CLAUDE.md`! |
| *"Monorepo with 12 microservices; root `CLAUDE.md` grew to 8,000 tokens and rules conflict"* | **Hierarchical Subdirectory `CLAUDE.md`** (nạp on-demand khi chạm từng service) + chuyển playbook chuyên sâu sang **Skills (`SKILL.md`)**. |
| *"Share MCP config for Jira/GitHub across 50 devs without leaking personal API tokens in Git"* | Commit **`.mcp.json`** vào Git dùng **env var interpolation** (`${JIRA_TOKEN}`), kết hợp remote OAuth/SSO hoặc biến môi trường cục bộ; cấm hardcode secret. |
| *"Multi-file architectural refactor keeps going down the wrong path before devs notice"* | **Plan Mode** (đọc trước, lập kế hoạch & duyệt bởi kỹ sư trước khi ghi file) + **verification loop** (unit test/typecheck). |
| *"Codebase exploration / security audit fills 70% of the main session's context window"* | **Specialized Subagents (`.claude/agents/`)** — cô lập ngữ cảnh khám phá + cấp quyền tối thiểu (read-only) rồi chỉ trả tóm tắt về phiên chính. |
| *"Every file edit now takes 45 seconds because a hook runs the entire test suite"* | **Hook Scope Mismatch** — chỉ chạy formatter/linter/typecheck siêu nhanh trên file vừa sửa ở `PostToolUse`; đẩy full test suite sang `Stop` hook hoặc CI. |
| *"Local `stdio` MCP server randomly fails with JSON parse errors after adding debug logging"* | **`stdout` Pollution in `stdio` MCP** — giao thức JSON-RPC dùng `stdout`; mọi log debug của server bắt buộc phải xuất ra **`stderr`**. |
| *"CI headless `claude -p` job burned $400 overnight retrying a failing DB connection"* | **Runaway Tool Loop** — bắt buộc đặt `--max-turns`, `--max-budget-usd`, explicit `--allowedTools`, và cô lập lỗi hạ tầng ngoài model. |

---

## 4. Common Domain 7 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Using `ALL CAPS` rules in `CLAUDE.md` for hard security compliance** | `CLAUDE.md` chỉ là hướng dẫn xác suất → có thể bị lờ đi khi context dài hoặc bị prompt injection | Dùng **`PreToolUse` Hook** (exit `2`) và **Enterprise `managed-settings.json` deny rules** để chặn tất định 100% |
| **2** | **Running `--dangerously-skip-permissions` on dev laptops to remove friction** | Cho phép thực thi lệnh shell/sửa file không kiểm soát trên máy chứa SSH key, AWS creds và mạng nội bộ | Dùng **scoped allow-lists** trong `.claude/settings.json` hoặc chỉ chạy autonomous mode trong **sandbox/container cô lập** không có production creds |
| **3** | **Connecting 10 MCP servers (80+ tools) globally for every developer** | Định nghĩa tool MCP chiếm hàng chục nghìn token ngay từ turn 1 → phình context, chậm TTFT, chọn nhầm tool | Chỉ bật MCP cần thiết theo project (`.mcp.json`), thu gọn bề mặt tool hoặc bật **deferred tool loading / Tool Search** |
| **4** | **Putting personal overrides or secrets into `.claude/settings.json` / `.mcp.json`** | Lộ thông tin mật lên Git và gây xung đột cấu hình giữa các thành viên | Secret dùng **biến môi trường / OAuth**; tùy chỉnh cá nhân đặt vào **`CLAUDE.local.md`** hoặc **`.claude/settings.local.json`** (gitignored) |
| **5** | **Running heavy full-repo build/test suites inside `PostToolUse` on every edit** | Làm tắc nghẽn vòng lặp chỉnh sửa (mỗi edit chờ 1–3 phút) khiến dev tắt luôn toàn bộ hooks | Giữ `PostToolUse` cực nhẹ (format + targeted lint/typecheck ≤ vài giây); đẩy full test suite sang `Stop` hook hoặc CI |
| **6** | **Switching to a larger model (Opus) when an operational session degrades at turn 25** | Nguyên nhân là **Context Bloat / stale tool outputs**, không phải năng lực model → đổi sang Opus chỉ đốt thêm tiền | Dùng `/context` kiểm tra phân bổ token, chạy **`/clear`** (đổi tác vụ) hoặc **`/compact`** (giữ mục tiêu), và tách exploration sang **Subagents** |

---

## 5. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 7.1 - Configuring Claude Code for a Team]]
  - [[Lesson 7.2 - Improving Dev Workflows with AI]]
  - [[Lesson 7.3 - Debugging Claude Code in Operations]]
- Previous Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
