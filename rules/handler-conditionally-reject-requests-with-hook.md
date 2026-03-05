---
title: Conditionally Reject Requests Using an `onRequest` Hook
impact: HIGH
impactDescription: Protects unready services from processing requests and provides immediate client feedback.
tags: handler, hooks, lifecycle, robustness, error
---

## Conditionally Reject Requests Using an `onRequest` Hook

**Impact: HIGH (Protects unready services from processing requests and provides immediate client feedback.)**

To prevent an application from processing requests before it is fully initialized (e.g., before a database connection is established), use an `onRequest` hook as a readiness gate. Within an encapsulated plugin, this hook can check a state flag. If the service is not ready, it should immediately send a `503 Service Unavailable` response and halt the request lifecycle.

**Incorrect (Checking for readiness inside every route handler is repetitive, error-prone, and does not fail as early):**

```javascript
const fastify = require('fastify')();
let isReady = false;
setTimeout(() => { isReady = true; }, 5000);

fastify.get('/data', (req, reply) => {
  // This check is repeated in every sensitive route.
  if (!isReady) {
    return reply.code(503).send({ error: 'Service not ready' });
  }
  reply.send({ data: 'sensitive-data' });
});
```

**Correct (An `onRequest` hook in a dedicated plugin centralizes the readiness check for a group of routes):**

```javascript
const fastify = require('fastify')({ logger: true });
let isReady = false;
setTimeout(() => { isReady = true; fastify.log.info('Service is now ready!'); }, 5000);

async function protectedRoutes(fastify, opts) {
  // This hook applies only to routes defined within this plugin.
  fastify.addHook('onRequest', (request, reply, done) => {
    if (!isReady) {
      reply.code(503).header('Retry-After', 5).send({ error: 'Service Unavailable' });
      // A reply has been sent, so we return to halt the lifecycle.
      return;
    }
    done();
  });

  fastify.get('/data', (req, reply) => reply.send({ data: 'sensitive-data' }));
}

fastify.register(protectedRoutes);
```

Reference: [Fastify Docs - Delay Accepting Requests](https://fastify.dev/docs/latest/Guides/Getting-Started/#delay-accepting-requests)
