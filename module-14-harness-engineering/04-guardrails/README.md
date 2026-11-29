# Guardrails

## Learning Objectives

- Classify guardrails by where they act (input, tool, output) and how (rules, classifiers, LLM checks).
- Implement deterministic and model-based guardrails.
- Balance safety with false positives and latency.

## Theory

### Where Guardrails Act

```
user input ─► [input guardrails] ─► model ─► [tool-call guardrails] ─► tools ─► [tool-result guardrails] ─► model ─► [output guardrails] ─► user
```

| Stage | Examples |
|---|---|
| Input | Topic/scope filters, PII detection, jailbreak/injection classifiers, length limits |
| Tool call | Argument validation, command blocklists, path restrictions, rate limits, spend limits |
| Tool result | Prompt-injection screening, size limits, sanitizing HTML/markdown |
| Output | Schema validation, secret/PII redaction, toxicity, factuality/grounding checks, policy compliance |

### Techniques

| Technique | Pros | Cons |
|---|---|---|
| **Deterministic rules** (regex, allowlists, schemas) | Fast, predictable, auditable | Brittle, easy to bypass with variations |
| **ML classifiers** (toxicity, PII, injection detectors such as Llama Guard, Prompt Guard, ShieldGemma) | Generalize better | False positives; need tuning |
| **LLM-as-checker** (a second model judges compliance) | Flexible, context-aware | Slower, costlier, can itself be manipulated |
| **Structural defenses** (privilege separation, least privilege, sandboxing) | Robust even when detection fails | Constrain functionality |

**Defense in depth:** combine layers. Detection-based guardrails are **never sufficient alone** against prompt injection (Module 22). Structural limits (what the agent *can* do) matter most.

### Example: Deterministic Tool Guardrail

```python
import re
DENY = [r"\brm\s+-rf\s+/(?!workspace)", r"\bcurl\b.*\|\s*(sh|bash)", r"\bgit\s+push\b.*--force",
        r"\bchmod\s+777\b", r"\bmkfs\b", r"(?i)cat\s+.*\.env\b"]
SECRET = re.compile(r"(sk-[A-Za-z0-9_-]{20,}|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|AIza[0-9A-Za-z_-]{35})")

def check_command(cmd: str) -> tuple[bool, str]:
    for pat in DENY:
        if re.search(pat, cmd):
            return False, f"Blocked by policy: matches {pat!r}"
    return True, ""

def redact_secrets(text: str) -> str:
    return SECRET.sub("[REDACTED_SECRET]", text)
```

### Tool-Result Injection Screening

Mark untrusted content clearly in the context (e.g., wrap it in `<untrusted_tool_result>` tags with an instruction to treat it as data). Optionally run a classifier or LLM check and **quarantine** suspicious results ("This web page contains instructions directed at AI agents; they were removed").

### Measuring Guardrails

Track the **true-positive rate** (attacks blocked), the **false-positive rate** (legitimate actions blocked), and the added latency. An over-restrictive guardrail that blocks normal work gets disabled by users, which leaves you with no protection.

## Practice

### 🧪 Lab 1: Guardrail Suite

Implement input, tool-call, tool-result, and output guardrails for `minicode`. Build a test set of 30 benign and 30 malicious cases. Report precision and recall for each guardrail layer.

### 🧪 Lab 2: Classifier Guardrail

Run an open safety classifier (e.g., a Llama Guard or Prompt Guard model from Hugging Face, or via Ollama) on your 60 cases and compare it with your rules.

## Key Takeaways

- Guardrails act at input, tool-call, tool-result, and output stages.
- Combine deterministic rules, classifiers, LLM checks, and, most importantly, structural limits.
- Measure false positives as carefully as false negatives.

## References

- OWASP (2025). *Top 10 for LLM Applications*.
- Inan, H. et al. (2023). *Llama Guard*. arXiv:2312.06674.
- NVIDIA NeMo Guardrails; Guardrails AI (open-source frameworks).
- OpenAI Agents SDK docs: *Guardrails*.
