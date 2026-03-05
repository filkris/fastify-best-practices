---
title: Use a Plugin to Enable Express-Style Middleware
impact: CRITICAL
impactDescription: Required to use any Express/Connect middleware.
tags: arch, plugins, middleware, express
---

## Use a Plugin to Enable Express-Style Middleware

**Impact: CRITICAL (Required to use any Express/Connect middleware.)**

Fastify does not support Express-style middleware by default. To use it, you must first register a compatibility plugin like `@fastify/middie` or `@fastify/express`. Attempting to call `fastify.use()` without registering one of these plugins will result in a `TypeError`.

**Incorrect (This will throw a `TypeError: fastify.use is not a function` because the method does not exist on a default Fastify instance):**

```javascript
const fastify = require('fastify')();
const cors = require('cors');

// This will throw a TypeError.
fastify.use(cors());
```

**Correct (After registering `@fastify/middie`, the `fastify.use()` method becomes available):**

```javascript
const fastify = require('fastify')();
const middie = require('@fastify/middie');
const cors = require('cors');

async function start() {
  // First, register the middleware plugin.
  await fastify.register(middie);

  // Now, fastify.use() is available to use.
  fastify.use(cors());

  // ... your routes
}
start();
```

Reference: Fastify Docs - Middleware