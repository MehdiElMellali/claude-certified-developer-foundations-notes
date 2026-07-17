# Streaming Responses

## Definition

Streaming sends Claude's response **incrementally** instead of waiting for the complete message.

Your application must **reassemble the final response** from a sequence of events.

---

# Non-Streaming vs Streaming

| Non-Streaming | Streaming |
|---------------|-----------|
| Complete response returned at once | Response arrives in small events |
| API assembles message | Your application assembles message |
| Simpler implementation | Lower latency but more complex |

---

# Streaming Event Flow

| Event | Purpose | Your Responsibility |
|--------|---------|---------------------|
| `message_start` | New message begins | Create empty message state |
| `content_block_start` | New block starts | Create block placeholder |
| `content_block_delta` | Partial content | Append fragment |
| `content_block_stop` | Block complete | Finalize block |
| `message_delta` | Updates metadata (`stop_reason`, usage) | Record metadata |
| `message_stop` | Message complete | Save assembled message |

---

# Streaming Lifecycle

```text
message_start
        ↓
content_block_start
        ↓
content_block_delta
        ↓
content_block_delta
        ↓
content_block_stop
        ↓
message_delta
        ↓
message_stop
```

Only after **`message_stop`** is the message complete.

---

# Handling Partial Tool Calls

`tool_use` inputs arrive as **partial JSON** across multiple `content_block_delta` events.

❌ Wrong

```text
Receive partial JSON

↓

Parse immediately
```

May fail because JSON is incomplete.

---

✅ Correct

```text
Collect all deltas

↓

content_block_stop

↓

Parse JSON

↓

Execute tool
```

---

# Conversation History Rule

Only save an assistant message **after**:

- Every content block is complete.
- `message_stop` has been received.

Never store partial streamed messages.

---

# Handling Interrupted Streams

If the stream ends before `message_stop`:

- Discard the partial assistant message.
- Do **not** save it to conversation history.
- Retry the request if appropriate.

---

# stop_reason

Check `stop_reason` before continuing.

| stop_reason | Meaning |
|--------------|---------|
| `tool_use` | Execute tool(s) |
| Other values | Continue normal handling |

---

# Decision Table

| Situation | Recommendation |
|------------|----------------|
| Long user-facing responses | Use streaming |
| Chat UI | Use streaming |
| Backend processing | Prefer non-streaming |
| Short responses | Non-streaming is simpler |

---

# Best Practices

- Assemble responses incrementally.
- Never parse partial `tool_use` JSON.
- Wait for `content_block_stop` before using a block.
- Wait for `message_stop` before saving conversation history.
- Discard incomplete streams after interruptions.
- Always inspect `stop_reason`.

---

# Key Takeaways

- Streaming returns events, not complete messages.
- Your application assembles the final response.
- `tool_use` JSON is incomplete until `content_block_stop`.
- Conversation history should only contain completed messages.
- Interrupted streams should be discarded, not saved.

---

# ⚠️ Exam Traps

❌ Streaming automatically builds the final message.

✅ Your application assembles every event.

❌ Parse tool inputs during `content_block_delta`.

✅ Wait until `content_block_stop`.

❌ Save partially streamed responses.

✅ Save only after `message_stop`.

❌ Ignore `stop_reason`.

✅ Check it before executing tools or continuing the loop.

---

# Self-Test

- What is the main difference between streaming and non-streaming responses?
- Which event indicates a complete message?
- Why can't `tool_use` JSON be parsed during `content_block_delta`?
- When is it safe to add a streamed response to conversation history?
- What should happen if a stream ends before `message_stop`?
- Why should you inspect `stop_reason`?

---

### Mental Shortcut

**Remember: "Collect → Close → Commit."**

- **Collect** event fragments.
- **Close** the block (`content_block_stop`) before using it.
- **Commit** the message only after `message_stop`.