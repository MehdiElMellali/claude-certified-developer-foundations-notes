## Reasoning Modes

### Definition
Reasoning mode is a separate setting from model selection.

- **Model choice** → selects the Claude model (Fable, Opus, Sonnet, Haiku).
- **Reasoning mode** → controls whether and how the model thinks before answering.

### Adaptive Thinking
Current Claude models use **Adaptive Thinking**.

- The model decides **when** to think.
- The model decides **how much** to think.
- You control the thinking depth using the **effort** setting.

### Deprecated Setting
- `budget_tokens` is **deprecated**.
- On the newest Claude models, using `budget_tokens` returns a **400 error**.

### Thinking Output
By default:
- Thinking content is **not included** in responses on the newest models.

If needed:
- Request a **summarized thinking display**.

### When to Use Reasoning

✅ Good for:
- Complex reasoning
- Multi-step problems
- Difficult coding tasks
- Planning

❌ Not useful for:
- Simple lookups
- Classification
- Straightforward tasks

### Model Choice vs Reasoning Mode

| Model Choice | Reasoning Mode |
|---------------|----------------|
| Selects the Claude model | Controls thinking behavior |
| Chosen based on capability | Configured for each request |
| Examples: Sonnet, Opus, Haiku, Fable | Adaptive Thinking + effort level |

### Best Practices
- Choose the model based on the task.
- Enable deeper reasoning only when it adds value.
- Check the current reasoning defaults for your chosen model before deployment.

### Key Takeaways
- Model choice and reasoning mode are independent settings.
- Adaptive Thinking adjusts reasoning automatically.
- Use `effort` instead of `budget_tokens`.
- Thinking isn't shown by default on the newest models.
- Reasoning improves hard tasks but adds unnecessary cost to simple ones.

### ⚠️ Exam Trap
- **Model ≠ Reasoning.**
- `budget_tokens` is deprecated.
- Don't enable reasoning for every request—it increases cost without helping simple tasks.

### Self-Test
- What's the difference between model choice and reasoning mode?
- What is Adaptive Thinking?
- Which setting replaces `budget_tokens`?
- When should you enable reasoning?
- Is thinking content returned by default?