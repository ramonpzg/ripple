# Part 4: Advanced TypeScript Patterns

We covered generics, unions, and basic type inference. Now we go deeper. The patterns in this part are the ones that make TypeScript feel like a superpower rather than a tax.

Ripple's codebase uses all of these. By understanding them, you will be able to read any TypeScript code and, more importantly, write types that make your APIs delightful to use.

## Template Literal Types: String Manipulation at Compile Time

TypeScript can manipulate strings at the type level. This sounds academic until you see it in action.

Consider event handlers. In Ripple, you write:

```ripple
<button onClick={handleClick} onMouseEnter={handleHover}>
```

How does TypeScript know that `onClick` expects a `MouseEvent` and `onKeyDown` expects a `KeyboardEvent`? Template literal types.

```typescript
type EventName = keyof HTMLElementEventMap
// "click" | "mouseenter" | "keydown" | ... (100+ events)

type OnEventName = `on${Capitalize<EventName>}`
// "onClick" | "onMouseEnter" | "onKeyDown" | ...

type EventHandler<E extends EventName> = (event: HTMLElementEventMap[E]) => void

type EventHandlers = {
  [E in EventName as `on${Capitalize<E>}`]?: EventHandler<E>
}
```

Let us break this down:

1. `keyof HTMLElementEventMap` gives us all event names as a union
2. `` `on${Capitalize<EventName>}` `` creates a new string type with "on" prefix and capitalized event name
3. The mapped type `[E in EventName as ...]` iterates over events and transforms the key

The result: perfect autocomplete and type checking for all event handlers, generated from the DOM's own type definitions.

### Built-in String Manipulation Types

TypeScript provides these intrinsic types:

```typescript
type Upper = Uppercase<"hello">       // "HELLO"
type Lower = Lowercase<"HELLO">       // "hello"
type Cap = Capitalize<"hello">        // "Hello"
type Uncap = Uncapitalize<"Hello">    // "hello"
```

You can combine them:

```typescript
type KebabToPascal<S extends string> =
  S extends `${infer First}-${infer Rest}`
    ? `${Capitalize<First>}${KebabToPascal<Rest>}`
    : Capitalize<S>

type Test = KebabToPascal<"my-component-name">
// "MyComponentName"
```

This is recursive type-level string parsing. The `infer` keyword captures parts of the string, then we recursively process the rest.

### Practical Example: Route Params

Imagine you have routes like `/users/:id/posts/:postId`. You want TypeScript to infer the parameter names:

```typescript
type ExtractParams<Path extends string> =
  Path extends `${infer _Start}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof ExtractParams<Rest>]: string }
    : Path extends `${infer _Start}:${infer Param}`
      ? { [K in Param]: string }
      : {}

type Params = ExtractParams<"/users/:id/posts/:postId">
// { id: string; postId: string }
```

Now your routing library can provide type-safe params without any code generation.

## The `infer` Keyword: Pattern Matching for Types

You have seen `infer` a few times. It deserves focused attention.

`infer` only works in conditional type positions. It captures a type that you can then use:

```typescript
// Extract the return type of a function
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never

type A = ReturnType<() => string>        // string
type B = ReturnType<(x: number) => boolean>  // boolean

// Extract the element type of an array
type ElementType<T> = T extends (infer E)[] ? E : never

type C = ElementType<string[]>  // string
type D = ElementType<number[]>  // number

// Extract Promise's resolved type
type Awaited<T> = T extends Promise<infer U> ? U : T

type E = Awaited<Promise<string>>  // string
type F = Awaited<string>           // string (not a promise, returns as-is)
```

Ripple uses `infer` to extract component props:

```typescript
type InferProps<T> = T extends Component<infer P> ? P : never
```

### Multiple `infer` in One Pattern

You can use multiple `infer` keywords:

```typescript
type FirstAndLast<T extends any[]> =
  T extends [infer First, ...any[], infer Last]
    ? [First, Last]
    : never

type Test = FirstAndLast<[1, 2, 3, 4, 5]>  // [1, 5]
```

The `...any[]` in the middle matches zero or more elements.

## Distributive Conditional Types

Here is a behavior that surprises people. When a conditional type acts on a union, it distributes:

```typescript
type ToArray<T> = T extends any ? T[] : never

type A = ToArray<string | number>
// Result: string[] | number[]
// NOT: (string | number)[]
```

Each member of the union is processed separately, then the results are unioned.

This is useful for transformations:

```typescript
type NonNullable<T> = T extends null | undefined ? never : T

type A = NonNullable<string | null | undefined>
// Result: string
```

The `never` type disappears from unions (it is the empty set), so `string | never` simplifies to `string`.

### Preventing Distribution

Sometimes you do not want distribution. Wrap the type in a tuple:

```typescript
type ToArrayNonDistributive<T> = [T] extends [any] ? T[] : never

type A = ToArrayNonDistributive<string | number>
// Result: (string | number)[]
```

The tuple wrapper prevents the union from being distributed.

## Variadic Tuple Types

TypeScript can express tuples of variable length:

```typescript
type Concat<A extends any[], B extends any[]> = [...A, ...B]

type A = Concat<[1, 2], [3, 4]>  // [1, 2, 3, 4]

type Prepend<T, A extends any[]> = [T, ...A]

type B = Prepend<0, [1, 2, 3]>  // [0, 1, 2, 3]
```

This is powerful for function composition:

```typescript
type Parameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never

function concat<A extends any[], B extends any[]>(
  a: A,
  b: B
): [...A, ...B] {
  return [...a, ...b]
}

const result = concat([1, 2], ["a", "b"])
// Type: [number, number, string, string]
```

Ripple's `trackSplit` uses variadic tuples to return the split keys as a tuple of tracked values.

## `const` Type Parameters

When you pass a literal value to a generic function, TypeScript usually widens it:

```typescript
function identity<T>(x: T): T {
  return x
}

const a = identity("hello")  // Type: string (widened from "hello")
```

Adding `const` to the type parameter preserves literals:

```typescript
function identity<const T>(x: T): T {
  return x
}

const a = identity("hello")  // Type: "hello" (literal preserved)
```

Ripple uses this for `trackSplit`:

```typescript
function trackSplit<V extends Props, const K extends readonly (keyof V)[]>(
  value: V,
  splitKeys: K
): SplitResult<V, K>
```

Without `const K`, passing `['name', 'age']` would infer `K` as `string[]`. With `const K`, it infers `['name', 'age']` as a tuple of literal strings. This lets `SplitResult` compute the exact return type.

## Recursive Type Aliases

TypeScript allows types to reference themselves:

```typescript
type Json =
  | string
  | number
  | boolean
  | null
  | Json[]
  | { [key: string]: Json }

// Valid Json values:
const a: Json = "hello"
const b: Json = { nested: { deep: [1, 2, { more: "data" }] } }
```

Ripple's `TrackedObjectDeep` is recursive:

```typescript
type TrackedObjectDeep<T> =
  T extends string | number | boolean | null
    ? T | Tracked<T>
    : T extends Array<infer U>
      ? Array<TrackedObjectDeep<U>> | Tracked<Array<TrackedObjectDeep<U>>>
      : T extends object
        ? { [K in keyof T]: TrackedObjectDeep<T[K]> }
        : T
```

Each object property is recursively wrapped. This handles nested structures of any depth.

### Recursion Limits

TypeScript has a recursion limit (around 50 levels) to prevent infinite types from crashing the compiler. If you hit it, you will see:

```
Type instantiation is excessively deep and possibly infinite.
```

Usually this means your recursive type does not have a proper base case, or you are trying to process something too deeply nested.

## Type Predicates and Assertion Functions

A type predicate narrows types in a way TypeScript understands:

```typescript
function isString(x: unknown): x is string {
  return typeof x === "string"
}

function process(x: string | number) {
  if (isString(x)) {
    // x is string here
    console.log(x.toUpperCase())
  } else {
    // x is number here
    console.log(x.toFixed(2))
  }
}
```

The `x is string` return type is a type predicate. It tells TypeScript "if this function returns true, the argument is a string."

Assertion functions throw if the condition is false:

```typescript
function assertIsString(x: unknown): asserts x is string {
  if (typeof x !== "string") {
    throw new Error("Expected string")
  }
}

function process(x: unknown) {
  assertIsString(x)
  // x is string from here on
  console.log(x.toUpperCase())
}
```

Use type predicates for filtering. Use assertion functions for validation that should never fail in correct code.

## Module Augmentation

You can extend types from other modules:

```typescript
// Extend the global Window interface
declare global {
  interface Window {
    myCustomProperty: string
  }
}

// Now this is valid:
window.myCustomProperty = "hello"
```

Ripple augments the ESTree AST types:

```typescript
declare module 'estree' {
  interface FunctionDeclaration {
    metadata?: {
      tracked?: boolean
      // ... other compiler metadata
    }
  }
}
```

This lets Ripple attach metadata to AST nodes without creating a parallel type hierarchy.

### Declaration Merging

Interfaces with the same name automatically merge:

```typescript
interface User {
  name: string
}

interface User {
  age: number
}

// Equivalent to:
interface User {
  name: string
  age: number
}
```

This is how libraries let you extend their types. Ripple could expose a `RippleConfig` interface that users extend:

```typescript
// In user code:
declare module 'ripple' {
  interface RippleConfig {
    myPlugin: { option: boolean }
  }
}
```

## Branded Types: Nominal Typing in a Structural World

TypeScript is structurally typed. Two types with the same shape are compatible:

```typescript
type UserId = string
type PostId = string

function getUser(id: UserId) { }
function getPost(id: PostId) { }

const userId: UserId = "user_123"
const postId: PostId = "post_456"

getUser(postId)  // No error! Both are just strings
```

Branded types add a phantom property to distinguish them:

```typescript
type Brand<K, T> = K & { __brand: T }

type UserId = Brand<string, "UserId">
type PostId = Brand<string, "PostId">

function createUserId(id: string): UserId {
  return id as UserId
}

function createPostId(id: string): PostId {
  return id as PostId
}

const userId = createUserId("user_123")
const postId = createPostId("post_456")

getUser(postId)  // Error! Type 'PostId' is not assignable to type 'UserId'
```

The `__brand` property does not exist at runtime. It is purely a compile-time marker.

Ripple uses a similar technique with unique symbols:

```typescript
declare const TRACKED: unique symbol

export type Tracked<V> = {
  [TRACKED]: V
  // ... other properties
}
```

The unique symbol ensures `Tracked<number>` is not accidentally compatible with a plain object that happens to have the same properties.

## Putting It Together: A Real-World Type

Let us design a type-safe event emitter using these patterns:

```typescript
type EventMap = {
  click: { x: number; y: number }
  keypress: { key: string; code: number }
  resize: { width: number; height: number }
}

type EventEmitter<Events extends Record<string, any>> = {
  on<E extends keyof Events>(
    event: E,
    handler: (payload: Events[E]) => void
  ): void

  emit<E extends keyof Events>(
    event: E,
    payload: Events[E]
  ): void

  off<E extends keyof Events>(
    event: E,
    handler: (payload: Events[E]) => void
  ): void
}

function createEmitter<Events extends Record<string, any>>(): EventEmitter<Events> {
  const handlers = new Map<keyof Events, Set<Function>>()

  return {
    on(event, handler) {
      if (!handlers.has(event)) handlers.set(event, new Set())
      handlers.get(event)!.add(handler)
    },
    emit(event, payload) {
      handlers.get(event)?.forEach(h => h(payload))
    },
    off(event, handler) {
      handlers.get(event)?.delete(handler)
    }
  }
}

// Usage:
const emitter = createEmitter<EventMap>()

emitter.on('click', ({ x, y }) => {
  // x and y are typed as number
  console.log(x, y)
})

emitter.emit('click', { x: 100, y: 200 })  // OK
emitter.emit('click', { x: "wrong" })      // Error: string not assignable to number
emitter.emit('unknown', {})                 // Error: 'unknown' not in EventMap
```

This combines:
- Generic type parameters (`Events`)
- Indexed access types (`Events[E]`)
- `keyof` for key constraints
- Mapped implicit inference

The result is an API where TypeScript catches event name typos and payload shape mismatches at compile time.

## TypeScript Patterns in Ripple: A Summary

Here is where Ripple uses each pattern:

| Pattern | Where in Ripple | Purpose |
|---------|-----------------|---------|
| Generics | `track<V>`, `Tracked<V>` | Type-safe reactive values |
| Conditional Types | `InferComponent<T>` | Distinguish function vs value components |
| Mapped Types | `PickKeys`, `RestKeys` | Transform prop objects |
| Template Literals | Event handler types | Type-safe `onClick`, `onKeyDown`, etc. |
| `const` Parameters | `trackSplit` | Preserve literal key names |
| Recursive Types | `TrackedObjectDeep` | Handle nested reactive data |
| Unique Symbols | `TRACKED_ARRAY`, `TRACKED_OBJECT` | Brand tracked values |
| Module Augmentation | ESTree extensions | Add compiler metadata to AST |

## Exercises

1. **Build a Path type**: Create a type that extracts path segments from a string like `"users/123/posts"` into `["users", "123", "posts"]`.

2. **Type-safe builder pattern**: Create a `QueryBuilder` where you can only call `.where()` after `.from()`, and `.execute()` only after both. Use generics to track state.

3. **Deep Partial**: Create a type `DeepPartial<T>` that makes all properties optional, recursively, including nested objects.

4. **Read Ripple's trackSplit**: Find the full type definition in `packages/ripple/types/index.d.ts`. Can you trace through how the return type is computed?

5. **Create a type-safe CSS-in-JS helper**: Define a type that only allows valid CSS property names and appropriate value types (e.g., `width: number | string`, `display: "block" | "flex" | ...`).

## A Word of Caution

These patterns are powerful, but they are not always the answer. Complex types can:

- Slow down the TypeScript compiler
- Produce inscrutable error messages
- Confuse colleagues (or future you)

Use advanced types when they provide genuine value: better autocomplete, catching real bugs, enabling powerful APIs. Do not use them to show off.

Ripple's types are advanced because they serve real purposes. The `trackSplit` type lets you destructure reactive objects with full type safety. The event handler types prevent typos and wrong handler signatures. These are worth the complexity.

A `Monad<T>` type that nobody understands is not worth anything.

## What is Next

In Part 5, we shift from runtime to compile time. The Ripple compiler transforms `.ripple` files into JavaScript. Understanding how compilers work will make you a better programmer in any language.

We will trace through Ripple's three-phase compilation: parse, analyze, transform. You will see how the `@` operator becomes function calls, how JSX becomes DOM operations, and how the compiler catches errors before your code runs.

---

[← Back to Part 3](./03-signals-and-reactivity.md) | [Continue to Part 5: The Compiler as a Teacher →](./05-the-compiler.md)
