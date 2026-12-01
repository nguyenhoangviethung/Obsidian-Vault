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
  - lesson-1-6
---

# Lesson 1.6: Tying Solutions to Business Value
*Gắn Giải pháp với Giá trị Kinh doanh*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Translate **technical AI metrics** into **executive business KPIs**. *(Dịch chỉ số kỹ thuật AI sang KPI kinh doanh cho lãnh đạo)*
> 2. Calculate true **Total Cost of Ownership (TCO)** beyond raw API token prices. *(Tính đúng Tổng chi phí sở hữu vượt ra ngoài tiền token API)*
> 3. Make sound **Build vs. Buy vs. Don't Use AI** decisions. *(Quyết định đúng giữa Tự xây, Mua SaaS hay Không dùng LLM)*
> 4. Design **phased, low-risk rollouts** (Shadow Mode $\rightarrow$ Pilot/HITL $\rightarrow$ Scaled Production) gated by measurable proof. *(Thiết kế lộ trình triển khai từng bước ít rủi ro)*

---

## 1. Core Mindset: Architecture Serves Business Outcomes — Kiến trúc Phải Tạo Giá trị Thực

Một hệ thống Claude "xịn" về công nghệ nhưng tốn kém hơn giá trị nó mang lại — hoặc giải bài toán chẳng ai cần — là một **kiến trúc thất bại**. Kiến trúc sư CCAR-P luôn kết nối quyết định kỹ thuật với **ROI, giảm rủi ro và Time-to-Value** (*thời gian mang lại giá trị*).

### Translating Technical Metrics $\rightarrow$ Business KPIs — Dịch Chỉ số Kỹ thuật sang KPI Kinh doanh

| Technical Metric *(Kỹ thuật)*           | Business KPI *(Lãnh đạo / Kinh doanh)*                                                        |
| :-------------------------------------- | :-------------------------------------------------------------------------------------------- |
| Token cost per request + cache hit rate | **Cost per resolved ticket / Unit economics (ROI)** *(Chi phí trên mỗi ticket)*               |
| P95 Latency / TTFT                      | **Conversion rate / Agent productivity (AHT)** *(Tỷ lệ chuyển đổi / Thời gian xử lý)*         |
| Precision / Recall on golden dataset    | **Compliance penalties avoided / Rework hours saved** *(Tránh tiền phạt / Giảm giờ làm lại)*  |
| Hallucination rate / Citation accuracy  | **Brand trust / Legal liability risk reduction** *(Uy tín thương hiệu / Giảm rủi ro pháp lý)* |
| Escalation / Fallback rate to humans    | **Net labor capacity unlocked (hours saved/week)** *(Số giờ nhân sự tiết kiệm thực tế)*       |

---

## 2. True Total Cost of Ownership (TCO) — Tổng Chi phí Sở hữu Thực sự

> [!warning] Common Exam Blind Spot — Bẫy Kinh điển về Chi phí
> **Never** evaluate ROI using **API token cost alone**! *(Không bao giờ đánh giá ROI chỉ bằng tiền token API!)*

**5 khoản cấu thành TCO đầy đủ trong doanh nghiệp:**
1. **Inference & Infrastructure** *(Suy luận & Hạ tầng)*: Tiền token API (input/output, caching, retry), vector DB, server, mạng VPC/gateway.
2. **Data & Integration Engineering** *(Kỹ thuật dữ liệu & Tích hợp)*: Làm sạch tài liệu, xây pipeline chunking/RAG, kết nối MCP/API, cập nhật dữ liệu mới.
3. **Evaluation & QA Maintenance** *(Bảo trì Eval & Kiểm thử)*: Xây và cập nhật golden dataset, chạy CI/CD eval, test hồi quy khi nâng cấp model.
4. **Human Oversight Overhead (HITL)** *(Chi phí nhân sự rà soát)*: Thời gian nhân viên duyệt các ca bị gắn cờ, xử lý ca leo thang và kiểm toán log.
5. **Governance & Incident Cost** *(Quản trị & Rủi ro sự cố)*: Kiểm toán bảo mật/compliance và chi phí tiềm ẩn nếu xảy ra lỗi nghiêm trọng.

---

## 3. Build vs. Buy vs. "Don't Use an LLM" — Tự xây, Mua SaaS hay Không dùng AI?

| Option *(Lựa chọn)* | Choose When *(Chọn khi)* | Avoid When *(Tránh khi)* |
| :--- | :--- | :--- |
| **No LLM** *(Code / Rule / ML truyền thống)* | Bài toán tất định, dữ liệu bảng, hoặc 50 dòng code/rule engine đang chạy ổn 99.99% | Thực sự cần xử lý ngôn ngữ tự nhiên phi cấu trúc phức tạp |
| **Buy** *(Mua SaaS thương mại có sẵn)* | Nghiệp vụ phổ thông không tạo lợi thế cạnh tranh (tóm tắt họp, plugin helpdesk cơ bản), cần chạy nhanh, team kỹ thuật mỏng | Nghiệp vụ lõi tạo lợi thế cạnh tranh, yêu cầu compliance/dữ liệu đặc thù mà SaaS không đáp ứng được |
| **Build Custom with Claude** *(Tự xây)* | Nghiệp vụ cốt lõi đặc thù, dữ liệu nội bộ độc quyền, cần kiểm soát chặt governance/eval, ROI dương rõ ràng sau khi tính đủ TCO | Tự xây từ đầu chỉ vì "sĩ diện công nghệ" trong khi mua SaaS rẻ & nhanh hơn |

---

## 4. Phased Rollout & De-Risking — Triển khai Từng bước (Cấm Big-Bang!)

```mermaid
flowchart TD
    P1["Phase 1: Offline Eval<br/>Golden dataset + Representative sample"] --> P2["Phase 2: Shadow Mode<br/>Run on live traffic silently; compare vs. human baseline"]
    P2 --> P3["Phase 3: Copilot / HITL Pilot<br/>Narrow scope + small cohort; human approves outputs"]
    P3 --> P4["Phase 4: Scaled Production<br/>Expand scope only after Step 5 SMART gates pass"]
```

- **Phase 1 — Offline Validation:** Chứng minh độ chính xác, độ trễ và chi phí đơn vị trên tập golden dataset trước khi chạm dữ liệu thật.
- **Phase 2 — Shadow Mode (Dark Launch):** Chạy Claude âm thầm song song với nhân viên trên dữ liệu thật mà **chưa hiện cho khách hàng** $\rightarrow$ đo độ chính xác thực tế với **0 rủi ro** cho người dùng/compliance.
- **Phase 3 — Narrow-Scope Pilot (Copilot / HITL):** Thử nghiệm trên nhóm nhỏ (VD: 10% nhân viên hoặc nhóm ticket rủi ro thấp) có người duyệt, đo hiệu quả thực so với **Baseline ở Bước 1**.
- **Phase 4 — Controlled Expansion:** Chỉ mở rộng phạm vi khi vượt qua các ngưỡng **SMART** và **SLO** an toàn/chi phí đã thống nhất.

---

## 5. Worked End-to-End Example — Ví dụ Thực chiến

> **Scenario (*Tình huống*):** Phó Giám đốc Kinh doanh muốn tự xây hệ thống Claude từ đầu để tóm tắt cuộc gọi bán hàng (tốn 3 kỹ sư trong 6 tháng + bảo trì), trong khi đội thẩm định bảo hiểm nội bộ đang mất $2M/năm vì duyệt thủ công các bộ hồ sơ rủi ro thương mại đặc thù mà không phần mềm SaaS nào làm được.

**Business-Value Recommendation (*Tư vấn chuẩn CCAR-P*):**
1. **Tóm tắt cuộc gọi bán hàng:** **Buy** (mua SaaS doanh nghiệp có sẵn — nghiệp vụ phổ thông, Time-to-Value nhanh, TCO thấp hơn nhiều).
2. **Thẩm định hồ sơ rủi ro thương mại:** **Build** (tự xây workflow Claude — giá trị lõi đặc thù, bài toán $2M/năm có baseline rõ).
3. **Rollout:** Bắt đầu bằng MVP hẹp (1 dòng sản phẩm) chạy **Shadow Mode** 2 tuần $\rightarrow$ **Copilot/HITL** cho 10 thẩm định viên, đo *số giờ tiết kiệm* & *tỷ lệ lỗi so với baseline* trước khi nhân rộng.

---

## 6. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó (Có bẫy sát đề thật)

### Practice Q1 — TCO Fallacy & Build vs. Buy Portfolio Decision
A CFO asks you to prioritize two AI proposals for next quarter:
- **Proposal 1:** Replace an existing, bug-free deterministic SQL/rules payroll tax engine ($4,000/month SaaS license) with a custom Claude workflow because projected API token spend is only $650/month.
- **Proposal 2:** Build a custom Claude-assisted workflow to analyze proprietary commercial real-estate lease clauses across 800 properties (no off-the-shelf SaaS supports the firm's internal risk rubric; manual review currently costs $1.4M/year).

Which recommendation reflects CCAR-P business-value principles?
- **A.** Prioritize Proposal 1 first because cutting $4,000/month down to $650/month delivers immediate, guaranteed monthly savings with low scope, then fund Proposal 2 next quarter.
- **B.** Approve both proposals on a single shared custom multi-agent platform so engineering amortizes infrastructure, monitoring, and evaluation overhead across Payroll and Real Estate simultaneously.
- **C.** Reject Proposal 1 (retain the deterministic payroll tax engine—raw token fees ignore full TCO and LLMs add unacceptable compliance risk to deterministic tax math) and prioritize Proposal 2 as a narrow-scope MVP starting with offline golden-set validation and Shadow Mode.
- **D.** Buy a generic commercial contract-summary SaaS for Proposal 2 to accelerate Time-to-Value, and fine-tune a custom Claude model for Proposal 1 so payroll tax calculations become deterministic.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Chặn đúng **2 bẫy kinh điển**: (1) Không bao giờ thay thế hệ thống tính thuế tất định đang chạy hoàn hảo bằng LLM xác suất chỉ vì nhìn tiền token bề nổi ($650 vs $4,000 bỏ quên toàn bộ **TCO**: kỹ sư, eval, HITL, rủi ro phạt thuế); (2) Tập trung **Build** vào Proposal 2 — nơi có giá trị lõi độc quyền ($1.4M/năm) và không SaaS nào làm được, triển khai theo lộ trình MVP + Shadow Mode.
> - **Cú lừa ở A:** Bẫy "tiết kiệm ảo" chỉ nhìn tiền API token.
> - **Cú lừa ở B (Nghe rất "giám đốc tài chính"):** Lập luận *"khấu hao chung hạ tầng"* nghe rất bùi tai, nhưng vẫn đưa AI xác suất vào tính thuế lương tất định và tự rước thêm độ phức tạp multi-agent!
> - **Cú lừa ở D:** Fine-tuning **KHÔNG BAO GIỜ** biến toán học của LLM thành 100% tất định, và đề đã nói rõ **không có SaaS nào hỗ trợ bộ tiêu chí nội bộ** cho Proposal 2!

### Practice Q2 — Rollout De-Risking Trap (Shadow Mode vs. Canary vs. Optional Beta)
Your team built a Claude workflow that drafts prior-authorization medical necessity letters for nurses to submit to insurers. Offline golden-dataset evaluation reached 94% accuracy. Leadership wants real-world proof of handle-time savings with **zero regulatory exposure** before expanding to all 400 nurses.

Which rollout strategy is most defensible?
- **A.** Run a time-boxed **Shadow Mode** phase on live cases to compare AI drafts silently against nurse baselines with zero patient/insurer impact, then launch a narrow-scope **HITL Copilot pilot** with 20 nurses measuring handle-time reduction and edit rates before scaling.
- **B.** Deploy directly to a 10% **Canary Rollout** where Claude automatically submits prior-authorization letters for low-value claims without nurse review, measuring insurer denial rates over 14 days to prove true end-to-end ROI.
- **C.** Launch immediately to all 400 nurses in optional "beta copilot" mode with a prominent UI banner stating *"Verify all AI outputs before submission"*, gathering voluntary satisfaction surveys after 30 days.
- **D.** Extend offline testing for 6 more months using 10,000 LLM-generated synthetic cases until offline accuracy reaches 99.9% before allowing any nurse to interact with the tool.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Đi đúng lộ trình giảm thiểu **Blast Radius**: **Shadow Mode** (đo thực tế trên dữ liệu thật với 0 rủi ro pháp lý) $\rightarrow$ **Pilot HITL phạm vi hẹp** (20 y tá, đo thời gian xử lý & tỷ lệ phải sửa so với Baseline) $\rightarrow$ đủ chứng cứ mới mở rộng.
> - **Cú lừa ở B (Bẫy từ khóa "Canary Rollout"):** Nghe *"10% Canary"* rất chuẩn DevOps, nhưng để AI **tự nộp hồ sơ y tế không qua y tá duyệt** vi phạm thẳng ràng buộc cứng *"zero regulatory exposure"*!
> - **Cú lừa ở C (Bẫy "Beta có cảnh báo"):** Mở thẳng cho **100% (400 y tá)** kèm dòng cảnh báo và chỉ thu khảo sát tự nguyện $\rightarrow$ không có khoanh vùng rủi ro, không đo định lượng so với Baseline, dễ tạo "automation bias" (y tá bấm duyệt ẩu vì tin AI).
> - **Cú lừa ở D:** Dữ liệu giả lập (synthetic) 6 tháng không phát hiện được trôi dữ liệu thực tế hay ma sát quy trình thật của y tá, đồng thời hủy hoại **Time-to-Value**.

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.5 - Decomposing Complex Problems]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
