# Data Privacy

## Learning Objectives

- Identify the privacy risks in AI systems (training data, prompts, logs, memory, outputs).
- Apply privacy principles and the relevant laws.
- Implement PII detection, minimization, and retention controls.

## Theory

### Risks

- Sending personal or confidential data to third-party APIs whose policies you haven't checked.
- Training-data memorization and extraction (Carlini et al., 2021).
- Logs and traces containing PII; long retention.
- Memory features storing sensitive facts.
- Inference of sensitive attributes from innocuous data.

### Principles (GDPR-Style, Widely Adopted)

Lawful basis and transparency, **purpose limitation**, **data minimization**, accuracy, **storage limitation**, security, accountability, and data-subject rights (access, deletion).

### Relevant Laws (Examples)

- **Mexico:** *Ley Federal de Protección de Datos Personales en Posesión de los Particulares* (LFPDPPP; a new version was enacted in 2025), with oversight that has moved from INAI to a new authority under the 2025 reforms. Verify the current details.
- **EU:** GDPR (+ the AI Act; subtopic 06).
- **US:** sectoral (HIPAA, FERPA, COPPA) + state laws (e.g., CCPA/CPRA).
- Many Latin American countries have GDPR-inspired laws (Brazil's LGPD, Colombia, Argentina, Chile's new law).

### Practical Controls

- Choose providers and plans with appropriate data terms (no training on your data, retention limits, zero-data-retention options for enterprise use).
- **PII detection and redaction** before sending or logging (e.g., Microsoft Presidio).
- Local models for sensitive data (Module 18).
- Retention policies for logs, traces, and memories; deletion workflows.
- Access control on vector stores (per-user filtering).
- Privacy notices and consent for users.

## Practice

### 🧪 Lab: PII Pipeline

Use Presidio (or regexes + an NER model) to detect and redact names, emails, phone numbers, and Mexican identifiers (CURP, RFC patterns) from 30 synthetic support messages before they are sent to an LLM. Measure precision and recall. Re-identify the entities in the output where needed (reversible pseudonymization).

## Key Takeaways

- Minimize, redact, localize, and limit retention.
- Know your providers' data policies and the laws that apply to your users.

## References

- Carlini, N. et al. (2021). *Extracting Training Data from Large Language Models*. arXiv:2012.07805.
- [Microsoft Presidio](https://microsoft.github.io/presidio/).
- EDPB guidance on AI models and GDPR (2024).
