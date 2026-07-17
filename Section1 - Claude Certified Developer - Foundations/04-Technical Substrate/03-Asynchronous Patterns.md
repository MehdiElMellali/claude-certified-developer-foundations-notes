## Asynchronous Patterns

### Definition
Claude supports two asynchronous patterns, each designed for a different use case.

---

## 1. Async SDK

### Purpose
Allows your application to make API calls **without blocking** while waiting for the response.

### How it Works
- **Python:** `AsyncAnthropic` client with `async/await`.
- **TypeScript:** Standard `Anthropic` client is already Promise-based (`await`), so no separate async client is needed.

### Characteristics
- Response is still returned **in real time**.
- Your application can perform other tasks while waiting.
- Best for handling many concurrent requests.

### Best For
- Web servers
- Chat applications
- High-concurrency workloads

---

## 2. Message Batches API

### Purpose
Processes **large numbers of requests** as an offline batch.

### How it Works
1. Submit many requests.
2. Receive a batch ID.
3. Poll for completion.
4. Retrieve results when finished.

### Characteristics
- May take **up to 24 hours**.
- Lower **per-token cost**.
- Designed for offline processing.

### Best For
- Evaluation runs
- Bulk processing
- Data pipelines
- Large offline jobs

---

## Comparison

| Async SDK | Message Batches API |
|------------|---------------------|
| Real-time responses | Offline processing |
| Non-blocking | Bulk jobs |
| High concurrency | High volume |
| Immediate results | Delayed completion (up to 24h) |
| Optimized for responsiveness | Optimized for cost |

### Best Practices
- Use **Async SDK** when users are waiting for responses.
- Use **Message Batches API** for large offline workloads where cost is more important than speed.

### Key Takeaways
- Async SDK improves concurrency, not response speed.
- Message Batches API is for bulk offline jobs.
- Batch processing trades **latency** for **lower cost**.
- Choose based on whether responsiveness or cost is the priority.

### ⚠️ Exam Trap
Don't confuse these two patterns.

- **Async SDK** → Real-time + non-blocking.
- **Message Batches API** → Offline + lower cost + delayed results.

### Self-Test
- What problem does the Async SDK solve?
- Does Async SDK return responses in real time?
- What is the Message Batches API used for?
- Why would you choose Message Batches instead of Async SDK?
- How long can a batch job take?