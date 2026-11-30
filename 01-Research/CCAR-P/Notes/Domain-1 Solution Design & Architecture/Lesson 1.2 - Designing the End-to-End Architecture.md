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
  - lesson-1-2
---

# Lesson 1.2: Designing the End-to-End Architecture
*Thiết kế Kiến trúc Hệ thống Đầu-Cuối*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Design the **full production system around Claude**, not just the prompt. *(Thiết kế toàn bộ hệ thống production bao quanh Claude, không chỉ viết prompt)*
> 2. Choose the right **execution mode** (Synchronous / Streaming vs. Asynchronous Queue / Message Batch API). *(Chọn đúng chế độ thực thi)*
> 3. Engineer **resilience, caching, and graceful degradation** for API rate limits (`HTTP 429`) and outages (`HTTP 529`). *(Thiết kế độ chịu lỗi, caching và hạ cấp an toàn khi quá tải/sập API)*
> 4. Place **deterministic security, validation, and audit boundaries** before and after the LLM call. *(Đặt ranh giới bảo mật, kiểm tra dữ liệu và audit bằng code trước & sau lời gọi Claude)*

---

## 1. Core Mindset: The LLM Is Just One Component — LLM Chỉ Là Một Mảnh Ghép

**EN:** On CCAR-P, a prompt is **never** an architecture. A production Claude system wraps the model inside **4 deterministic layers**.
**VI:** Trong đề thi CCAR-P, một cái prompt **không bao giờ** là kiến trúc. Hệ thống production phải bọc Claude trong **4 lớp kiểm soát bằng code**:

```mermaid
flowchart LR
    U["User / Trigger"] --> PRE["1. Pre-Processing Layer<br/>Auth/RBAC · Input Validation<br/>PII Redaction · Cache Lookup"]
    PRE --> ORCH["2. Orchestration & Execution<br/>Sync/Stream OR Queue/Batch<br/>Rate-Limit Backoff · Routing"]
    ORCH --> LLM["3. Claude Inference<br/>Prompt Caching · Structured Output<br/>Context Budget · Tool Calls"]
    LLM --> POST["4. Post-Processing Layer<br/>Schema Validation · Fact/Math Check<br/>Safety Classifier · Audit Log"]
    POST --> OUT["Response / Action<br/>(or Human Fallback)"]
    ORCH -. "On 429/529 or Low Confidence" .-> FB["Graceful Degradation /<br/>Human Escalation"]
```

---

## 2. Key Architectural Decisions — Các Quyết định Kiến trúc Cốt lõi

### A. Execution Mode Selection — Chọn Chế độ Thực thi

| Execution Mode                                       | Best Used When (Khi nào dùng)                                                              | Trade-Offs (Đánh đổi)                                                                                | Exam Keywords (Từ khóa đề thi)                                                |
| :--------------------------------------------------- | :----------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- |
| **Synchronous (Non-Streaming)** *(Đồng bộ)*          | Gọi giữa các backend service cần trọn vẹn JSON rồi mới chạy bước tiếp                      | Đơn giản; phía gọi phải đợi sinh xong toàn bộ                                                        | *"API microservice"*, *"strict JSON downstream"*, *"fast classification"*     |
| **Synchronous + Streaming** *(Đồng bộ + Stream chữ)* | Chat/soạn thảo trực tiếp trên UI có SLA tốc độ chặt                                        | Giảm mạnh **TTFT** (*thời gian thấy chữ đầu*); khó chạy hậu kiểm toàn văn bản trước khi hiển thị     | *"Interactive UI"*, *"user waiting live"*, *"perceived latency / TTFT"*       |
| **Asynchronous Queue** *(Hàng đợi bất đồng bộ)*      | Lưu lượng tăng đột biến (*burst*), tác vụ dài, trả kết quả sau qua email/webhook           | Làm mượt đỉnh tải, né lỗi `HTTP 429`; thêm hạ tầng queue/state                                       | *"Traffic spikes"*, *"rate limit 429"*, *"background job"*, *"webhook"*       |
| **Message Batch API** *(Xử lý lô bất đồng bộ)*       | Tập dữ liệu offline khổng lồ (hàng chục nghìn file), nhạy cảm chi phí, không cần real-time | Chi phí thấp hơn nhiều & throughput cao (SLA tối đa 24h); **KHÔNG** dùng cho user đang chờ trực tiếp | *"50,000 documents"*, *"overnight"*, *"non-real-time"*, *"cost optimization"* |

> [!warning] Golden Rule for Batch API — Luật vàng cho Batch API
> **EN:** Always **refine and validate prompts/schemas on a small representative sample interactively first**, then submit the full workload to the **Batch API**.
> **VI:** Luôn **tinh chỉnh & kiểm thử prompt/JSON schema trên một tập mẫu nhỏ trước**, rồi mới đẩy toàn bộ 50,000 file vào **Batch API**. Không bao giờ gửi lô lớn khi chưa test mẫu!

---

### B. Resilience & Reliability Patterns — Thiết kế Độ bền & Chống Quá tải

1. **Handling Rate Limits (`HTTP 429`) & Overload (`HTTP 529`):**
   - Dùng **Async Queue** (hàng đợi) + **Exponential Backoff with Jitter** *(chờ tăng dần theo cấp số nhân `1s → 2s → 4s` kèm độ trễ ngẫu nhiên để tránh hiệu ứng **Thundering Herd** khi mọi client thử lại cùng một mili-giây)*.
   - **Cấm kỵ:** Retry dày đặc cố định (mỗi 50ms) hoặc tự ý chuyển sang một LLM mã nguồn mở chưa căn chỉnh lúc cao điểm.
2. **Multi-Layer Caching — Caching Đa tầng:**
   - **Application / Response Cache:** Lưu kết quả các câu FAQ tĩnh lặp lại $\rightarrow$ **không cần gọi Claude** luôn.
   - **Prompt Caching (Anthropic API):** Cache phần đầu prompt tĩnh lớn (chính sách, system prompt, tool schema) $\rightarrow$ giảm mạnh tiền input & TTFT mà **giữ nguyên 100% độ chính xác**.
3. **Circuit Breakers & Graceful Degradation — Ngắt mạch & Hạ cấp êm:**
   - Khi API lỗi kéo dài, kích hoạt **Circuit Breaker** *(tạm ngắt gọi API để app không bị treo)* và **Graceful Degradation** *(hạ cấp êm về FAQ cache, tìm kiếm từ khóa truyền thống hoặc chuyển sang nhân viên hỗ trợ)*.
4. **State & Observability — Quản lý Trạng thái & Giám sát:**
   - Lưu trạng thái workflow ở **Database/Queue bên ngoài**, không chỉ dựa vào lịch sử chat.
   - Ghi log đủ: `request_id`, phiên bản prompt/model, P50/P95 latency, số token, tỷ lệ cache hit, tỷ lệ lỗi 429 và tỷ lệ fallback.

---

### C. Hard Boundaries Around the Model — Ranh giới Cứng Trước & Sau Model
- **Pre-processing (Trước Claude):** Xác thực user, lọc tài liệu theo **RBAC** *trước* khi đưa vào context, validate input, xóa/token hóa **PII** nếu dữ liệu không được rời VPC.
- **Post-processing (Sau Claude):** Kiểm tra JSON schema bằng code, đối chiếu số liệu với DB gốc, chạy bộ lọc an toàn/compliance, ghi audit log bất biến.

---

## 3. Worked End-to-End Example — Ví dụ Thực chiến

> **Scenario (*Tình huống*):** Cổng bảo hiểm dùng Claude tóm tắt quyền lợi hợp đồng trực tiếp trên web. Mùa bão, traffic tăng 10 lần gây lỗi `HTTP 429`, chờ 12 giây, và thỉnh thoảng vỡ giao diện UI vì Claude trả JSON sai định dạng.

**End-to-End Fix (*Giải pháp đồng bộ 4 lớp*):**
1. **Caching 2 lớp:** Cache câu trả lời cho các câu hỏi bão lặp lại theo `(policy_id, common_question)` + bật **Prompt Caching** cho tài liệu hợp đồng chuẩn 8,000 token.
2. **Resilience:** Đưa tác vụ không khẩn vào async queue; với traffic trực tiếp dùng **exponential backoff + jitter** và **circuit breaker** hạ cấp về trang FAQ tĩnh + nút chat nhân viên khi API quá tải.
3. **Output Boundary:** Bắt buộc **Structured Output + validate JSON bằng code** (retry có giới hạn tối đa 1 lần nếu parse lỗi, sau đó trả giao diện dự phòng an toàn).
4. **Observability:** Theo dõi P95 latency, cache hit rate, tỷ lệ 429, tỷ lệ lỗi schema và tỷ lệ fallback.

---

## 4. Exam Keywords & Traps — Bẫy đề thi Bài 1.2

| Exam Trap (Bẫy)                                                     | Why It Fails (Tại sao sai)                                                 | Correct Architecture (Cách làm đúng)                                  |
| :------------------------------------------------------------------ | :------------------------------------------------------------------------- | :-------------------------------------------------------------------- |
| **Tight retry loop (every 50ms)** khi gặp `429`                     | Gây **Thundering Herd**, làm lỗi 429 nặng hơn                              | **Exponential backoff with jitter** + async queue + response cache    |
| **Batch API cho chatbot trực tiếp**                                 | Batch API chạy bất đồng bộ (nhiều phút/giờ), vỡ SLA real-time              | Dùng **Synchronous + Streaming** + Prompt Caching                     |
| **Đổi sang LLM local chưa kiểm duyệt lúc cao điểm**                 | Hành vi/chất lượng và an toàn không đồng nhất                              | Dùng **Queue, Caching và Graceful Degradation**                       |
| **Stream thẳng chữ lên màn hình dù có luật compliance nghiêm ngặt** | Nội dung sai/nguy hiểm đã hiện trước mắt user trước khi hậu kiểm chạy xong | **Buffer (chờ sinh xong) + hậu kiểm bằng code** rồi mới hiển thị      |
| **Kiểm tra phân quyền user trong System Prompt**                    | Phi tất định, dễ bị prompt injection rò rỉ dữ liệu người khác              | Lọc dữ liệu theo **RBAC ở lớp DB/Retrieval** trước khi lắp vào prompt |

---

## 5. Mini Practice Scenarios — Luyện tập nhanh

### Practice Q1 — Peak Traffic & Compliance
A banking support assistant answers customer policy questions in real time (P95 SLA < 4 seconds). On month-end billing days, traffic surges 6x, triggering frequent `HTTP 429` errors. Most questions ask the exact same 20 billing policy questions. What is the best architectural adjustment?
- **A.** Switch the live assistant to the Message Batch API on billing days to get higher rate limits.
- **B.** Add a response cache for frequent static billing FAQs, enable prompt caching on the policy manual prefix, and implement exponential backoff with jitter plus a graceful fallback to static help articles.
- **C.** Configure the frontend to retry failed API calls every 100ms until Claude responds.
- **D.** Increase the system prompt to ask Claude to answer more concisely so rate limits stop occurring.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** cuts redundant calls via response caching, lowers latency/cost via prompt caching, and handles residual 429s safely within the `< 4s` live SLA. **A** breaks real-time SLA; **C** causes Thundering Herd; **D** ignores request-rate spikes.
> - **VI:** **B** triệt tiêu phần lớn request trùng bằng response cache, giảm tải token bằng prompt caching và xử lý 429 an toàn bằng backoff+jitter + fallback, vẫn giữ SLA `< 4s`. **A** sai vì Batch API không real-time; **C** gây nghẽn thêm; **D** không giải quyết số lượng request/phút.

### Practice Q2 — Streaming vs. Compliance Guardrail
A healthcare portal displays AI-drafted medication instructions to patients. Legal compliance mandates that **no response containing unverified dosage numbers** may ever be shown to a patient, even for a fraction of a second. How should the response boundary be designed?
- **A.** Stream tokens directly to the patient's screen for lowest TTFT, and append a warning message at the end if a post-check finds an error.
- **B.** Generate the full structured response server-side, run a deterministic post-processing validator comparing every dosage number against the verified pharmacy DB record, and only render the response to the patient after validation passes (otherwise escalate to a pharmacist).
- **C.** Add *"Never output an incorrect dosage"* in bold at the top of the system prompt and stream directly.
- **D.** Lower temperature to `0` and stream directly to eliminate all numerical errors.

> [!success]- Answer & Rationale / Đáp án & Giải thích (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **EN:** **B** obeys the **hard compliance constraint** (zero unverified dosages ever shown) by buffering and running deterministic DB validation before rendering. **A** exposes the patient to wrong text first; **C & D** rely on probabilistic behavior (`temperature = 0` does NOT guarantee factual accuracy).
> - **VI:** **B** tôn trọng **ràng buộc cứng** (cấm hiện liều thuốc chưa xác minh dù 0.1 giây): phải sinh trọn vẹn trên server, đối chiếu bằng code với DB nhà thuốc rồi mới cho hiển thị (lỗi thì chuyển dược sĩ). **A** để bệnh nhân thấy số sai trước khi cảnh báo; **C & D** vẫn mang tính xác suất (`temperature = 0` không đảm bảo đúng sự thật).

---

## 6. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.1 - From Business Problem to Claude Solution]]
- Next: [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
