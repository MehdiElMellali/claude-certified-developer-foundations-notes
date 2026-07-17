# Tool Description Boundaries

## Definition

Tool descriptions must clearly define:

- **When to use** the tool.
- **When NOT to use** the tool.

This gives Claude a clear decision boundary and improves tool selection accuracy.

---

# Why Wrong Tool Selection Happens

Claude primarily selects tools by comparing **tool descriptions**.

If two descriptions express the same idea (e.g., "find information"), Claude has no reliable way to distinguish between them.

---

# Bad vs Good Descriptions

## ❌ Bad

**search_docs**

```text
Use this to find information about the product.
```

**get_context_summary**

```text
Use this to retrieve relevant information from the current session.
```

Both descriptions are too similar.

---

## ✅ Good

**search_docs**

```text
Use this when the user asks for information not already present in the conversation.

Do NOT use if the answer already exists in the current session.
```

**get_context_summary**

```text
Use only when the answer is already available in the current session.

Do NOT use to retrieve new information.
```

---

# Description Design Rule

Every tool description should contain:

1. **When to use**
2. **When NOT to use**

This creates a clear routing boundary.

---

# Decision Table

| Situation | Recommendation |
|------------|----------------|
| Tools have different purposes | Add exclusion conditions |
| Tools still overlap | Merge into one tool |
| Same functionality with slight differences | Use a type parameter instead |

---

# Best Practices

- Write specific descriptions.
- Always include exclusion conditions.
- Clearly define each tool's responsibility.
- Merge tools if descriptions cannot be cleanly separated.

---

# Key Takeaways

- Tool descriptions are the primary routing signal.
- Similar descriptions lead to incorrect tool selection.
- Exclusion conditions improve routing accuracy.
- If two tools cannot be distinguished, combine them into one.

---

# ⚠️ Exam Traps

❌ Tool names determine routing.

✅ Tool descriptions are the strongest routing signal.

❌ Only one tool needs an exclusion condition.

✅ Both tools should clearly define their boundaries.

❌ Keep creating more similar tools.

✅ Merge tools when descriptions remain ambiguous.

---

# Self-Test

- Why do overlapping descriptions confuse Claude?
- What are the two required parts of a good tool description?
- What is an exclusion condition?
- When should two tools be merged instead of kept separate?

---

### Mental Shortcut

**Remember: "Use + Don't Use = Good Description."**

If two tools both "find information," Claude will guess.

Add **when to use** + **when not to use** to create a clear decision boundary.