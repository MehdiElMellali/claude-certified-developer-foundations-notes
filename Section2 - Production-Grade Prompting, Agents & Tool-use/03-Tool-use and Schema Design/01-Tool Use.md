# Tool Use

## Definition

Tool Use allows Claude to request that your application execute external functions.

Claude **does not execute tools**.

Your application executes them.

---

# Tool Use Loop

## Flow

1. Define tool schema
2. Send user message
3. Claude returns `tool_use`
4. Application executes tool
5. Application returns `tool_result`
6. Claude continues the response

### Important

Claude never calls functions directly.

Your application is responsible for:

- Running the tool
- Returning the result
- Preserving conversation history

---

# Tool Use Ownership

| Claude | Your Application |
|---------|------------------|
| Selects the tool | Executes the tool |
| Generates tool arguments | Calls your function |
| Waits for the result | Sends `tool_result` |
| Continues reasoning | Maintains conversation state |

---

# Message Blocks

## Four Block Types

| Block | Purpose |
|--------|----------|
| `text` | Claude's normal response |
| `tool_use` | Tool request |
| `tool_result` | Tool execution result |
| `thinking` | Reasoning (Extended Thinking only) |

---

# Critical Pairing Rule

Every

`tool_use`

must be immediately followed by

`tool_result`

using the same

`tool_use_id`

Otherwise

↓

API Validation Error

---

# Thinking Block Rule

Thinking blocks

- cannot be modified
- cannot be summarized
- cannot be removed

Always return them unchanged.

---

# Tool Schema

Every tool has three parts.

## Name

Use clear, specific names.

✅

```
get_account_balance
```

❌

```
get_data
```

---

## Description

Most important field.

Claude primarily selects tools based on:

- Description
- Name

Not parameter types.

Write descriptions with:

- When to use
- When NOT to use

Example

```
Use this tool to retrieve account balances.

Do NOT use for transaction history.
```

---

## Input Schema

Defines:

- Parameters
- Types
- Required fields

Use JSON Schema.

---

# Required vs Optional Fields

| Required | Optional |
|-----------|-----------|
| Needed for every call | Has sensible defaults |
| Put in `required` array | Omit from `required` |

### Best Practice

Only mark fields as required when absolutely necessary.

---

# Tool Selection Best Practices

✅ Specific names

✅ Clear descriptions

✅ Exclusion conditions

✅ Proper required fields

❌ Overlapping descriptions

❌ Generic names

---

# Exclusion Conditions

Good descriptions explain:

- When to use
- When NOT to use

Example

Tool A

```
Use for searching new information.

Do not use if the answer already exists in cache.
```

Tool B

```
Use only for cached results from this session.
```

This prevents wrong tool selection.

---

# Parallel vs Sequential Tool Calls

## Parallel

Independent tasks.

Claude can issue multiple

`tool_use`

blocks.

Faster.

---

## Sequential

Second tool depends on first.

Run:

Tool A

↓

Result

↓

Tool B

---

# Decision Table

| Situation | Recommendation |
|------------|----------------|
| Independent tools | Parallel |
| Dependent tools | Sequential |
| Similar tools | Merge into one tool |
| Shared parameters | Add better descriptions |

---

# MCP (Model Context Protocol)

## Definition

MCP is a standard protocol that lets Claude use tools provided by external servers.

Instead of writing tool schemas yourself,

an MCP server provides them.

---

# Manual Tool vs MCP

| Manual Schema | MCP |
|---------------|-----|
| You write schemas | Server provides schemas |
| You maintain tools | Server maintains tools |
| Full control | Less implementation work |

---

# MCP Workflow

Instead of

```
Write Schema
```

You

↓

Connect to MCP Server

↓

Receive tool definitions

↓

Claude selects tools

↓

Application executes them

---

# MCP Transports

| Transport | Use Case |
|------------|-----------|
| stdio | Local server |
| Streamable HTTP | Remote server |

### Note

SSE-only transport

↓

Deprecated

Use

↓

Streamable HTTP

---

# MCP Best Practices

- Register only needed servers.
- Reduce context usage.
- Enable only required tools.
- Use deferred loading when possible.

---

# Best Practices

- Keep tool descriptions specific.
- Always include exclusion conditions.
- Preserve every message block.
- Match every `tool_use` with a `tool_result`.
- Use MCP when a mature server already exists.

---

# Key Takeaways

- Claude selects tools; your app executes them.
- Tool descriptions drive tool selection.
- Every `tool_use` requires a matching `tool_result`.
- Thinking blocks must be preserved.
- MCP provides ready-made tool schemas.
- Streamable HTTP is preferred over deprecated SSE transport.

---

# ⚠️ Exam Traps

❌ Claude does NOT execute tools.

❌ Tool names alone do NOT determine selection.

❌ Descriptions are the strongest routing signal.

❌ Missing `tool_result` → Validation Error.

❌ Wrong `tool_use_id` → Validation Error.

❌ Never edit thinking blocks.

❌ MCP does NOT change the Tool Use loop.

❌ SSE transport is deprecated.

---

# Self-Test

- Who executes the tool: Claude or your application?
- What are the four message block types?
- Why are tool descriptions more important than tool names?
- When should a parameter be required?
- What is an exclusion condition?
- When should tool calls be parallel?
- When should they be sequential?
- What is MCP?
- When should you use MCP instead of manual schemas?
- Which transport is recommended for new MCP integrations?