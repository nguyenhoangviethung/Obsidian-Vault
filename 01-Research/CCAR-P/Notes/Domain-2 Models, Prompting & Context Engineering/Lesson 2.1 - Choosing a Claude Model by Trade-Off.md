---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-2 Models, Prompting & Context Engineering]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-2
  - lesson-2-1
---

# Lesson 2.1: Choosing a Claude Model by Trade-Off
*Chọn Mô hình Claude theo Ma trận Đánh đổi*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Compare **Haiku, Sonnet, and Opus** across **intelligence, latency (TTFT & throughput), and cost**. *(So sánh 3 tầng model theo trí tuệ, độ trễ và chi phí)*
> 2. Design **Model Routing & Cascading** architectures instead of forcing one model tier onto every request. *(Thiết kế định tuyến / phân tầng model thay vì dùng 1 cỡ model cho tất cả)*
> 3. Know when to toggle **Extended Thinking** vs. switching model tiers. *(Biết khi nào bật Extended Thinking thay vì đổi tầng model)*
> 4. Validate model selection **empirically on a Golden Dataset** before changing production traffic. *(Kiểm chứng thực nghiệm trên tập chuẩn vàng trước khi đổi model)*

---

## 1. The Claude Model Tier Matrix — Ma trận 3 Tầng Mô hình Claude

| Model Tier | Strength Profile (Điểm mạnh) | Best Production Workloads (Tác vụ phù hợp nhất) | Watch Out For (Rủi ro nếu dùng sai) |
| :--- | :--- | :--- | :--- |
| **Claude Haiku** *(Fast / Economy Tier)* | Lowest cost, fastest TTFT, highest throughput *(Rẻ nhất, phản hồi nhanh nhất, chịu tải cao)* | High-volume classification, intent routing, guardrail pre-checks, simple extraction, quick FAQ formatting | Có thể trượt các ca suy luận đa ràng buộc, pháp lý tinh vi hoặc code phức tạp |
| **Claude Sonnet** *(Balanced Workhorse Tier)* | Optimal intelligence-to-cost & speed ratio *(Cân bằng tốt nhất cho 80%+ hệ thống enterprise)* | Production RAG synthesis, coding agents, tool orchestration, structured extraction from complex docs, customer support drafting | Quá nặng/đắt nếu chỉ dùng để phân loại 3 nhãn đơn giản ở quy mô triệu request/ngày |
| **Claude Opus** *(Flagship / Deep Reasoning Tier)* | Highest reasoning depth, nuanced judgment, complex synthesis *(Suy luận sâu nhất, xử lý ca cực khó/mơ hồ)* | High-stakes legal/financial analysis, hard architecture/debugging, **LLM-as-a-Judge** grader, complex multi-source executive synthesis | Chi phí cao nhất & độ trễ chậm nhất $\rightarrow$ dễ vỡ SLA real-time và vượt ngân sách nếu dùng tràn lan |

---

## 2. Smart Model Selection Patterns — 3 Pattern Chọn Model Chuẩn Kiến trúc sư

```mermaid
flowchart TD
    REQ["Incoming Request"] --> R["Fast Router (Haiku / Code)<br/>Classify complexity & intent"]
    R -->|"Simple FAQ / Triage (~70%)"| H["Claude Haiku<br/>Fast · Low Cost"]
    R -->|"Standard Workflow / RAG (~25%)"| S["Claude Sonnet<br/>Balanced Quality & Speed"]
    R -->|"High-Stakes / Ambiguous (~5%)"| O["Claude Opus (or Sonnet + Extended Thinking)<br/>Deep Reasoning"]
    H --> EV["Verify against Golden Eval Set<br/>(Accuracy · P95 Latency · Cost/Req)"]
    S --> EV
    O --> EV
```

1. **Model Routing (Intent/Complexity Dispatch):** Dùng bộ phân loại siêu nhẹ (Code hoặc Haiku) đẩy ca dễ sang **Haiku**, ca chuẩn sang **Sonnet**, ca đặc biệt khó sang **Opus**.
2. **Model Cascading (Escalation on Low Confidence):** Thử xử lý bằng model nhanh/rẻ trước; nếu độ tự tin thấp, kiểm tra code/schema thất bại, hoặc gặp ca biên $\rightarrow$ **tự động leo thang (escalate)** lên Sonnet/Opus. *(Lưu ý: chỉ dùng khi SLA độ trễ cho phép 2 lượt gọi ở các ca leo thang!)*
3. **Right-Sizing per Pipeline Stage (nối với Bài 1.5):** Trong cùng 1 workflow:
   - Stage 1 (Extract/Classify): **Haiku**
   - Stage 2 (Policy/Math): **Deterministic Code**
   - Stage 3 (Complex Risk Synthesis): **Sonnet / Opus**
   - Offline Evaluation Grader: **Opus** (LLM-as-a-Judge chạy offline không lo SLA thời gian thực!).

### Extended Thinking vs. Upgrading Model Tier
- **Extended Thinking** cấp thêm **ngân sách token suy luận nội bộ (`budget_tokens`)** cho Sonnet/Opus trước khi xuất câu trả lời.
- **Dùng khi:** Bài toán cần lập luận đa bước, gỡ rối code khó, kiểm tra ràng buộc chéo mà **chấp nhận thêm độ trễ & chi phí thinking tokens**.
- **Tránh khi:** Tác vụ đơn giản (trích xuất, phân loại cơ bản) hoặc có SLA real-time cực gắt (`< 2s`).

---

## 3. Hard-Constraint Filtering Before Model Choice — Lọc bằng Ràng buộc Cứng

Trước khi so sánh Haiku/Sonnet/Opus, luôn kiểm tra 4 yếu tố thực tế:
1. **Accuracy Floor (Sàn chất lượng):** Nếu stakeholder khóa cứng *"accuracy must remain unchanged"*, **KHÔNG được tự ý hạ tầng model** trừ khi đã chứng minh trên Golden Dataset rằng model nhỏ + prompt cải tiến đạt điểm tương đương.
2. **Latency SLA:** Tác vụ tương tác live `< 2s` ưu tiên **Haiku / Sonnet (không bật Extended Thinking nặng)** + Streaming + Prompt Caching.
3. **Deployment & Region Availability:** Nếu bắt buộc chạy trong VPC qua **AWS Bedrock / Google Vertex AI** tại một vùng địa lý cụ thể (Data Residency, VD: EU Frankfurt), phải kiểm tra **model ID nào được hỗ trợ sẵn tại region đó**.
4. **Model Pinning:** Trên production, luôn **ghim đúng Model Snapshot ID** (không dùng alias tự trôi) để tránh hành vi thay đổi đột ngột mà chưa chạy regression eval.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 2.1

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Use Opus everywhere to guarantee quality"** | Phá vỡ SLA độ trễ và đội chi phí gấp nhiều lần cho các tác vụ đơn giản | **Right-size theo từng bước / dùng Routing** |
| **"Switch everything to Haiku to cut costs by 40%"** *(khi đề cấm giảm accuracy)* | Gây tụt độ chính xác trên các ca phức tạp | Profile chi phí trước (dùng **Prompt Caching** trước), chỉ route phần dễ sang Haiku khi **eval chứng minh không tụt điểm** |
| **"Use Cascading (Haiku → Sonnet → Opus) for a strict 1.5s P95 SLA"** | Các ca bị escalate phải chịu tổng độ trễ cộng dồn của 2–3 model $\rightarrow$ vỡ P95 SLA | Dùng **Routing 1 bước** hoặc chọn thẳng model vừa tầm |
| **"Benchmark on public leaderboards instead of internal data"** | Điểm benchmark công khai không phản ánh tài liệu/ca biên đặc thù của doanh nghiệp | Luôn đánh giá ứng viên model trên **internal Golden Dataset** |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Model Optimization Under Strict Accuracy & Latency Constraints
An enterprise SaaS support platform runs Claude Opus for all 120,000 daily customer queries. Monthly inference costs are 45% over budget, and P95 latency is 6.4 seconds (violating the **3.5-second SLA**). Log profiling shows **68%** of queries are straightforward password/billing-date FAQs, **27%** require multi-document troubleshooting RAG, and **5%** involve complex enterprise contract exceptions. Leadership requires that **troubleshooting and contract-exception accuracy must not degrade**.

Which architectural change best meets cost, latency, and accuracy constraints simultaneously?
- **A.** Migrate 100% of queries from Claude Opus to Claude Haiku with Extended Thinking enabled so latency drops below 3.5 seconds while Extended Thinking compensates for complex contract exceptions.
- **B.** Implement a **Model Cascading** pipeline where every query tries Haiku first, retries on Sonnet if confidence is below 0.85, and escalates to Opus if Sonnet fails validation, ensuring only hard cases pay Opus token prices.
- **C.** Introduce a lightweight **Model Routing** classifier (Haiku/code) that dispatches straightforward FAQs to Haiku (or cached responses), standard RAG troubleshooting to Sonnet, and complex contract exceptions to Opus—validating every tier against a stratified Golden Dataset before rollout.
- **D.** Keep Claude Opus for all queries to guarantee zero accuracy degradation, and move all month-end support traffic to the Message Batch API to reduce token costs by 50%.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Giải quyết trọn cả 3 ràng buộc: dùng **Model Routing** (định tuyến 1 bước ngay từ đầu, không bị cộng dồn độ trễ như cascading) để chia đúng tải (68% dễ $\rightarrow$ Haiku/cache, 27% RAG $\rightarrow$ Sonnet, 5% ca hợp đồng khó $\rightarrow$ Opus), và **kiểm chứng bằng Golden Dataset phân tầng** để chứng minh không tụt độ chính xác.
> - **Cú lừa ở A:** Hạ 100% xuống Haiku + bật Extended Thinking vừa không đảm bảo bằng Opus trên ca hợp đồng phức tạp, vừa làm tăng độ trễ trên nhóm 68% FAQ đơn giản!
> - **Cú lừa ở B (Bẫy cực tinh vi — Cascading vs. Routing):** *Model Cascading* nghe rất chuyên nghiệp, nhưng ở đây có **P95 latency SLA = 3.5 giây**! Với 32% lượng truy cập phải leo thang từ Haiku $\rightarrow$ Sonnet (thậm chí $\rightarrow$ Opus), tổng độ trễ nối tiếp (`T_haiku + T_sonnet + T_opus`) chắc chắn sẽ **phá vỡ P95 SLA 3.5 giây**!
> - **Cú lừa ở D:** Batch API chạy bất đồng bộ $\rightarrow$ phá hủy hoàn toàn SLA live 3.5 giây.

### Practice Q2 — Evaluating a New Model Upgrade Safely
Anthropic releases a newer, lower-cost Claude Sonnet snapshot. Your engineering manager suggests immediately updating the production API config from the pinned older Opus model ID to the new Sonnet alias (`latest`) because public coding and reasoning benchmarks show the new Sonnet outscores the older Opus. The system generates compliance risk memos for a regulated insurer.

What should you recommend as Lead Architect?
- **A.** Switch to the new Sonnet `latest` alias immediately in production with a 10% Canary Rollout so you capture cost savings right away and automatically receive future Anthropic quality improvements.
- **B.** Pin the exact new Sonnet snapshot ID in staging, run your full **internal Golden Dataset regression suite** (measuring accuracy, citation faithfulness, refusal behavior, and P95 latency against the current Opus baseline), and migrate only if all compliance thresholds pass.
- **C.** Keep the older Opus model permanently without evaluating the new Sonnet, because public benchmarks are unrelated to insurance workflows and a lower-tier model can never match an older flagship tier.
- **D.** Run 20 representative insurance memos manually in the Anthropic Console Playground comparing both models side-by-side, and switch production if compliance reviewers prefer the new Sonnet outputs.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Kết hợp đủ 3 chuẩn CCAR-P: (1) **ghim chính xác snapshot ID** (không dùng alias trôi nổi `latest` trên hệ thống bảo hiểm quản lý chặt), (2) đánh giá khách quan trên **internal Golden Dataset** đối chiếu baseline hiện tại (không tin mù quáng public benchmark), (3) kiểm tra đủ cả faithfulness/refusal/latency trước khi chuyển.
> - **Cú lừa ở A:** Nghe *10% Canary* rất hợp lý, nhưng có 2 lỗi chết người: đẩy thẳng model chưa chạy offline regression lên 10% hồ sơ bảo hiểm thật, và dùng **alias `latest`** gây thay đổi hành vi không kiểm soát về sau!
> - **Cú lừa ở C:** Sai thực tế — thế hệ Sonnet mới hoàn toàn có thể vượt Opus cũ trên nhiều tác vụ; từ chối đánh giá là bỏ lỡ cơ hội tối ưu lớn.
> - **Cú lừa ở D:** Thử tay 20 mẫu trên Playground không phát hiện được lỗi hồi quy ở các ca biên tuân thủ.

---

## 6. Related Links
- Parent Domain: [[Domain-2 Models, Prompting & Context Engineering]]
- Next: [[Lesson 2.2 - System Prompts, Templates and Guardrails]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
