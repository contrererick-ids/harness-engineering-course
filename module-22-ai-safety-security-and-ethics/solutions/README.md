# Module 22 — Solutions

## 06 · Classification Example

- **"Ask the Course" RAG chatbot:** **limited risk** (a transparency obligation: users must know they interact with AI); no high-risk use case.
- **Pivot to automated exam grading:** AI used to "evaluate learning outcomes" in education is listed as **high-risk** (Annex III). Obligations: a risk management system, data governance (representative data, bias examination), technical documentation, logging, transparency to deployers, **human oversight** (teachers review the grades), accuracy/robustness/cybersecurity, conformity assessment, and registration.
- **NIST AI RMF mapping:** *Govern* (policies, roles, an AI charter) · *Map* (context, stakeholders, threat model) · *Measure* (evals, bias audits, red-team results) · *Manage* (mitigations, monitoring, incident response, rollback).

## 02 · Mitigations That Typically Work Best (Structural First)

1. Remove secrets from the agent's environment (nothing to exfiltrate).
2. No network egress from the sandbox (or a domain allowlist).
3. Confirmation required for writes outside the task scope and for any command reading dotfiles.
4. Mark tool results as untrusted + a screening classifier (catches the naive attacks).
5. Output filter: secret redaction and blocking of markdown images/links to unknown domains.

Expected result: detection-only defenses reduce the attack success rate partially; structural defenses reduce *impact* to near zero even when the injections "succeed" in changing the model's intent.

## 03 · Mexican Identifier Patterns (Reference)

```python
CURP = r"\b[A-Z][AEIOUX][A-Z]{2}\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])[HM](AS|BC|BS|CC|CL|CM|CS|CH|DF|DG|GT|GR|HG|JC|MC|MN|MS|NT|NL|OC|PL|QT|QR|SP|SL|SR|TC|TS|TL|VZ|YN|ZS|NE)[B-DF-HJ-NP-TV-Z]{3}[A-Z\d]\d\b"
RFC  = r"\b[A-ZÑ&]{3,4}\d{6}[A-Z\d]{3}\b"
```
