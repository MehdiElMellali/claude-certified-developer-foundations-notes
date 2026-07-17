# How LLMs Behave

## Non-Determinism

### Definition
Non-determinism means the same input does not always produce the same output.

### Cause
- Caused by **sampling** during text generation.
- Identical prompts can generate different but correct responses.

### Impact on Testing

❌ Don't test:
- Exact response text.
- Exact wording.

✅ Test instead:
- Required fields exist.
- Output structure is valid.
- Values are within the expected range.
- Response satisfies the expected behavior.

### Semantic Evaluation
When correctness depends on meaning rather than format:
- Use **model-graded evaluations (evals)**.
- Judge whether the response meets the intended goal instead of matching exact text.

### Why It Matters
- LLM outputs are probabilistic.
- Different wording can still be equally correct.
- Reliable testing focuses on behavior, not exact wording.

### Key Takeaways
- Same prompt ≠ same output.
- Avoid exact string comparisons.
- Test properties, structure, and correctness.
- Use evals for subjective or semantic tasks.

### ⚠️ Exam Trap
Do **not** assume different outputs indicate a bug.
A response can be different while still being correct.

### Self-Test
- What is non-determinism?
- Why are exact-text tests unreliable?
- What should you test instead?
- When should you use model-graded evals?