# Context Window in Production

## Definition

Production failures often occur because **real tool outputs are much larger** than development test data, causing the context budget to fill much sooner.

---

# Development vs Production

| Development | Production |
|--------------|------------|
| Small test fixtures | Large real-world data |
| Small tool outputs | Large tool outputs |
| Many successful turns | Context fills quickly |
| No issues | Quality degrades after several turns |

---

# Example

| Metric | Development | Production |
|--------|-------------|------------|
| Team context budget | 40k tokens | 40k tokens |
| Avg. tool output | ~800 tokens | ~3,200 tokens |
| Session length | ~20 turns | Budget reached at turn 8 |

The **model limit wasn't reached**—the team's **self-imposed budget** was.

---

# Why Performance Degrades

Large tool results remain in the context window.

As context fills:

- Early instructions become less influential.
- System prompt has less impact.
- Tool selection becomes less accurate.
- Responses become incomplete.

The issue is **context pressure**, not bad schemas.

---

# Common Misdiagnosis

```text
Wrong tool selected
        ↓
Looks like schema problem
        ↓
Actually
        ↓
Context window filled
```

Always check token usage before debugging tool descriptions.

---

# Prevention

- Measure token usage using production-sized inputs.
- Monitor tool output sizes.
- Prune unnecessary tool results.
- Compact conversations before reaching the budget.
- Use realistic production data during testing.

---

# Decision Table

| Situation | Recommendation |
|------------|----------------|
| Small test data | Don't trust token estimates |
| Large tool outputs | Measure with `count_tokens` |
| Context nearing budget | Compact or prune |
| Tool quality suddenly drops | Check context usage first |

---

# Best Practices

- Test with the **largest expected production inputs**.
- Budget for real tool outputs, not fixtures.
- Remove unnecessary tool results after use.
- Apply compaction proactively.
- Continuously monitor token growth during long sessions.

---

# Key Takeaways

- Production data is usually much larger than development data.
- Tool outputs consume context just like prompts.
- Context overflow often appears as degraded tool selection.
- Measure real token usage before deployment.
- Prune and compact before reaching the context budget.

---

# ⚠️ Exam Traps

❌ The model context window became smaller.

✅ The **tool outputs became larger**.

❌ Poor tool selection always means bad schemas.

✅ It may be caused by **context overflow**.

❌ Test fixtures accurately predict production token usage.

✅ Production data is usually much larger.

❌ Wait until the context limit is reached.

✅ Compact and prune **before** hitting the budget.

---

# Self-Test

- Why do agents often fail earlier in production than in development?
- Why can large tool outputs reduce tool selection quality?
- What is the difference between a model's context limit and a team's context budget?
- How can you prevent context overflow in long-running sessions?
- What should you check first if tool selection suddenly degrades?

---

### Mental Shortcut

**"Measure Real Data, Not Test Data."**

If tool selection worsens after a fixed number of turns:

**Check token usage first → Debug schemas second.**