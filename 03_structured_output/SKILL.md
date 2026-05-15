# Skill: Structured JSON Output

## What It Does
Forces Claude to return valid, typed JSON using system prompt engineering and safe parsing — no hallucinated fields, no markdown fences.

## When To Use
- Extracting structured data from unstructured text
- Building pipelines where downstream code consumes Claude's output
- Any time you need a predictable, parseable response shape

## Pattern

```python
import anthropic, os, json, re
from typing import TypeVar, Type
from pydantic import BaseModel, ValidationError

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
T = TypeVar("T", bound=BaseModel)

def extract_json(text: str) -> str:
    """Strip markdown fences and extract raw JSON."""
    # Remove ```json ... ``` or ``` ... ```
    clean = re.sub(r"```(?:json)?\n?(.*?)\n?```", r"\1", text, flags=re.DOTALL).strip()
    # Find first { or [ 
    for i, ch in enumerate(clean):
        if ch in "{[":
            return clean[i:]
    return clean

def ask_structured(prompt: str, schema: dict, system_extra: str = "") -> dict:
    """Get a structured JSON response matching the given schema."""
    schema_str = json.dumps(schema, indent=2)
    system = (
        f"You are a data extraction assistant. Respond ONLY with valid JSON matching this schema — "
        f"no explanation, no markdown, no preamble:\n\n{schema_str}"
    )
    if system_extra:
        system = f"{system_extra}\n\n{system}"
    
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system=system,
        messages=[{"role": "user", "content": prompt}]
    )
    raw = extract_json(response.content[0].text)
    return json.loads(raw)

def ask_pydantic(prompt: str, model_class: Type[T], system_extra: str = "") -> T:
    """Get a response parsed and validated as a Pydantic model."""
    schema = model_class.model_json_schema()
    data = ask_structured(prompt, schema, system_extra)
    return model_class.model_validate(data)

# --- Example Usage ---
class ProductReview(BaseModel):
    sentiment: str          # positive | negative | neutral
    score: float            # 1.0 - 5.0
    pros: list[str]
    cons: list[str]
    summary: str

if __name__ == "__main__":
    review_text = """
    This laptop is incredibly fast and the battery lasts all day. 
    The keyboard feels great. However, it runs hot under load and 
    the webcam quality is disappointing for the price.
    """
    result = ask_pydantic(
        f"Analyze this product review:\n{review_text}",
        ProductReview,
        "You are a product review analyst."
    )
    print(result.model_dump_json(indent=2))
```

## Key Principles
- **Schema in system prompt** — Claude follows schemas reliably when they're in the system role
- **Strip fences before parsing** — Claude sometimes wraps JSON in markdown despite instructions
- **Validate with Pydantic** — catch schema mismatches before they propagate downstream

## Tips
- Add `"additionalProperties": false` to your schema to prevent extra fields
- For complex schemas, include a one-shot example in the system prompt
- Retry once on `json.JSONDecodeError` with an added "Fix the JSON" message
