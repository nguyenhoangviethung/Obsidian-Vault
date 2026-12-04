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
  - lesson-6-1
---

# Lesson 6.1: Structured Discovery and Requirements
*Khám phá Yêu cầu Có cấu trúc & Quản trị Bên liên quan*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Map all **stakeholders and hidden veto holders** (Sponsor, End Users, InfoSec, Legal/Compliance, Data Owners, SRE) using **RACI** before writing a line of code. *(Lập bản đồ các bên liên quan và nhóm có quyền phủ quyết bằng RACI trước khi thiết kế)*
> 2. Run **structured discovery** (workflow shadowing, baseline capture, Functional vs. Non-Functional Requirements, failure tolerance) instead of accepting solution-first asks. *(Tổ chức khám phá yêu cầu bài bản thay vì nhận đề bài áp đặt giải pháp)*
> 3. Reconcile **conflicting stakeholder requirements** using hard constraints and **explicit Out-of-Scope (Non-Goals)** to prevent scope creep. *(Hóa giải yêu cầu xung đột và chặn phình phạm vi bằng danh sách Ngoài phạm vi)*
> 4. Secure **traceable requirements sign-off** with falsifiable acceptance criteria and verified data-access prerequisites. *(Chốt ký duyệt yêu cầu có tiêu chí nghiệm thu đo được và điều kiện dữ liệu rõ ràng)*

---

## 1. Stakeholder Mapping & Hidden Veto Holders — Không Bỏ sót "Người Cầm Phanh"

Trong doanh nghiệp, người khởi xướng dự án (**Executive Sponsor**) hiếm khi là người duy nhất có quyền chặn dự án lên production. Một lỗi kinh điển trong đề thi CCAR-P là nhóm kỹ thuật chỉ phỏng vấn Sponsor + End Users, xây xong 90% rồi bị **Legal hoặc InfoSec chặn đứng trước ngày go-live**.

### Enterprise AI Stakeholder & RACI Map — Bản đồ Vai trò & Quyền hạn

| Stakeholder Group *(Nhóm liên quan)*   | Primary Concern *(Mối quan tâm chính)*                                   | Role in Discovery *(Vai trò trong Discovery)*                             | Risk If Omitted *(Rủi ro nếu bỏ sót)*                        |
| :------------------------------------- | :----------------------------------------------------------------------- | :------------------------------------------------------------------------ | :----------------------------------------------------------- |
| **Executive Sponsor / Business Owner** | ROI, TCO, Time-to-Value, mục tiêu chiến lược                             | **Accountable (A)** — Chốt bài toán, ngân sách, ưu tiên                   | Dự án thiếu nguồn lực hoặc lệch KPI kinh doanh               |
| **Frontline End Users / SMEs**         | Ma sát quy trình, tốc độ, độ tin cậy, quyền sửa tay                      | **Consulted (C)** — Cho bóng sát quy trình (shadowing) & dán nhãn ca biên | Xây ra công cụ "đẹp trên slide" nhưng nhân viên từ chối dùng |
| **InfoSec & Privacy**                  | PII/PHI, AuthN/AuthZ, data residency, prompt injection                   | **Consulted / Veto Gate** — Khóa ràng buộc bảo mật cứng                   | Bị chặn triển khai ở vòng Security Review phút chót          |
| **Legal, Risk & Compliance**           | Trách nhiệm pháp lý, lưu vết kiểm toán, quy định ngành (HIPAA/GDPR/SOC2) | **Consulted / Veto Gate** — Xác định mức tự động hóa & yêu cầu HITL       | Phải đập bỏ kiến trúc tự động để thêm cổng duyệt thủ công    |
| **Data Owners & Platform/IT**          | Quyền truy cập dữ liệu, chất lượng nguồn, API rate limit, schema         | **Responsible / Consulted** — Xác nhận dữ liệu có thật và sạch không      | Kẹt 3 tháng vì không có quyền đọc DB hoặc dữ liệu quá bẩn    |
| **SRE / Operations**                   | P95 latency, uptime, chi phí vận hành, on-call, rollback                 | **Consulted / Informed** — Chốt NFR, SLO và tiêu chí bàn giao             | Đội vận hành từ chối tiếp nhận hệ thống khi ra mắt           |

---

## 2. Structured Discovery Flow — Quy trình Khám phá 5 Bước

```mermaid
flowchart TD
    D1["1. Map Stakeholders & Veto Holders<br/>Sponsor · SMEs · InfoSec · Legal · Data Owners · SRE (RACI)"] --> D2["2. Observe As-Is Workflow & Baseline<br/>Shadow real users · Measure time, error rate, volume, edge cases"]
    D2 --> D3["3. Elicit FRs, Hard NFRs & Failure Tolerance<br/>Latency · Residency · Audit · Cost Cap · Blast Radius"]
    D3 --> D4["4. Reconcile Conflicts & Lock Non-Goals<br/>Hard constraints veto soft preferences · Explicit Out-of-Scope"]
    D4 --> D5["5. Requirements Sign-Off & Data Readiness Gate<br/>Falsifiable acceptance criteria · Verified data access"]
```

### Functional (FR) vs. Non-Functional Requirements (NFR) — Yêu cầu Chức năng vs. Phi chức năng

- **Functional Requirements (FR — Hệ thống LÀM GÌ):**
  - Tác vụ cụ thể (phân loại, tóm tắt, rút trích trường JSON, tra cứu chính sách), đầu vào/đầu ra, hành động công cụ được phép, và các **ca ngoại lệ (edge cases)** phải leo thang sang người (**HITL**).
- **Non-Functional Requirements (NFR — Hệ thống VẬN HÀNH RA SAO — thường là Hard Constraints!):**
  - **Performance:** P95 TTFT, độ trễ toàn trình, lưu lượng đỉnh (peak RPS / batch volume).
  - **Security & Compliance:** Data residency (VD: EU-only), xử lý PII, RBAC theo người dùng gọi, thời hạn lưu **audit log**.
  - **Reliability & Cost:** Ngưỡng khả dụng, cơ chế fallback khi API lỗi, trần chi phí mỗi giao dịch (**unit cost cap**).
  - **Failure Tolerance (Khả năng chịu lỗi):** Khi Claude sai, hậu quả là gì? (*Bất tiện nhẹ* → chấp nhận tự động + cảnh báo; *thiệt hại tài chính/pháp lý không đảo ngược* → bắt buộc HITL + kiểm tra bằng code tất định).

> [!tip] Discovery Golden Technique — Kỹ thuật "Workflow Shadowing"
> Đừng chỉ hỏi lãnh đạo *"nhân viên làm việc thế nào"*! Hãy **ngồi quan sát trực tiếp (shadow)** 3–5 nhân viên tuyến đầu xử lý ca thực tế. Bạn sẽ phát hiện các **quy tắc bất thành văn (tribal knowledge)**, bảng tính Excel ẩn, và các ca biên chiếm 5% số lượng nhưng gây 80% rủi ro pháp lý!

---

## 3. Resolving Conflicting Requirements & Stopping Scope Creep — Hóa giải Xung đột & Chặn Phình Phạm vi

Khi các bên kéo về nhiều hướng đối lập (VD: *VP Sales muốn AI tự gửi báo giá ngay lập tức* vs. *General Counsel cấm AI phát hành cam kết giá ràng buộc pháp lý không qua người duyệt*):
1. **Áp dụng nguyên tắc Hard Constraints phủ quyết Soft Preferences:** Ràng buộc pháp lý/bảo mật không thể bị đánh đổi lấy tốc độ hay tiện lợi.
2. **Định lượng đánh đổi thay vì tranh cãi cảm tính:** Đề xuất phương án trung gian có phân tầng rủi ro (VD: AI tự soạn bản nháp báo giá trong 3 giây → nhân viên kiểm tra 1 click cho hợp đồng ≥ $10k; hoặc chỉ áp dụng mức giảm giá chuẩn đã phê duyệt trước).
3. **Chốt danh sách Explicit Out-of-Scope (Non-Goals):** Viết rõ trong tài liệu yêu cầu những gì **Phase 1 KHÔNG làm** (VD: *"Phase 1 chỉ hỗ trợ tiếng Anh, chỉ tạo bản nháp chưa tự gửi email, chưa tích hợp ERP"*). Mọi yêu cầu phát sinh giữa chừng phải đi qua **Change Control** (đánh giá lại timeline, ngân sách, và rủi ro) thay vì âm thầm nhét thêm vào sprint!

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Late-Stage Veto Risk & Multi-Stakeholder Discovery
A global insurer's VP of Claims sponsors a Claude-powered claims-triage assistant to cut manual intake time by 40% within 16 weeks. In week 1, the VP insists on skipping cross-functional workshops and immediately building a 3-week prototype with claims adjusters so leadership can "see momentum," promising to loop in Legal, Information Security, and Enterprise Data Engineering once the prototype looks promising.

What is the strongest CCAR-P architectural response?
- **A.** Build the 3-week prototype using production claims exports from adjusters' local machines to validate real accuracy early, then present the demo to Legal and InfoSec to speed up approval.
- **B.** Run a time-boxed structured discovery with a RACI covering Legal, InfoSec, Data Owners, SRE, and adjusters, locking hard NFRs, shadowing baselines, and synthetic-data spikes.
- **C.** Defer frontline adjuster interviews while Legal and InfoSec spend 8 weeks drafting a comprehensive enterprise AI governance policy, preventing early rework before engineering discussions start.
- **D.** Deploy the prototype on a standalone third-party SaaS wrapper outside the corporate VPC to defer InfoSec reviews during discovery, then rebuild the system internally after Phase 2 funding.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Ngăn chặn rủi ro kinh điển nhất của Discovery — **bỏ sót các nhóm có quyền phủ quyết (veto holders: Legal, InfoSec, Data Owners, SRE)**. Giải pháp không làm chậm tiến độ kiểu quan liêu mà tổ chức **structured discovery có giới hạn thời gian (time-boxed)** để chốt RACI, khóa Hard NFRs, đo baseline thực tế qua shadowing, và chỉ dùng dữ liệu giả lập/ẩn danh đã duyệt nếu cần làm spike kiểm chứng sớm.
> - **Cú lừa ở A:** Đẩy **dữ liệu khiếu nại thật (chứa PII/PHI)** từ máy nhân viên lên prototype chưa qua InfoSec/Legal duyệt là **vi phạm bảo mật & tuân thủ nghiêm trọng** ngay từ tuần 1!
> - **Cú lừa ở C (Nghe rất "cẩn thận"):** Bỏ qua phỏng vấn nhân viên tuyến đầu và ngồi chờ 8 tuần viết chính sách tổng quát làm tê liệt **Time-to-Value** trong khi không thu thập được quy trình As-Is hay baseline.
> - **Cú lừa ở D (Bẫy "Shadow IT"):** Lách vòng duyệt InfoSec bằng công cụ SaaS ngoài VPC vi phạm thẳng quản trị doanh nghiệp và tạo nợ phải viết lại toàn bộ từ đầu.

### Practice Q2 — Reconciling Scope Creep & Conflicting Requirements
Six weeks into discovery for an internal Claude procurement assistant, three departments present conflicting demands:
- **Procurement Ops** wants automated vendor-risk summarization for 1,200 standard SaaS renewals (current baseline: 45 min/contract).
- **Finance** adds a new demand that the assistant also negotiate pricing terms directly with vendors via email and update ERP PO balances autonomously.
- **Legal** mandates that no external vendor communication or financial commitment may occur without human counsel approval and immutable audit logging.

How should you finalize the requirements specification before architecture sign-off?
- **A.** Combine all three requests into a Phase 1 autonomous multi-agent workflow, using strict system prompt rules instructing Claude to verify Finance limits and Legal policies before emailing vendors.
- **B.** Waive Legal's mandatory counsel approval and immutable audit logging for renewals under $50,000 via majority vote between Procurement and Finance, as those two units jointly fund the project.
- **C.** Pause requirements sign-off indefinitely until Procurement, Finance, and Legal independently resolve their disputes and submit unified, conflict-free user stories without architect facilitation.
- **D.** Scope Phase 1 to vendor-risk summarization with measurable baseline targets and Legal audit NFRs, logging autonomous vendor emails and ERP writes as Out-of-Scope for a future HITL phase.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Xử lý chuẩn mực 3 kỹ năng cốt lõi của Lesson 6.1: (1) Dùng **Hard Constraint pháp lý** để phủ quyết yêu cầu tự động hóa rủi ro cao; (2) Khoanh gọn **Phase 1 MVP** vào bài toán có baseline rõ (45 phút/hợp đồng) và giá trị nhanh; (3) Ghi rõ yêu cầu mới của Finance vào **Explicit Out-of-Scope (Non-Goals)** kèm lộ trình phase sau có quản trị HITL để chặn **Scope Creep** mà vẫn minh bạch với stakeholder.
> - **Cú lừa ở A:** Nhồi toàn bộ scope xung đột vào Phase 1, lạm dụng Multi-Agent, và dính bẫy kinh điển **"dùng System Prompt để thực thi quy định pháp lý/tài chính"**.
> - **Cú lừa ở B (Nghe rất "dân chủ"):** Ràng buộc cứng về pháp lý và tuân thủ **KHÔNG BAO GIỜ** được giải quyết bằng "biểu quyết số đông" dù ai trả tiền ngân sách!
> - **Cú lừa ở C:** Đùn đẩy trách nhiệm điều phối (facilitation) — vai trò của Kiến trúc sư là chủ động làm rõ đánh đổi và đưa ra đề xuất phân pha để chốt ký duyệt, không phải ngồi chờ vô thời hạn.

---

## 5. Related Links
- Parent Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Next: [[Lesson 6.2 - Presenting Decisions and Trade-Offs]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
