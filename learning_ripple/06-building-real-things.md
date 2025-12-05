# Part 6: Building Real Things

Theory is done. We build.

This part covers two projects: a single-page application with routing, data fetching, and state management; and a component library you could publish to npm. Both are patterns you will use constantly.

## Project 1: Task Manager SPA

We are building a task management app. Not another todo list. A proper application with:

- Multiple pages (inbox, project views, settings)
- URL-based routing
- Data persistence
- Keyboard shortcuts
- Responsive design

### Project Setup

```bash
mkdir task-manager && cd task-manager
bun create ripple
# Choose: Default template
bun install
```

Your project structure:

```
task-manager/
├── src/
│   ├── App.ripple
│   ├── main.ts
│   ├── components/
│   ├── pages/
│   ├── stores/
│   └── styles/
├── index.html
├── package.json
└── vite.config.ts
```

### The Router

Single-page apps need client-side routing. Let us build a simple one.

Create `src/router.ripple`:

```ripple
type Route = {
  path: string
  component: () => void
  title: string
}

type RouterState = {
  current: string
  params: Record<string, string>
}

let routes: Route[] = []
let state = track<RouterState>({ current: '/', params: {} })

export function registerRoute(route: Route) {
  routes.push(route)
}

export function navigate(path: string) {
  window.history.pushState({}, '', path)
  updateState(path)
}

function updateState(path: string) {
  const { route, params } = matchRoute(path)
  @state = { current: route?.path ?? '/404', params }
  if (route) {
    document.title = route.title
  }
}

function matchRoute(path: string): { route: Route | null; params: Record<string, string> } {
  for (const route of routes) {
    const params = matchPath(route.path, path)
    if (params !== null) {
      return { route, params }
    }
  }
  return { route: null, params: {} }
}

function matchPath(pattern: string, path: string): Record<string, string> | null {
  const patternParts = pattern.split('/')
  const pathParts = path.split('/')

  if (patternParts.length !== pathParts.length) return null

  const params: Record<string, string> = {}

  for (let i = 0; i < patternParts.length; i++) {
    if (patternParts[i].startsWith(':')) {
      params[patternParts[i].slice(1)] = pathParts[i]
    } else if (patternParts[i] !== pathParts[i]) {
      return null
    }
  }

  return params
}

export function getCurrentRoute() {
  return @state.current
}

export function getParams() {
  return @state.params
}

component Router() {
  // Handle browser back/forward
  window.addEventListener('popstate', () => {
    updateState(window.location.pathname)
  })

  // Initial route
  updateState(window.location.pathname)

  // Render current route
  const route = routes.find(r => r.path === @state.current)
  if (route) {
    {route.component()}
  } else {
    <div>404: Not Found</div>
  }
}

export default Router
```

The router is reactive. When `state` changes, the `Router` component re-renders with the new route.

### Type-Safe Route Parameters

Let us make route params type-safe. This is where TypeScript shines:

```typescript
// src/routes.ts
export const ROUTES = {
  home: '/',
  inbox: '/inbox',
  project: '/project/:projectId',
  task: '/project/:projectId/task/:taskId',
  settings: '/settings'
} as const

type ExtractParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof ExtractParams<`/${Rest}`>]: string }
    : Path extends `${string}:${infer Param}`
      ? { [K in Param]: string }
      : {}

// Usage:
type ProjectParams = ExtractParams<typeof ROUTES.project>
// { projectId: string }

type TaskParams = ExtractParams<typeof ROUTES.task>
// { projectId: string; taskId: string }
```

Now you get autocomplete for route params and errors if you access non-existent params.

### The Data Layer

Create `src/stores/tasks.ripple`:

```ripple
export type Task = {
  id: string
  title: string
  completed: boolean
  projectId: string | null
  dueDate: Date | null
  priority: 'low' | 'medium' | 'high'
  createdAt: Date
}

export type Project = {
  id: string
  name: string
  color: string
}

type Store = {
  tasks: Task[]
  projects: Project[]
  loading: boolean
  error: string | null
}

let store = track<Store>({
  tasks: [],
  projects: [],
  loading: false,
  error: null
})

// Persistence
const STORAGE_KEY = 'task-manager-data'

function saveToStorage() {
  const data = {
    tasks: @store.tasks,
    projects: @store.projects
  }
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data))
}

function loadFromStorage() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    if (raw) {
      const data = JSON.parse(raw)
      @store.tasks = data.tasks.map((t: Task) => ({
        ...t,
        dueDate: t.dueDate ? new Date(t.dueDate) : null,
        createdAt: new Date(t.createdAt)
      }))
      @store.projects = data.projects
    }
  } catch (e) {
    console.error('Failed to load data:', e)
  }
}

// Actions
export function addTask(task: Omit<Task, 'id' | 'createdAt'>) {
  const newTask: Task = {
    ...task,
    id: crypto.randomUUID(),
    createdAt: new Date()
  }
  @store.tasks = [...@store.tasks, newTask]
  saveToStorage()
}

export function updateTask(id: string, updates: Partial<Task>) {
  @store.tasks = @store.tasks.map(t =>
    t.id === id ? { ...t, ...updates } : t
  )
  saveToStorage()
}

export function deleteTask(id: string) {
  @store.tasks = @store.tasks.filter(t => t.id !== id)
  saveToStorage()
}

export function toggleTask(id: string) {
  const task = @store.tasks.find(t => t.id === id)
  if (task) {
    updateTask(id, { completed: !task.completed })
  }
}

export function addProject(name: string, color: string) {
  const project: Project = {
    id: crypto.randomUUID(),
    name,
    color
  }
  @store.projects = [...@store.projects, project]
  saveToStorage()
}

// Selectors (derived data)
export let tasksByProject = track(() => {
  const map = new Map<string | null, Task[]>()
  for (const task of @store.tasks) {
    const key = task.projectId
    if (!map.has(key)) map.set(key, [])
    map.get(key)!.push(task)
  }
  return map
})

export let incompleteTasks = track(() =>
  @store.tasks.filter(t => !t.completed)
)

export let tasksDueToday = track(() => {
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  const tomorrow = new Date(today)
  tomorrow.setDate(tomorrow.getDate() + 1)

  return @store.tasks.filter(t =>
    t.dueDate && t.dueDate >= today && t.dueDate < tomorrow
  )
})

// Initialize
loadFromStorage()

export { store }
```

Notice the pattern:
- Raw state is in `store`
- Actions modify state and persist
- Selectors derive computed values

This is similar to Redux or Zustand patterns, but with Ripple's built-in reactivity.

### Components

Create `src/components/TaskItem.ripple`:

```ripple
import { Task, toggleTask, deleteTask, updateTask } from '../stores/tasks.ripple'

type Props = {
  task: Task
}

component TaskItem(props: Props) {
  let editing = track(false)
  let editValue = track(props.task.title)

  function handleToggle() {
    toggleTask(props.task.id)
  }

  function handleDelete() {
    deleteTask(props.task.id)
  }

  function startEdit() {
    @editValue = props.task.title
    @editing = true
  }

  function saveEdit() {
    if (@editValue.trim()) {
      updateTask(props.task.id, { title: @editValue.trim() })
    }
    @editing = false
  }

  function handleKeyDown(e: KeyboardEvent) {
    if (e.key === 'Enter') saveEdit()
    if (e.key === 'Escape') {
      @editing = false
    }
  }

  const priorityColors = {
    low: '#6b7280',
    medium: '#f59e0b',
    high: '#ef4444'
  }

  <div class="task-item" data-completed={props.task.completed}>
    <input
      type="checkbox"
      checked={props.task.completed}
      onChange={handleToggle}
    />

    if (@editing) {
      <input
        type="text"
        class="edit-input"
        value={@editValue}
        onInput={(e) => @editValue = e.target.value}
        onBlur={saveEdit}
        onKeyDown={handleKeyDown}
        autofocus
      />
    } else {
      <span
        class="task-title"
        onDblClick={startEdit}
        style={`border-left: 3px solid ${priorityColors[props.task.priority]}`}
      >
        {props.task.title}
      </span>
    }

    <div class="task-actions">
      <button onClick={handleDelete} title="Delete">×</button>
    </div>
  </div>

  <style>
    .task-item {
      display: flex;
      align-items: center;
      padding: 8px 12px;
      gap: 12px;
      border-bottom: 1px solid #e5e7eb;
      transition: background 0.15s;
    }

    .task-item:hover {
      background: #f9fafb;
    }

    .task-item[data-completed="true"] .task-title {
      text-decoration: line-through;
      color: #9ca3af;
    }

    .task-title {
      flex: 1;
      padding-left: 8px;
      cursor: pointer;
    }

    .edit-input {
      flex: 1;
      padding: 4px 8px;
      border: 1px solid #3b82f6;
      border-radius: 4px;
      outline: none;
    }

    .task-actions {
      opacity: 0;
      transition: opacity 0.15s;
    }

    .task-item:hover .task-actions {
      opacity: 1;
    }

    .task-actions button {
      background: none;
      border: none;
      cursor: pointer;
      color: #9ca3af;
      font-size: 18px;
      padding: 4px 8px;
    }

    .task-actions button:hover {
      color: #ef4444;
    }
  </style>
}

export default TaskItem
```

### Pages

Create `src/pages/Inbox.ripple`:

```ripple
import { store, addTask, incompleteTasks } from '../stores/tasks.ripple'
import TaskItem from '../components/TaskItem.ripple'

component Inbox() {
  let newTaskTitle = track('')

  function handleSubmit(e: Event) {
    e.preventDefault()
    if (@newTaskTitle.trim()) {
      addTask({
        title: @newTaskTitle.trim(),
        completed: false,
        projectId: null,
        dueDate: null,
        priority: 'medium'
      })
      @newTaskTitle = ''
    }
  }

  <div class="page">
    <header>
      <h1>Inbox</h1>
      <span class="count">{@incompleteTasks.length} tasks</span>
    </header>

    <form onSubmit={handleSubmit} class="add-task-form">
      <input
        type="text"
        placeholder="Add a task..."
        value={@newTaskTitle}
        onInput={(e) => @newTaskTitle = e.target.value}
      />
      <button type="submit">Add</button>
    </form>

    <div class="task-list">
      for (const task of @incompleteTasks) {
        <TaskItem task={task} key={task.id} />
      }
    </div>

    if (@incompleteTasks.length === 0) {
      <div class="empty-state">
        <p>No tasks yet. Add one above!</p>
      </div>
    }
  </div>

  <style>
    .page {
      max-width: 600px;
      margin: 0 auto;
      padding: 24px;
    }

    header {
      display: flex;
      align-items: baseline;
      gap: 12px;
      margin-bottom: 24px;
    }

    h1 {
      font-size: 24px;
      font-weight: 600;
      margin: 0;
    }

    .count {
      color: #6b7280;
      font-size: 14px;
    }

    .add-task-form {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
    }

    .add-task-form input {
      flex: 1;
      padding: 8px 12px;
      border: 1px solid #d1d5db;
      border-radius: 6px;
      font-size: 14px;
    }

    .add-task-form input:focus {
      outline: none;
      border-color: #3b82f6;
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
    }

    .add-task-form button {
      padding: 8px 16px;
      background: #3b82f6;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 500;
    }

    .add-task-form button:hover {
      background: #2563eb;
    }

    .task-list {
      border: 1px solid #e5e7eb;
      border-radius: 8px;
      overflow: hidden;
    }

    .empty-state {
      text-align: center;
      padding: 48px;
      color: #6b7280;
    }
  </style>
}

export default Inbox
```

### Keyboard Shortcuts

Good apps have keyboard shortcuts. Create `src/hooks/useKeyboard.ripple`:

```ripple
type Shortcut = {
  key: string
  ctrl?: boolean
  shift?: boolean
  alt?: boolean
  handler: () => void
}

let shortcuts: Shortcut[] = []

function handleKeyDown(e: KeyboardEvent) {
  for (const shortcut of shortcuts) {
    if (
      e.key.toLowerCase() === shortcut.key.toLowerCase() &&
      !!e.ctrlKey === !!shortcut.ctrl &&
      !!e.shiftKey === !!shortcut.shift &&
      !!e.altKey === !!shortcut.alt
    ) {
      e.preventDefault()
      shortcut.handler()
      return
    }
  }
}

export function registerShortcut(shortcut: Shortcut) {
  shortcuts.push(shortcut)
  return () => {
    shortcuts = shortcuts.filter(s => s !== shortcut)
  }
}

// Initialize once
document.addEventListener('keydown', handleKeyDown)
```

Use it in your app:

```ripple
import { registerShortcut } from './hooks/useKeyboard.ripple'
import { navigate } from './router.ripple'

component App() {
  // Global shortcuts
  registerShortcut({ key: 'i', handler: () => navigate('/inbox') })
  registerShortcut({ key: 'p', handler: () => navigate('/projects') })
  registerShortcut({ key: ',', handler: () => navigate('/settings') })
  registerShortcut({ key: 'n', ctrl: true, handler: () => {
    // Focus the new task input
    document.querySelector<HTMLInputElement>('.add-task-form input')?.focus()
  }})

  // ... rest of the component
}
```

### Bringing It Together

Your `src/App.ripple`:

```ripple
import Router, { registerRoute } from './router.ripple'
import Inbox from './pages/Inbox.ripple'
import Settings from './pages/Settings.ripple'
import Sidebar from './components/Sidebar.ripple'

// Register routes
registerRoute({ path: '/', component: () => <Inbox />, title: 'Inbox' })
registerRoute({ path: '/inbox', component: () => <Inbox />, title: 'Inbox' })
registerRoute({ path: '/settings', component: () => <Settings />, title: 'Settings' })

component App() {
  <div class="app-layout">
    <Sidebar />
    <main>
      <Router />
    </main>
  </div>

  <style>
    .app-layout {
      display: flex;
      min-height: 100vh;
    }

    main {
      flex: 1;
      background: #ffffff;
    }
  </style>
}

export default App
```

## Project 2: Component Library

Now let us build something reusable: a component library. Think Radix or shadcn/ui, but for Ripple.

### Library Structure

```bash
mkdir ripple-ui && cd ripple-ui
bun init
```

Structure:

```
ripple-ui/
├── src/
│   ├── index.ts           # Public exports
│   ├── Button/
│   │   ├── Button.ripple
│   │   ├── Button.test.ts
│   │   └── index.ts
│   ├── Input/
│   ├── Dialog/
│   ├── Dropdown/
│   └── utils/
├── package.json
└── tsconfig.json
```

### The Button Component

Create `src/Button/Button.ripple`:

```ripple
export type ButtonVariant = 'primary' | 'secondary' | 'ghost' | 'danger'
export type ButtonSize = 'sm' | 'md' | 'lg'

export type ButtonProps = {
  variant?: ButtonVariant
  size?: ButtonSize
  disabled?: boolean
  loading?: boolean
  fullWidth?: boolean
  type?: 'button' | 'submit' | 'reset'
  onClick?: (e: MouseEvent) => void
  children?: any
}

component Button(props: ButtonProps) {
  const variant = props.variant ?? 'primary'
  const size = props.size ?? 'md'
  const type = props.type ?? 'button'

  function handleClick(e: MouseEvent) {
    if (props.disabled || props.loading) return
    props.onClick?.(e)
  }

  <button
    type={type}
    class={`btn btn-${variant} btn-${size}`}
    class:disabled={props.disabled || props.loading}
    class:full-width={props.fullWidth}
    onClick={handleClick}
    disabled={props.disabled || props.loading}
    aria-disabled={props.disabled || props.loading}
  >
    if (props.loading) {
      <span class="spinner" aria-hidden="true" />
    }
    <span class="content" class:loading={props.loading}>
      {props.children}
    </span>
  </button>

  <style>
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border: none;
      border-radius: 6px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.15s ease;
      position: relative;
    }

    .btn:focus-visible {
      outline: 2px solid #3b82f6;
      outline-offset: 2px;
    }

    /* Sizes */
    .btn-sm {
      padding: 6px 12px;
      font-size: 13px;
    }

    .btn-md {
      padding: 8px 16px;
      font-size: 14px;
    }

    .btn-lg {
      padding: 12px 24px;
      font-size: 16px;
    }

    /* Variants */
    .btn-primary {
      background: #3b82f6;
      color: white;
    }

    .btn-primary:hover:not(.disabled) {
      background: #2563eb;
    }

    .btn-secondary {
      background: #f3f4f6;
      color: #374151;
    }

    .btn-secondary:hover:not(.disabled) {
      background: #e5e7eb;
    }

    .btn-ghost {
      background: transparent;
      color: #374151;
    }

    .btn-ghost:hover:not(.disabled) {
      background: #f3f4f6;
    }

    .btn-danger {
      background: #ef4444;
      color: white;
    }

    .btn-danger:hover:not(.disabled) {
      background: #dc2626;
    }

    /* States */
    .btn.disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .btn.full-width {
      width: 100%;
    }

    /* Loading */
    .spinner {
      width: 14px;
      height: 14px;
      border: 2px solid currentColor;
      border-right-color: transparent;
      border-radius: 50%;
      animation: spin 0.6s linear infinite;
    }

    .content.loading {
      opacity: 0.7;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }
  </style>
}

export default Button
```

### The Dialog Component

Create `src/Dialog/Dialog.ripple`:

```ripple
export type DialogProps = {
  open: boolean
  onClose: () => void
  title?: string
  children?: any
}

component Dialog(props: DialogProps) {
  let dialogRef: HTMLDialogElement | null = null

  // Sync open state with dialog element
  effect(() => {
    if (!dialogRef) return
    if (props.open && !dialogRef.open) {
      dialogRef.showModal()
    } else if (!props.open && dialogRef.open) {
      dialogRef.close()
    }
  })

  function handleBackdropClick(e: MouseEvent) {
    if (e.target === dialogRef) {
      props.onClose()
    }
  }

  function handleKeyDown(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      props.onClose()
    }
  }

  <dialog
    ref={(el) => dialogRef = el}
    onClick={handleBackdropClick}
    onKeyDown={handleKeyDown}
    class="dialog"
  >
    <div class="dialog-content">
      if (props.title) {
        <header class="dialog-header">
          <h2>{props.title}</h2>
          <button class="close-btn" onClick={props.onClose} aria-label="Close">
            ×
          </button>
        </header>
      }
      <div class="dialog-body">
        {props.children}
      </div>
    </div>
  </dialog>

  <style>
    .dialog {
      border: none;
      border-radius: 12px;
      padding: 0;
      max-width: 500px;
      width: 90vw;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
    }

    .dialog::backdrop {
      background: rgba(0, 0, 0, 0.5);
      backdrop-filter: blur(4px);
    }

    .dialog-content {
      padding: 24px;
    }

    .dialog-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 16px;
    }

    .dialog-header h2 {
      margin: 0;
      font-size: 18px;
      font-weight: 600;
    }

    .close-btn {
      background: none;
      border: none;
      font-size: 24px;
      cursor: pointer;
      color: #6b7280;
      padding: 4px;
      line-height: 1;
    }

    .close-btn:hover {
      color: #374151;
    }

    .dialog-body {
      color: #374151;
    }

    /* Animation */
    .dialog[open] {
      animation: dialog-in 0.2s ease-out;
    }

    @keyframes dialog-in {
      from {
        opacity: 0;
        transform: scale(0.95);
      }
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
  </style>
}

export default Dialog
```

### Composable Patterns

Good component libraries are composable. Create a `Dropdown` that works with any trigger:

```ripple
import { createContext, getContext } from 'ripple'

type DropdownContext = {
  open: Tracked<boolean>
  toggle: () => void
  close: () => void
}

const DropdownCtx = new Context<DropdownContext | null>(null)

component Dropdown(props: { children?: any }) {
  let open = track(false)

  const ctx: DropdownContext = {
    open,
    toggle: () => @open = !@open,
    close: () => @open = false
  }

  DropdownCtx.set(ctx)

  // Close on click outside
  function handleClickOutside(e: MouseEvent) {
    if (@open && !containerRef?.contains(e.target as Node)) {
      @open = false
    }
  }

  document.addEventListener('click', handleClickOutside)

  let containerRef: HTMLElement | null = null

  <div class="dropdown" ref={(el) => containerRef = el}>
    {props.children}
  </div>

  return () => {
    document.removeEventListener('click', handleClickOutside)
  }
}

component DropdownTrigger(props: { children?: any }) {
  const ctx = DropdownCtx.get()!

  <button class="dropdown-trigger" onClick={() => ctx.toggle()}>
    {props.children}
  </button>
}

component DropdownContent(props: { children?: any }) {
  const ctx = DropdownCtx.get()!

  if (@ctx.open) {
    <div class="dropdown-content">
      {props.children}
    </div>
  }

  <style>
    .dropdown-content {
      position: absolute;
      top: 100%;
      left: 0;
      margin-top: 4px;
      background: white;
      border-radius: 8px;
      box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
      min-width: 160px;
      z-index: 50;
      animation: dropdown-in 0.15s ease-out;
    }

    @keyframes dropdown-in {
      from {
        opacity: 0;
        transform: translateY(-8px);
      }
    }
  </style>
}

component DropdownItem(props: { onClick?: () => void; children?: any }) {
  const ctx = DropdownCtx.get()!

  function handleClick() {
    props.onClick?.()
    ctx.close()
  }

  <button class="dropdown-item" onClick={handleClick}>
    {props.children}
  </button>

  <style>
    .dropdown-item {
      display: block;
      width: 100%;
      padding: 8px 12px;
      text-align: left;
      background: none;
      border: none;
      cursor: pointer;
      font-size: 14px;
    }

    .dropdown-item:hover {
      background: #f3f4f6;
    }
  </style>
}

export { Dropdown, DropdownTrigger, DropdownContent, DropdownItem }
```

Usage:

```ripple
<Dropdown>
  <DropdownTrigger>
    Options ▼
  </DropdownTrigger>
  <DropdownContent>
    <DropdownItem onClick={() => console.log('Edit')}>Edit</DropdownItem>
    <DropdownItem onClick={() => console.log('Delete')}>Delete</DropdownItem>
  </DropdownContent>
</Dropdown>
```

### Publishing Your Library

Update `package.json`:

```json
{
  "name": "@yourname/ripple-ui",
  "version": "0.1.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "types": "./dist/index.d.ts"
    },
    "./Button": {
      "import": "./dist/Button/index.js",
      "types": "./dist/Button/index.d.ts"
    }
  },
  "files": ["dist"],
  "scripts": {
    "build": "ripple-build",
    "prepublishOnly": "bun run build"
  },
  "peerDependencies": {
    "ripple": "^0.2.0"
  }
}
```

The `peerDependencies` field says "whoever uses this library needs to have Ripple installed." This prevents duplicate Ripple runtimes.

## Design Patterns Recap

Both projects use patterns worth remembering:

| Pattern | Description | Example |
|---------|-------------|---------|
| **Store** | Centralized state with actions | `stores/tasks.ripple` |
| **Selector** | Derived data from store | `incompleteTasks`, `tasksByProject` |
| **Context** | Pass data through component tree | `DropdownCtx` |
| **Compound Component** | Related components that work together | `Dropdown` + `DropdownTrigger` + `DropdownContent` |
| **Controlled Input** | Component state synced with input | Task title editing |
| **Event Delegation** | Handle events at parent level | Global keyboard shortcuts |

## Exercises

1. **Add project pages**: Create a `/project/:projectId` route that shows tasks for a specific project.

2. **Build a Toast component**: Create a notification system with `toast.success()`, `toast.error()`, etc.

3. **Add drag and drop**: Let users reorder tasks by dragging. Use the native drag and drop API.

4. **Create an Input component**: Build a text input with label, error state, and helper text for your component library.

5. **Add dark mode**: Implement a theme system using CSS custom properties and a context provider.

## What is Next

The browser is not the only place your code can run. In Part 7, we take Ripple beyond the browser: desktop apps with Tauri, browser extensions, and CLI tools with Bun. Same reactive patterns, new deployment targets.

---

[← Back to Part 5](./05-the-compiler.md) | [Continue to Part 7: Beyond the Browser →](./07-beyond-browser.md)
