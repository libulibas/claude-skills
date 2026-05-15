# Skill: Async and Concurrent API Calls

## What It Does
Uses `AsyncAnthropic` and `asyncio` to run multiple Claude API calls concurrently — dramatically improving throughput for parallel workloads.

## When To Use
- Processing multiple independent items simultaneously
- Building async web backends (FastAPI, aiohttp)
- Any scenario where sequential calls are too slow

## Pattern

```python
import anthropic, asyncio, os
from typing import Any

aclient = anthropic.AsyncAnthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

async def ask_async(prompt: str, system: str = "You are a helpful assistant.", label: str = "") -> dict:
    """Single async call, returns {label, result}."""
    response = await aclient.messages.create(
        model=MODEL, max_tokens=1024,
        system=system,
        messages=[{"role": "user", "content": prompt}]
    )
    return {"label": label or prompt[:40], "result": response.content[0].text}

async def run_parallel(tasks: list[dict], concurrency: int = 5) -> list[dict]:
    """
    Run tasks concurrently with a semaphore cap.
    tasks: list of {"prompt": str, "label": str, "system": str (optional)}
    """
    semaphore = asyncio.Semaphore(concurrency)
    
    async def bounded_ask(task: dict) -> dict:
        async with semaphore:
            return await ask_async(
                task["prompt"],
                task.get("system", "You are a helpful assistant."),
                task.get("label", "")
            )
    
    return await asyncio.gather(*[bounded_ask(t) for t in tasks], return_exceptions=True)

async def fan_out_and_synthesize(question: str, perspectives: list[str]) -> str:
    """Get multiple perspectives in parallel, then synthesize."""
    tasks = [
        {"prompt": question, "system": f"You are an expert {p}. Give your perspective.", "label": p}
        for p in perspectives
    ]
    results = await run_parallel(tasks)
    
    synthesis_prompt = "\n\n".join(
        f"**{r['label']} perspective:**\n{r['result']}" 
        for r in results if isinstance(r, dict)
    )
    final = await ask_async(
        f"Synthesize these expert perspectives into a balanced answer:\n\n{synthesis_prompt}",
        "You are a synthesis expert. Combine diverse viewpoints into coherent, balanced conclusions."
    )
    return final["result"]

async def main():
    # Example 1: Parallel independent tasks
    tasks = [
        {"prompt": f"What is the capital of {country}? One sentence.", "label": country}
        for country in ["France", "Japan", "Brazil", "Egypt", "Australia"]
    ]
    print("Running 5 geography questions in parallel...")
    results = await run_parallel(tasks, concurrency=5)
    for r in results:
        if isinstance(r, dict):
            print(f"  {r['label']}: {r['result'].strip()}")

    # Example 2: Fan-out to multiple experts then synthesize
    print("\nGetting multi-perspective answer...")
    answer = await fan_out_and_synthesize(
        "Should companies adopt a 4-day work week?",
        ["economist", "organizational psychologist", "HR professional"]
    )
    print(answer[:300] + "...")

if __name__ == "__main__":
    asyncio.run(main())
```

## Key Principles
- **`AsyncAnthropic`** — drop-in async version of the standard client
- **`asyncio.gather()`** — runs coroutines concurrently; use `return_exceptions=True` to handle individual failures
- **`asyncio.Semaphore(n)`** — caps concurrent requests to avoid rate limits
- **Never mix sync and async** — use either `anthropic.Anthropic` or `anthropic.AsyncAnthropic` consistently

## Tips
- Good concurrency cap: 5–10 for standard rate limits, lower for large prompts
- Check for `Exception` instances in `gather` results when using `return_exceptions=True`
- For FastAPI: use `AsyncAnthropic` and `await` directly in route handlers — no extra wiring needed
- `asyncio.as_completed()` gives results as they finish rather than waiting for all
