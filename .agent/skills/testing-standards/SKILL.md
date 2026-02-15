---
name: testing-standards
description: Standards for writing Python tests (Pytest).
---

# Testing Strategy

## Philosophy

- **Unit Tests**: Test logic in isolation (e.g., probability conversion).
- **Integration Tests**: Test database/API interactions (mocked).
- **Async Tests**: Use `pytest-asyncio` markers.

## Preferred Tools

- **Framework**: `pytest`
- **Async support**: `pytest-asyncio`
- **Mocking**: `unittest.mock` or `pytest-mock`.

## Rules

1. **Async Marking**: Mark async tests with `@pytest.mark.asyncio`.

   ```python
   @pytest.mark.asyncio
   async def test_something():
       result = await call_async_func()
       assert result == expected
   ```

2. **Mocking External APIs**:
   - NEVER call the real Kalshi or CME API in tests.
   - Use `mock.patch` to return fake JSON responses.

3. **Fixture Usage**:
   - Use `conftest.py` for shared fixtures (e.g., test DB session, fake data).

4. **Empty Suite Trap**:
   - Always ensure at least one test file exists (e.g., `tests/test_health.py`) to prevent CI failure.
