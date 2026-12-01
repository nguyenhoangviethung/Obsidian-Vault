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
  - lesson-4-3
---

# Lesson 4.3: A/B Tests and Iteration
*Thử nghiệm A/B & Quy trình Cải tiến Lặp có Kiểm soát*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Sequence **Offline Evals, Shadow Deployments, Canary Rollouts, and Live A/B Tests** in a safe release lifecycle. *(Sắp xếp đúng thứ tự từ Offline Eval → Shadow → Canary → Live A/B)*
> 2. Enforce **single-variable controlled iteration** to attribute metric changes cleanly without confounding. *(Cô lập từng biến thay đổi để quy kết nguyên nhân chính xác)*
> 3. Design statistically valid online A/B tests with **user/session sticky bucketing**, sufficient sample size, and **guardrail metrics**. *(Thiết kế A/B test hợp lệ với phân nhánh dính theo người dùng/phiên và chỉ số hàng rào)*
> 4. Make disciplined **promote vs. rollback** decisions when primary business metrics trade off against safety, latency, or cost. *(Ra quyết định đẩy lên hay rollback khi các chỉ số đánh đổi nhau)*

---

## 1. The Disciplined Iteration Pipeline — Luồng Cải tiến & Triển khai An toàn

Offline Eval chứng minh hệ thống **an toàn và đạt chuẩn trên tập chuẩn vàng**; nhưng chỉ Online Experiment mới đo được **hành vi thật của người dùng cuối** (tỷ lệ tự giải quyết, CSAT, chuyển đổi doanh thu). Hai giai đoạn này **bổ trợ, không thay thế nhau**.

```mermaid
flowchart TD
    H["1. Formulate Hypothesis<br/>(Change ONE Variable: Prompt OR Model OR Retrieval)"] --> OFF["2. Offline Golden Dataset Gate<br/>(Must Pass Core + Held-Out + Safety Floor)"]
    OFF -->|"Regression Detected"| ITER["Diagnose & Refine Offline"]
    OFF -->|"Pass"| SHAD["3. Shadow Mode (Optional for High-Risk)<br/>(Mirror Live Traffic · Zero User Impact · Compare Outputs)"]
    SHAD --> CAN["4. Canary / Controlled A-B Rollout<br/>(5–10% → 50/50 Split · Sticky User/Session Bucketing)"]
    CAN --> STAT{"5. Statistical Significance<br/>& Guardrail Metrics Intact?<br/>(P95 Latency · Cost · Refusals · Safety)"}
    STAT -->|"Guardrail Violated or No Lift"| RB["Automatic / Immediate Rollback<br/>& Log Incident to Golden Set"]
    STAT -->|"Validated Win"| PROM["6. Promote to 100% Production<br/>& Update Baseline Pin"]
```

---

## 2. Comparing Deployment & Experimentation Strategies — So sánh 4 Chiến lược

| Strategy (Chiến lược) | How It Works (Cơ chế) | User Risk (Rủi ro UX) | Inference Cost Impact (Ảnh hưởng chi phí) | Best Used When (Khi nào dùng) |
| :--- | :--- | :---: | :---: | :--- |
| **Offline Eval Only** | Chạy trên Golden Dataset + Held-Out Set trong staging/CI | **Zero** | Thấp (chạy trên tập cố định) | **Bắt buộc làm bước 1** cho mọi thay đổi prompt, model, retrieval, tool |
| **Shadow Deployment (Dark Launch)** | Nhân bản request thật gửi song song tới bản mới; **chỉ trả kết quả bản cũ cho user**, ghi log đối chiếu ngầm | **Zero** | **≈ 2× chi phí inference** trong thời gian chạy shadow | Hệ thống rủi ro cao (tài chính, y tế, pháp lý), thay đổi kiến trúc/model lớn cần kiểm tra latency & lỗi trên traffic thật mà **không ảnh hưởng khách hàng** |
| **Canary Rollout** | Đẩy dần 1% → 5% → 25% → 100% lưu lượng thật sang bản mới kèm theo dõi lỗi tự động | **Thấp (có giới hạn bán kính nổ)** | ≈ 1× (không nhân đôi) | Phát hành thay đổi đã qua offline/shadow; kiểm chứng độ ổn định vận hành (rate limits, latency, error rate) ở quy mô tăng dần |
| **Live A/B Test** | Chia ngẫu nhiên có kiểm soát (VD: 50/50 hoặc 80/20) giữa Control (A) và Treatment (B) để đo **business KPI** | **Có kiểm soát** | ≈ 1× | Khi cần chứng minh **tác động hành vi người dùng thật** (CSAT, resolution rate, tỷ lệ leo thang gặp nhân viên) với ý nghĩa thống kê |

---

## 3. Rules of Controlled A/B Testing — 5 Kỷ luật Thống kê & Kỹ thuật

1. **Isolate One Variable at a Time (Cô lập biến):**
   - Nếu bạn cùng lúc đổi từ **Opus → Sonnet**, viết lại **System Prompt**, và tăng **RAG `top_k` từ 5 → 10**, rồi thấy độ chính xác tăng +2% nhưng chi phí tăng +15%, bạn sẽ **không thể biết** yếu tố nào gây tăng chất lượng và yếu tố nào gây lãng phí!
   - *(Ngoại lệ: Khi đã kiểm nghiệm từng biến ở offline, bạn có thể đóng gói tổ hợp thắng cuộc thành 1 bản Treatment B duy nhất để A/B với baseline sản xuất A — miễn là hiểu rằng kết quả A/B đo hiệu quả của cả gói đó).*
2. **Sticky Bucketing (Phân nhánh dính theo User hoặc Session):**
   - Trong ứng dụng chat đa lượt hoặc cổng hỗ trợ khách hàng, **tuyệt đối không** chia A/B ngẫu nhiên theo từng request lẻ (`random()` mỗi lượt gọi). Phải hash theo `user_id` hoặc `session_id` để 1 người dùng nhận trải nghiệm nhất quán xuyên suốt phiên!
3. **Pre-Define Sample Size & Avoid "Peeking" (Không dừng sớm cảm tính):**
   - Tính trước kích thước mẫu tối thiểu (Statistical Power) và thời gian chạy (thường tối thiểu 1–2 chu kỳ tuần để tránh lệch ngày thường vs. cuối tuần và hiệu ứng tò mò **Novelty Effect**).
   - Dừng test ngay ngày thứ 2 chỉ vì thấy bản B đang dẫn +4% (**Peeking / Early Stopping**) gây tỷ lệ dương tính giả (False Positive) cực cao!
4. **Pair Primary Metrics with Hard Guardrail Metrics (Gắn chỉ số đích với Hàng rào cứng):**
   - **Primary Metric:** Thứ bạn muốn tối ưu (VD: Self-Service Resolution Rate, CSAT).
   - **Guardrail Metrics:** Thứ **KHÔNG được phép tệ đi** quá ngưỡng (VD: P95 Latency ≤ 3.0s, Hallucination/Policy Violation Rate ≤ 0.5%, Cost/Session ≤ $0.08, Human Escalation Rate). Nếu Primary thắng nhưng Guardrail vỡ → **KHÔNG promote**!
5. **Fast Rollback via Versioned Configs:**
   - Mọi biến thể (model snapshot ID, prompt version, retrieval params) phải được quản lý bằng **Feature Flags / Versioned Configs** để có thể **rollback tức thì trong vài giây** mà không cần build lại code.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 4.3

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Test a brand-new unverified prompt via 50/50 live A/B test to get real feedback faster"** | Đẩy thẳng prompt chưa qua offline eval lên 50% khách hàng thật gây rủi ro sự cố diện rộng | **Offline Golden Eval Gate trước** → sau đó mới Shadow / Canary / A/B |
| **"Bundle a model switch, new chunking, and prompt rewrite into one experiment to save time"** | **Confounding variables** — không thể tách bạch biến nào cải thiện, biến nào gây hồi quy | **Cô lập từng biến một** trong quá trình thử nghiệm & tinh chỉnh |
| **"Assign each incoming chat turn randomly to Variant A or B for balanced traffic"** | Phá vỡ tính nhất quán hội thoại đa lượt và làm nhiễu hoàn toàn chỉ số cấp phiên/CSAT | Dùng **User-level / Session-level Sticky Bucketing** |
| **"Stop the A/B test after 18 hours because Variant B leads by +5% on 80 conversations"** | Thiếu cỡ mẫu thống kê (**Peeking**), dễ bị nhiễu theo khung giờ hoặc hiệu ứng mới lạ | Chạy đủ cỡ mẫu đã tính trước (và đủ chu kỳ tuần) trước khi kết luận |
| **"Use Shadow Deployment to measure whether users click 'Thumbs Up' more often"** | Ở Shadow Mode người dùng **không bao giờ nhìn thấy** câu trả lời của bản mới → không đo được phản hồi UX! | Dùng Shadow để đo **độ ổn định kỹ thuật, latency & so sánh ngầm đầu ra**; dùng **A/B Test** để đo hành vi/CSAT người dùng |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Untangling a Confounded Optimization Initiative
A product team wants to improve their Claude-powered contract review assistant. In a single sprint, engineers simultaneously (1) switched from a pinned Sonnet snapshot to Haiku, (2) rewrote the system prompt with new XML instructions, and (3) increased RAG retrieval from `top_k = 4` to `top_k = 12`. When tested on the staging eval suite, overall clause-extraction F1 dropped by 6.5% while token costs rose by 18%. Stakeholders now debate whether to abandon Haiku or revert the RAG change.

What is the most rigorous architectural course of action?
- **A.** Revert only the model change back to Sonnet while keeping the new XML prompt and `top_k = 12`, because model capability drops are statistically the dominant cause of F1 regressions in legal workflows.
- **B.** Launch a four-way live production A/B test immediately across 100% of active legal reviewers to observe which combination achieves the highest real-world acceptance rate over the next 48 hours.
- **C.** Restore the pinned baseline configuration, isolate and test each variable independently (prompt change alone, `top_k` sweep alone, and model tier alone) on the offline Golden Dataset, and combine only changes proven to improve target metrics without violating cost or accuracy guardrails.
- **D.** Keep all three changes together and add 10 few-shot legal clause examples to the system prompt so Haiku can compensate for the wider `top_k = 12` context window.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Ba thay đổi gộp chung đã tạo ra **confounding variables** (có thể `top_k = 12` gây nhiễu Lost in the Middle *lẫn* tăng 18% chi phí token, trong khi XML prompt lại tốt hoặc Haiku lại gây tụt điểm — không ai biết chắc nếu không tách biến!). Quay về baseline ghim cố định và **kiểm nghiệm cô lập từng biến trên tập Golden Dataset ngoại tuyến** cho phép quy kết chính xác nguyên nhân trước khi ghép tổ hợp tối ưu.
> - **Cú lừa ở A:** Đoán cảm tính để giữ lại `top_k = 12` (rất có thể chính nó là thủ phạm vừa làm tăng 18% chi phí vừa nhồi rác làm tụt F1!).
> - **Cú lừa ở B:** Đẩy một tổ hợp đang bị tụt -6.5% F1 lên 100% người dùng pháp lý thật trong 48 giờ là vi phạm nghiêm trọng nguyên tắc an toàn phát hành và vẫn chưa đủ cỡ mẫu.
> - **Cú lừa ở D:** Đắp thêm biến thứ 4 (10 few-shot examples) lên trên một thí nghiệm đang rối mù càng làm mất khả năng truy vết nguyên nhân và tăng thêm chi phí token.

### Practice Q2 — Choosing the Right Online Experimentation & Guardrail Design
A retail bank has validated a new Claude Sonnet prompt and reranking pipeline offline for its live multi-turn customer support chat (passing all Golden Dataset and Held-Out thresholds). Leadership wants to prove that the new version improves **self-service issue resolution rate** in production before a full rollout, while strictly guaranteeing that **P95 latency stays under 2.5 seconds**, **policy refusal accuracy does not regress**, and **customers never experience abrupt style changes mid-conversation**.

Which rollout and experimentation design best meets every requirement?
- **A.** Run a two-week Shadow Deployment mirroring 100% of live chat requests to the new pipeline, and promote the new pipeline to production if shadow logs show higher self-service issue resolution rates than the current system.
- **B.** Perform a 50/50 per-request randomized A/B test so every incoming chat message is independently routed to Control or Treatment, stopping the test as soon as Treatment shows a +3% resolution lead on the first 200 messages.
- **C.** Deploy directly to 100% of production traffic during off-peak weekend hours and compare Monday-to-Friday resolution rates against the prior week's historical baseline to avoid A/B routing infrastructure overhead.
- **D.** Run a brief Shadow Deployment (or low-percentage Canary) to verify live P95 latency and stability, then execute a Live A/B Test using sticky user/session bucketing with pre-calculated statistical sample size, measuring self-service resolution as the primary metric alongside automated guardrail alerts (P95 latency, policy refusals, escalation rate) tied to instant config rollback.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Phối hợp chuẩn mực từng công cụ đúng mục đích: dùng **Shadow/Canary ngắn** để xác thực vận hành thực tế, sau đó dùng **Live A/B Test** (duy nhất đo được tỷ lệ tự giải quyết của người dùng thật!) với **sticky user/session bucketing** (giữ nhất quán xuyên suốt phiên chat), đủ **cỡ mẫu thống kê**, và khóa **Guardrail Metrics + Rollback tức thì**.
> - **Cú lừa ở A (Bẫy kinh điển về Shadow Mode):** Trong Shadow Mode, người dùng **chỉ thấy câu trả lời của hệ thống cũ**, nên **KHÔNG THỂ đo được self-service issue resolution rate** của hệ thống mới từ hành vi người dùng!
> - **Cú lừa ở B:** Chia ngẫu nhiên **per-request** khiến khách hàng nhảy qua lại giữa 2 phong cách ngay giữa cuộc hội thoại (vi phạm yêu cầu đề!), cộng thêm lỗi **peeking/early stopping** ở 200 tin nhắn.
> - **Cú lừa ở C:** So sánh tuần này với tuần trước (**pre/post comparison**) bị nhiễu nặng bởi yếu tố thời vụ/sự kiện ngân hàng (ngày trả lương, sự cố thẻ) nên không chứng minh được quan hệ nhân quả.

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Previous: [[Lesson 4.2 - Eval Datasets and Test Harnesses]]
- Next: [[Lesson 4.4 - Diagnosing Claude System Failures]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
