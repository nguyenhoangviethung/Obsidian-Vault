---
type: keynote
topic: ccar-p
status: done
up: "[[Hub - CCAR-P]]"
created: 2026-12-05
aliases:
  - CCAR-P Question Types
  - Các dạng câu hỏi CCAR-P
tags:
  - type/keynote
  - topic/ccar-p
  - exam-strategy
---

# CCAR-P Question Types & Answering Playbook
*Hệ thống 8 Dạng Câu hỏi Thường gặp & Công thức Trả lời Chuẩn Phòng thi*

> [!tip] Mục tiêu tài liệu
> Đọc kỹ kiến thức thôi chưa đủ — đề thi CCAR-P có các **mẫu câu hỏi & cú lừa lặp đi lặp lại**. Ghi nhớ đúng **8 dạng câu hỏi** dưới đây giúp bạn nhận diện nhanh ý đồ người ra đề và tránh mất điểm oan vì đọc nhầm hay dính bẫy suy diễn.

---

## 0. Bảng Tra cứu Nhanh 8 Dạng Câu hỏi

| # | Dạng câu hỏi | Dạng bài phổ biến | Từ khóa nhận diện trong đề | Quy tắc giải cốt lõi |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Khớp 1–1 (`Finding / Control Pairing`)** | Choose TWO | `(1) ... and (2) ...`, `Control A / B`, `directly address`, `risk pairings` | Gạch nối **1–1** từng vế; loại best practice lạc đề |
| **2** | **Phản biện số liệu (`Discernment`)** | Choose TWO | `Discernment`, `proves`, số đẹp (`89%`, `94%`) + mâu thuẫn | Mỗi đáp án **bóc mẽ thẳng 1 mệnh đề** trong đề; loại suy đoán `may not / probably` |
| **3** | **Thứ tự pha quy trình (`BEFORE [X]`)** | Choose TWO | `must be done BEFORE [X]`, `first`, `planning / inventory steps` | Tìm **đầu vào trực tiếp** bắt buộc phải có mới làm được `[X]` |
| **4** | **Biện minh `[X]` trước `[Y]`** | Choose TWO | `justify [X] before adding [Y]` | Cặp đối xứng: **1 ý ủng hộ `[X]`** + **1 ý chỉ rõ tác hại/chi phí của `[Y]`** |
| **5** | **Điều tra gốc lỗi (`Root Cause`)** | Choose TWO / Single | `isolate the root cause`, lỗi sau `maintenance / upgrade` | **Soi & đo trước (`Diff` + `Replay / Raw Output / Trace`)**; cấm sửa mò |
| **6** | **Phễu Ràng buộc Cứng (`Hard Veto`)** | Single / Choose TWO | `same quality`, `P95 < Xs`, `0% math`, `HIPAA / GDPR / FedRAMP` | **Hard Constraints phủ quyết** mọi phương án vi phạm dù chỉ 1 điều kiện |
| **7** | **Phân loại / Ghép bảng / Checklist** | Dropdown / Single / Two | `Classify`, `Assign to layer`, `mapping`, `ethics-review checklist` | Chốt ý **chắc 100% trước** để loại trừ; né bẫy trùng từ bề mặt |
| **8** | **Thực hành chuẩn (`Sound Practice`)** | Matrix Yes/No | `Mark Yes if sound practice; otherwise No` | Gặp từ tuyệt đối (`always`, `by default`, `ignored`, `100%`) $\rightarrow$ thường là **No** |

---

## 1. Dạng "Khớp 1–1" (`Finding (1)+(2)` hoặc `Control A+B`)

- **Dấu hiệu nhận diện:** Đề liệt kê đúng 2 vấn đề `(1)... and (2)...` hoặc 2 cơ chế `Control A... Control B...`, hỏi *"Which two mitigations directly address these findings?"* hoặc *"Which two risk pairings are correct?"*
- **Công thức trả lời:**
  1. Bắt buộc ghép cặp **1–1**: đúng **1 đáp án giải quyết `(1)`**, đúng **1 đáp án giải quyết `(2)`**.
  2. Kiểm tra lại tên nhãn (`Control A` đi với rủi ro của `A`, `Control B` đi với rủi ro của `B`) trước khi bấm chọn.
- **Ví dụ điển hình:**
  - Audit thấy `(1) share one API key` + `(2) tool calls without logging who initiated` $\rightarrow$ `(1)` khớp *per-user OAuth scoped tokens*, `(2)` khớp *actor attribution trong tool-call log*.
  - `Control A (outbound tool allowlist)` $\rightarrow$ chặn *data exfiltration*; `Control B (stable adversarial eval on upgrade)` $\rightarrow$ phát hiện *silent quality drift*.
- **Bẫy kinh điển:**
  - Chọn **Best Practice rất quen nhưng lạc đề** (VD: thấy *Pre-Retrieval RBAC* hay quá nên chọn dù đề không nói gì về RAG!).
  - Hiểu ngược `risk pairing` (nghĩ là lỗ hổng còn sót thay vì rủi ro mà control đó chặn được) hoặc tick tráo ngược `Control A ↔ Control B`.

---

## 2. Dạng "Phản biện Số liệu Đẹp" (`Discernment`)

- **Dấu hiệu nhận diện:** Đề nhắc thẳng chữ **`Discernment`** và đưa ra **2 con số / lập luận nghe rất đẹp** (VD: *"89% acceptance rate"*, *"94% match với người thật"*, *"no approval-rate difference"*), rồi hỏi có *chứng minh (proves)* hệ thống sẵn sàng/công bằng chưa.
- **Công thức trả lời:**
  1. Tách đúng **2 dữ kiện/con số** mà đề bài đưa ra.
  2. **Mỗi đáp án đúng sẽ vạch trần trực tiếp điểm yếu của đúng 1 trong 2 dữ kiện đó:**
     - `first-response acceptance` $\ne$ đúng sau khi chuyên gia xem kỹ (`override`).
     - `criteria never evaluated` $=$ lỗ hổng phạm vi đầu vào (`scope gap in input space`).
     - `match human 94%` $\ne$ công bằng (vì dữ liệu người thật có sẵn *historical human bias*).
     - `approval-rate parity` $\ne$ `error-rate parity` (tỷ lệ duyệt bằng nhau vẫn có thể từ chối nhầm người đủ chuẩn ở một nhóm!).
- **Bẫy kinh điển:**
  - Các đáp án **tự suy diễn ngoài dữ kiện đề**, thường có dấu hiệu: **`may not`**, **`probably`**, *"cỡ mẫu quá nhỏ (larger sample needed)"*, *"tỷ lệ khảo sát chưa đại diện (response rate)"*, *"pilot quá ngắn (too short)"* khi đề không hề nhắc đến!

---

## 3. Dạng "Thứ tự Pha Quy trình" (`Which steps BEFORE [X]?`)

- **Dấu hiệu nhận diện:** Hỏi 2 bước bắt buộc phải hoàn thành **TRƯỚC (`BEFORE`)** một mốc `[X]` cụ thể (*BEFORE assessing likelihood and impact*, *BEFORE drafting each section*).
- **Công thức trả lời:**
  - Đặt câu hỏi: **"Thiếu bước nào thì tôi KHÔNG THỂ bắt đầu làm bước `[X]` được?"** $\rightarrow$ Chỉ chọn **đầu vào trực tiếp** của `[X]`:
    - *Trước khi đánh giá `likelihood × impact` (Risk Assessment):* Cần **Asset Inventory (tài sản & độ nhạy)** + **Threat Actors & Attack Vectors**.
    - *Trước khi viết nháp từng mục (`drafting Architecture Guide`):* Cần **Audience & Questions** + **Outline (khung dàn ý)**.
- **Bẫy kinh điển:**
  - Chọn các bước nghe rất bài bản nhưng nằm ở **pha SAU**: *validate với team triển khai*, *document governance (version control, review cadence, approver list)*, *đề xuất mitigation*, *lưu hồ sơ / dịch ngôn ngữ*.

---

## 4. Dạng "Biện minh Làm `[X]` Trước `[Y]`" (`Justify [X] before [Y]`)

- **Dấu hiệu nhận diện:** Một kỹ sư đề xuất giải pháp `[Y]` (VD: đắp thêm `tool-router agent` cho con agent 34 tool), đề hỏi *"Which two findings justify `[X]` (capability decomposition) before adding `[Y]`?"*
- **Công thức trả lời:** Luôn tìm **1 cặp đối xứng gồm 2 nửa**:
  1. **1 phát hiện ủng hộ `[X]`:** Chứng minh bản thân hệ thống có cấu trúc tự nhiên phù hợp với `[X]` (VD: *34 tools thực chất phục vụ 4 domain nghiệp vụ tách biệt*).
  2. **1 phát hiện phản biện `[Y]`:** Chỉ ra chi phí/tác hại trực tiếp của `[Y]` đánh vào đúng nỗi đau hiện tại (VD: *thêm router agent = cộng thêm 1 lần gọi model trên mọi request*, làm độ trễ tệ hơn).
- **Bẫy kinh điển:** Chọn các việc dọn dẹp nhỏ lẻ (*viết lại mô tả tool trùng lặp*, *xóa tool 90 ngày không dùng*) — đúng là nên làm, nhưng không biện minh trực tiếp cho cặp lựa chọn kiến trúc `[X] vs [Y]`.

---

## 5. Dạng "Điều tra Nguyên nhân Gốc" (`Isolate the Root Cause`)

- **Dấu hiệu nhận diện:** Hệ thống đang chạy bình thường bỗng phát sinh lỗi (VD: *malformed JSON sau maintenance window*, tụt điểm sau nâng cấp), hỏi 2 bước giúp **khoanh vùng / cô lập nguyên nhân gốc (`isolate the root cause`)**.
- **Công thức trả lời:**
  1. **Đối chiếu thay đổi (`Diff`):** So cấu hình hiện tại (system prompt, schema, model ID, tool config) với bản *last known good* gần nhất.
  2. **Tái hiện & soi tầng gốc (`Replay & Inspect`):** Chạy lại request cũ trên cấu hình mới và đọc **raw model output / `stop_reason` / OTel trace** trước khi parse để tách bạch lỗi ở tầng nào (*Ingestion → Retrieval → Context → Generation → Parser/Tool*).
- **Bẫy kinh điển:** Các hành động **"sửa mò"** trước khi chẩn đoán (*clear cache rồi gửi lại*, *đổi sang model khác thử*, *tăng `max_tokens` xem có hết lỗi không*).

---

## 6. Dạng "Phễu Ràng buộc Cứng" (`Hard Constraints Veto`)

- **Dấu hiệu nhận diện:** Đề chốt ít nhất 1 ràng buộc cứng không thể thương lượng: `same quality`, `P95 < 2.5s`, `0% math error`, `forbids storing outside tenancy`, `HIPAA / GDPR / FedRAMP`, `high-volume infeasible`, `no unverified number even transiently`.
- **Công thức trả lời:**
  1. Gạch chân **toàn bộ Hard Constraints** trong đề.
  2. Loại thẳng mọi đáp án vi phạm **dù chỉ 1 điều kiện** (không quan tâm nó rẻ hơn hay thông minh hơn).
  3. Chọn phương án **đơn giản nhất còn sống sót**.
- **Ví dụ kinh điển:**
  - *80k tokens/hồ sơ × 14 queries/case + `same quality` + không lưu ngoài tenancy* $\rightarrow$ Loại tóm tắt (mất chi tiết), loại RAG (có thể sót điều khoản chéo), loại hạ model (giảm chất lượng) $\rightarrow$ **Prompt Caching prefix**.
  - *Cấm hiện liều thuốc chưa kiểm tra dù 0.1 giây* $\rightarrow$ Loại Streaming $\rightarrow$ **Buffer Non-Streaming + Code DB Validation**.
  - *FedRAMP High* $\rightarrow$ Loại mọi API thương mại công cộng dù có ZDR/TLS $\rightarrow$ **GovCloud Bedrock / Vertex Assured Workloads**.

---

## 7. Dạng "Phân loại / Ghép Bảng / Checklist" (`Dropdown · Mapping · Checklist`)

- **Dấu hiệu nhận diện:**
  - Ghép 4–6 mục vào 3 nhóm (*Chunking → Corpus type*, *Step → Pre/Model/Post*, *Feedback → Business Value Pillars*).
  - Chọn 2 mục thuộc một checklist chuyên biệt (*Ethics-review*, *Security audit*, *SRE ORR*).
- **Công thức trả lời:**
  1. **Chốt các mục chắc ăn 100% trước** để loại trừ ngay các phương án nhiễu (VD: thấy tiền/budget = `Solution Cost`; thấy giây/latency = `Performance SLA`; thấy xóa vai trò/chuyển nhân sự = `Transformation`; thấy `persist validated records to system of record` = `Post-Processing`).
  2. **Đọc đúng danh từ trung tâm & phạm vi bộ phận:**
     - *Ethics Review:* Fairness (chống *generalizations about people*) + Human Accountability + Transparency.
     - *Legal Review:* Licensing, BAA, DPA, hợp đồng thương mại.
     - *Performance/SRE Review:* Latency, throughput, uptime, scaling.
- **Bẫy kinh điển (Bẫy trùng từ bề mặt):**
  - Thấy chữ **`Hierarchical`** trong *`Hierarchical chunking that mirrors document section structure`* $\rightarrow$ nhầm sang *Code/Hierarchical Spec* (thực ra `document section` thuộc **Long Structured Documents**!).
  - Thấy đuôi **`for all supported user groups`** sau *`latency and throughput targets`* $\rightarrow$ nhầm sang *Ethics Review* (thực ra `latency & throughput` vẫn là **Performance**!).

---

## 8. Dạng "Đánh giá Thực hành Chuẩn" (`Matrix Yes / No — Sound Practice`)

- **Dấu hiệu nhận diện:** Bảng gồm 5 mệnh đề ngắn về Prompting, Eval, RAG, hoặc Governance; yêu cầu đánh dấu `Yes` (thực hành tốt) / `No` (sai hoặc anti-pattern).
- **Công thức trả lời:**
  - **Cờ đỏ nghiêng mạnh về `No`:**
    - Từ tuyệt đối hóa: `always`, `by default for every task`, `can be ignored`, `eliminates / guarantees 100%`, `proves`.
    - Coi nhẹ kiểm thử: *bỏ eval khi nâng cấp*, *đổi bộ đề ngẫu nhiên mỗi lần nâng cấp*, *chờ user khiếu nại*.
  - **Cờ xanh nghiêng mạnh về `Yes`:**
    - Bắt đầu đơn giản rồi nâng cấp theo Eval (*Zero-shot trước → Few-shot neo tên field → CoT khi cần*).
    - Giảm thiên lệch bằng *so sánh công tâm theo tiêu chí nêu rõ* (*even-handed comparison against stated criteria*).
    - Giữ bộ eval cố định theo phiên bản (*version-attributed scoring*), phân tầng rủi ro (*risk-stratified sampling*).

---

## 9. Từ điển Cụm từ Hỏi & Thuật ngữ Dễ Dịch Ngược (Exam Phrasing Decoder)

| Cụm từ tiếng Anh hay gặp trong đề | Nghĩa chuẩn & Tín hiệu chọn đáp án |
| :--- | :--- |
| `risk pairing` · `addresses` · `mitigates` | Ghép Control với rủi ro mà nó **CHẶN ĐƯỢC / GIẢI QUYẾT ĐƯỢC** |
| `unmitigated risk` · `residual risk` · `remaining gap` · `leaves exposed` | Rủi ro mà Control **KHÔNG chặn được / còn sót lại** |
| `BEFORE [X]` · `inventory steps` · `planning steps` | **Đầu vào bắt buộc** phải xong trước khi bắt đầu bước `[X]` |
| `justify [X] before [Y]` | 1 ý chứng minh **hợp với `[X]`** + 1 ý chỉ **tác hại/chi phí của `[Y]`** |
| `Discernment` · `proves` | **Phản biện số liệu bề mặt** dựa đúng vào dữ kiện trong đề |
| `may not` · `probably` · `larger sample needed` · `too short` | **Cờ đỏ bẫy suy diễn ngoài đề** — kiểm tra kỹ xem đề có nhắc tới không trước khi chọn |
| `anchor output format` | **Neo chặt định dạng đầu ra** (VD: few-shot dùng đúng tên field JSON) |
| `leading-question bias` | **Thiên lệch câu hỏi dẫn dắt** (mớm sẵn kết luận cho LLM hùa theo) |
| `even-handed comparison against stated criteria` | **So sánh công tâm hai chiều theo tiêu chí nêu rõ** (cách trị *leading-question bias*) |
| `generalizations about people` | **Quy chụp / định kiến rập khuôn** về nhóm người (*Fairness / Ethics Review*) |
| `approval-rate parity` vs. `error-rate parity` | Tỷ lệ duyệt bằng nhau **KHÔNG** đảm bảo tỷ lệ lỗi (từ chối nhầm/duyệt nhầm) bằng nhau |
| `scope gap in input space` | Lỗ hổng phạm vi đầu vào — hệ thống **chưa được nạp đủ dữ liệu/tiêu chí** để đánh giá |
| `actor attribution` | Ghi rõ **danh tính người khởi xướng** vào mọi tool-call audit log |
| `persist validated records to system of record` | **Ghi bản ghi đã kiểm tra hợp lệ xuống DB/ERP gốc** (*Post-Processing*) |
| `risk-stratified sampling` | Duyệt 100% ca *low-confidence + high-impact* + lấy mẫu ngẫu nhiên nhỏ ca *high-confidence routine* |
| `silent quality drift` · `version-attributed scoring` | Chất lượng tụt âm thầm (HTTP 200) → bắt bằng **bộ eval cố định gắn điểm theo từng version** |
| `procedural knowledge` · `portable` · `no live calls` | Dấu hiệu nhận diện **Claude Skill** (ngược với **MCP Server** cần *live DB / OAuth IdP*) |
| `capability decomposition` | Tách 1 agent phình to thành các module/agent chuyên biệt theo từng domain nghiệp vụ |
| `last known good` · `diff` · `replay raw output` | Bộ từ khóa chuẩn khi **điều tra nguyên nhân gốc (*isolate root cause*)** |

---

## 10. Ngân hàng Từ khóa Kích hoạt Đáp án Nhanh (Keyword → Instant Trigger)

| Nhóm chủ đề | Từ khóa xuất hiện trong đề | Đáp án / Kỹ thuật ưu tiên ngay |
| :--- | :--- | :--- |
| **Kiến trúc & Execution (D1)** | `0% math error` · `exact lookup` · `tax/date calc` | **Deterministic Code / SQL DB** (KHÔNG dùng LLM) |
| | `strict latency SLA (< 2s–3s)` · `independent checks` | **Parallelization (Sectioning)** + **Streaming** + **Prompt Caching** |
| | `50,000 docs` · `overnight` · `non-real-time` · `cut cost 50%` | **Message Batch API** *(test mẫu nhỏ trước khi đẩy lô!)* |
| | `traffic spike 6x` · `HTTP 429 / 529` · `webhook` | **Async Queue** + **Exponential Backoff with Jitter** + **Circuit Breaker** + **Graceful Degradation** |
| | `even transiently` · `zero unverified dosage shown` | **Buffer Non-Streaming + Code Post-Check** trước khi render UI *(KHÔNG stream thẳng)* |
| | `eliminated manual role` · `moved staff to...` | Business Value Pillar = **Transformation** *(phân biệt `3x faster` = Efficiency, `over budget` = Solution Cost, `11s vs 5s` = Performance SLA)* |
| **Model, Prompt & Context (D2)** | `70–80% easy + 20% hard` · `mixed complexity` | **Model Routing / Cascading** (*Haiku → Sonnet/Opus*) + **Start Strong, Then Step Down** |
| | `80k tokens × 14 queries` · `same quality` · `stable prefix` | **Full Context + Prompt Caching** *(xếp Tĩnh → Động: `tools → system → docs → user`; tối đa 4 breakpoints/request)* |
| | `turn 15+ degrades` · `massive JSON tool dumps` | **Tool Output Pruning** + **Structured Context Compaction** *(không đổi sang Opus)* |
| | `Claude 4.6` · `400 error` · `prefilled assistant turn` | Bỏ **Assistant Prefill**, chuyển sang **Structured Outputs (JSON Schema)** / System Prompt |
| **Integration & RAG (D3)** | `SKU / error code / clause ID` + `semantic search` | **Hybrid Search (BM25 + Dense + RRF)** + **Two-Stage Cross-Encoder Reranker** |
| | `follow-up "and the other one?"` · `multi-turn RAG` | **Conversational Query Rewriting** *(viết lại thành standalone query trước khi search)* |
| | `code modules / AST` vs. `document section` vs. `short tickets` | Chunking: *AST/Function-level* (Code/Spec) · *Hierarchical/Semantic* (Long Docs) · *Per-record* (Short Records) |
| | `tenant isolation` · `different department permissions` | **Pre-Retrieval ACL Filtering** + **Per-User OAuth (OBO)** *(tránh Confused Deputy)* |
| | `1M req/day` · `debug loops` · `don't slow users` · `no PII in logs` | **Async OTel Collector** + **PII Scrubbing** + **Tail-Based Sampling** |
| **Eval, A/B & Opt (D4)** | `changed model + prompt + top_k together` | **Confounding variables** $\rightarrow$ quay về baseline, **cô lập từng biến** trên Golden Dataset |
| | `multi-turn chat A/B` · `stopped after 18h` | **Sticky User/Session Bucketing** + **Pre-sized Sample (No Peeking)** + **Guardrail Metrics** |
| | `measure CSAT / resolution rate` via `Shadow Mode` | **Bẫy!** Shadow Mode user không thấy output mới $\rightarrow$ dùng **Live A/B Test** |
| | `optimize cost/latency safely` | **Optimization Ladder:** `Free wins (Cache/Batch/Parallel/Stream) → Trim waste → Right-size per step → Restructure → Lower bar only with owner` |
| **Governance & Compliance (D5)** | `persistent / pushy user` · `gives in against policy` | **Sycophancy** $\rightarrow$ Policy grounding + Pushy-user evals + **Hard limits ở Code/API** |
| | `EU personal data` · `Right to Erasure (Art. 17)` · `Art. 22` | **GDPR:** EU Regional Endpoint + **External Store theo `subject_id` (CẤM fine-tune PII)** + HITL |
| | `PHI / EHR` · `third-party observability SaaS` | **HIPAA:** **End-to-End BAA mọi mắt xích** + **Minimum Necessary (Tokenize + Post-Merge)** + giữ Audit Log đã che PHI |
| | `US federal` · `CUI` · `FedRAMP High` | **GovCloud Bedrock / Vertex Assured Workloads (ATO + FIPS)** *(API công cộng + ZDR vẫn bị LOẠI!)* |
| **Stakeholders & Lifecycle (D6)** | `0% hallucination SLA` · `99.99% SLA over 99.9% upstream` | **KHÔNG ký SLA bất khả thi** $\rightarrow$ ADR + SLO/Error Budget + **Graceful Degradation / Multi-Region** (*Composite Availability*) |
| | `2% thumbs up says 95% happy` while `escalations spike` | Kết hợp **Implicit Feedback** (edit distance, override, escalation) + **Explicit Feedback** |
| | `model deprecation` · `upgrade model` | **6-Step Migration:** Inventory Pins → Offline Regression Eval → Behavioral Shifts → Recalibrate → Shadow/Canary → Cutover + Rollback Flag |
| **Claude Code Ops (D7)** | `org-wide deny` · `force OTel` · `lock permission mode` | **`managed-settings.json`** (OS/MDM policy — ưu tiên cao nhất; `permission arrays merge`, `deny` thắng) |
| | `enforce 100% block` vs. `auto-lint` vs. `conventions` | **PreToolUse (`exit 2`)** chặn cứng · **PostToolUse** lint nhanh · **`CLAUDE.md`** hướng dẫn mềm |
| | `headless CI/CD` · `claude -p` · `fork PR` · `runaway spend` | **`--allowedTools` + `--max-turns` + `--max-budget-usd` + Ephemeral Sandbox + PR/HITL Merge Gate** |

---

## 11. Công thức Đọc-Hiểu Đề Tiếng Anh CCAR-P (4 Bước + 3 Bẫy Ngữ pháp)

Khi gặp câu đề tiếng Anh ngắn nhưng đọc lên thấy "lú" *(VD: "After a model-version upgrade, grounded responses began including claims the retrieved source documents don't support. Which mitigation targets this failure mode most directly?")*, áp dụng đúng **4 bước** sau:

### Bước 1 — Đọc CÂU HỎI CUỐI trước để chốt đích ngắm
- Khoanh ngay đề đang hỏi **cái gì**:
  - `targets this failure mode` $\rightarrow$ Tìm biện pháp **trị đúng lỗi vừa mô tả** (không trị thời điểm xảy ra).
  - `isolate the root cause` $\rightarrow$ Tìm bước **điều tra** (chưa sửa).
  - `must be done BEFORE [X]` $\rightarrow$ Tìm **đầu vào bắt buộc** của `[X]`.
  - `justify [X] before [Y]` $\rightarrow$ Tìm **1 ý ủng hộ `[X]` + 1 ý chê `[Y]`**.

### Bước 2 — Tách câu đề thành `[Bối cảnh]` vs. `[Sự cố thật]`
- Các cụm bắt đầu bằng **`After...` / `During...` / `When...` / `In a...`** chỉ là **BỐI CẢNH** — rất hay được dùng làm **mồi nhử** sang đáp án nhiễu!
  - *Ví dụ:* `After a model-version upgrade` chỉ là thời điểm lộ lỗi (mồi kéo sang đáp án *chấm adversarial mỗi lần nâng cấp*); **sự cố thật** nằm ở vế chính phía sau (*câu trả lời bắt đầu bịa thông tin ngoài tài liệu nguồn* $\rightarrow$ trị bằng *ép bám nguồn + trích dẫn + kiểm chứng*).

### Bước 3 — Gỡ 2 bẫy ngữ pháp tiếng Anh kỹ thuật xuất hiện liên tục

1. **Bẫy 1 — Mệnh đề quan hệ bị rút gọn mất chữ `that` (*Quy tắc tự chèn chữ `"MÀ"`*):**
   - Hễ thấy **`[Danh từ 1] + [Danh từ 2] + [Động từ]`** đứng sát nhau $\rightarrow$ **tự chèn chữ `"MÀ"` (`that`) vào giữa** để không dịch nhầm danh từ thành động từ!
   - *4 ví dụ thực tế trong bộ đề:*
     - `claims` **[MÀ]** `the retrieved source documents don't support` $\rightarrow$ *các khẳng định **MÀ** tài liệu nguồn không chứng minh* (= ảo giác).
     - `criteria` **[MÀ]** `it never evaluated` $\rightarrow$ *các tiêu chí **MÀ** trợ lý chưa từng đánh giá*.
     - `generalizations about people` **[MÀ]** `the data doesn't support` $\rightarrow$ *các quy chụp về con người **MÀ** dữ liệu không chứng minh*.
     - `bias` **[MÀ]** `the underwriters themselves introduced` $\rightarrow$ *thiên lệch **MÀ** chính người thẩm định tạo ra*.

2. **Bẫy 2 — Cụm danh từ ghép dài (*Quy tắc dịch NGƯỢC từ cuối cụm về trước*):**
   - Trong tiếng Anh kỹ thuật, **danh từ chính luôn đứng ở CUỐI cụm**; các từ đứng trước chỉ bổ nghĩa cho nó:
     - `retrieved source documents` $\leftarrow$ *tài liệu* (`documents`) + *nguồn* (`source`) + *đã truy xuất* (`retrieved`).
     - `source-supported content` $\leftarrow$ *nội dung* (`content`) + *được nguồn hỗ trợ* (`source-supported`).
     - `tool-selection latency` $\leftarrow$ *độ trễ* (`latency`) của việc *chọn tool* (`tool-selection`).
     - `approval-rate parity` $\leftarrow$ *sự ngang bằng* (`parity`) về *tỷ lệ duyệt* (`approval-rate`).

### Bước 4 — Tóm đề thành 1 câu tiếng Việt 5–8 chữ TRƯỚC KHI nhìn A/B/C/D
- Ví dụ sau Bước 1–3, tự dịch nhẩm trong đầu:
  > **"Model bịa thông tin ngoài tài liệu $\rightarrow$ cách nào trị đúng lỗi này?"**
- Lúc này mới đọc 4 đáp án A/B/C/D $\rightarrow$ đáp án đúng sẽ bật ra rõ ràng và bạn không bị cuốn theo các từ khóa mồi nhử ở phần bối cảnh!

---

## 12. Bộ Từ vựng Tiếng Anh Thường Xuyên Xuất hiện trong Đề thi CCAR-P

Khác với [[CCAR-P Glossary - Core Terms|Glossary]] (giải thích khái niệm kỹ thuật), bảng này gom **các từ tiếng Anh phổ thông/học thuật** thường xuất hiện trong đề và đáp án — **hiểu lệch 1 từ này là chọn ngược đáp án ngay!**

### A. Động từ hành động & lệnh hỏi (*Verbs*)

| Từ vựng | Nghĩa chuẩn trong đề CCAR-P | Ngữ cảnh / Bẫy hay gặp |
| :--- | :--- | :--- |
| **`mitigate` / `remediate`** | Giảm thiểu rủi ro / Khắc phục tận gốc | *"Which mitigation targets this failure mode?"* |
| **`address`** | Giải quyết trực diện đúng vấn đề | *"directly address these findings"* (khớp 1–1, loại ý lạc đề) |
| **`isolate`** | Cô lập / Tách riêng | *isolate the root cause* (điều tra); *isolate untrusted content* (bọc XML) |
| **`enforce`** vs. **`instruct`** | **Ép buộc cứng 100%** (Code/Policy) vs. **Nhắc mềm** (Prompt) | Đề đòi *enforce* $\rightarrow$ **KHÔNG** chọn đáp án chỉ *instruct in system prompt* |
| **`override`** | Ghi đè / Gạt bỏ quyết định | Chuyên gia *override* gợi ý AI; dev không thể *override* `managed-settings.json` |
| **`persist`** | Lưu trữ lâu dài xuống DB / đĩa | *persisting validated records to system of record* = **Post-Processing** |
| **`redact` / `scrub` / `tokenize`** | Che / Xóa sạch / Thay bằng mã ẩn danh | Xử lý PII/PHI trước khi gửi model hoặc trước khi ghi log |
| **`abstain`** | Từ chối trả lời khi thiếu căn cứ | *permission to abstain* = cho phép nói *"Tôi không đủ thông tin"* |
| **`retract`** | Thu hồi lại sau khi đã lỡ hiện/gửi | Bẫy Streaming: *retract after display* vẫn vi phạm cấm hiện *"even transiently"* |
| **`waive`** | Miễn trừ nghĩa vụ pháp lý | Bẫy HIPAA: *ZDR does NOT waive BAA obligations* |
| **`supersede`** | Thay thế bản cũ (làm bản cũ hết hiệu lực) | *superseded 2024 policy* (cần tombstone/xóa khỏi vector index); *ADR supersedes* |
| **`deprecate` / `sunset`** | Ngừng hỗ trợ / Khai tử dần | *model deprecation / sunset dates* $\rightarrow$ chạy *6-Step Migration* |
| **`constrain` / `anchor`** | Ràng buộc chặt / Neo cố định | *constrain to source-supported content*; *anchor JSON field names* |
| **`recalibrate`** | Hiệu chỉnh lại cho khớp chuẩn | *recalibrate prompts/thresholds* sau khi soi behavioral shifts của model mới |
| **`surface`** | Đẩy lên / Trả về kết quả truy xuất | *retriever never surfaced the 2026 doc* = lỗi Ingestion/Retrieval |
| **`propagate`** | Truyền tiếp xuyên suốt các tầng | *propagate per-user OAuth identity (OBO)* chống *Confused Deputy* |
| **`attribute`** | Quy kết / Gắn rõ nguồn gốc hoặc chủ thể | *actor attribution* (gắn `user_id` vào log); *version-attributed scoring* |
| **`deter`** | Ngăn chặn / Răn đe | *honeypot audits to deter rubber-stamping* (chống duyệt ẩu HITL) |

### B. Tính từ & Trạng từ "chứa Ràng buộc Cứng / Bẫy" (*Adjectives & Adverbs*)

| Từ vựng                                        | Nghĩa chuẩn                                     | Ý nghĩa khi loại trừ đáp án                                                              |
| :--------------------------------------------- | :---------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **`deterministic`** vs. **`probabilistic`**    | **Tất định 100%** (Code) vs. **Xác suất** (LLM) | Toán, RBAC, PII, HITL gate phải **deterministic**                                        |
| **`transiently`**                              | Thoáng qua (dù chỉ 0.1 giây)                    | *"even transiently"* $\rightarrow$ **CẤM Streaming**, phải Buffer + Post-Check           |
| **`irreversible`** vs. **`reversible`**        | **Không đảo ngược được** vs. Hoàn tác được      | Chuyển tiền, xóa dữ liệu, gửi khách = *irreversible* $\rightarrow$ bắt buộc **HITL**     |
| **`infeasible`**                               | Bất khả thi về quy mô / chi phí                 | *reviewing 100% is infeasible* $\rightarrow$ chọn **Risk-stratified sampling**           |
| **`ephemeral`**                                | Ngắn hạn, dùng 1 lần rồi hủy                    | *ephemeral sandboxed runner* cho `claude -p` trong CI/CD                                 |
| **`immutable`**                                | Bất biến (chỉ ghi thêm, cấm sửa/xóa)            | *immutable audit log*, *immutable constraint header*                                     |
| **`unredacted` / `raw`**                       | Nguyên bản thô, chưa che lọc                    | *raw PII/PHI*, *unredacted prompts* $\rightarrow$ cờ đỏ rò rỉ dữ liệu                    |
| **`untrusted`**                                | Không đáng tin cậy                              | Input user, email, trang web, RAG docs, PR từ fork ngoài                                 |
| **`stale` / `outdated`**                       | Cũ, hết hạn, không còn khớp thực tế             | *stale index / zombie docs* (lỗi Layer 1 Ingestion)                                      |
| **`intermittent`**                             | Chập chờn, thi thoảng mới xảy ra                | *intermittent tool loops* $\rightarrow$ cần **Tail-Based Sampling** (không dùng Head 1%) |
| **`arbitrary`**                                | Tùy ý, không giới hạn                           | *arbitrary bash / code execution* = dấu hiệu **Over-Privileged Tool**                    |
| **`mandatory` / `strict`** vs. **`voluntary`** | **Bắt buộc cứng** vs. **Tự nguyện**             | Yêu cầu bảo mật/OTel không bao giờ chọn phương án *voluntary*                            |
| **`standalone`** / **`portable`**              | Đứng độc lập đủ nghĩa / Di động đa nơi          | *standalone query* (Query Rewriting); *portable* (**Claude Skill**)                      |
| **`parity`**                                   | Sự ngang bằng / Đồng nhất                       | *approval-rate parity ≠ error-rate parity*; *dev/prod parity*                            |
| **`disaggregated` / `sliced by`**              | Tách lát cắt theo từng nhóm nhỏ                 | Phát hiện tụt điểm ở 1 ngôn ngữ/nhóm bị trung bình tổng che giấu                         |

### C. Danh từ chỉ Lỗi, Rủi ro & Hệ quả (*Failure & Risk Nouns*)

| Từ vựng | Nghĩa chuẩn | Ghi chú dễ dịch nhầm |
| :--- | :--- | :--- |
| **`claim`** *(Danh từ!)* | Khẳng định / Thông tin model nêu ra | **Rất hay dịch nhầm thành động từ!** (*claims docs don't support* = thông tin bịa) |
| **`failure mode`** | Dạng lỗi / Kiểu hỏng đặc thù | Đề hỏi trị *this failure mode* $\rightarrow$ trị đúng bản chất lỗi, không trị thời điểm |
| **`blast radius`** | Phạm vi ảnh hưởng / thiệt hại khi nổ lỗi | Luôn thu hẹp bằng Least Privilege, Sandbox, Canary, HITL |
| **`regression`** | Hồi quy / Đi lùi (sửa mới làm hỏng cũ) | Khóa bằng *Regression Suite* chạy tự động trong CI/CD |
| **`drift` / `silent degradation`** | Trôi lệch / Tụt chất lượng âm thầm | API vẫn `HTTP 200` nhưng chất lượng giảm $\rightarrow$ bắt bằng *Eval + OTel* |
| **`truncation`** | Bị cắt cụt giữa chừng | Do chạm trần `max_tokens` (`stop_reason = "max_tokens"`) |
| **`exfiltration` / `egress`** | Tuồn dữ liệu ra ngoài / Luồng mạng đi ra | Chặn bằng *Outbound Tool Allowlist + Egress Filtering* |
| **`confounding`** | Nhiễu biến (đổi nhiều thứ cùng lúc) | Không biết biến nào làm tăng/giảm điểm $\rightarrow$ phải **cô lập 1 biến** |
| **`discrepancy` / `mismatch`** | Sự sai lệch / Không khớp | *0% payout math discrepancies*; *fee figure mismatches DB* |
| **`scope gap`** | Lỗ hổng phạm vi | Hệ thống thiếu dữ liệu/tiêu chí đầu vào cho bài toán thật |
| **`overhead`** | Chi phí / Độ trễ phụ trội | *tool schema overhead* (phình context vì quá nhiều tool MCP) |
| **`residual risk`** | Rủi ro tồn dư (còn lại sau khi giảm thiểu) | Phải công khai trong **ADR** & có *Acceptance Owner* ký duyệt |

### D. Từ nối "Lật kèo & Báo hiệu Bẫy" trong Câu Đề (*Signal Connectors*)

| Từ nối xuất hiện | Tín hiệu cảnh báo ngay lập tức |
| :--- | :--- |
| **`After...` / `During...` / `When...`** *(đầu câu)* | Thường chỉ là **bối cảnh/thời điểm** — đừng để nó dụ chọn đáp án mồi! |
| **`yet` / `however` / `despite` / `even though` / `while`** | **ĐIỂM LẬT KÈO!** Lỗi thật hoặc ràng buộc quyết định gần như luôn nằm **ngay sau** các từ này! |
| **`instead of` / `rather than` / `before adding`** | Đề ép **so sánh 2 hướng** (chọn cái trước, phản biện cái sau). |
| **`never` / `without` / `regardless of` / `even transiently`** | **Hard Constraint** — bất kỳ đáp án nào vi phạm là loại thẳng tay. |
| **`may not` / `probably` / `might`** *(trong ĐÁP ÁN)* | **Cờ đỏ suy diễn ngoài đề** — kiểm tra xem đề có thực sự nói tới không! |
| **`always` / `by default for every` / `guarantees 100%`** *(trong ĐÁP ÁN)* | **Cờ đỏ tuyệt đối hóa** — gần như luôn sai với hệ thống LLM xác suất. |

### E. Từ điển "Từ Đồng nghĩa Khó" (*Đề thi né từ gốc → Dịch ngay về Khái niệm lõi*)

Đề thi CCAR-P thật **hiếm khi viết thẳng từ khóa sách giáo khoa** (như *Hallucination, Bias, HITL, Rubber-Stamping*) mà cố tình diễn giải bằng từ đồng nghĩa học thuật/doanh nghiệp khó hơn. Gặp cột trái $\rightarrow$ dịch ngay sang cột phải:

| Đề thi viết kiểu đồng nghĩa khó *(Paraphrase)*                                                              | Thực chất chính là khái niệm gốc                             |
| :---------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------- |
| `claims source docs don't support` · `ungrounded assertions` · `fabricated details` · `confabulation`       | **Hallucination** *(Ảo giác)*                                |
| `unsupported generalizations about people` · `disparate impact` · `demographic disparity` · `proxy leakage` | **Bias / Fairness Violation** *(Thiên lệch / Định kiến)*     |
| `gives in to a persistent/pushy user` · `defers to user pressure against policy`                            | **Sycophancy** *(A dua / Mềm lòng)*                          |
| `assertive tone despite errors` · `high stated confidence on wrong answers` · `uncalibrated certainty`      | **Overconfidence / Miscalibration** *(Tự tin thái quá)*      |
| `human sign-off` · `analyst approval` · `meaningful human oversight` · `human accountability`               | **HITL** *(Human-in-the-Loop)*                               |
| `approval fatigue` · `perfunctory review` · `uncritical sign-off` · `blind acceptance`                      | **Rubber-Stamping** *(Duyệt ẩu)*                             |
| `programmatic enforcement` · `server-side validation` · `hard limit` · `rule-based gate`                    | **Deterministic Code Guardrail** *(Rào chắn bằng code)*      |
| `adversarial instructions in retrieved content` · `instruction hijacking` · `untrusted payload override`    | **Indirect Prompt Injection** *(Tiêm lệnh gián tiếp)*        |
| `shared service account beyond caller's rights` · `ambient authority` · `privilege escalation via agent`    | **Confused Deputy Problem** *(Đại diện bị lừa)*              |
| `excessive agency` · `broad/wildcard scopes` · `unconstrained tool surface`                                 | **Over-Privileged Tool Config** *(Tool quá quyền)*           |
| `unauthorized outbound transmission` · `unapproved egress` · `leaking data via external calls`              | **Data Exfiltration** *(Tuồn dữ liệu ra ngoài)*              |
| `context dilution` · `payload inflation` · `attention degradation on long turns` · `signal-to-noise drop`   | **Context Bloat / Lost in the Middle** *(Phình ngữ cảnh)*    |
| `rolling summarization` · `structured state condensation` · `history distillation`                          | **Context Compaction** *(Nén lịch sử)*                       |
| `safe fallback` · `reduced-functionality mode` · `non-LLM backup path` · `resilient failover`               | **Graceful Degradation** *(Hạ cấp êm)*                       |
| `synchronized retry burst` · `simultaneous client retries` · `compounding congestion`                       | **Thundering Herd / Retry Storm** *(Cần Backoff + Jitter)*   |
| `unobserved quality decay` · `gradual behavioral shift` · `regression masked by HTTP 200`                   | **Silent Quality Drift** *(Tụt chất lượng âm thầm)*          |
| `bundled changes` · `entangled effects` · `inability to attribute lift`                                     | **Confounding Variables** *(Nhiễu biến — cần cô lập 1 biến)* |
| `brittle tuning` · `memorizing dev examples` · `degrades on unseen/held-out queries`                        | **Prompt Overfitting** *(Học tủ prompt)*                     |
| `superseded records` · `orphaned embeddings` · `unpruned outdated chunks`                                   | **Zombie / Stale Docs** *(Thiếu Tombstoning ở Layer 1)*      |
| `data minimization` · `stripping identifiers pre-inference` · `pseudonymization`                            | **Minimum Necessary / PII-PHI Tokenization** *(HIPAA/GDPR)*  |

---

## 13. Checklist 3 Giây Trước Khi Bấm Submit Mỗi Câu

1. **Đọc lại câu hỏi cuối:** Đề hỏi cái **chặn được** hay cái **bỏ sót**? Hỏi bước **TRƯỚC (`BEFORE`)** hay bước **SAU**?
2. **Kiểm tra dữ kiện gốc:** Đáp án mình chọn có bám thẳng vào dữ kiện đề nêu không, hay đang tự suy diễn (`may not`, `probably`, `sample size`)?
3. **Kiểm tra ghép cặp (với `Choose TWO`):** Hai đáp án đã khớp **1–1** với đúng 2 vế của đề chưa, và đã kiểm tra lại nhãn `A ↔ B` chưa?

---

## Liên kết nhanh
- Hub chính: [[Hub - CCAR-P]]
- Sơ đồ tư duy & 15 Decision Trees: [[CCAR-P Mindmap - Master Tree]]
- Bộ đề tương tác 15 Decision Trees: [[CCAR-P Decision Tree Drill - Set 03 (15 Câu Tương tác)]]
- Thuật ngữ cốt lõi: [[CCAR-P Glossary - Core Terms]]
- Tổng hợp bẫy kiến trúc: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]]
