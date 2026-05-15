# Skill: Tool Use / Function Calling

## What It Does
Lets Claude call Python functions — routing tool calls automatically and feeding results back for a final answer.

## When To Use
- Giving Claude access to real-time data (weather, APIs, databases)
- Building agents that take actions (search, compute, write files)
- Any task requiring capabilities beyond language (math, current info, code execution)

## Pattern

```python
import anthropic, os, json
from typing import Callable

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

# --- Define tools as (spec, function) pairs ---
def get_weather(city: str) -> dict:
    # Replace with real API call
    return {"city": city, "temperature": 22, "condition": "Partly cloudy", "humidity": 65}

def calculate(expression: str) -> dict:
    try:
        result = eval(expression, {"__builtins__": {}})  # safe eval
        return {"result": result, "expression": expression}
    except Exception as e:
        return {"error": str(e)}

TOOLS = [
    {
        "name": "get_weather",
        "description": "Get current weather for a city.",
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string", "description": "City name"}},
            "required": ["city"]
        }
    },
    {
        "name": "calculate",
        "description": "Evaluate a mathematical expression.",
        "input_schema": {
            "type": "object",
            "properties": {"expression": {"type": "string", "description": "Math expression to evaluate"}},
            "required": ["expression"]
        }
    }
]

TOOL_FUNCTIONS: dict[str, Callable] = {
    "get_weather": get_weather,
    "calculate": calculate,
}

def run_agent(user_message: str, max_iterations: int = 5) -> str:
    messages = [{"role": "user", "content": user_message}]
    
    for _ in range(max_iterations):
        response = client.messages.create(
            model=MODEL, max_tokens=1024,
            tools=TOOLS, messages=messages
        )
        
        # No tool calls — we have our final answer
        if response.stop_reason == "end_turn":
            return next((b.text for b in response.content if hasattr(b, "text")), "")
        
        # Process tool calls
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                fn = TOOL_FUNCTIONS.get(block.name)
                result = fn(**block.input) if fn else {"error": f"Unknown tool: {block.name}"}
                print(f"  [Tool] {block.name}({block.input}) → {result}")
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": json.dumps(result)
                })
        
        # Feed results back
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
    
    return "Max iterations reached."

if __name__ == "__main__":
    questions = [
        "What's the weather in Dubai and what's 15% of the temperature?",
        "Calculate the area of a circle with radius 7.5",
    ]
    for q in questions:
        print(f"\nQ: {q}")
        print(f"A: {run_agent(q)}")
```

## Key Principles
- **Check `stop_reason`** — `"tool_use"` means Claude wants to call a function; `"end_turn"` means it's done
- **Feed results back as `tool_result`** blocks — Claude won't continue without them
- **Cap iterations** — prevents infinite agentic loops
- **Separate specs from functions** — keeps tool definitions declarative and testable

## Tips
- Keep tool descriptions precise — Claude picks tools based on the description
- Return structured dicts from tool functions — Claude handles JSON naturally
- For long-running tools, consider streaming the agentic loop with status updates
