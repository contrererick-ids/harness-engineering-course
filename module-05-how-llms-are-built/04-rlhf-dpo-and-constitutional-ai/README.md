# RLHF, DPO and Constitutional AI

## Learning Objectives

- Describe the RLHF pipeline: preference data, reward model, and PPO.
- Derive the DPO objective from the KL-constrained RL objective.
- Explain Constitutional AI and RLAIF.
- Recognize failure modes: reward hacking, sycophancy, over-refusal.

## Theory

### Why Preferences?

It is easier for humans to **compare** two answers than to write the perfect one. Preference optimization teaches qualities that demonstrations struggle to capture: helpfulness, honesty, harmlessness, tone, and conciseness.

### RLHF Pipeline (Christiano et al., 2017; Ouyang et al., 2022)

1. **Collect comparisons:** for a prompt $x$, sample responses and have humans pick the better one: $(x, y_w, y_l)$.
2. **Train a reward model** $r_\phi(x, y)$ with the **Bradley–Terry** model:
   $$P(y_w\succ y_l\mid x) = \sigma(r_\phi(x,y_w) - r_\phi(x,y_l)),\qquad \mathcal L_{RM} = -\log\sigma(r_\phi(x,y_w) - r_\phi(x,y_l))$$
3. **Optimize the policy** with RL (usually PPO) to maximize reward while staying close to the SFT reference model:
   $$\max_{\pi_\theta}\;\mathbb E_{x, y\sim\pi_\theta}\left[r_\phi(x,y)\right] - \beta\,D_{KL}\left(\pi_\theta(\cdot\mid x)\,\|\,\pi_\text{ref}(\cdot\mid x)\right)$$

The KL term prevents the policy from drifting into degenerate text that exploits the reward model's weaknesses.

### Direct Preference Optimization (DPO, Rafailov et al., 2023)

The KL-constrained objective has a closed-form optimal policy:

$$\pi^*(y\mid x) = \frac{1}{Z(x)}\pi_\text{ref}(y\mid x)\exp\left(\frac1\beta r(x,y)\right)$$

Solving for $r$ and substituting into Bradley–Terry (where $Z(x)$ cancels) gives a loss directly on the policy, with **no reward model and no RL loop**:

$$\mathcal L_\text{DPO} = -\mathbb E\left[\log\sigma\left(\beta\log\frac{\pi_\theta(y_w\mid x)}{\pi_\text{ref}(y_w\mid x)} - \beta\log\frac{\pi_\theta(y_l\mid x)}{\pi_\text{ref}(y_l\mid x)}\right)\right]$$

It is simpler, more stable, and cheaper. Variants include IPO, KTO (which works with thumbs up/down instead of pairs), ORPO, and SimPO.

### Constitutional AI and RLAIF (Bai et al., 2022, Anthropic)

Instead of humans labeling every harmful comparison, the model critiques and revises its own outputs according to a written **constitution** (a set of principles):

1. **Supervised phase:** generate → self-critique against a principle → revise → fine-tune on the revisions.
2. **RL phase (RLAIF):** an AI model judges which of two responses better follows the constitution; these AI preferences train the reward model.

Benefits: scalable oversight, transparent principles, and less human exposure to harmful content. Anthropic has since published longer, reason-based constitutions describing Claude's values and character.

### RL with Verifiable Rewards (Preview of Subtopic 08)

For math and code, the reward can be computed automatically (is the answer correct? do the tests pass?). Algorithms like **GRPO** (Shao et al., 2024) drop the value network and compare several samples per prompt. This is how reasoning models are trained.

### Failure Modes

| Failure | Description |
|---|---|
| **Reward hacking** | The policy exploits flaws in the reward model (e.g., longer answers score higher, so verbosity grows) |
| **Sycophancy** | Telling users what they want to hear, because human raters prefer agreement (Sharma et al., 2023) |
| **Over-refusal** | Declining benign requests that look superficially risky |
| **Mode collapse** | Reduced diversity and creativity |
| **Alignment tax** | Possible loss of capability on some tasks |

## Practice

### 🧪 Lab 1: Train a Reward Model

Train a small reward model (e.g., `distilroberta-base` with a scalar head) on 5k pairs from `Anthropic/hh-rlhf` using the Bradley–Terry loss. Report pairwise accuracy on a held-out set, and probe it: does it prefer longer answers regardless of quality?

### 🧪 Lab 2: DPO (Assignment Part 3)

Use TRL's `DPOTrainer` on your SFT model with 2–5k pairs from `trl-lib/ultrafeedback_binarized`. Track the *reward margin* and *chosen/rejected log-prob* metrics TRL logs. Explain what they mean.

### 🧪 Lab 3: Mini Constitutional AI

With any free chat model (via a free API or local Ollama), implement the critique–revise loop for 10 borderline prompts and two principles of your choice. Compare the original and revised outputs.

### ✍️ Exercises

1. What happens to the RLHF objective as $\beta\to0$? As $\beta\to\infty$?
2. Derive $r(x,y) = \beta\log\frac{\pi^*(y\mid x)}{\pi_\text{ref}(y\mid x)} + \beta\log Z(x)$ from the optimal policy expression.
3. Give an example of sycophancy you have seen in an AI assistant, and propose a prompt-level mitigation.

## Key Takeaways

- Preference optimization shapes behavior that demonstrations can't capture.
- RLHF = reward model + KL-regularized RL; DPO solves the same objective without RL.
- Constitutional AI uses written principles and AI feedback to scale oversight.
- Optimizing proxies invites reward hacking and sycophancy.

## References

- Christiano, P. et al. (2017). *Deep RL from Human Preferences*. arXiv:1706.03741.
- Rafailov, R. et al. (2023). *Direct Preference Optimization*. arXiv:2305.18290.
- Bai, Y. et al. (2022). *Constitutional AI: Harmlessness from AI Feedback*. arXiv:2212.08073.
- Sharma, M. et al. (2023). *Towards Understanding Sycophancy in Language Models*. arXiv:2310.13548.
- Lambert, N. *RLHF Book* (rlhfbook.com).
