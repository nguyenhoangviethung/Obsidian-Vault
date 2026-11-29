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

| Technical Metric *(Kỹ thuật)* | Business KPI *(Lãnh đạo / Kinh doanh)* |
| :--- | :--- |
| Token cost per request + cache hit rate | **Cost per resolved ticket / Unit economics (ROI)** *(Chi phí trên mỗi ticket)* |
| P95 Latency / TTFT | **Conversion rate / Agent productivity (AHT)** *(Tỷ lệ chuyển đổi / Thời gian xử lý)* |
| Precision / Recall on golden dataset | **Compliance penalties avoided / Rework hours saved** *(Tránh tiền phạt / Giảm giờ làm lại)* |
| Hallucination rate / Citation accuracy | **Brand trust / Legal liability risk reduction** *(Uy tín thương hiệu / Giảm rủi ro pháp lý)* |
| Escalation / Fallback rate to humans | **Net labor capacity unlocked (hours saved/week)** *(Số giờ nhân sự tiết kiệm thực tế)* |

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
flowchart LR
    P1["Phase 1: Offline Eval<br/>Golden dataset +<br/>Representative sample"] --> P2["Phase 2: Shadow Mode<br/>Run on live traffic silently;<br/>compare vs. human baseline"]
    P2 --> P3["Phase 3: Copilot / HITL Pilot<br/>Narrow scope + small cohort;<br/>human approves outputs"]
    P3 --> P4["Phase 4: Scaled Production<br/>Expand scope only after<br/>Step 5 SMART gates pass"]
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

## 6. Mini Practice Scenarios — Luyện tập nhanh

### Practice Q1 — Evaluating Real ROI & TCO
An operations leader proposes replacing a $3,000/month deterministic rule-based invoice validator with an autonomous Claude multi-agent system because *"API token costs will only be $800/month."* The current rule engine has 99.99% accuracy and zero maintenance issues. What should you recommend?
- **A.** Approve immediately because $800/month is much cheaper than $3,000/month.
- **B.** Recommend keeping the deterministic rule engine (or restricting Claude only to unstructured exception handling if needed), because API token fees ignore full TCO (engineering, evals, monitoring, HITL review) and replacing a 99.99% deterministic system with a probabilistic multi-agent introduces unnecessary accuracy and compliance risk.
- **C.** Deploy the multi-agent system to 100% of invoices next week and monitor complaints.
- **D.** Switch to a smaller Claude model to bring API token costs down to $200/month so ROI looks even better.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** applies both **TCO discipline** (token price $\neq$ full cost) and **"Don't replace working deterministic systems with probabilistic LLMs."** **A & D** fall for the token-only fallacy; **C** is a reckless big-bang launch.
> - **VI:** **B** áp dụng đúng cả tư duy **TCO đầy đủ** (tiền token không phải toàn bộ chi phí) lẫn nguyên tắc **không thay hệ thống tất định đang chạy 99.99% bằng LLM xác suất**. **A & D** bị lừa bởi tiền token bề nổi; **C** triển khai ồ ạt quá rủi ro.

### Practice Q2 — Low-Risk Rollout Strategy
A healthcare insurer built a Claude-assisted prior-authorization drafting workflow that passed offline golden-dataset tests. Leadership wants to prove real-world accuracy and time savings without exposing patients to unverified AI decisions. Which rollout plan best balances value proof and risk?
- **A.** Launch straight to 100% automated approval for all claims to maximize ROI on day one.
- **B.** Run a brief **Shadow Mode** phase on live claims to compare against human baselines with zero patient impact, then launch a **narrow-scope HITL pilot** with a subset of clinicians measuring handle-time reduction and edit rate before scaling.
- **C.** Delay launch for 12 months to build a custom fine-tuned LLM from scratch before testing with any clinicians.
- **D.** Launch to 100% of patients with a disclaimer banner saying *"AI may make mistakes."*

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** uses **Shadow Mode $\rightarrow$ Narrow HITL Pilot** to prove real-world value vs. baseline with minimal blast radius. **A & D** create unacceptable patient/compliance risk; **C** destroys Time-to-Value.
> - **VI:** **B** dùng đúng lộ trình **Shadow Mode $\rightarrow$ Pilot HITL phạm vi hẹp** để kiểm chứng hiệu quả thực tế so với baseline mà không gây rủi ro cho bệnh nhân. **A & D** cực kỳ nguy hiểm về y tế/pháp lý; **C** làm chậm Time-to-Value vô ích.

---

## 7. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.5 - Decomposing Complex Problems]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
