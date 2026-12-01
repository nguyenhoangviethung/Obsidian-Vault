---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-6 Stakeholders & Lifecycle]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-6
  - lesson-6-3
---

# Lesson 6.3: Feedback Loops, Expectations and SLAs
*Vòng Phản hồi, Quản trị Kỳ vọng & Cam kết SLA/SLO*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Distinguish **SLI, SLO, SLA, and Error Budgets** for Claude systems—setting realistic operational SLAs with safety buffers above upstream API dependencies. *(Phân biệt SLI/SLO/SLA/Error Budget và đặt SLA thực tế có vùng đệm cho hệ thống dùng Claude)*
> 2. Avoid the **AI SLA Trap**: never contractually promise 100% LLM semantic accuracy; govern quality via **SLOs, fallback paths, and escalation guarantees**. *(Tránh bẫy ký SLA hứa 100% độ chính xác LLM; quản trị chất lượng qua SLO & fallback)*
> 3. Engineer a **closed-loop production feedback pipeline** combining implicit behavioral telemetry + structured failure taxonomy → **Golden Dataset** promotion → regression-gated fixes. *(Xây vòng phản hồi khép kín biến tín hiệu thật thành Golden Dataset)*
> 4. Design **calibrated user expectations & UI affordances** that prevent both **Automation Bias** (blind trust) and **Algorithm Aversion** (abandonment after one mistake). *(Thiết kế kỳ vọng và giao diện chống cả tin mù quáng lẫn tẩy chay AI)*

---

## 1. SLI → SLO → SLA & Error Budgets for Claude Systems

| Term *(Thuật ngữ)* | Definition *(Định nghĩa)* | Claude Production Examples *(Ví dụ thực tế)* | Golden Rule *(Luật vàng thi CCAR-P)* |
| :--- | :--- | :--- | :--- |
| **SLI** *(Service Level Indicator)* | Chỉ số đo đạc định lượng thực tế (tỷ lệ thành công/tổng yêu cầu) | P95 TTFT, % phản hồi đúng JSON schema, % câu trả lời có trích dẫn hợp lệ, tỷ lệ HTTP 2xx | Phải đo tự động được ở biên người dùng (không đo cảm tính) |
| **SLO** *(Service Level Objective)* | Mục tiêu nội bộ đội kỹ thuật cam kết giữ cho từng SLI | Uptime ≥ 99.8%, P95 TTFT ≤ 2.5s, Schema Validity ≥ 99.5%, Groundedness ≥ 95% trên Golden Set | Luôn **chặt hơn SLA** để đội kỹ thuật kịp xử lý trước khi vỡ hợp đồng |
| **SLA** *(Service Level Agreement)* | Hợp đồng pháp lý/thương mại với khách hàng (có phạt tiền/credit nếu vi phạm) | Uptime dịch vụ (bao gồm chế độ fallback) ≥ 99.5%, thời gian chuyển tiếp sang nhân viên ≤ 2 phút | **Bảo thủ hơn SLO**; tính cả rủi ro lỗi API nhà cung cấp thượng nguồn; **KHÔNG hứa 100% accuracy LLM** |
| **Error Budget** *(Ngân sách lỗi)* | Biên lỗi cho phép = `100% - SLO` trong một chu kỳ (VD: 30 ngày) | SLO 99.8% → được phép lỗi tối đa 0.2% (~86 phút/tháng). Nếu cháy budget → đóng băng feature mới, ưu tiên sửa độ ổn định | Công cụ khách quan điều tiết giữa tốc độ ra tính năng và độ tin cậy |

> [!warning] Two Classic AI SLA Traps — Hai Bẫy SLA Chết người
> 1. **Upstream Dependency Ceiling:** Nếu API nhà cung cấp model thượng nguồn có SLA 99.9% mà bạn ký SLA **99.99%** cho tính năng chỉ chạy duy nhất 1 vùng/1 endpoint không có fallback → bạn **chắc chắn vi phạm hợp đồng**! Muốn SLA cao hơn thượng nguồn phải có **Graceful Degradation** (cache, fallback sang quy trình thường/tìm kiếm không LLM, hoặc multi-region/provider).
> 2. **Deterministic SLA on Probabilistic Output:** Không bao giờ gắn điều khoản phạt tài chính vào *"0% ảo giác"* hay *"100% phân loại chính xác"*. Thay vào đó, cam kết **SLA vận hành** (availability, latency, fallback, human escalation time, auditability) và giám sát **Quality SLOs** nội bộ kèm cơ chế tự kích hoạt cảnh báo/rollback khi tụt ngưỡng!

---

## 2. Closed-Loop Feedback Pipeline — Biến Phản hồi Thực thành Sức mạnh Hệ thống

Nút "Thumbs Up / Thumbs Down" đơn độc thường tạo ra **nhiễu cao, tín hiệu thấp**: người dùng bấm chê nhưng kỹ sư không biết là do *tài liệu RAG cũ, Claude bịa số liệu, sai định dạng, hay chỉ do giọng văn dài dòng* — dẫn đến lỗi kinh điển là **sửa prompt mò (whack-a-mole)** gây vỡ các ca đang chạy đúng!

```mermaid
flowchart TD
    S1["1. Capture Dual Signals in Production<br/>Implicit (edit distance, acceptance, escalation, abandonment)<br/>+ Explicit (structured thumbs-down + failure reason taxonomy)"] --> S2["2. Triage & Root-Cause Attribution<br/>Retrieval/Stale Doc? · Prompt/Instructions? · Tool Error? · Model Limit?"]
    S2 --> S3["3. Curate & Promote to Golden Dataset<br/>Anonymize PII · SME-verified expected output · Version in Git"]
    S3 --> S4["4. Targeted Fix + Regression Eval Gate<br/>Fix the true layer (RAG/Code/Prompt) · Run full CI/CD Golden Set"]
    S4 --> S5["5. Controlled Rollout & Monitor SLOs<br/>Canary/Shadow · Verify error-rate drop without regressions"]
    S5 -. "Continuous production telemetry" .-> S1
```

### Implicit vs. Explicit Feedback Signals — Kết hợp 2 Nguồn Tín hiệu

- **Implicit Signals (Tín hiệu hành vi ẩn — thu được 100% phiên dùng):**
  - **Edit Distance / Acceptance Rate:** Nhân viên giữ nguyên bản nháp của Claude hay phải sửa 60% nội dung?
  - **Escalation / Override Rate:** Tỷ lệ ca buộc phải chuyển tay cho người xử lý hoặc bị người duyệt bác bỏ.
  - **Abandonment / Re-query Rate:** Người dùng hỏi đi hỏi lại cùng 1 ý trong 2 phút (dấu hiệu câu trả lời vô ích).
- **Explicit Signals (Tín hiệu chủ động có cấu trúc):**
  - Bắt buộc gọn nhẹ (1–2 click): khi bấm **Thumbs Down**, hiện 4–5 nhãn **Reason Taxonomy** rõ ràng (*Outdated policy / Wrong citation / Missing key fact / Format issue / Tone*), không bắt viết bài luận dài.

---

## 3. Managing Expectations: Avoiding Automation Bias & Algorithm Aversion

- **Automation Bias (Thiên kiến tự động hóa — Tin mù quáng):** Khi AI trả lời trôi chảy và đúng 95% số ca, người duyệt dễ nảy sinh tâm lý bấm *"Approve"* liên tục mà không đọc kỹ → lọt 5% lỗi nghiêm trọng.
  - **Cách chống bằng kiến trúc UI/Quy trình:** Hiển thị **inline citations** trỏ thẳng câu gốc, làm nổi bật vùng độ tin cậy thấp/ngoại lệ, kiểm tra ngẫu nhiên định kỳ (audit sampling), không hiển thị điểm tự tin giả tạo.
- **Algorithm Aversion (Tẩy chay thuật toán — Mất niềm tin sau 1 lỗi):** Do kỳ vọng ban đầu bị thổi phồng quá mức ("AI thay thế hoàn hảo"), chỉ cần gặp 1 lỗi ngớ ngẩn là người dùng quay lưng hẳn.
  - **Cách chống:** Truyền thông rõ **phạm vi AI giỏi & giới hạn AI yếu** ngay khi onboarding, cho phép **1-click override / báo lỗi** và thông báo lại cho người dùng khi phản hồi của họ đã được sửa (*"You said, we fixed"*).

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Designing Enforceable SLAs for a Customer-Facing Claude Feature *(Choose TWO)*
A B2B SaaS company is launching a Claude-powered contract-clause explainer inside its enterprise platform. Enterprise customers demand a formal **SLA** in their annual contracts before enabling the feature. The underlying Claude API endpoint carries a vendor availability SLA of 99.9%, and offline testing shows 95.8% citation-verified accuracy on the golden dataset.

Which **TWO** architectural and contractual practices follow CCAR-P SLA/SLO principles? *(Choose TWO)*
- **A.** Publish an external customer SLA guaranteeing 99.95% AI availability and ≥ 98% semantic accuracy with service-credit penalties, relying on automatic retry loops to exceed the upstream API's 99.9% availability.
- **B.** Set internal operational SLOs tighter than external SLAs (e.g., internal availability SLO 99.8% vs. external SLA 99.5%) so the engineering team maintains an error budget buffer and can intervene before breaching customer contracts.
- **C.** Exclude all AI quality metrics from internal monitoring once the SLA is signed, tracking only HTTP 200 status codes so engineering alerts stay low-noise during peak usage.
- **D.** Scope the external SLA to enforceable operational guarantees (service availability backed by graceful degradation / non-LLM fallback search, P95 response latency, and human escalation timelines) while governing probabilistic accuracy and groundedness via internal SLOs, continuous evals, and automated rollback triggers rather than a 100% accuracy contract.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B, D**
> - **Tại sao B đúng:** Nguyên tắc nền tảng của SRE/CCAR-P: **Internal SLO phải chặt hơn External SLA** để tạo vùng đệm (**error budget**), giúp đội ngũ phát hiện suy giảm và hành động trước khi chạm ngưỡng phạt hợp đồng.
> - **Tại sao D đúng:** Phân tách rạch ròi điều gì **ký SLA được** (tính khả dụng có **graceful degradation/fallback** khi API thượng nguồn trục trặc, P95 latency, thời gian leo thang sang người) và điều gì **quản trị bằng Quality SLO nội bộ** (độ chính xác xác suất, groundedness, đánh giá liên tục + rollback) thay vì ký cam kết 100% không ảo giác.
> - **Cú lừa ở A (Bẫy kép rất tinh vi!):** Thứ nhất, không thể dùng mỗi retry loop để cam kết SLA **99.95% cao hơn cả 99.9%** của API thượng nguồn khi thiếu kiến trúc fallback/multi-provider (nếu vùng API sập 20 phút, retry chỉ làm nặng thêm!). Thứ hai, cam kết phạt tiền ở mức **≥ 98% semantic accuracy** trong khi thực tế golden set mới đạt 95.8% là tự ký án phạt cho chính mình!
> - **Cú lừa ở C:** Chỉ theo dõi HTTP 200 mà bỏ giám sát chất lượng AI khiến hệ thống trả về 200 OK nhưng chứa đầy câu trả lời sai/ảo giác (**silent degradation**) mà không ai biết!

### Practice Q2 — Fixing a Noisy, Low-Signal Production Feedback Loop
Three months after launching an internal Claude IT-support copilot, support agents click the thumbs-down button on 22% of suggestions, yet no free-text comments are left. In response, an engineer manually reads 15 random thumbs-down logs each Friday and edits the System Prompt directly in production. Over the next month, overall agent acceptance actually drops from 74% to 61%, and previously working VPN troubleshooting flows start failing.

What is the best way to redesign this feedback loop?
- **A.** Pair implicit behavioral telemetry (agent edit rate, acceptance, escalation) with a lightweight structured failure-reason taxonomy on thumbs-down clicks (e.g., *stale KB article, wrong troubleshooting step, hallucinated command, tone*), triage failures to identify the true root cause (RAG index vs. prompt vs. tool), promote anonymized verified failures into a versioned Golden Dataset, and gate every prompt or retrieval change through automated CI/CD regression evals.
- **B.** Require support agents to complete a mandatory 150-word root-cause explanation before closing any ticket where they clicked thumbs-down, ensuring engineers receive rich qualitative feedback for every single dislike.
- **C.** Replace human review with an automated nightly job that feeds all raw thumbs-down conversations directly into Claude Opus to rewrite and auto-deploy an improved System Prompt every morning.
- **D.** Remove the thumbs-down button from the UI to eliminate noisy anecdotal signals, and instead conduct a semi-annual satisfaction survey with IT department managers.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Xử lý trúng cả 3 căn bệnh của tình huống: (1) Thiếu tín hiệu nguyên nhân → bổ sung **implicit telemetry** + **structured reason taxonomy** gọn nhẹ; (2) Chẩn đoán nhầm lớp lỗi (rất có thể do **tài liệu KB cũ trong RAG** chứ không phải System Prompt!) → **triage root cause** trước khi sửa; (3) Sửa mò trên prod làm hỏng ca VPN cũ (**regression**) → đưa ca lỗi đã ẩn danh & kiểm chứng vào **Golden Dataset** và bắt buộc chạy qua **CI/CD regression eval** trước khi deploy!
> - **Cú lừa ở B (Nghe rất "chi tiết"):** Bắt nhân viên trực tổng đài viết bài luận 150 từ mỗi lần bấm chê sẽ tạo ma sát cực lớn → họ sẽ **ngừng bấm thumbs-down hoàn toàn**, làm mù dữ liệu lỗi!
> - **Cú lừa ở C (Bẫy "Self-Optimizing AI"):** Để LLM tự đọc log thô rồi **tự sửa & auto-deploy System Prompt** mỗi sáng không qua người duyệt hay regression eval là công thức đảm bảo gây **prompt drift, prompt injection từ log**, và vỡ production!
> - **Cú lừa ở D:** Xóa kênh phản hồi thời gian thực và chờ khảo sát 6 tháng/lần với quản lý (không phải người dùng trực tiếp) khiến vòng phản hồi bị đứt gãy hoàn toàn.

---

## 5. Related Links
- Parent Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Previous: [[Lesson 6.2 - Presenting Decisions and Trade-Offs]]
- Next: [[Lesson 6.4 - Architecture Docs and Deployment Guides]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
