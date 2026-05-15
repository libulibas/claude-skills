# Skill: Batch Processing with Message Batches API

## What It Does
Processes large volumes of Claude requests asynchronously at 50% cost using Anthropic's Message Batches API — ideal for bulk classification, extraction, or generation tasks.

## When To Use
- Processing 100s–1000s of items (documents, records, prompts)
- Non-real-time tasks where you can wait for results
- Cost-sensitive workloads where 50% savings matter

## Pattern

```python
import anthropic, os, json, time
from pathlib import Path

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

def create_batch(items: list[dict], system: str = "You are a helpful assistant.") -> str:
    """
    items: list of {"id": str, "prompt": str}
    Returns batch_id
    """
    requests = [
        {
            "custom_id": item["id"],
            "params": {
                "model": MODEL,
                "max_tokens": 512,
                "system": system,
                "messages": [{"role": "user", "content": item["prompt"]}]
            }
        }
        for item in items
    ]
    batch = client.messages.batches.create(requests=requests)
    print(f"Batch created: {batch.id} ({len(requests)} requests)")
    return batch.id

def wait_for_batch(batch_id: str, poll_interval: int = 30) -> dict:
    """Poll until batch completes, return results dict {custom_id: response_text}."""
    while True:
        batch = client.messages.batches.retrieve(batch_id)
        status = batch.processing_status
        counts = batch.request_counts
        print(f"Status: {status} | Processing: {counts.processing} | Done: {counts.succeeded + counts.errored}")
        
        if status == "ended":
            break
        time.sleep(poll_interval)
    
    # Collect results
    results = {}
    for result in client.messages.batches.results(batch_id):
        if result.result.type == "succeeded":
            results[result.custom_id] = result.result.message.content[0].text
        else:
            results[result.custom_id] = f"ERROR: {result.result.error}"
    return results

def batch_classify(texts: list[str], categories: list[str]) -> dict[str, str]:
    """Classify a list of texts. Returns {text_id: category}."""
    cat_list = ", ".join(categories)
    items = [
        {"id": f"text_{i}", "prompt": f"Classify into one of [{cat_list}]. Reply with ONLY the category name.\n\n{text}"}
        for i, text in enumerate(texts)
    ]
    system = f"You are a text classifier. Always reply with exactly one category from: {cat_list}"
    batch_id = create_batch(items, system)
    return wait_for_batch(batch_id)

# --- Example Usage ---
if __name__ == "__main__":
    texts = [
        "The quarterly revenue exceeded expectations by 23%.",
        "The server keeps throwing a 500 error on login.",
        "I love how the new design looks!",
        "Please reset my password.",
        "The merger was approved by the board yesterday.",
    ]
    categories = ["finance", "technical_issue", "feedback", "support_request", "news"]
    results = batch_classify(texts, categories)
    for text_id, category in results.items():
        idx = int(text_id.split("_")[1])
        print(f"[{category}] {texts[idx][:60]}...")
```

## Key Principles
- **Batches are async** — submit, poll, collect; don't block your main thread during processing
- **Custom IDs are your keys** — use meaningful IDs to match results back to inputs
- **50% cheaper** — same models, half the cost, results within 24 hours
- **Max 10,000 requests per batch** — split larger workloads into multiple batches

## Tips
- Save `batch_id` to disk — batches persist even if your process crashes
- Check `result.result.type == "succeeded"` before accessing `.message`
- For classification, instruct Claude to reply with ONLY the label — saves tokens and eases parsing
