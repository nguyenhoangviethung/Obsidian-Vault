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
  - lesson-6-2
---

# Lesson 6.2: Presenting Decisions and Trade-Offs
*Trình bày Quyết định Kiến trúc & Đánh đổi với Các bên Liên quan*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Tailor architectural communication to **four distinct stakeholder audiences** (Executives/CFO, Legal/Security, Engineering/SRE, End Users) without distorting technical truth. *(Điều chỉnh cách trình bày cùng một kiến trúc cho 4 nhóm đối tượng mà vẫn trung thực về kỹ thuật)*
> 2. Structure a defensible **Options & Trade-Off Analysis Matrix** (2–3 concrete options + explicit recommendation + quantified consequences). *(Trình bày ma trận đánh đổi 2–3 phương án kèm khuyến nghị có cơ sở định lượng)*
> 3. Communicate **probabilistic uncertainty, residual risk, and mitigations** clearly to build **calibrated trust**—avoiding both AI hype and fear-driven paralysis. *(Truyền đạt rõ bản chất xác suất và rủi ro tồn dư để xây niềm tin hiệu chuẩn)*
> 4. Resolve executive or cross-functional pushback using **empirical evidence** (PoC evals, TCO sensitivity, staged risk gates). *(Xử lý phản biện bằng số liệu thực nghiệm và lộ trình giảm thiểu rủi ro theo chặng)*

---

## 1. Audience-Tailored Communication — Một Kiến trúc, Bốn Ngôn ngữ

Cùng một quyết định kiến trúc (VD: *Dùng Structured Workflow với Claude Sonnet + Prompt Caching + HITL cho giao dịch ≥ $5,000*), nếu bạn nói thuật ngữ token và JSON schema với CFO, họ sẽ thấy lan man; nếu bạn chỉ nói "tiết kiệm 30% chi phí" với InfoSec, họ sẽ chặn ngay vì thiếu bằng chứng an toàn.

| Audience *(Đối tượng)* | What They Care About *(Điều họ quan tâm)* | Speak In This Language *(Ngôn ngữ nên dùng)* | Avoid Saying *(Tránh nói)* |
| :--- | :--- | :--- | :--- |
| **Executives / CFO** | ROI, full **TCO**, Time-to-Value, payback period, rủi ro danh tiếng | *"Giảm 35% chi phí xử lý/hồ sơ sau khi tính đủ TCO; hoàn vốn trong 7 tháng; kiểm chứng bằng Shadow Mode 2 tuần với 0 rủi ro khách hàng."* | Chi tiết prompt XML, vector cosine similarity, hay chỉ báo giá tiền token API bề nổi |
| **Legal / InfoSec / Risk** | Data flow, residency, PII, **blast radius**, auditability, quyền dừng khẩn cấp | *"PII bị lọc bằng code trước khi gọi API; dữ liệu giữ trong VPC/vùng quy định; mọi giao dịch ≥ $5k buộc người duyệt và ghi audit log bất biến."* | *"Claude được dặn kỹ trong prompt là không được làm sai hay lộ dữ liệu."* |
| **Engineering / SRE** | Pattern simplicity, P95 latency, failure modes, CI/CD evals, maintainability | *"Workflow 3 bước có JSON contract; fallback khi 429; Prompt Caching giữ P95 TTFT ≤ 1.8s; kiểm thử hồi quy tự động trên 400 ca Golden Set."* | Khẩu hiệu chung chung kiểu *"hệ thống rất thông minh và tự động tối ưu"* |
| **End Users / Ops Leads** | Giảm việc nhàm chán, dễ kiểm chứng, dễ sửa tay, không bị quy trách nhiệm oan | *"Claude soạn nháp kèm trích dẫn đúng trang tài liệu gốc để bạn duyệt trong 20 giây thay vì 8 phút; bạn luôn có toàn quyền chỉnh sửa."* | *"AI sẽ thay thế hoàn toàn quy trình thẩm định hiện tại của các bạn."* |

```mermaid
flowchart TD
    DEC["One Architectural Decision<br/>e.g., Workflow + Sonnet + Prompt Caching + Tiered HITL"] --> E["Executives / CFO<br/>Full TCO · Payback · Time-to-Value · Staged Risk Gates"]
    DEC --> L["Legal / InfoSec<br/>Data Boundaries · Code Guardrails · Blast Radius · Audit Trail"]
    DEC --> S["Engineering / SRE<br/>Patterns · P95 Latency · Failure Modes · Eval CI/CD"]
    DEC --> U["End Users / Ops<br/>Workflow Fit · Citations · Easy Override · Calibrated Trust"]
```

---

## 2. The Options & Trade-Off Matrix — Trình bày Đánh đổi Chuẩn Kiến trúc sư

Không bao giờ bước vào cuộc họp Steering Committee với duy nhất 1 lựa chọn kiểu *"tin tôi đi, đây là cách duy nhất"*. Một đề xuất chuẩn CCAR-P luôn gồm **3 phần**:
1. **Context & Hard Constraints:** Nhắc lại bài toán, Baseline và các ràng buộc không thể thương lượng đã thống nhất ở Discovery.
2. **2–3 Viable Options Compared Side-by-Side:** Luôn cân nhắc cả phương án tối giản (**Baseline / Buy / No-LLM**) nếu phù hợp, đặt cạnh phương án khuyến nghị và phương án đắt/phức tạp hơn — chỉ rõ **được gì và mất gì** ở mỗi chiều (*Accuracy, P95 Latency, Full TCO, Time-to-Value, Residual Risk*).
3. **Clear Recommendation + Risk Mitigations:** Không "đá bóng" bắt lãnh đạo tự đoán! Hãy tuyên bố rõ **1 phương án khuyến nghị**, lý do nó tối ưu nhất trong khung ràng buộc hiện tại, **rủi ro tồn dư (residual risk)** là gì, và **biện pháp giảm thiểu** (VD: Shadow Mode + HITL + Code Guardrails).

### Example Trade-Off Framing — Ví dụ Bảng Đánh đổi

| Dimension *(Tiêu chí)* | Option A: Buy Generic SaaS | Option B: Workflow + Sonnet + HITL *(Recommended)* | Option C: Autonomous Multi-Agent + Opus |
| :--- | :--- | :--- | :--- |
| **Accuracy on Internal Rubric** | Thấp (~72% — không hiểu quy tắc nội bộ) | Cao (~94% trên Golden Set + trích dẫn) | Cao (~95% nhưng biến thiên hành vi) |
| **P95 Latency** | ≤ 1.5s | ≤ 2.4s (đạt SLA ≤ 3s) | 8–14s (vỡ SLA tương tác!) |
| **Year-1 Full TCO** | Thấp ($60k) | Trung bình ($210k — ROI dương tháng 6) | Rất cao ($580k + chi phí debug/eval lớn) |
| **Auditability & Control** | Trung bình | **Rất cao** (luồng cố định + cổng người duyệt) | Thấp hơn (đường đi động khó kiểm toán) |

---

## 3. Communicating Probabilistic Uncertainty — Xây dựng "Calibrated Trust"

> [!warning] Classic Exam Trap — Cạm bẫy "Hứa 100%" vs. "Bỏ cuộc sớm"
> Khi lãnh đạo hỏi *"Liệu hệ thống có thể đảm bảo chính xác 100% không?"*:
> - **Sai lầm 1 (Over-promising):** Hứa *"dùng Opus + `temperature = 0` sẽ đạt 100%"* → **Sai bản chất toán học của LLM** và phá hủy uy tín khi lỗi đầu tiên xảy ra!
> - **Sai lầm 2 (Passive Defeatism):** Đáp *"LLM không bao giờ đạt 100% nên không dùng được cho ngành này"* → Bỏ lỡ giá trị thật khi kết hợp đúng kiến trúc phòng thủ!
> - **Câu trả lời chuẩn CCAR-P:** Giải thích thẳng thắn rằng **bản thân LLM mang tính xác suất**, nhưng **toàn bộ hệ thống (System-Level Reliability)** có thể đạt mức an toàn chuẩn doanh nghiệp bằng **Defense-in-Depth**: giao toán học/quy tắc cứng cho **Deterministic Code**, yêu cầu trích dẫn nguồn (RAG + Citations), gắn **HITL phân tầng theo rủi ro**, và chứng minh tỷ lệ lỗi thực tế so với **human baseline** (thường con người cũng có tỷ lệ sai 3–5%!) qua **Shadow Mode**.

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Aligning a Divided Executive Steering Committee
You are presenting the architecture for a customer-service refund & policy assistant to a divided steering committee:
- The **CFO** wants the lowest possible monthly cost and pushes to run Claude Haiku for every inquiry.
- The **General Counsel** worries about unauthorized refund commitments and demands strong auditability.
- The **VP of Support** insists on a P95 response time ≤ 2.5 seconds so live agents do not abandon the tool.

Offline golden-set tests show: all-Haiku meets latency (1.1s) and lowest cost, but misinterprets 18% of complex multi-policy edge cases; all-Opus achieves 97% accuracy but averages 6.8s latency and triples TCO; a **routed workflow** (Haiku classifier → Haiku for simple FAQ / Sonnet + Prompt Caching for complex policy lookups + deterministic code enforcing refund dollar caps and mandatory HITL for refunds ≥ $250) achieves 95.5% accuracy, 2.1s P95 latency, and 58% lower cost than all-Opus.

How should you present your recommendation to gain alignment?
- **A.** Present a structured options & trade-off matrix comparing all three architectures across each stakeholder's primary metrics (full TCO/unit cost, policy error rate & audit controls, and P95 latency), explicitly recommend the routed workflow with deterministic refund caps and tiered HITL, disclose residual risks, and propose a time-boxed Shadow Mode gate to verify live performance against the current human baseline.
- **B.** Present only the routed workflow architecture in deep technical detail (token economics, routing prompts, and JSON schemas) so the committee stays focused on one clean design without being distracted by rejected options.
- **C.** Recommend the all-Haiku architecture to secure the CFO's immediate budget sign-off and satisfy the VP of Support's latency target, while adding stricter legal disclaimers to the System Prompt to address the General Counsel's concerns.
- **D.** Let the committee vote between all-Haiku and all-Opus without declaring an architectural recommendation, keeping your role strictly neutral as a technical advisor while they decide which constraint to relax.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Chuẩn mực vàng của Lesson 6.2: dùng **ma trận so sánh 3 phương án** bằng đúng ngôn ngữ định lượng của cả 3 lãnh đạo (TCO cho CFO, error rate + code cap + HITL cho Legal, P95 latency cho VP Support), tuyên bố **1 khuyến nghị rõ ràng**, minh bạch rủi ro tồn dư và gắn cổng kiểm chứng bằng **Shadow Mode so với human baseline**.
> - **Cú lừa ở B:** Chỉ đưa 1 phương án và ngập trong chi tiết kỹ thuật khiến CFO/Legal không thấy được vì sao phương án của họ bị loại — dễ dẫn đến nghi ngờ và phản kháng.
> - **Cú lừa ở C:** Đánh đổi rủi ro pháp lý (18% sai sót chính sách) để lấy lòng CFO, lại mắc bẫy **"dùng lời cảnh báo trong System Prompt thay cho code kiểm soát hoàn tiền"**.
> - **Cú lừa ở D (Nghe rất "khách quan"):** Kiến trúc sư chuyên nghiệp **KHÔNG** thoái thác trách nhiệm bằng cách bắt lãnh đạo tự chọn giữa 2 phương án đều vỡ ràng buộc cứng (Haiku vỡ rủi ro pháp lý, Opus vỡ SLA 2.5s & ngân sách) khi đã có phương án kiến trúc tối ưu hơn!

### Practice Q2 — Handling an Unrealistic "100% Accuracy" Demand
During an architecture review for a clinical documentation assistant that summarizes physician notes into structured billing-code suggestions, the Chief Compliance Officer states: *"Healthcare audits carry heavy fines. Unless you can guarantee 100% coding accuracy with zero hallucinations from Claude, I will not approve moving to a pilot."*

What is the most effective way to respond and move the decision forward?
- **A.** Guarantee 100% accuracy by upgrading to Claude Opus with Extended Thinking enabled, setting `temperature = 0`, and appending a strict compliance instruction forbidding unverified billing codes.
- **B.** Agree that LLMs cannot achieve 100% deterministic accuracy and formally recommend cancelling the entire initiative so the hospital avoids all compliance exposure.
- **C.** Explain transparently that no probabilistic model (or human coder) guarantees 100% accuracy in isolation, then reframe reliability at the system level: pair Claude's draft suggestions with mandatory inline source-note citations, deterministic billing-rule validation code, and mandatory certified-coder HITL review before claim submission—proposing a zero-risk Shadow Mode comparison against the current manual coding error baseline.
- **D.** Reframe the compliance requirement as a soft preference, launch a silent unannounced pilot with five cooperative physicians, and return to the Chief Compliance Officer in 60 days with favorable accuracy numbers.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Xây dựng **Calibrated Trust** cực kỳ sắc bén: (1) Thẳng thắn thừa nhận bản chất xác suất của LLM (và cả con người cũng có tỷ lệ sai baseline); (2) Chuyển trọng tâm sang **độ tin cậy cấp hệ thống (Defense-in-Depth)**: trích dẫn trực tiếp nguồn bệnh án + code kiểm tra luật mã hóa tất định + nhân viên mã hóa có chứng chỉ duyệt **HITL** trước khi nộp bảo hiểm; (3) Đề xuất **Shadow Mode** rủi ro bằng 0 để đối chiếu bằng số liệu thật.
> - **Cú lừa ở A:** Bẫy kinh điển — Opus + Extended Thinking + `temperature = 0` + prompt nghiêm khắc **KHÔNG BAO GIỜ** đảm bảo 100% độ chính xác hay 0% ảo giác! Hứa vậy là tự sát về uy tín và pháp lý.
> - **Cú lừa ở B (Bẫy cực đoan ngược lại):** "Đầu hàng sớm" bỏ phí giá trị thực dù thiết kế **Copilot/HITL + code kiểm chứng** hoàn toàn đáp ứng chuẩn tuân thủ y tế.
> - **Cú lừa ở D:** Triển khai chui qua mặt Chief Compliance Officer với dữ liệu bệnh án thực tế là hành vi vi phạm nghiêm trọng quản trị và luật y tế (HIPAA).

---

## 5. Related Links
- Parent Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Previous: [[Lesson 6.1 - Structured Discovery and Requirements]]
- Next: [[Lesson 6.3 - Feedback Loops, Expectations and SLAs]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
