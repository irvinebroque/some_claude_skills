---
sidebar_label: Cloudflare Worker Dev
sidebar_position: 1
---

# ⚙️ Cloudflare Worker Dev

Cloudflare Workers, KV, Durable Objects, and edge computing development. Use for serverless APIs, caching, rate limiting, real-time features. Activate on "Workers", "KV", "Durable Objects", "wrangler", "edge function", "Cloudflare". NOT for Cloudflare Pages configuration (use deployment docs), DNS management, or general CDN settings.

---

## Allowed Tools

```
Read, Write, Edit, Bash, Grep, Glob
```

## Tags

`cloudflare` `workers` `edge-computing` `serverless` `kv` `caching` `rate-limiting`

## 🤝 Pairs Great With

- **[Devops Automator](/docs/skills/devops_automator)**: CI/CD pipelines deploy and manage Cloudflare Worker deployments across environments
- **[Caching Strategies](/docs/skills/caching_strategies)**: Workers KV and Cache API are key components of edge caching architectures
- **[Modern Auth 2026](/docs/skills/modern_auth_2026)**: Workers often handle auth token validation and session management at the edge
- **[Api Architect](/docs/skills/api_architect)**: Workers frequently serve as API gateways requiring proper REST/GraphQL design

# Cloudflare Workers Development

Build high-performance edge APIs with Workers, KV for caching, and Durable Objects for real-time coordination.

## Core Architecture

### When to Use What

| Service | Use Case | Characteristics |
|---------|----------|-----------------|
| **Workers** | Request handling, API logic | Stateless, 50ms CPU (free), 30s (paid) |
| **Static Assets** | Frontend SPAs, static sites | Built-in edge asset serving alongside Worker APIs |
| **KV** | Caching, config, sessions | Eventually consistent, fast reads |
| **Durable Objects** | Real-time, coordination | Strongly consistent, single-threaded |
| **R2** | File storage | S3-compatible, no egress fees |
| **D1** | SQLite at edge | Serverless SQL, good for reads |

## Worker Fundamentals

### Basic Worker Structure

```typescript
// src/index.ts
export interface Env {
  MEETING_CACHE: KVNamespace;
  RATE_LIMIT: KVNamespace;
  API_KEY: string;
}

export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);

    // CORS handling
    if (request.method === 'OPTIONS') {
      return handleCORS();
    }

    try {
      // Route handling
      if (url.pathname === '/health') {
        return json({ status: 'ok' });
      }

      if (url.pathname.startsWith('/api/')) {
        return handleAPI(request, env, ctx);
      }

      return new Response('Not Found', { status: 404 });
    } catch (error) {
      console.error('Worker error:', error);
      return json({ error: 'Internal error' }, 500);
    }
  },

  // Cron trigger
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext) {
    ctx.waitUntil(runScheduledTask(env));
  }
};
```

### CORS Headers (Essential)

```typescript
const CORS_HEADERS = {
  'Access-Control-Allow-Origin': '*', // Or specific origin
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
  'Access-Control-Max-Age': '86400',
};

function handleCORS(): Response {
  return new Response(null, { status: 204, headers: CORS_HEADERS });
}

function json(data: unknown, status = 200): Response {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      ...CORS_HEADERS,
      'Content-Type': 'application/json',
    },
  });
}
```

### Project Setup (`cf` CLI)

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) and scaffold a new Worker (or auto-configure an existing app) to generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) and Vite plugin setup automatically:

```bash
npm install --global cf
cf init my-worker   # Scaffold a new Worker project (or `cf init .` in an existing project)
cf dev              # Local dev server (Local Explorer at /cdn-cgi/local/explorer)
cf deploy           # Build and deploy to Cloudflare Workers
```

For existing Wrangler projects (`wrangler.toml` or `wrangler.jsonc`), convert to `cloudflare.config.ts` with `cf migrate` ([Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/)).

### `cloudflare.config.ts` Configuration

Customize the generated `cloudflare.config.ts` to declare typed bindings, secrets, and triggers (`"type": "module"` is required in `package.json`, with `cf` as a devDependency):

```typescript
// cloudflare.config.ts
import { bindings, defineConfig, triggers } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-worker',
    entrypoint,
    compatibilityDate: '2026-08-24',
    env: {
      // KV Namespaces (local dev simulates KV automatically; add `dev: { remote: true }` for remote)
      MEETING_CACHE: bindings.kv({ id: 'abc123...' }),
      RATE_LIMIT: bindings.kv({ id: 'ghi789...' }),

      // Environment variables
      CACHE_TTL: bindings.text('86400'),
      RATE_LIMIT_REQUESTS: bindings.text('100'),
      RATE_LIMIT_WINDOW: bindings.text('3600'),

      // Secrets (uploaded via `cf workers secrets update` or `cf deploy --secrets-file`)
      API_KEY: bindings.secret(),
    },
    triggers: [
      // Cron triggers
      triggers.scheduled({ schedule: '0 */6 * * *' }), // Every 6 hours
      // Custom routes
      // triggers.fetch({ pattern: 'api.example.com/*', zone: 'example.com' }),
    ],
  },
});
```

## KV Storage Patterns

### Basic KV Operations

```typescript
// Write with TTL
await env.CACHE.put('key', JSON.stringify(data), {
  expirationTtl: 86400, // 24 hours in seconds
});

// Write with metadata
await env.CACHE.put('key', value, {
  expirationTtl: 3600,
  metadata: { createdAt: Date.now(), source: 'api' },
});

// Read
const value = await env.CACHE.get('key');
const parsed = await env.CACHE.get('key', 'json');

// Read with metadata
const { value, metadata } = await env.CACHE.getWithMetadata('key', 'json');

// Delete
await env.CACHE.delete('key');

// List keys
const { keys, cursor } = await env.CACHE.list({ prefix: 'meetings:' });
```

### Geohash-Based Caching

```typescript
import Geohash from 'latlon-geohash';

function getCacheKey(lat: number, lng: number, radius: number): string {
  // 3-char geohash = ~150km cells, good for metro areas
  const geohash = Geohash.encode(lat, lng, 3);
  return `meetings:${geohash}:${radius}`;
}

async function getMeetingsWithCache(
  lat: number,
  lng: number,
  radius: number,
  env: Env
): Promise<{ data: Meeting[]; cached: boolean; geohash: string }> {
  const geohash = Geohash.encode(lat, lng, 3);
  const cacheKey = `meetings:${geohash}:${radius}`;

  // Try cache first
  const cached = await env.MEETING_CACHE.get(cacheKey, 'json');
  if (cached) {
    return { data: cached, cached: true, geohash };
  }

  // Fetch fresh data
  const data = await fetchMeetings(lat, lng, radius);

  // Cache in background (don't await)
  env.ctx.waitUntil(
    env.MEETING_CACHE.put(cacheKey, JSON.stringify(data), {
      expirationTtl: 86400,
      metadata: { cachedAt: Date.now(), geohash },
    })
  );

  return { data, cached: false, geohash };
}
```

### Response Headers for Cache Debugging

```typescript
function meetingsResponse(data: Meeting[], cached: boolean, geohash: string): Response {
  return new Response(JSON.stringify(data), {
    headers: {
      ...CORS_HEADERS,
      'Content-Type': 'application/json',
      'X-Cache': cached ? 'HIT' : 'MISS',
      'X-Geohash': geohash,
      'Cache-Control': 'public, max-age=3600',
    },
  });
}
```

## Rate Limiting

### IP-Based Rate Limiting

```typescript
interface RateLimitConfig {
  maxRequests: number;
  windowSeconds: number;
}

async function checkRateLimit(
  ip: string,
  env: Env,
  config: RateLimitConfig
): Promise<{ allowed: boolean; remaining: number; resetAt: number }> {
  const key = `rate:${ip}`;
  const now = Math.floor(Date.now() / 1000);
  const windowStart = now - config.windowSeconds;

  // Get current state
  const stored = await env.RATE_LIMIT.get(key, 'json') as {
    count: number;
    windowStart: number;
  } | null;

  // New window or expired
  if (!stored || stored.windowStart < windowStart) {
    await env.RATE_LIMIT.put(key, JSON.stringify({
      count: 1,
      windowStart: now,
    }), { expirationTtl: config.windowSeconds });

    return {
      allowed: true,
      remaining: config.maxRequests - 1,
      resetAt: now + config.windowSeconds,
    };
  }

  // Within window
  if (stored.count >= config.maxRequests) {
    return {
      allowed: false,
      remaining: 0,
      resetAt: stored.windowStart + config.windowSeconds,
    };
  }

  // Increment
  await env.RATE_LIMIT.put(key, JSON.stringify({
    count: stored.count + 1,
    windowStart: stored.windowStart,
  }), { expirationTtl: config.windowSeconds });

  return {
    allowed: true,
    remaining: config.maxRequests - stored.count - 1,
    resetAt: stored.windowStart + config.windowSeconds,
  };
}

// Usage in handler
async function handleAPI(request: Request, env: Env): Promise<Response> {
  const ip = request.headers.get('CF-Connecting-IP') || 'unknown';
  const rateLimit = await checkRateLimit(ip, env, {
    maxRequests: parseInt(env.RATE_LIMIT_REQUESTS || '100'),
    windowSeconds: parseInt(env.RATE_LIMIT_WINDOW || '3600'),
  });

  if (!rateLimit.allowed) {
    return json({ error: 'Rate limit exceeded' }, 429, {
      'X-RateLimit-Remaining': '0',
      'X-RateLimit-Reset': rateLimit.resetAt.toString(),
    });
  }

  // ... handle request
}
```

## Durable Objects (Real-Time)

### Chat Room Example

```typescript
// cloudflare.config.ts
// exports: {
//   ChatRoom: exports.durableObject({ storage: 'sqlite' }),
// },
// env: {
//   CHAT_ROOMS: bindings.durableObject({ worker: 'my-worker', exportName: 'ChatRoom' }),
// },

export class ChatRoom {
  state: DurableObjectState;
  sessions: WebSocket[] = [];

  constructor(state: DurableObjectState) {
    this.state = state;
  }

  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    if (url.pathname === '/websocket') {
      if (request.headers.get('Upgrade') !== 'websocket') {
        return new Response('Expected WebSocket', { status: 400 });
      }

      const [client, server] = Object.values(new WebSocketPair());

      server.accept();
      this.sessions.push(server);

      server.addEventListener('message', (event) => {
        this.broadcast(event.data as string, server);
      });

      server.addEventListener('close', () => {
        this.sessions = this.sessions.filter(s => s !== server);
      });

      return new Response(null, { status: 101, webSocket: client });
    }

    return new Response('Not found', { status: 404 });
  }

  broadcast(message: string, exclude?: WebSocket) {
    this.sessions.forEach(session => {
      if (session !== exclude && session.readyState === WebSocket.OPEN) {
        session.send(message);
      }
    });
  }
}

// In main worker
export default {
  async fetch(request: Request, env: Env) {
    const url = new URL(request.url);

    if (url.pathname.startsWith('/room/')) {
      const roomId = url.pathname.split('/')[2];
      const id = env.CHAT_ROOMS.idFromName(roomId);
      const room = env.CHAT_ROOMS.get(id);
      return room.fetch(request);
    }
  }
};
```

## Deployment & Debugging

### Commands (`cf` CLI)

```bash
# Project setup & type generation
cf init my-worker                            # Scaffold a new Worker project
cf init .                                    # Auto-configure an existing project
cf workers types                             # Generate .cloudflare/types/index.d.ts

# Development (add `dev: { remote: true }` on bindings for remote resources)
cf dev                                       # Local dev server

# Deployment
cf build                                     # Build to .cloudflare/output/v1/
cf deploy                                    # Deploy to production
cf deploy --mode staging                     # Deploy staging mode
cf previews deploy --preview-name my-branch  # Deploy a Worker Preview

# Secrets
cf workers secrets update API_KEY --worker my-worker  # Set a secret
cf workers secrets list --worker my-worker            # List secrets
cf deploy --secrets-file .env.prod                    # Upload secrets with deploy

# KV Management (add `--local` for local dev state)
cf kv keys list --namespace-id=xxx
cf kv keys get --namespace-id=xxx "key" --text
cf kv keys delete --namespace-id=xxx "key"

# Logs (enable Workers Logs on the Worker first)
cf observability tail --worker my-worker
```

> Existing Wrangler projects (`wrangler.toml`/`wrangler.jsonc`) can run `cf migrate` to convert to `cloudflare.config.ts`, or continue using `npx wrangler dev` / `npx wrangler deploy`.

### Error Codes

| Code | Meaning |
|------|---------|
| 1101 | Worker threw exception |
| 1102 | CPU time limit exceeded |
| 1015 | Rate limited by Cloudflare |
| 524 | Origin timeout (&gt;100s) |

## Quick Reference

```typescript
// Get client IP
const ip = request.headers.get('CF-Connecting-IP');

// Get country
const country = request.cf?.country;

// Background task (won't block response)
ctx.waitUntil(doBackgroundWork());

// Streaming response
return new Response(readableStream, {
  headers: { 'Content-Type': 'text/event-stream' }
});

// Proxy request
const response = await fetch(upstreamUrl, request);
return new Response(response.body, response);
```

## Anti-Patterns

### ❌ Awaiting KV writes in hot path

```typescript
// ❌ ANTI-PATTERN: Blocks response on cache write
async function handler(request: Request, env: Env) {
  const data = await fetchData();
  await env.CACHE.put('key', data);  // Unnecessary wait!
  return json(data);
}

// ✅ CORRECT: Background write with waitUntil
async function handler(request: Request, env: Env, ctx: ExecutionContext) {
  const data = await fetchData();
  ctx.waitUntil(env.CACHE.put('key', data));  // Non-blocking
  return json(data);
}
```

### ❌ Missing CORS handling

```typescript
// ❌ ANTI-PATTERN: No preflight handling = broken browser requests
export default {
  async fetch(request: Request) {
    return json({ data: 'hello' });  // OPTIONS requests fail!
  }
}

// ✅ CORRECT: Handle OPTIONS preflight
export default {
  async fetch(request: Request) {
    if (request.method === 'OPTIONS') {
      return new Response(null, { status: 204, headers: CORS_HEADERS });
    }
    return json({ data: 'hello' });
  }
}
```

### ❌ Hardcoding secrets in `cloudflare.config.ts`

```typescript
// ❌ ANTI-PATTERN: Secrets committed to git!
env: {
  API_KEY: bindings.text('sk-live-xxxxx'),
}

// ✅ CORRECT: Declare secret binding and supply values via cf CLI or .dev.vars
env: {
  API_KEY: bindings.secret(),
}
// Production: cf workers secrets update API_KEY --worker my-worker
// Or bulk:    cf deploy --secrets-file .env.prod
// Local dev:  put API_KEY=... in .dev.vars (gitignored)
```

### ❌ Ignoring KV eventual consistency

```typescript
// ❌ ANTI-PATTERN: Read immediately after write
await env.KV.put('count', String(newCount));
const verify = await env.KV.get('count');  // May return old value!

// ✅ CORRECT: Trust write succeeded, or use Durable Objects for consistency
await env.KV.put('count', String(newCount));
return json({ count: newCount });  // Return what you wrote
```

### ❌ Blocking on external APIs without timeout

```typescript
// ❌ ANTI-PATTERN: External API can hang your worker
const data = await fetch('https://slow-api.com/data');

// ✅ CORRECT: Add timeout with AbortController
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 5000);
try {
  const data = await fetch('https://slow-api.com/data', {
    signal: controller.signal
  });
} finally {
  clearTimeout(timeout);
}
```

## References

See `/references/` for detailed guides:
- `kv-patterns.md` - Advanced KV usage patterns
- `durable-objects.md` - Real-time features with DO
- `debugging.md` - Troubleshooting common issues
