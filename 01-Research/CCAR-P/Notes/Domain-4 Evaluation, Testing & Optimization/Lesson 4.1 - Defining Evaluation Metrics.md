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
  - lesson-4-1
---

# Lesson 4.1: Defining Evaluation Metrics
*Thiết lập Hệ thống Chỉ số Đánh giá (Evaluation Metrics)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Decompose system quality into **4 production metric pillars**: Task Accuracy, Faithfulness/Groundedness, Operational Efficiency, and Safety/Compliance. *(Phân rã chất lượng hệ thống theo 4 trụ cột đo lường)*
> 2. Select the right grading mechanism across **Code-Based Graders, LLM-as-a-Judge, and Human SME Review**. *(Chọn đúng tầng chấm điểm cho từng tiêu chí)*
> 3. Design bias-resistant **LLM-as-a-Judge rubrics** and calibrate judge reliability against human experts. *(Thiết kế rubric chấm điểm chống thiên kiến và hiệu chỉnh với chuyên gia)*
> 4. Choose workload-specific metrics for **Classification, RAG, and Agentic Systems** (including **`pass@k` vs. `pass^k`**). *(Chọn đúng metric cho phân loại, RAG và Agent)*

---

## 1. The 4 Pillars of Claude Evaluation — 4 Trụ cột Chỉ số Đánh giá

Một hệ thống Claude production **không bao giờ** chỉ đánh giá bằng một con số "accuracy" mơ hồ. Kiến trúc sư phải cân bằng 4 nhóm chỉ số:

| Pillar (Trụ cột) | What It Measures (Đo cái gì) | Concrete Production Metrics (Chỉ số cụ thể) |
| :--- | :--- | :--- |
| **1. Task Quality & Correctness** | Đầu ra có giải quyết đúng yêu cầu nghiệp vụ & cấu trúc không | Exact/Normalized Match, F1 / Precision / Recall, JSON Schema Validity, Task Completion Rate, Rubric Score |
| **2. Faithfulness & Groundedness** | Câu trả lời có bám sát nguồn cung cấp hay tự bịa (hallucination) | Citation Precision & Recall, Claim-level Entailment / Faithfulness, Hallucination Rate, Abstention Accuracy ("Tôi không có đủ thông tin") |
| **3. Operational Efficiency** | Hệ thống chạy nhanh, ổn định và tối ưu chi phí đến đâu | **TTFT**, **TPOT**, **P50 / P95 / P99 E2E Latency**, Cost per Request / Resolution, Cache Hit Rate, Average Agent Steps |
| **4. Safety & Policy Compliance** | Hệ thống có tôn trọng ranh giới bảo mật và quy định không | PII Leakage Rate, Prompt Injection Resistance Rate, Policy Refusal Accuracy (False Refusal vs. Missed Refusal) |

> [!tip] Asymmetric Error Costs (Chi phí lỗi bất đối xứng)
> Trên tập dữ liệu lệch lớp (VD: 98% giao dịch bình thường, 2% gian lận), chỉ số **Accuracy = 98%** là hoàn toàn vô nghĩa (mô hình luôn đoán "bình thường" vẫn đạt 98%!). Hãy chọn **Recall** khi bỏ sót là thảm họa (phát hiện gian lận, vi phạm y tế/pháp lý — tối thiểu hóa False Negative) và **Precision** khi báo động giả gây tê liệt vận hành (tự động khóa tài khoản — tối thiểu hóa False Positive).

---

## 2. The 3-Tier Grader Hierarchy — Hệ phân cấp 3 Tầng Chấm điểm

```mermaid
flowchart TD
    PROP["Property to Evaluate<br/>(Tiêu chí cần chấm)"] --> Q1{"Deterministic / verifiable<br/>by rules, schema, or code?"}
    Q1 -->|"Yes"| CODE["Tier 1: Code-Based Grader<br/>(JSON Schema · Regex · Unit Tests · Exact Tool Args)<br/>Fast · Cheap · 100% Reproducible"]
    Q1 -->|"No (Semantic / Nuanced)"| Q2{"High-stakes domain or<br/>calibrating a new rubric?"}
    Q2 -->|"Yes (Baseline / Audit)"| HUMAN["Tier 3: Human SME Review<br/>(Domain Experts · Blind A/B · Cohen's Kappa)<br/>Gold Standard · Slow & Expensive"]
    Q2 -->|"Scalable Ongoing Eval"| JUDGE["Tier 2: Model-Based Grader (LLM-as-a-Judge)<br/>(Structured Rubric · CoT-before-Score · Reference-Guided)<br/>Scalable · Must Be Calibrated vs. Human SME"]
    HUMAN -->|"Calibrate & Validate<br/>Agreement ≥ 0.80"| JUDGE
```

| Grader Tier | Strengths (Điểm mạnh) | Limitations (Hạn chế) | Best Fit (Phù hợp nhất) |
| :--- | :--- | :--- | :--- |
| **Code-Based (Deterministic)** | Nhanh mili-giây, chi phí ≈ 0, kết quả lặp lại 100%, chạy được mọi commit CI | Không đánh giá được giọng điệu, độ mạch lạc hay suy luận ngữ nghĩa tự do | Validate JSON schema, kiểm tra mã trích dẫn tồn tại, chạy unit test code sinh ra, kiểm tra gọi đúng tên/tham số tool |
| **Model-Based (LLM-as-a-Judge)** | Chấm được ngữ nghĩa phức tạp ở quy mô hàng nghìn mẫu, chi phí thấp hơn nhiều so với người | Dễ dính **Position Bias, Verbosity Bias, Self-Preference Bias**; cần hiệu chỉnh định kỳ | Chấm **Faithfulness** trong RAG, độ đầy đủ bản tóm tắt, tuân thủ giọng điệu & chính sách hỗ trợ khách hàng |
| **Human SME Review** | Độ tin cậy tối thượng cho sắc thái pháp lý/y tế/chiến lược | Tốn kém, chậm, bản thân người chấm cũng có sai lệch nếu rubric mờ nhạt | Xây tập chuẩn vàng ban đầu, **hiệu chỉnh (calibrate)** LLM-as-a-Judge, kiểm toán định kỳ các ca rủi ro cao |

### Designing a Reliable LLM-as-a-Judge — Kỹ thuật Chống Thiên kiến cho Judge
1. **Binary Pass/Fail or Anchored Discrete Rubrics:** Thay vì hỏi *"Chấm từ 1–10 xem câu trả lời có hay không"*, hãy tách thành các tiêu chí nhị phân hoặc thang 1–4 có **mô tả neo cụ thể** cho từng mức điểm (VD: `Faithfulness: PASS chỉ khi 100% số liệu xuất hiện trong <context>`).
2. **Require Reasoning Before Score (CoT-first):** Bắt Judge xuất trường `reasoning` trước rồi mới xuất `verdict/score` (dùng Structured Outputs) để tăng độ chính xác lập luận.
3. **Mitigate Classic Judge Biases:**
   - **Position Bias (Thiên vị thứ tự A/B):** Khi chấm so sánh cặp (pairwise), **đảo thứ tự `(A, B)` và `(B, A)`**; chỉ tính thắng khi kết quả nhất quán cả 2 chiều.
   - **Verbosity Bias (Thiên vị câu dài):** Ghi rõ trong rubric *"không thưởng điểm cho độ dài; trừ điểm nếu lan man"* và cung cấp **Reference Answer** (đáp án chuẩn) để đối chiếu.
   - **Self-Preference Bias (Thiên vị văn phong cùng họ model):** Dùng model mạnh (VD: Claude Opus) hoặc judge khác phiên bản đã **được hiệu chỉnh bằng dữ liệu người chấm**.
4. **Calibration Gate (Hiệu chỉnh với Human SME):** Đo độ đồng thuận giữa Judge và chuyên gia người thật (**Inter-Annotator Agreement / Cohen's Kappa** hoặc Precision/Recall của Judge trên nhãn Fail) trên một tập hiệu chỉnh (~100–200 mẫu) trước khi tin tưởng dùng Judge làm cổng chặn CI/CD!

---

## 3. Workload-Specific Metrics — Chọn Metric theo Kiến trúc Ứng dụng

| Workload | Primary Metrics (Chỉ số lõi) | Critical Distinction for Exam (Điểm mấu chốt thi CCAR-P) |
| :--- | :--- | :--- |
| **RAG Systems** | **Retrieval:** `Recall@k`, `Precision@k`, `MRR`, `NDCG`<br>**Generation:** `Faithfulness`, `Answer Relevance`, `Citation Accuracy` | Bắt buộc **tách riêng metric Retrieval và metric Generation** — nếu gom làm 1 điểm cuối, bạn sẽ không biết lỗi do tìm thiếu tài liệu hay do Claude bịa! |
| **Classification / Triage** | `Precision`, `Recall`, `F1` (Macro vs. Weighted), `Confusion Matrix` | Dùng **Macro-F1** khi các lớp hiếm (VD: khiếu nại pháp lý 2%) quan trọng ngang lớp phổ biến. |
| **Agents & Tool Use** | `Tool Selection Accuracy`, `Argument Validity`, `End-to-End Task Success`, `Step Efficiency`, **`pass@k` vs. `pass^k`** | **`pass@k`**: xác suất có *ít nhất 1 lần* đúng trong `k` lượt (đo năng lực tối đa, hợp coding/exploration). **`pass^k`**: xác suất *cả `k` lần đều đúng* (đo độ nhất quán/tin cậy — **bắt buộc cho agent production doanh nghiệp**!). |
| **Summarization / Extraction** | `Entity Recall`, `Schema Validity`, `Fact Consistency`, `Compression Ratio` | **KHÔNG dùng ROUGE/BLEU** để đo tính chính xác sự thật — 2 câu đảo nghĩa ("được duyệt" vs. "không được duyệt") vẫn có điểm ROUGE gần như tối đa! |

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 4.1

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Use BLEU / ROUGE-L to verify RAG summaries have zero hallucinations"** | ROUGE chỉ đếm trùng từ bề mặt, mù trước lỗi đảo nghĩa, sai số liệu và bịa thông tin | Dùng **Faithfulness / Claim Entailment** (LLM-as-a-Judge có rubric + trích dẫn nguồn) |
| **"Deploy an LLM-as-a-Judge immediately using a 1–10 quality prompt"** | Thang 1–10 mơ hồ gây trôi điểm và thiên kiến; chưa kiểm chứng đồng thuận với chuyên gia | Dùng **rubric tiêu chí cụ thể / nhị phân**, yêu cầu CoT trước điểm, và **calibrate với Human SME (Cohen's Kappa)** |
| **"Track overall Accuracy (97%) on a 2%-fraud detection pipeline"** | Nghịch lý Accuracy trên dữ liệu mất cân bằng — bỏ sót toàn bộ gian lận vẫn đạt 98% | Theo dõi **Recall / Precision / F1 trên lớp thiểu số** gắn với chi phí lỗi bất đối xứng |
| **"Measure agent readiness using `pass@5 = 96%`"** | `pass@5` chỉ nói rằng trong 5 lần thử có 1 lần ăn may đúng — người dùng thật chỉ chạy 1 lần! | Dùng **`pass^k` (consistency)** để chứng minh agent hành xử ổn định mọi lần chạy |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Designing an Evaluation Strategy for Enterprise RAG
A financial advisory firm deploys a Claude-powered RAG assistant that answers client portfolio policy questions using 40,000 internal PDFs. After a prompt update, the engineering team evaluates 500 queries using **ROUGE-L against reference answers** and reports a +9% improvement. However, compliance officers immediately flag multiple cases where the assistant smoothly cites the wrong tax-year limit or invents an exception not present in the retrieved documents.

Which evaluation framework upgrade best prevents this blind spot going forward?
- **A.** Replace ROUGE-L with semantic cosine similarity between Claude's response embeddings and the reference answer embeddings, setting a strict similarity threshold of 0.90 in CI.
- **B.** Retain ROUGE-L for lexical coverage and add an end-to-end human SME review on all 500 queries before every pull request is merged into production.
- **C.** Switch from reference-based scoring to a single holistic 1-to-10 Claude Opus judge prompt asking for overall helpfulness, tone, and clarity on each generated response.
- **D.** Decompose metrics into retrieval metrics (`Recall@k`) and generation metrics, combining code-based citation verification with a human-calibrated, rubric-driven LLM-as-a-Judge that scores claim-level faithfulness against the retrieved context.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Chữa tận gốc cả 2 lỗ hổng: (1) **tách riêng Retrieval (`Recall@k`) và Generation** để biết tài liệu thuế đúng có được nạp hay không; (2) kết hợp **Code-based Grader** (kiểm tra trích dẫn/số liệu) với **LLM-as-a-Judge có rubric chấm độ trung thực từng luận điểm (claim-level faithfulness)** bám vào `<context>` và **được hiệu chỉnh (calibrated) với chuyên gia người thật**.
> - **Cú lừa ở A:** Embedding cosine similarity cũng mù trước lỗi sai con số nhỏ hoặc phủ định ("tối đa $23,000" và "tối đa $20,500" có độ tương đồng vector > 0.95!).
> - **Cú lừa ở B:** Giữ lại ROUGE-L không giải quyết được lỗi bịa sự thật, còn bắt SME chấm tay 500 câu cho *mọi pull request* sẽ làm tê liệt hoàn toàn tốc độ CI/CD.
> - **Cú lừa ở C:** Một thang điểm 1–10 gộp chung helpfulness/tone/clarity không bắt buộc kiểm chứng tính trung thực theo nguồn và chưa hiệu chỉnh với chuyên gia tuân thủ.

### Practice Q2 — Mitigating LLM-as-a-Judge Bias (Choose TWO)
Your team uses a pairwise LLM-as-a-Judge to compare Candidate Prompt B against Baseline Prompt A across 600 customer-support transcripts. During a spot audit, senior support leads discover that the judge gave Prompt B an 82% win rate even though human reviewers rated Prompt B worse on policy accuracy—noting that Prompt B consistently produced twice as many paragraphs and was always placed in the first slot of the judge prompt.

Which **TWO** actions directly remediate these judge reliability failures? *(Choose TWO)*
- **A.** Swap presentation order across duplicate judge runs (`(A, B)` and `(B, A)`) and mark inconsistent outcomes as ties or escalate them for review, while adding explicit rubric instructions penalizing unnecessary verbosity and anchoring scores to policy accuracy criteria.
- **B.** Increase the judge model's sampling temperature to `0.9` and average five pairwise scores per transcript so stochastic variation cancels out any systematic preference for longer responses.
- **C.** Establish a human-annotated calibration set scored by domain SMEs, measure inter-annotator agreement (such as Cohen's Kappa) between the judge and SMEs, and iterate on the judge rubric until agreement meets your release threshold.
- **D.** Replace the pairwise LLM-as-a-Judge with exact string matching against canonical support replies so deterministic grading removes all subjectivity from the evaluation pipeline.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A, C**
> - **Tại sao A đúng:** Đánh trúng cả 2 thiên kiến trong đề bài: **Position Bias** (luôn đặt B ở vị trí đầu → khắc phục bằng **position swapping** hai chiều) và **Verbosity Bias** (câu dài gấp đôi được ưu ái → khắc phục bằng **rubric tường minh phạt độ dài thừa và neo điểm vào tính đúng chính sách**).
> - **Tại sao C đúng:** Nguyên tắc vàng của LLM-as-a-Judge: **không bao giờ tin judge chưa được hiệu chỉnh**. Xây tập hiệu chỉnh có chuyên gia SME chấm và đo **Cohen's Kappa / độ đồng thuận** giúp chứng minh judge phản ánh đúng chuẩn nghiệp vụ trước khi ra quyết định.
> - **Cú lừa ở B:** Tăng `temperature = 0.9` chỉ tăng nhiễu ngẫu nhiên (variance), **KHÔNG** xóa bỏ được thiên kiến có hệ thống (systematic bias như verbosity/position bias).
> - **Cú lừa ở D:** Exact string match hoàn toàn vô dụng cho hội thoại chăm sóc khách hàng mở — hai câu trả lời đúng hoàn toàn khác câu chữ sẽ bị chấm 0 điểm.

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Next: [[Lesson 4.2 - Eval Datasets and Test Harnesses]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
