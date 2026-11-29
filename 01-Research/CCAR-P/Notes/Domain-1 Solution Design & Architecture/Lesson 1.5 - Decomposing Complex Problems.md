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

## 5. Mini Practice Scenarios — Luyện tập nhanh

### Practice Q1 — Diagnosing a Failing Mega-Prompt
A team built a single-prompt contract analyzer that extracts dates/amounts, calculates late penalties, checks compliance exceptions, and generates an executive summary. Quality recently dropped from 90% to 78%, and engineers cannot tell why. What is the most architecturally sound next step?
- **A.** Double the prompt length with more emphatic instructions and switch to a higher temperature.
- **B.** Decompose the pipeline into distinct stages with structured JSON contracts—moving penalty calculation to deterministic code and separating extraction, compliance evaluation, and summarization so each stage can be independently tested and monitored.
- **C.** Add an autonomous critic agent that re-runs the same mega-prompt up to 10 times until it sounds confident.
- **D.** Fine-tune the model on 100 recent failing contracts without changing the architecture.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** isolates failure domains, moves deterministic penalty math out to code, and introduces independent per-stage evals. **A** worsens dilution; **C** wastes cost/latency without diagnosing the root cause; **D** cannot solve black-box debuggability or deterministic math.
> - **VI:** **B** cô lập từng miền lỗi bằng hợp đồng JSON, tách phần tính phạt trễ hạn sang code tất định và đo kiểm độc lập từng chặng. **A** càng làm loãng prompt; **C** đốt tiền lặp lại cái sai; **D** không giải quyết lỗi toán học và hộp đen.

### Practice Q2 — Over-Decomposition Trap
A real-time customer support widget has a strict **2.5-second P95 latency SLA**. An engineer proposes decomposing a simple ticket-triage step into **7 sequential Claude calls**: detect language $\rightarrow$ detect sentiment $\rightarrow$ extract product name $\rightarrow$ extract order ID $\rightarrow$ classify intent $\rightarrow$ assess urgency $\rightarrow$ format JSON. What is the main flaw with this design?
- **A.** Claude cannot output JSON without a separate formatting call.
- **B.** Over-decomposition into 7 sequential calls compounds network/inference latency and repeated input token costs, violating the 2.5s SLA when a single well-defined structured output call (or parallel calls) can extract these tightly coupled fields together.
- **C.** Deterministic code should perform sentiment analysis and intent classification instead of Claude.
- **D.** The design should replace the 7 sequential calls with 7 autonomous agents talking in a group chat.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** catches classic **over-decomposition**: extracting tightly coupled triage fields from one short ticket belongs in **one structured JSON call** to meet the 2.5s SLA. **A** is false; **C** misassigns nuanced NLP to static code; **D** ruins latency completely.
> - **VI:** **B** chỉ đúng lỗi **chia quá vụn (over-decomposition)**: 7 bước gọi nối tiếp sẽ cộng dồn độ trễ và tiền gửi lại input, chắc chắn vỡ SLA 2.5 giây — trong khi tất cả các trường phân loại ticket ngắn này nên gom vào **1 lần gọi Structured Output duy nhất**. **A** sai; **C** giao sai việc NLP cho code; **D** càng chậm khủng khiếp.

---

## 6. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
- Next: [[Lesson 1.6 - Tying Solutions to Business Value]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
