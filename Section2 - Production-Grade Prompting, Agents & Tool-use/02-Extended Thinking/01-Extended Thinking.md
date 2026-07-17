# Extended Thinking

## Definition

Extended Thinking allows Claude to reason before producing the final answer.

Instead of:

Question
↓

Answer

It becomes:

Question
↓

Thinking

↓

Final Answer

---

# How It Works

When enabled:

- Claude performs reasoning before answering.
- The API returns a **thinking block**.
- The final answer comes after the thinking block.

> On the newest Claude models, thinking content is hidden by default.
> Request a summarized display if you want to view it.

---

# Adaptive Thinking

Current Claude models use **Adaptive Thinking**.

The model decides:

- Whether reasoning is needed.
- How much reasoning is needed.

You control the reasoning depth using:

- `effort`

Not:

- `budget_tokens` ❌ (deprecated)

---

# Deprecated Setting

`budget_tokens`

Status:

❌ Deprecated

Newest Claude models:

Using it returns:

400 Error

Use:

✅ `effort`

instead.

---

# Cost

Thinking tokens cost exactly the same as output tokens.

More thinking

↓

More output tokens

↓

Higher cost

---

# When to Enable Extended Thinking

| Task | Recommendation |
|------|----------------|
| Multi-step reasoning | ✅ Enable |
| Planning | ✅ Enable |
| Complex coding | ✅ Enable |
| Math | ✅ Enable |
| Logic problems | ✅ Enable |
| Classification | ❌ Disable |
| Data extraction | ❌ Disable |
| Format conversion | ❌ Disable |
| Simple factual questions | ❌ Disable |

---

# Agentic Workflows

When Claude plans multiple tool calls:

Extended Thinking

↓

Better planning

↓

Better tool selection

---

# Carry-Back Rule

## Rule

Every thinking block must be returned to the API unchanged on the next request.

---

# Why?

Each thinking block contains a cryptographic signature.

If you:

- edit it
- summarize it
- remove it

↓

Signature becomes invalid.

↓

API rejects the request.

---

# Redacted Thinking

Sometimes thinking is encrypted.

Even if you cannot read it:

You must still send it back unchanged.

---

# Best Practices

- Enable reasoning only when it improves quality.
- Match the effort level to task complexity.
- Return every thinking block unchanged.
- Use prompt engineering instead of reasoning for simple tasks.

---

# Key Takeaways

- Extended Thinking controls reasoning.
- Current models use Adaptive Thinking.
- Use `effort`, not `budget_tokens`.
- Thinking increases token cost.
- Not every task needs reasoning.
- Thinking blocks must be returned unchanged.

---

# ⚠️ Exam Traps

❌ Thinking is NOT another model.

❌ `budget_tokens` is deprecated.

❌ More reasoning is NOT always better.

❌ Never modify or delete thinking blocks.

❌ Classification tasks usually do NOT need reasoning.

---

# Self-Test

- What is Extended Thinking?
- What parameter controls reasoning depth?
- Why is `budget_tokens` deprecated?
- When should reasoning be enabled?
- What is the Carry-Back Rule?
- What happens if a thinking block is modified?
- Why are classification tasks poor candidates for reasoning?