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
  - lesson-7-2
---

# Lesson 7.2: Improving Dev Workflows with AI
*Cải tiến Quy trình Phát triển Phần mềm với AI (Plan Mode, Commands, Skills, Subagents & Headless CI)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Apply the **Explore → Plan → Implement → Verify** workflow using **Plan Mode** and deterministic test/lint feedback loops to raise code quality on complex multi-file tasks. *(Áp dụng quy trình 4 bước với Plan Mode và vòng lặp kiểm chứng tự động)*
> 2. Choose the right workflow primitive across **`CLAUDE.md`, Custom Slash Commands, Skills (`SKILL.md`), Hooks, Subagents, and MCP** for team-scale enablement. *(Chọn đúng công cụ tái sử dụng phù hợp từng bài toán đội nhóm)*
> 3. Leverage **Subagents (context isolation + scoped tools)**, **Git Worktrees**, and **bounded Headless CI (`claude -p`)** to parallelize engineering velocity safely. *(Tận dụng Subagents, Git Worktrees và Headless CI có rào chắn an toàn)*

---

## 1. The High-Reliability Dev Loop: Explore → Plan → Implement → Verify

Kỹ sư mới dùng AI thường ném thẳng yêu cầu sửa 15 file rồi để Claude tự biên tự diễn → kết quả là sửa sai giả định, đẻ code thừa và mất 40 phút dọn dẹp. Quy trình chuẩn năng suất cao tách biệt hoàn toàn pha **khám phá & thiết kế** khỏi pha **ghi code**:

```mermaid
flowchart TD
    S1["1. Explore (Read-Only / Subagent)<br/>Trace call sites · Read existing patterns · Check constraints"] --> S2["2. Plan Mode (Architecture Before Edits)<br/>Produce file-by-file plan · Edge cases · Test strategy"]
    S2 --> G{"Human Engineer Reviews Plan"}
    G -->|"Assumptions wrong / Scope too wide"| S2
    G -->|"Approved"| S3["3. Implement (Scoped Edits)<br/>Apply incremental changes following approved plan"]
    S3 --> S4["4. Verify Deterministically (Closed Loop)<br/>Run targeted unit tests · Typecheck · Linter · Integration checks"]
    S4 -->|"Fails"| S3
    S4 -->|"All Green"| S5["5. Review & Commit<br/>Diff inspection · PR description · Clean context (/clear)"]
```

- **Tại sao Plan Mode cực kỳ đáng giá?**
  - Claude ở chế độ **read-only** nên không thể làm hỏng working tree trong lúc còn đang hiểu nhầm yêu cầu.
  - Sửa sai ở bản kế hoạch tốn **30 giây**; sửa sai sau khi Claude đã sửa 12 file tốn **30 phút** và làm nhiễm bẩn context window!
- **Closing the Loop (Khép kín vòng kiểm chứng):**
  - Đòn bẩy tăng độ chính xác lớn nhất trong Claude Code là trao cho Claude **tín hiệu phản hồi tất định** (TDD: viết test fail trước → viết code pass test → chạy typechecker/linter → kiểm tra UI bằng headless browser nếu có). Không có bộ kiểm chứng, Claude chỉ dừng ở *"looks correct"* (ảo tưởng đúng).

---

## 2. Picking the Right Extension Primitive — Ma trận Chọn Đúng Công cụ Tái sử dụng

Đề thi CCAR-P rất thích đưa kịch bản thực tế rồi hỏi nên đóng gói quy trình đội nhóm thành **Slash Command**, **Skill**, **Subagent**, **Hook** hay **`CLAUDE.md`**!

| Primitive (Cơ chế) | Trigger (Cách kích hoạt) | Context Footprint (Độ nặng ngữ cảnh) | Best For (Khi nào chọn) |
| :--- | :--- | :--- | :--- |
| **`CLAUDE.md`** | Tự động nạp đầu phiên (hoặc theo thư mục con) | Luôn chiếm context (phải giữ ngắn!) | Luật chung, lệnh build/test, bất biến kiến trúc áp dụng cho **hầu hết mọi phiên** |
| **Custom Slash Commands** (`.claude/commands/*.md`) | **User chủ động gọi** (`/review-pr 412`, `$ARGUMENTS`) | Chỉ nạp khi người dùng gõ lệnh | Quy trình chuẩn hóa lặp đi lặp lại có tham số do dev kích hoạt theo ý muốn |
| **Skills** (`.claude/skills/<name>/SKILL.md`) | **Progressive Disclosure** (Model tự nhận diện khớp nhiệm vụ hoặc gọi trực tiếp) | Siêu nhẹ lúc đầu (chỉ metadata ~50 token); nạp full `SKILL.md` + scripts **on-demand** | Kho **10–50 playbook chuyên sâu** (migrate DB, chuẩn hóa API v2, rà soát tuân thủ PCI) kèm script kiểm tra tất định |
| **Subagents** (`.claude/agents/<name>.md`) | Phiên chính ủy quyền (*delegate*) tác vụ chuyên biệt | **Cửa sổ ngữ cảnh tách biệt hoàn toàn** — chỉ trả báo cáo tóm tắt về phiên chính | Khám phá codebase ồn ào, đọc log dày đặc, **review độc lập theo vai trò** (Security Reviewer chỉ có quyền `Read`/`Grep`, không có `Edit`!) |
| **Hooks** (`.claude/settings.json`) | **Tự động theo sự kiện vòng đời** (tất định ngoài LLM) | 0 token suy luận cho logic kiểm tra | Chặn cứng bảo mật (`PreToolUse`), tự động format/lint (`PostToolUse`), kiểm tra trước khi dừng (`Stop`) |
| **MCP Servers** (`.mcp.json`) | Model gọi như tool chuẩn hóa | Chiếm context theo số lượng tool schema khai báo | Kết nối dữ liệu & hành động tới hệ thống ngoài (Jira, GitHub, Sentry, DB, internal APIs) |

---

## 3. Subagents for Dev Workflows — Cô lập Ngữ cảnh & Phân tách Quyền

Khi phiên chính đang tập trung triển khai tính năng thanh toán mà cần kiểm tra 40 file log lỗi hoặc rà soát lỗ hổng bảo mật trên PR, việc làm trực tiếp trong phiên chính sẽ gây **Context Pollution** (ngập tràn file trung gian) và **Confirmation Bias** (tự viết code rồi tự chấm bài thường dễ bỏ qua lỗi của chính mình).

**2 mẫu thiết kế Subagent kinh điển trong kỹ thuật phần mềm:**
1. **Read-Only Discovery / Explorer Subagent:** Được giao tìm kiếm trên toàn monorepo, đọc 30 file, đối chiếu stack trace → chỉ trả về **bản tóm tắt ngắn gọn kèm danh sách đường dẫn file & số dòng** cho phiên chính.
2. **Independent Reviewer Subagent (Writer vs. Reviewer Separation):** Cấu hình file `.claude/agents/security-reviewer.md` với:
   - **Scoped tools:** Chỉ cấp `Read`, `Grep`, `Glob`, `Bash` (giới hạn lệnh đọc `git diff`) — **KHÔNG cấp `Edit`/`Write`**!
   - **Fresh context:** Không mang theo thiên kiến từ lịch sử tranh luận lúc viết code → phát hiện lỗi biên (*edge cases*), lỗi phân quyền và lỗ hổng bảo mật sắc bén hơn hẳn.

---

## 4. Parallelizing Velocity: Git Worktrees & Bounded Headless CI (`claude -p`)

### A. Git Worktrees — Chạy Song song Nhiều Phiên Claude Code Không Xung đột
- Nếu mở 2 phiên Claude Code trong **cùng 1 thư mục làm việc**, cả hai sẽ ghi đè file và tranh chấp `git index` của nhau!
- **Giải pháp chuẩn:** Dùng **`git worktree add`** để tạo các thư mục làm việc độc lập chia sẻ chung lịch sử `.git` (ví dụ: `../repo-feat-auth` và `../repo-fix-billing`). Mỗi phiên Claude Code chạy trên 1 worktree + 1 nhánh riêng, test song song sạch sẽ rồi mở PR độc lập.

### B. Headless / Non-Interactive Automation (`claude -p`) trong CI/CD
Claude Code có thể chạy phi tương tác trong pipeline CI/CD (`claude -p "..." --output-format json`) cho các tác vụ như: tự động gắn nhãn/triage issue, review sơ bộ PR theo checklist công ty, tạo bản nháp release notes, hoặc tự sửa lỗi lint/test trên nhánh riêng.

> [!important] 4 Mandatory Guardrails for Headless CI — 4 Rào chắn Bắt buộc khi Chạy `claude -p` trong CI
> 1. **Explicit Tool Allowlist (`--allowedTools`):** Chỉ cấp đúng tập tool tối thiểu (vd: PR reviewer chỉ được đọc diff & post comment, **cấm `Bash` tùy ý hoặc đẩy thẳng lên `main`**).
> 2. **Hard Turn & Budget Caps (`--max-turns`, `--max-budget-usd`):** Ngăn agent chạy vòng lặp vô tận đốt sạch ngân sách API qua đêm!
> 3. **Ephemeral Sandboxed Runner:** Chạy trong container ngắn hạn không chứa production secrets; xử lý PR từ fork bên ngoài như **dữ liệu không tin cậy** (chống Indirect Prompt Injection qua nội dung PR/issue!).
> 4. **Human-in-the-Loop Merge Gate:** Mọi thay đổi code sinh bởi CI agent đều phải đi qua **Pull Request + kiểm tra CI tự động + kỹ sư phê duyệt**, tuyệt đối không auto-merge thẳng vào `main`!

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Redesigning a Struggling Multi-File Refactor & Review Workflow *(Choose TWO)*
A 30-engineer backend team uses Claude Code for cross-cutting refactors spanning 10–25 files per change. Currently, engineers open a single long session, ask Claude to immediately start editing files, inspect 30+ log and dependency files inside the same session, and then ask the same session to "review your own changes for security and edge-case bugs" before pushing. Tech leads observe three recurring problems: (1) Claude frequently restructures the wrong abstractions halfway through, requiring full rollbacks; (2) the main session hits context limits before tests are fixed; and (3) self-reviews miss obvious authorization bugs.

Which **TWO** workflow improvements directly address these three root causes? *(Choose TWO.)*
- **A.** Adopt a Plan Mode phase before editing—having Claude inspect the architecture in read-only mode and produce a file-by-file plan with a test strategy for engineer sign-off before mutating code, paired with deterministic test/typecheck verification loops during implementation.
- **B.** Switch the team's default model from Sonnet to Opus with maximum Extended Thinking budget on every single turn so the single session retains higher accuracy without splitting exploration or changing workflow structure.
- **C.** Delegate noisy codebase/log exploration and independent PR review to specialized Subagents (`.claude/agents/`) with isolated context windows and least-privilege read-only tool scopes (e.g., an independent `security-reviewer` subagent with no write permissions) that return concise findings to the main session.
- **D.** Append a 1,500-token self-review checklist to the root `CLAUDE.md` and instruct engineers to run `claude --dangerously-skip-permissions` so edits and reviews execute faster without interruptions.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answers / Đáp án đúng: A and C**
> - **Tại sao A đúng:** **Plan Mode** giải quyết trực tiếp lỗi *(1) chọn sai hướng thiết kế phải rollback* bằng cách tách pha đọc/lập kế hoạch (read-only) có kỹ sư duyệt trước khi sửa file, đồng thời gắn vòng lặp kiểm chứng test/typecheck tất định để chốt chất lượng code.
> - **Tại sao C đúng:** **Subagents** giải quyết đồng thời lỗi *(2) tràn context vì đọc 30+ file log/dependency trong phiên chính* (nhờ cửa sổ ngữ cảnh tách biệt, chỉ trả tóm tắt về) và lỗi *(3) tự viết tự chấm bị thiên kiến bỏ sót lỗ hổng phân quyền* (nhờ `security-reviewer` độc lập có context sạch và quyền chỉ đọc).
> - **Cú lừa ở B:** Nâng lên Opus + Extended Thinking tối đa ở mọi lượt gọi làm đội chi phí & độ trễ khủng khiếp nhưng **không giải quyết được gốc rễ** là thiếu bước duyệt kế hoạch, context bị ngập log thừa và thiên kiến tự chấm bài trong cùng 1 phiên!
> - **Cú lừa ở D:** Nhồi thêm 1,500 token checklist vào `CLAUDE.md` càng làm **nặng thêm context** đang tràn; bật `--dangerously-skip-permissions` trên máy dev là hành vi phá bỏ rào chắn an toàn cực kỳ nguy hiểm và không cải thiện chất lượng review.

### Practice Q2 — Scaling 18 Specialized Playbooks & Automated CI PR Triage
An enterprise engineering platform team supports 18 complex internal engineering workflows (such as Kafka schema evolution, zero-downtime Postgres migrations, GraphQL federation updates, and PCI audit prep—each with 1,000–2,000 tokens of edge-case rules and validation scripts). They also want to run an automated PR pre-check in GitHub Actions that summarizes risk areas and flags missing tests on incoming PRs from both internal teams and external contractor forks.

Which combination of Claude Code patterns best fits both requirements?
- **A.** Merge all 18 playbooks into the root `CLAUDE.md` so every developer has constant access to all standards, and run `claude -p` in GitHub Actions with full `Bash` and `Write` tools enabled so Claude can automatically fix and push commits directly to the PR branch.
- **B.** Convert all 18 playbooks into `PreToolUse` hooks that inject the full text of all 18 playbooks before every tool call, and trigger interactive Claude Code sessions manually from a shared bastion host whenever a PR is opened.
- **C.** Package the 18 specialized playbooks as modular Skills (`.claude/skills/*/SKILL.md`) using Progressive Disclosure (with explicit team Slash Commands for frequently invoked workflows), and run GitHub Actions using bounded headless mode (`claude -p`) with read-only `--allowedTools`, `--max-turns` / budget caps, sandboxed execution, and untrusted-input isolation for external fork PRs.
- **D.** Expose all 18 playbooks as 18 separate MCP servers in `.mcp.json` so Claude fetches every rule over HTTP on each turn, and disable tool restrictions in GitHub Actions while relying on a system prompt warning telling Claude to ignore malicious instructions inside PR diffs.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** 18 playbook chuyên sâu (~25,000–35,000 tokens + script kiểm tra) là bài toán chuẩn mực của **Skills + Progressive Disclosure** (chỉ giữ metadata siêu gọn ở đầu, chỉ nạp đúng playbook + script khi tác vụ khớp, kết hợp Slash Command cho luồng hay chủ động gọi). Ở CI/CD, **headless `claude -p`** được bọc đủ 4 rào chắn bắt buộc: chỉ cấp tool đọc (`--allowedTools`), giới hạn `--max-turns`/ngân sách, chạy trong sandbox, và cách ly rủi ro prompt injection từ PR fork bên ngoài!
> - **Cú lừa ở A:** Gộp 18 playbook vào root `CLAUDE.md` gây **Context Bloat & xung đột quy tắc** cho mọi phiên; cấp toàn quyền `Bash`/`Write` cho CI xử lý PR từ bên ngoài mở toang lỗ hổng **Indirect Prompt Injection → Remote Code Execution** trong pipeline CI!
> - **Cú lừa ở B:** Nhồi nội dung 18 playbook qua `PreToolUse` hook làm phình context ở mọi lệnh gọi tool và dùng sai bản chất của Hook; chạy phiên tương tác thủ công trên bastion host không tự động hóa được CI.
> - **Cú lừa ở D:** Dựng 18 MCP server chỉ để phục vụ tài liệu/playbook tĩnh gây thừa thãi hạ tầng và phình định nghĩa tool; bỏ giới hạn tool trong CI mà chỉ dựa vào câu cảnh báo trong system prompt là sai nguyên tắc bảo mật cốt lõi (*prompt cannot enforce security boundaries against untrusted PR diffs*).

---

## 6. Related Links
- Parent Domain: [[Domain-7 Developer Productivity & Enablement]]
- Previous: [[Lesson 7.1 - Configuring Claude Code for a Team]]
- Next: [[Lesson 7.3 - Debugging Claude Code in Operations]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
