---
name: Testing Test Writing
description: Your approach to handling testing test writing. Use this skill when working on files where testing test writing comes into play.
---

# Testing Test Writing

This Skill provides Claude Code with testing patterns using **Bun test** for unit, integration, and API testing.

## Quick Reference

### Bun Test Configuration

```toml
# bunfig.toml
[test]
coverage = true
timeout = 10000
preload = ["./test/setup.ts"]
```

### Basic Test Structure

```typescript
import { describe, test, expect, beforeAll, afterAll } from 'bun:test'

describe('Feature', () => {
  beforeAll(async () => {
    // Setup
  })

  afterAll(async () => {
    // Cleanup
  })

  test('does something', () => {
    expect(result).toBe(expected)
  })

  test('handles async', async () => {
    const data = await fetchData()
    expect(data).toBeDefined()
  })
})
```

### Elysia API Testing

```typescript
import { describe, test, expect } from 'bun:test'
import { app } from '../index'

describe('User API', () => {
  test('POST /api/users creates user', async () => {
    const response = await app.handle(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({
          email: 'test@example.com',
          name: 'Test User'
        }),
        headers: { 'Content-Type': 'application/json' }
      })
    )

    expect(response.status).toBe(200)

    const data = await response.json()
    expect(data.email).toBe('test@example.com')
    expect(data.id).toBeDefined()
  })

  test('GET /api/users/:id returns 404 for non-existent', async () => {
    const response = await app.handle(
      new Request('http://localhost/api/users/non-existent')
    )
    expect(response.status).toBe(404)
  })
})
```

### Common Assertions

```typescript
// Equality
expect(value).toBe(expected)        // Strict equality
expect(value).toEqual(expected)     // Deep equality
expect(value).not.toBe(unexpected)

// Truthiness
expect(value).toBeTruthy()
expect(value).toBeFalsy()
expect(value).toBeNull()
expect(value).toBeUndefined()
expect(value).toBeDefined()

// Numbers
expect(value).toBeGreaterThan(n)
expect(value).toBeLessThan(n)

// Strings
expect(string).toContain(substring)
expect(string).toMatch(/regex/)

// Arrays
expect(array).toContain(item)
expect(array).toHaveLength(n)

// Objects
expect(obj).toHaveProperty('key')
expect(obj).toHaveProperty('key', value)

// Errors
expect(() => fn()).toThrow()
expect(() => fn()).toThrow(Error)

// Async
await expect(promise).resolves.toBe(value)
await expect(promise).rejects.toThrow()
```

### Mocking

```typescript
import { mock } from 'bun:test'

// Mock function
const mockFn = mock(() => 'mocked')
expect(mockFn()).toBe('mocked')
expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledTimes(1)

// Mock module
mock.module('./api', () => ({
  fetchUser: mock(() => Promise.resolve({ id: '1', name: 'Mock' }))
}))
```

### Running Tests

```bash
# Run all tests
bun test

# Run specific file
bun test src/lib/utils.test.ts

# Run with coverage
bun test --coverage

# Watch mode
bun test --watch

# Filter by name
bun test --grep "User API"
```

### File Organization

```
src/
├── lib/
│   ├── utils.ts
│   └── utils.test.ts      # Co-located
├── server/routes/
│   ├── users.ts
│   └── users.test.ts      # Co-located
└── components/
    └── Users/
        ├── UserForm.tsx
        └── UserForm.test.tsx  # Co-located
```

### Best Practices

- Test core user flows first
- Keep tests fast and independent
- Use descriptive test names
- Mock external dependencies
- Clean up test data between tests
- Co-locate tests with source files
- Test behavior, not implementation

## Full Reference

For complete patterns, see: [testing test writing](../../../agent-os/standards/testing/test-writing.md)
