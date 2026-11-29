---
type: concept
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-11-26
tags:
  - type/concept
  - topic/ccar-p
  - glossary
  - terminology
---

# CCAR-P Glossary — Core Enterprise & AI Architecture Terms
*Từ điển Thuật ngữ Kiến trúc Doanh nghiệp & AI (Song ngữ Anh – Việt)*

> [!tip] How to Use This Glossary — Cách dùng
> Ghi nhớ **từ khóa tiếng Anh** để nhận diện nhanh trong đề thi CCAR-P, và đọc phần **tiếng Việt** để hiểu bản chất + tín hiệu chọn đáp án.

---

## Domain 1 — Lesson 1.1 Foundations *(Nền tảng Thiết kế Giải pháp)*

### SLA (Service-Level Agreement) & SLO (Service-Level Objective)
- **EN:** Formal contractual promise of system performance/availability (e.g., *99.9% uptime*, *P95 latency < 2s*). **SLO** is the internal engineering target used to stay safely inside the SLA.
- **VI:** **SLA** là cam kết chính thức (thường gắn hợp đồng/phạt) về tốc độ hoặc độ ổn định; **SLO** là mục tiêu kỹ thuật nội bộ chặt hơn để không vi phạm SLA.
- **Tín hiệu thi:** Gần như luôn là **Hard Constraint** — nếu SLA `< 2s`, loại ngay các chuỗi dài hoặc multi-agent chậm.

### Fixed SOP (Standard Operating Procedure)
- **EN:** A standardized step-by-step checklist whose exact sequence is fixed and repeatable every time.
- **VI:** **Quy trình vận hành chuẩn cố định** — các bước đã biết rõ thứ tự từ trước (VD: Bước 1 check đơn $\rightarrow$ Bước 2 check hạn $\rightarrow$ Bước 3 tính tiền $\rightarrow$ Bước 4 gửi mail).
- **Tín hiệu thi:** Thấy *Fixed SOP* $\rightarrow$ chọn **Workflow (Code điều phối)**, **KHÔNG** chọn Autonomous Agent.

### Baseline ("Now")
- **EN:** Quantitative measurement of current performance *before* introducing Claude (e.g., *14 min/ticket, 8% error rate*).
- **VI:** **Mốc đo hiện tại** trước khi có AI. Không có Baseline thì không chứng minh được giải pháp có cải thiện thật hay không.

### Hard Constraints vs. Soft Preferences
- **EN:** **Hard Constraints** are non-negotiable rules (compliance, data residency, SLA, 0% math error) that immediately disqualify violating options. **Soft Preferences** are optimizable goals (lower cost, cleaner UX) balanced *after* hard constraints pass.
- **VI:** **Ràng buộc cứng** (vi phạm là loại ngay) vs. **Mong muốn mềm** (tối ưu sau). **Luật vàng:** *Ràng buộc cứng luôn phủ quyết yếu tố mềm.*

### Scope (In-Scope vs. Out-of-Scope)
- **EN:** Explicit boundaries of what the system **handles** vs. what it **escalates or rejects**.
- **VI:** **Phạm vi xử lý** — nêu rõ hệ thống *làm gì* và *KHÔNG làm gì* (phải đẩy cho người, VD: gian lận/tranh chấp thẻ) để tránh AI xử lý bừa các ca biên.

### Deterministic vs. Probabilistic
- **EN:** **Deterministic** systems always give the exact same output for the same input (Python code, SQL, regex, RBAC, math). **Probabilistic** systems generate outputs statistically and can occasionally err (LLMs like Claude).
- **VI:** **Tất định (Code/DB — đúng 100%)** vs. **Xác suất (LLM — có thể sai/ảo giác)**. **Luật vàng:** Không dùng Prompt/LLM để đảm bảo yêu cầu tất định (toán, bảo mật, phân quyền).

### Falsifiable Success Criteria & SMART Metrics
- **EN:** **Falsifiable** = can objectively be proven *failed* by a real test. **SMART** = **S**pecific, **M**easurable, **A**chievable, **R**elevant, **T**ime-bound.
- **VI:** Tiêu chí **có thể chứng minh là Đạt hay Trượt** (VD: *giảm từ 14 phút xuống $\le$ 5 phút*), đối lập với câu mơ hồ kiểu *"cải thiện chất lượng CSKH"*.

### HITL (Human-in-the-Loop)
- **EN:** Mandatory human review/approval checkpoint before an external side-effecting action executes.
- **VI:** **Con người trong vòng lặp kiểm duyệt** — bắt buộc cho các hành động rủi ro cao, không đảo ngược được (chuyển tiền lớn, pháp lý, y tế).

### Guardrails
- **EN:** Deterministic protective checks placed **around** the LLM (pre-processing & post-processing) to block unsafe, non-compliant, or malformed behavior.
- **VI:** **Hàng rào bảo vệ bằng code nằm ngoài model** (che PII, check RBAC trước khi gửi; validate JSON, đối chiếu số liệu DB sau khi nhận).

### PII (Personally Identifiable Information)
- **EN:** Data identifying a specific individual (name, SSN/ID, email, phone, bank/medical records).
- **VI:** **Thông tin định danh cá nhân** — phải lọc bỏ/mã hóa/token hóa bằng code trước khi gửi ra ngoài VPC nếu compliance yêu cầu.

### RBAC (Role-Based Access Control) & Least Privilege
- **EN:** **RBAC** restricts access based on user role. **Least Privilege** grants only the bare minimum permissions required (e.g., read-only credentials).
- **VI:** **Phân quyền theo vai trò** & **Nguyên tắc đặc quyền tối thiểu** — bắt buộc thực thi ở tầng API/DB/middleware, không bao giờ chỉ dặn Claude trong prompt.

### Latency, TTFT, and P95 Latency
- **EN:** **Latency** = total response time; **TTFT** (Time-to-First-Token) = time until first text appears (cut by streaming); **P95** = time under which 95% of requests complete.
- **VI:** **Độ trễ tổng**, **Thời gian ra chữ đầu tiên (TTFT)**, và **Độ trễ phân vị 95 (P95)** (phản ánh các ca chậm đuôi tốt hơn số trung bình).

### Data Residency & VPC (Virtual Private Cloud)
- **EN:** **Data Residency** = legal rule that data stays in a specific geographic region. **VPC** = isolated private cloud network (e.g., running Claude via Bedrock/Vertex inside private network boundaries).
- **VI:** **Lưu trú dữ liệu theo vùng địa lý** & **Mạng đám mây riêng ảo (VPC)**.

---

## Domain 1 — Lessons 1.2 to 1.6 Architecture & Business Value *(Kiến trúc & Giá trị Kinh doanh)*

### Exponential Backoff with Jitter & Thundering Herd
- **EN:** Waiting progressively longer (`1s → 2s → 4s`) plus a small random delay (**Jitter**) on `HTTP 429/529` retries so clients don't all hit the API simultaneously (**Thundering Herd**).
- **VI:** **Lùi thời gian thử lại theo cấp số nhân + độ trễ ngẫu nhiên** để tránh hàng nghìn máy cùng retry 1 lúc gây nghẽn nặng hơn (*Thundering Herd*).

### Circuit Breaker & Graceful Degradation
- **EN:** **Circuit Breaker** temporarily stops calling a failing API after repeated errors. **Graceful Degradation** falls back cleanly (cached FAQs, normal search, human queue).
- **VI:** **Bộ ngắt mạch** (tạm dừng gọi API đang lỗi để app không treo) & **Hạ cấp êm** (chuyển về phương án dự phòng an toàn thay vì báo lỗi trắng màn hình).

### Message Batch API vs. Synchronous Streaming
- **EN:** **Streaming** cuts TTFT for live users. **Message Batch API** processes massive offline jobs asynchronously at lower cost and higher throughput (always validate on a small sample first).
- **VI:** **Streaming** cho người dùng trực tiếp vs. **Batch API** cho hàng chục nghìn tài liệu offline để tiết kiệm chi phí (luôn test mẫu nhỏ trước khi chạy lô lớn).

### Composable Workflow Patterns (Anthropic Core 5)
- **Prompt Chaining** *(Chuỗi nối tiếp)*: Các bước tuần tự cố định có cổng code kiểm tra ở giữa.
- **Routing** *(Định tuyến)*: Phân loại đầu vào để đưa sang luồng/cỡ model phù hợp.
- **Parallelization** *(Song song hóa)*: *Sectioning* (chia việc độc lập chạy cùng lúc để giảm độ trễ) hoặc *Voting* (chạy nhiều lần để tăng độ tin cậy).
- **Orchestrator–Workers** *(Điều phối – Thực thi)*: 1 LLM trung tâm chia việc linh hoạt cho các worker rồi tổng hợp.
- **Evaluator–Optimizer** *(Đánh giá – Tối ưu)*: LLM sinh + LLM chấm theo rubric trong vòng lặp có giới hạn.

### Bounded Execution
- **EN:** Hard programmatic caps on an Autonomous Agent: `max_iterations`, timeout, token/cost budget, least-privilege tool allow-list, and HITL escalation.
- **VI:** **Thực thi có giới hạn** — bắt buộc cho mọi Autonomous Agent để chống lặp vô hạn và cháy ngân sách token.

### Context Bloat vs. Context Drift
- **EN:** **Context Bloat** = flooding one context window with noisy tool logs or 30+ tool schemas. **Context Drift ("Telephone Game")** = losing key constraints when summarizing across multiple agents.
- **VI:** **Phình/nhiễu ngữ cảnh** (1 agent ôm quá nhiều log/tool) vs. **Trôi ngữ cảnh / Tam sao thất bản** (rớt ràng buộc khi chuyền tay qua nhiều agent).

### Fan-Out / Fan-In
- **EN:** Dispatching independent subtasks to parallel workers (*Fan-Out*) and merging structured outputs (*Fan-In*). Keep parallel workers **read-only**.
- **VI:** **Phát tán song song – Gom tổng hợp** (giữ worker ở chế độ **chỉ đọc** để tránh ghi đè dữ liệu).

### Input/Output Contract & Failure Domain Isolation
- **EN:** Strict validated JSON schema between stages (**Contract**) so each stage can be tested independently and logs immediately reveal *which* stage failed (**Failure Domain Isolation**).
- **VI:** **Hợp đồng đầu vào/đầu ra (JSON)** & **Cô lập miền lỗi** (biết chính xác bước nào hỏng khi chất lượng tụt).

### TCO (Total Cost of Ownership)
- **EN:** Full lifecycle cost: **API tokens + infrastructure + data/RAG engineering + eval/QA maintenance + HITL labor + governance/incident costs**.
- **VI:** **Tổng chi phí sở hữu** — không bao giờ chỉ tính mỗi tiền token API khi tính ROI!

### Shadow Mode (Dark Launch)
- **EN:** Running the Claude workflow silently on real traffic alongside existing human workflows—without exposing outputs to users—to measure real-world accuracy vs. baseline with **zero blast radius**.
- **VI:** **Chạy ngầm đối chiếu** trên dữ liệu thật song song với nhân viên mà chưa hiện cho khách, giúp đo chất lượng thực tế với **0 rủi ro**.
