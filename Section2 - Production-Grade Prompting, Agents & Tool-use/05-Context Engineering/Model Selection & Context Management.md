# Model Selection & Context Management

## Definition

Choose the **smallest model** that meets your quality requirements and actively manage the **context window** to keep long-running sessions efficient.

---

# Model Selection

| Model | Best For |
|--------|----------|
| **Haiku** | Fast, low-cost tasks |
| **Sonnet** | Default for most production workloads |
| **Opus** | More complex reasoning than Sonnet |
| **Fable** | Most demanding reasoning, coding, research, and agent workflows |

---

# Model Selection Strategy

```text
Start with Sonnet
        ↓
Evaluate quality
        ↓
Need better reasoning?
        ↓
Move to Opus (or Fable if necessary)

OR

Need lower cost?
        ↓
Move to Haiku
        ↓
Only if evaluation shows acceptable quality
```

Always make model changes based on **evaluation results**, not assumptions.

---

# Context Window

## Definition

The context window includes:

- System prompt
- User messages
- Assistant messages
- Tool results
- Retrieved documents

Everything consumes tokens.

---

# Context Window Limits

| Situation | Result |
|-----------|--------|
| Request exceeds context before generation | Validation Error |
| Generation reaches limit | `model_context_window_exceeded` stop reason |

Claude does **not** automatically trim old messages.

Your application must manage context.

---

# Context Management Strategies

| Strategy | Use When | Trade-off |
|----------|----------|-----------|
| **Pruning** | Remove unhelpful conversation | Lose later history |
| **Compaction** | Summarize history | Lose fine details |
| **Clearing** | Start a new task | Lose all session context |
| **Subagent Handoffs** | Delegate large subtasks | Lose intermediate reasoning |

---

# Decision Table

| Situation | Recommendation |
|-----------|----------------|
| Wrong debugging path | Prune |
| Context almost full | Compact |
| Completely new task | Clear session |
| Large independent subtask | Use subagent |

---

# Prompt Caching

## Definition

Caches a **stable prompt prefix** to reduce repeated processing cost.

Good candidates:

- System prompts
- Tool definitions
- Large reference documents

Enable using:

```text
cache_control: ephemeral
```

Up to **4 cache breakpoints** are supported.

---

# Token Counting

Use the **`count_tokens`** endpoint before sending a request.

Benefits:

- Measure context usage.
- Detect requests that exceed the context window.
- Prevent runtime failures.

---

# RAG Pipeline

## Three Failure Points

| Stage | Common Problem |
|--------|----------------|
| Chunking | Chunks too small or too large |
| Embedding Search | Semantic search misses exact matches |
| Prompt Assembly | Retrieved context not inserted correctly |

---

# Chunking Best Practice

- Chunk by sections or sentences.
- Include small overlaps.
- Preserve surrounding context.

---

# Semantic vs Lexical Search

| Semantic Search | Lexical Search |
|-----------------|----------------|
| Finds similar meaning | Finds exact terms |
| Better for concepts | Better for IDs and keywords |

Using both often improves retrieval quality.

---

# Compaction

Compaction summarizes conversation history to save tokens.

The summarizer prompt determines **what information survives**.

Good summaries preserve:

- Decisions
- File paths
- Errors
- Resolutions
- Important context

Poor summaries lose critical state.

---

# Subagent Handoffs

Use subagents for large workflows.

Each subagent receives:

- Scoped task
- Minimal context
- Required tools
- Exit conditions

Returns only a concise summary.

Benefits:

- Lower context usage
- Lower cost
- Better scalability

---

# Best Practices

- Start with **Sonnet**.
- Switch models only after evaluation.
- Monitor token usage continuously.
- Use prompt caching for stable prompt prefixes.
- Compact conversations before reaching the context limit.
- Write detailed summarizer prompts to preserve critical state.
- Use subagents only for large, independent tasks.
- Combine semantic and lexical retrieval for better RAG performance.

---

# Key Takeaways

- Sonnet is the default production model.
- Every message and tool result consumes context.
- Claude does not automatically manage context windows.
- Four primary context strategies: **Pruning, Compaction, Clearing, Subagents**.
- Prompt caching reduces repeated processing costs.
- Token counting prevents context overflow.
- RAG commonly fails during chunking, retrieval, or prompt assembly.
- Summarizer quality directly affects future agent performance.

---

# ⚠️ Exam Traps

❌ Always use the largest model.

✅ Start with Sonnet and evaluate before changing.

❌ Context window automatically removes old messages.

✅ Your application must manage context.

❌ Tool results disappear after use.

✅ Tool results remain in the conversation unless removed.

❌ Compaction preserves everything.

✅ Important details can be lost if the summary is poor.

❌ Semantic search always finds exact matches.

✅ Combine semantic and lexical search when necessary.

❌ Add subagents everywhere.

✅ Use them only when context size becomes a real constraint.

---

# Self-Test

- Why is Sonnet the recommended default model?
- What consumes the context window?
- What happens when the context window is exceeded?
- When should you use pruning vs compaction?
- What is prompt caching used for?
- Why should you use the `count_tokens` endpoint?
- What are the three common RAG failure points?
- Why does the summarizer prompt matter during compaction?
- When are subagent handoffs appropriate?

---

### Mental Shortcut

**Think: "Choose → Measure → Manage."**

- **Choose** the smallest capable model (Sonnet first).
- **Measure** with `count_tokens`.
- **Manage** context using **Prune, Compact, Clear, or Subagents** before hitting the context limit.