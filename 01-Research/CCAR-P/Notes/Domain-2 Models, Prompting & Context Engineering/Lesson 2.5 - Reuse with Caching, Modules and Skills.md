---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-2 Models, Prompting & Context Engineering]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-2
  - lesson-2-5
---

# Lesson 2.5: Reuse with Caching, Modules and Skills
*Tái sử dụng với Prompt Caching, Prompt Modules & Skills*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Architect **Prompt Caching** correctly (strict **Static → Dynamic prefix ordering**, minimum token thresholds, TTL trade-offs, and debugging cache misses). *(Thiết kế Prompt Caching chuẩn thứ tự Tĩnh → Động và biết sửa lỗi vỡ cache)*
> 2. Organize enterprise prompts into **reusable, versioned Prompt Modules** instead of copy-pasting giant templates across teams. *(Mô-đun hóa prompt để bảo trì tập trung và tái sử dụng)*
> 3. Use **Skills (`SKILL.md`) with Progressive Disclosure** to scale domain playbooks across an organization without causing Context Bloat. *(Dùng Skills nạp dần theo nhu cầu để mở rộng quy mô doanh nghiệp mà không phình ngữ cảnh)*

---

## 1. Prompt Caching — Cơ chế & Luật Sắp xếp Prefix (Siêu Hay Ra Thi!)

**How Prompt Caching Works (*Cơ chế hoạt động*):**
- Anthropic API cache các khối tiền tố (**exact prefix match**) tính từ đầu request đến các điểm đánh dấu **`cache_control` (cache breakpoints)**.
- Lần gọi đầu (*cache write*) trả phí ghi nhẹ cao hơn một chút; các lần gọi sau trong thời hạn **TTL** (*cache read*, mặc định 5 phút tự gia hạn mỗi lần hit, hoặc tùy chọn TTL 1 giờ cho workload tần suất thưa hơn) được giảm mạnh chi phí input (~90%) và giảm mạnh TTFT — **mà giữ nguyên 100% độ chính xác!**
- **Điều kiện kích hoạt:** Khối tĩnh phải đạt **ngưỡng token tối thiểu** (tùy model, thường từ 1,024–4,096 tokens).

### The Golden Ordering Rule — Thứ tự Bắt buộc: TĨNH NHẤT → ĐỘNG NHẤT

```mermaid
flowchart TD
    B1["1. Tool Definitions (Most Static)<br/>Shared schemas across all requests"] --> B2["2. System Instructions & Core Modules<br/>Role · Global Rules · Output Schema"]
    B2 --> B3["3. Static Reference Docs / Policy Handbook<br/>Large shared context (e.g., 8,000-token manual)"]
    B3 --> B4["4. Static Few-Shot Examples<br/>Curated borderline examples"]
    B4 --> BP["=== CACHE BREAKPOINT (cache_control) ==="]
    BP --> B5["5. Session / Per-User Context (Semi-Dynamic)<br/>User profile · Prior compacted summary"]
    B5 --> B6["6. Current Turn Dynamic Input (Most Dynamic)<br/>Timestamp · Request ID · User's live query"]
```

> [!warning] Classic Exam Trap — Lỗi "Phá Cache" (Cache-Busting) Kinh điển
> **EN:** Putting a dynamic variable—like `Current timestamp: 2026-12-01 07:41:05`, `request_id`, or `user_name`—at the **top** of the System Prompt breaks **exact prefix matching** for every single byte that follows, dropping cache hit rate to **0%**!
>
> **VI:** Chỉ cần chèn `ngày giờ hiện tại (đến từng giây)`, `request_id` hoặc `tên user` lên **dòng đầu System Prompt**, toàn bộ phần tài liệu 10,000 token bên dưới sẽ bị **trượt cache 100% (hit rate = 0%)** vì tiền tố không còn khớp tuyệt đối nữa!
> **Cách sửa:** Đẩy mọi biến động (`timestamp`, `user_id`, `session_info`) xuống **SAU điểm `cache_control`** (hoặc vào User Message cuối cùng). Nếu chỉ cần ngày (không cần giây), truyền theo ngày (`YYYY-MM-DD`) ở sau breakpoint!

---

## 2. Prompt Modules — Mô-đun hóa Prompt Cấp Doanh nghiệp

Thay vì để 12 team copy-paste 12 bản System Prompt gần giống nhau (sửa 1 quy định pháp lý phải đi sửa 12 chỗ!), hãy tách thành **Prompt Modules** quản lý trên Git:
- `core/brand_persona.md` *(dùng chung toàn công ty)*
- `governance/compliance_disclaimer.md` *(Pháp chế sở hữu & phê duyệt)*
- `schemas/citation_output.json` *(Hợp đồng JSON chung)*
- `domains/billing_rules.md` vs. `domains/tech_support_rules.md` *(chỉ nạp theo đúng tuyến)*

**Lợi ích kép:**
1. **Maintainability & Governance:** Sửa 1 module, chạy CI/CD eval tự động cho tất cả pipeline đang dùng module đó.
2. **Higher Cache Hit Rate:** Đặt các module dùng chung toàn công ty ở **trên cùng**, module riêng theo phòng ban ở **giữa**, input người dùng ở **dưới cùng** $\rightarrow$ tối đa hóa tiền tố dùng chung!

---

## 3. Skills & Progressive Disclosure — Đóng gói Playbook Nạp dần theo Nhu cầu

Khi doanh nghiệp có **20–50 quy trình/playbook chuyên môn** (rút trích hóa đơn, rà soát NDA, chấm điểm CV, kiểm tra bảo mật SQL...), nếu nhồi hết vào System Prompt ngay từ đầu sẽ gây **Context Bloat** và **Instruction Conflict** (chỉ dẫn phòng này đá chỉ dẫn phòng kia).

**Giải pháp chuẩn Anthropic: Skills (`SKILL.md`) với cơ chế *Progressive Disclosure* (Mở dần 3 tầng):**

```mermaid
flowchart TD
    L1["Tier 1 — Metadata Only (Always Loaded · Tiny ~50 tokens/skill)<br/>Skill name + concise trigger description"] --> D{"Does current task match this Skill?"}
    D -->|No| SKIP["Skip! Zero context wasted"]
    D -->|Yes| L2["Tier 2 — Full SKILL.md Loaded On-Demand<br/>Domain playbook · Step-by-step rules · Edge cases"]
    L2 --> Q{"Needs deep reference / helper script?"}
    Q -->|Yes| L3["Tier 3 — References & Scripts Loaded On-Demand<br/>Specific lookup tables · Deterministic validation scripts"]
```

- **So sánh nhanh để không nhầm trên đề thi:**
  - **Prompt Caching:** Giảm **tiền & độ trễ** cho nội dung tĩnh lặp lại thường xuyên.
  - **Prompt Modules:** Tái sử dụng & quản trị phiên bản các mảnh prompt lắp ráp cố định lúc build/routing.
  - **Skills (Progressive Disclosure):** Đóng gói tri thức/quy trình chuyên môn + script đi kèm để Agent/Claude **tự nạp đúng lúc cần** mà giữ cửa sổ ngữ cảnh ban đầu siêu gọn!

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Debugging a 0% Prompt Cache Hit Rate
An engineering team enabled Anthropic Prompt Caching on a customer support assistant to reduce costs on a shared 12,000-token policy handbook and 8 tool definitions. After deploying to production (300 requests/minute), billing dashboards show **cache write costs increased while cache read hits remain at 0%**. Inspecting the assembled prompt reveals this structure:
```text
[System Prompt]
Current UTC time: 2026-12-01T07:41:12Z | Session ID: sess_98a12f | User Tier: Gold
You are a customer support specialist...
<policy_handbook> ... 12,000 static tokens ... </policy_handbook>
[cache_control: ephemeral]
[User Message]
How do I cancel my subscription?
```

What is the root cause and the minimal fix that restores cache hits without losing time/user context?
- **A.** The 12,000-token handbook exceeds the maximum size allowed for a single Prompt Cache block; split it into four 3,000-token chunks and attach `cache_control` to each chunk.
- **B.** The 5-minute ephemeral TTL is expiring between requests at 300 requests/minute; upgrade the cache TTL to 1 hour and switch the model to Claude Haiku.
- **C.** Dynamic per-request values (`Current UTC time` down to the second and `Session ID`) are placed at the **very start** of the System Prompt, breaking exact prefix matching on every call; move all static content (tool definitions, base instructions, 12,000-token handbook) **above** `cache_control`, and move dynamic metadata (`UTC time`, `Session ID`, `User Tier`) **after** the breakpoint in the User Message.
- **D.** Prompt Caching only works on User Messages, not System Prompts; move the entire 12,000-token handbook into the final User Message after the customer's question.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** **Prompt Caching khớp theo tiền tố chính xác (exact prefix match)** từ byte đầu tiên! Đặt `UTC time (tới từng giây)` + `Session ID` ngay dòng 1 khiến **mọi request đều có tiền tố khác nhau $\rightarrow$ cache write liên tục (tốn thêm tiền ghi!) mà cache read = 0%!** Chỉ cần đẩy toàn bộ phần tĩnh lên trên `cache_control` và chuyển biến động xuống sau breakpoint (trong User Message).
> - **Cú lừa ở A:** 12,000 token hoàn toàn hợp lệ trong 1 cache block; chia thành 4 block mà dòng 1 vẫn có `Session ID` thì cả 4 block vẫn miss 100%!
> - **Cú lừa ở B:** Với tốc độ **300 request/phút** (5 request/giây!), TTL 5 phút không hề bị hết hạn! Nâng lên TTL 1 giờ chỉ tốn thêm phí cache write vô ích!
> - **Cú lừa ở D:** Sai thực tế — Prompt Caching hỗ trợ trực tiếp trên Tool Definitions, System Prompt và Messages; đặt handbook *sau* câu hỏi động của khách lại càng phá vỡ prefix match!

### Practice Q2 — Scaling 35 Department Playbooks Across an Enterprise Assistant
A conglomerate wants one unified internal Claude assistant serving HR, Legal, Procurement, Finance, and IT—spanning **35 specialized operational playbooks** (totaling ~95,000 tokens of instructions and lookup tables). Initially, engineers concatenated all 35 playbooks into a single cached System Prompt. Even though Prompt Caching reduced token cost, evaluation accuracy dropped 19% because rules from Legal and Procurement frequently conflicted during Finance queries, and adding a new playbook broke unrelated departments.

Which architectural pattern solves accuracy, maintainability, and scalability best?
- **A.** Keep all 35 playbooks in the single cached System Prompt, switch from Sonnet to Opus with Extended Thinking, and add XML headers instructing Claude to ignore irrelevant departments.
- **B.** Refactor the 35 playbooks into modular **Skills (`SKILL.md`) using Progressive Disclosure** (plus shared core compliance Prompt Modules): expose only lightweight skill metadata (`name` + `description`) upfront, load the relevant Skill's full playbook and deterministic helper scripts on demand only when matched, and version/test each Skill independently in Git.
- **C.** Fine-tune a single enterprise Claude model on all 35 playbooks so the rules live in model weights instead of the context window, eliminating prompt conflicts completely.
- **D.** Disable Prompt Caching and dynamically concatenate all 35 playbooks in randomized order on every turn so no single department's instructions dominate attention bias.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Đây chính là bài toán lý tưởng cho **Skills + Progressive Disclosure** kết hợp **Prompt Modules**: chỉ giữ metadata siêu gọn ở đầu, chỉ nạp đúng playbook của phòng ban liên quan khi tác vụ khớp (triệt tiêu **Instruction Conflict** và **Context Bloat**), đồng thời từng phòng ban tự quản lý phiên bản & test độc lập trong Git!
> - **Cú lừa ở A (Bẫy rất hay gặp!):** Dù có Prompt Caching + XML + Opus, việc nhồi **95,000 token chỉ dẫn chồng chéo của 35 quy trình** vào cùng 1 prompt vẫn gây xung đột chỉ dẫn, khó bảo trì và chậm TTFT!
> - **Cú lừa ở C:** Fine-tuning làm quy trình cứng đơ (mỗi lần HR hay Pháp chế đổi chính sách lại phải train lại) và vẫn không tách được xung đột giữa các phòng ban.
> - **Cú lừa ở D:** Xáo trộn thứ tự 35 playbook vừa phá hủy Prompt Caching vừa không giải quyết xung đột chỉ dẫn.

---

## 5. Related Links
- Parent Domain: [[Domain-2 Models, Prompting & Context Engineering]]
- Previous: [[Lesson 2.4 - Context Windows and Token Management]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
