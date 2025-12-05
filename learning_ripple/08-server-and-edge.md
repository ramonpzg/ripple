# Part 8: Server-Side and Edge

Client-side rendering is great until you need SEO, fast initial loads, or dynamic content that cannot be exposed to clients. That is where servers come in.

This part covers three territories: server-side rendering (SSR), edge functions for globally distributed compute, and building API servers with Bun. Ripple's server-side story is still evolving, so we will also look at patterns that work today while the framework matures.

## The Rendering Spectrum

```mermaid
graph LR
    A["Static<br/>(Build time)"] --> B["SSG<br/>(Static Site Gen)"]
    B --> C["SSR<br/>(Server-side)"]
    C --> D["Streaming SSR"]
    D --> E["Islands<br/>(Partial hydration)"]
    E --> F["SPA<br/>(Client-only)"]

    style A fill:#e8f5e9
    style F fill:#fff3e0
```

| Mode | HTML Generation | When to Use |
|------|-----------------|-------------|
| Static | Build time | Marketing pages, docs |
| SSG | Build time with data | Blogs, portfolios |
| SSR | Request time | Dynamic content, user-specific pages |
| Streaming | Request time, progressive | Large pages, slow data sources |
| Islands | Mixed | Content sites with interactive widgets |
| SPA | Client only | Apps behind auth, dashboards |

Most apps are a mix. A marketing site might be static, while the dashboard is an SPA.

## Server-Side Rendering Concepts

SSR means rendering your components to HTML on the server, sending that HTML to the browser, then "hydrating" it with JavaScript to make it interactive.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant Database

    Browser->>Server: Request /products
    Server->>Database: Fetch products
    Database-->>Server: Product data
    Server->>Server: Render components to HTML
    Server-->>Browser: HTML + JS bundle reference
    Browser->>Browser: Display HTML immediately
    Browser->>Server: Request JS bundle
    Server-->>Browser: JS bundle
    Browser->>Browser: Hydrate (attach event handlers)
```

Benefits:
- Fast First Contentful Paint (FCP)
- SEO: Crawlers see content
- Works without JavaScript (progressively enhanced)

Costs:
- Server compute on every request
- Hydration complexity
- Two execution environments to manage

### Ripple's SSR Status

Ripple has a server transform phase in the compiler (`packages/ripple/src/compiler/phases/3-transform/server/`), but it is not fully implemented yet. The infrastructure exists; the polish does not.

This is an opportunity. If you want to contribute to Ripple, SSR is a meaningful area.

For now, we will work with patterns that are practical today:

1. Static pre-rendering with client hydration
2. API-driven SSR with a Bun backend
3. Edge functions for dynamic at the edge

## Static Site Generation

The simplest "server" rendering is no server at all: generate HTML at build time.

### Pre-rendering with Vite

Create a pre-render script `scripts/prerender.ts`:

```typescript
import { readdir, mkdir, writeFile } from 'fs/promises'
import { join } from 'path'

// Routes to pre-render
const routes = [
  '/',
  '/about',
  '/pricing',
  '/docs',
  '/docs/getting-started',
  '/docs/components',
]

async function prerender() {
  // Build the app first
  const { build } = await import('vite')
  await build()

  // For each route, generate static HTML
  for (const route of routes) {
    const html = await renderRoute(route)
    const filePath = route === '/'
      ? 'dist/index.html'
      : `dist${route}/index.html`

    await mkdir(join(process.cwd(), filePath, '..'), { recursive: true })
    await writeFile(join(process.cwd(), filePath), html)

    console.log(`Generated: ${filePath}`)
  }
}

async function renderRoute(route: string): Promise<string> {
  // This is where server-side Ripple rendering would go
  // For now, we use the SPA shell with route hints

  const template = await Bun.file('dist/index.html').text()

  // Inject route-specific meta tags
  const meta = getMetaForRoute(route)

  return template.replace(
    '</head>',
    `${meta}</head>`
  ).replace(
    '<div id="app"></div>',
    `<div id="app" data-route="${route}"><!-- Pre-rendered content would go here --></div>`
  )
}

function getMetaForRoute(route: string): string {
  const meta: Record<string, { title: string; description: string }> = {
    '/': {
      title: 'Ripple - Reactive UI Framework',
      description: 'Build fast, reactive web applications'
    },
    '/about': {
      title: 'About - Ripple',
      description: 'Learn about the Ripple framework'
    },
    '/pricing': {
      title: 'Pricing - Ripple',
      description: 'Ripple pricing plans'
    }
  }

  const { title, description } = meta[route] ?? meta['/']

  return `
    <title>${title}</title>
    <meta name="description" content="${description}">
    <meta property="og:title" content="${title}">
    <meta property="og:description" content="${description}">
  `
}

prerender()
```

Run with `bun scripts/prerender.ts`.

### Generating from Data

For blogs or docs, generate pages from files:

```typescript
import { Glob } from 'bun'
import matter from 'gray-matter'
import { marked } from 'marked'

interface Post {
  slug: string
  title: string
  date: Date
  content: string
  html: string
}

async function loadPosts(): Promise<Post[]> {
  const glob = new Glob('content/posts/*.md')
  const posts: Post[] = []

  for await (const path of glob.scan('.')) {
    const raw = await Bun.file(path).text()
    const { data, content } = matter(raw)
    const html = await marked(content)
    const slug = path.replace('content/posts/', '').replace('.md', '')

    posts.push({
      slug,
      title: data.title,
      date: new Date(data.date),
      content,
      html
    })
  }

  return posts.sort((a, b) => b.date.getTime() - a.date.getTime())
}

async function generateBlog() {
  const posts = await loadPosts()

  // Generate index page
  const indexHtml = generatePostList(posts)
  await Bun.write('dist/blog/index.html', indexHtml)

  // Generate individual post pages
  for (const post of posts) {
    const postHtml = generatePostPage(post)
    await mkdir(`dist/blog/${post.slug}`, { recursive: true })
    await Bun.write(`dist/blog/${post.slug}/index.html`, postHtml)
  }

  // Generate RSS feed
  const rss = generateRSS(posts)
  await Bun.write('dist/blog/feed.xml', rss)
}
```

## API-Driven Architecture

When full SSR is not ready, separate your backend and frontend:

```mermaid
graph TB
    subgraph "Frontend (Ripple SPA)"
        A[Browser] --> B[Ripple App]
        B --> C[fetch /api/*]
    end

    subgraph "Backend (Bun Server)"
        D[Bun.serve] --> E[Route Handler]
        E --> F[Database]
        E --> G[External APIs]
    end

    C --> D
```

### Bun API Server

Create `server/index.ts`:

```typescript
import { Database } from 'bun:sqlite'

const db = new Database('app.db')

// Initialize schema
db.run(`
  CREATE TABLE IF NOT EXISTS posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    author_id INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
  )
`)

type Post = {
  id: number
  title: string
  content: string
  author_id: number
  created_at: string
  updated_at: string
}

// Route handlers
const routes: Record<string, (req: Request) => Response | Promise<Response>> = {
  'GET /api/posts': () => {
    const posts = db.query('SELECT * FROM posts ORDER BY created_at DESC').all()
    return Response.json(posts)
  },

  'GET /api/posts/:id': (req) => {
    const id = new URL(req.url).pathname.split('/').pop()
    const post = db.query('SELECT * FROM posts WHERE id = ?').get(id)

    if (!post) {
      return Response.json({ error: 'Post not found' }, { status: 404 })
    }

    return Response.json(post)
  },

  'POST /api/posts': async (req) => {
    const body = await req.json() as { title: string; content: string; author_id: number }

    const result = db.run(
      'INSERT INTO posts (title, content, author_id) VALUES (?, ?, ?)',
      [body.title, body.content, body.author_id]
    )

    const post = db.query('SELECT * FROM posts WHERE id = ?').get(result.lastInsertRowid)
    return Response.json(post, { status: 201 })
  },

  'PUT /api/posts/:id': async (req) => {
    const id = new URL(req.url).pathname.split('/').pop()
    const body = await req.json() as { title?: string; content?: string }

    db.run(
      'UPDATE posts SET title = COALESCE(?, title), content = COALESCE(?, content), updated_at = CURRENT_TIMESTAMP WHERE id = ?',
      [body.title, body.content, id]
    )

    const post = db.query('SELECT * FROM posts WHERE id = ?').get(id)
    return Response.json(post)
  },

  'DELETE /api/posts/:id': (req) => {
    const id = new URL(req.url).pathname.split('/').pop()
    db.run('DELETE FROM posts WHERE id = ?', [id])
    return new Response(null, { status: 204 })
  }
}

// Simple router
function matchRoute(method: string, pathname: string): { handler: Function; params: Record<string, string> } | null {
  for (const [pattern, handler] of Object.entries(routes)) {
    const [routeMethod, routePath] = pattern.split(' ')

    if (method !== routeMethod) continue

    const patternParts = routePath.split('/')
    const pathParts = pathname.split('/')

    if (patternParts.length !== pathParts.length) continue

    const params: Record<string, string> = {}
    let match = true

    for (let i = 0; i < patternParts.length; i++) {
      if (patternParts[i].startsWith(':')) {
        params[patternParts[i].slice(1)] = pathParts[i]
      } else if (patternParts[i] !== pathParts[i]) {
        match = false
        break
      }
    }

    if (match) return { handler, params }
  }

  return null
}

// Server
Bun.serve({
  port: 3001,

  async fetch(req) {
    const url = new URL(req.url)

    // CORS for development
    if (req.method === 'OPTIONS') {
      return new Response(null, {
        headers: {
          'Access-Control-Allow-Origin': '*',
          'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
          'Access-Control-Allow-Headers': 'Content-Type, Authorization'
        }
      })
    }

    const match = matchRoute(req.method, url.pathname)

    if (match) {
      const response = await match.handler(req, match.params)
      response.headers.set('Access-Control-Allow-Origin', '*')
      return response
    }

    return Response.json({ error: 'Not found' }, { status: 404 })
  }
})

console.log('API server running on http://localhost:3001')
```

### Type-Safe API Client

Create a typed client for your frontend:

```typescript
// shared/api-types.ts
export interface Post {
  id: number
  title: string
  content: string
  author_id: number
  created_at: string
  updated_at: string
}

export interface CreatePostInput {
  title: string
  content: string
  author_id: number
}

export interface UpdatePostInput {
  title?: string
  content?: string
}

// client/api.ts
import type { Post, CreatePostInput, UpdatePostInput } from '../shared/api-types'

const API_BASE = import.meta.env.DEV
  ? 'http://localhost:3001'
  : '/api'

async function fetchAPI<T>(
  endpoint: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(`${API_BASE}${endpoint}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers
    }
  })

  if (!response.ok) {
    const error = await response.json().catch(() => ({ message: 'Request failed' }))
    throw new Error(error.message || `HTTP ${response.status}`)
  }

  if (response.status === 204) {
    return undefined as T
  }

  return response.json()
}

export const api = {
  posts: {
    list: () => fetchAPI<Post[]>('/api/posts'),

    get: (id: number) => fetchAPI<Post>(`/api/posts/${id}`),

    create: (data: CreatePostInput) =>
      fetchAPI<Post>('/api/posts', {
        method: 'POST',
        body: JSON.stringify(data)
      }),

    update: (id: number, data: UpdatePostInput) =>
      fetchAPI<Post>(`/api/posts/${id}`, {
        method: 'PUT',
        body: JSON.stringify(data)
      }),

    delete: (id: number) =>
      fetchAPI<void>(`/api/posts/${id}`, {
        method: 'DELETE'
      })
  }
}
```

Use it in Ripple:

```ripple
import { api } from './api'
import type { Post } from '../shared/api-types'

component PostList() {
  let posts = track<Post[]>([])
  let loading = track(true)
  let error = track<string | null>(null)

  async function loadPosts() {
    try {
      @loading = true
      @posts = await api.posts.list()
      @error = null
    } catch (e) {
      @error = e instanceof Error ? e.message : 'Failed to load posts'
    } finally {
      @loading = false
    }
  }

  loadPosts()

  <div class="post-list">
    if (@loading) {
      <div class="loading">Loading...</div>
    } else if (@error) {
      <div class="error">{@error}</div>
    } else {
      for (const post of @posts) {
        <PostCard post={post} key={post.id} />
      }
    }
  </div>
}
```

## Edge Functions

Edge functions run close to users, at CDN edge locations worldwide. They are perfect for:

- Personalization (A/B tests, geo-specific content)
- Authentication checks
- API proxying
- Light transformations

### Cloudflare Workers

Create `worker/index.ts`:

```typescript
export interface Env {
  KV: KVNamespace
  DB: D1Database
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url)

    // Geo-based personalization
    const country = request.headers.get('CF-IPCountry') ?? 'US'

    // A/B testing
    const variant = await getVariant(request, env)

    // Route handling
    if (url.pathname.startsWith('/api/')) {
      return handleAPI(request, env)
    }

    // Serve static assets with edge caching
    if (url.pathname.startsWith('/assets/')) {
      return serveStatic(request)
    }

    // For HTML pages, inject personalization
    const response = await fetch(request)
    const html = await response.text()

    const personalizedHtml = html
      .replace('{{COUNTRY}}', country)
      .replace('{{VARIANT}}', variant)

    return new Response(personalizedHtml, {
      headers: {
        'Content-Type': 'text/html',
        'Cache-Control': 'public, max-age=60'
      }
    })
  }
}

async function getVariant(request: Request, env: Env): Promise<string> {
  // Get or assign A/B test variant
  const cookies = request.headers.get('Cookie') ?? ''
  const variantMatch = cookies.match(/variant=(\w+)/)

  if (variantMatch) {
    return variantMatch[1]
  }

  // Assign randomly
  return Math.random() > 0.5 ? 'A' : 'B'
}

async function handleAPI(request: Request, env: Env): Promise<Response> {
  const url = new URL(request.url)

  // Rate limiting with KV
  const ip = request.headers.get('CF-Connecting-IP') ?? 'unknown'
  const rateKey = `rate:${ip}`
  const count = parseInt(await env.KV.get(rateKey) ?? '0')

  if (count > 100) {
    return Response.json({ error: 'Rate limited' }, { status: 429 })
  }

  await env.KV.put(rateKey, String(count + 1), { expirationTtl: 60 })

  // D1 database query
  if (url.pathname === '/api/posts') {
    const { results } = await env.DB.prepare(
      'SELECT * FROM posts ORDER BY created_at DESC LIMIT 20'
    ).all()

    return Response.json(results)
  }

  return Response.json({ error: 'Not found' }, { status: 404 })
}
```

### Vercel Edge Functions

Create `api/edge.ts`:

```typescript
import { type NextRequest } from 'next/server'

export const config = {
  runtime: 'edge'
}

export default async function handler(request: NextRequest) {
  const { searchParams } = new URL(request.url)
  const name = searchParams.get('name') ?? 'World'

  // Edge-native features
  const geo = request.geo
  const ip = request.ip

  return new Response(
    JSON.stringify({
      message: `Hello, ${name}!`,
      geo,
      ip,
      timestamp: Date.now()
    }),
    {
      headers: {
        'Content-Type': 'application/json',
        'Cache-Control': 's-maxage=60'
      }
    }
  )
}
```

### Edge Rendering Pattern

Combine edge functions with your Ripple SPA:

```typescript
// Edge function injects data into HTML shell
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url)

    // Fetch data at the edge
    const data = await fetchDataForRoute(url.pathname, env)

    // Get the SPA shell
    const shell = await env.ASSETS.fetch(new Request('https://example.com/index.html'))
    const html = await shell.text()

    // Inject data as a script tag
    const injectedHtml = html.replace(
      '</head>',
      `<script>window.__INITIAL_DATA__ = ${JSON.stringify(data)}</script></head>`
    )

    return new Response(injectedHtml, {
      headers: { 'Content-Type': 'text/html' }
    })
  }
}
```

Your Ripple app reads this on startup:

```ripple
// main.ts
import App from './App.ripple'
import { render } from 'ripple'
import { initializeStore } from './stores'

// Hydrate with server data if present
const initialData = (window as any).__INITIAL_DATA__
if (initialData) {
  initializeStore(initialData)
}

render(App, document.getElementById('app')!)
```

## Progressive Web Apps

PWAs work offline and can be installed. They pair well with any rendering strategy.

### Service Worker

Create `public/sw.js`:

```javascript
const CACHE_NAME = 'ripple-app-v1'
const STATIC_ASSETS = [
  '/',
  '/index.html',
  '/assets/main.js',
  '/assets/main.css'
]

// Install: cache static assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(STATIC_ASSETS)
    })
  )
})

// Activate: clean old caches
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) => {
      return Promise.all(
        keys
          .filter((key) => key !== CACHE_NAME)
          .map((key) => caches.delete(key))
      )
    })
  )
})

// Fetch: network-first for API, cache-first for assets
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url)

  if (url.pathname.startsWith('/api/')) {
    // Network first for API calls
    event.respondWith(
      fetch(event.request)
        .then((response) => {
          // Cache successful GET responses
          if (event.request.method === 'GET' && response.ok) {
            const clone = response.clone()
            caches.open(CACHE_NAME).then((cache) => {
              cache.put(event.request, clone)
            })
          }
          return response
        })
        .catch(() => {
          // Fallback to cache if offline
          return caches.match(event.request)
        })
    )
  } else {
    // Cache first for static assets
    event.respondWith(
      caches.match(event.request).then((cached) => {
        return cached || fetch(event.request).then((response) => {
          const clone = response.clone()
          caches.open(CACHE_NAME).then((cache) => {
            cache.put(event.request, clone)
          })
          return response
        })
      })
    )
  }
})
```

### Manifest

Create `public/manifest.json`:

```json
{
  "name": "Ripple App",
  "short_name": "Ripple",
  "description": "A Ripple-powered application",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3b82f6",
  "icons": [
    {
      "src": "/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

### Register in Your App

```typescript
// main.ts
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js').then(
      (registration) => {
        console.log('SW registered:', registration.scope)
      },
      (error) => {
        console.log('SW registration failed:', error)
      }
    )
  })
}
```

## Deployment Strategies

```mermaid
graph TB
    subgraph "Static Hosting"
        A[Vercel] --> D[Global CDN]
        B[Cloudflare Pages] --> D
        C[Netlify] --> D
    end

    subgraph "Server Hosting"
        E[Railway] --> H[Container]
        F[Fly.io] --> I[Edge VMs]
        G[Render] --> H
    end

    subgraph "Hybrid"
        J[Vercel + Edge Functions]
        K[Cloudflare Workers + Pages]
    end
```

| Platform | Best For | Pricing |
|----------|----------|---------|
| Vercel | SPAs, SSR, Edge | Free tier, pay per use |
| Cloudflare Pages | Static + Workers | Generous free tier |
| Fly.io | Bun servers, global | Pay per use |
| Railway | Bun servers, databases | Free tier, pay per use |

### Deploy to Vercel

```bash
bun add -g vercel
vercel
```

For Bun servers, add `vercel.json`:

```json
{
  "builds": [
    {
      "src": "server/index.ts",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    { "src": "/api/(.*)", "dest": "server/index.ts" },
    { "src": "/(.*)", "dest": "/dist/$1" }
  ]
}
```

### Deploy to Fly.io

Create `fly.toml`:

```toml
app = "my-ripple-app"
primary_region = "ord"

[build]
  builder = "oven/bun"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true

[env]
  NODE_ENV = "production"
```

Create `Dockerfile`:

```dockerfile
FROM oven/bun:latest
WORKDIR /app
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile
COPY . .
RUN bun run build
EXPOSE 3000
CMD ["bun", "run", "server/index.ts"]
```

Deploy:

```bash
fly launch
fly deploy
```

## Exercises

1. **Build a static blog**: Create a blog with markdown files, generate static HTML, and deploy to Cloudflare Pages.

2. **Add API routes**: Extend the Bun server with authentication (JWT tokens) and protected routes.

3. **Create an edge function**: Build a Cloudflare Worker that does A/B testing and tracks conversion events.

4. **Implement offline support**: Add a service worker to your task manager app from Part 6 that caches tasks and syncs when online.

5. **Global deployment**: Deploy a Bun server to Fly.io with multiple regions and measure latency.

## What is Next

We have covered building and deploying. In Part 9, we focus on quality: testing strategies, type checking, and ensuring your code works correctly. Testing reactive code has unique challenges that we will address head-on.

---

[← Back to Part 7](./07-beyond-browser.md) | [Continue to Part 9: The Testing Dimension →](./09-testing.md)
