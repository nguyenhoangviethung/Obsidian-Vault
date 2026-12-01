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
  - lesson-6-5
---

# Lesson 6.5: Guiding the Solution Lifecycle
*Điều phối Toàn bộ Vòng đời Giải pháp (Day-2, Nâng cấp Model, Drift & Khai tử)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Execute **zero-surprise Claude model upgrades and deprecation migrations** gated by Golden Dataset, behavioral-shift checks, and Shadow/Canary rollouts. *(Nâng cấp & chuyển đổi model trước hạn deprecation an toàn bằng Golden Set & Shadow/Canary)*
> 2. Diagnose and mitigate the **4 types of Day-2 production drift** (*Data/Knowledge, Input/Distribution, Behavioral/Prompt, and Business/Value Drift*). *(Phát hiện và xử lý 4 dạng trôi lệch trên production)*
> 3. Govern **controlled cross-team expansion** without introducing multi-tenant security leaks, prompt conflicts, or unmeasured regressions. *(Mở rộng giải pháp sang phòng ban mới có kiểm soát)*
> 4. Recognize when to **retire an AI solution** and execute a **compliant, graceful sunsetting / decommissioning** checklist. *(Biết khi nào cần khai tử giải pháp và thực hiện đóng hệ thống đúng chuẩn tuân thủ)*

---

## 1. Safe Model Upgrades & Deprecation Management — Chuyển đổi Model Không Sập Production

Trong vòng đời Day-2, nhà cung cấp sẽ phát hành model mới tốt/rẻ hơn và công bố **lịch ngừng hỗ trợ (Deprecation Notice)** cho các phiên bản snapshot cũ.

> [!warning] Golden Migration Rule — Luật Vàng Khi Nâng cấp Model
> **NEVER** assume a newer or larger Claude model is a silent drop-in replacement! *(Không bao giờ mặc định model mới hơn hay lớn hơn là thay ngang 1-1 không cần test!)*
> Model mới có thể thay đổi **độ dài câu trả lời (verbosity), cách tuân thủ JSON/XML, tần suất từ chối (refusal rate), hành vi gọi tool (tool-calling syntax), độ trễ và chi phí** — đủ để làm vỡ parser hoặc làm lệch quyết định nghiệp vụ phía sau!

### 6-Step Model Migration Playbook — Quy trình 6 Bước Chuyển đổi Model

```mermaid
flowchart TD
    M1["1. Track Deprecation Notices Early<br/>Inventory all pinned model IDs & sunset dates"] --> M2["2. Run Full Offline Regression & Safety Eval<br/>Same Golden Dataset + Edge Cases + Red-Team Suite"]
    M2 --> M3["3. Inspect Behavioral Shifts<br/>Schema validity · Verbosity · Tool calls · Refusals · P95 Latency · Cost"]
    M3 --> M4["4. Recalibrate Prompts / Thresholds If Needed<br/>Fix prompt quirks · Re-verify against baseline SLOs"]
    M4 --> M5["5. Shadow Mode → Canary Rollout<br/>Compare live traffic side-by-side · Monitor SLOs & user edits"]
    M5 --> M6["6. Cutover, Update Pin & Archive ADR<br/>Keep instant rollback flag until stabilization window passes"]
```

---

## 2. Detecting & Fixing the 4 Types of Day-2 Drift — 4 Dạng "Trôi lệch" Sau Khi Ra mắt

Một hệ thống Claude đạt 96% lúc ra mắt có thể âm thầm tụt xuống 81% sau 6 tháng mà **không hề có 1 dòng code nào thay đổi**. Kiến trúc sư phải phân biệt đúng 4 nguyên nhân để chữa đúng bệnh:

| Drift Type *(Loại trôi lệch)* | What Changed? *(Cái gì đã thay đổi?)* | Early Warning Signal *(Tín hiệu sớm)* | Correct Architectural Action *(Hành động đúng)* |
| :--- | :--- | :--- | :--- |
| **1. Data / Knowledge Drift** | Chính sách, sản phẩm, biểu phí đổi nhưng kho RAG vẫn giữ tài liệu cũ | Tăng lỗi *outdated policy*, tăng khiếu nại trích dẫn sai | Xây pipeline đồng bộ dữ liệu tự động, gắn metadata `effective_date` / TTL và lọc tài liệu hết hạn |
| **2. Input / Distribution Drift** | Người dùng bắt đầu hỏi nhóm câu hỏi/ngôn ngữ/tài liệu ngoài phạm vi ban đầu | Tỷ lệ `out-of-scope`, escalation hoặc số lượt hỏi lại tăng đột biến | Phân cụm truy vấn mới → mở rộng **Golden Dataset** → quyết định mở rộng scope có kiểm soát hoặc chặn định tuyến rõ ràng |
| **3. Behavioral / Prompt Drift** | Hàng chục lần sửa prompt lặt vặt hoặc đổi cấu hình model/tool làm méo hành vi cũ | Tụt điểm trên các ca hồi quy cũ, thay đổi độ dài/tỷ lệ từ chối | Khóa thay đổi prompt bằng **Git + CI/CD Golden Set gate**; dọn dẹp prompt định kỳ |
| **4. Business / Value Drift** | Lưu lượng tăng/giảm đột biến, giá SaaS thay thế rẻ hơn, hoặc KPI công ty đổi | **Full TCO vượt lợi ích kinh doanh**, tỷ lệ sử dụng (adoption) giảm mạnh | Tái tối ưu kiến trúc (Caching/Routing) hoặc **cân nhắc Buy / Retirement (Sunsetting)** |

---

## 3. Controlled Expansion vs. Reckless Scaling — Mở rộng Có Kiểm soát

Khi công cụ Claude thành công ở Phòng Nhân sự (HR) và 4 phòng ban khác (Pháp chế, Tài chính, Bán hàng, IT) muốn dùng chung ngay tháng sau:
- **KHÔNG** nhồi hết tài liệu và quy tắc của 5 phòng ban vào cùng 1 System Prompt & 1 vector index chung → gây **rò rỉ phân quyền (cross-tenant data leak)**, **Context Bloat** và **Instruction Conflict**!
- **LÀM ĐÚNG:**
  1. Chạy lại mini-Discovery cho từng phòng ban mới (kiểm tra ràng buộc pháp lý & NFR riêng).
  2. Áp dụng **Tenant / RBAC Isolation** ở lớp retrieval & tool execution (bằng code, không bằng prompt!).
  3. Tổ chức tri thức theo **Prompt Modules / Skills (Progressive Disclosure)** để mỗi phòng ban version và kiểm thử độc lập.
  4. Mở rộng **Golden Dataset** bao phủ ca biên của từng phòng ban mới và rà soát lại **Rate Limits / Token Quotas / Cost Chargeback** trước khi onboard.

---

## 4. Intentional Retirement & Graceful Sunsetting — Khai tử Giải pháp Đúng Chuẩn

Giữ mãi một hệ thống AI đã lỗi thời (**"Zombie AI"**) vừa đốt tiền bảo trì/eval, vừa tạo lỗ hổng bảo mật (API key cũ, kho vector chứa PII không ai vá lỗi).

**Khi nào cần quyết định Retire / Sunset?**
- ROI âm kéo dài sau khi tính đủ **TCO** (chi phí bảo trì eval + HITL + hạ tầng > giá trị tạo ra).
- Bài toán đã ổn định hoàn toàn và có thể thay bằng **code tất định rẻ hơn 10x** hoặc **tính năng có sẵn trong SaaS lõi** (Buy thắng Build).
- Tỷ lệ áp dụng thực tế quá thấp dù đã cải tiến, hoặc thay đổi quy định pháp lý khiến rủi ro không thể giảm thiểu hợp lý.

**Graceful Sunsetting Checklist *(5 bước bắt buộc khi tắt hệ thống)*:**
1. **Stakeholder Notice & Migration Path:** Thông báo trước đủ thời gian, cung cấp lộ trình chuyển đổi (sang hệ thống mới hoặc quy trình chuẩn).
2. **Audit Log & Compliance Archival:** **KHÔNG** xóa bừa log kiểm toán! Xuất và lưu trữ bất biến (immutable archive) đúng thời hạn luật định (VD: 5–7 năm với tài chính/y tế).
3. **Data & PII Purge:** Xóa sạch dữ liệu vận hành, cache, và **vector indexes** chứa dữ liệu/PII khách hàng không còn cần giữ theo chính sách lưu trữ.
4. **Revoke Credentials & Integrations:** Thu hồi toàn bộ **API keys, IAM roles, service accounts, và quyền MCP/webhook** để loại bỏ bề mặt tấn công.
5. **Close the Loop:** Cập nhật danh mục tài sản (CMDB), đánh dấu ADR ở trạng thái `Retired`, và thực hiện buổi **Post-Lifecycle Retrospective** rút bài học cho các dự án AI sau.

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Zero-Surprise Model Deprecation Migration
Anthropic announces that the pinned Claude model snapshot powering your regulated financial-advisory document-extraction pipeline will be deprecated in 90 days. The pipeline processes 40,000 documents daily with strict JSON schema validation, P95 latency ≤ 3 seconds, and mandatory compliance audit thresholds. Engineering reports that the recommended newer Claude model is faster and 20% cheaper per token.

Which migration strategy is most defensible?
- **A.** Swap the model ID directly in production during a low-traffic Sunday window because the newer model is faster, cheaper, and from the same model family, then monitor error dashboards for 48 hours.
- **B.** Pin the exact candidate snapshot in staging, run the full Golden Dataset, schema-validation, and compliance/safety regression suites comparing old vs. new models side-by-side, recalibrate prompts/parsers for any behavioral shifts (verbosity, refusals, JSON formatting), validate live traffic via Shadow Mode → phased Canary rollout, and retain an instant rollback toggle until SLOs stabilize.
- **C.** Switch the production config to a floating `"latest"` model alias right now so future deprecations are handled automatically without requiring repeated engineering migration sprints.
- **D.** Request an indefinite deprecation exemption from the vendor while halting all downstream updates, avoiding any migration risk to a regulated financial pipeline.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Thực hiện trọn vẹn quy trình nâng cấp model chuẩn CCAR-P: (1) Pin chính xác mã snapshot ứng viên; (2) Chạy toàn bộ **Golden Dataset + Schema + Compliance/Safety Eval** so sánh đối xứng cũ vs. mới; (3) Hiệu chỉnh prompt/parser nếu phát hiện thay đổi hành vi (độ dài, tỷ lệ từ chối, format JSON); (4) Xác minh trên lưu lượng thật bằng **Shadow Mode → Canary từng phần** kèm công tắc rollback tức thì!
> - **Cú lừa ở A:** Giả định sai lầm phổ biến nhất ("cùng họ model, nhanh hơn, rẻ hơn thì cứ thay thẳng") — bỏ qua nguy cơ lệch format JSON hoặc thay đổi tỷ lệ từ chối làm gãy pipeline tài chính 40,000 hồ sơ/ngày!
> - **Cú lừa ở C (Bẫy tự động hóa tiện lợi):** Dùng alias `"latest"` trên production biến mọi lần nâng cấp tương lai thành thay đổi âm thầm không qua kiểm thử — vi phạm thẳng quy trình kiểm soát thay đổi tài chính!
> - **Cú lừa ở D:** Model cũ cuối cùng vẫn sẽ ngừng hoạt động theo lịch sunset của nhà cung cấp; trì hoãn chỉ khiến đội ngũ phải vội vã di chuyển sát ngày cắt dịch vụ với rủi ro gấp bội.

### Practice Q2 — Governing Day-2 Drift and Compliant Sunsetting *(Choose TWO)*
Twelve months after launch, you review two mature internal Claude solutions:
- **System 1 (HR Policy Assistant):** Accuracy on live employee queries declined from 94% to 79% over 4 months with zero code deployments; triage reveals HR updated 18 leave-and-benefits PDFs on SharePoint without re-indexing the RAG store, and employees began asking new equity-compensation questions outside the original scope.
- **System 2 (Legacy Invoice Categorizer):** Usage dropped to 4% after the company upgraded its ERP to a native deterministic categorization module; maintaining custom prompts, evals, and HITL reviews now costs 3x the value delivered.

Which **TWO** lifecycle governance actions should you take? *(Choose TWO)*
- **A.** For System 1, address both Data Drift and Input Drift by automating incremental RAG re-indexing with document `effective_date` / deprecation metadata, expanding the Golden Dataset with anonymized samples of the new equity queries, and either adding explicit out-of-scope routing or running a scoped discovery/eval cycle before enabling equity support.
- **B.** For System 1, upgrade the underlying model from Sonnet to Opus with Extended Thinking so Claude can infer updated HR policies and answer new equity questions accurately without changing the RAG pipeline.
- **C.** For System 2, execute a Graceful Sunsetting / Decommissioning plan: notify remaining users with a clear migration path to the native ERP module, preserve required audit logs in immutable compliance storage per retention policy, purge obsolete vector indexes/PII caches, and revoke all API keys, IAM roles, and MCP/ERP credentials.
- **D.** For System 2, immediately terminate the cloud account and hard-delete all application databases, vector stores, and historical audit logs tonight to cut monthly cloud and API spend to zero as fast as possible.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A, C**
> - **Tại sao A đúng:** Bắt trúng cả 2 dạng drift của System 1: **Data Drift** (tài liệu HR mới chưa được re-index → tự động hóa đồng bộ RAG + gắn metadata hiệu lực) và **Input Drift** (nhân viên hỏi sang chủ đề cổ phiếu thưởng ngoài scope cũ → bổ sung vào Golden Set, định tuyến chặn rõ ràng hoặc chạy discovery/eval bài bản trước khi mở rộng scope).
> - **Tại sao C đúng:** Khi ERP lõi đã thay thế được bài toán bằng module tất định và TCO của giải pháp AI bị âm, quyết định đúng là **Khai tử có kiểm soát (Graceful Sunsetting)**: thông báo chuyển đổi, **giữ nguyên audit log theo đúng thời hạn pháp lý**, xóa kho vector/PII thừa và **thu hồi sạch API keys / IAM / quyền tích hợp** để không để lại "Zombie AI"!
> - **Cú lừa ở B (Bẫy "Ném model to vào lỗi RAG"):** Dù có nâng lên Opus + Extended Thinking, Claude **không thể tự đoán ra** 18 file PDF chính sách mới chưa được nạp vào RAG hay thông tin cổ phiếu thưởng nội bộ không có trong context!
> - **Cú lừa ở D (Bẫy "Tắt sạch tiết kiệm tiền ngay"):** Xóa luôn **historical audit logs** và cắt đột ngột không thông báo người dùng cuối vi phạm nghiêm trọng chính sách lưu trữ hồ sơ kiểm toán tài chính!

---

## 6. Related Links
- Parent Domain: [[Domain-6 Stakeholders & Lifecycle]]
- Previous: [[Lesson 6.4 - Architecture Docs and Deployment Guides]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
- Practice & Traps: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]] | [[CCAR-P Sample Questions - Set 01]]
