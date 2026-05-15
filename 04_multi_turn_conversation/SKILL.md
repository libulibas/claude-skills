# Skill: Multi-Turn Conversation Management

## What It Does
Manages a conversation history list for multi-turn Claude sessions — with token budgeting, trimming, and summary compression to handle long conversations.

## When To Use
- Chatbots and assistants with memory across turns
- Agentic loops that accumulate context
- Any session longer than a few exchanges

## Pattern

```python
import anthropic, os
from dataclasses import dataclass, field

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"
MAX_HISTORY_TOKENS = 6000  # trim when history exceeds this

@dataclass
class Conversation:
    system: str = "You are a helpful assistant."
    history: list[dict] = field(default_factory=list)
    total_input_tokens: int = 0
    total_output_tokens: int = 0

    def add(self, role: str, content: str):
        self.history.append({"role": role, "content": content})

    def trim_to_fit(self, max_tokens: int = MAX_HISTORY_TOKENS):
        """Remove oldest turns (keeping pairs) until estimated token count is under limit."""
        # Rough estimate: 1 token ≈ 4 chars
        while len(self.history) > 2:
            estimated = sum(len(m["content"]) for m in self.history) // 4
            if estimated <= max_tokens:
                break
            # Remove oldest user+assistant pair
            self.history = self.history[2:]

    def compress_with_summary(self) -> str:
        """Summarize old turns and replace them with a single context message."""
        if len(self.history) < 4:
            return "Nothing to compress."
        to_compress = self.history[:-2]  # keep last exchange
        dialogue = "\n".join(f"{m['role'].upper()}: {m['content']}" for m in to_compress)
        resp = client.messages.create(
            model=MODEL, max_tokens=512,
            messages=[{"role": "user", "content": f"Summarize this conversation concisely:\n\n{dialogue}"}]
        )
        summary = resp.content[0].text
        self.history = [
            {"role": "user", "content": f"[Previous conversation summary]: {summary}"},
            {"role": "assistant", "content": "Understood. I have context from our earlier conversation."},
            *self.history[-2:]
        ]
        return summary

    def chat(self, user_message: str) -> str:
        self.add("user", user_message)
        self.trim_to_fit()
        response = client.messages.create(
            model=MODEL, max_tokens=1024,
            system=self.system,
            messages=self.history
        )
        reply = response.content[0].text
        self.add("assistant", reply)
        self.total_input_tokens += response.usage.input_tokens
        self.total_output_tokens += response.usage.output_tokens
        return reply

if __name__ == "__main__":
    conv = Conversation(system="You are a helpful coding assistant.")
    print("Chat started (type 'quit' to exit, 'stats' for token usage, 'compress' to summarize history)\n")
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() == "quit": break
        if user_input.lower() == "stats":
            print(f"Tokens — Input: {conv.total_input_tokens}, Output: {conv.total_output_tokens}, Turns: {len(conv.history)//2}")
            continue
        if user_input.lower() == "compress":
            summary = conv.compress_with_summary()
            print(f"Compressed. Summary: {summary[:100]}...")
            continue
        reply = conv.chat(user_input)
        print(f"\nClaude: {reply}\n")
```

## Key Principles
- **Always send full history** — Claude has no memory; you maintain it
- **Trim from the front** — oldest context is least relevant
- **Compress, don't just truncate** — summaries preserve key facts
- **Track token usage** — `response.usage` gives exact counts

## Tips
- Store `conversation.history` in a DB for persistence across sessions
- For RAG, inject retrieved documents as `{"role": "user", ...}` before the current question
- Keep the system prompt stable — changing it mid-conversation confuses Claude
