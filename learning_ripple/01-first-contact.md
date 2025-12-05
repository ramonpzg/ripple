# Part 1: First Contact

You want to learn TypeScript. You also want to understand how modern UI frameworks actually work, not just use them like a black box. Good. Most tutorials teach you TypeScript by having you write a `greeter(name: string)` function. That is boring and teaches you nothing about building real software.

We are going to do something different. You will build a working application in the next ten minutes. Then you will look at the Ripple source code to understand what made it work. By the end of this series, you will know TypeScript well enough to contribute to Ripple itself.

This is the Fast.ai approach applied to TypeScript and UI frameworks: start with something that works, then peel back the layers.

## What You Need

Your setup sounds solid already. Here is the checklist:

- Bun installed (`curl -fsSL https://bun.sh/install | bash`)
- Zed or Helix ready (Ripple has editor plugins for both)
- A terminal on Hyprland
- That Nvidia GPU will be useful later when we build visualization dashboards

Verify Bun is working:

```bash
bun --version  # Should be 1.0+
```

## Your First Ripple App in Five Minutes

Forget theory. Let us build something.

```bash
mkdir ripple-playground && cd ripple-playground
bun create ripple
```

The CLI will ask you a few questions. Pick the defaults for now. Once it finishes:

```bash
bun install
bun dev
```

Open your browser to `http://localhost:5173`. You should see something. Congratulations, you have a running Ripple app. But what did you just run?

## The Anatomy of a Ripple Component

Open `src/App.ripple` in your editor. You will see something like this:

```ripple
component App() {
  let count = track(0)

  <div>
    <h1>Count: {@count}</h1>
    <button onClick={() => @count++}>Increment</button>
  </div>
}

export default App
```

If you know React, this looks familiar but strange. If you only know Python, this looks like JSX with some odd symbols. Let us break it down.

### The `component` Keyword

In React, components are functions that return JSX. In Ripple, components are declared with the `component` keyword and do not return anything. The JSX is imperative, not declarative.

```ripple
// Ripple: No return statement
component Greeting() {
  <h1>Hello</h1>
}

// React equivalent (for comparison)
function Greeting() {
  return <h1>Hello</h1>
}
```

This is not just syntax sugar. The absence of a return statement means Ripple can do things React cannot. More on that in Part 3.

### The `@` Operator

See that `@count`? That is Ripple's reactive access operator. When you write `@count`, you are reading the current value of a tracked variable. When you write `@count++`, you are updating it.

```ripple
let count = track(0)   // Create a tracked value
@count                 // Read: returns 0
@count++               // Write: sets to 1, returns 0
@count                 // Read: returns 1
```

In Python terms, think of `track()` as creating a special container object, and `@` as the mechanism for getting/setting its contents:

```python
# Python mental model (not actual code)
class Tracked:
    def __init__(self, value):
        self._value = value

    def get(self):
        return self._value

    def set(self, new_value):
        self._value = new_value
        self._notify_subscribers()  # Magic happens here

count = Tracked(0)
count.get()      # Like @count in Ripple
count.set(1)     # Like @count = 1 in Ripple
```

The difference is that Ripple's `@` operator is compile-time syntax, not runtime method calls. The compiler transforms `@count` into efficient reactive code. We will dig into exactly what that looks like in Part 3.

## TypeScript Enters the Stage

Now let us add types. Modify your `App.ripple`:

```ripple
type CounterProps = {
  initialValue: number
  step?: number  // Optional property
}

component Counter(props: CounterProps) {
  let count = track(props.initialValue)
  const step = props.step ?? 1

  <div>
    <span>{@count}</span>
    <button onClick={() => @count += step}>+{step}</button>
  </div>
}

component App() {
  <div>
    <Counter initialValue={0} />
    <Counter initialValue={100} step={10} />
  </div>
}

export default App
```

Save the file. The browser updates instantly. Try removing `initialValue` from one of the Counter instances. TypeScript will complain.

### What Just Happened?

You wrote your first TypeScript type annotation. Let us dissect it:

```typescript
type CounterProps = {
  initialValue: number   // Required: must be a number
  step?: number          // Optional: the ? makes it optional
}
```

This is an object type. In Python, you might write:

```python
from typing import TypedDict, Optional

class CounterProps(TypedDict):
    initialValue: int
    step: Optional[int]  # or step: int | None in Python 3.10+
```

The `??` operator is called nullish coalescing. It returns the right side only if the left side is `null` or `undefined`:

```typescript
const step = props.step ?? 1
// If props.step is undefined, step becomes 1
// If props.step is 0, step stays 0 (unlike || which would give 1)
```

Python's equivalent is `props.step if props.step is not None else 1`, or in Python 3.8+: `props.get('step') or 1` (though that handles falsy values differently).

## The Type System is Your Linter on Steroids

Create a new file `src/types-demo.ts` (note: `.ts`, not `.ripple`):

```typescript
// This is a plain TypeScript file
// Let's explore types without any Ripple magic

// Primitive types
let name: string = "Ripple"
let version: number = 1.0
let isAwesome: boolean = true

// Arrays
let numbers: number[] = [1, 2, 3]
let moreNumbers: Array<number> = [4, 5, 6]  // Same thing, different syntax

// Objects
let person: { name: string; age: number } = {
  name: "You",
  age: 25
}

// Functions
function add(a: number, b: number): number {
  return a + b
}

// Arrow functions (common in UI code)
const multiply = (a: number, b: number): number => a * b

// Type aliases (what we used for props)
type Point = { x: number; y: number }
const origin: Point = { x: 0, y: 0 }

// Union types (either/or)
type StringOrNumber = string | number
let flexible: StringOrNumber = "hello"
flexible = 42  // Also valid

// Literal types (specific values)
type Direction = "north" | "south" | "east" | "west"
let heading: Direction = "north"
// heading = "up"  // Error: not a valid Direction
```

Coming from Python, you already know type hints. TypeScript's syntax is slightly different:

| Python | TypeScript |
|--------|------------|
| `x: int` | `x: number` |
| `x: str` | `x: string` |
| `x: bool` | `x: boolean` |
| `x: list[int]` | `x: number[]` |
| `x: dict[str, int]` | `x: { [key: string]: number }` |
| `x: int \| None` | `x: number \| null` |
| `Optional[int]` | `number \| undefined` or `number?` in object types |

The key difference: TypeScript distinguishes between `null` (explicit absence) and `undefined` (not yet assigned). Python has only `None`. This will matter when we look at Ripple's internals.

## Peeking Behind the Curtain

Now the interesting part. What does Ripple actually compile your component into?

When you write:

```ripple
component Counter(props: CounterProps) {
  let count = track(props.initialValue)
  <button onClick={() => @count++}>{@count}</button>
}
```

Ripple's compiler transforms it into something like:

```javascript
function Counter(anchor, props, __block) {
  let count = track(props.initialValue)

  // Create a button element
  const button = document.createElement('button')

  // Set up reactive text content
  effect(() => {
    button.textContent = get(count)
  })

  // Attach click handler
  button.addEventListener('click', () => {
    set(count, get(count) + 1)
  })

  // Insert into DOM
  anchor.before(button)
}
```

This is a simplification, but it captures the essence. The `@` operator becomes `get()` and `set()` calls. The JSX becomes DOM operations. Effects automatically re-run when their dependencies change.

Look at the real transformation by checking your dev tools. In your browser, open the Network tab, find the compiled JavaScript, and search for your component name.

## The Big Picture

Here is how Ripple works at a high level:

```mermaid
graph TD
    A[".ripple file"] --> B["Parser (Acorn + extensions)"]
    B --> C["AST with Ripple nodes"]
    C --> D["Analyzer"]
    D --> E["Transformer"]
    E --> F["JavaScript output"]
    F --> G["Vite bundles it"]
    G --> H["Browser runs it"]

    subgraph "Compiler Phases"
        B
        C
        D
        E
    end

    subgraph "Runtime"
        I["track() creates signals"]
        J["effect() tracks dependencies"]
        K["DOM updates automatically"]
        I --> J --> K
    end

    H --> I
```

The compiler is in `packages/ripple/src/compiler/`. The runtime is in `packages/ripple/src/runtime/`. We will explore both deeply.

## Exercises

Before moving to Part 2, try these:

1. **Add a decrement button** to the Counter component. Make it subtract the step value.

2. **Create a new component** called `Toggle` that shows "ON" or "OFF" based on a tracked boolean. Style it differently for each state.

3. **Break the types intentionally**: Pass a string where a number is expected and read the error message. TypeScript errors are verbose but informative.

4. **Explore the compiled output**: Use your browser's dev tools to find the compiled JavaScript. Can you spot the `track()` calls? The event handlers?

5. **Check out the source**: Open `packages/ripple/src/runtime/index-client.js` in the Ripple repository. Find the `track` export. Do not worry if the code looks cryptic; we will decode it together.

## What is Next

In Part 2, we will go deeper into TypeScript's type system. You will learn generics, type inference, and how Ripple uses these features to provide excellent autocomplete and error messages. We will also look at the actual type definitions in `packages/ripple/types/index.d.ts`.

The goal is not to memorize syntax. It is to understand how types help you write correct code faster. Ripple's codebase is a masterclass in practical TypeScript.

---

[Continue to Part 2: The Type System as Your Co-pilot →](./02-types-as-copilot.md)
