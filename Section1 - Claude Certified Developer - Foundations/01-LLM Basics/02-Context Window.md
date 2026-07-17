# How LLMs Behave

## Context Window
The context window is the maximum number of token a model can process in a single request.
### Includes
- System prompt
- Conversation history
- User Propmt
- Retrieved documents
- Tool result
- Model output
### Fixed Budget
The context window is a fixed token budget by share both output and input
### Edge Cases
#### 1.input exceed the context window
- request is rejected
- validation error occured befor generation starts

#### 2.Generation reaches the context limit
- Model stop generation
- return the partial response
- Stop reason:
 - `model_context_window_exceeded`
### Best Practices
- Trim old conversation history
- Summerize previous message
- keep prompt concise
### Development vs Production

| Development | Production |
|-------------|------------|
| Short prompts | Long prompts |
| Rarely hits limit | Frequently hits limit |
| Easy to test | Requires history management |
### Key Takeaways
- Context window = fixed token budget
- input and output share the same limit
- Large input → validation error
- Limit reached during generation → partial output + `model_context_window_exceeded`
- Application shold trim or summerize history
### Self-Test
- What counts toward the context window?
- What happens if the input is already too large?
- What happens if generation reaches the limit?
- Why is trimming conversation history important?
