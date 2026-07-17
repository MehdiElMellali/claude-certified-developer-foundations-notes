## Prompting Modes

### Definition
Prompting modes define **how many examples** you include in the prompt.

### Three Modes

| Mode | Description | When to Use |
|------|-------------|-------------|
| **Zero-shot** | Instruction only (no examples) | Simple or well-defined tasks |
| **One-shot** | One input-output example | Clarify the expected format |
| **Multi-shot (Few-shot)** | Multiple input-output examples | Complex tasks requiring consistency |

### Key Idea
- Examples are **part of the prompt**.
- Examples are **not training data**.
- They demonstrate the exact output format and behavior you want.

### Comparison

| Mode | Examples Included |
|-------|-------------------|
| Zero-shot | 0 |
| One-shot | 1 |
| Multi-shot (Few-shot) | 2 or more |

### Best Practices
- Start with **Zero-shot** for simple tasks.
- Use **One-shot** when one example is enough to clarify expectations.
- Use **Multi-shot** for more complex tasks or when consistent formatting is important.

### Key Takeaways
- Prompting modes differ only in the number of examples.
- Examples guide the model's behavior.
- Examples improve consistency without changing the model itself.
- Few-shot and Multi-shot refer to the same approach.

### ⚠️ Exam Trap
- **Few-shot = Multi-shot.**
- Examples in the prompt **do not train the model**.
- Prompting examples influence only the current request.

### Self-Test
- What is Zero-shot prompting?
- When should you use One-shot?
- What is Multi-shot (Few-shot)?
- Are prompt examples considered training data?
- Why do examples improve output quality?