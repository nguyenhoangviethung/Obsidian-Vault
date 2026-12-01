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
  - lesson-3-8
---

# Lesson 3.8: Progressive vs Full Context Loading
*Nạp Ngữ cảnh Tuần tự (Progressive Loading) vs. Nạp Toàn bộ (Full Context Loading)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Contrast **Full Context Loading (Eager)**, **Progressive Context Loading (Lazy / Progressive Disclosure)**, and **Hybrid Loading**. *(Phân biệt rõ 3 chiến lược nạp ngữ cảnh, công cụ và tài liệu cho Claude)*
> 2. Identify when **Full Context Loading + Prompt Caching** beats RAG/Progressive loading (compact stable corpus, global cross-document synthesis, high cache reuse). *(Nhận ra đúng lúc nạp toàn bộ + Prompt Caching tối ưu hơn)*
> 3. Apply **Progressive Context Loading** (Deferred Tool Loading / Tool Search, Skills, On-Demand MCP Resources) to solve **tool bloat, conflicting SOPs, and attention degradation**. *(Áp dụng nạp dần để xử lý phình schema công cụ, xung đột hướng dẫn và suy giảm chú ý)*
> 4. Mitigate progressive loading's key risks: **extra round-trip latency** and **discovery failure** from vague metadata/index descriptions. *(Khắc phục 2 rủi ro chính của nạp tuần tự: tăng số lượt gọi và lỗi không tìm thấy do metadata sơ sài)*

---

## 1. Full vs. Progressive vs. Hybrid Context Loading — Ma trận So sánh

Không chỉ tài liệu RAG mới chiếm context — **định nghĩa JSON của 100 tool MCP + 40 SOP phòng ban có thể ngốn ngay 40,000–80,000 input tokens trước khi người dùng kịp gõ 1 chữ!** Chọn sai chiến lược nạp ngữ cảnh dẫn trực tiếp đến **chọn nhầm công cụ, Lost in the Middle, chậm TTFT và hóa đơn token khổng lồ**.

| Dimension (Tiêu chí) | Full Context Loading *(Nạp toàn bộ ngay đầu)* | Progressive Context Loading *(Nạp dần theo nhu cầu)* | Hybrid Loading *(Ghim lõi + Nạp dần phần mở rộng)* |
| :--- | :--- | :--- | :--- |
| **How It Works** | Đưa trọn bộ tài liệu, SOP hoặc toàn bộ tool schema vào prompt ngay lượt đầu | Chỉ nạp **mục lục / tên + mô tả ngắn 1 dòng (lightweight manifest)** → Agent gọi `search_tools` / `load_skill` / `read_resource` để tải chi tiết đúng phần cần | Ghim cố định (và **Prompt Cache**) **core invariants + 5–10 tool phổ biến nhất**; phần chuyên biệt (Skills, tool hiếm, tài liệu lớn) tải theo nhu cầu |
| **Best-Fit Workload** | Bộ tài liệu gọn (`< ~50k–100k` tokens), ít thay đổi, **cần đối chiếu toàn cục** (*"tìm mâu thuẫn giữa 8 phụ lục hợp đồng"*), nhiều request hỏi lặp lại cùng bộ tài liệu (ăn **Prompt Caching**!) | **50–300+ MCP tools**, hàng chục SOP/Skills phòng ban, kho mã nguồn/tài liệu lớn, tác vụ đa miền mà mỗi request chỉ dùng **5–10%** kho tài nguyên | **90% hệ thống Enterprise Agent thực tế:** Cần tốc độ nhanh cho 80% ca phổ thông + vẫn mở rộng được hàng trăm tool/SOP hiếm mà không phình context |
| **Latency Profile** | **Ít lượt gọi (1 turn)**; TTFT nhanh nếu **Cache Hit**, nhưng chậm nếu Cache Miss | **Thêm 1–2 lượt gọi (round trips)** cho bước khám phá & nạp → cần tính vào P95 SLA! | Ca phổ thông chạy **1 lượt cực nhanh** (nhờ lõi ghim sẵn); ca chuyên sâu mới tốn thêm 1 bước nạp |
| **Accuracy / Attention Risk** | **Cao khi nhiều nhiễu:** > 30–50 tool hoặc nhiều SOP mâu thuẫn làm model chọn nhầm tool & bị *Lost in the Middle* | **Discovery Failure:** Nếu mô tả ngắn (manifest/index) quá mơ hồ, agent **không biết tồn tại** skill/tool cần nạp → bỏ sót! | Cân bằng tốt nhất nếu phân định rõ nhóm lõi vs. nhóm mở rộng và viết metadata rõ ràng |

---

## 2. How Progressive Disclosure Works in Production — Cơ chế Nạp Tuần tự 3 Tầng

```mermaid
flowchart TD
    REQ["User Request"] --> Q{"Compact, stable corpus (< ~80k tokens)<br/>needing global cross-doc synthesis<br/>with high cache reuse?"}
    Q -->|"Yes"| FULL["Full Context Loading + Prompt Caching<br/>Single-pass global attention · Zero discovery misses"]
    Q -->|"No (Large tool/SOP/doc library)"| L1["Tier 1 — Always-Loaded Core (Prompt Cached)<br/>• Global safety & role invariants<br/>• Top 5–10 universal tools<br/>• Compact Manifest (names + crisp 1-line triggers)"]
    L1 --> DEC{"Request needs specialized<br/>tool, SOP, or doc slice?"}
    DEC -->|"No (Common 80% path)"| EXEC["Execute Immediately<br/>(Fast 1-turn path)"]
    DEC -->|"Yes (Specialized 20% path)"| L2["Tier 2 — On-Demand Fetch (Tool Search / Load Skill)<br/>Load ONLY relevant full JSON schemas & SOP instructions"]
    L2 --> L3["Tier 3 — Targeted Artifact Read<br/>Fetch exact file slices / MCP resources (pruned)"]
    L3 --> EXEC
```

### 3 Kỹ thuật Cốt lõi Khi Triển khai Progressive Loading
1. **Deferred Tool Loading / Tool Search:** Khi agent kết nối tới 8 MCP server với tổng cộng 150 tool, chỉ ghim 3–5 tool lõi + 1 meta-tool `tool_search(query)` (hoặc danh mục rút gọn). Khi cần thao tác Salesforce hay Jira, agent tìm và nạp đúng 3–4 schema liên quan → **giảm 80%+ token định nghĩa công cụ và tăng vọt độ chính xác chọn tool!**
2. **Skills with Progressive Disclosure (Nối với Bài 2.5):**
   - **Tầng 1 (Startup):** Chỉ nạp `name` + `description` sắc nét (~30–50 tokens/skill).
   - **Tầng 2 (Triggered):** Nạp `SKILL.md` đầy đủ khi yêu cầu khớp mô tả.
   - **Tầng 3 (Deep Reference):** Chỉ đọc file phụ lục/script trong `references/` khi gặp ca biên tương ứng.
3. **High-Signal Manifest Design (Chống Discovery Failure):**
   - Nguyên nhân số 1 khiến Progressive Loading thất bại là **mô tả tầng 1 quá chung chung** (VD: `finance_tool: handles finance stuff`). Mô tả manifest phải ghi rõ **khi nào dùng (trigger conditions), thực thể xử lý, và từ khóa nhận diện** — đồng thời kiểm thử tỷ lệ *discovery recall* trên Golden Dataset!

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.8

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Load all 140 MCP tool schemas upfront so Claude never wastes a round trip searching for tools"** | 140 schema ngốn ~40k–70k tokens mỗi lượt, phá vỡ khả năng phân biệt các tool gần tên nhau → **tỷ lệ gọi sai tool tăng vọt** | Dùng **Hybrid + Deferred Tool Loading (Tool Search)**: ghim 5–10 tool lõi, tải động các tool chuyên biệt khi cần |
| **"Always use Progressive Loading even for a 35k-token merger contract when checking cross-clause contradictions"** | Đọc từng mảnh rời rạc (lazy fetch) rất dễ **bỏ sót mâu thuẫn chéo** giữa Điều 4 và Phụ lục G! Bộ hợp đồng 35k tokens vừa gọn trong context và ăn Prompt Caching rất tốt | Dùng **Full Context Loading + Prompt Caching** khi tập tài liệu gọn, ổn định và cần **đối chiếu toàn cục (global synthesis)** |
| **"Move 60 department SOPs to Progressive Loading with 3-word titles to save maximum tokens"** | Tiêu đề 3 chữ quá mơ hồ → gây **Discovery Failure** (agent không nhận ra cần nạp SOP nào và tự bịa câu trả lời!) | Viết **manifest metadata giàu tín hiệu (trigger conditions + scope)** và đo kiểm **discovery recall** trên Golden Dataset |
| **"Reload all fetched skills permanently into conversation history forever"** | Sau 10 lượt đa chủ đề, toàn bộ skill/tài liệu cũ tích tụ lại biến thành Full Context rác → quay về lỗi *Lost in the Middle* | **Scope/evict** ngữ cảnh chuyên biệt theo từng tác vụ con (hoặc dùng subagent/compaction) để giữ cửa sổ luôn sạch |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Scaling an Enterprise Assistant from 12 Tools to 160 MCP Tools
An internal workplace assistant originally had 12 MCP tools and 3 playbooks, achieving 94% tool-selection accuracy. Over six months, teams onboarded 14 more MCP servers, expanding the assistant to **160 tool definitions and 45 department playbooks (~68,000 tokens loaded into every request)**. Accuracy has dropped to 71% (Claude frequently invokes wrong similarly named tools or applies conflicting HR/IT rules), TTFT doubled, and token spend tripled—even though 80% of daily user requests only need 6 core search/ticket tools.

Which architecture best restores tool-selection accuracy, speed, and cost efficiency?
- **A.** Keep all 160 tool schemas and 45 playbooks loaded upfront to avoid extra round-trip latency, enable Prompt Caching on the 68,000-token prefix, and upgrade from Claude Sonnet to Claude Opus so the model handles the larger schema set cleanly.
- **B.** Adopt a Hybrid Progressive Context Loading architecture: keep only core invariants, the 6 high-frequency universal tools, and a crisp, trigger-rich catalog/index pinned (and Prompt Cached) upfront; load specialized MCP tool schemas and department playbooks on demand (via Tool Search / Progressive Disclosure Skills) when matched, and validate discovery recall on the Golden Dataset.
- **C.** Remove all pinned tools from the initial context—including the 6 core search/ticket tools—and force every single user request through a 3-step sequential metadata-discovery pipeline before calling any tool so input token count starts near zero.
- **D.** Split the 160 tools and 45 playbooks randomly across 8 fixed buckets of 20 tools each and run 8 parallel Claude Haiku calls on every user request, merging whichever bucket returns a valid tool call.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Áp dụng đúng chuẩn **Hybrid Progressive Context Loading**: (1) ghim + Prompt Cache **6 tool lõi (phục vụ 80% lưu lượng ngay trong 1 lượt không tốn thêm round trip!)**, (2) chuyển 154 tool chuyên biệt và 45 SOP sang **nạp tuần tự theo nhu cầu (Tool Search / Skills)** giúp xóa sạch xung đột hướng dẫn & nhầm lẫn tên tool, (3) viết mô tả manifest giàu tín hiệu + đo **discovery recall** trên Golden Dataset để chống bỏ sót!
> - **Cú lừa ở A (Bẫy "Prompt Caching chữa bách bệnh"):** Prompt Caching chỉ giảm giá tiền và TTFT của 68,000 tokens, **KHÔNG giải quyết vấn đề suy giảm chú ý (attention degradation) và xung đột giữa 160 schema & 45 SOP** — ngay cả Opus vẫn chọn nhầm tool khi bị ngập trong 160 định nghĩa gần giống nhau!
> - **Cú lừa ở C:** Bỏ luôn cả 6 tool lõi (chiếm 80% lưu lượng hàng ngày) để ép mọi request đi qua chuỗi khám phá 3 bước nối tiếp sẽ làm **độ trễ P95 của 80% người dùng tăng vọt một cách vô ích**!
> - **Cú lừa ở D:** Chia ngẫu nhiên 8 nhóm chạy song song 8 lần Haiku vừa nhân 8 chi phí/rate-limit, vừa vẫn không giải quyết xung đột SOP hay tác vụ cần phối hợp 2 tool nằm ở 2 nhóm khác nhau.

### Practice Q2 — Choosing Full Context Loading Over Progressive Retrieval for Legal Cross-Checks
A corporate M&A legal team reviews a single target company's acquisition package consisting of **9 tightly interdependent documents totaling 42,000 tokens** (Main Purchase Agreement + 8 Disclosure Schedules). Over 48 hours, 15 attorneys run roughly 600 analytical queries against this exact frozen package—many requiring **cross-document contradiction detection** (e.g., *"Find every representation in Section 4 that is implicitly contradicted or carved out by any footnote in Schedules B, D, or G"*).

Which context loading strategy is optimal for this scenario?
- **A.** Chunk the 9 documents into 300-token segments in a vector database and retrieve only the `top-8` chunks per query using Hybrid Search so every attorney query stays under 3,000 input tokens and minimizes cost.
- **B.** Use Progressive Context Loading where Claude sees only a 1-page table of contents initially and iteratively calls `read_section(doc, page)` one page at a time until it believes it has located every contradiction across all 9 documents.
- **C.** Use Full Context Loading with Prompt Caching: place the entire 42,000-token frozen acquisition package in the static cached prefix before each attorney's dynamic question so Claude performs global cross-document synthesis in a single pass while achieving ~90% input token cost reduction and low TTFT across the 600 queries.
- **D.** Pre-summarize each of the 9 documents into a 500-token executive abstract (4,500 tokens total) and load only the 9 abstracts upfront so the model can spot footnote carve-outs without hitting Lost-in-the-Middle degradation.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Hội đủ cả **4 điều kiện vàng** của **Full Context Loading + Prompt Caching**: (1) dung lượng gọn (**42k tokens**, còn rất nhiều dư địa trong cửa sổ 200k của Claude), (2) tài liệu **đóng băng/ổn định (frozen)**, (3) nhu cầu **đối chiếu mâu thuẫn toàn cục xuyên 9 tài liệu & chú thích (footnotes)** mà chunking/lazy loading cực dễ bỏ sót, (4) tần suất hỏi lặp lại cao (**600 queries / 48h** trên cùng 1 bộ tài liệu → tỷ lệ Prompt Cache hit cực cao, vừa rẻ vừa nhanh TTFT!).
> - **Cú lừa ở A:** Lấy `top-8` đoạn 300 tokens chắc chắn **bỏ sót các chú thích (footnotes) ngoại lệ ẩn** nằm rải rác ở Schedules B, D, G (những đoạn không hề lặp lại từ khóa của Section 4!).
> - **Cú lừa ở B:** Progressive loading từng trang cho bài toán **kiểm tra mâu thuẫn toàn diện trên 42k tokens** vừa tốn hàng chục lượt gọi (chậm & đắt hơn nhiều so với 1 lần cache), vừa có nguy cơ **discovery failure** bỏ qua đúng trang chứa ngoại lệ pháp lý!
> - **Cú lừa ở D:** Tóm tắt 42,000 tokens thành 4,500 tokens chắc chắn sẽ **làm bay hơi các footnote/carve-out chi tiết** — chính là thứ luật sư M&A cần phát hiện!

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
