# Part 9: The Testing Dimension

Code without tests is a liability. You might think it works. You might be wrong. Tests are how you know.

Testing reactive UI code has quirks. Effects run asynchronously. DOM updates batch. State changes propagate through dependency graphs. We need testing patterns that account for these realities.

## The Testing Pyramid

```mermaid
graph TB
    A["E2E Tests<br/>(Slow, Expensive, High Confidence)"]
    B["Integration Tests<br/>(Medium Speed, Component + Deps)"]
    C["Unit Tests<br/>(Fast, Isolated, Focused)"]

    A --> B --> C

    style A fill:#fff3e0
    style B fill:#e3f2fd
    style C fill:#e8f5e9
```

Most of your tests should be unit tests. They run fast and pinpoint failures. Integration tests verify components work together. E2E tests prove the whole system functions from a user's perspective.

A healthy ratio: 70% unit, 20% integration, 10% E2E.

## Setting Up Vitest

Ripple uses Vitest. It is fast, supports ESM natively, and has an API compatible with Jest.

```bash
bun add -D vitest @testing-library/dom jsdom
```

Create `vitest.config.ts`:

```typescript
import { defineConfig } from 'vitest/config'
import ripple from '@ripple-ts/vite-plugin'

export default defineConfig({
  plugins: [ripple()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./tests/setup.ts'],
    include: ['**/*.test.{ts,ripple}']
  }
})
```

Create `tests/setup.ts`:

```typescript
import { afterEach } from 'vitest'
import { cleanup } from './test-utils'

// Clean up after each test
afterEach(() => {
  cleanup()
})
```

## Testing Utilities

Create `tests/test-utils.ts`:

```typescript
import { render as rippleRender, flushSync } from 'ripple'

let containers: HTMLElement[] = []

export function render(component: any, props: Record<string, any> = {}) {
  const container = document.createElement('div')
  document.body.appendChild(container)
  containers.push(container)

  rippleRender(component, container, props)

  return {
    container,
    getByText: (text: string) => getByText(container, text),
    getByRole: (role: string) => getByRole(container, role),
    queryByText: (text: string) => queryByText(container, text),
    findByText: (text: string) => findByText(container, text)
  }
}

export function cleanup() {
  containers.forEach((container) => {
    container.remove()
  })
  containers = []
}

export function getByText(container: HTMLElement, text: string): HTMLElement {
  const element = queryByText(container, text)
  if (!element) {
    throw new Error(`Unable to find element with text: ${text}`)
  }
  return element
}

export function queryByText(container: HTMLElement, text: string): HTMLElement | null {
  const walker = document.createTreeWalker(
    container,
    NodeFilter.SHOW_TEXT,
    null
  )

  let node: Text | null
  while ((node = walker.nextNode() as Text | null)) {
    if (node.textContent?.includes(text)) {
      return node.parentElement
    }
  }

  return null
}

export function getByRole(container: HTMLElement, role: string): HTMLElement {
  const element = container.querySelector(`[role="${role}"], ${role}`)
  if (!element) {
    throw new Error(`Unable to find element with role: ${role}`)
  }
  return element as HTMLElement
}

export async function findByText(
  container: HTMLElement,
  text: string,
  timeout = 1000
): Promise<HTMLElement> {
  const start = Date.now()

  while (Date.now() - start < timeout) {
    const element = queryByText(container, text)
    if (element) return element
    await new Promise((r) => setTimeout(r, 50))
  }

  throw new Error(`Timed out waiting for text: ${text}`)
}

// Wait for reactive updates to settle
export async function waitForUpdates(): Promise<void> {
  await new Promise((r) => setTimeout(r, 0))
  flushSync(() => {})
}

// Simulate user events
export function fireEvent(element: HTMLElement, event: string, options?: any) {
  const eventObj = new Event(event, { bubbles: true, ...options })
  element.dispatchEvent(eventObj)
}

export function click(element: HTMLElement) {
  fireEvent(element, 'click')
}

export function input(element: HTMLInputElement, value: string) {
  element.value = value
  fireEvent(element, 'input')
}
```

## Unit Testing Components

Let us test the Counter component:

```ripple
// src/Counter.ripple
component Counter(props: { initial?: number }) {
  let count = track(props.initial ?? 0)

  <div class="counter">
    <span data-testid="count">{@count}</span>
    <button onClick={() => @count++}>Increment</button>
    <button onClick={() => @count--}>Decrement</button>
  </div>
}

export default Counter
```

Test file `tests/Counter.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { render, click, waitForUpdates } from './test-utils'
import Counter from '../src/Counter.ripple'

describe('Counter', () => {
  it('renders with default value', () => {
    const { container } = render(Counter)
    const count = container.querySelector('[data-testid="count"]')

    expect(count?.textContent).toBe('0')
  })

  it('renders with initial value', () => {
    const { container } = render(Counter, { initial: 10 })
    const count = container.querySelector('[data-testid="count"]')

    expect(count?.textContent).toBe('10')
  })

  it('increments on click', async () => {
    const { container } = render(Counter)
    const count = container.querySelector('[data-testid="count"]')
    const incrementBtn = container.querySelector('button')!

    click(incrementBtn)
    await waitForUpdates()

    expect(count?.textContent).toBe('1')
  })

  it('decrements on click', async () => {
    const { container } = render(Counter, { initial: 5 })
    const count = container.querySelector('[data-testid="count"]')
    const buttons = container.querySelectorAll('button')
    const decrementBtn = buttons[1]

    click(decrementBtn)
    await waitForUpdates()

    expect(count?.textContent).toBe('4')
  })
})
```

### The `waitForUpdates` Pattern

Ripple batches updates via microtasks. After triggering a change, you must wait for updates to flush:

```typescript
// Wrong: Check immediately after action
click(button)
expect(count.textContent).toBe('1')  // Might fail: update not flushed

// Right: Wait for updates
click(button)
await waitForUpdates()
expect(count.textContent).toBe('1')  // Passes
```

This is similar to React's `act()` or Vue's `nextTick()`.

## Testing Reactive Logic

Sometimes you want to test reactive logic without DOM rendering:

```typescript
import { describe, it, expect } from 'vitest'
import { track, effect, flushSync } from 'ripple'

describe('Reactive primitives', () => {
  it('track creates a signal', () => {
    const count = track(0)
    expect(count.__v).toBe(0)  // Note: accessing internals for testing only
  })

  it('derived values update', () => {
    const count = track(0)
    const doubled = track(() => count.__v * 2)

    // Read to compute
    flushSync(() => {})
    expect(doubled.__v).toBe(0)

    count.__v = 5
    flushSync(() => {})
    expect(doubled.__v).toBe(10)
  })

  it('effects run on dependency change', () => {
    const values: number[] = []
    const count = track(0)

    effect(() => {
      values.push(count.__v)
    })

    flushSync(() => {})
    expect(values).toEqual([0])

    count.__v = 1
    flushSync(() => {})
    expect(values).toEqual([0, 1])

    count.__v = 2
    flushSync(() => {})
    expect(values).toEqual([0, 1, 2])
  })
})
```

Note: In real tests, you would use the `@` operator and proper components. Direct `__v` access is for testing framework internals, not application code.

## Testing Stores

Test your state management:

```typescript
// stores/tasks.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { addTask, deleteTask, toggleTask, store, incompleteTasks } from '../src/stores/tasks'
import { flushSync } from 'ripple'

describe('Task Store', () => {
  beforeEach(() => {
    // Reset store before each test
    store.tasks = []
    store.projects = []
    flushSync(() => {})
  })

  it('adds a task', () => {
    addTask({
      title: 'Test task',
      completed: false,
      projectId: null,
      dueDate: null,
      priority: 'medium'
    })

    flushSync(() => {})

    expect(store.tasks.length).toBe(1)
    expect(store.tasks[0].title).toBe('Test task')
    expect(store.tasks[0].id).toBeDefined()
  })

  it('deletes a task', () => {
    addTask({
      title: 'Task to delete',
      completed: false,
      projectId: null,
      dueDate: null,
      priority: 'low'
    })
    flushSync(() => {})

    const taskId = store.tasks[0].id
    deleteTask(taskId)
    flushSync(() => {})

    expect(store.tasks.length).toBe(0)
  })

  it('toggles task completion', () => {
    addTask({
      title: 'Toggleable task',
      completed: false,
      projectId: null,
      dueDate: null,
      priority: 'high'
    })
    flushSync(() => {})

    const taskId = store.tasks[0].id
    expect(store.tasks[0].completed).toBe(false)

    toggleTask(taskId)
    flushSync(() => {})

    expect(store.tasks[0].completed).toBe(true)
  })

  it('computes incomplete tasks', () => {
    addTask({ title: 'Task 1', completed: false, projectId: null, dueDate: null, priority: 'low' })
    addTask({ title: 'Task 2', completed: true, projectId: null, dueDate: null, priority: 'low' })
    addTask({ title: 'Task 3', completed: false, projectId: null, dueDate: null, priority: 'low' })
    flushSync(() => {})

    // Access the derived value
    const incomplete = incompleteTasks.__v
    expect(incomplete.length).toBe(2)
  })
})
```

## Integration Tests

Integration tests verify components work together:

```typescript
// tests/integration/TaskManager.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { render, click, input, waitForUpdates, findByText } from '../test-utils'
import TaskManager from '../../src/pages/TaskManager.ripple'
import { store } from '../../src/stores/tasks'

describe('Task Manager Integration', () => {
  beforeEach(() => {
    store.tasks = []
    store.projects = []
  })

  it('creates and displays a task', async () => {
    const { container, findByText } = render(TaskManager)

    // Type in the input
    const inputEl = container.querySelector('input[type="text"]') as HTMLInputElement
    input(inputEl, 'New integration test task')

    // Submit the form
    const form = container.querySelector('form')!
    form.dispatchEvent(new Event('submit', { bubbles: true }))
    await waitForUpdates()

    // Verify task appears
    const task = await findByText('New integration test task')
    expect(task).toBeDefined()
  })

  it('marks a task as complete', async () => {
    // Pre-populate a task
    store.tasks = [{
      id: 'test-1',
      title: 'Task to complete',
      completed: false,
      projectId: null,
      dueDate: null,
      priority: 'medium',
      createdAt: new Date()
    }]

    const { container } = render(TaskManager)
    await waitForUpdates()

    // Find and click the checkbox
    const checkbox = container.querySelector('input[type="checkbox"]') as HTMLInputElement
    click(checkbox)
    await waitForUpdates()

    // Verify completion
    expect(store.tasks[0].completed).toBe(true)
  })

  it('filters by project', async () => {
    store.projects = [
      { id: 'proj-1', name: 'Work', color: '#3b82f6' }
    ]
    store.tasks = [
      { id: 't1', title: 'Work task', completed: false, projectId: 'proj-1', dueDate: null, priority: 'medium', createdAt: new Date() },
      { id: 't2', title: 'Personal task', completed: false, projectId: null, dueDate: null, priority: 'medium', createdAt: new Date() }
    ]

    const { container, queryByText } = render(TaskManager, { projectFilter: 'proj-1' })
    await waitForUpdates()

    expect(queryByText('Work task')).toBeDefined()
    expect(queryByText('Personal task')).toBeNull()
  })
})
```

## End-to-End Tests with Playwright

For E2E tests, use Playwright:

```bash
bun add -D @playwright/test
bunx playwright install
```

Create `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry'
  },
  webServer: {
    command: 'bun dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI
  }
})
```

Create `e2e/tasks.spec.ts`:

```typescript
import { test, expect } from '@playwright/test'

test.describe('Task Management', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/')
    // Clear localStorage to start fresh
    await page.evaluate(() => localStorage.clear())
    await page.reload()
  })

  test('creates a new task', async ({ page }) => {
    // Type in the task input
    await page.fill('input[placeholder*="Add"]', 'E2E Test Task')

    // Click the add button
    await page.click('button:text("Add")')

    // Verify task appears
    await expect(page.locator('text=E2E Test Task')).toBeVisible()
  })

  test('completes a task', async ({ page }) => {
    // Create a task first
    await page.fill('input[placeholder*="Add"]', 'Task to complete')
    await page.click('button:text("Add")')

    // Click the checkbox
    await page.click('.task-item input[type="checkbox"]')

    // Verify completion styling
    await expect(page.locator('.task-item[data-completed="true"]')).toBeVisible()
  })

  test('deletes a task', async ({ page }) => {
    // Create a task
    await page.fill('input[placeholder*="Add"]', 'Task to delete')
    await page.click('button:text("Add")')

    // Hover to show delete button and click it
    await page.hover('.task-item')
    await page.click('.task-actions button')

    // Verify task is gone
    await expect(page.locator('text=Task to delete')).not.toBeVisible()
  })

  test('persists tasks across reloads', async ({ page }) => {
    // Create a task
    await page.fill('input[placeholder*="Add"]', 'Persistent task')
    await page.click('button:text("Add")')

    // Reload the page
    await page.reload()

    // Task should still be there
    await expect(page.locator('text=Persistent task')).toBeVisible()
  })

  test('keyboard shortcut opens new task input', async ({ page }) => {
    // Press Ctrl+N
    await page.keyboard.press('Control+n')

    // Input should be focused
    await expect(page.locator('input[placeholder*="Add"]')).toBeFocused()
  })
})
```

Run E2E tests:

```bash
bunx playwright test
bunx playwright test --ui  # Interactive mode
```

## Testing Patterns for Reactive Code

### Pattern 1: Test Behavior, Not Implementation

```typescript
// Bad: Testing internals
it('updates __v correctly', () => {
  const count = track(0)
  count.__v = 1
  expect(count.__v).toBe(1)
})

// Good: Testing behavior
it('updates displayed count on increment', async () => {
  const { container } = render(Counter)
  click(container.querySelector('button')!)
  await waitForUpdates()
  expect(container.textContent).toContain('1')
})
```

### Pattern 2: Isolate Side Effects

```typescript
// Component that fetches data
component UserProfile(props: { userId: string }) {
  let user = track<User | null>(null)
  let loading = track(true)

  async function loadUser() {
    @loading = true
    @user = await fetchUser(props.userId)
    @loading = false
  }

  loadUser()

  // ...render
}

// Test with mocked fetch
import { vi } from 'vitest'

it('displays user after loading', async () => {
  // Mock the fetch
  vi.mock('../api', () => ({
    fetchUser: vi.fn().mockResolvedValue({ id: '1', name: 'Test User' })
  }))

  const { findByText } = render(UserProfile, { userId: '1' })

  await findByText('Test User')
})
```

### Pattern 3: Test State Transitions

```typescript
describe('Form State Machine', () => {
  it('transitions: idle -> submitting -> success', async () => {
    const states: string[] = []
    const { container } = render(Form, {
      onStateChange: (state: string) => states.push(state)
    })

    // Fill form
    input(container.querySelector('input[name="email"]')!, 'test@example.com')

    // Submit
    const form = container.querySelector('form')!
    form.dispatchEvent(new Event('submit'))

    await waitForUpdates()
    await findByText(container, 'Success')

    expect(states).toEqual(['idle', 'submitting', 'success'])
  })

  it('transitions: idle -> submitting -> error on failure', async () => {
    // Mock API to fail
    vi.mocked(submitForm).mockRejectedValue(new Error('Network error'))

    const states: string[] = []
    const { container, findByText } = render(Form, {
      onStateChange: (state: string) => states.push(state)
    })

    // Submit
    const form = container.querySelector('form')!
    form.dispatchEvent(new Event('submit'))

    await findByText('Network error')

    expect(states).toEqual(['idle', 'submitting', 'error'])
  })
})
```

### Pattern 4: Snapshot Testing for Compiler Output

Test that the compiler produces expected output:

```typescript
import { compile } from '@ripple-ts/ripple/compiler'

describe('Compiler', () => {
  it('transforms @ operator correctly', () => {
    const input = `
      component App() {
        let count = track(0)
        <div>{@count}</div>
      }
    `

    const output = compile(input, { filename: 'test.ripple', generate: 'client' })

    expect(output.js.code).toMatchSnapshot()
  })

  it('handles for loops with keys', () => {
    const input = `
      component List() {
        let items = track(['a', 'b', 'c'])
        for (const item of @items) {
          <div key={item}>{item}</div>
        }
      }
    `

    const output = compile(input, { filename: 'test.ripple', generate: 'client' })

    expect(output.js.code).toContain('for_block_keyed')
  })
})
```

## Type Testing

TypeScript types should be tested too. Use `expect-type`:

```bash
bun add -D expect-type
```

```typescript
// types.test.ts
import { expectTypeOf } from 'expect-type'
import { track, type Tracked } from 'ripple'

describe('Type definitions', () => {
  it('track returns Tracked<T>', () => {
    const count = track(0)
    expectTypeOf(count).toMatchTypeOf<Tracked<number>>()
  })

  it('track infers function return type', () => {
    const derived = track(() => 'hello')
    expectTypeOf(derived).toMatchTypeOf<Tracked<string>>()
  })

  it('trackSplit returns correctly typed tuple', () => {
    const props = { name: 'test', age: 25, active: true }
    const [nameAndAge, rest] = trackSplit(props, ['name', 'age'] as const)

    expectTypeOf(nameAndAge).toMatchTypeOf<[Tracked<string>, Tracked<number>]>()
    expectTypeOf(rest).toMatchTypeOf<{ active: boolean }>()
  })
})
```

## Coverage

Check test coverage:

```bash
bunx vitest run --coverage
```

Add to `vitest.config.ts`:

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules',
        'tests',
        '**/*.d.ts',
        '**/*.config.*'
      ],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80
      }
    }
  }
})
```

## Exercises

1. **Test the router**: Write tests for the router from Part 6. Test navigation, parameter extraction, and 404 handling.

2. **Test async components**: Create a component that fetches data and test loading, success, and error states.

3. **Add E2E tests**: Write Playwright tests for the full task management flow: create, edit, complete, delete, filter.

4. **Test the compiler**: Find an edge case in Ripple's compiler and write a test for it. (This could become a contribution.)

5. **Performance testing**: Write a test that creates 1000 tasks and measures render time. Ensure it stays under a threshold.

## What is Next

Part 10 is the final part. We cover contributing to Ripple itself: understanding the codebase, finding issues to work on, writing good PRs, and becoming part of the community. You have learned enough to start giving back.

---

[← Back to Part 8](./08-server-and-edge.md) | [Continue to Part 10: Contributing to Ripple →](./10-contributing.md)
