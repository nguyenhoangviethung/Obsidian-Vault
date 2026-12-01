---
type: note
topic: ccar-p
status: in-progress
up: "[[Domain-3 Integration]]"
created: 2026-12-01
tags:
  - type/note
  - topic/ccar-p
  - domain-3
  - lesson-3-3
---

# Lesson 3.3: Accuracy vs Latency Trade-Offs
*Cân bằng Đánh đổi giữa Độ chính xác và Độ trễ (Accuracy vs. Latency)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Decompose agent latency into **TTFT, TPOT/ITL, Tool/Retrieval I/O, and End-to-End (E2E) P95/P99 latency**. *(Giải phẫu độ trễ thành TTFT, TPOT, I/O công cụ/truy xuất và độ trễ đuôi P95/P99)*
> 2. Apply **"zero-accuracy-loss" latency wins first**: Parallel Tool Execution, Prompt Caching, Output Conciseness, and Streaming (for UX). *(Ưu tiên các tối ưu giảm trễ KHÔNG làm tụt độ chính xác trước)*
> 3. Quantify real **Accuracy ↔ Latency trade-offs**: Rerankers, Top-K depth, Extended Thinking / CoT, Model Routing vs. Cascading, and Multi-step Agent Loops. *(Định lượng đúng đánh đổi độ chính xác ↔ độ trễ của từng kỹ thuật)*
> 4. Design **asynchronous & tiered execution paths** when strict interactive SLAs conflict with deep verification needs. *(Thiết kế luồng bất đồng bộ / phân tầng khi SLA tương tác xung đột với nhu cầu kiểm chứng sâu)*

---

## 1. Anatomy of Agent Latency — Giải phẫu 4 Thành phần Độ trễ

Trong hệ thống agent thực tế, **model LLM thường chỉ chiếm một phần** của tổng độ trễ — rất nhiều trường hợp **chính chuỗi gọi tool nối tiếp và output token dài** mới là thủ phạm phá vỡ SLA!

| Latency Metric (Chỉ số) | Definition (Định nghĩa) | Main Bottleneck Drivers (Nguyên nhân chính gây chậm) | Optimization Levers (Đòn bẩy tối ưu) |
| :--- | :--- | :--- | :--- |
| **TTFT** *(Time to First Token)* | Thời gian từ khi gửi request đến khi nhận token đầu tiên | Prompt input quá dài (prefill), không có Prompt Caching, retrieval/reranker chạy trước khi gọi LLM, cold start | **Prompt Caching** (giảm mạnh thời gian prefill!), cắt ngữ cảnh thừa, tối ưu retrieval/embedding cache |
| **TPOT / ITL** *(Time Per Output Token)* | Thời gian sinh mỗi token đầu ra | Tầng model nặng (Opus vs. Haiku), bật Extended Thinking dài, output quá lan man | **Giới hạn độ dài & định dạng output súc tích**, bỏ CoT thừa ở tác vụ đơn giản, Model Routing |
| **Tool & Retrieval I/O** | Tổng thời gian gọi DB, Vector Search, MCP, API bên thứ 3 | Gọi **nối tiếp (sequential)** nhiều tool độc lập, agent lặp nhiều vòng (multi-turn round trips), thiếu timeout/circuit breaker | **Parallel Tool Execution (Fan-out)**, gộp batch API, prefetch dữ liệu tĩnh, đặt hard timeout & giới hạn số bước |
| **E2E P95 / P99 Latency** | Độ trễ hoàn tất toàn bộ yêu cầu ở phân vị 95%/99% | Các ca bị leo thang (Cascading), retry khi rate-limit/timeout, vòng lặp agent bất thường | **Routing 1 bước** thay vì Cascading, đặt step cap, fallback nhanh, theo dõi P95/P99 thay vì P50 |

> [!important] Streaming (SSE) — Nhận thức Đúng để Không Dính Bẫy
> - **Streaming** giảm mạnh **độ trễ cảm nhận (perceived latency / TTFT)** cho giao diện chat tương tác với người dùng.
> - **Streaming KHÔNG làm giảm tổng thời gian E2E!** Nếu hệ thống của bạn là **backend synchronous API** (phải chờ đủ JSON hợp lệ mới parse rồi trả downstream), hoặc phải chạy **output guardrail** kiểm tra toàn bộ văn bản trước khi hiển thị, Streaming **không giải quyết được vi phạm E2E SLA**.

---

## 2. The Latency Optimization Ladder — Thang Ưu tiên Tối ưu (Không Tụt Độ chính xác Trước!)

```mermaid
flowchart TD
    L0["Step 0: Profile Real Bottleneck First<br/>Measure TTFT · Retrieval · Tool I/O · Output Tokens (P95)"] --> L1["Tier 1: Zero-Accuracy-Loss Wins<br/>• Parallelize independent tool calls & retrievals<br/>• Enable Prompt Caching on static prefix<br/>• Tighten concise output schema (fewer output tokens)<br/>• Add Streaming (if interactive UI)"]
    L1 --> Q1{"Meets P95 SLA?"}
    Q1 -->|"Yes"| DONE["Ship & Monitor P95 + Accuracy Eval"]
    Q1 -->|"No"| L2["Tier 2: Architecture & Routing Trade-Offs<br/>• Single-step Model Routing (Haiku/Sonnet/Opus)<br/>• Reduce unnecessary agent hops (deterministic workflow)<br/>• Fast lightweight reranker / tuned top-k"]
    L2 --> Q2{"Meets P95 SLA?"}
    Q2 -->|"Yes"| EV["Verify Accuracy Floor on Golden Dataset"]
    Q2 -->|"No"| L3["Tier 3: UX / Async Decoupling<br/>• Split fast sync response + async deep audit/enrichment<br/>• Precompute / Message Batch API for offline prep"]
    L3 --> EV
```

### Ma trận Đánh đổi Độ chính xác vs. Độ trễ (Key Trade-Off Matrix)

| Technique (Kỹ thuật) | Accuracy Impact (Tác động Độ chính xác) | Latency Impact (Tác động Độ trễ) | When to Use (Khi nào dùng) |
| :--- | :--- | :--- | :--- |
| **Parallel Tool Execution** | Không đổi (0% loss) | Giảm mạnh (`sum(T)` → `max(T)`) | Luôn dùng khi các tool/retrieval độc lập nhau |
| **Prompt Caching** | Không đổi (0% loss) | Giảm mạnh **TTFT** + giảm tới ~90% chi phí input cache | Tiền tố tĩnh ≥ ngưỡng tối thiểu, lặp lại nhiều lần |
| **Cross-Encoder Reranker** | Tăng mạnh Precision@K / Faithfulness | Tăng +100–400ms | RAG có độ nhiễu cao; ngân sách SLA cho phép (~2–5s) |
| **Extended Thinking / Verbose CoT** | Tăng mạnh ở bài toán suy luận phức tạp | Tăng mạnh (nhiều thinking/output tokens) | Tác vụ rủi ro cao / bất đồng bộ; tránh ở chat real-time `< 2s` |
| **Model Routing (1-step)** | Giữ vững nếu router chuẩn + đã eval | Giảm mạnh trên nhóm ca dễ (Haiku) | Tải pha trộn dễ/khó kèm P95 SLA chặt |
| **Model Cascading (Haiku → Sonnet)** | Cao ở ca khó | **Tệ ở P95/P99** (cộng dồn 2 lần gọi!) | Chỉ dùng khi SLA lỏng hoặc tỷ lệ escalate cực nhỏ (`< 3%`) |
| **Deterministic Workflow vs. Open Agent Loop** | Ổn định, ít sai lệch hơn cho quy trình rõ ràng | Giảm hẳn số vòng gọi LLM (1–2 calls thay vì 5–8) | Quy trình cố định (fetch → validate → synthesize) |

---

## 3. Exam Keywords & Traps — Bẫy đề thi Bài 3.3

| Trap (Bẫy trong đề)                                                                                       | Why It Fails (Tại sao sai)                                                                                                 | Correct Mindset (Tư duy đúng)                                                                                                                            |
| :-------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **"Enable Streaming to meet a strict 2.5s E2E SLA for a downstream JSON API"**                            | Downstream JSON API phải chờ token cuối cùng mới parse được → tổng E2E không đổi!                                          | Dùng **Parallel execution + Prompt Caching + concise output / faster tier**, không trông chờ Streaming cho E2E                                           |
| **"Replace Sonnet with Haiku globally to cut latency by 50%"** *(khi đề khóa accuracy hoặc chưa profile)* | Có thể 70% độ trễ đến từ **4 lần gọi tool nối tiếp** chứ không phải do Sonnet! Hạ model vừa vỡ accuracy vừa không hết chậm | **Profile từng thành phần độ trễ trước**; tối ưu I/O nối tiếp & Prompt Caching trước khi đụng vào tầng model                                             |
| **"Add an LLM-as-a-Judge verification call synchronously in front of every real-time user reply"**        | Nhân đôi số lượt gọi LLM → tăng mạnh E2E latency và phá vỡ SLA real-time                                                   | Dùng **guardrail code siêu nhanh (ms)** ở đường sync; đẩy **LLM-as-a-Judge** chạy bất đồng bộ (offline/async sampling) trừ ca rủi ro cực cao có SLA lỏng |
| **"Optimize based on average (P50) latency"**                                                             | P50 đẹp (1.5s) nhưng 5% người dùng bị kẹt vòng lặp tool mất 18s → trải nghiệm sụp đổ & vi phạm P95 SLA                     | Luôn thiết kế, kiểm thử và cảnh báo theo **P95 / P99 latency**                                                                                           |

---

## 4. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing a Slow Multi-Tool Checkout Support Workflow Without Losing Accuracy
An e-commerce support assistant has a strict **P95 E2E latency SLA of 3.0 seconds** for returning a structured JSON payload to the checkout service. Currently, P95 latency is **6.8 seconds**. Trace profiling reveals:
- Prompt prefix (7,500 static policy tokens): uncached (`1.4s` TTFT).
- The agent runs an open-ended ReAct loop making **4 sequential independent MCP calls** (`get_order`, `get_shipment`, `get_customer_tier`, `get_promo_rules`), averaging `0.6s` each plus `0.5s` LLM reasoning between each call (`4.4s` total).
- Final structured JSON generation on Claude Sonnet (`1.0s`).
Stakeholders mandate **zero degradation in policy accuracy**.

Which architectural redesign best meets the 3.0-second P95 E2E SLA while preserving accuracy?
- **A.** Enable SSE streaming on Claude Sonnet responses and migrate all four MCP servers onto binary gRPC connections to deliver earlier tokens and trim transport serialization overhead.
- **B.** Switch every ReAct iteration from Claude Sonnet to Claude Haiku and condense the 7,500-token static policy prompt into a 1,500-token summary to speed up TTFT and intermediate steps.
- **C.** Fetch all four MCP sources in parallel via a deterministic orchestrator, cache the 7,500-token static policy prefix, and run Claude Sonnet once to build the final JSON.
- **D.** Adopt Model Cascading where Claude Haiku runs the four-step ReAct loop and drafts the JSON payload, escalating to Claude Sonnet only when schema validation or confidence checks fail.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Nhìn thẳng vào dữ liệu profile: 4.4s/6.8s đến từ **vòng lặp ReAct nối tiếp** cho 4 nguồn dữ liệu **độc lập**, và 1.4s đến từ **prefix tĩnh không cache**! Khi đổi sang **deterministic parallel fan-out** (`0.6s` thay vì `4.4s`) + **Prompt Caching** (cắt mạnh `1.4s` TTFT) + giữ nguyên **Sonnet** 1 lượt gọi cuối (`1.0s`), tổng E2E rơi xuống quanh **~1.9–2.2s ≤ 3.0s** mà **0% suy giảm độ chính xác chính sách**!
> - **Cú lừa ở A:** Checkout service cần **structured JSON hoàn chỉnh** → **SSE Streaming KHÔNG giảm E2E latency!** Đổi sang gRPC chỉ tiết kiệm vài chục ms vận chuyển trong khi 4 vòng LLM nối tiếp vẫn ngốn >4s.
> - **Cú lừa ở B:** Vừa vi phạm ràng buộc **zero degradation in policy accuracy** (tự ý cắt gọn 7,500 token chính sách + hạ xuống Haiku), vừa giữ nguyên vòng lặp nối tiếp gây nghẽn cổ chai gốc!
> - **Cú lừa ở D:** Model Cascading khiến các ca khó bị cộng dồn độ trễ cả Haiku lẫn Sonnet (làm **P95** còn tệ hơn), đồng thời vẫn không triệt tiêu 4 bước tuần tự.

### Practice Q2 — Balancing Deep Verification with Strict Interactive Latency
A financial advisory portal gives advisors real-time answers to client portfolio questions with a **2.5-second TTFT** and **4.5-second P95 E2E** requirement. Product also wants a rigorous 12-point FINRA compliance audit on every generated draft using Claude Opus with Extended Thinking (which takes ~9 seconds per audit).

Which integration design satisfies both the real-time advisor experience and the compliance audit requirement?
- **A.** Stream a cached Claude Sonnet reply with inline deterministic guardrails as an export-locked draft, then run the Claude Opus Extended Thinking audit asynchronously.
- **B.** Execute Claude Sonnet answer generation and the Claude Opus Extended Thinking compliance audit in parallel on the incoming query so both models finish without serializing calls.
- **C.** Replace the Claude Opus audit with a lightweight zero-shot Claude Haiku compliance check executed synchronously after Sonnet to deliver certified client copy within 4.5 seconds.
- **D.** Stream the Claude Sonnet draft directly to the advisor while running the nine-second Claude Opus compliance check synchronously before closing the HTTP stream to ensure accuracy.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** Tách biệt chuẩn xác **đường đồng bộ nhanh (fast sync path)** và **đường kiểm định sâu bất đồng bộ (async deep verification)**: cố vấn nhận bản nháp dưới 4.5s (đã qua guardrail code cứng), bản nháp bị **khóa xuất ra cho khách hàng** cho đến khi tiến trình bất đồng bộ Claude Opus + Extended Thinking duyệt xong 12 tiêu chí FINRA. Vừa đạt SLA, vừa bảo đảm tuân thủ tuyệt đối!
> - **Cú lừa ở B (Bẫy song song hóa sai phụ thuộc):** Kiểm toán tuân thủ (compliance audit) cần **đọc chính bản nháp do Sonnet sinh ra** nên **phụ thuộc dữ liệu (data dependency)** — không thể chạy song song với bước sinh câu trả lời! Hơn nữa, riêng Opus Extended Thinking đã mất ~9s > 4.5s SLA.
> - **Cú lừa ở C:** Tự ý bỏ yêu cầu kiểm định sâu 12 điểm FINRA bằng Opus xuống Haiku zero-shot sẽ phá vỡ chất lượng tuân thủ pháp lý trong ngành tài chính quản lý chặt.
> - **Cú lừa ở D:** Giữ mở HTTP stream để chạy đồng bộ 9s Opus sẽ đẩy **E2E latency lên > 11–13s**, vi phạm thẳng thừng yêu cầu **4.5-second P95 E2E**!

---

## 5. Related Links
- Parent Domain: [[Domain-3 Integration]]
- Previous: [[Lesson 3.2 - Auth and Authorization Gaps]]
- Next: [[Lesson 3.4 - Observability for Agents at Scale]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
