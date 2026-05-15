# Skill: Prompt Caching for Repeated Context

## What It Does
Uses Anthropic's prompt caching to avoid re-processing large static context (system prompts, documents, tool lists) on every API call — reducing latency by up to 85% and cost by up to 90% on cached tokens.

## When To Use
- Large system prompts used across many requests (> ~1000 tokens)
- Document QA where the same PDF/text is queried repeatedly
- Tool-heavy agents with large tool specs
- Few-shot prompts with many examples

## Pattern

```python
import anthropic, os

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

# Simulate a large document (in practice, load from file)
LARGE_DOCUMENT = """
[Your large document content here — e.g. a legal contract, codebase, manual.
The minimum cacheable block is ~1024 tokens for Sonnet/Opus, 2048 for Haiku.
Below that threshold, caching has no effect.]
""" * 50  # multiplied to ensure we exceed the threshold

def ask_about_document(question: str, document: str = LARGE_DOCUMENT) -> tuple[str, dict]:
    """
    Query a large document with caching on the document content.
    Returns (answer, usage_stats)
    """
    response = client.messages.create(
        model=MODEL,
        max_tokens=1024,
        system=[
            {
                "type": "text",
                "text": "You are a document analysis assistant. Answer questions based on the provided document.",
                "cache_control": {"type": "ephemeral"}  # Cache this block
            },
            {
                "type": "text",
                "text": f"Document:\n{document}",
                "cache_control": {"type": "ephemeral"}  # Cache this block
            }
        ],
        messages=[{"role": "user", "content": question}]
    )
    usage = {
        "input_tokens": response.usage.input_tokens,
        "output_tokens": response.usage.output_tokens,
        "cache_creation_tokens": getattr(response.usage, "cache_creation_input_tokens", 0),
        "cache_read_tokens": getattr(response.usage, "cache_read_input_tokens", 0),
    }
    return response.content[0].text, usage

def demo_caching():
    questions = [
        "What is the main topic of this document?",
        "Summarize the key points.",
        "What are the most important details?",
    ]
    for i, q in enumerate(questions):
        answer, usage = ask_about_document(q)
        cache_hit = usage["cache_read_tokens"] > 0
        print(f"\nQ{i+1}: {q}")
        print(f"A: {answer[:150]}...")
        print(f"Usage: {usage} | Cache hit: {cache_hit}")

if __name__ == "__main__":
    demo_caching()
```

## Key Principles
- **`cache_control: {"type": "ephemeral"}`** marks a block for caching — add to system blocks or user content blocks
- **First call creates cache** — `cache_creation_input_tokens` will be non-zero
- **Subsequent calls read cache** — `cache_read_input_tokens` non-zero = saved cost
- **Cache lasts 5 minutes** (resets on each use) — works well for bursty workloads
- **Minimum size**: ~1024 tokens for Sonnet, ~2048 for Haiku — smaller blocks won't be cached

## Tips
- Check `cache_read_input_tokens` in `response.usage` to confirm cache hits
- Put the most static content first (system instructions, then docs, then dynamic content)
- Don't cache content that changes per-user (PII, personalized data)
- Cache read tokens cost ~10% of normal input tokens — huge savings on large docs
