## Claude Model Family

### Definition
Claude is a family of models with different tradeoffs between **capability**, **cost**, and **latency**.

### Model Tiers

| Model | Best For | Tradeoff |
|--------|----------|----------|
| **Fable** | Most demanding reasoning, coding, and agentic tasks | Highest capability |
| **Opus** | Complex tasks beyond Sonnet's capabilities | Higher capability, higher cost |
| **Sonnet** | General-purpose production workloads | Balanced capability, cost, and latency |
| **Haiku** | Fast, cost-efficient tasks | Lowest cost and fastest response |

### Choosing a Model

1. Start with **Sonnet** (default choice).
2. Use **evals** to measure quality.
3. If quality is insufficient → move up to **Opus** or **Fable**.
4. If lower cost or faster responses are needed → test **Haiku**.
5. Only switch models when **evals** justify the change.

### Best Practices
- Use **Sonnet** as the default model.
- Make model selection based on **evaluation results**, not assumptions.
- Verify the latest model names and identifiers in the Claude documentation before deployment.

### Key Takeaways
- Claude models differ in capability, cost, and latency.
- Sonnet is the recommended starting point.
- Upgrade only when evals show quality is insufficient.
- Downgrade to Haiku only if evals show the quality remains acceptable.
- The Claude model lineup can change over time.

### ⚠️ Exam Trap
- Don't assume the most capable model is always the best choice.
- The recommended workflow is:
  **Sonnet → Evaluate → Upgrade or Downgrade based on evals.**

### Self-Test
- What are the four Claude model tiers?
- Which model is the default for most production workloads?
- When should you move from Sonnet to Opus or Fable?
- When is Haiku a good choice?
- Why should you check the latest Claude documentation before building?