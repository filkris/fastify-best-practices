---
title: Prefer Hooks Over Middleware to Access the Fastify Reply API
impact: CRITICAL
impactDescription: Ensures access to the full Fastify API and proper lifecycle integration.
tags: arch, hooks, middleware, handler
---

## Prefer Hooks Over Middleware to Access the Fastify Reply API

**Impact: CRITICAL (Ensures access to the full Fastify API and proper lifecycle integration.)**

Middleware (enabled via `@fastify/middie`) operates on raw Node.js `req` and `res` objects and does not have access to the decorated Fastify `Reply` instance or its methods like `reply.send()`. For logic that needs to interact with the Fastify API, you must use a hook (e.g., `preHandler`).

**Incorrect (Middleware receives the raw Node.js `res` object, so `res.send` is not a function and will throw a TypeError):**

```javascript
const fastify = require('fastify')();
await fastify.register(require('@fastify/middie'));

fastify.use((req, res, next) => {
  // `res.send` is not a function on the raw Node response object.
  // This will cause a TypeError.
  res.send({ message: 'This will fail' });
});
```

**Correct (A hook has access to the full Fastify `request` and `reply` objects and is fully integrated into the lifecycle):**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  console.log('Hook is running');
  // You can safely use the reply object to end the request here.
  // For example:
  if (!request.headers['x-auth']) {
    return reply.code(401).send({ error: 'Unauthorized' });
  }
});
```

Reference: Fastify Docs - Middleware