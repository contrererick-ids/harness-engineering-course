# Free vs. Paid Tiers

## Learning Objectives

- Compare consumer free and paid plans and their typical limits.
- Understand API pricing (per-token, input vs. output, caching, batch discounts).
- Build a zero/low-budget AI stack for studying and building.

## Theory

### Consumer Plans (Typical Structure)

| Tier | Typical price (USD/month) | Typical inclusions |
|---|---|---|
| Free | $0 | Access to a capable model with message caps; limited files, tools, and advanced models |
| Plus / Pro (individual) | ~$20 | Higher limits, best models, advanced features (projects, deep research, agents, coding tools) |
| Premium (Max/Pro/Ultra) | ~$100–250 | Much higher limits, priority access, early features |
| Team / Enterprise | Per seat | Admin controls, data protections, SSO |

**Your current stack:** Claude Pro (paid) + free tiers of ChatGPT and Gemini. Strategy: use **Claude Pro** for deep work (coding with Claude Code, long documents, projects), and free tiers for second opinions and features unique to each product.

> Student benefits change frequently: check for education discounts (e.g., GitHub Student Developer Pack, Google AI student offers, university licenses for Microsoft Copilot or other tools).

### API Pricing

APIs bill **per million tokens (MTok)**, with separate input and output rates:

$$\text{Cost} = \frac{\text{input tokens}}{10^6}\times P_\text{in} + \frac{\text{output tokens}}{10^6}\times P_\text{out}$$

- Output tokens usually cost **3–5× more** than input tokens.
- **Reasoning tokens** are billed as output.
- **Prompt caching:** cached input is much cheaper (often ~90% off reads).
- **Batch APIs:** ~50% off for asynchronous jobs (results within hours).
- Images, audio, and tool calls have their own pricing.

### Free API Options (Verify Current Terms)

| Option | What you get | Caveats |
|---|---|---|
| **Google AI Studio (Gemini API)** | Free tier with rate limits on several Gemini models | Free-tier data may be used to improve products. Don't send sensitive data |
| **Groq** | Free tier for fast open models | Rate-limited |
| **OpenRouter** | Some free model endpoints | Low limits; availability varies |
| **Hugging Face Inference** | Free monthly credits | Small quotas |
| **GitHub Models** | Free playground and API access to several models for GitHub users | Rate-limited; for prototyping |
| **Cloudflare Workers AI**, **Mistral (free experiment tier)**, **Cerebras** | Free quotas | Check terms |
| **Local (Ollama/LM Studio)** | Unlimited, private, free | Limited by your hardware |

### Data Usage and Privacy

Read each plan's **data policy**: whether conversations are used for training, retention periods, and opt-out settings. Free tiers and consumer apps differ from API and enterprise terms. Never paste secrets, credentials, or confidential data into tools whose policy you have not checked.

## Practice

### 🧪 Lab 1: Limits Audit

For Claude Pro and the free tiers of ChatGPT and Gemini, find in the official help pages: the default model, usage limits (or how they are described), file upload limits, available tools (web search, code execution, image generation), and the data training policy and opt-out. Build a table.

### 🧪 Lab 2: Get Your Free API Keys

Create a free Gemini API key in Google AI Studio and one more free API key (Groq or OpenRouter). Store them in `.env` (never commit them). Make one test request with `curl`:

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/<MODEL_ID>:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Say hello in Spanish."}]}]}'
```

Replace `<MODEL_ID>` with a current free-tier model from the AI Studio docs.

### ✍️ Exercise: Cost Estimation

A chatbot handles 10,000 conversations per month, each with 3,000 input tokens and 500 output tokens. Compute the monthly cost for a model priced at $3/MTok input and $15/MTok output, and for one at $0.10/$0.40. Then recompute the first, assuming 80% of the input is served from cache at 10% of the price.

## Key Takeaways

- $20/month plans give the biggest jump in capability; free tiers are great for comparison.
- API cost = tokens × price; output and reasoning tokens dominate.
- Free APIs + local models let you build the whole course for $0 beyond your Claude Pro plan.

## References

- Official pricing pages: Anthropic, OpenAI, Google AI, Mistral, Groq, OpenRouter.
- Artificial Analysis ([artificialanalysis.ai](https://artificialanalysis.ai/)): independent price/speed/quality comparisons.
