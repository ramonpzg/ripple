# Part 10: Contributing to Ripple

You have spent nine parts learning TypeScript, understanding reactive systems, building applications, and testing code. Now it is time to give back.

Contributing to open source is not charity. It is a trade. You get better at your craft, build a public portfolio, learn from code reviews, and shape tools you use daily. The project gets improvements, bug fixes, and fresh perspectives.

This part covers how to contribute effectively to Ripple.

## Understanding the Codebase

You already know the high-level structure from Part 5. Let us get more specific.

### Repository Map

```
ripple/
├── packages/
│   ├── ripple/                    # Core framework
│   │   ├── src/
│   │   │   ├── compiler/          # Three-phase compiler
│   │   │   │   ├── phases/
│   │   │   │   │   ├── 1-parse/   # Acorn extensions
│   │   │   │   │   ├── 2-analyze/ # Validation, CSS
│   │   │   │   │   └── 3-transform/ # Code generation
│   │   │   │   └── index.js
│   │   │   ├── runtime/           # Browser runtime
│   │   │   │   ├── internal/
│   │   │   │   │   └── client/    # Core reactive system
│   │   │   │   ├── proxy.js       # Tracked collections
│   │   │   │   └── index-client.js
│   │   │   └── index.js
│   │   ├── types/                 # TypeScript definitions
│   │   └── tests/
│   │
│   ├── vite-plugin/               # Vite integration
│   ├── cli/                       # create-ripple CLI
│   ├── eslint-plugin/             # Linting rules
│   ├── prettier-plugin/           # Formatting
│   ├── language-server/           # LSP implementation
│   ├── vscode-plugin/             # VSCode extension
│   ├── zed-plugin/                # Zed extension (you use this!)
│   ├── typescript-plugin/         # TS integration
│   └── compat-react/              # React compatibility
│
├── pnpm-workspace.yaml
├── vitest.config.js
└── package.json
```

### Key Files to Know

| File | Purpose | Complexity |
|------|---------|------------|
| `runtime/internal/client/runtime.js` | Core reactivity (track, effect, get, set) | High |
| `runtime/internal/client/blocks.js` | Block lifecycle management | Medium |
| `runtime/internal/client/for.js` | List reconciliation | High |
| `runtime/proxy.js` | Tracked arrays/objects | Medium |
| `compiler/phases/1-parse/index.js` | AST parsing | Medium |
| `compiler/phases/2-analyze/index.js` | Validation | Medium |
| `compiler/phases/3-transform/client/index.js` | Code generation | High (3000+ lines) |
| `types/index.d.ts` | Public type definitions | Medium |

The "High" complexity files are where significant changes require deep understanding. Start with "Medium" complexity areas.

## Setting Up for Development

Clone and install:

```bash
git clone https://github.com/AidanHibbard/ripple.git
cd ripple
pnpm install
```

Ripple uses pnpm workspaces. All packages are linked locally, so changes propagate immediately.

### Running Tests

```bash
pnpm test                    # Run all tests
pnpm test --filter ripple    # Run only core package tests
pnpm test -- --watch         # Watch mode
```

### Building

```bash
pnpm build                   # Build all packages
pnpm build --filter ripple   # Build specific package
```

### Local Development

Link your local Ripple to a test project:

```bash
cd packages/ripple
pnpm link --global

# In your test project
pnpm link --global ripple
```

Now your test project uses your local Ripple. Changes you make are reflected immediately (after build).

## Finding Issues to Work On

### Good First Issues

Look for issues labeled `good first issue` or `help wanted`. These are curated for newcomers.

Common categories:

1. **Documentation**: Typos, unclear explanations, missing examples
2. **Error messages**: Making errors more helpful
3. **TypeScript types**: Improving inference, fixing edge cases
4. **ESLint rules**: Adding or improving lint rules
5. **Tests**: Increasing coverage, testing edge cases

### Impactful Areas

Based on the codebase analysis, here are high-impact areas:

**SSR Implementation**
The server transform phase exists but is incomplete. This is a significant feature that would benefit many users.

```javascript
// packages/ripple/src/compiler/phases/3-transform/server/
// Infrastructure exists, implementation needed
```

**Error Messages**
Many errors are terse. Improving them helps everyone:

```javascript
// Before
throw new Error('Invalid syntax')

// After
throw new RippleError({
  code: 'E001',
  message: 'Invalid component syntax',
  hint: 'Components should not have return statements. JSX is rendered imperatively.',
  location: node.loc,
  source: state.source
})
```

**Editor Plugins**
The Zed plugin exists. Improvements to syntax highlighting, completions, or diagnostics would be valuable.

**Bindings**
Form bindings (two-way binding for inputs) have TODOs in the code:

```javascript
// packages/ripple/src/runtime/internal/client/bindings.js
// TODO: Complete binding implementations
```

## Making Your First Contribution

### Step 1: Pick Something Small

For your first PR, pick something you can complete in a few hours. A documentation fix, a test addition, or a small bug fix.

### Step 2: Create a Branch

```bash
git checkout -b fix/improve-error-message
```

Use prefixes: `fix/`, `feat/`, `docs/`, `test/`, `refactor/`.

### Step 3: Make Your Changes

Write code, add tests, update documentation if needed.

### Step 4: Test Thoroughly

```bash
pnpm test
pnpm lint
pnpm typecheck
```

All checks must pass.

### Step 5: Commit with a Good Message

```bash
git commit -m "fix: improve error message for invalid component return

- Add specific error code E042
- Include hint about imperative JSX rendering
- Add source location context

Closes #123"
```

Use conventional commits:
- `fix:` for bug fixes
- `feat:` for new features
- `docs:` for documentation
- `test:` for tests
- `refactor:` for code changes that do not add features or fix bugs

### Step 6: Push and Open a PR

```bash
git push -u origin fix/improve-error-message
```

Open a pull request with:
- Clear title
- Description of what and why
- Screenshots if UI-related
- Link to related issue

### Step 7: Respond to Feedback

Maintainers will review. Respond to comments, make requested changes, and push updates. This is where you learn the most.

## Writing Good PRs

### What Maintainers Look For

1. **Tests**: Does your change have tests? Do existing tests still pass?
2. **Types**: Are TypeScript types correct and complete?
3. **Backwards compatibility**: Does this break existing code?
4. **Performance**: Is this efficient? Any regressions?
5. **Documentation**: Is the change documented?

### PR Template

```markdown
## Summary
Brief description of the change.

## Motivation
Why is this change needed?

## Changes
- Bullet list of specific changes
- Implementation details

## Testing
- How did you test this?
- What tests did you add?

## Screenshots
If applicable.

## Checklist
- [ ] Tests pass
- [ ] Types are correct
- [ ] Documentation updated
- [ ] Follows code style
```

### Code Style

Ripple uses:
- Prettier for formatting
- ESLint for linting
- JSDoc for documentation in JS files

Run before committing:

```bash
pnpm format
pnpm lint --fix
```

## Example Contributions

### Example 1: Adding an ESLint Rule

Let us add a rule that warns when `track()` is called outside a component or hook.

`packages/eslint-plugin/src/rules/no-global-track.js`:

```javascript
/**
 * @type {import('eslint').Rule.RuleModule}
 */
module.exports = {
  meta: {
    type: 'problem',
    docs: {
      description: 'Disallow track() calls at module scope',
      recommended: true
    },
    messages: {
      noGlobalTrack: 'track() should only be called inside components or hooks. Module-scope tracked values will not be properly cleaned up.'
    },
    schema: []
  },

  create(context) {
    let depth = 0  // Track function nesting

    return {
      FunctionDeclaration() {
        depth++
      },
      'FunctionDeclaration:exit'() {
        depth--
      },
      FunctionExpression() {
        depth++
      },
      'FunctionExpression:exit'() {
        depth--
      },
      ArrowFunctionExpression() {
        depth++
      },
      'ArrowFunctionExpression:exit'() {
        depth--
      },

      CallExpression(node) {
        if (
          depth === 0 &&
          node.callee.type === 'Identifier' &&
          node.callee.name === 'track'
        ) {
          context.report({
            node,
            messageId: 'noGlobalTrack'
          })
        }
      }
    }
  }
}
```

Test file `packages/eslint-plugin/tests/rules/no-global-track.test.js`:

```javascript
const rule = require('../../src/rules/no-global-track')
const { RuleTester } = require('eslint')

const ruleTester = new RuleTester({
  parserOptions: { ecmaVersion: 2022, sourceType: 'module' }
})

ruleTester.run('no-global-track', rule, {
  valid: [
    'function Component() { let count = track(0) }',
    'const useCounter = () => { let count = track(0) }',
    'export function hook() { return track(0) }'
  ],
  invalid: [
    {
      code: 'let globalCount = track(0)',
      errors: [{ messageId: 'noGlobalTrack' }]
    },
    {
      code: 'export const state = track({ value: 1 })',
      errors: [{ messageId: 'noGlobalTrack' }]
    }
  ]
})
```

### Example 2: Improving Type Inference

Add better type inference for event handlers:

`packages/ripple/types/index.d.ts`:

```typescript
// Before: loose typing
type EventHandler = (event: Event) => void

// After: precise typing
type EventHandlerMap = {
  [K in keyof HTMLElementEventMap as `on${Capitalize<K>}`]: (
    event: HTMLElementEventMap[K]
  ) => void
}

// Example inference:
// onClick: (event: MouseEvent) => void
// onKeyDown: (event: KeyboardEvent) => void
// onInput: (event: InputEvent) => void
```

### Example 3: Adding a Test for an Edge Case

Found a bug in for loop reconciliation with duplicate keys? Write a test:

```javascript
// packages/ripple/tests/client/for-loop.test.js
import { describe, it, expect } from 'vitest'
import { render, waitForUpdates } from './test-utils'

describe('for loop with duplicate keys', () => {
  it('handles duplicate keys gracefully', async () => {
    // This was failing before the fix
    const items = [
      { id: 1, name: 'First' },
      { id: 1, name: 'Duplicate ID' },  // Same id as first
      { id: 2, name: 'Second' }
    ]

    const { container } = render(ListComponent, { items })
    await waitForUpdates()

    const listItems = container.querySelectorAll('li')
    expect(listItems.length).toBe(3)

    // Verify content is correct despite duplicate keys
    expect(listItems[0].textContent).toBe('First')
    expect(listItems[1].textContent).toBe('Duplicate ID')
    expect(listItems[2].textContent).toBe('Second')
  })

  it('warns about duplicate keys in development', async () => {
    const consoleSpy = vi.spyOn(console, 'warn')

    const items = [
      { id: 1, name: 'First' },
      { id: 1, name: 'Duplicate' }
    ]

    render(ListComponent, { items })
    await waitForUpdates()

    expect(consoleSpy).toHaveBeenCalledWith(
      expect.stringContaining('duplicate key')
    )
  })
})
```

## The Contribution Lifecycle

```mermaid
graph TD
    A[Find Issue] --> B[Comment Intent]
    B --> C[Fork & Branch]
    C --> D[Implement]
    D --> E[Test]
    E --> F[Open PR]
    F --> G{Review}
    G -->|Changes Requested| D
    G -->|Approved| H[Merge]
    H --> I[Release]
    I --> J[Your Code in Production]
```

## Beyond Code

Contributions are not just code:

- **Bug reports**: Detailed reports with reproduction steps
- **Documentation**: Tutorials, guides, API docs
- **Community help**: Answering questions, triaging issues
- **Design**: UI/UX for documentation, error messages
- **Testing**: Finding edge cases, testing on different platforms

Your research engineering background could be valuable for:
- Performance benchmarking
- Visualization of reactive graphs
- Documentation with clear diagrams
- Testing strategies

## Building Your Contribution Portfolio

Track your contributions:

1. **GitHub profile**: Pin your contributed repositories
2. **Blog posts**: Write about what you learned
3. **Conference talks**: Present on Ripple or reactive systems
4. **Your own projects**: Build with Ripple and share

Each contribution builds credibility and skills.

## What You Have Learned

Over these ten parts, you have gone from TypeScript novice to someone who understands:

- TypeScript's type system deeply
- How reactive systems work internally
- Compiler construction basics
- Building real applications
- Testing reactive code
- Open source contribution

You are ready to:
- Build production Ripple applications
- Contribute to Ripple's codebase
- Understand any reactive framework's internals
- Write sophisticated TypeScript types

## Next Steps

1. **Build something**: Take one of the projects from this series and ship it
2. **Contribute**: Pick an issue and submit your first PR
3. **Teach**: Write about what you learned
4. **Experiment**: Try ideas that are not in the docs

The best way to learn is to keep building. You have the foundation. Now go create.

---

## Resources

**Ripple**
- [Ripple GitHub](https://github.com/AidanHibbard/ripple)
- [Ripple Documentation](https://ripple-ts.dev)

**TypeScript**
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [Type Challenges](https://github.com/type-challenges/type-challenges)

**Reactive Programming**
- [The Introduction to Reactive Programming You've Been Missing](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)
- [Signals vs Observables](https://www.builder.io/blog/signals-vs-observables)

**Compilers**
- [Crafting Interpreters](https://craftinginterpreters.com/)
- [The Super Tiny Compiler](https://github.com/jamiebuilds/the-super-tiny-compiler)

**Contributing to Open Source**
- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [First Timers Only](https://www.firsttimersonly.com/)

---

[← Back to Part 9](./09-testing.md) | [Return to Part 1](./01-first-contact.md)

---

*This tutorial series was written to be read in sequence, but each part stands alone for reference. Keep building, keep learning, and welcome to the Ripple community.*
