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
  - lesson-2-4
---

# Lesson 2.4: Context Windows and Token Management
*Cửa sổ Ngữ cảnh & Quản lý Ngân sách Token*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Treat the context window as a **finite attention budget**, preventing **Context Degradation ("Lost in the Middle")**. *(Coi context window là ngân sách chú ý hữu hạn, chống suy giảm chất lượng)*
> 2. Decide cleanly between **Full-Document Context (+ Prompt Caching)** vs. **RAG**. *(Chọn đúng giữa nạp toàn bộ tài liệu + Caching vs. dùng RAG)*
> 3. Manage multi-turn and agentic token growth via **Compaction (Rolling Summarization)**, **Tool Output Pruning**, and **Externalized State**. *(Kiểm soát phình token trong hội thoại dài/agent)*
> 4. Profile token economics accurately (Input vs. Cached Input vs. **Expensive Output Tokens**). *(Phân tích đúng cơ cấu chi phí token trước khi tối ưu)*

---

## 1. Core Mindset: Big Context ≠ Infinite Attention — Ngữ cảnh Lớn KHÔNG Có Nghĩa Là Chú ý Vô hạn

Dù Claude hỗ trợ cửa sổ ngữ cảnh rất lớn (200k+ token), nhồi nhét toàn bộ dữ liệu không chọn lọc gây ra **3 hậu quả trực tiếp trên production**:
1. **Context Degradation ("Lost in the Middle"):** Thông tin quan trọng nằm kẹt giữa hàng chục nghìn token nhiễu (log tool cũ, tài liệu thừa) dễ bị model bỏ sót hoặc suy luận lệch.
2. **Latency Inflation:** Token đầu vào càng lớn $\rightarrow$ **TTFT (Time-to-First-Token)** càng tăng.
3. **Compounding Token Cost:** Trong hội thoại nhiều lượt hoặc vòng lặp Agent, mỗi lượt mới đều **gửi lại toàn bộ lịch sử trước đó** $\rightarrow$ chi phí tăng theo **cấp số cộng ($O(N^2)$)** nếu không có chiến lược nén/caching!

> [!important] Token Economics Fact — Thực tế Kinh tế Token
> **Output tokens** thường **đắt hơn khoảng 5 lần** so với input tokens và **chậm hơn nhiều** (vì phải sinh tuần tự từng token một). Vì vậy, kiểm soát độ dài đầu ra (`max_tokens`, định dạng JSON gọn, tránh sinh văn dài thừa thãi) cắt giảm cả **chi phí lẫn độ trễ** rất mạnh!

---

## 2. Full Context (+ Prompt Caching) vs. RAG — Chọn Nạp Trọn Tài liệu hay RAG?

```mermaid
flowchart TD
    Q1{"Does total corpus fit comfortably in context<br/>(e.g., < 50k–100k tokens)?"} -->|No: Millions of docs / GBs of data| RAG["Use RAG (Hybrid Search + Reranking)"]
    Q1 -->|Yes| Q2{"Does data change every minute OR require<br/>per-user ACL/RBAC filtering across mixed owners?"}
    Q2 -->|Yes| RAG
    Q2 -->|No: Static / shared handbook queried repeatedly| Q3{"Do queries need holistic cross-document reasoning<br/>(e.g., compare Section 2 vs. Appendix F)?"}
    Q3 -->|Yes| FULL["Full-Document Context + Prompt Caching<br/>(Zero chunking loss · Low cached cost)"]
    Q3 -->|No: Point lookups with tight TTFT SLA| HYBRID["RAG (top-K chunks) OR Cached Full Context<br/>(Benchmark cost & latency on Golden Set)"]
```

---

## 3. Managing Multi-Turn & Agentic Context Growth — 4 Chiến lược Chống Tràn Ngữ cảnh

| Strategy (EN) | How It Works (Cơ chế) | Pros (Ưu điểm) | Risks / Watch Out (Rủi ro) |
| :--- | :--- | :--- | :--- |
| **1. Sliding Window (Truncation)** *(Cửa sổ trượt)* | Chỉ giữ `N` lượt gần nhất, cắt bỏ các lượt cũ | Cực đơn giản, tốn ít token | **Quên sạch ràng buộc quan trọng** user đã nói từ lượt 1! |
| **2. Context Compaction (Rolling Summarization)** *(Nén lịch sử có cấu trúc)* | Khi lịch sử vượt ngưỡng (VD: 60% budget), tóm tắt các lượt cũ thành **bản trạng thái có cấu trúc** (giữ nguyên ràng buộc cứng, quyết định đã chốt) + giữ nguyên `K` lượt gần nhất | Giữ bối cảnh dài hạn sạch sẽ, tiết kiệm mạnh token | Tóm tắt văn xuôi cẩu thả có thể làm rớt chi tiết (phải dùng schema cấu trúc cho phần tóm tắt!) |
| **3. Tool Output Pruning** *(Cắt gọn kết quả Tool)* | Lọc/cắt bỏ các trường rác từ API/DB response (VD: API trả về 200 trường JSON, chỉ giữ 8 trường cần thiết) **trước khi** đưa vào lịch sử chat | Giảm 70–90% rác context trong Agentic workflows ngay lập tức | Đừng xóa nhầm ID trích dẫn nguồn cần cho bước đối chiếu sau |
| **4. Externalized State / Scratchpad** *(Lưu trạng thái ngoài)* | Lưu bảng dữ liệu lớn, file code, báo cáo trung gian vào DB/S3/filesystem; chỉ giữ **ID/đường dẫn + tóm tắt 2 dòng** trong context | Nguyên vẹn 100% dữ liệu lớn, không phải trả tiền đọc lại mỗi lượt | Cần tool đọc lại theo ID khi thực sự cần tra chi tiết |

### Context Positioning Best Practice — Vị trí Đặt Dữ liệu trong Prompt
- Đặt **tài liệu tham khảo lớn / quy định tĩnh** ở **phần trên cùng** (trước câu hỏi động) $\rightarrow$ vừa tối ưu chất lượng đọc hiểu của Claude trên ngữ cảnh dài, vừa giúp ăn trọn **Prompt Caching**!
- Đặt **câu hỏi cụ thể & yêu cầu định dạng đầu ra** rõ ràng ở **cuối cùng** (ngay trước khi Claude sinh câu trả lời).

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Long Multi-Turn Agent Context Degradation
An autonomous IT troubleshooting agent runs 15–20 tool calls per incident (querying logs, Kubernetes pods, and metrics APIs). Each raw API call returns 4,000–8,000 tokens of verbose JSON metadata. By turn 12, incident resolution accuracy drops sharply, input token bills explode quadratically, and the agent frequently forgets the operator's initial constraint (*"Do NOT restart production database pods"*).

Which architectural redesign best fixes accuracy, cost, and safety simultaneously?
- **A.** Switch to a larger context-window model variant and implement a simple **Sliding Window** keeping only the last 5 turns so token costs remain flat and the context never fills up.
- **B.** Add a deterministic **Tool Output Pruning** middleware that strips noisy metadata fields before returning compact summaries to the model, use **Structured Context Compaction** to compress older investigation turns while preserving an immutable `hard_constraints` header, AND enforce the *"no DB pod restart"* rule as a hard code/permission block on the Kubernetes tool.
- **C.** Enable **Prompt Caching** across the growing 120,000-token raw JSON trajectory so input costs drop by 90% without altering any tool outputs or message history.
- **D.** Increase `max_tokens` on every turn and append a reminder *"Remember all constraints from turn 1"* to every user message while keeping raw API logs intact for full fidelity.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Đánh trúng cả **3 nguyên nhân gốc**: (1) **Tool Output Pruning** loại rác 4k–8k token ngay ở tầng middleware trước khi vào context; (2) **Structured Context Compaction** nén lịch sử giữ nguyên gói ràng buộc bất biến; (3) **Hard code/RBAC block** trên tool Kubernetes (không bao giờ để an toàn pod DB phụ thuộc vào trí nhớ context!).
> - **Cú lừa ở A:** *Sliding Window* giữ 5 lượt cuối sẽ **xóa luôn ràng buộc lượt 1** (*"Do NOT restart DB pods"*), gây thảm họa production!
> - **Cú lừa ở C (Bẫy cực hiểm!):** *Prompt Caching* đúng là giúp giảm mạnh hóa đơn tiền input, nhưng **KHÔNG chữa được lỗi Context Degradation** (model vẫn đang ngộp trong 120,000 token JSON rác nên độ chính xác vẫn tụt ở lượt 12, và rủi ro restart DB vẫn còn nguyên)!
> - **Cú lừa ở D:** Tăng `max_tokens` không liên quan gì đến input context bloat, còn giữ nguyên JSON thô vẫn làm loãng chú ý.

### Practice Q2 — Full-Document Context vs. RAG Decision
A corporate legal team queries a **single 35-page M&A master agreement (~28,000 tokens)** roughly 400 times per week during a 6-week deal negotiation. Questions require cross-referencing definitions in Section 1 against indemnity exceptions in Section 14 and schedules in Appendix C. The agreement is updated only once per week, and all 12 deal lawyers share identical access permissions.

Which context strategy is most accurate and cost-effective?
- **A.** Build a full hybrid RAG pipeline splitting the 35-page PDF into 300-token chunks with vector embeddings and BM25, retrieving the top 5 chunks per query to minimize input tokens.
- **B.** Pass the **entire 28,000-token agreement in the static prefix with Prompt Caching enabled** (re-invalidating naturally on the weekly revision), avoiding chunking-boundary loss while enabling holistic cross-section legal reasoning at low cached input cost.
- **C.** Fine-tune a custom Claude model every week on the latest 35-page agreement so lawyers can ask zero-context questions with minimal latency.
- **D.** Pre-summarize the 35-page agreement into a 1,500-token executive abstract and answer all lawyer questions strictly from that summary to cut token spend by 95%.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Hội tụ đủ mọi điều kiện vàng của **Full-Document Context + Prompt Caching**: (1) dung lượng nhỏ (~28k token, nằm gọn trong context); (2) **cần đối chiếu chéo nhiều chương** (Mục 1 ↔ Mục 14 ↔ Phụ lục C — nếu cắt chunk RAG rất dễ rớt mất 1 vế); (3) dữ liệu tĩnh (tuần sửa 1 lần), được hỏi lặp lại 400 lần/tuần và **cùng quyền truy cập**!
> - **Cú lừa ở A (Bẫy "Cái gì cũng RAG"):** Cắt 35 trang thành các mảnh 300 token và chỉ lấy `top_k = 5` (1,500 token) gần như chắc chắn **đánh mất mối liên hệ chéo** giữa định nghĩa ở Mục 1 và ngoại lệ ở Phụ lục C!
> - **Cú lừa ở C:** Fine-tuning hàng tuần đắt, chậm và vẫn dễ ảo giác điều khoản cụ thể.
> - **Cú lừa ở D:** Tóm tắt 35 trang hợp đồng M&A xuống 1,500 token làm mất hết chi tiết ngoại lệ pháp lý — cực kỳ nguy hiểm cho luật sư!

---

## 5. Related Links
- Parent Domain: [[Domain-2 Models, Prompting & Context Engineering]]
- Previous: [[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought]]
- Next: [[Lesson 2.5 - Reuse with Caching, Modules and Skills]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
