# Kiro Gateway — Project Guidelines

## Project Philosophy

Kiro Gateway is a **transparent proxy with minimal, purposeful modifications**. It's a reverse engineering project for the Kiro API (Amazon Q Developer) that exposes undocumented functionality and works around API quirks.

### Core Principles

- **Transparency First**: Preserve the user's original intent and request structure. Modifications only when necessary to work around Kiro API limitations or add opt-in enhancements.
- **Minimal Intervention**: Changes are surgical and well-justified. We add capabilities (like extended thinking) but never remove user content.
- **User Control**: All optional enhancements must be configurable. Users can disable features to get native Kiro API behavior.
- **Clear Boundaries**:
  - ✅ Fix API validation quirks, format incompatibilities, authentication flows
  - ✅ Add optional enhanced features Kiro API doesn't provide natively
  - ❌ Never modify user's conversation content, context decisions, or message priorities
  - ❌ Never decide what messages to keep, trim, or prioritize
- **Systems Over Patches**: Build systems that handle entire classes of issues, not one-off fixes. Prefer proper abstractions over quick hacks.
- **Complete Feature Consistency**: When adding new functionality, implement it for **both OpenAI and Anthropic APIs**, and for **both streaming and non-streaming** code paths.

## Code Quality Standards

- All code, comments, docstrings, and variable names must be in **English**
- **Google-style docstrings** with Args/Returns/Raises for all functions
- **Type hints are mandatory** — every function parameter and return value must be typed
- Use **loguru** for logging: INFO for business logic, DEBUG for technical details, ERROR for failures
- Never use bare `except:` or `except Exception:` — catch specific exceptions and add context
- No placeholders — every function must be complete and production-ready

## Architecture

The codebase follows a layered architecture:

1. **Routes Layer** (`routes_*.py`): FastAPI endpoints, authentication, request validation
2. **Converters Layer** (`converters_*.py`): Format translation (OpenAI/Anthropic → Kiro)
3. **Streaming Layer** (`streaming_*.py`): SSE stream processing (Kiro → OpenAI/Anthropic)
4. **Core Services**: Auth, HTTP client, model resolution, caching
5. **Parsers**: AWS event stream parsing, thinking block extraction
6. **Models**: Pydantic models for validation

Key files:
- `kiro/config.py` — Configuration and constants
- `kiro/auth.py` — Authentication manager (4 auth methods)
- `kiro/model_resolver.py` — Dynamic model resolution (4-layer pipeline)
- `kiro/http_client.py` — HTTP client with retry logic
- `kiro/converters_core.py` — Shared conversion logic (UnifiedMessage format)
- `kiro/routes_openai.py` / `kiro/routes_anthropic.py` — API endpoints

## Testing Philosophy

- **Every commit must include tests — no exceptions**
- Tests exist to **break code**, not to confirm it works
- Test edge cases, error scenarios, boundary conditions, and malformed inputs
- Happy path alone is worthless
- All tests must be **completely isolated from the network** — the global `block_all_network_calls` fixture in `tests/conftest.py` enforces this
- Check `tests/README.md` to find the appropriate existing `test_*.py` file — avoid creating new test files unless adding a completely new module
- Test classes: `Test*Success`, `Test*Errors`, `Test*EdgeCases`
- Test names: `test_<what_it_does>_<expected_result>`
- Pattern: **Arrange-Act-Assert**

Run tests after every change:
```bash
pytest -v
pytest tests/unit/test_<module>.py -v  # targeted
```

## Naming Conventions

- Functions/variables: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private members: `_leading_underscore`

## Critical Patterns

**Per-request HTTP clients for streaming** — always use per-request clients to prevent CLOSE_WAIT leaks:
```python
# ✅ Correct
async with httpx.AsyncClient(timeout=timeout) as client:
    async with client.stream("POST", url, json=payload) as response:
        ...
# ❌ Wrong: reusing shared client for streaming
```

**Model name normalization**: `claude-haiku-4-5-20251001` → `claude-haiku-4.5` (dashes to dots, strip date suffix)

**Gateway, not gatekeeper**: Unknown models are passed through to Kiro — Kiro API is the final arbiter.

## Adding New Features

When adding a new endpoint or feature:
1. Define Pydantic models in `models_*.py`
2. Add route in `routes_*.py`
3. Add converter in `converters_*.py`
4. Add streaming logic in `streaming_*.py`
5. Write tests covering all paths (success, errors, edge cases)
6. Apply changes to **both** OpenAI and Anthropic surfaces
7. Apply changes to **both** streaming and non-streaming paths

## Environment Configuration

Key `.env` variables:
```bash
PROXY_API_KEY="..."          # Required
KIRO_CREDS_FILE="..."        # Auth: JSON credentials file
REFRESH_TOKEN="..."          # Auth: direct refresh token
KIRO_CLI_DB_FILE="..."       # Auth: SQLite DB (kiro-cli)
DEBUG_MODE="off"             # off | errors | all
VPN_PROXY_URL="..."          # Optional proxy for restricted networks
```

## Commit Message Format

```
<type>(<scope>): <description>
# Types: feat, fix, docs, test, refactor, chore
```
