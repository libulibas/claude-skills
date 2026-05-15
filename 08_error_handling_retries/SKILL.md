# Skill: Error Handling and Retry Logic

## What It Does
Wraps Anthropic API calls with production-grade error handling: exponential backoff retries, rate limit handling, timeout management, and structured error reporting.

## When To Use
- Production applications where reliability matters
- High-throughput systems hitting rate limits
- Any code that runs unattended (batch jobs, agents)

## Pattern

```python
import anthropic, os, time, logging
from functools import wraps
from typing import Callable, TypeVar, Any

logger = logging.getLogger(__name__)
client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
MODEL = "claude-sonnet-4-20250514"

T = TypeVar("T")

def with_retry(
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    backoff_factor: float = 2.0,
    retryable_errors: tuple = (
        anthropic.RateLimitError,
        anthropic.APIConnectionError,
        anthropic.InternalServerError,
    )
) -> Callable:
    """Decorator: retry on transient errors with exponential backoff."""
    def decorator(fn: Callable[..., T]) -> Callable[..., T]:
        @wraps(fn)
        def wrapper(*args, **kwargs) -> T:
            delay = base_delay
            last_error = None
            for attempt in range(max_retries + 1):
                try:
                    return fn(*args, **kwargs)
                except retryable_errors as e:
                    last_error = e
                    if attempt == max_retries:
                        raise
                    wait = min(delay, max_delay)
                    logger.warning(f"Attempt {attempt+1} failed ({type(e).__name__}). Retrying in {wait:.1f}s...")
                    if isinstance(e, anthropic.RateLimitError):
                        wait = max(wait, 30)  # Rate limits need longer waits
                    time.sleep(wait)
                    delay *= backoff_factor
                except anthropic.AuthenticationError:
                    logger.error("Invalid API key — not retrying.")
                    raise
                except anthropic.BadRequestError as e:
                    logger.error(f"Bad request (prompt issue): {e}")
                    raise
            raise last_error
        return wrapper
    return decorator

@with_retry(max_retries=3)
def safe_create(prompt: str, system: str = "You are a helpful assistant.", **kwargs) -> str:
    response = client.messages.create(
        model=MODEL, max_tokens=kwargs.pop("max_tokens", 1024),
        system=system,
        messages=[{"role": "user", "content": prompt}],
        **kwargs
    )
    return response.content[0].text

def safe_create_with_fallback(prompt: str, fallback: str = "I'm unable to respond right now.") -> str:
    """Try to get a response; return fallback string on any failure."""
    try:
        return safe_create(prompt)
    except anthropic.RateLimitError:
        logger.error("Rate limit exceeded after retries.")
        return fallback
    except anthropic.APIError as e:
        logger.error(f"API error: {e}")
        return fallback
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        return fallback

# --- Error taxonomy ---
# anthropic.AuthenticationError  → bad API key (don't retry)
# anthropic.PermissionDeniedError → account/plan issue (don't retry)
# anthropic.RateLimitError        → too many requests (retry with long delay)
# anthropic.BadRequestError       → malformed request/prompt (don't retry)
# anthropic.NotFoundError         → wrong model name (don't retry)
# anthropic.InternalServerError   → Anthropic-side error (retry)
# anthropic.APIConnectionError    → network issue (retry)
# anthropic.APITimeoutError       → request timed out (retry)

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    result = safe_create("What is 2 + 2?")
    print(result)
```

## Key Principles
- **Different errors need different responses** — auth errors should never retry; rate limits need long waits
- **Exponential backoff** — prevents thundering herd on rate limit recovery
- **Log everything** — retry attempts, error types, wait times
- **Provide fallbacks** — for user-facing features, graceful degradation beats crashes

## Tips
- The Anthropic SDK has a built-in `max_retries` param — but it only handles connection errors, not rate limits
- For rate limits, check the `Retry-After` header in `e.response.headers` for exact wait times
- Set `timeout=30` on `client.messages.create()` for requests that might hang
- In async code, use `asyncio.sleep()` instead of `time.sleep()`
