# Part 7: Beyond the Browser

The browser is one runtime among many. Your Ripple code can run on the desktop, in browser extensions, and as CLI tools. The reactive patterns stay the same; the deployment target changes.

This is not hypothetical. Plenty of production apps are built this way. Figma's desktop app is Electron (similar concept to Tauri). Arc browser extensions use web tech. Bun itself is often used for CLI tools.

## Desktop Apps with Tauri

Tauri wraps your web app in a native window. Unlike Electron, it uses the system's built-in webview (WebKitGTK on Linux, WebView2 on Windows, WebKit on macOS), resulting in smaller binaries and lower memory usage.

Your Nvidia GPU and Hyprland setup will work perfectly here.

### Setting Up a Tauri Project

```bash
bun create ripple tauri-app
cd tauri-app
bun add -D @tauri-apps/cli@latest
bun tauri init
```

Tauri will ask a few questions. Point the dev server to `http://localhost:5173` and the build output to `dist`.

Your project structure now includes:

```
tauri-app/
├── src/              # Ripple frontend
├── src-tauri/        # Rust backend
│   ├── src/
│   │   └── main.rs
│   ├── Cargo.toml
│   └── tauri.conf.json
├── package.json
└── vite.config.ts
```

### Running in Development

```bash
bun tauri dev
```

This starts Vite, compiles the Rust backend, and opens your app in a native window. Hot reload works on the frontend; Rust changes require a recompile.

### Talking to the System

Tauri's power comes from Rust commands. Define a command in `src-tauri/src/main.rs`:

```rust
use std::process::Command;

#[tauri::command]
fn list_directory(path: String) -> Result<Vec<String>, String> {
    let output = Command::new("ls")
        .arg("-la")
        .arg(&path)
        .output()
        .map_err(|e| e.to_string())?;

    let stdout = String::from_utf8_lossy(&output.stdout);
    let entries: Vec<String> = stdout.lines().map(String::from).collect();
    Ok(entries)
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![list_directory])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

Call it from Ripple:

```ripple
import { invoke } from '@tauri-apps/api/core'

component DirectoryListing() {
  let path = track('/home')
  let entries = track<string[]>([])
  let error = track<string | null>(null)

  async function loadDirectory() {
    try {
      @entries = await invoke('list_directory', { path: @path })
      @error = null
    } catch (e) {
      @error = String(e)
    }
  }

  // Load on mount and when path changes
  effect(() => {
    loadDirectory()
  })

  <div class="directory-listing">
    <input
      type="text"
      value={@path}
      onInput={(e) => @path = e.target.value}
      onKeyDown={(e) => e.key === 'Enter' && loadDirectory()}
    />

    if (@error) {
      <div class="error">{@error}</div>
    }

    <ul>
      for (const entry of @entries) {
        <li>{entry}</li>
      }
    </ul>
  </div>
}
```

The `invoke` function calls the Rust command and returns a promise. TypeScript types can be generated from Rust using `tauri-specta` if you want full type safety.

### File System Access

Tauri provides APIs for common operations without writing Rust:

```typescript
import { readTextFile, writeTextFile, readDir } from '@tauri-apps/plugin-fs'
import { open, save } from '@tauri-apps/plugin-dialog'

async function openFile() {
  const path = await open({
    filters: [{ name: 'Text', extensions: ['txt', 'md'] }]
  })

  if (path) {
    const content = await readTextFile(path)
    return content
  }
}

async function saveFile(content: string) {
  const path = await save({
    filters: [{ name: 'Text', extensions: ['txt'] }]
  })

  if (path) {
    await writeTextFile(path, content)
  }
}
```

### System Tray

For apps that run in the background:

```rust
// src-tauri/src/main.rs
use tauri::{
    menu::{Menu, MenuItem},
    tray::TrayIconBuilder,
};

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;
            let menu = Menu::with_items(app, &[&quit])?;

            TrayIconBuilder::new()
                .menu(&menu)
                .on_menu_event(|app, event| {
                    if event.id == "quit" {
                        app.exit(0);
                    }
                })
                .build(app)?;

            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### Building for Distribution

```bash
bun tauri build
```

This produces:

- `.deb` and `.AppImage` on Linux
- `.dmg` and `.app` on macOS
- `.exe` and `.msi` on Windows

The binaries are small. A basic app is around 5-10 MB versus 150+ MB for Electron.

### Tauri v2 Features

Tauri v2 adds:

- **Mobile support**: iOS and Android
- **Plugin system**: Reusable Rust/JS plugins
- **Security improvements**: Capability-based permissions
- **Multi-window**: First-class support

Your Ripple app can target desktop and mobile from the same codebase.

## Browser Extensions

Browser extensions use the same web technologies as websites but run in a privileged context with access to browser APIs.

### Extension Structure

```
my-extension/
├── manifest.json
├── popup/
│   ├── popup.html
│   ├── popup.ripple
│   └── main.ts
├── background/
│   └── service-worker.ts
├── content/
│   └── content-script.ts
└── vite.config.ts
```

### The Manifest

`manifest.json` (Manifest V3 for Chrome):

```json
{
  "manifest_version": 3,
  "name": "Ripple Extension",
  "version": "1.0.0",
  "description": "A browser extension built with Ripple",

  "permissions": [
    "storage",
    "activeTab"
  ],

  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },

  "background": {
    "service_worker": "background/service-worker.js",
    "type": "module"
  },

  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content/content-script.js"]
    }
  ]
}
```

### The Popup

`popup/popup.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    body {
      width: 320px;
      padding: 16px;
      font-family: system-ui;
    }
  </style>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="./main.ts"></script>
</body>
</html>
```

`popup/popup.ripple`:

```ripple
component Popup() {
  let notes = track<string[]>([])
  let newNote = track('')

  // Load from extension storage
  async function loadNotes() {
    const result = await chrome.storage.local.get(['notes'])
    @notes = result.notes || []
  }

  async function saveNote() {
    if (!@newNote.trim()) return
    const updated = [...@notes, @newNote.trim()]
    await chrome.storage.local.set({ notes: updated })
    @notes = updated
    @newNote = ''
  }

  async function deleteNote(index: number) {
    const updated = @notes.filter((_, i) => i !== index)
    await chrome.storage.local.set({ notes: updated })
    @notes = updated
  }

  // Load on mount
  loadNotes()

  <div class="popup">
    <h2>Quick Notes</h2>

    <form onSubmit={(e) => { e.preventDefault(); saveNote() }}>
      <input
        type="text"
        placeholder="Add a note..."
        value={@newNote}
        onInput={(e) => @newNote = e.target.value}
      />
      <button type="submit">Add</button>
    </form>

    <ul class="notes">
      for (const [index, note] of @notes.entries()) {
        <li>
          <span>{note}</span>
          <button onClick={() => deleteNote(index)}>×</button>
        </li>
      }
    </ul>

    if (@notes.length === 0) {
      <p class="empty">No notes yet</p>
    }
  </div>

  <style>
    .popup h2 {
      margin: 0 0 16px;
      font-size: 16px;
    }

    form {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
    }

    input {
      flex: 1;
      padding: 8px;
      border: 1px solid #ddd;
      border-radius: 4px;
    }

    button {
      padding: 8px 12px;
      background: #3b82f6;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    .notes {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .notes li {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px solid #eee;
    }

    .notes button {
      background: none;
      color: #999;
      padding: 4px 8px;
    }

    .notes button:hover {
      color: #ef4444;
    }

    .empty {
      color: #999;
      text-align: center;
      padding: 16px;
    }
  </style>
}

export default Popup
```

### Background Service Worker

`background/service-worker.ts`:

```typescript
// Handle extension icon click
chrome.action.onClicked.addListener((tab) => {
  // Do something when the icon is clicked (if no popup)
})

// Handle messages from content scripts
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'GET_PAGE_INFO') {
    sendResponse({
      tabId: sender.tab?.id,
      url: sender.tab?.url
    })
  }
  return true // Keep the message channel open for async response
})

// Handle installation
chrome.runtime.onInstalled.addListener(() => {
  console.log('Extension installed')
})
```

### Content Scripts

Content scripts run in the context of web pages:

`content/content-script.ts`:

```typescript
// This runs on every page that matches the manifest pattern

// Add a floating button to pages
function injectUI() {
  const container = document.createElement('div')
  container.id = 'ripple-extension-root'
  container.style.cssText = `
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 999999;
  `
  document.body.appendChild(container)

  // You could mount a Ripple component here
  // but content scripts have CSP restrictions
  // Simple DOM manipulation is often easier

  const button = document.createElement('button')
  button.textContent = '📝'
  button.style.cssText = `
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: none;
    background: #3b82f6;
    color: white;
    font-size: 20px;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  `

  button.addEventListener('click', () => {
    // Send message to background script
    chrome.runtime.sendMessage({
      type: 'CAPTURE_SELECTION',
      text: window.getSelection()?.toString() || ''
    })
  })

  container.appendChild(button)
}

// Only inject if not already present
if (!document.getElementById('ripple-extension-root')) {
  injectUI()
}
```

### Vite Config for Extensions

`vite.config.ts`:

```typescript
import { defineConfig } from 'vite'
import ripple from '@ripple-ts/vite-plugin'
import { resolve } from 'path'

export default defineConfig({
  plugins: [ripple()],
  build: {
    rollupOptions: {
      input: {
        popup: resolve(__dirname, 'popup/popup.html'),
        background: resolve(__dirname, 'background/service-worker.ts'),
        content: resolve(__dirname, 'content/content-script.ts')
      },
      output: {
        entryFileNames: '[name]/[name].js',
        chunkFileNames: 'chunks/[name].js'
      }
    }
  }
})
```

### Testing Your Extension

1. Build: `bun run build`
2. Open Chrome, go to `chrome://extensions`
3. Enable "Developer mode"
4. Click "Load unpacked"
5. Select your `dist` folder

Changes require rebuilding and clicking the refresh icon in `chrome://extensions`.

## CLI Tools with Bun

Bun is fast. Really fast. It starts in milliseconds, making it perfect for CLI tools where startup time matters.

### A Simple CLI

Create `cli/index.ts`:

```typescript
#!/usr/bin/env bun

import { parseArgs } from 'util'

const { values, positionals } = parseArgs({
  args: Bun.argv.slice(2),
  options: {
    help: { type: 'boolean', short: 'h' },
    version: { type: 'boolean', short: 'v' },
    output: { type: 'string', short: 'o' },
    verbose: { type: 'boolean' }
  },
  allowPositionals: true
})

if (values.help) {
  console.log(`
Usage: my-cli [options] <input>

Options:
  -h, --help      Show this help message
  -v, --version   Show version
  -o, --output    Output file path
  --verbose       Enable verbose logging
`)
  process.exit(0)
}

if (values.version) {
  console.log('1.0.0')
  process.exit(0)
}

const [input] = positionals

if (!input) {
  console.error('Error: Input file required')
  process.exit(1)
}

// Your CLI logic here
console.log(`Processing ${input}...`)
if (values.verbose) {
  console.log('Verbose mode enabled')
}
```

Make it executable:

```bash
chmod +x cli/index.ts
./cli/index.ts --help
```

### A File Processing Tool

Let us build something useful: a tool that processes Ripple files and outputs statistics.

```typescript
#!/usr/bin/env bun

import { parseArgs } from 'util'
import { Glob } from 'bun'
import { parse } from '@ripple-ts/ripple/compiler'

interface Stats {
  components: number
  trackedValues: number
  effects: number
  lines: number
}

async function analyzeFile(path: string): Promise<Stats> {
  const content = await Bun.file(path).text()
  const lines = content.split('\n').length

  let components = 0
  let trackedValues = 0
  let effects = 0

  try {
    const ast = parse(content, { filename: path })

    // Walk AST to count things
    function walk(node: any) {
      if (!node || typeof node !== 'object') return

      if (node.type === 'FunctionDeclaration' && node.id?.name) {
        // Check if it's a component (heuristic: PascalCase name)
        if (/^[A-Z]/.test(node.id.name)) {
          components++
        }
      }

      if (node.type === 'CallExpression') {
        const callee = node.callee
        if (callee.type === 'Identifier') {
          if (callee.name === 'track') trackedValues++
          if (callee.name === 'effect') effects++
        }
      }

      for (const key in node) {
        const child = node[key]
        if (Array.isArray(child)) {
          child.forEach(walk)
        } else if (child && typeof child === 'object') {
          walk(child)
        }
      }
    }

    walk(ast)
  } catch (e) {
    // Parse error, just use basic counting
    components = (content.match(/component\s+\w+/g) || []).length
    trackedValues = (content.match(/track\(/g) || []).length
    effects = (content.match(/effect\(/g) || []).length
  }

  return { components, trackedValues, effects, lines }
}

async function main() {
  const { values, positionals } = parseArgs({
    args: Bun.argv.slice(2),
    options: {
      help: { type: 'boolean', short: 'h' },
      json: { type: 'boolean', short: 'j' }
    },
    allowPositionals: true
  })

  if (values.help || positionals.length === 0) {
    console.log(`
ripple-stats - Analyze Ripple files

Usage: ripple-stats [options] <glob-pattern>

Options:
  -h, --help    Show this help
  -j, --json    Output as JSON

Examples:
  ripple-stats "src/**/*.ripple"
  ripple-stats "src/components/*.ripple" --json
`)
    process.exit(0)
  }

  const pattern = positionals[0]
  const glob = new Glob(pattern)

  const results: Record<string, Stats> = {}
  let totals: Stats = { components: 0, trackedValues: 0, effects: 0, lines: 0 }

  for await (const path of glob.scan('.')) {
    const stats = await analyzeFile(path)
    results[path] = stats

    totals.components += stats.components
    totals.trackedValues += stats.trackedValues
    totals.effects += stats.effects
    totals.lines += stats.lines
  }

  if (values.json) {
    console.log(JSON.stringify({ files: results, totals }, null, 2))
  } else {
    console.log('\nRipple Project Statistics')
    console.log('='.repeat(50))

    for (const [path, stats] of Object.entries(results)) {
      console.log(`\n${path}`)
      console.log(`  Components: ${stats.components}`)
      console.log(`  Tracked values: ${stats.trackedValues}`)
      console.log(`  Effects: ${stats.effects}`)
      console.log(`  Lines: ${stats.lines}`)
    }

    console.log('\n' + '='.repeat(50))
    console.log('TOTALS')
    console.log(`  Files: ${Object.keys(results).length}`)
    console.log(`  Components: ${totals.components}`)
    console.log(`  Tracked values: ${totals.trackedValues}`)
    console.log(`  Effects: ${totals.effects}`)
    console.log(`  Lines: ${totals.lines}`)
  }
}

main()
```

### Interactive CLI with Prompts

For interactive tools, use `@clack/prompts`:

```typescript
#!/usr/bin/env bun

import * as p from '@clack/prompts'
import color from 'picocolors'

async function main() {
  p.intro(color.bgCyan(color.black(' create-ripple-app ')))

  const project = await p.group(
    {
      name: () =>
        p.text({
          message: 'Project name?',
          placeholder: 'my-ripple-app',
          validate: (value) => {
            if (!value) return 'Name is required'
            if (!/^[a-z0-9-]+$/.test(value)) return 'Use lowercase letters, numbers, and hyphens'
          }
        }),

      template: () =>
        p.select({
          message: 'Pick a template',
          options: [
            { value: 'default', label: 'Default', hint: 'Basic Ripple app' },
            { value: 'tauri', label: 'Tauri', hint: 'Desktop app' },
            { value: 'extension', label: 'Extension', hint: 'Browser extension' }
          ]
        }),

      features: () =>
        p.multiselect({
          message: 'Additional features?',
          options: [
            { value: 'router', label: 'Router' },
            { value: 'store', label: 'State management' },
            { value: 'testing', label: 'Testing setup' },
            { value: 'eslint', label: 'ESLint' }
          ],
          required: false
        }),

      install: () =>
        p.confirm({
          message: 'Install dependencies?',
          initialValue: true
        })
    },
    {
      onCancel: () => {
        p.cancel('Operation cancelled')
        process.exit(0)
      }
    }
  )

  const s = p.spinner()

  s.start('Creating project')
  await Bun.sleep(1000) // Simulate work
  s.stop('Project created')

  if (project.install) {
    s.start('Installing dependencies')
    await Bun.sleep(2000)
    s.stop('Dependencies installed')
  }

  p.outro(color.green('Done! Run:'))
  console.log(`  cd ${project.name}`)
  console.log('  bun dev')
}

main()
```

### Packaging Your CLI

In `package.json`:

```json
{
  "name": "ripple-stats",
  "version": "1.0.0",
  "type": "module",
  "bin": {
    "ripple-stats": "./dist/index.js"
  },
  "scripts": {
    "build": "bun build ./src/index.ts --outfile=./dist/index.js --target=bun"
  }
}
```

Users can install with `bun add -g ripple-stats` and run `ripple-stats` from anywhere.

### Bun-Specific Features

Bun has unique APIs useful for CLI tools:

```typescript
// Fast file operations
const file = Bun.file('data.json')
const data = await file.json()
await Bun.write('output.json', JSON.stringify(data))

// SQLite built-in
import { Database } from 'bun:sqlite'
const db = new Database('app.db')
db.run('CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT)')

// Shell commands
import { $ } from 'bun'
const result = await $`ls -la`.text()
const gitBranch = await $`git branch --show-current`.text()

// HTTP server (for local dev servers)
Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response('Hello from Bun!')
  }
})

// Watch files
const watcher = Bun.file('config.json').watch()
for await (const event of watcher) {
  console.log('Config changed:', event)
}
```

## Cross-Platform Considerations

When building for multiple platforms:

```mermaid
graph TB
    subgraph "Source Code"
        A[Ripple Components]
    end

    subgraph "Deployment Targets"
        B[Browser SPA]
        C[Tauri Desktop]
        D[Browser Extension]
        E[CLI Tool]
    end

    subgraph "Platform APIs"
        F[DOM APIs]
        G[Tauri APIs + Rust]
        H[Chrome/Firefox APIs]
        I[Bun/Node APIs]
    end

    A --> B --> F
    A --> C --> G
    A --> D --> H
    A --> E --> I
```

Key differences:

| Platform | File System | Network | Storage |
|----------|-------------|---------|---------|
| Browser | No | fetch + CORS | localStorage, IndexedDB |
| Tauri | Full (via Rust) | fetch, no CORS issues | fs, SQLite, etc. |
| Extension | Limited | fetch + special permissions | chrome.storage |
| CLI | Full (Bun/Node) | fetch | fs, SQLite |

Abstract platform differences behind interfaces:

```typescript
// storage.ts
interface Storage {
  get<T>(key: string): Promise<T | null>
  set<T>(key: string, value: T): Promise<void>
  remove(key: string): Promise<void>
}

// Browser implementation
export const browserStorage: Storage = {
  async get(key) {
    const raw = localStorage.getItem(key)
    return raw ? JSON.parse(raw) : null
  },
  async set(key, value) {
    localStorage.setItem(key, JSON.stringify(value))
  },
  async remove(key) {
    localStorage.removeItem(key)
  }
}

// Extension implementation
export const extensionStorage: Storage = {
  async get(key) {
    const result = await chrome.storage.local.get([key])
    return result[key] ?? null
  },
  async set(key, value) {
    await chrome.storage.local.set({ [key]: value })
  },
  async remove(key) {
    await chrome.storage.local.remove([key])
  }
}

// Tauri implementation
import { BaseDirectory, readTextFile, writeTextFile, removeFile } from '@tauri-apps/plugin-fs'

export const tauriStorage: Storage = {
  async get(key) {
    try {
      const content = await readTextFile(`${key}.json`, { baseDir: BaseDirectory.AppData })
      return JSON.parse(content)
    } catch {
      return null
    }
  },
  async set(key, value) {
    await writeTextFile(`${key}.json`, JSON.stringify(value), { baseDir: BaseDirectory.AppData })
  },
  async remove(key) {
    await removeFile(`${key}.json`, { baseDir: BaseDirectory.AppData })
  }
}
```

## Exercises

1. **Build a Tauri notes app**: Create a simple notes app that saves to the file system. Add keyboard shortcuts for creating, saving, and deleting notes.

2. **Create a tab manager extension**: Build an extension that groups tabs by domain and lets you save/restore tab sessions.

3. **Build a project scaffolder**: Create a CLI tool that generates project structures from templates.

4. **Add system tray support**: Modify your Tauri app to minimize to the system tray and show notifications.

5. **Cross-platform storage**: Implement the storage abstraction for all three platforms and use it in a shared component.

## What is Next

We have covered client-side deployment extensively. In Part 8, we move to the server: server-side rendering, edge functions, and building Bun-based backends that pair with your Ripple frontends.

---

[← Back to Part 6](./06-building-real-things.md) | [Continue to Part 8: Server-Side and Edge →](./08-server-and-edge.md)
