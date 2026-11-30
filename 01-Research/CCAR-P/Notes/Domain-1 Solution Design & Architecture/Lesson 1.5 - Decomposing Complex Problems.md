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
  - lesson-1-5
---

# Lesson 1.5: Decomposing Complex Problems
*Phân rã Bài toán Phức tạp*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Break fragile **"mega-prompts"** into clean, composable, testable stages. *(Tách các "mega-prompt" dễ vỡ thành các bước nhỏ gọn, kiểm thử được)*
> 2. Separate **deterministic steps** from **probabilistic LLM steps**. *(Tách bạch phần tất định bằng code khỏi phần suy luận bằng LLM)*
> 3. Define **strict input/output contracts** between stages to **isolate failure domains**. *(Đặt hợp đồng đầu vào/đầu ra chặt chẽ để cô lập điểm lỗi)*
> 4. Balance decomposition granularity against **latency SLAs and cost** (avoiding **over-decomposition**). *(Cân bằng độ mịn khi chia nhỏ để không bị "chia quá vụn" làm vỡ SLA)*

---

## 1. Why Monolithic "Mega-Prompts" Fail — Tại sao "Mega-Prompt" Hay Chết trên Production?

Khi nhồi 5–6 nhiệm vụ vào cùng 1 prompt khổng lồ (*đọc hồ sơ 20 trang + trích xuất dữ liệu + tra luật + tính tiền bồi thường + bắt gian lận + viết email JSON*), 4 vấn đề lớn sẽ xảy ra:

1. **Silent Attention Dilution** *(Loãng sự chú ý)*: Claude dễ bỏ sót các chỉ dẫn nằm giữa khi phải gánh 10+ mục tiêu cạnh tranh nhau.
2. **Undiagnosable Failures ("Black Box")** *(Không biết lỗi ở khâu nào)*: Khi thư bồi thường sai số tiền, bạn không biết lỗi do **trích xuất**, **tra chính sách**, **tính toán** hay **viết thư**.
3. **Impossible Regression Testing** *(Sửa chỗ này vỡ chỗ kia)*: Chỉnh câu chữ để văn phong mượt hơn lại vô tình làm hỏng cấu trúc trích xuất.
4. **No Model Right-Sizing** *(Không chọn được model vừa tầm)*: Bắt buộc phải chạy model đắt nhất cho cả những việc phụ đơn giản.

---

## 2. The 4 Rules of Clean Decomposition — 4 Nguyên tắc Phân rã Chuẩn

```mermaid
flowchart LR
    IN["Raw Input<br/>(Unstructured Claim)"] --> S1["Stage 1: Extract<br/>(Claude - Fast Tier)<br/>Output: ClaimJSON"]
    S1 --> V1{"Code Gate:<br/>Schema Valid?"}
    V1 --> S2["Stage 2: Policy & Math<br/>(Deterministic Code + DB)<br/>Output: DecisionJSON"]
    S2 --> S3["Stage 3: Draft Letter<br/>(Claude - Writing Tier)<br/>Output: CustomerEmail"]
    S3 --> V2{"Code Gate:<br/>Numbers Match DecisionJSON?"}
    V2 --> OUT["Verified Output"]
```

1. **Separate Deterministic from Probabilistic First** *(Tách tất định ra trước)*: Kéo hết phép tính, ngày tháng, tra cứu DB, check quyền và validate schema ra **Code/DB** trước khi thiết kế bất kỳ bước LLM nào.
2. **One Stage = One Responsibility = One Clear Test** *(1 bước = 1 trách nhiệm = 1 bài test)*: Mỗi chặng có thước đo riêng (VD: Chặng 1 đo F1 trích xuất; Chặng 2 chạy unit test 100%; Chặng 3 chấm điểm văn phong/đúng sự thật).
3. **Enforce Strict Input/Output Contracts** *(Hợp đồng JSON chặt giữa các chặng)*: Giao tiếp giữa các chặng bằng **JSON schema được code kiểm tra**, không truyền văn xuôi tự do.
4. **Isolate Failure Domains** *(Cô lập miền lỗi)*: Khi chất lượng giảm, log theo từng chặng chỉ ra ngay *chặng nào* đang xuống cấp để sửa trúng đích.

---

## 3. Beware of Over-Decomposition! — Coi chừng Bẫy "Chia Quá Vụn"

Phân rã là một bài toán **đánh đổi (trade-off)**, không phải cứ chia càng nhiều bước càng tốt:

| Under-Decomposed *(Mega-Prompt)* | Well-Decomposed *(Vừa tầm)* | Over-Decomposed *(Chia quá vụn)* |
| :--- | :--- | :--- |
| 1 lệnh gọi khổng lồ làm cả trích xuất + tính tiền + tra luật + viết thư | 2–3 bước LLM tập trung ngăn cách bởi các cổng Code/DB | 12 lệnh gọi LLM nối tiếp vụn vặt (*lấy tên $\rightarrow$ lấy ngày $\rightarrow$ chấm cảm xúc $\rightarrow$ kiểm ngữ pháp...*) |
| Độ chính xác thấp, khó debug, dễ vỡ khi chỉnh sửa | Chính xác cao, cô lập lỗi rõ, tối ưu được cỡ model | **Phá vỡ SLA độ trễ**, nhân chi phí token input lên nhiều lần, mất ngữ cảnh liên kết giữa các trường |

**Cách giữ cân bằng:**
- **Gộp các trường trích xuất gắn bó chặt** trên cùng 1 đoạn văn vào **1 lần gọi Structured Output duy nhất**.
- **Chạy song song** các chặng độc lập nếu SLA độ trễ chặt.
- **Không dùng LLM** cho chặng nào viết 10 dòng code là xong.

---

## 4. Worked End-to-End Example — Ví dụ Thực chiến

> **Scenario (*Tình huống*):** Hệ thống duyệt nhà cung cấp thương mại điện tử đang dùng 1 mega-prompt dài 4,500 từ trên Claude Opus để: (1) đọc giấy phép kinh doanh, (2) kiểm tra định dạng mã số thuế, (3) chấm rủi ro theo 12 chính sách, (4) tính mức phí theo doanh thu, (5) viết email duyệt/từ chối. Độ chính xác chỉ 74%, debug mất nhiều ngày, chi phí vượt gấp 3 lần.

**Clean Decomposition (*Phân rã chuẩn*):**
1. **Stage 1 (Claude Haiku/Sonnet + Structured Output):** Trích xuất các trường có cấu trúc (`business_name`, `tax_id`, `revenue`, `license_expiry`) từ văn bản OCR $\rightarrow$ *Test: độ chính xác trích xuất $\ge 98\%$.*
2. **Stage 2 (Deterministic Code):** Kiểm tra regex/checksum của `tax_id`, check `license_expiry > today`, tính mức phí theo khung doanh thu $\rightarrow$ *Test: 100% unit test pass.*
3. **Stage 3 (Claude Sonnet + Rubric tập trung):** Đánh giá các dấu hiệu rủi ro định tính mơ hồ theo chính sách $\rightarrow$ *Test: Precision/Recall trên tập golden case.*
4. **Stage 4 (Template / Lời gọi Claude nhẹ):** Viết email dựa chặt trên JSON của Chặng 2 & 3 $\rightarrow$ *Test: code đối chiếu mức phí & lý do khớp 100%.*

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó (Có bẫy sát đề thật)

### Practice Q1 — Breaking a Regressing Mega-Prompt
A property-insurance claims pipeline uses one 3,800-token mega-prompt on Claude Opus to: (1) extract damage items from adjuster field notes, (2) verify policy coverage exclusions, (3) compute depreciation and deductible math, and (4) generate a customer settlement letter. Overall pass rate dropped from 89% to 76% after a minor tone update, and engineers cannot isolate which sub-task regressed.

What is the strongest architectural remedy?
- **A.** Roll back the tone update, add 15 diverse few-shot end-to-end claim examples to the single prompt, and keep all four steps together so cross-step context is preserved in one inference call.
- **B.** Keep the single prompt structure but attach an LLM-as-a-judge after the settlement letter to score overall accuracy and automatically re-run the mega-prompt up to 5 times whenever scores fall below 85%.
- **C.** Decompose the pipeline into 9 sequential Claude Opus calls—one per field and letter paragraph—passing free-form text summaries between steps so engineers can inspect every sentence individually.
- **D.** Decompose into bounded stages with strict JSON contracts: extract damage items in a focused Claude call, move depreciation/deductible math to deterministic code, evaluate policy exclusions in an isolated stage, and draft the letter grounded in validated stage outputs—with independent evals per stage.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Cô lập hoàn toàn từng miền lỗi (**Failure Domain Isolation**) bằng hợp đồng JSON chặt, tách toán học khấu hao/miễn thường sang **code tất định**, và gắn eval độc lập cho từng chặng (lần sau sửa giọng văn sẽ không làm hỏng trích xuất hay toán!).
> - **Cú lừa ở A (Rất giống phản xạ thực tế):** Rollback + thêm 15 few-shot chỉ chữa cháy tạm thời — hệ thống vẫn là **hộp đen không cô lập được lỗi** và vẫn để LLM làm toán khấu hao!
> - **Cú lừa ở B (Bẫy "LLM-as-a-judge"):** Dùng đúng thuật ngữ hot (*LLM-as-a-judge + retry loop*), nhưng chạy lại cái mega-prompt bị lỗi tới 5 lần trên Opus vừa **đốt tiền gấp 5 lần** vừa không chỉ ra được lỗi nằm ở bước trích xuất, tra điều khoản hay tính toán!
> - **Cú lừa ở C:** Sa vào bẫy **Over-Decomposition** (9 call Opus nối tiếp) lại còn truyền văn xuôi tự do thay vì JSON contract, và vẫn chưa tách toán ra code.

### Practice Q2 — Spotting Over-Decomposition Under a Tight SLA
A live e-commerce support router must classify incoming customer messages under a **1.8-second P95 SLA**. Each short 2-sentence message requires extracting 5 tightly coupled metadata fields: `language`, `intent`, `sentiment`, `urgency_level`, and `order_id`. An engineer proposes splitting these into **5 sequential Claude Haiku calls** so that *"every field has one clear test."*

Why should you reject this proposal?
- **A.** Because `sentiment` and `intent` are deterministic classification tasks that belong in regular expressions rather than Claude calls.
- **B.** Because splitting 5 tightly coupled fields over one short message into 5 sequential LLM calls causes over-decomposition—compounding network latency and repeated input token costs to breach the 1.8s SLA when a single Structured Output call (plus deterministic regex validation on `order_id`) achieves both speed and per-field evaluation.
- **C.** Because Claude Haiku cannot reliably maintain JSON schema conformance across chained stages, requiring 5 sequential Claude Opus calls instead.
- **D.** Because sequential prompt chaining is only architecturally valid inside an Autonomous Agent with dynamic tool selection, not inside a static workflow.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Đánh trúng lỗi **Over-Decomposition**! 5 trường metadata này gắn bó chặt trên cùng 1 tin nhắn ngắn $\rightarrow$ gom vào **1 lần gọi Structured Output duy nhất** (vẫn chấm điểm độc lập từng field trong JSON trên bộ eval được!), cộng thêm regex/code kiểm tra định dạng `order_id`, giữ vững SLA 1.8 giây.
> - **Cú lừa ở A:** Đảo ngược khái niệm — `sentiment` và `intent` là NLP sắc thái (thuộc về Claude), không phải regex!
> - **Cú lừa ở C:** Sai thực tế về Haiku và nâng lên 5 call Opus nối tiếp sẽ phá nát SLA 1.8s.
> - **Cú lừa ở D:** Đảo ngược định nghĩa Bài 1.3 — Prompt Chaining chính là một pattern của **Static Workflow**, không phải Autonomous Agent.

---

## 6. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
- Next: [[Lesson 1.6 - Tying Solutions to Business Value]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
