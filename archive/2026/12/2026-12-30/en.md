# AI/ML Digest — 2026-12-30

[Archive](../../../../README.md) · [Русский](ru.md) · [Previous issue](../2026-12-14/en.md) · [Latest issue](../../../../latest.md)

**Coverage:** December 15–30, 2026

## Key takeaways

Catch-up issue following a publication gap: six verified items. The main theme is independent assessment of AI quality and control, including infrastructure dependencies and overfitting during automated optimization. This is a selective review, not exhaustive legislative monitoring. No new GDPR or CRR/CRD changes are confirmed in this issue.

## Contents

1. [DORA: critical providers and first joint appeal decision](#news-1)
2. [EU: expert opinion on AI self-improvement](#news-2)
3. [Mistral 5 Nano and Flash: economics of European models](#news-3)
4. [Gemini Decision 2: probabilistic interface](#news-4)
5. [METR: independent assessment of agent control and behavior](#news-5)
6. [RSIBench: agent harness self-optimization and overfitting](#news-6)

## Europe: AI, Regulation and Risk

<a id="news-1"></a>

### 1. DORA: critical providers and first joint appeal decision

[Safety & regulation](../../../../tags/safety-regulation.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md)

**Event and status.** On December 16, European supervisory authorities announced a list of 19 critical ICT providers. From 2027, designated legal entities within Oracle and Digital Realty change. On December 22, the joint Board of Appeal announced dismissal of InterXion’s appeal against the 2025 decision.

**Technical significance and limitations.** This implements existing DORA, rather than introducing a new regulation. The appeal concerned classification of data-centre services and the criticality assessment methodology; the decision was upheld. Critical-provider designation does not certify the safety of its AI products.

**Practical implications (editorial analysis).** EU banks, insurers and other financial entities should map ICT service registers to AI dependencies, including clouds and subcontractors. Assess correlated service failures, switching time and tested recovery capability. Model diversification without infrastructure diversification may not reduce concentration risk.

**Primary sources:** [Source 1](https://www.eba.europa.eu/publications-and-media/press-releases/eba-eiopa-and-esma-designate-19-ict-third-party-providers-critical-based-their-2026-dora-designation) · [Source 2](https://www.eba.europa.eu/publications-and-media/press-releases/joint-board-appeal-dismisses-interxion-headquarters-bvs-appeal-against-esas-dora-designation)

---

<a id="news-2"></a>

### 2. EU: expert opinion on AI self-improvement

[Safety & regulation](../../../../tags/safety-regulation.md) · [Research](../../../../tags/research.md) · [Agents](../../../../tags/agents.md)

**Event and status.** On December 17, the independent EU scientific panel published an opinion on AI R&D automation and recursive self-improvement. Whether this development is feasible in 2027–2028 remains uncertain.

**Technical significance and limitations.** The document considers the risk of reduced human oversight of successor-model development. It is an expert assessment, not an AI Act amendment or a new compliance deadline.

**Practical implications (editorial analysis).** In regulated ML, separate development, validation and approval. Automatically proposed changes should undergo independent tests and be recorded in version logs. Do not treat an agent’s report as sufficient evidence of the quality of its own work.

**Primary sources:** [Source 1](https://digital-strategy.ec.europa.eu/en/library/eu-ai-scientific-panel-publishes-opinion-ai-rd-automation-and-recursive-self-improvement)

---

## Models and infrastructure

<a id="news-3"></a>

### 3. Mistral 5 Nano and Flash: economics of European models

[Models](../../../../tags/models.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md) · [Agents](../../../../tags/agents.md)

**Event and status.** On December 17, Mistral introduced two MoE models in Public Preview, jointly pretrained with NVIDIA. Nano has 95 billion parameters (6.7 billion active), Flash 422 billion (24.1 billion active). Prices per million input/output tokens are $0.105/$0.30 and $0.21/$0.60 respectively.

**Technical significance and limitations.** Both support text and images, context up to one million tokens, function calling and structured output. Sparse activation reduces computation per token, but weight storage and inter-device communication remain costs. Weights are available under a specific Mistral license; this is not unconditional permission for all commercial use.

**Practical implications (editorial analysis).** Compare local hosting and APIs by total cost per successful operation, including memory, latency, retries and human review. Check licensing and actual infrastructure dependencies before procurement. Preview status should not automatically be considered production-ready for critical processes.

**Primary sources:** [Source 1](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview/)

---

<a id="news-4"></a>

### 4. Gemini Decision 2: probabilistic interface

[Models](../../../../tags/models.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 15, Google released Gemini Decision 2 to score predefined answer options using text, images, audio, video and PDFs. The stated price is $0.10 per million input tokens with no output fee. Access is through AI Studio and public preview for business.

**Technical significance and limitations.** Instead of generating free text, the model returns probability scores. This is convenient for classification, but probabilistic output does not establish calibration, robustness to population shifts or causal interpretation.

**Practical implications (editorial analysis).** Check Brier score, log loss, ROC-AUC and calibration curves on independent temporal samples. Compare against logistic regression and boosting, assess prompt sensitivity and economic error costs. Do not interpret an LLM score as a validated PD without defining the event, horizon and separate validation.

**Primary sources:** [Source 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

---

## Research and control

<a id="news-5"></a>

### 5. METR: independent assessment of agent control and behavior

[Research](../../../../tags/research.md) · [Agents](../../../../tags/agents.md) · [Safety & regulation](../../../../tags/safety-regulation.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 22, METR published two reports assessing Anthropic’s internal systems. The control study covered October 8–December 11. Authors identified substantial gaps in preventive and retrospective monitoring. A separate behavioral assessment considers serious risks plausible, but evidence is not decisive.

**Technical significance and limitations.** Distinguish ability to undermine control from propensity to do so. Researchers did not demonstrate a complete covert sabotage scenario; conclusions are limited to the studied environment and period. Anthropic researchers dispute the assessments of dangerous-behavior likelihood.

**Practical implications (editorial analysis).** For banking agents, use least privilege, independent log storage and immutable data versions. Test control effectiveness experimentally rather than relying only on documentation. Measure violation frequency, detection probability and potential impact separately. Do not generalize findings directly to all models.

**Primary sources:** [Source 1](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) · [Source 2](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/?v=20261223)

---

<a id="news-6"></a>

### 6. RSIBench: agent harness self-optimization and overfitting

[Research](../../../../tags/research.md) · [Agents](../../../../tags/agents.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 24, the RSIBench preprint was submitted. Seven models were evaluated on 100 tasks across four domains. Agents modified their own software harness with fixed model weights; changes were selected on training tasks. On held-out tasks Claude Opus 5 gained 8.33 percentage points, GPT-5.5 gained 0.55 points; the latter lost 8.33 points on science tasks.

**Technical significance and limitations.** This studies harness optimization, not proof of recursive weight improvement or unlimited intelligence growth. The gap between training and held-out results illustrates adaptive overfitting risk. A preprint does not imply completed peer review.

**Practical implications (editorial analysis).** For automated ML development, reserve a sealed test set not used by the agent to select changes. When repeatedly consulting the test set, use a fresh independent set. Evaluate confidence intervals for paired differences and transfer across segments; account for search cost and number of attempts.

**Primary sources:** [Source 1](https://arxiv.org/abs/2612.41450)

---
