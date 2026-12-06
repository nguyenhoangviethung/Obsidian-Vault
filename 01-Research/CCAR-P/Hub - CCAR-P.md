---
type: hub
topic: ccar-p
status: in-progress
up: "[[00-Home]]"
created: 2026-11-25
aliases:
  - MOC - CCAR-P 4-Day Sprint
tags:
  - type/hub
  - topic/ccar-p
  - study-plan
  - 4-day-sprint
---

# MOC — CCAR-P 4-Day Intensive Study Sprint

> [!important] Sprint Strategy (7 Domains in 4 Days)
> With only 4 days, **do not copy textbooks word-for-word**. Spend **30% of time learning concepts & terminology**, **50% doing scenario drills & error analysis**, and **20% reviewing your Glossary + Exam Traps**.

---

## 4-Day Schedule (Weighted by Exam Blueprint)

| Day | Focus Domains | Combined Weight | Target Outcome |
| :-: | :--- | :---: | :--- |
| **Day 1** | **D1:** Solution Design & Architecture (17%)<br>**D2:** Models, Prompting & Context Engineering (13%) | **30%** | Master the 5-decision design method, Workflow vs. Agent ladder, model selection, and Prompt Caching. |
| **Day 2** | **D3:** Integration (19%) — *Largest Domain*<br>**D7:** Developer Productivity & Enablement (7%) | **26%** | Master MCP vs. direct API, tool schema design, RAG architecture, AuthN/AuthZ, and operational workflows. |
| **Day 3** | **D4:** Evaluation, Testing & Optimization (16%)<br>**D5:** Governance, Safety & Risk Management (14%) | **30%** | Master golden datasets, CI/CD evals, failure diagnosis (retrieval vs. generation), guardrails outside the model, compliance, and HITL. |
| **Day 4** | **D6:** Stakeholders & Lifecycle (14%)<br>**Full Mock Exam + Mistake Log Review** | **14% + Full Sim** | Master SLOs, stakeholder alignment, change management, plus 1–2 timed mock exams and full trap review. |

---

## Daily Study Loop (Repeat for Every Lesson)

1. **Skim & Decode Terms (10 min):** Read the lesson outline and check unfamiliar terms in [[CCAR-P Glossary - Core Terms]].
2. **Capture Only 3 Things (15 min):** Never rewrite full prose. Record only: *(a) Decision rule*, *(b) Keyword triggers*, *(c) Exam traps*.
3. **Active Drill (15 min):** Answer 2–3 scenario questions immediately without looking at notes; explain *why the wrong options fail*.
4. **Spaced Review (End of Day, 20 min):** Re-read only your [[Mock Exam Mistake Log Template|Mistake Log]] and KeyNotes. (Optional: use audio/TTS to review glossary & traps while commuting or walking—never rely on audio alone for architecture diagrams.)

---

## Vault Navigation

### Domain Notes (`01-Research/CCAR-P/Notes/`)
- [x] [[Domain-1 Solution design & architecture]] (17%)
  - [[Lesson 1.1 - From Business Problem to Claude Solution]]
  - [[Lesson 1.2 - Designing the End-to-End Architecture]]
  - [[Lesson 1.3 - Augmented LLM, Workflow, or Agent]]
  - [[Lesson 1.4 - Multi-Agent Systems and Orchestration]]
  - [[Lesson 1.5 - Decomposing Complex Problems]]
  - [[Lesson 1.6 - Tying Solutions to Business Value]]
- [ ] [[Domain-2 Models, Prompting & Context Engineering]] (13%)
  - [[Lesson 2.1 - Choosing a Claude Model by Trade-Off]]
  - [[Lesson 2.2 - System Prompts, Templates and Guardrails]]
  - [[Lesson 2.3 - Zero-Shot, Few-Shot and Chain-of-Thought]]
  - [[Lesson 2.4 - Context Windows and Token Management]]
  - [[Lesson 2.5 - Reuse with Caching, Modules and Skills]]
- [ ] [[Domain-3 Integration]] (19%)
  - [[Lesson 3.1 - Spotting Over-Privileged Tool Configs]]
  - [[Lesson 3.2 - Auth and Authorization Gaps]]
  - [[Lesson 3.3 - Accuracy vs Latency Trade-Offs]]
  - [[Lesson 3.4 - Observability for Agents at Scale]]
  - [[Lesson 3.5 - RAG Pipelines, Chunking and Indexing]]
  - [[Lesson 3.6 - Choosing a Retrieval Strategy]]
  - [[Lesson 3.7 - MCP, API-CLI or Agent-to-Agent]]
  - [[Lesson 3.8 - Progressive vs Full Context Loading]]
- [ ] [[Domain-4 Evaluation, Testing & Optimization]] (16%)
  - [[Lesson 4.1 - Defining Evaluation Metrics]]
  - [[Lesson 4.2 - Eval Datasets and Test Harnesses]]
  - [[Lesson 4.3 - A-B Tests and Iteration]]
  - [[Lesson 4.4 - Diagnosing Claude System Failures]]
  - [[Lesson 4.5 - Token, Latency and Cost vs Performance]]
  - [[Lesson 4.6 - Monitoring with Logs and Observability]]
- [ ] [[Domain-5 Governance, Safety & Risk]] (14%)
  - [[Lesson 5.1 - Guardrails and Safety Controls]]
  - [[Lesson 5.2 - LLM Risks, Limits and Failure Modes]]
  - [[Lesson 5.3 - Human-in-the-Loop Review]]
  - [[Lesson 5.4 - Compliance - GDPR, HIPAA, FedRAMP]]
  - [[Lesson 5.5 - Bias, Fairness and Transparency]]
- [ ] [[Domain-6 Stakeholders & Lifecycle]] (14%)
  - [[Lesson 6.1 - Structured Discovery and Requirements]]
  - [[Lesson 6.2 - Presenting Decisions and Trade-Offs]]
  - [[Lesson 6.3 - Feedback Loops, Expectations and SLAs]]
  - [[Lesson 6.4 - Architecture Docs and Deployment Guides]]
  - [[Lesson 6.5 - Guiding the Solution Lifecycle]]
- [ ] [[Domain-7 Developer Productivity & Enablement]] (7%)
  - [[Lesson 7.1 - Configuring Claude Code for a Team]]
  - [[Lesson 7.2 - Improving Dev Workflows with AI]]
  - [[Lesson 7.3 - Debugging Claude Code in Operations]]

### Core KeyNotes (`01-Research/CCAR-P/KeyNotes/`)
- [[CCAR-P Mindmap - Master Tree]] — *Sơ đồ tư duy & 15 Decision Trees toàn bộ 7 Domain (1.1 → 7.3)*
- [[CCAR-P Question Types & Answering Playbook]] — *8 dạng câu hỏi CCAR-P, công thức giải & bẫy phòng thi*
- [[CCAR-P Glossary - Core Terms]]

### Practice & Mock Exams (`01-Research/CCAR-P/Practice/`)
- [[CCAR-P Decision Tree Drill - Set 03 (15 Câu Tương tác)]] — *15 câu tương tác checkbox phủ đủ 15 Decision Trees (7 Domains)*
- [[CCAR-P Mock Exam Resources]]
- [[CCAR-P Exam Traps & Anti-Patterns Cheatsheet]]
- [[CCAR-P Sample Questions - Set 01]]
- [[CCAR-P Mock Exam - Full Mini-Test (Set 02 - 14 Câu theo 7 Domain)]]
- [[Mock Exam Mistake Log Template]]

---

## Auto-Tracked Notes (Obsidian Base)

```base
filters:
  and:
    - 'file.hasTag("topic/ccar-p")'
    - 'type != "hub"'
views:
  - type: table
    name: "All CCAR-P Notes"
    groupBy:
      property: type
      direction: ASC
    order:
      - file.name
      - type
      - status
      - up
```
