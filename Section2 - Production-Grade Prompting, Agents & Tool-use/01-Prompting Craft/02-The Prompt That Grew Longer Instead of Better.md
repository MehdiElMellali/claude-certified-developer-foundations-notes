# The Prompt That Grew Longer Instead of Better

## Main Idea

A longer prompt is **not** necessarily a better prompt.

When a prompt fails:

❌ Don't add more text.

✅ Diagnose the failure first, then add the correct prompting technique.

---

# The Problem

The developer kept adding instructions.

Result:

- Prompt became longer.
- Latency increased.
- Accuracy did not improve.
- Output still broke the parser.

---

# Six Prompt Revisions

| Pass | What Changed | Result |
|------|--------------|--------|
| 1 | Basic instruction | Returned full sentences instead of labels |
| 2 | Added wording like "Be concise" | Case inconsistency (`Billing` vs `billing`) |
| 3 | Added long category descriptions | Returned multiple labels (`billing/technical`) |
| 4 | Added more instructions | Still failed on ambiguous tickets |
| 5 | Added even more text | Very long outputs, higher latency, no accuracy gain |
| 6 | Added JSON schema + Few-shot examples | Consistent structured output |

---

# What Went Wrong?

## Problem 1

Wrong diagnosis.

The developer kept rewriting instructions instead of adding an output constraint.

---

## Problem 2

Engineering failure.

The prompt became unnecessarily long.

Result:

- More output tokens
- Higher latency
- More verbose responses
- No quality improvement

---

# The Correct Fix

Instead of adding paragraphs,

add:

✅ Output Constraint

+

✅ Few-shot Examples

---

# Why It Works

Output Constraint

↓

Limits the response format.

Few-shot

↓

Shows the exact output pattern.

Together:

↓

Reliable structured output.

---

# Important Observation

Claude often mirrors the prompt.

Long prompt

↓

Long response

Short, focused prompt

↓

Short, focused response

---

# Best Practices

- Diagnose before rewriting.
- Keep prompts concise.
- Add structure instead of description.
- Prefer constraints over long explanations.
- Use examples when format matters.

---

# Key Takeaways

- Longer prompts do not guarantee better results.
- More instructions cannot replace missing constraints.
- Output Constraints solve formatting problems.
- Few-shot examples solve structure problems.
- Prompt length affects latency.

---

# ⚠️ Exam Traps

❌ More prompt text ≠ Better prompt.

❌ "Be concise" is not an Output Constraint.

❌ Long prompts often produce long outputs.

❌ If the parser breaks, fix the structure—not the wording.

---

# Self-Test

- Why did the first five prompt revisions fail?
- What caused the latency increase?
- Which two techniques solved the problem?
- Why are output constraints better than adding more instructions?
- Why do long prompts often produce long responses?