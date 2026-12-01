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
  - lesson-3-5
---

# Lesson 3.5: RAG Pipelines, Chunking and Indexing
*Đường ống RAG, Chiến lược Chia đoạn (Chunking) và Lập chỉ mục (Indexing)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Architect the complete **RAG Ingestion & Query lifecycle**, spotting upstream parsing defects before tuning prompts or models. *(Thiết kế trọn vòng đời nạp và truy vấn RAG, phát hiện lỗi parse tài liệu trước khi đổ lỗi cho model)*
> 2. Choose the right **chunking strategy** (Fixed-Size, Structure-Aware, Semantic, Parent-Child/Hierarchical, and Anthropic's **Contextual Retrieval**). *(Chọn đúng chiến lược chia đoạn theo cấu trúc tài liệu)*
> 3. Design **metadata & index hygiene**: ACL tags, effective dates, document versioning, incremental CDC updates, tombstoning stale docs, and embedding version pinning. *(Thiết kế vệ sinh chỉ mục: metadata, đồng bộ tăng dần, xóa tài liệu cũ, ghim phiên bản embedding)*
> 4. Prevent classic production RAG failures: **broken tables, lost document context, zombie stale chunks, and mixed embedding spaces**. *(Phòng tránh 4 lỗi RAG production kinh điển)*

---

## 1. End-to-End RAG Ingestion & Indexing Pipeline — Chuỗi Xử lý Chuẩn Production

> [!important] Nguyên tắc "Garbage In, Garbage Out" trong CCAR-P
> Hơn 60% lỗi "Claude trả lời sai" trong hệ thống RAG thực tế bắt nguồn từ **Ingestion / Parsing / Chunking / Stale Index** chứ không phải từ model! Đừng vội đổi sang Claude Opus khi bảng PDF của bạn bị tách thành văn bản lộn xộn hoặc văn bản hết hiệu lực năm 2023 vẫn nằm trong chỉ mục.

```mermaid
flowchart TD
    SRC["1. Source Connectors<br/>SharePoint · Confluence · S3 · PDFs · Code"] --> PARSE["2. Layout-Aware Parsing & Normalization<br/>Preserve tables (Markdown/HTML) · headings · OCR · strip headers/footers"]
    PARSE --> CHUNK["3. Structure-Aware / Hierarchical Chunking<br/>Split on sections · clauses · AST · keep tables intact"]
    CHUNK --> CTX["4. Optional Contextual Enrichment<br/>Prepend doc/section summary (Contextual Retrieval + Prompt Caching)"]
    CTX --> META["5. Metadata & ACL Attachment<br/>doc_id · version · effective_date · tenant_id · acl_groups · source_url"]
    META --> EMB["6. Dual Indexing (Pinned Embedding Model)<br/>Dense Vector Index + Sparse BM25 Index + Metadata Filters"]
    EMB --> SYNC["7. Lifecycle Hygiene (CDC / Event Sync)<br/>Upsert modified chunks · Tombstone/Delete outdated doc versions"]
```

---

## 2. Chunking Strategies Compared — So sánh 5 Chiến lược Chia đoạn

| Chunking Strategy (Chiến lược)                                             | How It Works (Cơ chế)                                                                                                                                                                                                                 | Best For (Phù hợp nhất)                                                                                            | Major Risk / Trade-Off (Rủi ro / Đánh đổi)                                                                                                                 |
| :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fixed-Size + Overlap** *(VD: 512 tokens, overlap 10–15%)*                | Cắt đều theo số token/ký tự, chồng lấn phần biên                                                                                                                                                                                      | Văn bản trơn đơn giản, bản ghi hội thoại thô, prototype nhanh                                                      | Cắt đứt giữa bảng biểu, công thức, điều khoản pháp lý hoặc khối code                                                                                       |
| **Recursive / Structure-Aware** *(Markdown, HTML, PDF Sections, Code AST)* | Ưu tiên cắt theo ranh giới tự nhiên (`H1/H2` → đoạn văn → câu; hàm/lớp trong code)                                                                                                                                                    | Tài liệu kỹ thuật, SOP, wiki nội bộ, hợp đồng có mục lục, mã nguồn                                                 | Một mục quá dài vẫn cần chia nhỏ thêm; cần parser nhận diện bố cục tốt                                                                                     |
| **Semantic Chunking**                                                      | Đo độ tương đồng embedding giữa các câu liên tiếp và cắt tại điểm chuyển ý mạnh                                                                                                                                                       | Bài viết dài không có tiêu đề rõ ràng (biên bản họp, báo cáo nghiên cứu tự do)                                     | Tốn chi phí tính embedding lúc ingestion; ranh giới đôi khi không ổn định                                                                                  |
| **Hierarchical / Parent-Child (Small-to-Big)**                             | **Index đoạn con nhỏ** (150–250 tokens) để khớp chính xác → khi trúng thì **trả đoạn cha lớn hơn** (800–1,500 tokens hoặc cả mục) cho Claude                                                                                          | Tài liệu pháp lý, y tế, báo cáo tài chính cần vừa **truy xuất sắc nét** vừa **đủ ngữ cảnh xung quanh**             | Cần lưu quan hệ `parent_id ↔ child_id` và chống trùng lặp khi nhiều con trỏ cùng 1 cha                                                                     |
| **Contextual Retrieval** *(Anthropic Pattern)*                             | Trước khi embed và lập chỉ mục BM25, dùng LLM (tận dụng **Prompt Caching** trên cả tài liệu) thêm **50–100 token ngữ cảnh tóm tắt** vào đầu mỗi chunk (VD: *"Trích từ Báo cáo Q2/2026 của ACME Corp, mục Doanh thu khu vực APAC..."*) | Kho tài liệu doanh nghiệp lớn có nhiều chunk chứa đại từ mơ hồ (*"Doanh thu tăng 8%"* — của công ty nào? quý nào?) | Tốn chi phí 1 lần lúc ingestion (rẻ hơn rất nhiều nhờ Prompt Caching + Batch API), **giảm tới ~49–67% tỷ lệ truy xuất trượt** khi kết hợp Hybrid + Rerank! |

---

## 3. Indexing Hygiene & Lifecycle Management — Vệ sinh Chỉ mục ở Production

1. **Table & Visual Preservation (Bảo toàn bảng biểu & sơ đồ):**
   - Bộ trích xuất text PDF cơ bản (`pdftotext` thô) biến bảng tài chính thành một chuỗi số mất cột/hàng. Phải dùng **layout-aware parser** (giữ nguyên cấu trúc Markdown/HTML table + giữ tiêu đề cột nếu bảng bị tách trang) và mô tả/trích xuất biểu đồ quan trọng.
2. **Incremental Updates & Tombstoning (Chống "Tài liệu Xác sống" — Zombie Docs):**
   - Khi tài liệu `policy_v2.pdf` thay thế `policy_v1.pdf` hoặc bị xóa khỏi SharePoint, pipeline **bắt buộc phải xóa/vô hiệu hóa (delete/tombstone) toàn bộ chunk của `v1`** theo `doc_id` (thông qua webhook/CDC hoặc đối chiếu hash nội dung). Nếu chỉ chèn thêm `v2`, RAG sẽ trả về lẫn lộn cả quy định cũ và mới!
3. **Embedding Model Version Pinning & Blue/Green Re-Indexing:**
   - **KHÔNG BAO GIỜ trộn vector từ hai phiên bản embedding model khác nhau trong cùng một index!** Không gian vector hoàn toàn khác nhau khiến phép đo cosine similarity vô nghĩa.
   - Khi nâng cấp model embedding: dựng **index mới (Green)**, re-index toàn bộ kho bằng model mới (có thể dùng batch offline), chạy eval kiểm chứng, rồi chuyển luồng truy vấn từ **Blue → Green** không gián đoạn.
4. **Rich Filterable Metadata:**
   - Lưu các trường lọc có cấu trúc cùng mỗi chunk: `doc_id`, `chunk_index`, `section_title`, `tenant_id`, `acl_groups`, `effective_date`, `expiration_date`, `status` (`active`/`deprecated`), `source_uri` (để Claude trích dẫn chính xác).

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 3.5

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Chunks say 'revenue grew 12%' with no company or quarter, so upgrade generation model to Opus"** | Lỗi là **mất ngữ cảnh cấp tài liệu lúc chunking** — Opus cũng không thể đoán được 12% là của công ty nào! | Dùng **Contextual Retrieval** (gắn tiền tố ngữ cảnh cho từng chunk trước khi embed/BM25) hoặc **Parent-Child chunking** |
| **"Switch to a better embedding model for all newly ingested documents going forward"** | Trộn 2 không gian embedding khác nhau trong cùng 1 index làm hỏng hoàn toàn thứ hạng tương đồng | **Ghim phiên bản embedding**; muốn nâng cấp bắt buộc **re-index toàn bộ** theo kiểu Blue/Green index |
| **"Increase chunk size to 4,000 tokens so tables never get split"** | Chunk quá to làm **loãng vector embedding** (mất độ sắc nét khi tìm ý cụ thể) và nhồi thừa hàng chục nghìn token rác vào context | Dùng **Structure-Aware parsing** giữ nguyên bảng riêng biệt + **Parent-Child chunking** (nhỏ để tìm, lớn để đọc) |
| **"Keep old policy versions in the vector index and prompt Claude to pick the newest date"** | Top-K bị chiếm hết bởi các bản chính sách cũ → bản mới thậm chí không lọt vào context của Claude! | **Xóa/tombstone bản hết hiệu lực** khi nạp bản mới (hoặc lọc cứng `status = active` ở pre-retrieval metadata filter) |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing Contextless Chunks & Broken Financial Tables in SEC Filings
A wealth-management RAG system indexes 15,000 multi-year PDF financial reports (10-K/10-Q) using a plain-text PDF extractor and fixed 500-token chunking. Analysts report two persistent failures:
1. Queries like *"What was Contoso's EMEA operating margin in Q3 2025?"* retrieve chunks reading *"Operating margin improved 3.2% sequentially"* from the **wrong company or wrong fiscal year** because the company name and quarter only appeared in the document title and section header.
2. Questions referencing multi-column financial tables produce hallucinated numbers because row labels and column headers are split across separate chunks.

Which ingestion redesign directly resolves both failure modes?
- **A.** Increase fixed chunk size from 500 to 4,000 tokens with 50% overlap and upgrade generation to Claude Opus so the model reconstructs split table columns and infers company names.
- **B.** Parse PDFs with a layout-aware parser preserving table headers, use structure-aware chunking, and prepend company and period context via Contextual Retrieval before indexing.
- **C.** Keep the plain-text extractor and 500-token chunks to avoid re-ingestion, expand retrieval from `top-5` to `top-40`, and add a cross-encoder reranker to reassemble split tables.
- **D.** Switch to a higher-dimensional embedding model for newly uploaded 2025–2026 filings only, and instruct Claude in the system prompt to verify column alignment before quoting figures.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Đánh trúng cả 2 lỗi gốc ngay tại tầng ingestion: (1) **layout-aware parsing + structure-aware chunking** giữ nguyên bảng biểu và tiêu đề cột/hàng không bị cắt nát, (2) **Contextual Retrieval** (tiết kiệm chi phí nạp nhờ Prompt Caching) bơm sẵn tên công ty, kỳ báo cáo và tên mục vào đầu mỗi chunk để cả Dense Vector lẫn BM25 tìm đúng công ty & đúng quý!
> - **Cú lừa ở A:** Phóng to fixed chunk lên 4,000 tokens làm **loãng vector embedding** (giảm độ chính xác truy xuất), overlap 50% nhân đôi chi phí index, và một bảng bị plain-text parser làm mất cột thì **Opus cũng không thể tự khôi phục đúng số liệu**.
> - **Cú lừa ở C:** Nếu bảng đã bị cắt nát lúc parse và chunk mất tên công ty/quý, mở rộng lên `top-40` chỉ nhồi thêm 40 mảnh vụn mơ hồ gây **Lost in the Middle**, chậm TTFT và đội chi phí mà vẫn thiếu dữ liệu đúng.
> - **Cú lừa ở D (Bẫy chết người Mixed Embedding Space):** Đổi sang model embedding chiều lớn hơn **chỉ cho tài liệu mới 2025–2026** mà không re-index kho cũ sẽ làm vỡ hoàn toàn không gian vector trong index!

### Practice Q2 — Eliminating Stale "Zombie" Policy Answers & Safe Index Upgrades
An enterprise HR RAG system indexes 8,000 policy documents from Confluence. Every night, a batch script appends modified pages as new vector chunks without removing prior versions. Employees frequently receive outdated 2023 parental-leave rules alongside 2026 rules. Separately, the ML team wants to upgrade from `embed-v2` to `embed-v3` to improve retrieval recall by 14% with zero downtime.

Which indexing lifecycle strategy addresses both issues cleanly?
- **A.** Add a `last_updated` timestamp while retaining historical chunks, switch tonight's ingestion batch to `embed-v3`, and instruct Claude to prioritize chunks with the newest dates.
- **B.** Rebuild the entire production vector index nightly inside the live cluster using `embed-v3`, accepting a 45-minute window where the assistant falls back to ungrounded answers.
- **C.** Run `doc_id`-keyed CDC sync that upserts updates and tombstones obsolete versions, and upgrade to `embed-v3` via a Golden-Dataset-validated Blue/Green full re-index with atomic cutover.
- **D.** Keep `embed-v2` vectors in the main index, store `embed-v3` vectors in a secondary metadata field for new documents, and average both cosine similarity scores at query time.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Giải quyết trọn vẹn cả 2 yêu cầu production: (1) **CDC/incremental sync theo `doc_id` + xóa/tombstone bản cũ** giúp triệt tiêu "zombie chunks" mà không phải xây lại toàn bộ mỗi đêm, (2) nâng cấp model embedding bằng **Blue/Green full re-index** (dựng index mới với `embed-v3`, kiểm chứng trên Golden Dataset, rồi chuyển lưu lượng nguyên tử **zero downtime**).
> - **Cú lừa ở A:** Vi phạm 2 lỗi kinh điển cùng lúc: (1) trộn `embed-v3` vào index đang dùng `embed-v2` (hỏng hoàn toàn không gian vector!), (2) để rác bản cũ chiếm hết top-K rồi hy vọng Claude tự lọc ngày bằng prompt.
> - **Cú lừa ở B:** Vừa vi phạm yêu cầu **zero downtime** (ngắt tìm kiếm 45 phút mỗi đêm), vừa **cực kỳ nguy hiểm** khi fallback sang câu trả lời "ungrounded" cho chính sách nhân sự (gây ảo giác quy định công ty!).
> - **Cú lừa ở D:** Tài liệu cũ không có vector `embed-v3`, tài liệu mới không có vector `embed-v2` — không thể cộng/trung bình điểm tương đồng giữa hai không gian vector khác nhau!

---

## 6. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.4 - Observability for Agents at Scale]]
- Next: [[Lesson 3.6 - Choosing a Retrieval Strategy]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
