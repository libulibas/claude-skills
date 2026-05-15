# Skill: Streaming Responses

## What It Does
Streams Claude's response token-by-token for real-time display, reducing perceived latency in UIs and CLIs.

## When To Use
- Chat UIs where you want text to appear as it's generated
- Long-form generation (reports, articles) where users wait
- Agentic loops where you want live visibility into reasoning

## Pattern

```python
import anthropic
import os
import sys

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

def stream_response(prompt: str, system: str = "You are a helpful assistant.") -> str:
    """Stream response to stdout, return complete text."""
    full_text = []
    
    with client.messages.stream(
        model="claude-sonnet-4-20250514",
        max_tokens=2048,
        system=system,
        messages=[{"role": "user", "content": prompt}]
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
            full_text.append(text)
    
    print()  # newline after stream ends
    return "".join(full_text)

def stream_with_callback(prompt: str, on_token, on_complete=None) -> str:
    """Stream with custom callbacks — useful for web frameworks."""
    full_text = []
    
    with client.messages.stream(
        model="claude-sonnet-4-20250514",
        max_tokens=2048,
        messages=[{"role": "user", "content": prompt}]
    ) as stream:
        for text in stream.text_stream:
            on_token(text)
            full_text.append(text)
        
        final = stream.get_final_message()
    
    result = "".join(full_text)
    if on_complete:
        on_complete(result, final.usage)
    return result

# --- Example: FastAPI SSE streaming ---
# from fastapi import FastAPI
# from fastapi.responses import StreamingResponse
# app = FastAPI()
#
# @app.get("/chat")
# async def chat(q: str):
#     async def generate():
#         with client.messages.stream(...) as stream:
#             for text in stream.text_stream:
#                 yield f"data: {text}\n\n"
#     return StreamingResponse(generate(), media_type="text/event-stream")

if __name__ == "__main__":
    prompt = " ".join(sys.argv[1:]) if len(sys.argv) > 1 else "Explain quantum entanglement simply."
    print(f"Streaming response for: {prompt}\n" + "="*50 + "\n")
    stream_response(prompt)
```

## Key Principles
- Use `client.messages.stream()` context manager — handles cleanup automatically
- `stream.text_stream` yields text deltas; `stream.get_final_message()` gives complete usage stats
- Always `flush=True` when printing to stdout for real-time display

## Tips
- For web apps, use Server-Sent Events (SSE) or WebSockets
- Accumulate `full_text` if you need the complete response after streaming
- Check `final.usage` for token counts — available only after stream ends
