# 🧠 Claude Skills — AI Engineering Patterns

A collection of 10 production-ready skill patterns for building with the [Anthropic Claude API](https://docs.anthropic.com). Each skill is a focused, copy-paste-ready guide with working Python code, explanations, and tips.

> All examples use `claude-sonnet-4-20250514` via the [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python).

---

## 📚 Skills Index

| # | Skill | What It Covers |
|---|-------|---------------|
| 01 | [Context Injection](./01_context_injection/SKILL.md) | Inject user profiles, domain knowledge, and session state into every call |
| 02 | [Streaming Responses](./02_streaming_responses/SKILL.md) | Stream tokens in real-time for low-latency UIs and CLIs |
| 03 | [Structured JSON Output](./03_structured_output/SKILL.md) | Force typed JSON responses with Pydantic validation |
| 04 | [Multi-Turn Conversations](./04_multi_turn_conversation/SKILL.md) | Manage history, trimming, and summary compression |
| 05 | [Tool Use / Function Calling](./05_tool_use_function_calling/SKILL.md) | Give Claude access to real-world functions and APIs |
| 06 | [Batch Processing](./06_batch_processing/SKILL.md) | Process 1000s of requests at 50% cost with the Batches API |
| 07 | [Prompt Caching](./07_prompt_caching/SKILL.md) | Cache large static context for up to 90% token savings |
| 08 | [Error Handling & Retries](./08_error_handling_retries/SKILL.md) | Exponential backoff, rate limit handling, graceful fallbacks |
| 09 | [Async & Concurrent Calls](./09_async_concurrent/SKILL.md) | Run parallel API calls with AsyncAnthropic and asyncio |
| 10 | [Claude as Judge](./10_claude_as_judge/SKILL.md) | Evaluate, score, and A/B test Claude outputs automatically |

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/libulibas/claude-skills.git
cd claude-skills

# Install the Anthropic SDK
pip install anthropic python-dotenv

# Set your API key
export ANTHROPIC_API_KEY=your_key_here

# Open any skill and run its example
python 01_context_injection/SKILL.md  # Read the skill, copy the code
```

---

## 🛠️ Related Repos

These skills are used across the following AI tools and agents:

| Repo | Description |
|------|-------------|
| [ResearchAgent](https://github.com/libulibas/ResearchAgent) | Web research → structured reports |
| [CodeReviewAgent](https://github.com/libulibas/CodeReviewAgent) | Code review for bugs, style, security |
| [EmailDraftAgent](https://github.com/libulibas/EmailDraftAgent) | Bullet points → professional emails |
| [DataAnalystAgent](https://github.com/libulibas/DataAnalystAgent) | CSV → trends and insights |
| [MeetingAgent](https://github.com/libulibas/MeetingAgent) | Meeting notes → summaries and action items |
| [DebugAgent](https://github.com/libulibas/DebugAgent) | Error traces → root cause and fix |
| [PDFSummarizer](https://github.com/libulibas/PDFSummarizer) | PDF → key point summary |
| [PromptOptimizer](https://github.com/libulibas/PromptOptimizer) | Weak prompts → optimized prompts |
| [TextClassifier](https://github.com/libulibas/TextClassifier) | Text → custom categories with confidence |
| [TranslatorTool](https://github.com/libulibas/TranslatorTool) | Context-aware language translation |
| [SQLGenerator](https://github.com/libulibas/SQLGenerator) | Natural language → SQL queries |
| [JSONSchemaBuilder](https://github.com/libulibas/JSONSchemaBuilder) | Plain English → JSON Schema |

---

## 📋 Requirements

- Python 3.10+
- `anthropic>=0.28.0`
- An Anthropic API key → [console.anthropic.com](https://console.anthropic.com)

---

## 📄 License

MIT — use freely in personal and commercial projects.
