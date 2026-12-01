---
type: note
topic: ccar-p
status: in-progress
up: "[[Hub - CCAR-P]]"
created: 2026-12-01
exam_weight: 13%
tags:
  - type/note
  - topic/ccar-p
  - domain-2
  - prompting
  - context-engineering
---

# Domain 2: Models, Prompting & Context Engineering (13%)
*Mô hình Claude, Kỹ thuật Prompt & Kỹ thuật Ngữ cảnh (≈ 8 câu thi)*

> [!abstract] Domain Role in CCAR-P — Vai trò trong đề thi
> **EN:** **Domain 2 (13%, ~8 questions)** tests how you engineer **reliable, cost-efficient, reusable** Claude interactions at production scale—selecting the right model tier by measured trade-offs, separating trusted instructions from untrusted data, managing finite context attention, and maximizing reuse through Prompt Caching, modular prompts, and Skills.
>
> **VI:** **Domain 2 (13%, khoảng 8 câu)** KHÔNG hỏi mẹo viết prompt kiểu chat chơi. Đề kiểm tra tư duy kỹ thuật hệ thống: **chọn cỡ model dựa trên số liệu đánh đổi**, tách rạch ròi chỉ dẫn tin cậy với dữ liệu người dùng, quản lý cửa sổ ngữ cảnh như một **ngân sách chú ý hữu hạn**, và tối ưu chi phí/tái sử dụng bằng **Prompt Caching, Prompt Modules và Skills**.

---

## 1. Core Architect Mindset — 5 Tư duy Cốt lõi của Domain 2

1. **Right-size the model with evidence, not gut feeling.** *(Chọn cỡ model bằng số liệu đo kiểm, không đoán cảm tính)*
   - Đừng mặc định chọn **Opus** cho mọi việc ("cho chắc ăn") vì sẽ vỡ ngân sách & SLA độ trễ; cũng đừng tự ý hạ xuống **Haiku** khi đề yêu cầu giữ nguyên độ chính xác. Luôn kết hợp **Model Tiering + Routing** và kiểm chứng trên **Golden Dataset**.
2. **Prompts guide behavior; code enforces boundaries.** *(Prompt chỉ định hướng hành vi; Code mới ép được ranh giới cứng)*
   - System prompt dùng để định hình vai trò, cấu trúc, giọng điệu và quy tắc mềm. Mọi yêu cầu cứng về **bảo mật, PII, RBAC, toán học, schema** phải do lớp code/hạ tầng ngoài model thực thi.
3. **Escalate prompting complexity only when measured.** *(Chỉ tăng độ phức tạp prompt khi đo thấy cần)*
   - Thang nâng bậc: **Clear Zero-Shot** → **Structured XML + Schema** → **Targeted Few-Shot (edge cases)** → **Chain-of-Thought / Extended Thinking** (chỉ bật cho bước suy luận khó vì tốn output token & latency).
4. **Context window is an attention budget, not a dumping ground.** *(Cửa sổ ngữ cảnh là ngân sách chú ý, không phải bãi rác)*
   - Dù cửa sổ ngữ cảnh lớn (200k+ token), nhồi nhiều log/tài liệu thừa sẽ gây **Context Degradation ("Lost in the Middle")**, chậm TTFT và đội chi phí. Cần chủ động **lọc, nén (compaction), cắt gọn tool output và lưu trữ ngoài**.
5. **Order static before dynamic to unlock reuse.** *(Xếp phần tĩnh trước phần động để ăn Prompt Caching & tái sử dụng)*
   - **Prompt Caching** khớp theo **tiền tố chính xác (exact prefix)**. Chỉ cần nhét 1 dòng `timestamp` hay `user_id` lên đầu System Prompt là tỷ lệ cache hit rớt về **0%**! Với tổ chức lớn, tái sử dụng qua **Prompt Modules** và **Skills (Progressive Disclosure)**.

---

## 2. Lesson-by-Lesson Map (2.1 – 2.5) — Bản đồ 5 Bài học

| Lesson | Topic (EN) | Nội dung trọng tâm (VI) |
| :--- | :--- | :--- |
| **2.1** | [[Lesson 2.1 - Choosing a Claude Model by Trade-Off]] | Ma trận Haiku / Sonnet / Opus, Routing/Cascading, Extended Thinking, cân bằng Accuracy – Latency – Cost |
| **2.2** | [[Lesson 2.2 - System Prompts, Templates and Guardrails]] | Cấu trúc System Prompt chuẩn production, tách dữ liệu không tin cậy bằng XML tags, Prompt Guardrails vs. Code Guardrails, versioning |
| **2.3** | [[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought]] | Bậc thang Zero-Shot → Few-Shot → CoT / Extended Thinking; chọn ví dụ ca biên (edge cases); đánh đổi output tokens & latency |
| **2.4** | [[Lesson 2.4 - Context Windows and Token Management]] | Kinh tế token (output đắt & chậm hơn input), Lost in the Middle, Full Context vs. RAG, Sliding Window vs. Compaction, cắt gọn tool logs |
| **2.5** | [[Lesson 2.5 - Reuse with Caching, Modules and Skills]] | Cơ chế Prompt Caching (thứ tự Static → Dynamic, ngưỡng tối thiểu, TTL, lỗi phá cache), Prompt Modules, Skills & Progressive Disclosure |

```mermaid
flowchart TD
    A["1. Select Model Tier (2.1)<br/>Haiku · Sonnet · Opus · Routing"] --> B["2. Structure Prompt & Boundaries (2.2)<br/>System Template · XML Isolation · Code Guardrails"]
    B --> C["3. Choose Reasoning Technique (2.3)<br/>Zero-Shot → Few-Shot → CoT / Extended Thinking"]
    C --> D["4. Manage Context & Tokens (2.4)<br/>Profile Tokens · Prune Noise · Compaction / RAG"]
    D --> E["5. Scale Reuse & Cut Cost (2.5)<br/>Prompt Caching (Static→Dynamic) · Modules · Skills"]
```

---

## 3. High-Signal Exam Keywords — Bảng Giải mã Từ khóa Đề thi Domain 2

| Keyword / Phrase in Exam Stem (EN) | Architectural Signal (EN & VI) |
| :--- | :--- |
| *"70% simple triage, 30% complex edge cases; cost too high"* | **Model Tiering + Routing** (Haiku phân loại/xử lý ca dễ; Sonnet/Opus cho ca phức tạp). |
| *"Static 6,000-token policy preamble repeated every call; accuracy must NOT drop"* | **Prompt Caching** trên phần tĩnh (KHÔNG hạ cấp model, KHÔNG cắt bớt chính sách). |
| *"Cache hit rate unexpectedly dropped to 0%"* | **Prefix Cache-Busting Trap** — kiểm tra xem có `timestamp`, `request_id`, hoặc biến động đặt ở đầu System Prompt không! |
| *"Borderline classification / inconsistent formatting / subtle domain categories"* | **Targeted Few-Shot Prompting** (2–5 ví dụ gồm cả ca ranh giới, bọc thẻ XML). |
| *"Complex multi-constraint logic / deep debugging / willing to trade latency for accuracy"* | **Chain-of-Thought (CoT)** hoặc **Extended Thinking** (với `budget_tokens` có kiểm soát). |
| *"Accuracy degrades on turn 12 / massive raw JSON tool responses"* | **Context Degradation & Tool Output Pruning / Compaction** (tóm tắt lịch sử giữ ràng buộc + cắt rác tool). |
| *"30 department playbooks / bloated system prompt across teams"* | **Modular Prompts + Skills (Progressive Disclosure)** — chỉ nạp hướng dẫn liên quan đúng tác vụ. |
| *"Set temperature = 0 to eliminate hallucinations"* | **Temperature Trap** — `temperature = 0` chỉ giảm độ ngẫu nhiên, **KHÔNG** loại bỏ ảo giác hay đảm bảo đúng sự thật! |

---

## 4. Common Domain 2 Exam Traps — Các Bẫy Kinh điển Cần Tránh

| # | Exam Trap (Bẫy trong đáp án nhiễu) | Why It Fails (Tại sao sai) | Correct CCAR-P Mindset (Tư duy đúng) |
| :-: | :--- | :--- | :--- |
| **1** | **Dynamic variables at top of System Prompt** *(Đặt ngày giờ / `user_id` ở dòng 1)* | Phá vỡ **exact prefix matching** $\rightarrow$ Prompt Caching hit = 0% | Đặt mọi nội dung **tĩnh trước, động sau** (sau cache breakpoint) |
| **2** | **Global model downgrade to cut cost when accuracy is locked** *(Hạ toàn bộ xuống Haiku)* | Rủi ro tụt độ chính xác trên ca khó, vi phạm ràng buộc cứng | Dùng **Prompt Caching** + **Routing** (chỉ đẩy ca dễ sang Haiku sau khi đo eval) |
| **3** | **Stuffing all 200k tokens with raw unpruned docs/logs** | Gây **Lost in the Middle**, tăng TTFT và đốt tiền input | Lọc bằng RAG/reranking, cắt gọn tool output, nén lịch sử (**Compaction**) |
| **4** | **Always enabling Extended Thinking / verbose CoT** | Đội chi phí output token (~5x input) và vỡ latency SLA cho việc đơn giản | Chỉ bật CoT / Extended Thinking cho bước suy luận phức tạp đã chứng minh cải thiện qua eval |
| **5** | **Relying on `temperature = 0` or prompt warnings for compliance** | Vẫn là xác suất, không ngăn được prompt injection hay ảo giác số | Kết hợp XML isolation + **Code Guardrails / Deterministic DB checks** ngoài model |
| **6** | **Loading 30 full playbooks into every prompt** | Phình context, xung đột chỉ dẫn giữa các phòng ban | Dùng **Skills (Progressive Disclosure)** — chỉ nạp metadata trước, nạp chi tiết đúng lúc cần |

---

## 5. Related Links
- Topic Hub: [[Hub - CCAR-P]]
- Lessons:
  - [[Lesson 2.1 - Choosing a Claude Model by Trade-Off]]
  - [[Lesson 2.2 - System Prompts, Templates and Guardrails]]
  - [[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought]]
  - [[Lesson 2.4 - Context Windows and Token Management]]
  - [[Lesson 2.5 - Reuse with Caching, Modules and Skills]]
- Previous Domain: [[Domain-1 Solution design & architecture]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
