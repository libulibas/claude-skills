# Skill: Claude as Judge / Evaluator

## What It Does
Uses a separate Claude call to evaluate, score, and compare outputs — enabling automated quality control, A/B testing of prompts, and self-improvement loops.

## When To Use
- Automated testing of prompt variations
- Quality-gating outputs before showing users
- Building evals for your Claude-powered features
- Comparing two candidate answers and picking the better one

## Pattern

```python
import anthropic, os, json
from dataclasses import dataclass

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

@dataclass
class Evaluation:
    score: float          # 0.0 – 1.0
    label: str            # e.g. "good", "needs_improvement", "poor"
    reasoning: str
    suggestions: list[str]
    passed: bool          # score >= threshold

def judge(
    task: str,
    response: str,
    criteria: list[str],
    threshold: float = 0.7
) -> Evaluation:
    """Score a single response against criteria."""
    criteria_str = "\n".join(f"{i+1}. {c}" for i, c in enumerate(criteria))
    result = client.messages.create(
        model=MODEL, max_tokens=512,
        system=(
            "You are a rigorous evaluator. Score responses against criteria. "
            "Respond ONLY with valid JSON: "
            '{"score": 0.0-1.0, "label": "good|needs_improvement|poor", '
            '"reasoning": "...", "suggestions": ["..."]}'
        ),
        messages=[{"role": "user", "content": (
            f"Task: {task}\n\n"
            f"Response to evaluate:\n{response}\n\n"
            f"Evaluation criteria:\n{criteria_str}"
        )}]
    )
    raw = result.content[0].text.strip()
    data = json.loads(raw)
    return Evaluation(
        score=data["score"],
        label=data["label"],
        reasoning=data["reasoning"],
        suggestions=data.get("suggestions", []),
        passed=data["score"] >= threshold
    )

def compare(task: str, response_a: str, response_b: str, criteria: list[str]) -> dict:
    """Compare two responses, return winner and reasoning."""
    result = client.messages.create(
        model=MODEL, max_tokens=512,
        system=(
            "You are an impartial judge. Compare two responses and pick the better one. "
            "Respond ONLY with JSON: "
            '{"winner": "A" or "B" or "tie", "reasoning": "...", "scores": {"A": 0.0-1.0, "B": 0.0-1.0}}'
        ),
        messages=[{"role": "user", "content": (
            f"Task: {task}\n\n"
            f"Response A:\n{response_a}\n\n"
            f"Response B:\n{response_b}\n\n"
            f"Criteria: {', '.join(criteria)}"
        )}]
    )
    return json.loads(result.content[0].text.strip())

def generate_and_gate(prompt: str, criteria: list[str], threshold: float = 0.75, max_attempts: int = 3) -> str:
    """Generate a response, evaluate it, retry if below threshold."""
    for attempt in range(max_attempts):
        response = client.messages.create(
            model=MODEL, max_tokens=1024,
            messages=[{"role": "user", "content": prompt}]
        )
        text = response.content[0].text
        eval_result = judge(prompt, text, criteria, threshold)
        print(f"Attempt {attempt+1}: score={eval_result.score:.2f} ({eval_result.label})")
        if eval_result.passed:
            return text
        # Feed suggestions back as refinement prompt
        suggestions = "\n".join(f"- {s}" for s in eval_result.suggestions)
        prompt = f"{prompt}\n\nImprove based on this feedback:\n{suggestions}"
    return text  # Return best attempt even if below threshold

# --- Example Usage ---
if __name__ == "__main__":
    criteria = [
        "Accurate and factually correct",
        "Concise (under 100 words)",
        "Uses a concrete example",
        "Suitable for a non-technical audience"
    ]
    result = generate_and_gate(
        "Explain what an API is.",
        criteria,
        threshold=0.80
    )
    print(f"\nFinal response:\n{result}")
```

## Key Principles
- **Use a separate call for evaluation** — don't ask the same call to grade itself
- **JSON-only judge output** — makes scores programmatically actionable
- **Threshold gating** — fail fast, retry with feedback rather than accepting bad output
- **Comparison beats absolute scoring** — `compare()` is more reliable than absolute scores for close calls

## Tips
- Use a higher-capability model as judge than the one generating responses
- For A/B testing prompts, run `compare()` across 20+ example inputs and aggregate winners
- Include "reasoning" in judge output — it's useful for debugging and improving prompts
- Randomize A/B order in `compare()` calls to reduce position bias
