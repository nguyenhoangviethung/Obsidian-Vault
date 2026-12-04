---
type: keynote
topic: ccar-p
status: done
up: "[[Hub - CCAR-P]]"
created: 2026-12-04
aliases:
  - CCAR-P Mindmap
  - Sơ đồ tư duy CCAR-P
tags:
  - type/keynote
  - topic/ccar-p
  - mindmap
---

# CCAR-P Master Mindmap — Sơ đồ Tư duy Toàn bộ 7 Domain (1.1 → 7.3)

> [!tip] Cách dùng sơ đồ này
> - Đi từ **Gốc (`CCAR-P`) → Domain (1–7) → Bài học (`1.1`–`7.3`) → Bước nhỏ & Kỹ thuật**.
> - Dùng mũi tên thu/mở (**Fold/Unfold**) của Obsidian trên từng nhánh để tự kiểm tra trí nhớ.
> - Gặp **node nào chưa hiểu** → bấm (hoặc `Ctrl + Hover`) trực tiếp vào link `[[Lesson X.Y]]` để tra sâu.

---

## 0. Bản đồ Tổng quan từ Gốc (Overview Map)

```mermaid
flowchart LR
    ROOT["CCAR-P<br/>Claude Certified Architect"]

    ROOT --> D1["D1: Solution Design & Architecture (17%)"]
    ROOT --> D2["D2: Models, Prompting & Context (13%)"]
    ROOT --> D3["D3: Integration (19%)"]
    ROOT --> D4["D4: Evaluation, Testing & Optimization (16%)"]
    ROOT --> D5["D5: Governance, Safety & Risk (14%)"]
    ROOT --> D6["D6: Stakeholders & Lifecycle (14%)"]
    ROOT --> D7["D7: Dev Productivity & Enablement (7%)"]

    D1 --> L1["1.1 Problem→Solution<br/>1.2 End-to-End Arch<br/>1.3 LLM / Workflow / Agent<br/>1.4 Multi-Agent<br/>1.5 Decomposition<br/>1.6 Business Value"]
    D2 --> L2["2.1 Model Selection<br/>2.2 System Prompts & Guardrails<br/>2.3 Zero/Few-Shot & CoT<br/>2.4 Context & Tokens<br/>2.5 Caching, Modules & Skills"]
    D3 --> L3["3.1 Over-Privileged Tools<br/>3.2 AuthN & AuthZ<br/>3.3 Accuracy vs Latency<br/>3.4 Agent Observability<br/>3.5 RAG Ingestion & Chunking<br/>3.6 Retrieval Strategies<br/>3.7 MCP / API-CLI / A2A<br/>3.8 Progressive vs Full Context"]
    D4 --> L4["4.1 Evaluation Metrics<br/>4.2 Eval Datasets & Harness<br/>4.3 A/B Tests & Iteration<br/>4.4 Failure Diagnosis<br/>4.5 Token, Latency & Cost<br/>4.6 Logs & Monitoring"]
    D5 --> L5["5.1 Guardrails & Safety<br/>5.2 LLM Risks & Limits<br/>5.3 Human-in-the-Loop<br/>5.4 Compliance (GDPR/HIPAA/FedRAMP)<br/>5.5 Bias, Fairness & Transparency"]
    D6 --> L6["6.1 Discovery & Requirements<br/>6.2 Presenting Trade-Offs<br/>6.3 Feedback Loops & SLAs<br/>6.4 Docs, ADRs & Runbooks<br/>6.5 Solution Lifecycle & Drift"]
    D7 --> L7["7.1 Team Claude Code Config<br/>7.2 AI Dev Workflows<br/>7.3 Debugging Claude Code Ops"]
```

---

## 1. [[Domain-1 Solution design & architecture|Domain 1 — Solution Design & Architecture (17%)]]

- **[[Lesson 1.1 - From Business Problem to Claude Solution|1.1 From Business Problem to Claude Solution]]**
  - Quy trình 5 quyết định tuần tự
    - Step 1 (`WHY`): Problem Statement — *Baseline · Target · Hard/Soft Constraints · In/Out Scope*
    - Step 2 (`WHAT`): Tách thành các Task độc lập (*One Clear Test*)
    - Step 3 (`WHAT`): Ma trận 4 Chủ sở hữu — *Claude · Deterministic Code · Specialized System · Person (HITL)*
    - Step 4 (`HOW`): Build Path — *Phễu lọc Hard Constraints trước → Tối ưu Soft Preferences sau*
    - Step 5 (`PROOF`): Falsifiable Success Criteria — *Metric + Baseline + Threshold + Scope/Timeframe + Counter-Metrics*
- **[[Lesson 1.2 - Designing the End-to-End Architecture|1.2 Designing the End-to-End Architecture]]**
  - 4 lớp kiểm soát quanh Claude: *Pre-Processing → Orchestration → Claude Inference → Post-Processing*
  - Chọn Execution Mode: *Synchronous (Non-Streaming) · Sync + Streaming (TTFT) · Async Queue · Message Batch API*
  - Reliability Patterns: *Exponential Backoff + Jitter (chống Thundering Herd) · Response Cache & Prompt Caching · Circuit Breaker · Graceful Degradation · External State & Idempotency*
  - Ranh giới cứng: *Pre-processing (Auth/RBAC, PII Redaction) · Post-processing (Schema Validation, Fact/Math Check, Audit Log)*
- **[[Lesson 1.3 - Augmented LLM, Workflow, or Agent|1.3 Augmented LLM, Workflow, or Agent]]**
  - Thang chọn kiến trúc: *Augmented LLM → Deterministic Workflow → Autonomous Agent*
  - 5 Composable Workflow Patterns
    - *Prompt Chaining* (nối tiếp có gate)
    - *Routing* (phân loại rẽ nhánh / chọn model)
    - *Parallelization* (*Sectioning* giảm trễ · *Voting* tăng tin cậy)
    - *Orchestrator–Workers* (chia việc động)
    - *Evaluator–Optimizer* (sinh & chấm lặp)
  - Điều kiện dùng Autonomous Agent (*open-ended, không đoán trước số bước/tool*)
- **[[Lesson 1.4 - Multi-Agent Systems and Orchestration|1.4 Multi-Agent Systems and Orchestration]]**
  - 4 lý do chính đáng dùng Multi-Agent: *Context Bloat · Tool Overload · Privilege Isolation · Parallel Exploration*
  - Topologies: *Coordinator–Subagent (Hierarchical) · Parallel Fan-Out/Fan-In · Explicit Handoff/Router*
  - State Passing: *Structured Contracts (không dump raw chat) · Shared Artifact / Scratchpad*
  - 4 Failure Modes: *Compounded Latency/Cost · Context Drift ("Telephone Game") · Infinite Ping-Pong Loops · Conflicting Writes / Race Conditions*
- **[[Lesson 1.5 - Decomposing Complex Problems|1.5 Decomposing Complex Problems]]**
  - Vấn đề của Mega-Prompt
  - 4 nguyên tắc phân rã: *Single Responsibility · Input/Output JSON Contracts · Failure Domain Isolation · Stage-Specific Model Sizing*
  - Bẫy *Over-Decomposition* (vỡ SLA vì cộng dồn latency)
- **[[Lesson 1.6 - Tying Solutions to Business Value|1.6 Tying Solutions to Business Value]]**
  - Dịch Technical Metrics → Business KPIs (*AHT, Containment, ROI*)
  - True TCO (*Token + Infra + Eval/Labeling + Maintenance + HITL Review*)
  - Ma trận *Build vs. Buy vs. Don't Use an LLM*
  - Triển khai theo pha (*Shadow → Pilot/Canary → Phased Rollout*, cấm Big-Bang)

---

## 2. [[Domain-2 Models, Prompting & Context Engineering|Domain 2 — Models, Prompting & Context Engineering (13%)]]

- **[[Lesson 2.1 - Choosing a Claude Model by Trade-Off|2.1 Choosing a Claude Model by Trade-Off]]**
  - 3 tầng model: *Haiku · Sonnet · Opus*
  - Smart Selection Patterns: *Model Routing · Model Cascading · Right-Sizing per Stage*
  - *Extended Thinking* vs. nâng hạng Model Tier
  - Hard-Constraint Filtering: *Accuracy Floor · Latency SLA · Region Availability · Model Pinning*
- **[[Lesson 2.2 - System Prompts, Templates and Guardrails|2.2 System Prompts, Templates and Guardrails]]**
  - Giải phẫu System Prompt chuẩn Production (*Role · Rules · Output Schema · Fallbacks*)
  - Templates & Trust Boundary Isolation (*XML Tags* cô lập dữ liệu không tin cậy)
  - *Prompt Guardrails* (mềm) vs. *Code Guardrails* (cứng)
- **[[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought|2.3 Zero-Shot, Few-Shot and Chain-of-Thought]]**
  - Thang nâng cấp Prompt: *Zero-Shot → Few-Shot → Chain-of-Thought (CoT) → Extended Thinking*
  - Quy tắc chọn Few-Shot chất lượng cao (*đa dạng, cover edge cases, đúng format*)
  - Khi nào CoT / Extended Thinking giúp ích vs. gây hại (*latency/cost*)
- **[[Lesson 2.4 - Context Windows and Token Management|2.4 Context Windows and Token Management]]**
  - Giới hạn ngữ cảnh lớn: *Lost in the Middle · Latency Inflation · Compounding Token Cost*
  - *Full Context (+ Prompt Caching)* vs. *RAG*
  - 4 chiến lược chống tràn ngữ cảnh: *Sliding Window · Context Compaction (Rolling Summarization) · Tool Output Pruning · Externalized State / Scratchpad*
  - Vị trí đặt dữ liệu trong prompt (*Context Positioning*)
- **[[Lesson 2.5 - Reuse with Caching, Modules and Skills|2.5 Reuse with Caching, Modules and Skills]]**
  - Prompt Caching: *KV-Cache Prefix Match · Thứ tự Tĩnh → Động (`tools → system → messages`) · TTL & Min Tokens*
  - *Prompt Modules* (tái sử dụng & version hóa cấp doanh nghiệp)
  - *Skills & Progressive Disclosure* (nạp playbook theo nhu cầu)

---

## 3. [[Domain-3 Integration|Domain 3 — Integration (19%)]]

- **[[Lesson 3.1 - Spotting Over-Privileged Tool Configs|3.1 Spotting Over-Privileged Tool Configs]]**
  - 6 dấu hiệu quá quyền: *Wildcard Scopes · Arbitrary Execution · Merged Read+Write · Unconstrained Schemas · Default Admin Tools · No Side-Effect Tiering*
  - *Lethal Trifecta* (*Private Data + Untrusted Content + External/Mutating Action*)
  - Kiến trúc thu hẹp Blast Radius: *Least Privilege · Draft-First Pattern · Idempotency & Rate Limits*
- **[[Lesson 3.2 - Auth and Authorization Gaps|3.2 Auth and Authorization Gaps]]**
  - Chuỗi tin cậy: *AuthN (Xác thực) vs. AuthZ (Phân quyền)*
  - *Confused Deputy Problem* (không dùng service account quyền cao chạy thay user thường)
  - RAG Security: *Pre-Retrieval ACL Filtering* (đúng) vs. *Post-Retrieval* (lỗ hổng)
  - Identity & Secret Hygiene (*không truyền token/user_id qua LLM tự điền*)
- **[[Lesson 3.3 - Accuracy vs Latency Trade-Offs|3.3 Accuracy vs Latency Trade-Offs]]**
  - 4 thành phần độ trễ Agent: *Network/Auth · Retrieval/Tool RTT · Prefill (TTFT) · Decode (TPOT)*
  - Thang tối ưu độ trễ không làm tụt chất lượng trước (*Caching → Parallel Tools → Streaming → Routing → Model/Effort Tuning*)
- **[[Lesson 3.4 - Observability for Agents at Scale|3.4 Observability for Agents at Scale]]**
  - 4 trụ cột Observability: *Structured Logs · Distributed Traces · Metrics · Eval Signals*
  - Scaling Telemetry: *Head-Based Sampling* vs. *Tail-Based Sampling*
  - Bảo mật Telemetry (*PII Scrubbing · Async Non-Blocking Export*)
- **[[Lesson 3.5 - RAG Pipelines, Chunking and Indexing|3.5 RAG Pipelines, Chunking and Indexing]]**
  - Pipeline Ingestion → Parsing → Chunking → Embedding → Indexing
  - 5 chiến lược Chunking: *Fixed-Size + Overlap · Recursive/Structure-Aware · Semantic · Hierarchical (Parent-Child / Small-to-Big) · Contextual Retrieval*
  - Indexing Hygiene: *Table/Visual Preservation · Incremental Updates & Tombstoning (chống Zombie Docs) · Embedding Version Pinning (Blue/Green) · Filterable Metadata*
- **[[Lesson 3.6 - Choosing a Retrieval Strategy|3.6 Choosing a Retrieval Strategy]]**
  - 7 chiến lược truy xuất:
    - *Lexical/Sparse (BM25)*
    - *Dense Vector (Semantic)*
    - *Hybrid Search (BM25 + Dense + RRF)*
    - *Two-Stage Reranking (Bi-Encoder → Cross-Encoder)*
    - *Structured SQL / Metadata Filter*
    - *Knowledge Graph / GraphRAG*
    - *Agentic Retrieval*
  - Query Transformation: *Conversational Rewriting · Query Decomposition · HyDE*
- **[[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent|3.7 MCP, API-CLI or Agent-to-Agent]]**
  - 4 mẫu tích hợp: *MCP · Direct API · CLI/Sandboxed Shell · Agent-to-Agent (A2A)*
  - Ranh giới *MCP (Agent ↔ Tools/Data — chiều dọc)* vs. *A2A (Agent ↔ Agent — chiều ngang)*
- **[[Lesson 3.8 - Progressive vs Full Context Loading|3.8 Progressive vs Full Context Loading]]**
  - So sánh *Full Context* vs. *Progressive Loading* vs. *Hybrid*
  - Cơ chế nạp 3 tầng (*Progressive Disclosure: Index/Metadata → Summaries → On-Demand Full Content*)

---

## 4. [[Domain-4 Evaluation, Testing & Optimization|Domain 4 — Evaluation, Testing & Optimization (16%)]]

- **[[Lesson 4.1 - Defining Evaluation Metrics|4.1 Defining Evaluation Metrics]]**
  - 4 trụ cột chỉ số: *Task Quality/Correctness · Faithfulness/Groundedness · Operational Efficiency · Safety/Compliance*
  - 3 tầng chấm điểm (*Grader Hierarchy*): *Code-Based (Deterministic) → Model-Based (LLM-as-a-Judge) → Human SME Review*
  - Chống thiên kiến *LLM-as-a-Judge*: *Anchored Rubrics · CoT-First · Position/Verbosity Bias Mitigation · Human Calibration Gate*
  - Metrics đặc thù theo Workload (*RAG · Classification · Agents/Tool Use*)
- **[[Lesson 4.2 - Eval Datasets and Test Harnesses|4.2 Eval Datasets and Test Harnesses]]**
  - Golden Dataset: *Dev Set* vs. *Held-Out Test Set* (chống Prompt Overfitting)
  - Nguồn dữ liệu: *Real Production Logs* vs. *Synthetic Data*
  - Automated Test Harness & CI/CD Regression Gates
- **[[Lesson 4.3 - A-B Tests and Iteration|4.3 A/B Tests and Iteration]]**
  - Luồng phát hành an toàn: *Offline Golden Eval → Shadow Mode → Canary Rollout → Live A/B Test*
  - 5 kỷ luật A/B Test: *Single-Variable Isolation (tránh Confounding) · Sticky User/Session Bucketing · Pre-Sized Sample (No Peeking) · Guardrail Metrics · Versioned Config Rollback*
- **[[Lesson 4.4 - Diagnosing Claude System Failures|4.4 Diagnosing Claude System Failures]]**
  - 5 tầng lỗi: *Ingestion → Retrieval (RAG) → Context/Prompt Assembly → Generation/Reasoning → Tool Use/Orchestration*
  - Triage khoanh vùng nguyên nhân gốc (*Retrieval vs. Generation*)
  - Error Analysis: *Open Coding → Axial Coding → Pareto 80/20 (Frequency × Severity) → Regression Lock*
- **[[Lesson 4.5 - Token, Latency and Cost vs Performance|4.5 Token, Latency and Cost vs Performance]]**
  - Token Economics: *Output Token Asymmetry · Prompt Caching · Message Batches API*
  - Latency Anatomy: *TTFT · TPOT/ITL · Tool RTT · Perceived Latency · P95/P99 Tail Latency*
  - Thang tối ưu theo mức rủi ro (*Zero-risk → Low-risk → Quality-trade-off*) & Bắt kẻ đốt tiền ẩn
- **[[Lesson 4.6 - Monitoring with Logs and Observability|4.6 Monitoring with Logs and Observability]]**
  - LLM Distributed Trace (*OpenTelemetry Standard*)
  - Continuous Improvement Flywheel (*Production Failures → Golden Set*)
  - Alerting & Drift Detection · Privacy-Safe Logging

---

## 5. [[Domain-5 Governance, Safety & Risk|Domain 5 — Governance, Safety & Risk (14%)]]

- **[[Lesson 5.1 - Guardrails and Safety Controls|5.1 Guardrails and Safety Controls]]**
  - Phòng thủ 4 lớp (*Defense-in-Depth*): *Input Guardrails · Model/Prompt Controls · Tool/Execution Gates · Output Guardrails*
  - Cơ chế thực thi: *Deterministic Code/Regex/RBAC · Dedicated ML Classifiers · LLM-as-a-Judge · Prompt Instructions*
  - Vận hành Guardrail: *Fail-Closed vs. Fail-Open · Rollout (Shadow → Canary → Enforce) · Streaming Latency Budget*
- **[[Lesson 5.2 - LLM Risks, Limits and Failure Modes|5.2 LLM Risks, Limits and Failure Modes]]**
  - Rủi ro cốt lõi: *Hallucination (Extrinsic/Intrinsic) · Sycophancy · Overconfidence · Indirect Prompt Injection · Excessive Agency · Data Exfiltration · Agentic Loops*
  - Giới hạn cố hữu cần tách sang Code: *Exact Math/Tax · Real-Time State · Exact Lookup/Dedup · AuthZ Enforcement*
- **[[Lesson 5.3 - Human-in-the-Loop Review|5.3 Human-in-the-Loop Review]]**
  - Thang 4 cấp độ tự chủ & điểm đặt cổng HITL (*Risk-Tiered Autonomy*)
  - Thiết kế HITL hiệu quả: *Actionable Evidence Package · Structured Outcomes · SLA Timeout Escalation · Immutable Audit Trail*
  - 5 biện pháp chống duyệt ẩu (*Anti-Rubber-Stamping*): *High-Signal Queue · Honeypot/Seeded-Error Audits · Reviewer Metrics · Anti-Anchoring · Feedback Flywheel*
- **[[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP|5.4 Compliance — GDPR, HIPAA, FedRAMP]]**
  - Kênh triển khai theo tuân thủ: *Anthropic Direct API (ZDR/BAA) · AWS Bedrock · Google Vertex AI (VPC/Data Residency)*
  - Yêu cầu đặc thù: *GDPR (EU Residency, Right to Erasure) · HIPAA (PHI, BAA) · FedRAMP (GovCloud)*
  - Giải nghịch lý *Auditability vs. Privacy* (*Tokenization/Pseudonymization + Crypto-Shredding*)
- **[[Lesson 5.5 - Bias, Fairness and Transparency|5.5 Bias, Fairness and Transparency]]**
  - Nguồn thiên lệch & *Proxy Variable Trap*
  - Đo lường & giảm thiểu: *Disaggregated Evals · Counterfactual Testing · Blinded Attributes*
  - Minh bạch & *Unfaithful CoT Trap* (*CoT không phải giải thích nhân quả thực sự*) · 3 trụ cột Transparency (*AI Disclosure · Grounded Citations · Limitation Notice*)

---

## 6. [[Domain-6 Stakeholders & Lifecycle|Domain 6 — Stakeholders & Lifecycle (14%)]]

- **[[Lesson 6.1 - Structured Discovery and Requirements|6.1 Structured Discovery and Requirements]]**
  - Stakeholder Mapping & *Hidden Veto Holders* (Legal, InfoSec, Compliance) · *RACI Map*
  - Quy trình Discovery 5 bước
  - *Functional (FR)* vs. *Non-Functional Requirements (NFR)* · Hóa giải xung đột & chặn *Scope Creep*
- **[[Lesson 6.2 - Presenting Decisions and Trade-Offs|6.2 Presenting Decisions and Trade-Offs]]**
  - Giao tiếp theo 4 nhóm đối tượng (*Execs · Legal/Risk · Product · Engineering*)
  - *Options & Trade-Off Matrix*
  - Truyền đạt tính xác suất → Xây dựng *Calibrated Trust* (không hứa 100%)
- **[[Lesson 6.3 - Feedback Loops, Expectations and SLAs|6.3 Feedback Loops, Expectations and SLAs]]**
  - *SLI → SLO → SLA & Error Budgets* (từ chối SLA bất khả thi như 0% hallucination)
  - *Closed-Loop Feedback Pipeline*: *Implicit Signals* (edit, retry, abandon) + *Explicit Signals* (thumbs, ratings)
  - Quản lý kỳ vọng: tránh *Automation Bias* (tin mù quáng) & *Algorithm Aversion* (bỏ dùng sau 1 lỗi)
- **[[Lesson 6.4 - Architecture Docs and Deployment Guides|6.4 Architecture Docs and Deployment Guides]]**
  - Bộ 4 tài liệu sống còn: *ADR · System & Trust-Boundary Blueprint · Deployment & Rollback Guide · AI Incident Runbook*
  - Cấu trúc *ADR* (*Context · Decision · Rejected Alternatives · Residual Risks · Revisit Triggers*)
  - Chuẩn bàn giao SRE (*ORR*): *Model Pinning · Version Lock · 3 AM Runbook Scenarios*
- **[[Lesson 6.5 - Guiding the Solution Lifecycle|6.5 Guiding the Solution Lifecycle]]**
  - *6-Step Model Migration Playbook* (xử lý Model Deprecation an toàn)
  - 4 dạng Day-2 Drift: *Data/Knowledge Drift · Input/Distribution Drift · Behavioral/Prompt Drift · Business/Value Drift*
  - Mở rộng có kiểm soát (*Controlled Expansion*) & Khai tử đúng chuẩn (*Graceful Sunsetting*: Notice · Audit Archival · PII Purge · Revoke Keys)

---

## 7. [[Domain-7 Developer Productivity & Enablement|Domain 7 — Developer Productivity & Enablement (7%)]]

- **[[Lesson 7.1 - Configuring Claude Code for a Team|7.1 Configuring Claude Code for a Team]]**
  - Phân tầng `CLAUDE.md` & thứ tự ưu tiên (*Enterprise → User → Repo → Subdirectory*)
  - Luật vàng: *`CLAUDE.md` (Probabilistic / Khuyến nghị)* vs. *Deterministic Hooks (Bắt buộc 100%)* · *Lifecycle Hook Events & Exit Codes*
  - Bảo mật Team: *Permission Modes · Sandboxing · Shared `.mcp.json`*
- **[[Lesson 7.2 - Improving Dev Workflows with AI|7.2 Improving Dev Workflows with AI]]**
  - Vòng lặp tin cậy cao: *Explore → Plan (Plan Mode) → Implement → Verify (Close the Loop)*
  - Ma trận chọn công cụ mở rộng: *`CLAUDE.md` · Custom Slash Commands · Skills · Subagents · Hooks · MCP Servers*
  - *Subagents* (*Read-Only Explorer · Independent Reviewer*)
  - Tăng tốc song song: *Git Worktrees* · *Headless CI/CD (`claude -p`)*
- **[[Lesson 7.3 - Debugging Claude Code in Operations|7.3 Debugging Claude Code in Operations]]**
  - Lưu đồ khoanh vùng sự cố 5 tầng
  - 5 Failure Modes vận hành:
    - *FM1:* Context Bloat & Tool Schema Overhead
    - *FM2:* Hook Failures & Latency Bottlenecks
    - *FM3:* MCP Transport, Schema & Auth Errors
    - *FM4:* Runaway Tool Loops & Non-Converging Agents
    - *FM5:* Token, Cost & Operational Telemetry (*OTel*)

---

## Liên kết nhanh
- Hub chính: [[Hub - CCAR-P]]
- Thuật ngữ cốt lõi: [[CCAR-P Glossary - Core Terms]]
- Tổng hợp bẫy thi: [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]]
