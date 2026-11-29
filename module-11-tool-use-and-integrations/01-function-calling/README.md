# Function Calling

## Learning Objectives

- Explain how function calling works at the protocol level.
- Implement the complete tool-use loop.
- Return tool results and errors correctly.

## Theory

### The Core Idea

The model **cannot execute code**. Instead, you describe tools to it; when it decides a tool is needed, it emits a **structured request** (tool name + JSON arguments). **Your code** executes the tool and sends the result back; the model then continues.

```
1. You → model:   messages + tool definitions
2. Model → you:   "call get_weather({"city": "Guadalajara"})"   (stop reason: tool use)
3. You:           execute get_weather → {"temp_c": 24, "conditions": "sunny"}
4. You → model:   previous messages + tool call + tool result
5. Model → you:   "It's 24 °C and sunny in Guadalajara."         (stop reason: end)
```

Models are trained (during SFT/RL) to produce these structured calls in a special format, which the API converts to JSON for you.

### Tool Definition (OpenAI-Compatible Format)

```json
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get the current weather for a city. Use when the user asks about current weather conditions.",
    "parameters": {
      "type": "object",
      "properties": {
        "city": {"type": "string", "description": "City name, e.g. 'Guadalajara'"},
        "units": {"type": "string", "enum": ["celsius", "fahrenheit"], "default": "celsius"}
      },
      "required": ["city"]
    }
  }
}
```

Anthropic's format uses `name`, `description`, and `input_schema` (the same JSON Schema idea). Gemini uses `function_declarations`.

### `tool_choice`

- `auto`: the model decides (default).
- `none`: no tools.
- `required` / forcing a specific tool: available on some providers and models; others restrict forced tool use, so check the docs.

### The Loop in Python (OpenAI-Compatible, Free)

```python
import json
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")  # or Gemini/Groq
MODEL = "qwen2.5:7b"   # a model with tool-calling support

def get_weather(city: str, units: str = "celsius") -> dict:
    return {"city": city, "temp": 24, "units": units, "conditions": "sunny"}   # stub

TOOLS = [{"type": "function", "function": {
    "name": "get_weather", "description": "Get the current weather for a city.",
    "parameters": {"type": "object", "properties": {
        "city": {"type": "string"}, "units": {"type": "string", "enum": ["celsius", "fahrenheit"]}},
        "required": ["city"]}}}]
REGISTRY = {"get_weather": get_weather}

messages = [{"role": "user", "content": "Should I bring an umbrella in Guadalajara today?"}]
while True:
    resp = client.chat.completions.create(model=MODEL, messages=messages, tools=TOOLS)
    msg = resp.choices[0].message
    messages.append(msg.model_dump(exclude_none=True))
    if not msg.tool_calls:
        print(msg.content); break
    for call in msg.tool_calls:
        try:
            args = json.loads(call.function.arguments)
            result = REGISTRY[call.function.name](**args)
        except Exception as e:                       # report errors back to the model
            result = {"error": f"{type(e).__name__}: {e}"}
        messages.append({"role": "tool", "tool_call_id": call.id, "content": json.dumps(result)})
```

### Important Details

- **Parallel tool calls:** a single response may contain several calls. Execute them (concurrently if safe) and return **all** results.
- **Errors:** return errors as tool results (with an error flag where the API supports one) so the model can recover; don't crash.
- **Validation:** validate the arguments before execution. Models can produce invalid or malicious input.
- **Loop limits:** cap the number of iterations to prevent runaway loops.
- **Parse arguments as JSON**, never with string matching.

## Practice

### 🧪 Lab 1: Calculator + Unit Converter

Implement `calculate(expression)` (with a safe evaluator such as `ast`-based parsing; **never `eval`**) and `convert_units(value, from_unit, to_unit)`. Test 20 questions that need zero, one, or several tool calls. Report the accuracy with and without tools.

### 🧪 Lab 2: Three Providers

Run the same tool loop on a local model (Ollama), Gemini (free), and Groq (free). Compare tool selection accuracy and argument correctness on 15 prompts.

### ✍️ Exercise

Draw a sequence diagram of a tool-use conversation with two parallel tool calls followed by a final answer.

## Key Takeaways

- Models request tools; your code executes them.
- The loop: call → execute → return results → repeat until there are no tool calls.
- Validate inputs, return errors as results, cap iterations.

## References

- Anthropic, *Tool use with Claude* (docs).
- OpenAI, *Function calling* guide.
- Google, *Function calling with the Gemini API*.
- Schick, T. et al. (2023). *Toolformer*. arXiv:2302.04761.
