---
title: Cloudflare Patterns
sidebar_label: Cloudflare Patterns
sidebar_position: 1
---
# Cloudflare Patterns

Edge deployment patterns, configuration, and best practices for Cloudflare Workers (recommended for new web apps and static sites) and Cloudflare Pages.

## Project Setup (Cloudflare Workers)

### Quick Start with `cf` CLI (Automatic Configuration)

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) and run `cf init .` to automatically detect your framework (or static output directory) and generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) along with `deploy` scripts:

```bash
# Install cf globally (or run via npx cf)
npm install --global cf

# Auto-detect your framework and generate project config + scripts
cf init .

# Run locally with the Workers runtime (Local Explorer at /cdn-cgi/local/explorer)
cf dev

# Build and deploy to Cloudflare Workers
cf deploy
```

For Vite projects, `cf init .` wires up `@cloudflare/vite-plugin` automatically. You can also connect your Git repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), which auto-configures repositories on push without hand-authoring config files.

For static site generators or pre-built output directories (such as Next.js static export `./out` or Vite `./dist`), run your build first and deploy the output directory directly:

```bash
npm run build
cf deploy ./out
```

### Next.js on Cloudflare Workers

Choose the deployment path that matches your Next.js rendering model:

- **Full-stack Next.js (App Router, SSR, Server Components, Server Actions, middleware)** — use [`vinext`](https://vinext.dev/) ([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)):

```bash
# 1. Check compatibility in your Next.js project
npx vinext check

# 2. Initialize vinext (choose Cloudflare Workers when prompted)
npx vinext init

# 3. Develop, build, and deploy to Cloudflare Workers
npm run dev:vinext
npm run build:vinext
npx @vinext/cloudflare deploy
```

- **Static export (`output: 'export'`)** — build to `./out` and deploy to [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/):

```bash
npm run build
cf deploy ./out
```

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Uncomment for static export deployed with `cf deploy ./out`:
  // output: 'export',
  images: {
    loader: 'custom',
    loaderFile: './lib/cloudflare-image-loader.ts',
    remotePatterns: [
      { hostname: 'images.pexels.com' },
      { hostname: 'images.unsplash.com' },
    ],
  },
};

module.exports = nextConfig;
```

### Customizing `cloudflare.config.ts` (Optional)

Once `cf init .` generates `cloudflare.config.ts`, you can customize bindings, triggers, custom domains, and asset routing in TypeScript (`"type": "module"` is required in `package.json`, with `cf` installed as a devDependency):

```typescript
// cloudflare.config.ts
import { bindings, defineConfig, exports } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig(({ mode }) => {
  const isStaging = mode === 'staging';

  return {
    worker: {
      name: isStaging ? 'project-name-staging' : 'project-name',
      entrypoint,
      compatibilityDate: '2026-08-24',
      domains: isStaging ? undefined : ['your-domain.com'],
      // Runtime asset routing (asset files come from Vite's build or `cf deploy ./out`)
      assets: {
        notFoundHandling: 'single-page-application',
        runWorkerFirst: ['/api/*'],
      },
      env: {
        ENVIRONMENT: bindings.text(isStaging ? 'staging' : 'production'),
        // Secrets (uploaded via `cf workers secrets update` or `cf deploy --secrets-file`)
        PEXELS_API_KEY: bindings.secret(),
        // KV Namespace
        CACHE: bindings.kv({ id: 'your-kv-namespace-id' }),
        // D1 Database
        DB: bindings.d1({ name: 'project-db', id: 'your-database-id' }),
        // R2 Storage
        ASSETS: bindings.r2({ name: 'project-assets' }),
        // Durable Object binding
        RATE_LIMITER: bindings.durableObject({
          worker: isStaging ? 'project-name-staging' : 'project-name',
          exportName: 'RateLimiter',
        }),
      },
      exports: {
        RateLimiter: exports.durableObject({ storage: 'sqlite' }),
      },
    },
  };
});
```

> Note: `cloudflare.config.ts` configures runtime behavior only and does not have an `assets.directory` field. Static assets come from Vite's build (`@cloudflare/vite-plugin`), `cf init .`, or positional `cf deploy ./out`.

## Deployment Patterns

### Preview Deployments (Workers Previews)

```yaml
# Every PR or branch gets an isolated preview URL
Trigger: Pull Request opened/updated (Workers Builds) or manual CLI
URL: https://{preview-slug}-{worker}.{account}.workers.dev

# Use case: Stakeholder review
# Share URL with:
# - Design team for visual review
# - QA for testing
# - Product for feature approval
```

**Workflow:**
```bash
# Automatic on PR (via Workers Builds Git integration)
# Or manual:
cf previews deploy --preview-name feature-branch

# For pre-built static output:
cf previews deploy ./out --preview-name feature-branch
```

### Environment & Mode Management

Use function-form `defineConfig(({ mode, isPreview }) => ...)` in `cloudflare.config.ts` for environment-specific config, and read Workers Builds CI variables at build time:

```typescript
// Build-time / CI environment detection
const deployEnv = {
  isWorkersCI: process.env.WORKERS_CI === '1',
  branch: process.env.WORKERS_CI_BRANCH || process.env.CF_PAGES_BRANCH || 'local',
  commitSha: process.env.WORKERS_CI_COMMIT_SHA || process.env.CF_PAGES_COMMIT_SHA,
};

const isProduction = deployEnv.branch === 'main';
const isPreview = deployEnv.branch !== 'main' && deployEnv.branch !== 'local';

// Feature flags per environment
const features = {
  newCheckout: isPreview || deployEnv.branch === 'local',
  experimentalUI: deployEnv.branch === 'feature/new-ui',
  analytics: isProduction,
};
```

### Production Deployment & CI

Connect your repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for automatic builds on push to `main`, or deploy from GitHub Actions using [cf in CI](https://developers.cloudflare.com/cf/ci/):

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  pull_request:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx cf build
      - run: npx cf deploy --prebuilt --mode production --dry-run
      - if: github.event_name == 'push'
        run: npx cf deploy --prebuilt --mode production
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

```yaml
# Custom domain setup:
# Add `domains: ['your-domain.com']` in cloudflare.config.ts, or configure in
# Cloudflare Dashboard -> Workers & Pages -> Settings -> Domains & Routes.
```

## Edge Patterns

### Middleware at the Edge

```typescript
// middleware.ts - runs on every request (supported on Workers via vinext)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};

export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // Add security headers
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');

  // Geolocation-based routing
  const country = request.headers.get('cf-ipcountry') || 'US';
  if (country === 'DE' || country === 'FR') {
    response.headers.set('X-GDPR-Required', 'true');
  }

  return response;
}
```

### KV-Based Feature Flags

In Workers and `vinext`, import `env` directly from `cloudflare:workers`:

```typescript
// lib/feature-flags.ts
import { env } from 'cloudflare:workers';

export async function getFeatureFlags() {
  const flags = await env.CACHE.get<Record<string, unknown>>('feature-flags', 'json');
  return flags || {};
}

// Usage in middleware or route handler
export async function middleware(request: NextRequest) {
  const flags = await getFeatureFlags();

  if (flags.newHomepage && request.nextUrl.pathname === '/') {
    return NextResponse.rewrite(new URL('/home-v2', request.url));
  }

  return NextResponse.next();
}

// Setting flags
await env.CACHE.put('feature-flags', JSON.stringify({
  newHomepage: true,
  darkModeDefault: false,
  experimentalFeature: 'variant-a',
}));
```

### Edge Caching

```typescript
// API route with KV caching on Cloudflare Workers
import { env } from 'cloudflare:workers';

export async function GET(request: Request) {
  const cacheKey = new URL(request.url).pathname;

  // Try cache first
  const cached = await env.CACHE.get(cacheKey, 'json');
  if (cached) {
    return Response.json(cached, {
      headers: { 'X-Cache': 'HIT' },
    });
  }

  // Fetch and cache
  const data = await fetchExpensiveData();
  await env.CACHE.put(cacheKey, JSON.stringify(data), {
    expirationTtl: 3600, // 1 hour
  });

  return Response.json(data, {
    headers: { 'X-Cache': 'MISS' },
  });
}
```

## Auth Patterns

### Cloudflare Access Integration

```typescript
// lib/cloudflare-access.ts
interface AccessUser {
  email: string;
  name?: string;
  groups?: string[];
}

export async function verifyAccessToken(jwt: string | null): Promise<AccessUser | null> {
  if (!jwt) return null;

  try {
    // Cloudflare Access provides JWT verification endpoint
    const response = await fetch(
      `https://${process.env.CF_ACCESS_TEAM_NAME}.cloudflareaccess.com/cdn-cgi/access/get-identity`,
      { headers: { 'CF-Access-JWT-Assertion': jwt } }
    );

    if (!response.ok) return null;

    return await response.json();
  } catch {
    return null;
  }
}

// Usage in API route
export async function GET(request: Request) {
  const jwt = request.headers.get('CF-Access-JWT-Assertion');
  const user = await verifyAccessToken(jwt);

  if (!user) {
    return new Response('Unauthorized', { status: 401 });
  }

  if (!user.groups?.includes('admin')) {
    return new Response('Forbidden', { status: 403 });
  }

  // Admin-only logic
}
```

### Role-Based Access

```typescript
// middleware.ts
export async function middleware(request: NextRequest) {
  const jwt = request.headers.get('CF-Access-JWT-Assertion');
  const user = await verifyAccessToken(jwt);

  const pathname = request.nextUrl.pathname;

  // Route protection map
  const protectedRoutes = {
    '/admin': ['admin'],
    '/beta': ['beta-testers', 'admin'],
    '/internal': ['employee'],
  };

  for (const [route, requiredGroups] of Object.entries(protectedRoutes)) {
    if (pathname.startsWith(route)) {
      if (!user) {
        return new Response('Unauthorized', { status: 401 });
      }
      if (!requiredGroups.some(g => user.groups?.includes(g))) {
        return new Response('Forbidden', { status: 403 });
      }
    }
  }

  return NextResponse.next();
}
```

## Image Optimization

### Cloudflare Image Loader

```typescript
// lib/cloudflare-image-loader.ts
export default function cloudflareLoader({
  src,
  width,
  quality,
}: {
  src: string;
  width: number;
  quality?: number;
}) {
  // For external URLs (Pexels, Unsplash)
  if (src.startsWith('http')) {
    // Use Cloudflare Image Resizing
    return `https://your-domain.com/cdn-cgi/image/width=${width},quality=${quality || 75}/${src}`;
  }

  // For local images
  return `/_next/image?url=${encodeURIComponent(src)}&w=${width}&q=${quality || 75}`;
}
```

### R2 Asset Storage

```typescript
// API route for uploading to R2
import { env } from 'cloudflare:workers';

export async function POST(request: Request) {
  const formData = await request.formData();
  const file = formData.get('file') as File;

  if (!file) {
    return Response.json({ error: 'No file provided' }, { status: 400 });
  }

  const key = `uploads/${Date.now()}-${file.name}`;
  await env.ASSETS.put(key, await file.arrayBuffer(), {
    httpMetadata: { contentType: file.type },
  });

  return Response.json({
    url: `https://assets.your-domain.com/${key}`,
  });
}
```

## Monitoring & Debugging

### Request Logging

```typescript
// Log to Workers Analytics Engine
import { env } from 'cloudflare:workers';

export async function middleware(request: NextRequest) {
  const start = Date.now();
  const response = NextResponse.next();
  const duration = Date.now() - start;

  // Log to analytics (if using Workers Analytics Engine)
  env.ANALYTICS?.writeDataPoint({
    blobs: [request.nextUrl.pathname],
    doubles: [duration, response.status],
    indexes: [request.method],
  });

  return response;
}
```

### Error Tracking

```typescript
// lib/error-tracking.ts
export async function logError(error: Error, context: Record<string, unknown>) {
  console.error('Application Error:', {
    message: error.message,
    stack: error.stack,
    ...context,
    timestamp: new Date().toISOString(),
    environment: process.env.WORKERS_CI_BRANCH || process.env.CF_PAGES_BRANCH || 'production',
  });

  // If using external service
  if (process.env.SENTRY_DSN) {
    // Send to Sentry
  }
}
```

## CLI Reference (`cf` CLI)

```bash
# Auto-configure an existing project
cf init .

# Local development
cf dev

# Build and validate without uploading
cf build
cf deploy --dry-run

# Deploy preview
cf previews deploy --preview-name feature-branch

# Deploy production (or deploy a pre-built static directory)
cf deploy
cf deploy ./out

# Deploy a specific mode
cf deploy --mode staging

# Stream live observability logs (enable Workers Logs first)
cf observability tail --worker project-name

# Set secrets
cf workers secrets update PEXELS_API_KEY --worker project-name
# Or upload multiple secrets with a deploy:
cf deploy --secrets-file .env.prod

# List deployments and roll back to a previous version
cf workers deployments list --worker project-name
cf workers deployments create --worker project-name \
  --strategy percentage \
  --versions '[{"version_id":"<VERSION_ID>","percentage":100}]'
```

## Cloudflare Pages (Existing Projects)

For existing projects deployed to Cloudflare Pages (for example, static exports with `output: 'export'`):

```toml
# wrangler.toml for a static site on Cloudflare Pages
name = "project-name"
compatibility_date = "2026-01-31"
pages_build_output_dir = "out"

[vars]
ENVIRONMENT = "production"

[[kv_namespaces]]
binding = "CACHE"
id = "your-kv-namespace-id"
preview_id = "your-preview-kv-id"

[[d1_databases]]
binding = "DB"
database_name = "project-db"
database_id = "your-database-id"

[[r2_buckets]]
binding = "ASSETS"
bucket_name = "project-assets"

[[durable_objects.bindings]]
name = "RATE_LIMITER"
class_name = "RateLimiter"
```

```bash
# Deploy preview to Cloudflare Pages
npx wrangler pages deploy out \
  --project-name=your-project \
  --branch=feature-branch \
  --commit-message="Feature: Add gallery"

# Deploy production
npx wrangler pages deploy out --project-name=your-project --branch=main

# View logs, secrets, deployments, and rollback
npx wrangler pages deployment tail
npx wrangler pages secret put PEXELS_API_KEY
npx wrangler pages deployments list
npx wrangler pages deployments rollback
```
