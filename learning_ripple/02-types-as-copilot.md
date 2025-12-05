# Part 2: The Type System as Your Co-pilot

In Part 1, you built a working Ripple app and wrote basic type annotations. Now we go deeper. The goal is to understand TypeScript well enough that types feel like a helpful assistant rather than a bureaucratic obstacle.

Ripple's type definitions are our textbook. They demonstrate practical patterns you will use constantly.

## Generics: Functions That Work With Any Type

Open `packages/ripple/types/index.d.ts`. Near the top, you will find something like this:

```typescript
export function track<V>(value?: V): Tracked<V>
```

That `<V>` is a generic type parameter. It means "whatever type you pass in, I will remember and use in my return type."

```typescript
let count = track(0)          // Tracked<number>
let name = track("hello")     // Tracked<string>
let active = track(true)      // Tracked<boolean>
```

TypeScript infers the type from the argument. You do not have to write `track<number>(0)` because the compiler figures it out. This is type inference, and it is why TypeScript feels less verbose than you might expect.

### Your Python Mental Model

Python generics work similarly since 3.9+:

```python
from typing import TypeVar, Generic

T = TypeVar('T')

class Tracked(Generic[T]):
    def __init__(self, value: T):
        self.value = value

count: Tracked[int] = Tracked(0)
name: Tracked[str] = Tracked("hello")
```

TypeScript's syntax is terser (`<V>` inline vs. `TypeVar` declaration), but the concept is identical. You are telling the type system "there is a type here, track it for me."

### Why Generics Matter for UI Code

Consider a component that renders a list:

```ripple
component List<T>(props: { items: T[], render: (item: T) => void }) {
  for (const item of props.items) {
    {props.render(item)}
  }
}
```

Without generics, you would have to write separate components for `StringList`, `NumberList`, `UserList`, etc. With generics, one component handles all cases, and TypeScript ensures you do not accidentally render a `User` as if it were a `string`.

## The Tracked Type: A Case Study

Let us examine how Ripple defines `Tracked<V>`:

```typescript
// Simplified from packages/ripple/types/index.d.ts
export type Tracked<V> = {
  // Internal properties - you should never access these directly
  readonly __v: V
  readonly a: unknown
  readonly b: unknown
  readonly c: unknown
  readonly f: number
}
```

This is a mapped object type. Each property has a name and a type. The `readonly` modifier means you cannot reassign these properties (TypeScript will error if you try).

But wait. Those `__v`, `a`, `b`, `c`, `f` properties are implementation details. You are not supposed to touch them directly. The `@` operator exists precisely to hide this internal structure.

Here is a pattern Ripple uses: expose the type so the compiler knows the shape, but discourage direct access through naming conventions (`__v` with double underscore) and documentation.

### A Flaw Worth Noting

The internal properties are still accessible if you try hard enough:

```typescript
let count = track(0)
console.log(count.__v)  // TypeScript allows this, but you should not do it
```

Some frameworks use private class fields (`#privateField`) or Symbols to truly hide internals. Ripple chose visibility over absolute encapsulation. This is a trade-off: easier debugging but requires discipline.

In Python, you would use `_single_underscore` naming conventions for the same effect. True privacy (name mangling with `__double`) is available but rarely used because the culture prefers "we are all consenting adults here."

## Type Inference Deep Dive

TypeScript is smart about inferring types. Sometimes too smart, in ways that can surprise you.

```typescript
// TypeScript infers the type from the right side
let x = 5              // number (inferred)
let y: number = 5      // number (explicit)

// Both are equivalent, but inference reduces noise

// Watch out: const vs let changes inference
const a = 5            // Type is literally 5 (a literal type)
let b = 5              // Type is number (widened)

// This matters for string literals
const direction = "north"    // Type is "north"
let heading = "north"        // Type is string

// To keep the literal type with let:
let heading2 = "north" as const  // Type is "north"
```

Ripple uses this extensively. Look at how `trackSplit` is typed:

```typescript
export function trackSplit<V extends Props, const K extends readonly (keyof V)[]>(
  value: V,
  splitKeys: K
): SplitResult<V, K>
```

See that `const K`? It tells TypeScript to preserve the literal types of the keys you pass. Without it, `['name', 'age']` would be inferred as `string[]` instead of `['name', 'age']` (a tuple of specific strings).

This is advanced stuff, but you will encounter it. The point is that TypeScript's inference system is sophisticated, and library authors leverage it to provide excellent developer experience.

## Union Types: Either This or That

A union type means "this value could be any of these types":

```typescript
type Result<T> = T | null | undefined
type Status = "loading" | "success" | "error"
type ID = string | number
```

Ripple uses unions for component children:

```typescript
type Children = Component | string | number | null | undefined
```

A child could be a component, text, a number (which gets stringified), or nothing.

### Discriminated Unions

Here is a powerful pattern. Instead of:

```typescript
type Response = {
  success: boolean
  data?: User
  error?: string
}
```

You write:

```typescript
type Response =
  | { success: true; data: User }
  | { success: false; error: string }
```

Now TypeScript knows that if `success` is `true`, `data` exists. If `success` is `false`, `error` exists. No more checking for undefined.

```typescript
function handleResponse(response: Response) {
  if (response.success) {
    console.log(response.data.name)  // TypeScript knows data exists
  } else {
    console.log(response.error)      // TypeScript knows error exists
  }
}
```

This is called a discriminated union. The `success` property is the discriminant that lets TypeScript narrow the type.

Python's equivalent is using `Literal` types with `TypeGuard` or the newer `match` statement:

```python
from typing import Literal, Union

class SuccessResponse:
    success: Literal[True]
    data: User

class ErrorResponse:
    success: Literal[False]
    error: str

Response = Union[SuccessResponse, ErrorResponse]
```

TypeScript's approach is more compact and works seamlessly in conditionals.

## Type Narrowing: Making Types More Specific

When you check a condition, TypeScript automatically narrows the type:

```typescript
function process(value: string | number) {
  if (typeof value === "string") {
    // Inside this block, value is string
    console.log(value.toUpperCase())
  } else {
    // Here, value is number
    console.log(value.toFixed(2))
  }
}
```

Common narrowing techniques:

```typescript
// typeof checks
if (typeof x === "string") { }
if (typeof x === "number") { }
if (typeof x === "function") { }

// Truthiness checks
if (x) { }                    // Excludes null, undefined, "", 0, false
if (x !== null) { }           // Excludes null
if (x !== undefined) { }      // Excludes undefined

// instanceof checks
if (x instanceof Date) { }
if (x instanceof Error) { }

// "in" checks
if ("name" in obj) { }        // obj has a name property

// Array.isArray
if (Array.isArray(x)) { }
```

Ripple's runtime uses narrowing extensively. Look at `packages/ripple/src/runtime/proxy.js`:

```javascript
export function TrackedArray(array, parent, key) {
  if (TRACKED_ARRAY in array || TRACKED_OBJECT in array) {
    return array  // Already wrapped, return as-is
  }
  // ... wrap the array
}
```

The `in` check narrows the type to exclude already-wrapped values.

## Mapped Types: Transforming Object Types

A mapped type creates a new type by transforming each property of an existing type:

```typescript
// Make all properties optional
type Partial<T> = {
  [K in keyof T]?: T[K]
}

// Make all properties required
type Required<T> = {
  [K in keyof T]-?: T[K]
}

// Make all properties readonly
type Readonly<T> = {
  readonly [K in keyof T]: T[K]
}
```

The syntax `[K in keyof T]` means "for each key K in type T."

Ripple uses mapped types for prop spreading:

```typescript
type Props = { name: string; age: number; active: boolean }

// Extract just some keys
type PickedProps = Pick<Props, 'name' | 'age'>
// Result: { name: string; age: number }

// Remove some keys
type OmittedProps = Omit<Props, 'active'>
// Result: { name: string; age: number }
```

Look at this pattern from Ripple's type definitions:

```typescript
type PickKeys<T, K extends readonly (keyof T)[]> = {
  [I in keyof K]: Tracked<T[K[I] & keyof T]>
}
```

This takes an object type `T` and a tuple of keys `K`, and produces a tuple of `Tracked<>` values. It is used by `trackSplit` to give you properly typed split results.

## Conditional Types: Types That Branch

Conditional types let you write `if/else` at the type level:

```typescript
type IsString<T> = T extends string ? true : false

type A = IsString<"hello">  // true
type B = IsString<42>       // false
```

Ripple uses this for component inference:

```typescript
type InferComponent<T> = T extends () => infer R
  ? (R extends Component<any> ? R : T)
  : T
```

Translation: "If T is a function that returns something, check if that return type is a Component. If so, use that. Otherwise, use T directly."

The `infer` keyword captures a type in a conditional position. It is like pattern matching for types:

```typescript
type GetArrayElement<T> = T extends Array<infer E> ? E : never

type X = GetArrayElement<string[]>  // string
type Y = GetArrayElement<number[]>  // number
type Z = GetArrayElement<string>    // never (not an array)
```

### The `never` Type

`never` represents "this should not happen" or "this is impossible." If a function always throws, its return type is `never`. If a conditional type has no valid case, it returns `never`.

```typescript
function fail(message: string): never {
  throw new Error(message)
}

type NeverCase = string & number  // never (no value is both string and number)
```

## Function Overloading

Sometimes a function behaves differently based on its arguments. TypeScript lets you declare multiple signatures:

```typescript
// From Ripple's type definitions (simplified)
export function track<V>(fn: () => V): Tracked<V>
export function track<V>(value: V): Tracked<V>
export function track<V>(value?: V): Tracked<V>  // Implementation signature
```

The first overload: if you pass a function, the tracked value is derived.
The second overload: if you pass a plain value, it is a simple signal.

When you call `track()`, TypeScript matches against the overloads in order and uses the first one that fits. This is how Ripple provides different behavior for `track(0)` vs `track(() => x * 2)`.

Python has `@overload` from typing, which works similarly:

```python
from typing import overload

@overload
def track(fn: Callable[[], T]) -> Tracked[T]: ...

@overload
def track(value: T) -> Tracked[T]: ...

def track(value):
    # Implementation
    ...
```

## Reading Real Type Definitions

Let us look at a more complex type from Ripple. In `packages/ripple/types/index.d.ts`:

```typescript
export type TrackedObjectDeep<T> =
  T extends string | number | boolean | null
    ? T | Tracked<T>
    : T extends TrackedArray<infer U>
      ? TrackedArray<U> | Tracked<TrackedArray<U>>
      : T extends Array<infer U>
        ? Array<TrackedObjectDeep<U>> | Tracked<Array<TrackedObjectDeep<U>>>
        : T extends object
          ? { [K in keyof T]: TrackedObjectDeep<T[K]> | Tracked<TrackedObjectDeep<T[K]>> }
          : T | Tracked<T>
```

This looks intimidating. Let us break it down:

1. If T is a primitive (string, number, boolean, null), the result is either T or Tracked<T>
2. If T is already a TrackedArray, keep it as-is or wrap in Tracked
3. If T is a plain array, recursively apply TrackedObjectDeep to its elements
4. If T is an object, recursively apply TrackedObjectDeep to each property
5. Otherwise, just allow T or Tracked<T>

This is a recursive conditional type. It handles nested structures of any depth.

Why would you need this? When you have deeply nested reactive data:

```typescript
let state = track({
  user: {
    profile: {
      name: "Alice",
      settings: {
        theme: "dark",
        notifications: true
      }
    }
  }
})
```

The `TrackedObjectDeep` type ensures that every level of nesting can be either a raw value or a tracked value.

## The Expand Type: A Useful Trick

You will often see this pattern in Ripple and other libraries:

```typescript
type Expand<T> = T extends infer O ? { [K in keyof O]: O[K] } : never
```

What does it do? It forces TypeScript to expand a type into its full form. Compare:

```typescript
type User = { name: string } & { age: number }
// Hover shows: { name: string } & { age: number }

type ExpandedUser = Expand<User>
// Hover shows: { name: string; age: number }
```

This is purely cosmetic for error messages and IDE tooltips. The actual behavior is identical. But when you are debugging type errors, seeing the expanded form helps immensely.

## Exercises

1. **Write a generic function**: Create a `first<T>(array: T[]): T | undefined` function that returns the first element of an array.

2. **Define a discriminated union**: Create a `AsyncState<T>` type that represents loading, success (with data of type T), or error (with an error message).

3. **Use mapped types**: Create a `Nullable<T>` type that makes every property of T nullable (`T[K] | null`).

4. **Read Ripple's event types**: Open `packages/ripple/types/index.d.ts` and find the event handler types. How does Ripple type the `onClick` handler?

5. **Explore conditional types**: What does `Extract<"a" | "b" | "c", "a" | "b">` return? What about `Exclude<"a" | "b" | "c", "a">`? (These are built-in utility types.)

## The Bigger Picture

```mermaid
graph LR
    subgraph "TypeScript Concepts"
        A[Generics] --> B[Type Inference]
        B --> C[Union Types]
        C --> D[Conditional Types]
        D --> E[Mapped Types]
        E --> F[Utility Types]
    end

    subgraph "How Ripple Uses Them"
        G["track<V>()"] --> A
        H["Tracked<V>"] --> A
        I["Props types"] --> C
        J["TrackedObjectDeep"] --> D
        K["PickKeys"] --> E
        L["Expand, Props"] --> F
    end
```

TypeScript's type system is a programming language in itself. You do not need to master every corner case. What matters is recognizing patterns when you see them and knowing enough to modify existing types.

In Part 3, we stop looking at types and start looking at behavior. How does Ripple's reactivity actually work? What happens when you change a tracked value? We will trace through the source code step by step.

---

[← Back to Part 1](./01-first-contact.md) | [Continue to Part 3: Signals and the Reactive Graph →](./03-signals-and-reactivity.md)
