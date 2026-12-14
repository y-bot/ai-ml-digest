# AI/ML Digest — 2026-12-11

[Archive](../../../../README.md) · [Русский](ru.md) · [Latest issue](../../../../latest.md) · [Next issue](../2026-12-14/en.md)

**Coverage:** 7–10 December 2026

## Key takeaways

The week's main theme is the shift from individual model quality to system-wide quality: governed context, computational efficiency, causal evaluation of benefits and operational resilience. This issue covers selected significant verified events from December 7–10; it is not an exhaustive review.

## Contents

1. [Ai2: preliminary results for the next Olmo](#news-1)
2. [Gemini agent: enterprise agents and model choice](#news-2)
3. [Databricks Genie for Financial Services: banking data semantics](#news-3)
4. [Anthropic RCT: more projects started, but not more papers](#news-4)
5. [ECB: banking cyber resilience in the AI era](#news-5)
6. [Cohere Transcribe 2: open weights for speech recognition](#news-6)

<a id="news-1"></a>

## 1. Ai2: preliminary results for the next Olmo

[Models](../../../../tags/models.md) · [Research](../../../../tags/research.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md)

**Event and status.** On December 10, Ai2 presented interim training results for the next Olmo at NeurIPS. The MoE model has 72.6 billion parameters, with 4.1 billion active per token. Ai2 reports that pretraining on 14 trillion tokens took 17.8 days on 3,072 TPU v4 chips; preliminary evaluations match or exceed Olmo 3 32B with roughly 70% less training compute.

**Technical significance and limitations.** In MoE, a router selects a subset of experts for each token. This reduces active computation but does not eliminate weight storage, inter-device communication or load balancing costs. The reported 70% concerns training in a specific comparison, not total cost of ownership. These are early results, not confirmation of full release availability.

**Practical implications.** For banking ML, open models may facilitate reproducibility and version control. Compare local task quality, cost per successful operation, p95 latency, memory consumption and robustness to data shift rather than parameter count. Do not extrapolate language benchmark results to PD or LGD estimation without separate validation.

**Primary source:** [Ai2, 10.12.2026](https://allenai.org/blog/google-cloud-neurips)

---

<a id="news-2"></a>

## 2. Gemini agent: enterprise agents and model choice

[Agents](../../../../tags/agents.md) · [Models](../../../../tags/models.md)

**Event and status.** On December 9, Google announced global expansion of access to Gemini agent for businesses. It connects multistep tasks to enterprise applications and data. Specialized minis and queries against Databricks and Snowflake are in preview. Administrators can enable Claude Opus 5.5 and Sonnet 5.5; OpenAI model support in preview was announced for the following week, not as an already available feature.

**Technical significance and limitations.** The technical shift is the separation of orchestration, context and permissions from LLM selection. An agent's identity becomes an access-management object in its own right. Switching models does not guarantee portable behavior: tool calls, output formats, refusal policies and latency may change.

**Practical implications.** A sensible risk-team pilot is a read-only agent compiling a portfolio monitoring report. Grant least privilege, pin model and tool versions, preserve data provenance, test instruction injection and require approval before changes. Compare models on identical tasks, including erroneous actions rather than response completeness alone.

**Primary source:** [Google, 09.12.2026](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)

---

<a id="news-3"></a>

## 3. Databricks Genie for Financial Services: banking data semantics

[Agents](../../../../tags/agents.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 10, Databricks announced Genie for Financial Services, an industry-specific offering. Its Context Engines combine agents with domain ontologies, metric definitions and benchmark questions mapped to an institution's own data. This is a vendor product announcement, not proof of accuracy at every bank.

**Technical significance and limitations.** The key idea is to reduce semantic errors: identical metric names may refer to different aggregation rules, currencies, dates and scopes. A semantic layer can constrain free-form SQL generation and point to approved definitions. But a faulty ontology or incorrect table mapping can systematically distort even syntactically valid results.

**Practical implications.** A practical test is to assemble gold-standard questions on EAD, NPL, rating migrations and vintages, including ambiguous snapshot dates and missing data. Measure numerical accuracy, denominator correctness, completeness of source references, ability to abstain and remediation cost. For credit decisions, retain independent calculations, change control and involvement of an accountable specialist.

**Primary source:** [Databricks, 10.12.2026](https://www.databricks.com/blog/genie-for-financial-services)

---

<a id="news-4"></a>

## 4. Anthropic RCT: more projects started, but not more papers

[Research](../../../../tags/research.md) · [Agents](../../../../tags/agents.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md)

**Event and status.** On December 7, Anthropic published results of an experiment on coding agents in social science. In March 2026, 400 researchers without prior coding-agent adoption were randomly offered Claude Code for two months; 560 were assigned to the control group. After six months, the treatment group had started 14% more empirical projects but had not submitted or posted more papers. Automated LLM grading also showed no improvement in quality.

**Technical significance and limitations.** Randomization helps separate the effect of offering access from early-user self-selection. However, the effect of assignment is not the effect of intensive use; failure to detect an effect does not establish its absence. Self-reports, the social-science sample, limited horizon and automated quality grading constrain generalizability. The authors are affiliated with the tool provider.

**Practical implications.** For Decision Science, this argues for measuring final outcomes rather than code volume. In a pilot, compare randomized teams or tasks and preregister metrics and follow-up: time to a validated decision, error frequency, reproducibility, independent review and unfinished work. Measure the ITT effect and actual usage separately, without substituting correlation for causal inference.

**Primary source:** [Anthropic, 07.12.2026](https://www.anthropic.com/research/social-science-rct)

---

<a id="news-5"></a>

## 5. ECB: banking cyber resilience in the AI era

[Safety & regulation](../../../../tags/safety-regulation.md) · [Banking risk & Decision Science](../../../../tags/banking-decision-science.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md)

**Event and status.** On December 9, an ECB Banking Supervision speech discussed AI-related threats, third-party dependencies and preparation for post-quantum cryptography. In an interview published on December 10, the ECB reported receiving action plans from all directly supervised banks, covering cybersecurity, investment, staffing and AI-related IT risks.

**Technical significance and limitations.** This is a supervisory signal, not a new legal rule. DORA already establishes an operational resilience framework. AI can accelerate vulnerability discovery while also assisting defenders; a demonstration of a new capability does not mean all current cryptography is compromised. Migration to post-quantum algorithms requires inventory, interoperability and lifecycle planning.

**Practical implications.** Suggested analytical actions: map critical AI dependencies, assess vendor concentration and simultaneous failure scenarios, and test recovery, segmentation and fallback processes without LLMs. For operational risk, estimate loss ranges and outage duration rather than treating point probabilities for rare incidents as reliable. For cryptography, inventory assets and assess migration readiness.

**Primary source:** [ECB Banking Supervision, 09.12.2026](https://www.bankingsupervision.europa.eu/press/speeches/date/2026/html/ssm.sp261209~f9285d8a10.en.html) · [ECB, 10.12.2026](https://www.bankingsupervision.europa.eu/press/interviews/date/2026/html/ssm.in261209~4b3031feee.ga.html)

---

<a id="news-6"></a>

## 6. Cohere Transcribe 2: open weights for speech recognition

[Models](../../../../tags/models.md) · [Infrastructure & AI economics](../../../../tags/infrastructure-economics.md)

**Event and status.** On December 7, Cohere introduced Transcribe 2 (2 billion parameters) and Nano (450 million). Both use a Conformer-based encoder-decoder; support for 14 languages is reported. In the vendor's CHiME-6 tests, WER was 13.26% for Transcribe 2 and 14.92% for Nano versus 20.29% for Whisper large-v3. These results concern a specific test and are not an independent comparison across all settings.

**Technical significance and limitations.** WER is the sum of word substitutions, insertions and deletions divided by the reference word count. It measures general quality but not error severity: a missing negation, amount or number may matter more than several incorrect function words. A smaller model may reduce infrastructure requirements, but measurements on actual hardware matter.

**Practical implications.** For contact centers and compliance, compare WER by language, accent and recording quality; separately measure errors in amounts, negations and entities, latency and cost per audio hour. Test verbatim and cleaned transcription modes: removing repetitions may change meaning or evidentiary value. Open weights alone do not ensure lawful processing, security or accuracy.

**Primary source:** [Cohere, 07.12.2026](https://cohere.com/blog/transcribe-2)

## Practical follow-up

1. Start with gold-standard tasks and independent calculations before deploying agents in risk workflows.
2. Evaluate total cost per successful result, including manual corrections and infrastructure.
3. Test the causal effect of AI pilots on final outcomes rather than user activity.
4. Update operational risk scenarios, including AI vendor dependencies and fallback processes.

These proposals are editorial analysis, not vendor claims or new regulatory requirements.

[Archive](../../../../README.md) · [Русский](ru.md)
