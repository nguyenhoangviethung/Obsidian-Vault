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

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó (Có bẫy sát đề thật)

### Practice Q1 — Peak Spikes, Caching Scope & Failover Trap
A global SaaS provider runs an interactive customer billing assistant with a strict **P95 latency SLA of 3.5 seconds**. On the 1st of every month, traffic spikes 8x causing frequent `HTTP 429` errors. Profiling shows **65%** of spike queries ask variations of 15 recurring generic billing-cycle FAQs, while **35%** are personalized account queries referencing an identical 9,000-token billing handbook and live account balances.

Which architectural change best resolves the spikes while respecting SLA and data-isolation constraints?
- **A.** Route month-end burst traffic through the Message Batch API with an asynchronous webhook push to the chat widget, while enabling Prompt Caching on the 9,000-token handbook to reduce token consumption.
- **B.** Deploy a global semantic response cache across all customer billing queries with a 24-hour TTL so repeated billing questions return instantly, and apply exponential backoff with jitter on cache misses.
- **C.** Cache only non-personalized static billing FAQs at the application layer, enable Prompt Caching on the static 9,000-token handbook for personalized queries, and apply exponential backoff with jitter plus a circuit breaker falling back to static help articles and human chat.
- **D.** Pre-warm a secondary open-weight LLM cluster inside your VPC to automatically absorb overflow requests whenever Anthropic returns `HTTP 429`, reusing the exact same system prompt for seamless failover.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Tách bạch rạch ròi 2 loại tải: cache ứng dụng **chỉ cho 65% FAQ tĩnh chung** (triệt tiêu phần lớn lượng gọi API mà không rò rỉ dữ liệu cá nhân), dùng **Prompt Caching** cho 35% câu hỏi cá nhân hóa có tài liệu 9,000 token tĩnh, kết hợp backoff+jitter và circuit breaker hạ cấp êm — thỏa mãn trọn vẹn SLA 3.5 giây!
> - **Cú lừa ở A:** Nhắc đến *Prompt Caching* đúng chỗ nhưng dùng **Message Batch API** cho chat tương tác trực tiếp $\rightarrow$ vỡ SLA 3.5 giây (Batch API chạy bất đồng bộ nhiều phút đến 24 giờ).
> - **Cú lừa ở B (Bẫy bảo mật cực hiểm):** Nghe *global semantic cache + backoff with jitter* rất "chuẩn bài", nhưng **cache chung toàn cục cho TẤT CẢ truy vấn (bao gồm cả 35% câu hỏi tài khoản cá nhân có số dư real-time)** với TTL 24h sẽ gây **rò rỉ số dư tài khoản giữa các khách hàng khác nhau** và trả dữ liệu cũ!
> - **Cú lừa ở D (Bẫy "Cloud HA"):** Nghe rất giống mô hình dự phòng đa vùng truyền thống, nhưng **đẩy prompt của Claude sang một open-weight LLM khác** gây lệch hành vi, hỏng cấu trúc và rủi ro tư vấn sai chính sách thanh toán.

### Practice Q2 — Streaming vs. Deterministic Compliance Gate
A clinical pharmacy app uses Claude to convert physician discharge notes into patient-friendly medication schedules. Regulatory compliance strictly forbids displaying **any unverified dosage or drug-interaction claim** to a patient, even transiently. Product managers also want to minimize user-perceived wait time.

Which response boundary design is architecturally defensible?
- **A.** Generate a structured JSON schedule server-side without streaming to the patient UI, run deterministic code verifying every drug name, dosage, and interaction flag against the EHR/pharmacy database while showing a progress indicator, and render only validated schedules (escalating mismatches to a pharmacist).
- **B.** Stream tokens directly to the patient UI using `temperature = 0` and Extended Thinking to maximize precision, while running an asynchronous post-validator that retracts and replaces the card within 500ms if a dosage discrepancy is detected.
- **C.** Stream the narrative explanation immediately to optimize TTFT while holding back only numeric dosage fields in placeholders until a parallel LLM-as-a-judge confirms the extracted numbers match the physician's note.
- **D.** Fine-tune a dedicated model on 50,000 pharmacist-approved discharge summaries so dosage formatting is internalized, enabling safe direct token streaming without server-side validation delay.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: A**
> - **Tại sao A đúng:** **Ràng buộc cứng về y tế/pháp lý** (*không bao giờ hiện liều lượng/tương tác thuốc chưa xác minh dù chỉ thoáng qua*) phủ quyết mong muốn mềm (giảm TTFT bằng streaming). Do đó phải **buffer trên server + đối chiếu tất định với DB nhà thuốc/EHR** rồi mới hiển thị (dùng thanh tiến trình UX để xử lý cảm nhận chờ).
> - **Cú lừa ở B (Rất dễ bị dụ!):** Cố ghép đủ từ khóa hay (*`temperature = 0` + Extended Thinking + hậu kiểm thu hồi sau 500ms*), nhưng bệnh nhân **đã kịp nhìn thấy con số sai trong 500ms đó** $\rightarrow$ vi phạm trực tiếp cụm *"even transiently"*!
> - **Cú lừa ở C (Cực kỳ tinh vi):** Nghe có vẻ thông minh (*giữ lại số liều, stream phần chữ*), nhưng vướng **2 lỗi**: (1) đề cấm cả *drug-interaction claim* trong phần chữ chưa xác minh, và (2) dùng **LLM-as-a-judge (xác suất)** thay vì đối chiếu tất định với EHR DB!
> - **Cú lừa ở D:** Fine-tuning trên 50,000 ca cũ không bao giờ loại bỏ 100% ảo giác số liệu cho đơn thuốc mới của bệnh nhân hôm nay.

---

## 6. Related Links
- Parent Domain: [[Domain-1 Solution design & architecture]]
- Previous: [[Lesson 1.1 - From Business Problem to Claude Solution]]
- Next: [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
