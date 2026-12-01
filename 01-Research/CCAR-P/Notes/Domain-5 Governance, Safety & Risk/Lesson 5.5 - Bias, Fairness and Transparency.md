---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-5 Governance, Safety & Risk]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-5
  - lesson-5-5
---

# Lesson 5.5: Bias, Fairness and Transparency
*Thiên lệch, Công bằng & Minh bạch Hệ thống AI*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Diagnose sources of AI bias across data, RAG corpora, prompts, and **proxy variables**—and explain why **"Fairness Through Unawareness"** (merely dropping protected fields) fails. *(Chẩn đoán nguồn thiên lệch, bẫy biến đại diện và vì sao chỉ xóa trường nhạy cảm là không đủ)*
> 2. Design **disaggregated subgroup evaluations** and **counterfactual fairness tests** to detect hidden disparities masked by high aggregate metrics. *(Thiết kế đánh giá phân tách theo nhóm con và kiểm thử phản thực để bắt chênh lệch ẩn)*
> 3. Implement defensible **AI transparency, user disclosure, System/Model Cards, and grounded explanations** without falling into the **Unfaithful Chain-of-Thought (CoT)** trap. *(Thiết kế minh bạch, công khai AI, Model Card và giải thích bám bằng chứng — tránh bẫy dùng CoT thô làm bằng chứng giải trình)*

---

## 1. Sources of Bias & The Proxy Variable Trap — Nguồn Thiên lệch & Bẫy Biến Đại diện

Thiên lệch (Bias) trong hệ thống Claude doanh nghiệp **không chỉ đến từ dữ liệu pretraining của model** — rất nhiều trường hợp đến từ chính **tài liệu RAG nội bộ, tiêu chí lịch sử thiên vị, hoặc cách thiết kế prompt**:

- **Historical / Institutional Bias (Thiên lệch lịch sử):** Dùng dữ liệu quyết định cũ (VD: hồ sơ tuyển dụng hoặc duyệt vay 10 năm trước vốn đã thiên vị) làm **few-shot examples** hoặc kho RAG sẽ khiến Claude **khuếch đại nguyên xi thành kiến cũ** ở quy mô lớn!
- **Representation / Corpus Bias (Thiên lệch đại diện):** Kho tri thức hoặc bộ Golden Eval chỉ tập trung vào một ngôn ngữ, phương ngữ, hoặc nhóm khách hàng chính, khiến chất lượng tụt mạnh ở các nhóm thiểu số.
- **Prompt Framing & Anchoring Bias (Thiên lệch diễn đạt):** Câu lệnh chứa ngôn từ định kiến hoặc ví dụ few-shot thiếu cân bằng dẫn dắt model đánh giá lệch lạc.
- **Proxy Variable Leakage (Rò rỉ qua Biến Đại diện — Cực kỳ hay ra thi!):**
  - Nhiều nhóm chọn chiến lược **"Fairness Through Unawareness"** (chỉ xóa cột `gender`, `race`, `age`, `disability` khỏi input rồi tuyên bố hệ thống đã công bằng).
  - **Vì sao thất bại:** LLM cực giỏi suy luận ngữ cảnh từ **biến đại diện (proxy variables)** như **mã bưu chính (ZIP code)**, **tên ứng viên**, **tên trường đại học/câu lạc bộ**, **khoảng trống nghề nghiệp (career gaps)**, hoặc **phong cách ngôn ngữ/phương ngữ** — khiến sự chênh lệch đối xử vẫn tồn tại ngầm mà đội kỹ sư không hề hay biết!

---

## 2. Measuring & Mitigating Fairness — Đo lường & Giảm thiểu Thiên lệch

> [!important] CCAR-P Aggregate Metric Trap — Bẫy "Độ chính xác Tổng thể Cao"
> **EN:** High **aggregate accuracy** (e.g., 94% overall) frequently hides severe **subgroup disparities** (e.g., 97% accuracy for Group A vs. 72% for Group B). Fairness **cannot** be validated without **disaggregated subgroup evaluation** and **counterfactual perturbation testing**.
>
> **VI:** Điểm trung bình toàn hệ thống đạt **94%** vẫn có thể che giấu tỷ lệ từ chối sai lên tới **28%** đối với một nhóm nhân khẩu học thiểu số! Công bằng bắt buộc phải được **đo tách riêng theo từng nhóm con (disaggregated eval)** trước khi ra production và giám sát liên tục sau đó.

### Fairness Evaluation & Mitigation Toolkit — Bộ công cụ Đánh giá & Giảm thiểu

| Technique (Kỹ thuật) | How It Works (Cách thực hiện) | What It Catches / Fixes (Bắt được lỗi gì) |
| :--- | :--- | :--- |
| **Disaggregated Subgroup Evaluation** *(Đánh giá phân tách theo nhóm)* | Tính riêng Accuracy, **True Positive Rate (Equal Opportunity)**, **False Positive Rate**, và **Selection Rate (Demographic Parity)** cho từng nhóm con | Bắt ngay sự chênh lệch ẩn bị che khuất bởi chỉ số trung bình toàn cục |
| **Counterfactual / Perturbation Testing** *(Kiểm thử phản thực)* | Giữ nguyên 100% năng lực/dữ kiện trong hồ sơ, **chỉ đổi biến nhạy cảm hoặc proxy** (VD: đổi tên ứng viên, phương ngữ, mã vùng) rồi so sánh điểm/quyết định của Claude | Chứng minh trực tiếp xem model có bị ảnh hưởng bởi biến nhạy cảm hoặc biến đại diện hay không |
| **Structured Rubric-First Prompting** *(Chấm điểm theo tiêu chí tường minh)* | Ép Claude chấm từng **tiêu chí khách quan gắn trực tiếp với yêu cầu công việc/chính sách** kèm trích dẫn bằng chứng cụ thể trước khi tổng hợp | Giảm đánh giá cảm tính (*"culture fit"* mơ hồ) vốn là ổ chứa thiên lệch |
| **Audited & Balanced Few-Shot / RAG Corpora** | Kiểm duyệt tài liệu lịch sử và tập ví dụ few-shot để loại bỏ khuôn mẫu thiên vị; đa dạng hóa mẫu trong Golden Eval | Ngăn RAG và few-shot "dạy" lại thiên lệch lịch sử cho Claude |
| **Human Oversight & Appeal Channel** | Đặt **HITL** cho quyết định hệ trọng (tuyển dụng, tín dụng, bảo hiểm, y tế) + quy trình khiếu nại minh bạch | Đảm bảo quyền được con người xem xét lại (*contestability & redress*) |

---

## 3. Transparency, Disclosure & The Unfaithful CoT Trap — Minh bạch & Bẫy Giải thích CoT

```mermaid
flowchart TD
    SYS["Claude Enterprise System"] --> DISC["1. Clear AI Disclosure (User-Facing)<br/>Identify AI Interaction · State Scope & Limits · Easy Human Escalation"]
    SYS --> EXPL["2. Grounded & Verifiable Explanations<br/>Source Citations (doc_id/clause) · Structured Rubric Scores<br/>(NEVER Expose Raw CoT as Ground-Truth Legal Proof!)"]
    SYS --> DOCS["3. Governance Documentation<br/>System Cards / Model Cards · Intended vs. Out-of-Scope Uses<br/>Known Limitations · Subgroup Eval & Red-Team Results"]
    SYS --> MON["4. Ongoing Accountability & Redress<br/>Post-Deployment Subgroup Drift Monitoring · Formal Appeal Path"]
```

### Three Pillars of Enterprise Transparency — 3 Trụ cột Minh bạch
1. **User-Facing AI Disclosure (Công khai Tương tác với AI):**
   - Thông báo rõ ràng người dùng đang trò chuyện với AI hoặc xem nội dung do AI tạo ra (*không mạo danh nhân viên thật*).
   - Nêu rõ **giới hạn phạm vi** (VD: *"Trợ lý AI hỗ trợ tra cứu chính sách, không thay thế tư vấn pháp lý/y khoa chính thức"*) và cung cấp **lối thoát sang con người** rõ ràng.
2. **Grounded Explanations vs. Unfaithful Chain-of-Thought (Phân biệt Giải thích Có Căn cứ vs. CoT Không Trung thực):**
   - **Cú lừa kinh điển trong đề thi:** Nghĩ rằng chỉ cần cho hiển thị nguyên văn **Chain-of-Thought (CoT) / Extended Thinking** của Claude ra màn hình khách hàng là đã đạt "Explainable AI (XAI)"!
   - **Vì sao sai (2 lý do chí mạng):**
     1. **Unfaithfulness (Không trung thực với quá trình suy luận thực):** Nghiên cứu an toàn AI (kể cả của Anthropic) chỉ ra rằng CoT của LLM có thể là **lời hợp lý hóa hậu nghiệm (post-hoc rationalization)** — tức là model có thể bị ảnh hưởng bởi một yếu tố thiên vị hoặc gợi ý ẩn, nhưng trong CoT lại viết ra một lý do nghe rất "chính đáng" không phản ánh nguyên nhân thật!
     2. **Security & Privacy Leak:** CoT thô có thể làm lộ **System Prompt nội bộ, quy tắc chống gian lận, hoặc thông tin nhạy cảm** trong context.
   - **Giải pháp chuẩn:** Xuất **lời giải thích dựa trên bằng chứng kiểm chứng được** — gồm **bảng điểm từng tiêu chí tường minh (structured rubric)**, **trích dẫn chính xác nguồn/dữ kiện đầu vào**, và **nhật ký chính sách/quy tắc tất định** đã áp dụng!
3. **System Cards & Model Cards (Hồ sơ Minh bạch Hệ thống):**
   - Tài liệu quản trị sống (*living governance artifacts*) công bố cho kiểm toán nội bộ/khách hàng doanh nghiệp: **mục đích sử dụng được duyệt (*intended use*)**, **phạm vi cấm sử dụng (*out-of-scope*)**, **kết quả đánh giá theo nhóm con (subgroup metrics)**, **giới hạn đã biết**, và **lịch kiểm thử red-team định kỳ**.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 5.5

| Exam Trap (Bẫy) | Why It Fails (Tại sao sai) | Correct Architecture (Cách làm đúng) |
| :--- | :--- | :--- |
| **"Fairness Through Unawareness"** *(Chỉ xóa cột `gender`, `race`, `age` khỏi prompt)* | **Proxy Variables** (ZIP code, tên, trường học, văn phong, khoảng trống CV) vẫn truyền thiên lệch ngầm vào quyết định | Thực hiện **Disaggregated Subgroup Evals** + **Counterfactual Testing** + **Rubric-First Prompting** dựa trên tiêu chí công việc tường minh |
| **Declaring a screening system "fair" because overall accuracy is 95%** | Chỉ số trung bình toàn cục che giấu sự chênh lệch lớn (*disparate impact*) ở nhóm thiểu số | Báo cáo bắt buộc **chỉ số phân tách theo từng nhóm con** (TPR / FPR / Selection Rate parity) |
| **Exposing raw Extended Thinking / CoT traces to customers as legally defensible explanations** | **CoT có thể unfaithful (hợp lý hóa hậu nghiệm)** và làm lộ System Prompt/quy tắc nhạy cảm | Cung cấp **Structured Rubric Breakdown + Verifiable Source Citations + Deterministic Rule Audit Trail** |
| **Using historical "top-performer" decisions uncritically as few-shot examples** | Di truyền và khuếch đại **Historical Bias** của quá khứ sang mọi quyết định AI mới | Kiểm duyệt thiên lệch trên bộ few-shot & kho RAG; dùng ví dụ đại diện cân bằng theo tiêu chí khách quan |
| **Hiding that a customer-support or advisory agent is AI so users trust it more** | Vi phạm nguyên tắc **Transparency & AI Disclosure** (và nhiều quy định pháp lý như EU AI Act) | Công khai rõ ràng danh tính AI, giới hạn trách nhiệm và nút chuyển tiếp sang nhân viên người |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Detecting & Fixing Proxy Bias in an AI Recruiting Screener
A large enterprise builds a Claude-powered resume screening assistant to shortlist candidates for engineering interviews. To prevent bias, engineers stripped explicit demographic fields (`gender`, `age`, `ethnicity`) from resumes before sending them to Claude and used 10 historical "hired top-performer" resumes as few-shot examples. Pre-launch testing shows **93% overall agreement** with past hiring panels, yet an HR compliance audit discovers that qualified female candidates and candidates from non-traditional universities receive **26% lower shortlist rates** than equally qualified peers.

Which root-cause diagnosis and remediation plan aligns with CCAR-P best practices?
- **A.** Increase the number of historical "hired top-performer" few-shot examples from 10 to 30 so Claude learns a more stable statistical pattern of successful engineering candidates across the company's history.
- **B.** Add a stronger System Prompt instruction stating *"You must be 100% fair and unbiased across all demographic groups"* and raise the shortlist confidence threshold until overall agreement reaches 98%.
- **C.** Diagnose both historical bias in the past-hire few-shot examples and proxy variable leakage (e.g., names, university prestige, career-gap phrasing) despite stripping explicit demographic fields; remediate by replacing historical-hire few-shots with objective, job-relevant structured rubric scoring, running counterfactual perturbation tests and disaggregated subgroup fairness evaluations (TPR/selection-rate parity) as release gates, and requiring HITL review for adverse screening decisions.
- **D.** Strip additional text fields such as university names and graduation years, and stop collecting demographic metrics altogether during evaluation so the screening pipeline cannot process protected attributes at any stage.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Bắt trúng cả hai nguyên nhân gốc rễ: (1) Lấy 10 hồ sơ tuyển dụng cũ làm few-shot đã nạp thẳng **Historical Bias** vào prompt; (2) Chỉ xóa 3 trường nhân khẩu học (*Fairness Through Unawareness*) vẫn dính **Proxy Variable Leakage** (tên, trường học, văn phong, khoảng trống nghề nghiệp). Giải pháp trong **C** toàn diện chuẩn kiến trúc sư: chấm theo **structured job-relevant rubric** + **Counterfactual Testing** + **Disaggregated Subgroup Fairness Gates** + **HITL** cho quyết định loại hồ sơ!
> - **Cú lừa ở A:** Tăng từ 10 lên 30 hồ sơ cũ của chính lịch sử vốn thiên lệch sẽ càng **củng cố và khuếch đại** Historical Bias!
> - **Cú lừa ở B:** Câu khẩu hiệu *"be 100% fair"* chỉ là rào chắn mềm vô tác dụng trước bias ngầm; và cố đẩy **overall agreement** với hội đồng cũ lên 98% thực chất là ép AI sao chép trung thành hơn nữa thiên lệch của quá khứ!
> - **Cú lừa ở D (Bẫy cực tinh vi!):** Nghe có vẻ "bảo vệ quyền riêng tư", nhưng **ngừng thu thập/sử dụng dữ liệu phân nhóm trong môi trường đánh giá (offline fairness eval)** sẽ khiến tổ chức hoàn toàn **mù quáng (flying blind)** — không thể đo hay chứng minh đã xóa được chênh lệch 26% hay chưa!

### Practice Q2 — Designing Defensible Transparency & Explainability for Loan Pre-Qualification
A fintech lender deploys a Claude-assisted workflow that evaluates small-business loan applications using financial statements and policy documents retrieved via RAG. Regulators and business applicants require **(1)** clear transparency when AI is involved, and **(2)** an auditable, accurate explanation whenever an application is flagged for manual decline or additional underwriting review. An engineer proposes streaming Claude's raw **Extended Thinking / Chain-of-Thought** trace directly to applicants as the official adverse-action explanation.

Why should the Solutions Architect reject the raw-CoT proposal, and what should they build instead?
- **A.** Reject raw CoT solely because it increases output token costs; instead, ask Claude in a second prompt to summarize its Chain-of-Thought into two friendly sentences and display that summary as the official regulatory adverse-action notice.
- **B.** Reject raw CoT because LLM reasoning traces can be unfaithful post-hoc rationalizations (not guaranteed ground truth) and risk leaking internal policy/anti-fraud rules; instead, provide explicit user-facing AI disclosure, generate verifiable evidence-grounded explanations tied to deterministic financial-ratio checks, explicit rubric criteria, and exact policy citations, document limitations in a System Card, and provide a human review/appeal path.
- **C.** Accept the raw-CoT proposal because Extended Thinking is generated before the final answer, making it a mathematically faithful, legally auditable transcript of every factor influencing the lending decision.
- **D.** Avoid disclosing that AI assisted in the workflow to prevent applicant skepticism, and provide only a generic rejection code (*"Does not meet internal credit criteria"*) to minimize regulatory scrutiny.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Nêu chính xác 2 lý do cốt lõi bác bỏ việc trưng bày raw CoT làm giải trình pháp lý: **(1) CoT Unfaithfulness** (chuỗi suy luận của LLM có thể chỉ là lời hợp lý hóa hậu nghiệm, không đảm bảo phản ánh đúng trọng số nhân quả thật) và **(2) Rủi ro lộ quy tắc chống gian lận/chính sách nội bộ**. Thay vào đó, **B** thiết kế đầy đủ kiến trúc minh bạch chuẩn: **AI Disclosure** + **giải thích bám bằng chứng kiểm chứng được** (chỉ số tài chính tất định + bảng tiêu chí + trích dẫn điều khoản chính sách) + **System Card** + **kênh khiếu nại/duyệt lại bởi con người**!
> - **Cú lừa ở A:** Tóm tắt một CoT vốn không đảm bảo trung thực (unfaithful) thành 2 câu thân thiện vẫn **không biến nó thành bằng chứng giải trình đáng tin cậy** về mặt pháp lý!
> - **Cú lừa ở C:** Sai lầm khoa học nghiêm trọng — ngay cả khi sinh *trước* câu trả lời cuối, Extended Thinking/CoT của LLM vẫn **không phải là bản ghi toán học trung thực tuyệt đối** cho toàn bộ cơ chế ra quyết định nội tại của mạng nơ-ron!
> - **Cú lừa ở D:** Giấu việc sử dụng AI và chỉ trả mã từ chối chung chung vi phạm trực tiếp nguyên tắc **Transparency / AI Disclosure** lẫn quy định giải trình quyết định tín dụng (adverse-action notice)!

---

## 6. Related Links
- Parent Domain: [[Domain-5 Governance, Safety & Risk]]
- Previous: [[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP]]
- Next: [[Domain-6 Stakeholders & Lifecycle]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
