## How Model Choice and Reasoning Work Together

### Definition
Model choice and reasoning mode are **independent settings** that work together.

### Combinations

| Configuration | Result |
|---------------|--------|
| Powerful model + Reasoning OFF | Fast, direct responses |
| Smaller model + Reasoning ON | More thinking, higher token usage |
| Powerful model + High reasoning effort | Best for the most demanding tasks |

### Tradeoffs
- **Model** determines the model's capability.
- **Reasoning** determines how much the model thinks before answering.
- Together, they affect **quality**, **cost**, and **latency**.

### Best Practices
- Use **reasoning only when the task benefits from it**.
- Combine a stronger model with higher reasoning effort for complex tasks.
- Avoid unnecessary reasoning for simple requests.

### Key Takeaways
- Model choice and reasoning mode are configured separately.
- A better model doesn't require reasoning for every task.
- Reasoning increases token usage and cost.
- Choose the combination based on task complexity.

### ⚠️ Exam Trap
Model capability and reasoning are **two separate levers**:
- **Model** → *Which Claude model do I use?*
- **Reasoning** → *How much should it think before answering?*

### Self-Test
- Can model choice and reasoning mode be configured independently?
- What happens when reasoning is turned off?
- What happens when a smaller model uses reasoning?
- Which combination is best for difficult tasks?