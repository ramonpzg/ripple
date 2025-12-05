# Part 3: Signals and the Reactive Graph

You have seen `track()` and the `@` operator. Now we find out how they work. This is where UI framework internals get interesting.

By the end of this part, you will understand signals, derived values, effects, and dependency tracking well enough to implement a minimal version yourself. That understanding will make you a better Ripple user and, eventually, contributor.

## The Problem Reactivity Solves

Consider this naive approach to updating a UI:

```javascript
let count = 0
const display = document.getElementById('count')

function increment() {
  count++
  display.textContent = count  // Manual update
}
```

Every time state changes, you manually update the DOM. This becomes unmanageable quickly:

- What if `count` is displayed in multiple places?
- What if other values depend on `count`?
- What if changes come from multiple sources?

You end up with spaghetti update logic scattered across your codebase.

Reactivity solves this by inverting the dependency. Instead of "when X changes, update A, B, C," you declare "A depends on X" and the system figures out the updates.

## Signals: The Atoms of Reactivity

A signal is a container that holds a value and notifies subscribers when that value changes. In Ripple, `track()` creates signals.

Let us trace through the source. Open `packages/ripple/src/runtime/reactive-value.js`:

```javascript
export function ReactiveValue(
  value,
  block,
  get,
  set,
) {
  this.__v = value    // The actual value
  this.a = get        // Custom getter (optional)
  this.b = set        // Custom setter (optional)
  this.c = 0          // Clock (version number)
  this.f = block      // Associated block
}
```

That is the signal data structure. Five properties:
- `__v`: The stored value
- `a`: Optional getter function (transforms value on read)
- `b`: Optional setter function (transforms value on write)
- `c`: A clock (version number for change detection)
- `f`: The block this signal belongs to

The naming is cryptic (`a`, `b`, `c`, `f`) because it minifies well. In production, smaller property names mean smaller bundles. A trade-off between developer readability and byte count.

### Reading a Signal

When you write `@count`, the compiler transforms it into a `get()` call:

```javascript
// Your code
let x = @count

// Becomes something like
let x = get(count)
```

What does `get()` do? Look in `packages/ripple/src/runtime/internal/client/runtime.js`:

```javascript
export function get(tracked) {
  // If there's an active derivation being computed,
  // record this signal as a dependency
  if (active_dependency !== null) {
    const dependency = tracked
    // Link this dependency to the active computation
    // (details simplified)
  }

  // Return the value, optionally through a custom getter
  const value = tracked.__v
  return tracked.a ? tracked.a(value) : value
}
```

Two things happen:
1. If we are inside a computation, this signal is recorded as a dependency
2. The value is returned (possibly transformed by a custom getter)

The dependency recording is the magic. You never explicitly declare "this computation depends on that signal." It happens automatically when you read the signal.

### Writing a Signal

When you write `@count = 5` or `@count++`, the compiler transforms it into `set()`:

```javascript
// Your code
@count = 5

// Becomes
set(count, 5)
```

The `set()` function:

```javascript
export function set(tracked, value) {
  // Transform value through custom setter if present
  const new_value = tracked.b ? tracked.b(value) : value

  // Only update if the value actually changed
  if (new_value !== tracked.__v) {
    tracked.__v = new_value
    tracked.c = increment_clock()  // Bump the version
    schedule_update(tracked.f)     // Queue the block for re-render
  }
}
```

Key insight: updates are scheduled, not immediate. Ripple batches multiple changes into a single update cycle. This is critical for performance.

## The Clock: Cheap Change Detection

Notice that incrementing `tracked.c` on every write. That is a global clock:

```javascript
let clock = 0
function increment_clock() {
  return ++clock
}
```

Why a clock instead of checking value equality? Because checking equality is expensive for complex objects. The clock is a number comparison: O(1) and cheap.

When a computation runs, it records which clock value it saw. Later, it can quickly check "has any dependency's clock changed since I last ran?" without deep-comparing values.

This is clever but has a subtle issue: the clock is a single `number` that gets incremented. In JavaScript, numbers lose precision after 2^53 increments. That is about 9 quadrillion changes. Your app would need to run for centuries at millions of changes per second to hit this. In practice, not a concern. But it is worth knowing the theoretical limit.

## Derived Values: Computations That Track Themselves

A derived value is a computation that automatically re-runs when its dependencies change:

```ripple
let count = track(0)
let doubled = track(() => @count * 2)
```

Here, `doubled` is derived from `count`. Whenever `count` changes, `doubled` recalculates.

Look at the implementation in `runtime.js`:

```javascript
export function derived(fn, block, get, set) {
  const tracked = new ReactiveValue(UNINITIALIZED, block, get, set)
  tracked.fn = fn  // Store the computation function

  return tracked
}
```

The value starts as `UNINITIALIZED`. When you first read a derived value, it computes:

```javascript
function compute_derived(tracked) {
  const previous_dependency = active_dependency
  active_dependency = tracked  // Make this the active computation

  try {
    const value = tracked.fn()  // Run the function
    tracked.__v = value
    tracked.c = increment_clock()
  } finally {
    active_dependency = previous_dependency  // Restore
  }
}
```

While `tracked.fn()` runs, any signal reads get recorded as dependencies because `active_dependency` points to our derived value.

This is automatic dependency tracking. No decorators, no explicit subscription management. Just read what you need, and the system figures out the rest.

### Lazy vs Eager Computation

Ripple's derived values are lazy. They do not recompute until someone reads them. This is efficient: if a derived value is not being used, it does not waste cycles.

Compare to eager systems where computations run immediately on any dependency change. Lazy is usually better for UI because many intermediate states never need to be rendered.

## Effects: Side Effects That React

An effect is like a derived value, but instead of producing a value, it performs side effects:

```javascript
effect(() => {
  console.log("Count is now:", @count)
  document.title = `Count: ${@count}`
})
```

Every time `count` changes, this effect re-runs.

From `packages/ripple/src/runtime/internal/client/blocks.js`:

```javascript
export function effect(fn) {
  return block(EFFECT_BLOCK, fn)
}
```

Effects are implemented as blocks (more on blocks shortly). The key difference from derived values: effects always run, they do not produce return values, and they can specify cleanup functions:

```javascript
effect(() => {
  const handler = (e) => console.log(e)
  window.addEventListener('resize', handler)

  return () => {
    // Cleanup function: runs before re-run and on unmount
    window.removeEventListener('resize', handler)
  }
})
```

The returned function is called a teardown. Ripple calls it before the effect re-runs and when the component unmounts.

## The Dependency Graph

All these tracked values and effects form a graph:

```mermaid
graph TD
    subgraph "Signals (Sources)"
        A["count = track(0)"]
        B["multiplier = track(2)"]
    end

    subgraph "Derived (Computed)"
        C["doubled = track(() => @count * 2)"]
        D["scaled = track(() => @count * @multiplier)"]
    end

    subgraph "Effects (Sinks)"
        E["effect: update DOM"]
        F["effect: log to console"]
    end

    A --> C
    A --> D
    B --> D
    C --> E
    D --> E
    D --> F
```

Signals are sources (data enters here). Derived values are intermediate nodes. Effects are sinks (data leaves the reactive system to affect the outside world).

When you update a signal:

1. Mark the signal's clock
2. Schedule dependent blocks for update
3. On the next microtask, run updates in topological order
4. Derived values recompute lazily when read
5. Effects re-run

This is called push-pull reactivity. Changes push invalidation through the graph, but actual computation is pulled (lazy).

## Blocks: Ripple's Execution Units

A block is a unit of reactive code. Components, effects, conditionals, and loops are all blocks.

From `packages/ripple/src/runtime/internal/client/constants.js`:

```javascript
export const ROOT_BLOCK = 1 << 1       // 2
export const RENDER_BLOCK = 1 << 2     // 4
export const EFFECT_BLOCK = 1 << 3     // 8
export const BRANCH_BLOCK = 1 << 4     // 16
export const FOR_BLOCK = 1 << 5        // 32
export const TRY_BLOCK = 1 << 6        // 64
export const IF_BLOCK = 1 << 7         // 128
export const SWITCH_BLOCK = 1 << 8     // 256
```

These are bitflags. A block can have multiple types by ORing flags together:

```javascript
const blockType = FOR_BLOCK | CONTAINS_TEARDOWN
// Check: (blockType & FOR_BLOCK) !== 0
```

Bitflags are a classic optimization. One number holds multiple boolean properties, and checks are single bitwise operations.

The block structure (simplified from `blocks.js`):

```javascript
{
  co: Component | null,   // Component context
  d: Dependency | null,   // First dependency
  first: Block | null,    // First child block
  f: number,              // Flags (block type + status)
  fn: Function,           // The render/effect function
  last: Block | null,     // Last child block
  next: Block | null,     // Next sibling
  p: Block | null,        // Parent block
  s: object | null,       // Block state
  t: Function | null,     // Teardown function
}
```

Blocks form a tree mirroring your component tree. When a signal changes, Ripple walks this tree to find and update affected blocks.

## Batching and Scheduling

Ripple does not update the DOM immediately on every change. That would be slow.

```javascript
let scheduler_mode = FLUSH_MICROTASK  // Default mode

export function schedule_update(block) {
  if (scheduler_mode === FLUSH_SYNC) {
    // Immediate update (used for flushSync)
    update_block(block)
  } else {
    // Queue for later
    pending_blocks.push(block)
    if (!flush_scheduled) {
      flush_scheduled = true
      queueMicrotask(flush)  // Run after current task
    }
  }
}
```

The `queueMicrotask` call schedules updates for the next microtask. This means:

```javascript
@count = 1
@count = 2
@count = 3
// Only one DOM update happens, with count = 3
```

Three changes, one update. Batching is automatic.

### The Microtask Queue

JavaScript has an event loop with tasks and microtasks. Microtasks run after the current task but before the next one:

```javascript
console.log(1)
queueMicrotask(() => console.log(2))
console.log(3)
// Output: 1, 3, 2
```

Ripple uses this to batch all synchronous changes into one update. User code runs (changing many signals), then the microtask fires, then the DOM updates once.

### flushSync: When You Need Immediate Updates

Sometimes you need changes to apply immediately:

```javascript
import { flushSync } from 'ripple'

flushSync(() => {
  @count = 5
})
// DOM is updated here, synchronously
const height = element.offsetHeight  // Accurate measurement
```

Use sparingly. Synchronous updates defeat batching.

## Proxy-Based Reactivity: Arrays and Objects

Primitive signals are simple. But what about arrays and objects?

```ripple
let items = track([1, 2, 3])
@items.push(4)  // How does this trigger updates?
```

Ripple wraps arrays and objects in Proxies. Look at `packages/ripple/src/runtime/proxy.js`:

```javascript
export function TrackedArray(array, parent, key) {
  // Don't double-wrap
  if (TRACKED_ARRAY in array || TRACKED_OBJECT in array) {
    return array
  }

  return new Proxy(array, {
    get(target, prop) {
      // Track reads
      if (active_dependency && isArrayIndex(prop)) {
        // Record dependency
      }
      return Reflect.get(target, prop)
    },

    set(target, prop, value) {
      // Track writes
      Reflect.set(target, prop, value)
      increment_clock()
      schedule_update()
      return true
    }
  })
}
```

Every property access goes through the Proxy's `get` trap. Every mutation goes through `set`. This is how array methods like `push`, `pop`, and `splice` become reactive without modification.

### The # Syntax for Tracked Collections

Ripple provides literal syntax for tracked arrays and objects:

```ripple
let items = #[1, 2, 3]       // TrackedArray
let user = #{ name: "Ada" }  // TrackedObject
```

This is sugar for `track([1, 2, 3])` and `track({ name: "Ada" })`, but the parser handles them specially for better code generation.

### Proxy Performance

Proxies have overhead. Every property access is intercepted. For most UI code, this is negligible. But if you are doing heavy computation inside a component, consider:

```javascript
// Bad: many proxy accesses
for (let i = 0; i < 10000; i++) {
  total += @items[i]  // Proxy trap fires 10000 times
}

// Better: copy to local variable
const localItems = @items  // One proxy access
for (let i = 0; i < 10000; i++) {
  total += localItems[i]  // Direct array access
}
```

In Python terms, this is like avoiding `self.something` in a hot loop by assigning to a local variable first.

## Building a Minimal Reactive System

Let us implement a toy version to solidify understanding:

```typescript
// signals.ts - A minimal reactive system

let currentEffect: (() => void) | null = null
const subscriptions = new WeakMap<Signal<any>, Set<() => void>>()

class Signal<T> {
  private value: T

  constructor(initial: T) {
    this.value = initial
    subscriptions.set(this, new Set())
  }

  get(): T {
    // If we're inside an effect, subscribe it
    if (currentEffect) {
      subscriptions.get(this)!.add(currentEffect)
    }
    return this.value
  }

  set(newValue: T): void {
    this.value = newValue
    // Notify all subscribers
    for (const effect of subscriptions.get(this)!) {
      effect()
    }
  }
}

function createSignal<T>(initial: T): [() => T, (v: T) => void] {
  const signal = new Signal(initial)
  return [
    () => signal.get(),
    (v) => signal.set(v)
  ]
}

function createEffect(fn: () => void): void {
  const effect = () => {
    currentEffect = effect
    fn()
    currentEffect = null
  }
  effect()  // Run immediately to collect dependencies
}

// Usage:
const [count, setCount] = createSignal(0)
const [name, setName] = createSignal("World")

createEffect(() => {
  console.log(`Hello, ${name()}! Count: ${count()}`)
})

setCount(1)  // Logs: "Hello, World! Count: 1"
setName("Ripple")  // Logs: "Hello, Ripple! Count: 1"
```

This is about 30 lines for a working reactive system. Ripple's version is more sophisticated (lazy computation, cleanup, batching, blocks), but the core idea is the same: track reads during computation, replay computations on write.

## TypeScript Insight: WeakMap for Memory Safety

Notice the `WeakMap` for subscriptions:

```typescript
const subscriptions = new WeakMap<Signal<any>, Set<() => void>>()
```

A `WeakMap` holds keys weakly. If a `Signal` is garbage collected, its entry in the `WeakMap` disappears automatically. This prevents memory leaks from orphaned subscriptions.

Python's `weakref.WeakKeyDictionary` is the equivalent.

Ripple uses similar patterns. When components unmount, their blocks and dependencies should be garbage collected. WeakMaps and careful cleanup ensure this happens.

## Common Reactivity Pitfalls

### Pitfall 1: Accessing Inside Callbacks

```ripple
let count = track(0)

setTimeout(() => {
  console.log(@count)  // This does NOT create a dependency
}, 1000)
```

The `@count` read happens inside `setTimeout`, not during the component render. No dependency is recorded. If `count` changes before the timeout fires, you still see the old value.

Fix: read the value outside if you need the current value, or use an effect if you need updates.

### Pitfall 2: Destructuring Too Early

```ripple
let user = track({ name: "Ada", age: 30 })
const { name, age } = @user  // Oops: name and age are now plain values

// Later...
@user.name = "Grace"  // This updates the tracked object
console.log(name)     // Still "Ada" - name is not tracked
```

Fix: access properties when you need them, not upfront.

### Pitfall 3: Mutating Without the Proxy

```ripple
let items = track([1, 2, 3])
const raw = @items
raw.push(4)  // Mutates the array but might miss reactive updates
```

If you extract the raw value and mutate it directly, the proxy is bypassed. Ripple handles this for common cases, but it is safer to always go through `@items.push(4)`.

## Exercises

1. **Trace a change**: Add `console.log` statements to your app to see the order of operations when a signal changes. When does the effect run relative to your click handler?

2. **Build a derived chain**: Create three signals where each depends on the previous: `a`, `b = a * 2`, `c = b + 10`. Change `a` and verify `c` updates correctly.

3. **Test batching**: In one click handler, set a signal to five different values. How many times does an effect observing that signal run?

4. **Implement computed**: Extend the minimal reactive system to support lazy derived values that only recompute when dependencies change.

5. **Read the source**: Find the `flush` function in `packages/ripple/src/runtime/internal/client/runtime.js`. What does it do? How does it prevent infinite loops?

## What is Next

You now understand signals, derived values, effects, and how Ripple tracks dependencies. In Part 4, we level up the TypeScript, covering advanced patterns: conditional types that compute types at compile time, mapped types that transform object shapes, and the template literal types that make Ripple's event handlers type-safe.

These are not academic exercises. They are the patterns you will encounter (and need to write) when building real applications and contributing to Ripple.

---

[← Back to Part 2](./02-types-as-copilot.md) | [Continue to Part 4: Advanced TypeScript Patterns →](./04-advanced-typescript.md)
