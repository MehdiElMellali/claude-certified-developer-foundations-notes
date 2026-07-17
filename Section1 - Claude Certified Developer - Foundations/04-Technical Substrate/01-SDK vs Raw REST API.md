## SDK vs Raw REST API

### Definition
Claude can be accessed in two ways:
1. **Raw REST API**
2. **Official SDK**

Both communicate with the **same Claude API** and **same models**.

### Comparison

| Raw REST API | Official SDK |
|---------------|--------------|
| Send HTTP requests manually | Provides a convenient wrapper over the REST API |
| Build JSON requests yourself | Builds requests automatically |
| Handle authentication manually | Manages authentication |
| Handle retries manually | Handles retries |
| Parse JSON responses yourself | Parses responses automatically |
| More boilerplate code | Less boilerplate code |

### SDK Benefits
- Simplifies API calls.
- Handles authentication.
- Constructs requests.
- Retries failed requests.
- Parses responses.
- Reduces boilerplate code.

### Key Idea
The SDK is a **thin convenience layer** over the REST API.

It does **not**:
- Change the Claude model.
- Add new capabilities.
- Use a different API.

### Best Practice
- Use the **official SDK** for most applications.
- Use **Raw REST API** only when you need full control or when an SDK is unavailable.

### Key Takeaways
- SDK and REST access the same API.
- SDK makes development easier.
- REST requires manual HTTP requests.
- The SDK reduces repetitive code.

### ⚠️ Exam Trap
Using the SDK **does not** change how Claude works.
It only simplifies interacting with the same underlying REST API.

### Self-Test
- What are the two ways to access Claude?
- Do SDK and REST use different APIs?
- What tasks does the SDK automate?
- When might you use Raw REST instead of an SDK?