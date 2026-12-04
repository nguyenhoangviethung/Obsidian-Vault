---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-4 Evaluation, Testing & Optimization]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-4
  - lesson-4-4
---

# Lesson 4.4: Diagnosing Claude System Failures
*Chẩn đoán & Phân rã Lỗi trong Hệ thống Claude*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Separate failures cleanly across **5 architectural layers**: Ingestion, Retrieval, Context/Prompt, Generation/Reasoning, and Tool/Orchestration. *(Phân tách chính xác 5 tầng lỗi thay vì đổ lỗi chung cho LLM)*
> 2. Follow a **trace-first root-cause triage workflow** before rewriting prompts or upgrading models. *(Thực hiện quy trình khoanh vùng lỗi từ trace trước khi sửa prompt hay nâng model)*
> 3. Perform **systematic Error Analysis (Axial Coding)** on failed traces to prioritize upstream Pareto bottlenecks. *(Phân tích cụm lỗi có hệ thống để xử lý nút thắt thượng nguồn trước)*
> 4. Recognize subtle **agent & tool-use failure modes** (overlapping tool schemas, silent error swallowing, runaway loops). *(Nhận diện các lỗi tinh vi của Agent và Tool Use)*

---

## 1. The 5-Layer Failure Taxonomy — 5 Tầng Lỗi trong Hệ thống Claude

Sai lầm tốn kém nhất của các đội ngũ AI là hễ thấy đầu ra sai là **sửa System Prompt** hoặc **đổi sang Claude Opus**. Thực tế, hệ thống Claude production gồm 5 tầng nối tiếp — **lỗi ở tầng thượng nguồn luôn khuếch đại thành lỗi ở tầng hạ nguồn**:

| Failure Layer (Tầng lỗi)         | Typical Symptoms (Triệu chứng điển hình)                                                    | Root Causes (Nguyên nhân gốc)                                                                                                        | Targeted Fix (Cách sửa đúng tầng)                                                                                                                                        |
| :------------------------------- | :------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Ingestion & Preprocessing** | Sai số bảng biểu, mất câu điều kiện ở chân trang, kiến thức cũ rích                         | OCR hỏng bảng PDF, cắt chunk đứt giữa bảng/mệnh đề, pipeline đồng bộ index bị trễ                                                    | Nâng cấp parser (layout/table-aware), chunking theo cấu trúc/heading, tự động re-index theo sự kiện                                                                      |
| **2. Retrieval (RAG)**           | Claude trả lời trôi chảy nhưng sai sự thật hoặc nói "không tìm thấy" dù tài liệu có tồn tại | Tài liệu đúng **không nằm trong top-k**; vector embedding yếu trên mã SKU, mã lỗi, tên riêng; câu hỏi ngắn/mơ hồ                     | **Hybrid Search (BM25 + Vector)**, Metadata Filtering, Query Rewriting/Expansion, **Cross-Encoder Reranker**                                                             |
| **3. Context & Prompt Assembly** | Tài liệu đúng CÓ trong context nhưng bị bỏ qua; hành vi tụt dốc sau lượt chat thứ 10        | **Lost in the Middle**, nhồi quá nhiều chunk rác, chỉ dẫn mâu thuẫn giữa các prompt module, tool dump JSON khổng lồ                  | Giảm nhiễu (`rerank` + giữ top-k tinh gọn), tái cấu trúc XML rõ ràng, **Compaction**, cắt gọn tool output                                                                |
| **4. Generation & Reasoning**    | Context sạch và có đủ đáp án, nhưng Claude vẫn suy luận sai, bỏ qua ràng buộc hoặc tự bịa   | Prompt mơ hồ cho ca biên, bài toán cần suy luận nhiều bước, vượt năng lực tầng model (VD: Haiku cho hợp đồng phức tạp)               | Làm rõ rubric/ràng buộc, thêm **Targeted Few-Shot**, bật **CoT / Extended Thinking**, hoặc route ca khó lên **Sonnet/Opus**                                              |
| **5. Tool Use & Orchestration**  | Gọi nhầm tool, truyền sai định dạng tham số, lặp vô hạn, bịa kết quả khi API lỗi            | Mô tả tool chồng chéo/mơ hồ, quá nhiều tool (> 20–30) nhồi một lúc, thiếu validate schema, API trả lỗi mơ hồ (`500` hoặc chuỗi rỗng) | Gộp/tách mô tả tool sắc nét, dùng **Tool Search / dynamic tool loading**, trả **structured error messages** có hướng dẫn phục hồi, đặt **`max_steps` / circuit breaker** |

---

## 2. Systematic Root-Cause Triage Workflow — Quy trình Khoanh vùng Nguyên nhân Gốc

```mermaid
flowchart TD
    FAIL["Observed Failure in Production / Eval<br/>(Inspect Full End-to-End Trace)"] --> Q1{"1. Did Retrieval return the<br/>accurate, intact source chunk?"}
    Q1 -->|"No (Corrupted / Stale Doc)"| FIX1["Fix Layer 1: Ingestion & Indexing<br/>(Table-Aware Parsing · Chunking · Freshness)"]
    Q1 -->|"No (Missing from Top-K)"| FIX2["Fix Layer 2: Retrieval Pipeline<br/>(Hybrid BM25+Vector · Metadata Filter · Reranker)"]
    Q1 -->|"Yes (Info Exists in Context)"| Q2{"2. Was an external Tool called<br/>incorrectly or returned bad data?"}
    Q2 -->|"Yes"| FIX5["Fix Layer 5: Tool Schema & Orchestration<br/>(Clarify Descriptions · Strict Validation · Actionable Errors)"]
    Q2 -->|"No"| Q3{"3. Was the context bloated,<br/>buried, or had conflicting rules?"}
    Q3 -->|"Yes"| FIX3["Fix Layer 3: Context Engineering<br/>(Prune Noise · Resolve Prompt Conflicts · Compaction)"]
    Q3 -->|"No (Clean Context, Wrong Logic)"| FIX4["Fix Layer 4: Generation & Reasoning<br/>(Tighten Instructions · Few-Shot · CoT / Model Upgrade)"]
```

> [!important] Golden Rule of RAG Debugging — Quy tắc Vàng Gỡ lỗi RAG
> **Luôn kiểm tra "Thông tin đúng có mặt trong `<context>` đưa vào Claude hay không?" đầu tiên!**
> - Nếu **KHÔNG CÓ** → đây là lỗi **Ingestion / Retrieval**. Chỉnh prompt hay nâng lên Opus đều vô ích 100%!
> - Nếu **CÓ SẴN** nhưng Claude nói sai hoặc lờ đi → mới là lỗi **Context Noise** hoặc **Generation/Reasoning**.

---

## 3. Error Analysis & Pareto Prioritization — Phân tích Lỗi theo Hệ thống (Axial Coding)

Khi tỷ lệ thất bại trên Golden Set là 22%, **đừng sửa lặt vặt từng câu một** (whack-a-mole). Áp dụng quy trình 4 bước:
1. **Collect Raw Traces:** Lấy ngẫu nhiên 50–100 ca thất bại kèm toàn bộ trace (query → retrieved chunks → full prompt → tool calls → response).
2. **Open Coding → Axial Coding (Gán nhãn & Gom nhóm):** Đọc tay từng trace, ghi chú nguyên nhân cụ thể, rồi gom thành **Error Taxonomy** (VD: *42% Retrieval miss on exact IDs*, *28% Ambiguous refund-tool selection*, *18% Context table truncation*, *12% Reasoning error on multi-region tax*).
3. **Prioritize by Frequency × Business Severity (Pareto 80/20):** Đánh vào cụm lỗi vừa chiếm tỷ trọng lớn vừa gây rủi ro cao nhất, ưu tiên sửa **tầng thượng nguồn trước** (vì sửa Ingestion/Retrieval có thể tự động chữa luôn nhiều triệu chứng ở tầng Generation).
4. **Regression Lock:** Sau mỗi bản vá, biến các trace lỗi điển hình thành bài test mới trong **Golden Dataset** và chạy lại toàn bộ harness để chắc chắn không làm hỏng nhóm khác.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 4.4

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Upgrade from Sonnet to Opus because RAG misses specific part numbers / SKU codes"** | Pure vector embeddings kém trên mã định danh chính xác; Opus cũng không thể thấy tài liệu không được truy xuất | Kiểm tra **Retrieval trace** trước → triển khai **Hybrid Search (BM25 + Vector)** & Reranker |
| **"Add 15 stronger 'NEVER hallucinate' warnings to the system prompt"** | Nếu tài liệu thiếu hoặc bị cắt ngang bảng, thêm lời răn đe chỉ làm tăng từ chối sai hoặc vẫn đoán mò | Chữa đúng gốc **Ingestion / Retrieval** + cung cấp đường thoát rõ ràng (*abstention policy*) |
| **"Create more granular tools (e.g., 45 separate endpoints) so the agent has exact functions"** | Quá nhiều tool có mô tả na ná nhau gây quá tải ngữ cảnh và **tăng mạnh tỷ lệ chọn nhầm tool** | Hợp nhất thành ít tool sắc nét hơn, tách rạch ròi mô tả `when to use / when NOT to use`, hoặc tải tool động |
| **"Return generic HTTP 500 or empty `{}` when a tool fails so the agent retries automatically"** | Không biết lý do lỗi (sai tham số vs. lỗi tạm thời), agent dễ lặp vô tận hoặc tự bịa câu trả lời | Phân biệt lỗi có thể retry (exponential backoff bằng code) vs. lỗi tham số (trả thông báo lỗi có cấu trúc hướng dẫn sửa) + đặt giới hạn bước |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Isolating Retrieval vs. Generation Failure in Technical Support RAG
An industrial equipment manufacturer operates a Claude Sonnet RAG assistant indexing 25,000 maintenance manuals. Field technicians report that while conceptual troubleshooting answers are strong, the assistant frequently gives wrong torque specifications or claims a component does not exist whenever technicians query **exact alphanumeric part codes** (such as `VLV-4092-B`). An inspection of 40 failed traces reveals that in **34 out of 40 cases**, the manual chunk containing `VLV-4092-B` was absent from the top-5 chunks passed to Claude.

Which intervention directly resolves the dominant root cause?
- **A.** Upgrade vector-only retrieval to Hybrid Search combining BM25, dense vectors, metadata filters, and a reranker, then verify Recall@5 on part-code queries before changing the prompt.
- **B.** Migrate the generation tier from Claude Sonnet to Claude Opus with Extended Thinking enabled so the model can infer missing torque specifications from adjacent valve families in the manuals.
- **C.** Rewrite the system prompt with 8 few-shot alphanumeric extraction examples and add a strict rule forbidding Claude from answering unless the exact SKU appears verbatim in context.
- **D.** Increase RAG chunk overlap from 10% to 50% and expand top_k from 5 to 40 chunks per query so every potentially relevant valve manual fits inside Claude's 200k context window.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Trace đã chứng minh rõ ràng **34/40 lỗi (85%) là lỗi tầng Retrieval** (tài liệu đúng thậm chí không nằm trong top-5 đưa vào Claude!). Dense vector embeddings vốn yếu trên mã định danh chữ-số chính xác như `VLV-4092-B`; chuyển sang **Hybrid Search (BM25 khớp từ khóa chính xác + Vector ngữ nghĩa) + Metadata Filter + Reranker** đánh trúng 100% nguyên nhân gốc, sau đó đo lại `Recall@5`.
> - **Cú lừa ở B:** Nâng lên Opus + Extended Thinking không bao giờ chữa được lỗi thiếu tài liệu, thậm chí khuyến khích model "suy đoán" thông số mô-men xoắn từ dòng van khác là cực kỳ nguy hiểm về an toàn kỹ thuật!
> - **Cú lừa ở C:** Sửa system prompt khi tài liệu đúng *chưa hề có trong context* chỉ khiến hệ thống từ chối trả lời 85% truy vấn thay vì giải quyết nhu cầu của kỹ thuật viên.
> - **Cú lừa ở D:** Nhồi 40 chunk chồng chéo 50% vừa chưa sửa được gốc tìm kiếm mã chính xác (vẫn dùng vector thuần!), vừa làm phình chi phí token, chậm TTFT và gây **Lost in the Middle**.

### Practice Q2 — Diagnosing Multi-Step Agent Tool Failures (Choose TWO)
A Claude-powered IT helpdesk agent has access to 38 MCP tools across Active Directory, Jira, Okta, and ServiceNow. Over the past month, task completion dropped from 84% to 69%, and average cost per ticket spiked by 40%. Axial coding of 80 failed traces uncovers two main failure clusters:
1. The agent frequently invokes `reset_user_session` instead of `unlock_locked_account` because both tool descriptions say *"Use for user login issues."*
2. When the Jira API rejects a malformed date format with an empty HTTP `400` body, the agent retries the identical malformed call up to 12 times until hitting a timeout.

Which **TWO** architectural fixes best resolve these root causes? *(Choose TWO)*
- **A.** Increase the agent's context window budget and switch all tool-selection turns from Claude Sonnet to Claude Opus so the model can disambiguate 38 tools without altering existing MCP schemas.
- **B.** Consolidate overlapping MCP tools, define clear usage boundaries and strict date JSON Schemas in descriptions, and dynamically expose only intent-relevant tool subsets.
- **C.** Remove the max_steps ceiling and configure automatic infinite exponential backoff inside the MCP client so rejected Jira calls keep retrying until transient errors clear without aborting tickets.
- **D.** Return structured tool errors naming invalid parameters and expected YYYY-MM-DD formats while enforcing deterministic step caps and repeated-call circuit breakers in orchestration.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B, D**
> - **Tại sao B đúng:** Chữa trực tiếp cụm lỗi #1: giảm nhiễu từ 38 tool chồng chéo bằng cách **hợp nhất tool, viết lại mô tả với ranh giới dùng / không dùng rõ ràng, khóa chặt JSON Schema cho tham số ngày tháng**, và chỉ nạp nhóm tool phù hợp theo ý định.
> - **Tại sao D đúng:** Chữa trực tiếp cụm lỗi #2 (cũng là thủ phạm làm đội chi phí +40%!): thay vì trả HTTP `400` rỗng khiến agent mù mờ gọi lặp 12 lần y hệt nhau, lớp tool wrapper trả về **lỗi có cấu trúc chỉ rõ tham số sai & định dạng đúng (`YYYY-MM-DD`)**, đồng thời lớp điều phối áp **step cap / circuit breaker** chặn vòng lặp vô ích.
> - **Cú lừa ở A:** Đổ tiền nâng lên Opus trong khi mô tả 2 tool vẫn ghi giống hệt nhau (*"Use for user login issues"*) không giải quyết được sự mơ hồ của schema, và càng làm tăng chi phí trên mỗi vòng lặp!
> - **Cú lừa ở C:** Lỗi HTTP `400` do sai định dạng ngày tháng là **lỗi client/tham số (non-retryable)**, không phải lỗi mạng tạm thời — gỡ bỏ `max_steps` và retry vô hạn sẽ biến nó thành vòng lặp đốt tiền vĩnh viễn!

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Previous: [[Lesson 4.3 - A-B Tests and Iteration]]
- Next: [[Lesson 4.5 - Token, Latency and Cost vs Performance]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
