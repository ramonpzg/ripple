# Part 5: The Compiler as a Teacher

Compilers are where the magic happens. That `.ripple` file you write becomes JavaScript that runs in the browser. Understanding this transformation makes you a better programmer in any language.

Ripple's compiler is approachable. It is written in JavaScript, has clear phases, and does not try to be clever at the expense of readability. Let us trace through how `@count` becomes `get(count)`.

## Why Study Compilers?

You might think compilers are esoteric. They are not. Every time you write code that generates other code (templates, macros, build scripts), you are doing compiler work. Understanding compilers helps you:

- Debug mysterious transformation errors
- Write better tooling (linters, formatters, code mods)
- Understand why some code patterns are fast and others are slow
- Contribute to language tools like Ripple

If you have done AST manipulation in Python (with `ast` module or tools like `libcst`), you are already familiar with the concepts.

## The Three Phases

Ripple's compiler has three phases:

```mermaid
graph LR
    A["Source Code<br/>.ripple file"] --> B["Phase 1: Parse"]
    B --> C["AST<br/>(Abstract Syntax Tree)"]
    C --> D["Phase 2: Analyze"]
    D --> E["Annotated AST<br/>+ Metadata"]
    E --> F["Phase 3: Transform"]
    F --> G["JavaScript Output"]

    style B fill:#e1f5fe
    style D fill:#fff3e0
    style F fill:#e8f5e9
```

1. **Parse**: Convert text into a tree structure (AST)
2. **Analyze**: Validate the AST, gather information, detect errors
3. **Transform**: Convert the annotated AST into JavaScript

Each phase lives in its own directory: `packages/ripple/src/compiler/phases/1-parse/`, `2-analyze/`, `3-transform/`.

## Phase 1: Parsing

The parser reads text and produces an AST. Ripple extends Acorn, a popular JavaScript parser, to understand Ripple-specific syntax.

### What is an AST?

Consider this code:

```javascript
let x = 1 + 2
```

The AST represents it as a tree:

```
VariableDeclaration
├── kind: "let"
└── declarations
    └── VariableDeclarator
        ├── id: Identifier { name: "x" }
        └── init: BinaryExpression
            ├── operator: "+"
            ├── left: Literal { value: 1 }
            └── right: Literal { value: 2 }
```

Every language construct becomes a node. Nodes have types (`VariableDeclaration`, `BinaryExpression`) and properties (`operator`, `left`, `right`).

### The Acorn Plugin

Open `packages/ripple/src/compiler/phases/1-parse/acorn-plugins/ripple-plugin.js`. This file extends Acorn to recognize:

- The `@` operator (reactive access)
- `#[]` and `#{}` literals (tracked collections)
- The `component` keyword
- JSX syntax
- The `#server` keyword (for server functions)

Here is how Ripple handles the `@` operator:

```javascript
// Simplified from the actual code
parseExprAtom(refDestructuringErrors) {
  if (this.type === tt.at) {  // '@' token
    this.next()  // Consume the '@'
    const argument = this.parseExprAtom(refDestructuringErrors)
    return {
      type: 'UnaryExpression',
      operator: '@',
      prefix: true,
      argument
    }
  }
  return super.parseExprAtom(refDestructuringErrors)
}
```

When the parser sees `@`, it creates a `UnaryExpression` node with `operator: '@'`. Later phases transform this into a `get()` or `set()` call.

### The Lexer: Tokenization

Before parsing, the lexer (tokenizer) breaks text into tokens:

```javascript
// Input: @count + 1
// Tokens: [@] [count] [+] [1]
```

Ripple's lexer recognizes `@` as its own token type:

```javascript
// From acorn-plugins/ripple-lexer.js
tt.at = new TokenType('@', { beforeExpr: true, prefix: true })
tt.hash = new TokenType('#', { beforeExpr: true, prefix: true })
tt.component = new TokenType('component', { keyword: true })
```

The `beforeExpr: true` tells the parser that what follows is an expression. `prefix: true` means it comes before its operand.

### Parsing JSX

JSX is not standard JavaScript. The parser needs special handling:

```javascript
// Input: <div class="foo">Hello</div>
// Becomes:
{
  type: 'JSXElement',
  openingElement: {
    type: 'JSXOpeningElement',
    name: { type: 'JSXIdentifier', name: 'div' },
    attributes: [{
      type: 'JSXAttribute',
      name: { type: 'JSXIdentifier', name: 'class' },
      value: { type: 'Literal', value: 'foo' }
    }]
  },
  children: [{
    type: 'JSXText',
    value: 'Hello'
  }],
  closingElement: { ... }
}
```

Ripple parses JSX as first-class syntax rather than transforming it via a separate tool like Babel.

### AST Explorer

The best way to understand ASTs is to play with them. Visit [astexplorer.net](https://astexplorer.net/), select JavaScript, and paste code. Watch the tree update as you type.

For Ripple-specific syntax, you can use the compiler directly:

```javascript
import { parse } from '@ripple-ts/ripple/compiler'

const source = `
component App() {
  let count = track(0)
  <div>{@count}</div>
}
`

const ast = parse(source, { filename: 'App.ripple' })
console.log(JSON.stringify(ast, null, 2))
```

## Phase 2: Analysis

The analyzer validates the AST and gathers metadata. It catches errors before transformation.

Open `packages/ripple/src/compiler/phases/2-analyze/index.js`. This phase:

1. **Validates component structure**: Components must follow Ripple's rules
2. **Tracks variable usage**: Which variables are reactive, which are plain
3. **Analyzes CSS**: Scopes styles to components
4. **Detects errors**: Missing variables, invalid syntax patterns

### Component Validation

Ripple enforces certain patterns:

```javascript
// Error: Components should not have return statements
component App() {
  return <div>Bad</div>  // Error caught in analysis
}

// Error: Cannot access tracked internals directly
component App() {
  let count = track(0)
  console.log(count.__v)  // Error: accessing internal property
}
```

The analyzer walks the AST looking for these patterns:

```javascript
// Simplified from the actual code
function analyzeComponent(node, state) {
  for (const statement of node.body.body) {
    if (statement.type === 'ReturnStatement') {
      error(statement, 'Components should not return values')
    }

    if (statement.type === 'ExpressionStatement') {
      analyzeExpression(statement.expression, state)
    }
  }
}
```

### Tracking Metadata

The analyzer marks functions that use `track()`:

```javascript
function analyzeFunction(node, state) {
  let usesTrack = false

  walk(node.body, {
    CallExpression(callNode) {
      if (callNode.callee.name === 'track') {
        usesTrack = true
      }
    }
  })

  if (usesTrack) {
    node.metadata = { tracked: true }
  }
}
```

This metadata is used in phase 3. Functions marked `tracked: true` get scope injection:

```javascript
// Input
function Counter() {
  let count = track(0)
}

// Output (simplified)
function Counter() {
  let __block = _$_.scope()  // Injected because metadata.tracked = true
  let count = track(0)
}
```

### CSS Scoping Analysis

Ripple scopes CSS to components to prevent style leakage:

```ripple
component Button() {
  <style>
    .btn { color: blue; }
  </style>
  <button class="btn">Click</button>
}
```

The analyzer:
1. Extracts the CSS
2. Generates a unique scope identifier
3. Transforms selectors: `.btn` becomes `.btn[data-ripple-123abc]`
4. Adds the scope attribute to elements

This happens in `packages/ripple/src/compiler/phases/2-analyze/css/`.

## Phase 3: Transformation

This is where `.ripple` becomes `.js`. The transformer walks the AST and emits JavaScript.

Open `packages/ripple/src/compiler/phases/3-transform/client/index.js`. At 3000+ lines, it is the largest file in the compiler. Let us trace through key transformations.

### Transforming `@` Reads

When you write `@count`, the transformer produces `get(count)`:

```javascript
// Simplified from actual code
function transformUnaryExpression(node, state) {
  if (node.operator === '@') {
    return {
      type: 'CallExpression',
      callee: { type: 'Identifier', name: 'get' },
      arguments: [transform(node.argument, state)]
    }
  }
  return node
}
```

More complex patterns:

```javascript
// Input: @count++
// Output: set(count, get(count) + 1)

// Input: @user.name
// Output: get(user).name  (proxy handles the nested access)

// Input: @items[0]
// Output: get(items)[0]
```

### Transforming JSX

JSX becomes DOM operations:

```javascript
// Input
<div class="container">
  <span>{@count}</span>
</div>

// Output (simplified)
const div = document.createElement('div')
div.setAttribute('class', 'container')
const span = document.createElement('span')
effect(() => {
  span.textContent = get(count)
})
div.appendChild(span)
```

The actual output uses Ripple's internal helpers rather than raw DOM APIs, but the concept is the same.

### Transforming Control Flow

Ripple has special handling for `if`, `for`, and `switch`:

```javascript
// Input
if (@loading) {
  <Spinner />
} else {
  <Content data={@data} />
}

// Becomes (conceptually)
if_block(anchor, () => get(loading), [
  () => Spinner(anchor),     // true branch
  () => Content(anchor, { data: () => get(data) })  // false branch
])
```

The `if_block` helper manages mounting/unmounting components as the condition changes.

For loops are more complex:

```javascript
// Input
for (const item of @items) {
  <Item data={item} />
}

// Becomes
for_block(anchor, () => get(items), (anchor, item) => {
  Item(anchor, { data: item })
})
```

Ripple's `for_block` handles:
- Initial rendering
- Adding/removing items
- Reordering (with key functions)
- Minimizing DOM operations

Look at `packages/ripple/src/runtime/internal/client/for.js` (810 lines). The reconciliation algorithm is sophisticated.

### Code Generation

The transformer does not directly produce text. It produces an AST of the output JavaScript. A separate step (using `esrap` or similar) serializes the AST to code:

```javascript
// Simplified pipeline
const inputAst = parse(source)
const analyzedAst = analyze(inputAst)
const outputAst = transform(analyzedAst)
const outputCode = generate(outputAst, { sourceMap: true })
```

Source maps link the output back to the input, so debugging shows your `.ripple` code, not the generated JavaScript.

## Walking the AST

AST manipulation requires walking the tree. Ripple uses patterns you will see in any compiler:

### Visitor Pattern

```javascript
function walk(node, visitors) {
  const visitor = visitors[node.type]
  if (visitor) {
    visitor(node)
  }

  for (const key in node) {
    const child = node[key]
    if (child && typeof child === 'object') {
      if (Array.isArray(child)) {
        child.forEach(c => walk(c, visitors))
      } else if (child.type) {
        walk(child, visitors)
      }
    }
  }
}

// Usage
walk(ast, {
  Identifier(node) {
    console.log('Found identifier:', node.name)
  },
  CallExpression(node) {
    console.log('Found call to:', node.callee.name)
  }
})
```

### Replacement Pattern

```javascript
function transform(node, visitors) {
  const visitor = visitors[node.type]
  if (visitor) {
    const replacement = visitor(node)
    if (replacement) return replacement
  }

  // Transform children
  for (const key in node) {
    const child = node[key]
    if (child && typeof child === 'object') {
      if (Array.isArray(child)) {
        node[key] = child.map(c => transform(c, visitors))
      } else if (child.type) {
        node[key] = transform(child, visitors)
      }
    }
  }

  return node
}
```

### Scope Tracking

Compilers need to track variable scopes:

```javascript
class Scope {
  constructor(parent = null) {
    this.parent = parent
    this.bindings = new Map()
  }

  declare(name, kind) {
    this.bindings.set(name, { kind })
  }

  lookup(name) {
    if (this.bindings.has(name)) {
      return this.bindings.get(name)
    }
    if (this.parent) {
      return this.parent.lookup(name)
    }
    return null
  }
}

// When entering a function:
state.scope = new Scope(state.scope)
// When exiting:
state.scope = state.scope.parent
```

Ripple tracks which variables are reactive (created with `track()`) vs. plain to generate correct code.

## A Potential Improvement

Looking at the compiler, one area that could be improved is error messages. Currently, some errors are terse:

```javascript
throw new Error('Invalid component structure')
```

Better would be:

```javascript
throw new CompilerError({
  message: 'Components cannot have return statements',
  hint: 'Remove the return statement. Ripple components render JSX imperatively.',
  location: node.loc,
  source: state.source
})
```

This is a common contribution opportunity: improving error messages with better explanations and hints.

## TypeScript in the Compiler

Notice that Ripple's compiler is written in JavaScript with JSDoc annotations, not TypeScript. This is a deliberate choice:

1. Faster development iteration (no compile step)
2. Smaller package size (no TypeScript runtime)
3. JSDoc provides type checking via TypeScript's `checkJs` option

Example from the codebase:

```javascript
/**
 * @param {import('estree').Node} node
 * @param {import('./types').State} state
 * @returns {import('estree').Node}
 */
function transformExpression(node, state) {
  // ...
}
```

TypeScript checks this code and provides IntelliSense, but the output is plain JavaScript.

This is a pragmatic approach. For library code that will be bundled into many applications, avoiding TypeScript's runtime overhead makes sense. For application code, the overhead is negligible and `.ts` files are more convenient.

## Building Your Own Transformer

Let us build a simple transformer that converts Python-style `print()` to `console.log()`:

```javascript
import * as acorn from 'acorn'
import * as astring from 'astring'

const source = `
print("Hello")
print("Value:", 42)
`

const ast = acorn.parse(source, { ecmaVersion: 2022 })

function transform(node) {
  if (node.type === 'CallExpression' &&
      node.callee.type === 'Identifier' &&
      node.callee.name === 'print') {
    return {
      ...node,
      callee: {
        type: 'MemberExpression',
        object: { type: 'Identifier', name: 'console' },
        property: { type: 'Identifier', name: 'log' },
        computed: false
      }
    }
  }

  // Recursively transform children
  for (const key in node) {
    const child = node[key]
    if (child && typeof child === 'object') {
      if (Array.isArray(child)) {
        node[key] = child.map(transform)
      } else if (child.type) {
        node[key] = transform(child)
      }
    }
  }

  return node
}

const transformed = transform(ast)
const output = astring.generate(transformed)
console.log(output)
// console.log("Hello");
// console.log("Value:", 42);
```

This is compiler writing. You have parsed code, transformed the AST, and generated new code. Ripple does the same thing, just with more transformations.

## The Vite Plugin

The compiler integrates with Vite through `packages/vite-plugin/`. When Vite sees a `.ripple` file:

1. The plugin intercepts the import
2. Reads and compiles the file
3. Returns JavaScript to Vite
4. Handles CSS extraction via virtual modules

```javascript
// Simplified from packages/vite-plugin/src/index.js
export default function ripplePlugin() {
  return {
    name: 'vite-plugin-ripple',

    transform(code, id) {
      if (!id.endsWith('.ripple')) return

      const result = compile(code, {
        filename: id,
        generate: 'client'
      })

      return {
        code: result.js.code,
        map: result.js.map
      }
    }
  }
}
```

Hot Module Replacement (HMR) is also handled here. When you save a `.ripple` file, Vite tells the browser to update just that component without a full reload.

## Exercises

1. **Parse your own code**: Use Acorn to parse a simple JavaScript file. Print the AST and identify the node types.

2. **Write a renamer**: Create a transformer that renames all occurrences of a variable. Handle scope correctly (do not rename shadowed variables).

3. **Trace through Ripple**: Add `console.log` statements to the Ripple compiler phases. Compile a simple component and see the data flow through each phase.

4. **Improve an error message**: Find a terse error in the analyzer. Improve it with a better message and hint. (This could be a real contribution.)

5. **Build a mini-language**: Create a tiny DSL that compiles to JavaScript. Something like `REPEAT 3 { console.log("hi") }` becoming a for loop.

## The Bigger Picture

```mermaid
graph TB
    subgraph "Development Time"
        A[".ripple source"] --> B["Ripple Compiler"]
        B --> C["JavaScript + CSS"]
        C --> D["Vite bundles"]
    end

    subgraph "Build Time"
        D --> E["Production bundle"]
        E --> F["Deploy to CDN/Server"]
    end

    subgraph "Runtime"
        G["Browser loads bundle"] --> H["Ripple runtime executes"]
        H --> I["Reactive updates"]
        I --> J["DOM changes"]
    end

    F --> G
```

The compiler runs during development and build. The runtime runs in the browser. This separation means:

- Compilation errors are caught before users see them
- Runtime code can be small (no parser/transformer needed)
- Build-time optimizations are possible (dead code elimination, minification)

## What is Next

We have covered the theory. In Part 6, we build real things: a single-page application and a component library. You will see how the patterns we have learned come together in practice.

No more toy examples. We build something you could actually ship.

---

[← Back to Part 4](./04-advanced-typescript.md) | [Continue to Part 6: Building Real Things →](./06-building-real-things.md)
