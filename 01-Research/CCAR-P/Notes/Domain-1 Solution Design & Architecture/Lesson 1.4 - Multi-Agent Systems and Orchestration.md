---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-1 Solution design & architecture]]"
created: 2026-11-29
tags:
  - type/note
  - topic/ccar-p
  - domain-1
  - lesson-1-4
---

# Lesson 1.4: Multi-Agent Systems and Orchestration
*Hệ thống Đa Agent & Điều phối*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Diagnose when a **single agent has hit a real architectural ceiling** vs. when multi-agent is unnecessary hype. *(Nhận biết khi nào 1 agent thật sự đụng trần vs. khi nào dùng multi-agent là thừa thãi)*
> 2. Design **multi-agent topologies** (Coordinator–Subagent, Parallel Fan-out/Fan-in, Handoff) with clean context and tool boundaries. *(Thiết kế mô hình đa agent với ranh giới ngữ cảnh và tool rõ ràng)*
> 3. Prevent the **4 classic multi-agent failure modes** (cost/latency compounding, context drift, infinite loops, conflicting writes). *(Ngăn chặn 4 lỗi kinh điển của hệ thống đa agent)*

---

## 1. When Is Multi-Agent Actually Justified? — Khi nào MỚI Cần Multi-Agent?

**Default rule (*Nguyên tắc mặc định*):** Luôn bắt đầu bằng **Single Agent (hoặc Workflow)**. Chỉ tách thành nhiều agent khi gặp ít nhất **1 trong 4 nút thắt thực sự** sau:

1. **Context Window Bloat / Context Pollution** *(Phình/nhiễu ngữ cảnh)*: Quá trình tìm kiếm dài nhồi quá nhiều log tool thô vào 1 cửa sổ ngữ cảnh làm giảm chất lượng suy luận $\rightarrow$ cho **Subagent** tự tìm kiếm trong ngữ cảnh riêng rồi chỉ trả về **bản tóm tắt cô đọng**.
2. **Tool Overload** *(Quá tải Tool)*: 1 agent ôm 25–40+ tool mô tả na ná nhau khiến nó chọn nhầm tool liên tục $\rightarrow$ tách mỗi subagent chỉ cầm **3–8 tool chuyên biệt**.
3. **Strict Privilege / Security Isolation** *(Tách biệt quyền bảo mật)*: Các giai đoạn cần mức quyền khác nhau (VD: *Research Subagent* chỉ có quyền **read-only**; *Execution Subagent* mới được gọi API ghi sau khi qua kiểm duyệt/HITL).
4. **True Parallel Exploration** *(Điều tra song song thực sự)*: Nhiều nguồn dữ liệu độc lập cần đào sâu cùng lúc (tài chính + pháp lý + kỹ thuật) để cắt mạnh tổng thời gian chờ.

> [!warning] Anti-Pattern Warning — Bẫy "Mô phỏng sơ đồ nhân sự"
> **EN:** **Never** split into multi-agent just to mirror a human org chart (e.g., *"Manager Agent + Writer Agent + Grammar Agent + Tone Agent"* for a simple blog post).
> **VI:** **Đừng bao giờ** tách nhiều agent chỉ để bắt chước phòng ban con người cho một tác vụ đơn giản. Làm vậy chỉ khiến hệ thống chậm, đắt và dễ gãy hơn 1 prompt hoặc 1 workflow 2 bước!

---

## 2. Core Multi-Agent Topologies — Các Mô hình Tổ chức Đa Agent

```mermaid
flowchart TD
    subgraph H["1. Coordinator – Subagent (Hierarchical)"]
        C["Lead Coordinator<br/>(Plans, delegates, synthesizes)"] --> S1["Subagent A<br/>(Read-only Research)"]
        C --> S2["Subagent B<br/>(Data Analysis)"]
        S1 -. "Distilled summary" .-> C
        S2 -. "Structured findings" .-> C
    end

    subgraph P["2. Parallel Fan-Out / Fan-In"]
        D["Dispatcher / Orchestrator"] --> W1["Worker 1<br/>(Source A)"]
        D --> W2["Worker 2<br/>(Source B)"]
        D --> W3["Worker 3<br/>(Source C)"]
        W1 --> SYN["Synthesizer"]
        W2 --> SYN
        W3 --> SYN
    end
```

| Topology (EN) | Mechanism (Cơ chế) | Best For (Phù hợp nhất) | Watch Out For (Coi chừng) |
| :--- | :--- | :--- | :--- |
| **Coordinator–Subagent (Hierarchical)** *(Điều phối – Subagent)* | Agent trưởng lập kế hoạch, giao việc có giới hạn cho subagent chuyên biệt; subagent trả về kết quả cô đọng | Nghiên cứu sâu, điều tra code phức tạp, cô lập log tool ồn ào | Coordinator quên truyền ràng buộc quan trọng; subagent làm trùng việc |
| **Parallel Fan-Out / Fan-In** *(Phát tán song song – Gom kết quả)* | Giao các nhánh độc lập chạy đồng thời rồi đưa cho 1 bộ tổng hợp (*Synthesizer*) | Thẩm định đa nguồn (M&A), audit codebase lớn, giảm độ trễ | Kết quả mâu thuẫn giữa các nhánh; chi phí token nhân theo `N` worker |
| **Explicit Handoff / Router** *(Chuyển giao quyền điều khiển)* | Chuyển luồng hội thoại từ agent này sang agent chuyên môn khác theo trạng thái/ý định | CSKH nhiều bộ phận (Phân loại $\rightarrow$ Chuyên viên Hóa đơn vs. Kỹ thuật) | Vòng lặp ping-pong (A đẩy sang B, B đẩy lại A); rớt thông tin user khi chuyển giao |

---

## 3. State Passing & Context Engineering Across Agents — Truyền Trạng thái Giữa Các Agent

- **Pass Structured Contracts, Not Raw Chat Dumps:** Giao cho subagent một **bản tóm tắt nhiệm vụ có cấu trúc** (*mục tiêu, ràng buộc, định dạng đầu ra, phạm vi*) và nhận về **JSON gọn + trích dẫn**, KHÔNG chuyền tay 50,000 token lịch sử log thô.
- **Shared Artifact / Scratchpad vs. Direct Message Passing:**
  - *Message Passing:* Phù hợp tóm tắt ngắn.
  - *Shared State / Scratchpad bên ngoài (DB, filesystem, object store):* Tốt hơn cho dữ liệu trung gian lớn (bảng số liệu, báo cáo, file code) để các agent chỉ truyền ID/đường dẫn thay vì trả tiền token đọc lại toàn bộ mỗi lượt.

---

## 4. The 4 Classic Multi-Agent Failure Modes — 4 Lỗi Kinh điển Rất Hay Ra Thi

| Failure Mode (EN) | What Goes Wrong (Hậu quả) | Architectural Fix (Cách khắc phục chuẩn) |
| :--- | :--- | :--- |
| **1. Compounded Latency & Token Cost** *(Đội độ trễ & tiền token)* | Mỗi chặng chuyển tiếp lại gửi lại system prompt + lịch sử; chuỗi 5 agent tốn gấp 5–15 lần token và vỡ SLA | Gộp bớt agent thừa; dùng model nhỏ/nhanh cho worker; chạy song song nhánh độc lập; bật Prompt Caching |
| **2. Context Drift ("Telephone Game")** *(Trôi ngữ cảnh / Tam sao thất bản)* | Ràng buộc cứng của user (VD: *"chỉ khách hàng EU"*, *"ngân sách < $50k"*) bị rớt mất khi Agent A tóm tắt cho Agent B | Đóng gói **ràng buộc toàn cục bất biến** thành structured envelope truyền thẳng tới mọi subagent |
| **3. Infinite Ping-Pong / Retry Loops** *(Vòng lặp vô hạn)* | Agent A liên tục bác bỏ bài của B hoặc hai agent đẩy qua đẩy lại mãi không dừng | Chặn bằng **`max_turns` toàn cục**, trần số bước từng agent, trần token và **chuyển về người (HITL)** |
| **4. Conflicting Writes / Race Conditions** *(Xung đột ghi dữ liệu)* | Hai subagent chạy song song cùng ghi đè lên 1 dòng DB / 1 ticket / 1 file | Giữ mọi subagent song song ở chế độ **chỉ đọc (read-only)**; dồn toàn bộ thao tác ghi qua **1 lớp code/coordinator tuần tự duy nhất** |

---

## 5. Worked End-to-End Example — Ví dụ Thực chiến

> **Scenario (*Tình huống*):** Nền tảng thẩm định M&A cần kiểm tra công ty mục tiêu qua 3 kho tài liệu khổng lồ (200 PDF tài chính, 150 hợp đồng pháp lý, 500 tài liệu kỹ thuật). Một agent duy nhất bị tràn context sau 40 file, gọi nhầm giữa 32 tool và chạy tuần tự mất 9 phút.

**Why Multi-Agent Works Here (*Giải pháp Multi-Agent hợp lý*):**
- **Lead Coordinator:** Chia danh mục thẩm định thành 3 brief có phạm vi rõ (kèm ID công ty & ràng buộc bất biến), sau đó tổng hợp báo cáo lãnh đạo.
- **3 Parallel Read-Only Subagents:** Subagent Tài chính (6 tool), Subagent Pháp lý (5 tool), Subagent Kỹ thuật (5 tool) — chạy **song song** trong 3 context tách biệt, trả về **JSON cấu trúc kèm trích dẫn nguồn** vào kho artifact chung.
- **Guardrails:** Cả 3 subagent đều **read-only** (không lo race condition ghi đè), giới hạn `max_steps = 12`, có trần token; báo cáo cuối đánh dấu rõ các điểm thiếu dữ liệu/độ tự tin thấp để chuyên viên rà soát (HITL).

---

## 6. Mini Practice Scenarios — Luyện tập nhanh

### Practice Q1 — Fixing Context Drift & Tool Overload
A single autonomous support agent currently has **38 MCP tools** across billing, shipping, CRM, and IT ticketing. Logs show it frequently picks the wrong tool and loses track of early customer details after 6 tool calls. What is the cleanest architectural improvement?
- **A.** Add 5 more autonomous agents that debate which of the 38 tools to call at every turn.
- **B.** Introduce a lightweight **Router / Coordinator** that classifies intent and delegates to focused domain workflows or specialist subagents, each scoped to only 4–6 relevant tools and receiving a structured summary of core customer facts.
- **C.** Increase the single agent's temperature so it explores tool combinations more creatively.
- **D.** Keep all 38 tools in one prompt and ask the model to *"think very carefully before picking a tool."*

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** directly fixes **tool overload** (4–6 tools per specialist) and **context pollution** (structured customer facts + isolated context) without debate overhead. **A** explodes cost/latency; **C & D** fail to address the structural root cause.
> - **VI:** **B** xử lý trúng gốc rễ **quá tải tool** (mỗi nhánh chỉ cầm 4–6 tool) và **nhiễu ngữ cảnh** (truyền tóm tắt có cấu trúc thông tin khách hàng + ngữ cảnh tách biệt). **A** làm chậm và tốn tiền hơn; **C & D** không giải quyết vấn đề kiến trúc.

### Practice Q2 — Parallel Write Race Condition
You deploy 4 parallel subagents to audit and update customer records across a CRM database. Occasionally, two subagents overwrite each other's updates on the same customer account, corrupting status fields. What is the best architectural fix?
- **A.** Tell each subagent in its system prompt: *"Do not overwrite another agent's CRM update."*
- **B.** Restrict parallel subagents to **read-only analysis** returning proposed structured patches; have a single deterministic code layer (or serialized write coordinator with optimistic locking/idempotency) validate and apply updates to the CRM.
- **C.** Double the number of subagents and use majority voting to overwrite the record again.
- **D.** Switch the parallel subagents to a larger flagship model so they coordinate better via chat.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** eliminates write race conditions structurally by keeping parallel workers **read-only** and serializing all writes through deterministic transactional code. **A & D** try to fix concurrency bugs with prompts; **C** worsens collisions.
> - **VI:** **B** giải quyết triệt để lỗi ghi đè bằng kiến trúc: các subagent chạy song song **chỉ được đọc** và đề xuất bản vá dạng cấu trúc, còn toàn bộ việc ghi vào CRM đi qua **1 lớp code tuần tự duy nhất** có khóa/idempotency. **A & D** không thể dùng prompt để sửa lỗi đồng thời (concurrency); **C** càng dễ xung đột.

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
- Next: [[Lesson 1.5 - Decomposing Complex Problems]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
