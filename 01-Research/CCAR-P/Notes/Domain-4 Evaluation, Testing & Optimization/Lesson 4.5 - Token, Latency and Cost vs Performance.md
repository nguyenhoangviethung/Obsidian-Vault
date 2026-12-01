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
  - lesson-4-5
---

# Lesson 4.5: Token, Latency and Cost vs Performance
*Tối ưu hóa Token, Độ trễ & Ma trận Chi phí vs. Hiệu năng*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Model **Claude token economics** accurately (Input vs. Output ~5× cost asymmetry, Prompt Cache reads up to ~90% savings, Message Batches 50% discount). *(Tính đúng kinh tế học token: output, cache, batch)*
> 2. Dissect **Latency Anatomy** across **TTFT, TPOT/ITL, Tool RTT, and E2E Latency**, focusing on **P95/P99 tail latency**. *(Giải phẫu đúng các thành phần độ trễ và độ trễ đuôi P95/P99)*
> 3. Apply a **risk-ordered optimization ladder**—exhausting **zero-accuracy-risk levers** before touching model quality. *(Áp dụng thang đòn bẩy tối ưu từ an toàn tuyệt đối đến có rủi ro kiểm soát)*
> 4. Avoid high-frequency exam traps around **Streaming, Batch API, Semantic Caching, and Agent Retry Loops**. *(Tránh các bẫy kinh điển về Streaming, Batch, Semantic Cache và vòng lặp agent)*

---

## 1. Token Economics & Latency Anatomy — Kinh tế Token & Giải phẫu Độ trễ

### A. Token Cost Levers (Kinh tế học Token)
- **Output Token Asymmetry:** Output tokens đắt gấp **~5×** Input tokens **VÀ** tốn thời gian sinh tuần tự lâu nhất! *(Lưu ý: Thinking tokens trong Extended Thinking cũng tính giá như output tokens).*
- **Prompt Caching:** Giảm chi phí đọc phần tiền tố tĩnh lặp lại lên tới **~90%** và rút ngắn mạnh thời gian prefill (**TTFT**). Điều kiện tiên quyết: **xếp 100% nội dung tĩnh lên trước nội dung động** (System Prompt + Tool Definitions + Few-Shot/Policy Docs → sau đó mới tới User Query/Timestamp).
- **Message Batches API:** Giảm **50%** chi phí token cho các tác vụ **bất đồng bộ (asynchronous)** chấp nhận độ trễ xử lý trong vòng ≤ 24 giờ (VD: tóm tắt báo cáo ban đêm, gán nhãn kho tài liệu lớn, chạy offline LLM-as-a-Judge). **KHÔNG dùng cho chat live!**

### B. Latency Anatomy (Giải phẫu Độ trễ)
$$\text{E2E Latency} = \text{Network/Queue} + \text{TTFT (Prefill)} + (\text{Output Tokens} \times \text{TPOT}) + \sum \text{Tool RTT}$$

| Metric (Chỉ số) | What Drives It (Yếu tố quyết định) | How to Optimize (Cách tối ưu trực tiếp) |
| :--- | :--- | :--- |
| **TTFT** *(Time to First Token)* | Độ dài input prompt (prefill), trạng thái cache, tải hệ thống | **Prompt Caching** (bỏ qua tính lại prefill tĩnh), cắt rác context/tool dump, chọn model nhẹ hơn (Haiku/Sonnet) |
| **TPOT / ITL** *(Time Per Output Token)* | Kích thước model (Opus chậm nhất, Haiku nhanh nhất) & tải sinh tuần tự | Giảm độ dài output (ép schema gọn, bỏ câu rào đón dài dòng), dùng **Model Routing**, giới hạn `budget_tokens` của Extended Thinking |
| **Tool / Retrieval RTT** | Số lượt gọi DB/API tuần tự và độ trễ mạng của từng tool | **Parallel Tool Calling** (gọi song song các tool độc lập), chạy Retrieval & Guardrail pre-checks song song, cache kết quả API đọc |
| **Perceived Latency** *(Cảm nhận người dùng)* | Người dùng phải nhìn màn hình trắng bao lâu mới thấy chữ đầu tiên | **SSE Streaming** (chữ hiện ngay sau TTFT) — **lưu ý: Streaming KHÔNG làm giảm tổng thời gian E2E!** |
| **P95 / P99 Tail Latency** | Các ca ngoại lệ: vòng lặp retry ẩn, agent chạy nhiều bước, ca cascading/escalation | Đặt `max_steps`, thay Cascading bằng **1-step Routing**, dùng timeout + fallback gọn |

---

## 2. Risk-Ordered Optimization Playbook — Thang Đòn bẩy Tối ưu theo Mức Rủi ro

Khi đề bài đưa ra ràng buộc *"Cut cost by 40% or drop P95 latency under 3s WITHOUT hurting accuracy"*, hãy đi theo đúng thứ tự ưu tiên sau:

```mermaid
flowchart TD
    PROF["Step 1: Profile First (Pareto Breakdown)<br/>Measure Token Share (System · Tools · RAG · Output · Retries)<br/>& Latency Share (TTFT · Output Gen · Sequential Tool RTT)"] --> ZERO["Step 2: Zero-Accuracy-Risk Levers (DO FIRST)<br/>• Prompt Caching (Static Prefix → -90% Input Cost & Lower TTFT)<br/>• Parallel Tool Execution (Eliminate Sequential RTT)<br/>• Output Conciseness & Max Tokens (Cut 5× Output Tokens)<br/>• Message Batches API (50% Off Async/Offline Jobs)<br/>• SSE Streaming (Interactive UI Perceived Latency Only)"]
    ZERO --> CHECK1{"Meets Cost & Latency<br/>SLA Targets?"}
    CHECK1 -->|"Yes"| DONE["Validate on Golden Set & Deploy"]
    CHECK1 -->|"No"| CTRL["Step 3: Controlled-Risk Levers (MUST EVALUATE)<br/>• Context Pruning / Reranking / History Compaction<br/>• Model Tier Routing (Haiku Easy · Sonnet Std · Opus Hard)<br/>• Tune Extended Thinking budget_tokens<br/>• Scoped Exact/Semantic Cache (Tenant + RBAC + TTL Safe)"]
    CTRL --> EVAL["Run Full Golden Dataset + Held-Out Eval<br/>(Verify Accuracy Floor Intact)"]
    EVAL --> DONE
```

| Optimization Lever | Primary Benefit (Lợi ích chính) | Quality Risk (Rủi ro chất lượng) | Critical Caveat (Cảnh báo bẫy thi) |
| :--- | :--- | :---: | :--- |
| **Prompt Caching** | Giảm mạnh chi phí input tĩnh & TTFT | **Zero** | Phải đạt ngưỡng token tối thiểu & tuyệt đối không đặt biến động trước cache breakpoint |
| **Parallel Tool Execution** | Giảm mạnh tổng E2E Latency | **Zero** | Chỉ chạy song song các tool **độc lập nhau** (tool B không cần kết quả từ tool A) |
| **Output Conciseness / Structured JSON** | Giảm mạnh chi phí (5×) & thời gian sinh output | **Rất thấp** | Không cắt mất trường lý luận (CoT) ở các tác vụ suy luận phức tạp đã chứng minh cần CoT |
| **Message Batches API** | Giảm 50% chi phí token | **Zero** | Chỉ dùng cho workload **bất đồng bộ** (≤ 24h), không dùng cho tương tác thời gian thực |
| **SSE Streaming** | Giảm mạnh độ trễ *cảm nhận* trên UI | **Zero** | **KHÔNG** rút ngắn tổng thời gian E2E cho backend microservice đồng bộ cần full JSON mới chạy tiếp |
| **Model Routing (Haiku/Sonnet/Opus)** | Giảm cả chi phí lẫn latency trung bình/P95 | **Thấp (nếu đo eval)** | Phải chứng minh bộ phân loại định tuyến chính xác và không hạ tầng các ca khó |
| **Semantic / Exact Response Cache** | Chi phí ≈ 0 & latency ~ms cho câu hỏi lặp | **Trung bình – Cao** | **Bẫy bảo mật:** Không bao giờ chia sẻ cache giữa các user/tenant có quyền RBAC khác nhau hoặc dữ liệu biến động theo thời gian! |

---

## 3. Profiling Hidden Cost & Latency Killers — Bắt "Kẻ Đốt Tiền Ẩn"

Trước khi cắt gọt model, luôn kiểm tra 4 thủ phạm thường chiếm 50–70% hóa đơn token trong production:
1. **Multi-Turn Conversation History Bloat:** Ở lượt hội thoại thứ 15, toàn bộ lịch sử 14 lượt trước (kèm cả các chunk RAG cũ và tool JSON khổng lồ) được gửi lại ở mọi request → chi phí tăng theo **cấp số cộng bậc hai $O(n^2)$** nếu không dùng Prompt Caching + Compaction!
2. **Unpruned Tool Outputs:** Một lệnh gọi API trả về 12,000 token JSON thô (chứa 95% trường metadata thừa) nhồi thẳng vào context và bị lặp lại ở các bước agent tiếp theo.
3. **Silent Retry Loops:** Lỗi validation hoặc API timeout không có giới hạn bước làm 1 ticket gọi Claude 8–15 lần ngầm.
4. **Over-Verbose Output & Unneeded Thinking:** Prompt cho phép Claude giải thích dài 600 token cho một câu hỏi phân loại chỉ cần 15 token JSON, hoặc bật Extended Thinking mặc định cho cả FAQ đơn giản.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 4.5

| Trap (Bẫy trong đề) | Why It Fails (Tại sao sai) | Correct Mindset (Tư duy đúng) |
| :--- | :--- | :--- |
| **"Enable Streaming so our synchronous backend API stops timing out at 6 seconds"** | Backend API vẫn phải chờ nhận đủ token cuối cùng để parse JSON hoàn chỉnh → tổng E2E không đổi! | Rút ngắn **E2E thật** bằng Parallel Tool Calls, Prompt Caching, Output ngắn gọn, hoặc Routing sang model nhanh hơn |
| **"Cache semantic answers globally across all enterprise employees to cut LLM spend by 60%"** | Nhân viên thường có thể nhận nhầm câu trả lời được cache từ tài liệu mật của HR/Giám đốc (**RBAC leak**)! | Chỉ áp dụng Semantic Cache cho **nội dung công khai/bất biến** hoặc **phân vùng khóa cache theo `tenant_id` + tập quyền RBAC + TTL** |
| **"Switch all traffic from Sonnet to Haiku to cut costs by 50% when accuracy is locked"** | Vi phạm ràng buộc khóa cứng độ chính xác trên các ca phức tạp | Profile trước → dùng **Prompt Caching + Batch API (cho phần async) + Output Conciseness**, chỉ route phần dễ sang Haiku sau khi eval chứng minh |
| **"Monitor average latency = 1.4s and declare the 3.0s SLA met"** | Trung bình che giấu đuôi phân phối (**P95/P99** có thể đang là 6.5s!) | Luôn đo và tối ưu theo **P95 / P99 Latency** |

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing a Synchronous Backend P95 Latency SLA Violation
A checkout fraud-review microservice calls Claude Sonnet synchronously to evaluate flagged orders and return a strict JSON risk verdict before releasing payment. The downstream payment gateway enforces a hard **4.0-second P95 end-to-end timeout**, but current P95 latency is **6.8 seconds**. Profiling traces reveals the breakdown:
- Static fraud-policy system prompt + 10 few-shot examples: **7,500 input tokens** (uncached; TTFT = 1.9s)
- **3 independent enrichment tools** (`get_device_reputation`, `get_shipping_history`, `get_bin_risk`) invoked sequentially across 3 model round-trips (**3.2s total**)
- Verbose prose explanation + JSON verdict: **450 output tokens** (**1.7s**)

Which architectural redesign best brings P95 end-to-end latency reliably under 4.0 seconds **without sacrificing fraud-detection accuracy**?
- **A.** Enable Server-Sent Events (SSE) Streaming on the Claude API response and keep the existing sequential tool workflow so the payment gateway receives the first tokens in under 2 seconds and avoids timing out.
- **B.** Move the fraud-review calls to the Message Batches API with high-priority queueing and downgrade the model to Claude Haiku while removing the 10 few-shot examples to slash prefill time.
- **C.** Enable Prompt Caching on the 7,500-token static policy/few-shot prefix, prefetch or execute the 3 independent enrichment tools in parallel (collapsing 3 sequential round-trips into 1), and tighten the output schema to concise structured JSON reason codes instead of 450-token prose—validating accuracy on the Golden Dataset.
- **D.** Implement Model Cascading starting with Claude Haiku for every order and escalating ambiguous orders to Claude Sonnet and then Claude Opus, ensuring the median order completes in under 1.5 seconds.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Tấn công trực diện từng nút thắt đã đo được trong trace bằng 3 đòn bẩy **không đánh đổi chất lượng**: (1) **Prompt Caching** trên tiền tố tĩnh 7,500 token để cắt mạnh TTFT (1.9s → còn vài trăm ms); (2) **gọi song song / prefetch 3 tool độc lập** (cắt 3 lượt khứ hồi tuần tự 3.2s xuống còn 1 lượt ~0.8–1.0s); (3) **rút gọn output** từ 450 token văn xuôi xuống mã lý do JSON gọn (cắt 1.7s → ~0.4s), kéo tổng P95 E2E xuống sâu dưới 4.0s mà vẫn giữ nguyên Claude Sonnet + 10 few-shot!
> - **Cú lừa ở A (Bẫy kinh điển về Streaming):** Cổng thanh toán là **synchronous backend microservice** cần nhận trọn vẹn JSON quyết định mới giải ngân được — bật SSE Streaming **KHÔNG hề rút ngắn tổng thời gian E2E 6.8 giây**, nên timeout 4.0s vẫn nổ bình thường!
> - **Cú lừa ở B:** Message Batches API chạy bất đồng bộ (hàng phút đến ≤ 24h) hoàn toàn sai cho luồng thanh toán live; xóa 10 few-shot + hạ thẳng Haiku còn phá vỡ yêu cầu không giảm độ chính xác.
> - **Cú lừa ở D:** Model Cascading làm **tệ thêm P95 tail latency** (các ca leo thang chịu tổng độ trễ cộng dồn Haiku + Sonnet + Opus!) dù có thể kéo P50 xuống.

### Practice Q2 — Slashing Inference Spend by 45% Under a Zero-Regression Mandate
A legal-tech platform spends $140,000/month on Claude Sonnet across two workloads that share a **9,000-token static statutory playbook** in the system prompt:
- **Workload 1 (40% of spend):** Interactive contract Q&A for attorneys during business hours (strict accuracy & 3s SLA).
- **Workload 2 (60% of spend):** Nightly batch indexing and clause-risk classification of 80,000 archived contracts that must finish before 7:00 AM the next morning.

Leadership mandates cutting monthly Claude spend by **at least 45%** with **zero accuracy regression** on either workload. Which optimization plan best achieves this?
- **A.** Downgrade both Workload 1 and Workload 2 globally from Claude Sonnet to Claude Haiku, and shorten the 9,000-token statutory playbook to a 1,500-token summary to save 70% immediately.
- **B.** Reorder the system prompt so the 9,000-token static statutory playbook sits first with Prompt Caching enabled across both workloads, migrate Workload 2 (nightly archival processing) to the Message Batches API for a 50% token discount, prune verbose non-essential output fields, and verify zero regression on the Golden Dataset.
- **C.** Deploy a global cross-tenant Semantic Cache in front of Workload 1 and Workload 2 so semantically similar contract clauses reuse cached risk classifications from other law firms without calling Claude.
- **D.** Keep both workloads on synchronous Claude Sonnet with full uncached prompts, and reduce monthly spend by capping `max_tokens = 80` on every response to cut output token volume by 60%.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Kết hợp hoàn hảo các đòn bẩy **zero-accuracy-risk** khớp từng đặc thù tải: (1) **Prompt Caching** trên tiền tố tĩnh 9,000 token (tiết kiệm tới ~90% chi phí đọc input tĩnh cho cả 2 workload mà không mất một chữ quy định nào!); (2) đưa **Workload 2 (chạy đêm, 60% ngân sách)** sang **Message Batches API** để giảm thêm **50%**; (3) tối giản output thừa và xác thực trên Golden Dataset — vượt xa mục tiêu giảm 45% mà giữ nguyên 100% độ chính xác Sonnet!
> - **Cú lừa ở A:** Hạ toàn bộ xuống Haiku và cắt 83% nội dung cẩm nang luật sẽ phá nát ràng buộc **zero accuracy regression** trên các điều khoản pháp lý tinh vi.
> - **Cú lừa ở C (Bẫy bảo mật Multi-Tenant):** Chia sẻ Semantic Cache **xuyên suốt các công ty luật khác nhau (cross-tenant)** gây rò rỉ dữ liệu khách hàng nghiêm trọng và trả sai rủi ro cho các điều khoản khác biệt tinh tế về mặt pháp lý!
> - **Cú lừa ở D:** Ép cứng `max_tokens = 80` trên mọi phản hồi sẽ **cắt cụt (truncate)** JSON hoặc làm mất phần phân tích pháp lý quan trọng của Workload 1 → tụt chất lượng nghiêm trọng và không tận dụng được 2 đòn bẩy lớn nhất (Caching + Batch API).

---

## 6. Related Links
- Parent Domain: [[Domain-4 Evaluation, Testing & Optimization]]
- Previous: [[Lesson 4.4 - Diagnosing Claude System Failures]]
- Next: [[Lesson 4.6 - Monitoring with Logs and Observability]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
