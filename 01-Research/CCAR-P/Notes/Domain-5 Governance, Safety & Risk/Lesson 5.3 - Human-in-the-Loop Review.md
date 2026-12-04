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
  - lesson-5-3
---

# Lesson 5.3: Human-in-the-Loop Review
*Kiểm duyệt Có Con người trong Vòng lặp (HITL)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Design **risk-tiered HITL routing** based on **blast radius, reversibility, regulatory impact, and calibrated confidence** instead of blanket 100% manual approval. *(Thiết kế phân tầng HITL theo mức thiệt hại, tính đảo ngược và độ tin cậy đã hiệu chỉnh)*
> 2. Architect **high-signal HITL review workflows** (evidence diffs, source citations, structured reason codes, safe timeout fallbacks) that maximize reviewer accuracy and throughput. *(Thiết kế luồng duyệt trực quan kèm bằng chứng, mã lý do và xử lý quá hạn an toàn)*
> 3. Prevent **Rubber-Stamping & Automation Bias** and close the loop by feeding human overrides back into **Golden Datasets** and eval suites. *(Ngăn chặn duyệt ẩu/thiên lệch tự động hóa và biến phản hồi người duyệt thành dữ liệu cải tiến hệ thống)*

---

## 1. Risk-Tiered Autonomy & HITL Placement — Phân tầng Tự chủ & Điểm Đặt Cổng HITL

Một sai lầm phổ biến của các nhóm mới triển khai AI là xem HITL như công tắc nhị phân (*"hoặc tự động 100%, hoặc bắt người duyệt 100%"*). Kiến trúc sư CCAR-P phân tầng quyền tự chủ dựa trên **2 trục cốt lõi**: **Reversibility (Có hoàn tác được không?)** và **Blast Radius (Bán kính thiệt hại tài chính/pháp lý/an toàn)**.

```mermaid
flowchart TD
    REQ["Claude Draft / Proposed Tool Action"] --> TRIAGE["Deterministic Risk & Policy Triage<br/>Check Action Type · Financial Impact · Grounding · Confidence"]
    TRIAGE -->|"Tier 1: Low Risk & Reversible<br/>(e.g., internal draft, FAQ lookup)"| AUTO["Fully Automated Execution<br/>+ Async Random Sampling Audit (HOTL)"]
    TRIAGE -->|"Tier 2: Moderate Risk / Edge Case<br/>(Low Retrieval Score · Policy Ambiguity)"| COND["Conditional / Exception-Based HITL<br/>Route Only Flagged Cases to Specialist Queue"]
    TRIAGE -->|"Tier 3: High Risk / Irreversible<br/>(Wire Transfer · Legal Filing · Clinical Order)"| MAND["Mandatory Synchronous HITL Gate<br/>Explicit Human Auth Token (or Dual-Control)"]
    COND --> DEC["Human Decision: Approve / Edit / Reject<br/>(With Mandatory Structured Reason Code)"]
    MAND --> DEC
    DEC -->|"Approved / Edited"| EXEC["Execute Action + Immutable Audit Log"]
    DEC -->|"Rejected / Timeout Safe Hold"| HOLD["Block Action + Notify Requester"]
    DEC -->|"Overrides & Edge Cases"| EVAL["Closed-Loop Feedback → Golden Eval Dataset<br/>Improve Prompts · Guardrails · Routing Thresholds"]
```

### The 4-Level HITL Spectrum — Thang 4 Cấp độ Giám sát Con người

| Tier (Cấp độ) | Mode (Chế độ) | Characteristics (Đặc điểm tác vụ) | Typical Examples (Ví dụ điển hình) |
| :-: | :--- | :--- | :--- |
| **1** | **Full Automation** *(Tự động hoàn toàn)* | Rủi ro thấp, dễ hoàn tác, đầu ra đã kiểm chứng tất định | Tóm tắt ghi chú nội bộ, phân loại ticket định tuyến ban đầu, tra cứu tài liệu chỉ đọc |
| **2** | **Human-on-the-Loop (HOTL)** *(Hậu kiểm theo mẫu bất đồng bộ)* | Lưu lượng lớn, rủi ro thấp–trung bình; lấy mẫu ngẫu nhiên (VD: 2–5%) sau khi gửi để theo dõi chất lượng & drift | Phản hồi chăm sóc khách hàng chuẩn hóa theo FAQ, gắn nhãn tài liệu số lượng lớn |
| **3** | **Conditional / Exception-Based HITL** *(Duyệt người theo ngoại lệ)* | Phần lớn chạy tự động; **chỉ đẩy lên người duyệt** khi chạm ngưỡng rủi ro, điểm truy xuất thấp, hoặc phát hiện mâu thuẫn | Hoàn tiền > $200, hợp đồng chứa điều khoản ngoại lệ, câu hỏi khách hàng có cảm xúc tiêu cực cao |
| **4** | **Mandatory Synchronous HITL** *(Cổng duyệt người bắt buộc)* | **Không thể đảo ngược**, tác động pháp lý/y tế/tài chính lớn hoặc thuộc phạm vi **GDPR Art. 22** | Phê duyệt khoản vay/bồi thường bảo hiểm, chẩn đoán/kê đơn lâm sàng, xóa/thay đổi hạ tầng production, từ chối quyền lợi công dân |

---

## 2. Designing High-Signal HITL Workflows — Thiết kế Quy trình Duyệt Hiệu quả

Đặt con người vào vòng lặp là chưa đủ — **giao diện và ngữ cảnh duyệt quyết định con người có thực sự bắt được lỗi hay không**:

1. **Actionable Evidence Package (Hồ sơ Bằng chứng Gọn rõ):**
   - Hiển thị **hành động/bản nháp đề xuất** kèm **diff nổi bật** những chỗ thay đổi.
   - Đính kèm **trích dẫn nguồn gốc bấm xem được** (*clickable RAG chunks / policy clauses*) và **lý do cụ thể hệ thống chuyển duyệt** (VD: *"Flagged: refund $1,250 exceeds $500 auto-limit; missing receipt ID"*).
   - **Tránh:** Đổ nguyên 15 trang log hội thoại thô hoặc chỉ hiện một hộp thoại trơ trọi *"AI recommends Approve — Confirm?"*.
2. **Structured Outcomes (Hành động Duyệt có Cấu trúc):**
   - Cung cấp 3 nút rõ ràng: **Approve**, **Edit & Approve**, **Reject** — bắt buộc chọn **Reason Code** (VD: *Hallucinated policy, Missing context, Wrong recipient, Tone issue*) khi sửa hoặc từ chối để phục vụ đo lường gốc rễ lỗi.
3. **Timeout & Escalation Safety (Xử lý Quá hạn SLA An toàn):**
   - Nếu hàng đợi duyệt bị quá hạn SLA ở luồng rủi ro cao: **chuyển lên hàng đợi dự phòng (secondary reviewer/manager)** hoặc **giữ trạng thái chặn an toàn (safe hold/fail-closed)**. **TUYỆT ĐỐI KHÔNG auto-approve khi quá hạn!**
4. **Immutable Audit Trail (Nhật ký Kiểm toán Bất biến):**
   - Ghi nhận: *Ai duyệt (reviewer ID)*, *duyệt phiên bản đề xuất nào (hash/version)*, *lúc nào*, *có chỉnh sửa gì so với bản nháp của Claude không*, và *mã lý do*.

---

## 3. Combating Rubber-Stamping & Closing the Feedback Loop — Chống Duyệt ẩu & Khép Vòng Học

> [!important] CCAR-P Hidden Trap — Bẫy "Duyệt 100% là An toàn Nhất"
> **EN:** Forcing humans to review **every** AI output in a high-volume workflow destroys vigilance. Reviewers suffer **alert fatigue** and **automation bias**, degenerating into **rubber-stamping** (blindly clicking *Approve* in 2 seconds on 98% of items)—resulting in **worse safety and higher cost** than targeted exception-based HITL!
>
> **VI:** Bắt con người duyệt **100% output** ở luồng lưu lượng cao sẽ gây **mỏi cảnh báo (alert fatigue)** và **thiên lệch tin máy (automation bias)**, dẫn đến **duyệt ẩu hình thức (rubber-stamping)** — bấm Approve theo quán tính trong 2 giây, bỏ lọt chính những ca nguy hiểm nhất!

### Proven Anti-Rubber-Stamping Controls — 5 Biện pháp Chống Duyệt ẩu Chuẩn Doanh nghiệp
1. **Keep Queues High-Signal (Lọc bớt nhiễu qua Risk-Tiered Routing):** Tự động hóa ca rõ ràng/rủi ro thấp để người duyệt chỉ tập trung vào **5–15% ca thực sự khó hoặc rủi ro cao**.
2. **Honeypot / Seeded-Error Audits (Kiểm toán Chèn lỗi Mẫu):** Định kỳ chèn âm thầm các ca kiểm thử đã biết có lỗi (*known-bad golden items*) vào hàng đợi duyệt để đo xem người duyệt có thực sự đọc kỹ không (đo **catch rate**).
3. **Track Reviewer Metrics (Theo dõi Chỉ số Chất lượng Duyệt):** Đo **Override/Edit Rate**, **Time-on-Task** (cảnh báo nếu thời gian duyệt trung bình chỉ 1–2 giây cho hồ sơ phức tạp!), và **Inter-Rater Agreement (Cohen's κ)** giữa các người duyệt.
4. **Prevent Anchoring Bias (Giảm Thiên lệch Neo tâm lý):** Ở tác vụ cực kỳ nhạy cảm (y tế, tín dụng, pháp lý), hiển thị **bằng chứng gốc song song hoặc trước khuyến nghị của AI**, yêu cầu người duyệt xác nhận các tiêu chí cốt lõi thay vì chỉ bấm một nút *"Đồng ý với AI"*.
5. **Closed-Loop Eval Flywheel (Vòng phản hồi về Golden Dataset):** Mọi ca bị người duyệt **Edit** hoặc **Reject** (kèm mã lý do) được ẩn danh PII và đưa ngược vào **Golden Evaluation Dataset** (Domain 4) để cập nhật prompt, tài liệu RAG, hoặc ngưỡng guardrail — giúp hệ thống ngày càng giảm tỷ lệ phải leo thang!

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 5.3

| Exam Trap (Bẫy)                                                                      | Why It Fails (Tại sao sai)                                                                                | Correct Architecture (Cách làm đúng)                                                                                                   |
| :----------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Requiring 100% synchronous human approval for all outputs "to eliminate AI risk"** | Gây nút cổ chai vận hành, đội chi phí nhân sự và kích hoạt **rubber-stamping** do mỏi cảnh báo            | Áp dụng **Risk-Tiered / Exception-Based HITL**: tự động ca thấp (có HOTL hậu kiểm mẫu), đặt cổng người ở ca rủi ro cao/không đảo ngược |
| **Auto-approving queued HITL actions after a 15-minute timeout to preserve SLA**     | Biến hàng đợi quá tải thành cửa hậu bỏ qua hoàn toàn kiểm soát rủi ro cao                                 | Cấu hình **Escalation sang hàng đợi dự phòng** hoặc **Fail-Closed Hold** khi hết hạn SLA                                               |
| **Showing only Claude's final recommendation + a single "Approve" button**           | Kích hoạt **Automation Bias**: người duyệt không có bằng chứng để phản biện nên bấm đồng ý theo quán tính | Hiển thị **bằng chứng trích dẫn nguồn, diff thay đổi, lý do gắn cờ**, và bắt buộc **Reason Code** khi sửa/từ chối                      |
| **Treating HITL overrides as throwaway operational logs**                            | Lãng phí nguồn dữ liệu lỗi thực tế quý giá nhất; hệ thống mãi lặp lại cùng một sai lầm                    | Xây **Closed-Loop Feedback Pipeline** đưa các ca human override (đã lọc PII) vào **Golden Eval Set** để cải tiến liên tục              |
| **Using uncalibrated LLM confidence alone to decide HITL escalation**                | Model hay **quá tự tin khi sai** → ca nguy hiểm lại không bao giờ tới tay người duyệt                     | Kết hợp **quy tắc rủi ro tất định** (loại hành động, ngưỡng tiền, chính sách) + **độ tin cậy đã hiệu chỉnh** + tín hiệu RAG            |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing a Bottlenecked, Rubber-Stamped Claims-Review HITL Queue
An insurance company uses Claude to process 12,000 routine and complex health-claim inquiries daily. To satisfy early governance concerns, leadership mandated synchronous human adjuster review for **100% of Claude's drafted responses and payout recommendations**. Six months later, an internal audit reveals two problems: claim resolution SLA has degraded by 3x, and adjusters spend an average of **3.5 seconds** per ticket, blindly clicking *"Approve"* on **98.4%** of items—allowing several high-dollar hallucinated coverage approvals to reach policyholders.

Which architectural change best resolves BOTH the SLA bottleneck and the missed high-dollar errors?
- **A.** Use risk-tiered routing: automate low-risk inquiries with HOTL sampling, and send high-dollar payouts or edge cases to HITL with highlighted citations and flag reasons.
- **B.** Retain 100% synchronous human review for all 12,000 daily items while adding a mandatory 15-second UI countdown timer before Approve activates so adjusters read every draft thoroughly.
- **C.** Remove human adjusters completely for claims under $50,000 and deploy a second Claude Opus review agent to verify payout recommendations synchronously before notifying policyholders.
- **D.** Keep the existing 100% review queue, configure any claim waiting longer than 10 minutes to auto-approve so SLA targets hold, and send monthly auto-approval summaries to compliance.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Đề mô tả đúng triệu chứng kinh điển của **Alert Fatigue & Rubber-Stamping** (3.5 giây/ticket, 98.4% bấm Approve) do duyệt dàn trải 100%. **A** giải quyết tận gốc cả SLA lẫn an toàn bằng **Risk-Tiered HITL Routing**: tự động hóa luồng thông tin rủi ro thấp (kèm hậu kiểm mẫu HOTL) để giải phóng 80–90% tải cho chuyên viên, đồng thời dồn sự tập trung vào hàng đợi duyệt bắt buộc cho ca chi trả lớn/không thể đảo ngược kèm **trích dẫn chính sách nổi bật & lý do gắn cờ**!
> - **Cú lừa ở B:** Ép bộ đếm 15 giây trên toàn bộ 12,000 ca vừa làm **nát SLA tệ hơn nữa**, vừa không chống được mệt mỏi nhận thức (chuyên viên sẽ mở nhiều tab chờ hết giờ rồi vẫn bấm Approve theo quán tính).
> - **Cú lừa ở C:** Bỏ hoàn toàn con người ở ngưỡng chi trả tới **$50,000** (rủi ro tài chính/pháp lý rất cao, khó đảo ngược) chỉ để thay bằng một LLM khác vẫn là kiểm soát xác suất — vi phạm nguyên tắc đặt HITL tại điểm blast radius cao!
> - **Cú lừa ở D:** **Auto-approve khi quá hạn 10 phút** là lỗ hổng quản trị nghiêm trọng (fail-open cho chi trả tài chính), càng dễ làm lọt khoản duyệt sai khi lưu lượng tăng đột biến!

### Practice Q2 — Strengthening Reviewer Calibration & Continuous Improvement
A B2B legal-operations team has already narrowed its Claude contract-redlining HITL queue to only medium- and high-risk clauses (~800 clauses/week). However, leadership wants concrete mechanisms to **(1)** verify that legal reviewers are not slipping back into automation bias over time, and **(2)** ensure that recurring redlining mistakes caught by lawyers systematically improve Claude's accuracy in future releases.

Which TWO governance mechanisms should the Solutions Architect implement? *(Choose TWO.)*
- **A.** Hide all source policy citations from the HITL interface and display only Claude's final confidence score so legal reviewers rely on independent legal judgment without screen clutter.
- **B.** Inject seeded-error calibration cases into the live review queue and track catch rate, review time, and Cohen's κ inter-rater agreement to surface automation bias early.
- **C.** Capture structured override codes and scrubbed edit diffs from lawyer rejections and feed those labeled failure cases into the CI/CD Golden Dataset to guide future fixes.
- **D.** Automatically fine-tune the production foundation model every night directly on raw, unvetted reviewer edits so redlining behavior adapts immediately without waiting for release cycles.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answers / Đáp án đúng: B và C**
> - **Tại sao B & C đúng:** Khớp trọn vẹn hai yêu cầu của đề: **B** trực tiếp đo lường và phát hiện sớm **automation bias / rubber-stamping** bằng **seeded-error (honeypot) calibration audits** + theo dõi catch rate, thời gian duyệt và độ đồng thuận giữa các luật sư (Cohen's κ); **C** xây dựng **vòng phản hồi khép kín (Closed-Loop Eval Flywheel)** — thu thập mã lý do + diff chỉnh sửa (đã lọc dữ liệu nhạy cảm khách hàng) đưa vào **Golden Eval Dataset** trong CI/CD để cải thiện có kiểm chứng!
> - **Cú lừa ở A:** Giấu trích dẫn nguồn chính sách và chỉ hiện điểm confidence càng làm **tăng** automation bias và buộc luật sư tốn thời gian tự đi lục tài liệu!
> - **Cú lừa ở D:** Tự động fine-tune model production hàng đêm bằng dữ liệu thô chưa kiểm duyệt sẽ gây **catastrophic forgetting / silent regression**, rủi ro **rò rỉ dữ liệu khách hàng vào trọng số model** (vi phạm bảo mật & GDPR), và bỏ qua toàn bộ quy trình kiểm định CI/CD eval!

---

## 6. Related Links
- Parent Domain: [[Domain-5 Governance, Safety & Risk]]
- Previous: [[Lesson 5.2 - LLM Risks, Limits and Failure Modes]]
- Next: [[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
