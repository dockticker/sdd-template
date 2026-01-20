## Test Coverage Best Practices (Bun Test)

### Core Principles

- **Minimal Tests During Development**: Complete features first, add strategic tests at logical points
- **Test Core User Flows**: Focus on critical paths and primary workflows
- **Defer Edge Cases**: Test edge cases in dedicated testing phases, not during development
- **Test Behavior, Not Implementation**: Focus on what code does, not how
- **Fast Execution**: Keep tests fast so they run frequently

---

## Bun Test Setup

### Configuration

```toml
# bunfig.toml
[test]
coverage = true
timeout = 10000
preload = ["./test/setup.ts"]
```

### Setup File

```typescript
// test/setup.ts
import { beforeAll, afterAll } from 'bun:test'

// Global setup
beforeAll(async () => {
  // Setup test database, etc.
})

afterAll(async () => {
  // Cleanup
})
```

---

## Basic Test Structure

### Unit Tests

```typescript
// src/lib/utils.test.ts
import { describe, test, expect } from 'bun:test'
import { formatCurrency, validateEmail } from './utils'

describe('formatCurrency', () => {
  test('formats positive numbers', () => {
    expect(formatCurrency(1234.56)).toBe('$1,234.56')
  })

  test('handles zero', () => {
    expect(formatCurrency(0)).toBe('$0.00')
  })
})

describe('validateEmail', () => {
  test('returns true for valid email', () => {
    expect(validateEmail('user@example.com')).toBe(true)
  })

  test('returns false for invalid email', () => {
    expect(validateEmail('invalid')).toBe(false)
  })
})
```

### Async Tests

```typescript
import { describe, test, expect } from 'bun:test'
import { fetchUser } from './api'

describe('fetchUser', () => {
  test('returns user data', async () => {
    const user = await fetchUser('123')
    expect(user).toHaveProperty('id')
    expect(user).toHaveProperty('email')
  })
})
```

---

## API Testing with Elysia

### Testing Elysia Routes

```typescript
// src/server/routes/users.test.ts
import { describe, test, expect, beforeAll, afterAll } from 'bun:test'
import { app } from '../index'
import { db } from '@/db'
import { users } from '@/db/schema'

describe('User API', () => {
  // Clean up before tests
  beforeAll(async () => {
    await db.delete(users)
  })

  test('POST /api/users creates a user', async () => {
    const response = await app.handle(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({
          email: 'test@example.com',
          name: 'Test User'
        }),
        headers: {
          'Content-Type': 'application/json'
        }
      })
    )

    expect(response.status).toBe(200)

    const data = await response.json()
    expect(data.email).toBe('test@example.com')
    expect(data.name).toBe('Test User')
    expect(data.id).toBeDefined()
  })

  test('GET /api/users returns all users', async () => {
    const response = await app.handle(
      new Request('http://localhost/api/users')
    )

    expect(response.status).toBe(200)

    const data = await response.json()
    expect(Array.isArray(data)).toBe(true)
    expect(data.length).toBeGreaterThan(0)
  })

  test('GET /api/users/:id returns specific user', async () => {
    // First create a user
    const createResponse = await app.handle(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({
          email: 'specific@example.com',
          name: 'Specific User'
        }),
        headers: { 'Content-Type': 'application/json' }
      })
    )
    const created = await createResponse.json()

    // Then fetch it
    const response = await app.handle(
      new Request(`http://localhost/api/users/${created.id}`)
    )

    expect(response.status).toBe(200)

    const data = await response.json()
    expect(data.id).toBe(created.id)
    expect(data.email).toBe('specific@example.com')
  })

  test('GET /api/users/:id returns 404 for non-existent user', async () => {
    const response = await app.handle(
      new Request('http://localhost/api/users/non-existent-id')
    )

    expect(response.status).toBe(404)
  })

  test('PUT /api/users/:id updates user', async () => {
    // Create user first
    const createResponse = await app.handle(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({
          email: 'update@example.com',
          name: 'Original Name'
        }),
        headers: { 'Content-Type': 'application/json' }
      })
    )
    const created = await createResponse.json()

    // Update user
    const response = await app.handle(
      new Request(`http://localhost/api/users/${created.id}`, {
        method: 'PUT',
        body: JSON.stringify({ name: 'Updated Name' }),
        headers: { 'Content-Type': 'application/json' }
      })
    )

    expect(response.status).toBe(200)

    const data = await response.json()
    expect(data.name).toBe('Updated Name')
  })

  test('DELETE /api/users/:id removes user', async () => {
    // Create user first
    const createResponse = await app.handle(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({
          email: 'delete@example.com',
          name: 'To Delete'
        }),
        headers: { 'Content-Type': 'application/json' }
      })
    )
    const created = await createResponse.json()

    // Delete user
    const response = await app.handle(
      new Request(`http://localhost/api/users/${created.id}`, {
        method: 'DELETE'
      })
    )

    expect(response.status).toBe(200)

    // Verify deleted
    const getResponse = await app.handle(
      new Request(`http://localhost/api/users/${created.id}`)
    )
    expect(getResponse.status).toBe(404)
  })
})
```

---

## Mocking

### Mock Functions

```typescript
import { describe, test, expect, mock } from 'bun:test'

describe('with mocks', () => {
  test('mocks a function', () => {
    const mockFn = mock(() => 'mocked')

    expect(mockFn()).toBe('mocked')
    expect(mockFn).toHaveBeenCalled()
    expect(mockFn).toHaveBeenCalledTimes(1)
  })

  test('mocks with implementation', () => {
    const mockFn = mock((x: number) => x * 2)

    expect(mockFn(5)).toBe(10)
    expect(mockFn).toHaveBeenCalledWith(5)
  })
})
```

### Mocking Modules

```typescript
import { describe, test, expect, mock } from 'bun:test'

// Mock an entire module
mock.module('./api', () => ({
  fetchUser: mock(() => Promise.resolve({ id: '1', name: 'Mock User' }))
}))

import { fetchUser } from './api'

describe('with mocked module', () => {
  test('uses mocked fetchUser', async () => {
    const user = await fetchUser('1')
    expect(user.name).toBe('Mock User')
  })
})
```

---

## Test Organization

### File Structure

```
src/
├── lib/
│   ├── utils.ts
│   └── utils.test.ts      # Co-located tests
├── server/
│   ├── routes/
│   │   ├── users.ts
│   │   └── users.test.ts
│   └── index.ts
└── components/
    └── Users/
        ├── UserForm.tsx
        └── UserForm.test.tsx

test/
├── setup.ts               # Global setup
├── fixtures/              # Test data
│   └── users.json
└── integration/           # Integration tests
    └── user-flow.test.ts
```

### Test Naming Conventions

```typescript
describe('ComponentName', () => {
  describe('methodName', () => {
    test('does X when Y', () => {})
    test('returns Z for input W', () => {})
    test('throws error when invalid', () => {})
  })
})
```

---

## Running Tests

```bash
# Run all tests
bun test

# Run specific file
bun test src/lib/utils.test.ts

# Run with coverage
bun test --coverage

# Watch mode
bun test --watch

# Run tests matching pattern
bun test --grep "User API"
```

---

## Assertions

```typescript
import { expect } from 'bun:test'

// Equality
expect(value).toBe(expected)           // Strict equality
expect(value).toEqual(expected)        // Deep equality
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
expect(value).toBeCloseTo(n, precision)

// Strings
expect(string).toContain(substring)
expect(string).toMatch(/regex/)

// Arrays
expect(array).toContain(item)
expect(array).toHaveLength(n)

// Objects
expect(obj).toHaveProperty('key')
expect(obj).toHaveProperty('key', value)
expect(obj).toMatchObject(partial)

// Errors
expect(() => fn()).toThrow()
expect(() => fn()).toThrow(Error)
expect(() => fn()).toThrow('message')

// Async
await expect(promise).resolves.toBe(value)
await expect(promise).rejects.toThrow()
```

---

## Best Practices

### Do

- Write tests for core user flows first
- Keep tests fast and independent
- Use descriptive test names
- Mock external dependencies
- Clean up test data between tests
- Co-locate tests with source files

### Don't

- Test implementation details
- Write tests for every function
- Leave tests dependent on execution order
- Test framework code (React, Elysia, etc.)
- Skip error case testing entirely
- Write slow tests that discourage running them
