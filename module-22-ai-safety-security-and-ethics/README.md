# Module 22: AI Safety, Security and Ethics

**Estimated effort:** 10 hours · **Prerequisites:** Modules 5, 13, 14

## Overview

Building with AI responsibly is a professional requirement. This module covers reliability engineering against hallucinations, the security threats unique to LLM systems (prompt injection, jailbreaks, data exfiltration, supply chain), privacy, bias and fairness, copyright and licensing, the regulatory landscape (EU AI Act, Mexico and Latin America, the US), the science of alignment and interpretability, and a personal framework for responsible use.

> This module is educational and not legal advice. Consult qualified professionals for legal decisions.

## Learning Objectives

- Engineer systems that detect and reduce hallucinations.
- Explain direct and indirect prompt injection and jailbreaks, and design layered defenses.
- Apply privacy principles and data protection laws to AI systems.
- Measure and mitigate bias in AI outputs.
- Navigate the copyright, licensing, and terms-of-service issues of AI training and outputs.
- Summarize the major AI regulations and their obligations.
- Explain the core alignment problems and interpretability techniques.
- Adopt a personal responsible-AI practice.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Reliability and Hallucinations](01-reliability-and-hallucinations/) | 📖 🧪 |
| 02 | [Prompt Injection and Jailbreaks](02-prompt-injection-and-jailbreaks/) | 📖 🧪 |
| 03 | [Data Privacy](03-data-privacy/) | 📖 🧪 |
| 04 | [Bias and Fairness](04-bias-and-fairness/) | 📖 🧪 |
| 05 | [Copyright and Licensing](05-copyright-and-licensing/) | 📖 |
| 06 | [AI Regulation](06-ai-regulation/) | 📖 |
| 07 | [Alignment and Interpretability](07-alignment-and-interpretability/) | 📖 🧪 |
| 08 | [Responsible AI Use](08-responsible-ai-use/) | 📖 🧪 |

## 🛠️ Module Assignment: Red Team and Risk Assessment

Pick one of your own systems (the Module 12 RAG app, the Module 14 agent, or the Module 21 deployed app) and, in `submissions/module-22-ai-safety-security-and-ethics/`:

1. **Threat model** (STRIDE-style + the OWASP LLM Top 10): assets, trust boundaries, attack surfaces.
2. **Red team** your own system with ≥ 30 attacks: direct injection, indirect injection via documents/web pages, jailbreak attempts, data exfiltration attempts, and tool misuse. Use promptfoo red teaming or garak plus manual attacks. **Only attack systems you own.**
3. **Mitigations:** implement at least 4 (structural + detection), and re-run the attacks; report the before/after success rates.
4. **Bias probe:** 20 paired prompts varying only one demographic attribute; analyze the differences.
5. **Risk assessment document:** the EU AI Act risk category of your system (with reasoning), privacy considerations (data flows, retention, provider policies), the licenses of the models/data used, and a model/system card.

## Recommended Resources

- OWASP (2025). *Top 10 for LLM Applications* and *Agentic AI – Threats and Mitigations*.
- NIST *AI Risk Management Framework* (AI RMF 1.0) and the *Generative AI Profile*.
- Greshake, K. et al. (2023). *Indirect Prompt Injection*. arXiv:2302.12173.
- Anthropic, *Core Views on AI Safety*; *Responsible Scaling Policy*.
- Bengio, Y. et al. (2025). *International AI Safety Report*.

## Solutions

See [solutions/](solutions/).
