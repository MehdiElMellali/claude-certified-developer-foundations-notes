# How LLMs Behave

## Sampling
### Definition
Sampling is the process a language model uses to choose the next token from a probability distribution.
### How it Works
- The model predicts probabilities for possible next tokens
- Its samples one token instead of always choosing the most likely one.
### Temperature

| Lower Temperature | Higher Temperature |
|-------------------|--------------------|
| More predictable | More diverse |
| More repeatable | More creative |
| Less randomness | More randomness |
---------------------------------------
### Non-Determinism
- The same prompt can produce different outputs
- Different wording does not mean the answer is worng
- This behavior is a normal property of LLMs

### Claude API Notes
- Newest Claude models **do not support** custom sampling parameters.
- Using `temperature`, `top_p`, or `top_k` returns a **400 error**.
- Behavior should be controlled through **prompt engineering** instead.
### Important
- Temperature `0` makes outputs **more repeatable**.
- Temperature `0` **does not guarantee** identical outputs.
### Best Practice
- Check the latest API documentation before using sampling parameters.
- Prefer prompting over sampling controls on newer Claude models.
### Key Takeaways
- Sampling chooses the next token probabilistically.
- Lower temperature → more consistent output.
- Higher temperature → more varied output.
- Same prompt can return different answers.
- New Claude models steer behavior through prompts, not sampling parameters.

### Self-Test
- What is sampling?
- How does temperature affect output?
- Why can the same prompt produce different responses?
- Does temperature `0` guarantee identical outputs?
- What happens if you send `temperature` to the newest Claude models?
