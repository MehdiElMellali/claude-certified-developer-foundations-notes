# Streaming Safety

## Definition

A streamed response is **only complete** after receiving `message_stop`.

If a stream ends early, **discard the partial message** instead of saving it.

---

# Common Failure Scenario

```text
Stream starts
      ↓
tool_use begins
      ↓
Partial JSON received
      ↓
Network interruption
      ↓
Read loop ends
      ↓
❌ Handler saves incomplete message
      ↓
Next request
      ↓
API Validation Error
```

The error appears on the **next request**, but the real problem occurred during the previous streamed response.

---

# Root Cause

The handler assumed:

```text
Read loop ended
=
Message complete
```

This is **incorrect**.

Only

```text
message_stop
```

guarantees that the assistant message is complete.

---

# Correct Handling

✅ Wait for:

```text
message_stop
```

before:

- Saving conversation history
- Parsing complete tool calls
- Continuing the Tool Use loop

If `message_stop` never arrives:

- Discard the partial assistant turn.
- Retry from the last valid conversation state.

---

# Decision Table

| Situation | Action |
|-----------|--------|
| `message_stop` received | Save message |
| Stream interrupted | Discard partial message |
| Partial `tool_use` block | Never save or execute |
| Retry after interruption | Retry from last complete turn |

---

# Best Practices

- Treat streamed messages as **temporary** until `message_stop`.
- Never append incomplete assistant turns to history.
- Retry using the last complete conversation state.
- When debugging retry failures, inspect the **previous streamed response** first.

---

# Key Takeaways

- `message_stop` is the only indicator of a complete streamed message.
- A read loop ending does **not** guarantee completion.
- Partial `tool_use` blocks corrupt conversation history.
- Validation errors often appear on the **next request**, not the request that caused them.

---

# ⚠️ Exam Traps

❌ Read loop ended → Save conversation.

✅ Save only after `message_stop`.

❌ Retry errors always originate from the retry request.

✅ The previous interrupted stream may be the real cause.

❌ Partial `tool_use` blocks are harmless.

✅ They corrupt conversation history and trigger API validation errors.

---

# Self-Test

- Why isn't the end of the read loop enough to mark a message as complete?
- Which event guarantees a complete streamed message?
- What should happen to a partially streamed assistant message?
- Why do validation errors often appear on the request after the interruption?
- What should you inspect first when a retry fails after streaming?

---

### Mental Shortcut

**"No `message_stop` = No History."**

Never save, parse, or execute anything from a streamed assistant turn until `message_stop` is received.