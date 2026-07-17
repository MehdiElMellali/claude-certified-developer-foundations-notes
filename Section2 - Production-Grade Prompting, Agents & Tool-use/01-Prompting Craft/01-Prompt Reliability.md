# Prompt Reliability

## Main Idea

When a prompt fails, **don't just add more words**.

First **diagnose the failure**, then apply the correct prompting technique.

---

# Four Prompting Techniques

| Technique | Purpose | When to Use |
|------------|---------|-------------|
| **System Prompt** | Defines behavior and rules | Wrong content, scope, or tone |
| **XML Tags** | Separates instructions, data, and examples | Avoid confusion between prompt parts |
| **Few-shot Examples** | Demonstrates the desired output pattern | Wrong output structure |
| **Output Constraints** | Restricts the output format | Wrong response shape (JSON, labels, etc.) |

---

# 1. System Prompt

### Definition

Persistent instructions that define Claude's behavior throughout the conversation.

### Controls

- Role
- Scope
- Tone
- Rules
- Output expectations

### Example

```
You are a support classifier.
```

### Best Use

When Claude:
- changes role
- answers outside scope
- changes writing style

---

# 2. XML Tags

### Definition

Use XML tags to separate different parts of a prompt.

### Example

```xml
<ticket>...</ticket>

<sample_input>...</sample_input>

<ideal_output>...</ideal_output>
```

### Why?

Helps Claude distinguish:

- Instructions
- User data
- Examples

---

# 3. Few-shot Examples

### Definition

Provide one or more input-output examples.

### Purpose

Show the exact output format.

### Example

Input

```
API returns 429
```

Output

```
TECHNICAL
```

### Important

Examples **guide** the model.

They **do not train** the model.

---

# 4. Output Constraints

### Definition

Specify exactly what Claude must return.

### Examples

Instead of

```
Classify this ticket.
```

Use

```
Return exactly ONE of:

BILLING

TECHNICAL

ESCALATION

Return ONLY the label.
```

### Why?

Makes output predictable for downstream code.

---

# Diagnosing Prompt Failures

| Failure | Missing Technique |
|----------|-------------------|
| Wrong output format | Output Constraint |
| Wrong content / scope | System Prompt |
| Correct task but wrong structure | Few-shot |
| Breaks on edge cases | Additional constraint or example |

---

# Iteration Rule

❌ Don't

```
Prompt

↓

Wrong

↓

Add more text

↓

Wrong

↓

Add more text
```

✅ Do

```
Prompt

↓

Wrong

↓

Diagnose failure

↓

Apply correct technique

↓

Test again
```

---

# Structured Outputs

### Definition

Instead of asking Claude to produce JSON,

the API enforces a JSON Schema.

### Benefits

- Guaranteed valid JSON
- No parser failures
- Better production reliability

---

# Two Types

## JSON Outputs

Constrain the final response.

Uses:

- JSON Schema

Perfect for

- APIs

- Data extraction

- Structured responses

---

## Strict Tool Use

Constrains tool arguments.

Ensures:

Tool inputs match the schema before execution.

---

# Prompt Constraints vs Structured Outputs

| Prompt Instructions | Structured Outputs |
|---------------------|--------------------|
| Claude tries to follow instructions | API enforces the schema |
| Can fail on edge cases | Guaranteed schema (except refusal/truncation) |
| Less reliable | Production-grade |

---

# Limitations

Structured Outputs

- First request is slower (schema compilation)
- Slightly increases input tokens
- Doesn't guarantee success if:
  - refusal
  - max_tokens reached
- Cannot be used with assistant prefilling

---

# Best Practices

- Diagnose before rewriting prompts.
- Use the smallest technique needed.
- Use XML tags to separate content.
- Use Few-shot when structure matters.
- Use Output Constraints for fixed formats.
- Use Structured Outputs in production instead of prompt-only JSON instructions.

---

# Key Takeaways

- Diagnose first.
- Add the missing technique.
- Don't keep making prompts longer.
- Prompt instructions guide the model.
- Structured Outputs enforce the schema.

---

# ⚠️ Exam Traps

❌ Few-shot does NOT train the model.

❌ XML tags don't improve intelligence.

❌ "Return JSON" is NOT as reliable as Structured Outputs.

❌ More prompt text is NOT always the solution.

❌ Prompt constraints are weaker than API-enforced schemas.

---

# Self-Test

- When should you use a System Prompt?
- When are XML tags useful?
- What problem do Few-shot examples solve?
- What are Output Constraints?
- What is Structured Outputs?
- Why is Structured Outputs more reliable than prompt instructions?
- When should Strict Tool Use be enabled?