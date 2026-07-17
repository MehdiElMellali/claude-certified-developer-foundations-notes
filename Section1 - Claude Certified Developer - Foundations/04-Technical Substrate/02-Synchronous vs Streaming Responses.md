## Synchronous vs Streaming Responses

### Definition
Claude can return responses using different response modes.

### Synchronous Response
A synchronous request waits until the **entire response** is generated before returning it.

**Best for:**
- Short responses
- Backend processing
- Tasks where immediate output is unnecessary

### Streaming Response
A streaming request returns the response **piece by piece** as it is generated.

**Best for:**
- Chat applications
- Long responses
- Better user experience

### Comparison

| Synchronous | Streaming |
|--------------|-----------|
| Complete response returned at once | Response arrives incrementally |
| User waits for completion | User sees output immediately |
| Simpler implementation | Better perceived performance |
| Ideal for short tasks | Ideal for long responses |

### How Streaming Works
- Uses the same HTTP connection.
- Sends data using **Server-Sent Events (SSE)**.
- The client receives chunks and reconstructs the final response.

### Best Practices
- Use **Synchronous** for simple or background tasks.
- Use **Streaming** when users are waiting for long responses.
- Handle interrupted streams gracefully.

### Key Takeaways
- Synchronous waits for the complete response.
- Streaming delivers output as it is generated.
- Streaming improves user experience.
- Claude streaming uses **Server-Sent Events (SSE)**.

### ⚠️ Exam Trap
Streaming **does not** use a different model or API.
It simply changes **how the response is delivered**.

### Self-Test
- What is a synchronous response?
- When should you use streaming?
- What protocol does Claude use for streaming?
- Why does streaming improve the user experience?