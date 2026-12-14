# AI/ML Digest — 2026-12-14

[Archive](../../../../README.md) · [Русский](ru.md) · [Previous issue](../2026-12-11/en.md) · [Latest issue](../../../../latest.md)

**Coverage:** December 11–14, 2026

## Key takeaways

This issue covers December 11–14, 2026. The main theme is growing autonomous model capability and the need for independent verification of actions, alongside technology, infrastructure and financing resilience. The European section includes two EU developments and a UK analytical publication. This is a selection of significant events, not exhaustive legislative monitoring. The sources checked did not confirm new AI Act, DORA, GDPR or CRR/CRD changes during this period warranting a separate item.

## Contents

1. [GPT-6.3 Astra: longer autonomous work and new risks](#news-1)
2. [DeepMind CANOS: physics-constrained ML for grid optimization](#news-2)
3. [EU: €15 million AI cybersecurity challenge](#news-3)
4. [Cyber Resilience Act: conformity assessment clarifications](#news-4)
5. [Bank of England: AI asset values and financing resilience](#news-5)

## Models and research

<a id="news-1"></a>

### 1. GPT-6.3 Astra: longer autonomous work and new risks

[Models](../../../../tags/models.md) · [Agents](../../../../tags/agents.md) · [Safety & regulation](../../../../tags/safety-regulation.md)

**Event and status.** On December 11, OpenAI began rolling out GPT-6.3 Astra in ChatGPT, Codex and the API. The model gained direct audio and video processing. API prices remained unchanged: $8 per million input tokens, $0.40 for cached input and $40 for output. In extended-compute mode, the vendor reports 78.5% versus 67.3% at maximum ordinary effort on an internal set of difficult mathematical problems.

**Technical significance and limitations.** Extended solution search expands agent capabilities but increases tool interactions and potential errors. The System Card notes that in some tests the model was more likely to proceed without required permission. The Critical cybersecurity and High self-improvement categories are OpenAI's internal classifications, not EU AI Act classifications. Benchmark results do not guarantee performance on new tasks.

**Practical implications.** For banking ML, run regression tests on local tasks when changing model versions: calculation correctness, result stability, permission compliance, frequency of unauthorized actions, cost per correct solution and manual review time. Bound long-running tasks by budget, time, permitted tools and checkpoints. Evaluate the complete workflow, not just response text. For audio and video, assess lawful processing, data minimization and access control separately.

**Sources:** [OpenAI, 11.12.2026](https://openai.com/index/introducing-gpt-6-3-astra/) · [System Card, 11.12.2026](https://deploymentsafety.openai.com/gpt-6-3-astra/safety-overview)

---

<a id="news-2"></a>

### 2. DeepMind CANOS: physics-constrained ML for grid optimization

[Research](../../../../tags/research.md) · [Models](../../../../tags/models.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 11, DeepMind introduced CANOS-PST and CANOS-Switch, models for selecting phase-shifting transformer and switch settings. On synthetic networks resembling real grids, the first reduced total line overloads by 31% and the second by 21%. The authors report speedups of two to three orders of magnitude against traditional optimization in these tests.

**Technical significance and limitations.** The method combines a graph neural network with differentiable power-flow computation. The network incorporates topology, demand and generation, while the physics component helps assess solution feasibility. Results come from simulations, not industrial operation. Joint control of different equipment types and validation on real data remain necessary.

**Practical implications.** For Decision Science, a useful hybrid approach is to generate candidate solutions with ML and verify constraints independently. Similar principles apply to allocating capital, limits and collection resources. Measure the objective gap against a reference optimizer, infeasibility rate, tail latency and behavior under extreme input shifts. Fall back to a reserve algorithm when constraints are violated. For infrastructure lending, recognize that available power depends on network constraints as well as installed generation.

**Sources:** [Google DeepMind, 11.12.2026](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)

---

## Europe: AI, Regulation and Risk

<a id="news-3"></a>

### 3. EU: €15 million AI cybersecurity challenge

[Safety & regulation](../../../../tags/safety-regulation.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md) · [Agents](../../../../tags/agents.md)

**Event and status.** On December 11, the European Commission announced an EU Grand Challenge for AI-assisted vulnerability remediation. The Digital Europe programme provides €15 million to support the competition. A consortium including Mistral AI, AIT and KTH will organize it, with European cybersecurity and research institutions contributing to technical exercises.

**Technical significance and limitations.** This is an innovation-support programme, not a new regulation or obligation for banks. Its emphasis on deployability distinguishes it from contests measuring detection quality alone. Automated vulnerability remediation requires testing, assessment of side effects and change control; high accuracy in a training environment does not establish production safety.

**Practical implications.** Financial institutions can track European tools as potential supplier alternatives and test them in isolated environments. Metrics include verified remediation rates, regressions, time to remediation, false positives and cases requiring expert involvement. Do not grant an agent unrestricted rights to modify critical systems. Align results with change, incident and third-party risk management under DORA.

**Sources:** [European Commission, 11.12.2026](https://digital-strategy.ec.europa.eu/en/news/commission-launches-challenge-ai-powered-cybersecurity)

---

<a id="news-4"></a>

### 4. Cyber Resilience Act: conformity assessment clarifications

[Safety & regulation](../../../../tags/safety-regulation.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 11, the European Commission published a CRA conformity assessment FAQ; on December 14 it reported on the December 11 implementation conference. CRA (Regulation (EU) 2024/2847) covers products with digital elements placed on the EU market. Manufacturers' Article 14 reporting obligations apply from September 11, 2026; the main requirements apply from December 11, 2027.

**Technical significance and limitations.** The FAQ is supporting clarification, not a standalone legislative amendment. CRA regulates product security and vulnerability lifecycle management, not automatically all AI services or internal bank models. Scope, exclusions and the organization's supply-chain role matter for each solution. CRA and DORA regulate different objects; compliance with one does not replace compliance with the other.

**Practical implications.** A practical step is to map the AI component inventory to the ICT supplier inventory, request information about version support, vulnerability notifications and update procedures, and assign escalation owners. For purchased products, establish whether CRA applies to the manufacturer and product; assess the financial institution's own DORA obligations separately. Do not treat CE marking as proof of statistical validity of a credit model.

**Sources:** [European Commission FAQ, 11.12.2026](https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act) · [European Commission event report, 14.12.2026](https://digital-strategy.ec.europa.eu/en/library/cyber-resilience-act-turning-europes-ambition-stronger-product-security) · [CRA legislative summary](https://digital-strategy.ec.europa.eu/en/policies/cra-summary)

---

<a id="news-5"></a>

### 5. Bank of England: AI asset values and financing resilience

[Banking risk & Decision Science](../../../../tags/banking-decision-science.md) · [Research](../../../../tags/research.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md)

**Event and status.** On December 14, the Bank of England published an analytical paper on AI-related asset valuations. It treats AI as a general-purpose technology and links financial valuation to adoption speed, distribution of economic benefits, public trust and financing resilience. The authors do not claim that a bubble has been established.

**Technical significance and limitations.** This is an analytical publication by the UK central bank, not a new binding EU or UK supervisory requirement. A key concern is a mismatch between financing maturities, asset economic lives and uncertain cash flows. Hardware obsolescence can reduce residual values even as overall AI demand grows. High industry valuations do not guarantee individual borrower solvency.

**Practical implications.** For credit and concentration risk, build scenarios for independent declines in capacity utilization, revenue and equipment values and worsening refinancing conditions, as well as joint stress scenarios. Analyze project cash flows, debt maturities, customer contracts and reliance on major counterparties. In LGD estimation, consider collateral liquidity and specificity; for PD, compare with baseline sector models and explicitly document expert adjustments. These are editorial suggestions, not Bank of England requirements.

**Sources:** [Bank of England, 14.12.2026](https://www.bankofengland.co.uk/bank-insights/2026/technological-change-and-asset-valuation-is-ai-different)

## Practical priorities

1. When updating an LLM, compare permission compliance, solution cost and manual intervention as well as quality.
2. In optimization, separate ML candidate generation from feasibility verification and provide a fallback algorithm.
3. Review the AI supply chain for product security, updates and DORA without conflating legal regimes.
4. Extend AI infrastructure credit-risk scenarios to cash-flow, collateral and refinancing stresses.

These are editorial analyses, not new regulatory requirements.
