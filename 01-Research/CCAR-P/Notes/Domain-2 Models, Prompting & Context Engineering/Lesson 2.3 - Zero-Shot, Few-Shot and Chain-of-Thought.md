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
  - lesson-2-3
---

# Lesson 2.3: Zero-Shot, Few-Shot and Chain-of-Thought
*Kỹ thuật Zero-Shot, Few-Shot & Suy luận Chuỗi (Chain-of-Thought)*

> [!abstract] Learning Objectives — Mục tiêu bài học
> After this lesson, you can *(Sau bài này, bạn có thể)*:
> 1. Follow the **Prompt Escalation Ladder** (Clear Zero-Shot → Targeted Few-Shot → CoT / Extended Thinking) without over-engineering. *(Áp dụng thang nâng cấp kỹ thuật prompt từ đơn giản đến phức tạp)*
> 2. Design **high-signal Few-Shot examples** that cover **borderline/edge cases** without causing bias or token bloat. *(Chọn ví dụ Few-Shot trúng các ca ranh giới mà không gây thiên lệch)*
> 3. Decide between **Prompted Chain-of-Thought (`<thinking>` tags)** vs. **Native Extended Thinking**, accounting for **output token cost and latency**. *(Phân biệt CoT bằng prompt với Extended Thinking và tính đúng đánh đổi chi phí/độ trễ)*

---

## 1. The Prompting Escalation Ladder — Thang Nâng cấp Kỹ thuật Prompt

```mermaid
flowchart TD
    S1["1. Explicit Zero-Shot<br/>Clear role · Explicit rules · XML structure · JSON Schema<br/>(Lowest tokens & latency — ALWAYS start here)"] --> Q1{"Eval on Golden Set passes?"}
    Q1 -->|Yes| DONE["Ship It! (Don't over-prompt)"]
    Q1 -->|No: Format drift or borderline categories| S2["2. Targeted Few-Shot (2–5 examples)<br/>Include edge cases & negative examples in &lt;example&gt; tags<br/>(Adds input tokens — cacheable!)"]
    S2 --> Q2{"Still failing multi-step logic / constraints?"}
    Q2 -->|No| DONE
    Q2 -->|Yes| S3["3. Chain-of-Thought (CoT) or Extended Thinking<br/>Step-by-step reasoning before final answer<br/>(Adds OUTPUT/thinking tokens & latency!)"]
    S3 --> Q3{"Still failing exact math / lookup / multi-stage?"}
    Q3 -->|Yes| S4["4. Decompose into Workflow / Deterministic Code (D1.5)<br/>Prompting alone cannot fix architecture limits"]
```

---

## 2. Comparing Zero-Shot, Few-Shot, CoT & Extended Thinking — Bảng So sánh Chiến lược

| Technique (EN)                             | How It Works (Cơ chế)                                                                                     | Best Used For (Khi nào dùng)                                                                                  | Cost & Latency Impact (Tác động)                                 | Common Pitfall (Bẫy thường gặp)                                                                               |
| :----------------------------------------- | :-------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **Zero-Shot** *(Không ví dụ)*              | Hướng dẫn rõ ràng + định nghĩa nhãn + schema, không kèm ví dụ                                             | Tác vụ rõ ràng, tóm tắt, dịch, trích xuất chuẩn                                                               | **Thấp nhất** (ít input & output token nhất)                     | Prompt mơ hồ, thiếu định nghĩa ranh giới giữa các nhãn                                                        |
| **Few-Shot / Multishot** *(Kèm 2–5 ví dụ)* | Cung cấp 2–5 cặp input/output mẫu bọc thẻ `<example>`                                                     | **Ca ranh giới (borderline cases)**, văn phong đặc thù, trích xuất schema phức tạp, phân loại nghiệp vụ riêng | Tăng **input token** (nhưng **cache được** bằng Prompt Caching!) | **Example Bias** (3/3 ví dụ đều ra nhãn `approve` khiến model thiên vị), hoặc nhồi 30 ví dụ gây loãng context |
| **Prompted CoT** *(`<thinking>` tags)*     | Yêu cầu Claude phân tích từng bước trong `<thinking>...</thinking>` trước khi xuất `<answer>...</answer>` | Suy luận logic trung bình, kiểm tra đối chiếu nhiều điều kiện, cần dễ debug                                   | Tăng **output token** (đắt ~5x input) & tăng **latency**         | Quên cắt bỏ thẻ `<thinking>` ở lớp code trước khi hiển thị cho khách hàng!                                    |
| **Extended Thinking** *(Native Reasoning)* | Chế độ suy luận gốc của API với ngân sách `budget_tokens` cấu hình được                                   | Bài toán đa ràng buộc cực khó, gỡ lỗi code phức tạp, phân tích tài chính/pháp lý sâu                          | Tăng mạnh **thinking/output tokens & latency**                   | Bật mặc định cho mọi truy vấn đơn giản vbnm>/////  → vỡ SLA & đội chi phí                                     |

---

## 3. Rules for High-Signal Few-Shot Examples — Nguyên tắc Chọn Ví dụ Few-Shot Chuẩn

1. **Diversity & Balance (Đa dạng & Cân bằng nhãn):** Nếu phân loại 3 nhãn (`Billing`, `Technical`, `Escalation`), bộ ví dụ phải phủ đủ cả 3 nhãn — tuyệt đối không đưa 4 ví dụ đều thuộc `Billing`.
2. **Focus on Borderline / Ambiguous Cases (Đánh trúng ca ranh giới):** Ví dụ "dễ quá" không dạy thêm gì cho Claude. Hãy đưa **các ca nằm ngay ranh giới giữa 2 nhãn** (kèm giải thích ngắn lý do phân loại) để khóa chặt quyết định.
3. **Match Production Noise (Giống dữ liệu thật):** Nếu dữ liệu thật là email viết tắt, lỗi chính tả, thiếu thông tin — ví dụ Few-Shot cũng nên giống vậy thay vì văn mẫu quá sạch đẹp.
4. **Place Examples Before the Cache Breakpoint:** Vì bộ Few-Shot là tĩnh, hãy đặt chúng trong **phần đầu tĩnh được Prompt Caching** để không phải trả đủ tiền input mỗi lượt!

---

## 4. When CoT / Extended Thinking Helps vs. Hurts — Khi nào NÊN và KHÔNG NÊN dùng CoT?

- **NÊN dùng khi:**
  - Cần kiểm tra **nhiều điều kiện tương tác nhau** (VD: *"Khách hạng Gold + đơn mua dịp Flash Sale + trả hàng ngày thứ 32 có được miễn phí ship hoàn không?"*).
  - Đánh giá **LLM-as-a-Judge** (cho model phân tích tiêu chí trước rồi mới chấm điểm giúp điểm số nhất quán hơn hẳn!).
  - Tác vụ **chạy nền / bất đồng bộ** hoặc SLA thoải mái.
- **KHÔNG NÊN dùng khi:**
  - SLA cực gắt (`< 1.5s`) và tác vụ chỉ là phân loại/trích xuất đơn giản.
  - Bài toán thực chất là **toán học chính xác 100% hoặc tra DB** — CoT hay Extended Thinking *giảm* lỗi tính nhẩm nhưng **KHÔNG đảm bảo 0% sai số** (nhớ Bài 1.1: giao toán cho Deterministic Code!).

---

## 5. Mini Practice Scenarios (Exam-Hard Mode) — Luyện tập Khó

### Practice Q1 — Fixing Borderline Classification Drift Under Cost/Latency Limits
A support ticket classifier uses Zero-Shot Claude Sonnet to route tickets into 5 internal categories (`Billing`, `Refund`, `Bug`, `Feature_Request`, `Security_Incident`) under a **2.0-second P95 SLA**. Evaluation on 1,000 labeled tickets shows 94% accuracy on clear tickets, but only **61% accuracy on borderline cases** (e.g., customers reporting a billing double-charge caused by a checkout crash—which company policy classifies as `Bug`, not `Billing`).

Which optimization most effectively fixes the borderline accuracy without breaching the 2.0-second SLA?
- **A.** Enable Extended Thinking with an 8,000-token reasoning budget on every ticket so Claude carefully evaluates all five policy definitions before outputting the category.
- **B.** Keep Zero-Shot prompting, upgrade the classifier from Claude Sonnet to Claude Opus, and set `temperature = 0` so the stronger model infers internal company routing conventions consistently.
- **C.** Add 4–6 balanced, high-signal Few-Shot examples wrapped in `<example>` tags specifically illustrating the company's borderline routing distinctions (like checkout crashes with double-charges → `Bug`), and place those static examples inside a Prompt-Cached prefix.
- **D.** Add 40 historical ticket examples covering every minor phrasing variation directly into the dynamic user prompt without caching so Claude sees the broadest possible training distribution.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: C**
> - **Tại sao C đúng:** Đây là ca kinh điển của **Targeted Few-Shot**: model không thiếu trí tuệ mà thiếu **quy ước ranh giới đặc thù nội bộ công ty** (*double-charge do lỗi crash → `Bug`, không phải `Billing`*). Thêm 4–6 ví dụ cân bằng đánh trúng ca ranh giới + đặt vào phần **Prompt Caching** vừa tăng mạnh độ chính xác, vừa gần như **không tăng độ trễ/chi phí** và giữ vững SLA 2.0 giây!
> - **Cú lừa ở A:** Bật *Extended Thinking 8,000 token* cho mọi ticket sẽ **phá vỡ SLA 2.0 giây** và đốt chi phí output token, chưa kể suy luận lâu vẫn không tự đoán ra được quy ước nội bộ chưa ghi rõ!
> - **Cú lừa ở B:** Nâng lên **Opus** + `temperature = 0` cũng không thể tự biết quy ước nội bộ đặc thù của công ty nếu không cung cấp ví dụ/quy tắc rõ, lại còn chậm và đắt hơn.
> - **Cú lừa ở D:** Nhồi 40 ví dụ vào user prompt động (không cache) gây **Context Bloat**, tăng TTFT và tốn tiền input cực lớn mỗi lượt.

### Practice Q2 — Chain-of-Thought Leakage & Cost Trade-Off
A compliance team uses Prompted Chain-of-Thought (`<thinking>` followed by `<decision>`) on an automated loan-prequalification explainer to improve multi-policy reasoning. Two issues appear in pilot testing: (1) internal draft reasoning inside `<thinking>` occasionally surfaces to end-users in the web UI, exposing internal risk-scoring jargon, and (2) output token costs rose 3.4x because even trivial auto-rejections (e.g., applicant under age 18) generate 600-token reasoning traces.

Which combination of changes best fixes both issues?
- **A.** Remove `<thinking>` tags and ask Claude to think silently without writing reasoning steps, while keeping all applications (including under-18 applicants) on the same single Claude call.
- **B.** Move deterministic eligibility rules (such as `age < 18`) to code before calling Claude, restrict CoT/Extended Thinking only to complex multi-policy applications that pass deterministic pre-screening, and programmatically parse/strip `<thinking>` tags server-side (logging them internally for audit) before returning only `<decision>` to the UI.
- **C.** Keep CoT for all applicants so audit logs remain uniform, and add a System Prompt rule instructing Claude: *"Ensure your `<thinking>` section uses polite customer-friendly language in case users see it."*
- **D.** Replace CoT with 10 Few-Shot examples showing short 1-sentence answers without reasoning traces, keeping deterministic age checks inside the Claude prompt so all logic stays centralized.

> [!success]- Answer & Rationale / Đáp án & Giải thích bẫy (Click to reveal)
> **Correct Answer / Đáp án đúng: B**
> - **Tại sao B đúng:** Giải quyết triệt để cả 2 lỗi theo chuẩn CCAR-P: (1) kéo luật cứng (`age < 18`) ra **code tất định** trước khi gọi Claude để cắt hoàn toàn token thừa trên ca loại tự động; (2) chỉ chạy CoT/Extended Thinking cho ca đa chính sách phức tạp; (3) **tách & cắt bỏ thẻ `<thinking>` bằng code ở server** (lưu nội bộ để audit) trước khi gửi `<decision>` ra UI!
> - **Cú lừa ở A:** Bảo LLM "suy nghĩ thầm không viết ra token" là **bất khả thi về mặt kiến trúc Transformer** (nếu không bật Extended Thinking API, model cần xuất token mới có bước suy luận trung gian), và vẫn lãng phí gọi LLM cho `age < 18`.
> - **Cú lừa ở C:** Cố "làm đẹp" phần `<thinking>` thay vì tách bằng code vừa làm giảm chất lượng suy luận thật vừa vẫn làm rò rỉ nội dung nội bộ ra UI + đốt 3.4x tiền cho ca đơn giản!
> - **Cú lừa ở D:** Giữ kiểm tra `age < 18` trong prompt (sai ownership) và bỏ CoT làm tụt độ chính xác trên các ca đa chính sách phức tạp.

---

## 6. Related Links
- Parent Domain: [[Domain-2 Models, Prompting & Context Engineering]]
- Previous: [[Lesson 2.2 - System Prompts, Templates and Guardrails]]
- Next: [[Lesson 2.4 - Context Windows and Token Management]]
- Glossary: [[CCAR-P Glossary - Core Terms]]
- Hub: [[Hub - CCAR-P]]
