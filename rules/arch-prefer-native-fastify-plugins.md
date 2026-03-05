---
title: Prefer Native Fastify Plugins Over Generic Middleware
impact: CRITICAL
impactDescription: Ensures better performance and full integration with Fastify's architecture.
tags: arch, plugins, performance, ecosystem
---

## Prefer Native Fastify Plugins Over Generic Middleware

**Impact: CRITICAL (Ensures better performance and full integration with Fastify's architecture.)**

While Fastify can run generic Connect/Express middleware (like `cors`) using the `@fastify/middie` plugin, it is strongly recommended to use the native Fastify ecosystem equivalents (e.g., `@fastify/cors`). Native plugins are optimized for Fastify's asynchronous architecture, offering better performance and deeper integration with the lifecycle.

**Incorrect (Using a generic middleware via `@fastify/middie` works, but it is less performant and not fully integrated):**

```javascript
const fastify = require('fastify')();
const cors = require('cors'); // The generic Express/Connect middleware

async function start() {
  await fastify.register(require('@fastify/middie'));
  fastify.use(cors({ origin: 'https://example.com' }));
}
start();
```

**Correct (Directly registering the native Fastify plugin is the idiomatic and most performant method):**

```javascript
const fastify = require('fastify')();
const fastifyCors = require('@fastify/cors'); // The native Fastify plugin

async function start() {
  await fastify.register(fastifyCors, {
    origin: 'https://example.com'
  });
}
start();
```

Reference: Fastify Docs - Ecosystem