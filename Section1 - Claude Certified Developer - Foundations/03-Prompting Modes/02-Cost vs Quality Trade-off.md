## Cost vs Quality Trade-off

### Definition
Adding examples to a prompt improves output quality but increases token usage and consumes the context window.

### Trade-off

| Fewer Examples | More Examples |
|----------------|---------------|
| Lower cost | Higher cost |
| Smaller context usage | Larger context usage |
| May be less reliable | Usually more reliable |

### When to Use Each Mode

| Mode | Best For |
|------|----------|
| **Zero-shot** | Simple tasks with obvious outputs |
| **One-shot** | Clarifying the expected format or behavior |
| **Multi-shot (Few-shot)** | Complex tasks, edge cases, or strict formatting |

### Best Practice
- Start with the **smallest prompt** that works.
- Add examples only if instructions alone are not enough.
- One or two good examples are often more effective than writing longer instructions.

### Key Takeaways
- Every example increases token cost.
- Examples consume context window space.
- Use the minimum number of examples needed for reliable results.
- Prefer adding examples over writing long, complicated instructions.

### ⚠️ Exam Trap
More examples **do not always** mean a better prompt.
Use only the number of examples needed to achieve consistent results.

### Self-Test
- What is the cost of adding examples?
- When is Zero-shot sufficient?
- When should you move to One-shot or Multi-shot?
- Why are one or two examples often better than long instructions?