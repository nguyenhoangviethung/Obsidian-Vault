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

| Topology (EN)                                                      | Mechanism (Cơ chế)                                                                                         | Best For (Phù hợp nhất)                                                       | Watch Out For (Coi chừng)                                                          |
| :----------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **Coordinator–Subagent (Hierarchical)** *(Điều phối – Subagent)*   | Agent trưởng lập kế hoạch, giao việc có giới hạn cho subagent chuyên biệt; subagent trả về kết quả cô đọng | Nghiên cứu sâu, điều tra code phức tạp, cô lập log tool ồn ào                 | Coordinator quên truyền ràng buộc quan trọng; subagent làm trùng việc              |
| **Parallel Fan-Out / Fan-In** *(Phát tán song song – Gom kết quả)* | Giao các nhánh độc lập chạy đồng thời rồi đưa cho 1 bộ tổng hợp (*Synthesizer*)                            | Thẩm định đa nguồn (M&A), audit codebase lớn, giảm độ trễ                     | Kết quả mâu thuẫn giữa các nhánh; chi phí token nhân theo `N` worker               |
| **Explicit Handoff / Router** *(Chuyển giao quyền điều khiển)*     | Chuyển luồng hội thoại từ agent này sang agent chuyên môn khác theo trạng thái/ý định                      | CSKH nhiều bộ phận (Phân loại $\rightarrow$ Chuyên viên Hóa đơn vs. Kỹ thuật) | Vòng lặp ping-pong (A đẩy sang B, B đẩy lại A); rớt thông tin user khi chuyển giao |

---

## 3. State Passing & Context Engineering Across Agents — Truyền Trạng thái Giữa Các Agent

- **Pass Structured Contracts, Not Raw Chat Dumps:** Giao cho subagent một **bản tóm tắt nhiệm vụ có cấu trúc** (*mục tiêu, ràng buộc, định dạng đầu ra, phạm vi*) và nhận về **JSON gọn + trích dẫn**, KHÔNG chuyền tay 50,000 token lịch sử log thô.
- **Shared Artifact / Scratchpad vs. Direct Message Passing:**
  - *Message Passing:* Phù hợp tóm tắt ngắn.
  - *Shared State / Scratchpad bên ngoài (DB, filesystem, object store):* Tốt hơn cho dữ liệu trung gian lớn (bảng số liệu, báo cáo, file code) để các agent chỉ truyền ID/đường dẫn thay vì trả tiền token đọc lại toàn bộ mỗi lượt.

---

## 4. The 4 Classic Multi-Agent Failure Modes — 4 Lỗi Kinh điển Rất Hay Ra Thi

| Failure Mode (EN)                                                            | What Goes Wrong (Hậu quả)                                                                                            | Architectural Fix (Cách khắc phục chuẩn)                                                                                              |
| :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Compounded Latency & Token Cost** *(Đội độ trễ & tiền token)*           | Mỗi chặng chuyển tiếp lại gửi lại system prompt + lịch sử; chuỗi 5 agent tốn gấp 5–15 lần token và vỡ SLA            | Gộp bớt agent thừa; dùng model nhỏ/nhanh cho worker; chạy song song nhánh độc lập; bật Prompt Caching                                 |
| **2. Context Drift ("Telephone Game")** *(Trôi ngữ cảnh / Tam sao thất bản)* | Ràng buộc cứng của user (VD: *"chỉ khách hàng EU"*, *"ngân sách < $50k"*) bị rớt mất khi Agent A tóm tắt cho Agent B | Đóng gói **ràng buộc toàn cục bất biến** thành structured envelope truyền thẳng tới mọi subagent                                      |
| **3. Infinite Ping-Pong / Retry Loops** *(Vòng lặp vô hạn)*                  | Agent A liên tục bác bỏ bài của B hoặc hai agent đẩy qua đẩy lại mãi không dừng                                      | Chặn bằng **`max_turns` toàn cục**, trần số bước từng agent, trần token và **chuyển về người (HITL)**                                 |
| **4. Conflicting Writes / Race Conditions** *(Xung đột ghi dữ liệu)*         | Hai subagent chạy song song cùng ghi đè lên 1 dòng DB / 1 ticket / 1 file                                            | Giữ mọi subagent song song ở chế độ **chỉ đọc (read-only)**; dồn toàn bộ thao tác ghi qua **1 lớp code/coordinator tuần tự duy nhất** |

---

## 5. Worked End-to-End Example — Ví dụ Thực chiến

> **Scenario (*Tình huống*):** Nền tảng thẩm định M&A cần kiểm tra công ty mục tiêu qua 3 kho tài liệu khổng lồ (200 PDF tài chính, 150 hợp đồng pháp lý, 500 tài liệu kỹ thuật). Một agent duy nhất bị tràn context sau 40 file, gọi nhầm giữa 32 tool và chạy tuần tự mất 9 phút.

**Why Multi-Agent Works Here (*Giải pháp Multi-Agent hợp lý*):**
- **Lead Coordinator:** Chia danh mục thẩm định thành 3 brief có phạm vi rõ (kèm ID công ty & ràng buộc bất biến), sau đó tổng hợp báo cáo lãnh đạo.
- **3 Parallel Read-Only Subagents:** Subagent Tài chính (6 tool), Subagent Pháp lý (5 tool), Subagent Kỹ thuật (5 tool) — chạy **song song** trong 3 context tách biệt, trả về **JSON cấu trúc kèm trích dẫn nguồn** vào kho artifact chung.
- **Guardrails:** Cả 3 subagent đều **read-only** (không lo race condition ghi đè), giới hạn `max_steps = 12`, có trần token; báo cáo cuối đánh dấu rõ các điểm thiếu dữ liệu/độ tự tin thấp để chuyên viên rà soát (HITL).

---

## 6. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó (Có bẫy sát đề thật)

### Practice Q1 — Tool Overload & Context Bloat Under SLA
A wealth-advisory assistant currently runs one Claude agent connected to **34 MCP tools** spanning portfolio analytics, tax-lot lookup, CRM notes, compliance disclosures, and calendar booking. Production traces show two problems: (1) a **21% tool-selection error rate** across similarly named tools, and (2) by turn 7, verbose tool payloads degrade attention to the client's initial risk-tolerance profile. End-to-end SLA is **6 seconds**.

Which architectural redesign best solves both issues without over-engineering?
- **A.** Retain the single agent with all 34 tools, enable Extended Thinking on every turn so Claude deliberates more carefully over tool schemas, and re-inject the client's risk profile at the bottom of every tool output.
- **B.** Replace the single agent with a 6-agent autonomous debate network (Planner, Portfolio, Tax, CRM, Compliance, Critic) passing full conversation transcripts between agents until the Critic approves the final output.
- **C.** Place a lightweight **Router / Coordinator** in front of domain-scoped workflows or specialist subagents (each restricted to 4–6 relevant tools in an isolated context), passing an immutable structured client-constraint object and returning distilled JSON results.
- **D.** Distribute the 34 tools evenly across 4 identical general-purpose subagents running in parallel fan-out so each subagent holds fewer than 10 tools and votes on the best response.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Giải quyết trúng cả 2 gốc rễ: **Tool Overload** (mỗi nhánh chỉ cầm 4–6 tool đúng nghiệp vụ) và **Context Bloat/Drift** (ngữ cảnh tách biệt + truyền đối tượng ràng buộc khách hàng bất biến + trả JSON cô đọng), đồng thời giữ độ trễ gọn trong SLA 6 giây.
> - **Cú lừa ở A (Khá thuyết phục):** Giữ single agent + *Extended Thinking* + nhắc lại risk profile cuối tool output — nhưng **34 tool schema vẫn nằm chật ních trong context**, làm tăng độ trễ suy luận (đe dọa SLA 6s) mà không giảm độ nhiễu giữa các tool na ná nhau!
> - **Cú lừa ở B:** Mô phỏng phòng ban con người + chuyền tay full transcript $\rightarrow$ nổ chi phí token, vỡ SLA 6s và dễ kẹt vòng lặp ping-pong với Critic.
> - **Cú lừa ở D (Bẫy "Chia đều số lượng"):** Chia ngẫu nhiên 34 tool cho 4 subagent y hệt nhau mà **không phân theo miền nghiệp vụ** khiến mọi câu hỏi đều tốn gấp 4 lần chi phí gọi song song và không subagent nào có đủ bộ tool liên quan cùng một tác vụ!

### Practice Q2 — Context Drift & Parallel Write Race Condition
A logistics platform runs a Coordinator with 3 parallel subagents inspecting supplier shipments (Customs, Carrier APIs, Warehouse Inventory) and updating an order's `risk_status` and `eta` in PostgreSQL. Audits uncover two production bugs: (1) subagents occasionally recommend air-freight rerouting despite an explicit `"no-air-freight"` contract rule in the original request, and (2) parallel subagents intermittently overwrite each other's `risk_status` updates on the same order row.

Which fix structurally eliminates **both** failure modes?
- **A.** Pass an immutable structured constraint envelope (`contract_constraints: ["no-air-freight"]`) explicitly into every subagent brief, restrict all 3 parallel subagents to **read-only** analysis returning proposed JSON patches, and funnel all PostgreSQL writes through a single deterministic transactional code layer.
- **B.** Convert the parallel fan-out into a sequential handoff chain (`Customs → Carrier → Warehouse`) so only one subagent writes to PostgreSQL at a time, with each subagent writing a rich natural-language summary for the next agent.
- **C.** Give all 3 parallel subagents read/write access to a shared natural-language scratchpad where each posts `"Locking Order #123"` before calling the DB write tool, and emphasize the `"no-air-freight"` rule in the Coordinator's system prompt.
- **D.** Upgrade all 3 parallel subagents to the flagship reasoning model with `temperature = 0` so they retain contract constraints accurately and coordinate database status merges without overwriting prior updates.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Diệt tận gốc cả 2 lỗi: (1) chống **Context Drift** bằng gói ràng buộc có cấu trúc bất biến gửi thẳng tới mọi subagent; (2) chống **Write Race Condition** bằng cách khóa cả 3 subagent song song về **read-only** và tập trung mọi lệnh ghi DB vào **1 lớp code giao dịch (transactional) duy nhất**.
> - **Cú lừa ở B (Cực kỳ dễ mắc!):** Chuyển sang chuỗi tuần tự đúng là hết ghi đè đồng thời, **NHƯNG** việc các agent tóm tắt bằng văn xuôi nối tiếp nhau lại làm **Context Drift ("tam sao thất bản") nặng hơn** và nhân độ trễ lên gấp 3 lần!
> - **Cú lừa ở C:** Dùng scratchpad văn bản tự nhiên để "khóa" bản ghi **không có tính nguyên tử (atomic)** $\rightarrow$ race condition vẫn xảy ra! Hơn nữa nhấn mạnh ràng buộc chỉ ở Coordinator không ngăn được việc rớt thông tin xuống subagent.
> - **Cú lừa ở D:** Model mạnh hơn hay `temperature = 0` không bao giờ sửa được lỗi ghi đè đồng thời ở tầng cơ sở dữ liệu phân tán!

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
- Next: [[Lesson 1.5 - Decomposing Complex Problems]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
