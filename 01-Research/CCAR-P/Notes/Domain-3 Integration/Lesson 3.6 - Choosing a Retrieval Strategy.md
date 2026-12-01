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
  - lesson-3-6
---

# Lesson 3.6: Choosing a Retrieval Strategy
*Chọn Đúng Chiến lược Truy xuất (Retrieval Strategy) theo Bản chất Bài toán*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Compare **Lexical (BM25), Dense Vector, Hybrid (RRF), Reranking, Structured SQL/API Lookup, GraphRAG, and Agentic Retrieval**. *(So sánh 7 chiến lược truy xuất cốt lõi và biết chính xác ưu/nhược điểm từng loại)*
> 2. Spot when **Vector Search is the WRONG tool** (exact counts/sums, live transactional data, strict SKU/error-code lookups, multi-hop relationship graphs). *(Nhận ra ngay khi nào Vector Search là công cụ SAI)*
> 3. Use **Two-Stage Retrieval (Hybrid Recall → Cross-Encoder Rerank)** and **Query Transformation** (Rewriting, Decomposition, HyDE) to boost recall and precision. *(Áp dụng truy xuất 2 giai đoạn và biến đổi truy vấn đúng lúc)*
> 4. Route heterogeneous enterprise queries across multiple retrieval backends cleanly. *(Thiết kế bộ định tuyến truy xuất đa nguồn cho doanh nghiệp)*

---

## 1. The Retrieval Strategy Matrix — Ma trận 7 Chiến lược Truy xuất

| Strategy (Chiến lược) | Core Mechanism (Cơ chế) | Shines At (Mạnh nhất ở đâu?) | Fails At (Yếu / Hỏng ở đâu?) |
| :--- | :--- | :--- | :--- |
| **1. Lexical / Sparse (BM25)** | Khớp tần suất từ khóa chính xác (TF-IDF/BM25) | **Mã lỗi (`ERR-4092`), SKU, số hợp đồng, điều luật, tên riêng hiếm, từ viết tắt nội bộ** | Từ đồng nghĩa, diễn đạt khác ý (*"lương tháng 13"* vs. *"thưởng cuối năm"*), đa ngôn ngữ |
| **2. Dense Vector (Semantic)** | So khoảng cách vector ngữ nghĩa (cosine/dot) | Câu hỏi khái niệm, đồng nghĩa, diễn giải tự nhiên (*"làm sao hủy gói khi đi công tác?"*) | **Mã định danh/con số chính xác**, từ khóa chuyên ngành mới chưa có trong tập huấn luyện embedding |
| **3. Hybrid Search (BM25 + Dense + RRF)** | Chạy song song BM25 + Dense rồi gộp xếp hạng bằng **Reciprocal Rank Fusion (RRF)** | **Mặc định chuẩn (Default Baseline)** cho hầu hết hệ thống RAG doanh nghiệp có cả ngữ nghĩa lẫn mã/thuật ngữ | Tốn thêm chút hạ tầng quản lý 2 chỉ mục; đôi khi top-5 vẫn lẫn nhiễu nếu chưa rerank |
| **4. Two-Stage Reranking (Bi-Encoder → Cross-Encoder)** | Lấy rộng top-30/50 bằng Hybrid (nhanh) → **Cross-Encoder / Reranker** chấm điểm sâu từng cặp `(query, chunk)` để lấy top-5/8 | Đẩy mạnh **Precision@5**, lọc nhiễu cực tốt trước khi nhét vào context Claude | Cộng thêm ~100–400ms latency (cần kiểm tra ngân sách P95 SLA!) |
| **5. Structured SQL / Deterministic API / Metadata Filter** | Truy vấn có cấu trúc trên RDBMS, warehouse hoặc API giao dịch | **Đếm (`COUNT`), tính tổng (`SUM/AVG`), xếp hạng top-N số liệu, lọc ngày/trạng thái cứng, tồn kho/giá thời gian thực** | Văn bản phi cấu trúc, giải thích chính sách mở |
| **6. Knowledge Graph / GraphRAG** | Duyệt nút & cạnh quan hệ đa bước (entity-relation traversal) | **Câu hỏi đa bước (multi-hop)** và tổng hợp toàn cục theo quan hệ (*"Những nhà cung cấp nào cách thực thể bị trừng phạt X ≤ 2 bước sở hữu?"*) | Chi phí xây & bảo trì đồ thị tri thức cao; quá thừa cho hỏi-đáp FAQ đơn giản |
| **7. Agentic Retrieval** *(Iterative Search/Grep/Read)* | Agent tự viết truy vấn, đọc kết quả, phát hiện thiếu rồi tìm tiếp nhiều bước | Điều tra mở (codebase debugging, đối chiếu nhiều văn bản phức tạp mà 1 lượt top-k không bao giờ đủ) | **Độ trễ cao hơn & tốn nhiều vòng LLM** — chỉ dùng khi truy xuất 1 bước tĩnh không giải nổi |

---

## 2. Retrieval Strategy Decision Tree — Sơ đồ Chọn Chiến lược Truy xuất

```mermaid
flowchart TD
    Q["Incoming Query"] --> T1{"Needs exact math/aggregation<br/>(COUNT, SUM, live inventory/status)?"}
    T1 -->|"Yes"| SQL["Structured SQL / Parameterized API Tool<br/>(NEVER Vector Search!)"]
    T1 -->|"No"| T2{"Needs multi-hop entity<br/>relationship traversal?"}
    T2 -->|"Yes"| GRAPH["Graph DB / GraphRAG<br/>(+ Optional Hybrid text grounding)"]
    T2 -->|"No"| T3{"Conversational, ambiguous, or<br/>multi-part question?"}
    T3 -->|"Yes"| QT["Query Transformation<br/>• Coreference Rewrite (chat history)<br/>• Sub-query Decomposition"]
    T3 -->|"No"| HYB["Hybrid Search (BM25 + Dense + RRF)<br/>with Pre-Retrieval ACL & Metadata Filters"]
    QT --> HYB
    HYB --> T4{"High precision needed &<br/>latency budget allows +150–300ms?"}
    T4 -->|"Yes"| RR["Stage 2: Cross-Encoder Rerank<br/>Top-40 → Top-5/8"]
    T4 -->|"No"| GEN["Assemble Grounded Context → Claude"]
    RR --> T5{"Open-ended / exploratory task<br/>requiring iterative evidence gathering?"}
    T5 -->|"Yes"| AGT["Agentic Retrieval Loop<br/>(Bounded max-steps + tool grep/read)"]
    T5 -->|"No"| GEN
    AGT --> GEN
```

### Query Transformation Techniques (Biến đổi Truy vấn Trước Khi Tìm)
1. **Conversational Query Rewriting:** Trong hội thoại nhiều lượt (*Lượt 1: "Gói Enterprise giá bao nhiêu?" → Lượt 2: "Thế còn **nó** có hỗ trợ SSO không?"*), tìm kiếm nguyên văn chữ *"nó"* sẽ hỏng! Phải viết lại thành truy vấn độc lập (*"Gói Enterprise có hỗ trợ SSO không?"*) bằng Haiku trước khi truy xuất.
2. **Query Decomposition:** Câu hỏi ghép (*"So sánh chính sách nghỉ phép ở Đức và Nhật cho nhân viên trên 5 năm"*) → tách thành 2 truy vấn con chạy **song song** (`Đức` và `Nhật`) rồi gộp kết quả, tránh việc 1 vector trung bình không khớp sâu bên nào!
3. **HyDE (Hypothetical Document Embeddings):** Khi câu hỏi người dùng cực ngắn/khác phong cách với tài liệu chuyên môn, sinh 1 đoạn trả lời giả định rồi dùng embedding của đoạn đó đi tìm tài liệu thật. *(Lưu ý: tốn thêm 1 lượt LLM và dễ gây lệch nếu câu hỏi chứa mã kỹ thuật/SKU lạ!)*

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.6

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Use Dense Vector RAG to answer 'How many tickets exceeded SLA last quarter?'"** | Top-K chỉ lấy được 5–20 ticket → **đếm luôn luôn sai!** | Route sang **Structured SQL / Analytics Tool** (hoặc parameterized DB query) |
| **"Pure Dense Vector search misses exact part numbers (`PN-8841-X`) and error codes (`E_AUTH_77`)"** | Embedding ngữ nghĩa không lưu chính xác chuỗi mã ký tự hiếm | Chuyển sang **Hybrid Search (BM25 + Dense Vector + RRF)** + Reranking |
| **"Multi-turn follow-up questions ('Does it cover dental?') return random docs"** | Truy vấn thiếu ngữ cảnh hội thoại (chữ *"it"* vô nghĩa với retriever) | Thêm bước **Conversational Query Rewriting** (dùng Haiku) trước khi gọi retriever |
| **"User asks a complex comparative question across 2 regions, but top-5 only returns chunks from Region A"** | Một vector gộp 2 chủ đề bị nghiêng về chủ đề có mật độ tài liệu cao hơn | Dùng **Query Decomposition** chạy song song 2 truy vấn con (hoặc metadata filter riêng từng vùng) |
| **"Build a full Knowledge Graph for a simple 2,000-page product FAQ"** | Over-engineering cực nặng: chi phí trích xuất/bảo trì thực thể lớn mà không cần suy luận đa bước | Dùng **Hybrid Search + Reranker** — chỉ dùng GraphRAG khi bài toán thực sự cần **multi-hop relationship traversal** |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing Missing Error Codes, Follow-Up Drift & Wrong Aggregations
An industrial equipment support assistant uses pure Dense Vector RAG over 50,000 service manuals and incident logs. Technicians report three recurring failures:
1. Searching exact fault codes like `FLT-904B` or valve SKU `VLV-332-Ti` frequently returns generic maintenance paragraphs instead of the exact fault table.
2. Follow-up questions in a chat thread (e.g., Turn 2: *"What torque spec does it require?"*) pull manuals for the wrong machine model.
3. Fleet managers asking *"How many `FLT-904B` failures happened across Plant 4 in Q1?"* receive hallucinated counts based on the top-10 retrieved incident chunks.

Which retrieval architecture addresses all three failures most effectively?
- **A.** Add a lightweight Query Router & Conversational Rewriter (Haiku): route structured counts/aggregations to a parameterized SQL/analytics tool, rewrite follow-up turns into standalone queries, and upgrade document search from pure Dense Vector to Hybrid Search (BM25 + Dense + RRF) with Cross-Encoder Reranking.
- **B.** Replace the vector database entirely with a Knowledge Graph (GraphRAG) storing all manuals, torque specs, and incident logs as entity triples so fault codes, follow-ups, and plant counts are answered from a single unified graph traversal.
- **C.** Increase Dense Vector retrieval from `top-10` to `top-100` chunks, prepend the full chat transcript directly to the embedding query string on every turn, and switch generation to Claude Opus with Extended Thinking so it can tally Plant 4 incidents accurately.
- **D.** Keep pure Dense Vector search for manuals and logs, add HyDE (Hypothetical Document Embeddings) to expand short fault-code queries like `FLT-904B`, and cache common Plant 4 summary counts weekly in a static system prompt.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Khớp chính xác 1-1 với từng bệnh lý: (1) **Hybrid Search (BM25 + Dense + RRF) + Rerank** bắt chuẩn mã `FLT-904B` / SKU `VLV-332-Ti` lẫn ý nghĩa câu hỏi, (2) **Conversational Query Rewriting** giải quyết dứt điểm đại từ *"it"* ở lượt 2, (3) **Parameterized SQL/analytics tool** giải quyết dứt điểm câu hỏi đếm `COUNT` theo nhà máy/quý (không bao giờ dùng RAG để đếm!).
> - **Cú lừa ở B:** Over-engineering bằng GraphRAG — tốn chi phí xây đồ thị khổng lồ cho 50,000 tài liệu kỹ thuật mà lại kém hiệu quả hơn SQL cho phép đếm giao dịch và kém linh hoạt hơn Hybrid BM25 cho văn bản hướng dẫn.
> - **Cú lừa ở C:** Nhồi 100 chunk vẫn không chứa hết toàn bộ sự cố Q1 (đếm vẫn sai!), còn nối nguyên lịch sử hội thoại dài vào chuỗi embedding làm **nhiễu vector truy vấn nghiêm trọng**!
> - **Cú lừa ở D:** **HyDE** lại làm **hỏng nặng hơn** với mã lỗi đặc thù như `FLT-904B` (model sẽ bịa ra mô tả giả sai mã lỗi!), và cache tĩnh hàng tuần không trả lời được các phép lọc/đếm động của quản lý đội xe.

### Practice Q2 — Selecting the Right Strategy for Multi-Hop Supply-Chain Compliance
A global bank's compliance analysts investigate hidden sanctions exposure across 400,000 corporate filings, subsidiary ownership registries, and beneficial-owner disclosures. Analysts routinely ask questions like: *"Which Tier-2 component suppliers to our auto-loan clients share a board director or ≥ 25% indirect ownership chain with any entity placed on the OFAC sanctions list this month?"*

Standard Hybrid RAG (BM25 + Dense + Rerank) with `top-10` chunks consistently fails because the ownership link spans 3 to 4 separate filings that never mention the client and the sanctioned entity in the same document.

Which retrieval architecture is best suited for this workload?
- **A.** Increase Hybrid RAG retrieval depth from `top-10` to `top-60` chunks and enable Contextual Retrieval on every filing so each chunk contains a summary of its parent document before reranking.
- **B.** Apply HyDE combined with Query Decomposition to split the analyst's question into two parallel BM25 searches—one for the auto-loan client and one for the OFAC list—then merge the top-10 chunks in Claude Opus.
- **C.** Switch from Hybrid RAG to Full Context Loading using Claude's 200k-token window with Prompt Caching so all corporate filings are evaluated in a single attention pass without chunking loss.
- **D.** Model entities (companies, directors, ownership stakes, sanctions entries) in a Knowledge Graph / GraphRAG for deterministic multi-hop relationship traversal (optionally paired with Hybrid RAG / document citations to ground explanations in the underlying source filings).

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Đây là bài toán kinh điển của **Multi-Hop Relational Traversal** (chuỗi sở hữu gián tiếp ≥ 25%, thành viên HĐQT chung xuyên qua 3–4 văn bản không hề nhắc trực tiếp nhau). **Knowledge Graph / GraphRAG** duyệt chính xác các bước nhảy quan hệ (`Client → Supplier → Holding Co → Director → Sanctioned Entity`), rồi dùng link tài liệu nguồn để Claude trích dẫn bằng chứng đầy đủ!
> - **Cú lừa ở A:** Dù lấy `top-60` hay dùng Contextual Retrieval, các công ty trung gian (Holding Co B, Director C) **không hề có từ khóa hay ngữ nghĩa chung trực tiếp** với câu hỏi gốc → retriever 1 bước vẫn bỏ lọt các mắt xích trung gian!
> - **Cú lừa ở B:** Tìm riêng "auto-loan client" và "OFAC list" chỉ thấy 2 đầu mút của chuỗi, vẫn **đứt hoàn toàn 2–3 mắt xích sở hữu ở giữa**.
> - **Cú lừa ở C:** 400,000 hồ sơ doanh nghiệp lớn gấp hàng nghìn lần cửa sổ 200k tokens — hoàn toàn bất khả thi với Full Context Loading!

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.5 - RAG Pipelines, Chunking and Indexing]]
- Next: [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
