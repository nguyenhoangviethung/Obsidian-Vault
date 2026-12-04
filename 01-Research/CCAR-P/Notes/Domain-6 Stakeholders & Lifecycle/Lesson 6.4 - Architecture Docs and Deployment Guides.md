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
  - lesson-6-4
---

# Lesson 6.4: Architecture Docs and Deployment Guides
*Tài liệu Kiến trúc, ADR, Hướng dẫn Triển khai & Bàn giao Vận hành*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Write high-leverage **Architecture Decision Records (ADRs)** capturing *Context, Decision, Alternatives Considered, Trade-Offs, and Revisit Triggers* to prevent institutional amnesia. *(Viết ADR chuẩn để lưu lại lý do quyết định và chống mất trí nhớ tổ chức)*
> 2. Produce essential **AI System Blueprints** (Trust Boundaries, PII/Data Flows, Prompt/Model/Tool Inventory, Eval Gates) kept alive as **Docs-as-Code** in Git. *(Xây bộ tài liệu kiến trúc AI sống động theo chuẩn Docs-as-Code)*
> 3. Author actionable **Deployment Guides** (environment parity, secrets management, **exact pinned model IDs**, CI/CD eval gates, rollback mechanics) and **3 AM AI Incident Runbooks**. *(Soạn Deployment Guide pin phiên bản model chuẩn và Incident Runbook trực sự cố AI)*
> 4. Execute a clean **Operational Readiness Review (ORR)** handoff from architects/builders to SRE and platform operations teams. *(Tổ chức ORR bàn giao sạch sẽ sang đội SRE/Vận hành)*

---

## 1. The 4 Essential Enterprise AI Documentation Artifacts — Bộ 4 Tài liệu Sống còn

Tài liệu kiến trúc chuẩn CCAR-P **không phải** một file PDF 120 trang viết xong rồi bỏ xó trên SharePoint. Nó là **4 hiện vật gọn nhẹ, có chủ sở hữu rõ ràng, nằm trong Git (Docs-as-Code)** và cập nhật cùng PR với code/prompt:

| Artifact *(Tài liệu)*                     | Core Question Answered *(Trả lời câu hỏi gì?)*                  | Must-Have Contents *(Nội dung bắt buộc)*                                                                                              | Primary Audience *(Người đọc chính)*    |
| :---------------------------------------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------- |
| **1. Architecture Decision Record (ADR)** | *"TẠI SAO ta chọn kiến trúc này thay vì phương án khác?"*       | Status, Context, **Decision**, **Rejected Alternatives**, Consequences/Trade-Offs, **Revisit Triggers**                               | Kiến trúc sư, Kỹ sư mới, Kiểm toán viên |
| **2. System & Trust-Boundary Blueprint**  | *"Dữ liệu đi đâu, đâu là ranh giới tin cậy và ai kiểm soát?"*   | Sơ đồ luồng dữ liệu & PII, AuthN/AuthZ, MCP/Tool boundaries, Model/Prompt/Cache inventory, Retention policy                           | InfoSec, Legal, Platform Eng            |
| **3. Deployment & Rollback Guide**        | *"Triển khai an toàn & lùi bản thế nào không cần đoán?"*        | Dev/Staging/Prod parity, **Exact Pinned Model IDs**, Secrets Manager (không hardcode), CI/CD Eval Gates, Feature Flags, lệnh Rollback | DevOps, Release Eng, SRE                |
| **4. AI Incident Runbook**                | *"3 giờ sáng báo động kêu thì làm bước 1–2–3 gì ngay lập tức?"* | Phân loại Severity, cách xử lý `429/529`, đột biến chi phí, prompt injection, rò rỉ PII, **Kill Switch / Fallback**, Escalation tree  | SRE On-Call, Security Ops               |

```mermaid
flowchart TD
    GIT["Docs-as-Code Repository (Git)<br/>Co-located with Prompts · Schemas · Eval Suites · IaC"] --> A1["ADRs (Immutable History)<br/>Why Workflow > Agent · Why Sonnet · Revisit Triggers"]
    GIT --> A2["Trust-Boundary & Data Flow Blueprint<br/>PII Redaction · RBAC · MCP Tools · Audit Storage"]
    GIT --> A3["Deployment & Rollback Guide<br/>Pinned Model IDs · Secrets · CI/CD Eval Gate · Canary"]
    GIT --> A4["3 AM AI Incident Runbooks<br/>429/529 · Cost Spike · Quality Drop · Kill Switch"]
    A1 --> ORR["Operational Readiness Review (ORR)<br/>Formal Sign-Off & SRE On-Call Handoff"]
    A2 --> ORR
    A3 --> ORR
    A4 --> ORR
```

---

## 2. Architecture Decision Records (ADRs) — Vũ khí Chống "Mất Trí nhớ Tổ chức"

Chín tháng sau khi hệ thống chạy, 2 kỹ sư gốc chuyển team. Kỹ sư mới nhìn vào hệ thống và hỏi: *"Sao không đổi sang Autonomous Agent cho hiện đại? Sao lại dùng Sonnet có Prompt Caching thay vì fine-tune?"* Nếu không có **ADR**, họ có thể lặp lại đúng sai lầm đắt giá đã từng bị bác bỏ!

**Cấu trúc 1 trang chuẩn cho mỗi ADR (bất biến — khi đổi quyết định thì tạo ADR mới đánh dấu `Supersedes ADR-004`):**
1. **Status:** `Proposed` → `Accepted` → (sau này có thể `Superseded by ADR-012`).
2. **Context & Constraints:** Ràng buộc cứng lúc ra quyết định (VD: SLA ≤ 2.5s, EU residency, ngân sách $0.03/ticket).
3. **Decision:** Quyết định cụ thể đã chọn.
4. **Alternatives Considered & Rejected:** Tối thiểu 2 phương án bị loại kèm số liệu vì sao loại.
5. **Consequences & Residual Risks:** Trade-offs chấp nhận đánh đổi và cách giảm thiểu.
6. **Revisit Triggers (Điều kiện xét lại):** Khi nào quyết định này cần mở lại? (VD: *"Xét lại nếu lưu lượng vượt 500 RPS hoặc Anthropic ra model tier mới giảm ≥ 50% độ trễ"*).

---

## 3. Deployment Guide & AI Incident Runbook Must-Haves — Chuẩn Bàn giao SRE (ORR)

### Deployment Guide Non-Negotiables *(Điều không thể thiếu khi triển khai)*
- **Pin Exact Model Version IDs:** Luôn cấu hình mã phiên bản cụ thể (VD: `claude-sonnet-4-20250514`), **KHÔNG** dùng alias trôi nổi (`latest`) trên production để tránh nhà cung cấp đổi hành vi âm thầm.
- **Version Prompts, Tool Schemas & Eval Datasets Together:** Mọi thay đổi prompt/schema phải được gắn tag phiên bản cùng code để khi **rollback** sẽ lùi đồng bộ cả 3 thứ!
- **Secrets & Least-Privilege IAM:** API keys lấy từ Secrets Manager/Vault với cơ chế xoay vòng (rotation), tách biệt key Dev / Staging / Prod và giới hạn hạn mức chi tiêu (**spend limits**) riêng cho từng môi trường.

### 3 AM AI Incident Runbook Scenarios *(Kịch bản trực sự cố đặc thù AI)*

| Incident Symptom *(Triệu chứng 3 giờ sáng)* | Immediate Containment *(Khoanh vùng tức thì)*                                                                                 | Verification & Recovery *(Xác minh & Khôi phục)*                                     |
| :------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| **Upstream `HTTP 429` / `529` / Outage**    | Kích hoạt **Circuit Breaker / Graceful Degradation** (chuyển sang fallback search / hàng đợi bất đồng bộ); bật backoff+jitter | Xác nhận tải ổn định trên status page & dashboard trước khi mở lại traffic từng bước |
| **Sudden Token / Cost Spike**               | Kiểm tra `cache_read` hit rate (có bị lỗi phá cache không?) hoặc agent loop; kích hoạt **per-tenant rate cap / kill switch**  | Rollback PR gần nhất hoặc siết `max_tokens` / `max_iterations`                       |
| **Quality / Schema Validity Drop**          | So sánh phiên bản prompt/model/RAG index mới nhất; chạy nhanh smoke eval trên Golden Set                                      | **Rollback** đồng bộ prompt + RAG index về bản `last-known-good`                     |
| **Suspected Prompt Injection / PII Leak**   | Bật **Kill Switch** cô lập tính năng/tool bị ảnh hưởng; giữ nguyên log bất biến phục vụ điều tra (**không xóa log!**)         | Leo thang ngay sang **InfoSec Incident Response** theo đúng escalation tree          |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Preventing Architectural Drift & Institutional Amnesia
Eighteen months after launching a mission-critical Claude underwriting workflow, the original lead architect leaves the company. Newly hired senior engineers notice the system uses a fixed 3-step Prompt Chaining workflow with deterministic Python risk scoring instead of an autonomous multi-agent framework. Unable to find why the design was chosen in the 200-slide kickoff deck, they begin refactoring the workflow into an autonomous agent—unknowingly reintroducing an auditability and P95 latency violation that Legal and SRE had previously rejected.

Which documentation practice would have best prevented this failure?
- **A.** Require lead architects to record a 60-minute video walkthrough of the system design at launch and store it in the company shared drive for all incoming engineers to watch during onboarding.
- **B.** Maintain an automatically generated API Swagger specification alongside weekly commit-log exports in Confluence so incoming engineers can trace every runtime function call and recent code change.
- **C.** Prohibit all future architectural modifications to production AI systems once initial compliance sign-off is granted, permanently locking the underwriting repository to minor defect patches only.
- **D.** Maintain Git-versioned ADRs inside the repo recording Legal and SRE constraints, rejected autonomous-agent alternatives, trade-offs, and revisit triggers, and require PR checks against them.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: D**
> - **Tại sao D đúng:** Đây là công dụng số 1 của **ADR (Architecture Decision Records)** theo chuẩn Docs-as-Code: gọn nhẹ, nằm ngay trong Git repo, ghi rõ **bối cảnh, ràng buộc cứng của Legal/SRE, các phương án từng bị bác bỏ (Autonomous Agent) và điều kiện xét lại (Revisit Triggers)**, đồng thời gắn vào quy trình PR review để mọi kỹ sư đời sau biết *TẠI SAO* hệ thống được thiết kế như vậy!
> - **Cú lừa ở A:** Video dài 60 phút không tìm kiếm được bằng text, nhanh chóng lỗi thời và không ai xem lại trước khi mở PR refactor.
> - **Cú lừa ở B:** Swagger và commit log chỉ cho biết hệ thống *ĐANG CHẠY GÌ (What)*, hoàn toàn không giải thích *TẠI SAO (Why)* phương án Multi-Agent từng bị Legal/SRE bác bỏ!
> - **Cú lừa ở C (Bẫy "đóng băng hệ thống"):** Cấm vĩnh viễn mọi cải tiến kiến trúc là phản mẫu Lifecycle; giải pháp đúng là có **Revisit Triggers** trong ADR để biết *khi nào được phép* xem xét lại thiết kế chứ không phải đóng băng mãi mãi.

### Practice Q2 — Operational Readiness Review (ORR) & SRE Handoff Failure
A product engineering team finishes building a high-volume Claude customer-billing assistant and asks the SRE team to assume 24/7 on-call ownership next Monday. During the Operational Readiness Review (ORR), SRE inspects the repository and discovers: (1) production config points to a floating `"latest"` Claude model alias, (2) API keys are shared across Staging and Production, (3) prompt templates live in an unversioned admin web UI separate from Git, and (4) the only operations document is a high-level system architecture diagram. SRE refuses sign-off.

Which remediation package resolves all ORR blockers for a production-grade handoff?
- **A.** Keep the unversioned admin UI so analysts can hot-fix prompts rapidly during outages, add a second floating model alias as a fallback target, and host a two-hour knowledge-transfer call with SRE.
- **B.** Reassign 24/7 on-call pager duty permanently to the product engineering team while launching into production on Monday as scheduled, bypassing the remaining SRE readiness sign-off gates.
- **C.** Pin exact model IDs, separate environment secrets with spend caps, version prompts and schemas in Git with CI eval gates for atomic rollback, and ship AI incident runbooks for ORR review.
- **D.** Export a 100-page PDF design specification covering all prompt wording and vendor SLA links, and grant SRE full admin credentials to the shared API account so responders can debug directly.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Giải quyết triệt để cả **4 lỗ hổng vận hành nghiêm trọng** mà SRE chỉ ra: (1) **Pin exact model ID** chặn thay đổi hành vi âm thầm; (2) **Tách secrets & spend cap** giữa Staging/Prod; (3) Đưa **prompt & tool schema vào Git + CI/CD eval gate** để rollback nguyên tử (atomic rollback); (4) Bổ sung **AI Incident Runbooks** có sẵn quy trình xử lý `429/529`, đột biến chi phí, sụt chất lượng và kill switch trước khi duyệt lại ORR!
> - **Cú lừa ở A:** Giữ lại đúng các điểm yếu gây sập production (sửa prompt trực tiếp không version trên UI, dùng model alias trôi nổi) và chỉ "họp chuyển giao 2 tiếng" thay cho tài liệu & kiểm soát kỹ thuật.
> - **Cú lừa ở B (Nghe rất "ưu tiên tiến độ"):** Chuyển trực on-call cho team dev nhưng vẫn đẩy một hệ thống dùng chung key Prod/Staging, không version prompt và không có runbook lên production là **bỏ qua cổng an toàn ORR**!
> - **Cú lừa ở D:** File PDF 100 trang tĩnh không giải quyết được bất kỳ lỗi cấu hình nào (alias trôi nổi, chung key, thiếu runbook thao tác nhanh lúc 3 giờ sáng).

---

## 5. Related Links
- Parent Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Previous: [[Lesson 6.3 - Feedback Loops, Expectations and SLAs]]
- Next: [[Lesson 6.5 - Guiding the Solution Lifecycle]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
