# Skill: Context Injection Pattern

## What It Does
Dynamically injects relevant context (user profile, session state, domain knowledge) into every Claude API call without repeating yourself in code.

## When To Use
- Multi-turn apps where each request needs shared state
- Domain-specific assistants (legal, medical, technical) needing background knowledge
- Personalized experiences using user profile data

## Pattern

```python
import anthropic
import os
from dataclasses import dataclass, field

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

@dataclass
class Context:
    domain: str = ""
    user_profile: dict = field(default_factory=dict)
    session_facts: list[str] = field(default_factory=list)
    constraints: list[str] = field(default_factory=list)

def build_system_prompt(base_prompt: str, ctx: Context) -> str:
    parts = [base_prompt]
    if ctx.domain:
        parts.append(f"Domain: {ctx.domain}")
    if ctx.user_profile:
        profile_str = ", ".join(f"{k}: {v}" for k, v in ctx.user_profile.items())
        parts.append(f"User profile: {profile_str}")
    if ctx.session_facts:
        facts = "\n".join(f"- {f}" for f in ctx.session_facts)
        parts.append(f"Known facts this session:\n{facts}")
    if ctx.constraints:
        rules = "\n".join(f"- {c}" for c in ctx.constraints)
        parts.append(f"Constraints:\n{rules}")
    return "\n\n".join(parts)

def ask(question: str, ctx: Context, base_prompt: str = "You are a helpful assistant.") -> str:
    system = build_system_prompt(base_prompt, ctx)
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system=system,
        messages=[{"role": "user", "content": question}]
    )
    return response.content[0].text

# --- Example Usage ---
if __name__ == "__main__":
    ctx = Context(
        domain="healthcare",
        user_profile={"role": "nurse", "experience": "5 years", "specialty": "ICU"},
        session_facts=["Patient is 67yo male", "Allergic to penicillin"],
        constraints=["Always recommend consulting a physician", "Do not provide dosage advice"]
    )
    print(ask("What are signs of sepsis to monitor for?", ctx, "You are a clinical decision support assistant."))
```

## Key Principles
- **Separate context from logic** — `Context` is a plain dataclass, not tied to API calls
- **Build system prompt at call time** — allows dynamic updates between turns
- **Layer constraints last** — ensures they aren't overridden by other context

## Tips
- Store `Context` in your session/user DB, update it as conversation progresses
- Use `session_facts` to accumulate things the user tells Claude during a session
- Keep `base_prompt` short — let `Context` carry domain specifics
